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
PKG_BUILD_DEPENDS:=protobuf/host protobuf
PKG_INSTALL:=1

include $(INCLUDE_DIR)/package.mk

define Package/rethinkdb
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=The open-source database for the realtime web.
	DEPENDS:=+libcurl +libopenssl +zlib +libncurses
	URL:=https://github.com/rethinkdb/rethinkdb
endef

define Package/rethinkdb/description
RethinkDB is the first open-source scalable database built for realtime applications.
endef

CONFIGURE_ARGS = \
	--prefix=/usr \
	--sysconfdir=/etc \
	--localstatedir=/var \
	--fetch jemalloc \
	--fetch boost \
	--lib-path $(STAGING_DIR)/usr/lib \
	CXX="$(TARGET_CXX)" \
	CXXFLAGS="$(TARGET_CXXFLAGS)" \
	LDFLAGS="$(TARGET_LDFLAGS) -labsl_log_internal_message -labsl_log_internal_check_op -labsl_raw_logging_internal -labsl_spinlock_wait" PROTOC="$(STAGING_DIR_HOSTPKG)/bin/protoc"

MAKE_VARS += \
	PROTOC="$(STAGING_DIR_HOSTPKG)/bin/protoc"

MAKE_FLAGS += \
	PROTOC="$(STAGING_DIR_HOSTPKG)/bin/protoc"

define Package/rethinkdb/install
	$(INSTALL_DIR) $(1)/etc/rethinkdb
	$(CP) $(PKG_INSTALL_DIR)/etc/rethinkdb/* $(1)/etc/rethinkdb/
	$(INSTALL_DIR) $(1)/usr/bin
	$(CP) $(PKG_INSTALL_DIR)/usr/bin/rethinkdb $(1)/usr/bin/
endef

$(eval $(call BuildPackage,rethinkdb))
