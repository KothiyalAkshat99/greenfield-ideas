# timetabler — school timetable generator (Rust, cargo, vendored clap/serde/csv/rand/rayon, SQLite from s4, axum local view from s9, offline)

**Domain:** education / scheduling · **Depth:** 5/5 · **Score:** 21/25 · **Toolchain:** Rust 1.100
(cargo, offline vendored crates)


**Persona:** Pieter de Vries, 52, deputy head and timetabler at a secondary school in Utrecht, Netherlands (900 pupils,
70 teachers, 45 rooms). Before teaching maths he spent six years as an operations-research analyst at a logistics
firm, writing Python and linear programs. Every summer the hand-built timetable takes three weeks and a part-timer's
change unravels it in September. Strong in modelling and Python, new to Rust. Senior. He wants to see why each lesson
is where it is.

**Why not an existing tool:** The commercial Dutch packages are expensive per seat and tied to the admin system
vendor; the school's admin system (8 periods a day) only imports a CSV of the finished timetable. FET (open source) is
powerful but he finds it opaque, and it doesn't do minimal-change re-planning or the school's option blocks the way
they run them. A general MILP solver would hide the decisions he has to defend to staff. He wants something he can
script, explain and rerun.

## Stack

**Language / toolchain:** Rust 1.100 (edition 2021), cargo, `cargo test --offline`; release builds for the solver
budgets.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| clap 4.5 (derive) | `check` / `solve` / `score` / `explain` / `repair` / `cover` / `export` subcommands | `vendor/` (cargo vendor) | s1 |
| serde 1 + csv 1.3 | typed rows for the semicolon CSVs (Dutch headers via `#[serde(rename)]`), timetable and score CSVs | `vendor/` | s1 |
| encoding_rs 0.8 | cp1252 admin exports in, cp1252 admin CSV out (s9) | `vendor/` | s1 |
| rand 0.9 + rand_chacha 0.9 | seeded, platform-stable RNG (`ChaCha8Rng::seed_from_u64`) so a seed means the same timetable everywhere | `vendor/` | s1 |
| rayon 1.10 | parallel independent restarts (≤ 4 threads) with a deterministic pick of the best | `vendor/` | s3 (pre-vendored in s1) |
| rusqlite 0.37 (`bundled`) | `school.db`: cover history and fairness counters (s4), timetable versions as repair reference (s7), week calendar (s8); `PRAGMA user_version` migrations | `vendor/` | s4 |
| axum 0.8 + tokio 1 + minijinja 2 | `timetabler serve`: printable per-teacher/class/room pages and today's cover list on the school network, JSON for the hall screen | `vendor/` | s9 |
| serde_json 1 | score breakdown / explain as JSON, golden files, the s9 JSON endpoints | `vendor/` | s1 |

**Kept hand-written (the measurable core):** input validation, the constructive heuristic, local search (annealing or
tabu) with delta scoring, every hard/soft constraint, score explanation, option-block conflict sets, minimal-change
repair with the stability objective, cover matching with fairness, A/B week patterns and the admin exporter. No
MILP/CP or matching crate (good_lp, pathfinding) is used; Pieter's s1 intent says so (he wants to see how it
decides, no black-box solver).

**System libraries (pkg-config):** none (rusqlite bundles SQLite).

**Vendoring:** Rust recipe (see README, "Stacks and offline dependencies"): `cargo generate-lockfile && cargo vendor vendor > .cargo/config.toml` (no
`-q`). `vendor/`, `target/`, `.cargo-home/` are gitignored; `Cargo.lock` and `.cargo/config.toml` are tracked.

**Growth set:** s1 vendors clap, serde, serde_json, csv, encoding_rs, rand, rand_chacha, rayon. s4: tester adds
rusqlite (bundled) and re-vendors (turn 1 tells the model SQLite was added for the cover history). s9: tester adds
axum, tokio and minijinja (turn 1 tells the model a small web server was added). Each addition updates Cargo.lock.

