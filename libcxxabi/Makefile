include $(TOPDIR)/rules.mk

PKG_NAME:=libcxxabi
PKG_VERSION:=21.1.6
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).src.tar.xz
PKG_SOURCE_URL:=https://github.com/llvm/llvm-project/releases/download/llvmorg-$(PKG_VERSION)
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE.TXT

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION).src

CMAKE_BINARY_SUBDIR := build

PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/libcxxabi
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=Low level support for the LLVM C++ standard library
	DEPENDS:=+libffi +libelf +libzstd +libcurl +libxml2 +libstdcpp
	URL:=https://libcxx.llvm.org/
endef

define Package/libcxxabi/description
	Low level support for the LLVM C++ standard library
endef

TARGET_CXXFLAGS += -I$(PKG_BUILD_DIR)/include

define Build/Prepare
	$(call Build/Prepare/Default)
	$(CP) -r files/include/* $(PKG_BUILD_DIR)/include/
	$(CP) -r files/Modules/* $(PKG_BUILD_DIR)/cmake/
	$(CP) -r files/runtimes/cmake/Modules/* $(PKG_BUILD_DIR)/cmake/
endef

CMAKE_OPTIONS += \
	-DLIBOMP_ENABLE_SHARED=ON \
	-DLLVM_ENABLE_SPHINX=OFF \
	-DLIBCXX_INCLUDE_DOCS=OFF \
	-DLIBCXXABI_USE_LLVM_UNWINDER=OFF \
	-DLLVM_ENABLE_RUNTIMES="libcxx;libcxxabi" \
	-DLIBCXXABI_LIBCXX_INCLUDES="$(PKG_BUILD_DIR)/include" \
	-DCMAKE_POSITION_INDEPENDENT_CODE=ON \
	-DLLVM_DIR="$(STAGING_DIR_HOST)/llvm-bpf-21.1.6.Linux-x86_64/lib/cmake/llvm" \
	-DCLANG_TOOL="$(STAGING_DIR_HOST)/llvm-bpf-21.1.6.Linux-x86_64/bin/clang" \
	-DLINK_TOOL="$(STAGING_DIR_HOST)/llvm-bpf-21.1.6.Linux-x86_64/bin/llvm-link" \
	-DOPT_TOOL="$(STAGING_DIR_HOST)/llvm-bpf-21.1.6.Linux-x86_64/bin/opt" \
	-DPACKAGER_TOOL="$(STAGING_DIR_HOST)/llvm-bpf-21.1.6.Linux-x86_64/bin/clang-offload-packager"

define Build/InstallDev
	$(call Build/InstallDev/cmake,$(1))
endef

define Package/libcxxabi/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/*.so* $(1)/usr/lib/
endef

$(eval $(call BuildPackage,libcxxabi))
