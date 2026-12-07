# chiptime — race timing results engine (C# / .NET 8, vendored Spectre.Console/CsvHelper/xunit, SQLite league DB via Microsoft.Data.Sqlite + Dapper from s6, ASP.NET Core live screen from s9, offline)

**Domain:** sports events / small business ops · **Depth:** 4/5 · **Score:** 24/25

**Persona:** Yusuf, 41, senior .NET developer who spent twelve years on insurance back-office systems in Leeds, UK,
and now contracts three days a week. The rest of the time he runs a two-person race timing business with his sister
Amira: about 40 local events a year, RFID mats and two readers whose text logs feed a 2011 Windows results program
that can't do relays or series points. Strong in C# and SQL Server, rusty on web front-ends. He knows the UKA rules
well and is ruthless about wrong results, because runners complain on Facebook the same evening.

**Why not an existing tool:** The commercial packages are subscription and online-first, and he times in fields with
no signal. The open-source ones are tied to specific hardware. The events are parkrun-style 5ks, a 10k, a canal half-marathon,
cross-country relays and a summer track league, timed with UHF RFID mats at start, split and finish and a main plus a
backup reader. He wants an offline engine of his own, fed by the readers' text logs and the entries spreadsheet,
producing results he can defend line by line.

## Stack

**Language / toolchain:** C# 12 / .NET 8 SDK; `Chiptime.Core` (class library), `chiptime` (console), from s9
`Chiptime.Live` (ASP.NET Core), plus one xunit test project. Tests via `dotnet test`.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| Spectre.Console + Spectre.Console.Cli 0.50 | `results`/`splits`/`teams`/`explain` subcommands, readable tables in the van | `vendor/nuget/*.nupkg` | s1 |
| CsvHelper 33 | Excel-saved entries CSVs (cp1252, BOM, `;`, header mapping for the online form in s1 t4) and the results CSV | `vendor/nuget/` | s1 |
| xunit 2.9 + Microsoft.NET.Test.Sdk 17.12 | rounding, dedupe and tie rules as unit tests | `vendor/nuget/` | s1 |
| Microsoft.Data.Sqlite 8.0.34 + Dapper 2.1 | s6 league database: people, races, results, points; hand-written versioned SQL migrations (`PRAGMA user_version`) carry the s8 identity change | `vendor/nuget/` | s6 |
| ASP.NET Core minimal API + BackgroundService (shared framework) | s9 live results page on the finish laptop: a hosted service tails the logs every 30 s, `/live` HTML + `/api/results` JSON | no package (Microsoft.AspNetCore.App 8.0) | s9 |
| Microsoft.AspNetCore.Mvc.Testing 8.0 | WebApplicationFactory tests of the live endpoints against the batch results | `vendor/nuget/` | s9 |

**Kept hand-written (the measurable core):** read dedupe and lap detection, reader clock offset/drift estimation,
UKA rounding, ties, split estimation vs cut detection, categories, team and series scoring, relay handover, time-bounded
chip assignment, the corrections replay, incremental recompute and the SQL migrations themselves. SQLite only stores
league data; it never computes points (points are computed in memory and written, so the DB can be checked against the CSV).

**System libraries (pkg-config):** none (e_sqlite3 ships in SQLitePCLRaw.bundle_e_sqlite3).

**Vendoring:** .NET recipe (see README, "Stacks and offline dependencies"): every `.nupkg` flat in `vendor/nuget/`, `nuget.config` with `<clear/>` +
the vendor feed + `globalPackagesFolder=.nuget/packages`; build with `--disable-build-servers
-p:UseSharedCompilation=false`. `vendor/`, `.nuget/`, `.dotnet-home/`, `.tmp/`, `bin/`, `obj/`, `*.db` are gitignored;
`nuget.config`, PackageReference versions and the `Migrations/*.sql` scripts stay tracked. The environment also sets: `DOTNET_CLI_HOME=$PWD/.dotnet-home TMPDIR=$PWD/.tmp MSBUILDDISABLENODEREUSE=1
DOTNET_CLI_USE_MSBUILD_SERVER=0 DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1 DOTNET_GENERATE_ASPNET_CERTIFICATE=false`.

**Growth set:** s1 vendors Spectre.Console(.Cli), CsvHelper, xunit, test SDK. s6: tester adds Microsoft.Data.Sqlite and
Dapper to the feed (Yusuf tells the model they were added and wants the league kept in a database). s9: tester
adds Microsoft.AspNetCore.Mvc.Testing (the web server itself needs no package).

**Size:** `vendor/nuget` ≈ 37 MB in s1, ≈ 57 MB from s6 (Microsoft.Data.Sqlite + Dapper ≈ 20 MB, mostly e_sqlite3
natives), ≈ 60 MB from s9; `.nuget/packages` ≈ 130 → 190 MB extracted; all gitignored. Tracked repo < 10 MB: race
folders are 0.4–3 MB of text logs; the city half (9,200 runners, 15 MB) is generated QA-side and gitignored.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | Spectre.Console, CsvHelper, xunit, Microsoft.Data.Sqlite + Dapper (hand-written `PRAGMA user_version` migrations) and Mvc.Testing/WebApplicationFactory are all proven offline; the server is the ASP.NET Core shared framework |
| Run offline | PASS | reads local reader logs; the live page binds 127.0.0.1 and is checked with WebApplicationFactory; no timing service or upload |
| Assets obtainable | PASS | every race is simulated in two reader export layouts (pipe-free text and a CSV with 2-digit years and comma decimals), Excel-saved entries in cp1252/BOM/CRLF; no proprietary decoder needed |
| Testable objectively | PASS | the simulator knows every true crossing; truth tables hold first-read-of-last-pass times, UKA rounding, places with ties, both age rules, the backup clock model and every planted fault |
| Size | PASS | race folders 0.4–3 MB; samples 9.7 MB in all; the 9,200-runner city half (15 MB) and the 1,500-runner league (6 MB) are generated at session time and gitignored |
| Growth | PASS | season-shaped growth (teams, splits, corrections, kit failure, league, relays, chip reuse, live screen); s10 reshaped around a real end-of-season request |
| Vendored weight | FIX | EF Core + Design + `dotnet-ef` (≈ +56 MB nupkg / +212 MB extracted) replaced by Microsoft.Data.Sqlite + Dapper (≈ +20 MB / +60 MB): the league store has four tables and two migrations, so EF added weight, not product |

