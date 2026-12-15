# Broadcom ControlVault 2 / BCM5880 - vendor library route (USB 0a5c:5834)

**Status: Works via Broadcom's proprietary ControlVault host library (standalone service + PAM, not libfprint).**

> **This entry hosts no code.** It points to an MIT-licensed standalone project that drives the
> reader through Broadcom's closed-source ControlVault 3 host library, downloaded from Canonical's
> Dell archive at install time. Not LGPL-2.1, nothing mirrored here.

## What was broken

Upstream libfprint has no released driver for `0a5c:5834` (issue
[#133](https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/133)). A native open driver is in
review as MR [!672](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/672) - prefer it
once it lands.

## The vendor-library route

- Project: <https://github.com/wyatt-winters/controlvault2-linux>
- Broadcom's ControlVault **3** Linux host library (`libfprint-2-tod-1-broadcom.so` from Canonical's
  `libfprint-2-tod1-broadcom` 5.15.285) speaks the same USB protocol as ControlVault 2. A small
  `LD_PRELOAD` shim lets it open `0a5c:5834` and **only allows** capture / enroll / identify /
  delete / session / version commands; firmware, flash, SBI and reboot commands are refused, so the
  library's CV3 firmware updater can never run against a CV2.
- `cv2-fpd` (root service) owns the reader; `pam_cv2fp.so` is added to sudo, polkit-1 and Plasma's
  `kde-fingerprint`. fprintd is not involved, so `fprintd-enroll` won't see it; use `cv2-fingerprint`.
- Templates are stored and matched on the chip.

## Caveats

Closed vendor binary in the auth path, amd64 only, pinned to one library version (sha256-checked).
Not a libfprint driver. Tested on a single machine so far. Keep password auth working.

## Tested on

- Dell Latitude 5420 Rugged, ControlVault firmware 4.12.015, Kubuntu 26.04 (Plasma 6.6):
  enroll, match, reject, Plasma lock-screen unlock.
- Dell Latitude 7480: same USB ID, not yet confirmed.

## License note

The project is MIT; the Broadcom library is proprietary and downloaded by the installer, not
redistributed.
