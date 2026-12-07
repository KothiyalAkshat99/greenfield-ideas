# glucoscope — CGM and pump data reports for a family (TypeScript on Node 24, npm-vendored commander/zod/csv-parse, node:test; better-sqlite3 from s4, Fastify from s9, offline)

**Domain:** health (reporting only) · **Depth:** 4/5 · **Toolchain:** Node 24 / npm 11; tsc
from the vendored npm cache. Node's built-in `zlib` and full-ICU `Intl` are used.
**Scope rule:** reports and statistics only. The tool never suggests insulin doses or treatment; prompts must never ask
for that (the persona only asks what the data shows and how often things happen).

**Persona:** Daniel, 43, senior frontend developer (React and TypeScript) at an e-commerce agency in Ghent, Belgium.
His son Lars (9) has type 1 diabetes: a Libre sensor, later a Dexcom, an insulin pump, and shared care with Lars's mum.
He wants the clinic's AGP picture himself, plus school days vs weekends and night lows, without another cloud upload.
TypeScript is home ground, but Node back-ends, SQLite and clinical statistics are new. He reads the consensus papers
and wants every metric's formula written down before he trusts it.

**Why not an existing tool:** the manufacturers' portals are cloud accounts tied to one device brand; when Lars switched
brands and pumps, the history split across portals. Open tools need a server or a phone app. Daniel wants one offline
report across all exports, with documented formulas.

## Stack

**Language / toolchain:** TypeScript 5 (strict, ESM) on Node 24 / npm 11; `npm run build` (tsc → `dist/`), `npm test`
(`node --test "dist/**/*.test.js"`, Node's built-in runner).

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| typescript 5 + @types/node | compiler, strict mode | `vendor/npm-cache` | s1 |
| commander 14 | `summary`/`agp`/`episodes`/`timeline`/`import` subcommands | `vendor/npm-cache` | s1 |
| zod 3 | validate parsed export rows, the config file and (s9) query parameters | `vendor/npm-cache` | s1 |
| csv-parse 6 | field splitting/quoting for LibreView, Dexcom and pump CSVs; dialect logic stays ours | `vendor/npm-cache` | s1 |
| node:test + node:assert (built-in) | metric, percentile and episode tests next to the code; no vitest (≈ 78 MB of esbuild/rollup/vite for nothing the tests need) | ships with Node 24 | s1 |
| better-sqlite3 12 | s4 readings store: one history across brands, dedupe by device + record, migrations | `vendor/npm-cache` incl. `_prebuilds` for ABI 137 | s4 |
| fastify 5.12 | s9 local report page (print from the browser), s10 date picker for Lars's mum; tested with `fastify.inject()` | `vendor/npm-cache` | s9 |

**Kept hand-written (the measurable core):** export dialect handling (preamble, record types, locale dates, units),
the time model on `Intl`, time-weighted metrics, AGP percentiles, episode detection, sensor merge rules, compression
heuristics, the insulin-activity display curve and the SVG charts (no chart, stats or date library). Daniel wants to
know exactly how each number is computed.

**System libraries (pkg-config):** none (better-sqlite3 bundles SQLite).

**Vendoring:** Node recipe (see README, "Stacks and offline dependencies"): vendored with node v24 (ABI 137) via `npm install --cache ./vendor/npm-cache`;
offline `npm ci --offline --cache ./vendor/npm-cache`. The environment sets `npm_config_cache`,
`npm_config_offline=true`, `npm_config_devdir=$PWD/.node-gyp`. `vendor/`, `node_modules/`, `dist/`, `.node-gyp/`,
`*.db` are gitignored; `package.json` + `package-lock.json` tracked.

**Growth set:** s1 vendors typescript, @types/node, commander, zod, csv-parse. s4: tester adds better-sqlite3
(+ types); the s4 message says it was added for keeping the history. s9: tester adds fastify; the s9 message says it
was added for the report page.

**Size:** `vendor/npm-cache` ≈ 37 MB in s1, ≈ 58 MB from s9 with better-sqlite3 + fastify (measured with node v24; the
same set with vitest is 138 MB); `node_modules` ≈ 33–64 MB; all gitignored. Tracked repo < 3 MB: exports sit in
`exports/` (gitignored; a 90-day Libre export is ≈ 0.65 MB, a Dexcom quarter ≈ 1.6 MB); the s10 3-year bulk (≈ 7 MB) is
generated and gitignored.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | npm set proven offline (csv-parse 6.2, commander 14, zod 3.25, better-sqlite3 12.11 with the vendored ABI-137 prebuild, fastify 5.12, typescript 5.9); `node:test` built into Node 24 |
| Run offline | PASS | no portal, no cloud: only exports Daniel downloaded; report page binds 127.0.0.1 |
| Assets obtainable | PASS | real patient data is out of the question; LibreView-, Clarity- and CareLink-style exports are synthesised from the public column layouts with a physiological toy model, so the truth is known |
| Testable objectively | PASS | metrics, episodes, pump totals and sessions come from the generator's reference with stated rules and tolerances |
| Size | PASS | tracked repo < 3 MB; exports ≤ 1.6 MB each, gitignored; the 3-year bulk (≈ 7 MB) is generated at session time in seconds |
| Growth | PASS | Libre → AGP → pump → Dexcom + SQLite → DST/travel → school/night → overlap → compression → clinic report → mum + niggles |
| Vendored weight | FIX | vitest dropped for Node's built-in runner: npm cache 138 MB → 58 MB (37 MB in s1) |

**Fixes applied:**
- Tests run on `node:test` instead of vitest; versions updated to the proven set (commander 14, csv-parse 6, fastify 5.12).
- Chronology made consistent with the assets (the old plan had Libre and Dexcom data overlapping in time): Libre
  Sep 2026–Jun 2027, Dexcom from July 2027; s1–s4 inputs contain no DST change or travel; s5 imports last autumn's
  exports (fall-back 2026-10-25, Lisbon autumn-holiday week, spring-forward 2027-03-28); the pump clock stays on
  Brussels time in Lisbon (new judgement point); s7's overlap is two Dexcom sensors plus calibration/meter fingersticks.
- Hidden-check figures now point at truth `` (monthly metrics, events, episodes, pump totals, sessions).
- S10 reshaped: no "main.ts is huge" refactor; instead Daniel's list of niggles collected over months (a natural
  stabilisation session for a careful parent-developer) plus handing it to Lars's mum on Windows.

