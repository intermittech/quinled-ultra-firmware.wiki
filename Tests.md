# Tests

The tests need no hardware: the decoder, the light engine, the effect engines, the current sense and the whole
firmware run on a PC against models of the board, and the compiled images run instruction by instruction in an
emulator (`tools/rv32emu.py`). Part of [Development and tests](Development-And-Tests); building the firmware itself
is in [Building](Building).

## Building and running the tests

Run from `cmd` with MSVC Build Tools 2022; each script takes an output folder (keep it outside the source tree).

| Command | What |
|---|---|
| `test\build_host.cmd <out>` | the host suite: decoder, dither, gamma, protocol, boot and lock, the wire-level chain, config, settings records, console, the light engine, the update's app side, the current sense (`isense_tests`), the whole-firmware soaks (`soak_tests` and the release-console variants) |
| `test\build_fx.cmd <out>` | the pixel effect engine: every effect, chunk and order invariance, determinism, golden frames, segments, transitions, the packer |
| `test\build_fxv.cmd <out>`, `test\build_fxv_soak.cmd <out>` | the CH32V407 effects (ids 37-114) and their long run |
| `test\build_udfx.cmd`, `build_udfx_v407.cmd`, `build_udcal.cmd`, `build_udchain.cmd`, `build_ud_scene.cmd` | the Digital-Medium's effect glue, calibration, chain mode and scene handling |
| `test\build_dline.cmd`, `build_line_state.cmd`, `build_mixed.cmd` | the delay line, the line state, mixed chains of WS-mode and Ultra boards |
| `test\build_console.cmd`, `build_isense.cmd`, `build_mem.cmd`, `build_pwrev_digital.cmd`, `build_answer_uart.cmd` | the console records, the current sense alone, memory, the digital power events, the answer UART's dividers |
| `test\build_robust.cmd <out>` | optional, long: property tests and the whole firmware on random input, with AddressSanitizer |
| `bootloader\test\build_bl_test.cmd`, `python bootloader/test/run_abi3.py --build --full-slot` | the bootloaders: identity, descriptors, the transaction matrix, flash cuts, the ESPHome sender through them |

The Python tests in `test/` (`test_*.py`) run on compiled images: the board definitions, the protocol copies, the
shared protocol vectors (`run_m1a_vectors.py`), the line profiles, the boot services from the apps
(`test_boot_api_app.py`, `test_boot_api_chain.py`), the chain update on both MCUs (`test_upd_*`), the CH32V407's clock
lock, ADC, pixel serialiser and poll budget (`*_v407.py`), the Digital-Medium's pages, calibration, publication and
timing (`test_ur_digital_m_*.py`, `test/r14/`), the console schema, the size gate.

## Test results

What the tests check, by area:

| Page | Covers |
|---|---|
| [Input, protocols, Ultra mode and updates](Test-Results-Input) | The decoder at the four line profiles, the protocol vectors, boot and lock, chains at the wire level, the update path through apps and bootloaders |
| [Output, lights and the console](Test-Results-Output) | Dither, dim floor, gamma, the light engine, scenes, the pixel effects on both MCUs, the console records, the test jig |
| [Power, supply and energy](Test-Results-Power) | The current sense and its trips, calibration, supply dips, energy and the lifetime record, flash admission |
| [Long runs and wraps](Test-Results-Long-Runs) | The whole firmware in time-warp soaks past every counter's wrap, random-input runs |

Not yet verified on real hardware: the checks that need real boards follow on the first boards.
