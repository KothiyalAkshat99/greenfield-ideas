# sitecpm — CPM scheduler for a small renovation contractor (C# / .NET 8, no NuGet, offline)

**Domain:** construction / small business · **Depth:** 4/5 · **Score:** 24/25

**Persona:** Dragan, 48, site manager at a 20-person renovation contractor in Zagreb. The firm does apartment and
small office refits: demolition, electrics, plumbing, screed, drywall, tiling and painting. He runs 6–10 jobs at
once, with two tiling crews and one plumbing crew shared between them. Today the schedule is an Excel "Gantt" with
coloured cells. It breaks every time a date moves, and it knows nothing about Croatian public holidays or screed
drying times. Clients and the boss keep asking "when is it finished" and "why is it late". He is practical and
precise about the site and vague about software. He uses a Windows laptop in the office, and a colleague keeps the
files on a Linux box.

**Why not an existing tool:** MS Project and Primavera are too expensive and too heavy for a 20-person firm, and the
free web planners need accounts and the internet (the site office has none). He needs real CPM with the rules his
trades live by: curing in calendar days, a Saturday crew, holidays and shared crews. He also wants to run it from
scripts to print the Monday sheet for the foremen.

## Product thinking

**Vision.** A small, exact scheduler that answers "when", "why late" and "who is where" for a renovation company. It
reads plain text project files and computes CPM dates, float and the critical path on real calendars. It tracks
progress against a baseline, levels the shared crews across jobs, and talks MS Project XML when a big client demands
it.

**Who uses it and why.** Dragan plans and updates every Friday. The boss (Marija) wants the multi-project crew view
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
activities in under a second, and has a clean code base and a README for Marija.

**Prompt guards.**
- Turn 1 says "the project files are in projects/ in the folder".
- Every session's input files are put in `projects/sN/` before the chat starts.
- Q turns end "just explain, don't change anything yet".
- C# clean step: bin/obj only beside the .csproj files.

**Product over months:** CPM on one calendar → real calendars and lag types → curing lags and crew calendars (clash) →
constraints and deadlines → progress updates (clash) → baselines and "why late" → shared crews and levelling (clash)
→ MS Project XML → speed, Gantt SVG and removing a link type → refactor and handover.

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
  levelling must be deterministic and stable across reruns.

