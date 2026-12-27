include $(TOPDIR)/rules.mk

PKG_NAME:=rustnvr
PKG_VERSION:=2026.12.02
PKG_RELEASE:=1

PKG_SOURCE:=RustNVR-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/Guiyomee/RustNVR/archive/v$(PKG_VERSION)
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=PolyForm-Noncommercial-1.0.0
PKG_LICENSE_FILES:=LICENSE LICENSE-libopus

PKG_BUILD_DIR:=$(BUILD_DIR)/RustNVR-$(PKG_VERSION)

PKG_BUILD_DEPENDS:=rustup/host node/host
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/python/lang/rustup/rust-values.mk

define Package/rustnvr
  SECTION:=net
  CATEGORY:=Network
  TITLE:=Open-source network video recorder (NVR) written in Rust
  DEPENDS:=$(RUST_ARCH_DEPENDS) +ffmpeg +onnxruntime
  URL:=https://github.com/Guiyomee/RustNVR
endef

define Package/rustnvr/description
  Open-source network video recorder (NVR) written in Rust, built to use little CPU and memory: H.264/H.265 streams from IP cameras are received over RTSP and recorded without decoding or re-encoding into fragmented MP4 segments.
endef

define Build/Compile
	cd $(PKG_BUILD_DIR)/web; \
	$(MAKE_VARS) \
	$(MAKE_FLAGS) \
	npm install
	cd $(PKG_BUILD_DIR)/web; \
	$(MAKE_VARS) \
	$(MAKE_FLAGS) \
	npm run build
	cd $(PKG_BUILD_DIR); \
	$(CARGO_PKG_CONFIG_VARS) \
	$(CARGO) build -v \
	$(CARGO_PKG_CONFIG_ARGS) \
	--target "$(RUSTUP_TARGET_ARCH)" \
	--profile $(CARGO_PKG_PROFILE) \
	--manifest-path "$(PKG_BUILD_DIR)/$(MAKE_PATH)/Cargo.toml" --locked -p rustnvr-app
endef

define Package/rustnvr/install
	$(INSTALL_DIR) $(1)/etc/rustnvr
	$(CP) $(PKG_BUILD_DIR)/config.example.toml $(1)/etc/rustnvr/config.toml
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/target/$(RUSTUP_TARGET_ARCH)/$(CARGO_PKG_PROFILE)/rustnvr $(1)/usr/bin/
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/rustnvr.init $(1)/etc/init.d/rustnvr
	$(INSTALL_DIR) $(1)/var/lib/rustnvr/web
	$(CP) $(PKG_BUILD_DIR)/web/dist $(1)/var/lib/rustnvr/web/
endef

$(eval $(call BuildPackage,rustnvr))
