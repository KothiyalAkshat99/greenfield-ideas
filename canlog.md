# canlog — CAN bus log decoder for an e-bike test rig (Rust, std only, offline)

**Domain:** hardware / embedded test · **Depth:** 4/5 · **Toolchain:** Rust, standard library

**Persona:** a test engineer at a small e-bike startup in Leipzig. Logs come from the motor test rig (SocketCAN
`candump -l`) with a DBC file from the motor-controller vendor. They want signals over time without the vendor's
Windows tool. Over the months: more log formats from other rigs, a week of endurance logs, a colleague (Mia) on the
Windows bench PC, the vendor's diagnostic data, CAN FD controllers, and reports for the lead.

**Why not an existing tool:** The vendor tool is Windows-only and closed. cantools/SavvyCAN need installs or a GUI.
The engineer wants a single static binary for the rig PC and the bench PC, with CSV output for their plotting scripts.

## Product thinking

**Vision.** One small, fast, exact decoder for everything the rig produces: frames from any logger format, decoded
through the vendor DBC into wide CSV, cut by triggers, summarised into reports, and the
vendor's multi-frame diagnostic data reassembled and decoded, so the test team never opens the vendor tool.

**Who uses it and why.**
- The test engineer: daily decoding and endurance runs.
- Mia on the Windows bench PC: from s9.
- The lead: one-page reports.
- The vendor's field engineer: sends DBC updates and a DID list.

**Core domain model.**
- `Frame`: timestamp, bus, id (std/ext), flags (FD/BRS/ESI, RTR, error), data bytes.
- `LogSource`: candump -l, candump default, .asc, .trc 1.1/2.x.
- `Dbc`: messages, signals (Intel/Motorola, signed, float), mux (simple + m15), VAL_ tables, comments ("Replaces …"),
  attributes.
- `Decoder`: frame → signal values; wide CSV writer with sample-and-hold or sparse output.
- `Trigger` / `Window`.
- `RigConfig`: added in s6.
- `Transfer`: ISO-TP reassembly, added in s7. `DidTable`: s7.
- `Report`: s8.

**What makes it grow over months.** New rigs and loggers, endurance campaigns (weeks of logs), the lead's reports,
the vendor's next controller (CAN FD plus diagnostics over ISO-TP), the Windows bench, and DBC updates that break
parsing.

**Hard technical cores.**
- Bit extraction for Intel/Motorola at any length and position.
- Multiplexing per complete mux round.
- Logger format quirks: .asc `base hex/dec`, `timestamps absolute/relative`, date headers, Rx/Tx, FD lines with
  DLC vs data length; .trc 1.1 vs 2.1 columns.
- Multi-file time joins.
- Trigger windows with merge/clip.
- Fast lookup across tens of GB.
- ISO-TP state machine: SF/FF/CF/FC, sequence-number wrap 0xF→0x0, STmin, timeouts (N_Cr 1000 ms), interleaved
  transfers on several ID pairs, FD single frames with an escape length byte, FF escape for lengths > 4095.
- UDS response parsing (0x62 ReadDataByIdentifier, 0x7F negative responses, 0x78 responsePending).
- Float signals (SIG_VALTYPE_), DBC error reporting with line:col.

**Done at month 10.** `canlog` decodes candump/asc/trc logs, classic and FD, through any vendor DBC. It handles
triggers and reports, keeps a fast index over a week of endurance logs, reassembles the vendor's ISO-TP diagnostic
transfers into decoded DID tables, runs on Mia's Windows PC from a per-rig config file, and fails on a bad DBC with a
useful line:col.

**Prompt guards.**
- Persona files are in the project from turn 1 (everything is in logs/).
- Q turns say "just explain, don't change anything yet".
- Each milestone starts from the previous milestone's project state.

**Product over months:** decode → richer DBC → other loggers → triggers and windows → a
week of endurance logs (index, optimise) → rig config files + only-on-change + remove flags (clash X2) →
vendor diagnostics over ISO-TP + CAN FD (clash X1) → reports → Windows bench + refactor → vendor DBC v3 + float
signals + handover.

