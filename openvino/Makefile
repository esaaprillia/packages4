include $(TOPDIR)/rules.mk

PKG_NAME:=openvino
PKG_VERSION:=2026.5.0
PKG_RELEASE:=1

#PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
#PKG_SOURCE_URL:=https://github.com/openvinotoolkit/openvino/archive/v$(PKG_VERSION)
#PKG_HASH:=skip

PKG_SOURCE_URL:=https://github.com/openvinotoolkit/openvino.git
PKG_SOURCE_PROTO:=git
PKG_SOURCE_VERSION:=f36b4c17f38cabca6d928606a1a0c996698fa5eb
PKG_MIRROR_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE

CMAKE_BINARY_SUBDIR := build

PKG_BUILD_DEPENDS:=level-zero nlohmannjson python-pybind11/host flatbuffers/host protobuf/host scons/host python-patchelf/host
PYTHON3_PKG_BUILD:=0

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/python/lang/python/meson/cmake.mk
include $(TOPDIR)/feeds/python/lang/python/python3-package.mk

define Build/Prepare
	$(call Build/Prepare/Default)
	$(LN) $(TOOLCHAIN_DIR)/bin/$(TARGET_AR) $(TOOLCHAIN_DIR)/bin/aarch64-linux-gnu-ar
	$(LN) $(TOOLCHAIN_DIR)/bin/$(TARGET_RANLIB) $(TOOLCHAIN_DIR)/bin/aarch64-linux-gnu-ranlib
	$(SED) 's#/usr/bin/python3#$$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/src/bindings/python/CMakeLists.txt
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/cmake/test_model_zoo.cmake
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/cmake/developer_package/python_requirements.cmake
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/cmake/developer_package/ncc_naming_style/ncc_run.cmake
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/cmake/developer_package/ncc_naming_style/ncc_naming_style.cmake
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/docs/CMakeLists.txt
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/docs/snippets/CMakeLists.txt
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/src/plugins/intel_gpu/src/kernel_selector/CMakeLists.txt
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/src/plugins/intel_gpu/src/graph/impls/ocl_v2/CMakeLists.txt
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/src/plugins/intel_gpu/src/graph/impls/cm/CMakeLists.txt
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/src/plugins/intel_gpu/src/graph/CMakeLists.txt
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/src/frontends/tensorflow/tests/CMakeLists.txt
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/src/frontends/tensorflow/CMakeLists.txt
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/src/frontends/paddle/tests/common.cmake
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/src/frontends/tensorflow_lite/tests/CMakeLists.txt
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/src/frontends/onnx/CMakeLists.txt
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/src/core/template_extension/CMakeLists.txt
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/src/bindings/python/CMakeLists.txt
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/src/bindings/python/wheel/fdupes_check.cmake
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/src/bindings/python/wheel/CMakeLists.txt
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/src/common/conditional_compilation/CMakeLists.txt
endef

define Package/openvino
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=OpenVINO™ is an open source toolkit for optimizing and deploying AI inference
	DEPENDS:=+libstdcpp +onetbb +pugixml +snappy +protobuf
	URL:=https://github.com/openvinotoolkit/openvino
endef

define Package/openvino/description
	Open-source software toolkit for optimizing and deploying deep learning models.
endef

define Package/python3-openvino
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Python
  TITLE:=OpenVINO™ is an open source toolkit for optimizing and deploying AI inference
  URL:=https://github.com/openvinotoolkit/openvino
  #DEPENDS:=+python3-light +python3-numpy +python3-openvino-telemetry +python3-packaging +openvino
  DEPENDS:=+python3-light +openvino
endef

define Package/python3-openvino/description
	It is a preview Python* module which unlocks opportunities for additional performance in multi-threaded and multiprocess Python programs by enabling threading composability between two or more thread-enabled libraries like Numpy, Scipy, Sklearn, Dask, Joblib, and etc.
endef

CMAKE_OPTIONS += \
	-DBUILD_TESTING=OFF \
	-DENABLE_TESTS=OFF \
	-DENABLE_PLUGINS_XML=ON \
	-DENABLE_PYTHON=ON \
	-DENABLE_SAMPLES=OFF \
	-DENABLE_SYSTEM_FLATBUFFERS=ON \
	-DENABLE_SYSTEM_PROTOBUF=ON \
	-DENABLE_SYSTEM_PUGIXML=ON \
	-DENABLE_SYSTEM_SNAPPY=ON \
	-DENABLE_SYSTEM_TBB=ON \
	-DENABLE_TBBBIND_2_5=OFF \
	-DENABLE_SYSTEM_LEVEL_ZERO=ON \
	-DProtobuf_USE_STATIC_LIBS=OFF \
	-DUSE_PROTOBUF_SHARED_LIBS=ON \
	-DProtobuf_PROTOC_EXECUTABLE="$(STAGING_DIR_HOSTPKG)/bin/protoc" \
	-DONNX_CUSTOM_PROTOC_EXECUTABLE="$(STAGING_DIR_HOSTPKG)/bin/protoc" \
	-DCMAKE_FIND_ROOT_PATH="$(CMAKE_FIND_ROOT_PATH);$(CMAKE_HOST_FIND_ROOT_PATH)"

define Build/InstallDev
	$(call Build/InstallDev/cmake,$(1))
	$(SED) 's,/usr/include,$$$${prefix}/include,g' $(1)/usr/lib/pkgconfig/openvino.pc
	$(SED) 's,/usr/lib,$$$${exec_prefix}/lib,g' $(1)/usr/lib/pkgconfig/openvino.pc
endef

define Package/openvino/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/*.so* $(1)/usr/lib/
	$(CP) $(PKG_BUILD_DIR)/bin/$(ARCH)/Release/libopenvino_jax_frontend.so* $(1)/usr/lib/
	$(CP) $(PKG_BUILD_DIR)/bin/$(ARCH)/Release/libopenvino_template_extension.so* $(1)/usr/lib/
	$(INSTALL_DIR) $(1)/usr/lib/openvino
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/openvino/* $(1)/usr/lib/openvino/
	$(CP) $(PKG_BUILD_DIR)/bin/$(ARCH)/Release/libopenvino_template_plugin.so* $(1)/usr/lib/openvino/
	$(RM) $(PKG_INSTALL_DIR)$(PYTHON3_PKG_DIR)/requirements.txt
	$(RM) $(PKG_INSTALL_DIR)$(PYTHON3_PKG_DIR)/openvino/preprocess/torchvision/requirements.txt
endef

$(eval $(call BuildPackage,openvino))
$(eval $(call Py3Package,python3-openvino))
$(eval $(call BuildPackage,python3-openvino))
$(eval $(call BuildPackage,python3-openvino-src))
