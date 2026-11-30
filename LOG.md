# Log

One dated entry per session: what I did, time spent, what broke, the fix.

## 2026-10-31

- Arrival checks passed: chip marked RP2350, holding BOOTSEL mounts the RP2350 drive, headers inspected with no solder bridges.
- Toolchain check in a scratch `blink` project (SDK 2.3.1, board pico2, Arm): built `blink.uf2`, flashed it, changed the blink delay to 1000 ms, rebuilt and reflashed. LED blinked at 1 s as expected.
- Added USB serial output (`pico_enable_stdio_usb`, `stdio_init_all`, `printf`). `tick` lines appeared in the Serial Monitor.
- Broke: pressed the Code Runner ▶ button, which ran the Mac's host `gcc` and couldn't find `pico/stdlib.h`. Fix: build with the Pico extension's Compile/Run (cross-compiler `arm-none-eabi-gcc`).
- Broke: `printf` gave an implicit-declaration error (a hard error in GCC 14+). Fix: `#include <stdio.h>`.
- Created this repo's project (`pico-temp-logger`, USB stdio on, UART off).
- Time: ~20 min.

## 2026-11-05

- Read the built-in temperature sensor (ADC input 4, `hardware_adc`) and printed °C and volts over USB once per second.
- Reads ~28.5 °C against a room of ~22 °C (desk clock thermometer, unverified): about +6.5 °C, likely chip self-heating plus the datasheet's typical constants (0.706 V at 27 °C, −1.721 mV/°C).
- Pinching the chip raised it to ~32.8 °C, a change of only ~9 ADC counts. Resolution ≈ 3.3 V / 4096 ≈ 0.81 mV ≈ 0.47 °C per count.
- Broke: pressed Code Runner's ▶ again (host `gcc`). Fix: hid its button in `.vscode/settings.json`.
- Broke: `%d` used with a `float` printed garbage. Fix: `%.2f` for °C, `%.4f` for volts (2 decimals hid the change).
- Time: ~50 min.

## 2026-11-09

- Prediction before measuring timestamp gaps (written before running `tools/jitter.py`): mean 1,000,000 µs, min/max within ±3 µs, std dev ~0.1 µs.
- First run (11 gaps): 10 gaps exactly 1,000,000 µs, 1 gap 999,997 µs (one sample noticed ~3 µs late). Mean 999,999.73 µs, std dev 0.90 µs.
- Prediction before 300-gap run: ~270/300 gaps exactly 1,000,000 µs; late samples typically ~3 µs, worst ~10 µs.
- Switched sampling from `sleep_ms` to a hardware repeating timer (`add_repeating_timer_ms(-1000, ...)`): callback only sets a `volatile` flag; main loop clears it first, then timestamps with `time_us_64()`, reads, prints CSV `timestamp_us,temp_c,volts`.
- Wrote `tools/jitter.py` (pyserial): reads N lines, skips malformed lines, reports gap min/max/mean/std dev, a count of each gap value, and positions of gaps ≠ 1,000,000 µs.
- 300-gap run: 299 gaps exactly 1,000,000 µs, 1 gap 999,995 µs. Two 100-gap runs: 99/100 exact each, the odd gap 999,996 and 999,997 µs.
- Finding: in all 4 runs the only off gap was the first one, short by 3–5 µs. Hypothesis: the first sample after the laptop opens the port is noticed late while the Pico handles USB setup traffic. In steady state, every tick was noticed within the 1 µs clock resolution. Caveat: timer and timestamps share one clock, so this measures loop latency, not timer accuracy; oscilloscope check still to do.
- Prediction vs result: predicted ~270/300 exact and 3–10 µs late samples; got 299/300 and a single 5 µs startup offset.
- Broke: `while len(timestamps) <= 11` collected 12 timestamps (11 gaps, not 10). Fix: name the count `n_gaps` and print `len(gaps)`.
- Time: ~2 h 15 min.

## 2026-11-15