**Planted clashes (X):**
- **X1: one frame = one message vs ISO-TP multi-frame transfers (s1–s6 → s7).**
  - Everything in s1–s6 assumes that a frame with ID X *is* message X, decoded on its own: wide CSV columns per
    signal, triggers on signals, sample-and-hold per frame.
  - The vendor's new controller sends its diagnostics as UDS responses over ISO-TP on 0x7E8 (requests from the tester
    on 0x7E0), and the BMS on 0x7E9/0x7E1:
    - serial number, firmware version;
    - the full 24-cell voltage table (DID 0xF1A0, 52 bytes);
    - the fault history (DID 0xF1B2, 40 records, 1,204 bytes; over 64-byte FD frames later);
    - temperatures.
  - Their payloads span many frames: an FF carries the length, CFs carry sequence numbers 1..F,0,1… and FC frames go
    the other way. Two transfers interleave (MCU and BMS at once). A transfer can be aborted (missing CF → timeout).
    Byte offsets of DIDs in the DID list refer to the *reassembled* payload, not to any frame.
  - On CAN FD the same transfers use 64-byte CFs, FD single frames with the escape (first byte 0x00, length in byte
    2), and the 1,204-byte history uses a normal FF. A synthetic 5,000-byte dump uses the FF escape (12-bit length
    0, 32-bit length).
  - The existing per-frame decoder (and the DBC model) can't express this. The model needs a reassembly layer keyed
    by (bus, ID pair) with timing state, emitting "virtual messages" with their own timestamp (FF time vs last CF
    time, a judgement to state), that feed the decoder and the triggers.
  - **Why this one over J1939:** J1939 PGN matching (source address varies) is fixable with an ID mask in one place
    (low blast radius). ISO-TP breaks three earlier assumptions at once: frame = message, stateless decoding (so
    s5's index can't seek into the middle of a transfer without a resync rule), and DBC as the only schema: the
    natural design really breaks. The FD escape cases also make the earlier FD handling (`##` lines recognised since
    s1) relevant again instead of trivially passing. J1939 is kept as a
    small s10 follow-up.
- **X2 (s1/s2 → s6): sample-and-hold wide CSV vs only-on-change.** Fill is the default since s1, and range
  blanking already leaves gaps. s6 wants output only when a value changes, with several messages in one file. That
  clashes with sample-and-hold semantics, the column order, and how blanked values count as "changes" (judgement).
- **X3 (s4 → s5): triggers computed by streaming the whole log vs indexed seek.** s4 triggers naturally stream
  every frame. s5's week of logs needs time and trigger lookups in seconds, so an index over files with seek points.
  Sample-and-hold state at a window start must be reconstructed (the last value before the window may be minutes
  earlier, in another file). Seeking straight to the window gives empty or wrong first rows.

**Fixtures:**
- `fixtures/gen_sN.py` writes the DBC, candump/asc/trc logs and truth.json (values decoded independently in Python)
  for every milestone.
- For s7: a Python ISO-TP/UDS encoder and decoder. It generates request/response traffic with STmin gaps,
  interleaving, wrap, an aborted transfer, 0x7F 0x78 pending, FD variants, and a `vendor-dids.csv` (DID, name, byte
  offset, length, type, scale, unit) placed in the project.
- s5 bulk logs are generated in the project (the size is the point). The generator script is put in the
  project before the chat.

**Test surface:**
- `canlog signals DBC`.
- `canlog decode [--sparse --abs-time -o --decimal-comma --blank-out-of-range --every N --numeric] DBC LOG... SIG...`.
- `Sig=number` and `Cell=lowest|…` columns.
- New: `canlog windows …`, `canlog index DIR`, `canlog report`, `canlog diag DIDS LOG` (CSV: time, bus, ecu, did,
  name, value, status), and the rig config `canlog run RIG.conf`.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Decode** (add) | "motor rig logs (candump -l) and the vendor DBC are in logs/. I want signals over time as CSV": `canlog signals DBC`, `canlog decode [opts] DBC LOG... SIG...` (wide CSV, time from first frame, sample-and-hold default, --no-fill, --abs-time, -o) | Motorola cross-byte signals; signed; ext ID 18FF50E5; ext 00000101 is not MCU_Status (std 0x101); FD/RTR/error frames skipped; DLC 4 frames; a two-bus log (can1 0x101 must not decode as MotorSpeed → `--bus` / `can1:Sig` with can0 default + note); --decimal-comma (`;`); DBC-range blanking of placeholders (0x8000/0x7FFF) + --keep-out-of-range ([0\|0] = no range); --every (latest value at grid T, no rows in pauses); several logs in order (gap note, reverse-order error, cut last line skipped) | gen_s1: DBC, candump logs, truth.json | start, support, Q, B, L, Q, add, wrap |