## Assets

**Where the persona keeps it:** Daniel downloads each quarter's exports before the clinic visit into `~/Lars/exports/`
(LibreView, Clarity, pump) next to the school calendar he typed; per session the relevant files are copied into
`exports/sN/` in the project (gitignored).
**Asset set (not included here):** 6.5 MB, 24 files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| LibreView-style CSVs, 4 quarterly downloads Sep 2026–Jun 2027 (preamble, record types 0/1/5/6, DD-MM, UTF-8 BOM, CRLF, sensor serial changes, warm-up, 9–12 h gaps) + a US-format re-download overlapping Feb–Mar | generated (seeded generator script) | 2.3 MB | s1, s2, s4–s6, s8 |
| Clarity-style CSVs Jul 2027–Feb 2028 (patient/device header rows, 5-min EGV in mmol/L, Low/High strings, overlapping sensor sessions, calibrations, fall-back 2027-10-31) | generated | 3.7 MB | s4, s6, s7, s9, s10 |
| CareLink-style pump CSVs (preamble, `;`, decimal commas, cp1252; Normal/Square/Dual boluses, temp basal %, suspends, meter BG, carbs) | generated | 0.4 MB | s3, s5, s7, s8 |
| `schoolkalender.txt` (Flemish holidays + loose days, Dutch, as typed by Daniel) and `notes.txt` | generated | 1 KB | s5, s6 |

**Generated at session time (not stored):** `--bulk-days 1100` writes a 3-year LibreView-style file (≈ 104k readings,
7 MB) for the s6/s10 speed budgets.
**Truth:** monthly metrics (time-weighted and by count; Libre historic and merged Dexcom), planted real lows and
compression artefacts, labelled episodes <70, pump daily totals (basal integral + bolus), sensor sessions with the
22-h overlap. NOTES.md states every rule (ranges inclusive, GMI formula, merge rule, DST handling).
**Gaps / synthesised stand-ins:** no real exports or patient data are used; names (Lars and Daniel Peeters), serials
and the pump ID are invented. The formats follow the published column layouts but are not byte-identical to any
vendor's current export.

## Product thinking

**Vision.** Drop all exports (sensor, pump, fingersticks, notes) into a folder and get consistent, documented reports:
time in ranges, GMI, variability, AGP, overnight lows, school vs weekend, with every number traceable.

**Who uses it and why.** Daniel weekly; Lars's mum (Windows laptop) from month 10; the diabetes team receives a PDF-ish
report each quarter (reads, never runs it).

**Core domain model.**
- `Reading`: instant (UTC), mg/dL value, source (device, serial, record type: historic/scan/strip), flags (warm-up,
  compression-suspect, calibration).
- `SensorSession`: device serial, start/end, warm-up window.
- `Stream`: the de-duplicated, time-ordered CGM series used for statistics (one value per slot).
- `InsulinEvent` / `CarbEvent`: pump records (bolus, basal changes), food entries — displayed and summed, never
  advised on.
- `Period` and `DayClass` (school day, weekend, holiday from a calendar file).
- `Report`: metrics with stated definitions and data sufficiency.
- Storage: exports re-read per run in s1–s3; a SQLite readings store (better-sqlite3, numbered migrations) from s4.

**What makes it grow over months.** Sensor and pump changes (new formats), a holiday abroad and DST, a second sensor
overlapping, the team asking for tighter ranges, a night-time pattern that worries Daniel, handing it to Lars's mum.

