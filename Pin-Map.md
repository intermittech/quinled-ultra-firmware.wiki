Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M).

# Pin map

The **QuinLED Dig2Analog-Plus-5ch rev 0.4**, the only revision built, uses a WCH CH32V203. The firmware's
master copy is the board file `src/board/d2a_plus/board.json` with the MCU binding in `src/mcu/ch32v20x/`.
Where the test pads (TP1-TP9) are and what each is for: [Test pads](Test-Pads).
The receivers' pins are on their own pages: [Diff-Power-UR-Analog-M](Board-Diff-Power-UR-Analog-M#pin-table),
[Diff-Power-UR-Digital-M](Board-Diff-Power-UR-Digital-M#pin-table).

| Pin | Port | Function | Net |
|---|---|---|---|
| 20 | PA6 | Data-In: SPI1_MISO sampler (36 MHz) + TIM3_CH1 capture (edge source for forwarding) | DIN |
| 2 | PA1 | forwarding control: GPIO written by DMA on TIM4 CC2 | FWD_EN |
| 15 / 14 | PA9 / PA8 | PWM R / G: TIM1_CH2 / TIM1_CH1 | PWM_R / PWM_G |
| 11 | PB11 | PWM B: TIM2_CH4 (partial remap 2) | PWM_B |
| 9 / 8 | PB1 / PB0 | PWM W1 / W2: TIM3_CH4 / TIM3_CH3 | PWM_W1 / PWM_W2 |
| 7 | PA7 | ADC_IN7: board current, converted continuously | ISENSE |
| 1 | PA0 | ADC_IN0: a spare analog input (0-3.3 V), read every 1 ms | [TP8](Test-Pads#dig2analog-plus-5ch) |
| 5 | PA4 | ADC_IN4: the supply voltage, read every 1 ms | VSENSE |
| 6 | PA5 | SPI1_SCK, internal only (not connected) | — |
| 13 | PB15 | status LED, active high | STATUS |
| 3 / 4 | PA2 / PA3 | console: USART2 TX, 115200 8N1 ([Console](Console)); PA3 with the internal pull-up: held low, the test jig ([Test jig](Test-Jig)); USART2 RX only in bench builds with the full console | TP5 / TP6 |
| 10 | PB10 | test jig input: internal pull-up, ground it for the test mode ([Test jig](Test-Jig); or TP6) | TP9 |
| 12 / 18 | PB14 / PA10 | inputs with pull-down | — |
| 16 / 17 | PA13 / PA14 | SWD ([Flashing over SWD](Flashing-Over-SWD)) | TP3 / TP4 |

- **Timers:** TIM1 / TIM2 / TIM3 run the PWM a third of a period apart; TIM4 (no pins) counts Data-In edges from
  TIM3's capture trigger and controls forwarding; SysTick is the 20 kHz poll tick.
- **In reset**, the PWM outputs and forwarding remain off.
- **Invariants:** TIM2 enables only CH4 (partial remap 2 would also put CH1 / ETR on PA0, CH2 on PA1 and CH3 on
  PB10; CH3 is the B channel's DMA trigger, without an output). SPI1 is a receive-only master, so MOSI (PA7, the
  current sense) is never driven.
- **Board identity:** the board type and revision come from the firmware build and its bootloader (see below).

## Voltage channels

The ADC's injected group reads PA0 and PA4 twice every 1 ms (once a second the MCU temperature instead):

- `tp8` in `status`: the spare input on TP8 (PA0), read directly.
- `supply`: the supply voltage on PA4, as 16 ms averages with the lowest / highest since the last `status`.
- `input`: the input power in W, `supply` × the measured current.
- Measurement only: the board can't report back, so the values stay in `status`.

## Firmware updates: hardware id and revision

| Hardware id | Board |
|---|---|
| 1 | QuinLED Dig2Analog-Plus-5ch (rev 0.4) |
| 2 | QuinLED Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M) |
| 3 | QuinLED Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M), CH32V203 or CH32V407 |

An image installs only on its exact target: the hardware id, the MCU, the PCB revision and the bootloader's
layout. The protected bootloader carries its board's target (from the board file), so an image for another board type or revision is rejected before anything is erased
([Updating over the data line](Updating-Over-The-Data-Line)).

## QuinLED Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)

The same MCU and pin roles, with:

- PA4: the bus voltage;
- PA0: output voltage V_B;
- PA7: the bus current;
- PA9: the return channel's USART1_TX (the receiver's test jig uses TP6, PA3);
- PB10 / PA10: input / chain-port direction; PB14: PWM R (TIM1_CH2N).

The firmware is in 0.7.2 (`BOARD=2`); the hardware is in design and the link timing still needs the bench.
