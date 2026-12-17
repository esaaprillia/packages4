# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NPM_NAME:=stf
PKG_NAME:=$(PKG_NPM_NAME)
PKG_VERSION:=3.11.0
PKG_RELEASE:=1

#PKG_SOURCE:=$(PKG_NPM_NAME)-$(PKG_VERSION).tgz
#PKG_SOURCE_URL:=https://registry.npmjs.org/$(PKG_NPM_NAME)/-/
#PKG_HASH:=0290b8a665925d581da75499425c7156b1f433619af62b0ea51d159c18dff968

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/DeviceFarmer/stf/archive/v$(PKG_VERSION)
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DEPENDS:=node/host protobuf/host
PKG_BUILD_PARALLEL:=1
PKG_BUILD_FLAGS:=no-mips16

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/stf
  SUBMENU:=Node.js
  SECTION:=lang
  CATEGORY:=Languages
  TITLE:=Control and manage Android devices from your browser.
  URL:=https://github.com/DeviceFarmer/stf
  DEPENDS:=+node +libzmq-curve +libjpeg-turbo +protobuf
endef

define Package/stf/description
 STF (or Smartphone Test Farm) is a web application for debugging smartphones, smartwatches and other gadgets remotely, from the comfort of your browser.
endef

TAR_OPTIONS+= --strip-components 1
TAR_CMD=$(HOST_TAR) -C $(1) $(TAR_OPTIONS)

NODEJS_CPU:=$(subst powerpc,ppc,$(subst aarch64,arm64,$(subst x86_64,x64,$(subst i386,ia32,$(ARCH)))))
TMPNPM:=$(shell mktemp -u XXXXXXXXXX)
NPM_CACHE_DIR:=$(if $(call qstrip,$(CONFIG_NODEJS_NPM_CACHE_DIR)),$(call qstrip,$(CONFIG_NODEJS_NPM_CACHE_DIR)),$(TMP_DIR))

TARGET_CFLAGS+=$(FPIC)
TARGET_CPPFLAGS+=$(FPIC)

export VCPKG_FORCE_SYSTEM_BINARIES="arm"

define Build/Configure
endef

define Build/Install
endef

export CMAKE_SYSTEM_NAME=Linux
export CMAKE_SYSTEM_VERSION=1
export CMAKE_SYSTEM_PROCESSOR=$(ARCH)
export CMAKE_BUILD_TYPE=Release
export CMAKE_C_FLAGS_RELEASE="-DNDEBUG"
export CMAKE_CXX_FLAGS_RELEASE="-DNDEBUG"
export CMAKE_C_COMPILER_LAUNCHER="$(CMAKE_C_COMPILER_LAUNCHER)"
export CMAKE_C_COMPILER="$(CMAKE_C_COMPILER)"
export CMAKE_CXX_COMPILER_LAUNCHER="$(CMAKE_CXX_COMPILER_LAUNCHER)"
export CMAKE_CXX_COMPILER="$(CMAKE_CXX_COMPILER)"
export CMAKE_ASM_COMPILER_LAUNCHER="$(CMAKE_C_COMPILER_LAUNCHER)"
export CMAKE_ASM_COMPILER="$(CMAKE_C_COMPILER)"
export CMAKE_EXE_LINKER_FLAGS="$(TARGET_LDFLAGS)"
export CMAKE_MODULE_LINKER_FLAGS="$(TARGET_LDFLAGS) $(CMAKE_SHARED_LDFLAGS)"
export CMAKE_SHARED_LINKER_FLAGS="$(TARGET_LDFLAGS) $(CMAKE_SHARED_LDFLAGS)"
export CMAKE_AR="$(TARGET_AR)"
export CMAKE_NM="$(TARGET_NM)"
export CMAKE_RANLIB="$(TARGET_RANLIB)"
export CMAKE_FIND_ROOT_PATH="$(CMAKE_FIND_ROOT_PATH)"
export CMAKE_FIND_ROOT_PATH_MODE_PROGRAM=NEVER
export CMAKE_FIND_ROOT_PATH_MODE_LIBRARY=ONLY
export CMAKE_FIND_ROOT_PATH_MODE_INCLUDE=ONLY
#export CMAKE_STRIP=:
#export CMAKE_INSTALL_PREFIX=/usr
export DL_LIBRARY=$(STAGING_DIR)
export CMAKE_PREFIX_PATH=$(STAGING_DIR)
export CMAKE_SKIP_RPATH=TRUE 
export CMAKE_EXPORT_PACKAGE_REGISTRY=FALSE
export CMAKE_EXPORT_NO_PACKAGE_REGISTRY=TRUE
export CMAKE_FIND_USE_PACKAGE_REGISTRY=FALSE
export CMAKE_FIND_PACKAGE_NO_PACKAGE_REGISTRY=TRUE
export CMAKE_FIND_USE_SYSTEM_PACKAGE_REGISTRY=FALSE
export CMAKE_FIND_PACKAGE_NO_SYSTEM_PACKAGE_REGISTRY=TRUE