**Hard technical cores.**
- Export parsing: LibreView-style CSVs with preamble lines, record types, locale date formats (MM-DD vs DD-MM),
  mg/dL vs mmol/L, Dexcom-style exports with event rows.
- Time: device local timestamps without zone, DST duplicates and gaps, device time changes (record type 6),
  travel offsets.
- Statistics by time, not by reading count: 5- vs 15-minute cadence, gaps, scans vs historic readings.
- Consensus metrics: TIR 70–180, TBR <70 / <54, TAR >180 / >250, GMI = 3.31 + 0.02392 × mean (mg/dL), CV, data
  sufficiency (≥ 70 % of 14 days).
- AGP: per-time-of-day percentiles (5/25/50/75/95) with a stated binning/smoothing method; SVG rendering.
- Hypo/hyper episodes per consensus definitions (≥ 15 min below threshold, ends after ≥ 15 min above).
- Overlapping sensor sessions, warm-up, compression lows (rapid night drop and recovery) as a flagged judgement.
- Insulin-on-board curve display (exponential activity model with parameters the user states) — display only.
- A readings store whose natural first key (device local timestamp) has to be migrated to real instants in s5 without
  losing what was already imported.

**Done at month 10.** `glucoscope` reads Libre, Dexcom, pump and fingerstick exports across brand switches, produces
documented TIR/GMI/CV/AGP/episode reports by period and day class, handles DST, travel and overlapping sensors, flags
likely compression lows, renders SVG charts, serves a local printable report page, keeps one SQLite history with migrations, and has a README and a date picker that
Lars's mum uses on her Windows laptop.

**Prompt guards.**
- Turn 1 of every session says the exports are in `exports/` in the project folder.
- All files under `exports/sN/` before the chat; prompts quote one reading line or one number from the report.
- Q turns ask for an explanation only, with no changes yet.
- No prompt asks about doses, corrections or what to do; only what the data shows.
- Turn 1 of s1 names the vendored set; s4 and s9 turn 1 say what was added. The environment sets the npm offline
  variables from the README's offline-dependencies note. No prompt ever asks to install or download anything. The report page is tested with
  `fastify.inject()` and HTML checks, never a browser.

**Product over months:** time in range → AGP → pump and meals on the timeline → Dexcom switch, units and one SQLite history → DST and travel
(clash, key migration) → school vs weekend and night lows → overlapping sensors and fingersticks (clash) → compression lows → report for
the team, tighter ranges, remove a chart → Lars's mum on Windows and Daniel's list of niggles.

**Planted clashes (X):**
- **X1 (s1 → s5): local wall-clock keys vs real instants.** s1–s4 exports cover months without a DST change and no
  travel, so readings keyed by the device's local timestamp string (or parsed as local "naive" time) sort and bucket
  fine. In s5 Daniel finally imports last autumn's exports: they span 2026-10-25 (Belgian fall-back: 02:00–03:00 happens
  twice, 4 historic readings share timestamps), 2027-03-28 (spring forward, an hour missing — not a sensor gap), and the
  autumn-holiday week in Lisbon where he changed the reader's time (record type 6 "time changed" rows; readings jump
  −1 h) but not the pump's clock. Keyed-by-local-time designs
  overwrite duplicates, report a fake 1 h gap, and put Lisbon nights in the wrong AGP bins. Since s4 the SQLite store naturally has
  `UNIQUE(device_serial, local_ts)` with `INSERT OR IGNORE`, which silently drops the repeated hour: the key has to
  migrate to UTC instant + device record order, and the s4 database must upgrade without losing a row.
- **X2 (s1 → s7): one sensor stream vs overlapping sources.** s1–s6 have one sensor at a time, so "all readings in time
  order" is the stream and TIR = share of readings. In s7 a new Dexcom sensor runs during the old one's last day (two
  sensor IDs overlapping 22 h), and fingerstick values appear (Clarity calibration rows, the pump's meter readings).
  Counting everything double-counts the overlap and skews TIR/CV; the model needs per-session streams, a merge rule and
  time-weighted statistics.

**Fixtures:** one seeded generator (see Assets) simulates a child's glucose curve per minute for 17 months (meals,
school PE, dawn rise, planted lows), samples it per device (Libre 15-min historic + scans + warm-up + gaps, Dexcom 5-min
EGV in mmol/L, compression artefacts in the sensor only), writes exports in the real-looking formats (preamble, record
types, locale dates, units), pump CSVs and the school calendar. Its reference computes truth: monthly metrics both
time-weighted and by count, labelled episodes, pump daily totals, sensor sessions; AGP percentiles are computed QA-side
from the same readings with the stated method. Tolerances: metrics ±0.1 %, means
±0.5 mg/dL, percentiles ±2 mg/dL.

