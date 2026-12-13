include $(TOPDIR)/rules.mk

PKG_NAME:=python-wifi-densepose
PKG_VERSION:=2.0.0
PKG_RELEASE:=1

PKG_MAINTAINER:=Andy Syam <privasisource@gmail.com>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

PYPI_NAME:=wifi_densepose
PKG_HASH:=skip

PKG_BUILD_DEPENDS:=python-maturin/host

include ../pypi.mk
include $(INCLUDE_DIR)/package.mk
include ../python3-package.mk

define Package/python3-wifi-densepose
  SUBMENU:=Python
  SECTION:=lang
  CATEGORY:=Languages
  TITLE:=WiFi CSI sensing for Python: Rust-compiled breathing and heart-rate DSP, pose and keypoint types, and WebSocket/MQTT clients for a RuView sensing-server.
  URL:=https://github.com/ruvnet/RuView
  DEPENDS:=+python3 +python3-websockets +python3-paho-mqtt $(RUST_ARCH_DEPENDS)
endef

define Package/python3-wifi-densepose/description
wifi-densepose is the Python binding for the RuView sensing stack: a Rust core that turns the Channel State Information (CSI) emitted by ordinary WiFi chips into ambient-intelligence signals. The wheel ships compiled DSP for fast offline analysis, plus an opt-in Python client for talking to a live RuView sensing-server over WebSocket or MQTT.
endef

$(eval $(call Py3Package,python3-wifi-densepose))
$(eval $(call BuildPackage,python3-wifi-densepose))
$(eval $(call BuildPackage,python3-wifi-densepose-src))
