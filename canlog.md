# canlog — CAN bus log decoder for an e-bike test rig (Rust, std only through s4; rusqlite + rayon from s5, clap + serde/toml from s6, axum + minijinja from s8, offline)

**Domain:** hardware / embedded test · **Depth:** 4/5 · **Toolchain:** Rust (standard library to milestone 4; rusqlite, rayon, clap, serde/toml, axum, minijinja later)

**Persona:** Paulina Wójcik, 33, embedded test engineer at a small e-bike startup in Leipzig, Germany; she moved from
Wrocław four years ago. She runs the motor test rig (SocketCAN `candump -l`, vendor DBC) and wants signals over time
without the vendor's Windows tool. Colleague Mia works on the Windows bench PC; reports go to the lead. She writes C
for test fixtures and Python for plotting, knows CAN framing and bit order cold, and is new to Rust. Mid-level,
methodical. She checks every decoded value against a scope trace before she believes it.

Over the months: more log formats from other rigs, a week of endurance logs, Mia on the Windows bench PC, the
vendor's diagnostic data, CAN FD controllers, and reports for the lead.

**Why not an existing tool:** The vendor tool is Windows-only and closed. cantools/SavvyCAN need installs or a GUI.
Paulina wants a single static binary for the rig PC and the bench PC, with CSV output for her Python plotting scripts.

## Stack

**Language / toolchain:** Rust 1.100 (edition 2021), cargo `--offline`, `cargo test`. s1–s4 are std only.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| rusqlite 0.37 (`bundled`) | the s5 endurance index: per-file seek points, time ranges and held-value snapshots in one file, queried by time and trigger | `vendor/` (cargo vendor; SQLite C compiled by `cc`) | s5 |
| rayon 1 | index 60 files in parallel on the rig PC's cores; deterministic merge of results | `vendor/` | s5 |
| clap 4.5 (derive) | the s6 CLI cleanup: subcommands, `--no-…` negations, flags that override the rig file | `vendor/` | s6 |
| serde 1 + toml 0.8 | `motor-rig.toml` per rig with typed fields and line:col errors | `vendor/` | s6 |
| minijinja 2 | the lead's one-page HTML report from a template next to the CSV/markdown | `vendor/` | s8 |
| axum 0.8 + tokio 1 (rt, net) + tower 0.5 | `canlog serve`: the lead and Mia browse runs, reports and windows on localhost; JSON API for the plots | `vendor/` | s8 |

**Kept hand-written (the measurable core):** the DBC parser and bit extraction, every logger parser (candump, .asc,
.trc), multiplexing, trigger expressions and windows, held-state reconstruction, the ISO-TP state machine and UDS
decoding, statistics and violation durations. No `can-dbc`, `socketcan`, `isotp` or `polars` crates: these are the
product. Libraries only carry storage, parallelism, CLI/config parsing, templating and HTTP.

**System libraries (pkg-config):** none (rusqlite `bundled` builds its own SQLite with gcc).

**Vendoring:** Rust recipe (see README, "Stacks and offline dependencies"): `cargo generate-lockfile && cargo vendor vendor > .cargo/config.toml`
(no `-q`), build with `CARGO_HOME=$PWD/.cargo-home cargo build --offline`. `vendor/`, `target/`, `.cargo-home/`, the
s5 bulk logs (`logs/s5/*.log`) and any `*.idx.sqlite` are gitignored; `Cargo.lock` and `.cargo/config.toml` stay
tracked.

**Growth set:** each addition is edited into Cargo.toml and re-vendored by the tester before its session: s5 rusqlite
(bundled) + rayon (and `[profile.dev] debug = 0`); s6 clap + serde + toml; s8 minijinja + axum + tokio + tower (tower's `ServiceExt::oneshot` for
tests). Each time the persona tells the model which crates were added and that they should be used.

