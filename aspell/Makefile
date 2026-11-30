include $(TOPDIR)/rules.mk

PKG_NAME:=aspell
PKG_VERSION:=0.60.8.3
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://ftp.gnu.org/gnu/aspell/
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=LGPL-2.1
PKG_LICENSE_FILES:=COPYING

PKG_INSTALL:=1

include $(INCLUDE_DIR)/package.mk

define Package/aspell
	SECTION:=net
	CATEGORY:=Network
	TITLE:=This is the Git repository for GNU Aspell
	DEPENDS:=+libncurses +libstdcpp
	URL:=http://aspell.net/
endef

define Package/aspell/description
	A spell checker designed to eventually replace Ispell
endef

CONFIGURE_ARGS += \
	--prefix=/usr \
	--sysconfdir=/etc

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include
	$(CP) $(PKG_INSTALL_DIR)/usr/include/* $(1)/usr/include/
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/{aspell-0.60,*.so*} $(1)/usr/lib/
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/pspell-config $(1)/usr/bin/
	$(SED) 's,/usr/share,$$$${prefix}/share,g' $(1)/usr/bin/pspell-config
	$(SED) 's,^\(prefix\|exec_prefix\)=.*,\1=$(STAGING_DIR)/usr,g' $(1)/usr/bin/pspell-config
	$(INSTALL_DIR) $(2)/bin
	$(LN) ../../usr/bin/pspell-config $(2)/bin/pspell-config
endef

define Package/aspell/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(CP) $(PKG_INSTALL_DIR)/usr/bin/* $(1)/usr/bin/
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/{aspell-0.60,*.so*} $(1)/usr/lib/
endef

$(eval $(call BuildPackage,aspell))
