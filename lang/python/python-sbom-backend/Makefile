include $(TOPDIR)/rules.mk

PKG_NAME:=python-sbom-backend
PKG_VERSION:=0.1.2
PKG_RELEASE:=1

PKG_MAINTAINER:=Andy Syam <privasisource@gmail.com>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

PYPI_NAME:=python_sbom_backend
PKG_HASH:=skip

PKG_BUILD_DEPENDS:=python3/host python-build/host python-installer/host python-wheel/host python-flit-core/host
HOST_BUILD_DEPENDS:=python3/host python-build/host python-installer/host python-wheel/host python-flit-core/host

include ../pypi.mk
include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/host-build.mk
include ../python3-package.mk
include ../python3-host-build.mk

define Package/python3-sbom-backend
  SUBMENU:=Python
  SECTION:=lang
  CATEGORY:=Languages
  TITLE:=Add a software bill of materials to wheels built with your existing Python build backend.
  URL:=https://github.com/tox-dev/python-sbom
  DEPENDS:=+python3
endef

define Package/python3-sbom-backend/description
Add a PEP 770 software bill of materials (SBOM) to each wheel. Keep your existing build requirements, add python-sbom-backend and select the matching backend. For example, a project using Hatchling would use this in pyproject.toml.
endef

$(eval $(call HostBuild))
$(eval $(call Py3Package,python3-sbom-backend))
$(eval $(call BuildPackage,python3-sbom-backend))
$(eval $(call BuildPackage,python3-sbom-backend-src))
