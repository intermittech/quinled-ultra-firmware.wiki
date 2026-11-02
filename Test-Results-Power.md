# Test results: power, supply and energy

The board current sense and its trips, calibration, the supply and its dips, the input energy and the lifetime
record, channel health, soft start, the MCU temperature, the status LED's overcurrent signal, the power events and
the flash admission.

Part of [Tests](Tests#test-results): [input](Test-Results-Input) · [output, lights and the console](Test-Results-Output)
· [power](Test-Results-Power) · [long runs](Test-Results-Long-Runs).

## Power, supply and energy

| Area | What is checked | Where |
|---|---|---|
| Current sense | The board model: the limit, the short-circuit and overload trips, the retry policy, the learned model | `test\build_isense.cmd` (also in `build_host.cmd`) |
| Calibration, analog | The calibration test per channel within its time budget, channel health against the previous calibration | `test\build_host.cmd` |
| Calibration, Digital-Medium | The bounded, resumable job: its budget, aborts on a changed configuration, the output's owner restored, its store | `test\build_udcal.cmd`, `test/test_ur_digital_m_calibration.py`, `test_ur_digital_m_cal_store.py`, `test_ur_digital_m_cal_cycles.py` |
| Supply and energy | Supply dips, the input energy since boot and over the board's life, the lifetime record and its merge from the hub | `test\build_host.cmd` |
| Power events | Limit events, trips, latching, the status LED's overcurrent signal; the Digital-Medium's power events | `test\build_host.cmd`, `build_pwrev_digital.cmd` |
| Flash admission | Flash writes only while the outputs are dark (analog: exactly zero for 500 ms; Digital-Medium: a latched black frame), never a visible blink | `test\build_host.cmd`, `test/test_ur_digital_m_config_admission.py`, `test_r6_uart_flash.py` |
| CH32V407 sensing | The ADC clock and the sense conversions | `test/test_adc_clock_v407.py` |
