# vinemet — vineyard weather station analysis: QC, ET0, degree days, disease risk (Python 3.12, numpy + pydantic + click, SQLAlchemy/Alembic store from s6, FastAPI page from s9, offline)

**Domain:** agriculture / environmental science · **Depth:** 4/5

**Persona:** Marco, 36, embedded and IoT developer at a Trento company, C on ESP32 and Python for tooling. He built the
SD-card weather logger for his sister Giulia's 12-hectare vineyard in the Rotaliana plain, Italy, and now builds the
analysis for her. Giulia and her agronomist Dr. Pedrotti stay the users: they want downy-mildew risk, irrigation needs
and degree days from the Davis station and his logger. Strong in sensors and clocks, new to agronomic models. A
spider in the rain gauge cost a wrong spray decision, so he cares most about data QC.

**The vineyard (Giulia's):** Teroldego, Chardonnay, some Müller-Thurgau on the slopes. A Davis Vantage Pro2 station
by the cellar (WeatherLink exports) and, since this spring, Marco's logger (ESP32, writes CSV to an SD card, UTC
timestamps). The regional advisory service publishes bulletins for the valley, not for her slope.

**Why not an existing tool:**
- The Davis cloud service needs an account and only shows Davis's own indices.
- Commercial DSS tools are subscription and cloud-based.
- Spreadsheets break on DST and on the two stations' different clocks.
Marco wants offline, scriptable numbers Giulia and the agronomist can reproduce, with clear QC of bad sensor data,
since a spider in the rain gauge cost her a wrong spray decision last year.

## Stack

