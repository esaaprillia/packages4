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

PKG_BUILD_DEPENDS:=python-pybind11/host flatbuffers/host
PYTHON3_PKG_BUILD:=0

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/python/lang/python/meson/cmake.mk
include $(TOPDIR)/feeds/python/lang/python/python3-package.mk

define Build/Prepare
	$(call Build/Prepare/Default)
	sed -i 's#$$$${Python3_EXECUTABLE}#$(PYTHON3_VARS) $(STAGING_DIR_HOSTPKG)/bin/$(PYTHON3)#g' $(PKG_BUILD_DIR)/src/bindings/python/CMakeLists.txt
	sed -i 's#/usr/bin/python3#$(PYTHON3_VARS) $(STAGING_DIR_HOSTPKG)/bin/$(PYTHON3)#g' $(PKG_BUILD_DIR)/src/bindings/python/CMakeLists.txt
endef

define Package/openvino
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=OpenVINO™ is an open source toolkit for optimizing and deploying AI inference
	DEPENDS:=+libstdcpp +onetbb +pugixml +snappy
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
  DEPENDS:=+python3-light +python3-numpy +python3-openvino-telemetry +python3-packaging +openvino
endef

define Package/python3-openvino/description
	It is a preview Python* module which unlocks opportunities for additional performance in multi-threaded and multiprocess Python programs by enabling threading composability between two or more thread-enabled libraries like Numpy, Scipy, Sklearn, Dask, Joblib, and etc.
endef

CMAKE_OPTIONS += \
	-DBUILD_TESTING:BOOL='OFF' \
	-DENABLE_PLUGINS_XML:BOOL='ON' \
	-DENABLE_PYTHON:BOOL='ON' \
	-DENABLE_SAMPLES:BOOL='OFF' \
	-DENABLE_SYSTEM_FLATBUFFERS:BOOL='ON' \
	-DENABLE_SYSTEM_PROTOBUF:BOOL='OFF' \
	-DENABLE_SYSTEM_PUGIXML:BOOL='ON' \
	-DENABLE_SYSTEM_SNAPPY:BOOL='ON' \
	-DENABLE_SYSTEM_TBB:BOOL='ON' \
	-DENABLE_TBBBIND_2_5:BOOL='OFF' \
	-Wno-author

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