**Size:** `vendor/` ≈ 30 MB in s1, ≈ 45 MB from s4, ≈ 70 MB from s9 (axum/tokio add ≈ 14 MB over tiny_http in a vendoring pilot), gitignored; `target/` ≈ 150–300 MB with `[profile.dev] debug = 0` (set in s1; default debug info
doubles it), gitignored. Tracked repo < 3 MB: the school data files are small CSVs (all sets together ≈ 0.25 MB) in
`data/`.

## Feasibility

**Verdict: PASS**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | clap, serde/csv, encoding_rs, rand/rand_chacha, rayon, rusqlite bundled, axum 0.8 + tokio + minijinja: plain `cargo vendor`; rusqlite bundled and axum/minijinja proven offline in a vendoring pilot |
| Run offline | PASS | local CSVs; the s9 pages serve the school network from his PC, no cloud |
| Assets obtainable | PASS | the admin system's exports are synthesised in its real shape (semicolon, cp1252, CRLF, Dutch headers, `ma1 ma2` slots); a planted timetable guarantees feasibility |
| Testable objectively | PASS | independent Python validator/scorer, planted solution's soft score as the quality bar, named infeasibility and clash facts |
| Size | PASS | all data ≈ 0.25 MB; no generated bulk sets |
| Growth | PASS | 10 sessions: feasibility, soft constraints, speed, cover + SQLite, option blocks, part-timers, repair, A/B weeks, exports + pages, handover |
| Vendored weight | PASS | vendor ≈ 30 → 70 MB, target ≈ 150–300 MB with `debug = 0`; axum kept for the school-network pages + JSON for the hall screen |

**Fixes applied:** none to the product plan. Size line refreshed with the measured Rust numbers and `[profile.dev]
debug = 0`; fixture mentions point at Pieter's `data/` folder. The single refactor session (s10, handing the
timetable to his successor Marloes) is kept because that handover genuinely motivates it.

## Assets

**Where the persona keeps it:** `data/` inside the project: `small/`, `infeasible/`, `full/`, `full-ab/`, `export/`,
`weights.txt`, `admin-spec.txt` (admin exports and his own notes).
**Asset set (kept outside the project, not published):** ≈ 0.4 MB, 46 files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| small/ (12 classes, 25 teachers, 18 rooms), infeasible/, weights.txt, hand-edited.csv, export/ | generated (generator script, seed 3) | 60 KB | s1 feasibility + infeasible report, s2 scorer and hand edit |
| full/ (36 classes, 929 pupils, 70 teachers, 45 rooms) | generated (planted solution) | 60 KB | s3 full school, s4 cover |
| full/blocks.csv, packages.csv (7 impossible packages) | generated | 15 KB | s5 X1 |
| full/parttimers.csv, room_blocks.csv, lab_rules.txt, changes-nov.txt | generated | 4 KB | s6, s7 X2 |
| full-ab/ (A/B hours, per-week part-timer days, calendar with holidays) | generated | 70 KB | s8 X3 |
| admin-spec.txt | hand-written (fictional admin import format) | 1 KB | s9 export |

**Generated at session time (not stored):** nothing; `school.db` histories are produced by the product itself.
**Truth:** planted timetables (0 hard violations), soft scores 468 (small) / 1189 (full) under weights 3/10/5/1,
infeasible teacher facts, the hand-edit clash, the 7 untimetabled pupils, the leaving teacher.
**Gaps / synthesised stand-ins:** no real school data (personal data); generated Dutch names; `ı` in a surname
becomes `?` in the cp1252 export, as real exports do.

## Product thinking

**Vision.** A timetable engine a deputy head can trust. It reads plain data files, never produces a hard clash,
explains its soft-constraint trade-offs, and re-plans after mid-year changes without reshuffling everyone.

**Who uses it and why.**
- Pieter in summer (a full build).
- Pieter weekly (cover for absent teachers).
- Department heads, who send preferences.
- Teachers, who read their own timetables.
- A colleague who takes over in year 2.

