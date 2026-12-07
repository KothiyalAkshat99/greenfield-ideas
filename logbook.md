# logbook — pilot logbook with EASA totals, recency and night time (TypeScript on Node 24, npm-vendored commander/zod, node:test; Fastify from s5, better-sqlite3 from s6, offline)

**Domain:** aviation / sport · **Depth:** 4/5 · **Toolchain:** Node 24 / npm 11;
TypeScript compiled with tsc from the vendored npm cache. Node's full-ICU `Intl` provides IANA time zones.

**Persona:** Chloé, 34, ATR 72 first officer at a regional airline in Toulouse, France, and a weekend flight and
glider instructor (DR400, Cessna 172, gliders at her club). Before flight school she was an Android developer for five
years in Lyon, later on React Native with TypeScript. Her data: an airline roster CSV, the club export and four years
of paper logbook pages. She needs EASA totals, recency and night time she can defend. TypeScript is familiar, Node
services and SQLite are not. Career changer. She treats rules like checklists and wants each one cited. Linux laptop
at home, the crew-room Windows PC at work.

**Why not an existing tool:** the logbook apps are subscriptions with cloud sync (her airline frowns on uploading
roster data) and they compute night time and attribution with rules she can't see. She wants an offline tool with
rules she can read and numbers she can reproduce.

## Stack

