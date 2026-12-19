# Goodix GXFP5120 (SPI)

**Status: working (community libfprint fork, not upstream)**

Device ID(s): `ACPI HID GXFP5120` (ITE EC, SPI, not USB)

Goodix GF3658 "Milan" sensor behind an ITE embedded controller: solution
string `GF_ITE_EC_20063_GF3658`, sensor firmware `GF_ITE_EC_20066`. This entry
covers the ITE-EC variant only. USB models and the Nuvoton eSPI GXFP5130 are
not supported.

## What is broken upstream

libfprint has no driver for this sensor. It does not enumerate on USB, so
`lsusb` does not show it and `fprintd-enroll` reports no device.

## What the driver does

[semiflux/gxfp5120-linux](https://github.com/semiflux/gxfp5120-linux) is a
patched libfprint 1.94.100 tree. The driver:

- talks to the sensor through `/dev/spidev0.0` (mode 0, 10 MHz). The ITE EC
  pulses one GPIO line per response parcel; the line is 17 on the D 14 and 279
  on the D 15 `BOD-WXX9` (`GXFP5120_GPIO_LINE`).
- mounts a TLS 1.2 PSK session (`TLS_PSK_WITH_AES_128_CBC_SHA256`, `0x00AE`).
  If no key is present, it generates 32 random bytes, writes the whitebox
  record to the sensor (`0xe0` / `0xbb010003`), verifies the MCU hash
  (`SHA256(whitebox)`), then saves the key to `/var/lib/gxfp5120/psk.bin`
  (mode 0600).
- reads the per-unit 64-byte OTP block, patches the sensor config image
  (`cc90.hex`) and sends it with command `0x90`.
- decodes 12-bit 80x64 frames and matches with the Chicago matcher ported from
  [berkekbgz/libfprint-goodix-spi](https://github.com/berkekbgz/libfprint-goodix-spi).
- writes a finger-position guide to `/run/gxfp5120/guide` for
  `tools/gxfp-guide.py`.

## Build and install

This is a patched libfprint, not a TOD module. Follow
[docs/BUILD.md](../../docs/BUILD.md) for the common steps, with these deltas:

1. Clone `https://github.com/semiflux/gxfp5120-linux` and check out libfprint
   tag `v1.94.100` into `build/libfprint-1.94.100`.
2. Run `driver/apply.sh build/libfprint-1.94.100`, then build and install
   libfprint with the options in the repository's `driver/README-BUILD.md`.
3. Run `sudo driver/boot-bind/install.sh`. It binds `spidev` at boot, installs
   `cc90.hex` to `/etc/gxfp5120/` and adds the fprintd sandbox drop-in.
4. Run `fprintd-enroll`, then `fprintd-verify`.

See the repository `README.md` and `driver/README-BUILD.md` for the exact
commands, environment variables and PAM setup.

## PSK and dual boot

Provisioning replaces the key stored in the sensor. A Windows install on the
same laptop will no longer match the reader until Windows provisions its own
key. To keep dual boot or restore the original key, extract it with the scripts
in `tools/psk/` and place it at `/etc/gxfp5120/psk.bin` before first open.
Never commit or share a key file.

## Safety

Use only the spidev transport. Raw `/dev/mem` and EC/MMIO probes can
hard-freeze this laptop; the repository does not include them.

## Tested on

- Arch Linux, kernel 7.3.5, fprintd 1.94.5, patched libfprint 1.94.100,
  Huawei MateBook D 15 (`BOD-WXX9`): `fprintd-enroll` accepted 12/12 samples
  and `fprintd-verify` returned `verify-match`.
- Not tested: PAM login/unlock on the test install, reboot persistence after
  PSK rotation, `identify` with the Chicago matcher, the deferred ImageBase
  path and other laptop models.

## License

LGPL-2.1-or-later. See the source repository's `LICENSE`.
