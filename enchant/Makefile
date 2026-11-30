include $(TOPDIR)/rules.mk

PKG_NAME:=enchant
PKG_VERSION:=2.8.21
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/rrthomas/enchant/releases/download/v$(PKG_VERSION)
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=LGPL-2.1
PKG_LICENSE_FILES:=COPYING.LIB

PKG_BUILD_DEPENDS:=vala/host groff/host
PKG_INSTALL:=1

include $(INCLUDE_DIR)/package.mk

define Package/enchant
	SECTION:=net
	CATEGORY:=Network
	TITLE:=enchant spellchecking library
	DEPENDS:=+glib2 +libstdcpp +aspell +hspell +hunspell +libvoikko +nuspell
	URL:=https://github.com/rrthomas/enchant
endef

define Package/enchant/description
	libenchant -- Generic spell checking library
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include
	$(CP) $(PKG_INSTALL_DIR)/usr/include/* $(1)/usr/include/
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/{*.so*,enchant-2} $(1)/usr/lib/
	$(INSTALL_DIR) $(1)/usr/lib/pkgconfig
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/enchant-2.pc $(1)/usr/lib/pkgconfig/
	$(SED) 's,/usr/include,$$$${prefix}/include,g' $(1)/usr/lib/pkgconfig/enchant-2.pc
	$(SED) 's,/usr/lib,$$$${exec_prefix}/lib,g' $(1)/usr/lib/pkgconfig/enchant-2.pc
endef

define Package/enchant/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(CP) $(PKG_INSTALL_DIR)/usr/bin/* $(1)/usr/bin/
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/{*.so*,enchant-2} $(1)/usr/lib/
endef

$(eval $(call BuildPackage,enchant))