- Read DS18B20 datasheet pp. 10–16 (1-Wire signaling, transaction sequence, ROM and function commands).
- Prediction before writing the driver: bit timing will be the hardest and most finicky part; the function commands will be the most straightforward.
- Wired probe 1: probe → DROK adapter screw terminal (yellow DAT, red VCC, black GND; adapter has 4.7 kΩ pull-up) → jumpers to Pico: orange VCC → 3V3 (pin 36), green GND → GND (pin 38), yellow DAT → GP2 (pin 4). Caught GND jumper on VSYS/VBUS in photo check before power-up; continuity 3V3–GND checked.
- Wrote `onewire_reset()`: drive low 480 µs (output, value 0), release (input), sample at 70 µs (inside the guaranteed-low 60–75 µs presence window), wait 410 µs. Returns `!line_high`.
- Tests passed: probe connected → presence detected; jumper off GP2 → no device; probe data wire unscrewed → no device.
- Broke: used `gpio_pull_down/up` (weak ~50 kΩ internal pulls, lose to the 4.7 kΩ) instead of switching direction; used physical pin 4 instead of GPIO 2; return value inverted (low = present). Floating pin read low via default pull-down → added `gpio_pull_up` as backup.
- Prediction before first Read ROM [33h] run: rom[0] = 0x33 (echo of the command); line identical every second; bit timing errors would show as nonsense bytes.
- Read ROM [33h] result, probe 1: `28 12 93 D5 00 00 00 52`. rom[0] = 0x28 = DS18B20 family code, not an echo of 0x33 (prediction wrong: writing sends a command; the probe answers with its own ID). CRC byte (0x52) not yet verified.
- Time, first block: ~3 h 40 min (1:39–5:19 pm). Break for dinner; next: CRC-8 check (step 6) and probe 2 Read ROM.
- Second block started 6:46 pm.
- Prediction before CRC check: probe 1 ROM passes; forcing a changed ROM byte should make it fail.
- Wrote `onewire_crc8()` (Dallas/Maxim CRC-8, reflected polynomial 0x8C, LSB first). Probe 1 ROM: CRC OK every read. Negative test: flipped one bit (`rom[3] ^= 0x01`) → CRC FAIL; flip removed. Prediction confirmed.
- Prediction before measuring conversion time: default 12-bit, datasheet max 750 ms; expect 500–700 ms.
- Conversion-time poll returned 0.0 ms every time (first read slot already 1) vs predicted 500–700 ms. Debugging: hypotheses = parasite power (VCC not reaching probe), clone chip without busy-polling, or conversion not starting. Adapter VCC–GND measured 3.284 V while powered.
- Prediction before Read Power Supply [B4h]: externally powered.
- Read Power Supply [B4h]: externally powered (prediction confirmed). Rules out parasite power as the cause of the 0.0 ms poll. Remaining: clone without busy-polling, or conversion not starting.
- Prediction before fixed-wait scratchpad read: bytes 0–1 = 50 05 (85.0 °C power-on default), i.e. conversion never happened.
- Fixed 750 ms wait then Read Scratchpad [BEh], probe 1: `75 01 7F 80 7F FF 0B 10 F7`, CRC OK. Bytes 0–1 ≠ 50 05, so the conversion DID happen (prediction wrong). Config byte = 0x7F (12-bit). Conclusion: this probe does not signal "busy" with 0 read slots during conversion, so polling can't measure conversion time. Genuine vs clone not determined from these bytes alone. Decision: fixed 750 ms (datasheet max) wait.
- Broke along the way: compared `scratch[0] == 50` (decimal) instead of `0x50`; called `ds18b20_is_ext_powered` without `()` (always true).
- Decoded by hand: bytes 0–1 `75 01` → 0x0175 = 373 counts; 12-bit resolution = 1/16 °C per count (fixed-point, 4 fractional bits) → 373 / 16 = 23.3125 °C. Prediction ("between the desk clock ~22 °C and the built-in sensor ~28.5 °C") correct; much closer to the desk clock.
- Wrote `ds18b20_raw_to_celsius()` (int16_t from bytes 1:0, / 16.0f). Live readings: 22.1875 °C (0x0163), 22.2500 °C (0x0164) — 0.0625 °C steps, scratchpad CRC OK, ROM CRC OK each tick. Probe 1 end-to-end on own driver: done.
- Time, second block: ~2 h (6:46–8:40 pm). Day total ~5 h 40 min.

## 2026-11-22