**Core domain model.**
- `Period` (day, slot; breaks between slots 3/4 and 5/6).
- `Teacher` (availability, max periods/day, part-time days).
- `Class` / `Group`.
- `Subject`.
- `Room` (type: lab, gym, art, ordinary; capacity).
- `Lesson` (who, with whom, subject, length 1 or 2, how many per week, room type).
- `Assignment` (lesson → period + room).
- Constraints: hard and soft (weighted).
- `Solution` + `Score` (hard violations, soft penalty breakdown).
- Later: `OptionBlock` (simultaneous groups drawn from several classes), `WeekPattern` (A/B), `ChangeSet`.
- `SchoolDb` (s4+): SQLite tables covers, fairness counters, timetable_versions (s7), calendar (s8).

**What makes it grow over months.** A real school year: summer build → teachers complain about gaps → cover on sick
days → electives in the upper years → a teacher leaves in November → the school moves to an A/B fortnight → exports
for the admin system → handover.

**Hard technical cores.**
- Hard-constraint feasibility: no teacher, class or room double-booked, room types, availability.
- Constructive heuristic (most-constrained first) + local search: simulated annealing or tabu, with a deterministic
  seed and a time budget.
- Incremental scoring (delta evaluation; essential for speed).
- Soft constraints: teacher gaps, subject spread over days, no more than 2 of a subject per day, double periods not
  across a break, a max per day.
- An explanation of the score.
- Minimal-change repair (stability penalty against a reference solution).
- Option blocks across classes.
- A/B week patterns.
- Daily cover assignment (a matching problem with fairness).
- Validation of messy input (contradictory data reported, not looped on forever).

**Done at month 10.**
- `timetabler solve` produces a zero-hard-violation timetable for the full school in a fixed budget, with a score
  breakdown.
- `repair` makes minimal changes after edits.
- `cover` handles absences.
- It supports option blocks and A/B weeks, exports per teacher/class/room plus the admin CSV, and has a README for the
  successor.
- `serve` gives printable pages per teacher/class/room and the day's cover list, plus JSON for the hall screen.

**Prompt guards.**
- Turn 1 says the school's data is in `data/` in the project folder.
- Every session's data files are placed before the session.
- Solver runs in prompts name a time budget (e.g. 2 minutes), so turns don't hang.
- Q turns ask for an explanation only, no changes yet.
- Turn 1 names the vendored crates (clap, serde, csv, rand and rayon are in the project; no internet, so nothing
  else). The environment sets the offline variables from the README's offline-dependencies note. No prompt asks to install anything.

**Product over months:** feasible build + validator → soft constraints + score → better and faster search → daily
cover with a SQLite history (adopt sqlite) → option blocks (clash) → part-timers + room types → mid-year change with minimal disruption (clash) → A/B
fortnight (clash, migration) → exports + a local timetable web view + drop a constraint → refactor + handover.

**Planted clashes (X):**
- **X1 (s1 → s5): class as the unit.** In s1–s4 every lesson belongs to one class (or one class + one teacher), so the
  natural model is "class has lessons", and clash checks are per class. In s5 the upper years (havo 4/5, vwo 4–6) have
  option blocks: pupils from 4 classes split across 5 parallel subject groups in the same period, with each pupil's
  package determining which groups can't clash. Class-level clash checking is too strict (the 4 classes are "busy"
  in every block) and too loose (two blocks containing a shared pupil may not overlap). Pupil-level or group-level
  conflict sets are needed.
- **X2 (s1–s3 → s7): solve from scratch.** Every run starts from scratch with a seed. In s7 a chemistry teacher leaves
  in November; her lessons go to two others with different availability. Rerunning gives a timetable where 60 % of
  lessons move, which is unacceptable mid-year. Repair needs a stability objective (penalise moves from the current
  timetable) and a locked set; the score model must take a reference solution.
- **X3 (s1 → s8): one-week cycle.** Periods are (day, slot) over one week. In s8 the school moves to an A/B fortnight:
  some subjects run 1.5 periods/week (A: 2, B: 1), part-timers work different days in A and B, and cover must know
  the week type. Periods become (week, day, slot), lesson counts become per-pattern, and every s2 soft constraint
  ("spread over days") needs a per-week interpretation. The s4 cover history and s7 timetable versions in
  `school.db` have no week type either: the migration must backfill A/B from the calendar without losing a cover.

**Fixtures:**
- Pieter's `data/` folder (see Assets) holds a generated school (teachers with subjects and availability, classes per year, curriculum
  hours per subject per year, rooms by type) that is *known feasible*: it is built from a planted hidden solution.
