# ELAN image sensors - poor upstream behaviour (USB 04f3:0c28 and the 0c0x/0c1x/0c2x family)

**Status: Claimed upstream, but frequently unusable. Two open MRs improve it.**

The in-tree `elan` driver claims a long list of ELAN image sensors
(`04f3:0c01` through `04f3:0c4x`, including `04f3:0c28`). Being on libfprint's
supported list is misleading here: on many of these readers enrollment fails at
every second capture, or never completes at all.

If your ELAN reader is *recognised* by libfprint but you cannot finish an
enrollment, this entry is for you. If it is not recognised at all, you want a
different entry: see the [ELAN entries](../) for `0c4c`, `0c6c`, `0c8e`, `0c9c`,
`310d`.

## What is broken

Reported by the MR authors and matching a long tail of user bug reports:

- Too few calibration loops, so every second capture fails.
- Result code `0xaf` from `CAPTURE_READ_DATA` is unhandled, and it occurs often.
- `bz3_threshold` is too high for these low-resolution, low-quality images.
- Captures are treated as swipe images to give NBIS enough pixels, which fits the
  hardware poorly - these are press sensors.

## What the fixes do

**libfprint MR [!217](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/217)**
("elan: Add support for touch devices", Piotr Piastucki / @ppiastucki), based in
part on iafilatov's `elan-touch` branch: more calibration loops, handling for
`0xaf`, a lower `bz3_threshold`, image resize plus a sharpening convolution to
roughly double extracted minutiae.

**libfprint MR [!530](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/530)**
("add sigfm algorithm implementation (rebased and enabled Elan sensors)", @Tooniis,
continuing @418's work): brings the OpenCV-based **sigfm** matcher into libfprint
and switches ELAN sensors to it, so they can be used as the press sensors they
are instead of being faked as swipe devices.

The two are independent; !530 is the more fundamental change and is actively
rebased on master.

## Community press driver (FeinTech FPS00200)

[mbeps/fedora-fingerprint-drivers](https://github.com/mbeps/fedora-fingerprint-drivers)
has a standalone `elan0c28` driver that works differently from both MRs: a
native press-mode `FpDevice` using the pure C99 small-area matcher shared with
the [27c6:5042 entry](../27c6:5042/), with no OpenCV.

- Inverts the 14-bit pixels (16383 - px) so the matcher sees the finger as positive.
- Re-calibrates when the mean delta is over 500, and treats `0x00` and `0xaf`
  as "not ready" and polls again.
- Enrolls from 10 presses, rejecting low coverage and repeated placements,
  and waits for the finger to lift between captures.

Tested by @mbeps on a FeinTech FPS00200 (96x96, FW 0x0140) on Fedora 45 (see
[#55](https://github.com/jedbillyb/linux-fingerprint-drivers/issues/55)). Build it with
`./scripts/build-rpm.sh --target elan0c28` in that repo.

## How to try them

```sh
git clone https://gitlab.freedesktop.org/libfprint/libfprint.git
cd libfprint
git fetch origin merge-requests/530/head:mr-530   # or 217
git checkout mr-530
```

!530 needs **OpenCV** (and doctest for its tests) on top of the usual build
dependencies. Then build per [docs/BUILD.md](../../docs/BUILD.md).

## Tested on

- MR !217: the author's `04f3:0c28` reader, where stock libfprint could not
  complete an enrollment.
- MR !530: the author's ELAN sensors, using sigfm in press mode.
- If you have any `04f3:0c0x`-`0c4x` reader, a before/after report is valuable -
  this family is large and under-reported.

## License

Part of libfprint (LGPL-2.1).
