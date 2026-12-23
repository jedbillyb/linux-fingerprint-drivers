# Realtek RTS5812 bridge + TDK sensor (USB 0bda:5812)

**Status: Working - enroll, verify and KDE lock-screen unlock on one Lenovo Yoga 9 14ITL5 with an experimental out-of-tree driver; the sensor firmware is extracted from your own copy of Lenovo's Windows driver package.**

The built-in "Realtek USB2.0 Finger Print Bridge" `0bda:5812` carries a
TDK/InvenSense image sensor. It is reported in the Lenovo Yoga 9 / 9i 14ITL
(82BG); [linux-hardware.org](https://linux-hardware.org/?id=usb%3A0bda-5812)
also lists Yoga Book C9 and IdeaPad Slim probes with this ID.

## What was broken

There is no driver for it in libfprint. The ID is on the upstream
[Unsupported Devices](https://gitlab.freedesktop.org/libfprint/wiki/-/wikis/Unsupported-Devices)
list and in libfprint's own unsupported table, so fprintd reports no devices.

## What the fix does

[BrunoEberhard/libfprint-rtk5812](https://github.com/BrunoEberhard/libfprint-rtk5812)
adds a new `rtk5812` image driver (LGPL-2.1-or-later), reverse-engineered from
the Windows driver `RtsWBDI.dll`:

- The sensor keeps neither firmware nor prints. At every power-on the driver
  uploads the firmware, configures the sensor and pairs with it; the pairing
  is saved, so later opens and resume reuse the session.
- Images arrive AES-encrypted and are decrypted on the host.
- The sensor area is small (about 9.4 x 4.3 mm), too small for libfprint's
  minutiae matcher, so the driver matches with its own correlation matcher.
  Weak touches are refused with a "retry" instead of failing the attempt.
- USB autosuspend is turned off for the device with a udev rule.

## Building and installing

The repository does **not** ship the firmware or the two key constants. Its
`scripts/extract-vendor-files.py` reads them from Lenovo's
"FingerPrinter Driver (Goodix, Realtek, Syna)" package 1.4.9.3
([DS551825](https://support.lenovo.com/downloads/DS551825),
`vjyc020f7ytnrvc0.exe`, needs `innoextract`) or from `RtsWBDI.dll`, and checks
both outputs against known SHA-256 sums.

```sh
git clone https://github.com/BrunoEberhard/libfprint-rtk5812.git
cd libfprint-rtk5812
scripts/install.sh download      # fetches the Lenovo package and checks its SHA-256
```

`install.sh` builds libfprint at a pinned commit with only this driver into
`/opt/libfprint-rtk5812` and points fprintd at it with a systemd drop-in; the
distribution's libfprint and fprintd stay untouched. While installed, fprintd
sees only this driver. See [docs/BUILD.md](../../docs/BUILD.md) for the generic
PAM steps; on the KDE lock screen, show the prompt (press a key) before
touching the sensor.

**Reboot after installing** if anything else used the sensor since power-on:
it only pairs right after power-on.

## Known limitations

- Tested on one laptop (bcdDevice 5.02) only.
- Early versions sometimes left the sensor unresponsive until a reboot. The
  cause (re-sending the sensor configuration to a running sensor) is fixed;
  three days of daily use after the fix had no failure, but it needs more
  testing.
- The matcher has had only a small impostor test (40 touches by another person,
  4 fingers, all rejected). Treat it as convenience, not strong authentication.

## Alternative driver

[christianfarmerf/libfprint-rts5812](https://github.com/christianfarmerf/libfprint-rts5812)
is an independent driver for the same device (Fedora, GNOME, libfprint
1.94.100), with its own keypoint matcher and a GNOME touch-to-unlock extension.
It ships the vendor firmware in its repository.

## Tested on

- Lenovo Yoga 9 14ITL5 (82BG), CachyOS (Arch-based), kernel 7.3, fprintd
  1.94.5, libfprint 1.94.100-14 base, KDE Plasma 6 lock screen.
