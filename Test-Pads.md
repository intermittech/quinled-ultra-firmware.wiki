Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Test pads

Every QuinLED Ultra board has round test pads on its bottom side, TP1 to TP8 (TP9 too on the QuinLED
Dig2Analog-Plus-5ch). With them you can program a board, read its console and run the production test, without
opening anything up. This page shows where they are on each board and what each one is for; the other pages link
here.

## What each pad is for

TP1 to TP6 have the same function on every board; TP7 and TP8 differ per board.

| Pad | Signal | Used for |
|---|---|---|
| TP1 | +3.3 V, the board's own rail | measuring only: never power the board through it, it runs from its own supply |
| TP2 | GND | the common ground of the programmer, the USB-UART and the jig |
| TP3 | SWDIO (PA13) | programming and debugging ([Flashing over SWD](Flashing-Over-SWD)) |
| TP4 | SWCLK (PA14) | programming and debugging; a reset goes over SWD too |
| TP5 | console TX (PA2), 115200 8N1, 3.3 V | the [console](Console) and the jig's results (`jig` lines; `j` records on the Digital-M) |
| TP6 | jig pad (PA3, internal pull-up) | held low for 50 ms: the [test mode](Test-Jig); the full console's RX in [bench builds](Console-Full) |
| TP7, TP8 | board-specific | see the board below |
| TP9 | Dig2Analog-Plus-5ch only: second jig pad (PB10, internal pull-up) | grounded: the test mode, like TP6 |

There is no reset pad: reset over SWD, or switch the supply off and on.

**Which pads for which job:**

- **Programming** with a WCH-LinkE: TP2, TP3, TP4. Leave TP1 open and power the board from its own supply.
- **Console:** TP5 to the adapter's RX, and TP2. The release console only sends.
- **Test jig:** TP6 low (or TP9 on the Dig2Analog-Plus-5ch), TP5 and TP2.

## How to read the drawings

- The drawings show the **bottom side**, as you see it with the board turned over. Left and right are mirrored
  compared with the top side.
- Left, the whole board (one character about 3 mm across, one line about 6 mm down); `#` marks the pad area.
  Right, the pad area zoomed in (one character 0.5 mm across, one line 1 mm down); `o` is the pad. The two are not
  to the same scale and their rows don't line up.
- Positions are in mm, from the top-left corner of the bottom view (x to the right, y down), at the pad's centre.

## Dig2Analog-Plus-5ch

Rev 0.4, 43.7 x 58.7 mm. More about the board: [Dig2Analog-Plus-5ch](Board-Dig2Analog-Plus-5ch).

```
 whole board          pad area, zoomed
 +---------------+
 |       ####    |          oTP6  oTP5  oTP4
 |       ####    |
 |       ####    |
 |       ####    |
 |               |
 |               |
 |               |       oTP7
 |               |
 |               |          oTP1  oTP3
 |               |      oTP2
 +---------------+


                                           oTP8




                                  oTP9
```

In the bottom view the LED output terminals are on the left.

| Pad | Signal | x, y (mm) |
|---|---|---|
| TP1 | +3.3 V | 23.6, 10.9 |
| TP2 | GND | 21.4, 11.9 |
| TP3 | SWDIO (PA13) | 26.5, 10.9 |
| TP4 | SWCLK (PA14) | 29.3, 3.3 |
| TP5 | console TX (PA2) | 26.5, 3.3 |
| TP6 | jig pad (PA3) | 23.6, 3.3 |
| TP7 | +5 V, measuring only | 21.9, 9.3 |
| TP8 | spare analog input (PA0, 0-3.3 V; `tp8` in the [status](Console-Status)) | 30.9, 16.3 |
| TP9 | second jig pad (PB10, 5 V tolerant) | 26.5, 21.3 |

## Diff-Power-UR-Analog-M

The QuinLED Diff-Power Ultra Receiver Analog-Medium, 50.8 x 72.8 mm. The board is in layout (r1), so the positions
can still move; the pads form a 2 x 4 grid at 2.54 mm pitch.
More about the board: [Diff-Power-UR-Analog-M](Board-Diff-Power-UR-Analog-M).