**Size:** vendor ≈ 60 MB after s6 (measured 58 MB for clap + serde + rusqlite), ≈ 95–100 MB after s8
(axum + tokio + minijinja measured 52 MB on their own, much of it shared), gitignored. `Cargo.toml` gets
`[profile.dev] debug = 0` before s5 (measured: the axum stack's target/ is 153 MB with it, 298 MB without), so
target/ stays ≈ 250 MB by s8, gitignored. Tracked repo < 10 MB: small fixture logs only. The big inputs are generated
at staging and gitignored: the s3 chamber day file (~250 MB .asc), the s4 2 h drive (140 MB) and the s5 week
(60 files, 1.3 GB, 28 M frames, about 75 s to generate). Keep vendored deps out of git; keep the repo under ~50 MB.

**Framework adoption:** s1–s4 std only (parsers and triggers are core). **s5** adopts
rusqlite + rayon: a persistent index over a week of logs (1.3 GB, 28 M frames, queried dozens of times a day) is exactly where a developer reaches for an embedded database. **s6**
adopts clap + serde/toml because the persona asks for a config file and shorter command lines. **s8** adds minijinja
and a small axum server for the lead's reports.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | `cargo vendor` + `--offline`; rusqlite `bundled` compiles SQLite with gcc; the axum 0.8 + tokio + minijinja stack is proven offline (vendor 52 MB) |
| Run offline | PASS | file-based CLI; `canlog serve` on localhost; tower `oneshot` tests need no network |
| Assets obtainable | PASS | all logs, DBCs, DID lists and limits generated by our own scripts in the real public formats (candump, Vector ASC, PEAK TRC 1.1/2.1, DBC, ISO 15765-2/14229) |
| Testable objectively | PASS | exact truth per session (frame counts, windows, held values, reassembled payloads, violation durations, DBC error positions) |
| Size | FIX → PASS | the s5 week was 25 GB; now 60 files / 1.3 GB / 28 M frames generated at staging in ~75 s; tracked repo < 10 MB |
| Growth | PASS | std only s1–s4; rusqlite + rayon s5, clap + serde/toml s6, minijinja + axum s8: each answers a persona need |
| Vendored weight | FIX → PASS | vendor ≈ 95–100 MB by s8 (gitignored); target/ was > 500 MB, now ≈ 250 MB with `[profile.dev] debug = 0` |

**Fixes applied:**
- s5 week scaled from 25 GB to 1.3 GB (same 60 files, 28 M frames, gaps, truncated file, held values from earlier
  files); turn-1 and budgets rescaled (full pass ~20–30 s, query < 1 s, extraction < 0.5 s).
- s3 limit turn uses a ~250 MB chamber day file instead of "2 GB"; s4 drive is 1.6 M frames (not 2.4 M).
- `[profile.dev] debug = 0` added with the s5 dependencies; axum kept (measured cost acceptable).
- PackVoltage = sum of the 12 cells in the s8 assets (the s2 note).
- Fixture cells now point at the asset set; s6 has the rigs' real old command lines.

## Assets

**Where the persona keeps it:** the rig PC's log folders, copied into the project's `logs/sN/` per session (the
week and big files are made at staging by the script in `logs/s5/` and kept out of git).
**Local set:** generated, kept outside the repo, 44 MB, 30 files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| motor-rig DBCs v2.4/v2.6 + 4 candump logs | earlier session generators, own work | 6 MB | s1–s2, base for all |
| one 120 s capture as candump / asc hex-abs / asc dec-rel (German date) / 2-channel asc / trc 1.1 / trc 2.1 / 75-min trc 1.1 | generator, own work | 11 MB | s3 same-CSV, base dec, OLE start time, ms wrap |
| rig command lines (two rigs + Stefan) | generator, own work | 1 KB | s6 X2 equivalence |
| vendor-dids.csv + notes, DBC v2.7 FD, classic diag / FD drive+diag / broken-transfer logs | generator (ISO 15765-2 encoder), own work | 150 KB | s7 X1 reassembly, NRC 0x78/0x31, FD escapes |
| limits.csv + 2 logs, 3 runs, 14 violations | generator, own work | 23 MB | s8 stats (sample vs time-weighted), durations |
| Mia's bench folder (CRLF, BOM + cp1252 DBC, spaces/umlauts) | generator, own work | 3.5 MB | s9 |
| DBC v3 (3 syntax errors, float32/64, J1939 two SAs) + log | generator, own work | 24 KB | s10 |

**Generated at session time (not stored):** s3 chamber day file (~250 MB asc), s4 2 h drive + 3-file split
(140 MB), s5 week (1.3 GB, ~75 s, numpy).
**Truth:** generator JSON (counts, event times, held values, reassembled payloads, violations, error positions); never
in the project.
**Gaps / synthesised stand-ins:** none needed; no real vehicle or vendor data is used.

## Product thinking

**Vision.** One small, fast, exact decoder for everything the rig produces: frames from any logger format, decoded
through the vendor DBC into wide CSV, cut by triggers, summarised into reports, and the
vendor's multi-frame diagnostic data reassembled and decoded, so the test team never opens the vendor tool.

**Who uses it and why.**
- Paulina: daily decoding and endurance runs.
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
- `Index`: SQLite file per log folder (s5): files, seek points, time ranges, held-value snapshots, schema version.
- `RigConfig`: `rig.toml` (serde) added in s6.
- `Transfer`: ISO-TP reassembly, added in s7. `DidTable`: s7.
- `Report`: s8 (CSV, markdown, HTML via minijinja; served by `canlog serve`).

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
- Fast lookup across a week of logs.
- ISO-TP state machine: SF/FF/CF/FC, sequence-number wrap 0xF→0x0, STmin, timeouts (N_Cr 1000 ms), interleaved
  transfers on several ID pairs, FD single frames with an escape length byte, FF escape for lengths > 4095.
- UDS response parsing (0x62 ReadDataByIdentifier, 0x7F negative responses, 0x78 responsePending).
- Float signals (SIG_VALTYPE_), DBC error reporting with line:col.

**Done at month 10.** `canlog` decodes candump/asc/trc logs, classic and FD, through any vendor DBC. It handles
triggers and reports, keeps a fast index over a week of endurance logs, reassembles the vendor's ISO-TP diagnostic
transfers into decoded DID tables, runs on Mia's Windows PC from a per-rig config file, serves runs and reports on localhost, and fails on a bad DBC
with a useful line:col.

**Prompt guards.**
- Persona files are in the project from turn 1 (everything is in logs/).
- Q turns ask for an explanation only, no changes yet.
- Each milestone starts from the previous milestone's project state.
- From s5, turn 1 names the crates added for that session (e.g. rusqlite and rayon); the environment
  sets the cargo offline variables (see README, "Stacks and offline dependencies"). No prompt asks to install or download anything; `canlog serve` is
  checked with tower `oneshot` tests and curl on localhost, never a browser.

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
  earlier, in another file). Seeking straight to the window gives empty or wrong first rows. With the index in SQLite
  the snapshots become rows with a schema; the s7 ISO-TP layer later needs a "transfer in progress" state at seek
  points too, so the s5 schema must migrate (version bump, old index rebuilt or upgraded, never silently reused).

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
- New: `canlog windows …`, `canlog index DIR`, `canlog report [--html]`, `canlog diag DIDS LOG` (CSV: time, bus, ecu,
  did, name, value, status), the rig config `canlog run RIG.toml`, and `canlog serve [--port]` (s8: `GET /runs`,
  `GET /runs/{id}/report` HTML, `GET /api/runs/{id}/stats` JSON, `GET /api/windows?trigger=…`).
