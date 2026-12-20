include $(TOPDIR)/rules.mk

PKG_NAME:=corrosion
PKG_VERSION:=0.6.1
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/corrosion-rs/corrosion/archive/v$(PKG_VERSION)
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

CMAKE_BINARY_SUBDIR := build

PKG_BUILD_DEPENDS:=rust/host
HOST_BUILD_DEPENDS:=rust/host
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/host-build.mk
include $(TOPDIR)/feeds/python/lang/rust/rust-values.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/corrosion
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=Marrying Rust and CMake - Easy Rust and C/C++ Integration!
	DEPENDS:=
	URL:=https://github.com/corrosion-rs/corrosion
endef

define Package/corrosion/description
	Corrosion, formerly known as cmake-cargo, is a tool for integrating Rust into an existing CMake project. Corrosion can automatically import executables, static libraries, and dynamic libraries from a workspace or package manifest (Cargo.toml file).
endef

CMAKE_OPTIONS += \
	-DCORROSION_BUILD_TESTS=OFF \
	-DRust_CARGO_TARGET=$(RUSTC_TARGET_ARCH) \
	-DCARGO_EXECUTABLE="$(STAGING_DIR)/host/bin/cargo" \
	-DRust_COMPILER="$(STAGING_DIR)/host/bin/rustc"

CMAKE_HOST_OPTIONS += \
	-DCORROSION_BUILD_TESTS=OFF \
	-DCARGO_EXECUTABLE="$(STAGING_DIR)/host/bin/cargo" \
	-DRust_COMPILER="$(STAGING_DIR)/host/bin/rustc"

define Build/InstallDev
	$(call Build/InstallDev/cmake,$(1))
endef

$(eval $(call HostBuild))
$(eval $(call BuildPackage,corrosion))
