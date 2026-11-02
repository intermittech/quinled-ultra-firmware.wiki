Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# How it works

The firmware's data path from the data input to the outputs, and the MCU mechanisms it relies on. Part of
[Development and tests](Development-And-Tests); the pins are in the [Pin map](Pin-Map) and on each board's page.

## How it works

- **Sampling the line.** The data input is sampled by the SPI peripheral in receive-only mode, into a ring buffer by
  DMA, with no CPU in the path: 36 MHz on the CH32V203, 50 MHz on the CH32V407. A timer capture on the same pin
  counts the edges. The line speed (800, 600, 400 or 200 kHz) is detected from the rising-edge periods.
- **The poll tick.** A 20 kHz interrupt (every 50 µs) notes where a frame starts and ends in the ring, copies the
  board's own slot and the header at the frame's end, keeps the 1 ms time base, sums the current sense and runs
  the fast overcurrent trip. Its worst case plus a margin stays inside one tick (7,200 cycles on the CH32V203,
  10,000 on the CH32V407: [Measurements](Measurements)).
- **Forwarding.** The board passes the line on in hardware. The firmware only decides when forwarding is open: it
  opens in a quiet LOW gap of the line, never inside a frame, and holds the board's own slot back. After a frame it
  re-arms after 200 µs of quiet LOW (WS2805 / WS2915 modes: 100-150 µs). The bootloader
  keeps forwarding too, so updates reach the boards behind it ([Updating over the data line](Updating-Over-The-Data-Line#passing-updates-down-the-line)).
- **The main loop** decodes the captured slot and header, classifies the frame (bit count and header,
  `src/core/frame_rx.c`) and acts on it:
  - WS2915 / WS2805: config frames or channel values, gamma, smoothing;
  - Ultra: the clock sync to the host's time, then the light engine (`src/core/ultra.c`) renders every light every
    1 ms in 16 bit from its SET, transition and curve;
  - an update frame: the app's update side, with the bootloader's own validators
    ([boot services](https://github.com/intermittech/quinled-ultra-firmware/blob/main/docs/boot-api.md));
  - housekeeping: the console records, the flash stores (only while the outputs are dark), the watchdog.
- **The analog outputs.** Dither and dim-floor tables, one entry per PWM period, are written to the timers' compare
  registers by DMA. Three timers run a third of a period apart (see [PWM and dithering](PWM-And-Dithering)).
- **The pixel output** (the Digital-Medium): a delay line replays the incoming stream to the strip, or the local
  effect engine writes the strip's data into the same path
  ([`docs/ur_digital_m-firmware.md`](https://github.com/intermittech/quinled-ultra-firmware/blob/main/docs/ur_digital_m-firmware.md)).
- **The return channel** (the Diff-Power receivers): after a frame that opens a response window, the polled receiver
  answers on its reply UART in its time slot. A Digital-Medium in front of it turns its port 2 around for the window
  and relays the answer up the line, once its line rate is measured and its line trained.

## Hardware mechanisms checked in the reference manual

Sources: the CH32V203 and CH32V407 reference manuals and datasheets. The MCU-specific code is in `src/mcu/<family>/`
([its interface](https://github.com/intermittech/quinled-ultra-firmware/blob/main/src/mcu/README.md)).

| Mechanism | Result |
|---|---|
| Clock, CH32V203 | 144 MHz from the internal 8 MHz oscillator (PLL × 18); no crystal. |
| Clock, CH32V407 | 200 MHz from the internal oscillator; no crystal. The receiver locks its oscillator to the hub's time stamps for the answer timing. |
| No dual-edge input capture | The general-purpose timers can't capture both edges, so the decoder oversamples with the SPI peripheral instead of measuring pulses with a timer. |
| Sampling rate | The CH32V203's SPI master runs at most at 36 MHz (144 / 4); that tolerates the oscillator's error at the WS timing corners. |
| Flash operations | Erase and program only while the outputs are dark, from SRAM, under fixed deadlines; the outputs never blink or pause for housekeeping. |
| Interrupts | QingKe V4 hardware save / restore: a C function plus `mret` is a complete handler. |
| Bootloader protection | The bootloader write-protects its own sectors at its first boot ([Flashing over SWD](Flashing-Over-SWD)). |
