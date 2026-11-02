Boards covered: [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M).

# QuinLED Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)

The QuinLED Diff-Power-UR-Analog-M is a Diff-Power receiver with five analog PWM channels (R, G, B, W1, W2).
The Diff-Power system carries power and data over the UTP cable. The receiver listens to Ultra and reports back
over the return channel. Up to 8 receivers share a Diff-Power port. Its effects come from ESPHome.
See the [Boards overview](Boards) and [Ultra protocol](Ultra-Protocol).

## Hardware design

The pin map is set, and the hardware is in design.

- **MCU:** WCH CH32V203.
- **Inputs / ports:** Diff-Power input and optional chain port over RJ45.
  Data input is PA6; replies use PA9, with input direction on PB10.
  The chain port uses FWD_EN on PA1 and DE_OUT on PA10.
- **Outputs:** five analog PWM channels; R uses PB14 (TIM1_CH2N), G PA8, B PB11, W1 PB1 and W2 PB0.
- **Current sensing:** bus current on PA7 (ADC_IN7).
- **Voltage sensing:** PA4 (ADC_IN4) reads the bus; PA0 (ADC_IN0) reads output voltage V_B.
  Voltage sampling is 1 kHz.
- **Status LED:** PB15, active high.

## Pin table

Firmware pin roles, including supply and ground. All GPIO functions are allocated.

| Pin | Port | Function / net |
|---|---|---|
| 1 | PA0 | Output voltage V_B sense, ADC_IN0 |
| 2 | PA1 | Chain-port forwarding control / FWD_EN |
| 3 | PA2 | USART2_TX, console / [TP5](Test-Pads#diff-power-ur-analog-m) |
| 4 | PA3 | Jig trigger, pull-up / TP6 |
| 5 | PA4 | Bus voltage sense, ADC_IN4 / VSENSE |
| 6 | PA5 | SPI1_SCK, internal only; no external pad |
| 7 | PA7 | Bus current sense, ADC_IN7 / ISENSE |
| 8 | PB0 | PWM W2, TIM3_CH3 |
| 9 | PB1 | PWM W1, TIM3_CH4 |
| 10 | PB10 | Input direction / DE_IN |
| 11 | PB11 | PWM B, TIM2_CH4, partial remap 2 |
| 12 | PB14 | PWM R, TIM1_CH2N |
| 13 | PB15 | Status LED, active high |
| 14 | PA8 | PWM G, TIM1_CH1 |
| 15 | PA9 | Reply / relay data, USART1_TX |
| 16 | PA13 | SWDIO / TP3 |
| 17 | PA14 | SWCLK / TP4 |
| 18 | PA10 | Chain-port direction / DE_OUT |
| 19 | VDD | 3.3 V |
| 20 | PA6 | Data input, SPI1_MISO sampler + TIM3_CH1 capture |
| 21 | Exposed pad | GND |

## Test points / jig pads

There are eight pads on the bottom, TP1-TP8 in a 2 x 4 grid; [Test pads](Test-Pads#diff-power-ur-analog-m) shows
where each one is and what it is for. Hold TP6 low for the [test mode](Test-Jig) and program the board over
[SWD](Flashing-Over-SWD). There is no TP9 jig trigger: PB10 controls input direction. To reset the board, use SWD or
cycle the power.

## Firmware

- **Build:** `BOARD=2`; five PWM channels and a return channel.
- **Reply UART:** USART1, TX only, on PA9; input direction is PB10. PA10 belongs to DE_OUT, not UART RX.
- **Pins:** the table above gives this receiver's assignments. [Pin map](Pin-Map) also covers the
  stand-alone board; receiver replies use PA9 and receiver PWM R uses PB14.
- **Related:** [Building](Building), [Current sense](Current-Sense), [PWM and dithering](PWM-And-Dithering),
  [Updating over the data line](Updating-Over-The-Data-Line).

## Status

The pin map is set and the hardware is in design. The firmware is 0.7.2, tested on the host and in the emulator, and the link
timing still has to be confirmed on the first boards.
