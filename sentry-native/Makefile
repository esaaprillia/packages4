include $(TOPDIR)/rules.mk

PKG_NAME:=sentry-native
PKG_VERSION:=0.17.8
PKG_RELEASE:=1

#PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
#PKG_SOURCE_URL:=https://github.com/getsentry/sentry-native/archive/$(PKG_VERSION)
#PKG_HASH:=skip

PKG_SOURCE_URL:=https://github.com/getsentry/sentry-native.git
PKG_SOURCE_PROTO:=git
PKG_SOURCE_VERSION:=3a75314cf1549faf24ba34e63162687469d57b69
PKG_MIRROR_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

CMAKE_BINARY_SUBDIR := build

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/sentry-native
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=Sentry SDK for C, C++ and native applications.
	DEPENDS:=+libstdcpp +libcurl +zlib
	URL:=https://github.com/getsentry/sentry-native
endef

define Package/sentry-native/description
	The Sentry Native SDK is an error and crash reporting client for native applications, optimized for C and C++.
endef

CMAKE_OPTIONS += \
	-DBUILD_SHARED_LIBS=ON \
	-DSENTRY_BUILD_TESTS=OFF \
	-DSENTRY_BUILD_EXAMPLES=OFF

define Build/InstallDev
	$(call Build/InstallDev/cmake,$(1))
endef

define Package/sentry-native/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/*.so* $(1)/usr/lib/
endef

$(eval $(call BuildPackage,sentry-native))
