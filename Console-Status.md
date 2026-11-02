Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M).

# Console: the status fields

What the full console's `status` shows, line by line (bench builds). The release console sends the same values every
minute as records ([Console](Console)).

The console pages: [the release console](Console) · [the full console (bench builds)](Console-Full) · [the status fields](Console-Status).

## `status`

**`status`**, for example (Ultra mode, a 24 V supply, a calibrated board, no events):

```
QuinLED Dig2Analog-Plus-5ch v0.7.2 (GPL-3.0)
bootloader rev 2 (build 20261014), hardware 1 revision 3, app confirmed
uptime=1:02:03
reset=power-on
protocol=Ultra, active Ultra, stored Ultra
frames=215893
fps=58
decoded=215890
ultra_headers=215890
ultra_tail_errors=0
settings=protocol 0, preset 8, dither 2*, thresh 10, floor 0, minpulse 20, stagger 4, loss 3*, feedback 0, smooth 1, gamma 0, softstart 1, retry 10 x 1 s
save=ok
config_accepted=0
pwm_hz=25000
pwm_steps=5760
flash_saves=2
stagger_tim2=35.0 %
stagger_tim3=66.7 %
stagger_moves=12
ripple_rms=1.23 A
out R/G/B/W1/W2=52.0/32.1/14.0/63.0/24.0 %
current=5.42 A
current_peak=6.10 A
current_zero=0.04 A
current_limit=8.00 A
current_scale=100.0 %
current_trips=0
current_state=ok, last trip -
channel R/G/B/W1/W2=1.00/1.10/1.20/2.30/2.25 A (calibrated)
calibration=25/50/75/100 %, 2 tests stored
calibration R=0.25/0.50/0.75/1.00 A
calibration G=0.28/0.55/0.83/1.10 A
calibration B=0.30/0.60/0.90/1.20 A
calibration W1=0.58/1.15/1.73/2.30 A
calibration W2=0.56/1.13/1.69/2.25 A
mcu_temp=35.2 C (die), vdda=3.28 V, peak 41.0 C 0:45:12 ago
supply=24.01 V (min 23.98 V, max 24.05 V)
supply_dips=1, reference 24.02 V
supply_dip_deepest=0:20:11 ago, 20.10 V (84 %), 12 ms, 6.20 A
supply_dip 1=0:20:11 ago, 20.10 V (84 %), 12 ms, 6.20 A
input=130.1 W
energy=112.40 Wh since boot, 5210 Wh lifetime
tp8=0.00 V
test_mode=off
board_limit=8.00 A (board), connected 7.85 A: no limit needed
overcurrent_led=off
power_state=ok
power_events=limit 0, overload trips 0, short trips 0, nothing latched
power_last_limit=none
power_last_trip=none
health_test R/G/B/W1/W2=ok/ok/ok/ok/ok, change 1/0/-1/2/0 %
health_model R/G/B/W1/W2=1/-1/0/2/-1 %, dark 0.00 A
```

