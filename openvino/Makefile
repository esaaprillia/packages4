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

PKG_BUILD_DEPENDS:=nlohmannjson python-pybind11/host flatbuffers/host protobuf/host scons/host python-patchelf/host
PYTHON3_PKG_BUILD:=0

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk
include $(TOPDIR)/feeds/python/lang/python/python3-package.mk

define Build/Prepare
	$(call Build/Prepare/Default)
	$(LN) $(TOOLCHAIN_DIR)/bin/$(TARGET_AR) $(TOOLCHAIN_DIR)/bin/aarch64-linux-gnu-ar
	$(LN) $(TOOLCHAIN_DIR)/bin/$(TARGET_RANLIB) $(TOOLCHAIN_DIR)/bin/aarch64-linux-gnu-ranlib
	$(SED) 's#$$$${Python3_EXECUTABLE}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/src/bindings/python/CMakeLists.txt
	$(SED) 's#/usr/bin/python3#$$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/src/bindings/python/CMakeLists.txt
	#$(SED) 's#{sys.executable}#CC="$(TARGET_CC)" CCSHARED="$(FPIC)" CXX="$(TARGET_CXX)" LD="$(TARGET_CC)" LDSHARED="-shared" CPPFLAGS="-I$(PYTHON3_INC_DIR)" _PYTHON_HOST_PLATFORM="$(_PYTHON_HOST_PLATFORM)" _PYTHON_SYSCONFIGDATA_NAME="_sysconfigdata_$(ABIFLAGS)_$(MACHDEP)_$(MULTIARCH)" PYTHONPATH="$(PYTHON3PATH)" PYTHONDONTWRITEBYTECODE=1 $$$${Python3_EXECUTABLE}#g' $(PKG_BUILD_DIR)/setup.py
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
  DEPENDS:=+python3-light
endef

define Package/python3-openvino/description
	It is a preview Python* module which unlocks opportunities for additional performance in multi-threaded and multiprocess Python programs by enabling threading composability between two or more thread-enabled libraries like Numpy, Scipy, Sklearn, Dask, Joblib, and etc.
endef

PYTHON3_PKG_SETUP_VARS += OPENVINO_BINARY_DIR="$(CMAKE_BINARY_DIR)" WHEEL_VERSION="$(PKG_VERSION)" PY_PACKAGES_DIR="$(PKG_INSTALL_DIR)$(PYTHON3_PKG_DIR)" SKIP_RPATH="1" TBB_LIBS_DIR="$(STAGING_DIR)/usr" PUGIXML_LIBS_DIR="$(STAGING_DIR)/usr" CMAKE_ARGS="-DCMAKE_SYSTEM_NAME=Linux  -DCMAKE_SYSTEM_VERSION=1  -DCMAKE_SYSTEM_PROCESSOR=$(ARCH)  -DCMAKE_BUILD_TYPE=$(if $(CONFIG_DEBUG),Debug,Release)  -DCMAKE_C_FLAGS_RELEASE="-DNDEBUG"  -DCMAKE_CXX_FLAGS_RELEASE="-DNDEBUG"  -DCMAKE_C_COMPILER_LAUNCHER="$(CMAKE_C_COMPILER_LAUNCHER)"  -DCMAKE_C_COMPILER="$(CMAKE_C_COMPILER)"  -DCMAKE_CXX_COMPILER_LAUNCHER="$(CMAKE_CXX_COMPILER_LAUNCHER)"  -DCMAKE_CXX_COMPILER="$(CMAKE_CXX_COMPILER)"  -DCMAKE_ASM_COMPILER_LAUNCHER="$(CMAKE_C_COMPILER_LAUNCHER)"  -DCMAKE_ASM_COMPILER="$(CMAKE_C_COMPILER)"  -DCMAKE_EXE_LINKER_FLAGS:STRING="$(TARGET_LDFLAGS)"  -DCMAKE_MODULE_LINKER_FLAGS:STRING="$(TARGET_LDFLAGS) $(CMAKE_SHARED_LDFLAGS)"  -DCMAKE_SHARED_LINKER_FLAGS:STRING="$(TARGET_LDFLAGS) $(CMAKE_SHARED_LDFLAGS)"  -DCMAKE_AR="$(CMAKE_AR)"  -DCMAKE_NM="$(CMAKE_NM)"  -DCMAKE_RANLIB="$(CMAKE_RANLIB)"  -DCMAKE_FIND_ROOT_PATH="$(CMAKE_FIND_ROOT_PATH)"  -DCMAKE_FIND_ROOT_PATH_MODE_PROGRAM=NEVER  -DCMAKE_FIND_ROOT_PATH_MODE_LIBRARY=ONLY  -DCMAKE_FIND_ROOT_PATH_MODE_INCLUDE=ONLY  -DCMAKE_STRIP=:  -DCMAKE_INSTALL_PREFIX=/usr  -DDL_LIBRARY=$(STAGING_DIR)  -DCMAKE_PREFIX_PATH=$(STAGING_DIR)  -DCMAKE_SKIP_RPATH=TRUE   -DCMAKE_EXPORT_PACKAGE_REGISTRY=FALSE  -DCMAKE_EXPORT_NO_PACKAGE_REGISTRY=TRUE  -DCMAKE_FIND_USE_PACKAGE_REGISTRY=FALSE  -DCMAKE_FIND_PACKAGE_NO_PACKAGE_REGISTRY=TRUE  -DCMAKE_FIND_USE_SYSTEM_PACKAGE_REGISTRY=FALSE  -DCMAKE_FIND_PACKAGE_NO_SYSTEM_PACKAGE_REGISTRY=TRUE -DPython3_INCLUDE_DIRS="$(PYTHON3_INC_DIR)" -DPython3_LIBRARIES="$(shell $(STAGING_DIR)/host/bin/python$(PYTHON3_VERSION)-config --ldflags) -lpython$(PYTHON3_VERSION)""

