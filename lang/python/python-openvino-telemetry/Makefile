include $(TOPDIR)/rules.mk

PKG_NAME:=python-openvino-telemetry
PKG_VERSION:=2026.5.1
PKG_RELEASE:=1

PYPI_NAME:=openvino_telemetry
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE

HOST_BUILD_DEPENDS:=python3/host python-build/host python-installer/host python-wheel/host

include ../pypi.mk
include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/host-build.mk
include ../python3-package.mk
include ../python3-host-build.mk

define Package/python3-openvino-telemetry
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Python
  TITLE:=OpenVINO™ Telemetry package for sending statistics with user's consent, used in combination with other OpenVINO™ packages.
  URL:=https://github.com/openvinotoolkit/telemetry
  DEPENDS:=+python3
endef

define Package/python3-openvino-telemetry/description
A Python 3 library used by OpenVINO™ toolkit components to send anonymous usage telemetry to Google Analytics, subject to the user's consent.
endef

$(eval $(call HostBuild))
$(eval $(call Py3Package,python3-openvino-telemetry))
$(eval $(call BuildPackage,python3-openvino-telemetry))
$(eval $(call BuildPackage,python3-openvino-telemetry-src))
