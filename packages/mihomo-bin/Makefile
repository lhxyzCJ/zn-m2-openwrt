# SPDX-License-Identifier: LicenseRef-MITNC-1.0
#
# Tree-external package: official MetaCubeX mihomo linux-arm64 release binary.
# Downloaded at build time (not stored in this repository); OpenWrt's package
# stage runs RSTRIP on the installed binary before packing it into the image.

include $(TOPDIR)/rules.mk

PKG_NAME:=mihomo-bin
PKG_VERSION:=1.19.35
PKG_RELEASE:=1

PKG_SOURCE:=mihomo-linux-arm64-v$(PKG_VERSION).gz
PKG_SOURCE_URL:=https://github.com/MetaCubeX/mihomo/releases/download/v$(PKG_VERSION)/
PKG_HASH:=c905e5b269be631c0b0335ea23e26693d168f01ffc6bedcd818f6e7fa86fcf94

# v1.19.35 ships under GPL-3.0 (README + LICENSE at that tag); the repository's
# current main branch is unrelated MIT code, so do not use the repo-level API
# license. See NOTICE and LICENSES/GPL-3.0.txt.
PKG_LICENSE:=GPL-3.0-only

include $(INCLUDE_DIR)/package.mk

define Package/mihomo-bin
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  TITLE:=mihomo (official prebuilt aarch64 binary)
  URL:=https://github.com/MetaCubeX/mihomo
  DEPENDS:=@aarch64
  PKGARCH:=$(ARCH_PACKAGES)
endef

define Package/mihomo-bin/description
  Official MetaCubeX mihomo linux-arm64 release binary (v$(PKG_VERSION)),
  downloaded at build time and installed as /usr/bin/mihomo.
endef

define Package/mihomo-bin/conffiles
/etc/mihomo/
endef

define Build/Prepare
	gzip -dc $(DL_DIR)/$(PKG_SOURCE) > $(PKG_BUILD_DIR)/mihomo
	chmod 0755 $(PKG_BUILD_DIR)/mihomo
endef

define Build/Compile
endef

define Package/mihomo-bin/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/mihomo $(1)/usr/bin/mihomo
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/mihomo.init $(1)/etc/init.d/mihomo
	$(INSTALL_DIR) $(1)/etc/mihomo
endef

$(eval $(call BuildPackage,mihomo-bin))