- Started ~8:27 pm. Week plan: tonight two probes on one pin (Match ROM); Mon–Wed flash logging; 48 h test starts by Fri morning (fallback: USB serial logging if flash dump after power cycle isn't working by Wed night).
- Prediction before probe 2 Read ROM: rom[0] = 0x28 same as probe 1; the rest different, except `00 00 00` may stay (thought they were reserved bytes). Temperature colder than probe 1's Nov 15 reading (later in the year, colder dorm).
- Probe 2 alone (swapped into probe 1's adapter, same firmware): ROM `28 72 C0 D3 00 00 00 43`, CRC OK, externally powered. Scratchpad e.g. `5A 01 7F 80 7F FF 06 10 2C`, CRC OK, config 0x7F (12-bit). Readings 21.6250 → 21.5625 → 21.5000 °C over ~5 s.
- Family code prediction correct. `00 00 00` did stay, but they're not reserved: they're the high bytes of the 48-bit serial number (bytes 1–6), which happen to be zero on both probes. CRC byte changed (0x52 → 0x43), as it must when the serial changes.
- Temperature prediction: colder (~21.5 vs ~22.2 °C), but this comparison can't separate probe offset from room temperature on different days. Probe-to-probe difference needs both probes read in the same tick. Readings falling right after wiring suggest the probe was still warm from handling.
- Wired both probes into ONE adapter (option A: two wires twisted under each screw terminal) → one 4.7 kΩ pull-up on the bus. Considered option B (breadboard, both adapters) = two pull-ups in parallel ≈ 2.35 kΩ, ~1.4 mA sink, also within the probe's 4 mA rating; chose A as simpler and matching the datasheet's single pull-up.
- Prediction before running the unchanged single-probe firmware with both probes: the bus is a wired-AND (any device pulling low wins), so Read ROM returns the bitwise AND of the two IDs: `28&28 12&72 93&C0 D5&D3 00 00 00 52&43` = `28 12 80 D1 00 00 00 42`; CRC FAIL.
- Result: `28 12 80 D1 00 00 00 42` every tick, CRC FAIL; Read Scratchpad with Skip ROM → CRC FAIL; Read Power Supply with Skip ROM → externally powered. Prediction exactly correct. Measured evidence that 1-Wire is a wired-AND: Skip ROM is fine for commands nobody answers (Convert T) and for 1-bit "anyone?" questions (B4h: 1 means ALL probes are externally powered), but anything multi-byte that a probe sends back (Read ROM, Read Scratchpad) collides → needs Match ROM [55h] + 8-byte ID.
- Code: stored both IDs in `const uint8_t probe_rom[2][8]`; wrote `onewire_match_rom(pin, rom)` (sends 55h + 8 ID bytes, no reset — caller owns it); `ds18b20_read_scratchpad(pin, rom, scratch)` now uses Match ROM instead of Skip ROM; deleted Read ROM from main; loop = one Skip ROM Convert T (both convert at once) → 750 ms → Match ROM read per probe → difference only if both `ok[p]` (CRC OK AND not the 50 05 power-on value).
- Broke/caught in review: first match_rom draft sent CC then 55 and read the ID instead of writing it (const caught the write-to-rom); passed `probe_rom` instead of `probe_rom[p]` (pointer-to-row vs pointer-to-byte — would have worked for probe 1 by accident); difference gated on `temp_c[0] && temp_c[1]` (stale/uninitialized data, and a real 0.0 °C reading would count as false) → fixed to `ok[0] && ok[1]`; 50 05 branch left ok[p] true → set false; function defined after its caller → moved up; unsaved files 3×.
- Prediction before two-probe Match ROM run: CRC OK on both (each probe now answers alone). Accuracy ±0.5 °C each (datasheet p. 1) → worst-case in-spec difference 1.0 °C; expected ~0.4 °C with tips taped together after ~5 min.
- Result, two probes on GP2 via Match ROM (tips taped together, untouched 10:06–10:11 pm, 16 consecutive ticks captured at the end): CRC OK on both probes every tick (16/16 each). Temperatures 18.5000–18.6250 °C. Difference (probe 1 − probe 2): 0.0000 °C in 11/16 ticks, ±0.0625 °C (one count) in 5/16; never more than one count.
- CRC prediction correct. Difference prediction (~0.4 °C) wrong: measured difference is at the resolution limit (±0.0625 °C), well inside the 1.0 °C worst case for two ±0.5 °C probes. The ±1-count flicker is quantization: near a count boundary each probe rounds independently.
- Caveat: probes AGREEING doesn't show either is ACCURATE — both could share the same offset (likely same batch). Checking accuracy needs a reference thermometer. Also: room read ~21.5 °C at 8:36 pm and ~18.6 °C at 10:11 pm (dorm cooling at night, not investigated).
- Both scratchpads again show byte 6 = 16 − (byte 0 & 0x0F) (29→07, 2A→06, 28→08). Noted for the later genuine-vs-clone question.
- Decision point (two-probe CRC-checked reads, planned Nov 21, met Nov 22): keep own driver, no library.
- Not done tonight: built-in sensor in the same tick; interrupt protection for reset's release→sample (70 µs sample vs 75 µs window edge).
- Time: ~1 h 45 min (8:27–10:13 pm).
- Open question (10:17 pm): food probe read 21.6 °C, desk clock 69.6 °F ≈ 20.9 °C (both fluctuating), vs DS18B20s 18.6 °C at 10:11 pm — a 2–3 °C gap, beyond ±0.5 °C. Not co-located, so not yet a fair comparison. Hypotheses: (1) probe location (desk surface/window/vent), (2) references inaccurate (±1–2 °C typical, single readings), (3) shared DS18B20 offset. Self-heating ruled out by direction (would read high, not low). Next: co-locate food probe with taped DS18B20 tips in open air, 5 min hands-off, average 5 readings.

## 2026-11-27

- Started ~6:30 pm. Flash logging was not working by the Wed-night deadline → the 48 h test runs as USB serial logging to the laptop (the planned fallback). Goal: start tonight, finish Sunday evening.
- Firmware: one CSV line per tick, `seq,t_us,c1,ok1,c2,ok2` (temperature field empty and ok = 0 when a probe fails CRC or reads the 50 05 power-on value). Same 6 fields on every path (no presence, conversion fails, normal). Power check moved out of the loop (prints once at boot).
- `onewire_reset`: interrupts now off from release through the presence sample (a USB interrupt could push the 70 µs sample past the 75 µs window edge). The 480 µs low stays unprotected (datasheet gives a minimum only).
- Broke/caught in review: `%d`/`%u` for the 64-bit `t_us` (would print only the low 32 bits → wraps every 2^32 µs ≈ 71.6 min, invisible in a 1-minute check) → `PRIu32`/`PRIu64`; no-presence path had no `\n` and its `continue` skipped `seq++`; conversion-fail path printed `seq,t_us` twice; first draft only ended the line when both probes were OK; `restore_interrupts` first placed before the presence sample; unsaved file 1×.
- Prediction before flashing (7:16 pm): first 3 lines ≈ `0,<t_us>,~20,1,~20,1`; the first line might fail instead (`0,<t_us>,,0,,0`). `t_us` goes up ~1000 ms per line, a few ms give or take.
- Result (7:20 pm, port now `/dev/tty.usbmodem1401`): first 16 lines `0,1005379,19.8750,1,19.8750,1` … `15,16005363,19.8750,1,19.8750,1`. Both probes ok every line, both 19.8750 °C. Caught seq 0 by opening the monitor within ~1 s of boot.
- `t_us` is µs since boot, not wall-clock time: first tick at 1,005,379 µs (timer's first fire 1 s after it is added, ~5 ms of startup before that). Gaps 2–16: 999,998–1,000,001 µs (±2 µs); gap 1: 999,987 µs (−13 µs, first tick after the port opened, like Nov 9's short first gap).
- Prediction check: line format correct; first line not a failure; ~20 °C correct. Gap ~1000 ms correct, but the spread is ±2 µs, about 1000× smaller than the "few ms" predicted: `t_us` is taken right after the flag clears, so the 750 ms wait and probe reads don't move it.
- Reflashed 7:25 pm (board had been unplugged). Wrote `tools/logger.py`: `python3 tools/logger.py <port> <file.csv>`; appends `<laptop time.time()>,<raw line>` per line, flushes every line, prints every 60th line, reconnects every 5 s on `SerialException`/`OSError` (prints the error). Usage check if fewer than 2 arguments. Fixed in review: `time` variable shadowing the `time` module, `IndexError` on an empty timeout line, writing a split Python list instead of the raw line, hard-coded port, `len(sys.argv < 3)`, `sys.exit` without `()`.
- Prediction before dry run (8:04 pm): first `seq` in the CSV 2300–2500 (board running since 7:25, ~2340 s at 8:04). After unplugging the USB for 10 s and replugging: `seq` and `t_us` pick up where they left off.
- Dry run (8:05–8:08 pm, `dryrun.csv`, 128 lines): first complete line `seq` 2397 (prediction 2300–2500 correct; 2397 s before 8:05 ≈ the 7:25 reflash). Unplugged ~8:06 for 10 s: logger printed `read failed: [Errno 6] Device not configured`, then 2× `could not open port … No such file or directory`, then reconnected on its own. After the replug `seq` went 2463 → 2 and `t_us` restarted near 1 s per tick (e.g. `52,53000288`).
- Prediction "seq and t_us pick up where they left off" wrong: unplugging cuts the Pico's power, so the firmware restarts from the top (`seq` = 0) and `t_us` counts from the new boot. seq 0 itself was printed before the logger's 5 s retry reconnected, so it never reached the laptop (USB output is dropped when no host is connected).
- Found: 2 partial lines (line 1 and the first line after the reconnect), each missing `seq,t_us` (6 fields instead of 7). Cause: the firmware prints `seq,t_us` at the start of the tick and the probe fields 750 ms later; opening the port inside that window loses the first half. No probe failures (all ok = 1).
- Fix (8:15 pm): split the probe loop in two: loop 1 reads both probes (sets `ok[]`, `temp_c[]` only), loop 2 prints `seq,t_us` + both probe fields + `\n` back to back, so a line is no longer sent in two pieces 750 ms apart. Conversion-fail and no-presence paths each print the whole line in one `printf`.
- Flashed the split-print fix ~8:23 pm (build 8:23 after the 8:15 save of main.c). Committed + pushed as `5cc585e` ("CSV line per tick, interrupt-safe reset, serial logger for 48 h test") at 8:26 pm.
- **48 h test started 2026-11-27 8:31:50 pm** (first CSV line, laptop time 1795840310.684; first `seq` 450). Planned end Sun 2026-11-29 8:31:50 pm. File `run_48h.csv`, logger run from the macOS Terminal app (not VS Code), port `/dev/tty.usbmodem1401`, Mac on power, lid open, Amphetamine session set to indefinite. Probes taped together, lying on the wooden desk corner (one on top of the other), away from the laptop, window and vents. First line complete (7 fields): the split-print fix works on a mid-tick connect.
- Pass criterion (set before the run): lines received / expected = 100% (expected = (end − start in laptop time) / 1 s), no `seq` gaps, no `seq` reset to 0; CRC failures reported separately.
- Predictions (8:31 pm): ~172,800 lines, maybe 1–2 short; no `seq` gaps or resets.
- Predictions, continued (8:35 pm): no CRC failures on either probe; the Pico's clock will drift "to be later than actual by a few seconds" over 48 h.
- Drift prediction clarified (8:36 pm): Pico fast, i.e. `t_us` will have counted MORE than the laptop's elapsed time over 48 h, by a few seconds (~17 ppm for 3 s).
- Time: ~2 h 10 min (6:30–8:40 pm).
- 9:05 pm: README updated for the running test (status, CSV output, logger.py, reset protection, two new "What broke" items, logger usage); experience doc updated (Done so far, Not done yet, time logged, 2026-11-27 activity line). Research resume not changed yet (after the analysis).
- 9:06 pm health check (34 min in, read-only, logger still running): 2,053 lines, all 7 fields; `seq` 450 → 2502 = 2,053 ticks → no gaps. Pico elapsed (`t_us`) 2,052.000000 s vs laptop 2,051.995 s → Pico 5 ms ahead, within the laptop's ms-level USB timestamp jitter, so not yet meaningful. Temperatures 18.6875 → 17.8750 (probe 1) / 17.7500 °C (probe 2): room cooling at night; difference now 0.125 °C (2 counts), larger than Nov 22's 0 or ±1 count. Watch whether it persists.
- Pass criterion refined (9:08 pm, BEFORE seeing the final data): the laptop-time "expected" mixes up dropped lines with clock drift. If the Pico is ~17 ppm fast it sends ~3 more ticks than there are laptop seconds over 48 h → lines/expected ≈ 100.002%, which a literal "= 100%" would fail. Also, the logged formula above has no "+1" (N seconds between first and last line = N + 1 lines). New PRIMARY criterion: lines received = last `seq` − first `seq` + 1, no `seq` gaps, no reset. Cross-check: lines vs laptop elapsed + 1 must agree within the measured drift (~±3 lines). The difference between the two counts IS the drift result.
- Noted: the predictions "maybe 1–2 short" and "Pico fast" contradict each other unless lines are actually lost (a fast Pico gives MORE lines than laptop seconds). Both kept as written; score both on Sunday.
- Considered revising the drift prediction to 10 ms after seeing the 5 ms at 34 min; kept the original (~3 s, ~17 ppm) because the data was already seen, and 10 ms / 48 h ≈ 0.06 ppm is far tighter than a normal crystal's ~±10–30 ppm rating. Extrapolating 5 ms / 34 min linearly gives ~420 ms / 48 h ≈ 2.4 ppm, but 5 ms is at the jitter level.

## 2026-11-28

- 9:26 am health check (12.9 h in, read-only): 36,714 lines, all 7 fields; `seq` 450 → 46,939, no drops (no Pico reset); 0 CRC/conversion failures on either probe. BUT 33 `seq` gaps = 9,776 of 46,490 ticks missing (21%). Every gap: laptop-time gap = missing ticks + 1, so the Pico kept ticking and the laptop received nothing during the gap (USB stdio drops output when the host isn't reading; nothing arrived late). Gaps: Fri 9:09–11:02 pm (25 gaps, 1 s – 17 min), Sat 12:19, 12:36, 2:42, 4:15, 5:45, 7:29, 7:30, 9:18 am. The run already FAILS the pass criterion.
- Drift so far: Pico +0.139 s over 46,478 s = +3.0 ppm (fast, as predicted; much less than the predicted ~17 ppm). Probes 17.00–18.69 °C; probe 1 − probe 2 mostly 0 or +0.0625 °C, range −0.125 to +0.25 °C.
- Diagnosis: `pmset -g log` (last 40 sleep/wake lines). No prediction made before running it. Every Sat sleep entry matches a gap to within ~2 s: 12:36:49 sleep → DarkWake 12:41:55 (gap 305 missing); 2:42:05 "Maintenance Sleep" 904 s (902); 4:15:32 958 s (956); 5:45:38 970 s (968); 7:29:04 56 s (54); 7:30:45 213 s (211); 9:18:16 441 s (440), ended by me touching the Mac at 9:25:37. Cause: the Mac went into full system sleep, which froze the logger process; the serial port never disappeared, so logger.py raised no error and didn't notice. Logging worked during DarkWake periods. Amphetamine did NOT prevent system sleep (reason not yet checked). Fri 9:09–11:02 pm and Sat 12:19 am gaps are outside the pmset window: not yet matched.
- 9:30 am: full `pmset -g log` sleep/wake list (Nov 27–28) matched against the CSV gaps: ALL 33 gaps line up with a system sleep (gap start = sleep start + ~1 s; missing ticks ≈ sleep length − 2 s). No second cause. Sleep reasons: "Software Sleep pid=56605" (9:09:52 pm, 10:41:03 pm: some process requested sleep), "Clamshell Sleep" (9:51:58, 10:09:54, 10:11:43, 10:12:06 pm: lid closed, contradicting the "lid open" setup), and "Maintenance Sleep" (all others, incl. every overnight gap). The same Maintenance Sleep pattern appears all day Nov 27 before the run, so Amphetamine never held off system sleep in this setup.
- Decision (9:30 am): stop and restart a clean 48 h run (first Monday class is 1 pm, so a Sat-morning start ends in time). Keep the first attempt's CSV as evidence (renamed, not deleted). Fix: run the logger under `caffeinate -is` so the no-sleep assertion lives exactly as long as the logger; lid stays open; no manual Sleep.
- 9:32 am: stopped attempt 1 (Ctrl+C; last line `seq` 47288). Renamed `run_48h.csv` → `run_48h_attempt1.csv` (37,063 lines). Pico NOT unplugged (no reset since the Nov 27 ~8:23 pm flash), port still `/dev/tty.usbmodem1401`. Correction: `caffeinate` was not run during attempt 1; the fix starts with run 2.
- Sleep sequence (from pmset): last full wake before morning = 10:40:34 pm, then "Software Sleep pid=56605" 29 s later (10:41:03 pm). After that the Mac only cycled between short DarkWakes and Maintenance Sleep until a person woke it at 9:25:37 am. So the overnight gaps follow from that one requested sleep; the lid doesn't have to have been closed overnight. Amphetamine stops idle sleep while the Mac is awake, but did not stop a requested sleep / lid close or bring the Mac back to full wake.
- Run 2 pass criterion (set before start): lines = last `seq` − first `seq` + 1, no `seq` gaps, no reset; cross-check lines vs (last − first laptop time) + 1 within the measured drift; CRC/conversion failures reported per probe.
- Run 2 predictions (9:37 am): more than 172,800 lines; no `seq` gaps or resets; no CRC failures on either probe; drift +10 ppm (Pico fast) ≈ +1.7 s over 48 h → ~2 more lines than laptop seconds. (Attempt 1 measured +3.0 ppm over 12.9 h.)
- 9:38 am: `ps -p 56605` → `/Library/PrivilegedHelperTools/com.apphousekitchen.aldente-pro.helper`. The "Software Sleep" requests came from the AlDente Pro (battery charge limiter) helper. pmset shows the battery at 90% throughout, consistent with AlDente's "Disable Sleep until Charge Limit": AlDente holds sleep off until the limit, then lets the Mac sleep. Hypothesis, not proven: the limit was reached and AlDente sent the Mac to sleep. Amphetamine's idle-sleep block didn't stop it.
- 9:43 am: run 2 drift prediction REVISED before start: +3 ppm (Pico fast) ≈ +0.52 s over 48 h → lines exceed laptop seconds + 1 by ~0–1. Reason: attempt 1 measured +3.0 ppm over 12.9 h; ppm is a rate and does not grow with run length (the earlier +10 ppm came from scaling the rate by 48/13). Amphetamine session ended. AlDente Sleep Behavior page found: options "Disable Sleep until Charge Limit (Recommended)" / "Stop Charging when Sleeping" / "Continue as Before"; also "Manual Sleep Control: Re-enable Sleep at 20%".
- 9:45 am: AlDente "Prevent Overcharging During Sleep" was ALREADY "Continue as Before" during attempt 1 → hypothesis ("Disable Sleep until Charge Limit" released sleep at the 90% limit) is WRONG. The AlDente Pro helper still issued both Software Sleep requests; which AlDente feature did it is unknown (candidates: Manual Sleep Control, Automations → Schedule). Plan: quit AlDente for run 2 to remove it as a variable.
- 9:46 am: quit AlDente; `pgrep -fl aldente` → nothing (app and helper both gone). No prediction made before this check.
- **Run 2 started Sat 2026-11-28 9:46:37 am** (first CSV line: laptop time 1795887997.539, `seq` 48137, first line complete). Command: `caffeinate -is python3 tools/logger.py /dev/tty.usbmodem1401 run_48h.csv` in the macOS Terminal app. Pico not reset since the Nov 27 ~8:23 pm flash. Amphetamine off, AlDente quit, Mac on AC, lid open, same probe placement as attempt 1. Planned end Mon 2026-11-30 9:46:37 am or later (before the 1 pm class). First 36 s: 36 lines, all 7 fields, `seq` 48137 → 48172 with no gaps, 0 failures on both probes, 17.50/17.56 °C.
- 9:52 am (run 2, ~6 min in): set the built-in macOS charge limit to 90% (System Settings → Battery; macOS 27.0.1). Charging setting only, not a sleep setting; noted as the one change made after run 2 started. AlDente stays quit; uninstall it (and its helper) after the run.
- ~10:50 am (run 2): lid accidentally closed for a few minutes. 10:56 am check: 4,165 lines = `seq` span, 0 gaps, 0 laptop-time jumps > 1.5 s, 0 drops, 0 probe failures → no sleep. So `caffeinate -is` on AC also held off clamshell sleep here (corrects my earlier claim that it only blocks idle sleep). Still keeping the lid open (not relying on this; a closed lid also traps heat).

## 2026-11-29

- 11:21 am health check (run 2, 25.6 h in, read-only): 92,113 lines = `seq` span (48137 → 140249); 0 gaps, 0 laptop-time jumps > 1.5 s, 0 drops, 0 probe failures. Made it through the night (attempt 1's failure window). Drift +0.266 s over 92,112 s = +2.89 ppm (earlier checks: 2.72, 2.76, 2.79 ppm). Probes 16.94–19.31 °C. Lid was accidentally closed again Sat evening for an unknown time (reopened ~1 am per memory) → still no gap: second lid-closed event with `caffeinate -is` on AC and no sleep.

## 2026-11-30

- 9:40 am final health check (read-only): 172,458 lines, `seq` 48137 → 220594, 0 gaps, drift +2.86 ppm.
- New predictions asked before the final analysis (final line count for a ~9:46:38 stop; last `seq` vs 220,594 + 400): no prediction made.
- **Run 2 stopped Mon 2026-11-30 9:46:38 am** (Ctrl+C in the logger tab, which also ended `caffeinate`). Last line: laptop time 1796060798.044, `seq` 220938. Laptop elapsed first → last line = 172,800.505 s (48 h + 0.5 s).
- Analysis (`run_48h.csv`, read-only Python, script outside the repo):
  - Lines: 172,802, all 7 fields (0 partial/garbage lines).
  - `seq` 48137 → 220938: span = 220938 − 48137 + 1 = 172,802 = lines. 0 `seq` gaps, 0 non-increasing steps (no Pico reset; still no reset since the Nov 27 ~8:23 pm flash). 0 laptop-time jumps > 1.5 s, 0 laptop steps < 0.5 s.
  - **PASS** (primary criterion: lines = last `seq` − first `seq` + 1, no gaps, no reset).
  - Cross-check: laptop elapsed + 1 = 172,801.505 expected vs 172,802 received → +0.495 lines, exactly the drift below (well within ±1). PASS.
  - Drift: Pico elapsed (`t_us`) 172,800.999999 s vs laptop 172,800.505 s → Pico **+0.495 s fast over 48 h = +2.865 ppm**. Matches attempt 1 (+3.01 ppm over 13.0 h) and every run 2 health check (2.72–2.89 ppm). Reference = the Mac's clock (synced to network time), not a lab standard.
  - Per-tick timing (Pico clock only): `t_us` step − 1,000,000 µs per `seq` step is within ±3 µs on every tick; 99.9% within ±1 µs (−1: 43,224, 0: 86,225, +1: 43,234, ±2: 107, ±3: 11).
  - Probes: 0 CRC/conversion failures on either probe (0 of 172,802 reads each, 345,604 total). Probe 1: 16.9375–19.3125 °C, mean 18.278 °C. Probe 2: 16.9375–19.2500 °C, mean 18.240 °C.
  - Probe 1 − probe 2 (same tick, all 172,802 ticks): −0.125: 749 · −0.0625: 13,533 · 0: 66,683 · +0.0625: 65,662 · +0.125: 22,749 · +0.1875: 3,167 · +0.25: 259. Mean +0.039 °C; 84% within ±1 count (±0.0625 °C), range −0.125 to +0.25 °C (same as attempt 1: mean +0.041, same range). So probe 1 reads ~0.04 °C higher on average, far inside the ±0.5 °C spec. Caveats: probes taped together on the desk surface (they measure the desk corner, not free air); agreement between two probes ≠ accuracy (the 18.6 vs 21.6 °C accuracy question is still open → ice-point test).
  - Drift per 6 h segment vs probe 1 mean: 2.73 ppm / 18.06 °C · 2.78 / 18.95 · 2.87 / 18.27 · 3.06 / 17.30 · 2.96 / 17.94 · 2.78 / 18.62 · 2.87 / 18.65 · 2.87 / 18.45. The coldest segment has the highest drift and the warmest one of the lowest, but segment 0 breaks the pattern, there are only 8 points, the spread is just 0.33 ppm, and the probe measures the desk, not the Pico's crystal. Inconclusive; not claimed.
- Attempt 1 re-run with the same script (`run_48h_attempt1.csv`): 37,063 lines, all 7 fields; `seq` 450 → 47288 (span 46,839); 33 gaps = 9,776 missing ticks (20.9%); 33 laptop-time jumps (one per gap); 0 resets; 0 probe failures; drift +0.141 s over 46,837.9 s = +3.01 ppm. FAIL (laptop sleep, see 2026-11-28).
- Predictions scored, run 2 (logged Nov 28, 9:37–9:43 am):
  - "More than 172,800 lines": RIGHT (172,802; for 172,800.5 s of laptop time the expectation was 172,801.5 + drift ≈ 172,802).
  - "No `seq` gaps or resets": RIGHT.
  - "No CRC failures on either probe": RIGHT (0 / 345,604).
  - "Drift +3 ppm ≈ +0.52 s; lines exceed laptop seconds + 1 by ~0–1": RIGHT (+2.865 ppm, +0.495 s, +0.495 lines). The first version (+10 ppm) was wrong; it came from scaling the rate by 48/13.
- Predictions scored, attempt 1 (logged Nov 27, 8:31–8:36 pm; "score on Sunday"):
  - "~172,800 lines, maybe 1–2 short": WRONG (stopped at 13 h; 21% of ticks missing to laptop sleep).
  - "No `seq` gaps or resets": gaps WRONG (33), resets RIGHT (0).
  - "No CRC failures": RIGHT.
  - "Pico fast by a few seconds (~17 ppm)": direction RIGHT, size WRONG (+3.0 ppm ≈ +0.5 s / 48 h, ~6× smaller). The "1–2 short" and "Pico fast" predictions contradicted each other (noted Nov 27).
- CSV sizes: `run_48h.csv` 9.40 MB (gzip -9: 1.35 MB, xz -9: 0.39 MB); `run_48h_attempt1.csv` 1.95 MB (gzip: 0.29 MB); `dryrun.csv` 6 KB. CSV handling (9:52 am, my decision): raw CSVs gitignored (`*.csv`, except `dryrun.csv`, kept as evidence of the partial-line bug); gzip -9 copies committed in `data/` (`run_48h.csv.gz` 1.35 MB, `run_48h_attempt1.csv.gz` 0.29 MB; each checked byte-for-byte against the raw file with `zcat | cmp`). Reason: readers can verify every README number; gzip over xz because pandas/zcat read it directly.
- 9:52 am: `pmset -g log | grep "Entering Sleep" | tail -3` → last sleep entries 7:29:04, 7:30:45, 9:18:16 am Sat (all attempt 1, Maintenance Sleep, on AC at 90%). No sleep after the run 2 start (9:46:37 am Sat), which matches the CSV's 0 laptop-time jumps.
- Time: ~10 min (9:46–~9:56 am, stop + analysis); confirm.
- Committed + pushed `3e13d71` ("48 h run 2 passed: 172,802/172,802 ticks, 0 failures, +2.87 ppm; compressed CSVs in data/"): LOG.md, .gitignore, data/run_48h.csv.gz, data/run_48h_attempt1.csv.gz, dryrun.csv. README.md left unstaged (still has the Nov 27 "test running" text).
- Prediction before AlDente removal check (10:35 am): battery stays at ~90% on AC, because the built-in macOS charge limit (set Nov 28) now does the job.
- 10:35 am: deleted AlDente Pro. `ls /Library/PrivilegedHelperTools | grep -i aldente` → nothing; `pgrep -fl aldente` → nothing (helper and app gone). Battery-limit prediction: result pending (the battery was already at 90%, so it can't be scored yet; check with `pmset -g batt` after it has dropped below 90% and recharged).
- 10:40 am: README updated for the 48 h result (written by Claude at my request): status line (passed Nov 28–30, over USB to a laptop), results rows (records 172,802/172,802, 0/345,604 failed reads, +2.9 ppm vs laptop, 48 h probe difference, 48 h loop latency), paragraph on the seq check vs laptop cross-check, "What broke": laptop sleep failed attempt 1 + `caffeinate -is` fix, `caffeinate` in run instructions, `data/` note. "299 of 300" row kept until the oscilloscope check.
