include $(TOPDIR)/rules.mk

PKG_NAME:=python-meteorjson
PKG_VERSION:=3.13.0
PKG_RELEASE:=1

PYPI_NAME:=meteorjson
PKG_HASH:=skip

PKG_MAINTAINER:=PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=Apache-2.0 MIT MPL-2.0
PKG_LICENSE_FILES:=LICENSE-APACHE LICENSE-MIT LICENSE-MPL-2.0

PKG_BUILD_DEPENDS:=python-maturin/host

include ../pypi.mk
include $(INCLUDE_DIR)/package.mk
include ../python3-package.mk

define Package/python3-meteorjson
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Python
  TITLE:=A fast Python JSON library
  URL:=https://github.com/trailofbits/meteorjson
  DEPENDS:= \
	+python3-light \
	$(RUST_ARCH_DEPENDS)
endef

define Package/python3-meteorjson/description
This is a temporary fork to help during the migration. Trail of Bits commits to a six-months maintance window, stopping May 31st 2027.
endef

$(eval $(call Py3Package,python3-meteorjson))
$(eval $(call BuildPackage,python3-meteorjson))
$(eval $(call BuildPackage,python3-meteorjson-src))