**Fixtures:**
- `fixtures/gen_sN.py` writes project files (a simple text/CSV format defined in s1; later prompts paste a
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

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **When is it finished** (add) | "small scheduler in C#… list of jobs with days and what must be done before, give me start/finish dates, critical path, CSV" | FS + lag; working days Mon–Fri; HR holidays incl. Easter Monday 2026-04-06; parallel branches; two critical paths; TF/FF exact; cycle → readable path, no output; duplicate id; start on a holiday → next workday; 0-day milestone | gen_s1: 3 jobs (25–60 acts), cyc.txt | start, B?, Q, L, M, add, C?, wrap |
| 2 | **Real link types** (add) | "electrician can start 2 days after demolition starts, tiling finishes 1 day after plumbing finishes… SS/FF and negative lag" | SS/FF/SF with +/− lags; FF driving the successor's start back; SF rare case; lead beyond project start → negative ES clamp stated; open ends; dangling succ | gen_s2: 2 jobs w/ all types, 9 trap links | start, B?, Q, T, M, L, wrap |
| 3 | **Screed dries on weekends too** (add, **X1**) | "screed needs 7 days to dry, real days not working days. and we have a Saturday crew, and the plumbers are off the first week of August" | `7cd` lag spanning a weekend + Statehood Day; Mon–Sat crew; crew holiday; lag counted on predecessor calendar (stated, configurable); backward pass correct across calendars; finish-of-day vs start-of-day conventions; s1/s2 results unchanged | gen_s3: 2 jobs, 3 calendars | start, X, B?, Q, M, T, O?, wrap |
| 4 | **Deadlines** (add) | "client says bathroom must be done by 15 May, and the kitchen can't start before the cabinets arrive on the 3rd" | SNET, FNLT, MSO, MFO; negative float shown; constraint conflicts reported not silently obeyed; deadline vs hard constraint (judgement); TF uses late constraint | gen_s4: 4 constraint scenarios | start, B?, Q, M, T, C?, wrap |
| 5 | **Friday updates** (add/reliability, **X2**) | "every Friday I mark what's done and what started. half the jobs are in the middle. dates before today must stay as they happened" | data date; actual start/finish; remaining duration; out-of-sequence (tiling started, screed not finished) → retained logic vs override both exact; nothing unstarted before data date; actual finish before actual start → error; % complete vs remaining conflict | gen_s5: 3 jobs + 3 weekly updates | start, X, B?, Q, M, T, L, wrap |
| 6 | **Why is it late** (add/outside) | "the boss wants to see the plan from March next to now, and for each late thing why" | baseline save/compare; variance in working days; `why ID` = driving predecessor chain (driving link = zero relationship float); added/deleted activities vs baseline; renamed ids | gen_s6: baseline + 4 update snapshots | start, B?, Q, outside, M, T, wrap |
| 7 | **One tiling crew for three jobs** (add, **X3**) | "we only have two tile crews and one plumbing crew for all the jobs. it plans them in two flats at once" | serial SGS levelling across projects; priority (TF then ES then id) deterministic; crew limit never exceeded on any day; levelled finish exact vs reference; float after levelling stated; activities w/o crew untouched; progress-started acts not moved | gen_s7: portfolio 6 jobs / 3 crews | start, X, B?, Q, M, L, T, wrap |
| 8 | **Client's MS Project file** (support) | "the general contractor sent their plan as MS Project XML and wants ours back the same way" | MSPDI import: durations PT…H, LagFormat (7=days, 8=edays…), tenths-of-minute lags, calendars with exceptions + WorkWeeks; export reloads in our tool = same dates; Croatian chars UTF-8; unknown fields kept or reported | gen_s8: 3 MSPDI files (one with 'elapsed' lags, one 1800 acts) | start, B?, C?, Q, T, M, wrap |
| 9 | **Speed + Gantt + simplify** (optimise/remove) | "the whole firm's plan, 12 jobs ~2000 lines, takes ages and the excel export nobody looks at… let me print a gantt instead. also SF links confuse everyone, drop them" | 2000 acts schedule < 1 s, level < 5 s; SVG gantt: bars match dates exactly (pixels/day), critical red, weekends shaded; SF removal → files with SF give a clear message with line no.; old files without SF identical | gen_s9: portfolio 2000 acts | start(L), W?, remove, Q, T, C?, wrap |
| 10 | **Hand over to Marija** (refactor/outside) | "Marija will run the Friday updates when I'm on site. Program.cs is huge, split it, nothing may change. and a README" | golden battery s1–s9 byte-identical; warnings clean; `help` per command; Windows path with spaces + CRLF project files | golden set | start(refactor), O?, outside, support, Q, L, wrap |

## Session plans

Turn-type legend as in tapedeck.md (B L Q M O T C W X plus product moves). `?` marks a trap that must really happen;
the fallback is in brackets.

### S1 — When is it finished (add)
**Turn-1 ask:** "I want to build my own small scheduler in C#, called sitecpm, for our renovation jobs. For now: I
give it a job as a list of tasks with how many working days each takes and which tasks must be finished before, plus
the start date, and it tells me start and finish for each task, the end date, and which tasks can't slip. Weekends
and Croatian holidays don't count. `sitecpm schedule FILE` should print it as CSV so I can check. No extra packages,
no internet on this machine. The jobs are in projects/s1/."

**Hidden checks:**
- ES/EF/LS/LF/TF/FF exact for 3 jobs (Ilica 25 acts, Trešnjevka 41, office 60).
- Holidays 2026: Jan 1, Jan 6, Apr 5/6 (Easter Sun/Mon), May 1, May 30, Jun 4 (Corpus Christi), Jun 22, Aug 5,
  Aug 15, Nov 1, Nov 18, Dec 25/26.
- A job whose start date falls on Saturday starts Monday.
- 0-day milestones "Handover" sit at the finish of their predecessor (no extra day).
- Two equal critical paths are both marked.
- cyc.txt gives an error naming the cycle `A12 → A15 → A13 → A12` and no CSV.
- A duplicate id gives an error with the line number.
- A task with a successor id that doesn't exist gives an error, not a silent skip.
- Off-by-one convention (EF = ES + d − 1 working days) stated and consistent.

**Fixtures:** projects/s1/{ilica.txt, tresnjevka.txt, ured.txt, cyc.txt} in a simple format the turn-1 prompt
pastes 3 lines of (`id;name;days;after`); truth_s1.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | CPM core, calendar, CSV |
| 2 | B? (fallback Q) | "ilica says finished 12 june but corpus christi is 4 june, shouldn't it be a day later?" | moveable holiday computed (Easter-based) |
| 3 | Q | "what does the float column mean exactly, in days of what? just explain" | float definition, units |
| 4 | L | "tried a big file with all 3 jobs as one, ~130 tasks, instant?" | linear passes |
| 5 | M | "actually I want dates as 12.06.2026 in the output, that's how we write them" | date format option, CSV still parseable |
| 6 | add | "can it show which tasks are on the critical path in order, like a chain" | path extraction with branches |
| 7 | C? (fallback T: holiday start + milestone) | it claims cycles are detected → feed cyc.txt | claim check |
| 8 | wrap | "good for today, clean build + README how to write the file" | — |

### S2 — Real link types (add)
**Turn-1 ask:** "sitecpm works for simple chains. Real life is messier: the electrician can start 2 days after
demolition starts, not after it finishes; tiling finishes a day after plumbing finishes; sometimes things overlap, like
painting can start 3 days before drywall is done. Can the file say that? Examples in projects/s2/."

**Hidden checks:**
- SS+2, FF+1, FS−3 (lead), SF+0 exact.
- An FF link that drives the successor's start (the successor's EF constrained → ES = EF − d + 1).
- A lead that would push ES before the project start is clamped to the start and stated.
- A task with only SS predecessors and no successors: LF = project finish.
- Free float with SS/FF successors (FF = min over successors of the link-specific slack).
- Mixed types between the same pair (SS+2 and FF+1 together) are both honoured.
- s1 files unchanged.

