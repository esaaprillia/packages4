include $(TOPDIR)/rules.mk

PKG_NAME:=gads
PKG_VERSION:=6.1.0
PKG_RELEASE:=1

PKG_SOURCE:=GADS-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/shamanec/GADS/archive/v$(PKG_VERSION)
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=AGPL-3.0
PKG_LICENSE_FILES:=LICENSE LICENSE-OVERVIEW.txt

PKG_BUILD_DIR:=$(BUILD_DIR)/GADS-$(PKG_VERSION)

PKG_BUILD_DEPENDS:=golang/host swag/host
PKG_BUILD_PARALLEL:=1
PKG_USE_MIPS16:=0
PKG_BUILD_FLAGS:=no-mips16

GO_PKG:=GADS
GO_PKG_TAGS:=ui
GO_PKG_LDFLAGS_X:=$(GO_PKG)/main.AppVersion=v$(PKG_VERSION)

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/golang/golang-package.mk

define Download/ui
  URL:=https://github.com/shamanec/GADS/releases/download/v$(PKG_VERSION)
  FILE:=ui-files.zip
  HASH:=skip
endef
$(eval $(call Download,ui))

define Build/Prepare
	$(call Build/Prepare/Default)
	unzip $(DL_DIR)/ui-files.zip -d $(PKG_BUILD_DIR)/hub-ui/
	#$(CP) $(STAGING_DIR_HOSTPKG)/bin/swag $(PKG_BUILD_DIR)/
	cd $(PKG_BUILD_DIR); \
	$(GO_GENERAL_BUILD_CONFIG_VARS) \
	$(GO_PKG_BUILD_CONFIG_VARS) \
	$(GO_PKG_VARS) \
	$(STAGING_DIR_HOSTPKG)/bin/swag init -g hub/hub.go -o docs
endef

define Package/gads
  SECTION:=net
  CATEGORY:=Network
  TITLE:=Simple mobile device farm for remote control of devices and Appium test execution on iOS/Android
  DEPENDS:=$(GO_ARCH_DEPENDS)
  URL:=https://github.com/shamanec/GADS
endef

define Package/gads/description
  GADS is a free, open-source device farm platform that enables remote device control and Appium test execution on mobile devices (iOS/Android) and smart TVs (currently supporting Samsung Tizen OS, LG WebOS, Android TV and Roku).
endef

define Package/gads/install
	$(call GoPackage/Package/Install/Bin,$(PKG_INSTALL_DIR))
	$(INSTALL_DIR) $(1)/usr/bin
	$(CP) $(PKG_INSTALL_DIR)/usr/bin/* $(1)/usr/bin/
endef

$(eval $(call BuildPackage,gads))
