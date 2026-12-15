# Goodix BENSS UA002 (27c6:5042)

**Status: Working (unmerged upstream MR, packaged for Fedora 45 by a community repo)**

Device ID(s): `27c6:5042`

External USB fingerprint dongle (Goodix BENSS UA002).

## What is broken upstream

libfprint has no driver for `27c6:5042`, so fprintd reports
`NoSuchDevice: No devices available`.

The dongle also enumerates as a CDC-ACM serial device, so ModemManager probes
it with AT commands. That needs a udev rule (below).

## What the fix does

Marco Ziliani's `goodix5042` driver, submitted upstream as libfprint MR
[!681](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/681),
adds the device with a pure C99 small-area keypoint matcher (no OpenCV).

[mbeps/fedora-fingerprint-drivers](https://github.com/mbeps/fedora-fingerprint-drivers)
packages it for Fedora 45:

- `patches/00-shared-matcher` moves the matcher into a shared
  `fpi-small-area-match.h`, so the same code also drives mbeps's ELAN
  `04f3:0c28` press driver (see the [04f3:0c28 entry](../04f3:0c28/)).
- `patches/01-goodix5042` is the driver from !681, switched to the shared
  matcher.
- Builds a drop-in `libfprint` RPM in a rootless Podman container, keeps SELinux
  enforcing, and has install, verify and rollback scripts.

Patch details are in [patches/README.md](patches/README.md).

## Fedora 45

```sh
git clone https://github.com/mbeps/fedora-fingerprint-drivers.git
cd fedora-fingerprint-drivers
./scripts/build-rpm.sh --target goodix5042
sudo ./scripts/install.sh
./scripts/verify-device.sh --interactive
```

`sudo ./scripts/rollback.sh` puts the stock Fedora package back.

## Other distros

Build MR !681 per [docs/BUILD.md](../../docs/BUILD.md):

```sh
git clone https://gitlab.freedesktop.org/libfprint/libfprint.git
cd libfprint
git fetch origin merge-requests/681/head:mr-681
git checkout mr-681
```

Then add the ModemManager rule, for example as
`/etc/udev/rules.d/99-goodix5042-mm-ignore.rules`:

```
ACTION=="add|change|bind", SUBSYSTEM=="usb", ENV{ID_VENDOR_ID}=="27c6", ENV{ID_MODEL_ID}=="5042", ENV{ID_MM_DEVICE_IGNORE}="1"
```

and run `sudo udevadm control --reload && sudo udevadm trigger`.

## Tested on

- Fedora 45 Workstation, libfprint 1.94.100 + the mbeps patches (by @mbeps):
  enroll completes (2 missed captures out of 16), verify matches the enrolled
  finger and rejects a different finger.
  ([#55](https://github.com/jedbillyb/linux-fingerprint-drivers/issues/55))

## License

LGPL-2.1-or-later (same as libfprint).
