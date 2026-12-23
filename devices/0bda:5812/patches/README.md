# Patches for Realtek 0bda:5812

Not mirrored here. The driver sources (`src/rtk5812.c`, `src/rtk5812.h`) and
the build integration patch (`patches/libfprint-build-integration.patch`) live in
[BrunoEberhard/libfprint-rtk5812](https://github.com/BrunoEberhard/libfprint-rtk5812)
at commit `2fe8b8f7b2f8c4bd8d39f09bbfc00c6da9b1c01e`, and apply against:

- libfprint `e7d5dff00aec813df43ed8d13dcd5b5e6ee1ca9b` (v1.94.100-14); the
  patch also applies to `v1.94.100`.

`scripts/install.sh` clones that commit, applies the patch and copies the
driver in. `scripts/make-upstream-patch.sh` produces a single `git format-patch`
against libfprint. See `../CREDITS` for provenance.
