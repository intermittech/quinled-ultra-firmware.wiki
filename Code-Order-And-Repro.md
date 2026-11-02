# The code's order and the same image

How the build places the code so that more calls fit in 2 bytes, how that is proven not to change the code, and how
a build is checked to be reproducible. Part of [Development and tests](Development-And-Tests); the build itself is in
[Building](Building).

| Build option | Effect |
|---|---|
| `ORDER=0` | the code in the input order (no call-graph order) |
| `LINK_EXTRA=-Wl,--emit-relocs` | keeps the relocations in `fw.elf`, for `tools/order_proof.py` (the image is the same) |
| `REPRO=0` | `build_release.sh` builds each app once (no reproducibility check) |

## The code's order

RISC-V calls and tail jumps are 8 bytes until the linker relaxes them: to 2 bytes when the target is within
-2048..+2046 bytes, else to 4. In the input order most calls are far from their targets. `tools/build_target.sh`
therefore links three times:

1. without relaxation, for each section's size and each call's place;
2. in the input order, for what the linker relaxes;
3. in the order `tools/link_order.py` computes from those two links: chains of the most-connected sections, then a
   seeded local search (moves, swaps, block moves) scored by the code's size.

The search is deterministic for given inputs (its own random generator), so the same source always gives the same
order. Only the placement changes: `tools/order_proof.py` compares two images' disassembly, normalized by symbol, and
shows they hold the same code and data. `ORDER=0` turns it off (a bigger image).

## The same image

`tools/check_repro.sh <out dir>` builds the image twice, the second time under another path (so a path that leaks
into the output shows), and compares what a release ships (`fw.bin`, `fw.hex`) and the computed code order. A
difference is an error. `tools/build_release.sh` checks every app image the same way, and the bootloader against the
md5 recorded in `bootloader/BL_BUILD_ID`.