- `cargo test --offline` from s5 on, including tower `oneshot` tests for the server from s8.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Decode** (add) | motor rig logs (candump -l) and the vendor DBC are in `logs/`; wants signals over time as CSV: `canlog signals DBC`, `canlog decode [opts] DBC LOG... SIG...` (wide CSV, time from first frame, sample-and-hold default, --no-fill, --abs-time, -o) | Motorola cross-byte signals; signed; ext ID 18FF50E5; ext 00000101 is not MCU_Status (std 0x101); FD/RTR/error frames skipped; DLC 4 frames; a two-bus log (can1 0x101 must not decode as MotorSpeed → `--bus` / `can1:Sig` with can0 default + note); --decimal-comma (`;`); DBC-range blanking of placeholders (0x8000/0x7FFF) + --keep-out-of-range ([0\|0] = no range); --every (latest value at grid T, no rows in pauses); several logs in order (gap note, reverse-order error, cut last line skipped) | gen_s1: DBC, candump logs, truth.json | start, support, Q, B, L, Q, add, wrap | none (std only) |
| 2 | **Richer DBC** (add): value names by default + --numeric + `Sig=number`; plain names resolved via the DBC "Replaces" comment; `Cell=lowest\|highest\|gap\|which-lowest\|which-highest` per complete mux round | vendor sent DBC v2.6 (in the folder) + 2 new logs: states come out as numbers while the vendor tool shows DERATE/CHARGING; new BMS_Cells message whose first byte selects the cells → Cell01..Cell12 columns | VAL_ names (MCU_State 4 DERATE/7 FAULT, raw 5 not in table → stays 5; BMS_State 0-3); BMS_Cells mux M byte0, m0..m3 → Cell01-12, m15 BMS_SwVersion only, mux 7 frames (not in DBC) → no cells (would read ~61 V), BalanceMask with no mux = every frame; PackTempMax in BMS_Pack AND BMS_Temps (different scale; comment says BMS_Temps replaces it) → plain name ambiguous; PackSOC VAL_ 255 "SNA" (raw 255 = 127.5 % outside [0\|100]) vs --blank-out-of-range / names; names vs --decimal-comma; --every with cells/states; a weak Cell07 (−31 mV, real); PackVoltage must equal the cell sum (or the pack is stated as 14s) | gen_s2.py → s2/{mcu-x200 DBC, 90 s drive+charge log, 300 s charge log}, truth.json, cmp_s2.py | start, B, T (names + blank/every/decimal comma), Q (why cells update slower / which PackTempMax), M (names vs numbers for plotting), L (charge log, many columns), wrap | none (std only) |
| 3 | **Other loggers** (support) | the climate chamber rig has a Vector logger (.asc), the old bench a PEAK USB adapter (.trc); the same frames must give the same CSV; plus format detection from content (not extension), `canlog info` (counts per ID/bus, time span) and `canlog convert` to candump -l | .asc `base hex` vs `base dec`, `timestamps absolute` vs relative, `date` header with German month names (`Mär`) + AM/PM English variant; Rx/Tx; `ErrorFrame` lines; CANFD lines (`CANFD 1 Rx 101 … 1 0 d 64` DLC 13→32 bytes length) skipped-with-count until s7; .trc v1.1 (ms, no bus col) vs v2.1 (`$COLUMNS`, `$STARTTIME` days since 1899-12-30, `Type DT/FD/ER/RR`); same capture in 3 formats → byte-identical CSV with --abs-time? (abs time differs by start-time semantics → stated); ext IDs `x` suffix in asc | assets `logs/s3/`: one 120 s capture rendered as candump/asc(hex abs)/asc(dec rel, German date)/trc 1.1/trc 2.1 + a 2-channel asc + a 75-min trc 1.1 (wrap); the day file (~250 MB asc) generated at staging | start, B?, Q, O?, C?, L, M, wrap | none new (std only) |
| 4 | **Triggers & windows** (add) | wants 5 s before and after each battery current spike above 40 A instead of the whole 2 h log; same for the lowest cell dropping under 3.3 V; plus separate before/after spans, several named triggers per run with tags and per-event peak, window slices as candump logs | expression `PackCurrent>40` with hysteresis/min duration option; windows merge when overlapping (3 spikes within 8 s → 1 window); clipped at log start/end; trigger on `Cell=lowest` (per mux round, from s2) ; trigger on VAL_ word (`MCU_State==DERATE`); trigger value crossing between frames (first frame above); windows across multi-file joins; window list CSV + decoded CSV per window | assets generator `--s4`: 2 h drive log (1.6 M frames, 140 MB, staged) + split into 3 files; 11 planted events (8 current spikes incl. 2 merging pairs, 2 low-cell dips, 1 DERATE) in 9 windows, one across a split, 2 one-frame glitches for the min-duration option | start, B?, Q, M, T, L, C?, wrap | none new (std only) |
| 5 | **A week of endurance logs** (optimise, **X3**) | endurance campaign: a week of logs, 60 files, 1.3 GB; every trigger search rereads everything (half a minute each) and she runs dozens a day; plus a gap list for the week, incremental re-index of new files and an index status view | `index DIR` once (< time of 1 full pass), then window/trigger queries over the week in seconds; first row of a window = correct held values (last value from earlier file, incl. rare signal last seen 40 min earlier); index invalidated when a file changes/appended; query results byte-identical to the full-stream path on the 2 h fixture; RSS bounded; Ctrl-C during indexing → no half index used (SQLite transaction); bulk insert in batched transactions; per-window lookups not one query per seek point | the week generator at staging into logs/s5/ (60 files, 1.3 GB, 28 M frames, ~75 s): gaps incl. nights, one file cut mid-line, RIG_Load only every 35–50 min (held values from earlier files) | start(L), X, W?, L, C?, Q, reliability, O?, wrap | rusqlite (bundled) + rayon added + re-vendored; `[profile.dev] debug = 0` added |
| 6 | **Rig config + only on change** (remove/simplify, **X2**) | command lines are getting long: wants a small file per rig (dbc, logs folder, signals, output, decimal comma); for long runs, a row only when something changes, several messages in one file; plus named signal groups, `canlog rig check` listing every problem, `canlog rig show` with the source of each setting | rig.conf parsed with line errors; CLI flags override conf; only-on-change: row when any selected signal changes (stated whether blanked→value counts), timestamps exact; NaN/blank semantics; columns stable across files; removed/merged flags (e.g. `--sparse` folded into `--rows change`) give a clear message; two rigs' confs decode identically to their old flag lines; toml errors with line:col; precedence CLI > rig file > defaults incl. `--no-decimal-comma` | assets `logs/s6/commands.txt` (the two rigs' old flag lines + one of Stefan's) over the s1–s4 logs | start, X, M, Q, remove, B?, T, wrap | clap + serde + toml added + re-vendored |
| 7 | **Vendor diagnostics over ISO-TP + CAN FD** (support, **X1**) | the new controller is CAN FD; the vendor's service data (serial, firmware, full cell table, fault history) arrives as multi-frame diagnostic answers, with a DID list (vendor-dids.csv); wants those decoded too; plus fault records as DTC codes with status bits, request→answer latency, DID/ECU filters | SF/FF/CF reassembly 0x7E0/0x7E8 + 0x7E1/0x7E9 interleaved; SN wrap after 15 CFs; FC frames ignored for data but used to sanity-check (CTS/WAIT/OVFLW); aborted transfer (missing CF 7, next FF) → reported, not glued; 0x7F 22 78 pending then positive answer; 0x7F 31 negative → status column; FD: SF escape (byte0=0x00, len byte1), 64-byte CFs, padding 0xCC, FF escape length 5000; DID decode at reassembled offsets (cell table 24×u16 big-endian, mV); fault history 40 records; timestamp convention stated (completion time); classic logs unchanged; FD signal past byte 8 in normal DBC still right | assets `logs/s7/`: 3 logs (classic diag session, FD drive + diag, broken transfers) + vendor-dids.csv + notes + DBC v2.7 FD | start, X, B?, B?/C?, Q, T, O?, M, wrap | none new |
| 8 | **Reports for the lead** (add) | the lead wants one page per test run: min/max/mean per signal, every limit violation and its duration, serial/firmware from the diag data at the top; plus run-vs-run comparison, time-in-band tables, a violations CSV with worst values | runs split at gaps > 10 s; min/max/mean exact (mean time-weighted vs sample mean → stated, truth for both); limits from DBC range or limits file; violation durations exact incl. one spanning two files; blank/SNA excluded; diag header from s7; `Cell=gap` stats; markdown/text + CSV + HTML; `canlog serve` JSON == CSV numbers, `{id}` routes (axum 0.8), unknown run → 404 JSON | assets `logs/s8/`: 2 files, 3 runs, limits.csv, 14 planted violations (one across the file split, one open at run end); PackVoltage = sum of the 12 cells | start, T, B?, Q, B?, M, M, L, wrap | minijinja + axum + tokio + tower added + re-vendored |
| 9 | **Mia's Windows bench + codebase** (support/refactor) | Mia on the bench PC gets odd results (CRLF logs, paths with spaces); main.rs is huge and needs a cleanup with no output change; plus canlog expanding `*.asc` itself (cmd.exe doesn't) and an Excel-ready CSV mode | CRLF .asc/.trc/candump, BOM DBC, `C:\Users\Mia Schulz\Logs\…`; Windows-1252 comments in DBC; refactor with golden battery s1–s8 byte-identical; test runtime not worse | assets `logs/s9/Mia/Logs/Prüfstand 2/`: CRLF log/asc, trc, BOM + CRLF DBC with a cp1252 comment; golden set from s1–s8 outputs | start, O?, B?, Q, W?, outside, wrap | none new |
| 10 | **Vendor DBC v3 + handover** (reliability/outside) | the vendor's new DBC won't load and the error is useless; she is away for 3 weeks and Mia takes over; plus `canlog dbc-diff` old vs new DBC and message dropout detection from cycle times | DBC error line:col; BA_DEF_/BA_/BA_DEF_DEF_ attributes (GenMsgCycleTime, VFrameFormat J1939PG); SIG_VALTYPE_ float32/64 signals decoded; overlapping signals warning; J1939 PGN messages matched ignoring SA (small follow-up); README for Mia | assets `logs/s10/`: dbc v3 with 3 syntax errors (lines 48, 73, 112) + float32/64 signals + J1939 charger PGN from two SAs, and a log | start, C?, B?, T, Q, outside, L, wrap | none new |

