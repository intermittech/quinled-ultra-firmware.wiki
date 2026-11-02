# Test results: output, lights and the console

The output path (dither, dim floor, smoothing, gamma), the light engine and the stored levels, the pixel effects,
the settings and the console.

Part of [Tests](Tests#test-results): [input](Test-Results-Input) · [output, lights and the console](Test-Results-Output)
· [power](Test-Results-Power) · [long runs](Test-Results-Long-Runs).

## Output: dither, dim floor, smoothing and gamma

| Area | What is checked | Where |
|---|---|---|
| Dither and dim floor | Every level at every [PWM preset](PWM-And-Dithering#pwm-presets): the average output matches the 16-bit target | `test\build_host.cmd` |
| Stagger | The phase mixes keep the ripple low at every channel combination | `test\build_host.cmd`, `test/test_r4_pwm.py` |
| Gamma | The gamma curves against their exact values | `test\build_host.cmd`, `test/test_fx_gamma_exact.py` |
| Pixel packer | Gamma, brightness, colour order, auto-white and the dither to 8 bit on the strip's bytes | `test\build_fx.cmd` |

## Lights, settings and the console

| Area | What is checked | Where |
|---|---|---|
| Light engine | SET with transitions and curves, dim to warm, min / max power; analog effects as streams of SETs | `test\build_host.cmd` |
| Power-on and signal-loss levels | Stored only when changed, the fade into them, the takeover by the first SET | `test\build_host.cmd` |
| Pixel effects, CH32V203 | Every effect: chunk and order invariance, determinism, golden frames, segments, crossfades; the catalogue matches the header and ids are never reused; the build without Pacifica | `test\build_fx.cmd`, `test/test_fx_catalogue.py`, `test_ur_digital_m_no_pacifica.py` |
| Pixel effects, CH32V407 | Effects 37-114: the effect contract, arena sizes up to 800 pixels, slices within the 5,000-cycle budget, the long run | `test\build_fxv.cmd`, `build_fxv_soak.cmd`, `build_udfx_v407.cmd` |
| Settings | Config frames, their checks and blink acknowledgements, the settings records | `test\build_host.cmd` |
| Console | Every record type against the schema, framing, lengths, single-byte corruption; a byte-exact golden capture; the Digital-Medium's records | `test/test_console_schema.py`, `test_console_ur_digital_m_equivalence.py`, `test\build_console.cmd` |
| Test jig | 5,000 `jig` reports per analog board byte-equal to the reference, including signed currents and the largest inputs | `test\build_host.cmd` |
