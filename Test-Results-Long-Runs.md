# Test results: long runs and wraps

The whole firmware on a model of the hardware, days and months at a time, past every counter's wrap.

Part of [Tests](Tests#test-results): [input](Test-Results-Input) · [output, lights and the console](Test-Results-Output)
· [power](Test-Results-Power) · [long runs](Test-Results-Long-Runs).

## Long runs and wraps

| Run | What | Where |
|---|---|---|
| Time-warp soak | The whole analog firmware on a model of the board, with simulated time running far ahead: every counter wraps (the 32-bit millisecond clock, the host clock, the lifetime counters), the flash wear stays inside its budget, nothing drifts | `soak_tests.exe <scenario>` (`test\build_host.cmd`); the release-console builds `soak_rel_tests.exe`, `soak_rc_rel_tests.exe` |
| Wall switch | Power cycles at random moments, one process per power cycle: the stores survive every cut | `test\run_r6wall.cmd` |
| Pixel effects | Every effect over 60 days of host time past 2^31 and 2^32 ms, renewed anchors up to 19.7 days old | `test\build_fx.cmd` |
| CH32V407 effects | The effects 37-114 over a long run of frames, with their particle and tick budgets | `test\build_fxv_soak.cmd` |
| Random input | Every core input path and the whole firmware on random traffic, console, supply and flash images, with AddressSanitizer | `test\build_robust.cmd`, `test\run_robust_fw.cmd <first seed> <count>` |