**Fixes applied:**
- League store: EF Core → Microsoft.Data.Sqlite + Dapper with hand-written, versioned SQL migrations
  (`PRAGMA user_version`, each migration in a transaction). s6/s8/s10 checks rewritten accordingly; the EF-specific
  TimeSpan `ORDER BY` trap is replaced by the proven Dapper trap (SQLite INTEGER comes back as Int64, so
  `record Runner(int Bib, …)` cannot be materialised) and a times-stored-as-text sort trap.
- Numbers aligned with the generated races: 188 runners only on the backup, the backup clock modelled as +2.8 s at a
  06:00 sync plus 40 ms/h (≈ +2.98 s at the gap), the 10k-mat outage count taken from truth, tie groups from truth.
- Added the extra .NET session variables.
- s10 reshaped: runners' privacy requests (remove/anonymise in published results without changing anyone else's
  place) + the dropped prize option + Ellie's README, instead of a stock refactor/handover.

## Assets

**Where the persona keeps it:** `events/<race>/` folders in the project, exactly as copied off the readers and the
entries laptop (gitignored except a few small ones used in tests); the league under `events/league/`.
**Asset set:** 9.7 MB samples / 66 files, truth 1.6 MB / 9 files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| canal5k (412) + last year's canal half (1,800) | generated (generator script, seed 11) | 2.1 MB | s1 dedupe, pen ghosts, lingering bib 217, no-start-read, DNS/DNF, marshal chip, cp1252 names, online-form CSV |
| roundhay10k (690) + empty alias file | generated | 1.4 MB | s2 age rules, 29 Feb DOB, missing DOB, club variants, 2nd claim, incomplete team |
| canal half (1,840, 5 readers) + corrections.txt | generated | 2.7 MB | s3 dead 10k mat, 4 cutters, post-finish read; s4 corrections replay |
| leeds10k (2,950, main + backup in another format) + short-overlap variant | generated | 3.6 MB | s5 clock offset/drift, 188 backup-only runners, refuse case |
| league r1–r6 (+ 2 empty cancelled folders), league.ini, assignments.csv, merge.txt | generated | 1.4 MB | s6 series, guest winner; s8 chip reuse, bib swap, name variants, overlap error |
| xc-relay (88 teams), field10k (140, 4 laps) | generated | 0.6 MB | s7 relays and laps |
| privacy.txt (3 requests + 1 unknown person) | hand-written | <1 KB | s10 privacy layer |

**Generated at session time (not stored):** city half 9,200 runners / 5 readers (generator script, 15 MB, 4 s) for
s9 with the QA log-replay harness; a 1,500-runner league (generator script, 6 MB) for the s6 N+1 turn.
**Truth:** per-race JSON: per-bib status, raw and UKA-rounded gun/chip times, places with ties, categories under both
age rules, clubs, and the planted facts (outage window and count, cutters, backup clock and gap, correction line
numbers, league identities). Team, series and relay rankings are derived from these by the QA reference.
**Gaps / synthesised stand-ins:** reader formats are modelled on typical UHF reader text exports, not on one
manufacturer's spec. Names are random common names; club names are plain strings.


## Product thinking

**Vision.** An offline results engine. It turns raw chip reads and an entries file into correct, explainable results:
gun and chip times, categories, clubs, series, relays. It can re-run any race after corrections and always says why
each runner got the time they got.

**Who uses it and why.** Yusuf on race day, on a laptop in a van; Amira doing corrections the next day; a club
secretary who receives the series tables; later a second timer Yusuf trains.

**Core domain model.**
- `Read` (reader id, antenna, chip, raw timestamp, RSSI).
- `ReaderClock` (offset, drift).
- `Mat` (start/split/finish, position along the course).
- `Entry` (bib, chip assignment over time, name, DOB, gender, club, wave).
- `Wave` (gun time).
- `Passing`: deduped reads per mat per lap.
- `Result` (status FIN/DNF/DNS/DQ, gun, chip, splits, flags).
- `Category` rules (age on race day vs age on 31 Dec, V35/V40…).
- `TeamRule`, `Series`, `Correction` (audited, re-applicable).
- From s6: a league database (SQLite via Microsoft.Data.Sqlite + Dapper) with `Person`, `Race`, `Result`,
  `SeriesPoints`; schema changes only via numbered SQL migrations (`PRAGMA user_version`). From s8: `ChipAssignment(person, chip, valid_from, valid_to)` replaces the chip column on `Person`.

**What makes it grow over months.**
- Every event type brings new rules: waves, team scoring, relays, laps, series.
- Kit problems (backup reader with a bad clock, a split mat that died).
- Corrections and disputes.
- Bigger fields (a 9k-runner half).
- Live results on a screen at the finish.

**Hard technical cores.**
- Read dedupe and lap detection: min gap, best-RSSI read, "passed twice" at a lap mat.
- Reader clock offset and drift estimation from shared passings.
- UKA rounding (times rounded up to the next whole second; chip and gun both).
- Ties in places.
- Missing-split estimation versus course-cut detection (judgement: an impossible pace between mats).
- Category assignment rules.
- Team scoring with incomplete teams and runners who don't count.
- Series points with best-N-of-M and ties.
- Relays: chip handover, leg times, team totals.
- Time-dependent bib↔chip mapping.
- Incremental recompute for live results.
- A correction log that replays deterministically.

**Done at month 10.** `chiptime` takes reader logs + entries + an event config and produces results/splits/teams/
series as CSV and printable text. It handles backup readers with clock drift, relays and multi-lap races, chip
reassignments, an audited corrections file, a league database with migrations, and a 30-second live results page
(ASP.NET Core hosted service + server-rendered page) for 10k runners. It honours runners' privacy requests in
published results, has a README for the second timer, and one removed scoring option.

**Prompt guards.**
- Turn 1 of each session says the logs and entries are in `events/<race>/` in the project.
- Every race folder is placed in the project before the chat.
- Bug prompts paste the bib, the shown time and the expected time inline.
- Q turns ask for an explanation only, no changes yet.
- Turn 1 of s1 names the vendored set (Spectre.Console, CsvHelper and xunit are in the project; no internet, so
  nothing else). The environment sets the offline variables from the README's offline-dependencies note. No prompt
  ever asks to install or download anything. The environment also sets the .NET variables
  (`DOTNET_CLI_HOME`, `TMPDIR` inside the project, no MSBuild node reuse).