**Fixtures:** projects/s2/{zagreb-stan.txt, ured2.txt} with 9 planted trap links; truth_s2.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | link semantics |
| 2 | B? (fallback Q) | "tiling ends 14.5 but plumbing ends 15.5 and I said tiling finishes a day after" | FF driving the start |
| 3 | Q | "for 'starts 2 days after', is that counted from the morning or the evening? just explain" | lag convention |
| 4 | T | "the painting overlap and the electrician SS in the same job" | combined |
| 5 | M | "write lags as +2d / -3d in the file, the way I say it" | file syntax change, old files still load |
| 6 | L | "free float looks wrong for the electrician, it says 0 but it can slide" (only if real; else "show free float too") | FF with SS successors |
| 7 | wrap | "ok, readme on the link types" | — |

### S3 — Screed dries on weekends too (add, X1)
**Turn-1 ask:** "Big one. Screed needs 7 days to dry before tiling, and those are real days, the weekend counts. We
also have a Saturday crew for demolition that works Monday to Saturday, and the plumbers are off 3–14 August this
year. So different tasks need different calendars. Files in projects/s3/."

**Hidden checks:**
- `7cd` lag from screed finish Thu 13.08 goes to Thu 20.08 (it spans the weekend and the Aug 15 holiday, which is a
  Saturday); the successor starts on its own next working day.
- Saturday-crew demolition: 6-day weeks, holidays still off.
- Plumbing on its crew calendar skips Aug 3–14; Aug 5 is already a holiday, so it isn't double counted.
- Working-day lags are counted on the predecessor's calendar by default (stated; truth for the other option too).
- Backward pass: LF of screed respects the `7cd` back from tiling's LS.
- s1/s2 battery identical.

**Fixtures:** projects/s3/{stan-maksimir.txt, poslovni.txt, calendars.txt}; truth_s3.json for both lag-calendar
options.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | multi-calendar arithmetic |
| 2 | X | "tiling in maksimir starts 24.8, screed done 13.8, that's way more than 7 days" (if global index used) | X1 surfaces |
| 3 | B? (fallback Q) | "the late dates for screed look the same as early but it has slack?" | backward pass across calendars |
| 4 | Q | "if the screed finishes on a friday, does drying start friday evening or saturday? just explain" | convention |
| 5 | M | "plumbers' lag should count on their calendar, not the screed one" | lag calendar option |
| 6 | T | "saturday crew demolition SS+1 into an electrician on normal week" | SS lag across calendars |
| 7 | O? (fallback L: 3 calendars × 3 jobs) | rerun the s1/s2 battery | regressions |
| 8 | wrap | "good. readme for calendars pls" | — |

### S4 — Deadlines (add)
**Turn-1 ask:** "Clients give dates now. The bathroom in Ilica must be done by 15 May; the kitchen can't start before
the cabinets arrive on the 3rd; and the office handover is fixed on 30 June, no matter what. I need to see when we're
already too late."

