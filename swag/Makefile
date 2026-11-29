include $(TOPDIR)/rules.mk

PKG_NAME:=swag
PKG_VERSION:=1.16.6
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/swaggo/swag/archive/v$(PKG_VERSION)
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=license

HOST_BUILD_DEPENDS:=golang/host

GO_PKG:=github.com/swaggo/swag

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/host-build.mk
include $(TOPDIR)/feeds/packages/lang/golang/golang-host-build.mk

define Package/swag
  SECTION:=net
  CATEGORY:=Network
  TITLE:=Automatically generate RESTful API documentation with Swagger 2.0 for Go.
  DEPENDS:=$(GO_ARCH_DEPENDS)
  URL:=https://github.com/swaggo/swag
endef

define Package/swag/description
  Swag converts Go annotations to Swagger Documentation 2.0. We've created a variety of plugins for popular Go web frameworks.
endef

$(eval $(call GoBinHostBuild))
$(eval $(call HostBuild))
$(eval $(call BuildPackage,swag))
