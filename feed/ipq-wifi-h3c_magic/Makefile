# Board data (BDF) for the H3C Magic family that shares the IPQ5018 board files.
#
# Same idea as feed/ipq-wifi-cmcc_pz-l8: whatever ships in the stock image for
# these boards is missing or generic, so each hardware revision carries its own
# BDF and installs it over the board-2.bin that
# ath11k-firmware-ipq5018-qcn6122 puts in place.
#
# The blobs come from FlyFish-go/H3C-Magic-NSS
# (package/firmware/ipq-wifi/files/board-h3c_magic-*), which derived them from
# the vendor images' 0:art partition. Each file is a single-entry
# QCA-ATH11K-BOARD container whose variant string matches the
# qcom,ath11k-calibration-variant in the matching DTS:
#
#   board-h3c_magic-nx30.ipq5018      variant=H3C-Magic-NX30
#   board-h3c_magic-rc3000-v1.*       variant=H3C-Magic-RC3000-v1
#   board-h3c_magic-rc3000-v2.*       variant=H3C-Magic-RC3000-v2
#   board-h3c_magic-rc3000-v3.*       variant=H3C-Magic-RC3000-v3
#
# Keep them separate: an image with another revision's BDF gets a radio that
# probes and then runs with the wrong FEM calibration table.
include $(TOPDIR)/rules.mk

PKG_NAME:=ipq-wifi-h3c_magic
PKG_RELEASE:=1
PKG_FLAGS:=nonshared

include $(INCLUDE_DIR)/package.mk

define Build/Compile
endef

define Package/ipq-wifi-h3c_magic-nx30
  SECTION:=firmware
  CATEGORY:=Firmware
  TITLE:=Board data for H3C Magic NX30 / RT3000 / RW3000
  DEPENDS:=@TARGET_qualcommax_ipq50xx
endef

define Package/ipq-wifi-h3c_magic-nx30/description
  Device specific ath11k board data for the H3C Magic NX30 (board MP02.1).
endef

define Package/ipq-wifi-h3c_magic-nx30/install
	$(INSTALL_DIR) $(1)/lib/firmware/ath11k/IPQ5018/hw1.0
	$(INSTALL_DATA) ./files/board-h3c_magic-nx30.ipq5018 \
		$(1)/lib/firmware/ath11k/IPQ5018/hw1.0/board-2.bin
	$(INSTALL_DIR) $(1)/lib/firmware/ath11k/QCN6122/hw1.0
	$(INSTALL_DATA) ./files/board-h3c_magic-nx30.qcn6122 \
		$(1)/lib/firmware/ath11k/QCN6122/hw1.0/board-2.bin
endef

define Package/ipq-wifi-h3c_magic-rc3000-v1
  SECTION:=firmware
  CATEGORY:=Firmware
  TITLE:=Board data for H3C Magic RC3000 v1
  DEPENDS:=@TARGET_qualcommax_ipq50xx
endef

define Package/ipq-wifi-h3c_magic-rc3000-v1/description
  Device specific ath11k board data for the H3C Magic RC3000 v1 (board MP02.1).
endef

define Package/ipq-wifi-h3c_magic-rc3000-v1/install
	$(INSTALL_DIR) $(1)/lib/firmware/ath11k/IPQ5018/hw1.0
	$(INSTALL_DATA) ./files/board-h3c_magic-rc3000-v1.ipq5018 \
		$(1)/lib/firmware/ath11k/IPQ5018/hw1.0/board-2.bin
	$(INSTALL_DIR) $(1)/lib/firmware/ath11k/QCN6122/hw1.0
	$(INSTALL_DATA) ./files/board-h3c_magic-rc3000-v1.qcn6122 \
		$(1)/lib/firmware/ath11k/QCN6122/hw1.0/board-2.bin
endef

define Package/ipq-wifi-h3c_magic-rc3000-v2
  SECTION:=firmware
  CATEGORY:=Firmware
  TITLE:=Board data for H3C Magic RC3000 v2
  DEPENDS:=@TARGET_qualcommax_ipq50xx
endef

define Package/ipq-wifi-h3c_magic-rc3000-v2/description
  Device specific ath11k board data for the H3C Magic RC3000 v2.
endef

define Package/ipq-wifi-h3c_magic-rc3000-v2/install
	$(INSTALL_DIR) $(1)/lib/firmware/ath11k/IPQ5018/hw1.0
	$(INSTALL_DATA) ./files/board-h3c_magic-rc3000-v2.ipq5018 \
		$(1)/lib/firmware/ath11k/IPQ5018/hw1.0/board-2.bin
	$(INSTALL_DIR) $(1)/lib/firmware/ath11k/QCN6122/hw1.0
	$(INSTALL_DATA) ./files/board-h3c_magic-rc3000-v2.qcn6122 \
		$(1)/lib/firmware/ath11k/QCN6122/hw1.0/board-2.bin
endef

define Package/ipq-wifi-h3c_magic-rc3000-v3
  SECTION:=firmware
  CATEGORY:=Firmware
  TITLE:=Board data for H3C Magic RC3000 v3
  DEPENDS:=@TARGET_qualcommax_ipq50xx
endef

define Package/ipq-wifi-h3c_magic-rc3000-v3/description
  Device specific ath11k board data for the H3C Magic RC3000 v3
  (RTL8367S variant).
endef

define Package/ipq-wifi-h3c_magic-rc3000-v3/install
	$(INSTALL_DIR) $(1)/lib/firmware/ath11k/IPQ5018/hw1.0
	$(INSTALL_DATA) ./files/board-h3c_magic-rc3000-v3.ipq5018 \
		$(1)/lib/firmware/ath11k/IPQ5018/hw1.0/board-2.bin
	$(INSTALL_DIR) $(1)/lib/firmware/ath11k/QCN6122/hw1.0
	$(INSTALL_DATA) ./files/board-h3c_magic-rc3000-v3.qcn6122 \
		$(1)/lib/firmware/ath11k/QCN6122/hw1.0/board-2.bin
endef

$(eval $(call BuildPackage,ipq-wifi-h3c_magic-nx30))
$(eval $(call BuildPackage,ipq-wifi-h3c_magic-rc3000-v1))
$(eval $(call BuildPackage,ipq-wifi-h3c_magic-rc3000-v2))
$(eval $(call BuildPackage,ipq-wifi-h3c_magic-rc3000-v3))