```
 whole board            pad area, zoomed
 +-----------------+
 |                 |      oTP4 oTP3 oTP2 oTP1
 |                 |
 |                 |
 |                 |      oTP8 oTP7 oTP6 oTP5
 |      ####       |
 |                 |
 |                 |
 |                 |
 |                 |
 |                 |
 |                 |
 |                 |
 +-----------------+
```

In the bottom view the LED output side is on the left, the Diff-Power RJ45 side on the right.

| Pad | Signal | x, y (mm) |
|---|---|---|
| TP1 | +3.3 V | 27.2, 26.0 |
| TP2 | GND | 24.7, 26.0 |
| TP3 | SWDIO (PA13) | 22.1, 26.0 |
| TP4 | SWCLK (PA14) | 19.6, 26.0 |
| TP5 | console TX (PA2) | 27.2, 28.5 |
| TP6 | jig pad (PA3) | 24.7, 28.5 |
| TP7 | +5 V, measuring only | 22.1, 28.5 |
| TP8 | output voltage V_B, as the MCU reads it (PA0), measuring only | 19.6, 28.5 |

No TP9: PB10 sets the input direction on the receivers.

## Diff-Power-UR-Digital-M

The QuinLED Diff-Power Ultra Receiver Digital-Medium, 50.8 x 72.8 mm, in two versions with their own pad places.
The pads have the same functions on both. More about the board:
[Diff-Power-UR-Digital-M](Board-Diff-Power-UR-Digital-M). TP6 low for 50 ms starts its
[test mode](Test-Jig#the-diff-power-ur-digital-m): each channel in turn on the first 16 pixels, the verdict on the
status LED and in a `j` record on TP5.

| Pad | Signal |
|---|---|
| TP1 | +3.3 V: never feed it from the jig |
| TP2 | GND |
| TP3 / TP4 | SWDIO / SWCLK (PA13 / PA14) |
| TP5 / TP6 | console TX / jig pad (PA2 / PA3 on the CH32V203) |
| TP7 | BLANK_N: the pixel output's blanking (PA8 on the CH32V203) |
| TP8 | MUX_SEL: the pixel data source selection (PB1 on the CH32V203) |

No TP9: PB10 sets the input direction on the receivers.

### The CH32V203 version

```
 whole board            pad area, zoomed
 +-----------------+
 |                 |            oTP7 oTP3
 |                 |
 |                 |                   oTP4
 |  ####           |            oTP2
 |  ####           |      oTP8            oTP1
 |                 |
 |                 |
 |                 |             oTP6  oTP5
 |                 |
 |                 |
 |                 |
 |                 |
 +-----------------+
```

In the bottom view the LED output side is on the left, the Diff-Power RJ45 side on the right.

| Pad | x, y (mm) | Pad | x, y (mm) |
|---|---|---|---|
| TP1 | 15.1, 25.8 | TP5 | 13.8, 29.1 |
| TP2 | 10.5, 25.0 | TP6 | 11.1, 29.5 |
| TP3 | 13.1, 22.2 | TP7 | 10.5, 22.2 |
| TP4 | 13.9, 24.1 | TP8 | 7.4, 26.0 |

### The CH32V407 version

```
 whole board            pad area, zoomed
 +-----------------+
 |                 |      oTP5
 |                 |
 |   ###           |
 |   ###           |
 |   ###           |               oTP7
 |                 |
 |                 |               oTP6
 |                 |
 |                 |      oTP8 oTP4oTP3  oTP2
 |                 |
 |                 |
 |                 |                     oTP1
 +-----------------+
```

In the bottom view the LED output side is on the left, the Diff-Power RJ45 side on the right.

| Pad | x, y (mm) | Pad | x, y (mm) |
|---|---|---|---|
| TP1 | 16.5, 28.1 | TP5 | 9.3, 17.2 |
| TP2 | 16.5, 25.4 | TP6 | 13.8, 23.1 |
| TP3 | 13.8, 25.4 | TP7 | 13.8, 20.8 |
| TP4 | 11.4, 25.4 | TP8 | 9.1, 25.4 |

## Related

[Flashing over SWD](Flashing-Over-SWD) · [Console](Console) · [Test jig](Test-Jig) · [Pin map](Pin-Map) ·
[Boards](Boards)