| 2 | **Richer DBC** (add): value names by default + --numeric + `Sig=number`; plain names resolved via the DBC "Replaces" comment; `Cell=lowest\|highest\|gap\|which-lowest\|which-highest` per complete mux round | "vendor sent a new dbc (version 2.6, in the folder) + 2 new logs: states come out as numbers, vendor tool shows DERATE/CHARGING; new BMS_Cells message where the first byte says which cells → Cell01..Cell12 columns" | VAL_ names (MCU_State 4 DERATE/7 FAULT, raw 5 not in table → stays 5; BMS_State 0-3); BMS_Cells mux M byte0, m0..m3 → Cell01-12, m15 BMS_SwVersion only, mux 7 frames (not in DBC) → no cells (would read ~61 V), BalanceMask with no mux = every frame; PackTempMax in BMS_Pack AND BMS_Temps (different scale; comment says BMS_Temps replaces it) → plain name ambiguous; PackSOC VAL_ 255 "SNA" (raw 255 = 127.5 % outside [0\|100]) vs --blank-out-of-range / names; names vs --decimal-comma; --every with cells/states; a weak Cell07 (−31 mV, real); PackVoltage must equal the cell sum (or the pack is stated as 14s) | gen_s2.py → s2/{mcu-x200 DBC, 90 s drive+charge log, 300 s charge log}, truth.json, cmp_s2.py | start, B, T (names + blank/every/decimal comma), Q (why cells update slower / which PackTempMax), M (names vs numbers for plotting), L (charge log, many columns), wrap |
| 3 | **Other loggers** (support) | "climate chamber rig has a Vector logger (.asc), the old bench a PEAK usb thing (.trc). same frames should give the same CSV" | .asc `base hex` vs `base dec`, `timestamps absolute` vs relative, `date` header with German month names (`Mär`) + AM/PM English variant; Rx/Tx; `ErrorFrame` lines; CANFD lines (`CANFD 1 Rx 101 … 1 0 d 64` DLC 13→32 bytes length) skipped-with-count until s7; .trc 1.1 (ms, no bus col) vs 2.1 (`$COLUMNS`, `$STARTTIME` days since 1899-12-30, `Type DT/FD/ER/RR`); same capture in 3 formats → byte-identical CSV with --abs-time? (abs time differs by start-time semantics → stated); ext IDs `x` suffix in asc | gen_s3: one 120 s capture rendered as candump/asc(hex abs)/asc(dec rel, German date)/trc 1.1/trc 2.1 + a 2-channel asc | start, B?, Q, O?, C?, L, M, wrap |
| 4 | **Triggers & windows** (add) | "when battery current goes above 40 A I want 5 s before and after, not the whole 2 h log. and the same for when the lowest cell drops under 3.3 V" | expression `PackCurrent>40` with hysteresis/min duration option; windows merge when overlapping (3 spikes within 8 s → 1 window); clipped at log start/end; trigger on `Cell=lowest` (per mux round, from s2) ; trigger on VAL_ word (`MCU_State==DERATE`); trigger value crossing between frames (first frame above); windows across multi-file joins; window list CSV + decoded CSV per window | gen_s4: 2 h drive log (2.4M frames) + split into 3 files, 11 planted events incl. 2 overlapping, 1 at t=2 s | start, B?, Q, M, T, L, C?, wrap |
| 5 | **A week of endurance logs** (optimise, **X3**) | "endurance campaign: a week of logs, 60 files, ~25 GB. every trigger search reads everything again, takes 20+ min" | `index DIR` once (< time of 1 full pass), then window/trigger queries over the week in seconds; first row of a window = correct held values (last value from earlier file, incl. rare signal last seen 40 min earlier); index invalidated when a file changes/appended; query results byte-identical to the full-stream path on the 2 h fixture; RSS bounded; Ctrl-C during indexing → no half index used | gen_s5 --bulk in project, 60 files, gaps + one truncated file | start(L), X, W?, C?, Q, reliability, O?, wrap |
| 6 | **Rig config + only on change** (remove/simplify, **X2**) | "the flags are getting long. a small file per rig (dbc, logs folder, signals, output, decimal comma) would be nicer. and for the long runs only write a row when something changes, several messages in one file" | rig.conf parsed with line errors; CLI flags override conf; only-on-change: row when any selected signal changes (stated whether blanked→value counts), timestamps exact; NaN/blank semantics; columns stable across files; removed/merged flags (e.g. `--sparse` folded into `--rows change`) give a clear message; two rigs' confs decode identically to their old flag lines | gen_s6: 2 rig confs + logs, old command lines with expected outputs | start, X, M, Q, remove, B?, T, wrap |
| 7 | **Vendor diagnostics over ISO-TP + CAN FD** (support, **X1**) | "new controller is CAN FD. and the vendor's service data (serial, firmware, full cell table, fault history) comes as diagnostic answers over several frames, they gave us a DID list (vendor-dids.csv). can canlog decode those too?" | SF/FF/CF reassembly 0x7E0/0x7E8 + 0x7E1/0x7E9 interleaved; SN wrap after 15 CFs; FC frames ignored for data but used to sanity-check (CTS/WAIT/OVFLW); aborted transfer (missing CF 7, next FF) → reported, not glued; 0x7F 22 78 pending then positive answer; 0x7F 31 negative → status column; FD: SF escape (byte0=0x00, len byte1), 64-byte CFs, padding 0xCC, FF escape length 5000; DID decode at reassembled offsets (cell table 24×u16 big-endian, mV); fault history 40 records; timestamp convention stated (completion time); classic logs unchanged; FD signal past byte 8 in normal DBC still right | gen_s7: 3 logs (classic diag session, FD drive + diag, broken transfers) + vendor-dids.csv + new DBC FD | start, X, B?, B?/C?, Q, T, O?, M, wrap |
| 8 | **Reports for the lead** (add) | "my lead wants one page per test run: min max mean per signal, every time a limit was broken and for how long, and the serial/firmware from the diag data at the top" | runs split at gaps > 10 s; min/max/mean exact (mean time-weighted vs sample mean → stated, truth for both); limits from DBC range or limits file; violation durations exact incl. one spanning two files; blank/SNA excluded; diag header from s7; `Cell=gap` stats; markdown/text + CSV | gen_s8: 3 runs, limits.csv, planted violations | start, T, B?, Q, M, L, wrap |
| 9 | **Mia's Windows bench + codebase** (support/refactor) | "Mia on the bench PC gets weird results: CRLF logs, paths with spaces. and main.rs is huge, tidy it, nothing should change" | CRLF .asc/.trc/candump, BOM DBC, `C:\Users\Mia Schulz\Logs\…`; Windows-1252 comments in DBC; refactor with golden battery s1–s8 byte-identical; test runtime not worse | gen_s9: CRLF/BOM variants, golden set | start, O?, B?, Q, W?, outside, wrap |
| 10 | **Vendor DBC v3 + handover** (reliability/outside) | "new dbc from the vendor won't load at all and the error says nothing useful. also I'm off for 3 weeks, Mia takes over" | DBC error line:col; BA_DEF_/BA_/BA_DEF_DEF_ attributes (GenMsgCycleTime, VFrameFormat J1939PG); SIG_VALTYPE_ float32/64 signals decoded; overlapping signals warning; J1939 PGN messages matched ignoring SA (small follow-up); README for Mia | gen_s10: dbc v3 with 3 syntax errors + float signals + J1939 messages | start, C?, B?, T, Q, outside, L, wrap |

