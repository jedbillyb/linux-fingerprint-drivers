# FPC1260 / FPC Sensor Controller (USB 10a5:a921)

**Status: Working (community libfprint fork, small tests only, false acceptance rate not measured)**

Device ID(s): `10a5:a921`

Press sensor built into the power button of several HONOR MagicBook laptops.
It reports itself as `FPC Sensor Controller`, HWID `0x0331`, 64x176 pixels.

## What is broken upstream

libfprint has no driver for `10a5:a921`, so fprintd does not see the reader.

## What the fix does

[vasilews/libfprint](https://github.com/vasilews/libfprint) adds an open
`fpc_a921` driver (`libfprint/drivers/fpc_a921.c`). It sets up a TLS session with
the sensor and compares fingerprints on the host with OpenCV. No vendor library
is needed.

[KLERZ/libfprint](https://github.com/KLERZ/libfprint) builds on it with packages,
OpenCV 5 support, stricter matching and `check-a921.sh`, which tests the reader
without saving a template. This is the version tested below.

> **The false acceptance rate has not been measured.** The tests so far are a
> handful of touches per person. Keep password login available, and think twice
> before using this reader to protect sensitive data.

## Install

The KLERZ README has packages and instructions for Arch, Debian, Ubuntu, Fedora,
Void and NixOS. For the general steps see [docs/BUILD.md](../../docs/BUILD.md).
What is specific to this sensor:

**Build**, with OpenCV and OpenSSL development files installed:

```sh
git clone https://github.com/KLERZ/libfprint.git
cd libfprint
meson setup _build/a921 --buildtype=release -Ddrivers=fpc_a921 \
  -Ddoc=false -Dintrospection=false -Dinstalled-tests=false \
  -Dudev_rules=disabled -Dudev_hwdb=disabled
meson compile -C _build/a921
```

**Check two fingers before installing anything:**

```sh
./check-a921.sh --compare
```

Go on only if it ends with `Enrolled accepted 3/3, other rejected 3/3`. The
sensor sees a small part of the finger, so keep the enrollment touches close
together. If they are too far apart, the right finger can be refused.

**Rebuild** after an OpenCV or OpenSSL ABI change.

## Known issue: first open after boot can fail

Seen on one GLO-FX6P with PikaOS and otter-greeter, which opens the reader as
soon as it starts. fprintd then logs:

```
Operation OPEN failed: SSL handshake failed (ssl_err=1): ... unexpected message
```

On the next open, the sensor drops off the USB bus for about 2 seconds, comes
back, and then works. The cause is not known.

Workaround used there: a oneshot systemd service, ordered before
`fprintd.service`, that runs `a921-check --open` from the build and retries if it
fails.

## Tested on

- PikaOS 4 (Debian sid based), HONOR GLO-FX6P, firmware `024.26.0.26`, KLERZ fork
  at `100cb88` built from source, fprintd 1.94.9, OpenCV 4.10.0, OpenSSL 4.0.1
  (by @SeeDborg): `check-a921.sh --compare` accepted the enrolled finger 3/3 and
  rejected another finger 3/3. A first run had refused the enrolled finger 3/3,
  most likely because of scattered enrollment touches. Enrollment, verification,
  login and lock screen work. `sudo` was not tested.
  ([#41](https://github.com/jedbillyb/linux-fingerprint-drivers/issues/41))
- Arch Linux, HONOR DRA-XX, firmware `024.26.0.39`, OpenCV 5.1.0 (reported in the
  KLERZ README): enrolled finger accepted 3/3, another finger rejected 3/3.

Reports from other models and firmware versions are welcome.

## License

LGPL-2.1-or-later (same as libfprint).