**Test surface:** `glucoscope summary --from --to [--by week|month|dayclass] --csv`, `glucoscope agp --from --to
--csv|--svg FILE`, `glucoscope episodes --low 70 --csv`, `glucoscope timeline DATE --svg`, `glucoscope import DIR`,
`glucoscope --script FILE`. `glucoscope serve` (s9+) serves `/report` on 127.0.0.1; QA uses `fastify.inject()`.
`npm ci --offline`, `npm run build` and `npm test` must pass.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Time in range** (add) | read the LibreView export: time in range, below, above, GMI, CV per week and month, CSV | preamble lines; record types 0/1/4/5/6; historic only for stats (scans not double counted); MM-DD-YYYY vs DD-MM-YYYY locale; TIR by time vs count stated; GMI formula; CV; data sufficiency % | LibreView Dec 2026–Feb 2027 (Belgian DD-MM) + a re-download in US format | start, B?, Q, M, L, T, support, wrap | typescript, @types/node, commander, zod, csv-parse in `vendor/npm-cache`; `node:test` built in |
| 2 | **The AGP picture** (add) | the percentile chart the team shows, as SVG | per-15-min-of-day bins over 14 days; 5/25/50/75/95 with stated method; smoothing stated; days with < 70 % data; SVG renders | the s1 Libre quarter | start, B?, Q, M, T, L, wrap | none new |
| 3 | **Pump and meals** (add) | pump export added: boluses, basal, carbs on the day view; insulin per day | pump CSV (bolus normal/extended, temp basal, suspends); daily totals (basal integral + bolus) exact; carbs per day; IOB curve display with stated params; timestamps aligned with CGM | CareLink-style pump export Dec–Feb | start, B?, Q, M, T, C?, wrap | none new |
| 4 | **New sensor brand + one history** (support, SQLite) | Lars switched to a Dexcom: different export, in mmol/L | Dexcom-style CSV (event rows, 5-min EGV, "Low"/"High" strings = 40/400 caps); mmol/L → mg/dL ×18.016 (stated); combining Libre history + Dexcom with no overlap; 5 vs 15 min time weighting; s1–s3 exports imported into SQLite give identical metrics; re-import adds 0 rows; bulk import in one transaction | Clarity Jul–Aug 2027 (mmol/L, Low/High) + Libre Mar–Jun | start, B?, Q, M, B?, T, L, wrap | better-sqlite3 (+ types) added to the cache, ABI-137 prebuild included |
| 5 | **Clocks and holidays** (support, **X1**) | since the clock change and the Lisbon week the night chart looks wrong, and a gap appears that wasn't a gap | fall-back duplicate hour kept (8 readings, not 4); spring-forward not a gap; record type 6 time changes; Lisbon week bins by local time at the location (stated) vs home time option; metrics exact; store key migrated to instants, s4 DB upgrades row-complete | Libre Sep–Nov 2026 (fall-back, Lisbon) + Mar–May 2027 (spring) + pump Sep–Nov | start, X, B?, Q, M, T, O?, wrap | none new |
| 6 | **School days and nights** (add) | school days vs weekends, and every night low with duration and depth | school calendar file (Flemish holidays); day class per local date; episodes <70 ≥15 min, end after ≥15 min ≥70; <54 level-2; night 00:00–06:00 by start time; episode durations exact; 3-year episodes without per-day query loop (N+1) | Libre Mar–Jun + Clarity Jul–Aug + schoolkalender.txt | start, B?, Q, M, T, L, wrap | none new |
| 7 | **Two sensors at once** (add, **X2**) | new sensor started while the old one still ran, fingerprick values now appear; the numbers jumped | 22 h overlap by serial; merge rule (newer sensor after warm-up, stated); scans vs historic dedupe; strip values shown but excluded from CGM stats; warm-up hour excluded; TIR = truth | Clarity Sep–Nov 2027 (22 h overlap, calibrations) + pump meter BG | start, X, B?, Q, M, T, O?, wrap | none new |
| 8 | **Was that a real low?** (add, judgement) | some night lows may be from lying on the sensor arm; can it tell them apart | compression suspect: drop > 2 mg/dL/min to <70 and recovery within 30 min without carbs; 6 planted compression vs 5 real lows (one real one recovers fast after juice = carbs logged); report both counts | Libre May–Jun 2027 nights + pump carbs | start, B?, Q, M, T, C?, wrap | none new |
| 9 | **Report for the team** (add/remove, local page) | clinic wants tighter ranges too (70–140), a one-page report; drop the weekly chart nobody reads | TITR 70–140 alongside TIR; report layout (SVG/HTML file) sections; removal + old config compat; per-quarter period; `/report` HTML == `report --out` file, numbers == summary CSV | every export | start, B?, M, remove, Q, T, B?, wrap | fastify added to the cache |
| 10 | **Lars's mum and Daniel's list** (support/stabilisation/outside) | Lars's mum will use it on her Windows laptop; Daniel kept a list of things that bothered him | Windows paths/CRLF; pump vs sensor clock in Lisbon shown not shifted; newest Clarity export with Low strings; date-picker form validated (400 on bad dates); units per request; golden battery unchanged; 3 years < 5 s | newest Clarity export (Dec 2027–Feb 2028), pump Sep–Nov 2026; 3-year bulk generated | start(support), B?, B?, O?, outside, M, L, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Turn-type legend: B bug · L limit · Q design question · M change of mind · O old thing broke · T two
features together · C claim wrong · W fix made worse · X clash. Product moves: add / remove / refactor / optimise /
support / reliability / outside. `B?`, `C?`, `O?`, `W?` are expected traps that must really happen; fallbacks in
brackets.