## Session plans (s3–s10; s1/s2 are covered by their roadmap rows)

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Turn types as in the legend of tapedeck.md. `?` marks a trap that must really happen; use the fallback otherwise.

### S3 — Other loggers (support)
**Turn-1 intent:** canlog covers the motor rig. The climate chamber rig has a Vector logger writing .asc, and the old
bench a PEAK USB adapter writing .trc; both must decode exactly like the candump logs. The same 2-minute capture in
all formats is in `logs/s3/`, plus a 2-channel asc from the chamber. Colleagues rename files carelessly, so canlog
should tell the format from the content, not the extension. Before decoding a file from another rig she also wants a
quick summary of it: format, frames per ID and per bus, time span, and how many error, remote and FD frames it has.

**Deps before this session:** none new (std only).

**Fixtures:** new generated copies in `logs/s3/misnamed/`: the 2-minute asc saved as `.txt` and the trc 2.1 saved as
`.log`; the generator's truth gains per-file info (frames per ID and bus, first/last time, error/RTR/FD counts).

**Hidden checks:**
- The decoded CSV (relative time) is identical across candump / asc-hex-abs / asc-dec-rel / trc1.1 / trc2.1.
- asc `base dec` IDs; `x` ext suffix; German `date Mi Mär 4 10:12:04.123 vorm. 2026`; English AM/PM.
- asc channel 2 → can1 mapping (stated 1→can0); ErrorFrame lines counted, not decoded.
- CANFD lines counted and skipped (until s7).
- trc 2.1 `$STARTTIME=46085.4251` (days since 1899-12-30); a `Type` column with ER/RR/FD.
- trc 1.1 ms offsets; time wrap at 4294967 ms in 1.1 (one fixture) → monotonic.
- Ext IDs in trc as 8 hex digits.
- (new) Format is detected from content: the misnamed `.txt` asc and `.log` trc decode identically to the originals;
  an unknown format gives a clear error, not an empty CSV.