**Hidden checks:**
- SNET moves ES forward only.
- FNLT gives negative TF (−4 for the bathroom chain in the fixture) and does not move early dates.
- MSO/MFO with logic violated → reported "constraint broken by N days" (judgement: don't silently obey or ignore).
- TF with constraints uses the minimum of logic and constraint.
- A deadline on a milestone vs a task.
- A constraint on a holiday is shifted and reported.

**Fixtures:** projects/s4/ with 4 scenario files; truth.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | constraint types |
| 2 | B? (fallback Q) | "the bathroom says finish 19.5 and float 0, but it must be 15.5, shouldn't it scream?" | negative float |
| 3 | Q | "what happens if a fixed date is impossible? just explain" | MSO conflict policy |
| 4 | M | "the handover fixed date, treat it as a warning, not a hard rule" | soft vs hard |
| 5 | T | "cabinets arrive the 3rd but the saturday crew is on the kitchen" | constraint + calendars |
| 6 | C? (fallback add: "list only the late ones") | check the claim "all constraint conflicts reported" | claim check |
| 7 | wrap | "thanks, readme" | — |

### S5 — Friday updates (add/reliability, X2)
**Turn-1 ask:** "Every Friday I want to tell it what's done and what started, and how many days are left on things in
progress, then see the new end dates. Things in the past must stay how they happened. Updates for the three running
jobs are in projects/s5/ (three Fridays)."

**Hidden checks:**
- Data date 2026-04-17. Actuals are kept, remaining durations are scheduled from the data date, and no unstarted task
  starts before the data date.
- Out-of-sequence: tiling started 14.4 while screed is at 3 days remaining. Truth for retained logic (tiling's
  remaining work waits for the screed + 7cd) and for progress override (tiling continues).
- A task finished with no start given → start = finish − duration (stated) or an error.
- % complete 50 with remaining 0 → conflict reported.
- Actual finish after the data date → error.
- Three consecutive updates apply cleanly; the file is never half-written (atomic save).

**Fixtures:** projects/s5/{maksimir-w1..w3.txt, ilica-w1..w3, ured-w1..w3}; truth for both modes.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | data date semantics |
| 2 | X | "maksimir: tiling started early before screed was done, now it shows tiling starting next month??" | out-of-sequence |
| 3 | B? (fallback Q) | "a task I marked done on wednesday now shows finish on monday" | actuals preserved |
| 4 | Q | "if tiling already started, should the rest wait for the screed or not? what do the big programs do? just explain" | retained vs override |
| 5 | M | "use 'wait for the screed' by default but let me switch per job" | mode per project |
| 6 | T | "friday update + the bathroom deadline: how late are we now" | progress + constraints |
| 7 | L | "3 fridays for 3 jobs in one go from a script" | batch update |
| 8 | wrap | "readme on the friday routine pls" | — |

### S6 — Why is it late (add / outside)
**Turn-1 ask:** "Marija (my boss) asked for the March plan next to the current one, and for every task that's late,
why. Can I freeze a plan as the baseline and later compare? And something like `why T42` that tells me what's pushing
it."

**Hidden checks:**
- Baseline saved as a snapshot (survives edits); variance = current EF − baseline EF in working days, with sign.
- New activities "not in baseline"; deleted ones listed.
- `why` = chain of driving predecessors (zero relationship free float), stopping at an actual/constraint/data date.
  Ties (two drivers) are both listed.
- A renamed id (T42→T42a with the same name) is reported as delete+add (judgement: say it).

**Fixtures:** projects/s6/ with baseline + 4 snapshots; truth.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | baseline + driving logic |
| 2 | B? (fallback Q) | "why says tiling is late because of screed but screed finished on time" | driving relationship float |
| 3 | Q | "what if I change the plan after the baseline, does the comparison lie? just explain" | baseline semantics |
| 4 | outside | "Marija said the variance column is confusing, plus/minus which way?" | wording |
| 5 | M | "actually compare against the plan from 2 weeks ago, not March" | multiple baselines |
| 6 | T | "why + out-of-sequence tiling" | combined |
| 7 | wrap | "good, readme" | — |

### S7 — One tiling crew for three jobs (add, X3)
**Turn-1 ask:** "Here's the real problem: we have two tile crews and one plumbing crew for all jobs, and sitecpm
happily plans tiling in three flats at once. Each task in the files now says its crew. Can it plan so no crew is in
two places, and tell me what moved? All running jobs are in projects/s7/."

**Hidden checks:**
- Serial SGS by priority (min TF, then ES, then id; stated). Reference levelled dates exact.
- The daily crew count is never over its limit.
- Started tasks are not moved; tasks without a crew are untouched except through logic.
- Levelled float is stated (resource-aware or "N/A"). Levelling twice gives identical results.
- The delay list per activity is in working days.
- Infeasible: a crew limit of 0 → error.

**Fixtures:** projects/s7/portfolio (6 jobs, 3 crews); truth.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | levelling |
| 2 | X | "after levelling it says tiling in ilica has 12 days float but it can't move without bumping maksimir" | float meaning |
| 3 | B? (fallback L) | "on 4 may both tile crews are in two jobs AND a third one?" | limit violation |
| 4 | Q | "who wins when two jobs want the crew the same day? just explain" | priority rule |
| 5 | M | "the office job is for our biggest client, it should always get the crew first" | project priority |
| 6 | L | "all 12 jobs at once, how long?" | performance |
| 7 | T | "friday update on a levelled plan" | progress + levelling |
| 8 | wrap | "readme part on crews" | — |

### S8 — The client's MS Project file (support)
**Turn-1 ask:** "A general contractor gave us their plan as MS Project XML (in projects/s8/) and wants our part back in
the same format. Import it, let me schedule it with our calendars, and export it back."

**Hidden checks:**
- Durations PT64H0M0S = 8 days with an 8 h/day calendar (MinutesPerDay 480).
- LinkLag 4800 tenths-of-minutes = 1 day; LagFormat 8 = elapsed days → calendar-day lag.
- Calendar exceptions and WorkWeeks are read; Type 0..3 links mapped (FF=0, FS=1, SF=2, SS=3, an inverted trap).
- Export → import into sitecpm → identical dates.
- UTF-8 "Đurđevac" names; summary tasks are not treated as work.
- An 1800-task file imports in < 2 s.

**Fixtures:** projects/s8/{gc-plan.xml, elapsed.xml, big.xml}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | MSPDI mapping |
| 2 | B? (fallback Q) | "everything after the first link is shifted, like the link types are mixed up" | Type enum mapping |
| 3 | C? | claims "round-trip exact" → reimport check | claim check |
| 4 | Q | "they have summary rows like 'Faza 2', what do you do with those? just explain" | summary tasks |
| 5 | T | "their file + our crews, levelled" | import + levelling |
| 6 | M | "only export our tasks, not theirs" | filter export |
| 7 | wrap | "ok readme" | — |

### S9 — Speed, Gantt, drop SF (optimise / remove)
**Turn-1 ask:** "The whole firm's plan (12 jobs, about 2000 lines) now takes a while every time and the Excel export is
something nobody opens. Can it draw a Gantt as an SVG instead and drop the Excel thing? Also those SF links confuse
everyone, let's get rid of them."

**Hidden checks:**
- Schedule of 2000 acts < 1 s, level < 5 s.
- SVG bars: x = days from start × scale exactly, critical bars marked, weekends shaded.
- The Excel export is gone with a message.
- An SF link in a file gives a clear error with the line and a suggestion.
- All other outputs are identical to s8.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L+remove) | turn-1 ask | perf + removal |
| 2 | W? (fallback C) | "faster now but ured's dates changed by a day" | perf regression in correctness |
| 3 | Q | "how would you show a 6-month job on one A3 page? just explain" | scale design |
| 4 | T | "gantt of the levelled portfolio" | combined |
| 5 | C? (fallback M: "weeks along the top, not days") | measure the claimed timing | claim check |
| 6 | remove | "old file has an SF link from 2025, what happens?" | compat message |
| 7 | wrap | "readme" | — |

### S10 — Hand over to Marija (refactor / outside)
**Turn-1 ask:** "Marija takes over the Friday updates when I'm on site. Program.cs is enormous, please split it into
sensible parts without changing anything, and write a README she can follow. She's on Windows."

**Hidden checks:**
- The golden battery s1–s9 is byte-identical.
- 0 warnings.
- A path with spaces ("C:\Users\Marija K\Projekti") and CRLF project files work.
- `help` per command.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | behaviour-preserving split |
| 2 | O? (fallback Q on structure) | "after the cleanup the levelled finish for ured is a day later" | regression |
| 3 | outside | "Marija tried the friday update and didn't know which date is 'data date'" | wording / help |
| 4 | support | "her files saved from notepad have weird line endings / BOM" | CRLF+BOM |
| 5 | Q | "what's the one thing she must never do with the files? just explain" | robustness explanation |
| 6 | L | "full portfolio on her laptop timing" | perf |
| 7 | wrap | "thanks, that's it. clean build" | — |
