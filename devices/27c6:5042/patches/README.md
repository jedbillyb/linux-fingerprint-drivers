# Patches for Goodix 27c6:5042

Not copied here. They live in
[mbeps/fedora-fingerprint-drivers](https://github.com/mbeps/fedora-fingerprint-drivers)
(checked at commit `c2fd1b0`) and apply in this order to the libfprint
`v1.94.100` release tarball:

1. `patches/00-shared-matcher/0001-shared-small-area-matcher.patch` - moves
   the small-area keypoint matcher into `fpi-small-area-match.h`.
2. `patches/01-goodix5042/0001-goodix5042-driver.patch` - the `goodix5042`
   driver from MR [!681](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/681).
3. `patches/01-goodix5042/0002-use-shared-small-area-matcher.patch` -
   switches the driver to the shared matcher and drops its duplicate
   `goodix5042-match*.c` sources.

`./scripts/build-rpm.sh --target goodix5042` in that repo applies them for you.
For a plain build, use the MR !681 branch instead (see [../README.md](../README.md)).
