### kubler/plantuml:20261130

Built: Thu  3 Dec 02:15:57 CET 2026
Image Size: 425MB

#### Installed
Package | USE Flags
--------|----------
app-arch/libarchive-3.8.11 | `acl bzip2 e2fsprogs iconv lzma xattr zstd -blake2 -expat -lz4 -lzo -nettle -static-libs -test -verify-sig`
dev-db/sqlite-3.53.4 | `readline -debug -doc -icu -secure-delete -static-libs -tcl -test -test-full -tools`
dev-libs/elfutils-0.196-r2 | `bzip2 debuginfod libarchive lzma nls threads utils -libpfm -stackprof -static-libs -test -valgrind -verify-sig -zstd`
dev-libs/glib-2.88.4-r1 | `elf introspection mime xattr -dbus -debug -doc (-selinux) -static-libs -sysprof -systemtap -test -utils`
dev-libs/gmp-6.3.0-r2 | `asm cpudetection cxx -doc -pic -static-libs -verify-sig`
dev-libs/json-c-0.19-r3 | `threads -static-libs -test`
dev-libs/leancrypto-1.8.0 | `asm -test -tools -verify-sig`
dev-libs/libltdl-2.5.4 | `-static-libs`
dev-libs/libxml2-2.15.4 | `readline -doc -icu -python -static-libs -test`
dev-libs/nettle-3.10.2 | `asm gmp -doc -static-libs -verify-sig`
media-gfx/graphviz-15.1.0 | `nls -`
media-libs/fontconfig-2.18.3 | `nls -doc -test`
media-libs/freetype-2.15.0 | `adobe-cff bzip2 cleartype-hinting png -`
media-libs/gd-2.3.3-r4 | `fontconfig jpeg png truetype zlib -avif -heif -static-libs -test -tiff -webp -xpm`
media-libs/libjpeg-turbo-3.1.4.1 | `-java -static-libs -test -verify-sig`
net-libs/gnutls-3.8.13 | `cxx idn nls openssl post-quantum tls-heartbeat zlib -brotli -dane -doc -examples -pkcs11 -sslv2 -sslv3 -static-libs -systemtap -test (-test-full) -tools -verify-sig -zstd`
net-libs/libmicrohttpd-1.0.1-r1 | `epoll eventfd ssl thread-names -debug -static-libs -test -verify-sig`
x11-misc/shared-mime-info-2.5.1 | `-test`
*manual install*: plantuml-server-v1.2026.8 | https://github.com/plantuml/plantuml-server
#### Inherited
Package | USE Flags
--------|----------
**FROM kubler/tomcat** |
acct-group/tomcat-0-r2 | ``
acct-user/tomcat-0-r2 | ``
dev-java/ant-1.10.18 | `-antlr -bcel -bsf -commonslogging -commonsnet -doc -imageio -jai -jakartamail -javamail -jdepend -jmf -jsch -junit -junit4 -junitlauncher -log4j -oro -regexp -resolver -source -swing -test -testutil -verify-sig -xalan -xz`
dev-java/asm-9.11.1 | `-doc -source -test`
dev-java/bcel-6.11.0 | `-doc -source -test -verify-sig`
dev-java/bnd-annotation-7.4.0 | `-doc -source`
dev-java/brotli-dec-0.1.2-r1 | `-doc -source`
dev-java/commons-codec-1.21.0 | `-doc -source -test -verify-sig`
dev-java/commons-compress-1.28.0 | `-doc -source -test -verify-sig`
dev-java/commons-io-2.21.0 | `-doc -source -test -verify-sig`
dev-java/commons-lang-3.20.0-r1 | `-doc -source -test -verify-sig`
dev-java/eclipse-ecj-4.41 | `-doc -source`
dev-java/eclipse-osgi-4.31 | `-doc -source`
dev-java/jakarta-activation-api-1.2.2-r1 | `-doc -source`
dev-java/jakartaee-migration-1.0.13 | `-doc -source -test -verify-sig`
dev-java/jakarta-servlet-api-4.0.4 | `-doc -source`
dev-java/jakarta-xml-soap-api-1.4.2-r3 | `-doc -source -test`
dev-java/jax-rpc-api-1.1.4 | `-doc -source`
dev-java/osgi-annotation-8.1.0 | `-doc -source`
dev-java/tomcat-native-2.0.16-r2 | `-doc -source -static-libs -test -verify-sig`
dev-java/wsdl4j-1.6.3-r1 | `-doc -source`
dev-java/xz-java-1.12 | `-doc -examples -source -verify-sig`
dev-java/zstd-jni-1.5.7.6 | `-doc -source`
dev-libs/apr-1.7.6-r1 | `urandom -doc -old-kernel (-selinux) -static-libs -valgrind`
www-servers/tomcat-11.0.29-r1 | `-doc -extra-webapps -source -test -verify-sig`
**FROM kubler/jre-openjdk** |
app-crypt/p11-kit-0.26.5 | `libffi nls -gtk-doc -systemd -test -verify-sig`
app-eselect/eselect-java-0.5.1 | ``
dev-java/java-config-2.3.4 | `compat -test`
dev-java/openjdk-jre-bin-25.0.5.1_p2 | `headless-awt -alsa -cups (-selinux)`
dev-libs/expat-2.11.0 | `unicode -examples -static-libs -test`
dev-libs/libffi-3.8.0 | `exec-static-trampoline -debug -pax-kernel -static-libs -test`
dev-libs/libpcre2-10.49 | `bzip2 jit pcre16 pcre32 readline unicode zlib -libedit -static-libs -valgrind -verify-sig`
dev-libs/libtasn1-4.21.0 | `-static-libs -verify-sig`
media-fonts/liberation-fonts-2.1.5 | `-`
media-libs/fontconfig-2.18.3 | `nls -doc -test`
media-libs/freetype-2.15.0 | `adobe-cff bzip2 cleartype-hinting png -`
media-libs/libpng-1.6.59-r1 | `-apng -static-libs -test`
net-libs/libnet-1.3-r1 | `-man -static-libs -test`
sys-apps/baselayout-java-0.1.0-r3 | ``
sys-apps/util-linux-2.42.3 | `cramfs hardlink nls readline suid (unicode) -audit -build -caps -cryptsetup -fdformat -kill -logger -magic -ncurses -pam -python (-rtas) (-selinux) -slang -static-libs -su -systemd -test -tty-helpers -udev -uuidd -verify-sig`
**FROM kubler/bash** |
app-admin/eselect-1.4.32 | `-doc -emacs -vim-syntax`
app-alternatives/bzip2-1 | `reference -lbzip2 -pbzip2 (-split-usr)`
app-arch/bzip2-1.0.8-r5 | `-static -static-libs -verify-sig`
app-arch/xz-utils-5.8.4 | `extra-filters nls -doc -pgo -static-libs -verify-sig`
app-arch/zstd-1.6.0 | `lzma zlib -lz4 -static-libs -test -verify-sig`
app-portage/portage-utils-0.97.1 | `-openmp -qmanifest -static`
app-shells/bash-5.3_p20-r1 | `net nls (readline) -afs -bashlogger -examples -mem-scramble -pgo -plugins -verify-sig`
net-dns/c-ares-1.34.9 | `-static-libs -test -verify-sig`
net-libs/libpsl-0.21.5 | `idn -icu -static-libs -test`
net-libs/nghttp2-1.70.0 | `-debug -hpack-tools -systemd -test -utils -verify-sig -xml`
net-libs/nghttp3-1.18.0 | `-verify-sig`
net-libs/ngtcp2-1.25.0 | `openssl ssl -gnutls -verify-sig`
net-misc/curl-8.23.0-r1 | `adns alt-svc ftp hsts http2 http3 httpsrr imap openssl pop3 psl quic smtp ssl tftp websockets -brotli -debug (-ech) -gnutls -gopher -idn -kerberos -ldap -mbedtls (-rustls) -sasl-scram -ssh -static-libs -telnet -test -verify-sig -zstd`
sys-apps/acl-2.4.0-r2 | `nls -static-libs -verify-sig`
sys-apps/attr-2.6.0 | `nls -debug -static-libs -verify-sig`
sys-apps/coreutils-9.12 | `acl nls openssl xattr -caps -gmp -hostname -kill -multicall (-selinux) (-split-usr) -static -test -test-full -vanilla -verify-sig`
sys-apps/file-5.48 | `bzip2 seccomp zlib -lzip -lzma -python -static-libs -verify-sig -zstd`
sys-apps/sed-4.10-r1 | `acl nls xattr (-selinux) -static -test-full -verify-sig`
sys-libs/libseccomp-2.6.1 | `-debug -python -static-libs -test -verify-sig`
sys-libs/ncurses-6.5_p20251220 | `cxx minimal (tinfo) -ada -debug -doc -gpm -profile (-split-usr) (-stack-realign) -static-libs -test -trace -verify-sig`
sys-libs/readline-8.3_p6 | `(unicode) -static-libs -utils -verify-sig`
sys-libs/zlib-1.4 | `-minizip -static-libs -verify-sig`
**FROM kubler/openssl** |
app-misc/ca-certificates-20260816.3.131.1-r1 | `-cacert`
dev-libs/openssl-3.5.9 | `asm quic -fips -ktls -rfc3779 -sctp -static-libs -test -tls-compression -vanilla -verify-sig -weak-ssl-ciphers`
**FROM kubler/s6** |
app-admin/entr-5.8 | `-test`
dev-lang/execline-2.9.9.1 | ``
dev-libs/skalibs-2.15.0.0 | ``
sys-apps/s6-2.15.0.0 | `execline`
**FROM kubler/glibc** |
dev-libs/libunistring-1.4.2 | `-doc -static-libs`
net-dns/libidn2-2.3.8 | `nls -static-libs -verify-sig`
sys-libs/glibc-2.43-r4 | `cet multiarch ssp (static-libs) -audit -caps (-clang) -compile-locales (-custom-cflags) -doc -gd -hash-sysv-compat -headers-only (-multilib) -multilib-bootstrap -nscd -perl -profile (-selinux) -sframe (-stack-realign) -suid -systemd -systemtap -test (-vanilla) -verify-sig`
sys-libs/libxcrypt-4.5.2-r1 | `(compat) (system) (-headers-only) -static-libs -test`
sys-libs/timezone-data-2026f | `nls -leaps-timezone -verify-sig -zic-slim`
**FROM kubler/busybox** |
#### Purged
- [x] Headers
- [x] Static Libs
