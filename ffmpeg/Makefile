include $(TOPDIR)/rules.mk

PKG_NAME:=ffmpeg
PKG_VERSION:=9.1
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://ffmpeg.org/releases/
PKG_HASH:=skip

PKG_MAINTAINER:=Esa Aprilia Salsabila <esaapriliasalsabila@gmail.com>
PKG_LICENSE:=GPL-2.0 GPL-3.0 LGPL-2.1 LGPL-3.0
PKG_LICENSE_FILES:=COPYING.GPLv2 COPYING.GPLv3 COPYING.LGPLv2.1 COPYING.LGPLv3

PKG_BUILD_PARALLEL:=1
PKG_BUILD_DEPENDS:=ladspa

include $(INCLUDE_DIR)/package.mk

define Package/ffmpeg
	SECTION:=multimedia
	CATEGORY:=Multimedia
	TITLE:=(program ffmpeg)
	URL:=https://ffmpeg.org/
	DEPENDS:= \
	+libavcodec \
	+libavdevice \
	+libavfilter \
	+libavformat \
	+libavutil \
	+libswresample \
	+libswscale
endef

define Package/ffmpeg/description
Complete and free Internet live audio and video broadcasting solution for Linux/Unix (program ffmpeg)
endef

define Package/ffprobe
	SECTION:=multimedia
	CATEGORY:=Multimedia
	TITLE:=(cli media identifier)
	URL:=https://ffmpeg.org/
	DEPENDS:= \
	+libavcodec \
	+libavdevice \
	+libavfilter \
	+libavformat \
	+libavutil \
	+libswresample \
	+libswscale
endef

define Package/ffprobe/description
Complete and free Internet live audio and video broadcasting solution for Linux/Unix (cli media identifier)
endef

define Package/ffplay
	SECTION:=multimedia
	CATEGORY:=Multimedia
	TITLE:=(example media player)
	URL:=https://ffmpeg.org/
	DEPENDS:= \
	+libavcodec \
	+libavdevice \
	+libavfilter \
	+libavformat \
	+libavutil \
	+libswresample \
	+libswscale
endef

define Package/ffplay/description
Complete and free Internet live audio and video broadcasting solution for Linux/Unix (example media player)
endef

define Package/libavcodec
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=(libavcodec library)
	URL:=https://ffmpeg.org/
	DEPENDS:= \
	+libaom \
	+dav1d \
	+fdk-aac \
	+gsm \
	+libjxl \
	+lame-lib \
	+libopus \
	+openjpeg \
	+rav1e \
	+shine \
	+snappy \
	+speex \
	+svt-av1 \
	+twolame \
	+liblzma \
	+libswresample \
	+libtheora \
	+libvorbis \
	+libvpx \
	+libwebp \
	+libx264 \
	+libx265 \
	+xvidcore
endef

define Package/libavcodec/description
Complete and free Internet live audio and video broadcasting solution for Linux/Unix (libavcodec library)
endef

define Package/libavdevice
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=(libavdevice library)
	URL:=https://ffmpeg.org/
	DEPENDS:= \
	+alsa-lib \
	+libavfilter \
	+libavc1394 \
	+libdc1394 \
	+libiec61883 \
	+pulseaudio-daemon-avahi \
	+sndio \
	+libv4l
endef

define Package/libavdevice/description
Complete and free Internet live audio and video broadcasting solution for Linux/Unix (libavdevice library)
endef

define Package/libavfilter
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=(libavfilter library)
	URL:=https://ffmpeg.org/
	DEPENDS:= \
	+libass \
	+libavformat \
	+libbs2b \
	+fontconfig \
	+libfreetype \
	+fribidi \
	+harfbuzz \
	+lilv \
	+libplacebo \
	+libswscale \
	+vidstab \
	+zimg
endef

define Package/libavfilter/description
Complete and free Internet live audio and video broadcasting solution for Linux/Unix (libavfilter library)
endef

define Package/libavformat
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=(libavformat library)
	URL:=https://ffmpeg.org/
	DEPENDS:= \
	+libavcodec \
	+libbluray \
	+libbz2 \
	+libcurl \
	+libdvdnav \
	+libdvdread \
	+libopenmpt \
	+librist \
	+srt \
	+libssh \
	+libxml2 \
	+libzmq-nc
endef

define Package/libavformat/description
Complete and free Internet live audio and video broadcasting solution for Linux/Unix (libavformat library)
endef

define Package/libavutil
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=(libavutil library)
	URL:=https://ffmpeg.org/
	DEPENDS:= \
	+libdrm \
	+libopenssl \
	+libx11 \
	+libva \
	+libvdpau \
	+libvpl \
	+zlib
endef

define Package/libavutil/description
Complete and free Internet live audio and video broadcasting solution for Linux/Unix (libavutil library)
endef

define Package/libswresample
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=(libswresample library)
	URL:=https://ffmpeg.org/
	DEPENDS:= \
	+libavutil \
	+soxr
endef

define Package/libswresample/description
Complete and free Internet live audio and video broadcasting solution for Linux/Unix (libswresample library)
endef

define Package/libswscale
	SECTION:=libs
	CATEGORY:=Libraries
	TITLE:=(libswscale library)
	URL:=https://ffmpeg.org/
	DEPENDS:= \
	+libavutil