CMAKE_OPTIONS += \
	-DBUILD_TESTING=OFF \
	-DENABLE_TESTS=OFF \
	-DENABLE_PLUGINS_XML=ON \
	-DENABLE_PYTHON=OFF \
	-DENABLE_SAMPLES=OFF \
	-DENABLE_SYSTEM_FLATBUFFERS=ON \
	-DENABLE_SYSTEM_PROTOBUF=ON \
	-DENABLE_SYSTEM_PUGIXML=ON \
	-DENABLE_SYSTEM_SNAPPY=ON \
	-DENABLE_SYSTEM_TBB=ON \
	-DENABLE_TBBBIND_2_5=OFF \
	-DENABLE_JS=OFF \
	-DProtobuf_USE_STATIC_LIBS=OFF \
	-DUSE_PROTOBUF_SHARED_LIBS=ON \
	-DProtobuf_PROTOC_EXECUTABLE="$(STAGING_DIR_HOSTPKG)/bin/protoc" \
	-DONNX_CUSTOM_PROTOC_EXECUTABLE="$(STAGING_DIR_HOSTPKG)/bin/protoc" \
	-DCMAKE_FIND_ROOT_PATH="$(CMAKE_FIND_ROOT_PATH);$(CMAKE_HOST_FIND_ROOT_PATH)"

define Build/Compile
	$(call Build/Compile/Default)
	$(call Py3Build/Compile)
	$(call Py3Build/Install)
endef

define Build/InstallDev
	$(call Build/InstallDev/cmake,$(1))
	$(SED) 's,/usr/include,$$$${prefix}/include,g' $(1)/usr/lib/pkgconfig/openvino.pc
	$(SED) 's,/usr/lib,$$$${exec_prefix}/lib,g' $(1)/usr/lib/pkgconfig/openvino.pc
endef

define Package/openvino/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/*.so* $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/openvino $(1)/usr/lib/
endef

$(eval $(call BuildPackage,openvino))
$(eval $(call Py3Package,python3-openvino))
$(eval $(call BuildPackage,python3-openvino))
$(eval $(call BuildPackage,python3-openvino-src))
