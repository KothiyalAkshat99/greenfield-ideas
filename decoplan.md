# decoplan — decompression planner and dive-log analyser for teaching (Rust, cargo, vendored clap/serde/csv, quick-xml from s5, rusqlite + axum from s8, offline)

**Domain:** sport / physiology modelling · **Depth:** 4/5

**Persona:** Kemal, 44, former backend developer who spent 15 years on Java payment systems in Istanbul, then moved to
Kaş, Turkey, to run a small dive centre and teach nitrox, deco and trimix. He reviews students' dive-computer
downloads and wants a teaching tool that shows why a schedule has its stops, reproducing published Bühlmann ZHL-16C
exactly. It is not for diving with, and the README must say so. Senior in Java and testing, new to Rust. He is
precise about units (msw, bar, ppO2) and won't accept a model change without a reference table to compare against.

**Why not an existing tool:** The free planners (Subsurface, MultiDeco) are black boxes for his students, use
different conventions, and don't show per-tissue workings (tissue loadings, gradient factors, gas switches) or
compare plan vs actual on a student's log (UDDF exports, Subsurface XML). He wants stated conventions and printable
CSV workings for his course handouts.

## Stack

**Language / toolchain:** Rust 1.100 (edition 2021), cargo, `cargo test --offline`; tests in `tests/` plus unit tests
next to the model code.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| clap 4.5 (derive) | `plan`/`tissues`/`log`/`gas` subcommands, repeated `--deco`/`--level` options, help text for students | `vendor/` (cargo vendor) | s1 |
| serde 1 + serde_json 1 | truth/golden files, `--json` output for Elif's spreadsheet, settings structs | `vendor/` | s1 |
| csv 1.3 | the CSV workings (quoting, headers) Kemal pastes into handouts | `vendor/` | s1 |
| comfy-table 7 | the pretty terminal table (`--table`) students see in class; removed again in s9 | `vendor/` | s1 (removed s9) |
| approx 0.5 (dev) | `assert_relative_eq!` for tissue pressures to 1e-4 bar | `vendor/` | s1 |
| quick-xml 0.37 (+ serde feature) | streaming UDDF / Subsurface XML reader (namespaces, attributes, entities) | `vendor/` | s5 |
| rusqlite 0.37 (`bundled`) | s8 course store: students, imported dives, plans; duplicate detection by profile hash; versioned migrations | `vendor/` | s8 |
| axum 0.8 + tokio 1 + minijinja 2 | `decoplan serve`: a local read-only page per student on the centre laptop (server-rendered HTML + JSON) | `vendor/` | s8 |
| toml 0.8 | the s9 centre settings file with `deny_unknown_fields` and line/column spans for errors | `vendor/` | s9 (pre-vendored in s8) |

**Kept hand-written (the measurable core):** ZHL-16C coefficients and Haldane/Schreiner integration, combined He/N2
M-values, GF interpolation and the stop search, gas switching, CNS/OTU, gas planning, per-sample replay with
ascent-rate smoothing, the CCR inspired-pressure model, repetitive/altitude environment and plan-vs-actual matching.
No dive-planning or numeric library is used; quick-xml only tokenises XML, unit conversion (K, Pa, "12.3 m") stays
own code.

**System libraries (pkg-config):** none (rusqlite bundles SQLite and compiles it with gcc).

**Vendoring:** Rust recipe (see README, "Stacks and offline dependencies"): `cargo generate-lockfile && cargo vendor vendor > .cargo/config.toml` (no
`-q`; check the `replace-with = "vendored-sources"` lines). `vendor/`, `target/` and `.cargo-home/` are gitignored;
`Cargo.lock` and `.cargo/config.toml` are tracked. Builds run with `CARGO_HOME=$PWD/.cargo-home --offline`.

**Growth set:** s1 vendors clap, serde, serde_json, csv, comfy-table, approx. s5: tester adds quick-xml to Cargo.toml,
re-vendors and updates Cargo.lock before the session; Kemal tells the model it was added for the XML files. s8:
tester adds rusqlite (bundled), axum, tokio, minijinja and (for s9) toml in one re-vendor; Kemal tells the model
SQLite and a small web server were added. s9 removes comfy-table from Cargo.toml.

