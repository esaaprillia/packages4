include $(TOPDIR)/rules.mk

PKG_NAME:=python-opt-einsum
PKG_VERSION:=3.4.0
PKG_RELEASE:=1

PYPI_NAME:=opt_einsum
PKG_HASH:=skip

PKG_MAINTAINER:=PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DEPENDS:=python-hatchling/host python-hatch-fancy-pypi-readme/host python-hatch-vcs/host

include ../pypi.mk
include $(INCLUDE_DIR)/package.mk
include ../python3-package.mk

define Package/python3-opt-einsum
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Python
  TITLE:=Path optimization of einsum functions.
  URL:=https://github.com/dgasmith/opt_einsum
  DEPENDS:= \
	+python3-light
endef

define Package/python3-opt-einsum/description
Optimized einsum can significantly reduce the overall execution time of einsum-like expressions (e.g., np.einsum, dask.array.einsum, pytorch.einsum, tensorflow.einsum, ) by optimizing the expression's contraction order and dispatching many operations to canonical BLAS, cuBLAS, or other specialized routines.
endef

$(eval $(call Py3Package,python3-opt-einsum))
$(eval $(call BuildPackage,python3-opt-einsum))
$(eval $(call BuildPackage,python3-opt-einsum-src))