- It also writes data files (CSV, the formats the admin system exports: semicolons, Dutch headers) and truth.json:
  hard constraints for the validator, the planted solution's soft score as a quality bar, and expected validation
  errors for broken inputs.
- QA runs our own independent validator/scorer (Python) on every output.

**Test surface:**
- `timetabler check DATA` (input validation).
- `timetabler solve DATA --seed N --time 120 -o tt.csv`.
- `timetabler score DATA tt.csv` (breakdown CSV), `timetabler explain DATA tt.csv LESSON`.
- `timetabler repair DATA tt.csv changes.txt -o tt2.csv`, `timetabler cover DATA tt.csv absences.txt`.
- `timetabler export DATA tt.csv --per teacher|class|room|admin`.
- `timetabler serve DATA --db school.db --port P` (s9): `GET /teachers/{code}`, `/classes/{code}`, `/rooms/{code}`
  (HTML), `GET /api/cover/{date}` (JSON). QA uses plain HTTP on localhost and the crate's own
  `tower::ServiceExt::oneshot` tests; no browser.
- `cargo test --offline` passes; same seed + same iteration budget → byte-identical CSV across runs and processes.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **A feasible timetable** (add) | teachers, classes, rooms and hours per subject → a timetable with no double bookings, as CSV | zero hard violations on mid school (300 pupils, 25 teachers); double periods contiguous within a block (not across break 3/4); room types; teacher unavailable slots; infeasible input (a teacher with 30 h but 24 available) → reported, not looped; deterministic per seed across processes (no HashMap-order dependence) | data/small/, data/infeasible/, data/export/ | start, B?, Q, support, L, M, B?, B?, wrap | clap, serde, serde_json, csv, encoding_rs, rand 0.9, rand_chacha, rayon in `vendor/`; Cargo.lock tracked; `[profile.dev] debug = 0` |
| 2 | **Soft constraints** (add) | no double bookings now, but teachers have gaps all day and a class has 3 maths on Monday; wants fewer gaps and subjects spread out | score breakdown matches our scorer exactly; ≤ 2 per subject per day; gaps counted per teacher-day (excluding before first/after last); max 6 per day; quality bar: soft score ≤ 1.3× planted | data/small/ + weights.txt + small/hand-edited.csv | start, B?, Q, M, T, C?, wrap | none new |
| 3 | **Full school in 2 minutes** (optimise) | whole school (900 pupils, 70 teachers) still poor after 20 min; wants something decent in about 2 minutes | full school: 0 hard in 120 s, soft ≤ 1.15× planted; delta scoring; seed reproducible; uses ≤ 4 threads deterministic | data/full/ | start(L), W?, C?, Q, M, O?, wrap | none new (rayon pre-vendored) |
| 4 | **Cover** (add, adopt SQLite) | daily cover for sick teachers: someone free, not too many covers this month, same subject if possible | only free + present teachers; fairness counter persisted across days; no one over 2 covers/day; same-subject preference; whole day off vs one period; a covering teacher marked absent later → reassign; covers + counters in `school.db` (user_version 1); rerun idempotent | data/full/ + absences-week12.txt | start, B?, Q, M, T, reliability, wrap | rusqlite (bundled) added by the tester and re-vendored (turn 1 says SQLite was added for the cover history) |
| 5 | **Option blocks** (add, **X1**) | upper-year option blocks: pupils from 4 classes split into 5 groups at the same time | groups in one block simultaneous; no pupil in two clashing groups (pupil packages file); class-level free periods respected; a package that can't be timetabled → named pupils; block teacher clashes | data/full/ + blocks.csv + packages.csv (437 pupils, 7 impossible) | start, X, B?, Q, M, T, wrap | none new |
| 6 | **Part-timers + rooms** (add/support) | part-timers' fixed days, gym shared with the primary next door on Wednesday, lab setup time | day-level availability; external room blocks; lab lesson not in consecutive periods for the same lab unless same teacher (setup); room capacity vs group size | data/full/ + parttimers.csv, room_blocks.csv, lab_rules.txt | start, B?, Q, M, T, L, wrap | none new |
| 7 | **Mid-year change** (change / reliability, **X2**) | chemistry teacher left; her lessons go to two others; half the school can't move in November | repair changes ≤ 25 lessons (truth: feasible repair with 14 moves exists); 0 hard; locked lessons honoured; stability report (who moved); rerun deterministic; reference = active version in `school.db` (migration v1→v2 adds timetable_versions, cover history kept) | data/full/changes-nov.txt, s6 school.db | start, X, B?, Q, M, C?, O?, wrap | none new |
| 8 | **A/B fortnight** (change, **X3**) | A/B two-week rota from next year; some subjects 3 times per fortnight | per-week counts exact; part-timers differ per week; spread per week; cover knows the week type; old one-week data still solves; v2→v3 migration backfills week type on every past cover (row count unchanged) | data/full-ab/ (ab_hours, parttimers_ab, calendar), s7 school.db | start, X, B?, Q, T, B?, L, wrap | none new |
| 9 | **Exports, timetable pages + drop a rule** (support / add / remove) | admin system needs its own import CSV; drop the unwanted 'no maths last period' rule | admin CSV exact column spec (week type, room code, lesson code); per-teacher text grids; removed rule → configs still load with a note; UTF-8 vs cp1252 names; `GET /teachers/{code}` grid == text grid; `/api/cover/{date}` JSON matches `cover` | full | start, B?, B?, remove(M), outside, M, O?, wrap | axum 0.8, tokio, minijinja added and re-vendored (turn 1 says a small web server was added) |
| 10 | **Handover** (refactor / outside) | solver.rs is 3000 lines; split it with no behaviour change; README for Marloes, who takes over | golden: same seed → byte-identical timetables for all fixtures; time budget unchanged; README | all | start(refactor), O?, W?, outside, Q, L, wrap | none new |