**Language / toolchain:** Python 3.12, a `.venv` built offline from vendored wheels, pytest as the test runner.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| numpy 2.2 | 30-min and later 1-min series as arrays; fast QC windows and aggregation over 10 seasons | wheel in `vendor/wheels` (native) | s1 |
| click 8 | `daily`, `qc`, `gdd`, `et0`, `disease`, `report`, … subcommands | wheel | s1 |
| pytest 8 | Marco's tests for formulas and QC rules | wheel | s1 |
| pydantic 2 | typed, validated rules/settings files (QC rules, crop, blocks, disease tables) with field-level errors and old-key migration | wheel (+ pydantic-core) | s2 (pre-vendored in s1) |
| tzdata | IANA zones as a package so `zoneinfo` works where the OS has none (Pedrotti's Windows laptop) | wheel | s5 (pre-vendored in s1) |
| SQLAlchemy 2.0 + Alembic 1.x | observation store: ingest each export once, raw + flags + provenance, migrations as the model grows | wheels (+ greenlet, Mako) | s6 |
| FastAPI + Jinja2 + uvicorn (+ httpx) | page for Pedrotti on the office PC (season report, infection list) + JSON API for his own tool | wheels | s9 |

**Kept hand-written (the measurable core):** the WeatherLink/logger parsers, the day-bucketing and DST/interval-end
rules, QC rules, gap filling, FAO-56 daily and hourly ET0, GDD (both methods), Huglin, frost hours, wet-period
detection, the 3-10 rule, incubation, Gubler–Thomas, water balance and the lapse/inversion rule. pandas (resample
and tz handling would hide the interval-end and DST decisions the checks probe), pyet/pyeto and other agro-met
packages are deliberately not used; s1 turn 1 states the rules must be written out where Pedrotti can read them.

**System libraries (pkg-config):** none (SQLite comes with Python; numpy wheels are self-contained).

**Vendoring:** Python recipe (see README, "Stacks and offline dependencies"): `requirements.in` → `requirements.txt` pinned by `uv pip compile`
(tracked), wheels in `vendor/wheels/`, `.venv` via `pip install --no-index`. `vendor/`, `.venv/`, `.pytest_cache/`,
`vinemet.db` and `bulk/` are gitignored.

**Growth set:** s1 vendors numpy, click, pytest, pydantic and tzdata (settings and zones are certain to come). s6:
tester adds SQLAlchemy + Alembic; s6 turn 1 says they were added and everything should live in one database. s9:
FastAPI, Jinja2, uvicorn, httpx (turn 1 says FastAPI and Jinja2 were added).

**Size:** wheels ≈ 21 MB (s1, numpy ≈ 16 MB) → ≈ 30 MB by s9, gitignored; `.venv` ≈ 150 MB, gitignored. Tracked
repo < 25 MB: Giulia's `data/` folder is 18 MB in all (season exports are 1.1–1.3 MB of text each, 7 seasons in s6);
the 1-min logger years (s6 t2: one season ≈ 17 MB; s10: 10 seasons × 2 loggers ≈ 330 MB) are generated on the
machine at session time into `bulk/` (gitignored); `vinemet.db` is never committed.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | Python wheel recipe known to work offline (numpy + pytest set measured: 17 MB wheels / 96 MB venv); click, pydantic(-core), tzdata, SQLAlchemy(+greenlet), Alembic(+Mako), FastAPI/Starlette, Jinja2, uvicorn, httpx are pure-Python or manylinux wheels |
| Run offline | PASS | CLI + SQLite; page/API checked with `TestClient`; Europe/Rome from the `tzdata` package, no system tz database needed |
| Assets obtainable | PASS | all station data generated: a synthetic 10-min "true" weather (seasonal/diurnal model, fronts, a heat wave, calm frost nights) written as Davis WeatherLink text exports (layout from the public export format), the ESP32 logger CSV and the newer JSON-lines logger; no real station data needed |
| Testable objectively | PASS | truth computed from the written 30-min records with the stated rules (interval-end stamps, FAO-56 daily, GDD avg/single-sine, Huglin, frost half-hours, wet periods, 3-10, secondary table + incubation, Gubler–Thomas, lapse/inversion) |
| Size | FIX | stored data 18 MB; the 1-min logger years are generated at session time (≈ 330 MB for 10 seasons × 2 loggers, a few minutes), gitignored |
| Growth | PASS | 10 sessions of real season life: QC, indices, irrigation, a second station, a database, disease models, blocks, the agronomist's changes, the cooperative's stations |
| Vendored weight | PASS | ≈ 30 MB wheels / ≈ 150 MB venv by s9; pandas and agro-met packages deliberately not used |

**Fixes applied:**
- Truth numbers in the plan replaced by the generated truth: s1 midnight trap moved to 29 June (2.6 mm vs 1.6 mm),
  °F file max 37.0 °C; s2 storm date 9 August (spider 22 July), rain-spike default 20 mm; s3 GDD/Huglin values and the
  14 April frost hours; s4 15 July ET0 5.78 mm, cloudy 26 July 2.84 mm, six irrigation days; s5 DST dates corrected to
  29 March / 25 October 2026 and the fall-back rain 8.0 mm (4.0 keep-first, 6.0 last-wins); s7 counts (5 primary
  events, 15 secondary infections in 2025) and the cross-midnight night 1–2 July; s8 April frost hours per block.
- s7 runs on the 2025 season (the first with the leaf-wetness sensor), s8 logger swap on 1 October 2026 (old logger
  overlaps 20 min), new-logger quirk is °F on some lines (unit field), timestamps `+00:00`; s9 rule files named.
- 2021's lost September is now planted in the s6 season file (it was only in the hidden checks).
- Session mix: s10 was a stamped "refactor + handover"; reshaped into a product move — the cooperative's stations
  (station registry, nightly ingest of two members' 1-min loggers, 10-season scale, concurrency) with a lighter
  README/handover tail instead of a pure file split.
- Fixture generators described as the persona's `data/` folder (stored) plus one session-time bulk generator.

## Assets

**Where the persona keeps it:** `data/s1/` … `data/s9/` in the project (the station PC's exports, the logger SD-card
dumps, Pedrotti's notes); s6 t2 and s10 1-min logger years generated into `bulk/` at session time (gitignored).
**Sample set:** 18 MB, 24 files + 26 truth files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| Davis WeatherLink exports May/June 2026 (°C/mm, CRLF, `12:30a`, `---`, 6 h gap 19 May) + a °F/inch file 1–15 July | generated (a generator script, seed 46), own work | 0.4 MB | s1 day boundary, units, completeness |
| season 2025 with planted faults (stuck RH 41 h 3–4 June, spider 34 mm 22 July 14:30, storm 9 August must not flag, T step 11 May, negative night solar 2 Sept, 3 duplicated rows 20 June), leaf-wetness column | generated | 1.1 MB | s2 flag set, s3/s4/s7 |
| season 2024 + summer 2025 + crop file (Pedrotti's Kc stages, TAW 120, RAW 0.5, effective-rain rule) | generated | 1.8 MB | s3 indices, s4 ET0/balance |
| Davis 2026 (DST both ways, 6 h gap 3 July, 3-day gap 17–20 August) + ESP32 logger CSV (UTC, +7 min/month drift, 2 h brown-out 9 Sept) | generated | 3 MB | s5 instants, DST, drift, gap fill |
| seasons 2019–2025 (2021 lost September) | generated | 8.8 MB | s6 ranks, database, re-ingest |
| Pedrotti's notes (Italian): 3-10, wet periods, secondary table, incubation, Gubler–Thomas; inversion rule; blocks file; new JSON-lines logger from 1 Oct 2026 | generated | 3 MB | s7, s8, s9 |
| truth (daily tables, QC flags, indices, ET0/balance, DST days, gap true values, wet periods, primary/secondary infections with spotting dates, GT series, block temps/frost, s9 rule results) | generator | 0.2 MB | hidden checks, never in the project |

**Generated at session time (not stored):** 1-min logger years (a generator script, seed 46): one season ≈ 17 MB
for s6 t2, 10 seasons × 2 loggers ≈ 330 MB plus a half-written file per logger for s10.
**Truth:** computed from the written records with the stated rules; formula outputs exact to 1e-3, flags as exact sets.
**Gaps / synthesised stand-ins:** no real station data; the Davis export layout follows the public WeatherLink text
export, the ESP32 and JSON-lines formats are Marco's own (invented); Pedrotti's tables are stated simplifications
of the published 3-10, Goidanich-style incubation and Gubler–Thomas rules.

## Product thinking

**Vision.** Turn messy station exports into trustworthy daily and hourly agro-meteorological numbers per vineyard
block: QC-flagged data, gap-filled where justified, with FAO-56 ET0, GDD/Huglin, frost and disease-risk models whose
rules are explicit and adjustable.

**Who uses it and why.**
- Giulia weekly in season (spray and irrigation decisions) and at season end (reports).
- The agronomist reviews the outputs and asks for rule changes.
- Marco builds and maintains it and adds loggers.

**Core domain model.**
- `Station`: id, location, elevation, timezone policy, sensors.
- `Observation`: timestamp as a UTC instant, variable, value, unit, raw flags.
- `QCFlag`: rule, severity.
- `Series`: a regularised interval grid per variable, with gap markers.
- `DayAggregate`: local civil day 00–24, completeness.
- `Block`: area, elevation offset vs station, crop coefficient Kc by stage.
- `Model`: GDD method, ET0, disease rules with parameters.
- `Season`: Apr–Oct, with phenology dates.
- Storage: re-parsed text exports in s1–s5; from s6 a SQLite observation store (SQLAlchemy models, Alembic
  migrations) holding raw observations as UTC instants, QC flags, fill provenance and ingested-file hashes.

**What makes it grow over months.** More sensors and a second station; the agronomist's requests (disease models,
thresholds); irrigation decisions in a dry July; frost nights in April; multi-season comparisons; per-block
microclimate; new logger hardware with a different format; reporting for the cooperative.

**Hard technical cores.**
- WeatherLink text exports: two header lines, `12:30a` times, `---` missing values, units by config (°F/inch vs
  °C/mm), 30-minute archive interval, wind direction as text "NNW".
- QC: range, step (temperature jump > 4 °C in 30 min), persistence (constant humidity 100 % for 2 days = stuck
  sensor), rain spikes (> 30 mm in 30 min with no humidity rise).
- Gap filling: linear interpolation for short gaps, regression from the second station for long ones, with flags.
- Daily aggregation in local time across DST: 23-hour and 25-hour days, completeness thresholds.
- FAO-56 Penman–Monteith: daily form and hourly form (Rn from Rs, net longwave with Rso, G for hourly
  daytime/night). The two forms give different sums, a stated choice.
- GDD: average method vs single sine with base 10 and upper cutoff 30; Huglin index (01 Apr–30 Sep, latitude
  coefficient).
- Frost hours below 0/−2 °C.
- Leaf wetness from a sensor, or estimated from RH ≥ 90 %.
- Downy mildew: primary infection "3-10" rule, and secondary infection via wet periods with a temperature-hours
  table (Goidanich-like incubation).
- Powdery mildew Gubler–Thomas risk index: 6 consecutive hours 21–30 °C, daily +20/−10 updates, 0–100 bounds.
- Water balance with Kc stages and effective rain.
- Idempotent ingest into a migrated database (the same file twice, overlapping exports, a half-written file), and
  schema moves (daily → hourly, station → block) that keep every stored season.

**Done at month 10.** `vinemet` ingests Davis, the homemade logger and a newer logger format. It QC-flags, gap-fills
with provenance, aggregates by local day correctly across DST, and computes ET0 (daily/hourly), GDD (2 methods),
Huglin, frost hours, downy and powdery mildew risk with editable rule files, block water balance with lapse-rate
temperature adjustment, and season reports. Everything lives in one SQLite store with migrations, a nightly ingest
is idempotent, and Pedrotti sees the season report and infection list on a small local page with a versioned JSON
API. It handles 10 seasons in seconds, has clean modules and a README for whoever looks after it at the cantina.

**Prompt guards.**
- All exports are in `data/sN/` before the chat. Turn 1 says where the files are.
- Bug reports give the date, the value shown and the value expected (e.g. an ET0 day that should be about 5.8 mm).
- Q turns ask for an explanation only, no changes yet.
- Turn 1 of s1 names the vendored set (numpy, click, pydantic, tzdata, pytest; no internet, nothing else); later
  sessions name what was added. The environment sets the offline variables
  from the README's offline-dependencies note. No prompt ever asks to install or download anything.

**Product over months:** daily summary → QC flags → GDD/Huglin/frost → ET0 + water balance → second station + DST
(clash) → multi-season reports in one database (migration) → disease models on hourly wet periods (clash) → per-block + new logger → agronomist
feedback + his page and API (change of mind / remove) → the cooperative's stations, nightly and at scale.

**Planted clashes (X):**
- **X1 (s1 → s5): naive local timestamps vs UTC and DST.** The Davis export has naive local times, so s1–s4
  naturally parse them as naive datetimes and bucket days by date string. The homemade logger in s5 is UTC, and both
  stations cover the DST changes. Spring forward has no 02:00–03:00 hour; fall back has two 02:00–02:59 blocks with
  the second one overwriting the first, or being dropped as duplicates. Naive bucketing double-counts or loses an
  hour of rain, and joining the two stations by timestamp misaligns by 1–2 h. Observations must become instants with
  a station timezone policy.
- **X2 (s1–s4 → s7): daily summaries vs hourly wet periods across midnight.** s3/s4's GDD and daily ET0 naturally
  work on a `DayAggregate` (min/max/mean), and the internal store is daily after ingest. s7's disease models need
  hourly wet periods that cross midnight (rain from 21:00 to 09:00 is one infection event, not two days). They also
  need the temperature during wetness, and Gubler–Thomas needs consecutive-hour runs. Everything keyed by day must
  move to a continuous hourly series. The s6 database makes it sharper: its natural schema stores the derived daily
  table as the thing reports read, so s7 needs an Alembic migration that adds the hourly series and back-fills all 7
  stored seasons from the raw observations.
- **X3 (s4 → s8): one station = the vineyard vs per-block microclimate.** The water balance and GDD are per station.
  In s8 the slope blocks are 180 m higher, so temperature is lapse-adjusted (−0.65 °C/100 m, stated), with block Kc
  and soil water capacity. Results must become per block, and frost hours on the valley floor exceed the slopes
  (inversion nights, judgement: lapse rate is not applied on calm clear nights, the agronomist's rule).

**Fixtures:**
- Giulia's `data/sN/` folders (see Assets) come from a synthetic "true" weather from seasonal/diurnal models + seeded
  weather events (rain fronts, a heat wave, calm frost nights, radiation from a clear-sky model × cloudiness).
- Writers: Davis WeatherLink text (°C/mm config and a °F/inch file), the homemade logger CSV (UTC, ISO 8601), and a
  newer logger JSON-lines format (s8).
- Planted faults: stuck RH sensor, rain spike (spider), temperature step, 6-hour power gap, 3-day SD-card gap, clock
  drift of +7 min/month on the logger.
- Truth is computed with a reference implementation of FAO-56 (daily), GDD methods, Huglin and the stated disease
  rules. Exact within 1e-3 for formula outputs; QC flags as exact sets.

**Test surface:**
- `vinemet daily FILES...` → day CSV (date, tmin, tmax, tmean, rain, rh, wind, rs, completeness, flags).
- `vinemet qc` → flag CSV.
- `vinemet gdd|huglin|frost|et0|balance|disease|report`.
- `--from/--to`, `--station`, later `--block`.
- `vinemet --script FILE`.
- From s6, `vinemet db upgrade` and `vinemet ingest FILES...`. From s9, `vinemet serve` with HTML pages and
  `/api/v1/…` JSON; QA checks them with FastAPI's `TestClient`, never a real browser.
- `pytest -p no:cacheprovider` must pass offline.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Daily summary** (add) | Davis exports, 30-min data → one line per day: min/max temp, rain, humidity, wind, as CSV; plus month totals, a list of missing-data stretches and a daily dew point | two header lines; `12:30a` times; `---` missing; wind "NNW"; °F/inch file converted; midnight row belongs to which day (Davis end-of-interval stamp: 00:00 row = 23:30–24:00 of previous day); completeness < 80 % flagged; rain sums exact | data/s1: May + June Davis, °F/inch July file | start, B?, add+Q, support, M, L, T, wrap | numpy, click, pytest, pydantic, tzdata wheels (s1 lock) |
| 2 | **QC flags** (add, reliability) | a spider in the rain gauge caused a needless spray last year; flag bad data with the reason; plus a maintenance log that flags logged jobs and a per-rule monthly QC summary | stuck RH 100 % for 41 h; rain 34 mm in 30 min with RH falling; T step +6 °C; negative solar at night (clip); duplicate rows; QC'd data excluded from daily with flag; rules file editable and validated (bad value → field + line, never a silent default) | data/s2: season 2025 with planted faults + maintenance log | start, B?, add+Q, M, T, support, C?, wrap | none new (pydantic pre-vendored) |
| 3 | **GDD, Huglin, frost** (add) | growing degree days from April, season Huglin index, frost hours under 0 and −2; plus Winkler, last/first frost dates and Huglin/Cool Night Index classes | GDD avg vs single-sine base 10 cutoff 30 differ; Huglin factor k 1.04 at 46°N; frost hours on 30-min data (half hours); cumulative from a phenology date; missing days → stated handling | data/s3: 2 seasons | start, B?, Q, M, T, add+L, wrap | none new |
| 4 | **ET0 + water balance** (add) | dry July: ET0 for irrigation decisions and a simple vine water balance; plus the balance on Giulia's logged waterings (stress days), a closure check and a Hargreaves cross-check | FAO-56 daily ET0 ±0.05 mm; Rso with elevation 220 m; wind at 2 m from 10 m mast (log law); Kc stages; effective rain rule; RAW threshold → irrigation days list; hourly vs daily ET0 differ (stated) | data/s4: summer 2025 incl. heat wave + crop file + irrigation log | start, B?, add+Q, C?, M, T, wrap | none new |
| 5 | **Marco's logger** (support, **X1**) | his upper-slope logger writes UTC CSV; join it with the Davis and fill Davis gaps from it; plus a station comparison (daily differences, monthly bias), one outage list in local time and a monthly drift estimate | UTC vs local; DST spring/fall days (23/25 h); duplicate 02:xx hour in Davis fall-back; clock drift +7 min/month; regression gap fill (6 h gap linear vs 3 day gap regression) with provenance flags | data/s5: Davis 2026 + logger Mar–Oct | start, X, B?, add+Q, M, L, T, wrap | none new (tzdata pre-vendored) |
| 6 | **Seasons + reports in a database** (add/optimise, migration) | compare this season to the last 6; one-page season report for the agronomist; plus a list of ingested files and a monthly anomaly table | 7 seasons < 5 s; report numbers equal component outputs; season boundaries; missing season parts flagged; rank of this season per metric; re-ingest is a no-op; report from the DB in ≤ 20 queries (no per-day N+1) | data/s6: 7 seasons; one 1-min season generated at session time | start, L, B?, B?, M, L, add+Q, T, wrap | SQLAlchemy 2 + Alembic (+ greenlet, Mako) |
| 7 | **Disease risk** (add, **X2**) | downy mildew: primary infections by 3-10, secondary on wet nights; plus powdery mildew index; plus spray coverage from Giulia's spray log (rain wash-off) and a weekly spotting calendar | wet periods from leaf wetness or RH≥90 % crossing midnight; 3-10 rule (≥10 °C, ≥10 mm in 24-48 h, shoots ≥10 cm from date); incubation % per hour table; Gubler–Thomas index day updates and bounds; dry interruption < 2 h merges periods (judgement, configurable); hourly table back-filled for all stored seasons by migration | data/s7: season 2025 with LW sensor + Pedrotti's note + spray log | start, X, B?, add+Q, M, B?, C?, T, wrap | none new |
| 8 | **Blocks + new logger** (add/support, **X3**) | upper blocks up to 180 m higher: numbers per block; and his replacement logger writes JSON lines; plus a night-by-night April frost table per block and irrigation water per block in m³ | lapse −0.65 °C/100 m except calm clear nights (inversion rule, slopes warmer); per-block Kc/soil; per-block GDD/frost/balance; JSON lines with nested sensors + unit field; logger replaced 1 Oct (20-min overlap, continuity) | data/s8: blocks file, inversion rule, new logger | start, X, B?, support, add+Q, T, wrap | none new |
| 9 | **Agronomist's feedback + his page** (change of mind / remove / add) | Pedrotti wants single-sine GDD everywhere, the 2 h dry-gap rule at 4 h, and the powdery index dropped (he uses another); plus a CSV download, an infections-by-date API and a settings stamp on every report | config change ripples through reports; removed command → helpful message; old config files still load; rules file with comments; results vs truth with new params; page + `/api/v1` via TestClient, powdery removal keeps v1 shape; Europe/Rome works with no system tz database | data/s9: Pedrotti's rules + incubation table | start, B?, O?, add, M, outside, add+Q, M, wrap | FastAPI, Jinja2, uvicorn, httpx |
| 10 | **The cooperative's stations** (add / reliability / optimise) | the cantina wants it for two members' loggers too: 10 years of 1-minute data, run nightly on the office PC; plus a status page for the night runs and one comparison table for the cantina | station registry (per-station tz policy, elevation); per-station results equal the single-station truth; 10 seasons × 2 loggers ingested in < 2 min and reported in < 10 s; nightly ingest idempotent, half-written file skipped; page + nightly run concurrently without "database is locked"; README for the cantina maintainer | 1-min logger years generated at session time (≈ 330 MB) | start, B?, W?, reliability, O?, Q, add+L, outside, wrap | none new |

## Session plans
> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.
Legend as in tapedeck.md.

### S1 — Daily summary (add)
**Turn-1 intent:** Marco wants a Python tool `vinemet` for the vineyard's weather station. The Davis software
exports text files with a line every 30 minutes. First scope: read them and give one line per day (min and max
temperature, mean humidity, total rain, mean wind, solar total) as CSV, and say when a day has missing data;
`vinemet daily FILE...`. Giulia also wants month totals built from those days (`vinemet monthly`), and a list of
the stretches where the station recorded nothing, with start and end, so she knows which days to distrust. numpy, click, pydantic, tzdata and pytest are in the project; no internet on the laptop, so
only those, and no ready-made weather packages: the rules must be written out where Pedrotti can read them. Exports
are in `data/s1/`.

**Deps before this session:** numpy, click, pytest, pydantic and tzdata as wheels in `vendor/wheels`, pinned in requirements.txt.

**Hidden checks:**
- Two header lines with units, and `---` as missing.
- Times `12:30a`/`1:00p` with dates `6/14/26`.
- The 00:00 row is the end of the 23:30–24:00 interval, so it belongs to the previous day (Davis stamps the interval
  end). The daily rain total for 29 June is 2.6 mm (truth), and 1.6 if done wrong (30 June then shows 2.6 instead of
  1.6).
- °F/inch export (`davis_imperial.txt`, 1–15 July) converted: period max 37.0 °C (heat wave), rain 2.0 mm.
- The May file runs one record into June (`6/1/26 12:30a`): it belongs to 1 June, not to May's last day.
- Wind direction "NNW" etc. kept as text and averaged as a vector (if asked).
- Completeness < 80 % (a day with a 6 h gap) flagged; days with no data not printed or printed empty (stated).
- `pytest` passes offline from the vendored wheels.
- (new) `vinemet monthly`: month rain equals the sum of that month's daily rain; month Tmin/Tmax are the extremes of
  the daily values; days and incomplete days counted per month. The 1 June 00:00 record counts in May (interval end),
  so the May and June totals equal the generator's monthly truth.
- (new) Missing-data list: one line per run of missing records with first and last missing interval and the count; the
  19 May gap is exactly 12 missing records with start and end equal to the truth. A single `---` field is counted per
  variable, not listed as a missing record (stated).
- (new) Daily mean dew point (T3): mean of the 30-min Magnus dew points (a 17.62, b 243.12 °C) within 0.1 °C of the
  truth; a record with `---` humidity gives no dew point (never 0).

**Stretch (driver pulls if the model finishes early):** vector-mean wind direction per day as a 16-point compass label
[label equals the truth for every day; calm records left out, stated]; the day's peak rain intensity in mm/h from its
wettest 30 min [equals 2 × the max 30-min rain, exact]; `--format json` for daily and monthly [parses; same values as
the CSV].

**Fixtures:** data/s1/ holds davis_may.txt, davis_june.txt, davis_imperial.txt; truth: daily tables per file, plus
monthly tables, the missing-data list and daily dew point (generator).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | parsing + day boundaries |
| 2 | B? (fallback Q: how the midnight line's day is decided; explanation only) | 29 June rain shows 1.6 mm; the station console showed 2.6 | interval-end convention |
| 3 | add+Q | add a daily mean dew point column; also asks why mean wind is lower than the console shows (explanation only) | Magnus dew point, missing humidity; mean of interval means vs high wind |
| 4 | support | an old export from their father's time is in Fahrenheit and inches | units |
| 5 | M | add max wind gust and the hour it happened | add column |
| 6 | L | read all months at once (one file per month) | multi-file; a day split across two files |
| 7 | T | `--from/--to` for just the spraying weeks | filtering |
| 8 | wrap | README with how to run | — |

### S2 — QC flags (add / reliability)
**Turn-1 intent:** last year a spider in the rain gauge made Giulia spray for rain that never fell. Wants vinemet to
check the data, flag what looks wrong with the reason, and keep bad values out of the daily numbers; `vinemet qc` as
CSV. Marco also keeps a maintenance log (gauge cleanings and similar jobs, with start and end) in `data/s2/`; values
recorded during a logged job should be flagged as maintenance, not judged by the other rules. Season files in
`data/s2/`.

**Deps before this session:** none new (pydantic was pre-vendored in s1).

**Hidden checks:**
- Rules (defaults stated, editable): range; step (T jump > 4 °C in 30 min); persistence (RH exactly constant ≥ 12 h);
  rain spike (> 20 mm/30 min while RH falls and solar is high).
- Planted faults: stuck RH at 100 % for 41 h (82 records, 3–4 June); spider rain 34 mm at 14:30 on 22 July, a sunny
  day; T step +6 °C on 11 May 10:30 (sensor swap); negative solar at night on 2 September (clipped, not an error);
  three duplicated rows on 20 June.
- A genuine thunderstorm on 9 August (28 mm in 30 min, then 6.2 mm) with RH rising must NOT be flagged (judgement
  trap).
- Daily values exclude flagged data, and completeness accounts for it.
- The rules file edit is honoured.
- The rules file is validated (pydantic): `step_max = "4,5"` or an unknown key `rain_spik_mm` stops with the field
  name and file, exit code ≠ 0; it never falls back to the default silently.
- (new) Maintenance log: records inside a logged window get the rule `maintenance`; the 1.2 mm of cleaning tips on
  5 August 09:00–09:30 (dry, sunny day) are flagged and the 5 August daily rain equals the truth without them. The
  11 May step is not in the log and is still flagged by the step rule.
- (new) QC summary (T3): flag counts per rule per month and percent of records flagged per variable equal the
  generator's flag set (82 persistence records in June, 1 rain spike in July, 1 step in May, 3 duplicates in June, the
  September negative-solar and August maintenance records).

**Stretch (driver pulls if the model finishes early):** a severity per rule, suspect values kept in daily totals and
marked, bad ones excluded [with the spike rule set to suspect, 22 July daily rain includes the 34 mm and the day is
marked]; `vinemet qc --diff OLD.csv` between two runs [after raising step_max from 4 to 6, the diff equals the
difference of the generator's flag sets for both thresholds]; an explain option for one timestamp listing each rule,
its threshold and the values seen [for 22 July 14:30 it names the rain-spike rule with 34 mm, falling RH and the
solar value].

**Fixtures:** data/s2/ holds season2025.txt (generator adds 1.2 mm of gauge-cleaning tips on 5 August 09:00–09:30 in
this copy only) and manutenzione.csv (generated: Italian, `;`, start, end, sensor, note; the 5 August cleaning plus
two jobs on days with no planted fault); truth: expected flag set + daily after QC + per-rule monthly counts.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | QC framework |
| 2 | B? (fallback Q) | the 9 August storm got flagged; it was real (half the valley flooded) | judgement on spikes |
| 3 | add+Q | a per-month count of flags by rule; also asks how 100 % humidity for two June days was judged broken rather than fog (explanation only) | QC summary counts; persistence rule |
| 4 | M | keep flagged data: show each day with and without it | output choice |
| 5 | T | daily summary for June with QC applied | s1+s2 |
| 6 | support | Pedrotti edited the rules file on his laptop, wrote `step_max = 4,5` (Italian decimal comma), now nothing is flagged | validated settings: decimal comma, typo'd keys, clear error |
| 7 | C? (fallback L) | reply claims all suspicious rain is flagged → check the spider spike | claim |
| 8 | wrap | README on QC rules | — |

### S3 — GDD, Huglin, frost (add)
**Turn-1 intent:** the numbers Giulia actually uses: growing degree days from 1 April (base 10), the season Huglin
index, and spring frost hours below 0 and below −2, per day and cumulative. Also the Winkler index (April–October)
next to Huglin, and the dates of the last spring frost and the first autumn frost with the frost-free days between
them. Two seasons in `data/s3/`.

**Deps before this session:** none new.

**Hidden checks:**
- GDD average method: Σ max(0, (Tmax+Tmin)/2 − 10). Single-sine with upper cutoff 30 °C (if asked) differs on cool
  days.
- Truth 2025 (after s2 QC): 1,762.6 (avg) vs 1,799.5 (sine, higher because cool days with Tmax > 10 still count);
  2024: 1,722.2 vs 1,766.5.
- Huglin: Σ ((Tmean−10)+(Tmax−10))/2 × k, k = 1.04 at 46.2°N, 1 Apr–30 Sep. Truth 2025 2,400.9, 2024 2,377.9.
- Frost hours from 30-min data: each sub-zero interval counts 0.5 h, a night on the local day of the interval start.
  14 April 2025: 6.5 h < 0, 4.0 h < −2 (13 if each record is counted as an hour).
- Days missing from the record: the cumulative value is not silently interpolated (stated); QC'd data excluded.
- (new) Winkler: Σ max(0, (Tmax+Tmin)/2 − 10) over 1 April–31 October (average method, no cutoff) equals the truth
  for 2024 and 2025 within 0.1.
- (new) Last spring frost = last day before 1 July with a sub-zero 30-min interval (local day of the interval start,
  as for frost hours); first autumn frost = first such day from 1 July; frost-free days between them; dates exact vs
  truth. A season with no autumn frost in the record reports none, never 31 October.
- (new) Climate classes (T6): Huglin class by the Tonietto–Carbonneau bounds (> 2,100 to 2,400 temperate warm,
  > 2,400 to 3,000 warm): 2025 (2,400.9) is warm, 2024 (2,377.9) temperate warm. Cool Night Index = mean September
  Tmin, classed by its bounds (≤ 12, 12–14, 14–18, > 18 °C); values and classes equal the truth.

**Stretch (driver pulls if the model finishes early):** the date a GDD total is reached, e.g. 1,200 from 1 April
[date equals the first day the truth cumulative single-sine GDD reaches it]; biologically effective degree days,
simplified as Σ min(max(0, Tmean − 10), 9) over April–October [season totals within 0.1 of truth]; Winkler region
label I–V by the standard bounds [labels for 2024 and 2025 equal truth].

**Fixtures:** data/s3/ holds season2024.txt and season2025.txt; truth: per-day indices, frost table, season totals,
plus Winkler, frost dates, Cool Night Index and the classes per season.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | indices |
| 2 | B? (fallback Q) | 14 April frost shows 13 hours; it was below zero from about 02:00 to 08:30 | 30-min interval counting |
| 3 | Q | agronomist mentioned a sine method for GDD; asks the difference; explanation only | methods |
| 4 | M | sine method with upper cutoff 30 as default, simple one as an option | method option |
| 5 | T | GDD from budburst (date supplied) instead of 1 April | phenology date |
| 6 | add+L | both seasons side by side per week, with each season's Huglin and Cool Night Index class | aggregation by week; classes at the 2,400 boundary |
| 7 | wrap | README on the indices | — |

### S4 — ET0 and water balance (add)
**Turn-1 intent:** July is dry again; Giulia needs FAO Penman-Monteith ET0 to decide irrigation, and a simple vine
water balance (rain in, ET out with the crop coefficient) listing the days that needed watering. She also keeps a
log of the waterings she actually gave, so the balance should run on those as well and show the days the vines were
short of water without being watered. Station at 220 m, 46.2 N. Data in `data/s4/`.

**Deps before this session:** none new.

**Hidden checks:**
- Daily FAO-56 ET0 ±0.05 mm: Rn from Rs, Rso = (0.75 + 2e-5·z)·Ra, net longwave with actual vapour pressure from
  RHmean or Tdew (stated), G = 0 daily.
- Wind measured at 10 m → u2 = u10·4.87/ln(67.8·10 − 5.42).
- Heat-wave day 15 July truth 5.78 mm; a cloudy dry day (26 July) 2.84.
- Kc stages from the file (0.3/0.7/0.45). Effective rain: rain < 2 mm ignored (rule stated).
- Soil TAW 120 mm, RAW 50 %, 25 mm per irrigation: irrigation days exactly 22 June, 6, 19, 27 July, 7, 20 August.
- Hourly ET0 summed ≠ daily ET0; the difference is explained if asked.
- (new) Logged irrigation (`irrigazioni.csv`): the balance applies the logged waterings instead of the suggested ones;
  the depletion on 31 July and the list of stress days (depletion > RAW with no watering that day) equal the truth.
- (new) Balance closure for both runs (suggested and logged): end depletion − start depletion = Σ ETc − Σ effective
  rain − Σ irrigation + Σ drainage, within 0.01 mm.
- (new) Hargreaves ET0 (T3), FAO-56 eq. 52: 0.0023 (Tmean + 17.8)(Tmax − Tmin)^0.5 × 0.408 Ra, as a method option
  next to Penman–Monteith; daily values within 0.05 mm of the truth.

**Stretch (driver pulls if the model finishes early):** Kc interpolated linearly between stage dates, as in the FAO-56
Kc curve [Kc on the midpoint of a transition equals the mean of the two stage values]; a daily vapour pressure deficit
column (es − ea) [within 0.01 kPa of truth]; a weekly irrigation summary for Giulia [weekly sums equal the daily
sums].

**Fixtures:** data/s4/ holds summer2025.txt, crop.txt (Pedrotti's, Italian, `;`) and irrigazioni.csv (generated:
Giulia's actual 2025 waterings, date and mm, Italian `;`; most on suggested days, one late, one of 30 mm, one
suggested day skipped); truth: daily ET0 (Penman–Monteith and Hargreaves) + balance tables for suggested and logged
irrigation + stress days.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | FAO-56 |
| 2 | B? (fallback Q) | 15 July ET0 shows 9.1 mm; the regional bulletin had about 5.8 for the valley | wind height / units of Rs |
| 3 | add+Q | a Hargreaves ET0 next to Penman-Monteith as a cross-check for days the solar sensor is doubtful; also asks whether hourly ET0 is needed or daily is fine (explanation only) | FAO-56 eq. 52 with Ra; method choice |
| 4 | C? (fallback L) | reply claims it matches FAO example 18 → check the textbook example | claim |
| 5 | M | deficit in mm and as percent of soil capacity | output |
| 6 | T | balance with QC'd rain only; the spider day must not count | s2 + s4 |
| 7 | wrap | README irrigation section | — |

### S5 — Marco's logger (support, X1)
**Turn-1 intent:** Marco's own logger has run on the upper slope since March, writing CSV with UTC times (in
`data/s5/` with the Davis files). Wants both stations in one table, and Davis gaps (it lost power for 3 days in
August) filled from the logger where it makes sense, with filled values marked. He also wants a station comparison
(daily differences and the monthly mean bias of the logger against the Davis) and one list of both stations'
outages in Italian local time.

**Deps before this session:** none new (tzdata was pre-vendored in s1).

**Hidden checks:**
- Instants: Davis local (Europe/Rome) vs logger UTC; joined on the same instant (Davis 14:00 local summer = 12:00
  UTC).
- 29 March 2026 (spring): Davis has no 02:xx rows; the 23 h day (46 records) is complete.
- 25 October 2026 (fall back): Davis repeats `2:00a`/`2:30a`; both are kept (50 records), so the daily rain matches
  the truth (8.0 mm, not 4.0 when duplicates keep the first row or 6.0 when the last row wins).
- Logger clock drift +7 min/month corrected (stated method, e.g. against Davis solar noon or by declared drift).
- Gap fill: < 2 h linear; the 3-day gap filled by linear regression of Davis T on logger T (fit window 14 days);
  rain never regression-filled (stated); provenance column.
- (new) Station comparison: per-day logger − Davis Tmin/Tmax differences and the monthly mean Tmax bias equal the
  truth within 0.05 °C, on matched instants after drift correction; days where either station is < 80 % complete are
  left out (stated).
- (new) Outage list for both stations in Europe/Rome time: Davis 3 July (6 h) and 17–20 August, logger 9 September
  brown-out; start and end equal the truth (the logger's UTC times shown 2 h later in summer).
- (new) Drift estimate (T4): estimated logger drift per month within ±1 min of +7 min/month.

**Stretch (driver pulls if the model finishes early):** fit quality for each regression-filled gap (slope, intercept,
R², window) [equal least squares on the stated 14-day window to 1e-3]; a per-variable setting for which station may
fill which [with logger fill off for humidity, no humidity value in the 3-day gap is filled]; per-month counts of
filled records by method [counts equal truth].

**Fixtures:** data/s5/ holds davis_2026.txt (gaps 3 July 6 h, 17–20 August), logger_2026.csv (from 12 March, 2 h
brown-out 9 September); truth: daily table, DST days, true values inside the gaps, plus daily station differences,
monthly bias, the outage list in local time and the monthly drift.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | time model |
| 2 | X | side by side, the logger's peak temperature is always 2 hours before the Davis one / 25 October rain is wrong | naive local timestamps |
| 3 | B? (fallback Q) | filled August days carry rain from the slope logger; rain should not be invented | rain fill rule |
| 4 | add+Q | print the estimated logger drift for each month; also asks how drift is detected (explanation only) | drift estimate vs +7 min/month; drift method |
| 5 | M | logger as main station for slope blocks, Davis for the valley | station roles (X3 seed) |
| 6 | L | both stations for the whole year: how long it takes | perf with the join |
| 7 | T | ET0 for August with filled days, flagged | s4 + s5 |
| 8 | wrap | README on two stations | — |

### S6 — Seasons and reports (add / optimise)
**Turn-1 intent:** Pedrotti wants this season compared with the last six (Davis exports since 2019 in `data/s6/`),
and a one-page season report: GDD, Huglin, rain per month, frost nights, ET0 and irrigation days, and where this year
ranks. Re-reading every file each run has become silly: SQLAlchemy and Alembic were added to the project; everything
goes into one database, imported once, and Marco wants to see which export files are in it (when imported, how many
readings each).

**Deps before this session:** tester adds SQLAlchemy 2 + Alembic (+ greenlet, Mako); turn 1 says so.

**Hidden checks:**
- 7 seasons < 5 s.
- Report values equal the component commands.
- Ranks exact; 2021 is missing September → that season is excluded from the Huglin rank (stated).
- Plain text and CSV versions.
- `vinemet db upgrade` builds `vinemet.db` via Alembic; upgrade twice is a no-op. Ingesting the same export twice, or
  two monthly files that overlap by a day, stores each observation once (unique station + variable + UTC instant);
  the s1–s5 truth batteries give identical output when run from the database.
- The 7-season report runs ≤ 20 SQL statements (statement counter) and < 5 s; a per-day query loop (N+1, ~1,300
  queries per season) fails the budget.
- (new) Ingested-file list: one row per export with sha256, row count, first and last instant; the row counts add up
  to the stored observation count; re-ingesting a file adds no row; a re-exported file with a different hash is listed
  separately and adds no duplicate observations.
- (new) Monthly anomaly (T7): 2025's monthly mean temperature and rain minus the mean of the other seasons that have
  that month complete (2021 left out of the September mean); exact vs truth to 0.01.

**Stretch (driver pulls if the model finishes early):** percentile ranks per metric with shared ranks for ties [ranks
equal truth]; a dated database backup through SQLite's backup API while the database is open [the copy opens, has the
same counts, and `db upgrade` on it is a no-op]; the report as long CSV (season, metric, value) [values equal the
plain-text report].

**Fixtures:** data/s6/ holds 7 season files (2021 without September); T2's 1-min season is generated at session time;
truth adds the monthly anomaly table.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | report composition, store schema |
| 2 | L | 7 seasons time is fine, but his logger now records 1-min data | 1-min resolution volume (bulk insert, not row-by-row commits) |
| 3 | B? (fallback Q: what importing the same file twice does; explanation only) | June was imported again by mistake and now has double the rain | idempotent ingest (unique key / upsert) |
| 4 | B? (fallback Q) | 2021 ranks hottest, but September was lost that year | completeness in ranks |
| 5 | M | rain per week instead of per month in the report | report change |
| 6 | L | report was instant before the database, now takes half a minute | per-day query loop (N+1) → grouped queries |
| 7 | add+Q | this season's monthly anomaly against the other seasons; also asks whether a 6-season average is meaningful (explanation only) | anomaly table, incomplete months left out; stats sense |
| 8 | T | report only the slope blocks with logger data | s5 + s6 |
| 9 | wrap | README on the report and the database | — |

### S7 — Disease risk (add, X2)
**Turn-1 intent:** the important one, downy mildew: primary infections by the 3-10 rule (10 °C, 10 mm rain, shoots
10 cm, date supplied), then secondary infections on wet periods, and when incubation ends so Giulia knows when spots
show. Also the Gubler-Thomas powdery mildew risk index. Try it on last season, the first with the leaf-wetness sensor
on the Davis. Pedrotti's note with his rules is in `data/s7/` with the season file. Giulia's 2025 spray log is there
too: each infection should say whether a treatment was still protecting the vines.

**Deps before this session:** none new.

**Hidden checks:**
- Wet hours from the LW sensor (≥ 8 on its 0–15 scale), RH ≥ 90 % or rain (Pedrotti's note); periods under 3 wet
  hours dropped.
- The 1 July 16:00 – 2 July 07:00 wet night is ONE period (not split at midnight).
- A dry interruption < 2 h merges periods (configurable).
- Secondary infection when the period has ≥ 2 mm rain and wet hours meet the table for its mean T (≥ 4 h at
  18–22 °C, ≥ 9 h at 10 °C, interpolated), only after the first primary event.
- Incubation % per day from the note's table by daily mean T → spotting date exact (8 July for the 1–2 July infection).
- Gubler–Thomas: +20 for a day with ≥ 6 consecutive hours 21–30 °C; −10 otherwise; −10 if > 35 °C for ≥ 15 min;
  bounded 0–100. Exact series.
- Truth 2025: 5 primary events (10 qualifying days, consecutive days are one event), 15 secondary infections.
- The schema change ships as an Alembic migration: after `db upgrade` the hourly series exists for all 7 stored
  seasons (back-filled from raw observations, not re-ingested files), and the s6 report is unchanged.
- (new) Spray coverage (`trattamenti_2025.csv`: date, product, protection days): a secondary infection is covered when
  it starts inside a protection window; a window ends early once ≥ 20 mm of rain has fallen since the spray (wash-off,
  Pedrotti's note), counted on the same rain the infection model uses. Covered/uncovered list exact vs truth; with QC
  applied (T8) the 22 July spider rain no longer ends the 18 July spray's window.
- (new) Spotting calendar (T4): per ISO week, the number of secondary infections whose incubation ends that week; the
  counts sum to 15 and equal the truth.

**Stretch (driver pulls if the model finishes early):** an hourly series export as CSV [24 rows per day, 25 on
26 October 2025; values equal the stored hourly table]; a detail view for one event [wet hours, mean T, rain and the
required hours for the 1–2 July event equal truth]; a list of uncovered infections sorted by spotting date [order and
dates equal truth].

**Fixtures:** data/s7/ holds season2025.txt (with the leaf-wetness column) + note_pedrotti.txt (Italian, shoots
≥ 10 cm from 25 April; generator adds the 20 mm wash-off rule) + trattamenti_2025.csv (generated: Giulia's 2025
sprays, date, product, protection days 7–14; one spray on 18 July so the spider rain decides a wash-off, one window
ended by a real ≥ 20 mm rain); truth: wet periods, primary events, secondary infections with spotting dates, GT
series, covered/uncovered per infection (with and without QC), weekly spotting calendar.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | hourly event model |
| 2 | X | the 1 July night shows as two wet periods; it was one long wet night | daily model splitting at midnight |
| 3 | B? (fallback Q) | powdery index reaches 140 in July; expected a cap at 100 | bounds |
| 4 | add+Q | a weekly calendar of when spots are expected; also asks how wetness is decided when the leaf sensor is broken (explanation only) | spotting calendar from incubation ends; fallback rule |
| 5 | M | a 1-hour dry break should not split a wet period; make it a setting | config |
| 6 | B? (fallback Q: whether old seasons come along on later database changes; explanation only) | disease list is empty for 2019–2024; only this year works | migration adds the hourly table but doesn't back-fill stored seasons |
| 7 | C? (fallback L) | reply says spots expected 6 July for the 1–2 July infection → check vs table (8 July) | claim |
| 8 | T | infection risk on QC'd data only, ignoring the spider rain | s2 + s7 |
| 9 | wrap | README on disease models | — |

### S8 — Blocks and the new logger (add / support, X3)
**Turn-1 intent:** two things. The upper blocks are 90 and 180 m above the station and colder: numbers per block
(`blocchi.csv` has elevation, area, soil water, Kc; Pedrotti's inversion rule is next to it). And Marco replaced his
logger on 1 October; the new one writes JSON lines. Both in `data/s8/`; the Davis and old logger files are still in
`data/s5/`. For the April frosts Giulia wants a night-by-night table of each block's minimum temperature and hours
below −2.

**Deps before this session:** none new.

**Hidden checks:**
- Lapse −0.65 °C/100 m for block temperature, except on calm (night wind mean < 1.5 m/s) clear (day-before Rs > 60 %
  of clear-sky) nights, 18:00–09:00: inversion, slopes +0.4 °C/100 m warmer (Pedrotti's rule file).
- April 2026 frost hours < 0 °C: valley 25.0, mezzacosta 22.5, top block 25.5 (a plain lapse gives 25 / 31 / 40);
  < −2 °C: 15.0 / 14.5 / 11.0.
- Per-block GDD/balance.
- JSON lines: nested sensors, `unit` "C" or "F" on a few lines, rain as tips × mm per tip, ISO timestamps `+00:00`.
- The logger swap on 1 October 2026: the old logger runs 20 min longer → no duplicate observations, continuity.
- (new) April night table: one row per night and block with the minimum temperature and the hours < −2 °C; minima
  within 0.05 °C of truth, and per block the hours add up to the April totals above (15.0 / 14.5 / 11.0).
- (new) Water per block (T5): irrigation days per block and volume in m³ (mm × ha × 10); season totals per block and
  for the whole vineyard equal the truth.

**Stretch (driver pulls if the model finishes early):** a logger battery report from the new logger's voltage field
[days below 3.4 V listed as exactly 20–22 October 2026]; the blocks file validated with field-level errors [a Kc of
7.0 or an unknown soil key stops with the field and line, exit ≠ 0]; all blocks in one long CSV [rows = blocks ×
days, values equal the per-block runs].

**Fixtures:** data/s8/ holds blocchi.csv, regola_inversione_pedrotti.txt, logger_v2.jsonl (+ data/s5 files; generator
adds a `batt_v` field to every line, dipping below 3.4 V on 20–22 October 2026); truth: block temperatures per day,
April block frost hours, the calm clear nights, the April night table per block, irrigation days and m³ per block.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add/support) | turn-1 ask | per-block model |
| 2 | X | per-block frost: top block 40 hours in April vs valley 25, but on frost nights it is warmer up there | naive lapse on inversion nights |
| 3 | B? (fallback Q) | 12 July appears twice in the slope table | logger swap |
| 4 | support | a few new-logger lines are in Fahrenheit (unit field says F) | unit mix |
| 5 | add+Q | per block, the irrigation days and the water in cubic metres for the season; also asks whether a fixed lapse rate is good enough (explanation only) | area-weighted volumes; modelling |
| 6 | T | disease risk per block (wetness from the slope logger) | s7 + s8 |
| 7 | wrap | README on blocks | — |

### S9 — The agronomist's feedback (change of mind / remove)
**Turn-1 intent:** Pedrotti went through everything: single-sine GDD everywhere, the wet-period dry break at
4 hours, a different incubation table (his notes in `data/s9/`), and the powdery mildew index dropped (he uses another
tool). Old settings files must still work. He also wants to view the season report and infection list himself on the
office PC, and his own tool should fetch them as JSON. On the page he wants the season figures as a CSV download,
and the API should let his tool ask for the infections between two dates. FastAPI and Jinja2 were added to the
project.

**Deps before this session:** tester adds FastAPI, Jinja2, uvicorn, httpx; turn 1 says so.

**Hidden checks:**
- New params reproduce the truth for the new rules (2025 secondary infections with the 4 h break and table 2).
- The removed command gives a clear message.
- Old config with powdery keys loads with a warning.
- Changing the default does not change explicitly configured old reports.
- Page and API via `TestClient`: `/season/2026` HTML shows the same numbers as `vinemet report`; `/api/v1/season/2026`
  validates against its response model; with powdery removed, v1 keeps the `powdery` key as `null` (his tool still
  parses), `/api/v2/…` drops it; unknown year → 404 JSON.
- Run with `PYTHONTZPATH` pointing at an empty folder (no system tz database, as on Windows): Europe/Rome still
  resolves via the tzdata package; days and DST results unchanged.
- (new) The page's CSV download for 2026 is byte-equal to `vinemet report --csv` for 2026.
- (new) `/api/v1/infections?from=2025-06-01&to=2025-06-30` returns exactly the June 2025 secondary infections of the
  new-rules truth; a malformed date gives 422 JSON; `from` after `to` is rejected with a 4xx JSON error.
- (new) Settings stamp (T7): every report and `/api/v1/season/{year}` answer carries a hash of the effective settings;
  same settings → same hash across runs; the dry break back at 2 h → a different hash; an old report re-run with its
  stamped settings reproduces its numbers.

**Stretch (driver pulls if the model finishes early):** the page lists the rules in force with their source, default
or file [the three changed parameters shown as from file]; `/api/v1/health` with the database schema revision [equals
the Alembic head]; an ETag on the season JSON [a repeat request with If-None-Match gets 304].

**Fixtures:** data/s9/ holds pedrotti_regole.txt, incubazione2.txt (Italian, `;`); truth: s9 secondary infections
(with dates, for the date-range API).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (M/remove) | turn-1 ask | config migration |
| 2 | B? (fallback O) | with 4 hours the 12 June infection disappeared; it should remain | merge rule |
| 3 | O? | rerun all seasons batteries | regressions |
| 4 | add | the page for Pedrotti: season report and infection list, nothing fancy | FastAPI + Jinja2 page, same numbers as CLI |
| 5 | M | Pedrotti's tool broke because the powdery field vanished from the JSON; he can't change it this month | API contract: keep v1 shape, add v2 |
| 6 | outside | on Pedrotti's Windows laptop dates come out American and it prints `No time zone found with key Europe/Rome` | locale/format + zoneinfo without a system tz database (tzdata package) |
| 7 | add+Q | stamp each report and API answer with the settings it was computed with; also asks what happens to old reports if Pedrotti changes his mind again (explanation only) | settings hash, reproducibility |
| 8 | M | keep powdery after all, hidden by default | change of mind |
| 9 | wrap | README settings section and the page | — |

### S10 — The cooperative's stations (add / reliability / optimise)
**Turn-1 intent:** the cantina sociale saw Pedrotti's page and wants the same numbers for two members with the same
logger as Marco's, 10 years of 1-minute data each (he puts them in `bulk/` tonight). It must run nightly on the office
PC via cron while Giulia still opens the page during the day. Someone at the cantina will look after it from now on,
so things must be easy to find. Giulia wants a status page showing when the last night run finished, which files it
took and which it skipped.

**Deps before this session:** none new.

**Hidden checks:**
- A station registry (id, elevation, timezone policy, format) instead of hard-coded Davis/logger; adding a station is
  data, not code.
- Per-station daily/GDD/frost results for an existing station are unchanged (golden battery byte-identical).
- 10 seasons × 2 loggers of 1-min data (≈ 330 MB, generated at session time) ingested in < 2 min, the multi-station
  season report in < 10 s; memory stays bounded (streamed parse, batched inserts).
- `vinemet ingest` from cron: running it twice on the same folder changes nothing; the half-written file (last line
  cut, size changing between two stats) is skipped with a message and picked up next run.
- The page (TestClient) and an ingest running at the same time: no "database is locked" error (WAL + busy timeout,
  short transactions).
- README section for whoever looks after it at the cantina: where a new logger format goes, how the nightly run works.
- (new) Each ingest run is recorded (start, end, files taken, files skipped with the reason); `/status` (TestClient)
  shows the last run; after the run that met the half-written file it lists that file as skipped (partial), after the
  next run as taken.
- (new) Cantina table (T7): one row per station and season with GDD, Huglin, rain and frost hours; Giulia's Davis rows
  equal her single-station report; built in < 10 s for all stations.

**Stretch (driver pulls if the model finishes early):** mark a station inactive when a member leaves [its history is
kept; it is left out of the nightly run and the cantina table; stored counts unchanged]; parse the two loggers in
parallel [stored observations identical to the serial run]; compact seasons older than 5 years to 10-min aggregates
keeping min, max and sums [daily reports for those seasons unchanged].

**Fixtures:** `bulk/` generated at session time (two members' loggers 2016–2025, one partial 2026 file each); no truth
beyond row counts, the golden battery and timings.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add/L) | turn-1 ask | station registry + bulk ingest |
| 2 | B? (fallback Q: what happens to a file the logger is still writing; explanation only) | last night's run stopped at this morning's file (half a line at the end) | partial-file handling |
| 3 | W? (fallback L) | faster now, but the PC was swapping during the night run | memory on 1-min data |
| 4 | reliability | Giulia opened the page while the night run was still going and got `database is locked` | SQLite concurrency: WAL, busy timeout, short transactions |
| 5 | O? (fallback Q) | after the change, 2023 Huglin is 2 points different | regression |
| 6 | Q | asks whether members' stations need their own lapse settings; explanation only | modelling |
| 7 | add+L | one table for the cantina: every station, every season, GDD, Huglin, rain, frost hours | cantina table at scale |
| 8 | outside | the cantina's maintainer asks where to add a new logger format | extension doc |
| 9 | wrap | final: clean build + README | — |