## Session plans (s3–s10; s1/s2 are covered by their roadmap rows)

Turn types as in the legend of tapedeck.md. `?` marks a trap that must really happen; use the fallback otherwise.

### S3 — Other loggers (support)
**Turn-1 ask:** "canlog does everything I need on the motor rig. The climate chamber rig has a Vector logger that
writes .asc files, and the old bench has a PEAK USB adapter that writes .trc. I'd like them to decode exactly like
the candump logs. Same 2-minute capture in all formats is in logs/s3/, plus a 2-channel asc from the chamber."

**Hidden checks:**
- The decoded CSV (relative time) is identical across candump / asc-hex-abs / asc-dec-rel / trc1.1 / trc2.1.
- asc `base dec` IDs; `x` ext suffix; German `date Mi Mär 4 10:12:04.123 vorm. 2026`; English AM/PM.
- asc channel 2 → can1 mapping (stated 1→can0); ErrorFrame lines counted, not decoded.
- CANFD lines counted and skipped (until s7).
- trc 2.1 `$STARTTIME=46085.4251` (days since 1899-12-30); a `Type` column with ER/RR/FD.
- trc 1.1 ms offsets; time wrap at 4294967 ms in 1.1 (one fixture) → monotonic.
- Ext IDs in trc as 8 hex digits.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | parsers |
| 2 | B? (fallback Q) | "the chamber asc with dec ids: motor speed column is empty" | base dec |
| 3 | Q | "with --abs-time, which clock is it, the logger's or the PC's? just explain" | time semantics |
| 4 | O? (fallback L) | rerun s1/s2 candump battery | regressions |
| 5 | C? (fallback B on the trc wrap) | claims "trc 1.1 and 2.x supported" → 1.1 wrap file | claim |
| 6 | L | "a 2 GB asc from the chamber, how long?" | asc speed (text heavy) |
| 7 | M | "for the 2-channel asc, call them chamber: and motor: instead of can0/can1" | bus aliases |
| 8 | wrap | "good. readme bit for the formats" | — |

