Boards covered: [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# QuinLED Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)

The QuinLED Diff-Power-UR-Digital-M is a Diff-Power receiver with one pixel output. It streams the pixels the hub sends,
or makes the strip's data itself with [local pixel effects](#local-pixel-effects). It works at any position of its
Diff-Power port, mixed with Analog-Medium and other Digital-Medium receivers; a port takes up to 8 receivers.
It exists with a CH32V203 and with a CH32V407 ([the CH32V407 version](#the-ch32v407-version)).
The Diff-Power system carries power and data over the UTP cable. The receiver listens to Ultra and reports back
over the return channel. See the [Boards overview](Boards) and [Ultra protocol](Ultra-Protocol).

## Hardware

This is the CH32V203 version; the CH32V407 version is [below](#the-ch32v407-version).

- **MCU:** WCH CH32V203.
- **Inputs / ports:** Diff-Power input and optional chain port over RJ45, with bus power, ground and output power V_B.
  Data input is PA6; replies use PA9, with input direction on PB10.
  The chain port uses FWD_EN on PA1 and DE_OUT on PA10.
- **Pixel output:** one output carrying power, data and ground. Firmware uses PA7 (SPI1_MOSI) for local pixel data,
  PB1 (MUX_SEL) for data source selection and PA8 (BLANK_N) for output blanking. There are no analog PWM output channels.
- **Current sensing:** bus current on PB0 (ADC_IN8), reported at 1.6 mA per step.
- **Voltage sensing:** PA4 (ADC_IN4) reads the bus; PA0 (ADC_IN0) reads output voltage V_B.
- **Status LED:** PB15, active high.

## Pin table

Firmware pin roles, including supply and ground. PB11 and PB14 are spare.

| Pin | Port | Function / net |
|---|---|---|
| 1 | PA0 | Output voltage V_B sense, ADC_IN0 / VB_SNS |
| 2 | PA1 | Chain-port forwarding control / FWD_EN |
| 3 | PA2 | USART2_TX, console / [TP5](Test-Pads#diff-power-ur-digital-m) |
| 4 | PA3 | Jig trigger, pull-up / TP6 |
| 5 | PA4 | Bus voltage sense, ADC_IN4 / BUS_SNS |
| 6 | PA5 | SPI1_SCK, internal only; unconnected |
| 7 | PA7 | Local pixel data, SPI1_MOSI / MOSI |
| 8 | PB0 | Bus current sense, ADC_IN8 / IS_ADC |
| 9 | PB1 | Pixel data source selection / MUX_SEL; TP8 |
| 10 | PB10 | Input direction / RS485_DE |
| 11 | PB11 | Spare; unconnected |
| 12 | PB14 | Spare; unconnected |
| 13 | PB15 | Status LED / STATUS_LED |
| 14 | PA8 | Pixel output blanking / BLANK_N; TP7 |
| 15 | PA9 | Reply / relay data, USART1_TX / TX_PA9 |
| 16 | PA13 | SWDIO / TP3 |
| 17 | PA14 | SWCLK / TP4 |
| 18 | PA10 | Chain-port direction / DE_OUT |
| 19 | VDD | 3.3 V |
| 20 | PA6 | Data input, SPI1_MISO sampler + TIM3_CH1 capture / RS485_RO |
| 21 | Exposed pad | GND |

## Test points / jig pads

There are eight pads on the bottom, TP1-TP8, in different places on the CH32V203 and CH32V407 versions;
[Test pads](Test-Pads#diff-power-ur-digital-m) shows where each one is and what it is for. TP6 is the jig pad.
PB10 controls input direction and there is no TP9 jig trigger. To reset the board, use SWD or cycle the power.
Program it over [SWD](Flashing-Over-SWD).

## Local pixel effects

The hub starts an effect with one command per segment (up to four segments on the strip). The receiver renders it
every frame, in step with the other receivers on the hub's clock, so a virtual strip across several receivers and
ports moves as one. Transitions and crossfades between effects run on the receiver.

| | CH32V203 | CH32V407 |
|---|---|---|
| Effects | 35 (ids 1-36; Pacifica, id 18, is left out for flash) | 114 (ids 1-114) |
| Palettes | 31 (ids 0-30) | 49 (ids 0-48) |
| Pixels at most (RGB / RGBW / five-channel) | 600 / 500 / 400 | 800 / 600 / 500 |

Every [pixel effect](Effects) takes a [palette](Palettes). **Effect default** keeps its designed look;
choosing another palette maps the whole palette onto the effect.
Ids are never reused, so a preset means the same effect on every receiver. The list with each effect's controls is in
[`docs/ur_digital_m-effects.md`](https://github.com/intermittech/quinled-ultra-firmware/blob/main/docs/ur_digital_m-effects.md)
and, in Home Assistant, in [Diff-Power-UR-Digital-M effects](https://github.com/intermittech/quinled-ultra-esphome/wiki/Diff-Power-UR-Digital-M-Effects).
A stored effect can start by itself at power-up while the line stays quiet, or when the frames stop. The first start
after a firmware update is not a power-up: the strip stays dark until the controller's first command.

## The CH32V407 version

- **The same board role:** one pixel output, a return channel, the same protocol, any place on a port;
  CH32V203 and CH32V407 receivers work together on one port.
- **Clock:** 200 MHz from the internal oscillator, no crystal. The receiver locks its oscillator to the hub's clock
  from the frames' time stamps.
- **Pixel output:** the MCU's own serialiser makes the strip's data.
- **More effects** (table above) and a longer strip.
- **Bootloader:** 16 KB, with the update status profile. During an update the ESP32 can ask it for its progress
  ([Updating over the data line](Updating-Over-The-Data-Line)).
- **Build:** `BOARD=3 MCU=ch32v40x` ([Building](Building)). Its pins are in the board file
  (`src/board/ur_digital_m/board.json`, binding `ch32v40x`).

## Firmware

- **Line mode:** AUTO (CONFIG **75=0**, the default) on both MCU versions. A plain pixel stream selects STREAM after at
  least four non-Ultra frames and at least 500 ms of activity; a pixel-line marker selects it at once. The receiver
  then replays the incoming waveform whatever the saved pixel count (CONFIG 66), SOURCE (CONFIG 77) or stored
  effects. Local effects and the signal-loss fallback don't take over. The decision sticks until a reboot or a
  forced mode. Valid Ultra traffic selects CHAIN, and silence leaves AUTO undecided. Forced STREAM (75=1) and CHAIN
  (75=2) keep their configured source. A STREAM port has one receiver and forwards nothing.
- **On a CHAIN port:** port 2 holds the receiver's own slot and forwards the rest (FWD_EN). In each response window
  of a valid poll it relays the answers of the receivers behind it. It does so only once its line rate is measured and its
  line trained. If the line above is still driven at the turnaround it neither relays nor answers (PIXEL BUSY).
- **Build:** `BOARD=3` (CH32V203) or `BOARD=3 MCU=ch32v40x` (CH32V407); one pixel output, local data generation and a return channel.
  Assembly definitions cover versions with and without the chain port.
- **Reply UART:** USART1, TX only, on PA9; input direction is PB10. PA10 belongs to DE_OUT, not UART RX.
- **Pins:** the table above gives this receiver's assignments. See also [Pin map](Pin-Map);
  this board uses PA8 for BLANK_N and PB1 for MUX_SEL.
- **Related:** [Building](Building), [Console](Console), [Updating over the data line](Updating-Over-The-Data-Line).
- **Telemetry (CH32V203):** for its flash this version has no POWER events, no SUPPLY dip log and no DIAG page. Its
  firmware features say so, so the hub doesn't ask. It still detects and counts supply dips (no flash erase during a
  dip, the lifetime record saved at one, STATUS's supply reason) and reports the supply impedance on its ENERGY
  page, as every board. Its diagnostics are on the [console](Console) for the [Test jig](Test-Jig). The CH32V407
  version has every page.

## Status

The board is in development. The firmware for both versions is 0.7.2, tested on the host and in the emulator.
The link timing still has to be confirmed on the first boards.
