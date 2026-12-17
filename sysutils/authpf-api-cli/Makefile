PORTNAME=	authpf-api-cli
DISTVERSIONPREFIX=	v
DISTVERSION=	0.3.2
CATEGORIES=	sysutils

MAINTAINER=	bofh@scd-systems.net
COMMENT=	Command-line client for the AuthPF-API REST server
WWW=		https://github.com/scd-systems/authpf-api-cli

LICENSE=	BSD3CLAUSE
LICENSE_FILE=	${WRKSRC}/LICENSE

USES=		go:1.27+,modules

GO_MODULE=	github.com/scd-systems/authpf-api-cli
GO_LDFLAGS+=	-X main.Version=${DISTVERSIONPREFIX}${DISTVERSION}

PLIST_FILES=	bin/${PORTNAME} \
		share/man/man1/authpf-api-cli.1.gz

post-install:
	${INSTALL_MAN} ${WRKSRC}/manpages/authpf-api-cli.1 ${STAGEDIR}${PREFIX}/share/man/man1/

.include <bsd.port.mk>
