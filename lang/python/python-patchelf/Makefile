include $(TOPDIR)/rules.mk

PKG_NAME:=python-patchelf
PKG_VERSION:=0.19.3.0
PKG_RELEASE:=1

PYPI_NAME:=patchelf
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE

HOST_BUILD_DEPENDS:=python3/host python-build/host python-installer/host python-wheel/host python-scikit-build-core/host

include ../pypi.mk
include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/host-build.mk
include ../python3-package.mk
include ../python3-host-build.mk

define Package/python3-patchelf
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Python
  TITLE:=A small utility to modify the dynamic linker and RPATH of ELF executables.
  URL:=https://github.com/mayeut/patchelf-pypi
  DEPENDS:=+python3
endef

define Package/python3-patchelf/description
patchelf is a small utility to modify the dynamic linker and RPATH of ELF executables.
endef

$(eval $(call HostBuild))
$(eval $(call Py3Package,python3-patchelf))
$(eval $(call BuildPackage,python3-patchelf))
$(eval $(call BuildPackage,python3-patchelf-src))
