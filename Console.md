Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Console

The console pages: [the release console](Console) · [the full console (bench builds)](Console-Full) · [the status fields](Console-Status).

A UART console for diagnostics and the production jig: the bottom [test pads](Test-Pads), 3.3 V logic, 115200 8N1. Use a 3.3 V
USB-UART adapter (or the WCH-LinkE's UART).

| Pad | Signal |
|---|---|
| TP5 | board TX (to the adapter's RX) |
| TP6 | the test jig's pad: held low, it starts the test mode ([Test jig](Test-Jig)); the full console's RX (bench builds) |
| TP2 | GND |

## The release console: it only sends

The release console takes no input: every setting goes over the data line ([config frames](WS-Modes-And-Config-Frames#config-frames) in WS
mode, with their blink acknowledgement; Ultra CONFIG / IDENTIFY from ESPHome). Connect TP5 and GND and the board sends
short machine-readable records, each on its own line with a checksum:

- at power-up a boot record (`B`; the Digital-Medium `b`) and its unique identity (`i`);
- every second a real-time record (`R` on the analog boards, `r` on the Digital-Medium): the link, the supply, the
  current, the outputs, the CPU load, the MCU temperature;
- after the first valid measurements, and then every minute, a full dump: the settings in effect and stored, the
  limits and calibration, the counters, health, lifetime and energy, the power events, the supply dips, the event
  log, the stored power-on and signal-loss levels, the limits (`Y`; the Digital-Medium `y`) and the input line's
  statistics (`K`). The same dump comes at once after a setting changes, behind an `X` CONFIG_CHANGED. The CH32V203
  Digital-Medium sends neither `y`, `K` nor CONFIG_CHANGED, and no power events `P` or supply dips `v`, for lack of flash
  room. Its supply summary `V` has the dip count and the supply impedance, and its lifetime record `L` has the last dip;
- messages (`X`): a flash error, the test mode on / off, the jig pad's factory reset, an
  [update](Updating-Over-The-Data-Line);
- in test mode only the test jig's results ([Test jig](Test-Jig)): the analog boards' `jig` lines as plain text, the
  Digital-Medium's `j` records.

A record is `<type>07,<index>,<values>*<CRC8>`: the record type, the schema (07), the index, the values in hexadecimal and a
CRC-8. The field list, with names, units and scales, is in one file,
[`tools/console_schema.json`](https://github.com/intermittech/quinled-ultra-firmware/blob/main/tools/console_schema.json).
The format is in [`docs/console-format.md`](https://github.com/intermittech/quinled-ultra-firmware/blob/main/docs/console-format.md).
To decode a capture:

```bash
python tools/decode_console.py capture.txt      # one JSON object per record
```

The release does not read the settings back as text and has no typed commands or backup / restore line. Those are the
[full console](Console-Full)'s, in bench builds. No setting is console-only.

## The version as blinks

On the feedback channel (red at 25 %) and the status LED:

- 3 fast;
- the major, minor and patch numbers, each as a value code (n + 1 blinks: long = 5, short = 1, 1.2 s apart);
- for a pre-release: alpha 1 short, beta 2 short, rc 3 short.

Example: 0.7.2 = 3 fast · 1 short · 1 long 3 short · 3 short.

Ways to start it:
- `version` on the full console (bench builds);
- in Ultra mode, ESPHome's `ultra_line.show_version` (IDENTIFY 5);
- in WS mode, a config frame `identify` with value 1.

## More

- [The full console (bench builds)](Console-Full): its commands, `watch`, and the setting keys of `set`.
- [The status fields](Console-Status): every line of the full console's `status`, the test jig's line, the
  overcurrent signal and the power events.