- `settings`: the settings in effect by their `set` keys (values: the table at the end), `*` on one an Ultra
  controller's CONFIG overrides for now (the stored value comes back without it; nothing to store), then the soft
  start and the trips' retry policy (count × interval; 255 = forever, 0 = never). `save`: `ok`, or `pending:` and why
  the write waits: `debounce` (2 s after the last change), `waiting for dark` (the outputs are bright and this hour's
  write while bright is used: it is stored at the next low moment), `budget` (the day's writes used), `error
  hold-off` (after a failed flash operation), `supply` (the 3.3 V rail too low to write).
- `calibration_last=incomplete: trip | limit | supply` (only after one): the last calibration test stopped
  before its end (a trip, the installation's [current limit](Current-Sense#what-it-does) reached, a supply dip); the stored calibration (the lines
  below) still counts. ESPHome sees it on the receiver's CALIBRATION page and in the event log.
- Units: voltages in V and currents in A with two decimals, power in W and the outputs, offsets and factors in %
  with one, times as h:mm:ss (with days past 24 h) or in s. The values the board would report (a QuinLED Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)'s STATUS / POWER pages) stay in mV, mA and raw 16-bit levels.
- `supply` is the board's input voltage as 16 ms averages, with the lowest and highest since the previous `status`;
  `input` the input power (the voltage times the measured current); `tp8` the spare input on [TP8](Test-Pads#dig2analog-plus-5ch) (PA0, 0-3.3 V);
  `vdda` the 3.3 V rail. Console only: the board can't report them back.
- `stagger_tim2` / `stagger_tim3`: where TIM2 / TIM3 start in TIM1's period; `ripple_rms`: the LED_+ ripple estimate.
- `mcu_temp ... peak`: the highest die temperature since boot and how long ago. Monitoring only.
- `supply_dips`: dips of the supply since boot, against its reference (a ~4 s mean: a dip is below 90 % of it
  for ≥ 3 ms, so it works at any supply voltage); `supply_dip_deepest` and `supply_dip 1..4` (newest first): how long
  ago, the lowest reading and its %, how long it lasted, the board current at the lowest reading. `(one now)` while
  one is going on. Kept in RAM: a power cycle clears them.
- `energy`: the input energy since boot (supply × current, every ms) and over the board's life. The lifetime
  value is stored on the board at most hourly while lit, when the light goes dark, and at a supply dip (the power may be
  going); what came after the last store is lost when the power goes. A factory reset clears it.
- `faults` (once there is one): the lifetime record's fault memory, the last of each: `trip short 15.5 A at 1203
  h lit` (or `overload`; its current, a short's peak, and the lit hours then), `dip 79 % 40 ms 1.8 A` (the last supply
  dip: its lowest reading in % of its reference, how long, the board current), `reset fault 5 after 2 h` (the last
  abnormal reset: `watchdog`, or `fault` with the exception's cause, and how long that run had been up). `-` where
  there is none yet. Stored with the record's next regular write (never a write of its own); from then on it outlives
  power cuts.
  The event log (the status's last lines) now survives a watchdog or software reset too; a power cut clears it.
- `health_test` (after a calibration test since boot): each channel `ok`, `none` (nothing connected) or
  `FAULT` with the reason (`:rise` the current didn't rise with the level, `:high` / `:low` far above / below the test
  before, `:low` also for a channel that lost its load), and the change against the test before in %. `health_model`:
  the running channel model against the stored test in % (from ±25 % it counts as drift), and `dark`: the board
  current with every output off over the stored test's zero (`(!)`: current flows while dark, e.g. an output stuck on).
  Display only; [Current sense](Current-Sense).

## Test jig mode

[Test jig](Test-Jig): `test mode: on` / `test mode: off` when the jig pad (TP6, or TP9 on the
Dig2Analog-Plus-5ch) is held low / released, then after every cycle the `jig` line (its fields: [Test jig](Test-Jig))

```
jig cycle=7 PASS fail=0 a=0.14/0.13/0.40/0.80/0.00 supply=24.01 uid=19088743,2309737967,4275878552 fw=0.7.0
```

and `status` shows `test_mode=on` or `test_mode=off`.

## The overcurrent signal and the power events

[Current sense](Current-Sense): `status` ends with, for example

```
overcurrent_led=limit, since 0:02:03 (2.1 s ago), board limit active
power_state=limiting (factor 81.2 %)
power_events=limit 3, overload trips 0, short trips 1, latched: limit short
power_last_limit=12 s ago, 8.10 A
power_last_trip=95 s ago, short, 15.20 A
```

- `overcurrent_led` describes the status LED: `off`, `limit` (the board limit dims the outputs: a fast blink) or `trip (short)` / `trip
  (overload)` (the outputs are off: a double flash). It also says since when (uptime) and how long ago, and either the
  condition ("board limit active" / "outputs off") or the hold left in s.
- `power_state`: `ok`, or `limiting` (with the factor), `tripped` (with the retry time), `channel-limiting`.
- `power_events`: limit events, overload trips and short-circuit trips since boot, and which are latched (not yet
  acknowledged by a controller; only a Diff-Power-UR-Analog-M reports them).
- `power_last_limit` / `power_last_trip`: how long ago, the current at that moment, the trip's cause.
