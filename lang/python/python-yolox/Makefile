include $(TOPDIR)/rules.mk

PKG_NAME:=python-yolox
PKG_VERSION:=0.3.0
PKG_RELEASE:=1

PKG_MAINTAINER:=Andy Syam <privasisource@gmail.com>
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE

#PYPI_NAME:=yolox
#PKG_HASH:=skip

PKG_SOURCE_URL:=https://github.com/Megvii-BaseDetection/YOLOX.git
PKG_SOURCE_PROTO:=git
PKG_SOURCE_VERSION:=6ddff4824372906469a7fae2dc3206c7aa4bbaee
PKG_MIRROR_HASH:=skip

#PKG_BUILD_DEPENDS:=python-cython/host numpy/host

include ../pypi.mk
include $(INCLUDE_DIR)/package.mk
include ../python3-package.mk

define Package/python3-yolox
  SUBMENU:=Python
  SECTION:=lang
  CATEGORY:=Languages
  TITLE:=YOLOX is a high-performance anchor-free YOLO, exceeding yolov3~v5 with MegEngine, ONNX, TensorRT, ncnn, and OpenVINO supported.
  URL:=https://github.com/Megvii-BaseDetection/YOLOX
  DEPENDS:=+python3 +python3-torchvision
endef

define Package/python3-yolox/description
YOLOX is an anchor-free version of YOLO, with a simpler design but better performance! It aims to bridge the gap between research and industrial communities.
endef

$(eval $(call Py3Package,python3-yolox))
$(eval $(call BuildPackage,python3-yolox))
$(eval $(call BuildPackage,python3-yolox-src))
