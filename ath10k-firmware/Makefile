include $(TOPDIR)/rules.mk

PKG_NAME:=ath10k-firmware
PKG_DK_FW_VERSION:=10.4-3.2.1-00033
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)
PKG_RELEASE:=1

include $(INCLUDE_DIR)/local-development.mk

include $(INCLUDE_DIR)/package-version-override.mk
include $(INCLUDE_DIR)/package.mk

define Package/$(PKG_NAME)
  SECTION:=firmware
  CATEGORY:=Firmware
  TITLE:=QCA ath10k firmware
endef

define Package/$(PKG_NAME)/description
  This package contains the ATH10k Firmware binaries
endef

Build/Compile=true

define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/lib/firmware/ath10k/QCA4019/hw1.0
	$(INSTALL_BIN) \
		$(PKG_BUILD_DIR)/ath10k/QCA40XX/hw1.0/board-ahb-0014-0000.bin  \
	$(1)/lib/firmware/ath10k/QCA4019/hw1.0/
	$(INSTALL_BIN) \
		$(PKG_BUILD_DIR)/ath10k/QCA40XX/hw1.0/board-ahb-0015-0000.bin  \
	$(1)/lib/firmware/ath10k/QCA4019/hw1.0/
	$(INSTALL_BIN) \
		$(PKG_BUILD_DIR)/10.5/firmware-5.bin_$(PKG_DK_FW_VERSION) \
	$(1)/lib/firmware/ath10k/QCA4019/hw1.0/firmware-5.bin
	$(INSTALL_BIN) \
		$(PKG_BUILD_DIR)/ath10k/QCA40XX/hw1.0/board-2.bin  \
	$(1)/lib/firmware/ath10k/QCA4019/hw1.0/
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
