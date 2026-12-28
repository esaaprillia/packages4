include $(TOPDIR)/rules.mk

PKG_NAME:=dlpack
PKG_VERSION:=1.4
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_VERSION)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/dmlc/dlpack/archive/v$(PKG_VERSION)
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE

CMAKE_BINARY_SUBDIR := build

PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/dlpack
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=common in-memory tensor structure
	URL:=https://github.com/dmlc/dlpack
endef

define Package/dlpack/description
	DLPack is an open in-memory tensor structure for sharing tensors among frameworks.
endef

define Build/InstallDev
	$(call Build/InstallDev/cmake,$(1))
endef

$(eval $(call BuildPackage,dlpack))
