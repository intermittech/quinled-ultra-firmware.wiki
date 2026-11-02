Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Building

## Toolchain

- **WCH GCC 15.2** (MounRiver Studio 2.5.0's "RISC-V Embedded GCC15"), in `$WCH_GCC_DIR`: the default compiler for
  the CH32V203 images. It has WCH's XW extension (shorter byte / halfword loads and stores, about 1.5 KB smaller), which
  the Diff-Power receiver images need to fit. `tools/toolchain/check_wch_gcc.sh` checks the pinned version.
- **[xPack RISC-V GCC](https://github.com/xpack-dev-tools/riscv-none-elf-gcc-xpack/releases) 15.2**
  (`riscv-none-elf-gcc`, via `$RISCV_GCC` or `%LOCALAPPDATA%\xPacks\` on Windows): the `XW=0` builds (the default on
  the CH32V407) and the comparison builds. Both compilers build byte-identical bootloaders.
- **Shell:** bash. On Windows, Git Bash.
- **Python 3** (standard library) for every build: the board files, the console tables and the code's order (below).
- **Host tests:** Visual Studio Build Tools 2022 (MSVC), run from `cmd`.
- **Release tools:** Python 3 with `cryptography` (signing only).

## The firmware

```bash
BOARD=1 bash tools/build_target.sh                  # QuinLED Dig2Analog-Plus-5ch
BOARD=2 bash tools/build_target.sh                  # QuinLED Diff-Power Ultra Receiver Analog-Medium
BOARD=3 bash tools/build_target.sh                  # QuinLED Diff-Power Ultra Receiver Digital-Medium, CH32V203
BOARD=3 MCU=ch32v40x bash tools/build_target.sh     # the Digital-Medium on the CH32V407
```

The output goes to `build/target/`: `fw.elf`, `fw.hex`, `fw.bin`, `fw.map` and `fw.lst`, plus a size report.
This is a standalone image at 0x0000 without the bootloader, for development over SWD
([Flashing over SWD](Flashing-Over-SWD)).

Each board's facts (pins, sense scales, ratings, the descriptor it reports) are in one file,
`src/board/<name>/board.json`; `tools/gen_targets.py` generates the headers from it (`--check` verifies them). The
MCU's clocks, registers and linker layout are in `src/mcu/<family>/`. There is no central board list: a new board
brings its own file.

The image links three times to put the code in a call-graph order, and the same source always gives the same image.
[The code's order and the same image](Code-Order-And-Repro) explains how and gives the proof.

## A release

```bash
bash tools/build_release.sh <version>
```

**Packaging is off in 0.7.2** (a source release). The script stops before it builds anything until the hardware
qualification of the bootloaders and the line profiles is done. When packaging is on, the script builds
per board variant: the bootloader, the app linked behind it, the signed update image with its `.json`, and the
production `...-factory.hex` (bootloader + app, marked verified and confirmed). Each app is built a second time under
another path, and the release stops unless both builds are byte for byte the same. The GitHub workflow does the same
on every version tag; see [Releases and signing](Releases-And-Signing).

## The bootloader alone

```bash
OUT=build/bl BOARD=1 bash bootloader/build_bl.sh
```

`BOARD` and `MCU` select the board as for the app; the hardware id and revision come from the board file
(`BL_HW_REV` overrides the revision). It checks its slot: 8 KB on the CH32V203, 16 KB on the CH32V407. Its build id
comes from `bootloader/BL_BUILD_ID`: one id per bootloader code, and a new one when, and only when, the code changes. The
file also records the md5 a release must build.

Every bootloader at once, with its test matrix:
`python bootloader/test/run_abi3.py --build --full-slot` (details: [`bootloader/README.md`](https://github.com/intermittech/quinled-ultra-firmware/blob/main/bootloader/README.md)).

## Every build option

| Environment | Effect |
|---|---|
| `BOARD=1` / `2` / `3` | the board (default 1) |
| `MCU=ch32v20x` / `ch32v40x` | the MCU family (default `ch32v20x`; `ch32v40x` only for `BOARD=3`) |
| `OUT=build/x` | another output folder (keep build outputs outside the source tree) |
| `LDSCRIPT=src/mcu/ch32v20x/Link_app.ld` with `EXTRA_CFLAGS=-DUPD_APP=1` | the app behind the bootloader (what a release contains) |
| `XW=0` | xPack GCC instead of WCH GCC (the default on the CH32V407) |
| `LTO=0` | without link-time optimization |
| `ORDER=0` | the code in the input order, without the call-graph order (a bigger image) |
| `LINK_EXTRA=-Wl,--emit-relocs` | keeps the relocations in `fw.elf` (for `tools/order_proof.py`; the image is the same) |
| `CONSOLE_FULL=1` | the bench console with its commands ([full console](Console-Full); `BOARD=1` / `2`, standalone builds) |
| `MEASURE=1` | a measurement build for `tools/measure.py` ([Measurements](Measurements)) |

Every image is built with `-mstrict-align` (it has no switch; the build stops without it). The CH32V203 stops on a load or
store at a misaligned address, so the compiler must never make one. `tools/size_gate.py` builds the release images and
checks them against their flash, SRAM and stack budgets, scans them for misaligned accesses (`tools/scan_align.py`) and
runs each app's `main()` in the emulator, which stops on a misaligned access like the chip.

## Tests

```bat
test\build_host.cmd <out folder>
```

They need no hardware. See [Tests](Tests), and the
[test results](Tests#test-results) for what they check.
