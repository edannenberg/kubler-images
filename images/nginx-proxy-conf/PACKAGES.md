### kubler/nginx-proxy-conf:20261130

Built: Thu  3 Dec 00:16:32 CET 2026
Image Size: 13.2MB

#### Installed
Package | USE Flags
--------|----------
app-containers/docker-gen-0.18.0 | ``
#### Inherited
Package | USE Flags
--------|----------
**FROM kubler/musl** |
sys-libs/musl-1.2.6-r3 | `-crypt -headers-only (-split-usr) -verify-sig`
**FROM kubler/busybox** |
sys-apps/busybox-1.36.1-r5 | `make-symlinks static -debug -livecd -math -mdev -pam -savedconfig (-selinux) -sep-usr -syslog`
#### Purged
- [x] Headers
- [x] Static Libs
