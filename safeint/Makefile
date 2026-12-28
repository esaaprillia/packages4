include $(TOPDIR)/rules.mk

PKG_NAME:=safeint
PKG_VERSION:=3.0.30
PKG_RELEASE:=1

PKG_SOURCE:=SafeInt-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/dcleblanc/SafeInt/archive/$(PKG_VERSION)
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DIR:=$(BUILD_DIR)/SafeInt-$(PKG_VERSION)
CMAKE_BINARY_SUBDIR := build

PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/safeint
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=SafeInt is a class library for C++ that manages integer overflows.
	URL:=https://github.com/dcleblanc/SafeInt
endef

define Package/safeint/description
	SafeInt is a class library for C++ that manages integer overflows.
endef

CMAKE_OPTIONS += \
	-DSAFEINT_BUILD_TESTING=OFF

define Build/InstallDev
	$(call Build/InstallDev/cmake,$(1))
endef

$(eval $(call BuildPackage,safeint))
