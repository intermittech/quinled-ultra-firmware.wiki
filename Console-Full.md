# Console: the full console (bench builds)

A bench build keeps the console's commands; a release only sends ([Console](Console)). The full console exists for
the analog boards (`BOARD=1` and `2`) in standalone builds flashed over SWD; the Digital-Medium has the release console only.

The console pages: [the release console](Console) · [the full console (bench builds)](Console-Full) · [the status fields](Console-Status).

## The full console (bench builds)

`CONSOLE_FULL=1 bash tools/build_target.sh` (and every `PERF` build) keeps the console with its commands: [TP6](Test-Pads) is its RX
too, line based (CR or LF ends a line). At boot it prints its banner (`QuinLED Dig2Analog-Plus-5ch vX.Y.Z (GPL-3.0)`, then
the bootloader line) and `type help`; the release's stream ([Console](Console)) is not sent (`watch` and `status`
do it on request).

### Commands

| Command | |
|---|---|
| `help` (`?`) | the commands and the setting keys' names (their values: [Setting keys](#setting-keys)) |
| `status` | version, uptime, reset cause, protocol (mode / active / stored), frame and decoder error counters, frames per second, the five outputs, PWM, [stagger phases](PWM-And-Dithering#stagger-and-spread-spectrum) and ripple; Ultra header counters; MCU temperature and 3.3 V rail; the voltage channels; current, peak, limit, trips, model; the status LED overcurrent signal and the power events (example below) ([every field](Console-Status)) |
| `get` | every setting |
| `set <key> <value>` | change a setting ([the keys](#setting-keys)): the same checks and acknowledge blinks as a [config frame](WS-Modes-And-Config-Frames#config-frames) |
| `period <steps>` | a [raw PWM period](PWM-And-Dithering#pwm-presets) (1440..65535 counts of 144 MHz) |
| `save` | store now (otherwise 2 s after the last change) |
| `defaults` | factory reset: the settings, the power-on and signal-loss levels, the [current limit](Current-Sense#what-it-does), the calibration and the energy (as a config frame's factory reset and the jig pad's gesture, [Test jig](Test-Jig)) |
| `identify` | blink until the next frame (30 s max) |
| `version` | the version lines (as at boot), and blink the version on the feedback channel |
| `watch [ms]` | one line of live values every 1 s (100 ms to 60 s) until any key ([below](#watch)) |

## `watch`

**`watch`**: one line per period, until any key:

```
1:02:03 Ultra 58fps  24.01 V 3.45 A 82.8 W  ch 0.50/0.50/0.50/0.95/0.95 A  out 100.0/100.0/100.0/50.0/50.0 %  cpu 3.9 %  45.2 C  k 100.0 %  dips 2
```

uptime, the link (as the release's live line above), supply, board current, input power, each channel's current
(from the model at its output), the outputs, the CPU load, the die temperature, the limiter's factor (`k`, 100 % = no
limit) and the supply dips. `watch 500` for twice a second.

## Setting keys

The setting keys of `set` (`help` lists their names):

| Key | Values | More |
|---|---|---|
| `protocol` | 0 auto, 1 WS2915, 2 WS2805, 3 Ultra | [WS modes](WS-Modes-And-Config-Frames#ws2805-and-ws2915-emulation) |
| `preset` | 0..14 = 2.2..100 kHz, 8 = 25 kHz | [PWM presets](PWM-And-Dithering#pwm-presets) |
| `dither` | 0 on, 1 off at low levels, 2 off | [Dithering](PWM-And-Dithering#dithering) |
| `thresh` | 1..255 × 0.1 % | [Dithering](PWM-And-Dithering#dithering) |
| `feedback` | 0 red, 1 all, 2 off | [Acknowledge blinks](WS-Modes-And-Config-Frames#acknowledge-blinks) |
| `stagger` | 0 off, 1 fixed, 2 fixed + spread, 3 adaptive, 4 adaptive + spread | [Stagger](PWM-And-Dithering#stagger-and-spread-spectrum) |
| `floor` | 0 skip, 1 clamp, 2 off | [Dim floor](PWM-And-Dithering#dim-floor-and-minimum-pulse) |
| `minpulse` | 5..100 × 10 ns | [Dim floor](PWM-And-Dithering#dim-floor-and-minimum-pulse) |
| `loss` | 0 hold, 1 off, 2 fade off, 3 the signal-loss levels (fade to the stored signal-loss levels; none stored: fade dark) | [Signal loss](WS-Modes-And-Config-Frames#ws2805-and-ws2915-emulation) |
| `smooth` | 0 off, 1 WS2805, 2 all | [Smoothing](PWM-And-Dithering#gamma-and-smoothing-ws2805-input) |
| `gamma` | WS2805: 0 linear, 1 2.2, 2 2.8 | [Gamma](PWM-And-Dithering#gamma-and-smoothing-ws2805-input) |
| `scene` | power-on scene: 0 none, 1 store now | [Config frames](WS-Modes-And-Config-Frames#config-frames) |
| `scenefade` | 0..255 × 100 ms | [Config frames](WS-Modes-And-Config-Frames#config-frames) |
| `ilimit` | × 50 mA, 0 = 8 A | [Board limit](Current-Sense#what-it-does) |
| `ical` | 0 = 25/50/75/100 %, 5..100 = one level | [Calibration](Current-Sense#calibration) |
| `softstart` | 0 off, 1 on (default): the 0.3 s ramp after power-up and after a trip | [Soft start](Current-Sense#what-it-does) |

The same settings as config frames: [WS modes and config frames](WS-Modes-And-Config-Frames). In Ultra mode ESPHome
manages most of them (its values win while it runs).
