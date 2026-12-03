### kubler/riemann-dash:20261130

Built: Thu  3 Dec 02:31:26 CET 2026
Image Size: 642MB

#### Installed
Package | USE Flags
--------|----------
dev-libs/libxslt-1.1.45-r1 | `crypt -debug -debugger -examples -python -static-libs`
sys-libs/zlib-1.4 | `-minizip -static-libs -verify-sig`
*gem install*: riemann-client riemann-tools riemann-dash | https://github.com/aphyr/riemann
#### Inherited
Package | USE Flags
--------|----------
**FROM kubler/ruby-gcc** |
app-alternatives/gpg-1-r3 | `nls reference ssl -freepg -sequoia`
app-crypt/gnupg-2.5.24-r2 | `alternatives bzip2 nls readline smartcard ssl tofu -doc -ldap (-selinux) -test -tools -tpm -usb -user-socket (-verify-sig) -wks-server`
app-crypt/pinentry-1.3.3 | `ncurses -`
app-eselect/eselect-ruby-20241225 | ``
dev-lang/ruby-3.3.14 | `ssl -berkdb -debug -doc -examples -gdbm -gmp (-jemalloc) -jit -socks5 (-static-libs) -systemtap -tk -valgrind -xemacs`
dev-libs/expat-2.11.0 | `unicode -examples -static-libs -test`
dev-libs/libassuan-3.0.0-r1 | `-verify-sig`
dev-libs/libffi-3.8.0 | `exec-static-trampoline -debug -pax-kernel -static-libs -test`
dev-libs/libgcrypt-1.12.4 | `asm getentropy -doc -static-libs (-verify-sig)`
dev-libs/libgpg-error-1.61 | `nls -common-lisp -static-libs -test (-verify-sig)`
dev-libs/libksba-1.8.1 | `-static-libs (-verify-sig)`
dev-libs/libpcre2-10.49 | `bzip2 jit pcre16 pcre32 readline unicode zlib -libedit -static-libs -valgrind -verify-sig`
dev-libs/libyaml-0.2.5 | `-doc -static-libs -test`
dev-libs/npth-1.8 | `-test -verify-sig`
dev-ruby/bundler-4.0.4 | `-doc -test`
dev-ruby/date-3.5.1 | `-test`
dev-ruby/debug-1.11.0 | `-doc -test`
dev-ruby/did_you_mean-2.0.0 | `-doc -test`
dev-ruby/erb-6.0.6 | `-doc -test`
dev-ruby/forwardable-1.4.0 | `-doc -test`
dev-ruby/io-console-0.8.2 | `-doc -test`
dev-ruby/irb-1.16.0 | `-test`
dev-ruby/json-2.19.4 | `-doc -test`
dev-ruby/logger-1.7.0 | `-doc -test`
dev-ruby/matrix-0.4.2 | `-doc -test`
dev-ruby/minitest-5.27.0 | `-doc -test`
dev-ruby/net-ftp-0.3.8 | `-doc -test`
dev-ruby/net-imap-0.5.15 | `-doc -test`
dev-ruby/net-pop-0.1.2 | `-doc -test`
dev-ruby/net-protocol-0.2.2 | `-doc -test`
dev-ruby/net-smtp-0.5.1 | `-doc -test`
dev-ruby/pkg-config-1.6.5 | `-doc -test`
dev-ruby/power_assert-3.0.1 | `-doc -test`
dev-ruby/pp-0.6.3-r1 | `-doc -test`
dev-ruby/prettyprint-0.2.0 | `-doc -test`
dev-ruby/prime-0.1.4 | `-doc -test`
dev-ruby/prism-1.9.0 | `-test`
dev-ruby/psych-5.2.6 | `-doc -test`
dev-ruby/racc-1.8.1 | `-doc -test`
dev-ruby/rake-13.3.1 | `-doc -test`
dev-ruby/rbs-3.10.2 | `-doc -test`
dev-ruby/rdoc-7.1.0 | `-doc -test`
dev-ruby/reline-0.6.3 | `-test`
dev-ruby/rexml-3.4.4 | `-test`
dev-ruby/rss-0.3.2 | `-doc -test`
dev-ruby/rubygems-3.6.9 | `-server -test`
dev-ruby/singleton-0.3.0 | `-doc -test`
dev-ruby/stringio-3.2.0 | `-doc -test`
dev-ruby/strscan-3.1.7 | `-test`
dev-ruby/test-unit-3.7.7 | `-doc -test`
dev-ruby/time-0.4.2 | `-doc -test`
dev-ruby/timeout-0.6.0 | `-doc -test`
dev-ruby/tsort-0.2.0-r1 | `-doc -test`
dev-ruby/typeprof-0.31.1 | `-test`
dev-util/pkgconf-3.0.7 | `(native-symlinks)`
dev-vcs/git-2.56.1 | `curl gpg iconv nls pcre rust safe-directory webdav -cgi -cvs -debug -doc -highlight -keyring -perforce -perl (-selinux) -subversion -test -tk -xinetd`
**FROM kubler/gcc** |
app-admin/perl-cleaner-2.31-r3 | `-pkgcore`
app-arch/libarchive-3.8.11 | `acl bzip2 e2fsprogs iconv lzma xattr zstd -blake2 -expat -lz4 -lzo -nettle -static-libs -test -verify-sig`
app-i18n/gnulib-l10n-20241231 | ``
dev-build/autoconf-2.73-r2 | `-verify-sig`
dev-build/autoconf-wrapper-20260320 | ``
dev-build/automake-1.19 | `-test -verify-sig`
dev-build/automake-wrapper-20260920 | ``
dev-build/make-4.4.1-r102 | `nls -doc -guile -static -test -verify-sig`
dev-db/sqlite-3.53.4 | `readline -debug -doc -icu -secure-delete -static-libs -tcl -test -test-full -tools`
dev-lang/perl-5.44.0 | `-berkdb -doc -gdbm -minimal`
dev-libs/elfutils-0.196-r2 | `bzip2 debuginfod libarchive lzma nls threads utils -libpfm -stackprof -static-libs -test -valgrind -verify-sig -zstd`
dev-libs/gmp-6.3.0-r2 | `asm cpudetection cxx -doc -pic -static-libs -verify-sig`
dev-libs/json-c-0.19-r3 | `threads -static-libs -test`
dev-libs/leancrypto-1.8.0 | `asm -test -tools -verify-sig`
dev-libs/libtasn1-4.21.0 | `-static-libs -verify-sig`
dev-libs/libxml2-2.15.4 | `readline -doc -icu -python -static-libs -test`
dev-libs/mpc-1.4.1 | `-static-libs -verify-sig`
dev-libs/mpfr-4.2.2 | `-static-libs -verify-sig`
dev-libs/nettle-3.10.2 | `asm gmp -doc -static-libs -verify-sig`
net-libs/gnutls-3.8.13 | `cxx idn nls openssl post-quantum tls-heartbeat zlib -brotli -dane -doc -examples -pkcs11 -sslv2 -sslv3 -static-libs -systemtap -test (-test-full) -tools -verify-sig -zstd`
net-libs/libmicrohttpd-1.0.1-r1 | `epoll eventfd ssl thread-names -debug -static-libs -test -verify-sig`
perl-core/File-Temp-0.231.200 | `-test`
sys-apps/gentoo-functions-1.7.7 | `-test`
sys-devel/binutils-2.47 | `(cet) debuginfod nls plugins zstd -doc -gprofng -hardened -multitarget -pgo -static-libs -test -vanilla -verify-sig -xxhash`
sys-devel/binutils-config-5.6 | `(native-symlinks)`
sys-devel/gcc-16.2.1_p20260926 | `cet (cxx) (default-stack-clash-protection) (default-znow) fortran nls openmp (pie) sanitize ssp zstd -ada -algol68 -cobol (-custom-cflags) -d -debug -doc (-fixed-point) -go -graphite -hardened (-ieee-long-double) -jit -libgdiagnostics (-libssp) -lto -modula2 (-multilib) -objc -objc`
sys-devel/gcc-config-2.12.2 | `(cc-wrappers) (native-symlinks)`
sys-devel/gettext-0.23.2 | `acl cxx nls openmp xattr -doc -emacs -git -java -ncurses -static-libs -verify-sig`
sys-devel/gnuconfig-20260517 | ``
sys-devel/m4-1.4.21 | `nls -examples -verify-sig`
sys-kernel/linux-headers-6.18 | `-headers-only`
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
- [ ] Headers
- [x] Static Libs

#### Included
- [x] Headers from kubler/glibc
- [x] Static Libs from kubler/glibc
