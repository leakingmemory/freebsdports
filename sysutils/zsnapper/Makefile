PORTNAME=	zsnapper
DISTVERSION=	0.1.0
CATEGORIES=	sysutils

MAINTAINER=	sigsegv@radiotube.org
COMMENT=	Daily backups of ZFS snapshots as compressed tarballs
WWW=		https://github.com/leakingmemory/zsnapper

LICENSE=	MIT
LICENSE_FILE=	${WRKSRC}/license.txt

BUILD_DEPENDS=	nlohmann-json>0:devel/nlohmann-json
# Everything else it runs (zfs, tar, ssh, mv, chown) is in the base system.
RUN_DEPENDS=	rsync:net/rsync

USES=		cmake compiler:c++23-lang
USE_GITHUB=	yes
GH_ACCOUNT=	leakingmemory
USE_RC_SUBR=	zsnapper

SUB_FILES=	pkg-message

# CMakeLists.txt has no install rules.
do-install:
	${INSTALL_PROGRAM} ${BUILD_WRKSRC}/zsnapper ${STAGEDIR}${PREFIX}/sbin
	${INSTALL_DATA} ${FILESDIR}/zsnapper.json.sample ${STAGEDIR}${PREFIX}/etc
	${INSTALL_DATA} ${FILESDIR}/newsyslog.conf.sample \
		${STAGEDIR}${PREFIX}/etc/newsyslog.conf.d/zsnapper.conf.sample

.include <bsd.port.mk>
