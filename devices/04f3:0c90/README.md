# ELAN ARM-M4 (04f3:0c90)

**Status: Working (community TOD module, not upstream)**

Device ID(s): `04f3:0c90`

## What is broken upstream

libfprint does not support `04f3:0c90` yet. Upstream MR
[!641](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/641)
adds it to the `elanmoc` driver, but it is not merged.

## What the fix does

[melihcimen/elan-04f3-0c90-fingerprint](https://github.com/melihcimen/elan-04f3-0c90-fingerprint)
is Depau's `elanmoc2` driver with `04f3:0c90` added, built as a libfprint TOD
module. On Ubuntu and Debian, libfprint already loads TOD modules, so you do
not need to rebuild libfprint: `make && sudo make install` puts one `.so` in
the TOD folder. That is the main difference from [docs/BUILD.md](../../docs/BUILD.md).

Sensor-specific changes:

- This firmware (1.08) cannot list templates (`40 ff 12` NAKs, `43 21` gets no
  answer), so matching is done by the slot number the sensor returns.
- The driver does not register `delete` or `clear_storage`. With them, fprintd
  1.94.5 clears the sensor before the first enroll, which also deletes the
  Windows Hello templates.
- If the finger is already on the sensor (for example from Windows Hello), the
  driver reuses that slot instead of writing a new template.

Full details are in the repo README.

## Warning

Do not send unknown commands to this sensor. `40 ff 14 <mode>` deleted the
template storage, and scanning `40 ff 00..7f` locked the MCU until a full power
cut (hold the power button for 15 seconds).

## Tested on

- ASUS Vivobook K3605VU, Ubuntu 26.04, libfprint 1.95.1+tod1, fprintd 1.94.5:
  enroll, verify, GDM login, lock screen and polkit.

## License

LGPL-2.1-or-later (same as libfprint).
