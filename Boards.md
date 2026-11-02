Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Boards

| Board | What it is | Talks back | Firmware | MCU | Status |
|---|---|---|---|---|---|
| [QuinLED Dig2Analog-Plus-5ch](Board-Dig2Analog-Plus-5ch) | Stand-alone 5-channel analog LED board; listens to Ultra, outside the Diff-Power system; up to 50 boards on a data pin in Ultra mode, 10 in WS mode ([chain length](WS-Modes-And-Config-Frames#chain-length-in-ws-mode)) | No | `BOARD=1` | CH32V203 | Rev 0.4 prototypes; hardware frozen |
| [QuinLED Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](Board-Diff-Power-UR-Analog-M) | Diff-Power receiver: power + data over UTP, five analog PWM channels; up to 8 receivers on a port | Yes, return channel | `BOARD=2` | CH32V203 | Hardware in design |
| [QuinLED Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](Board-Diff-Power-UR-Digital-M) | Diff-Power receiver: power + data over UTP, one pixel output with local pixel effects; any position on a port, mixed with the other receivers; up to 8 receivers on a port | Yes, return channel | `BOARD=3` | CH32V203, or CH32V407 (`MCU=ch32v40x`) | Hardware in design; link timing not yet qualified on the bench |

The full receiver names are QuinLED Diff-Power Ultra Receiver Analog-Medium and QuinLED Diff-Power Ultra Receiver Digital-Medium.
Their short forms are **Diff-Power-UR-Analog-M** and **Diff-Power-UR-Digital-M**.
**Dig2Analog-Plus-5ch** is both the full board name and its short form; it is a stand-alone board.
**Ultra** names the QuinLED Ultra protocol. The two receivers belong to the Diff-Power system.
