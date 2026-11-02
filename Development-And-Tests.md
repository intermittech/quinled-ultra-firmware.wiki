Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Development and tests

How the QuinLED Ultra firmware is put together, built, tested and measured. Every test runs without hardware; what
needs real boards is still to be confirmed on the first boards.

| Page | What it covers |
|---|---|
| [How it works](How-It-Works) | The data path, the poll tick, the main loop, the outputs; the MCU mechanisms checked in the reference manuals |
| [Building](Building) | The toolchain, the firmware, a release, the bootloader, every build option |
| [The code's order and the same image](Code-Order-And-Repro) | The three-link build, its proof, and why the same source gives the same image |
| [Tests](Tests) | Building and running the host tests, the emulator tests, the bootloader's tests |
| [Test results: input, protocols, Ultra mode and updates](Test-Results-Input) | Decoder, line profiles, protocol vectors, chains, the update path |
| [Test results: output, lights and the console](Test-Results-Output) | Dither, gamma, the light engine, the pixel effects, the console |
| [Test results: power, supply and energy](Test-Results-Power) | Current sense, calibration, supply, energy, flash admission |
| [Test results: long runs and wraps](Test-Results-Long-Runs) | The time-warp soaks, random-input runs |
| [Measurements](Measurements) | Sizes, cycles, the budgets and the tools that measure the image |

## Layout

| Path | What |
|---|---|
| `src/app/` | the applications: `main.c` (the analog boards, one translation unit with its units), `main_ur_digital_m.c` (the Digital-Medium) |
| `src/core/` | hardware-free code: decoder, protocol, light engine, dither, gamma, stores, console records, current sense, the update's app side; `fx*.c` the pixel effect engine, `fx_v407/` the CH32V407 effects, `ur_digital_m/` the Digital-Medium's delay line, chain, calibration and effect glue |
| `src/board/<name>/` | one file per board (`board.json`) and the headers generated from it (`tools/gen_targets.py`) |
| `src/mcu/ch32v20x/`, `src/mcu/ch32v40x/` | per MCU family: registers, startup, clocks, timers, DMA, flash, linker scripts |
| `bootloader/` | the bootloaders and their tests ([`bootloader/README.md`](https://github.com/intermittech/quinled-ultra-firmware/blob/main/bootloader/README.md)) |
| `test/` | host tests (MSVC), emulator tests (Python), fixtures, the shared protocol vectors |
| `tools/` | build, release, size and cycle gates, the emulator (`rv32emu.py`), generators, the console decoder |
| `docs/` | the boot services, the console format, the Digital-Medium's firmware and effects, the 32-bit maths |

## Contributing

- Every source file starts with the SPDX line and the copyright (see `NOTICE.md`). Changes are GPL-3.0-or-later.
- `src/core/ultra_protocol.h` and `src/core/ultra_update.h` are byte-identical copies of the protocol release's
  headers (`test/test_protocol_copy.py`); change them in quinled-ultra-protocol first.
- A new board brings its own `board.json` and passes the same size, SRAM, identity, update and timing gates; it adds
  no board-number branches to shared code.
- Run the [host tests](Tests) before a pull request; the release workflow runs them too.
