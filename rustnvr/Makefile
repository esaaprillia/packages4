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
include $(INCLUDE_DIR)/cmake.mk
include $(TOPDIR)/feeds/python/lang/rustup/rust-values.mk

define Package/rustnvr
  SECTION:=net
  CATEGORY:=Network
  TITLE:=Open-source network video recorder (NVR) written in Rust
  DEPENDS:=$(RUST_ARCH_DEPENDS)
  URL:=https://github.com/Guiyomee/RustNVR
endef

define Package/rustnvr/description
  Open-source network video recorder (NVR) written in Rust, built to use little CPU and memory: H.264/H.265 streams from IP cameras are received over RTSP and recorded without decoding or re-encoding into fragmented MP4 segments.
endef

define Build/Configure
endef

define Build/Install
endef

export CMAKE_SYSTEM_PROCESSOR=$(ARCH)
#export VCPKG_FORCE_SYSTEM_BINARIES="arm"
export CMAKE_SYSTEM_NAME=Linux CMAKE_SYSTEM_VERSION=1 CMAKE_SYSTEM_PROCESSOR=$(ARCH) CMAKE_BUILD_TYPE=Release CMAKE_C_FLAGS_RELEASE="-DNDEBUG" CMAKE_CXX_FLAGS_RELEASE="-DNDEBUG" CMAKE_C_COMPILER_LAUNCHER="$(CMAKE_C_COMPILER_LAUNCHER)" CMAKE_C_COMPILER="$(CMAKE_C_COMPILER)" CMAKE_CXX_COMPILER_LAUNCHER="$(CMAKE_CXX_COMPILER_LAUNCHER)" CMAKE_CXX_COMPILER="$(CMAKE_CXX_COMPILER)" CMAKE_ASM_COMPILER_LAUNCHER="$(CMAKE_C_COMPILER_LAUNCHER)" CMAKE_ASM_COMPILER="$(CMAKE_C_COMPILER)" CMAKE_AR="$(CMAKE_AR)" CMAKE_NM="$(CMAKE_NM)" CMAKE_RANLIB="$(CMAKE_RANLIB)" CMAKE_FIND_ROOT_PATH="$(CMAKE_FIND_ROOT_PATH)" CMAKE_FIND_ROOT_PATH_MODE_PROGRAM=NEVER CMAKE_FIND_ROOT_PATH_MODE_LIBRARY=ONLY CMAKE_FIND_ROOT_PATH_MODE_INCLUDE=ONLY CMAKE_STRIP=: CMAKE_INSTALL_PREFIX=/usr DL_LIBRARY=$(STAGING_DIR) CMAKE_PREFIX_PATH=$(STAGING_DIR) CMAKE_SKIP_RPATH=TRUE CMAKE_EXPORT_PACKAGE_REGISTRY=FALSE CMAKE_EXPORT_NO_PACKAGE_REGISTRY=TRUE CMAKE_FIND_USE_PACKAGE_REGISTRY=FALSE CMAKE_FIND_PACKAGE_NO_PACKAGE_REGISTRY=TRUE CMAKE_FIND_USE_SYSTEM_PACKAGE_REGISTRY=FALSE CMAKE_FIND_PACKAGE_NO_SYSTEM_PACKAGE_REGISTRY=TRUE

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
	--manifest-path "$(PKG_BUILD_DIR)/$(MAKE_PATH)/Cargo.toml"
endef

define Package/rustnvr/install
	$(INSTALL_DIR) $(1)/etc/rustnvr
	$(CP) $(PKG_BUILD_DIR)/config.example.toml $(1)/etc/rustnvr/config.toml
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/target/$(RUSTUP_TARGET_ARCH)/release/rustnvr $(1)/usr/bin/
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/rustnvr.init $(1)/etc/init.d/rustnvr
	$(INSTALL_DIR) $(1)/var/lib/rustnvr/web
	$(CP) $(PKG_BUILD_DIR)/web/dist $(1)/var/lib/rustnvr/web/
endef

$(eval $(call BuildPackage,rustnvr))
