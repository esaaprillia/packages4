include $(TOPDIR)/rules.mk

PKG_NAME:=hspell
PKG_VERSION:=1.4
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=http://hspell.sourceforge.net/
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=AGPL-3.0-only
PKG_LICENSE_FILES:=LICENSE

HOST_PATCH_DIR := ./patches-host

PKG_BUILD_DEPENDS:=hspell/host
PKG_INSTALL:=1
PKG_FIXUP:=autoreconf

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/host-build.mk

define Package/hspell
	SECTION:=net
	CATEGORY:=Network
	TITLE:=Hebrew spell-checker
	DEPENDS:=+zlib
	URL:=http://www.ivrix.org.il/
endef

define Package/hspell/description
	Its primary goal is to create a free Hebrew spell-checker.
endef

CONFIGURE_ARGS += \
	--enable-linginfo \
	--enable-fatverb \
	--enable-shared \
	--disable-test

HOST_CONFIGURE_ARGS += \
	--enable-linginfo \
	--enable-fatverb \
	--disable-shared \
	--disable-test

define Host/Install
	$(call Host/Install/Default)
	$(INSTALL_DIR) $(STAGING_DIR_HOSTPKG)/bin
	$(CP) $(HOST_BUILD_DIR)/find_sizes $(STAGING_DIR_HOSTPKG)/bin/
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include
	$(CP) $(PKG_INSTALL_DIR)/usr/include/* $(1)/usr/include/
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/*.so* $(1)/usr/lib/
endef

define Package/hspell/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(CP) $(PKG_INSTALL_DIR)/usr/bin/* $(1)/usr/bin/
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/*.so* $(1)/usr/lib/
endef

$(eval $(call HostBuild))
$(eval $(call BuildPackage,hspell))
