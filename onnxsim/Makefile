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

CMAKE_BINARY_SUBDIR := build

PKG_BUILD_DEPENDS:=python-nanobind/host
PYTHON3_PKG_BUILD:=0

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/python/lang/python/meson/cmake.mk
include $(TOPDIR)/feeds/python/lang/python/python3-package.mk

define Package/onnxsim
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=Simplify your onnx model
	DEPENDS:=+libstdcpp +onnxruntime
	URL:=https://github.com/onnxsim/onnxsim
endef

define Package/onnxsim/description
	Open-source software toolkit for optimizing and deploying deep learning models.
endef

define Package/python3-onnxsim
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Python
  TITLE:=Simplify your onnx model
  URL:=https://github.com/onnxsim/onnxsim
  DEPENDS:=+python3-light +python3-onnx
endef

define Package/python3-onnxsim/description
	It is a preview Python* module which unlocks opportunities for additional performance in multi-threaded and multiprocess Python programs by enabling threading composability between two or more thread-enabled libraries like Numpy, Scipy, Sklearn, Dask, Joblib, and etc.
endef

CMAKE_OPTIONS += \
	-DONNXSIM_PYTHON=ON \
	-DONNXSIM_BUILTIN_ORT=OFF \
	-DONNX_OPT_USE_SYSTEM_PROTOBUF=ON \
	-DProtobuf_ROOT="$(STAGING_DIR)/usr/lib/cmake/protobuf" \
	-DProtobuf_INCLUDE_DIR="$(STAGING_DIR)/usr/include" \
	-DProtobuf_LIBRARIES="$(STAGING_DIR)/usr/lib/libprotobuf.so" \
	-DProtobuf_LITE_LIBRARY="$(STAGING_DIR)/usr/lib/libprotobuf-lite.so" \
	-DONNX_USE_PROTOBUF_SHARED_LIBS=ON \
	-DONNXSIM_ORT_HOME="$(STAGING_DIR)/usr" \
	-DONNXRUNTIME_LIB_DIR="$(STAGING_DIR)/usr/lib" \
	-DONNXRUNTIME_INCLUDE_DIR="$(STAGING_DIR)/usr/include/onnxruntime" \
	-DProtobuf_DIR="$(STAGING_DIR)/usr/lib/cmake/protobuf" \
	-DProtobuf_PROTOC_EXECUTABLE="$(STAGING_DIR_HOSTPKG)/bin/protoc" \
	-DONNX_BUILD_CUSTOM_PROTOBUF=OFF -DCMAKE_FIND_PACKAGE_PREFER_CONFIG=ON \
	-DONNX_CUSTOM_PROTOC_EXECUTABLE="$(STAGING_DIR_HOSTPKG)/bin/protoc"

define Build/InstallDev
	$(call Build/InstallDev/cmake,$(1))
	#$(SED) 's,/usr/include,$$$${prefix}/include,g' $(1)/usr/lib/pkgconfig/openvino.pc
	#$(SED) 's,/usr/lib,$$$${exec_prefix}/lib,g' $(1)/usr/lib/pkgconfig/openvino.pc
endef

define Package/onnxsim/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/*.so* $(1)/usr/lib/
endef

$(eval $(call BuildPackage,onnxsim))
$(eval $(call Py3Package,python3-onnxsim))
$(eval $(call BuildPackage,python3-onnxsim))
$(eval $(call BuildPackage,python3-onnxsim-src))
