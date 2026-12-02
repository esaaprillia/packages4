include $(TOPDIR)/rules.mk

PKG_NAME:=libatomic-ops
PKG_VERSION:=7.10.0
PKG_RELEASE:=1

PKG_SOURCE:=libatomic_ops-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/bdwgc/libatomic_ops/releases/download/v$(PKG_VERSION)
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=GPL-2.0 MIT
PKG_LICENSE_FILES:=LICENSE COPYING

PKG_BUILD_DIR:=$(BUILD_DIR)/libatomic_ops-$(PKG_VERSION)
HOST_BUILD_DIR:=$(BUILD_DIR_HOST)/libatomic_ops-$(PKG_VERSION)
PKG_INSTALL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/host-build.mk

define Package/libatomic-ops
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=The atomic_ops project (Atomic memory update operations portable implementation)
	URL:=https://github.com/ivmai/libatomic_ops
	DEPENDS:=
endef

define Package/libatomic-ops/description
	This package provides semi-portable access to hardware-provided atomic memory update operations on a number of architectures.
endef

CONFIGURE_ARGS += \
	--enable-shared \
	--disable-static

HOST_CONFIGURE_ARGS += \
	--disable-shared \
	--enable-static

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include 
	$(CP) $(PKG_INSTALL_DIR)/usr/include/* $(1)/usr/include/
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/*.so* $(1)/usr/lib/
	$(INSTALL_DIR) $(1)/usr/lib/pkgconfig
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/atomic_ops.pc $(1)/usr/lib/pkgconfig/
	$(SED) 's,/usr/include,$$$${prefix}/include,g' $(1)/usr/lib/pkgconfig/atomic_ops.pc
	$(SED) 's,/usr/lib,$$$${exec_prefix}/lib,g' $(1)/usr/lib/pkgconfig/atomic_ops.pc
endef

define Package/libatomic-ops/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/*.so* $(1)/usr/lib/
endef

$(eval $(call HostBuild))
$(eval $(call BuildPackage,libatomic-ops))