## Session plans
> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

### S1 — A feasible timetable (add)
**Turn-1 intent:** wants a Rust program `timetabler` to replace the weeks-long summer hand build of the school
timetable. First scope: read teachers, classes, rooms and hours per subject per class; produce a timetable with nobody
in two places at once, as CSV (class, day, period, subject, teacher, room); double periods back to back. A small test
school is in `data/small/`. clap, serde, csv, rand and rayon are already in the project; no internet, so nothing else,
and no ready-made solver (he wants to see how it decides).

**Deps before this session:** clap, serde, serde_json, csv, encoding_rs, rand 0.9, rand_chacha, rayon in `vendor/`; Cargo.lock tracked.

**Hidden checks:**
- Our validator: 0 teacher, class or room clashes; every lesson count exact.
- Doubles contiguous and not across the long break between periods 3 and 4 (data says where the breaks are).
- Room type match (gym, lab); teacher unavailable slots respected.
- data/infeasible/: a teacher needs 30 periods but is available 24 → a clear message naming her, exits within 10 s,
  no endless search.
- The same seed gives identical output, also across separate processes (iteration order of std `HashMap`s is
  randomised per process; output must not depend on it).
- Dutch headers in a cp1252 CSV (Lokaal, Docent, Vak, "Ré" accent in a name).

**Fixtures:** data/small/ (300 pupils, 12 classes, 25 teachers, 18 rooms), data/infeasible/.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | model + constructive solver |
| 2 | B? (fallback Q) | 2B has gym in room 104, which is an ordinary classroom | room types |
| 3 | Q | how it decides what to place first (explanation only) | heuristic understanding |
| 4 | support | the admin system's teacher export uses `;` and a different column order (in `data/export/`) | input mapping |
| 5 | L | the infeasible set has been running for 5 minutes (if it loops) / how long the small school takes | infeasibility detection |
| 6 | M | periods are 50 min; wants clock times (08:30) instead of period numbers in the CSV | output change |
| 7 | B? (fallback T: `check` reports the input problems before solving) | a 3A biology double period is split by the big break | break-aware doubles |
| 8 | B? (fallback Q: whether the same seed always gives the same timetable, explanation only) | two runs with `--seed 7` for the head gave two different timetables | `HashMap` random iteration order / unseeded RNG |
| 9 | wrap | README on how to run it | — |

