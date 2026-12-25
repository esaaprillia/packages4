include $(TOPDIR)/rules.mk

PKG_NAME:=ambersight
PKG_VERSION:=0.13.22
PKG_RELEASE:=1

PKG_SOURCE:=AmberSight-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/HuskerMinion/AmberSight/archive/v$(PKG_VERSION)
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=PolyForm-Noncommercial-1.0.0
PKG_LICENSE_FILES:=LICENSE LICENSE-libopus

PKG_BUILD_DIR:=$(BUILD_DIR)/AmberSight-$(PKG_VERSION)

PKG_BUILD_DEPENDS:=rustup/host
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/python/lang/rustup/rust-values.mk

define Package/ambersight
  SECTION:=net
  CATEGORY:=Network
  TITLE:=Self-hosted camera recording and AI detection server in Rust for Windows, Linux and macOS
  DEPENDS:=$(RUST_ARCH_DEPENDS) +libstdcpp
  URL:=https://github.com/HuskerMinion/AmberSight
endef

define Package/ambersight/description
  AmberSight is a self-hosted camera security and recording server written in Rust. It runs on Linux, macOS, and Windows. It ingests RTSP (and other ffmpeg-readable) camera streams, detects motion, records video segments, builds motion clips with pre/post roll, and serves a web dashboard plus a JSON API.
endef

define Build/Compile
	cd $(PKG_BUILD_DIR); \
	$(CARGO_PKG_CONFIG_VARS) \
	$(CARGO) build -v \
	$(CARGO_PKG_CONFIG_ARGS) \
	--target "$(RUSTUP_TARGET_ARCH)" \
	--profile $(CARGO_PKG_PROFILE) \
	--manifest-path "$(PKG_BUILD_DIR)/$(MAKE_PATH)/Cargo.toml" --locked
endef

define Package/ambersight/install
	$(INSTALL_DIR) $(1)/etc/ambersight
	$(CP) $(PKG_BUILD_DIR)/config.example.toml $(1)/etc/ambersight/config.toml
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/target/$(RUSTUP_TARGET_ARCH)/$(CARGO_PKG_PROFILE)/ambersight $(1)/usr/bin/
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/ambersight.init $(1)/etc/init.d/ambersight
endef

$(eval $(call BuildPackage,ambersight))
