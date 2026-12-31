include $(TOPDIR)/rules.mk

PKG_NAME:=onnxsim
PKG_VERSION:=0.9.0
PKG_RELEASE:=1

PKG_SOURCE_URL:=https://github.com/onnxsim/onnxsim.git
PKG_SOURCE_PROTO:=git
PKG_SOURCE_VERSION:=cf8ca1d813858c0134221a551fd462de6479ca52
PKG_MIRROR_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE

CMAKE_BINARY_SUBDIR:=.setuptools-cmake-build

PKG_BUILD_DEPENDS:=python-nanobind/host
PYTHON3_PKG_BUILD:=0

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/python/lang/python/meson/cmake.mk
include $(TOPDIR)/feeds/python/lang/python/python3-package.mk

define Package/python3-onnxsim
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Python
  TITLE:=Simplify your onnx model
  URL:=https://github.com/onnxsim/onnxsim
  DEPENDS:=+python3-light +python3-onnx +python3-onnxruntime
endef

define Package/python3-onnxsim/description
	It is a preview Python* module which unlocks opportunities for additional performance in multi-threaded and multiprocess Python programs by enabling threading composability between two or more thread-enabled libraries like Numpy, Scipy, Sklearn, Dask, Joblib, and etc.
endef

PYTHON3_PKG_SETUP_VARS += CMAKE_ARGS="-DONNXSIM_PYTHON=ON -DONNXSIM_BUILTIN_ORT=OFF -DONNX_OPT_USE_SYSTEM_PROTOBUF=ON -DONNX_BUILD_CUSTOM_PROTOBUF=OFF -DONNX_CUSTOM_PROTOC_EXECUTABLE="$(STAGING_DIR_HOSTPKG)/bin/protoc""

CMAKE_OPTIONS += \
	-DONNXSIM_PYTHON=ON \
	-DONNXSIM_BUILTIN_ORT=OFF \
	-DONNX_OPT_USE_SYSTEM_PROTOBUF=ON \
	-DONNX_BUILD_CUSTOM_PROTOBUF=OFF \
	-DProtobuf_DIR="$(STAGING_DIR)/usr/lib/cmake/protobuf" \
	-DCMAKE_FIND_PACKAGE_PREFER_CONFIG=ON \
	-DONNX_CUSTOM_PROTOC_EXECUTABLE="$(STAGING_DIR_HOSTPKG)/bin/protoc"

define Build/Compile
	$(call Build/Compile/Default)
	$(call Py3Build/Compile)
endef

define Build/Install
	$(call Py3Build/Install)
endef

$(eval $(call Py3Package,python3-onnxsim))
$(eval $(call BuildPackage,python3-onnxsim))
$(eval $(call BuildPackage,python3-onnxsim-src))
