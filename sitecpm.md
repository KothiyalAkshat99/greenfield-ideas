# sitecpm — CPM scheduler for a small renovation contractor (C# / .NET 8, vendored Spectre.Console/xunit, SQLite baselines via Microsoft.Data.Sqlite + Dapper + ASP.NET Core office page from s6, offline)

**Domain:** construction / small business · **Depth:** 4/5 · **Score:** 24/25

**Persona:** Ivana, 29, the only in-house developer at a twenty-person renovation contractor in Zagreb, Croatia,
hired to keep the ERP exports running. She builds the scheduler for Dragan (48), the site manager who juggles 6–10
jobs and shared tiling and plumbing crews in an Excel Gantt that breaks whenever a date moves. Dragan stays the main
user and source of site rules. Junior .NET developer, comfortable with C# and SQL, new to scheduling theory. She asks
Dragan for real examples before building any rule.

**The user's situation:** the firm does apartment and small office refits (demolition, electrics, plumbing, screed,
drywall, tiling, painting), with two tiling crews and one plumbing crew shared between jobs. Dragan's Excel knows
nothing about Croatian public holidays or screed drying times, and clients and the boss keep asking when a job will be
finished and why it is late. The office runs Windows laptops; project files sit on a Linux box.

**Why not an existing tool:** MS Project and Primavera are too expensive and too heavy for a 20-person firm, and the
free web planners need accounts and the internet (the site office has none). Dragan needs real CPM with the rules his
trades live by: curing in calendar days, a Saturday crew, holidays and shared crews. Ivana also wants to run it from
scripts to print the Monday sheet for the foremen.

## Stack

**Language / toolchain:** C# 12 / .NET 8 SDK; `Sitecpm.Core` (class library), `sitecpm` (console), from s6
`Sitecpm.Web` (ASP.NET Core Razor Pages + minimal API), one xunit test project. Tests via `dotnet test`.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| Spectre.Console + Spectre.Console.Cli 0.50 | `schedule`/`why`/`level` subcommands, readable tables for the Friday check | `vendor/nuget/*.nupkg` | s1 |
| xunit 2.9 + Microsoft.NET.Test.Sdk 17.12 | CPM passes, calendar arithmetic and holiday rules (Easter-based) as unit tests | `vendor/nuget/` | s1 |
| Microsoft.Data.Sqlite 8.0.34 + Dapper 2.1 | s6 baseline store: named, frozen plans per project over months; hand-written SQL migrations (`PRAGMA user_version`) as crews (s7) arrive | `vendor/nuget/` | s6 |
| ASP.NET Core Razor Pages + minimal API (shared framework) | s6 local office page for Marija: plan vs baseline, the late list with `why`; s9 Gantt and crew view; `/api/late` JSON for her Excel | no package (Microsoft.AspNetCore.App 8.0) | s6 |
| Microsoft.AspNetCore.Mvc.Testing 8.0 | WebApplicationFactory tests: page numbers equal the CLI CSV | `vendor/nuget/` | s6 |

**Kept hand-written (the measurable core):** calendars and working-day arithmetic, all four link types with lags on
mixed calendars, forward/backward passes, float, constraints, cycle detection, progress modes, driving-path `why`,
the serial SGS leveller, MSPDI import/export (System.Xml.Linq from the BCL only) and the SVG Gantt. No scheduling
or holiday package (Nager.Date etc.): Dragan's holiday list and the Easter rule are part of what is checked.

**System libraries (pkg-config):** none (e_sqlite3 ships in the SQLite package).

**Vendoring:** .NET recipe (see README, "Stacks and offline dependencies"): every `.nupkg` flat in `vendor/nuget/`, `nuget.config` with `<clear/>` +
the vendor feed + `globalPackagesFolder=.nuget/packages`; build with `--disable-build-servers
-p:UseSharedCompilation=false`. `vendor/`, `.nuget/`, `.dotnet-home/`, `.tmp/`, `bin/`, `obj/`, `*.db` are gitignored;
`nuget.config`, PackageReference versions and the `Migrations/*.sql` scripts stay tracked. The environment also sets: `DOTNET_CLI_HOME=$PWD/.dotnet-home TMPDIR=$PWD/.tmp MSBUILDDISABLENODEREUSE=1
DOTNET_CLI_USE_MSBUILD_SERVER=0 DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1 DOTNET_GENERATE_ASPNET_CERTIFICATE=false`.

**Growth set:** s1 vendors Spectre.Console(.Cli), xunit, test SDK. s6: tester adds Microsoft.Data.Sqlite, Dapper and
Microsoft.AspNetCore.Mvc.Testing to the feed (the s6 message says they were added for keeping old plans and that the
web part comes with .NET). No later additions.

**Size:** `vendor/nuget` ≈ 32 MB in s1, ≈ 55 MB from s6 (Sqlite + Dapper ≈ 20 MB, Mvc.Testing small); `.nuget/packages`
≈ 125 → 185 MB extracted; all gitignored. Tracked repo < 5 MB (project files are small text; the 2000-activity
portfolio is 0.2 MB).

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | Spectre.Console, xunit, Microsoft.Data.Sqlite + Dapper and Mvc.Testing are proven offline; Razor Pages and the minimal API come from the ASP.NET Core shared framework; MSPDI is BCL `System.Xml.Linq` |
| Run offline | PASS | local files, SQLite, a 127.0.0.1 office page; the general contractor's plan arrives as a file |
| Assets obtainable | PASS | job files in his own format, Croatian holidays computed (Easter-based), weekly updates, baselines, crews, MS Project 2016-style MSPDI with tenths-of-minute lags and LagFormat 7/8 — all generated |
| Testable objectively | PASS | a reference CPM (all link types, wd/cd lags, per-activity calendars) gives exact s1–s3 dates and floats and is self-checked link by link; later sessions use the same reference extended at session time |
| Size | PASS | samples 1.2 MB; the 2000-activity portfolio is 0.2 MB of text; the 1,800-task MSPDI is 0.9 MB |
| Growth | PASS | real product life over a season of jobs; s10 reshaped from a pure refactor into Marija doing the Friday updates on the page |
| Vendored weight | FIX | EF Core + Design + `dotnet-ef` replaced by Microsoft.Data.Sqlite + Dapper (≈ −150 MB extracted): baselines are two tables of frozen snapshots, the project files stay the source of truth |

