include $(TOPDIR)/rules.mk

PKG_NAME:=bubblewrap
PKG_VERSION:=0.13.1
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.xz
PKG_SOURCE_URL:=https://github.com/containers/bubblewrap/releases/download/v$(PKG_VERSION)
PKG_HASH:=skip

PKG_MAINTAINER:=Daniel Golle <daniel@makrotopia.org>
PKG_LICENSE:=LGPL-2.1
PKG_LICENSE_FILES:=COPYING COPYING.LIB LICENSE

HOST_BUILD_DEPENDS:=libpcap/host

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/host-build.mk
include $(INCLUDE_DIR)/meson.mk

MESON_ARGS += \
	-Dman=disabled \
	-Dtests=false

MESON_HOST_ARGS += \
	-Dman=disabled \
	-Dtests=false

define Package/bubblewrap
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=Low-level unprivileged sandboxing tool used by Flatpak and similar projects
  URL:=https://github.com/containers/bubblewrap
  DEPENDS:=+libpcap
endef

define Package/bubblewrap/description
Many container runtime tools like systemd-nspawn, docker, etc. focus on providing infrastructure for system administrators and orchestration tools (e.g. Kubernetes) to run containers.
endef

define Package/bubblewrap/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(CP) $(PKG_INSTALL_DIR)/usr/bin/bwrap $(1)/usr/bin/
endef

$(eval $(call HostBuild))
$(eval $(call BuildPackage,bubblewrap))
