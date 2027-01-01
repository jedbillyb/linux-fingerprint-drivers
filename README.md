# linux-fingerprint-drivers

A community hub for driver code, patches, and setup notes for fingerprint
sensors that are **not yet supported in upstream
[libfprint](https://gitlab.freedesktop.org/libfprint/libfprint)**.

If your sensor shows up in `lsusb` but `fprintd-enroll` fails or the device is
unknown to libfprint, there may be a working fix here, or you can contribute one.

Browsable as a website, one page per sensor:
**<https://fprint.jedbillyb.com>**

**Check upstream first:** if your reader is on libfprint's own
[supported devices](https://fprint.freedesktop.org/supported-devices.html) list,
use your distro's libfprint. This repo is only for the ones that are not.

- [**Find your laptop by model**](docs/laptops.md) - start here if you do not know your USB ID
- [Find your device](#find-your-device)
- [Working fixes](#working-fixes)
- [In progress (unmerged upstream MRs)](#in-progress-unmerged-upstream-mrs)
- [Open upstream MRs with no entry here yet](#open-upstream-mrs-with-no-entry-here-yet)
- [Recently merged upstream](#recently-merged-upstream)
- [Stale (MR closed without merging)](#stale-merge-request-closed-without-merging)
- [Experimental community forks](#experimental-community-forks-not-upstream)
- [Vendor blob and non-LGPL routes](#vendor-blob-and-non-lgpl-routes-catalogued-never-hosted)
- [Claimed upstream, but unreliable](#claimed-upstream-but-unreliable)
- [No known fix yet](#no-known-fix-yet)
- [Building: **docs/BUILD.md**](docs/BUILD.md) - build, install, PAM, troubleshooting
- [Contributing](#contributing)

## Find your device

**Know your laptop but not your sensor?** Look your machine up in
**[docs/laptops.md](docs/laptops.md)**, an index of every laptop model named
anywhere in this repo or on the libfprint wiki, mapped to its USB ID and the
route that works. Adding your own model there is the most useful small
contribution you can make.

Otherwise, clone the repo and let the helper script match your hardware against
everything catalogued here:

```sh
git clone https://github.com/jedbillyb/linux-fingerprint-drivers.git
cd linux-fingerprint-drivers
./tools/detect.sh              # or: ./tools/detect.sh 27c6:55b4
```

It scans `lsusb` for likely readers and tells you, per device, whether there is
an entry here, whether it is on the known-unsupported list, or whether it is
unknown to this repo entirely.

Doing it by hand: run `lsusb` and find the reader:

```
$ lsusb
...
Bus 003 Device 002: ID 27c6:55b4 Shenzhen Goodix Technology Co.,Ltd. FingerPrint
...
```

The `27c6:55b4` part is the USB ID (`vendor:product`), and it is the key this
repo is organised by: see [`devices/27c6:55b4/`](devices/27c6:55b4/). If nothing
is obviously a reader, compare against the known sensor vendors: Goodix `27c6`,
Synaptics/Validity `06cb` and `138a`, ELAN `04f3`, FocalTech `2808`, FPC `10a5`,
Broadcom `0a5c`, EgisTec `1c7a`. Many newer sensors are on SPI or I2C and never
appear in `lsusb` at all.

## Working fixes

| Device ID            | Chip                    | Status  | Distros tested              |
|----------------------|-------------------------|---------|-----------------------------|
| 27c6:55b4            | Goodix GF3268           | Working | Arch, Debian, Ubuntu, Fedora |
| 27c6:5385 (5335/5395)| Goodix HTK32            | Working | Arch, Fedora, Ubuntu/Debian |
| 04f3:0c4c (0c00)     | ELAN match-on-chip      | Working | Debian/Ubuntu               |
| 138a:0090 (0097)     | Validity/Synaptics VFS0090 | Working | Ubuntu, Arch, Fedora, NixOS |
| 06cb:009a (138a:009d)| Synaptics Prometheus    | Working | Ubuntu, Arch, Fedora         |
| 06cb:008a            | Synaptics Viper         | Working | Ubuntu, Debian              |
| 04f3:0c6c            | ELAN Match-on-Chip 2    | Working | Ubuntu/Debian, Fedora, Arch |
| 04f3:0c77            | ELAN ARM-M4             | Partial | Arch/Omarchy ([entry](devices/04f3:0c77/)) |
| 10a5:9800            | FPC fpcmoh (match-on-host) | Working | Fedora, Arch, Debian, Ubuntu |
| 2541:0236 (9711)     | Chipsailing CS9711      | Working | Arch (GPD Win Max 2, AYANEO 2) |
| 06cb:00ff (+00c9/00d1/00e7/0124/0169) | Synaptics Tudor MiS | Working | Arch, Fedora, Ubuntu (community routes) |
| 06cb:00fd                              | Synaptics Tudor MiS (IdeaPad pkg, v139) | Working | Ubuntu 26.04 |
| 06cb:00eb                              | Synaptics Tudor MiS (Dynabook, synatlsmoc) | Working | Kali rolling |
| 1b55:0124            | ZKTeco ZK9500 (optical) | Working | Arch / CachyOS              |
| 347d:0302 (0304)     | Blestech Betterlife btlfp | Working | Arch / CachyOS            |
| 2009:7638            | iStorage ADST / BYD BF5325 | Working | Arch / CachyOS           |
| 2808:9e65            | FocalTech               | Partial | Undocumented (unconfirmed)  |
| gxfp5187 (SPI)       | Goodix GXFP5187         | Working | Ubuntu 24.04 ([entry](devices/gxfp5187/)) |

Status legend: **Working** (enroll + verify reliable), **Partial** (works with
caveats), **WIP** (in progress). Statuses only move when someone reports back,
so please open a [device report](.github/ISSUE_TEMPLATE/device-report.yml) with
your distro and hardware either way.

Every entry needs libfprint built from source. The build, install, PAM, package
pinning, troubleshooting and revert steps are the same for all of them and live
in **[docs/BUILD.md](docs/BUILD.md)**; each device entry covers only what is
specific to that sensor.

Note: `06cb:008a` (Synaptics Viper, see [entry](devices/06cb:008a/)) and `06cb:009a`
(Synaptics Prometheus, see [entry](devices/06cb:009a/)) are handled by
**python-validity**, a userspace driver daemon that plugs into `fprintd` via
`open-fprintd`, rather than a libfprint driver. `06cb:009a` additionally has a native
`libfprint-2-tod1` route from a community fork - see the
[community forks table](#experimental-community-forks-not-upstream).

## Vendor blob and non-LGPL routes (catalogued, never hosted)

Some very common sensors have **no open driver at all**: the only thing that works
is a proprietary vendor driver loaded through libfprint's TOD (Touch OEM Driver)
mechanism, or a project under a license this hub cannot host.

This repo hosts **only LGPL-2.1 code**. But leaving these devices uncatalogued
just means their owners find nothing and conclude Linux cannot use their reader,
so they get entries that point at the vendor route and state the trade-offs
plainly. Nothing proprietary is mirrored here, and a pointer is not an
endorsement: read the caveats in each entry before putting a closed binary in
your authentication path.

| Device ID | Chip | Route | Entry |
|-----------|------|-------|-------|
| 27c6:550a | Goodix | Lenovo TOD blob (`libfprint-2-tod1-goodix`); ThinkPad E14/E15, ThinkBook | [entry](devices/27c6:550a/) |
| 27c6:533c | Goodix | Dell OEM TOD blob; XPS 13 9300, XPS 15 9500 | [entry](devices/27c6:533c/) |
| 04f3:0c4b | ELAN | Lenovo TOD blob (`libfprint-2-tod1-elan`); ThinkPad E14 Gen 4 | [entry](devices/04f3:0c4b/) |
| 0a5c:58xx / 586x | Broadcom | Dell/Canonical TOD blob, alongside the open MR | [entry](devices/broadcom-controlvault3/) |
| 0a5c:5834 | Broadcom ControlVault 2 (BCM5880) | Broadcom's CV3 host library driven by a standalone MIT service + PAM; Latitude 5420 Rugged | [entry](devices/0a5c:5834/) |
| 10a5:9201 | FPC | `fingerprint-ocv`, standalone AGPL-3.0 daemon | [entry](devices/10a5:9201/) |
| 2808:9348 | FocalTech FT9348 | standalone GPL-2.0 capture tool + FocalTech's proprietary matcher `.so`, PAM; DIGMA Pro Magnus M | [entry](devices/2808:9348/) |
| 06cb:00ff family, 06cb:00fd | Synaptics Tudor | relinked vendor Windows driver, *or* a fully open native driver | [00ff entry](devices/06cb:00ff/), [00fd entry](devices/06cb:00fd/) |

Still genuinely out of scope: sensors where nobody has published any working
route at all (those live in the [gap-map](docs/unsupported-devices.md)), and
routes we cannot verify (see [Contributing](#contributing) on the vetting bar).

## In progress (unmerged upstream MRs)

Drivers that have been submitted to the **official libfprint project** but are
**not merged yet**, so they are not in any released libfprint. Each has an entry
under [`devices/`](devices/) with the merge-request link and build notes. Status
changes to Working here once someone confirms it, and the row moves once the MR
lands upstream.

MR states were last verified against GitLab on **2026-11-17**; the merge request
itself is always the authority.

| Device ID | Chip / sensor | MR | Notes |
|-----------|---------------|----|-------|
| 147e:1002 | UPEK Touchstrip (upeksonly) | [!585](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/585) | Draft |
| 0a5c:xxxx (Dell) | Broadcom ControlVault3 (fp + NFC) | [!620](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/620) | Dell family; needs vendor firmware; see [entry](devices/broadcom-controlvault3/) |
| 138a:0097 / 009d | Validity/Synaptics VFS0097 (VCSFW) | [!626](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/626), [!579](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/579), [!619](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/619) | !626 is the active continuation of !579 (now closed); also covers 0090 + 06cb:009a |
| 138a:00ab | Validity VCSFW 0x969/0xd51 | [!626](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/626) | hardware-validated; HP ZBook Studio x360 G5 |
| 06cb:00cb | Validity VCSFW 0x969 | [!626](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/626) | hardware-validated; HP Pavilion x360 14-dh |
| 06cb:00b7 | Validity VCSFW 0xd51 | [!626](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/626) | registered, untested; HP G6 series |
| 2808:c652 | FocalTech FT9362 (match-on-host) | [!588](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/588) | |
| 2808:9338 / 93a9 | FocalTech FT9201 | [!572](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/572) | |
| 10a5:9200 | FPC1022 (FPC Disum) | [!570](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/570) | [entry](devices/10a5:9200/) - works on Linux Mint 22 / Ubuntu 24.04 via the packaged gotenksIN fork (Redmi Book Pro 14S) |
| 10a5:9924 | FPC match-on-host (Honor) | [!611](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/611), [!666](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/666) | !666 picks up !611 and fixes the USB reset that broke enrollment |
| 04e8:7305 | Samsung 7305 | [!586](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/586) | |
| 04e8:730b | Samsung 730B (image) | [!556](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/556) | |
| 04f3:0c3d | ELAN press sensor (FeinTech FPS00201) | [!654](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/654) | [entry](devices/04f3:0c3d/) - needs a lower touch delta on this pad |
| 27c6:5042 | Goodix BENSS UA002 (external) | [!681](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/681) | [entry](devices/27c6:5042/) - works on Fedora 45 via mbeps's packaged build |
| 1c7a:0576 | EgisTec 0576 | [!571](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/571) | |
| 1c7a:0575 | EgisTec EGIS0575 (swipe) | [!695](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/695), [!357](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/357) | !695 (2026-11) rebases the stalled !357 and fixes its reported bugs; author uses it daily on an Acer Swift 3 SF314-43 |
| 298d:2033 | NextBiometrics NB-2033-U | [!574](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/574) | |
| crfpmoc (cros_ec) | Chromium OS EC FPMCU | [!512](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/512) | not USB |
| mafp8800 (SPI) | Microarray MAFP8800 | [!580](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/580) | not USB (SPI) |

### Open upstream MRs with no entry here yet

Sensors that got a driver or a new product ID posted upstream since the last
refresh, and that have no entry in this repo yet. None is merged, so build the
MR branch to try one (see [docs/BUILD.md](docs/BUILD.md)). If one works for
you, an entry with your laptop model is a welcome contribution. MRs for sensors
on the [gap-map](docs/unsupported-devices.md) are listed in its Lead column
instead.

| Device ID | Chip / sensor | MR | Notes |
|-----------|---------------|----|-------|
| 04f3:0ca2 | ELAN match-on-chip (LG laptops) | [!693](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/693) | adds the PID to `elanmoc` |
| 06cb:0082 | Synaptics | [!664](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/664), [!665](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/665) | new driver; !665 (draft) drops its OpenCV dependency |
| 1162:2370 | SecuGen U20-AL (external) | [!633](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/633) | new driver |
| 1c7a:05b1 | Egis ETU906Axx-E | [!671](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/671) | draft, `egismoc` |
| 2541:fa10 | Realtek (GPD Win 5) | [!677](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/677) | adds the PID to `realtek` |
| 27c6:6005 | Goodix match-on-chip | [!678](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/678) | adds the PID to `goodixmoc` |
| 27c6:6f94 | Goodix match-on-chip | [!667](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/667) | adds the PID to `goodixmoc` |
| 2808:a573 | FocalTech FT9365 ESS | [!657](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/657) | adds the PID to `focaltech_moc` |
| 28e9:5151 | Petaic match-on-chip | [!692](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/692) | new `petaicmoc` driver |
| 2c0a:8132 | Generic Realtek USB2.0 bridge | [!661](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/661) | draft, `realtek` |
| 3274:9011 | Realtek-based sensor | [!694](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/694) | adds the PID to `realtek` |
| 33a7:2388 | Jiangxi OMS match-on-chip module | [!659](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/659) | draft, new driver |
| 047d:8228 | Kensington VeriMark Desktop 2.0 (external) | [!663](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/663) | `realtek` |

### Recently merged upstream

These were WIP here and their merge requests have since **merged into libfprint**
(2026-06/07). They shipped in **libfprint 1.94.100** (2026-07-26), so a distro
with that release or newer supports them out of the box. Entries are kept for
people still on an older libfprint.

| Device ID | Chip / sensor | MR | Merged |
|-----------|---------------|----|--------|
| 2808:6553 | FocalTech FT9365 ESS ([not the capture function on dual-function FT9201 modules](devices/2808:6553/README.md#caveat-on-dual-function-ft9201-modules)) | [!554](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/554) | 2026-06-18 |
| 04f3:0c9c | ELAN ARM-M4 (0c9c) | [!568](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/568) | 2026-06-18 |
| 3274:8012 | Microarray match-on-chip | [!492](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/492) | 2026-06-18 |
| 298d:2020 | NextBiometrics NB-2020-U | [!569](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/569) | 2026-07-02 |

Merged **after** 1.94.100, so only in libfprint git master until the next
release. None of these ever had an entry here; they are product IDs added to
existing drivers. If your reader is one of them, build libfprint from git.

| Device ID | Driver | MR | Merged |
|-----------|--------|----|--------|
| 04f3:0cb6 | `elanmoc` | [!635](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/635) | 2026-07 |
| 27c6:65ba, 6515, 66ac, 660a | `goodixmoc` | [!645](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/645) | 2026-08 |
| 27c6:6082 | `goodixmoc` | [!652](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/652) | 2026-09 |
| 06cb:010b | `synaptics` | [!653](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/653) | 2026-09 |
| 04f3:0cb5 | `elanmoc` | [!696](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/696) | 2026-11 |

### Stale (merge request closed without merging)

Entries kept as leads for anyone wanting to pick the reverse-engineering back up.

| Device ID | Chip / sensor | MR | State |
|-----------|---------------|----|-------|
| [04f3:0c8e](devices/04f3:0c8e/) | ELAN elanmoc2 | [!560](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/560) | Closed 2026-06-22; no maintained upstream work |
| [04f3:310d](devices/04f3:310d/) | ELAN ELAN7006 | [!383](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/383) | Closed; the draft never enrolled or verified |

### Experimental community forks (not upstream)

Drivers from community forks rather than upstream merge requests. These are not
in libfprint and may be unstable; see each device entry for details.

| Device ID | Chip / sensor | Source | Notes |
|-----------|---------------|--------|-------|
| [27c6:521d (538d)](devices/27c6:521d/) | Goodix 521d/538d | [goodix-fp-linux-dev](https://github.com/goodix-fp-linux-dev), [lbssousa/libfprint](https://github.com/lbssousa/libfprint) | Works via AUR `libfprint-goodix-521d`; `27c6:538d` verified on a Dell Inspiron 5405 with the lbssousa SIGFM fork plus a one-time `goodix-fp-dump` init (see entry) |
| 27c6:5110 + family | Goodix (newer) | [goodix-fp-linux-dev/libfprint](https://github.com/goodix-fp-linux-dev/libfprint) | **Experimental, not for daily use** |
| [27c6:5201](devices/27c6:5201/) | Goodix GF5288 / HTK32 (ASUS ZenBook S UX391) | [J0UH/goodix-5201-linux](https://github.com/J0UH/goodix-5201-linux) | Enroll, verify and `sudo` work on one UX391UA. Patched libfprint with SIGFM ([!530](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/530)) |
| [27c6:550c](devices/27c6:550c/) | Goodix GF5288 / GM168SEC (Lenovo Yoga 9 14IAP7) | [goodix-550c-linux-driver](https://github.com/the-great-king-bart/goodix-550c-linux-driver), [Debian packages](https://github.com/fdjfnd222dd/goodix-550c-linux-debian) | Enroll, verify, `sudo` and lock screen on stock firmware 13021; needs the PSK from the original Windows install. Reflash alternative: [brianporeilly/goodix-550c-driver](https://github.com/brianporeilly/goodix-550c-driver) |
| [2df0:0003](devices/2df0:0003/) | CanvasBio CB2000 (Samsung Galaxy Book2/Book3 360) | [four independent drivers](devices/2df0:0003/#the-drivers) | Two report daily use. **`2df0:0007` is a different part and is not supported by any of them**; it works with upstream MR [!675](devices/2df0:0003/#result-upstream-mr-675-works-on-0007) (SDCP, not merged), one tester reporting login and `sudo`. Upstream MRs now open: [!687](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/687), [!670](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/670) (`:0003`) and [!675](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/675) (`:0007`, SDCP) |
| [04f3:0c80](devices/04f3:0c80/) | ELAN ARM-M4 (Surface Laptop Go 2) | [patch on Depau's libfprint](devices/04f3:0c80/patches/) | Enroll + verify work; **clearing sensor storage still times out**, and re-enroll wipes all prints |
| [0bda:5812](devices/0bda:5812/) | Realtek RTS5812 bridge + TDK sensor (Lenovo Yoga 9 14ITL) | [BrunoEberhard/libfprint-rtk5812](https://github.com/BrunoEberhard/libfprint-rtk5812) | Enroll, verify and KDE lock-screen unlock on one Yoga 9 14ITL5. New `rtk5812` image driver with its own correlation matcher; firmware is extracted from the user's own Lenovo Windows package, not shipped. Alternative: [christianfarmerf/libfprint-rts5812](https://github.com/christianfarmerf/libfprint-rts5812) |
| [04f3:0c90](devices/04f3:0c90/) | ELAN ARM-M4 (ASUS Vivobook) | [melihcimen/elan-04f3-0c90-fingerprint](https://github.com/melihcimen/elan-04f3-0c90-fingerprint) | libfprint TOD module, no libfprint rebuild on Ubuntu/Debian. Enroll, verify, login and lock screen on a Vivobook K3605VU (Ubuntu 26.04). Never clears the sensor, so Windows Hello prints survive. Upstream MR [!641](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/641) is still open |
| [06cb:009a](devices/06cb:009a/) | Synaptics Prometheus / Metallica MIS Touch | [t480s-fingerprint-driver-for-linux](https://github.com/corradoproietti/t480s-fingerprint-driver-for-linux) (Arch fork: [blackandcold](https://github.com/blackandcold/t480s-fingerprint-driver-for-linux)); packaging: [hustles/libfprint-2-tod1-synaptics009a](https://github.com/hustles/libfprint-2-tod1-synaptics009a) | Arch: AUR `libfprint-2-tod1-synaptics009a` on AUR `libfprint-tod-git` - enroll, verify, `sudo` and login on a T480. Needs a one-time firmware-extension upload from Lenovo's Windows package, and **cannot coexist with python-validity** (one sensor, one driver) |
| [2808:a658](devices/2808:a658/) | FocalTech FT9366 (Realtek RTS5811 bridge) | [tattwamashi/libfprint](https://github.com/tattwamashi/libfprint/tree/ft9366) | Open LGPL-2.1 driver with a driver-private matcher. Tested on ASUS VivoBook S5602ZA (`bcdDevice 1.10`): enroll 20/20, 6/10 live verifies, 0/5 different-finger attempts accepted. Other units may need the IRQ/FDT/DAC fixes in PR #1 and issues #2/#3 |
| [10a5:a921](devices/10a5:a921/) | FPC1260 / FPC Sensor Controller (HONOR MagicBook) | [vasilews/libfprint](https://github.com/vasilews/libfprint), [KLERZ/libfprint](https://github.com/KLERZ/libfprint) | Enroll, verify, login and lock screen on a GLO-FX6P (PikaOS); also tested on a DRA-XX (Arch). No vendor library. Small tests only, **false acceptance rate not measured** |
| [gxfp5120 (SPI)](devices/gxfp5120/) | Goodix GF3658 "Milan" (ITE EC) | [semiflux/gxfp5120-linux](https://github.com/semiflux/gxfp5120-linux) | Patched libfprint 1.94.100. Enroll (12/12) and verify work on MateBook D 15 (`BOD-WXX9`, Arch). Provisions its own PSK from Linux; replaces the sensor key, see entry |


## Claimed upstream, but unreliable

libfprint listing your sensor as supported does not always mean it works. These
have in-tree drivers that fail in practice, with open MRs that fix them. If your
reader is *detected* but you cannot finish an enrollment, start here.

| Device ID | Chip | Problem | Fix MR | Entry |
|-----------|------|---------|--------|-------|
| 04f3:0c28 (0c0x-0c4x family) | ELAN image sensors | enroll fails every second capture; thresholds and swipe-mode assumptions wrong for the hardware | [!217](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/217), [!530](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/530) | [entry](devices/04f3:0c28/) |
| 1c7a:0570 (0571) | EgisTec egis0570 | calibration not implemented, erratic captures | [!548](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/548) | [entry](devices/1c7a:0570/) |
| 147e:1002 and upektc/upeksonly | UPEK swipe sensors | 144x384 captures yield too few minutiae to match reliably | [!576](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/576) | [entry](devices/147e:1002/) |
| 1c7a:05ae, 1c7a:9201 | EgisTec etu905 | no firmware template update after verify | [!610](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/610) | - |

## No known fix yet

115 more USB sensors are on the libfprint wiki's unsupported list with no
working driver here or upstream. They are catalogued, with any known
reverse-engineering leads, in
**[docs/unsupported-devices.md](docs/unsupported-devices.md)** - the contributor
gap-map. If you own one of those, a protocol dump or a driver is very welcome.

SPI/I2C sensors (ELAN7001/7002/079C, GXFP5187/51B7, GDIX51C0, fpc1020, ...) are
also largely unsupported and never appear in `lsusb`; see the wiki's SPI Devices
section.

## Contributing

New device entries, status reports, and corrections are all welcome. See
[CONTRIBUTING.md](CONTRIBUTING.md) for the folder layout, required files,
attribution, and license rules, and run `python3 tools/check-repo.py` before
opening a PR.

Two things are worth as much as a driver: a **report** that an entry works (or
stopped working) on your distro, and a **protocol dump** for anything in the
[gap-map](docs/unsupported-devices.md).

**Hosting vs cataloguing.** Code and patches in this repo are LGPL-2.1 only.
Cataloguing is broader: a device entry may point at a proprietary TOD blob or a
differently-licensed project when that is the only thing that works, as long as
the entry says so plainly and mirrors none of it.

**Vetting bar.** There are many small per-device fingerprint repos on GitHub, and
a fair number are abandoned, unlicensed, or generated. An entry gets added when
the route can be checked: real driver code, a license, and some evidence it
worked on hardware. Unverifiable leads belong in an issue, not in `devices/`.

Where a fix belongs upstream, please also push it there: this hub exists to make
unmerged work findable, not to replace
[libfprint](https://gitlab.freedesktop.org/libfprint/libfprint). Entries whose
merge requests land upstream get moved to the merged table and eventually
dropped.

## License

All driver code and patches **hosted** here are derived from libfprint and are
licensed under **LGPL-2.1**. See [LICENSE](LICENSE). Contributed code must be
LGPL-2.1-compatible.

Device entries may *link* to routes under other licenses, including proprietary
vendor drivers, where that is the only thing that works for a sensor. Those
entries say so explicitly and mirror no code. See
[Vendor blob and non-LGPL routes](#vendor-blob-and-non-lgpl-routes-catalogued-never-hosted).