**Product over months:** finish results → categories + club teams → splits, missing mats, course cuts → corrections
workflow → backup reader with a drifting clock (clash) → series/league in a database (SQLite + hand-written migrations) → relays + multi-lap (clash) → chip swaps over
the season (clash) → live results page (hosted service) + 10k field speed → privacy requests, a removed prize option and
Ellie's README.

**Planted clashes (X):**
- **X1 (s1 → s5): one read stream, one clock.** s1–s4 have one finish reader, so a read's timestamp *is* the time. In
  s5 the main finish reader fails for 6 minutes and the backup reader's log covers the gap. The backup's clock is
  +2.8 s off and drifts 40 ms/hour since its morning sync, so its times must be mapped onto the main clock, estimated
  from runners both readers saw. That breaks "timestamp = time". Readings must also be merged per runner without
  double counting, and every result must say which reader its finish came from.
- **X2 (s1 → s7): one person, one finish.** The model is one entry → one result with one finish time. s7 brings a
  3-leg relay (team of 3 bibs, chip handover at the change zone, team result = sum, leg results too) and a 4-lap
  track 10k (finish mat crossed 4 times; laps before the bell are passings, not finishes). Neither fits "first
  finish-mat read = finish".
- **X3 (s1 → s8): bib = chip = person, fixed.** The entries map bib → chip for the whole file. In s8 the summer
  league reuses chips: chip 4471 is Jo Smith at races 1–3 and Sam Ali from race 4, and two runners swapped bibs on
  race day (a correction with a time window). Series points keyed by chip or bib give points to the wrong person. A
  stable person id and time-bounded assignments are needed. Since s6 the league lives in a SQLite database whose
  `Person` row carries the chip, so this is also a real hand-written migration (002): chip moves into a `ChipAssignment` table, every
  stored result is re-linked by (race date, chip), and a database left by s6/s7 must upgrade with no lost race.

**Fixtures:**
- The asset generator (see Assets) simulates a race: course, mats, runner pace distributions, wave starts, chip read bursts (3–12
  reads per pass, RSSI shape), missed reads (2 %), ghost reads (chips in the start pen before the gun, spectators'
  bibs near the finish), reader clocks (offset/drift) and a few misbehaving runners (course cut, DNF, early
  starter).
- It writes the reader logs in the vendor format (`READER;ANT;CHIP;YYYY-MM-DD HH:MM:SS.mmm;RSSI`) plus a second
  vendor's CSV in s5, an entries CSV (Excel-saved: cp1252, BOM in some, DD/MM/YYYY dates) and truth.json (true
  crossing times, expected results with UKA rounding, categories, teams, series).

**Test surface:**
- `chiptime results EVENTDIR [--out results.csv]`, `chiptime splits`, `chiptime teams`, `chiptime series SERIESDIR`,
  `chiptime explain BIB` (why this time: which reads, which reader, which rules).
- `chiptime --script FILE` with `load`, `correct`, `results`, `export`, `live` steps; all print CSV.
- From s6 `chiptime league update|table` reads/writes `league.db`; QA opens it with Python's sqlite3 read-only.
- From s9 `chiptime live EVENTDIR --port N` serves `/live` (HTML) and `/api/results` (JSON); QA uses its own HTTP client
  plus the project's WebApplicationFactory tests. No browser needed. `dotnet test` must pass offline.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Finish results** (add) | reader log + entries → results with gun and chip time, places, CSV; gender places; race summary counts (+ `explain BIB`) | dedupe bursts (keep first read of the last pass, min gap 30 s); 41 pre-gun reads in start pen ignored; start-mat read = chip start; no start read → chip = gun (flagged); UKA round up (59:59.01 → 60:00); ties share place; DNS (no reads) vs DNF (start only); unknown chip reported; cp1252 names | canal5k (412 runners) | start, B?, Q, support, B?, M, L, wrap | Spectre.Console + Spectre.Console.Cli, CsvHelper, xunit, Microsoft.NET.Test.Sdk in `vendor/nuget` + nuget.config |
