# Test results: input, protocols, Ultra mode and updates

The decoder at the four line profiles, the protocol vectors, boot and lock, chains of boards at the wire level, the
Ultra engine's input side and the update path through apps and bootloaders.

Part of [Tests](Tests#test-results): [input](Test-Results-Input) · [output, lights and the console](Test-Results-Output)
· [power](Test-Results-Power) · [long runs](Test-Results-Long-Runs).

## Input, protocols, Ultra mode and updates

| Area | What is checked | Where |
|---|---|---|
| Protocol vectors | All 179 shared vectors of the protocol release, including 92 frames through both sampled decoders | `test/test_m1a_vectors.c`, `test/run_m1a_vectors.py` |
| Protocol copies | `ultra_protocol.h` and `ultra_update.h` byte-identical to the protocol release | `test/test_protocol_copy.py` |
| Line profiles | Acquisition at 800 / 600 / 400 / 200 kHz: 384 compiled cases across clock and sample phases; the CH32V407's thresholds at 50 MHz | `test/test_line_profiles.py`, `test_line_profiles_v407.py` |
| WS modes and lock | WS2805 / WS2915 / Ultra detection, the stored and forced protocol, live switches, chains of 1-10 boards at the wire level | `test\build_host.cmd`, `build_mixed.cmd` |
| Forwarding | The gate opens only in a quiet LOW gap and never inside a frame; the CH32V203 re-arm; the Digital-Medium's forwarding | `test/test_gate_rearm_v203.py`, `test_ud_forward_v203.py` |
| Identity and descriptor | The identity parts, the board descriptor and its CRC against the board files | `test/test_m1a_identity.py`, `test_board_definitions.py`, `test_targets.py` |
| Boot services | The apps call the bootloader's validators: 1,155 cross-image checks, the interrupt and stack proofs | `test/test_boot_api_app.py`, `test_boot_api_chain.py` |
| Chain updates | Group updates through a chain of boards on both MCUs, the transit hold, the selection and status polls on the CH32V407 | `test/test_upd_chain_v203.py`, `test_upd_group_chain_v407.py`, `test_upd_select_v407.py`, `test_upd_transit_hold_*.py`, `test_upd_gate_quiet_v407.py` |
| Bootloaders | Six identity checks, 576 descriptor checks, twelve matrix jobs; the protocol's C sender and the ESPHome updater drive each board at all four profiles with complete images; every flash write cut at three points, restarted and recovered by a fresh transfer | `bootloader/test/run_abi3.py`, `run_abi3_v407.py`, `test_bl_*.py` |

The receiver-level tests are wire simulations of one board; several real receivers on one job are still to be
confirmed on the first boards.
