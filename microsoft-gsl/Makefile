include $(TOPDIR)/rules.mk

PKG_NAME:=microsoft-gsl
PKG_VERSION:=5.0.1
PKG_RELEASE:=1

PKG_SOURCE:=GSL-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/microsoft/GSL/archive/v$(PKG_VERSION)
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DIR:=$(BUILD_DIR)/GSL-$(PKG_VERSION)
CMAKE_BINARY_SUBDIR := build

PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/microsoft-gsl
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=Guidelines Support Library
	URL:=https://github.com/microsoft/GSL
endef

define Package/microsoft-gsl/description
	The Guidelines Support Library (GSL) contains functions and types that are suggested for use by the C++ Core Guidelines maintained by the Standard C++ Foundation.
endef

define Build/InstallDev
	$(call Build/InstallDev/cmake,$(1))
endef

$(eval $(call BuildPackage,microsoft-gsl))