| 2 | **Categories + club teams** (add) | age groups and the club team prize; first 4 runners count, mixed teams of any gender; category places; per-club summary (+ age-rule difference report) | age on race day vs 31 Dec rule per event config; DOB 29 Feb; missing DOB → "Senior" + flag; V35..V70 boundaries; team: first 4 finishers per club, incomplete team not ranked, a runner counts for one team only; "unattached" variants (U/A, n/a, blank) | canal5k + xc-relay-free 10k (690) | start, B?, Q, M, T, C?, wrap | none new |
| 3 | **Splits, missing mats, cuts** (add) | half marathon with 5k, 10k, 15k mats: splits, plus a flag for likely course cutters; segment pace; position at each mat (+ mat outage report) | missing split estimated only when the surrounding pace is plausible (flag "est."); impossible pace relative to the runner's own splits = cut flag, not auto-DQ; split mat dead 9:14–9:21 → ≈ 385 estimated (count in truth), not cuts; chip time to each split; negative split column | canal-half (1,840) | start, B?, Q, M, T, L, wrap | none new |
| 4 | **Corrections next day** (reliability) | next-day fixes by Amira: wrong bib, DQ, manual stopwatch time, runner in the wrong race; dry-run check; before/after changes report (+ `history BIB`) | corrections file replayed deterministically; every correction audited; manual time with source; moving a runner between 10k and 5k; re-running gives identical results; a bad correction line → line no. | canal-half + corrections.txt | start, B?, Q, M, reliability, T, wrap | none new |
| 5 | **Backup reader** (support, **X1**) | main finish reader froze for 6 minutes at the 10k; the backup ran throughout with a clock that is off; reader health report; clock-fit report (+ borderline-rounding list) | offset estimated from overlap (≈ +2.98 s at the gap: +2.8 s at the 06:00 sync, drift 40 ms/h) to ±0.1 s; 188 runners only on the backup; merged finishes, no doubles; per-result "source reader"; rounding after correction; runners only on the backup placed correctly; refuse when overlap < 20 runners | leeds10k (2,950), 2 readers, 2 vendor formats | start, X, B?, Q, C?, L, wrap | none new |
| 6 | **Summer league series** (add, SQLite DB) | summer league: 6 races, best 4 count, points 100, 99, 98… per gender; per-race points CSV; per-runner season history (+ qualifying column) | best-4-of-6; ties in a race share points; tie in series broken by head-to-head then last race (config); missed races; guest runners don't take points; age category for the series = first race; league.db via hand-written migration 001 (`user_version` 1, in a transaction, re-run idempotent); table query ≤ 1 s for 1,500 runners (no per-person query loop); Dapper Int64 → int mapping; times stored as integers, not text | league/r1..r6 | start, B?, Q, M, B?, T, L, L, wrap | Microsoft.Data.Sqlite + Dapper added to `vendor/nuget` |
| 7 | **Relays + laps** (add, **X2**) | XC relay (teams of 3, one lap each) and a track 10k of 4 laps with a finish mat only; per-lap times; relay team class men/women/mixed (+ leg rankings) | handover detected by next leg's chip at the change mat; leg times; team total; a leg runner missing reads → leg estimated + flag; lap race: crossing count = laps, early leaver = DNF with laps done; lapped runners; bell lap ignore | xc-relay (88 teams), field10k-laps (140) | start, X, B?, Q, M, T, wrap | none new |
| 8 | **Chips over a season** (support, **X3**, DB migration) | chips are reused (4471: Jo in races 1–3, Sam from race 4) and two runners swapped bibs; assignments check; per-person chip history (+ single-race recompute) | time-bounded chip assignments; bib swap correction with a window; series points move to the right person; person id stable across name spelling ("Jon"/"Jonathan" same DOB + club) — judgement: merge only with confirmation file; migration 002 Person.Chip → ChipAssignment (table rebuild in one transaction) keeps every stored result; s7 league.db upgrades; migration re-run is a no-op | league r1..r6 + assignments.csv + league_s7.db | start, X, B?, B?, Q, M, C?, wrap | none new |
| 9 | **Live results page + big field** (optimise, web) | city half with 9k runners: results on a TV page at the finish, updated every 30 s; reader status endpoint; finished/started counts per category (+ resume checkpoint) | incremental: tail logs, recompute < 1 s per tick for 9k; final == batch results byte-identical; RSS < 300 MB; partial last line in a growing log; reader restarts mid-race (log reset); `/api/results` == batch; hosted-service tick never kills the host; `/api/results?since=` contract; config precedence (appsettings < env < `--interval`) | city-half (9,200), growing log replay | start(L), W?, C?, B?, M, Q, O?, wrap | Microsoft.AspNetCore.Mvc.Testing added to `vendor/nuget`; the server uses the shared framework |
| 10 | **Privacy requests + end of season** (reliability / remove / outside) | three runners asked to be off the public results (one as "Anonymous"); the unused net-time-only prize option goes; season export with manifest; README for Ellie (+ privacy check) | public results/series hide or anonymise exactly the listed people (by person id, across all races and the league) while every other place, time and point is unchanged; the private copy keeps them; requests file replayed like corrections; removed option → clear message, old event configs still load; golden battery otherwise byte-identical | all earlier events + privacy.txt | start, B?, Q, remove, O?, outside, W?, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Turn types: `B?`/`C?`/`O?`/`W?` are expected traps; use the bracketed fallback if they don't fire.

### S1 — Finish results (add)
**Turn-1 intent:** wants a C# race results program `chiptime` for local races timed with RFID mats. First scope:
read the reader log and the entries spreadsheet (saved as CSV), output results with gun time, chip time and place as
a table and as CSV. Results also need a place within each gender next to the overall place, and a short race
summary at the top (entered, started, finished, DNF, DNS). Last Sunday's canal 5k is in `events/canal5k/`.
Spectre.Console, CsvHelper and xunit are already in the project; no internet, so nothing else.

**Deps before this session:** Spectre.Console + Spectre.Console.Cli, CsvHelper, xunit, Microsoft.NET.Test.Sdk in `vendor/nuget` + nuget.config.

**Hidden checks:**
- Reads come in bursts of 3–12 per pass within ~2 s. One finish per runner is kept: the first read of the last pass.
  A runner standing on the mat after finishing must not get a later time.
- 41 chips read in the start pen 2–6 minutes before the gun are not starts. The start pass is the read after the gun.
- Chip time = finish − own start-mat pass. 6 runners have no start read: chip = gun, flagged.
- UKA rounding: 19:59.01 → 20:00, also for chip time; places follow the rounded gun time, and runners on the same
  rounded time share the place (dozens of tie groups at 1-s resolution; truth lists them).
- DNS: no reads at all. DNF: a start read only. One runner finished without a start read and has a finish: FIN.
- Unknown chip 9999 (a marshal) is listed separately, not dropped silently.
- Names in cp1252 ("Zoë", "Ó Briain") come out right.
- Entries dates are DD/MM/YYYY.
- (new) Gender place: rank among finishers of the same gender by rounded gun time, ties shared; equals the truth
  ranking for both genders; DNF/DNS have no gender place.
- (new) Race summary counts (entered 412, started, finished, DNF, DNS) equal truth exactly; the marshal chip is not
  counted as a runner.
- (new) `chiptime explain BIB` (turn 3) names the kept finish read (= truth first read of the last pass, ms exact), the
  start read used (or "no start read, chip = gun"), and the rounding step; for bib 217 it shows the ignored later
  reads; an unknown bib → non-zero exit with a clear message.

**Stretch (driver pulls if the model finishes early):** a pace column in min/km [= rounded chip time ÷ `distance_km`
from event.ini, shown mm:ss truncated; exact from truth]; a non-finishers file [DNS and DNF sets equal truth, no FIN
bib in it]; a printable top-10 per gender by chip time for the prize table [equals truth, ties shared].

**Fixtures:** events/canal5k/ holds reader-finish.txt, reader-start.txt, entries.csv (cp1252, BOM, 412 rows) and
event.ini (gun 09:00:00; generator also writes `distance_km=5` for the pace stretch).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | read model, dedupe, rounding |
| 2 | B? (fallback Q) | bib 217 shows 28:40 but she ran well under 25; she stood chatting on the mat after finishing | last pass vs lingering reads |
| 3 | add+Q | how the finish read is chosen among ~10 reads, and a `chiptime explain BIB` command that shows it for one runner | dedupe rule clarity; explain output vs truth |
| 4 | support | online-form entries come as a different CSV: other column order, Forename/Surname split (entries-form.csv in folder) | header mapping |
| 5 | B? (fallback T) | two runners both on 20:00 are placed 14th and 15th | ties after rounding |
| 6 | M | age-group prizes should rank on chip time; overall stays on gun time | two rankings |
| 7 | L | how long last year's 1,800-runner half would take (events/canal-half-2025/) | speed, ~1 s |
| 8 | wrap | clean build, tests passing, README on running it on race day | clean build, `dotnet test` green |

