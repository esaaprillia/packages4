include $(TOPDIR)/rules.mk

PKG_NAME:=python-meteorjson-orjson
PKG_VERSION:=0.1.0
PKG_RELEASE:=1

PYPI_NAME:=meteorjson_orjson
PKG_HASH:=skip

PKG_MAINTAINER:=PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=MPL-2.0
PKG_LICENSE_FILES:=

PKG_BUILD_DEPENDS:=python-uv-build/host

include ../pypi.mk
include $(INCLUDE_DIR)/package.mk
include ../python3-package.mk

define Package/python3-meteorjson-orjson
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Python
  TITLE:=Opt-in orjson import compatibility for meteorjson
  URL:=https://github.com/trailofbits/meteorjson
  DEPENDS:= \
	+python3-light \
	+python3-meteorjson
endef

define Package/python3-meteorjson-orjson/description
Opt-in orjson import compatibility for meteorjson
endef

$(eval $(call Py3Package,python3-meteorjson-orjson))
$(eval $(call BuildPackage,python3-meteorjson-orjson))
$(eval $(call BuildPackage,python3-meteorjson-orjson-src))
