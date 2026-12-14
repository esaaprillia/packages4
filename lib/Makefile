include $(TOPDIR)/rules.mk

PKG_NAME:=python-pyimouapi
PKG_VERSION:=2.0.2
PKG_RELEASE:=1

PKG_MAINTAINER:=Andy Syam <privasisource@gmail.com>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

PYPI_NAME:=pyimouapi
PKG_HASH:=skip

include ../pypi.mk
include $(INCLUDE_DIR)/package.mk
include ../python3-package.mk

define Package/python3-pyimouapi
  SUBMENU:=Python
  SECTION:=lang
  CATEGORY:=Languages
  TITLE:=A package for imou open api
  URL:=https://github.com/Imou-OpenPlatform/Py-Imou-Open-Api
  DEPENDS:=+python3 +python3-aiohttp +python3-cryptography +python3-yaml
endef

define Package/python3-pyimouapi/description
Async Python client for the Imou Open Platform cloud APIs.
endef

$(eval $(call Py3Package,python3-pyimouapi))
$(eval $(call BuildPackage,python3-pyimouapi))
$(eval $(call BuildPackage,python3-pyimouapi-src))