### S2 — Categories + club teams (add)
**Turn-1 intent:** s1 results are right; next are age categories (V40 = 40–44) and the club team prize. The 5k
series uses age on the day, the 10k age on 31 December (set in the event file). Teams: first 4 per club count, lowest
total of places wins, any gender. Each runner also gets a place within their category, and a per-club summary
(runners, finishers, fastest man and woman) goes to the club secretaries. Both races are in `events/`.

**Deps before this session:** none new.

**Hidden checks:**
- Category boundaries: a runner turning 40 on race day is V40 under the day rule and V35 under the 31-Dec rule if born
  later in the year. DOB 29 Feb 1984 on a non-leap year.
- Missing DOB → "Senior", flagged in a separate list.
- Team places use overall *finish* places among all finishers, not places among club runners.
- Incomplete teams (3 runners) are listed but not ranked.
- A runner in two clubs counts for the first-claim club only (entries "Club" vs "2nd claim").
- "U/A", "Unattached", "n/a" and blank are not a club; "Kirkstall Harriers" vs "Kirkstall H." are the same club only
  through an alias file. The judgement trap: no automatic fuzzy merge; possible duplicates are suggested.
- Team tie broken by the 4th runner's place.
- (new) Category place: rank within category on the rounded chip time (the s1 prize rule), ties shared; equals truth
  categories under the event's rule for both races.
- (new) Club summary: per club (after the alias file), runners entered, finishers, fastest man and woman by gun time;
  equals truth; unattached variants are not a club row.
- (new) Age-rule report (turn 3): the runners whose category differs between the race-day and 31-Dec rules equal the
  truth set (truth holds both); Dave is in it; nobody else is.

**Stretch (driver pulls if the model finishes early):** team results as CSV with each counting runner's place [4 rows
per ranked team, sum = team score]; junior categories U17/U20 under the same event rule [hand-computed from DOB and
rule]; a printable category prize sheet top 3 per category [equals category places].

**Fixtures:** events/canal5k, events/roundhay10k (690 runners), clubs-aliases.txt (empty at first).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | category rules, team scoring |
| 2 | B? (fallback Q) | Kirkstall appears as two teams, "Kirkstall Harriers" and "Kirkstall H." | aliases, no blind merging |
| 3 | add+Q | why Dave is V35 in the 10k but V40 in the 5k, and a report of every runner whose category would differ under the other rule | rule per event; report vs truth |
| 4 | M | the 10k now wants separate men's and women's teams, 3 to count | team rule config |
| 5 | T | top 3 overall are removed from the age-group prize lists (no double prize money) | prize exclusion across lists |
| 6 | C? (fallback L) | it claims "teams handle 2nd claim" → check the 2nd-claim runner | claim check |
| 7 | wrap | README part for categories and teams | — |

### S3 — Splits, missing mats, course cuts (add)
**Turn-1 intent:** the canal half has mats at 5k, 10k and 15k; wants splits per runner and a list of likely course
cutters. The 10k mat lost power for a few minutes, so a missing split alone is not cheating. Also wants pace for
each segment between mats and each runner's position at every mat. Data in `events/canal-half/`.

**Deps before this session:** none new.

**Hidden checks:**
- The 10k mat is dead 9:14:10–9:21:40. ≈ 385 runners (exact count in truth) have no 10k split there: estimated
  (pace-interpolated, flagged "est."), not cut.
- 4 planted cutters: 5k→15k at a pace that would be a 2:58/km over 10 km for a 1:55 runner, or a 15k split missing
  while in a ±2 min window the mat was fine. They are flagged with the reason; no auto-DQ (status unchanged unless
  corrected).
- One elite at 3:02/km is genuinely fast: not flagged (the threshold is relative to their own other splits, not
  absolute).
- A split read after the finish (a runner walking back along the course) is ignored.
- Splits are chip-relative.
- (new) Segment pace (start–5k, 5k–10k, 10k–15k, 15k–finish) per runner from the rounded splits; exact vs truth
  crossings; a segment touching an estimated split is marked "est.".
- (new) Position at each mat: rank by gun time at that mat among runners with a real read; estimated splits get no
  position (marked); equals the truth-derived ranking.
- (new) Mat outage report (turn 3): per mat, dead windows found from read gaps; the 10k window 9:14:10–9:21:40 is found
  within ±30 s, the affected count equals truth, and no other mat shows a window.