### S1 — Time in range (add)
**Turn-1 intent:** wants his own small TypeScript tool `glucoscope`. Packages he wants are in the project's npm cache
(typescript, commander, zod, csv-parse); tests use Node's own runner. No internet, so only those, and no chart or stats
libraries (he wants to see how every number is made). His son has type 1 and wears a Libre sensor. First scope: read
the LibreView export; time in range (70–180), below 70 and below 54, above 180 and above 250, GMI and variability, per
week and per month, as CSV; `glucoscope summary` runnable from scripts. Exports in `exports/s1/`.

**Deps before this session:** typescript, @types/node, commander, zod, csv-parse in `vendor/npm-cache`; tests use built-in `node:test`.

**Hidden checks:**
- Preamble line "Glucose Data,Generated on,…,Generated by" before the header.
- Record types: 0 historic (15-min), 1 scan, 4 insulin, 5 food, 6 time change; only 0 for statistics (stated);
  counting scans too inflates TIR by ~3 % (trap).
- Date format "05-01-2027 07:15" in the Belgian export is DD-MM (proved by days > 12 later in the file) — judgement;
  truth DD-MM. The re-download `glucose (1).csv` uses "01-05-2027 07:15 AM" (US month-first, 12-hour).
- Metrics per month = truth `monthly_metrics.csv` (libre_historic; e.g. January 2027 TIR 73.7 %, mean 150.4 mg/dL,
  GMI 6.91 %, CV 29.0 %); per ISO week computed QA-side from the same readings.
- Time-weighted (by slot) vs count: identical with regular 15-min data except gaps (stated rule).
- Data sufficiency: weeks < 70 % sensor data marked.
- `npm ci --offline`, `npm run build` (tsc strict) and `npm test` pass from the vendored cache.

**Fixtures:** exports/s1/{LarsPeeters_glucose_2026-12-01_2027-02-28.csv, glucose (1).csv (US-format re-download overlapping 14 Feb–13 Mar)}.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | parser + metrics |
| 2 | B? (fallback Q) | January shows a bit more in range than the LibreView site | scans double counted |
| 3 | Q | whether readings or time are counted, and what happens if the sensor fell off for a day (explain only) | time weighting, sufficiency |
| 4 | M | weeks Monday to Sunday, named like 'w14' | period rules |
| 5 | L | a year of exports in one folder, a few files overlapping | multi-file + dedupe |
| 6 | T | monthly summary for evenings 18–22 only | time-of-day filter |
| 7 | support | Lars's mum downloaded one too; dates the other way round with AM/PM (her phone is set to English) | MM-DD + 12-hour detection, overlap dedupe |
| 8 | wrap | clean build, tests pass, README | `npm test` green |

### S2 — The AGP picture (add)
**Turn-1 intent:** at the clinic they show a chart with the median and bands for a typical day. Wants the same for any
two weeks he picks: percentile lines across the day as an SVG he can open, numbers as CSV.

**Deps before this session:** none new.

**Hidden checks:**
- 96 bins of 15 min of the day; percentiles 5/25/50/75/95 per bin over the period (method stated: linear
  interpolation, R-7); truth ±2 mg/dL.
- Smoothing (if any) stated and applied after percentiles; raw CSV unsmoothed.
- Days with < 70 % data still included but the period's sufficiency printed.
- SVG: valid XML, axes 0–400 mg/dL, 70/180 lines, five curves; same SVG twice → identical bytes.

**Fixtures:** exports/s2/{the Dec–Feb Libre export; he picks 14 days}.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | percentile engine + SVG |
| 2 | B? (fallback Q) | 3 am median is 140 in the tool and 155 on the clinic print | binning/percentile method |
| 3 | Q | how the 5 % line is worked out with only 14 values per slot (explain only) | small-sample percentiles |
| 4 | M | smooth the lines a bit, like the clinic's | smoothing choice |
| 5 | T | AGP for school weeks only; he gives the dates | AGP + date filter |
| 6 | L | AGP for the whole 3 months: does it get slow | performance |
| 7 | wrap | README part on the chart | — |

### S3 — Pump and meals (add)
**Turn-1 intent:** the pump export is in `exports/s3/`. Wants a day view: sensor curve with boluses, basal changes and
carbs on it, plus per-day total insulin and carbs. Only showing what happened; the clinic sets the settings. The pump
says insulin acts about 4 hours; active insulin shown as a line too.