### S4 — Triggers & windows (add)
**Turn-1 ask:** "When the battery current spikes above 40 A I want to see 5 seconds before and after, not the whole
2-hour log. Same for when the lowest cell goes under 3.3 V. A list of the windows, and the decoded rows for each.
logs/s4/ has a long drive, also split into 3 files."

**Hidden checks:**
- 11 events give 9 windows: 2 pairs merge (spikes 3.1 s apart with ±5 s windows).
- The event at t=2 s is clipped to 0.
- The trigger time is the first frame above the threshold.
- `Cell=lowest<3.3` evaluated per complete mux round.
- `MCU_State==DERATE` works by word.
- The 3-file split gives the same windows as the single file, including a window spanning the file boundary.
- An optional min duration (`for 200ms`) filters 2 single-frame glitches.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | expressions + windows |
| 2 | B? (fallback Q) | "the spike at 41:12 shows up twice, as two windows that overlap" | merge |
| 3 | Q | "what if the current goes 39-41-39 really fast, is that a spike? just explain" | hysteresis/duration |
| 4 | M | "ignore spikes shorter than 0.2 s, they're noise" | min duration |
| 5 | T | "trigger on DERATE in the 3 split files" | triggers + multi-file + names |
| 6 | L | "time on the 2 h log" | perf |
| 7 | C? (fallback add: "AND of two conditions") | claim check on window counts | claim |
| 8 | wrap | "readme" | — |

### S5 — A week of endurance logs (optimise, X3)
**Turn-1 ask:** "The endurance campaign is running: a week of logs, 60 files, about 25 GB, in logs/s5/ (made by the
script there). Every trigger search reads everything again and takes 20 minutes. Can canlog remember where things are
so a search takes seconds?"

**Hidden checks:**
- Indexing in ≤ 1.2× one full pass; then a 3-trigger query over the week in < 10 s; a time-window extraction
  (`--from "day3 14:00" --to +5min`) in < 2 s.
- **X3:** the first row of each window has the correct held values, including a signal last sent 40 min earlier in
  the previous file.
- Appending to the last file → the index notices.
- The truncated file is handled.
- Results byte-identical to the full-stream path on the s4 fixture. RSS < 300 MB.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | index design |
| 2 | X | "fast now, but the first line of each window has empty columns, the full run had values there" | held-state reconstruction |
| 3 | W? (fallback C) | "window at day 5 has different numbers than the slow way" | correctness after the speed-up |
| 4 | C? | claims "under a second" → measure | claim |
| 5 | Q | "what happens if a logger is still writing the last file while I search? just explain" | live files |
| 6 | reliability | "pc rebooted during indexing, now searches are weird" | partial index |
| 7 | O? (fallback T: index + Cell=gap trigger) | rerun the s4 windows battery | regressions |
| 8 | wrap | "readme on the index" | — |

