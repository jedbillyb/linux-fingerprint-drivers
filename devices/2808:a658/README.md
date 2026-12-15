# FocalTech FT9366 (USB 2808:a658)

**Status: Partial - open community driver; enroll completes (20/20), live verify matched 7/8 scored attempts after a careful re-enrollment (8/10 frames offline), and 0/5 different-finger attempts were accepted. Also verified end-to-end through an isolated `fprintd`. Not upstream.**

FocalTech **FT9366** fingerprint sensor behind a **Realtek RTS5811** USB
bridge, sold as:

```
ID 2808:a658 Realtek USB2.0 Finger Print Bridge FocalTech Fingerprint Device
```

It is a **match-on-host** sensor: it returns raw 64x80 images (about 3.2 x 4 mm)
and the host does the matching. It is not the match-on-chip hardware handled by
the in-tree `focaltech_moc` driver.

## What was broken

Upstream libfprint has no driver for `2808:a658`. The only ready-made route was
FocalTech's closed-source libfprint build, frozen at libfprint 1.94.4 and
requiring binary patching on current distributions; the original vendor
repository was also taken down (DMCA, October 2025). This entry documents an
**open, LGPL-2.1 driver written from scratch** that works with current
libfprint instead.

## What the fix does

The route is a full libfprint tree with a new driver, not a small patch series:

