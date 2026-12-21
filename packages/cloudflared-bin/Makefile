# SPDX-License-Identifier: LicenseRef-MITNC-1.0
#
# Tree-external package: official Cloudflare cloudflared linux-arm64 release
# binary. Downloaded at build time (not stored in this repository); OpenWrt's
# package stage runs RSTRIP on the installed binary before packing it into the
# image.

include $(TOPDIR)/rules.mk

PKG_NAME:=cloudflared-bin
PKG_VERSION:=2026.12.2
PKG_RELEASE:=1

PKG_SOURCE:=cloudflared-linux-arm64
PKG_SOURCE_URL:=https://github.com/cloudflare/cloudflared/releases/download/$(PKG_VERSION)/
PKG_HASH:=4dcab96c353485a9b7f3919c2762f2875560553469460c821a696b6f16e2d947

PKG_LICENSE:=Apache-2.0

include $(INCLUDE_DIR)/package.mk

define Package/cloudflared-bin
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  TITLE:=Cloudflare Tunnel client (official prebuilt aarch64 binary)
  URL:=https://github.com/cloudflare/cloudflared
  DEPENDS:=@aarch64
  PKGARCH:=$(ARCH_PACKAGES)
endef

define Package/cloudflared-bin/description
  Official Cloudflare cloudflared linux-arm64 release binary
  ($(PKG_VERSION)), downloaded at build time and installed as
  /usr/bin/cloudflared.
endef

define Package/cloudflared-bin/conffiles
/etc/cloudflared/
/etc/sysconfig/cloudflared
endef

define Build/Prepare
	$(CP) $(DL_DIR)/$(PKG_SOURCE) $(PKG_BUILD_DIR)/cloudflared
	chmod 0755 $(PKG_BUILD_DIR)/cloudflared
endef

define Build/Compile
endef

define Package/cloudflared-bin/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/cloudflared $(1)/usr/bin/cloudflared
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/cloudflared.init $(1)/etc/init.d/cloudflared
	$(INSTALL_DIR) $(1)/etc/cloudflared
endef

$(eval $(call BuildPackage,cloudflared-bin))
