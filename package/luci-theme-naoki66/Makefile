include $(TOPDIR)/rules.mk

PKG_NAME:=luci-theme-naoki66
PKG_VERSION:=0.2.0
PKG_RELEASE:=1
PKG_LICENSE:=Apache-2.0 GPL-3.0-or-later

include $(INCLUDE_DIR)/package.mk

define Package/luci-theme-naoki66
  SECTION:=luci
  CATEGORY:=LuCI
  SUBMENU:=4. Themes
  TITLE:=naoki66 theme from the XG-040G-MD 20261203 release
  URL:=https://github.com/naoki66/ImmortalWrt-for-Gemtek-brightspeed/releases/tag/20261203
  PKGARCH:=all
  DEPENDS:=+luci-base +rpcd-mod-file +rpcd-mod-iwinfo +rpcd-mod-ucode +ucode-mod-fs +ucode-mod-nl80211 +ucode-mod-rtnl +ucode-mod-ubus +ucode-mod-uci
endef

define Package/luci-theme-naoki66/conffiles
/etc/config/naoki66
endef

define Build/Prepare
endef

define Build/Compile
endef

define Package/luci-theme-naoki66/install
	$(INSTALL_DIR) $(1)
	tar --no-same-owner -xzf $(CURDIR)/files.tar.gz -C $(1)
endef

$(eval $(call BuildPackage,luci-theme-naoki66))