endef

define Package/libswscale/description
Complete and free Internet live audio and video broadcasting solution for Linux/Unix (libswscale library)
endef

TARGET_LDFLAGS += -lssp -Wl,-rpath-link=$(STAGING_DIR)/usr/lib/pulseaudio

CONFIGURE_ARGS = \
	--enable-cross-compile \
	--cross-prefix="$(TARGET_CROSS)" \
	--arch="$(ARCH)" \
	--target-os=linux \
	--ld="$(TARGET_CC)" \
	--pkg-config="pkg-config" \
	--prefix=/usr \
	--enable-shared \
	--enable-static \
	--disable-debug \
	--disable-doc \
	--disable-stripping \
	--enable-alsa \
	--enable-gpl \
	--enable-ladspa \
	--enable-lcms2 \
	--enable-libaom \
	--enable-libass \
	--enable-libbluray \
	--enable-libbs2b \
	--enable-libdav1d \
	--enable-libdc1394 \
	--enable-libdrm \
	--enable-libdvdnav \
	--enable-libdvdread \
	--enable-libfdk-aac \
	--enable-libfontconfig \
	--enable-libfreetype \
	--enable-libfribidi \
	--enable-libgsm \
	--enable-libiec61883 \
	--enable-libharfbuzz \
	--enable-libjxl \
	--enable-libmp3lame \
	--enable-libopenjpeg \
	--enable-libopenmpt \
	--enable-libopus \
	--enable-libplacebo \
	--enable-libpulse \
	--enable-librav1e \
	--enable-librist \
	--enable-libshine \
	--enable-libsnappy \
	--enable-libsoxr \
	--enable-libspeex \
	--enable-libsrt \
	--enable-libssh \
	--enable-libsvtav1 \
	--enable-libtheora \
	--enable-libtwolame \
	--enable-libv4l2 \
	--enable-libvidstab \
	--enable-libvorbis \
	--enable-libvpl \
	--enable-libvpx \
	--enable-libwebp \
	--enable-libx264 \
	--enable-libx265 \
	--enable-libxcb \
	--enable-libxml2 \
	--enable-libxvid \
	--enable-libzimg \
	--enable-libzmq \
	--enable-lto \
	--enable-lv2 \
	--enable-nonfree \
	--enable-openssl \
	--enable-pic \
	--enable-pthreads \
	--enable-sndio \
	--enable-vaapi \
	--enable-vdpau \
	--enable-version3 \
	--enable-vulkan

define Build/Compile
	+$(MAKE) $(PKG_JOBS) -C $(PKG_BUILD_DIR) \
		DESTDIR="$(PKG_INSTALL_DIR)" \
		all install
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include 
	$(CP) $(PKG_INSTALL_DIR)/usr/include/* $(1)/usr/include/
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/{*.so*,*.a} $(1)/usr/lib/
	$(INSTALL_DIR) $(1)/usr/lib/pkgconfig
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/libav*.pc $(1)/usr/lib/pkgconfig/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/libsw*.pc $(1)/usr/lib/pkgconfig/
	$(SED) 's,/usr/include,$$$${prefix}/include,g' $(1)/usr/lib/pkgconfig/libav*.pc
	$(SED) 's,/usr/lib,$$$${exec_prefix}/lib,g' $(1)/usr/lib/pkgconfig/libav*.pc
	$(SED) 's,/usr/include,$$$${prefix}/include,g' $(1)/usr/lib/pkgconfig/libsw*.pc
	$(SED) 's,/usr/lib,$$$${exec_prefix}/lib,g' $(1)/usr/lib/pkgconfig/libsw*.pc
endef

define Package/ffmpeg/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(CP) $(PKG_INSTALL_DIR)/usr/bin/ffmpeg $(1)/usr/bin/
endef

define Package/ffprobe/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(CP) $(PKG_INSTALL_DIR)/usr/bin/ffprobe $(1)/usr/bin/
endef

define Package/ffplay/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(CP) $(PKG_INSTALL_DIR)/usr/bin/ffplay $(1)/usr/bin/
endef

define Package/libavcodec/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libavcodec.so.* $(1)/usr/lib/
endef

define Package/libavdevice/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libavdevice.so.* $(1)/usr/lib/
endef

define Package/libavfilter/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libavfilter.so.* $(1)/usr/lib/
endef

define Package/libavformat/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libavformat.so.* $(1)/usr/lib/
endef

define Package/libavutil/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libavutil.so.* $(1)/usr/lib/
endef

define Package/libswresample/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libswresample.so.* $(1)/usr/lib/
endef

define Package/libswscale/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libswscale.so.* $(1)/usr/lib/
endef

$(eval $(call BuildPackage,ffmpeg))
$(eval $(call BuildPackage,ffprobe))
#$(eval $(call BuildPackage,ffplay))
$(eval $(call BuildPackage,libavcodec))
$(eval $(call BuildPackage,libavdevice))
$(eval $(call BuildPackage,libavfilter))
$(eval $(call BuildPackage,libavformat))
$(eval $(call BuildPackage,libavutil))
$(eval $(call BuildPackage,libswresample))
$(eval $(call BuildPackage,libswscale))