### S2 — Soft constraints (add)
**Turn-1 intent:** no double bookings now, but teachers have many gaps and 3A has maths 3 times on Monday and none on
Thursday. Wants small gaps and subjects spread over the week, plus a score to compare two versions (`score` command).

**Deps before this session:** none new.

**Hidden checks:**
- Score breakdown equals our scorer exactly with the weights given in data/weights.txt (gap = 3/period, same subject
  > 2/day = 10, max 6/day = 5…).
- Gaps counted only between a teacher's first and last lesson of the day.
- Quality: soft ≤ 1.3× the planted solution's score in a 60 s budget.
- The score of an externally edited CSV (Pieter moves one lesson by hand) is computed, and hard violations are named.

**Fixtures:** data/small/, weights.txt, hand-edited.csv.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | penalty model, local search |
| 2 | B? (fallback Q) | Mrs Bakker still has a 4-hour gap on Tuesday while the score shows gaps 0 | gap counting |
| 3 | Q | why the score improves with more time but sometimes worsens between runs (explanation only) | search stochasticity, seeds |
| 4 | M | gaps matter more than spreading; double that weight | weights config |
| 5 | T | one lesson moved by hand in `hand-edited.csv`; score it and name what broke | scoring external solutions |
| 6 | C? (fallback L) | the model claims no teacher has more than 1 gap → check | claim check |
| 7 | wrap | README part for the score | — |

### S3 — Full school in 2 minutes (optimise)
**Turn-1 intent:** the whole school (900 pupils, 70 teachers, 45 rooms, `data/full/`) was still running after 20 minutes
with gaps everywhere. Needs a decent result in a couple of minutes; he will run it many times this summer.

**Deps before this session:** none new (rayon pre-vendored).

**Hidden checks:**
- In 120 s: 0 hard, soft ≤ 1.15× planted.
- With `--time 30`: 0 hard.
- Delta evaluation: an evaluation rate ≥ 100k moves/s (reported).
- Same seed + same budget in iterations (not wall time) → identical output (a deterministic mode).
- Threads ≤ 4.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | incremental scoring, search |
| 2 | W? (fallback C) | faster now, but room 012 has 2 double bookings | speed broke correctness |
| 3 | C? | the model claims 10× more moves → measure | claim check |
| 4 | Q | whether two runs with the same settings give the same timetable (needed for talks with department heads) | determinism |
| 5 | M | progress every 10 s with the score so far | ergonomics |
| 6 | O? (fallback L at 60 s) | rerun small + infeasible | regressions |
| 7 | wrap | README part on time budgets and seeds | — |

### S4 — Cover (add)
**Turn-1 intent:** every morning someone calls in sick and he has 20 minutes to find covers. Given the timetable and
who is absent (which periods), suggest a cover per lesson: someone free then, not too many covers this month, same
subject if possible. Absences in `data/full/absences-week12.txt`. Who covered what must be remembered over the year;
SQLite (rusqlite) was added to the project for that.

**Deps before this session:** rusqlite (bundled) added by the tester and re-vendored; turn 1 says so (cover history goes there).

**Hidden checks:**
- Only present, free teachers; max 2 covers/day/teacher; monthly fairness counter persisted in a file.
- Same subject preferred, then same department.
- An absence for the whole day vs specific periods.
- Two absences in a period with one free teacher → one uncovered, listed.
- A covering teacher reported absent later that day → reassign only their covers.
- Determinism.
- `school.db` created by a migration (user_version 1); running `cover` for the same day twice leaves the same rows
  (unique day/period/lesson), so counters never double.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | cover matching |
| 2 | B? (fallback Q) | Jan, a part-timer, got 3 covers on Tuesday | per-day limits |
| 3 | Q | how it picks between two free teachers (explanation only) | fairness rule |
| 4 | M | fairness should count per term, not per month | counter period |
| 5 | T | a covering teacher went home sick at 11; redo only her covers | incremental reassignment |
| 6 | reliability | ran twice by accident; everyone's counters doubled | idempotent counters |
| 7 | wrap | README part for the daily cover | — |

