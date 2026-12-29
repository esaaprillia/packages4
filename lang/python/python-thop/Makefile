include $(TOPDIR)/rules.mk

PKG_NAME:=python-thop
PKG_VERSION:=0.1.4
PKG_RELEASE:=1

PYPI_NAME:=thop
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DEPENDS:=python-setuptools-scm/host

include ../pypi.mk
include $(INCLUDE_DIR)/package.mk
include ../python3-package.mk

define Package/python3-thop
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Python
  TITLE:=Count the MACs / FLOPs of your PyTorch model.
  URL:=https://github.com/Lyken17/pytorch-OpCounter/
  DEPENDS:= \
	+python3-light \
	+python3-torch \
	+python3-numpy
endef

define Package/python3-thop/description
MAC-based operation and parameter estimates for PyTorch models.
endef

$(eval $(call Py3Package,python3-thop))
$(eval $(call BuildPackage,python3-thop))
$(eval $(call BuildPackage,python3-thop-src))