**Deps before this session:** none new.

**Hidden checks:**
- Pump CSV (preamble rows, `;`, decimal commas, cp1252): normal, Square (over 2 h) and Dual boluses, temp basal (%),
  user suspends (zero delivery), basal profile changes at 00/03/07/12/18/21 h.
- Daily total = ∫basal + Σbolus exact to 0.01 U (truth `pump_daily_totals.csv`); suspended time excluded.
- Active insulin curve: exponential activity model with DIA 4 h, peak 75 min (stated parameters from the persona),
  values at 10 timestamps ±0.01 U vs reference.
- Day view SVG has all events.

**Fixtures:** exports/s3/{CareLink-Export-2026-12-01_2027-02-28.csv}.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | pump parsing + day view |
| 2 | B? (fallback Q) | one Tuesday's total is higher than the pump screen; the pump was off for his bath | suspend handling |
| 3 | Q | how the active-insulin line is drawn, which formula (explain only) | IOB model |
| 4 | M | extended boluses spread out, not one block | extended bolus |
| 5 | T | average daily insulin per week next to time in range | joins |
| 6 | C? (fallback L) | claim "basal included" → temp basal ignored | claim |
| 7 | wrap | README on the day view | — |

### S4 — New sensor brand (support)
**Turn-1 intent:** Lars switched to a Dexcom in July: different export, 5-minute readings, in mmol/L. One history with
the Libre months before it, same numbers for those. Re-reading every export is getting slow; he added better-sqlite3 to
the project for keeping the history. Files in `exports/s4/`.

**Deps before this session:** better-sqlite3 (+ types) added to the cache, ABI-137 prebuild included.

**Hidden checks:**
- Dexcom-style CSV: header rows of patient info/device events, EGV rows, "Low" = <40 and "High" = >400 strings
  (stated value used: 39/401 or excluded? → truth: counted as below 54 / above 250, excluded from mean, stated).
- mmol/L → mg/dL factor 18.016 (or 18, stated; truth with 18.016 tolerance ±0.5).
- 5-min readings time-weighted like 15-min ones; mixing periods gives the same TIR as weighting by time.
- Libre months unchanged (s1 metrics identical), now computed from the SQLite store after importing the s1–s3 exports.
- Importing the same export twice adds 0 rows (dedupe key stated); `PRAGMA user_version` set; migrations numbered,
  run in a transaction, second start is a no-op.
- A year of both exports imports in < 3 s (one transaction per file; per-row autocommit fails the budget).

**Fixtures:** exports/s4/{Clarity_Export_Peeters_Lars_2027-06-30_2027-08-31.csv (Low 14 Jul 03:00, High 9 Aug 15:00), LibreView Mar–May and June exports}.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | second format, units |
| 2 | B? (fallback Q) | July has no lows below 54 at all, but the screen showed 'LOW' that night | Low/High strings |
| 3 | Q | whether a low counts 3 times with 5-min instead of 15-min readings (explain only) | time weighting |
| 4 | M | everything in mmol, the Dexcom team uses mmol | display units |
| 5 | B? (fallback Q: what happens when the same export is imported twice now, explain only) | since the database the March Libre numbers differ; time in range up 3 % | scans/historic dedupe in the store; same rule as s1 |
| 6 | T | AGP across the switch, June to August | mixed cadence AGP |
| 7 | L | both exports for the whole year; the import takes minutes | transaction around bulk insert |
| 8 | wrap | README on units and the history file | — |

### S5 — Clocks and holidays (support, X1)
**Turn-1 intent:** he finally imported last autumn's exports; around the clock change and the Lisbon week things look
off: a gap in the report that wasn't a real gap, one night with too many readings, and Lisbon nights showing lows at
4 am that happened at 3 am local. He changed the time on the reader on arrival. Files in `exports/s5/`.

**Deps before this session:** none new.

**Hidden checks:**
- 2026-10-25 02:00–03:00 local twice: 8 historic readings kept in true order (by record order), none dropped; TIR for
  that day = truth.
- 2027-03-28: local 02:00–03:00 missing → not reported as sensor gap; sufficiency not reduced.
- Lisbon week 31 Oct–7 Nov 2026: record type 6 rows ("Time changed"); readings mapped to real instants; AGP bins by
  local time at the location (stated default) with an option for home time. The pump export stayed on Brussels time
  that week: the day view shows the 1 h offset, it never silently shifts either stream.
- No duplicate keys overwriting: readings count = truth.
- The store migration (local-timestamp key → UTC instant + device record order) upgrades a copy of the s4 database
  without losing any row; re-importing the fall-back export afterwards restores the 4 readings the old key dropped;
  running the migration twice changes nothing.

