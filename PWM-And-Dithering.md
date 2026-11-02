# PWM and dithering

How the board turns each channel's 16-bit level into PWM: the frequency presets, 16-bit dithering, the dim floor, the
staggered and spread-spectrum phases and, for WS2805 input, gamma and smoothing. It is the same in every mode (WS2805,
WS2915, Ultra).

**The output path:** WS2805 gamma → inter-frame smoothing → 16-bit dither → the dim floor → one table entry per PWM
period, written by DMA into the timers ([How it works](How-It-Works)).

| Setting | Config frame (WS mode) | Console key | Ultra CONFIG id |
|---|---|---|---|
| [PWM preset](#pwm-presets) | 0x02 `pwm_preset` | `preset` | 1 |
| [Raw PWM period](#pwm-presets) | 0x10 / 0x11 `period_high` / `period_low` | `period` command | 2 |
| [Dithering](#dithering) | 0x03 `dithering` | `dither` | 3 |
| [Dither threshold](#dithering) | 0x04 `dither_threshold` | `thresh` | 4 |
| [Dim floor](#dim-floor-and-minimum-pulse) | 0x07 `dim_floor` | `floor` | 5 |
| [Minimum pulse](#dim-floor-and-minimum-pulse) | 0x0D `min_pulse` | `minpulse` | 6 |
| [Pulse-skip rate](#pulse-skip-rate) | – | – | 25 (Ultra mode only, not stored) |
| [Stagger](#stagger-and-spread-spectrum) | 0x06 `stagger` | `stagger` | 7 |
| [Smoothing](#gamma-and-smoothing-ws2805-input) | 0x0B `smoothing` | `smooth` | – |
| [Gamma](#gamma-and-smoothing-ws2805-input) | 0x0C `gamma` | `gamma` | – (each light's LIGHT_DEF) |

- **WS mode:** [config frames](WS-Modes-And-Config-Frames#config-frames) or the
  [full console](Console-Full#setting-keys); stored on the board.
- **Ultra mode:** ESPHome sends them ([its board settings](https://github.com/intermittech/quinled-ultra-esphome/wiki/Ultra-Board-Settings);
  the [CONFIG ids](https://github.com/intermittech/quinled-ultra-protocol/wiki/Config-Ids)); its values win while it
  runs.

## PWM presets

The PWM counts at 144 MHz, so a period has 144 MHz ÷ f native steps. Below 16 native bits the board dithers to 16
bit.

| Preset | PWM | Native bits |
|---|---|---|
| 0 | 2.197 kHz | 16.0 |
| 1 | 3.107 kHz | 15.5 |
| 2 | 4.395 kHz | 15.0 |
| 3 | 6.215 kHz | 14.5 |
| 4 | 8.789 kHz | 14.0 |
| 5 | 12.43 kHz | 13.5 |
| 6 | 17.58 kHz | 13.0 |
| 7 | 20 kHz | 12.8 |
| 8 | **25 kHz (default)** | 12.5 |
| 9 | 30 kHz | 12.2 |
| 10 | 35.16 kHz | 12.0 |
| 11 | 40 kHz | 11.8 |
| 12 | 50 kHz | 11.5 |
| 13 | 70.31 kHz | 11.0 |
| 14 | 100 kHz | 10.5 |

**A raw period** can be set instead: 1440..65535 counts of 144 MHz, any frequency from 2.197 to 100 kHz (0 = use the preset).

## Dithering

Each channel's 16-bit level becomes a short table of PWM periods (12 at 25 kHz, 50 at 100 kHz) whose average is the
level, so the light has 16-bit steps at every preset.

| `dither` | |
|---|---|
| 0 | on (the default) |
| 1 | off at low levels, below the threshold ("camera mode") |
| 2 | off |

- **Threshold** (`thresh`, for 1): 1..255 = 0.1..25.5 %, default 1.0 %.
- **Why off at low levels:** the dither's slow ripple (~2 kHz) can show as faint banding on video. ESPHome's camera
  mode raises the PWM to 50 kHz and turns dithering off below 3 %
  ([ESPHome: camera mode](https://github.com/intermittech/quinled-ultra-esphome/wiki/Ultra-Board-Settings#home-assistant-camera-mode-pwm-frequency-and-stagger)).

## Dim floor and minimum pulse

Pulses shorter than the minimum pulse (`minpulse`, 5..100 × 10 ns = 50 ns..1 µs) are handled by the dim floor. The
default is the board's own: 100 ns on the QuinLED [Dig2Analog-Plus-5ch](Board-Dig2Analog-Plus-5ch) rev 0.4 (it can be set down to 50 ns) and 200 ns on the other boards until they are bench-tested. A board keeps a
minimum pulse it has stored; a factory reset brings back its default.

| `floor` | Below the minimum pulse |
|---|---|
| 0 | skip pulses (the default): every pulse at least the minimum, fewer of them (at ≥ 2.0 kHz; 1.55 kHz at preset 1), the levels monotonic |
| 1 | clamp to the minimum pulse |
| 2 | off: the dim floor does nothing |

The same floor applies to the off-time near 100 %. With spread spectrum (periods ±6 %), a period whose pulse would be
just under the minimum gets one minimum pulse (none when less than half of it is due), and the rest is carried to the next
period. From the minimum pulse up, every period carries its pulse, so a slow fade has no steps there. The PWM tables
change while the timers play them. Every entry is written once, with its final value.

## Pulse-skip rate

Below the minimum pulse, pulse skipping (`floor` 0) sends fewer full-size pulses, so the light also flickers at the
rate those pulses come. Ultra CONFIG 25 sets how slow that rate may get: 2000 Hz (the default) or 1000 Hz. At 1 kHz the
lowest level is about half the 2 kHz level, still with full-size pulses. The PWM tables hold at most 64 periods, so
from 64 kHz PWM up the slowest rate is the PWM frequency / 64 (70.31 kHz: 1.10 kHz, 100 kHz: 1.56 kHz). The console's I
record shows the rate set and the slowest rate the tables play now.

| 25 kHz, spread spectrum, 100 ns | Table | Slowest rate | Lowest level |
|---|---|---|---|
| 2 kHz (default) | 32 periods | 2.27 kHz | 0.024 % |
| 1 kHz | 50 periods | 1.00 kHz | 0.010 % |

A board whose descriptor lacks the PWM flag SKIP_RATE (16) stays at 2 kHz; ESPHome then does not send CONFIG 25. At
3.107 kHz (preset 1) the dither's 2-period table sets the rate: 1.55 kHz at the 2 kHz setting.

## Stagger and spread spectrum

Three timers run a third of a period apart (R, B, W1 start at 0, 1/3, 2/3), so no two channels turn on together.

| `stagger` | |
|---|---|
| 0 | off |
| 1 | fixed thirds |
| 2 | fixed + spread spectrum |
| 3 | adaptive |
| 4 | adaptive + spread spectrum (the default) |

- **Adaptive:** TIM2 / TIM3 move to the phases with the least LED_+ ripple current for the current colour mix,
  slewing gradually without visible steps. The channels' currents weight the search: the
  [current sense](Current-Sense)'s per-channel model, or the configured channel currents.
- **Spread spectrum:** every period ±6 %, with the exact duty per period; it lowers conducted EMC.

## Gamma and smoothing (WS2805 input)

- **Gamma** (`gamma`): WS2805's 8-bit input through 0 linear (the default), 1 gamma 2.2 or 2 gamma 2.8, to 16 bit.
- **Smoothing** (`smooth`): fades between frames, 0 off, 1 WS2805 input (the default), 2 all input.
- WS2915 input is 16 bit already. In Ultra mode each light's gamma comes with its LIGHT_DEF, and the board renders
  fades itself.