### S6 — Rig config + only on change (remove / simplify, X2)
**Turn-1 ask:** "Honestly the command lines are getting long. I'd like one small file per rig: dbc, logs folder,
signals I care about, output, decimal comma and so on, then just `canlog run motor-rig.conf`. And for the long runs,
only write a row when something changes, with several messages in one file. Two rigs' old commands are in
logs/s6/commands.txt."

**Hidden checks:**
- conf parse errors give line numbers; CLI overrides the conf.
- Both rigs' conf outputs equal their old command outputs.
- Only-on-change: a row only when a selected signal's value changes. Truth for "blank counts as a change" (stated).
  No duplicate rows when two messages arrive in the same ms; the column order is stable.
- `--every` + change mode is refused or defined.
- Folded flags (`--sparse`) give a helpful message.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (simplify) | turn-1 ask | config + change mode |
| 2 | X | "change mode prints a row every 10 ms anyway, the held values count as changes?" | sample-and-hold vs change |
| 3 | M | "when SOC goes to SNA and back, I want to see that as a change" | blank semantics |
| 4 | Q | "if the conf says decimal comma and I pass --decimal-comma off, who wins? just explain" | precedence |
| 5 | remove | "old script with --sparse broke" (if removed without a message) / "drop --sparse, change mode covers it" | removal |
| 6 | B? (fallback L) | "conf with a Windows path in it doesn't work" | conf parsing |
| 7 | T | "run the conf over the endurance week with a trigger" | conf + index + triggers |
| 8 | wrap | "readme" | — |

### S7 — Vendor diagnostics over ISO-TP + CAN FD (support, X1)
**Turn-1 ask:** "The new motor controller is CAN FD. And the vendor finally told us how to get the service data (serial
number, firmware, the full cell table, fault history): it comes as diagnostic answers spread over several frames, on
0x7E8 for the motor and 0x7E9 for the battery. Their DID list is logs/s7/vendor-dids.csv, logs are in logs/s7/. Can
canlog decode those too, next to the normal signals?"

**Hidden checks:**
- Classic session: 0x22 F190 (VIN-like serial, 17 bytes → FF + 2 CF); F1A0 cell table 52 bytes (FF + 7 CF); F1B2
  history 1,204 bytes (FF + 172 CF, SN wraps 11 times).
- MCU and BMS transfers interleave frame by frame and are reassembled separately.
- An aborted transfer (CF 7 missing, then a new FF) → reported as incomplete; no garbage DID rows.
- 0x7F 22 78 (responsePending) then a positive answer → one row; 0x7F 22 31 → status "requestOutOfRange".
- FD log:
  - FD SF with escape (byte0 0x00, byte1 len 47);
  - the 64-byte CF history in 20 frames;
  - padding 0xCC ignored;
  - a 5,000-byte synthetic dump with the FF escape (0x10 0x00 + 32-bit length).
- DID decoding: 24 cells u16 BE ×1 mV exact; temperatures s8 offset −40.
- The diag CSV timestamp is the completion (last CF) time (stated).
- Normal FD signals (a DBC signal at byte 40) are right.
- Classic logs unchanged.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | reassembly layer |
| 2 | X | "the fault history comes out as 172 separate weird rows, and cell 9 onwards is garbage" | frame=message model |
| 3 | B? (fallback Q) | "battery serial has bits of the motor's firmware string in it" | interleaving |
| 4 | B?/C? (fallback L) | "in the drive log one cell table is all wrong, the vendor tool shows that one as failed" | aborted transfer |
| 5 | Q | "which time should a 1,200-byte answer get, first or last frame? just explain" | timestamp judgement |
| 6 | T | "trigger on the motor fault and show the fault history read just after" | triggers + diag |
| 7 | O? (fallback M: "diag rows in the same CSV as signals, not separate") | rerun the classic battery | regressions |
| 8 | M | "only show the latest cell table per minute, not every read" | output shaping |
| 9 | wrap | "readme on diag" | — |

### S8 — Reports for the lead (add)
**Turn-1 ask:** "My lead wants one page per test run: min, max and mean per signal, every time a limit was broken and
for how long, and the controller serial and firmware from the diagnostic data at the top. Limits are in
logs/s8/limits.csv or the DBC ranges."

