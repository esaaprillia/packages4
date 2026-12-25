include $(TOPDIR)/rules.mk

PKG_NAME:=onnxruntime
PKG_VERSION:=1.32.0
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/microsoft/onnxruntime/archive/v$(PKG_VERSION)
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

CMAKE_SOURCE_SUBDIR:= cmake

PKG_BUILD_DEPENDS:=python3
PYTHON3_PKG_BUILD:=0

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/nls.mk
include $(TOPDIR)/feeds/python/lang/python/meson/cmake.mk
include $(TOPDIR)/feeds/python/lang/python/python3-package.mk

define Package/onnxruntime
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=ONNX Runtime is a cross-platform inference and training machine-learning accelerator.
	DEPENDS:=+libstdcpp +zlib $(ICONV_DEPENDS)
	URL:=https://onnxruntime.ai/
endef

define Package/onnxruntime/description
	ONNX Runtime inference can enable faster customer experiences and lower costs, supporting models from deep learning frameworks such as PyTorch and TensorFlow/Keras as well as classical machine learning libraries such as scikit-learn, LightGBM, XGBoost, etc. ONNX Runtime is compatible with different hardware, drivers, and operating systems, and provides optimal performance by leveraging hardware accelerators where applicable alongside graph optimizations and transforms.
endef

define Package/python3-onnxruntime
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Python
  TITLE:=onnxruntime (python3 bindings)
  URL:=https://onnxruntime.ai/
  #DEPENDS:=+libstdcpp +re2 +zlib +python3-light +python3-protobuf +python3-ml-dtypes +python3-flatbuffers +python3-numpy +python3-packaging +python3-sympy
  DEPENDS:=+onnxruntime +python3-light
endef

define Package/python3-onnxruntime/description
	ONNX Runtime is a performance-focused scoring engine for Open Neural Network Exchange (ONNX) models.
endef

export CMAKE_POLICY_VERSION_MINIMUM=3.5

TARGET_CFLAGS := $(filter-out -Os -pipe -mcpu=generic,$(TARGET_CFLAGS))
TARGET_CCFLAGS := $(filter-out -Os -pipe -mcpu=generic,$(TARGET_CCFLAGS))
TARGET_CXXFLAGS := $(filter-out -Os -pipe -mcpu=generic,$(TARGET_CXXFLAGS))

TARGET_CFLAGS += -Os -pipe -march=armv8-a -O2 -flto=auto
TARGET_CCFLAGS += -Os -pipe -march=armv8-a -O2 -flto=auto
TARGET_CXXFLAGS += -Os -pipe -march=armv8-a -O2 -Wno-deprecated-declarations -Wno-error=template-id-cdtor -flto=auto -U_FORTIFY_SOURCE

#TARGET_CFLAGS += -O2 -flto=auto
#TARGET_CXXFLAGS += -O2 -Wno-deprecated-declarations -Wno-error=template-id-cdtor -flto=auto -U_FORTIFY_SOURCE
TARGET_LDFLAGS += -Wl,--copy-dt-needed-entries

#define Build/Compile
#	$(call Build/Compile/Default)
#	$(call Py3Build/Compile)
#endef

#define Build/Install
#	$(call Build/Install/Default)
#	$(call Py3Build/Install)
#endef

CMAKE_OPTIONS += \
	-Donnxruntime_BUILD_SHARED_LIB=ON \
	-Donnxruntime_BUILD_UNIT_TESTS=ON \
	-Donnxruntime_ENABLE_PYTHON=OFF \
	-Donnxruntime_USE_NEURAL_SPEED=OFF

define Build/InstallDev
	$(call Build/InstallDev/cmake,$(1))
	$(SED) 's,/usr/include,$$$${prefix}/include,g' $(1)/usr/lib/pkgconfig/libonnxruntime.pc
	$(SED) 's,/usr/lib,$$$${exec_prefix}/lib,g' $(1)/usr/lib/pkgconfig/libonnxruntime.pc
endef

define Package/onnxruntime/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/*.so* $(1)/usr/lib/
endef

$(eval $(call BuildPackage,onnxruntime))
#$(eval $(call Py3Package,python3-onnxruntime))
#$(eval $(call BuildPackage,python3-onnxruntime))
#$(eval $(call BuildPackage,python3-onnxruntime-src))