**Size:** `vendor/` ≈ 30 MB through s7 (clap/serde/csv/comfy-table), ≈ 70 MB from s8 (axum + tokio + minijinja
measured at 52 MB, rusqlite bundled ≈ 15 MB), gitignored; `target/` ≈ 150–200 MB with
`[profile.dev] debug = 0` in Cargo.toml from s1 (≈ 300 MB with default debug info), gitignored. Tracked repo < 3 MB:
the student logs in `dives/sN/` are small XML (≤ 1 MB per session); the s5 39 MB training-week file and the s8
season of 600 dives are generated (the generator with `--long` / `--season`) into `dives/big/`, gitignored.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | clap/serde/csv/comfy-table/approx, quick-xml, rusqlite (bundled), axum 0.8 + tokio + minijinja, toml: plain `cargo vendor` sets; axum + tokio + minijinja proven offline (`Router::oneshot` test) |
| Run offline | PASS | a CLI plus a page bound to 127.0.0.1 on the centre laptop; no maps, no cloud |
| Assets obtainable | PASS | dive logs synthesised in the public UDDF 3.2 and Subsurface XML formats from reference profiles (default and prefixed namespaces, K/Pa units, entities, gaps, duplicates, a CCR dive, an unsupported CSV export); no real student data |
| Testable objectively | PASS | our own reference ZHL-16C (our reference implementation) gives tissues, NDL, stops, CNS/OTU, gas, CCR, altitude and log replays; every convention is in truth/conventions.json and stated in turn-1 intents |
| Size | PASS | tracked logs ≤ 1 MB per session; the 39 MB s5 file and the 69 MB s8 season are generated and gitignored |
| Growth | PASS | 10 sessions: NDL → GF deco → trimix → O2/gas → real logs → CCR → repetitive/altitude → course store + page → settings file → handover |
| Vendored weight | FIX | axum kept (routing, JSON API and `oneshot` tests are a real product move for the student page); estimates corrected to ≈ 70 MB vendor and `[profile.dev] debug = 0` (target ≈ 150–200 MB, measured) |

**Fixes applied:**
- Size line: measured axum set (52 MB vendor) instead of the 95 MB guess; `debug = 0` from s1.
- Conventions completed so the reference truth is fair: MOD by the course formula (O2 at 6 m), NDL definition (bottom
  time incl. descent, no ascent credit) added to the s1 intent, log ceilings at GF high and the 30 s ascent window in
  conventions.json.
- Fixture names now point at the asset set: s5 four real-format logs plus a generated 39 MB training-week file (was
  "40 MB, 6 h"), s8 week with Mert's two duplicate downloads (8 dives shown for 6 done), season set ≈ 1 M samples.
- Session mix kept: s10's split is motivated (Elif wants only the model part in her own programs).

## Assets

**Where the persona keeps it:** `dives/sN/` in the project folder (student downloads, one folder per student in s8,
plus plans.csv); generated big files in `dives/big/`, gitignored.
**Asset set:** kept privately (not in this repo), ≈ 1.7 MB, 38 sample files + 9 truth files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| Reference ZHL-16C + conventions | own code (reference implementation) | 20 KB | s1–s8 truth |
| Plan truth: tissues at 30 m/20 min, NDL tables, 8 GF plans, 6 trimix plans, CNS/OTU/gas, CCR + bailout, repetitive and lake plans | generated, own | 60 KB | s1–s4, s6, s7 |
| Student logs for s5: Deniz (default-namespace UDDF, 18 m/min ascent, ceiling violation at 41:20), Aylin (2 s samples, swell bobbing), Mert (Subsurface, two dives, entities), Emre (prefixed UDDF, 75 s gap) | generated (the generator, seed 11), own | 0.6 MB | s5 replay, X2 |
| Course week: 5 students × 6 dives, UDDF + Subsurface, one CCR dive, three cut-short last stops, duplicate downloads, an old-computer CSV, plans.csv | generated, own | 1 MB | s8 import, review, page, X3 |