- [`tattwamashi/libfprint`](https://github.com/tattwamashi/libfprint/tree/ft9366),
  branch `ft9366`, based on libfprint 1.94.100.
- `libfprint/drivers/ft9366.c` - USB protocol, finger detection and capture.
- `libfprint/drivers/ft9366-match.c` - image processing and a driver-private
  matcher.

The matcher is not NBIS. On this tiny sensor, libfprint's minutiae matcher finds
too few minutiae to work; the driver uses keypoints, a rigid-transform consensus
and a ridge-overlap check instead. The USB protocol was reverse-engineered in
[`V8V88V8V88/ft9366-rek`](https://github.com/V8V88V8V88/ft9366-rek) and the
matcher/enrollment work was added on top.

## Hardware notes

Measured on the unit in this entry:

- `bcdDevice 1.10`, one vendor-specific interface (`ff/ff/ff`).
- Two bulk endpoints: **`0x01` OUT** and **`0x82` IN**, 512-byte max packet.
- The sensor raises both finger IRQs here: `0x0002` (down) and `0x0004` (up),
  so no software finger-detection fallback is needed.
- The stock `FT9366_IMG_DAC` value (`0x37`) produced usable ridge images on this
  unit; no per-unit DAC sweep was necessary.

Some other `2808:a658` units behave differently and need extra fixes; check these
before assuming your unit is broken:

- [PR #1](https://github.com/tattwamashi/libfprint/pull/1) - software finger
  detection for units whose chip never raises `IRQ_DOWN`, and clamping of
  finger-detect zones that read `0`.
- [Issue #2](https://github.com/tattwamashi/libfprint/issues/2) - same IRQ
  problem, plus a **flat-frame guard**: a frame read in the wrong chip mode can
  match any finger if it is not rejected.
- [Issue #3](https://github.com/tattwamashi/libfprint/issues/3) - the imaging DAC
  window differs per unit (`0x34`-`0x38` on one laptop, `0x38`-`0x40` on
  another); a single compiled default does not fit every unit.

## Build and install

The driver lives in the fork, not in this repository. Use the shared build,
install, PAM, package-pinning and revert steps in
[docs/BUILD.md](../../docs/BUILD.md); only the source is sensor-specific:

```sh
git clone https://github.com/tattwamashi/libfprint.git
cd libfprint
git checkout ft9366

meson setup builddir -Ddoc=false -Dgtk-examples=false -Dintrospection=false --prefix=/usr
meson compile -C builddir

# Test against the build without installing it:
sudo G_MESSAGES_DEBUG=all ./builddir/examples/enroll
sudo ./builddir/examples/verify
```

To exercise the real `fprintd` path without replacing the system libfprint or
touching `/var/lib/fprint`, run a private copy of `fprintd` against the build and
give it its own storage directory:

```sh
PREF=/opt/fprint-test
sudo install -d -m700 "$PREF/storage"
sudo install -d -m755 "$PREF/bin" "$PREF/lib"
sudo install -m755 /usr/libexec/fprintd "$PREF/bin/fprintd"
sudo install -m644 "$(readlink -f builddir/libfprint/libfprint-2.so.2)" \
     "$PREF/lib/libfprint-2.so.2.0.0"
sudo ln -sf libfprint-2.so.2.0.0 "$PREF/lib/libfprint-2.so.2"
sudo ln -sf libfprint-2.so.2 "$PREF/lib/libfprint-2.so"

sudo systemctl stop fprintd
sudo env LD_LIBRARY_PATH="$PREF/lib" STATE_DIRECTORY="$PREF/storage" \
     "$PREF/bin/fprintd" &

fprintd-list "$USER"
fprintd-enroll -f right-index-finger
fprintd-verify -f right-index-finger
# When finished, stop the private daemon; the system service stays stopped.
sudo pkill -x fprintd
```

The daemon talks to the system D-Bus, so PolicyKit applies as usual; only the
libfprint library and the print storage are redirected.

For a real installation, build **without** `-Ddrivers=ft9366`: the default
build keeps every upstream driver in the resulting libfprint, so other
fingerprint readers on the machine are not dropped.

If your unit needs the per-unit fixes above, apply the PR/issue patches before
building, or use a fork that already carries them.

## Tested on

- **ASUS VivoBook S5602ZA (S5602ZA)**, Debian 12, kernel
  `6.1.0-54-amd64`; libfprint 1.94.100 built from branch `ft9366`.
  - Enroll: **20/20** stages, both through the example tool and through
    `fprintd`.
  - Live verify, same finger, careful re-enrollment (same finger and a constant
    position/orientation for all 20 enroll touches): **7/8 scored attempts
    matched**. The successful attempts scored 22-95 inliers with ridge
    correlation 0.85-0.94; the single failure was a noisy frame (6 inliers,
    NCC 0.02). Replaying the dumped captures offline through the driver's own
    matcher accepts **8/10** frames; the two rejects are one noisy frame and one
    empty capture that the driver discards before scoring.
  - An earlier session that re-enrolled while rolling the finger produced a
    fragmented template (4 registration groups) and only 1-3 inliers on every
    later genuine touch (0/10). Enrollment consistency matters more than the
    matcher threshold: keep the finger at the same angle for all 20 touches,
    and when the tool asks to "move your finger slightly", shift 1-2 mm without
    rotating.
  - Different finger: **0/5 accepted** in the clean run (3-8 inliers, maximum
    NCC 0.44 against a 0.65 threshold); an earlier run also gave 0/5 with
    maximum NCC 0.32.
  - Finger IRQs, image DAC and raw frames were all healthy on this revision.
- End-to-end `fprintd` test: a **copy** of the distro `fprintd` running against
  this libfprint build, with the D-Bus daemon on the system bus but an isolated
  storage directory (`STATE_DIRECTORY`). `fprintd-list` found
  `FocalTech FT9366 (RTS5811)`; enroll completed; a genuine touch returned
  `verify-match`; a different finger returned `verify-no-match`. The system
  `/usr/libexec/fprintd`, the system libfprint and `/var/lib/fprint` were not
  modified.
- GUI test: KDE's **User Manager** (`kcmshell5 kcm_users`) talked to that
  isolated `fprintd`, detected the FT9366 and enrolled/verified a fingerprint
  through the normal System Settings UI. This exercises the same
  `application -> D-Bus -> fprintd -> libfprint -> sensor` path a desktop would
  use, without installing anything system-wide.
- The gap-map previously recorded `2808:a658` in an **ASUS VivoBook K6500ZC**;
  that model is kept in `MODELS`, but only the S5602ZA above was tested here.

## Caveats

- Only **enroll and verify** were exercised (example tools and the isolated
  `fprintd`). PAM integration (login, lock screen, `sudo`) was **not** tested on
  this unit; keep a password fallback and add it as `sufficient`, never
  `required`.
- The matcher is experimental. Expect false rejects, and enroll with the finger
  in the position and orientation you will actually use.
- The 0/5 impostor result is a small sample, not a security guarantee. Do not
  treat this driver as a security boundary.
- Do not mix this with FocalTech's proprietary libfprint build; use one driver
  for the device.

## License note

The driver is LGPL-2.1-or-later, like libfprint. No vendor code or binaries are
included in this entry or in the linked driver branch.