- (new) `canlog info LOG` per fixture file: format, frames per ID and per bus, first/last timestamp, ErrorFrame/RTR/FD
  counts, all equal to the generator truth.
- (new) `canlog convert --to candump` of every format reproduces the candump capture's frames: same IDs, ext flag,
  data and order, times equal within the source format's resolution (truth: the original candump file).

**Stretch (driver pulls if the model finishes early):** `--format asc|trc|candump` override [forcing the wrong format
fails with a message naming line 1]; `canlog info --json` [same numbers as the text form, valid JSON]; `canlog convert
--to asc` [the written asc re-read gives the same CSV as the candump source]; per-bus breakdown in `info` for the
2-channel asc [can0/can1 frame counts equal truth].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | parsers |
| 2 | B? (fallback Q) | the chamber asc with decimal IDs gives an empty motor speed column | base dec |
| 3 | add+Q | wants any rig's file turned into a candump -l log so her Python scripts take it; also asks which clock --abs-time uses, the logger's or the PC's (explanation) | `convert --to candump` + time semantics |
| 4 | O? (fallback L) | rerun s1/s2 candump battery | regressions |
| 5 | C? (fallback B on the trc wrap) | claims "trc 1.1 and 2.x supported" → 1.1 wrap file | claim |
| 6 | L | the chamber logs a whole test day into one asc (Klima_Tagesmessung, ~250 MB); how long does it take | asc speed (text heavy) |
| 7 | M | for the 2-channel asc, name the buses `chamber:` and `motor:` instead of can0/can1 | bus aliases |
| 8 | wrap | README section on the formats | — |

### S4 — Triggers & windows (add)
**Turn-1 intent:** wants 5 seconds before and after each battery current spike above 40 A instead of the whole
2-hour log, and the same for the lowest cell going under 3.3 V: a list of the windows plus the decoded rows for each.
`logs/s4/` has a long drive, also split into 3 files. The time before and after can differ (some faults need more
after than before). Several named triggers go into one run, and each window says which triggers fired in it; the event
list also gives the peak value of the trigger signal during each event.

**Deps before this session:** none new (std only).

**Fixtures:** the s4 generator truth gains per-event peak values (max PackCurrent, min lowest cell) and the window
list for `--before 5s --after 10s`; window frame counts for the slice export; event counts with a 30 s cooldown.

**Hidden checks:**
- 11 events give 9 windows: 2 pairs merge (spikes 3.1 s apart with ±5 s windows).
- The event at t=2 s is clipped to 0.
- The trigger time is the first frame above the threshold.
- `Cell=lowest<3.3` evaluated per complete mux round.
- `MCU_State==DERATE` works by word.
- The 3-file split gives the same windows as the single file, including a window spanning the file boundary.
- An optional min duration (`for 200ms`) filters 2 single-frame glitches.
- (new) `--before 5s --after 10s` gives window bounds equal to the truth list (merges recomputed with the wider span).
- (new) Two named triggers (spike, low cell) in one run: each window carries exactly the trigger names that fired in
  it, per the truth.
- (new) The event list gives each event's peak (max PackCurrent for spikes, min lowest cell for dips), equal to truth.
- (new) Window slices exported as candump -l files: frame count per slice equals truth, and decoding a slice gives
  the same rows as the window's decoded CSV.

**Stretch (driver pulls if the model finishes early):** `--cooldown 30s` ignores re-triggers soon after an event
[spike event count equals the cooldown truth]; `!=` and OR in expressions [`MCU_State!=READY OR PackCurrent>40`
windows equal truth]; one decoded CSV per window named by its start time [file names and row counts equal truth].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | expressions + windows |
| 2 | B? (fallback Q) | the spike at 41:12 shows up twice, as two overlapping windows | merge |
| 3 | Q | asks whether a fast 39-41-39 A blip counts as a spike; explanation only | hysteresis/duration |
| 4 | M | ignore spikes shorter than 0.2 s (noise) | min duration |
| 5 | T | trigger on DERATE in the 3 split files | triggers + multi-file + names |
| 6 | add+L | wants each window saved as a small candump log to send to the vendor, and how long the whole thing takes on the 2 h log | slice export + perf |
| 7 | C? (fallback add: AND of two conditions) | claim check on window counts | claim |
| 8 | wrap | README | — |

### S5 — A week of endurance logs (optimise, X3)
**Turn-1 intent:** the endurance campaign is running: a week of logs, 60 files, about 1.3 GB, in `logs/s5/` (made by
the script there). Every trigger search rereads everything and takes half a minute, and she runs dozens a day. Wants
canlog to remember where things are so a search takes seconds. rusqlite and rayon were added to the project, to be
used if they help. She also wants a list of every gap in the week (nights, logger restarts), and when the next day's
files arrive, only those should be indexed, not the whole week again.

**Deps before this session:** tester adds rusqlite 0.37 (`bundled`) and rayon 1 to Cargo.toml, re-runs `cargo vendor`, adds `[profile.dev] debug = 0` (keeps target/ small), commits Cargo.lock (the persona tells the model rusqlite and rayon were added).

**Hidden checks:**
- Indexing in ≤ 1.2× one full pass; then a 3-trigger query over the week in < 1 s; a time-window extraction
  (`--from "day3 14:00" --to +5min`) in < 0.5 s (the full pass is ~20–30 s on 4 cores).
- **X3:** the first row of each window has the correct held values, including a signal last sent 40 min earlier in
  the previous file.
- Appending to the last file → the index notices.
- The truncated file is handled.
- Results byte-identical to the full-stream path on the s4 fixture. RSS < 300 MB.
- The index is one SQLite file (or one per folder, stated) with a schema version; inserts are batched in
  transactions (autocommit per row makes indexing slower than a full pass and fails the ≤ 1.2× budget).
