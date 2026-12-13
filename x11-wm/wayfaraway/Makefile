PORTNAME=       wayfaraway
DISTVERSION=    0.1.2
CATEGORIES=     x11-wm net

MAINTAINER=     sigsegv@radiotube.org
COMMENT=        Headless Wayland desktop served over RDP
WWW=            https://github.com/leakingmemory/wayfaraway

LICENSE=        MIT
LICENSE_FILE=   ${WRKSRC}/license.txt

BUILD_DEPENDS=  evdev-proto>0:devel/evdev-proto
LIB_DEPENDS=    libwlroots-0.20.so:x11-toolkits/wlroots020 \
                libwayland-server.so:graphics/wayland \
                libxkbcommon.so:x11/libxkbcommon \
                libpixman-1.so:x11/pixman \
                libfreerdp3.so:net/freerdp3 \
                libfreerdp-server3.so:net/freerdp3 \
                libwinpr3.so:net/freerdp3

USES=           cmake compiler:c++20-lang gnome pkgconfig ssl
USE_GITHUB=     yes
GH_ACCOUNT=     leakingmemory
USE_GNOME=      cairo pango librsvg2
USE_RC_SUBR=    wayfaraway

# Ports install under PREFIX; OpenPAM also reads /usr/local/etc/pam.d.
CMAKE_ARGS=     -DWAYFARAWAY_PAM_DIR=${PREFIX}/etc/pam.d
CMAKE_OFF=      WAYFARAWAY_RC WAYFARAWAY_SYSTEMD WAYFARAWAY_OPENRC \
                WAYFARAWAY_RUNIT WAYFARAWAY_S6 WAYFARAWAY_DINIT

OPTIONS_DEFINE=         PIPEWIRE
OPTIONS_DEFAULT=        PIPEWIRE
PIPEWIRE_DESC=          Remote audio and microphone through PipeWire
PIPEWIRE_LIB_DEPENDS=   libpipewire-0.3.so:multimedia/pipewire
PIPEWIRE_CMAKE_BOOL=    WAYFARAWAY_AUDIO

post-install:
	${MV} ${STAGEDIR}${PREFIX}/etc/pam.d/wayfaraway \
	        ${STAGEDIR}${PREFIX}/etc/pam.d/wayfaraway.sample

.include <bsd.port.mk>