define Build/Compile
	cd $(PKG_BUILD_DIR); \
	$(MAKE_VARS) \
	$(MAKE_FLAGS) \
	npm_config_nodedir=$(STAGING_DIR)/usr/ \
	$(if $(CONFIG_NODEJS_NPM_KEEP_CACHE), npm_config_cache=$(NPM_CACHE_DIR)/npm-cache-$(PKG_NPM_NAME),npm_config_cache=$(TMP_DIR)/npm-cache-$(TMPNPM)) \
	npm install --build-from-source --target_arch=$(NODEJS_CPU) --arch=$(NODEJS_CPU)
	rm -rf $(TMP_DIR)/npm-cache-$(TMPNPM)
	rm -f $(PKG_BUILD_DIR)/node_modules/.package-lock.json
	find $(PKG_BUILD_DIR)/node_modules -type d -empty -print0 | xargs -0 -r rmdir || true
	ls $(PKG_BUILD_DIR)/*
endef

define Package/stf/install
	$(INSTALL_DIR) $(1)/usr/lib/node/$(PKG_NPM_NAME)
	$(CP) $(PKG_BUILD_DIR)/{package.json,LICENSE,*.md,esm.mjs,tsconfig.*.json} \
		$(1)/usr/lib/node/$(PKG_NPM_NAME)/
	$(CP) $(PKG_BUILD_DIR)/{node_modules,transpilers,dist,dist-raw} \
		$(1)/usr/lib/node/$(PKG_NPM_NAME)/
	$(CP) $(PKG_BUILD_DIR)/{register,esm,node12,node14,node16} \
		$(1)/usr/lib/node/$(PKG_NPM_NAME)/
	$(INSTALL_DIR) $(1)/usr/bin
	$(LN) ../lib/node/$(PKG_NPM_NAME)/dist/bin.js $(1)/usr/bin/ts-node
	$(LN) ../lib/node/$(PKG_NPM_NAME)/dist/bin-script-deprecated.js $(1)/usr/bin/ts-script
	$(LN) ../lib/node/$(PKG_NPM_NAME)/dist/bin-script.js $(1)/usr/bin/ts-node-script
	$(LN) ../lib/node/$(PKG_NPM_NAME)/dist/bin-cwd.js $(1)/usr/bin/ts-node-cwd
	$(LN) ../lib/node/$(PKG_NPM_NAME)/dist/bin-transpile.js $(1)/usr/bin/ts-node-transpile-only
	$(INSTALL_DIR) $(1)/usr/lib/node_modules
	$(LN) ../node/$(PKG_NPM_NAME) $(1)/usr/lib/node_modules/$(PKG_NPM_NAME)
	chmod +x $(1)/usr/lib/node/$(PKG_NPM_NAME)/dist/bin.js
	chmod +x $(1)/usr/lib/node/$(PKG_NPM_NAME)/dist/bin-script-deprecated.js
	chmod +x $(1)/usr/lib/node/$(PKG_NPM_NAME)/dist/bin-script.js
	chmod +x $(1)/usr/lib/node/$(PKG_NPM_NAME)/dist/bin-cwd.js
	chmod +x $(1)/usr/lib/node/$(PKG_NPM_NAME)/dist/bin-transpile.js
endef

define Package/stf/postrm
#!/bin/sh
rm /usr/lib/node_modules/stf || true
rm -rf /usr/lib/node/stf || true
endef

$(eval $(call BuildPackage,stf))
