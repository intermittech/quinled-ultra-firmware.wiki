Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Test jig

The firmware has a test mode for production and quick checks: the board shows that it booted and that every
channel works, and reports each channel's current. The fixture is the same on the Dig2Analog-Plus-5ch and the
QuinLED Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M), and it needs no programmer. The
QuinLED Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M) has the same pad and verdict on its pixel
strip, with its own pattern and record: [The Diff-Power-UR-Digital-M](#the-diff-power-ur-digital-m).

## Wiring

Where the pads are on each board: [Test pads](Test-Pads).

| Pad | Signal | |
|---|---|---|
| TP2 | GND | |
| TP5 | console TX (PA2), 115200 8N1, 3.3 V | the board's `jig` line, to the jig PC |
| TP6 | PA3, internal pull-up (the full console's RX in bench builds) | **held low starts the test mode**: grounded, or a UART break from the jig PC |
| TP9 | PB10, internal pull-up, 5 V tolerant | Dig2Analog-Plus-5ch only: grounding it works too |

Pins: [Pin map](Pin-Map). Power the board as usual (power input or data/power connection) with a strip, or a load, on each
channel.

A jig PC with a USB-UART: TX of the adapter to TP6, RX to TP5, GND to GND. It holds a break for the whole test
(pyserial: `ser.break_condition = True`) and reads the lines on TP5; the board keeps sending while the break is held.
An adapter that is attached and idle never starts the test mode (its TX idles high).

## What the board does

- **The pad:** TP6 (or TP9) low for 50 ms in a row turns the test mode on. It is checked every millisecond from
  power-up on, so the jig can hold it before or after the board is powered (before is better: see the factory reset
  below). The release console takes no input ([Console](Console)): TP6 is a plain input, and console traffic
  can't hold it low for 50 ms (a byte is 87 us). In a bench build with the full console TP6 is its RX too, and counts
  only while no byte arrives on the console: a grounded pad or a break delivers at most one byte,
  ordinary console traffic keeps delivering, so typing or pasting never starts it. Released for 50 ms in a row turns
  it off again: the board goes back to normal operation without a reboot. An open pad reads high (pull-up).
- **The pattern:** all off for 100 ms (the current sense's zero), then R, G, B, W1 and W2 in turn at 33 % for 280 ms
  each, one channel at a time. A cycle of all five takes 1.5 s and repeats while the pad is held. 33 % is bright
  enough to see and easy on the jig's supply.
  - It goes through the normal output path: PWM frequency, [dithering](PWM-And-Dithering#dithering), [staggered phases](PWM-And-Dithering#stagger-and-spread-spectrum) and spread spectrum as set,
    and the board [current limit](Current-Sense#what-it-does) and the short-circuit / overload trips stay active.
- **The data line:** frames are decoded and forwarded as usual, so a jig can test chaining too. They don't change
  the outputs while the pad is held.
- **The measurement:** each channel's current over the last 20 ms of its step, minus the board's own current. A
  channel passes when it is within 50 mA ... 3 A at 33 % (about 0.15 ... 9 A at 100 %): below, the output or load is open; above, shorted or the wrong load.
- **Status LED:** on, off in each cycle's first 100 ms, until the first cycle is measured. Then it shows that
  cycle's verdict until the next: **steady on = PASS, blinking 5 times a second = FAIL**. A jig without a PC can
  read it by eye. An overcurrent pattern or a config acknowledgement takes over the status LED while it plays
  ([Current sense](Current-Sense)).

## The `jig` line

After every cycle the board prints one line on TP5:

```
jig cycle=2 PASS fail=0 a=0.49/0.49/0.49/0.40/0.40 supply=24.00 uid=305419896,2596069104,253635900 fw=0.7.0
jig cycle=3 FAIL fail=2 a=0.49/0.00/0.49/0.40/0.40 supply=24.00 uid=305419896,2596069104,253635900 fw=0.7.0
```

Every channel of the first line is within 50 mA ... 3 A: PASS. In the second, G's load is open (0.00 A): FAIL with
`fail=2`. (Both lines come from the firmware's simulated board; real currents depend on the strips or loads.)

| Field | |
|---|---|
| `cycle` | complete cycles since the test mode started |
| `PASS` / `FAIL` | every channel within 50 mA ... 3 A, or not |
| `fail` | the failing channels: R 1, G 2, B 4, W1 8, W2 16, added up |
| `a` | each channel's current at 33 % in A, R / G / B / W1 / W2 |
| `supply` | the supply in V (0.00 = not read) |
| `uid` | the chip's unique id: three 32-bit words, decimal |
| `fw` | the firmware version (the rest of the line) |

The format is fixed (jig software parses it). The console also prints `test mode: on` / `test mode: off` when the mode
starts and ends, and `status` shows `test_mode=on`.

## A quick check by eye

1. Hold TP6 low (or ground TP9 on a Dig2Analog-Plus-5ch) and power the board.
2. Within a second: each strip lights up to a third in turn, R → G → B → W1 → W2, after a short dark gap.
3. After the first cycle (1.5 s): status LED steady = PASS, blinking = FAIL.
4. Release the pad: the board takes the data line again.

The cycle time and the level are firmware constants (`TJ_CYCLE_MS`, 1–2 s, and `TJ_PEAK_PCT`, 33 %;
`src/core/testjig.h`).

## The Diff-Power-UR-Digital-M

Both versions (CH32V203 and CH32V407), the same fixture: TP2, TP5, TP6 ([Test pads](Test-Pads#diff-power-ur-digital-m)).

- **The pad:** TP6 low (grounded, or a UART break) for 50 ms in a row turns the test mode on, 50 ms high turns it
  off again, without a reboot. This board has no factory-reset gesture.
- **The pattern:** six 250 ms steps, 1.5 s a cycle: all off (the zero), then R, G, B, W1 and W2 in turn, each on the
  first 16 pixels at 25 % (raw, no gamma, no limiter), the other channels off. Any strip draws about 80 mA at most.
  Channels the chip doesn't have stay dark.
- **The data line:** frames are still decoded, answered and applied, and forwarded as usual; the strip shows the
  pattern. On release a black frame is latched, then the scene or the stream comes back. A calibration asked for
  meanwhile is refused (busy).
- **The measurement:** the board's bus current (its ~64 ms average) at the end of each step, minus the zero step's.
  A channel passes within 5 ... 400 mA: below, nothing lit (the data path or the strip open); above, more than the
  pattern can draw (a short or the wrong load). Only the chip's channels are judged.
- **Status LED:** as on the analog boards: off in each zero step until the first verdict, then **steady on = PASS,
  blinking 5 times a second = FAIL**.
- **The record:** after every cycle one `j` [console record](Console) instead of the `jig` line:
  `j05,0,<cycle>,<fail>,<R>,<G>,<B>,<W1>,<W2>*<CRC8>`, hexadecimal like every record, the currents in mA
  (signed, 32-bit two's complement), `fail` as in the `jig` line (0 = PASS). The supply is in the `r` record,
  the unique id in `i` (at boot), the version in `b`; the test mode's start and end are `X` records.

## A board that stays in recovery (the write protection)

The bootloader write-protects its own sectors (0-1) at the board's first boot after the factory hex,
before any app runs, then resets once and reads the option bytes back ([Flashing over SWD](Flashing-Over-SWD)).
If it can't (a supply below the PVD, option bytes that don't read back against their inverses, a write or read-back
error, or a chip that is read-protected), **the board stays in recovery**: outputs dark, the status LED blinking
slowly (1 s on, 1 s off). It never runs the app unprotected.

What the jig sees:

| Check | A protected board | A board in recovery |
|---|---|---|
| TP5 | the app's [console records](Console) (boot, then one each second), the `jig` lines in test mode; the event "bootloader protected" | only the bootloader's lines: `QDBL action 00000004` (recovery), `app version ...`, `protection ...`; no app records, no `jig` line (the test mode is the app's) |
| The outputs | the test pattern | dark |
| The status LED | the verdict (steady or 5 blinks a second) | a slow blink, 1 s on / 1 s off |
| FLASH->WPR (`wrp = verify`) | sectors 0-1 protected, RDPR 0xA5 | sectors 0-1 still open (bits 0-1 set), or not as written |

`protection 5053000A`: the options were written but didn't read back as written (or the write failed);
`protection 50530008`: the option bytes didn't read back against their inverses (nothing written). Any other value:
the supply was too low, or the chip is read-protected (RDPR not 0xA5).

How to recover:

1. **The supply first:** fix it and power the board up again. The bootloader tries again at every boot while sectors
   0-1 are open; nothing else is needed when the first attempt only lacked supply.
2. **Still in recovery:** over SWD, erase the whole chip and program the factory hex again, then boot it again
   ([Flashing over SWD](Flashing-Over-SWD#steps-factory-hex)). Check the option bytes in WCH-LinkUtility (RDPR 0xA5,
   USER / DATA as the other boards).
3. **Read-protected** (RDPR not 0xA5: a supply cut during the option rewrite): the bootloader never touches such a
   chip. The SWD erase lifts the read protection; then program the factory hex again.

## Factory reset with the pad

TP6 on both analog boards (TP9 too on the Dig2Analog-Plus-5ch): a factory reset without a programmer. On a board that is already
running (the pad not held at power-up):

1. Hold the pad low for 5 s or longer. Test mode runs meanwhile; after 5 s the status LED blinks fast (10 per second): armed.
2. Release it, and within 5 s
3. hold it low again for 1 s.

The board then does a factory reset, as the factory-reset [config frame](WS-Modes-And-Config-Frames#config-frames) (or the bench console's `defaults`): the
settings (the current limit and the soft start included), the power-on and signal-loss levels, and the calibration with its
history; the current sense's learned model starts again. It blinks the factory pattern and prints `factory reset (jig pad)`.

The lifetime record (the odometer: energy, hours, power-ups, trips, dips, peaks, watchdog resets and updates) is kept,
as through a firmware update; so is the energy since power-up, which counts on until the next power cycle.

A jig never does this: it holds the pad from power-up (never counted), or holds it once and lets go. A first hold
under 5 s, no second hold within 5 s, or a second hold under 1 s does nothing. (A jig that contacts a board that is
already running would show the armed blink instead of the verdict after 5 s: power the board with the pad held.)
