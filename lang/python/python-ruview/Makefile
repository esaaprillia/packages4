include $(TOPDIR)/rules.mk

PKG_NAME:=python-ruview
PKG_VERSION:=2.0.0
PKG_RELEASE:=1

PYPI_NAME:=ruview
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

include ../pypi.mk
include $(INCLUDE_DIR)/package.mk
include ../python3-package.mk

define Package/python3-ruview
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Python
  TITLE:=Ambient intelligence from WiFi CSI.
  URL:=https://github.com/ruvnet/RuView
  DEPENDS:= \
	+python3-light \
	+python3-wifi-densepose
endef

define Package/python3-ruview/description
Ambient intelligence from WiFi CSI. Detect human presence, count people, read breathing and heart rate, and estimate skeletal pose — using only the WiFi signal already in your home
endef

$(eval $(call Py3Package,python3-ruview))
$(eval $(call BuildPackage,python3-ruview))
$(eval $(call BuildPackage,python3-ruview-src))
