# Patches for Goodix GXFP5120 (SPI)

The driver is not carried as a patch series here. It lives in its own
repository as driver sources plus an integration script:

- Source: https://github.com/semiflux/gxfp5120-linux
- Branch: master, commit 76295823fe0dac036dc7c53c20e1e8a87622d083
- Base: libfprint v1.94.100
- Integration: `driver/apply.sh <libfprint-tree>` copies `driver/gxfp5120/`
  into the tree and updates the meson driver lists with `driver/patch_meson.py`.

See `driver/README-BUILD.md` in the source repository.
