Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch).

# QuinLED Dig2Analog-Plus-5ch

The QuinLED Dig2Analog-Plus-5ch is a stand-alone 5-channel analog LED board (R, G, B, W1, W2).
It listens to Ultra but cannot talk back, and it is not part of the Diff-Power system.
In Ultra mode up to 50 boards chain on one data pin, and ESPHome picks the line speed from the number of boards
([Ultra protocol](Ultra-Protocol#chains-and-line-speed)). In WS mode a data pin takes up to 10 boards
([chain length in WS mode](WS-Modes-And-Config-Frames#chain-length-in-ws-mode)). Its effects come from ESPHome.
See the [Boards overview](Boards) and [Ultra protocol](Ultra-Protocol).

## Hardware

- **MCU:** WCH CH32V203.
- **Inputs / ports:** data/power input and output connections, plus a power input.
  DIN is PA6; firmware controls forwarding with FWD_EN on PA1.
- **Outputs:** five analog PWM channels: R, G, B, W1 and W2, with LED power. Each channel has its own maximum current:
  R, G and B 3 A each, W1 and W2 5 A each (rev 0.4). The board as a whole has a separate limit of 8 A.
- **Current sensing:** board input current on PA7 (ADC_IN7). See [Current sense](Current-Sense).
- **Voltage sensing:** PA4 (ADC_IN4) reads the supply.
  PA0 (ADC_IN0) is the spare 0–3.3 V input on [TP8](Test-Pads#dig2analog-plus-5ch). Both are read every 1 ms; values are available in the
  [console](Console), since the board has no return channel.
- **Status LED:** PB15, active high.

## Pin table

Firmware pin roles, including supply and ground. PA5 has no external connection.

| Pin | Port | Function / net |
|---|---|---|
| 1 | PA0 | Spare analog input, ADC_IN0 / TP8 |
| 2 | PA1 | Forwarding control / FWD_EN |
| 3 | PA2 | USART2_TX, console / TP5 |
| 4 | PA3 | Jig trigger (pull-up); USART2_RX in full-console bench builds / TP6 |
| 5 | PA4 | Supply voltage, ADC_IN4 / VSENSE |
| 6 | PA5 | SPI1_SCK, internal only; unconnected |
| 7 | PA7 | Board current, ADC_IN7 / ISENSE |
| 8 | PB0 | PWM W2, TIM3_CH3 / PWM_W2 |
| 9 | PB1 | PWM W1, TIM3_CH4 / PWM_W1 |
| 10 | PB10 | Alternative jig trigger (pull-up) / TP9 |
| 11 | PB11 | PWM B, TIM2_CH4, partial remap 2 / PWM_B |
| 12 | PB14 | Unconnected; firmware input with pull-down |
| 13 | PB15 | Status LED / STATUS |
| 14 | PA8 | PWM G, TIM1_CH1 / PWM_G |
| 15 | PA9 | PWM R, TIM1_CH2 / PWM_R |
| 16 | PA13 | SWDIO / TP3 |
| 17 | PA14 | SWCLK / TP4 |
| 18 | PA10 | Unconnected; firmware input with pull-down |
| 19 | VDD | 3.3 V |
| 20 | PA6 | Data in, SPI1_MISO sampler + TIM3_CH1 capture / DIN |
| 21 | Exposed pad | GND |

## Test points / jig pads

There are nine pads on the bottom, TP1-TP9; [Test pads](Test-Pads#dig2analog-plus-5ch) shows where each one is and
what it is for. Hold TP6 or TP9 low for the [test mode](Test-Jig) and program the board over
[SWD](Flashing-Over-SWD). To reset it, use SWD or cycle the power.

## Firmware

- **Build:** `BOARD=1`; five PWM channels, no return channel and no reply UART in use. It always forwards.
- **Pins:** [Pin map](Pin-Map). PWM R is PA9 and the extra jig pad is PB10 on this board.
- **Use:** [WS modes and config frames](WS-Modes-And-Config-Frames), [PWM and dithering](PWM-And-Dithering).
- **Build / update:** [Building](Building), [Updating over the data line](Updating-Over-The-Data-Line).

## Status

The boards are rev 0.4 prototypes, and the hardware and pin assignments are frozen. The prototypes run firmware 0.7.2, tested on the host and in the emulator; hardware qualification is not finished.