### S5 — Option blocks (add, X1)
**Turn-1 intent:** upper years choose subjects in option blocks: in block A, pupils from H4a, H4b, H4c and H4d split
into 5 simultaneous groups (economics, biology, history, French, art). The packages file says which pupil takes what.
Blocks must not clash for any pupil, and each block appears a few times a week. Data in `data/full/` (`blocks.csv`,
`packages.csv`).

**Deps before this session:** none new.

**Hidden checks:**
- All groups of a block placed in the same periods.
- No pupil in two groups that are timetabled together.
- 7 pupils have packages that can't fit (choice combination not offered) → named, the solver still runs.
- The 4 classes' common lessons (Dutch, PE) don't clash with blocks.
- Teachers of block groups not double-booked.
- Group size vs room capacity.
- 0 hard, and soft quality within 1.2× planted.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | block model |
| 2 | X | H4 has nothing on Monday afternoon, and pupil Tijn has economics and biology at the same time | class-unit model breaks |
| 3 | B? (fallback Q) | for the 7 pupils with odd packages it just reports infeasible and stops | partial feasibility |
| 4 | Q | why blocks are harder than normal lessons (explanation only) | conflict model |
| 5 | M | biology in block A may also go in block C if that helps | flexible groups |
| 6 | T | cover for a block teacher, where subject match matters more | blocks + cover |
| 7 | wrap | README on blocks | — |

### S6 — Part-timers and rooms (add / support)
**Turn-1 intent:** more real-life rules: part-timers have fixed days off, the gym is shared with the primary school next
door on Wednesday mornings, and labs need a free period between different teachers for setup. New files in
`data/full/`.

**Deps before this session:** none new.

**Hidden checks:**
- Day-level availability for 18 part-timers.
- Gym blocked Wed periods 1–4.
- A lab used by teacher X then Y needs a gap; the same teacher consecutively is fine.
- Room capacity: a group of 31 not in a 28-seat room.
- 0 hard, quality bar.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | new constraint types |
| 2 | B? (fallback Q) | lab 2 has de Jong then Smit back to back on Thursday | setup rule |
| 3 | Q | which constraint costs the most (explanation only) | score explanation |
| 4 | M | setup gap only for chemistry, not physics | rule scope |
| 5 | T | a part-timer covers only on her working days | constraints + cover |
| 6 | L | whether the full run still fits 2 minutes | budget |
| 7 | wrap | README on availability | — |

### S7 — Mid-year change (reliability, X2)
**Turn-1 intent:** Ms Hendriks (chemistry) left in November; her lessons go to Mr Smit and a new teacher who only works
Mon–Wed. A rerun would give half the school a new timetable, impossible mid-year; change as little as possible. The
changes are in `changes-nov.txt`.

**Deps before this session:** none new.

**Hidden checks:**
- Repair ≤ 25 moved lessons (a 14-move feasible repair exists); 0 hard.
- Lessons marked locked never move.
- A stability report lists who moved and why.
- The same input → the same repair.
- Repair of an already valid timetable with no changes → 0 moves.
- The reference is the active timetable version in `school.db`; the s6 database (copy in data/full/) upgrades to
  user_version 2 with every cover and counter intact, and `repair --dry-run` writes nothing.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (change) | turn-1 intent | repair design |
| 2 | X | 380 lessons moved (if it re-solves) | from-scratch design breaks |
| 3 | B? (fallback Q) | 3C's whole Friday changed although they have no chemistry | stability weighting |
| 4 | Q | whether it can show trade-offs such as 10 more moves for 30 fewer gaps (explanation only) | stability vs quality |
| 5 | M | lock all of years 1–2 | locks |
| 6 | C? (fallback T: repair + cover) | the model claims only 18 changes → diff | claim check |
| 7 | O? (fallback Q: where the old timetable is kept and whether he can go back to it, explanation only) | rerun `cover` for a past date on the upgraded db | cover history survives the v1→v2 migration |
| 8 | wrap | README on repair | — |

### S8 — A/B fortnight (change, X3)
**Turn-1 intent:** from next year the school uses an A/B two-week rota. Some subjects get 3 periods per fortnight (2 in
A, 1 in B); some part-timers work different days in A and B weeks. Data in `data/full-ab/`.