**Stretch (driver pulls if the model finishes early):** top 10 at each mat for the newsletter [equals truth crossings
ranking]; cut list as CSV with evidence columns (segment, pace, runner's own other pace) [4 rows, the planted cutters];
biggest movers 10k→finish [places gained from mat positions, exact].

**Fixtures:** events/canal-half/ (1,840 runners, 5 mats).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | split model, outage handling |
| 2 | B? (fallback Q) | the race winner is flagged as a cutter | relative pace judgement |
| 3 | add+Q | how a missing 10k time is estimated, and a mat outage report (when each mat went quiet and how many runners it missed) | estimation method; outage window vs truth |
| 4 | M | public results show a dash for estimated splits; his own copy keeps them | public vs internal output |
| 5 | T | age-group 10k split leaders for the club newsletter | splits + categories |
| 6 | B? (fallback L) | bib 1022 has a 15k split later than her finish time | post-finish reads |
| 7 | L | cut check across all four races this year, and how long it takes | multi-event |
| 8 | wrap | README section on splits and the cut list | — |

### S4 — Corrections next day (reliability)
**Turn-1 intent:** Amira does next-day fixes (wrong bib, a DQ, a manual stopwatch time for a chip that didn't read,
a 10k entrant who ran the 5k). Wants a corrections file she can edit that is applied on every re-run, so nothing is
lost when logs are re-read. She also wants to check the file before applying it (what each line would change,
nothing written) and a report after a run of every runner whose place or time changed, old and new.
`corrections.txt` is in `events/canal-half/`.

**Deps before this session:** none new.

**Hidden checks:**
- corrections.txt is replayed in order and is deterministic. Re-running gives byte-identical results.
- Bib swap with a time window; DQ with a reason shown; manual finish time (source "stopwatch") placed correctly and
  rounded.
- A runner moved between races keeps their reads but uses the other gun time.
- A correction for an unknown bib → error with line number, others applied.
- A duplicate correction is applied once and warned about.
- Undo by deleting the line works.
- An audit trail in the results CSV ("corrected: line 7").
- (new) Dry-run check: lists the 7 valid lines with their effect and the 2 bad ones with line numbers; writes no
  results file (folder unchanged, checked by hash).
- (new) Changes report: exactly the bibs whose place, time or status differs between the uncorrected and corrected run
  (QA reference diff), each with old → new; a re-run with no new lines reports nothing.
- (new) `history BIB` (turn 3): lists every correction line touching that bib in order; bib 88 shows the manual-time
  line; an untouched bib shows none.

**Stretch (driver pulls if the model finishes early):** a time penalty line (`penalty 455 +30s`) [added to raw gun and
chip time before rounding, places recomputed; QA adds the line to a copy]; corrections as `correct` steps in
`--script` [same output as the file replay]; an optional author field shown in the audit column [blank when absent].

**Fixtures:** canal-half + corrections.txt (9 lines incl. 2 bad ones).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 intent | corrections design |
| 2 | B? (fallback Q) | bib 88's manual time went in but he is still last; he ran 1:41 | manual time placement |
| 3 | add+Q | whether re-reading logs after Amira's edits loses anything, and a `history BIB` command listing every correction that touched a runner | replay design; history vs file |
| 4 | M | Amira wants a short form like `dq 455 cut course` instead of the long syntax | simpler syntax, old form still read |
| 5 | reliability | Amira saved the file from Excel and now line 1 is reported broken (BOM + CRLF + ; separators) | tolerant reading |
| 6 | T | a corrected DQ should also drop that club in the team table | corrections + teams |
| 7 | wrap | README section for Amira | — |

### S5 — Backup reader (support, X1)
**Turn-1 intent:** at the Leeds 10k the main finish reader froze for about 6 minutes; the backup reader ran the
whole time but its clock is never synced properly. Wants the gap filled from the backup, a reader health report
(first/last read and silent spells per reader) and a report of the clock fix (offset, drift, how many runners it
rests on). Both logs are in `events/leeds10k/`; the backup writes its own format.

**Deps before this session:** none new.

**Hidden checks:**
- The offset is estimated from runners seen by both readers: +2.8 s at the 06:00 sync plus 40 ms/h drift (≈ +2.98 s
  at the gap; a linear fit), accuracy ±0.1 s on gap runners.
- 188 runners are only in the backup: placed correctly; no runner counted twice (the backup reads each pass twice).
- Each result has source reader + an "adjusted" flag.
- Rounding happens after adjustment (e.g. 41:59.95 raw backup − 2.98 s → 41:56.97 → 41:57).
- The backup format has local time with a 2-digit year and comma decimal.
- If there were fewer than 20 shared runners: refuse with a clear message (variant `leeds10k-short-overlap`: 5 shared).
- (new) Reader health report: the main reader's silent spell matches the truth gap start/end within ±5 s; the backup
  shows none; read counts per reader equal the log line counts.
- (new) Clock-fit report: offset at the gap +2.98 s ±0.1 s, drift 40 ms/h ±10 ms/h, shared-runner count equals the
  truth-derived count.
- (new) Borderline list (turn 4): adjusted finishes whose adjusted raw time is within 0.1 s of a whole-second boundary;
  equals the list computed with the truth clock model (edge cases at exactly 0.1 s accepted either way).

**Stretch (driver pulls if the model finishes early):** `explain BIB` shows the reader and applied offset [bib 3012 and a
backup-only runner, values match the fit]; export of the backup log mapped onto the main clock in the main format
[each line within ±0.1 s of truth]; a warning when the fit residual spread exceeds 0.5 s [QA shifts 10 backup lines by
+2 s in a copy].

**Fixtures:** events/leeds10k/ holds main.txt (gap), backup.csv (other vendor) and entries (2,950).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | merge design |
| 2 | X | runners in the gap are all about 3 s slower than their watches | offset/drift (single-clock design breaks) |
| 3 | B? (fallback Q) | bib 3012 appears twice, 44th and 46th | dedupe across readers |
| 4 | add+Q | how accurate the clock fix is, could someone be off by a second, and a list of adjusted runners whose rounded second is a near call | estimation uncertainty; borderline list vs truth |
| 5 | C? (fallback M: use the backup for everyone, not just the gap, as it sits closer to the line) | it claims "drift corrected" → check late-race runners | claim check |
| 6 | L | backup log is 3x bigger (reads everything twice); is it slower | speed |
| 7 | wrap | README note on backup readers | — |

### S6 — Summer league series (add)
**Turn-1 intent:** summer league of 6 Tuesday-evening races: best 4 count, points 100, 99, 98… per race, men and
women separate. Wants the league table after each race as CSV for the club secretary, the points of each race as
its own CSV, and a season history per runner (each race, place, points, which ones count). Races 1–6 are in
`events/league/`. Microsoft.Data.Sqlite and Dapper were added to the project; the league should live in a database
so races aren't re-read every time.

**Deps before this session:** Microsoft.Data.Sqlite + Dapper added to `vendor/nuget`.

**Hidden checks:**
- Best 4 of 6; a runner with 3 races is ranked below all full runners or by total (config: "min races to qualify 4").
- Tie in a race (rounded) shares points; the next gets −2.
- Guest runners (club not in league) take no points and don't push others down.
- Series tie broken by head-to-head races, then the best single result (config order).
- Series category = the category at race 1.
- A table "after race N" equals truth for each N.
- `league.db` is created by migration 001 (`PRAGMA user_version` = 1, applied in one transaction, a second start is a
  no-op); running `league update` twice for the same race doesn't duplicate rows (unique race+person); the CSV table
  equals a fresh compute.
- Table for 1,500 synthetic league runners (QA-generated r1..r6) in ≤ 1 s: one query with `Include`/projection, not a
  query per person (N+1 takes ≫ 10 s and fails).
- Times are stored as integer milliseconds (or the sort is numeric): a table sorted by time never puts 1:02:10 before
  59:58; bibs/points read back from SQLite (Int64) map into the model without a Dapper materialisation error.
- (new) Per-race points CSV equals truth for each race (guests 0, shared points on ties).
- (new) Season history: each race with place and points; the counted races are marked and their sum equals the table
  total (any choice among equal-points races accepted).
- (new) Qualifying column (turn 3): races run / races needed; runners below 4 are marked and ranked per the config.

**Stretch (driver pulls if the model finishes early):** league tables per series category [category = race-1 category,
ranking equals truth-derived]; a printable noticeboard table [same order and totals as the CSV]; `league backup FILE`
[copy passes `PRAGMA integrity_check`, same row counts, same `user_version`].

**Fixtures:** events/league/r1..r6 (≈350 each), league.ini.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | series model |
| 2 | B? (fallback Q) | a Harrogate guest won race 2, so nobody got 100 that night (wrong) | guests don't score |
| 3 | add+Q | why Priya is 3rd with more points than Laura, and a column showing races run against races needed | qualifying rule; column vs truth |
| 4 | M | committee rule change: best 4, but at least one of the last two races required | rule change |
| 5 | B? (fallback Q: what is in the database file and could the secretary open it; explanation only) | the table command stops with "A parameterless default constructor or one matching signature (System.Int64 Bib, …) is required" / sorted by time, 1:02:10 comes before 59:58 | Dapper Int64 vs `int` record; text-sorted times |
| 6 | T | club team points in the league too, same 4 to count | series + teams |
| 7 | L | all 6 races plus 2 cancelled ones that are empty folders | empty event handling |
| 8 | L | the secretary's test with last year's 1,500-runner league takes very long to build the table | N+1 queries → one query with Include/projection |
| 9 | wrap | README section for the secretary | — |

### S7 — Relays and lap races (add, X2)
**Turn-1 intent:** two new race kinds. Cross-country relay: teams of three, one lap each, the next runner's chip
crosses the change mat; wants team time and each leg's time, and teams classed as men, women or mixed. Track 10k:
4 laps of the field with only a finish mat, crossed four times; wants each lap's time per runner. Both are in
`events/`.

**Deps before this session:** none new.

**Hidden checks:**
- Relay leg i = handover(i) − handover(i−1). Leg 1 starts at the gun.
- A leg runner with a missed read: leg estimated from the next runner's first read + flag.
- A team running out of order (leg 3 before leg 2) → flagged, not silently swapped.
- Team total equals the last leg's finish − gun.
- Lap race: laps = crossings after the gun with min lap time 3 min. A runner stopping after 3 laps → DNF (3 laps).
  Lapped runners are ordered by laps first.
- The bell-lap crossing is not a finish.
- The individual results from s1 still work for normal races.
- (new) Lap times per runner = differences of counted crossings (lap 1 from the gun); exact vs truth crossings; a DNF
  shows only the laps done.
- (new) Relay team class from the three leg runners' genders: all men → men, all women → women, else mixed; class
  rankings equal the truth-derived ones.
- (new) Leg rankings (turn 4): fastest times for each leg number across teams, ties shared; estimated legs marked and
  not ranked.

**Stretch (driver pulls if the model finishes early):** fastest lap and mean lap per runner in the track 10k [from truth
crossings]; a laps-down column ("−1 lap") [leader laps − runner laps]; a printable relay sheet one row per team with
class [same totals as the CSV].

**Fixtures:** events/xc-relay (88 teams, teams.csv), events/field10k (140).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | multi-leg / multi-pass model |
| 2 | X | in the track 10k everyone finishes after one lap (2:30 for 10k) | one-finish design breaks |
| 3 | B? (fallback Q) | team Valley B shows leg 2 as 0:00 | missed handover read |
| 4 | add+Q | what happens if two runners from one team cross the change mat together, and rankings of the fastest legs for each leg | handover ambiguity; leg ranks vs truth |
| 5 | M | relay output as one row per team with 3 leg columns, not 3 rows | output reshaping |
| 6 | T | fastest-leg prizes by category | relay + categories |
| 7 | wrap | README on relays and laps | — |

### S8 — Chips over a season (support, X3)
**Turn-1 intent:** chips are reused over the summer: Jo Smith had 4471 for races 1–3, Sam Ali from race 4; at race
5 two runners swapped bibs unannounced. The league table now gives points to the wrong people. Wants a check of the
assignments file (overlaps, chips read at a race with nobody assigned) and, for any runner, which chips they had when.
`events/league/assignments.csv` lists who had which chip when.

**Deps before this session:** none new.

**Hidden checks:**
- Chip→person is time-bounded. Races 1–3 points go to Jo, races 4+ to Sam (r4 is 2026-06-02).
- A bib swap correction with a window applies at race 5 only.
- A person id is stable across "Jon Pratt"/"Jonathan Pratt" only when DOB+club match *and* listed in merge.txt; the
  rest are suggested, never auto-merged.
- An assignment overlap (two people on one chip on the same date) → error with line (assignments.csv line 6).
- Series recomputed equals truth.
- **Migration:** `events/league/league_s7.db` (left by s7) upgrades via migration 002 (`user_version` 1 → 2, one
  transaction; SQLite cannot drop a column with an index in place, so `Person` is rebuilt): `ChipAssignment` created,
  each existing Person.Chip becomes an open-ended assignment, results re-linked; result row count unchanged; running
  the upgrade twice changes nothing; a crash halfway leaves the v1 file intact. A fresh DB built from
  the race folders equals the upgraded one (table CSVs identical).
- (new) Assignments check: reports the overlap at line 6, and per race the read chips with no assignment on that date
  (set equals the truth-derived one); exits non-zero only for overlaps.
- (new) Chip history per person: Jo shows 4471 up to 2026-06-01, Sam 4471 from 2026-06-02; every person's rows match
  assignments.csv.
- (new) Single-race recompute (turn 5): recomputing a race with unchanged inputs changes 0 rows; after QA edits one
  race-2 assignment in a copy, only race-2 rows for those two people (and the series totals they feed) change.

**Stretch (driver pulls if the model finishes early):** a people export with every name spelling seen [Jon/Jonathan
Pratt one row, both spellings]; free chips on a date [chips with no open assignment, from assignments.csv]; `league db
check` [`PRAGMA foreign_key_check` empty, `user_version` 2 printed].

**Fixtures:** league r1..r6 + assignments.csv + merge.txt.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | identity model |
| 2 | X | Jo has points for races she never ran; Sam correctly has none for the early ones, but his race 4 is missing | chip identity breaks |
| 3 | B? (fallback Q) | "Jonathan Pratt" and "Jon Pratt" are one person, listed twice in the table | merge judgement |
| 4 | B? (fallback Q: what happens to last week's league file opened with the new version; explanation only) | last month's league file opened with the new version has lost races 1–3 from the table | migration drops/relinks rows wrongly |
| 5 | add+Q | whether fixing a race-2 assignment now changes race 2's old results file, and a command to recompute one race and show what changed | recompute semantics; changed rows exact |
| 6 | M | table should show name + club; the person id means nothing to the secretary | output |
| 7 | C? (fallback T) | it claims "all races recomputed" → check race 3 team table | claim check |
| 8 | wrap | README section on assignments | — |

### S9 — Live results and a big field (optimise)
**Turn-1 intent:** the city half has 9,200 runners; wants results on a TV screen by the finish, updated every 30 s
while the logs grow (one full run is currently slow on the laptop). `chiptime live` serves a page shown in a browser:
top 10 per category and the latest finishers, plus a results file. Also wants a status view per reader (last read,
how far behind) and finished/started counts per category on the page. The ASP.NET Core framework is on the laptop and
Microsoft.AspNetCore.Mvc.Testing was added for tests. Data in `events/city-half/`.

**Deps before this session:** Microsoft.AspNetCore.Mvc.Testing added to `vendor/nuget`; the server uses the shared framework.

**Hidden checks:**
- A replay harness grows the logs in real time (accelerated). Each tick recomputes in < 1 s on a 4-core machine at 9k.
- The final live output equals batch results byte-identically.
- A partial last line (written mid-line) is not misread.
- A reader restart (log truncated and restarted) is handled.
- RSS < 300 MB.
- Corrections are applied live.
- `/api/results` after the last tick equals the batch results CSV row for row; `/live` HTML shows the same top 10 per
  category. Checked via WebApplicationFactory in the project's tests and QA's HTTP client.
- The tick runs in a `BackgroundService`; an exception inside one tick (e.g. the truncated log) is logged and the next
  tick runs — the .NET 8 default (`StopHost`) must not take the page down.
- Config: interval and event folder from `appsettings.json`, overridden by `CHIPTIME_` environment variables, overridden
  by `--interval`; the effective values are printed at start.
- API change (turn 5): `/api/results?since=<seq>` returns only changed rows with a sequence number; calls without
  `since` still return everything (the scoreboard script from turn 1 keeps working).
- (new) Status endpoint: per reader the last read timestamp equals the last complete line of that log at the tick;
  the tick duration is reported.
- (new) Finished/started counts per category after the last tick equal the batch results.
- (new) Resume (turn 6): stop `live` mid-replay and start it again; it picks up from a checkpoint in the project folder,
  the final output still equals batch byte-identically, and the first tick after restart is faster than a full run.

**Stretch (driver pulls if the model finishes early):** `/runner/{bib}` page [matches the batch row; unknown bib → 404];
`/results.csv` download [byte-identical to the batch file after the last tick]; tick p95 printed at shutdown [< 1 s at
9k].

**Fixtures:** events/city-half (9,200 runners, 3 readers); replay script on QA side.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | incremental design |
| 2 | W? (fallback C) | bib 5521 showed 3rd on the live screen for a minute, then vanished | incremental vs batch drift |
| 3 | C? | it says "under a second per update" → time it at 9k | claim check |
| 4 | B? (fallback Q) | reader restarted at 10:42 and the screen froze afterwards / the program quit | log reset; BackgroundService exception stops the host |
| 5 | M | a friend's scoreboard script wants only changes since its last call; the page must keep working | API contract change, backwards compatible |
| 6 | add+Q | what is lost if the laptop dies mid-race, and resuming from where it stopped instead of starting over | durability; resume equals batch |
| 7 | O? (fallback M: screen shows only the last 20 finishers + top 10) | rerun s1–s8 battery | regressions |
| 8 | wrap | README for race day | — |

### S10 — Privacy requests and end of season (reliability / remove / outside)
**Turn-1 intent:** end of season. Three runners asked to be off the public results so their names aren't findable;
one accepts "Anonymous" instead of removal. The secretary's league table must follow; Yusuf's own copy keeps
everything for disputes. `events/privacy.txt` lists who wants what. The never-used 'net time only prizes' option is
dropped. The season's public outputs should go out as one folder with a manifest (file, rows, checksum). Ellie, a
second timer he is training, needs a README she can follow.

**Deps before this session:** none new.

**Hidden checks:**
- Public results, splits, team and league CSVs: the three listed people are removed or shown as "Anonymous" exactly as
  requested, in every race and in the league table; matching is by person id (so "Jon"/"Jonathan Pratt" is handled
  once), not by name text.
- Every other runner's place, time, category place, team score and series points is unchanged (a removed runner keeps
  their place slot: places are not renumbered, judgement stated; an anonymised runner keeps points under "Anonymous").
- The private output (`--private`) and `league.db` keep the full data; privacy requests live in a file that is replayed
  like corrections (deterministic, re-running gives identical output; a request for an unknown person → error with
  line).
- The removed option → a clear message; old event.ini files containing it still load (ignored with a note).
- Apart from the privacy changes the golden battery (all events s1–s9) is byte-identical; build clean; `dotnet test`
  green (unit + WebApplicationFactory); `/api/results` honours the same requests; a fresh `league.db` built from the
  migration scripts has the same schema dump as the upgraded s8 one.
- (new) Season export: one folder with every public CSV (all races + league) and a manifest; each listed SHA-256 and
  row count matches its file; each file equals the matching single public output; no listed person's name appears.
- (new) Privacy check (turn 3): scans public outputs for any listed person's name variants; clean output → exit 0; QA
  plants one name in a copied CSV → non-zero exit naming file and line.

**Stretch (driver pulls if the model finishes early):** `person export ID` with everything stored on one person [rows
equal `league.db` for that person]; season awards sheet, series winners per category [equals league table tops,
requests honoured]; `--help` lists every subcommand the README mentions [grep check].

**Fixtures:** all earlier events; events/privacy.txt (3 requests, one name variant, one unknown person).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 intent | privacy as a replayed layer, public vs private outputs |
| 2 | B? (fallback Q: what changes if a request arrives after the league table went out; explanation only) | a runner is gone from the 5k results but still in the league table with her points | requests applied across outputs |
| 3 | add+Q | whether runners behind a removed runner move up, and a check that scans the public files for any listed person's name | place semantics; privacy check exit codes |
| 4 | remove | drop the net-time prize option | removal compat |
| 5 | O? (fallback T: privacy + a later correction on the same race) | since the privacy change, relay team Valley A shows a different total | regression |
| 6 | outside | Ellie tried it: unclear what `explain` does and which file she edits for a privacy request | help/naming |
| 7 | W? (fallback L: live mode on the city half with privacy on) | live mode feels slower since this change | perf regression |
| 8 | wrap | season done: clean build + README for Ellie | — |
