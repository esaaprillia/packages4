include $(TOPDIR)/rules.mk

PKG_NAME:=texinfo
PKG_VERSION:=7.3
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://ftp.gnu.org/gnu/texinfo/
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=GPL-3.0-or-later
PKG_LICENSE_FILES:=COPYING

#PKG_BUILD_DEPENDS:=vala/host
HOST_BUILD_DEPENDS:=ncurses/host perl/host
#PKG_FIXUP:=autoreconf
PKG_INSTALL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/nls.mk
include $(INCLUDE_DIR)/host-build.mk
include $(TOPDIR)/feeds/python/lang/perl/perlver.mk

define Package/texinfo
	SECTION:=net
	CATEGORY:=Network
	TITLE:=Texinfo is the official documentation format of the GNU project.
	DEPENDS:=+libncurses +perl
	URL:=https://www.gnu.org/software/texinfo/
endef

define Package/texinfo/description
	Texinfo uses a single source file to produce output in a number of formats, both online and printed (HTML, PDF, DVI, Info, DocBook, LaTeX, EPUB 3).
endef

CONFIGURE_ARGS += \
	--prefix=/usr \
	--sysconfdir=/etc \
	--mandir=/usr/share/man

define Build/Configure
	$(call Build/Configure/Default,,,tta)
	$(call Build/Configure/Default)
endef

define Build/Compile
	$(call Build/Compile/Default,,,tta)
	$(call Build/Compile/Default)
endef

PERL_SITELIB:=/usr/lib/perl$(PERL_MAJOR)/$(PERL_VERSION2)

CONFIGURE_VARS += \
	PERL="$(STAGING_DIR_HOSTPKG)/usr/bin/perl$(PERL_VERSION)" \
	PERL_EXT_CFLAGS="-D_LARGEFILE_SOURCE $(if $(CONFIG_USE_MUSL),-D_LARGEFILE64_SOURCE) -D_FILE_OFFSET_BITS=64 -D_REENTRANT -D_GNU_SOURCE -I$(STAGING_DIR)$(PERL_SITELIB)/CORE" \
	PERL_EXT_LDFLAGS="-Wl,-rpath,$(PERL_SITELIB)/CORE -L$(STAGING_DIR)$(PERL_SITELIB)/CORE -lperl" \
	PERL_EXT_CC="$(GNU_TARGET_NAME)-gcc"

HOST_CONFIGURE_VARS += \
	PERL="$(STAGING_DIR_HOSTPKG)/usr/bin/perl$(PERL_VERSION)" \

define Package/texinfo/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(CP) $(PKG_INSTALL_DIR)/usr/bin/* $(1)/usr/bin/
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/texi2any $(1)/usr/lib/
	$(INSTALL_DIR) $(1)/usr/share
	$(CP) $(PKG_INSTALL_DIR)/usr/share/* $(1)/usr/share/
endef

$(eval $(call HostBuild))
$(eval $(call BuildPackage,texinfo))