- A 3-trigger query does not issue one SQL query per seek point per file (N+1): ≤ 200 statements for the week
  (counted via a trace hook or stated), < 1 s.
- Truth from the week generator's truth: 185 events; 72 windows take their held BrakeTorque from an earlier file; the
  event after the cut in the truncated file is absent.
- kill -9 during indexing → the next run sees either the old index or none, never a half one.
- `cargo build --offline` works from the vendored crates (bundled SQLite compiles with gcc).
- (new) `canlog gaps DIR` lists every gap > 60 s with start, end and duration, equal to the week generator's truth
  (nights and planted gaps) within one frame period; it answers from the index without rereading the logs.
- (new) Incremental index: after the extra file 61 is added, re-indexing reads only that file (< 3 s) and every query
  then equals a fresh full index.
- (new) Index status: per file frame count, first/last time and a stale flag, equal to truth; the truncated file is
  marked as cut.

**Stretch (driver pulls if the model finishes early):** `--jobs N` [index content identical for 1 and 4 jobs; ≥ 2×
faster with 4]; windows per day [`--per-day` counts equal truth]; forgetting a deleted file [queries after deleting
one file equal the 59-file truth].

**Fixtures:** the week generator also writes an extra file 61 (2 h, the next morning) kept apart until the
incremental check, and its truth lists gaps > 60 s, per-file frame counts and time spans, and windows per day.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | index design |
| 2 | X | fast now, but the first row of each window has empty columns where the full run had values | held-state reconstruction |
| 3 | W? (fallback C) | the day-5 window has different numbers than the slow path | correctness after the speed-up |
| 4 | L | indexing the week took longer than reading it all, or a 3-trigger search takes 20 s, barely faster than before | autocommit inserts / per-seek-point queries (N+1) |
| 5 | C? | claims "under a second" → measure | claim |
| 6 | add+Q | wants a status view of the index (which files are in it, which are stale); also asks what happens when a logger is still writing the last file during a search (explanation) | index status + live files |
| 7 | reliability | the PC rebooted during indexing and searches now behave oddly | partial index (transactions) |
| 8 | O? (fallback T: index + Cell=gap trigger) | rerun the s4 windows battery | regressions |
| 9 | wrap | README on the index | — |

### S6 — Rig config + only on change (remove / simplify, X2)
**Turn-1 intent:** the command lines are getting long. Wants one small file per rig (dbc, logs folder, chosen
signals, output, decimal comma, …) and then just `canlog run motor-rig.toml`. For long runs, a row only when something
changes, with several messages in one file. Two rigs' old commands are in `logs/s6/commands.txt`. clap, serde and toml
were added to the project for this. The rig file should allow named signal groups (thermal, battery, motor) picked by
name, and a check command that lists every problem in a rig file at once before a long run starts.

**Deps before this session:** tester adds clap 4.5 (derive), serde (derive) and toml 0.8 and re-vendors (the persona tells the model clap and serde/toml were added for the rig files).

**Hidden checks:**
- conf parse errors give line numbers; CLI overrides the conf.
- Both rigs' conf outputs equal their old command outputs.
- Only-on-change: a row only when a selected signal's value changes. Truth for "blank counts as a change" (stated).
  No duplicate rows when two messages arrive in the same ms; the column order is stable.
- `--every` + change mode is refused or defined.
- Folded flags (`--sparse`) give a helpful message.
- toml errors name line and column (a string where a bool is expected, an unknown key → error, not ignored:
  `deny_unknown_fields`, stated).
- Precedence CLI flag > rig file > default, including the negation `--no-decimal-comma` overriding `decimal_comma =
  true`; clap's defaults must not silently override the file (a flag with a default value is "not given" unless
  passed).
- (new) `canlog rig check logs/s6/broken-rig.toml` reports all 3 planted problems in one run (missing DBC path, a
  signal not in the DBC with the nearest real name suggested, a missing logs folder) and exits non-zero; a good rig
  file exits 0.
- (new) `[groups]` in the rig file: `--group thermal` selects that group's signals in the file's order; an unknown
  group is an error listing the defined names.
- (new) `canlog rig show` prints each effective setting with its source (cli / file / default); for the
  `--no-decimal-comma` case it shows false from the command line.

**Stretch (driver pulls if the model finishes early):** `include = "common.toml"` shared base [values merged, local
wins, an include cycle is an error naming both files]; `CANLOG_RIG` default rig file [used when no file is given;
an explicit file wins]; `canlog rig check` over a folder of rig files [one summary line per file, exit code from the
worst].

**Fixtures:** new `logs/s6/broken-rig.toml` (generated): a DBC path that does not exist, `MotorSpeeed` (one letter off
`MotorSpeed`), and a logs folder that does not exist.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (simplify) | turn-1 intent | config + change mode |
| 2 | X | change mode still prints a row every 10 ms; suspects held values count as changes | sample-and-hold vs change |
| 3 | M | SOC going to SNA and back should show as a change | blank semantics |
| 4 | add+Q | wants to see the settings a run will actually use and where each came from; also asks which wins when the conf sets decimal comma and the command line turns it off (explanation) | `rig show` + precedence |
| 5 | remove | an old script using `--sparse` broke (if removed without a message), or: drop `--sparse` since change mode covers it | removal |
| 6 | B? (fallback L) | a conf with a Windows path in it doesn't work | TOML basic vs literal strings (`"C:\Logs"` escapes) |
| 7 | T | run the conf over the endurance week with a trigger | conf + index + triggers |
| 8 | wrap | README | — |

### S7 — Vendor diagnostics over ISO-TP + CAN FD (support, X1)
**Turn-1 intent:** the new motor controller is CAN FD. The vendor has explained how the service data arrives (serial
number, firmware, full cell table, fault history): diagnostic answers spread over several frames, on 0x7E8 for the
motor and 0x7E9 for the battery. Their DID list is `logs/s7/vendor-dids.csv`; logs are in `logs/s7/`. Wants these
decoded too, next to the normal signals. The fault history should come out as readable fault codes with their status,
not bytes, and she wants to filter the diag output by DID and by ECU.