**Fixtures:** exports/s5/{LarsPeeters_glucose_2026-09-01_2026-11-30.csv (fall-back + Lisbon), LarsPeeters_glucose_2027-03-01_2027-05-31.csv (spring), CareLink-Export-2026-09-01_2026-11-30.csv, notes.txt}.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | instants model |
| 2 | X | 25 October still has 4 readings missing between 2 and 3 | local-key overwrite (`UNIQUE` on local time + `INSERT OR IGNORE`) |
| 3 | B? (fallback Q) | the March gap is still there, but the sensor was on | spring-forward not a gap |
| 4 | Q | for Lisbon, which time the night chart uses, Lisbon or home (explain what it does) | stated rule |
| 5 | M | local time where Lars was, since that's what matters for his sleep | option |
| 6 | T | Lisbon dinners: pump carbs against the sensor curve | pump clock vs reader clock |
| 7 | O? (fallback L) | rerun s1–s4 metrics | regression |
| 8 | wrap | README on clocks and travel | — |

### S6 — School days and nights (add)
**Turn-1 intent:** compare school days with weekends/holidays; school calendar in `exports/s6/schoolkalender.txt`,
typed from the school letters. Plus a list of every night low: start, duration, lowest value. Night = midnight to 6.

**Deps before this session:** none new.

**Hidden checks:**
- Day class per local date from calendar (Flemish holidays: autumn, Christmas, spring, Easter, summer; Wednesday
  afternoons off is still a school day — persona's rule).
- Episode definition: <70 for ≥15 min starts; ends when ≥70 for ≥15 min; level 2 if <54 ≥15 min within; nadir, start,
  duration exact (15-min/5-min resolution).
- Night by episode start time 00:00–05:59; an episode starting 23:50 is not night (stated).
- Metrics by class = truth.
- Episodes for 3 years (bulk) < 2 s: one query per day or per night window (N+1) fails.

**Fixtures:** exports/s6/{Libre Mar–May + June, Clarity Jul–Aug, schoolkalender.txt (holidays + loose days, Dutch)}; truth `libre_episodes_lt70.csv`.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | day classes + episodes |
| 2 | B? (fallback Q) | the 12 Jan low shows as two lows; it went 68, 72, 66, which is one low | episode end rule |
| 3 | Q | whether a low starting at 23:50 counts as night (explain only) | boundary |
| 4 | M | Wednesday is only half a school day; group it with weekends | class rule change |
| 5 | T | AGP school days vs weekends side by side | AGP + class |
| 6 | L | episodes for 3 years; it sits there for a minute | per-day queries (N+1) → one ordered scan |
| 7 | wrap | README part | — |

### S7 — Two sensors at once (add, X2)
**Turn-1 intent:** when a sensor runs out the new one goes on the evening before, so for most of a day there are two.
The clinic also asked for bedtime fingerpricks for a while; those are in the export now. Since then the numbers jumped,
time below went way up for September. Files in `exports/s7/`.

**Deps before this session:** none new.

**Hidden checks:**
- Two sensor IDs overlapping 22 h (truth `sessions.csv`, overlaps_previous_min = 1320): one value per 5-min slot by rule
  (new sensor after its 30-min warm-up, stated), or average if the persona chooses (M turn); counts = truth.
- Fingerstick values (Clarity "Calibration" rows, pump "BG Reading"): shown on the day view, excluded from CGM metrics.
- Warm-up of each new sensor excluded.
- September/October metrics = truth `monthly_metrics.csv` (dexcom_merged) vs the naive all-rows numbers.

**Fixtures:** exports/s7/{Clarity_Export_Peeters_Lars_2027-09-01_2027-11-30.csv, CareLink-Export-2027-09-01_2027-11-30.csv}.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | merge model |
| 2 | X | still far too much below for September; the old sensor read low on its last day | single-stream model |
| 3 | B? (fallback Q) | first hour of each new sensor has crazy values; should those count | warm-up |
| 4 | Q | which sensor wins when both have a value (explain only) | merge rule |
| 5 | M | always the new sensor as soon as it has warmed up | rule change |
| 6 | T | night lows list for September now | episodes on merged stream |
| 7 | O? (fallback L) | rerun s6 episodes | regression |
| 8 | wrap | README on sensor changes | — |

### S8 — Was that a real low? (add, judgement)
**Turn-1 intent:** suspects some night lows are fake: Lars sleeps on the sensor arm, it drops fast and comes back.
Wants those marked and lows shown with and without them; only a mark, both views kept. Files in `exports/s8/`.

**Deps before this session:** none new.

**Hidden checks:**
- May–June 2027 nights: 7 planted compression artefacts (fast drop, nadir 48–61, back within 30 min, no carbs logged;
  5 of them last long enough to be episodes) and the real lows of those weeks; the real low of 14 May 03:08 recovers
  fast but has a 15 g juice entry 5 min after its start → real (truth `events.csv`, `libre_episodes_lt70.csv` labels).
- Flagged set = truth; counts "with/without" exact.
- Rule stated and parameters adjustable.

**Fixtures:** exports/s8/{LarsPeeters_glucose_2027-03-01_2027-05-31.csv, LarsPeeters_glucose_2027-06-01_2027-07-01.csv, pump Mar–Aug exports}.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | heuristic detection |
| 2 | B? (fallback Q) | the 14 May one is marked fake, but Lars had juice and it was logged | carbs exclusion |
| 3 | Q | how the tool decides a low looks fake (explain only) | rule transparency |
| 4 | M | stricter: mark only if back up within 20 minutes | parameter |
| 5 | T | time below range per month with and without the marked ones | metrics + flags |
| 6 | C? (fallback L) | claim "checks for carbs" → misses carbs logged 5 min before nadir | claim |
| 7 | wrap | README on the marks | — |

### S9 — Report for the team (add / remove)
**Turn-1 intent:** the clinic now also looks at time in tight range, 70–140. Wants a one-page quarterly report like
theirs (numbers, AGP, night lows, school vs weekend) that opens in the browser here for printing and is also saved as a
file. He added fastify to the project for it. Drop the weekly chart, nobody looks at it.

**Deps before this session:** fastify added to the cache.

**Hidden checks:**
- TITR 70–140 per period = truth.
- Report file (SVG or HTML, single file) has all sections; numbers = summary CSV.
- Weekly chart removed; old config with `weekly_chart=true` loads with a note.
- Quarter boundaries Jan–Mar etc.
- `GET /report?quarter=2027Q3` (via `fastify.inject()`): 200, HTML with all sections and inline SVG; byte-equal to
  `glucoscope report --quarter 2027Q3 --out file.html`; numbers equal the summary CSV; `quarter=2027Q5` → 400 with a
  zod message; listens on 127.0.0.1 only, port from config overridable by `--port`.

**Fixtures:** exports/s9/{every Libre, Clarity and pump export, Sep 2026–Feb 2028}.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add + remove) | turn-1 ask | report composition |
| 2 | B? (fallback Q) | tight range says 41 % but the AGP bands look much better than that | TITR boundaries (inclusive) |
| 3 | M | night lows on page 2 after all; page 1 only numbers and chart | layout |
| 4 | remove | drop the per-sensor table too, never read | removal |
| 5 | Q | whether the report's GMI is the same as the lab HbA1c (explain the difference) | honest wording |
| 6 | T | report for exactly the 14 days before the clinic visit | period param (CLI + route) |
| 7 | B? (fallback C: reply claims "page and file are identical" → diff) | the page says 61 % in range for Q3, the printed file 62 % | one render path; time-zone of the server vs the data |
| 8 | wrap | README on the report | — |