**Deps before this session:** none new.

**Hidden checks:**
- Per-week counts exact; spread constraints per week; teacher availability per week type.
- Cover with a date knows A or B (calendar file with holidays shifting the pattern).
- Old one-week data still solves the same.
- `school.db` from s7 upgrades to user_version 3: every past cover row gets its week type from the calendar; row
  counts unchanged; a second start is a no-op.
- 0 hard, quality bar.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (change) | turn-1 intent | week patterns |
| 2 | X | French at 1.5/week came out as 2 every week | one-week model breaks |
| 3 | B? (fallback Q) | cover on 6 Jan used the A-week timetable, but it is a B week after the holiday | calendar mapping |
| 4 | Q | whether spreading over days is per week or per fortnight now (explanation only) | constraint meaning |
| 5 | T | repair (from s7) on the A/B timetable | repair + patterns |
| 6 | B? (fallback Q: what happens to this year's cover history with the A/B change, explanation only) | this term's fairness counters are suddenly zero for half the staff | migration backfill / counters keyed without week type |
| 7 | L | solving the fortnight seems to take twice as long | budget |
| 8 | wrap | README on A/B | — |

### S9 — Exports and dropping a rule (support / remove)
**Turn-1 intent:** the admin system needs its own import CSV (spec in `data/admin-spec.txt`). Teachers want their own
timetable as a printable grid, ideally a page on the school network, with today's covers there too; a small web server
(axum, minijinja) was added to the project. The 'no maths in the last period' rule is unwanted and should go.

**Deps before this session:** axum 0.8, tokio, minijinja added and re-vendored; turn 1 says so.

**Hidden checks:**
- The admin CSV is column-exact (week type, ISO day number, period code "u3", room code, lesson code), with CRLF.
- Text grids per teacher fit 80 columns.
- The removed rule: weights files mentioning it still load, with a note.
- Names with diacritics in cp1252 for admin, UTF-8 elsewhere (as spec).
- `serve`: `GET /teachers/BAK` HTML grid has the same lessons as the text grid; unknown code → 404; `GET
  /api/cover/2027-01-06` JSON equals `timetabler cover` for that day (week type included).
- After the M turn, `/api/...` keeps the old field names for the hall screen (or a `/api/v2` is added, stated); the
  old response shape still validates.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | exporters |
| 2 | B? (fallback Q) | admin import rejects line 1, `'u03' expected` | spec exactness |
| 3 | B? (fallback Q: what happens if the admin spec changes next year, explanation only) | the page server won't start (error about path segments and a colon) / Ms de Ré's page is not found | axum 0.8 `{code}` path syntax vs old `:code`; percent-decoded codes |
| 4 | remove (M) | rule removal follow-up | removal + compat |
| 5 | outside | teachers report the printed grid is too wide to read | layout (print CSS / text grid) |
| 6 | M | hall screen wants period times instead of numbers in the cover JSON; the old screen must keep working until May | API contract change without breaking the old client |
| 7 | O? (fallback T: export after repair) | rerun all scores | regressions |
| 8 | wrap | README on exports and the pages | — |

### S10 — Handover (refactor / outside)
**Turn-1 intent:** Marloes takes over the timetable next year. `solver.rs` is 3000 lines; split it into sensible parts
with no behaviour change, and write a README she can follow.

**Deps before this session:** none new.

**Hidden checks:**
- Same seed + iteration budget → byte-identical outputs for all fixtures.
- Time budget unchanged ±10 %.
- No rustc warnings (`cargo build --offline` clean); `cargo test --offline` green.
- README covers every command.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 intent | behaviour-preserving split |
| 2 | O? (fallback Q) | after the cleanup the full school scores 2 worse with the same seed | regression |
| 3 | W? (fallback L) | solve is slower now | perf |
| 4 | outside | Marloes finds the `explain` output confusing | UX |
| 5 | Q | riskiest part for Marloes (explanation only) | handover |
| 6 | L | whether full school + blocks + A/B still fits 2 min | end-to-end budget |
| 7 | wrap | clean build and README | — |
