PORTNAME=	wayfaraway
DISTVERSION=	0.3.3
CATEGORIES=	x11-wm net

MAINTAINER=	sigsegv@radiotube.org
COMMENT=	Headless Wayland desktop served over RDP
WWW=		https://github.com/leakingmemory/wayfaraway

# FreeRDP (Apache 2.0) is built into the binary: net/freerdp3 has no
# server library.
LICENSE=		MIT APACHE20
LICENSE_COMB=		multi
LICENSE_FILE_MIT=	${WRKSRC}/license.txt
LICENSE_FILE_APACHE20=	${WRKSRC_freerdp}/LICENSE

BUILD_DEPENDS=	evdev-proto>0:devel/evdev-proto
LIB_DEPENDS=	libwlroots-0.20.so:x11-toolkits/wlroots020 \
		libepoll-shim.so:devel/libepoll-shim \
		libwayland-server.so:graphics/wayland \
		libxkbcommon.so:x11/libxkbcommon \
		libpixman-1.so:x11/pixman
# The lock screen and desktop draw their text with "Sans"; a headless
# machine may have no fonts at all.
RUN_DEPENDS=	dejavu>0:x11-fonts/dejavu

USES=		cmake compiler:c++20-lang gnome pkgconfig ssl
USE_GITHUB=	yes
GH_ACCOUNT=	leakingmemory
GH_TUPLE=	FreeRDP:FreeRDP:3.34.2:freerdp
USE_GNOME=	cairo pango librsvg2
USE_RC_SUBR=	wayfaraway

# Ports install under PREFIX; OpenPAM also reads /usr/local/etc/pam.d.
CMAKE_ARGS=	-DWAYFARAWAY_PAM_DIR=${PREFIX}/etc/pam.d \
		-DWAYFARAWAY_FREERDP_SOURCE_DIR=${WRKSRC_freerdp}
# The lock screen checks passwords through the setuid helper
# libexec/wayfaraway-chkpwd: on FreeBSD only root can read the hashes.
CMAKE_ON=	WAYFARAWAY_BUNDLED_FREERDP WAYFARAWAY_CHKPWD
CMAKE_OFF=	WAYFARAWAY_RC WAYFARAWAY_SYSTEMD WAYFARAWAY_OPENRC \
		WAYFARAWAY_RUNIT WAYFARAWAY_S6 WAYFARAWAY_DINIT \
		WAYFARAWAY_TESTS

OPTIONS_DEFINE=		PIPEWIRE XWAYLAND
OPTIONS_DEFAULT=	PIPEWIRE XWAYLAND
PIPEWIRE_DESC=		Remote audio and microphone through PipeWire
PIPEWIRE_LIB_DEPENDS=	libpipewire-0.3.so:multimedia/pipewire
PIPEWIRE_CMAKE_BOOL=	WAYFARAWAY_AUDIO
XWAYLAND_DESC=		Run X11 applications through Xwayland
# Only the xcb headers are used: wlroots links the libraries.
XWAYLAND_BUILD_DEPENDS=	xcb-util-wm>0:x11/xcb-util-wm
XWAYLAND_RUN_DEPENDS=	Xwayland:x11-servers/xwayland
XWAYLAND_USES=		xorg
XWAYLAND_USE=		XORG=xcb
XWAYLAND_CMAKE_BOOL=	WAYFARAWAY_XWAYLAND

.include <bsd.port.options.mk>

# inotify is in libc from FreeBSD 15.
.if ${OSVERSION} < 1500000
LIB_DEPENDS+=	libinotify.so:devel/libinotify
.endif

post-install:
	${MV} ${STAGEDIR}${PREFIX}/etc/pam.d/wayfaraway \
		${STAGEDIR}${PREFIX}/etc/pam.d/wayfaraway.sample

.include <bsd.port.mk>
