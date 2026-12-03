### kubler/nodejs-gcc:20261130

Built: Thu  3 Dec 01:25:23 CET 2026
Image Size: 762MB

#### Installed
Package | USE Flags
--------|----------
app-admin/perl-cleaner-2.31-r3 | `-pkgcore`
app-alternatives/bzip2-1 | `reference -lbzip2 -pbzip2 (-split-usr)`
app-alternatives/gpg-1-r3 | `nls reference ssl -freepg -sequoia`
app-arch/bzip2-1.0.8-r5 | `-static -static-libs -verify-sig`
app-arch/libarchive-3.8.11 | `acl bzip2 e2fsprogs iconv lzma xattr zstd -blake2 -expat -lz4 -lzo -nettle -static-libs -test -verify-sig`
app-arch/xz-utils-5.8.4 | `extra-filters nls -doc -pgo -static-libs -verify-sig`
app-arch/zstd-1.6.0 | `lzma zlib -lz4 -static-libs -test -verify-sig`
app-crypt/gnupg-2.5.24-r2 | `alternatives bzip2 nls readline smartcard ssl tofu -doc -ldap (-selinux) -test -tools -tpm -usb -user-socket (-verify-sig) -wks-server`
app-crypt/gpgme-2.3.1 | `-common-lisp -static-libs -test -verify-sig`
app-crypt/libb2-0.98.1-r3 | `openmp -native-cflags -static-libs`
app-crypt/pinentry-1.3.3 | `ncurses -`
app-i18n/gnulib-l10n-20241231 | ``
app-misc/mime-types-2.1.54 | `-nginx`
app-portage/portage-utils-0.97.1 | `openmp qmanifest -static`
app-shells/bash-5.3_p20-r1 | `net nls (readline) -afs -bashlogger -examples -mem-scramble -pgo -plugins -verify-sig`
dev-build/autoconf-2.73-r2 | `-verify-sig`
dev-build/autoconf-wrapper-20260320 | ``
dev-build/automake-1.19 | `-test -verify-sig`
dev-build/automake-wrapper-20260920 | ``
dev-build/make-4.4.1-r102 | `nls -doc -guile -static -test -verify-sig`
dev-lang/perl-5.44.0 | `-berkdb -doc -gdbm -minimal`
dev-lang/python-3.14.10_p1 | `ensurepip readline sqlite ssl -bluetooth -build -debug -examples -gdbm -libedit -ncurses -pgo -tail-call-interp -test -tk -valgrind -verify-sig`
dev-lang/python-exec-2.4.10 | `(native-symlinks) -test`
dev-lang/python-exec-conf-2.4.6 | ` `
dev-libs/elfutils-0.196-r2 | `bzip2 debuginfod libarchive lzma nls threads utils -libpfm -stackprof -static-libs -test -valgrind -verify-sig -zstd`
dev-libs/expat-2.11.0 | `unicode -examples -static-libs -test`
dev-libs/gmp-6.3.0-r2 | `asm cpudetection cxx -doc -pic -static-libs -verify-sig`
dev-libs/json-c-0.19-r3 | `threads -static-libs -test`
dev-libs/leancrypto-1.8.0 | `asm -test -tools -verify-sig`
dev-libs/libassuan-3.0.0-r1 | `-verify-sig`
dev-libs/libffi-3.8.0 | `exec-static-trampoline -debug -pax-kernel -static-libs -test`
dev-libs/libgcrypt-1.12.4 | `asm getentropy -doc -static-libs (-verify-sig)`
dev-libs/libgpg-error-1.61 | `nls -common-lisp -static-libs -test (-verify-sig)`
dev-libs/libksba-1.8.1 | `-static-libs (-verify-sig)`
dev-libs/libpcre2-10.49 | `bzip2 jit pcre16 pcre32 readline unicode zlib -libedit -static-libs -valgrind -verify-sig`
dev-libs/libtasn1-4.21.0 | `-static-libs -verify-sig`
dev-libs/libxml2-2.15.4 | `readline -doc -icu -python -static-libs -test`
dev-libs/mpc-1.4.1 | `-static-libs -verify-sig`
dev-libs/mpdecimal-4.0.1 | `-cxx -test`
dev-libs/mpfr-4.2.2 | `-static-libs -verify-sig`
dev-libs/nettle-3.10.2 | `asm gmp -doc -static-libs -verify-sig`
dev-libs/npth-1.8 | `-test -verify-sig`
dev-python/ensurepip-pip-26.2.1-r1 | `(test-rust) -test`
dev-python/gentoo-common-1 | ``
net-libs/gnutls-3.8.13 | `cxx idn nls openssl post-quantum tls-heartbeat zlib -brotli -dane -doc -examples -pkcs11 -sslv2 -sslv3 -static-libs -systemtap -test (-test-full) -tools -verify-sig -zstd`
net-libs/libmicrohttpd-1.0.1-r1 | `epoll eventfd ssl thread-names -debug -static-libs -test -verify-sig`
net-libs/libpsl-0.21.5 | `idn -icu -static-libs -test`
net-misc/curl-8.23.0-r1 | `adns alt-svc ftp hsts http2 http3 httpsrr imap openssl pop3 psl quic smtp ssl tftp websockets -brotli -debug (-ech) -gnutls -gopher -idn -kerberos -ldap -mbedtls (-rustls) -sasl-scram -ssh -static-libs -telnet -test -verify-sig -zstd`
perl-core/File-Temp-0.231.200 | `-test`
sys-apps/acl-2.4.0-r2 | `nls -static-libs -verify-sig`
sys-apps/attr-2.6.0 | `nls -debug -static-libs -verify-sig`
sys-apps/gentoo-functions-1.7.7 | `-test`
sys-apps/util-linux-2.42.3 | `cramfs hardlink nls readline suid (unicode) -audit -build -caps -cryptsetup -fdformat -kill -logger -magic -ncurses -pam -python (-rtas) (-selinux) -slang -static-libs -su -systemd -test -tty-helpers -udev -uuidd -verify-sig`
sys-devel/binutils-2.47 | `(cet) debuginfod nls plugins zstd -doc -gprofng -hardened -multitarget -pgo -static-libs -test -vanilla -verify-sig -xxhash`
sys-devel/binutils-config-5.6 | `(native-symlinks)`
sys-devel/gcc-16.2.1_p20260926 | `cet (cxx) (default-stack-clash-protection) (default-znow) fortran nls openmp (pie) sanitize ssp zstd -ada -algol68 -cobol (-custom-cflags) -d -debug -doc (-fixed-point) -go -graphite -hardened (-ieee-long-double) -jit -libgdiagnostics (-libssp) -lto -modula2 (-multilib) -objc -objc`
sys-devel/gcc-config-2.12.2 | `(cc-wrappers) (native-symlinks)`
sys-devel/gettext-0.23.2 | `acl cxx nls openmp xattr -doc -emacs -git -java -ncurses -static-libs -verify-sig`
sys-devel/gnuconfig-20260517 | ``
sys-devel/m4-1.4.21 | `nls -examples -verify-sig`
sys-kernel/linux-headers-6.18 | `-headers-only`
#### Inherited
Package | USE Flags
--------|----------
**FROM kubler/nodejs** |
app-arch/brotli-1.2.1 | `-debug -python -test`
dev-cpp/ada-4.0.0 | ``
dev-cpp/simdutf-9.3.3 | `-doc -test`
dev-db/sqlite-3.53.4 | `readline -debug -doc -icu -secure-delete -static-libs -tcl -test -test-full -tools`
dev-libs/icu-78.3 | `-debug -doc -examples -static-libs -test -verify-sig`
dev-libs/libuv-1.52.1 | `-verify-sig`
dev-libs/simdjson-5.0.3 | `all-impls -nan -test -tools`
net-dns/c-ares-1.34.9 | `-static-libs -test -verify-sig`
net-libs/http-parser-2.9.4-r2 | ``
net-libs/nghttp2-1.70.0 | `-debug -hpack-tools -systemd -test -utils -verify-sig -xml`
net-libs/nghttp3-1.18.0 | `-verify-sig`
net-libs/ngtcp2-1.25.0 | `openssl ssl -gnutls -verify-sig`
net-libs/nodejs-26.13.1-r1 | `icu inspector npm snapshot ssl system-ssl -debug -doc (-lto) -pax-kernel -system-icu -temporal -test`
sys-apps/yarn-1.22.22 | ``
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
- [ ] Headers
- [ ] Static Libs

#### Included
- [x] Headers from kubler/glibc
- [x] Static Libs from kubler/glibc
