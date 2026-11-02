# Measurements

What the compiled firmware costs (flash, SRAM, cycles), measured on the linked images and by executing them in the
emulator, and the tools that check the image. Part of [Development and tests](Development-And-Tests).

## Compiled code, measured

Firmware 0.7.2, CH32V203 release apps (WCH GCC, behind the bootloader; the app slot is 57,088 B, the bootloader 8,192 B):

| Board | App / free | Bootloader / free | App SRAM / free after the stack |
|---|---:|---:|---:|
| [Dig2Analog-Plus-5ch](Board-Dig2Analog-Plus-5ch) | 50,144 / 6,944 B | 8,024 / 168 B | 15,784 / 2,536 B |
| [Diff-Power-UR-Analog-M](Board-Diff-Power-UR-Analog-M) | 56,140 / 948 B | 8,008 / 184 B | 15,816 / 2,504 B |
| [Diff-Power-UR-Digital-M](Board-Diff-Power-UR-Digital-M) | 57,068 / 20 B | 8,120 / 72 B | 16,228 / 2,092 B |

The stack reservation is 2,048 B. The CH32V407 Digital-Medium has a 16 KB bootloader and room to spare in its larger
flash. Current figures per image: [`docs/boot-api.md`](https://github.com/intermittech/quinled-ultra-firmware/blob/main/docs/boot-api.md)
and [`bootloader/README.md`](https://github.com/intermittech/quinled-ultra-firmware/blob/main/bootloader/README.md).

**The budgets** (every build is checked against them):

| Budget | CH32V203 | CH32V407 |
|---|---|---|
| The poll interrupt's worst case + 60 cycles | within one 50 µs tick: 7,200 cycles | within one 50 µs tick: 10,000 cycles |
| SRAM free beyond the stack | 1,536 B (the Analog-Medium 1,024 B) | 1,536 B |
| A pixel effect's work per slice | | at most ~5,000 cycles |
| Frame rate at the full strip | | at least 42 fps at 800 RGB / 600 RGBW / 500 five-channel pixels (a few heavy effects ~41 / 41 / 39.5) |

## Measuring the image

| Tool | What |
|---|---|
| `tools/size_gate.py` | builds the release images with both compilers and checks flash, SRAM and the stack against the budget table; `--measure` compares `measure.py`'s rows with a baseline, `--corpus` reads the frozen record corpus; `--mcu ch32v40x` for the CH32V407 |
| `tools/measure.py` | instructions and cycles per function, by executing a `MEASURE=1` build in the emulator |
| `tools/rv32emu.py` | the RV32 emulator the cycle and timing tests run on (it runs WCH's XW instructions too) |
| `tools/stack.py` | the deepest stack per entry point, from the compiled code |
| `tools/measure_fx.py`, `measure_fxv.py`, `measure_fxv_slices.py` | cycles per pixel and per slice of the pixel effects |
| `tools/ur_digital_m_budget_sweep.py` | the Digital-Medium's poll budget across frame phases with a heavy effect running |

A budget is raised only as a decision, in its own commit (`--write-measure`).
