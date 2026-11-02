# WS modes and config frames

## WS2805 and WS2915 emulation

The board takes one slot of the frame, as a chip would, and forwards the rest to the next board:

- **WS2805:** 40 bits (5 × 8);
- **WS2915:** 80 data bits (5 × 16) after the 32- or 26-bit header.

It shows the values with its own PWM (2.2-100 kHz, [16-bit dithering](PWM-And-Dithering#dithering)) instead of the chip's.

- **Auto-detect** (default): a frame's bit count identifies the protocol (WS2805 = 40 × m, WS2915 = 32 + 80 n or
  26 + 80 n). The board locks after 3 frames of one protocol. An Ultra frame is recognised by its header and locks
  at once.
- **Starts like a chip:** the board remembers the protocol it locked last and uses it from the first frame after
  power-up (~30 ms). A different protocol drops it.
- **Forced:** a config frame or the console (`protocol 1` WS2915, `2` WS2805, `3` Ultra) fixes the mode.
- **WS2805 input** goes through gamma (linear by default, 2.2 or 2.8) and inter-frame smoothing before the 16-bit
  output. WS2915 input is 16 bit already: its gain header is ignored.
- **Signal loss:** hold the last values (as a chip does, default), off after 2 s, fade off, or fade to the
  stored signal-loss levels (with none stored: fade dark).

With WLED: [`examples/wled-ws2805.md`](https://github.com/intermittech/quinled-ultra-firmware/blob/main/examples/wled-ws2805.md).

## Chain length in WS mode

In WS mode a data pin takes up to 10 QuinLED Dig2Analog-Plus-5ch boards in a row. The boards pass the signal on without
re-timing it, so each one adds a little distortion. Longer chains usually work, but 10 is the guaranteed limit.
For longer chains use Ultra mode: up to 50 boards per pin, and the controller lowers the line speed
([chains and line speed](Ultra-Protocol#chains-and-line-speed)). A QuinLED Dig2Analog-5ch board in between starts
the count again: its WS2805 / WS2915 chips regenerate the signal.

## Config frames

Board settings travel in the board's own slot, so any WS controller can set them. In ESPHome:

```yaml
ws2915:
  id: d2a
  ...

button:
  - platform: template
    name: PWM 25 kHz
    on_press:
      - ws2915.send_config:
          id: d2a
          command: pwm_preset
          value: 8
          # chip: 2            only the second board (left out: every board)
```

- **Format:** a 40-bit message, MAGIC (16) + CMD (8) + ARG (8) + CRC-8 (8).
  - WS2805: the five channel bytes.
  - WS2915: the first 40 of the 80 data bits; the other 40 bits carry its complement.
  - It must arrive several frames in a row. The outputs keep their levels meanwhile.
- **Stored on the board** (flash, only when a value changes), so the settings stay when another controller takes
  over. In Ultra mode ESPHome sends its own settings at every start instead.

| CMD | ESPHome `command` | Console key | Values | Default |
|---|---|---|---|---|
| 0x01 | `protocol` | `protocol` | 0 auto, 1 WS2915, 2 WS2805, 3 Ultra | auto |
| 0x02 | `pwm_preset` | `preset` | 0..14 = 2.197 kHz .. 100 kHz (8 = 25 kHz): [the presets](PWM-And-Dithering#pwm-presets) | 8 |
| 0x03 | `dithering` | `dither` | 0 on, 1 off at low levels, 2 off ([dithering](PWM-And-Dithering#dithering)) | on |
| 0x04 | `dither_threshold` | `thresh` | 1..255 = 0.1..25.5 % | 1.0 % |
| 0x05 | `feedback_channel` | `feedback` | 0 red, 1 all, 2 off | red |
| 0x06 | `stagger` | `stagger` | 0 off, 1 fixed, 2 fixed + spread, 3 adaptive, 4 adaptive + spread ([stagger](PWM-And-Dithering#stagger-and-spread-spectrum)) | 4 |
| 0x07 | `dim_floor` | `floor` | 0 skip pulses, 1 clamp, 2 off ([dim floor](PWM-And-Dithering#dim-floor-and-minimum-pulse)) | skip |
| 0x08 | `signal_loss` | `loss` | 0 hold, 1 off after 2 s, 2 fade off, 3 the signal-loss levels (fade to the stored signal-loss levels; none stored: fade dark) | hold |
| 0x09 | `identify` | (`identify` / `version` commands) | 0: blink until the next normal frame (30 s max); 1: blink the firmware version once ([Console](Console)) | |
| 0x0A | `factory_reset` | (`defaults` command) | 165 (0xA5) | |
| 0x0B | `smoothing` | `smooth` | 0 off, 1 WS2805 input, 2 all input ([smoothing](PWM-And-Dithering#gamma-and-smoothing-ws2805-input)) | 1 |
| 0x0C | `gamma` | `gamma` | WS2805 input: 0 linear, 1 2.2, 2 2.8 | linear |
| 0x0D | `min_pulse` | `minpulse` | 5..100 × 10 ns | the board's own: 100 ns on the Dig2Analog-Plus-5ch rev 0.4, 200 ns on the others |
| 0x0E | `scene` | `scene` | power-on scene: 0 none, 1 store what is shown now | none |
| 0x0F | `scene_fade` | `scenefade` | take-over fade, 0..255 × 100 ms | 1 s |
| 0x10 / 0x11 | `period_high` / `period_low` | (`period` command) | raw PWM period 1440..65535 counts | |
| 0x12 | `current_limit` | `ilimit` | [board limit](Current-Sense#what-it-does) × 50 mA, 0 = 8 A (current-sense boards) | 0 |
| 0x13 | `current_calibrate` | `ical` | 0 = 25/50/75/100 %, 5..100 = one level (current-sense boards; [calibration](Current-Sense#calibration)) | |
| 0x14 | (number 20) | `softstart` | 0 off, 1 on: the 0.3 s ramp after power-up and after a trip's retry ([Current sense](Current-Sense)) | on |
| 0x15 | (number 21) | – | the trips' [retries](Current-Sense#what-it-does): 0 never, 1..254, 255 forever (current-sense boards) | 10 |
| 0x16 | (number 22) | – | the retries' interval, 1..255 s | 1 s |

PWM presets: 2.197, 3.107, 4.395, 6.215, 8.789, 12.43, 17.58, 20, 25, 30, 35.16, 40, 50, 70.31, 100 kHz. Their native
bits, the dithering and the other output settings are in [PWM and dithering](PWM-And-Dithering).

## Acknowledge blinks

Every accepted command blinks on the status LED and the feedback channel (red at 25 %, the other channels off),
then the board goes back to normal output after 1 s. With `feedback` 2 (off) only the status LED blinks (the
outputs keep showing the frames).

| Event | Pattern |
|---|---|
| Accepted and changed | 3 fast flashes, a pause, then the value code: value + 1 blinks, long = 5, short = 1 |
| Already set | 1 short flash |
| Unknown command or value out of range | 1 long flash (1.5 s), nothing stored |
| Factory reset | the ACK twice |

Examples:

- `pwm_preset` 8 → 3 fast, 1 long + 4 short;
- `protocol` 2 (WS2805) → 3 fast, 3 short.

The same command repeated by the controller blinks once. It only counts again after a normal frame in between.

An update session's "already had this version" / "rejected" blinks are on the status LED only: see
[Updating over the data line](Updating-Over-The-Data-Line).

Example configuration: [`examples/esphome-ws-mode-config-frames.yaml`](https://github.com/intermittech/quinled-ultra-firmware/blob/main/examples/esphome-ws-mode-config-frames.yaml).
