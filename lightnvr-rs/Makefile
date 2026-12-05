include $(TOPDIR)/rules.mk

PKG_NAME:=lightnvr
PKG_VERSION:=0.50.1
PKG_RELEASE:=1

PKG_SOURCE_URL:=https://github.com/opensensor/lightNVR.git
PKG_SOURCE_PROTO:=git
PKG_SOURCE_VERSION:=a47d357b836528cbf8cab4e4a8f0ee7a4454a142
PKG_MIRROR_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=GPL-3.0
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DEPENDS:=rustup/host
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/python/lang/rustup/rust-values.mk

define Package/lightnvr-rs
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=fully OSS lightweight network video recorder system witten in C with modern js frontend
	DEPENDS:=$(RUST_ARCH_DEPENDS)
	URL:=https://github.com/opensensor/lightNVR
endef

define Package/lightnvr-rs/description
	LightNVR is a tiny, memory-optimized Network Video Recorder software written in C.
	While originally designed for resource-constrained devices like the Ingenic A1 SoC with only 256MB of RAM, it can run on any Linux system.
endef

define Build/Compile
	cd $(PKG_BUILD_DIR)/rust; \
	$(CARGO_PKG_CONFIG_VARS) \
	$(CARGO) build -v \
	$(CARGO_PKG_CONFIG_ARGS) \
	--target "$(RUSTUP_TARGET_ARCH)" \
	--profile $(CARGO_PKG_PROFILE) \
	--manifest-path "$(PKG_BUILD_DIR)/rust/$(MAKE_PATH)/Cargo.toml"
endef

define Package/lightnvr-rs/install
	#$(INSTALL_DIR) $(1)/etc/lightnvr
	#$(CP) $(PKG_BUILD_DIR)/config/* $(1)/etc/lightnvr/
	#$(INSTALL_DIR) $(1)/etc/init.d
	#$(INSTALL_BIN) ./files/lightnvr-rs.init $(1)/etc/init.d/lightnvr-rs
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/target/$(RUSTUP_TARGET_ARCH)/release/lightnvr-rs $(1)/usr/bin/
	#$(INSTALL_DIR) $(1)/usr/share/lightnvr
	#$(CP) $(PKG_BUILD_DIR)/db/migrations/* $(1)/usr/share/lightnvr/
endef

$(eval $(call BuildPackage,lightnvr-rs))