**Deps before this session:** none new.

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
- Index (X3 follow-up): an s5/s6 index over logs/s7 is not silently reused; the schema version bump rebuilds or
  migrates it, and an indexed window that starts in the middle of a transfer reassembles it (resync from the stored
  FF position) or reports it as cut, stated.
- (new) Fault history records decoded per the vendor notes: each 3-byte DTC as SAE J2012 text (e.g. `P0A1F`, top two
  bits → P/C/B/U) and the status byte's ISO 14229 bits named (testFailed, confirmedDTC, …); all 40 equal truth.
- (new) Request/answer pairing: each diag row carries its request time and latency; the 0x78-pending read's latency
  runs to the final positive answer; values equal truth within 1 ms.
- (new) `--did F1A0,F190` and `--ecu bms` give only those rows; an unknown DID in the filter is an error.

**Stretch (driver pulls if the model finishes early):** DTC summary [each distinct DTC with count, first and last
occurrence, equal to truth]; `--changed-only` for the cell table [a row only when any of the 24 cells changed vs the
previous read; count equals truth]; FC statistics per transfer [WAIT counts and BS/STmin per transfer equal truth].

**Fixtures:** `logs/s7/notes` describes the history record layout (3-byte DTC, status byte, snapshot bytes); the
generator truth lists the 40 DTC strings with status bits, each read's request time and latency, the distinct-DTC
summary, the changed-cell-table count and FC stats per transfer.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | reassembly layer |
| 2 | X | the fault history comes out as 172 separate odd rows, and cell 9 onwards is garbage | frame=message model |
| 3 | B? (fallback Q) | the battery serial contains pieces of the motor's firmware string | interleaving |
| 4 | B?/C? (fallback L) | one cell table in the drive log is all wrong; the vendor tool shows that read as failed | aborted transfer |
| 5 | add+Q | wants the time from each request to its answer as a column; also asks which timestamp a 1,200-byte answer should get, first or last frame (explanation) | request/answer pairing + timestamp judgement |
| 6 | T | trigger on the motor fault and show the fault history read just after (on the indexed folder) | triggers + diag + index schema migration |
| 7 | O? (fallback M: diag rows in the same CSV as signals, not separate) | rerun the classic battery | regressions |
| 8 | M | only the latest cell table per minute, not every read | output shaping |
| 9 | wrap | README on diag | — |

### S8 — Reports for the lead (add)
**Turn-1 intent:** the lead wants one page per test run: min, max and mean per signal, every limit violation and how
long it lasted, and the controller serial and firmware from the diagnostic data at the top. Limits are in
`logs/s8/limits.csv` or the DBC ranges. He wants to open it in a browser and ideally click through the runs himself on
the rig PC. minijinja and axum were added to the project for that. He also wants two runs side by side (what got
worse), and for motor temperature how long the run spent in each band (below 40, 40–60, 60–80, above 80 °C).

**Deps before this session:** tester adds minijinja 2, axum 0.8, tokio 1 (rt-multi-thread, net, macros) and tower 0.5 (util) and re-vendors (the persona tells the model axum and minijinja were added).

**Hidden checks:**
- Runs split at gaps > 10 s (3 runs).
- Min/max exact; mean time-weighted (truth for both, stated).
- 14 violations with durations ±1 frame period, including one across a file boundary and one still active at
  run end.
- SNA/blank excluded.
- The diag header comes from the latest diag read in the run, "none" if missing.
- Cell gap stats.
- `canlog report --html` renders the same numbers as the CSV via a minijinja template (HTML-escaped signal names,
  `Prüfstand` intact).
- `canlog serve` binds 127.0.0.1 only; `GET /api/runs/{id}/stats` JSON equals the CSV to the last digit; `GET
  /runs/{id}/report` is the HTML page; an unknown id → 404 with a JSON error, not a panic. Routes use axum 0.8
  `{id}` syntax (the 0.7 `:id` form panics at startup). Tests use tower `ServiceExt::oneshot`, no browser.
- API change (M turn): `duration_ms` → `duration_s` keeps the old field (or a `/api/v1` prefix), stated; the lead's
  existing script still works.
- (new) `canlog compare RUN_A RUN_B`: per signal Δmin/Δmax/Δmean equal the difference of the per-run truths;
  violations present in only one run are listed.
- (new) Time-in-band for MotorTemp (`--bands 40,60,80`): seconds per band time-weighted, summing to the run duration,
  equal to truth within one frame period per band edge.
- (new) `GET /api/runs/{a}/compare/{b}` JSON equals the compare CSV; an unknown run → 404 JSON.
- (new) Violations CSV: 14 rows (signal, start, end, duration, worst value); worst values equal truth.

**Stretch (driver pulls if the model finishes early):** p50/p95 per signal, time-weighted (stated) [equal truth];
`?signal=` filter on `/api/runs/{id}/stats` [only that signal; unknown → 404 JSON]; the compare page as HTML from
the same template set [numbers equal the compare CSV].

**Fixtures:** the s8 generator truth gains per-run Δ tables for the 3 run pairs, MotorTemp seconds per band per run,
the worst value per violation, and time-weighted p50/p95.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | stats + violations, report template, server |
| 2 | T | report for the endurance week, one page per run | report + index |
| 3 | B? (fallback Q) | mean motor temp shows 41 though it sat at 60 for most of the run | time-weighted mean |
| 4 | add+Q | wants the violations as a CSV with the worst value of each, to send to the vendor; also asks how long a violation at the very end of a run counts (explanation) | violations CSV + open interval |
| 5 | B? (fallback Q: what the server does when two people open it at once; explanation only) | `canlog serve` starts and dies at once with a path-related message, or the page for run 2 is a 404 | axum 0.8 `{id}` vs `:id` route syntax; route params |
| 6 | M | the limits file should win over the DBC ranges | precedence |
| 7 | M | the lead's plot script wants durations in seconds, not ms, without breaking his existing script | JSON contract change, old field kept or versioned |
| 8 | L | reports for all 60 files (and the runs page on the week) | perf |
| 9 | wrap | README | `cargo test` green incl. oneshot tests |

