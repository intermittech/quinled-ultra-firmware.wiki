Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Updating over the data line

Boards with the bootloader and the app (as production programs them) get new releases from ESPHome over their
normal data line. You don't need to open the case or connect anything else.

**Firmware 0.7.2 is a source release:** no signed images are published yet, so ESPHome has nothing to install
from the release channels. For testing, build the firmware yourself and flash it over SWD
([Building](Building), [Flashing over SWD](Flashing-Over-SWD)), or sign your own images with the repository's test
keys and serve them to ESPHome with `public_keys: test` and your own `source`.

## In ESPHome

One `update` entity per port: **Update all receivers on this port**.

```yaml
http_request:

update:
  - platform: ultra_line
    ultra_line_id: ultra      # the port's line
    name: Board firmware
    channel: stable                 # stable, beta or alpha
```

All options, the plan and the report, and the Recover button are in the ESPHome component's wiki:
[Ultra firmware updates](https://github.com/intermittech/quinled-ultra-esphome/wiki/Ultra-Firmware-Updates).
Example: [`examples/esphome-update-several-lines.yaml`](https://github.com/intermittech/quinled-ultra-firmware/blob/main/examples/esphome-update-several-lines.yaml).

## What happens

1. **The plan.** ESPHome knows each board's exact target (board type, MCU, PCB revision, bootloader). The QuinLED Diff-Power
   Ultra receivers report it over the return channel. A QuinLED Dig2Analog-Plus-5ch is listed in the configuration with its
   [boot identity file](https://github.com/intermittech/quinled-ultra-firmware#boot-identity-file)
   (`tools/export_boot_info.py` writes it from the board's factory image or bootloader). Home Assistant shows which board gets which version before anything is
   sent.
2. **Refusals.** If a known receiver doesn't answer, something is wrong (power, cable, a board left in its
   bootloader): the port update refuses and names each silent board. Each silent receiver has its own
   **Recover firmware** button, which sends that board its image blind.
3. **Install:**
   - ESPHome downloads the images and checks the signature and SHA-256 of each.
   - The port's normal frames pause; the supply stays on.
   - One group broadcast per chip family and exact target: every image is sent to the whole port, in full, three
     times, so a board that misses a piece gets it in the next pass. The closing frame goes out three times. The job
     takes up to about a minute per family.
4. **Each board decides for itself:** it takes only the image made for exactly its hardware. An image for another
   board type, MCU or PCB revision never installs. A board already on that version keeps its light, and an older
   version is refused.
5. **Confirmation.** The new app runs its startup checks and confirms itself when ESPHome pings it after the job
   (six pings; the analog boards confirm from the fourth, the Digital-Medium from the first). Until the controller's first light command after the update, the
   outputs stay dark: no power-on scene and no signal-loss scene. ESPHome then reads the installed version back from
   every receiver and reports the result per board.

## Passing updates down the line

Every app and every bootloader forwards update frames to the boards behind it, also while it erases and programs
its own flash. A board in the middle of a port that is updating itself therefore never cuts off the boards behind
it, and one job reaches every board of the port.

## Blinks

| Blinks | Where | Meaning |
|---|---|---|
| the update acknowledgement, then the new version ([as blinks](Console#the-version-as-blinks)) | the outputs' feedback pattern and the status LED | updated |
| 1 short | status LED only | already had this version: skipped |
| 1 long | status LED only | refused: other hardware or board revision, or an older version |
| slow, 1 s on / 1 s off, until a new install starts | status LED only | recovery: no working firmware, waiting for a complete transfer |

A board that skips or refuses an image keeps its light. While a board erases and programs, its outputs stay dark.
The status LED is inside the case (lid off).

## Channels

| Channel | Gets |
|---|---|
| stable | releases (vX.Y.Z) |
| beta | betas and release candidates, and newer stable releases |
| alpha | everything, including early test builds |

A channel always points at the newest release that is at least as stable as the channel. Switching from alpha back
to stable shows "up to date" until stable catches up: a board never installs an older version.

## When something goes wrong

- **Power cut or lost connection during an install:** a board is never left running a broken firmware. It keeps the
  old one, or waits in its bootloader for a complete new transfer: outputs dark, the status LED blinking slowly
  (1 s on, 1 s off). The port update then refuses (the board
  doesn't answer as an app): press **Recover firmware** for that board.
- **A board that keeps crashing** falls back to its bootloader after repeated watchdog resets and waits there, with
  the same slow status-LED blink.

## The bootloader itself

An update over the data line replaces the app only. A new bootloader comes only with a factory hex over SWD:
[Flashing over SWD](Flashing-Over-SWD#steps-factory-hex). Firmware 0.7.2 ships bootloader 4. A board programmed with an
earlier bootloader needs the 0.7.2 factory hex over SWD once before it can take an update over the data line. The CH32V203 boards have an 8 KB bootloader. The CH32V407
Digital-Medium has a 16 KB one that also answers ESPHome's progress polls during an update.

## Boards without the bootloader

Development builds (`tools/build_target.sh`, standalone) have no bootloader. They forward update frames to the boards
behind them, but can't update themselves. Flash a factory hex once over SWD: [Flashing over SWD](Flashing-Over-SWD).

## How it works

[`bootloader/README.md`](https://github.com/intermittech/quinled-ultra-firmware/blob/main/bootloader/README.md) covers the bootloader, the image format, the frames and the tests.
[`docs/boot-api.md`](https://github.com/intermittech/quinled-ultra-firmware/blob/main/docs/boot-api.md) covers the boot services the apps share with it.
The update protocol is in [quinled-ultra-protocol](https://github.com/intermittech/quinled-ultra-protocol).
