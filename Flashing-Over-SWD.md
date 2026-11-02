# Flashing over SWD

Use SWD flashing for development, for boards without the bootloader (early prototypes), and in production. Boards that already have
the bootloader are normally updated over the data line instead ([Updating over the data line](Updating-Over-The-Data-Line)).

## What you need

- A **WCH-LinkE** (the "E" version: it also speaks to the RISC-V debug interface of the CH32V203 and CH32V407).
- One of:
  - **WCH-LinkUtility** (Windows);
  - **[wlink](https://github.com/ch32-rs/wlink)**, an open-source command-line tool (its README has the erase /
    flash commands).
- The board's bottom **test pads** (where they are on each board: [Test pads](Test-Pads)):

| Pad | Signal | WCH-LinkE |
|---|---|---|
| TP2 | GND | GND |
| TP3 | SWDIO | SWDIO |
| TP4 | SWCLK | SWCLK |
| TP1 | +3.3 V (the board's rail) | leave unconnected: power the board from its own supply |
| TP5 / TP6 | UART TX / RX | RX / TX: the [console](Console), optional |

## Which file

| File | When |
|---|---|
| `...-factory.hex` from a release | a board that should take updates over the data line: bootloader + firmware, ready to run. None are published for 0.7.2 yet (a source release) |
| `build/target/fw.hex` (`tools/build_target.sh`, [Building](Building)) | development and testing: firmware alone at 0x0000, no bootloader, no updates over the data line |

The hex files start at address 0x0000; the tools map that to the flash at 0x0800_0000.

## Steps (factory hex)

1. **Erase the whole chip.** The factory hex doesn't fill the bootloader's status area, and those bytes must be erased.
2. **Program** the hex and verify it. The hex, not a flat .bin: on CH32 flash a programmed 0xFF counts as written,
   so the gaps of a .bin would block the bootloader's status records.
3. **Boot it once.** The bootloader write-protects itself (on the CH32V203 sectors 0-1: WRPR0 bits 0 and 1 = 0) at its first boot,
   before any app runs, then restarts and reads every option byte back. The bootloader is then never overwritten, not even by a broken update. Read
   protection stays off; the other option bytes stay as they were. If the protection can't be set (low supply, an
   option byte that doesn't read back), the board stays in recovery (outputs dark, the status LED blinking slowly).
   Fix the supply and boot it again; otherwise
   erase and program again ([Test jig: a board that stays in recovery](Test-Jig#a-board-that-stays-in-recovery-the-write-protection)).

WCH-LinkUtility and wlink do steps 1 and 2. If the supply is cut during the first boot's rewrite of the option bytes,
the chip comes back read-protected: erase it (that lifts the protection) and program it again.

**A newer bootloader only comes with a factory hex.** An update over the data line replaces the app, never the
bootloader: a new bootloader comes only by programming its factory hex over SWD. The app never sets the write
protection; the bootloader does, at its first boot.

The exact clicks / commands are still to be confirmed on the first boards.

## Going back to a development build

On a board with a write-protected bootloader, remove the protection first (WCH-LinkUtility, option bytes),
then erase the board. After that, a standalone `fw.hex` runs from 0x0000. Without the bootloader the board takes no
updates over the data line until a factory hex is flashed again.