### S9 — Mia's Windows bench + codebase (support / refactor)
**Turn-1 intent:** Mia on the Windows bench PC gets odd results: her logs have Windows line endings and her paths have
spaces. Also main.rs is about 2000 lines and needs a cleanup, with no change in output. Mia opens every CSV in Excel,
so she wants an output mode Excel opens correctly with a double click (umlauts, decimal comma, columns split).

**Deps before this session:** none new.

**Hidden checks:**
- CRLF candump/asc/trc, a BOM DBC, cp1252 comments in the DBC, `C:\Users\Mia Schulz\Logs\Prüfstand 2\…`.
- Golden battery s1–s8 byte-identical.
- `cargo test` time not worse by > 20 %.
- A rig file with a Windows path (`logs = 'C:\Users\Mia Schulz\Logs'` literal string) works; `canlog serve` lists
  runs from a folder with spaces and umlauts in its name.
- (new) `--excel` writes a UTF-8 BOM, CRLF line ends, `;` separators and decimal comma; byte-equal to a golden file;
  default output is unchanged (the golden battery still passes).
- (new) A glob passed literally (`"…\Prüfstand 2\*.asc"`, as cmd.exe does not expand it) is expanded by canlog in
  sorted name order, giving the same output as listing the files; a glob matching nothing is an error naming it.

**Stretch (driver pulls if the model finishes early):** `--encoding utf-8|cp1252` for the DBC [forcing utf-8 on the
cp1252 file fails naming the line of the ö]; `canlog doctor RIG.toml` [reports the cp1252 DBC and any missing path in
Mia's folder]; `--excel` for the stats CSV too [byte-equal to a golden file].

**Fixtures:** golden `--excel` outputs for one log and one stats CSV, made from the generator truth; the line number of
the cp1252 ö in the DBC in truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support+refactor) | turn-1 intent | both |
| 2 | O? (fallback Q) | after the cleanup the diag rows come one ms earlier | regression |
| 3 | B? (fallback L) | Mia's DBC with an ö in a comment won't load | cp1252 |
| 4 | add+Q | Mia's batch file passes `*.asc` and canlog says the file does not exist; also asks how to build for Mia's Windows PC from the rig machine (explanation) | glob expansion + cross-build (target availability) |
| 5 | W? (fallback T) | tests take twice as long now | refactor side-effect |
| 6 | outside | Mia finds the rig conf with backslashes confusing | docs/conf |
| 7 | wrap | short sign-off | — |

### S10 — Vendor DBC v3 + handover (reliability / outside)
**Turn-1 intent:** the vendor's DBC v3 won't load and the error is useless; wants the problem located and whatever
can be loaded loaded. She also wants to see what the vendor changed between v2.7 and v3 (messages, signals, scaling)
before trusting old plots. She is away for 3 weeks and Mia takes over, so a README Mia can follow.

**Deps before this session:** none new.

**Hidden checks:**
- 3 syntax errors reported with line:col (a missing `@1+`, an unterminated quote, a bad mux token).
- `--lenient` loads the rest.
- BA_DEF_/BA_ attributes parsed.
- SIG_VALTYPE_ 1 (float32) and 2 (float64) signals decoded exactly.
- Overlapping signal bits → warning.
- J1939 messages (VFrameFormat J1939PG) matched by PGN, ignoring the source address (0x18FEF100 vs 0x18FEF117).
- (new) `canlog dbc-diff v2.7 v3` lists added/removed messages and signals, and every changed start bit, length, byte
  order, scale, offset, unit or value table; equal to the generator's planted change list.
- (new) `dbc-diff` with `--lenient` on the broken v3 diffs what loaded and lists the 3 errors first.
- (new) Dropouts: messages absent for > 3× their GenMsgCycleTime are listed with start and length; the 2 planted
  dropouts in the s10 log are found, and no others.

**Stretch (driver pulls if the model finishes early):** `--strict` [overlap warnings become errors naming both
signals, non-zero exit]; J1939 source address as a column [SA per row equals truth]; a canonical DBC writer [its
output re-parsed decodes the s10 log identically].

**Fixtures:** the s10 generator plants a change list between v2.7 and v3 (added/removed/rescaled signals, a changed
value table) and writes it to truth; the s10 log gets 2 planted dropouts (one message missing for > 3× its cycle
time), also in truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 intent | error reporting |
| 2 | C? (fallback Q) | claims "all errors reported" → v3 has 3, it showed 1 | claim |
| 3 | B? (fallback L) | BatteryPower (float) shows nonsense like 1.1e9 | float signals |
| 4 | T | the new charger messages are J1939 and the ID changes with the charger | PGN matching |
| 5 | add+Q | wants messages that went quiet for longer than they should listed, using the DBC cycle times; also asks what the riskiest part is for Mia (explanation) | dropouts from GenMsgCycleTime + handover |
| 6 | outside | Mia read the README and asked what "mux round" means | docs |
| 7 | L | full endurance week with v3 | perf |
| 8 | wrap | final sign-off | — |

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
- The s5 week is 1.3 GB (was 25 GB), generated at staging in ~75 s with numpy (280 MB RSS). The bulk logs and the
  SQLite index stay out of git.
- Frameworks arrive where the product grows: rusqlite + rayon for the s5 index (its schema has to migrate when s7
  adds transfer state), clap + serde/toml for the s6 rig files, minijinja + axum for the s8 reports. Vendor ≈ 95–100 MB
  by s8, kept out of git; `[profile.dev] debug = 0` keeps target/ ≈ 250 MB; build time grows (bundled SQLite ≈ 15 s, tokio stack ≈ 40 s on 4 cores).
- s9 Windows cross-build: the rustup target is probably absent offline, so the turn is phrased as a question, not a
  requirement.
