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

GO_PKG_TAGS:=ui
GO_PKG_LDFLAGS_X:=main.AppVersion=v$(PKG_VERSION)

define Build/Compile
	cd $(PKG_BUILD_DIR); \
	$(GO_GENERAL_BUILD_CONFIG_VARS) \
	$(GO_PKG_BUILD_CONFIG_VARS) \
	$(GO_PKG_VARS) \
	go install github.com/swaggo/swag/cmd/swag@latest
	cd $(PKG_BUILD_DIR); \
	$(GO_GENERAL_BUILD_CONFIG_VARS) \
	$(GO_PKG_BUILD_CONFIG_VARS) \
	$(GO_PKG_VARS) \
	swag init -g hub/hub.go -o docs
	cd $(PKG_BUILD_DIR); \
	$(GO_GENERAL_BUILD_CONFIG_VARS) \
	$(GO_PKG_BUILD_CONFIG_VARS) \
	$(GO_PKG_VARS) \
	go get
	cd $(PKG_BUILD_DIR); \
	$(GO_GENERAL_BUILD_CONFIG_VARS) \
	$(GO_PKG_BUILD_CONFIG_VARS) \
	$(GO_PKG_VARS) \
	go build -o gads $(GO_PKG_INSTALL_ARGS)
endef

define Package/gads/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(CP) $(PKG_BUILD_DIR)/gads $(1)/usr/bin/
endef

$(eval $(call BuildPackage,gads))
