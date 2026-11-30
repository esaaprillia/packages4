include $(TOPDIR)/rules.mk

PKG_NAME:=libvoikko
PKG_VERSION:=4.3.3
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://www.puimula.org/voikko-sources/libvoikko/
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=GPL-2.0-or-later
PKG_LICENSE_FILES:=COPYING

PKG_INSTALL:=1
PYTHON3_PKG_BUILD:=0

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/python/lang/python/python3-package.mk

define Package/libvoikko
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=Voikko is a spell checking, grammar checking, morphological analysis and hyphenation system.
	URL:=http://voikko.sourceforge.net/
	DEPENDS:=+libstdcpp
endef

define Package/libvoikko/description
	Voikko is a spell checking, grammar checking, morphological analysis and hyphenation system. Spell checkers are available for multiple languages, other features for Finnish only.
endef

define Package/python3-libvoikko
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Python
  TITLE:=Voikko is a spell checking, grammar checking, morphological analysis and hyphenation system.
  URL:=http://voikko.sourceforge.net/
  DEPENDS:=+python3-light +libvoikko
endef

define Package/python3-libvoikko/description
	Voikko is a spell checking, grammar checking, morphological analysis and hyphenation system. Spell checkers are available for multiple languages, other features for Finnish only.
endef

CONFIGURE_ARGS += \
	--enable-hfst=false \
	--with-dictionary-path=/usr/share/voikko

define Build/Install
	$(call Build/Install/Default)
	$(INSTALL_DIR) $(PKG_INSTALL_DIR)/$(PYTHON3_PKG_DIR)
	$(CP) $(PKG_BUILD_DIR)/python/libvoikko.py $(PKG_INSTALL_DIR)/$(PYTHON3_PKG_DIR)/
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include 
	$(CP) $(PKG_INSTALL_DIR)/usr/include/* $(1)/usr/include/
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/*.so* $(1)/usr/lib/
	$(INSTALL_DIR) $(1)/usr/lib/pkgconfig
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/libvoikko.pc $(1)/usr/lib/pkgconfig/
	$(SED) 's,/usr/include,$$$${prefix}/include,g' $(1)/usr/lib/pkgconfig/libvoikko.pc
	$(SED) 's,/usr/lib,$$$${exec_prefix}/lib,g' $(1)/usr/lib/pkgconfig/libvoikko.pc
endef

define Package/libvoikko/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(CP) $(PKG_INSTALL_DIR)/usr/bin/* $(1)/usr/bin/
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/*.so* $(1)/usr/lib/
endef

$(eval $(call BuildPackage,libvoikko))
$(eval $(call Py3Package,python3-libvoikko))
$(eval $(call BuildPackage,python3-libvoikko))
$(eval $(call BuildPackage,python3-libvoikko-src))
