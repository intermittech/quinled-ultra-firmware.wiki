Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M).

# Current sense

The QuinLED Dig2Analog-Plus-5ch rev 0.4 measures its own input current on PA7. Every firmware build for it includes
current sensing.

**Local only.** The board uses what it measures itself for protection, the limit and automatic dimming, and its console
`status` shows it. It can't report it to ESPHome or Home Assistant: the Dig2Analog-Plus-5ch's data line is one-way.
Reporting back is for QuinLED Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M) only.

## What it does

- **Measures** the board's input current (LEDs + logic) every 50 µs, averaged per millisecond. That is exact at
  every PWM frequency.
- **Board limit:** above the limit, all five channels are dimmed by the same factor, so the colour stays.
  - The limit in effect is the lowest of: the board rating (8 A), your limit, and the firmware safety limit (fixed in the firmware; on this board it is above the rating).
  - Your limit comes from a [config frame](WS-Modes-And-Config-Frames#config-frames) or the console (`ilimit`, × 50 mA), or in Ultra mode from ESPHome's
    `max_board_current`.
  - If the connected load can never reach it, `status` says so and the limiter never acts.
- **Channel limits:** each channel has its own ceiling, separate from the board limit (Dig2Analog-Plus-5ch rev 0.4:
  R / G / B 3 A, W1 / W2 5 A). In Ultra mode, with ESPHome's `channel_current`, a channel is held at its
  `max_channel_current` (at most its own ceiling; 0 or none = the ceiling).
- **Shorts:** two samples (50-100 µs) above the firmware short-circuit threshold switch every output off at once, ~200 µs after the
  fault.
  - An overload the limit can't hold (e.g. LED+ shorted to ground) switches off after 200 ms.
  - The board retries after 1 s, 10 times. After the last retry the outputs stay off, and the event log says "off: retries used up", until a new command or frame
    value (a new colour, an effect, a light switched), or a power cycle. A minute without a trip starts the count
    again.
  - **The retry policy** is a setting: config frames 0x15 (the count: 0 never retry, 1-254, 255 forever) and
    0x16 (the interval, 1-255 s), or ESPHome (Ultra CONFIG 24: count | interval << 8). Stored like the other
    settings. `status` shows it (`retry 10 x 1 s`).
- **Per-channel model:** the current of each channel at 25 / 50 / 75 / 100 %. With it, the limit follows colour
  changes at once, the adaptive PWM [stagger](PWM-And-Dithering#stagger-and-spread-spectrum) uses the real currents as weights, and the board knows what is
  connected.
- **Soft start:** after power-up (the first light) and after a trip's retry, the outputs ramp from 20 to
  100 % over 0.3 s, starting 0-100 ms late (each board its own delay, from its chip's unique id). A line of boards on
  one supply (or a Diff-Power port) then doesn't switch its whole load on at once. It is on by default. `set softstart 0`,
  a config frame or ESPHome (Ultra CONFIG 23) turn it off, and the setting is stored.
- **Energy:** the input energy, supply voltage × current, since boot and over the board's life (console
  `energy`).

## Status LED

The board also signals an overcurrent on its status LED (PB15; the LED on the board, not the
strip).

| Status LED | Meaning | Kept after it ends |
|---|---|---|
| Fast blink, 5 per second (100 ms on / 100 ms off) | the board limit is dimming the outputs: your limit (`ilimit`, `max_board_current`) or the 8 A rating | 3 s |
| Double flash (2 × 100 ms, every 0.8 s) | a short or an overload switched the outputs off, and the board is waiting to retry | 10 s after the outputs are back |

- Every pattern starts with a flash and lasts at least its hold time, so even a brief limit is seen.
- A config acknowledgement, identify or the version blink takes over the status LED from a limit blink while it plays. A trip takes
  over the status LED from all of them.
- A per-channel limit doesn't count (it shows as `channel-limiting` in the power events).
- After a calibration test that found something, the status LED blinks a code once: one 1.5 s flash, then 1-5 short =
  the first channel with a finding (R, G, B, W1, W2), 1 long + 1 short (code 6) = current while every output is off. Only the status LED blinks;
  the strip does not.
- The same code also comes when the running model finds current while every output is off (an output stuck on:
  code 6), when a calibration test is suggested (the model drifted for 5 min lit: code 7), when a test stopped early
  or was not taken (no output drew 20 mA, or the current did not change: code 8), when the bootloader's protection failed (code 9) and when the MCU die passes 95 °C (code 10, a warning:
  nothing dims; again below 85 °C). Each once, when it starts.
- It is a local signal: nothing is reported. `status` shows the reason (see below).
- The case has no window for the status LED: you see it with the lid off.

## Calibration

The model can be measured (visible, ~1 s per board) or learned (invisible, from normal content).

| From | How |
|---|---|
| ESPHome (Ultra mode) | the action `ultra_line.calibrate_current` (e.g. a button): the line goes dark, its boards are measured one after the other (~1.4 s each), then the lights fade back |
| ESPHome (WS mode) | `ws2915.send_config` with `command: current_calibrate`, `value: 0` |
| Console | `set ical 0` (or 5..100 for one level only) |

Run it after installing or changing what is connected. Without it, the board learns the model from normal content
and keeps refining it after a calibration too.

## Channel health

Display only: nothing here changes the outputs.

- **With the calibration test,** each channel against the test stored before it:
  - `none`: nothing connected (under 20 mA at 100 %), and nothing was there before;
  - `ok`;
  - `FAULT:rise`: the current didn't rise with the level (an output stuck partly on);
  - `FAULT:high` / `FAULT:low`: 30 % and 50 mA above / below the test before (a strip swapped, segments out);
    `FAULT:low` also when a channel lost its load.
- **Current while dark:** the test's first step measures the board with every output off. 50 mA more than at the
  test before (100 mA without one) means current flows where none should: an output stuck on or leakage.
- **While running,** once a second: the model the board keeps learning against the stored test, per channel in %;
  from ±25 % it counts as drift (e.g. "W1: +35 %"). And the current with every output off, from the zero tracking.
- Shown in `status` (`health_test`, `health_model`; [Console](Console)) and, after a test, as a status LED code (above). A
  Diff-Power-UR-Analog-M reports the same (the HEALTH page).

## Status

The console's `status` shows:

- the current, the peak, the zero offset and the limit in effect (in A, e.g. `current=5.42 A`);
- trips and their cause;
- the status LED overcurrent signal: `overcurrent_led=` (off / limit / trip with its cause, since when, and "board limit
  active" / "outputs off" or the hold left);
- the power events: `power_state` (limiting, tripped with the retry time, channel-limiting), `power_events` (limit
  events, overload and short-circuit trips since boot, and which are latched), `power_last_limit` and `power_last_trip`
  (how long ago, the current, the trip's cause). A limit event is one stretch of limiting (2 s quiet ends it). On a
  Diff-Power-UR-Analog-M the same state goes back to the controller, so Home Assistant can show it; the
  Dig2Analog-Plus-5ch keeps it local;
- per channel, the measured current and the model state: `channel R/G/B/W1/W2=1.00/1.10/1.20/2.30/2.25 A
  (calibrated)`. Examples of every line: [Console](Console).

## Building

The current sense is part of every build (the release image `-rev04` included).
