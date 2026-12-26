include $(TOPDIR)/rules.mk

PKG_NAME:=ccminer
PKG_VERSION:=3.8.0
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/monkins1010/ccminer.git
#PKG_SOURCE_DATE:=2023-06-05
PKG_SOURCE_VERSION:=68ba26261385f3b4a579d33fbcde551b0d90c079
PKG_MIRROR_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=GPLv3
PKG_LICENSE_FILES:=LICENSE.txt

PKG_INSTALL:=1
PKG_FIXUP:=autoreconf

include $(INCLUDE_DIR)/package.mk

define Package/ccminer
  SECTION:=net
  CATEGORY:=Network
  TITLE:=CPU ONLY CCminer Verushash2.2
  URL:=https://github.com/monkins1010/ccminer
  DEPENDS:=+libpthread +libncurses +jansson +zlib +libstdcpp +libcurl +libopenssl
endef

define Package/ccminer/description
ARM CPU ONLY CCminer Verushash2.2
endef

define Build/Prepare
	$(call Build/Prepare/Default)
	$(RM) $(PKG_BUILD_DIR)/{Makefile.in,config.status}
endef

TARGET_CFLAGS +="-O3"
TARGET_CXXFLAGS +="-O3 -D_REENTRANT -falign-functions=16 -falign-jumps=16 -falign-labels=16"

define Package/ccminer/install
	$(INSTALL_DIR) $(1)/usr/bin/
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/ccminer $(1)/usr/bin/
endef

$(eval $(call BuildPackage,ccminer))
