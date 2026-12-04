# H3C Magic（NX30 / RC3000）

同一个 NSS 栈，换设备。本文记录**从哪来、改了什么、哪些没验证**，以及交换机为什么
一开始走 DSA、现在又换成 `qca-ssdk`。

> 素材两处来源，角色不同：
> - **[FlyFish-go/H3C-RT3000-Product-R1](https://github.com/FlyFish-go/H3C-RT3000-Product-R1)**
>   （QSDK 11.5，内核 5.4，实机验证过）—— **硬件事实来源**：交换机初始化值、
>   复位脚、端口位图、ART 偏移、NAND 分区表、MAC 编号。本文所有"这块板子是这样接的"
>   都以它为准。
> - **[FlyFish-go/H3C-Magic-NSS](https://github.com/FlyFish-go/H3C-Magic-NSS)**
>   （OpenWrt main，内核 6.18）—— **mainline 表达方式来源**：DTS 骨架、BDF 变体名、
>   哪些属性在 mainline 里行不通。

---

## 1. 覆盖的机型

| 型号 | 运营商 | 硬件 | 本树设备名 | DTB |
|---|---|---|---|---|
| H3C Magic NX30 | 零售 | MP02.1，QCA8337 | `h3c_magic-nx30` | `ipq5018-magic-nx30.dts` |
| H3C Magic RC3000 | 电信 | v1（MP02.1，QCA8337） | `h3c_magic-rc3000-v1` | `ipq5018-magic-rc3000-v1.dts` |
| H3C Magic RC3000 | 电信 | v2（MP03.1，QCA8337） | `h3c_magic-rc3000-v2` | `ipq5018-magic-rc3000-v2.dts` |
| H3C Magic RC3000 | 电信 | v3（MP03.1，RTL8367S） | `h3c_magic-rc3000-v3` | `ipq5018-magic-rc3000-v3.dts` |
| RT3000 / RW3000 | 移动 / 联通 | 上述之一，按实际 revision 选 | 同上 | — |

**四个 image 不能互换**，但原因和上一版写的不一样。QSDK 的硬件调查
（`docs/H3C-IPQ50xx-Hardware-Research-v1.0.md`）把同一台"RT3000"拆成了三套
BOM：A = IPQ5018 + 独立 DDR + QCA8337-AL3C + Winbond NAND；B = **IPQ5000** +
集成 256 MiB DDR3L + QCA8337-AL3C + GigaDevice NAND；C = IPQ5018 + 独立 DDR +
**RTL8367S** + 两颗 8539SD FEM。所以：

- 决定网络路径的是**交换机**，不是商品名。QCA8337 与 RTL8367S 是两条驱动路线。
- 决定能不能启动的是 **NAND 料号与分区**，不是容量：A/C 是 Winbond
  `W25N01GWZEIG`（2K + 64B spare），B 是 GigaDevice `GD5F1GQ5REYIG`（2K + 128B）。
  两者的 raw dump 分别是 132 / 136 MiB —— 社区说的"128+4 / 128+8"就是这个意思，
  **不是分区表不同**。
- 同为 QCA8337 也有两种板级接法，复位脚不同（MP02.1 是 GPIO26，MP03.1 是 GPIO39）。

硬件要点：

- WAN = IPQ5018 内置 GE PHY（`mdio0` 上地址 7）→ GMAC0，**不经过交换机**
- LAN = 外置交换机经 SGMII 挂 GMAC1（CPU 口 = port 6）
- 2.4 GHz = SoC 内置；5 GHz = QCN6102（软件族 `qcn6122`）
- 128 MiB SPI-NAND，128k 块 / 2048 页；rootfs 槽 `0x2800000`（40 MiB）

---

## 2. 从 QSDK 拿了哪些事实

| 事实 | QSDK 里的位置 | 落到本树 |
|---|---|---|
| external QCA8337 = ESS `device_id 1`，MDIO 访问 | `dts/ipq5000-nx30-hw-d.dts`、`ipq5000-rt3000.dts` 的 `ess-instance` | `ipq5018-magic-mp02.dtsi` / `-rc3000-v2.dts` 的 `&ess_instance` |
| 8 对 `ar8327-initvals`（PAD mode / POWER_ON_STRAP / SGMII_CTRL） | 同上 | 同上，逐字抄 |
| CPU 口 `0x40`、LAN `0x1c`、WAN `0x00` | 同上（NX30 HW-D 与 RT3000 B 都是 `0x1c`） | 同上 |
| LAN1..LAN3 = 交换机 port 2..4 = PHY 1..3，port 1 未装配 | 同上 `qcom,port_phyinfo` | 同上 |
| 交换机复位：MP02.1 = GPIO26，MP03.1 = GPIO39 | `reset_gpio` / `mdio1` 的 `phy-reset-gpio` | `reset_gpio` + `mdio1` 的 `reset-gpios` |
| MAC 编号：WAN 出厂 `ethaddr`，LAN +1，2.4G +2，5G +3 | `lib/rt3000/mac.sh` | `02_network` 的 `ipq50xx_setup_macs` + `11-ath11k-caldata` |
| 出厂 MAC 只能**按字节扫** APPSBLENV，`fw_printenv` 读不出来（OEM 环境的 CRC 不是 U-Boot 认的那种） | 同上 | `mtd_get_mac_ascii`（本来就是扫字节），外加大小写两种分区名 |
| ART 偏移 `0x1000` / `0x26800`，长度 `0x20000` | `11-ath11k-caldata` | 同（数值与上一版一致，属于互相印证） |
| NAND 分区表：`oem_rootfs 0x900000+0x2800000`、`rootfs 0x3100000+0x2800000` | `ipq5000-rt3000.dts` 的 `h3c,storage-bootargs` | `IMAGE_SIZE := 40960k`（= 0x2800000）、`CI_UBIPART="rootfs"` |
| v3 的 CPU 干线跑 **2.5G**（`phy-mode = "2500base-x"`，`switch_mac_mode = 0x0c`） | `ipq5000-rt3000-rtl8367s.dts` | 未采用，见 §4 |
| radio0 的 OEM `board_id` = `0x23`，radio1 = `0x90` | `10-ath11k-board_id`、两份 DTS 的 `qcom,board_id` | **用不了**，见 §3 最后一行 |
| NSS 加速的 bridge-nf 开关、SQM 让路逻辑 | `etc/sysctl.d/12-rt3000-bridge-accel.conf`、`etc/init.d/rt3000-accel` | 本树 `feed/qca-nss-ecm` 的 init 已经自己管这些，不重复 |

---

## 3. 移植时改了什么

QSDK 是 5.4 + 自家 switch 栈，mainline 是 6.12 + 25.12 的节点模型，所以 DTS 不能
照抄。逐条对照：

| QSDK / 上游写法 | 本树（v25.12.6 / 6.12） | 原因 |
|---|---|---|
| `mac0` / `mac1` 节点 | `&dp1` / `&dp2` | 25.12 的 `qcom,nss-dp` 节点叫 `dp1`/`dp2` |
| `ess-switch@0x39c00000` + `ess-switch1@1` 直接写在 `/soc` 下 | 写在 `&ess_instance` 里，`num_devices = <2>` | 25.12 由 `ipq5018-ess.dtsi` 提供 `ess-instance` 容器，ssdk 按它枚举 |
| `qcom,port_phyinfo` 里 `forced-speed`/`forced-duplex` | 同（SGMII 干线是强制 1000/full） | ssdk 需要知道这条不是 PHY 协商链路 |
| `wifi0/wifi1` + `memory-region` + `board_id` | `qcom,rproc` + `qcom,bdf-addr` + `qcom,ath11k-calibration-variant` | 25.12 的 ath11k 走 QMI 载 BDF，不认 `memory-region`；`qcom,board_id` 是 QSDK 私有补丁（6.12 的 `ath11k/ahb.c` 里没有这个属性），等价作用是**变体名**，BDF 里对应 `variant=H3C-Magic-*` |
| `boot-args` 传 PD 的复位 GPIO | 删掉 | 25.12 的 q6-mpd 不解析；同一 release 的 `ipq5018-gl-b3000.dts` 里写着 "B3000 currently doesn't support passing bootargs" |
| `qcom,ath11k-fw-memory-mode = <2>` | `<1>` | 与同 SoC 的 PZ-L8 一致（见 §5 未验证项） |
| `coherent_pool=512K` | 同（`512K`） | 这个池只服务 `GFP_ATOMIC` 的 `dma_alloc_coherent`。6.12 上 ath11k 的 ring 全是 `GFP_KERNEL`，Q6 段是拷进 rproc carveout 的、没有 bounce buffer（6.18 的 `mdt_load_split_segment_dma()` 那条路 6.12 没有），所以池子一直空着；arm64 建 `kernel` + `dma32` 两个池，2M 会白占 4 MiB。曾误改 2M，已回退。 |
| 一份 image 带三个 DTB，靠 machid 选 | 一个 revision 一个 image | 刷了第三方 U-Boot 后不需要 machid 兼容层 |

`dp1` 上的 `label = "wan"` 这一版**删掉了**。qca-nss-dp 的 `nss_dp_probe()` 会照
`label` 给 netdev 命名（`NET_NAME_PREDICTABLE`），留着它 WAN 就叫 `wan`、GMAC1
反而占了 `eth0`；而本树的 NSS 启动脚本、LuCI 硬件读数、`02_network` 的
swconfig 段都按 `eth0`/`eth1` 写。统一成 `eth0` = WAN、`eth1` = LAN。

---

## 4. 交换机：这次走 `qca-ssdk`，v3 例外

上一版为了不赌 `ar8327-initvals`，QCA8337 的板子一律用 mainline DSA。QSDK 仓库
把这块补上了：8 对初始化值、复位脚、端口位图都是"OEM FDT 提取 + 实机验证"的，
所以这次按 PZ-L8 的做法换成 `qca-ssdk` + swconfig：

```
port 6 --SGMII-- uniphy -- GMAC1 -> eth1 -> br-lan      (LAN1..LAN3)
internal GE PHY         -- GMAC0 -> eth0 -> wan         (WAN)
```

理由和 PZ-L8 一样（[docs/FINDINGS.md](FINDINGS.md) §1）：DSA 会在 CPU 链路上插
2 字节 tag，NSS 读成 `0x80xx` ethertype，全部例外到 CPU，ECM 也没法在 DSA user
port 上建层次。换成 ssdk 后两条 CPU 链路都是无 tag 的普通以太网，**WiFi↔WAN 与
LAN↔WAN 都在 NSS 里**。

**v3 仍是 DSA**，两个硬理由：

1. `qca-ssdk` 没有 RTL8367S 驱动。QSDK 那边是自己在 5.4 的 `rtl8365mb` 上加
   `rtl8367s_probe` + `tag_rtl8_4` + 给 NSS 用的 FDB 同步（`rtl8367s_uc_fdb_sync.h`），
   整套绑在 5.4 + NSS 11.5 上，搬 6.12 等于重写。
2. mainline 6.12 的 `rtl8365mb` 本来就认 `realtek,rtl8365mb`（`reg = <0x1d>`），
   v3 用它能起 LAN1..LAN3，只是 LAN↔WAN 不过 NSS。

QSDK 还给出一个这版**没采用**的事实：v3 的 CPU 干线是 2.5G（`2500base-x`，
`switch_mac_mode = 0x0c`）。本树按 1000/full SGMII 配。改 2.5G 需要 mainline
`rtl8365mb` 在 EXT1 上把 2500base-x 配通 —— 这条路径既没硬件验，也不是本次目标，
写在这里是为了下次有人抱怨"v3 只有千兆"时知道该往哪查。

---

## 5. 未验证项（请当成待办读）

这次移植**没有任何硬件验证**，也没跑过完整构建。下面每条都只是"按证据推断"：

| 项 | 依据 | 错了会怎样 / 怎么查 |
|---|---|---|
| `switch1` 能注册出来（ssdk 认 `qcom,ess-switch-qca83xx` + MDIO 扫描） | 同 SoC 同芯片的 PZ-L8 在本树里跑通；QSDK 里写法一致 | `swconfig list` 没有 `switch1`，LAN 全灭。看 `dmesg | grep -i ssdk` |
| `switch_lan_bmp = 0x1c` 与面板对应（LAN1..LAN3 = port 2..4） | NX30 HW-D 的 OEM 表；RT3000 B 是 `0x1e`（4 口） | 端口错位或某个口不通。改 bmp 或用 `swconfig dev switch1 show` 对端口状态 |
| `switch_wan_bmp = 0x00` 时 WAN 仍工作 | QSDK 对这块板子就是 0（WAN 不走交换机） | WAN 无 link。先确认 `eth0` 有 carrier，再看 `mdio0` 的 phy7 是否 probe |
| v2 的复位脚是 GPIO39、MP02.1 是 GPIO26 | 上游 H3C-Magic-NSS 按 revision 给出；QSDK 只覆盖 MP02.1（26） | 交换机读不到 ID（`ssdk` 报 `devid 0xffff`）。换另一个脚试 |
| v2 的 `mdio1` 需要 `clock-frequency = <1562500>` | 上游写"默认速率在这块板上不可靠" | PHY 读写超时。去掉这行对比 |
| `qcom,ath11k-fw-memory-mode = <1>` 适合 256 MiB 板 | 同 SoC 的 PZ-L8 用 1 且实跑；QSDK 用 2 | 射频 probe 失败或 Q6 崩。改 `<2>` 重试 |
| BDF 变体名与 `qcom,ath11k-calibration-variant` 对得上 | `board-h3c_magic-*.{ipq5018,qcn6122}` 里的字符串就是 `variant=H3C-Magic-NX30` 等 | 射频起但校准报 `failed to fetch board data`。`strings` 一下 BDF 对名字 |
| QCN6122 的复位（GPIO27，v2 用 GPIO18）由 U-Boot 放开 | 25.12 的 q6-mpd 不吃 `boot-args` | 5 GHz 不出现。抓 `dmesg | grep -i qcn` 与 `remoteproc/*/state` |
| `CI_UBIPART="rootfs"` 与 U-Boot 的 UBI 布局一致 | 分区表来自 QSDK（`rootfs 0x3100000+0x2800000`） | `sysupgrade` 后仍启动旧系统。看 `ubinfo -a` 的卷名 |
| `0:art` / `0:appsblenv` 的分区名大小写 | 本树其它 ipq50xx 设备用小写；OEM 表用大写 | 无线没校准 / MAC 全是随机。hotplug 与 `02_network` 都已按两种写法回退 |
| RTL8367S 千兆 SGMII 能起 LAN1..LAN3 | mainline `rtl8365mb` + DSA | v3 没有 LAN。`dmesg | grep -i rtl`；QSDK 的 2.5G 写法见 §4 |

---

## 6. 刷机

**前置条件：先刷 FlyFish-go 的 U-Boot**（[IPQ50XX-Uboot](https://github.com/FlyFish-go/IPQ50XX-Uboot)）。
原厂 U-Boot 的 web 升级入口只接受带 H3C 校验头的 FIT（上游用 `mkh3cqca` +
`h3c-web-header` 生成），**本树不生成那种包**。

刷了第三方 U-Boot 之后是标准流程：

```sh
# 已经在跑 OpenWrt
sysupgrade -n <image>-squashfs-sysupgrade.bin

# 从原厂固件（此时已经是 FlyFish-go U-Boot）
sysupgrade -n -F <image>-squashfs-factory.ubi
```

产物是 `Device/UbiFit` 四件套（sysupgrade / factory.ubi / initramfs / 无
recovery.fit —— recovery FIT 是 PZ-L8 那个 U-Boot 页面专用的）。

刷完核对：

```sh
cat /proc/device-tree/model                      # H3C Magic RC3000 vN
swconfig list                                    # switch1（QCA8337 的三款）
swconfig dev switch1 show | head -30             # 端口 2 3 4 有 link，6 = CPU
ip -br link                                      # eth0(wan) eth1(lan) 或 lan1..lan3(v3)
dmesg | grep -iE 'ssdk|nss-dp|rtl8365|ath11k'    # ssdk 起来、两个 phy probe
```

MAC 分配（`ipq50xx_setup_macs` + `11-ath11k-caldata`，与 QSDK 的
`rt3000_mac_map` 同一套编号）：

| 用途 | 取值 |
|---|---|
| WAN / label | `0:appsblenv` 的 `ethaddr` |
| LAN（`eth1` 及其上面的 `br-lan`） | label + 1 |
| 2.4 GHz | label + 2 |
| 5 GHz | label + 3 |

---

## 7. 构建

```sh
CONFIG=h3c_magic ./scripts/setup.sh /path/to/openwrt          # 默认 rc3000-v2
CONFIG=h3c_magic DEVICE=h3c_magic-rc3000-v3 RESEED=1 \
    ./scripts/setup.sh /path/to/openwrt                       # 换 revision
```

或者直接让 CI 跑：`Build NSS images (PZ-L8 + H3C Magic)` 一次构建 PZ-L8 与全部四个
revision（共用内核，只有 DTB + BDF 不同），发布也是一条 release 带全部机型。
