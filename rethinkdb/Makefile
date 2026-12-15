include $(TOPDIR)/rules.mk

PKG_NAME:=rethinkdb
PKG_VERSION:=2.4.4
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/rethinkdb/rethinkdb/archive/v$(PKG_VERSION)
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=COPYRIGHT

PKG_BUILD_PARALLEL:=1
#PKG_BUILD_DEPENDS:=boost
PKG_INSTALL:=1

include $(INCLUDE_DIR)/package.mk

define Package/rethinkdb
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=The open-source database for the realtime web.
	DEPENDS:=+libstdcpp +libcurl +libopenssl +zlib +libncurses
	URL:=https://github.com/rethinkdb/rethinkdb
endef

define Package/rethinkdb/description
RethinkDB is the first open-source scalable database built for realtime applications.
endef

define Download/protoc
  URL:=https://github.com/protocolbuffers/protobuf/releases/download/v3.19.4
  FILE:=protoc-3.19.4-linux-x86_64.zip
  HASH:=skip
endef
$(eval $(call Download,protoc))

define Build/Prepare
	$(call Build/Prepare/Default)
	$(SED) 's#pkg_make libquickjs.a#pkg_make $(TARGET_CONFIGURE_OPTS) libquickjs.a#g' $(PKG_BUILD_DIR)/mk/support/pkg/quickjs.sh
	unzip $(DL_DIR)/protoc-3.19.4-linux-x86_64.zip -d $(STAGING_DIR_HOST)/
endef

CONFIGURE_ARGS = \
	--prefix=/usr \
	--sysconfdir=/etc \
	--localstatedir=/var \
	--fetch protoc \
	--fetch jemalloc \
	--fetch boost \
	--lib-path $(STAGING_DIR)/usr/lib \
	CXX="$(TARGET_CXX)" \
	CXXFLAGS="$(TARGET_CXXFLAGS)" \
	LDFLAGS="$(TARGET_LDFLAGS)" \
	PROTOC="$(STAGING_DIR_HOST)/bin/protoc"

MAKE_VARS += \
	PROTOC="$(STAGING_DIR_HOST)/bin/protoc"

MAKE_FLAGS += \
	PROTOC="$(STAGING_DIR_HOST)/bin/protoc"

define Package/rethinkdb/install
	$(INSTALL_DIR) $(1)/etc/rethinkdb
	$(CP) $(PKG_INSTALL_DIR)/etc/rethinkdb/default.conf.sample $(1)/etc/rethinkdb/rethinkdb.conf
	$(INSTALL_DIR) $(1)/usr/bin
	$(CP) $(PKG_INSTALL_DIR)/usr/bin/rethinkdb $(1)/usr/bin/
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/rethinkdb.init $(1)/etc/init.d/rethinkdb
endef

$(eval $(call BuildPackage,rethinkdb))
