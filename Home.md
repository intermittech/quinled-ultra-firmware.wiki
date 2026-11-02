Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# QuinLED Ultra firmware

The firmware of the QuinLED Ultra boards: LED drivers with their own WCH microcontroller (CH32V203, or CH32V407 on
the Digital-Medium) that speak the [QuinLED Ultra protocol](Ultra-Protocol). **Firmware 0.7.2**, protocol 0.3
(wire version 3).

**Status: a source release.** 0.7.2 is tested on the host and in an emulator of the compiled code. QuinLED Dig2Analog-Plus-5ch rev 0.4 prototypes run it; hardware qualification is not finished. No signed update images or factory files are published yet; for testing, build it yourself
and flash it over SWD ([Building](Building), [Flashing over SWD](Flashing-Over-SWD)).

## What it does

- **Two ways to drive a board, on the same data line:**
  - **WS mode** (the QuinLED Dig2Analog-Plus-5ch): the board looks like a WS2915 (16-bit) or WS2805 (8-bit) chip
    to any controller (WLED, ESPHome's `ws2915:`, ...). It detects which one from the frames, remembers it, and adds
    high-frequency PWM with 16-bit dithering. See [WS modes and config frames](WS-Modes-And-Config-Frames) and
    [PWM and dithering](PWM-And-Dithering).
  - **Ultra mode:** with the [ESPHome components](https://github.com/intermittech/quinled-ultra-esphome/wiki/Ultra-Mode),
    the board is a co-processor. ESPHome sends the target state and the transition; the board computes it every
    millisecond in 16 bit, in step with every other board on a shared clock. See [Ultra protocol](Ultra-Protocol).
- **Effects:**
  - On the analog boards, ESPHome makes the effects: it sends a stream of targets with transitions, and the
    board renders them smoothly. Nothing runs an analog effect without the controller.
  - The QuinLED Diff-Power Ultra Receiver Digital-Medium runs pixel effects itself, from one command: 114 effects and
    49 palettes on the CH32V407, 35 effects and 31 palettes on the CH32V203. See
    [the board's page](Board-Diff-Power-UR-Digital-M#local-pixel-effects). Every [pixel effect](Effects) takes
    a [palette](Palettes); **Effect default** keeps each effect's designed look.
- **Power-on and signal-loss levels:** an analog board can light up with stored levels after power-up, and fade to
  stored signal-loss levels when the frames stop, until the controller takes over.
- **Forwarding:** each board passes the data on to the next one, so boards chain like WS chips. A Diff-Power port
  takes up to 8 receivers, a Dig2Analog-Plus-5ch data pin up to 50 boards in Ultra mode ([Ultra protocol](Ultra-Protocol#chains-and-line-speed))
  and up to 10 in WS mode ([chain length in WS mode](WS-Modes-And-Config-Frames#chain-length-in-ws-mode)). The
  receivers mix freely: Analog-Medium and Digital-Medium receivers at any position of a port, several of each.
- **PWM:** 2.2 kHz (native 16 bit) to 100 kHz. Staggered and adaptive phases keep the supply ripple low, and
  spread-spectrum PWM helps conducted EMC. See [PWM and dithering](PWM-And-Dithering).
- **Current sense:** a board current limit, short protection and per-channel measurement, a soft start after
  power-up and a channel health check with the calibration test. See [Current sense](Current-Sense).
- **Monitoring:** supply dips, the input energy (since boot and lifetime), the MCU temperature peak. The Diff-Power
  Ultra receivers report them over the return channel; every board sends them on its [console](Console).
- **Test jig mode:** hold [TP6](Test-Pads) low and each channel lights in turn, with the measured currents on the console.
  The pad's gesture resets a running board to factory settings. See [Test jig](Test-Jig).
- **Updates over the data line:** ESPHome sends "update all receivers on this port", and every bootloader and app
  passes updates on to the boards behind it. See [Updating over the data line](Updating-Over-The-Data-Line).

## Boards

See [Boards](Boards) for the board roles; each board has its own page with its pins.

| Board | Firmware | MCU | Status |
|---|---|---|---|
| [QuinLED Dig2Analog-Plus-5ch](Board-Dig2Analog-Plus-5ch) | `BOARD=1` | CH32V203 | Rev 0.4 prototypes |
| [QuinLED Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](Board-Diff-Power-UR-Analog-M) | `BOARD=2` | CH32V203 | In development |
| [QuinLED Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](Board-Diff-Power-UR-Digital-M) | `BOARD=3` | CH32V203, or CH32V407 (`MCU=ch32v40x`) | In development |

An image for one board type, MCU or revision never installs on another: the bootloader checks the exact target.
CH32V203 and CH32V407 boards work together on one line.

## Pages

- Users: [Updating over the data line](Updating-Over-The-Data-Line) · [WS modes and config frames](WS-Modes-And-Config-Frames) ·
  [PWM and dithering](PWM-And-Dithering) · [Console](Console) ([full console](Console-Full), [status fields](Console-Status)) ·
  [Current sense](Current-Sense) · [Pixel effects](Effects) · [Palettes](Palettes)
- Protocol: [Ultra protocol](Ultra-Protocol)
- Developers: [Pin map](Pin-Map) · [Test pads](Test-Pads) · [Test jig](Test-Jig) · [Building](Building) · [Flashing over SWD](Flashing-Over-SWD) ·
  [Development and tests](Development-And-Tests) ([how it works](How-It-Works), [tests](Tests),
  [measurements](Measurements), [code order](Code-Order-And-Repro))
- Maintainers: [Releases and signing](Releases-And-Signing)