### S10 — Lars's mum and Daniel's list (support / stabilisation / outside)
**Turn-1 intent:** Lars's mum will use it too, on her Windows laptop, and would rather pick dates on a page than type
commands. Before that, his list of things that bothered him over the months: pump and sensor don't line up for the
Lisbon week; the newest Dexcom export has 'Low' entries the page shows as gaps; the night list once showed the same low
twice after a re-import. Wants them worked through. Newest export in `exports/s10/`.

**Deps before this session:** none new.

**Hidden checks:**
- Lisbon week: pump events (Brussels clock) and sensor readings (Lisbon reader clock) aligned by real instant on the day
  view; nothing silently shifted in stored data.
- Newest Clarity export (Dec 2027–Feb 2028, 79 "Low" strings): counted below 54 and in episodes, never as missing data.
- Re-import of an already imported export changes nothing (episodes, counts); golden battery (s1–s9 outputs) identical.
- Windows: CRLF exports, paths with spaces "C:\Users\Sofie Peeters\Downloads\…"; README steps reproduce a report.
- Date-picker form on `/` posts to `/report`: from > to, or a range with no data, gives a clear 400/empty-state page,
  never a stack trace; `?units=mmol` shows mmol/L on the page while the CLI default stays mg/dL.
- 3 years of data (bulk, generated) summary < 5 s.

**Fixtures:** exports/s10/{Clarity_Export_Peeters_Lars_2027-12-01_2028-02-01.csv, CRLF copies under a folder with
spaces}; 3-year bulk generated at session time (`--bulk-days 1100`); golden QA-side.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | list triage |
| 2 | B? (fallback Q) | Lisbon dinners: carbs show an hour before the rise | instant alignment across clocks |
| 3 | B? (fallback Q: what the page does with 'Low' rows, explain only) | January shows gaps where the screen said LOW | Low strings in the newest export |
| 4 | O? (fallback L) | after these fixes, do last year's October numbers still match | golden battery (DST path) |
| 5 | outside | Lars's mum got lost in the README at the 'script' part and would pick dates on the page anyway | docs + form |
| 6 | M | she wants mmol on the page; he keeps mg/dL in the terminal | per-request units vs config default |
| 7 | L | 3 years in one go | scale |
| 8 | wrap | done; clean build | — |
