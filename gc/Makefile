include $(TOPDIR)/rules.mk

PKG_NAME:=gc
PKG_VERSION:=8.2.8
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://www.hboehm.info/gc/gc_source/
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=LicenseRef-GC MIT
PKG_LICENSE_FILES:=LICENSE

HOST_BUILD_DEPENDS:=libatomic-ops/host
PKG_INSTALL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/host-build.mk

define Package/gc
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=A garbage collector for C and C++
	URL:=https://www.hboehm.info/gc/
	DEPENDS:=+libatomic-ops +libstdcpp
endef

define Package/gc/description
	The Boehm-Demers-Weiser conservative garbage collector can be used as a garbage collecting replacement for C malloc or C++ new.
endef

CONFIGURE_ARGS += \
	--enable-cplusplus \
	--enable-shared \
	--disable-static

HOST_CONFIGURE_ARGS += \
	--enable-cplusplus \
	--disable-shared \
	--enable-static

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include 
	$(CP) $(PKG_INSTALL_DIR)/usr/include/* $(1)/usr/include/
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/*.so* $(1)/usr/lib/
	$(INSTALL_DIR) $(1)/usr/lib/pkgconfig
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/bdw-gc.pc $(1)/usr/lib/pkgconfig/
	$(SED) 's,/usr/include,$$$${prefix}/include,g' $(1)/usr/lib/pkgconfig/bdw-gc.pc
	$(SED) 's,/usr/lib,$$$${exec_prefix}/lib,g' $(1)/usr/lib/pkgconfig/bdw-gc.pc
endef

define Package/gc/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/*.so* $(1)/usr/lib/
endef

$(eval $(call HostBuild))
$(eval $(call BuildPackage,gc))