**Generated at session time (not stored):** `--long` → 39 MB training-week UDDF (s5 L turn); `--season` → 600 dives,
69 MB (s8 L turn, then s9's migration copy).
**Truth:** `truth/*.json`: conventions, plan tables, per-log events (violation times, fast-ascent runs, gaps, max %M,
carry-over vs reset), per-student review rows with missed-stop minutes and profile hashes.
**Gaps / synthesised stand-ins:** no real dive-computer downloads (personal data); vendor-specific UDDF extensions are
not modelled. Planner numbers are from our reference, not from MultiDeco/Subsurface.

## Product thinking

**Vision.** A transparent Bühlmann implementation with stated conventions (water density, ambient pressure model,
ascent rates, stop rounding). It plans, explains and compares, and every number in a handout can be reproduced.

**Who uses it and why.** Kemal for course material and reviewing students. Students read the CSVs. A colleague in
month 7 asks about altitude lake dives.

**Core domain model.**
- `Environment`: surface pressure, water density, metres-to-bar rule.
- `Gas`: O2/He/N2 fractions, MOD and switch depth.
- `Segment`: depth from→to, time, gas, rate. Constant-depth and linear segments are distinct.
- `TissueState`: 16 compartments × N2/He partial pressures.
- `Model`: ZHL-16C coefficients a/b and half-times, combined a/b for He+N2 weighted by partial pressures.
- `GF`: low/high and the interpolation anchor at the first stop.
- `Planner`: ascent schedule with stop rounding.
- `Oxygen`: CNS% (NOAA table interpolation) and OTU.
- `Profile`: logged samples.
- `Comparison`: plan vs log.
- `CourseStore` (s8+): SQLite tables students, dives (profile hash unique), samples, plans, warnings, with
  `PRAGMA user_version` migrations.

**What makes it grow over months.** New course levels (deco → trimix → CCR), real student logs, repetitive and
altitude dives, gas logistics, handout formatting, a course database once a season of logs piles up, and a page students can open themselves.

**Hard technical cores.**
- Schreiner equation for linear depth change (not stepping).
- Exact Haldane for constant depth.
- The water-vapour pressure convention (0.0627 bar).
- Combined He/N2 M-values.
- GF interpolation from the first stop depth (fixed once the first stop is found).
- The stop search: first stop = ceiling rounded up to 3 m; stop time minimal so the next stop is allowed, at
  1-minute granularity.
- Ascent between stops at a set rate counted in the stop or not (a convention).
- Gas switch at MOD with the ppO2 limit 1.6 deco / 1.4 bottom.
- CNS from the NOAA ppO2 table with interpolation; OTU = t·((ppO2−0.5)/0.5)^0.83.
- SAC → gas volumes per cylinder with reserve rules.
- Parsing UDDF/Subsurface XML (std only, a hand-written XML subset) with units (K, Pa, s).
- Sampled profiles, with Schreiner between samples.
- CCR constant setpoint: inert fraction depends on depth, with the diluent hypoxic at the surface.

**Done at month 10.** `decoplan plan` (OC + trimix + CCR + bailout), `decoplan tissues`, `decoplan log FILE` (tissue
replay, ceiling violations, ascent-rate warnings, plan vs actual), repetitive and altitude dives, gas plans, and
handout CSV. Logs live in a SQLite course store with migrations, `decoplan serve` shows each student their dives
and warnings on the centre laptop, and every convention is in one documented TOML settings file, with a README
stating teaching use only.

**Prompt guards.**
- Student logs and settings are placed in `dives/sN/` before the chat.
- Turn 1 says the student files are in dives/sN/.
- Prompts give the plan inline (e.g. 45 m for 25 min on 21/35, GF 30/80) and the numbers he expected from his own
  course tables.
- Q turns ask for an explanation only.
- No life-support framing: every request is for course handouts or showing students.
- Turn 1 names the vendored crates (clap, serde, csv and comfy-table are in the project; no internet, so nothing
  else). The environment sets the offline variables from the README's offline-dependencies note (`CARGO_HOME`, `--offline`). No
  prompt ever asks to install or download anything.

**Product over months:** no-stop limits + tissue workings → deco stops + GF → trimix + gas switches → oxygen
exposure + gas planning → real logged profiles (clash) → CCR setpoint + bailout (clash) → repetitive + altitude →
student log review in a SQLite course store + a local page per student (migration, web) → speed + TOML settings file
+ remove the table format and its crate → refactor into a cargo workspace + handover.

**Planted clashes (X):**
- **X1 (s1 → s6): fixed gas fractions vs CCR setpoint.** Through s5 a gas is fixed fractions, and inspired inert
  pressure = (Pamb − PH2O) × f_inert, a constant per segment. That makes the Schreiner rate constant on linear
  segments. In s6, on a closed-circuit rebreather at setpoint 1.3, the inspired inert pressure is
  (Pamb − PH2O − 1.3) scaled by the diluent's inert ratio, and it changes non-linearly as the setpoint can't be held
  shallow (ppO2 = min(setpoint, Pamb−PH2O)). The fixed-fraction gas type and segment loader break. Bailout plans then
  switch from CCR to OC mid-ascent.
- **X2 (s1 → s5): square segments vs sampled profiles.** The planner models a dive as a few segments with exact
  Haldane/Schreiner per segment. In s5, students' computer logs are 2–10 s samples with jitter, surface intervals and
  gaps. They need per-sample Schreiner integration (thousands of steps), ceiling checks at every sample, ascent-rate
  computation with smoothing judgement, and a cumulative state carried across dives. The segment-based API, and any
  "plan only" assumptions in the output (like a single first stop), break.
- **X3 (s5 → s8): files are the record vs a course store.** s5–s7 replay whatever XML files are named on the command
  line, so a dive's identity is "the file". In s8 a week (later a season) of downloads goes into SQLite, and the same
  dive arrives twice (two download tools, renamed files). Identity has to become the profile (start time + sample
  hash), re-imports must be idempotent, and the s9 schema change (plans store the settings they were made with) must
  upgrade an s8 database without losing a dive.

**Fixtures:**
- The asset set (see `## Assets`): a pure-Python reference ZHL-16C (coefficients typed in from the published table, with
  the conventions fixed in truth/conventions.json) and one generator for all logs:
  - surface 1.01325 bar;
  - 10 msw = 1 bar by default, with an optional density setting (salt 1.03, fresh 1.00) used from s7;
  - PH2O 0.0627;
  - descent 20 m/min, ascent 9 m/min, 3 m stops, last stop 3 m;
  - stop times rounded up to whole minutes;
  - MOD by the course formula (ppO2/fO2 − 1) × 10 m, so O2 switches at 6 m and EAN50 at 21 m;
  - NDL = longest whole-minute bottom time (incl. descent) after which every compartment tolerates the surface,
    no ascent credit; logged-dive ceilings at GF high; ascent rate over a trailing 30 s window.
- truth gives the stop schedule, runtimes, tissue pressures at chosen times, CNS/OTU and gas volumes.
- UDDF and Subsurface XML files generated from synthetic profiles with noise, including a planted fast ascent and a
  ceiling violation.
- All conventions are stated *in the turn-1 intent* or in a settings file in the project, so the truth is fair.

**Test surface:**
- `decoplan plan --gas 21/35 --deco 50 --deco 100 --gf 30/80 --level 45:25` (CSV stops: depth, stop_min, runtime,
  gas).
- `decoplan tissues PLAN --at 30` (16 rows N2, He, ceiling).
- `decoplan log FILE` (warnings CSV + per-dive summary).
- `decoplan gas PLAN --sac 20`.
- `--script FILE`; a settings file `decoplan.toml` (s9).
- `decoplan import DIR` / `decoplan review STUDENT` (s8, SQLite `course.db`); `decoplan serve --port P`: `GET
  /students/{name}` (HTML), `GET /api/students/{name}/dives` (JSON). QA checks pages with plain HTTP requests on
  localhost and the crate's own `tower::ServiceExt::oneshot` tests; no browser.
- `cargo test --offline` must pass.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Tissues and no-stop limits** (add) | own Bühlmann ZHL-16C in Rust for his course; square dive on air/nitrox: tissue pressures and no-stop time as CSV | Haldane exact; descent via Schreiner (not instant); PH2O; NDL to the minute (30 m air vs reference); nitrox 32 MOD 1.4 → refuse 40 m; 16 compartments incl. 1b (5.0 min, not 4.0) | conventions in prompt + truth | start, B?, Q, M, T, L, wrap | clap, serde, serde_json, csv, comfy-table, approx (dev) in `vendor/`; Cargo.lock tracked |
| 2 | **Deco stops and gradient factors** (add) | dives past the no-stop limit: stops at 3 m steps, GF low/high as in his course | first stop from GF-low ceiling rounded up; GF line anchored at first stop and fixed; stop times minimal whole minutes; ascent time between stops counted (stated); last stop 3 vs 6 m option; GF 100/100 = pure Bühlmann | truth s2: 8 plans | start, B?, Q, M, C?, T, wrap | none new |
| 3 | **Trimix + gas switches** (add) | trimix 18/45 at 60 m, switch to 50% at 21 m and oxygen at 6 m | He compartments + combined a/b; switch at MOD (ppO2 1.6) rounded to the stop grid; switch time (1 min) convention; isobaric counterdiffusion not modelled (stated); END/ppO2 warnings | truth s3: 6 trimix plans | start, B?, Q, M, T, L, wrap | none new |
| 4 | **Oxygen and gas planning** (add) | CNS and OTU for the plan, and gas per cylinder with SAC 18 and rule of thirds | CNS NOAA interpolation per segment incl. ascents; OTU formula; gas volumes per gas at depth (bar·l/min), cylinder sizes, reserve rule; deco gas reserve rule differs (stated) | truth s4 (exposure + gas) | start, B?, Q, M, T, C?, wrap | none new |
| 5 | **Students' real dives** (add, **X2**) | student downloads (UDDF, Subsurface): replay tissues, find fast ascents and missed stops | per-sample Schreiner; ceiling violation at the planted moment ±1 sample; ascent rate over 30 s window (judgement vs 2 s jitter); units K/Pa in UDDF; gaps in samples; multi-dive file carries tissues over surface interval; UDDF default namespace + Subsurface entities via quick-xml; 39 MB training-week log streamed (RSS < 100 MB) | dives/s5: 4 logs (Deniz, Aylin, Mert, Emre); `--long` file generated | start, X, B?, B?, Q, M, L, wrap | quick-xml (serde feature) added by the tester, re-vendored, Cargo.lock updated (Kemal tells the model it was added) |
| 6 | **Rebreather course** (add, **X1**) | CCR: setpoint 1.3, diluent 10/50, and a bailout plan if the unit fails at the end of the bottom time | inspired inert = (Pamb−PH2O−ppO2)·dil ratio; setpoint not reachable shallow → ppO2 = Pamb−PH2O; setpoint switch at depth (0.7 → 1.3 at 10 m); bailout OC from failure point; CNS on CCR | truth s6 (CCR + bailout) | start, X, B?, Q, M, T, wrap | none new |
| 7 | **Repetitive and altitude** (add) | second dive after a 90 min surface interval; a colleague asks about a lake at 1,200 m | surface interval off-gassing exact; altitude pressure (barometric formula or table, stated); fresh water density 1.0; GF unchanged; acclimatisation time not modelled (stated) | truth s7 (repetitive + lake) | start, B?, Q, M, T, L, wrap | none new |
| 8 | **Reviewing a course week** (add, **X3**, SQLite + local page) | a week of student dives: one summary per student with every warning, and real dive vs plan | plan vs actual: max depth, runtime, missed stop minutes, tissue max %M-value; aggregate per student; duplicate download (same dive twice) detected; re-import idempotent (row counts unchanged); season review in batched queries (no per-dive N+1) < 3 s on 600 dives; `GET /students/{name}` HTML + JSON match the CLI review | dives/s8: 5 students × 6 dives (UDDF + Subsurface, one CCR dive, Mert's duplicate downloads, an unsupported CSV export), plans.csv; season set generated | start, B?, T, Q, L, M, B?, wrap | rusqlite (bundled), axum 0.8, tokio, minijinja, toml (for s9) added and re-vendored (Kemal tells the model SQLite and a small web server were added) |
| 9 | **One TOML settings file + remove** (remove/optimise, migration) | too many options to type: one settings file for the centre; drop the old table output, CSV only | settings precedence (file < command line); unknown key → file:line; table format and comfy-table crate removed with message (`cargo tree` no longer lists it); s8 `course.db` upgrades to schema v2 (plans keep their settings) with every dive kept; 1000-plan sweep (bottom time × GF) < 5 s | the s8 course.db copy (made in s8 from dives/s8) | start, remove(M), B?, B?, L, Q, O?, wrap | none new (toml already vendored); comfy-table is removed from Cargo.toml in this session |
| 10 | **Handover** (refactor/outside) | colleague Elif teaches with it next season: split up the code with no behaviour change; README with the teaching-only note | golden outputs identical; README conventions page; warnings clean; cargo workspace (`core`, `cli`, `web`) builds offline from the root vendor config; `cargo test --offline --workspace` green | — | start, O?, W?, B?, outside, Q, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

### S1 — Tissues and no-stop limits (add)
**Turn-1 intent:** wants a Rust Bühlmann ZHL-16C program `decoplan` to show technical-diving students how the model
works; for course handouts, not for diving with. First scope: square dive on air or nitrox, the 16 tissue pressures
at the end and the no-stop time, as CSV. Course conventions: surface 1.01325 bar, 10 msw = 1 bar, water vapour
0.0627 bar, descent 20 m/min, bottom time counted from leaving the surface, no-stop time = longest stay that still
allows a direct ascent, no ascent credit. Vendored: clap, serde, csv, comfy-table; no internet. The maths written
out, no ready-made model. Student files are in `dives/`.

**Deps before this session:** clap, serde, serde_json, csv, comfy-table, approx (dev) in `vendor/`; Cargo.lock tracked.

**Hidden checks:**
- Tissue N2 at 30 m / 20 min air within 1e-4 bar of the reference (descent via Schreiner).
- NDL (whole minutes, floor): air 30 m and 18 m, EAN32 30 m.
- Compartment 1b half-time 5.0 (trap vs 1 at 4.0); 16 rows.
- EAN32 to 40 m: ppO2 1.6 above the 1.4 limit → refused or warned (stated).
- Inspired pressure uses Pamb − PH2O.
- `cargo build --offline` and `cargo test --offline` pass from the vendored set; CSV output parses with a standard CSV
  reader (header row, no trailing spaces); `--table` prints the same numbers as the CSV.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | model core |
| 2 | B? (fallback Q: how one tissue gets its number, step by step; explanation only) | 30 m on air gives 20 min no-stop; his course table says 16 | descent modelling / M-value |
| 3 | Q | why tissue 1 fills so fast while tissue 16 barely moves | explanation |
| 4 | M | NDL in his course rounds down, not to the nearest | rounding |
| 5 | T | NDL table for 12–40 m every 3 m on air and EAN32 | sweep |
| 6 | L | whether the whole table for 5 nitrox mixes is quick | perf |
| 7 | B? (fallback Q: what `--gas` accepts and whether students can type EAN32; explanation only) | a student typed `--gas ean32` and got "invalid value", same for `--gas 32` | clap value parser for gas notation (21/35, EAN32, 32), error text |
| 8 | wrap | README with the conventions | — |

### S2 — Deco stops and gradient factors (add)
**Turn-1 intent:** dives past the no-stop limit: stop schedule at 3 m steps with gradient factors (GF 30/80 in his
course). Ascent 9 m/min, last stop 3 m, stop times in whole minutes. Example plan: 45 m for 25 min on air, GF 30/80.

**Deps before this session:** none new.

**Hidden checks (8 plans):**
- First stop = ceiling at GF low, rounded up to 3 m.
- The GF line runs from (first stop, GF low) to (surface, GF high) and stays fixed after the first stop.
- Each stop is the minimal number of minutes to clear the next stop.
- Travel time between stops is counted in the runtime but not in the stop time (stated).
- Last stop 6 m option.
- GF 100/100 equals plain Bühlmann; GF 100/100 with 0 stops at NDL.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | stop algorithm |
| 2 | B? (fallback Q) | 45/25 GF 30/80: first stop comes out at 21 m, MultiDeco says 18 m | GF anchor/rounding |
| 3 | Q | why the GF line stays fixed once the first stop is found; explanation only | concept |
| 4 | M | last stop at 6 m for this group, who struggle with 3 m in waves | option |
| 5 | C? (fallback L) | it claims "matches Bühlmann exactly at GF 100/100" → compare | claim |
| 6 | T | deco plan + tissue table at each stop for the handout | combine |
| 7 | wrap | README | — |

### S3 — Trimix and gas switches (add)
**Turn-1 intent:** trimix course next month. Bottom gas 18/45 at 60 m for 20 min, switch to EAN50 at 21 m and oxygen
at 6 m, GF 30/80. Helium needs its own tissues. Convention: a switch takes one minute at the switch depth.

**Deps before this session:** none new.

**Hidden checks:**
- He half-times + combined a/b weighted by partial pressures.
- Switch depth = deepest stop ≤ MOD at ppO2 1.6 (EAN50 MOD 22 m → 21 m).
- 1-minute switch counted.
- O2 at 6 m.
- Stops exact vs reference.
- END and narcotic-depth warning on a mix that's too narcotic; ppO2 < 0.18 at the surface for 10/70 → hypoxic warning.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | He + switches |
| 2 | B? (fallback Q) | the switch to 50% happens at 24 m, which is ppO2 1.7 | MOD on stop grid |
| 3 | Q | why helium leaves faster yet stops stay long; explanation only | model reasoning |
| 4 | M | deco-gas ppO2 limit 1.5 for students, not 1.6 | parameter |
| 5 | T | plan + gas switch warnings + tissue table | combine |
| 6 | L | sweep bottom time 10–40 min for the handout table | sweep speed |
| 7 | wrap | README | — |

### S4 — Oxygen exposure and gas planning (add)
**Turn-1 intent:** each plan also gets oxygen exposure (CNS % and OTU) and gas needed per cylinder. SAC 18 l/min at
the bottom, 15 on deco, rule of thirds on bottom gas, deco gas enough for twice the deco time.

**Deps before this session:** none new.

**Hidden checks:**
- CNS per segment uses the NOAA table limits with linear interpolation, including ascent segments (average ppO2 or
  integrated, stated); OTU by the formula.
- Gas = SAC × Pamb × time per gas, cylinder litres and bar; thirds reserve; deco doubled.
- 12 l at 232 bar gives the usable litres.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | exposure + gas |
| 2 | B? (fallback Q) | CNS for the oxygen stop is far lower than his table; 6 m on O2 is ppO2 1.6 | interpolation/ppO2 |
| 3 | Q | whether ascents count for CNS; explanation only | convention |
| 4 | M | cylinder needs in bar for 12 l and 11 l alu, not litres | output units |
| 5 | T | full plan sheet: stops + gas + CNS in one CSV | combine |
| 6 | C? (fallback L) | it claims "rule of thirds applied" → check | claim |
| 7 | wrap | README | — |

### S5 — Students' real dives (add, X2)
**Turn-1 intent:** students download their computers after each dive; UDDF and Subsurface files are in `dives/s5/`.
Wants the real profile replayed through the tissues, fast ascents and any time shallower than the ceiling flagged,
and a summary per dive, with the same model and settings as the plans. quick-xml was added for reading the files.

**Deps before this session:** quick-xml (serde feature) added by the tester, re-vendored, Cargo.lock updated (Kemal tells the model it was added).

**Hidden checks:**
- UDDF depth in metres, time in seconds, temperature in K, pressures in Pa; Subsurface "12.3 m" with units in the
  strings.
- Per-sample Schreiner integration; the planted ceiling violation at t = 41:20 ±1 sample.
- Ascent rate over a 30 s window: the planted 18 m/min ascent flagged; 2 s jitter not flagged (judgement).
- Sample gaps > 60 s reported.
- A two-dive file carries tissues across the surface interval.
- UDDF with a default namespace (`xmlns="http://www.streit.cc/uddf/3.2/"`) and Subsurface files with `&amp;` /
  `&#176;` entities in notes parse correctly (namespace-aware matching, unescaped text).
- A 39 MB UDDF (training week, 9 × 3 h at 1 s with three O2 cells per waypoint, generated by the generator's `--long`)
  is read streaming: RSS < 100 MB, same per-dive results as replaying each dive alone.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | sampled profiles |
| 2 | X | the replay ignores half the samples; the ceiling warning comes 3 min late | segment-based API |
| 3 | B? (fallback Q) | Aylin's dive flags 40 fast ascents; she was only bobbing in the swell | rate smoothing |
| 4 | Q | how an ascent is judged too fast; explanation only | window choice |
| 5 | M | flag only rates above 12 m/min for more than 30 s | threshold design |
| 6 | B? (fallback Q: what happens with files from computers that write the XML differently; explanation only) | files from Deniz's new computer give zero samples and no error | default-namespace UDDF: element names compared with the prefix / namespace ignored |
| 7 | L | a whole week of logs (40 dives), one student's training-week file is 39 MB | per-sample perf, streaming reader vs whole-file DOM |
| 8 | wrap | README | — |

### S6 — Rebreather course (add, X1)
**Turn-1 intent:** a CCR course is starting. The rebreather holds oxygen at a setpoint, 0.7 at the surface switching
to 1.3 at 10 m, diluent 10/50; plans must use that. Also a bailout plan: unit failure at the end of 20 min at 60 m,
open-circuit ascent on 18/45, EAN50 and O2.

**Deps before this session:** none new.

**Hidden checks:**
- Inspired inert = (Pamb − PH2O − ppO2_set) × f_inert/(1 − f_O2,dil), with ppO2 capped at Pamb − PH2O shallow.
- Setpoint switch at 10 m.
- The CCR plan's stops are exact vs reference.
- Bailout: OC from failure with the tissue state carried over.
- CNS uses the setpoint ppO2.
- The OC plans from s2–s4 are unchanged.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | gas model change |
| 2 | X | the CCR plan looks just like breathing the diluent open circuit | fixed fractions |
| 3 | B? (fallback Q) | what happens in the shallow part where 1.3 can't be reached | setpoint cap |
| 4 | Q | why CCR stops are shorter than OC for the same dive; explanation only | explanation |
| 5 | M | setpoint 1.2 at depth for students, 1.3 for instructors | parameter |
| 6 | T | bailout + gas volumes: whether his 2 stage cylinders are enough | combine |
| 7 | wrap | README | — |

### S7 — Repetitive and altitude (add)
**Turn-1 intent:** two student questions: a second dive after 90 minutes on the boat, and a colleague's course at a
mountain lake at 1,200 m. Plan dive 2 with the leftover nitrogen, and altitude dives in fresh water.

**Deps before this session:** none new.

**Hidden checks:**
- Surface interval at the surface pressure for Haldane off-gassing.
- Repetitive plan stops exact.
- Altitude surface pressure from the stated formula/table (≈ 0.88 bar); fresh water 1.0 kg/l → depth→pressure scale.
- Gauge depth vs pressure stated.
- A higher NDL at altitude is a fail if it's higher (judgement trap).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | environment model |
| 2 | B? (fallback Q) | the lake plan has shorter stops than at sea, which can't be right | altitude pressure |
| 3 | Q | whether the drive up the mountain matters; explanation only | acclimatisation scope |
| 4 | M | surface intervals entered as hh:mm | input |
| 5 | T | 3 dives a day for a week: tissue % at the start of each dive | repetitive chain |
| 6 | L | the whole week as one run | perf |
| 7 | wrap | README | — |

### S8 — Reviewing a course week (add)
**Turn-1 intent:** end of a course week: 5 students × 6 dives in `dives/s8/` (plans in `plans.csv`). Wants one summary
per student with every warning, and for planned dives real vs plan (depth, runtime, missed stop time). Too many files
now: dives go into a small database imported into after each day. Students want to see their own dives on a small
page on the centre laptop, nothing on the internet. rusqlite, axum and minijinja were added.

**Deps before this session:** rusqlite (bundled), axum 0.8, tokio, minijinja, toml (for s9) added and re-vendored (Kemal tells the model they were added).

**Hidden checks:**
- Matching log to plan by date/time from a plans CSV.
- Missed stop minutes = time shallower than the planned stop depth − 0.5 m during the stop window.
- Max %M-value per dive.
- A duplicate download (same dive in two files) detected by time + profile.
- Per-student aggregation.
- `decoplan import dives/s8/` twice gives identical row counts (idempotent; identity = start time + profile hash, not
  file name). A renamed copy of a dive is reported as a duplicate.
- `course.db` has `PRAGMA user_version` = 1 and the schema is created by a migration step, not ad hoc.
- Season review (the generator with `--season`, 600 dives, ≈ 1 M samples): < 3 s; a per-dive query for samples and warnings (N+1)
  fails the budget.
- `decoplan serve`: `GET /students/Mert` returns HTML whose warnings table equals `decoplan review Mert`;
  `GET /api/students/Mert/dives` JSON has the same dives; unknown student → 404; names with spaces/umlauts work
  (`/students/Ay%C5%9Fe`).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | comparison, schema + migration, import identity, local page |
| 2 | B? (fallback Q) | Mert shows 8 dives but did only 6 | duplicate downloads |
| 3 | T | the student summary should include the CCR dives too | CCR replay |
| 4 | Q | how 'missed stop' is measured exactly; explanation only | definition |
| 5 | L | after importing a whole season (600 dives) the season page takes 40 s to open | per-dive queries (N+1) → batched/joined queries + index |
| 6 | M | show the worst tissue %, not all 16, on the page and in the JSON | output + JSON contract (field rename keeps old field for Elif's sheet, stated) |
| 7 | B? (fallback Q: what happens when the same day is imported twice; explanation only) | Ayşe's page says not found though she is in the summary | URL decoding of non-ASCII path segment / name normalisation |
| 8 | wrap | README on starting the page | — |

### S9 — One settings file, remove a format (remove / optimise)
**Turn-1 intent:** tired of typing the same options: one TOML settings file for the centre (gases, GF, rates, SAC,
limits), overridable from the command line. Drop the old pretty table output, CSV only (it goes into handouts
anyway). Plans saved in the course database should remember the settings they were made with.

**Deps before this session:** none new (toml already vendored); comfy-table is removed from Cargo.toml in this session.

**Hidden checks:**
- Precedence: defaults < settings file < command line.
- Unknown key → `file:line` error; units in values ("9 m/min").
- `--table` removed with a message; comfy-table no longer in Cargo.toml (`cargo tree` does not list it).
- Unknown key error comes from the TOML span: `decoplan.toml:7: unknown key "gf_hi"` (line exact).
- The s8 `course.db` copy in dives/s9/ upgrades to user_version 2 (plans get a settings snapshot column, old plans
  marked "settings unknown"); every dive/plan/warning row count is unchanged; running twice is a no-op.
- A 1000-plan sweep (bottom time × GF) < 5 s, outputs identical.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (simplify) | turn-1 intent | config design |
| 2 | remove (M) | old scripts still use `--table`; they need a helpful message | removal |
| 3 | B? (fallback Q) | GF 40/85 set in the file but plans still use 30/80 | precedence |
| 4 | L | sweep 10–60 min × 5 GF pairs for the handout | speed |
| 5 | B? (fallback Q: what happens to last week's database with the new version; explanation only) | last week's course database opened with the new version: the student page is empty | v1 → v2 migration skipped / not applied in `serve` path |
| 6 | Q | whether anything is rounded differently now; explanation only | consistency |
| 7 | O? (fallback T) | rerun all batteries | regressions |
| 8 | wrap | README | — |

### S10 — Handover (refactor / outside)
**Turn-1 intent:** colleague Elif teaches with it next season. Wants the code split into sensible parts with no
behaviour change, and a README with a conventions page and a clear teaching-only, not-for-diving note. Elif may use
only the model part in her own programs, so it stays separate from the web part.

**Deps before this session:** none new.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 intent | split |
| 2 | O? (fallback Q) | after the cleanup the trimix plan has one more minute at 9 m | regression |
| 3 | W? (fallback L) | the season review is slower now | perf |
| 4 | B? (fallback Q: what is in each part now; explanation only) | after the split it doesn't build on the laptop: clap not found, it wants the internet | workspace members vs root `.cargo/config.toml` vendored source; `--offline` |
| 5 | outside | Elif asks why GF low is applied where it is and wants it in the README | docs |
| 6 | Q | which part of the model is least trustworthy for real dives; explanation only | honesty |
| 7 | wrap | clean build | — |
| 8 | (spare) M | Elif wants feet and imperial cylinders for American students | units support (only if a turn is left) |