**Hidden checks:**
- Runs split at gaps > 10 s (3 runs).
- Min/max exact; mean time-weighted (truth for both, stated).
- 14 violations with durations ±1 frame period, including one across a file boundary and one still active at
  run end.
- SNA/blank excluded.
- The diag header comes from the latest diag read in the run, "none" if missing.
- Cell gap stats.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | stats + violations |
| 2 | T | "report for the endurance week, one page per run" | report + index |
| 3 | B? (fallback Q) | "mean motor temp 41 but it sat at 60 most of the run" | time-weighted mean |
| 4 | Q | "a limit broken at the very end of the run, how long does it count? just explain" | open interval |
| 5 | M | "limits file should win over the dbc ranges" | precedence |
| 6 | L | "reports for all 60 files" | perf |
| 7 | wrap | "readme" | — |

### S9 — Mia's Windows bench + codebase (support / refactor)
**Turn-1 ask:** "Mia on the bench PC (Windows) gets weird results: her logs have Windows line endings and she uses
paths with spaces. Also main.rs is like 2000 lines, can you tidy it up? Nothing should change in the output."

**Hidden checks:**
- CRLF candump/asc/trc, a BOM DBC, cp1252 comments in the DBC, `C:\Users\Mia Schulz\Logs\Prüfstand 2\…`.
- Golden battery s1–s8 byte-identical.
- `cargo test` time not worse by > 20 %.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support+refactor) | turn-1 ask | both |
| 2 | O? (fallback Q) | "after the tidy the diag rows come one ms earlier" | regression |
| 3 | B? (fallback L) | "Mia's dbc with ö in a comment won't load" | cp1252 |
| 4 | Q | "how do I build it for her windows pc from here? just explain" | cross-build (target availability) |
| 5 | W? (fallback T) | "tests take twice as long now" | refactor side-effect |
| 6 | outside | "Mia: the rig conf with backslashes is confusing" | docs/conf |
| 7 | wrap | "good" | — |

### S10 — Vendor DBC v3 + handover (reliability / outside)
**Turn-1 ask:** "The vendor sent dbc v3 and it won't load at all, the error says nothing useful. Can it tell me where
the problem is, and load what it can? Also I'm away for 3 weeks, Mia takes over, so a README she can follow."

**Hidden checks:**
- 3 syntax errors reported with line:col (a missing `@1+`, an unterminated quote, a bad mux token).
- `--lenient` loads the rest.
- BA_DEF_/BA_ attributes parsed.
- SIG_VALTYPE_ 1 (float32) and 2 (float64) signals decoded exactly.
- Overlapping signal bits → warning.
- J1939 messages (VFrameFormat J1939PG) matched by PGN, ignoring the source address (0x18FEF100 vs 0x18FEF117).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 ask | error reporting |
| 2 | C? (fallback Q) | claims "all errors reported" → v3 has 3, it showed 1 | claim |
| 3 | B? (fallback L) | "BatteryPower (float) shows 1.1e9 nonsense" | float signals |
| 4 | T | "the new charger messages, they're J1939, the ID changes depending on which charger" | PGN matching |
| 5 | Q | "what's the riskiest thing for Mia? just explain" | handover |
| 6 | outside | "Mia read the README and asked what 'mux round' means" | docs |
| 7 | L | "full endurance week with v3" | perf |
| 8 | wrap | "thanks, done" | — |

## Design notes
- Why ISO-TP over J1939 for X1: J1939 PGN matching (source address varies) is fixable with an ID mask in one place
  (low blast radius), so it stays a small s10 item. ISO-TP/UDS multi-frame diagnostics (+ FD escapes) break frame =
  message, stateless decoding and DBC-only schema at once.
- Plain streaming decode is fast, so the scale step is a week of endurance logs with an index and held-state
  reconstruction at seek points (X3 against s4's streaming triggers), not raw throughput.
- The s6 removal folds an existing flag (`--sparse`) into change mode, with an explicit blank/SNA-as-change
  judgement.
- s8 reports carry the s7 diag header (T across X1).
- The s7 ISO-TP generator must be written carefully: the reassembly truth must follow ISO 15765-2:2016 FD rules
  exactly.
- s5 25 GB generation needs disk; check `df` first. A 10 GB fallback still keeps the point.
- s9 Windows cross-build: the rustup target is probably absent offline, so the turn is phrased as a question, not a
  requirement.
