# Patches for FocalTech FT9366 (2808:a658)

No standalone patch series is mirrored here yet. The driver is maintained as a
full libfprint fork/branch:

- https://github.com/tattwamashi/libfprint/tree/ft9366

Tested against libfprint **1.94.100**, branch `ft9366` at commit `06cda87`.
The branch is upstream libfprint plus `libfprint/drivers/ft9366.c` and
`libfprint/drivers/ft9366-match.c`.

If you export a patch series from that branch, drop the numbered `.patch` files
here and state the upstream libfprint base commit they apply to. Per-unit fixes
from the linked PR/issues may need to be folded in first:

- https://github.com/tattwamashi/libfprint/pull/1
- https://github.com/tattwamashi/libfprint/issues/2
- https://github.com/tattwamashi/libfprint/issues/3
