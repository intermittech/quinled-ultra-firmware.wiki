Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Ultra protocol

How ESPHome talks to the boards in Ultra mode. The full specification, with every slot type, field and constant, is
in [quinled-ultra-protocol](https://github.com/intermittech/quinled-ultra-protocol) and its
[wiki](https://github.com/intermittech/quinled-ultra-protocol/wiki); what this firmware implements of it is in
[ULTRA_PROTOCOL.md](https://github.com/intermittech/quinled-ultra-firmware/blob/main/ULTRA_PROTOCOL.md). The C
definitions are `src/core/ultra_protocol.h` and `src/core/ultra_update.h`: byte-identical copies of the protocol
release's headers, as in the ESPHome component (a test checks it).

## In short

- **Link:** one-wire pulses like WS2805 / WS2915, on the same data line, at 800, 600, 400 or 200 kHz. A board
  detects the speed from the pulses; ESPHome picks it per port ([below](#chains-and-line-speed)).
- **Frame:** one 32-byte slot per board, then an 8-byte header as a trailer: a magic number, the version, flags,
  ESPHome's µs clock at the frame's end, and a CRC-8.
  - Each board takes the first slot of what it sees and forwards the rest, so the position on the line is the
    address.
  - Every board sees the header at the end of the frame.
- **Shared clock:** the header's time keeps every board on ESPHome's clock to ~0.1 ms, with the oscillator's
  error corrected. Transitions and effects therefore start, and stay, in step on every board.
- **Slots:** each carries a type, a target (a light, channel or output, or the whole board), a sequence number and
  a CRC-16.

  | Slot | |
  |---|---|
  | LIGHT_DEF | a light's channels, gamma, white mixing, min / max power |
  | SET | target state, transition length and curve, absolute start time |
  | CONFIG | board and channel settings (PWM, [dithering](PWM-And-Dithering#dithering), [stagger](PWM-And-Dithering#stagger-and-spread-spectrum), signal loss, current limits, the boot protocol, [soft start](Current-Sense#what-it-does), ...) |
  | SCENE | the stored power-on or signal-loss levels of a light, with the fade into them |
  | LIGHT_OPT | dim to warm |
  | IDENTIFY | blink, current calibration, dark hold |
  | PIXEL_FX | a local pixel effect on an output segment (the [Digital-Medium](Board-Diff-Power-UR-Digital-M#local-pixel-effects)) |
  | PIXEL_DATA | streamed pixel data (the Digital-Medium) |
  | POLL | a request for an answer in the response window (the return channel) |
  | NOP / DARK | nothing for this board; DARK slots fill the start-up preamble |

- **Analog effects** are made by ESPHome: a stream of SETs with transitions. The analog boards store no effects.
- **Robustness:** ESPHome sends each command several times and repeats the current state at rest. A board that
  missed something or restarted catches up within one refresh cycle.
- **Start-up:** a preamble of dark frames lets every board lock onto Ultra before commands come.
- **Unknown values:** a board ignores what it doesn't know (slot types, CONFIG ids, IDENTIFY values, flag bits).
- **Firmware updates:** update frames, marked by a header flag. See
  [Updating over the data line](Updating-Over-The-Data-Line).
- **Return channel:** for the QuinLED Diff-Power Ultra receivers only (`BOARD=2` and `BOARD=3`): after a frame
  that opens a response window, the polled receiver answers with its pages (identity, telemetry, health, its
  descriptor). The QuinLED Dig2Analog-Plus-5ch never answers: its single-ended data wire can't carry it. Its current /
  voltage sense, temperature and calibration are used on the board (protection, limits) and shown on its
  [console](Console).

## Chains and line speed

Each board forwards the line in hardware, without re-timing it, so the pulses lose a little shape at every board.
The number of boards per port therefore depends on the port type:

| Port | Boards at most | Line speed |
|---|---|---|
| QuinLED Diff-Power port (differential, over the UTP cable; 1-100 m per segment) | 8 receivers | 800 kHz; 600, 400 or 200 kHz as a fallback |
| Dig2Analog-Plus-5ch data pin | 50 boards | from the board count: 1-20 boards 800 kHz, 21-34 600 kHz, 35-50 200 kHz |

In WS mode the same pin takes up to 10 boards: [chain length in WS mode](WS-Modes-And-Config-Frames#chain-length-in-ws-mode).

Every board can sit anywhere in its chain, and the receivers mix freely on a Diff-Power port: Analog-Medium and
Digital-Medium receivers (CH32V203 or CH32V407), several of each, up to the port's 8; a ninth is refused. Each board
holds its own slot and forwards the rest. After a frame its Ultra slot plan re-arms only after 200 µs of quiet LOW
(`ULTRA_RW_REARM_US`), so it never cuts off the hub's release for the boards behind it (the WS2805 / WS2915 modes
keep their 100-150 µs frame end). A Digital-Medium relays the answers of the receivers behind it in each response
window.

ESPHome knows the port type from its configuration and refuses more boards than the port takes. The details:
[Ultra line options](https://github.com/intermittech/quinled-ultra-esphome/wiki/Ultra-Line-Options).

## Version

This firmware implements protocol 0.3 (wire VERSION 3). Protocol releases are numbered 0.x.y while nothing is
released as 1.0. The MINOR number is the wire VERSION, and a board rejects a header of another VERSION, so ESPHome and
the boards must match. The header's master and a summary of each release are in intermittech/quinled-ultra-protocol.
