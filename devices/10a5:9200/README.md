# FPC1022 (FPC Disum, USB)

**Status: WIP (unmerged upstream MR)**

Device ID(s): `10a5:9200`

This is a driver that has been submitted to the **official libfprint project**
but is **not merged yet**, so it is not in any released libfprint. Tracked here so
people with this sensor can find and build the work in progress.

## Upstream merge request

- libfprint MR !570: https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/570
- Author: Sergey Subbotin (@ssubbotin)


## What it does

New driver for FPC Disum USB sensors based on the FPC1022 sensor module.

## How to use it

The code lives in the merge request, not in this repo. To try it, check out the
MR's source branch of libfprint and build from source (see
[docs/BUILD.md](../../docs/BUILD.md) for the shared build, install, PAM and
troubleshooting steps), or follow any instructions in the MR discussion.

```sh
# fetch the MR branch into a libfprint checkout, e.g.
git fetch https://gitlab.freedesktop.org/libfprint/libfprint.git \
  merge-requests/570/head:mr-570
git checkout mr-570
```

## Packaged fork (easier route)

[gotenksIN/libfprint-fpc-disum](https://github.com/gotenksIN/libfprint-fpc-disum)
carries the !570 driver (`libfprint/drivers/fpc1022/`, still credited to Sergey
Subbotin) plus hardening and Debian/Arch packaging. The repo was archived on
2026-11-29 and its released `.deb` targets Ubuntu 26.04, so on Ubuntu 24.04 /
Linux Mint 22 build the package locally from the fork's own `packaging/debian`:

```sh
git clone https://github.com/gotenksIN/libfprint-fpc-disum.git
cd libfprint-fpc-disum && git checkout 5df00b3
cp -a packaging/debian debian
dpkg-buildpackage -us -uc -b
sudo apt install ../libfprint-fpc1022_1.94.100_amd64.deb
sudo apt-mark hold libfprint-fpc1022
```

Build deps are listed in `packaging/debian/control` (all available on noble,
including `libopencv-dev` 4.6 for SIGFM). The package `Provides`/`Replaces`
`libfprint-2-2`, so the distro `fprintd` keeps working; apt's
"fprintd depends on libfprint-2-2" warning during the swap is expected.
Rollback is in the fork's `packaging/ROLLBACK.md`. PAM, enrolling and
troubleshooting: [docs/BUILD.md](../../docs/BUILD.md).

Notes:

- The driver only *reads* the sensor's sealed TLS key (`GET_TLS_KEY`) and the
  sensor has no on-chip template storage ("Device has not storage"), so it does
  not touch Windows Hello enrollments on dual-boot machines.
- The sensor is small: if verification rejects the enrolled finger now and then,
  enroll the same finger a second time under another finger name.

## Tested on

- Linux Mint 22.3 Cinnamon (Ubuntu 24.04 base), `fprintd` `1.94.3-1`, gotenksIN
  fork at `5df00b3` built locally as above, Xiaomi Redmi Book Pro 14S (DMI
  vendor `TIMI`). `img-capture`, enroll (5/5), verify, LightDM login, `sudo`, polkit (`pkexec`) and
  Cinnamon lock-screen unlock working on 2026-12-14. Single reporter, single
  machine.

## License

Part of libfprint (LGPL-2.1).