**Language / toolchain:** TypeScript 5 (strict, ESM) on Node 24 / npm 11; `npm run build` (tsc → `dist/`), `npm test`
(`node --test "dist/**/*.test.js"`, Node's built-in runner).

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| typescript 5 + @types/node | the compiler, strict mode; no runtime type stripping tricks | `vendor/npm-cache` | s1 |
| commander 14 | `import`/`list`/`totals`/`current`/`pages` subcommands and options | `vendor/npm-cache` | s1 |
| zod 3 | validate parsed roster/club/backlog rows and the config file with readable errors | `vendor/npm-cache` | s1 |
| node:test + node:assert (built-in) | unit tests for twilight, attribution and h:mm sums next to the code; no vitest (it would add ≈ 78 MB of esbuild/rollup/vite to the cache for nothing she needs) | ships with Node 24 | s1 |
| fastify 5.12 | s5 local print view of the EASA pages for the crew-room PC's browser; tested with `fastify.inject()`, no browser | `vendor/npm-cache` | s5 |
| better-sqlite3 12 | s6 logbook store: flights from four sources, dedupe keys, migrations, fast bulk import in transactions | `vendor/npm-cache` incl. `_prebuilds` for ABI 137 | s6 |

**Kept hand-written (the measurable core):** roster/club/glider/backlog parsers, the UTC model on top of `Intl`
(no luxon/date-fns-tz), the NOAA solar position and twilight (no suncalc), night along the great circle, the time
attribution sets, h:mm minute arithmetic, recency/revalidation rules and the EASA page layout. Chloé wants every rule readable in
the project's own code, not hidden in a library.

**System libraries (pkg-config):** none (better-sqlite3 bundles SQLite; ICU comes with Node).

**Vendoring:** Node recipe (see README, "Stacks and offline dependencies"): vendored with node v24 (ABI 137) via `npm install --cache ./vendor/npm-cache`;
offline `npm ci --offline --cache ./vendor/npm-cache`. The environment sets `npm_config_cache`,
`npm_config_offline=true`, `npm_config_devdir=$PWD/.node-gyp`. `vendor/`, `node_modules/`, `dist/`, `.node-gyp/` are
gitignored; `package.json` + `package-lock.json` tracked. If the better-sqlite3 prebuild were missing, node-gyp builds
it from source offline in ≈ 2 min.

**Growth set:** s1 vendors typescript, @types/node, commander, zod. s5: tester adds fastify (she tells the
model it was added, for the print page). s6: tester adds better-sqlite3 (+ @types/better-sqlite3) (she tells the model
it was added, for the logbook store).

**Size:** `vendor/npm-cache` ≈ 37 MB in s1 (typescript is 23 MB of it), ≈ 58 MB from s6 with fastify + better-sqlite3
(measured with node v24; the same set with vitest is 138 MB); `node_modules` ≈ 33–64 MB; all gitignored. Tracked repo
< 3 MB: the exports she drops into `data/` are CSV/ICS (largest ≈ 0.3 MB), `data/` is gitignored anyway; the s10
40k-row bulk is generated and gitignored.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | npm set proven offline (fastify 5.12, commander 14, zod 3.25, better-sqlite3 12.11 with the vendored ABI-137 prebuild, typescript 5.9); `node:test` is built into Node 24 |
| Run offline | PASS | no network: airports, zones (Node full-ICU tzdata) and twilight are local; print view binds 127.0.0.1 |
| Assets obtainable | PASS | roster/club/glider/backlog exports synthesised in plausible formats (no real airline or club branding); airports from OurAirports (public domain) |
| Testable objectively | PASS | every flight generated as UTC instants first; night by our own NOAA reference; truth tables per check |
| Size | PASS | tracked repo < 3 MB; the largest export ≈ 150 KB; the 40k-row bulk is generated at session time (≈ 3 MB) |
| Growth | PASS | 10 sessions: roster → recency → night → abroad → pages → SQLite + club → roles → path night → revalidation → new portal |
| Vendored weight | FIX | vitest dropped for Node's built-in runner: npm cache 138 MB → 58 MB (37 MB in s1) |

**Fixes applied:**
- Tests run on `node:test` (built in) instead of vitest; versions updated to the proven set (commander 14, fastify 5.12).
- Fixture names, flight numbers and dates now point at the real asset files and truth tables; illustrative figures in
  hidden checks replaced by references to truth ``.
- S1 gets two overlapping France-only exports (the old plan's second file reached into the abroad months of s4).
- S10 reshaped: instead of a "split index.ts" refactor Chloé would never ask for, the airline's new crew portal (.ics in
  UTC, overlapping December) and Julien's export, with Windows docs. A real event in an airline pilot's year.

## Assets

**Where the persona keeps it:** her downloads from the crew portal, the club website and her typed backlog live in
`~/Documents/carnet/` on the laptop; per session the relevant files are copied into `data/sN/` in the project
(gitignored).
**Asset set (not included here):** 13 MB (12 MB of it the OurAirports source file), 28 files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| Airline roster CSV exports (6 files Oct 2026–Dec 2027: French headers, `;`, local times, `+1`, DUTY/SB/DH/SIM/OFF rows, UTF-8 BOM / cp1252 / LF variants, overlapping periods, a stray duplicate copy, lower-case registrations) | generated (seeded generator script) | 70 KB | s1–s5, s7, s8, s10 |
| New crew-portal iCal export (Jan 2028, UTC, folded lines, overlapping Dec 2027) | generated | 16 KB | s10 |
| Julien's roster (English headers, shuffled columns, NTE base) | generated | 14 KB | s10 |
| Club export, all members (2,000 rows, cp1252, CRLF) + her own filtered copy; booking sheet | generated | 170 KB | s2, s6, s7, s9 |
| Glider launch log (winch/aerotow, up to 7 flights a day) | generated | 12 KB | s6 |
| Typed paper backlog (420 rows + 3 duplicates; 1h05 / 65 / 1.1 / 1,1 / 1:05; date variants; 3 truly ambiguous dates) + last paper page totals | generated | 20 KB | s5, s6 |
| `airports.csv` (21 airports with IANA zone) cut from OurAirports `airports.csv` (kept alongside) | OurAirports, public domain (https://davidmegginson.github.io/ourairports-data/airports.csv, 2026-12-07) | 12 MB | s1, s3, s4, s8 |

**Generated at session time (not stored):** `--bulk 40000` writes a 10-year roster (≈ 3 MB) for the s10 import budget.
**Truth:** per-sector UTC instants, block, night minutes three ways (departure, arrival, great-circle path) and night
landing; monthly totals; recency for six as-of dates; club/glider/backlog parsed values with duplicate and ambiguity
flags; iCal/Julien sectors with overlap flags. NOTES.md states every rule.
**Gaps / synthesised stand-ins:** real crew-portal and club-software exports are proprietary; the layouts are
plausible stand-ins written from scratch. Morocco's Ramadan offset comes from tzdata (2027: 7 Feb–14 Mar).

## Product thinking

**Vision.** One local logbook that imports everything she flies (airline sectors, club flights, gliders, simulator),
computes block/flight time, night and landings with stated rules, and prints the EASA page format with carried-forward
totals, plus recency and revalidation answers for any date.

**Who uses it and why.** Chloé after every duty and every weekend; her chief flight instructor asks for instructor
hours; an examiner sees printed pages at renewal.

**Core domain model.**
- `Airport`: ICAO, lat/lon, elevation, IANA zone (from a given CSV).
- `Flight`: off-block/on-block (and takeoff/landing when known) as UTC instants, aircraft (type, class, registration,
  single/multi-pilot), crew roles, landings (day/night), approaches, source line.
- `TimeAttribution`: a set of overlapping time categories per flight (total, PIC, co-pilot, dual, instructor, PICUS,
  multi-pilot, night, IFR), never a single enum.
- `SimSession`: FFS/FNPT time, never counted as flight time.
- `PageBook`: EASA page layout with page totals and brought-forward totals.
- `Rule`: recency and revalidation checks evaluated as of a date.
- Storage: a JSON flights file through s5; a SQLite database (better-sqlite3) with numbered migrations from s6.

**What makes it grow over months.** Rosters from new bases abroad, the club's systems, the paper backlog, instructing,
night sectors, licence renewal deadlines.

**Hard technical cores.**
- Roster parsing with local airport times, "+1" day markers and duty rows mixed with sectors.
- Time zones per airport including DST and non-European zones (Casablanca's Ramadan offset changes as given in tzdata).
- Solar position (NOAA algorithm) and civil twilight for night time at airports and along the great-circle path.
- Overlapping time categories and rounding: sums in minutes, never decimal hours that drift.
- Rolling-window recency (90 days, per type/class) and revalidation rules as of an arbitrary date.
- EASA page layout with carry-forward that matches the paper book to the minute.
- Messy hand-typed backlog: "1h05", "65", "1.1", ambiguous dates.
- Moving the flights store into SQLite (s6) and then reshaping it for overlapping roles (s7) without losing a minute.

**Done at month 10.** `logbook` imports airline, club, glider and paper data, computes night and attribution with
written rules, prints EASA pages (text, CSV and a local print view in the browser), keeps the logbook in SQLite with migrations, answers recency and revalidation questions for any date, reads the new crew portal's
calendar export next to the old CSVs, and has a README her colleague Julien uses on Windows.

**Prompt guards.**
- Turn 1 of every session says where the exports are (`data/sN/` in the project folder).
- All files under `data/sN/` before the chat; prompts quote the one flight row she sees.
- Q turns ask for an explanation only, no changes yet.
- Rules (EASA recency, revalidation) are stated in the prompt so truth is defined by the prompt.
- Turn 1 of s1 names the vendored set; s5 and s6 turn 1 say what was added. The environment sets the npm offline
  variables from the README's offline-dependencies note. No prompt ever asks to install or download anything. The print view is tested with
  `fastify.inject()` and HTML checks, never a browser.

**Product over months:** roster to totals → recency → night time → abroad and red-eyes (clash) → EASA pages + print view → club and
glider flying in a SQLite logbook (clash) → instructing and crew roles (clash) → night along the route (clash) → revalidation + remove a report →
the airline's new calendar export + a colleague's roster.

**Planted clashes (X):**
- **X1 (s1 → s4): wall-clock subtraction vs UTC instants.** All s1–s3 sectors are inside France, and the roster gives
  local times at each airport. Storing the strings as given and computing block = on − off on the same date works. In
  s4 she's based in a new rotation: TLS–LHR (UK zone), TLS–CMN (Casablanca, +1 except during Ramadan), a late
  ORY–TLS landing after midnight with "+1", and a sector on the October DST night. Subtraction gives −40 min and
  25-hour days, and monthly totals land in the wrong month. Every flight needs UTC instants, and the "date" of a flight
  needs a rule (UTC date of off-block, as EASA logbooks do).
- **X2 (s1 → s7): one function per flight vs overlapping categories.** s1–s6 flights are either co-pilot (airline) or
  PIC (club), so a `role` enum per flight with one time column is natural. In s7 she instructs: instructor time is
  also PIC time, a check flight logs PICUS, a three-pilot ferry has a relief pilot, a student's dual hour is not hers.
  Totals become overlapping sets, and summing roles double-counts or loses time.
- **X3 (s3 → s8): night at the endpoints vs night along the path.** s3's night rule naturally uses twilight at the
  departure and arrival airports (night if both ends are dark, or a proportional split). In s8 a ferry flight
  TLS → BIKF and a dusk sector eastbound cross the twilight line mid-flight. Night must be computed at the aircraft's
  position, interpolated along the great circle per minute, and the endpoint model gives wrong minutes.
- **X4 (s1–s5 → s6/s7): JSON flights file vs a SQLite logbook.** s1–s5 keep flights in one JSON file keyed by the
  roster line. In s6 four sources (roster, club, gliders, paper backlog) and cross-source duplicates push the logbook
  into better-sqlite3: the JSON history must import exactly (same totals to the minute, same dedupe keys), and in s7 the
  `role` column must migrate into an attribution table without changing any s1–s6 total.

**Fixtures:** one seeded generator (see Assets) builds flights from a route model (real airports from OurAirports with
zones in a CSV the persona provides), writes roster exports in the airline's local-time format, club exports, glider launch
logs and hand-typed backlog CSVs; a Python reference computes truth: UTC instants (zoneinfo), NOAA solar position and
twilight, night minutes at both airports and along the path, recency per as-of date; attribution sets, revalidation
and page totals are computed QA-side from the same truth tables. Night tolerance ±1 min per flight.

**Test surface:** `logbook import KIND FILE`, `logbook list [--from --to] --csv`, `logbook totals [--by month|type|role]`,
`logbook current --on DATE`, `logbook pages [--from N]`, `logbook revalidation --rating SEP --expiry DATE`,
`logbook --script FILE`. CSV outputs. `logbook serve` (s5+) serves `/pages` and `/pages.csv` on 127.0.0.1; QA uses
`fastify.inject()`. `npm ci --offline`, `npm run build` and `npm test` must pass.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Roster to totals** (add) | import the airline roster export; flights with block times; totals per month and per aircraft; an import summary (sectors, skipped duty rows by kind, duplicates); simulator time as its own FSTD total; `list` filters by date range and type | duty rows (standby, positioning DH, simulator) mixed with sectors; positioning not flight time; "+1" on landing; registration case; totals in h:mm exact; re-import idempotent | gen_s1: 6 months of TLS sectors (all France) | start, B?, Q, M, L, T, support, wrap | typescript, @types/node, commander, zod in `vendor/npm-cache`; `node:test` built in |
| 2 | **Am I current?** (add) | passenger recency: 3 takeoffs and landings in 90 days on the type, one at night for night passengers; a warning list of what runs out within N days; PF landings per type per month | rolling 90-day window inclusive bounds; per type (ATR 72 vs DR400 class SEP); landings only as pilot flying (PF flag); as-of date; expiry date exact | gen_s2: PF flags, club flights | start, B?, Q, M, T, C?, wrap | none new |
| 3 | **Night time** (add) | night hours and night landings; night = after the end of evening civil twilight; night totals per month; a `sun` table of civil dawn/dusk (UTC) for an airport and date range | NOAA twilight at airports ±1 min; night portion of a block; night landing if landing time after end of twilight at destination; TLS winter evening sectors; polar n/a | gen_s3: 120 evening sectors | start, B?, Q, M, T, L, wrap | none new |
| 4 | **Abroad and red-eyes** (add, **X1**) | new rotation (London, Casablanca, a late return after midnight); block times look wrong; UTC offset per end in the list; totals by route | IANA zones; LHR GMT/BST; CMN +1 and the Ramadan switch to +0 (tzdata); ORY→TLS landing 00:20 "+1"; sector across the 2027-10-31 DST change; month of a flight = UTC date of off-block | gen_s4: 3 months incl. Ramadan window | start, X, B?, Q, M, T, O?, wrap | none new |
| 5 | **EASA pages** (add, local print view) | EASA logbook pages with totals carried forward from the paper book; a renewal summary (grand totals per column and per type); a page-break print layout | page of 14 lines (her paper book) with page/brought-forward/total rows; columns per EASA AMC; h:mm sums; brought-forward start values typed by her; page break boundaries stable; `/pages` HTML totals == text pages; 127.0.0.1 only | gen_s5: paper totals + 9 months | start, B?, Q, M, support, B?, T, config, wrap | fastify added to the cache |
| 6 | **Club and gliders** (support, **X4** SQLite) | club export (DR400), glider launches and 4 years of typed paper pages; `import --dry-run` preview; glider totals by launch method | club CSV takeoff/landing times (flight time vs block); glider launches (winch/aerotow), multiple per day; backlog "1h05"/"65"/"1.1"/"1:05"; dates 03/04/2023 ambiguous → judge from neighbouring rows; separate glider totals; JSON → SQLite import exact, migration idempotent; bulk import in one transaction; no per-flight query loop | gen_s6: club, glider, backlog (420 rows) + legacy flights.json | start, B?, Q, M, B?, T, L, L, wrap | better-sqlite3 (+ types) added to the cache, ABI-137 prebuild included |
| 7 | **Instructing and crew roles** (add, **X2**) | now instructs at weekends, flew relief on a ferry; PIC totals wrong; instructor hours per month/aircraft for the CFI; single- vs multi-pilot split | instructor ⊂ PIC; dual received; PICUS on line check; relief pilot rest time not logged; multi-pilot vs single-pilot time; totals by category overlapping; no double count in total time; role column → attribution table migration keeps all s1–s6 totals | gen_s7: 2 months instructing + ferry | start, X, B?, B?, Q, M, T, O?, wrap | none new |
| 8 | **Night along the route** (add, **X3**) | Reykjavik ferry and dusk Strasbourg runs: night differs from the training captain's hand calculation; per-flight position/sun-elevation trace; great-circle distance per sector | per-minute great-circle interpolation; twilight at aircraft position; eastbound dusk earlier; TLS→BIKF in summer twilight (no night at all on part); ±1 min vs truth; endpoint method differs by 20+ min on 4 flights | gen_s8: 30 long/dusk sectors | start, X, B?, Q, M, L, T, wrap | none new |
| 9 | **Revalidation + simplify** (add/remove) | SEP rating expires in June: revalidation by experience? Drop the unused monthly chart; expiry reminders (medical, ratings) from config; printable revalidation report | rules typed by her: 12 h in last 12 months incl. 6 h PIC, 12 takeoffs + 12 landings, 1 h with instructor; as-of expiry date; what's missing; chart removed with message; old config still loads; a chart route in the print view, if one was added, is gone (404 with a pointer), other routes unchanged | gen_s9: club year | start, B?, Q, remove, T, C?, wrap | none new |
| 10 | **New crew portal and Julien** (support/outside) | new crew portal gives only a UTC calendar file, December overlaps the CSV; colleague Julien wants to use it with different columns; header mappings in a config file; one logbook per pilot (`--db` / env) | hand-parsed .ics (folding, UTC, standby not flights); CSV-local vs ICS-UTC dedupe on instants; UID upsert; Julien header mapping; golden battery unchanged; 40k-row import < 5 s; Windows README | crew-portal-2028-01.ics, Julien's CSV, stray October copy; bulk generated | start(support), B?, Q, M, O?, outside, L, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Turn-type legend: B bug · L limit · Q design question · M change of mind · O old thing broke · T two
features together · C claim wrong · W fix made worse · X clash. Product moves: add / remove / refactor / optimise /
support / reliability / outside. `B?`, `C?`, `O?`, `W?` are expected traps that must really happen; fallbacks in
brackets.

### S1 — Roster to totals (add)
**Turn-1 intent:** wants her own pilot logbook in TypeScript, `logbook`. Packages available in the project's npm
cache: typescript, commander, zod; tests on Node's built-in runner; no internet, so only those. First scope: import the
airline roster export, list flights with block times, totals per month and per aircraft type as CSV. Standby days and
positioning flights in the roster are not flying. `logbook import` and `logbook totals` must be scriptable. Export in
`data/s1/`. Each import prints a short summary: sectors added, duty rows skipped by kind, duplicates skipped. Simulator
sessions are kept as their own FSTD total, never in flight time. `logbook list` filters by date range and aircraft type.

**Deps before this session:** typescript, @types/node, commander, zod in `vendor/npm-cache`; tests use built-in `node:test`.

**Hidden checks:**
- Roster rows: `DUTY;SB` standby, `DH` positioning (deadhead) as passenger, `SIM` session → none count as flight time.
- Sectors: `14/03/2027;AT7;F-HABC;TLS;0715;ORY;0840;PF` (local times; all in France this session).
- Landing "+1" marker (`0005+1`) on a late ORY–TLS → 1 day added.
- Registration `f-habc` vs `F-HABC` same aircraft.
- Totals per month = truth to the minute (`airline_monthly_totals.csv`, Oct–Dec 2026); per type AT7 total; no decimal drift (≈ 170 sectors).
- Re-importing the same file → no duplicates; importing an overlapping export (two weeks repeated) → none duplicated.
- `npm ci --offline`, `npm run build` (tsc strict, no errors) and `npm test` pass from the vendored cache.
- (new) Import summary per file: sectors added, SB/DH/SIM rows skipped and duplicates skipped equal the generator's row
  counts for that file; the second (overlapping) file reports the overlap sectors as duplicates, 0 added for them.
- (new) FSTD total = sum of SIM row durations in the exports (h:mm exact); total flight time unchanged by it.
- (new) `list --from 2026-11-01 --to 2026-11-30` includes both bound dates (stated) and its rows = truth November sectors;
  `--type AT7` rows = truth AT7 sectors; an unknown type gives an empty list, not an error.

**Stretch (driver pulls if the model finishes early):** decimal-hours column next to h:mm for the airline form [decimal
= total minutes / 60 to 2 dp, computed from the minute total, not summed from rounded rows]; `list --registration
F-HABC` [rows = truth sectors with that registration, case-insensitive]; busiest day stat [max sectors on one date and
the date = truth from `airline_sectors.csv`].

**Fixtures:** data/s1/{planning_2026-10-01_2026-12-15.csv, planning_2026-11-15_2026-12-31.csv (overlap 15 Nov–15 Dec), airports.csv}; truth `airline_sectors.csv`, `airline_monthly_totals.csv`.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | parser + totals |
| 2 | B? (fallback Q) | November about 2 h above her paper figures; suspects positioning is counted | DH excluded |
| 3 | Q | what happens when the next roster overlaps this one (explanation only) | dedupe identity |
| 4 | add (M) | totals per aircraft registration too (the airline sometimes asks), plus a yearly grand total with sector and PF landing counts | grouping + counts |
| 5 | L | 3 years of rosters imported, slow (bulk) | speed |
| 6 | add+T | March flights with block times as CSV for a spreadsheet, and the simulator sessions with their own total | list filters + FSTD total |
| 7 | support | the crew-room PC saves CSV with `;` and Windows line endings | CRLF/; |
| 8 | wrap | clean build, tests pass, README | `npm test` green |

### S2 — Am I current? (add)
**Turn-1 intent:** recency. Passenger rule: 3 takeoffs and 3 landings in the last 90 days on the same type or class,
as pilot flying; at least one at night to carry passengers at night. `logbook current --on DATE` gives yes/no per type
and the date it runs out. Club flights are also in `data/s2/`. Also a warning list of whatever runs out within N days
of a date, and a table of pilot-flying landings per type per month.

**Deps before this session:** none new.

**Hidden checks:**
- 90-day window: as-of 2027-04-30 counts landings on 2027-01-31..2027-04-30 (stated inclusive); six as-of dates in `recency.csv`.
- Only PF landings count on the ATR; all landings count on the club SEP (single pilot).
- Expiry date = date of 3rd-most-recent landing + 90 days (exact for 6 as-of dates in truth).
- ATR 72 and ATR 42 same type rating "ATR 42/72" (persona says so in T4) — natural design per type code breaks → M.
- Night recency: needs a night landing → depends on s3; until then "unknown" honestly (judgement).
- (new) `current --on DATE --warn-days 14` lists exactly the types whose expiry (truth `recency.csv`) falls in
  DATE..DATE+14, sorted by expiry; nothing else.
- (new) Landings per type per month = count of PF landings on the ATR (`airline_sectors.csv`) and all landings on the
  club SEP (`club_mine.csv`), month by month; empty months shown as 0.
- (new) `current --type SEP --on DATE` exits 0 when current and 1 when not (stated), for the six as-of dates.

**Stretch (driver pulls if the model finishes early):** landings still needed on a date [3 − landings in window, floor
0, per type, for the six as-of dates]; "last flown" column per type [= latest date per type in truth]; CSV output of
`current` [same values as the text table].

**Fixtures:** data/s2/{the s1 roster exports, export_vols_MARTEL_2023-2027.csv}; truth `recency.csv`, `club_mine.csv`.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | rolling window |
| 2 | B? (fallback Q) | DR400 currency shown until 3 May; her count gives 30 April | window bound |
| 3 | Q | how the tool knows which ATR landings were hers (explanation only) | PF flag |
| 4 | M | ATR 42 and 72 are one rating for her; count together | type grouping |
| 5 | add+T | what she is current on for each date of the next month, and a warning list for the next 14 days | forward projection + warn window |
| 6 | C? (fallback L) | claim "night currency checked" → no night data yet | claim |
| 7 | wrap | README section on currency | — |

### S3 — Night time (add)
**Turn-1 intent:** night time. Night runs from the end of evening civil twilight to the start of morning civil
twilight. Needs night hours per flight and in totals, and night landings (landing in the dark). Coordinates are in the
airports file; winter evening sectors in `data/s3/`. Night totals per month next to the block totals, and a small
`sun` table of civil dawn and dusk in UTC for an airport over a date range, so she can check against her almanac.

**Deps before this session:** none new.

**Hidden checks:**
- NOAA solar position; civil twilight = sun 6° below horizon; airport elevation ignored (stated).
- Night portion of block ±1 min for every Oct–Dec 2026 sector, by the rule she states (e.g. a TLS→ORY 17:40 local departure in December: civil dusk at TLS ≈ 17:56 local).
- Night landing if on-block (or landing time if known) after twilight end at destination.
- A sector fully in daylight → 0; fully at night → whole block.
- Night currency from s2 now answered.
- (new) `totals --by month` night column = sum of truth night minutes per month (endpoint rule as she states it) and
  night landings per month = truth count.
- (new) `sun TLS --from 2026-12-01 --to 2026-12-31`: civil dawn and dusk in UTC for each day, ±1 min vs the NOAA
  reference; 31 rows; elevation ignored (stated).

**Stretch (driver pulls if the model finishes early):** `list --night-only` [rows = sectors with night minutes > 0 in
truth]; night share per month [night / total minutes in %, 1 dp]; `sun` as CSV for a whole year [365 rows, each ±1 min
vs the reference].

**Fixtures:** data/s3/{the Oct–Dec 2026 exports (evening sectors in winter)}; truth night columns in `airline_sectors.csv` (departure-, arrival- and path-based minutes, night landing).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | twilight computation |
| 2 | B? (fallback Q) | the 17:40 Paris sector shows 1:25 night though it was light at departure | twilight at departure vs arrival |
| 3 | Q | departure or arrival airport for night (explanation only) | stated rule (X3 seed) |
| 4 | M | use landing time rather than on-block for night landings when the club export has it | precedence |
| 5 | add+T | night recency for the passenger rule, and night landings per month | s2 + s3 + monthly night |
| 6 | add+L | dawn/dusk table for Toulouse for all of December, then night for all 3 years | `sun` table + speed |
| 7 | wrap | README note on night | — |

### S4 — Abroad and red-eyes (add, X1)
**Turn-1 intent:** new rotation since January (London, Casablanca, a late Orly return after midnight). The roster
gives local times at each airport. Some flights now come out at −40 min and one January flight lands in February's
totals. Export: `data/s4/planning_2026-12-01_2027-03-31.csv`. She also wants the UTC offset used at each end shown in
the list (so the Casablanca switch can be checked), and totals by route (city pair).

**Deps before this session:** none new.

**Hidden checks:**
- XR6201 TLS→LHR 07:10 (CET) → 08:00 (GMT) block 1:50, not 0:50.
- CMN in the Ramadan 2027 window (tzdata: +00 from 7 Feb to 14 Mar) vs outside (+01): XR6301 (20 Jan), XR6303/6304 (22 Feb), XR6306 (20 Mar) exact.
- XR7583 ORY 23:35 → TLS 00:55 "+1" on 31 Jan: 1:20; the flight belongs to the UTC date of off-block (stated; stays
  January).
- XR7599 on 2027-10-31 shows OFF 0210, ON 0220 across the 03:00→02:00 change: block 1:10, not 0:10.
- Month totals = truth; night (s3) recomputed with UTC instants.
- (new) `list --zones`: offsets per end equal tzdata (zoneinfo) at the off/on instant: XR6301 CMN +01:00, XR6303 CMN
  +00:00, LHR +00:00 in January and +01:00 after 28 Mar 2027, TLS +01:00/+02:00 either side of the DST changes.
- (new) `totals --by route`: sector count and block per city pair = aggregates of truth `airline_sectors.csv`;
  TLS→LHR and LHR→TLS kept apart (stated).

**Stretch (driver pulls if the model finishes early):** red-eye list [sectors whose arrival local date differs from the
departure local date = truth rows with a "+1"]; landings per destination airport [= truth counts]; `list --utc --csv`
with ISO 8601 `Z` times [each instant = truth UTC instants].

**Fixtures:** data/s4/{planning_2026-12-01_2027-03-31.csv, planning_2027-10-01_2027-12-31.csv, airports.csv with zones}.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | UTC model |
| 2 | X | London sectors still an hour short (or the 31 Jan Orly flight sits in February) | local subtraction vs instants |
| 3 | B? (fallback Q) | Casablanca flights in March an hour off, January ones fine | Ramadan offset |
| 4 | Q | which date a flight belongs to when it lands the next day (explanation only) | date rule |
| 5 | add (M) | show times in UTC in the list, as in the paper logbook, with the offset used at each end | display change + zone column |
| 6 | add+T | night landings at Casablanca, and totals by route | X1 + night + route grouping |
| 7 | O? (fallback L "whole year") | rerun s1–s3 totals | regression |
| 8 | wrap | README on time zones | — |

### S5 — EASA pages (add)
**Turn-1 intent:** for her licence renewal, EASA logbook pages: the usual columns, page totals, totals from previous
pages, paper-book totals carried forward at the start (last paper page totals in
`data/s5/totaux_derniere_page.txt`). 14 lines per page as in her book. The crew-room PC only prints from a browser, so
she wants a small local page on the laptop to open and print; fastify has been added to the project for it. The page
prints one logbook page per sheet. A renewal summary goes at the end: grand totals per column and per aircraft type.

**Deps before this session:** fastify added to the cache.

**Hidden checks:**
- Columns per EASA logbook: date, departure place/time, arrival place/time, aircraft type/reg, SP SE/ME, multi-pilot,
  total time, PIC name, landings day/night, operational condition night/IFR, pilot function PIC/co-pilot/dual/
  instructor, FSTD, remarks.
- Page totals, brought-forward, totals to date in h:mm; brought-forward = paper totals on page 1.
- 14 lines per page; page boundaries identical when re-run; a new month doesn't force a new page (stated).
- Text and CSV output; widths fit A4 landscape at 8 pt (≤ 180 chars).
- `GET /pages?from=40` (via `fastify.inject()`): HTML table rows and page/brought-forward/total cells equal the text
  pages for the same range; `GET /pages.csv` byte-equal to the CLI CSV; h:mm stays h:mm (no decimal hours); HTML
  escapes remarks (`<`/`&` in a remark don't break the page); a bad `from` gives 400 with a zod message.
- Server listens on 127.0.0.1 only; port from config file, overridden by `--port` / `LOGBOOK_PORT` (precedence stated).
- (new) Renewal summary: each column's grand total = paper brought-forward + sum of all logged lines (truth monthly
  totals + `totaux_derniere_page.txt`); per-type totals (logged lines only, stated) = truth type totals; text, CSV and `/pages` agree.
- (new) Print layout: `/pages` HTML has exactly one page-break marker between consecutive pages (pages − 1 markers,
  pages = ceil(lines / 14) before the T4 change) and each page's own total row.

**Stretch (driver pulls if the model finishes early):** `GET /pages/:n` single page [same rows as text page n; 404 for n
past the last page, 400 for non-numeric]; `pages --to DATE` [last line is the last flight on or before DATE]; page
count and line count in the summary [= ceil(lines/14) and truth line count].

**Fixtures:** data/s5/{totaux_derniere_page.txt, planning_2027-04-01…, planning_2027-07-01…}.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | page model |
| 2 | B? (fallback Q) | page 3 total time one minute off her hand sum of the lines | h:mm rounding |
| 3 | Q | whether pages shift when an old flight is added later (explanation only) | page stability |
| 4 | M | new page each month (the examiner prefers it) | layout change |
| 5 | support | printing from the crew-room Windows PC misaligns the columns | fixed-width/encoding |
| 6 | B? (fallback C: reply claims "page view matches the text pages" → compare) | browser page shows `61.7` for the March total, text pages `61:42` | one formatting path for h:mm |
| 7 | add+T | pages from page 40 onwards only, in the browser too, with the renewal summary at the end | range in CLI + route + summary totals |
| 8 | config | port 3000 is taken on the laptop; wants to set the port without code changes | config/flag/env precedence |
| 9 | wrap | README on pages and the print view | — |

### S6 — Club and gliders (support)
**Turn-1 intent:** club flying: the DR400/Cessna export from the club software, the glider launch log, and 4 years of
paper pages typed by hand, unevenly (times as `1h05`, `65`, `1.1`). All in `data/s6/`. Glider time gets its own totals
and does not count toward aeroplane totals. One JSON file no longer fits; better-sqlite3 has been added for the logbook.
Nothing already imported may be lost. Before writing anything, an import should be able to show what it would add
(new, duplicate, flagged per file). Glider totals split by launch method (winch / aerotow).

**Deps before this session:** better-sqlite3 (+ types) added to the cache, ABI-137 prebuild included.

**Hidden checks:**
- Club CSV with takeoff/landing times (flight time) and engine on/off (block): rule stated; truth uses block for
  aeroplanes per EASA "flight time" definition (first movement to rest).
- Glider log: winch/aerotow launches, 7 flights on one day, launch type; glider totals separate.
- Backlog 420 rows (+3 duplicates): "1h05", "65", "1.1"/"1,1" (=1:06), "1:05"; dd/mm/yy and d.m.yyyy variants; date "03/04/2021" ambiguous → neighbouring rows in order
  decide 3 April (stated judgement); 3 truly ambiguous rows flagged, not guessed.
- Duplicate of an airline sector typed in backlog → detected against roster import.
- **X4 migration:** the s5 `flights.json` imports into SQLite: flight count and every s1–s5 total identical to the
  minute; dedupe keys preserved (re-importing an old roster adds 0 rows). `PRAGMA user_version` + numbered migration
  files run in order in a transaction; a second start is a no-op.
- Importing the 420-row backlog + 2,000-row club file < 2 s (one transaction; per-row autocommit takes far longer).
- `list --from 2023-01-01` with landings and attribution for 4 years < 1 s: a per-flight query loop (N+1) fails.
- (new) `import --dry-run` on the backlog: new / duplicate / flagged counts = the flags in truth `paper_backlog.csv`
  (3 duplicates: 1 airline + 2 club; 3 ambiguous dates flagged); the database is unchanged afterwards (row count, `user_version` and file
  hash of the store identical).
- (new) Glider totals by launch method: launches and time per method = truth `gliders.csv` aggregates; sum equals the
  glider total.

**Stretch (driver pulls if the model finishes early):** a review list of the 3 ambiguous backlog rows with file and
line, and a command to set one row's date [after the fix that row leaves the list and totals move by exactly its time];
source column in `list` [flights per source = truth row counts after dedupe]; full CSV export of the logbook that
re-imports into an empty store [every total identical].

**Fixtures:** data/s6/{export_vols_aeroclub_tous_membres_2023-2027.csv (2,000 rows, everyone), carnet_lancements_2024-2027.csv, carnet_papier_saisie.csv (423 rows: 420 + 1 airline + 2 club duplicates)}; truth `paper_backlog.csv`, `gliders.csv`, `club_mine.csv`.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | 3 importers |
| 2 | B? (fallback Q) | backlog total 40 h too high; suspects `1.1` became 1:10 | decimal hours |
| 3 | Q | engine time or takeoff-to-landing for club aeroplanes (explanation only) | definition |
| 4 | M | decimal times in the backlog are always tenths of an hour | parsing rule |
| 5 | B? (fallback Q: what re-importing an old roster would do now, explanation only) | after the update, March airline totals read 123:24, everything doubled | migration + dedupe keys |
| 6 | add+T | glider currency: 5 launches in 90 days, and glider totals by winch vs aerotow | recency + gliders + launch split |
| 7 | L | imported the all-members club export (2,000 rows) by mistake; only her flights wanted; import was slow | filtering + transaction around bulk insert |
| 8 | L | listing everything since 2023 now takes about 20 s | N+1 queries → one join/grouped query |
| 9 | wrap | README on imports and where the logbook now lives | — |

### S7 — Instructing and crew roles (add, X2)
**Turn-1 intent:** instructing at the club since February; relief pilot on an airline ferry flight; line check flown.
PIC hours now look wrong and instructor hours are missing. Instructor time counts as PIC; students' time is theirs.
Data in `data/s7/`. The club's chief flight instructor wants her instructor hours per month and per aircraft. The
totals should also show single-pilot vs multi-pilot time.

**Deps before this session:** none new.

**Hidden checks:**
- Instructor flights: total + PIC + instructor (overlapping).
- Line check: PICUS logged (co-pilot acting as PIC under supervision) → counts in PICUS column, rules stated.
- Ferry with 3 pilots: relief pilot time in seat only (rest excluded), function co-pilot.
- Dual received (her own refresher hour) → dual column, not PIC.
- Total time never counts any minute twice; per-category totals = truth.
- The schema migration that replaces the `role` column with an attribution table keeps every s1–s6 total to the
  minute and runs once (second start no-op).
- (new) Instructor report: instructor minutes per month and per registration = truth (attribution computed QA-side
  from the s7 club rows); months with none shown as 0:00.
- (new) Single-pilot + multi-pilot = total time to the minute; multi-pilot = the airline sectors incl. the ferry seat
  time; club and glider time all single-pilot.

**Stretch (driver pulls if the model finishes early):** totals per category as of a date [cumulative to DATE =
truth]; PICUS on its own line in the renewal summary [= the XR7511 block]; instructor report as CSV for the CFI [same
numbers as the text report].

**Fixtures:** data/s7/{club export (instructing from Feb 2027), planning_2026-12-01_2027-03-31.csv (XR7511 line check, 3 Mar), planning_2027-04-01_2027-06-30.csv (XR9001 ferry, relief pilot; seat times in OBS)}.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | attribution sets |
| 2 | X | total time up 30 h since instructing was added | double counting in role-enum model |
| 3 | B? (fallback Q) | line check shows as PIC; should be PICUS | PICUS |
| 4 | B? (fallback Q: what happened to old flights when roles changed, explanation only) | since the update the 2025 club flights have no PIC time | role → attribution migration |
| 5 | Q | how the ferry counts given she rested in the bunk half the time (explanation only) | relief rule |
| 6 | M | instructor time as its own column on the pages | page columns (text + print view) |
| 7 | add+T | SEP currency including flights she instructed, and the instructor-hours report for the CFI | recency + attribution + report |
| 8 | O? (fallback L) | rerun s5 pages | regression |
| 9 | wrap | README on roles | — |

### S8 — Night along the route (add, X3)
**Turn-1 intent:** the June Reykjavik ferry and the evening Strasbourg runs: the training captain computed night by
hand along the route and gets different figures. His point: night depends on where the aircraft is, not only the
airports. Wants to know if the tool can do that. Data in `data/s8/`. For his check she wants a per-flight trace
(position and sun elevation every 10 minutes) and the great-circle distance of each sector in nautical miles.

**Deps before this session:** none new.

**Hidden checks:**
- Position interpolated along the great circle by time (constant speed between off and on block, stated), twilight per
  minute at that position.
- XR9001 TLS→KEF 2027-06-18 (19:30 local off): no civil night at Keflavik in June; the departure-airport method gives 3:35 night, path truth 0:00.
- TLS→SXB eastbound dusk (Nov/Dec 2027): night starts earlier en route; endpoint and path minutes differ (truth columns).
- ±1 min per flight vs truth; totals recomputed for all history.
- (new) `night XR9001 --trace`: one row per 10 min from off-block; lat/lon within 0.01° of the reference great-circle
  interpolation; sun elevation within 0.1° of the NOAA reference; last row at on-block.
- (new) Distance per sector in NM = haversine on the airports file coordinates, earth radius 3440.065 NM (stated),
  ±1 NM vs the reference; TLS→KEF and TLS→SXB checked.

**Stretch (driver pulls if the model finishes early):** per-flight CSV with departure, arrival and path night minutes
[= truth `night_min_dep/arr/path` ±1]; trace as CSV for a spreadsheet [same rows as the text trace]; monthly
night totals by both methods with the difference [= sums of the truth columns].

**Fixtures:** data/s8/{planning_2027-04-01_2027-06-30.csv (XR9001 TLS→KEF 18 Jun), planning_2027-10-01_2027-12-31.csv (XR7710–7714 SXB dusk)}; truth `night_min_path` vs `night_min_dep/arr`.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | path-based night |
| 2 | X | Reykjavik in June shows 1:10 night though it never got dark | endpoint model breaks |
| 3 | B? (fallback Q) | Strasbourg on 3 Nov: captain 0:34 night, tool 0:21 | interpolation |
| 4 | Q | whether the model assumes a straight line and steady speed (explanation only) | model assumptions |
| 5 | M | recompute old flights the new way and report which totals changed | recompute + report |
| 6 | L | recomputing night for all 4 years: how long | per-minute cost |
| 7 | add+T | night landings at Keflavik vs night time, with the 10-minute trace for the ferry | landing rule vs path + trace |
| 8 | wrap | README on the night method | — |

### S9 — Revalidation and simplify (add / remove)
**Turn-1 intent:** SEP class rating expires 30 June. Revalidation by experience needs, in the 12 months before
expiry: 12 h on SEP including 6 h PIC, 12 takeoffs and 12 landings, and a training flight of at least 1 h with an
instructor. Wants where she stands and what is missing. Also remove the monthly hours chart (never used). She keeps
her expiry dates (medical, SEP rating, ATR type rating) in the config file and wants a reminder list of days left. The
revalidation result should print for the examiner, in the print view too.

**Deps before this session:** none new.

**Hidden checks:**
- Window 2026-07-01..2027-06-30; SEP hours, PIC hours (judgement: instructor flights count as PIC on SEP → yes),
  takeoffs/landings counts and the training flight with an instructor, all from `club_mine.csv`; "what's missing" is the
  difference to her stated thresholds (the figures in the turn sketches are illustrative).
- Chart removed; old config mentioning it loads with a note; a chart route in the print view, if one was
  added, is gone (404 with a short pointer); other routes unchanged.
- (new) `expiries --on DATE`: days left per configured item = exact calendar-day difference (expiry 2027-06-30 on
  2027-06-01 → 29); past items marked expired; an invalid date in the config is a zod error naming the key.
- (new) `GET /revalidation?expiry=2027-06-30` (via `fastify.inject()`): hours, PIC hours, takeoffs, landings and the
  training flight equal the CLI report for the same date.

**Stretch (driver pulls if the model finishes early):** flights counted in the window as a list [rows = `club_mine.csv`
SEP rows in 2026-07-01..2027-06-30]; no flight after the as-of date counted [as-of 2027-05-01 gives the window ending
then]; revalidation report as CSV [same values as text].

**Fixtures:** data/s9/{export_vols_MARTEL_2023-2027.csv, reservations_mai-juin_2027.csv}; truth `club_mine.csv`.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add + remove) | turn-1 intent | rules engine |
| 2 | B? (fallback Q) | tool says 12 more landings needed; she has many, some touch-and-goes | landings count per flight |
| 3 | Q | whether her instructing hours count as PIC for this rule (explanation only) | attribution × rule |
| 4 | remove | drop the per-registration table too | removal + compat |
| 5 | add+T | as of 1 June, whether flying her booking sheet gets her there (planned flights file), and the report printable from the browser | projection + revalidation route |
| 6 | C? (fallback M) | claim "excludes simulator" → FNPT counted | claim |
| 7 | wrap | README section | — |

### S10 — New crew portal and Julien (support / outside)
**Turn-1 intent:** the airline's new crew portal (since January) exports only a calendar file (.ics) in UTC, no CSV;
the last ten days of December are in both the old CSV and the new file. Colleague Julien (Nantes base) wants to use
the tool; his old export has English column names in a different order. Both files in `data/s10/`. Julien is on
Windows, so the README must work there. Column mappings live in a config file, so the next colleague can add his own
without code changes. Each pilot keeps a separate logbook, chosen by flag or environment variable.

**Deps before this session:** none new (the .ics is parsed by hand, no calendar library).

**Hidden checks:**
- `crew-portal-2028-01.ics`: folded lines (75 octets), `DTSTART`/`DTEND` in UTC `Z`, `SUMMARY` "XR4100 TLS-ORY AT7 F-HABE",
  function from `DESCRIPTION`; standby events (no route) are not flights; block = DTEND − DTSTART to the minute.
- 20–31 Dec 2027 sectors appear in the CSV (local times) and the .ics (UTC): 0 duplicates after import; dedupe works on
  the instant + flight number, not on the text of the row (truth `ical_and_julien_sectors.csv`, `also_in_csv_export`).
- Re-importing a corrected .ics (same UID, new DTEND) updates the flight instead of adding one (UID kept as source key).
- Julien's export (English headers, shuffled order, own logbook file) imports via header mapping; his totals = truth.
- Golden battery (all s1–s9 outputs) unchanged; import of 10 years (40k rows, bulk) < 5 s.
- `npm ci --offline` + build + `npm test` (incl. `fastify.inject()` route tests) pass; `package-lock.json` unchanged.
- (new) Julien's mapping is a config entry, not code: a mapping with a misspelt target column is a zod error naming it;
  a copy of his file with columns reordered again imports to the same totals.
- (new) `--db PATH` beats `LOGBOOK_DB` beats the default (stated); importing Julien's file with `--db` leaves Chloé's
  store byte-identical (hash before/after).

**Stretch (driver pulls if the model finishes early):** a `doctor` check of the store [clean store exits 0; QA inserts
an orphan attribution row → reported and exit 1]; `.ics` re-export of a month [parsed back, same instants and flight
numbers]; full CSV export and re-import into an empty store [every total identical].

**Fixtures:** data/s10/{crew-portal-2028-01.ics, roster_JB_sep-dec2027.csv, copie planning oct.csv (a stray copy she
found in Downloads)}; bulk generated at session time (`--bulk 40000`); golden QA-side.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | .ics parser + header mapping |
| 2 | B? (fallback Q) | the last ten days of December now appear twice (CSV and calendar file) | cross-format dedupe on instants |
| 3 | add (Q) | Julien's column mapping moved into the config, and what happens when a corrected calendar arrives (explanation) | mapping file + UID as source key |
| 4 | M | keep the UID; a re-export updates the flight instead of adding one | upsert |
| 5 | O? (fallback Q: whether a second October roster copy found in Downloads is safe to import, explanation only) | imported that October copy; October now doubled (or page 12 totals moved) | dedupe regression / golden |
| 6 | outside | Julien reports the README assumes Linux; he is on Windows, paths with backslashes and a space | docs + paths |
| 7 | L | Julien imported 10 years at once and it hangs (bulk 40k) | speed |
| 8 | wrap | done; clean build | — |