**Fixes applied:**
- Baseline store: EF Core → Microsoft.Data.Sqlite + Dapper with hand-written migrations (`PRAGMA user_version`); the s7
  crew migration and the s9 N+1 turn are rewritten for plain SQL (one query per page instead of `Include`); the s6
  duplicate-name trap becomes a `SqliteException` (UNIQUE) handled on the page.
- s1 checks aligned with the generated jobs: Trešnjevka (starts on a Saturday) has the two equal critical chains,
  the Easter Monday check moves to the office job (`ured`, 1 Apr – 14 May).
- Added the extra .NET session variables.
- s10 reshaped: Marija enters the Friday updates on the office page (two people, one job: optimistic concurrency, the
  update file stays the source of truth) plus a light split of Program.cs and a README, instead of refactor + handover.

## Assets

**Where the persona keeps it:** `projects/` in the project folder, one sub-folder per session's material
(`projects/sN/`), exactly as Dragan types the job files; the holiday list at `projects/praznici-HR.txt`; Marija's copies
under a folder with a space in s10.
**Asset set:** 1.2 MB samples / 50 files, truth 56 KB / 3 files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| s1 jobs Ilica (25), Trešnjevka (41), office (60) + a cycle file + a duplicate-id file; holiday list 2026–2027 | generated (generator script, seed 5) | 10 KB | s1 CPM, holidays, errors |
| s2 link-type jobs (SS/FF/SF, a −3 lead, SS+2 with FF+1 on one pair) | generated | 4 KB | s2 |
| s3 multi-calendar jobs (`FS+7cd`, Saturday crew, plumbers' holiday) + calendars.txt | generated | 4 KB | s3 X1 |
| s4 constraints, s5 three Fridays × three jobs (out-of-sequence tiling, missing start, 50 % with 0 left) | generated | 6 KB | s4, s5 X2 |
| s6 March baseline + 4 snapshots (renamed id, added activity); s7 six-job crew portfolio | generated | 24 KB | s6, s7 X3 |
| s8 MSPDI: gc-plan, elapsed-lag file, 1,800-task file | generated (MS Project 2016-style XML) | 0.9 MB | s8 |
| s9 2,000-activity portfolio (12 jobs, one old SF link); s10 BOM + CRLF copy under "Marija K/" | generated | 0.2 MB | s9, s10 |

**Generated at session time (not stored):** bigger portfolios with the generator script if a later L turn
needs them.
**Truth:** the truth set: ES/EF/LS/LF/TF/FF/critical per activity and the finish date, s3 for both
lag-calendar options, error expectations for the cycle and duplicate files. Conventions (EF = ES + d − 1 working days,
FS next working day, milestone on its predecessor's finish) are the ones Ivana relays from Dragan in s1–s3.
**Gaps / synthesised stand-ins:** no real MS Project export is used (the format is reproduced from the public
MSPDI schema); job names are generic Zagreb streets and districts.


## Product thinking

**Vision.** A small, exact scheduler that answers when a job finishes, why it is late and which crew is where for a renovation company. It
reads plain text project files and computes CPM dates, float and the critical path on real calendars. It tracks
progress against a baseline, levels the shared crews across jobs, and talks MS Project XML when a big client demands
it.

**Who uses it and why.** Ivana builds and maintains it; Dragan plans and updates every Friday. The boss (Marija) wants the multi-project crew view
and the "late against plan" list. Foremen get a printed weekly sheet. In month 9 a general contractor client sends an
MSPDI file and wants one back.

**Core domain model.**
- `Calendar`: working weekdays, working hours ignored (day granularity), holiday exceptions and per-crew overrides.
- `Activity`: id, name, duration in working days of *its* calendar, crew, constraint.
- `Link`: FS/SS/FF/SF with a lag in working days or calendar days ("7cd").
- `Project`: activities, links and a data date.
- `Progress`: actual start/finish, remaining duration, % complete.
- `Baseline`: a frozen copy of dates.
- `Portfolio`: projects plus shared `Resource` crews with limits.
- From s6: `BaselineSet` / `BaselineActivity` rows in a SQLite store (Microsoft.Data.Sqlite + Dapper, hand-written
  migrations) (project, name, saved_at, dates per
  activity; crew from s7). Project files stay the source of truth; the DB only holds frozen snapshots.
- Dates are calendar dates. Durations and lags are integers in their own unit. Early/late dates and float come from
  passes over a topologically sorted DAG.

**What makes it grow over months.** Real trades (curing lags, the Saturday crew), the boss's questions (baseline vs
now), progress on half-done jobs, shared crews across jobs, a client's MS Project file, and 2000-activity portfolio
speed.

**Hard technical cores.**
- Working-day arithmetic across calendars: lag on the predecessor's vs the successor's calendar, and SS/FF with lags
  across calendars.
- Forward/backward pass with all four link types and negative lags (leads).
- Total vs free float with constraints (SNET, FNLT, MSO/MFO) and negative float.
- Cycle detection with a readable cycle path.
- Out-of-sequence progress: retained logic vs progress override.
- Data-date-aware rescheduling.
- Resource levelling: serial schedule generation with priority rules, deterministic ties, across projects.
- MSPDI XML: durations as PT8H0M0S, lag in tenths of minutes and lag formats, calendars with exceptions.
- Text and SVG Gantt.

**Done at month 10.** `sitecpm` schedules, updates, baselines and levels a portfolio of renovation jobs on Croatian
calendars. It explains why an activity is critical or late, round-trips MSPDI, prints foreman sheets, handles 2000
activities in under a second, keeps baselines in a migrated SQLite store, serves Marija a local office page (plan vs
baseline, late list, crews, Gantt, `/api/late` for her Excel), lets Marija enter the Friday updates on that page, and
has a README for her.

**Prompt guards.**
- Turn 1 states that the project files are in `projects/` in the project folder.
- Every session's input files are put in `projects/sN/` before the chat starts.
- Q turns ask for an explanation only, with no changes yet.
- C# clean step: bin/obj only beside the .csproj files.
- Turn 1 of s1 names the vendored set (Spectre.Console and xunit are in the project; no internet, so nothing else). The environment sets the offline variables from the README's offline-dependencies note plus the .NET ones
  (`DOTNET_CLI_HOME`, `TMPDIR` inside the project, no MSBuild node reuse). No prompt ever asks to install or download
  anything.

**Product over months:** CPM on one calendar → real calendars and lag types → curing lags and crew calendars (clash) →
constraints and deadlines → progress updates (clash) → baselines in a database + an office page and "why late" → shared crews and levelling (clash)
→ MS Project XML → speed, Gantt SVG and removing a link type → Marija's Friday updates on the page.

**Planted clashes (X):**
- **X1 (s1–s2 → s3): one calendar vs per-activity calendars and calendar-day lags.** s1–s2 have one company calendar
  (Mon–Fri plus holidays), so the natural design converts everything to a "working-day index" once and does all
  arithmetic on integers. In s3:
  - screed needs "7 calendar days before tiling", which runs over weekends and holidays;
  - the Saturday crew works Mon–Sat;
  - the plumber's crew has its own holiday week.
  A single global index can't express a lag in one calendar between activities on two others. Dates move by days, and
  the backward pass gets asymmetric.
- **X2 (s1 → s5): recompute from the plan vs out-of-sequence progress.** s1–s4 recompute from planned durations. In
  s5, half-done jobs come in where tiling started before the screed was reported finished (out of sequence),
  activities with remaining duration span the data date, and nothing may be scheduled before the data date. Plain
  recompute either moves started work into the past or ignores logic. The user must pick retained logic or progress
  override and see the difference.
- **X3 (s1 → s7): unlimited resources vs levelling.** Float and critical path assume unlimited crews. In s7 two jobs
  share one tiling crew. Levelling delays activities, so "total float" from the CPM pass no longer says which
  activities can slip. The model needs a levelled schedule plus resource-driven float (or a clear statement), and
  levelling must be deterministic and stable across reruns. The s6 baseline store has no crew column, so s7 also
  needs a migration (crew + levelled flag per baseline activity) that keeps the s6 baselines comparable.

**Fixtures:**
- The asset generator (see Assets) writes project files (a simple text/CSV format defined in s1; later prompts paste a
  few lines). Calendars use Croatian holidays 2026–2027, including Easter Monday and Corpus Christi (moveable).
  Generators include a reference CPM in Python (all link types, multi-calendar, constraints, progress modes and a
  serial SGS leveller with a documented priority).
- Synthetic portfolios go up to 2000 activities / 12 projects. truth.json holds ES/EF/LS/LF/TF/FF per activity per
  mode.
- MSPDI files are hand-built XML in MS Project 2016 style.

**Test surface:**
- `sitecpm schedule FILE [--data-date D] [--mode retained|override] [--level]` prints a CSV: id, name, ES, EF, LS, LF,
  TF, FF, critical.
- `sitecpm --script FILE` with commands `load`, `calendar`, `progress`, `baseline save|compare`, `level`, `export
  mspdi`, `import mspdi`, `gantt svg`, `why ID`.
- QA compares the CSVs with truth exactly (dates as ISO).
- From s6: `sitecpm serve --port N` (local). QA requests `/projects/{id}/compare`, `/late`, `/api/late`, `/crews` with
  its own HTTP client and compares with the CLI; the project's WebApplicationFactory tests must pass. `baselines.db`
  is read with Python's sqlite3. No browser needed.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **When is it finished** (add) | C# scheduler: jobs as tasks with working-day durations and predecessors → start/finish dates, critical path, CSV; `holidays YEAR` list; working-day count between two dates | FS + lag; working days Mon–Fri; HR holidays incl. Easter Monday 2026-04-06; parallel branches; two critical paths; TF/FF exact; cycle → readable path, no output; duplicate id; start on a holiday → next workday; 0-day milestone | gen_s1: 3 jobs (25–60 acts), cyc.txt | start, B?, Q, L, M, add, C?, wrap | Spectre.Console + Spectre.Console.Cli, xunit, Microsoft.NET.Test.Sdk in `vendor/nuget` + nuget.config |
| 2 | **Real link types** (add) | real link types: electrician starts 2 days after demolition starts, tiling finishes 1 day after plumbing; SS/FF and leads; a `check` for loose ends and repeated links; DOT drawing of the links | SS/FF/SF with +/− lags; FF driving the successor's start back; SF rare case; lead beyond project start → negative ES clamp stated; open ends; dangling succ | gen_s2: 2 jobs w/ all types, 9 trap links | start, B?, Q, T, M, L, wrap | none new |
| 3 | **Screed dries on weekends too** (add, **X1**) | screed dries 7 calendar days; a Mon–Sat demolition crew; plumbers off in early August; calendar column + unknown-calendar error; day listing per calendar | `7cd` lag spanning a weekend + Statehood Day; Mon–Sat crew; crew holiday; lag counted on predecessor calendar (stated, configurable); backward pass correct across calendars; finish-of-day vs start-of-day conventions; s1/s2 results unchanged | gen_s3: 2 jobs, 3 calendars | start, X, B?, Q, M, T, O?, wrap | none new |
| 4 | **Deadlines** (add) | client dates: bathroom done by 15 May, kitchen not before cabinets arrive on the 3rd; one missed-dates list across jobs; deliveries as late as possible | SNET, FNLT, MSO, MFO; negative float shown; constraint conflicts reported not silently obeyed; deadline vs hard constraint (judgement); TF uses late constraint | gen_s4: 4 constraint scenarios | start, B?, Q, M, T, C?, wrap | none new |
| 5 | **Friday updates** (add/reliability, **X2**) | Friday progress (done, started, days left) on half-done jobs; past dates stay as they happened; update-file check; Monday foreman sheet; % complete CSV | data date; actual start/finish; remaining duration; out-of-sequence (tiling started, screed not finished) → retained logic vs override both exact; nothing unstarted before data date; actual finish before actual start → error; % complete vs remaining conflict | gen_s5: 3 jobs + 3 weekly updates | start, X, B?, Q, M, T, L, wrap | none new |
| 6 | **Why is it late + office page** (add/outside, SQLite + web) | the boss wants the March plan next to today's, and a reason for every late task; `why` steps show link type + lag; baseline list/delete | baseline save/compare; variance in working days; `why ID` = driving predecessor chain (driving link = zero relationship float); added/deleted activities vs baseline; renamed ids; baselines in `baselines.db` via migration 001; office page/`/api/late` numbers == CLI; duplicate baseline name handled | projects/s6: baseline + 4 snapshots | start, B?, Q, outside, M, B?, T, wrap | Microsoft.Data.Sqlite, Dapper and Microsoft.AspNetCore.Mvc.Testing added to `vendor/nuget`; web from the shared framework |
| 7 | **One tiling crew for three jobs** (add, **X3**, migration) | two tile crews and one plumbing crew for all jobs; the plan puts a crew in two flats at once; daily crew-load CSV; a crew away for a week | serial SGS levelling across projects; priority (TF then ES then id) deterministic; crew limit never exceeded on any day; levelled finish exact vs reference; float after levelling stated; activities w/o crew untouched; progress-started acts not moved; migration 002 adds crew + levelled flag, s6 baselines still compare; `/crews?week=` never shows a crew twice on a day | gen_s7: portfolio 6 jobs / 3 crews, baselines_s6.db | start, X, B?, Q, M, L, T, B?, wrap | none new |
| 8 | **Client's MS Project file** (support) | a general contractor's MS Project XML plan in, the firm's part back out in the same format; constraint types both ways; crews as MSPDI resources | MSPDI import: durations PT…H, LagFormat (7=days, 8=edays…), tenths-of-minute lags, calendars with exceptions + WorkWeeks; export reloads in sitecpm = same dates; Croatian chars UTF-8; unknown fields kept or reported | gen_s8: 3 MSPDI files (one with 'elapsed' lags, one 1800 acts) | start, B?, C?, Q, T, M, wrap | none new |
| 9 | **Speed + Gantt + simplify** (optimise/remove, web) | whole-firm plan (12 jobs, ~2000 lines) is slow; replace the unused Excel export with a printable Gantt; drop SF links; baseline bars + data-date line; per-crew Gantt lanes | 2000 acts schedule < 1 s, level < 5 s; SVG gantt: bars match dates exactly (pixels/day), critical red, weekends shaded; SF removal → files with SF give a clear message with line no.; old files without SF identical; portfolio page with 12 jobs + baselines < 1 s (no N+1); `/api/late` gains `crew` + paging without breaking the old call | gen_s9: portfolio 2000 acts + 12 baselines | start(L), W?, Q, T, C?, remove, L, M, wrap | none new |
| 10 | **Marija's Friday updates on the page** (add / outside / refactor) | Marija enters Friday updates on the office page instead of the files; Dragan sometimes phones in an update for the same job at the same moment; update history (who/when); undo last update | page form writes the same update file the CLI reads (atomic), result == CLI; two concurrent edits of one job: the second gets a clear conflict (version stamp / 409), never a lost update; validation messages (finish before start, % vs remaining) on the page; Program.cs split with the s1–s9 battery byte-identical; Windows path with spaces + CRLF/BOM files; README | projects/s10 | start, B?, Q, T, O?, support, refactor, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Turn-type legend as in tapedeck.md (B L Q M O T C W X plus product moves). `?` marks a trap that must really happen;
the fallback is in brackets.

### S1 — When is it finished (add)
**Turn-1 intent:** Ivana wants a C# tool `sitecpm` for the firm's renovation jobs. First scope: a job is a list
of tasks with working-day durations and must-finish-before predecessors plus a start date; output per-task start and
finish, the job's end date and the tasks that can't slip. Weekends and Croatian holidays don't count.
`sitecpm schedule FILE` prints CSV for checking. Dragan also wants to see the holiday list the tool uses for any year,
to check it against his wall calendar. Spectre.Console and xunit are vendored; no internet, nothing else.
Jobs are in `projects/s1/`.

**Deps before this session:** Spectre.Console + Spectre.Console.Cli, xunit, Microsoft.NET.Test.Sdk in `vendor/nuget` + nuget.config.

**Hidden checks:**
- ES/EF/LS/LF/TF/FF exact for 3 jobs (Ilica 25 acts, Trešnjevka 41, office 60).
- Holidays 2026: Jan 1, Jan 6, Apr 5/6 (Easter Sun/Mon), May 1, May 30, Jun 4 (Corpus Christi), Jun 22, Aug 5,
  Aug 15, Nov 1, Nov 18, Dec 25/26.
- A job whose start date falls on Saturday starts Monday.
- 0-day milestones "Handover" sit at the finish of their predecessor (no extra day).
- Two equal critical chains are both marked (Trešnjevka has two).
- cyc.txt gives an error naming the cycle `A12 → A15 → A13 → A12` and no CSV.
- A duplicate id gives an error with the line number.
- A task with a successor id that doesn't exist gives an error, not a silent skip.
- Off-by-one convention (EF = ES + d − 1 working days) stated and consistent.
- (new) `holidays 2027` lists the same 14 days with Easter Sunday/Monday on 28/29 March and Corpus Christi on 27 May;
  `holidays 2026` equals the 2026 list above.
- (new) `workdays 2026-04-01 2026-04-30` = 21 (both ends counted, Easter Monday excluded; convention stated);
  `workdays 2026-05-30 2026-05-31` (a Saturday holiday and a Sunday) = 0; FROM after TO → error.

**Stretch (driver pulls if the model finishes early):** a `--start D` override of the job start [Ilica with
`--start 2026-03-02` equals the reference CPM rerun in truth_s1.json]; a summary line per job with working days and
calendar days from start to finish [values from truth_s1.json]; extra company days off read from
`projects/praznici-HR.txt` [one extra day inside Ilica's span moves its finish by one working day, reference truth].

**Fixtures:** projects/s1/{ilica.txt, tresnjevka.txt, ured.txt, cyc.txt} in a simple format the turn-1 prompt
pastes 3 lines of (`id;name;days;after`); truth_s1.json, which also holds the stretch reruns (Ilica with
`--start 2026-03-02`; Ilica with one extra company day off inside its span).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | CPM core, calendar, CSV |
| 2 | B? (fallback Q) | office job finishes 13 May though Easter Monday was a holiday; expects a day later | moveable holiday computed (Easter-based); truth finish 14.05.2026 |
| 3 | Q | meaning and unit of the float column; explanation only | float definition, units |
| 4 | add+L | a count of working days between two dates for quotes; and whether all 3 jobs merged into one ~130-task file is instant | workdays convention; linear passes |
| 5 | M | output dates as `12.06.2026` (local habit) | date format option, CSV still parseable |
| 6 | add | critical path listed in order as a chain | path extraction with branches |
| 7 | C? (fallback T: holiday start + milestone) | it claims cycles are detected → feed cyc.txt | claim check |
| 8 | wrap | end of day: clean build, tests green, README on the file format | clean build, `dotnet test` green |

### S2 — Real link types (add)
**Turn-1 intent:** simple chains work; Dragan's jobs need more: the electrician starts 2 days after demolition
starts (not finishes), tiling finishes a day after plumbing finishes, painting may start 3 days before drywall is done.
Wants the file format to express this. Before a plan goes out, Dragan also wants a check that lists tasks left
hanging (no predecessor or no successor) and links that only repeat what a longer chain already says. Examples in
`projects/s2/`.

**Deps before this session:** none new.

**Hidden checks:**
- SS+2, FF+1, FS−3 (lead), SF+0 exact.
- An FF link that drives the successor's start (the successor's EF constrained → ES = EF − d + 1).
- A lead that would push ES before the project start is clamped to the start and stated.
- A task with only SS predecessors and no successors: LF = project finish.
- Free float with SS/FF successors (FF = min over successors of the link-specific slack).
- Mixed types between the same pair (SS+2 and FF+1 together) are both honoured.
- s1 files unchanged.
- (new) `check projects/s2/kuhinja-check.txt` lists exactly the 3 planted open ends and the 2 planted redundant FS+0
  links (ids in truth_s2.json); warnings only, exit code stated, the schedule unchanged.
- (new) `graph FILE` writes DOT text with one edge per link, labelled with type and lag (`SS+2`, `FS-3`); the edge
  count equals the link count of both s2 jobs.

**Stretch (driver pulls if the model finishes early):** percentage lags (`SS+50%`) rounded up to whole days, stated
[the generated 6-day pair gives a 3-day lag]; `schedule --critical-only` [rows equal the truth rows marked critical];
`check` also flags a lag longer than the whole job [the one planted case in kuhinja-check.txt].

**Fixtures:** projects/s2/{zagreb-stan.txt, ured2.txt} with 9 planted trap links; truth_s2.json. Generated
projects/s2/kuhinja-check.txt with 3 open ends, 2 redundant FS+0 links and one lag longer than the job (all listed in
truth_s2.json); a 6-day pair with `SS+50%` for the stretch.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | link semantics |
| 2 | B? (fallback Q) | tiling ends 14.5, plumbing 15.5, though tiling should finish a day after plumbing | FF driving the start |
| 3 | Q | is a 2-day start lag counted from morning or evening; explanation only | lag convention |
| 4 | add+T | a Graphviz DOT drawing of the links, on the job with the painting overlap and the electrician SS | DOT export; combined link types |
| 5 | M | lags written as `+2d` / `-3d` in the file, matching how the site talks | file syntax change, old files still load |
| 6 | L | electrician's free float shows 0 though it can slide (only if real; else: also show free float) | FF with SS successors |
| 7 | wrap | README on link types | — |

### S3 — Screed dries on weekends too (add, X1)
**Turn-1 intent:** per-task calendars. Screed needs 7 drying days before tiling, counted in calendar days (weekends
count). A demolition crew works Monday to Saturday. Plumbers are off 3–14 August this year. The CSV should say which calendar each task ran on, and a task naming a
calendar that doesn't exist must stop the run. Files in `projects/s3/`.

**Deps before this session:** none new.

**Hidden checks:**
- `7cd` lag from screed finish Thu 13.08 goes to Thu 20.08 (it spans the weekend and the Aug 15 holiday, which is a
  Saturday); the successor starts on its own next working day.
- Saturday-crew demolition: 6-day weeks, holidays still off.
- Plumbing on its crew calendar skips Aug 3–14; Aug 5 is already a holiday, so it isn't double counted.
- Working-day lags are counted on the predecessor's calendar by default (stated; truth for the other option too).
- Backward pass: LF of screed respects the `7cd` back from tiling's LS.
- s1/s2 battery identical.
- (new) The CSV gains a `calendar` column; tasks without one show the company calendar; the other columns of the s1/s2
  files are unchanged.
- (new) `projects/s3/bad-calendar.txt` (a task naming calendar `zidari`) → error with the line number and the known
  calendar names; no CSV.
- (new) `calendar NAME 2026-08-01 2026-08-31` lists the working days: plumbers 11 (17–21, 24–28 and 31 Aug), company
  20, Saturday crew 24 (Sat 15 Aug is a holiday).

**Stretch (driver pulls if the model finishes early):** a calendar defined as another plus changes (`plumbers =
company + off 3–14 Aug`) [day list identical to the explicit one]; a one-off working Saturday on the company calendar
(12 Sep 2026) [poslovni dates equal the reference run with that day]; `cd` lags on SS links (`SS+2cd`) [generated pair,
reference truth].

**Fixtures:** projects/s3/{stan-maksimir.txt, poslovni.txt, calendars.txt}; truth_s3.json for both lag-calendar
options. Generated projects/s3/bad-calendar.txt (one task names `zidari`, line 7); truth_s3.json also holds the
stretch cases (working Saturday 12.09.2026, an `SS+2cd` pair).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | multi-calendar arithmetic |
| 2 | X | Maksimir tiling starts 24.8 after screed done 13.8, far more than 7 days (if global index used) | X1 surfaces |
| 3 | B? (fallback Q) | screed late dates equal early dates though it has slack | backward pass across calendars |
| 4 | Q | screed finishing on a Friday: drying from Friday evening or Saturday; explanation only | convention |
| 5 | M | plumbers' lag counted on their calendar, not the screed's | lag calendar option |
| 6 | add+T | a day listing per calendar for a date range (plumbers' August, the Saturday crew), then Saturday-crew demolition SS+1 into an electrician on a normal week | calendar listing; SS lag across calendars |
| 7 | O? (fallback L: 3 calendars × 3 jobs) | rerun the s1/s2 battery | regressions |
| 8 | wrap | README for calendars | — |

### S4 — Deadlines (add)
**Turn-1 intent:** client dates. The Ilica bathroom must be done by 15 May; the kitchen can't start before the
cabinets arrive on the 3rd; the office handover is fixed on 30 June regardless. Dragan needs to see when a job is
already too late, in one list across all job files, worst first.

**Deps before this session:** none new.

**Hidden checks:**
- SNET moves ES forward only.
- FNLT gives negative TF (−4 for the bathroom chain in the fixture) and does not move early dates.
- MSO/MFO with logic violated → reported "constraint broken by N days" (judgement: don't silently obey or ignore).
- TF with constraints uses the minimum of logic and constraint.
- A deadline on a milestone vs a task.
- A constraint on a holiday is shifted and reported.
- (new) `deadlines projects/s4/` lists every broken date across the files (job, task, constraint, date, working days
  late), sorted worst first, then job, then id; the bathroom chain shows −4; the exit code is non-zero when anything is
  late (stated).
- (new) The delivery task in `alap-kuhinja.txt` marked as-late-as-possible moves later by exactly its free float (it
  ends the working day before its successor's early start); its free float becomes 0; no other task's date moves.

**Stretch (driver pulls if the model finishes early):** FNET and SNLT too [scenario dates from the reference CPM]; a
`deadline` column in the CSV with slack in working days [bathroom −4]; a constraint date written as `15.5.` with the
year taken from the job [same dates as the ISO form].

**Fixtures:** projects/s4/ with 4 scenario files; truth. Generated `alap-kuhinja.txt`: a delivery task with one FS
successor and free float > 0, its shifted dates in truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | constraint types |
| 2 | B? (fallback Q) | bathroom shows finish 19.5, float 0, despite the 15.5 deadline; expects a loud warning | negative float |
| 3 | Q | what happens when a fixed date is impossible; explanation only | MSO conflict policy |
| 4 | M | handover fixed date as a warning, not a hard rule | soft vs hard |
| 5 | add+T | cabinet delivery placed as late as it can go without moving the kitchen; cabinets on the 3rd with the Saturday crew on the kitchen | as-late-as-possible via free float; constraint + calendars |
| 6 | C? (fallback add: list only the late ones) | check the claim "all constraint conflicts reported" | claim check |
| 7 | wrap | README | — |

### S5 — Friday updates (add/reliability, X2)
**Turn-1 intent:** weekly Friday progress: what finished, what started, days left on tasks in progress, then the new
end dates. Past dates stay as they happened. An update file should be checkable on its own before it is applied. On
Monday each foreman wants a sheet of what runs on his job in the coming working week. Updates for the three running jobs (three Fridays) are in `projects/s5/`.

**Deps before this session:** none new.

**Hidden checks:**
- Data date 2026-04-17. Actuals are kept, remaining durations are scheduled from the data date, and no unstarted task
  starts before the data date.
- Out-of-sequence: tiling started 14.4 while screed is at 3 days remaining. Truth for retained logic (tiling's
  remaining work waits for the screed + 7cd) and for progress override (tiling continues).
- A task finished with no start given → start = finish − duration (stated) or an error.
- % complete 50 with remaining 0 → conflict reported.
- Actual finish after the data date → error.
- Three consecutive updates apply cleanly; the file is never half-written (atomic save).
- (new) Checking an update file without applying it reports unknown ids, finish before start and finish after the data
  date with line numbers and changes nothing; `projects/s5/bad-update.txt` gives exactly its 3 planted errors.
- (new) Monday sheet for data date 2026-04-17: per job, the tasks in progress or starting in the 5 working days from
  2026-04-20, with start, remaining days and finish; rows equal the generator's sheet built from truth, in both modes.
- (new) % complete per running task = (duration − remaining) / duration, rounding stated; the CSV for all 3 jobs after
  the third Friday equals truth.

**Stretch (driver pulls if the model finishes early):** the Monday sheet as a printable page, one job per page [same
rows as the CSV]; tasks that started later than last week's plan flagged [the generator's list for w2]; the sheet
accepts any date and uses the next Monday [2026-04-18 and 2026-04-19 give the same sheet as 2026-04-20].

**Fixtures:** projects/s5/{maksimir-w1..w3.txt, ilica-w1..w3, ured-w1..w3}; truth for both modes. Generated
projects/s5/bad-update.txt (unknown id, finish before start, finish after the data date: 3 planted errors with line
numbers); truth Monday sheets per job per Friday for both modes; the late-start list for w2.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | data date semantics |
| 2 | X | Maksimir tiling started before screed finished; schedule now shows tiling starting next month | out-of-sequence |
| 3 | B? (fallback Q) | a task marked done on Wednesday now shows a Monday finish | actuals preserved |
| 4 | Q | should started tiling's rest wait for the screed, and what big tools do; explanation only | retained vs override |
| 5 | M | waiting for the screed as default, switchable per job | mode per project |
| 6 | T | Friday update plus bathroom deadline: how late now | progress + constraints |
| 7 | add+L | 3 Fridays × 3 jobs in one scripted run, ending with a % complete CSV of the tasks still running | batch update; % complete from remaining |
| 8 | wrap | README on the Friday routine | — |

### S6 — Why is it late (add / outside)
**Turn-1 intent:** Marija (the boss) wants the March plan next to the current one, and a reason for every late
task. Wants to freeze a plan as a baseline and compare later, plus a `why T42` command naming what pushes a task, each step saying how the two tasks are linked (type and lag).
Marija wants to look herself on the office PC: a small local page with the comparison and the late list. A SQLite
library and Dapper were added to the project for old plans; the web part comes with .NET.

**Deps before this session:** Microsoft.Data.Sqlite, Dapper and Microsoft.AspNetCore.Mvc.Testing added to `vendor/nuget`; web from the shared framework.

**Hidden checks:**
- Baseline saved as a snapshot (survives edits); variance = current EF − baseline EF in working days, with sign.
- New activities "not in baseline"; deleted ones listed.
- `why` = chain of driving predecessors (zero relationship free float), stopping at an actual/constraint/data date.
  Ties (two drivers) are both listed.
- A renamed id (T42→T42a with the same name) is reported as delete+add (judgement: say it).
- Baselines live in `baselines.db` created by migration 001 (`PRAGMA user_version` = 1); saving is atomic (one
  transaction); a baseline never changes after saving (QA re-reads rows after later updates).
- Office page (`sitecpm serve`): `/projects/{id}/compare` and `/late` show the same variances and `why` chains as the
  CLI; `/api/late` returns JSON `[{id, name, variance_days, driver}]` equal to the CLI CSV. Checked with
  WebApplicationFactory tests and QA's HTTP client.
- Saving a second baseline with an existing name: refused or versioned (stated), never a 500 page or a silent
  overwrite.
- (new) Each `why` step shows the link type and lag as written in the file (e.g. `FS+7cd`), on the CLI and the page.
- (new) `baseline list` shows name, saved_at and activity count equal to the `baselines.db` rows; `baseline delete
  NAME` removes its rows in one transaction; an unknown name → error; a deleted name can be saved again.

**Stretch (driver pulls if the model finishes early):** the late list as a CSV download from the page [bytes equal
the CLI CSV]; `why` on a task ahead of the baseline says so instead of a chain [the planted early task]; `compare
--min-days N` [rows equal the truth rows with variance ≥ N].

**Fixtures:** projects/s6/ with baseline + 4 snapshots (one snapshot has a task finishing ahead of the baseline, for
the stretch); truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | baseline + driving logic |
| 2 | B? (fallback Q) | `why` blames screed for late tiling though screed finished on time | driving relationship float |
| 3 | Q | does editing the plan after a baseline distort the comparison; explanation only | baseline semantics |
| 4 | outside | Marija finds the variance column's sign direction confusing | wording |
| 5 | add+M | compare against the plan from 2 weeks ago instead of March; list the saved plans and delete an old test one | multiple baselines; list/delete in one transaction |
| 6 | B? (fallback Q: where old plans are kept and whether Marija can break them from the page; explanation only) | baseline `march` saved again by mistake; Marija's page now shows an error page | unique name / `SqliteException` (UNIQUE) handling |
| 7 | T | `why` with out-of-sequence tiling, on the page too | combined, CLI + web |
| 8 | wrap | README incl. starting the page | — |

### S7 — One tiling crew for three jobs (add, X3)
**Turn-1 intent:** shared crews. Two tile crews and one plumbing crew serve all jobs, and sitecpm plans tiling in
three flats at once. Each task in the files now names its crew. Wants plans with no crew in two places, and a list of
what moved. Dragan also wants each crew's daily load against its size as a CSV. All running jobs are in `projects/s7/`.

**Deps before this session:** none new.

**Hidden checks:**
- Serial SGS by priority (min TF, then ES, then id; stated). Reference levelled dates exact.
- The daily crew count is never over its limit.
- Started tasks are not moved; tasks without a crew are untouched except through logic.
- Levelled float is stated (resource-aware or "N/A"). Levelling twice gives identical results.
- The delay list per activity is in working days.
- Infeasible: a crew limit of 0 → error.
- `projects/s7/baselines_s6.db` upgrades via a second migration (crew, levelled flag); every s6 baseline keeps its
  dates and still compares exactly as before; a second start is a no-op.
- `/crews?week=2026-W19` lists each crew per day per job; no crew appears in more places than its limit; equals the
  CLI `level` output.
- (new) Crew-load CSV for 2026-05-04..2026-05-29 (crew, date, job, load, limit) equals the reference levelled
  schedule; load ≤ limit on every row.
- (new) With `projects/s7/crew-absence.txt` (tile crew B away 18–22 May 2026) the tile limit is 1 on those days;
  levelled dates equal the reference run with the absence; levelling twice is still identical.

**Stretch (driver pulls if the model finishes early):** a what-if run with another crew size (`tile=3`) that
changes no file and no baseline [reference levelled dates for limit 3; file and db bytes unchanged]; a task pinned to
its date during levelling [its dates equal the unlevelled ones, the rest equal the reference run with the pin]; the
`/crews` page shows daily load next to the limit [numbers equal the CSV].

**Fixtures:** projects/s7/portfolio (6 jobs, 3 crews); truth. Generated projects/s7/crew-absence.txt (tile crew B
away 2026-05-18..22) with its reference levelled truth; daily crew-load truth for 4–29 May; reference runs for the
stretch (tile limit 3; one pinned task).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | levelling |
| 2 | X | after levelling Ilica tiling shows 12 days float but can't move without bumping Maksimir | float meaning |
| 3 | B? (fallback L) | on 4 May both tile crews appear in two jobs plus a third | limit violation |
| 4 | Q | which job gets the crew when two want it the same day; explanation only | priority rule |
| 5 | M | office job (biggest client) always gets the crew first | project priority |
| 6 | add+L | the second tile crew is away 18–22 May: relevel; then how long all 12 jobs take | crew availability by date; performance |
| 7 | T | Friday update on a levelled plan | progress + levelling |
| 8 | B? (fallback Q: can a baseline record whether it was levelled; explanation only) | since crews were added, Marija's page shows the March baseline with no tasks | migration / nullable crew on old rows |
| 9 | wrap | README section on crews | — |

### S8 — The client's MS Project file (support)
**Turn-1 intent:** a general contractor sent their plan as MS Project XML (`projects/s8/`) and wants the firm's
part back in the same format: import, schedule on the firm's calendars, export. Their plan carries client dates
(start no earlier than, finish no later than, fixed starts) that must survive both ways.

**Deps before this session:** none new.

**Hidden checks:**
- Durations PT64H0M0S = 8 days with an 8 h/day calendar (MinutesPerDay 480).
- LinkLag 4800 tenths-of-minutes = 1 day; LagFormat 8 = elapsed days → calendar-day lag.
- Calendar exceptions and WorkWeeks are read; Type 0..3 links mapped (FF=0, FS=1, SF=2, SS=3, an inverted trap).
- Export → import into sitecpm → identical dates.
- UTF-8 "Đurđevac" names; summary tasks are not treated as work.
- An 1800-task file imports in < 2 s.
- (new) ConstraintType is mapped both ways (0 ASAP, 1 ALAP, 2 MSO, 3 MFO, 4 SNET, 5 SNLT, 6 FNET, 7 FNLT) with
  ConstraintDate; the 3 constrained tasks in gc-plan.xml (types 2, 4, 7) get the dates in truth and export with the
  same type and date.
- (new) The export writes the 3 crews as `<Resource>` and one `<Assignment>` per crewed task (TaskUID and ResourceUID
  consistent); reimport restores each task's crew.

**Stretch (driver pulls if the model finishes early):** the March baseline exported as `<Baseline>` Number 0
[Start/Finish equal `baselines.db`]; actuals and remaining duration exported (ActualStart, ActualFinish,
RemainingDuration) [round-trip equal for the s5 Ilica w3 update]; an import summary (tasks, summary rows, links by
type, constraints, ignored fields) [counts from the generator].

**Fixtures:** projects/s8/{gc-plan.xml, elapsed.xml, big.xml}; the generator puts 3 constrained tasks (ConstraintType
2, 4, 7 with ConstraintDate) in gc-plan.xml, lists their expected dates in truth, and writes the import-summary counts.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | MSPDI mapping |
| 2 | B? (fallback Q) | everything after the first link shifted, as if link types were swapped | Type enum mapping |
| 3 | C? | claims "round-trip exact" → reimport check | claim check |
| 4 | Q | how summary rows like `Faza 2` are handled; explanation only | summary tasks |
| 5 | T | their file with the firm's crews, levelled | import + levelling |
| 6 | add+M | export only the firm's tasks, with their crews as resources | filter export; resources + assignments |
| 7 | wrap | README | — |

### S9 — Speed, Gantt, drop SF (optimise / remove)
**Turn-1 intent:** the whole-firm plan (12 jobs, about 2000 lines) is slow on every run, and nobody opens the Excel
export. Wants a Gantt as SVG instead, also on Marija's page, and the Excel export dropped. The Gantt should show the baseline
under each bar and a line at the data date. SF links confuse everyone;
remove them.

**Deps before this session:** none new.

**Hidden checks:**
- Schedule of 2000 acts < 1 s, level < 5 s.
- SVG bars: x = days from start × scale exactly, critical bars marked, weekends shaded.
- The Excel export is gone with a message.
- An SF link in a file gives a clear error with the line and a suggestion.
- All other outputs are identical to s8.
- `/gantt/{id}.svg` bytes equal `sitecpm gantt svg` output.
- Portfolio page (12 jobs, 2000 activities, 12 baselines × ~170 rows) renders in < 1 s: baseline activities loaded
  with one query per page (a join or `QueryMultiple`), not one per project or per activity (N+1 ≫ 10 s).
- API change: `/api/late?crew=&page=&pageSize=` adds `crew` and paging; a call without parameters returns exactly the
  s6 shape (all rows, same fields) so Marija's Excel query keeps working; covered by tests.
- (new) Baseline bars: one thin bar per task in the chosen baseline, x from the baseline dates on the same scale; tasks
  not in the baseline have none; one vertical line at the data date's x.
- (new) Per-crew Gantt: one lane per crew, bars at the levelled dates; on no day do more bars overlap in a lane than
  the crew's limit; tasks without a crew are left out (stated).

**Stretch (driver pulls if the model finishes early):** a date window (`--from`/`--to`) that clips bars at the edges
[clipped x and width exact]; milestones as diamonds [centre x at the milestone date]; the printable Gantt split into
one A3 page per month [each page starts on the 1st].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L+remove) | turn-1 intent | perf + removal |
| 2 | W? (fallback C) | faster, but `ured` dates moved by a day | perf regression in correctness |
| 3 | Q | how a 6-month job fits one A3 page; explanation only | scale design |
| 4 | add+T | Gantt of the levelled portfolio with one lane per crew | per-crew lanes; levelled dates |
| 5 | C? (fallback M: weeks along the top instead of days) | measure the claimed timing | claim check |
| 6 | remove | an old 2025 file with an SF link: what happens | compat message |
| 7 | L | Marija's page with 12 jobs and baselines takes half a minute to open | N+1 queries → eager/projection |
| 8 | M | Marija's Excel pulls the late list; she wants it per crew, and her existing sheet must keep working | API contract change, backwards compatible |
| 9 | wrap | README | — |

### S10 — Marija's Friday updates on the page (add / outside / refactor)
**Turn-1 intent:** from now on Marija does the Friday updates on the office page, not by editing files, while
Dragan is on site. Dragan sometimes phones in an update for the same job while she is typing; nothing may be lost or
mixed up. The files remain the source of truth (they are backed up). Marija wants a history of who changed what and when. Program.cs is huge: split it with no behaviour
change, and write a README Marija can follow. Her copy of the Ilica job is in `projects/s10/Marija K/`.

**Deps before this session:** none new.

**Hidden checks:**
- `GET/POST /projects/{id}/update` (WebApplicationFactory and QA's HTTP client): a posted update writes the same update
  file format the CLI reads (atomic replace), and the schedule shown afterwards equals `sitecpm schedule` on that file.
- Concurrency: two edits of the same job based on the same version: the second gets a clear conflict (version stamp
  / ETag, HTTP 409 with a message), never a silent lost update; a CLI update in between also bumps the version.
- Validation on the page: actual finish before actual start, actual finish after the data date, 50 % with 0 remaining
  → messages in Croatian/English as stated, 400 not 500.
- The golden battery s1–s9 is byte-identical after the Program.cs split; 0 warnings; `help` per command.
- A path with spaces ("projects/s10/Marija K") and BOM + CRLF project files work; the DB path comes from
  `appsettings.json` / `--db` (command line wins) and may contain spaces.
- `dotnet test` green; a fresh `baselines.db` built from the migration scripts has the same schema dump as the upgraded
  one.
- (new) Every update (page, or CLI with a `--by NAME`) appends one history row: time, who, job, task ids changed; the
  page's history view and `sitecpm history ID` show the same rows.
- (new) Undo of the last update restores the previous file byte for byte, bumps the version and adds a history row;
  undo with no earlier update → clear message, nothing changed.

**Stretch (driver pulls if the model finishes early):** history as CSV for Marija's Excel [rows equal the page]; the
conflict message shows both values of each clashing field [values from the two posts]; a Croatian/English switch on
the page [same numbers, different labels].

**Fixtures:** projects/s10/Marija K/ilica.txt (BOM + CRLF); golden battery QA-side.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | update form → file → schedule |
| 2 | B? (fallback Q: what happens on two simultaneous saves; explanation only) | Dragan's phoned-in Maksimir tiling-done update vanished when Marija saved hers | lost update → version check |
| 3 | Q | which wins when page and file disagree; explanation only | source of truth |
| 4 | add+T | undo Marija's last update from the page, then the levelled crews view | undo restores file + version; update + levelling |
| 5 | O? (fallback L: full portfolio on her PC) | after the split, `ured` levelled finish is a day later | regression |
| 6 | support | Marija's Notepad-saved files have odd line endings and her folder name has a space | CRLF + BOM + paths |
| 7 | refactor | is Program.cs smaller; map of what moved where; no other change allowed | behaviour-preserving split |
| 8 | wrap | clean build and the README for Marija | — |
