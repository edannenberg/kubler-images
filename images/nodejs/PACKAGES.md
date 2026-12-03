### kubler/nodejs:20261130

Built: Thu  3 Dec 01:21:20 CET 2026
Image Size: 209MB

#### Installed
Package | USE Flags
--------|----------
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
#### Inherited
Package | USE Flags
--------|----------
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
