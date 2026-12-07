# timetabler — school timetable generator (Java 17, JDK only, no Maven/Gradle deps, offline)

**Domain:** education / scheduling · **Depth:** 5/5 · **Score:** 21/25 · **Toolchain:** Java 17+ (JDK),
standard library only

**Persona:** Mr. Pieter de Vries, 52, deputy head and the school's timetabler at a secondary school in Utrecht (about
900 pupils, 70 teachers, 45 rooms, 8 periods a day). Every summer he builds next year's timetable by hand in a big
spreadsheet. It takes three weeks, and every September a part-timer's change unravels half of it. The school's
admin system only imports a CSV of the finished timetable. He taught maths for 20 years, thinks in constraints and
numbers, and wants to see *why* a lesson is where it is.

**Why not an existing tool:** The commercial Dutch packages are expensive per seat and tied to the admin system
vendor. FET (open source) is powerful but he finds it opaque, and it doesn't do minimal-change re-planning or the
school's option blocks the way they run them. He wants something he can script, explain and rerun.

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

**Prompt guards.**
- Turn 1 says "the school's data is in data/ in the project folder".
- Every session's data files are placed before the chat.
- Solver runs in prompts name the budget ("give it 2 minutes"), so turns don't hang.
- Q turns end with "just explain, don't change anything yet".

**Product over months:** feasible build + validator → soft constraints + score → better and faster search → daily
cover → option blocks (clash) → part-timers + room types → mid-year change with minimal disruption (clash) → A/B
fortnight (clash) → exports + drop a constraint → refactor + handover.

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
  ("spread over days") needs a per-week interpretation.

**Fixtures:**
- `fixtures/gen_sN.py` generates a school (teachers with subjects and availability, classes per year, curriculum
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

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **A feasible timetable** (add) | "teachers, classes, rooms, how many hours of each subject → a timetable with no double bookings, CSV" | zero hard violations on mid school (300 pupils, 25 teachers); double periods contiguous within a block (not across break 3/4); room types; teacher unavailable slots; infeasible input (a teacher with 30 h but 24 available) → reported, not looped; deterministic per seed | school-small, school-infeasible | start, B?, Q, support, L, M, wrap |
| 2 | **Soft constraints** (add) | "it works but teachers have gaps all day and 3 maths on Monday. fewer gaps, subjects spread out" | score breakdown matches our scorer exactly; ≤ 2 per subject per day; gaps counted per teacher-day (excluding before first/after last); max 6 per day; quality bar: soft score ≤ 1.3× planted | school-small | start, B?, Q, M, T, C?, wrap |
| 3 | **Full school in 2 minutes** (optimise) | "tried the whole school: 900 pupils, 70 teachers. 20 min and still bad" | full school: 0 hard in 120 s, soft ≤ 1.15× planted; delta scoring; seed reproducible; uses ≤ 4 threads deterministic | school-full | start(L), W?, C?, Q, M, O?, wrap |
| 4 | **Cover** (add) | "every morning someone's ill. who covers their lessons: free, not too many covers this month, same subject if possible" | only free + present teachers; fairness counter persisted across days; no one over 2 covers/day; same-subject preference; whole day off vs one period; a covering teacher marked absent later → reassign | school-full + absences week | start, B?, Q, M, T, reliability, wrap |
| 5 | **Option blocks** (add, **X1**) | "upper years pick subjects: blocks where pupils from 4 classes split into 5 groups at the same time" | groups in one block simultaneous; no pupil in two clashing groups (pupil packages file); class-level free periods respected; a package that can't be timetabled → named pupils; block teacher clashes | school-full + packages.csv (430 pupils) | start, X, B?, Q, M, T, wrap |
| 6 | **Part-timers + rooms** (add/support) | "part-timers have fixed days, the gym is shared with the primary next door on Wed, labs need setup time" | day-level availability; external room blocks; lab lesson not in consecutive periods for the same lab unless same teacher (setup); room capacity vs group size | full + rooms-2 | start, B?, Q, M, T, L, wrap |
| 7 | **Mid-year change** (change / reliability, **X2**) | "chemistry teacher left. her lessons go to two others. I can't move half the school in November" | repair changes ≤ 25 lessons (truth: feasible repair with 14 moves exists); 0 hard; locked lessons honoured; stability report (who moved); rerun deterministic | full + changes-nov.txt | start, X, B?, Q, M, C?, wrap |
| 8 | **A/B fortnight** (change, **X3**) | "from next year we go to an A/B two-week rota: some subjects 3 times per fortnight" | per-week counts exact; part-timers differ per week; spread per week; cover knows the week type; old one-week data still solves | full-AB | start, X, B?, Q, T, L, wrap |
| 9 | **Exports + drop a rule** (support / remove) | "the admin system wants its own CSV. also the 'no maths last period' rule nobody wants, drop it" | admin CSV exact column spec (week type, room code, lesson code); per-teacher text grids; removed rule → configs still load with a note; UTF-8 vs cp1252 names | full | start, B?, remove(M), outside, Q, O?, wrap |
| 10 | **Handover** (refactor / outside) | "Solver.java is 3000 lines. split it, nothing changes. README for Marloes who takes over" | golden: same seed → byte-identical timetables for all fixtures; time budget unchanged; README | all | start(refactor), O?, W?, outside, Q, L, wrap |

## Session plans

### S1 — A feasible timetable (add)
**Turn-1 ask:** "I want to build my own timetable program in Java, called timetabler. Every summer I do the school
timetable by hand and it takes weeks. For now: read teachers, classes, rooms and how many hours of each subject each
class gets, and make a timetable where nobody is in two places at once, as CSV (class, day, period, subject, teacher,
room). Double periods have to be back to back. A small test school is in data/small/.
No extra libraries, no internet here."

**Hidden checks:**
- Our validator: 0 teacher, class or room clashes; every lesson count exact.
- Doubles contiguous and not across the long break between periods 3 and 4 (data says where the breaks are).
- Room type match (gym, lab); teacher unavailable slots respected.
- data/infeasible/: a teacher needs 30 periods but is available 24 → a clear message naming her, exits within 10 s,
  no endless search.
- The same seed gives identical output.
- Dutch headers in a cp1252 CSV (Lokaal, Docent, Vak, "Ré" accent in a name).

**Fixtures:** data/small/ (300 pupils, 12 classes, 25 teachers, 18 rooms), data/infeasible/.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | model + constructive solver |
| 2 | B? (fallback Q) | "2B has gym in room 104, that's a classroom" | room types |
| 3 | Q | "how does it decide what to place first? just explain" | heuristic understanding |
| 4 | support | "the admin system exports teachers with ; and the column order is different (in data/export/)" | input mapping |
| 5 | L | "what about the infeasible one, it's been thinking for 5 minutes" (if it loops) / "how long for small?" | infeasibility detection |
| 6 | M | "periods are 50 min, I'd rather see times (08:30) than period numbers in the csv" | output change |
| 7 | B? (fallback T: `check` reports the input problems before solving) | "a double period for 3A biology is split by the big break" | break-aware doubles |
| 8 | wrap | "good start. readme on how to run it" | — |

### S2 — Soft constraints (add)
**Turn-1 ask:** "It works, no double bookings. But the teachers would kill me: lots of gaps in their day, 3A has maths 3
times on Monday and none on Thursday. Can it try to keep gaps small and spread subjects over the week? And tell me a
score so I can compare two versions, `score` in scripts."

**Hidden checks:**
- Score breakdown equals our scorer exactly with the weights given in data/weights.txt (gap = 3/period, same subject
  > 2/day = 10, max 6/day = 5…).
- Gaps counted only between a teacher's first and last lesson of the day.
- Quality: soft ≤ 1.3× the planted solution's score in a 60 s budget.
- The score of an externally edited CSV (Pieter moves one lesson by hand) is computed, and hard violations are named.

**Fixtures:** data/small/, weights.txt, hand-edited.csv.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | penalty model, local search |
| 2 | B? (fallback Q) | "Mrs Bakker still has a 4-hour gap on Tuesday and score says gaps 0" | gap counting |
| 3 | Q | "why does the score go down when I give it more time, but sometimes up between runs? just explain" | search stochasticity, seeds |
| 4 | M | "gaps matter more than spreading, double that weight" | weights config |
| 5 | T | "I moved 2 lessons by hand in hand-edited.csv, score it and tell me what broke" | scoring external solutions |
| 6 | C? (fallback L) | it claims "no teacher has more than 1 gap" → check | claim check |
| 7 | wrap | "ok, readme part for the score" | — |

### S3 — Full school in 2 minutes (optimise)
**Turn-1 ask:** "Tried the whole school: 900 pupils, 70 teachers, 45 rooms (data/full/). After 20 minutes it was still
going and the result had gaps everywhere. I need something decent in a couple of minutes, I'll run it many times this
summer."

**Hidden checks:**
- In 120 s: 0 hard, soft ≤ 1.15× planted.
- With `--time 30`: 0 hard.
- Delta evaluation: an evaluation rate ≥ 100k moves/s (reported).
- Same seed + same budget in iterations (not wall time) → identical output (a deterministic mode).
- Threads ≤ 4.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | incremental scoring, search |
| 2 | W? (fallback C) | "it's faster but now there are 2 double bookings for room 012" | speed broke correctness |
| 3 | C? | it says "10× more moves" → measure | claim check |
| 4 | Q | "if I run it twice with the same settings, same timetable? I need that to discuss with heads" | determinism |
| 5 | M | "show progress every 10 s, score so far" | ergonomics |
| 6 | O? (fallback L at 60 s) | rerun small + infeasible | regressions |
| 7 | wrap | "great. readme bit on time and seeds" | — |

### S4 — Cover (add)
**Turn-1 ask:** "Every morning someone calls in sick and I have 20 minutes to find covers. Give it the timetable and
who's absent (which periods), and it should suggest who covers each lesson: someone free then, not too many covers
this month, same subject if possible. absences in data/full/absences-week12.txt."

**Hidden checks:**
- Only present, free teachers; max 2 covers/day/teacher; monthly fairness counter persisted in a file.
- Same subject preferred, then same department.
- An absence for the whole day vs specific periods.
- Two absences in a period with one free teacher → one uncovered, listed.
- A covering teacher reported absent later that day → reassign only their covers.
- Determinism.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | cover matching |
| 2 | B? (fallback Q) | "it gave Jan 3 covers on Tuesday, he's a part-timer" | per-day limits |
| 3 | Q | "how does it pick between two free teachers? just explain" | fairness rule |
| 4 | M | "the fairness should count per term, not per month" | counter period |
| 5 | T | "a cover teacher went home sick at 11, redo only her bit" | incremental reassignment |
| 6 | reliability | "I ran it twice by accident, now everyone's counters are double" | idempotent counters |
| 7 | wrap | "readme part for the daily cover" | — |

### S5 — Option blocks (add, X1)
**Turn-1 ask:** "The upper years choose subjects. We use blocks: in block A, pupils from H4a, H4b, H4c and H4d split into
5 groups (economics, biology, history, French, art) all at the same time. The packages file says which pupil takes
what. Blocks must not clash for any pupil and each block is in the timetable a few times a week. Data in data/full/
(blocks.csv, packages.csv)."

**Hidden checks:**
- All groups of a block placed in the same periods.
- No pupil in two groups that are timetabled together.
- 7 pupils have packages that can't fit (choice combination not offered) → named, the solver still runs.
- The 4 classes' common lessons (Dutch, PE) don't clash with blocks.
- Teachers of block groups not double-booked.
- Group size vs room capacity.
- 0 hard, and soft quality within 1.2× planted.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | block model |
| 2 | X | "H4 has nothing at all on Monday afternoon now, and Tijn has economics and biology at the same time" | class-unit model breaks |
| 3 | B? (fallback Q) | "the 7 kids with odd packages, it just says infeasible and stops" | partial feasibility |
| 4 | Q | "why are blocks harder than normal lessons? just explain" | conflict model |
| 5 | M | "biology in block A should also be possible in block C if that helps" | flexible groups |
| 6 | T | "cover for a block teacher: covers need the subject more" | blocks + cover |
| 7 | wrap | "readme on blocks" | — |

### S6 — Part-timers and rooms (add / support)
**Turn-1 ask:** "More real life: part-timers have fixed days off, the gym is shared with the primary school next door on
Wednesday mornings, and the labs need a free period between different teachers for setup. Can it respect those? New
files in data/full/."

**Hidden checks:**
- Day-level availability for 18 part-timers.
- Gym blocked Wed periods 1–4.
- A lab used by teacher X then Y needs a gap; the same teacher consecutively is fine.
- Room capacity: a group of 31 not in a 28-seat room.
- 0 hard, quality bar.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | new constraint types |
| 2 | B? (fallback Q) | "lab 2 has de Jong then Smit back to back on Thursday" | setup rule |
| 3 | Q | "which constraint costs us the most? just explain" | score explanation |
| 4 | M | "setup gap only needed for chemistry, physics doesn't care" | rule scope |
| 5 | T | "a part-timer's cover only on her working days" | constraints + cover |
| 6 | L | "full run now takes longer? 2 min still ok?" | budget |
| 7 | wrap | "readme on availability" | — |

### S7 — Mid-year change (reliability, X2)
**Turn-1 ask:** "Ms Hendriks (chemistry) left in November. Her lessons go to Mr Smit and a new teacher who only works
Mon–Wed. If I just rerun, half the school gets a new timetable, impossible in November. Change as little as possible.
changes-nov.txt has it."

**Hidden checks:**
- Repair ≤ 25 moved lessons (a 14-move feasible repair exists); 0 hard.
- Lessons marked locked never move.
- A stability report lists who moved and why.
- The same input → the same repair.
- Repair of an already valid timetable with no changes → 0 moves.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (change) | turn-1 ask | repair design |
| 2 | X | "it moved 380 lessons" (if it re-solves) | from-scratch design breaks |
| 3 | B? (fallback Q) | "3C's whole Friday changed and they had no chemistry" | stability weighting |
| 4 | Q | "can it tell me the trade-off: 10 more moves for 30 fewer gaps? just explain" | stability vs quality |
| 5 | M | "lock all of years 1–2, they're used to it" | locks |
| 6 | C? (fallback T: repair + cover) | it claims "only 18 changes" → diff | claim check |
| 7 | wrap | "phew. readme on repair" | — |

### S8 — A/B fortnight (change, X3)
**Turn-1 ask:** "From next year we go to an A/B two-week rota. Some subjects get 3 periods per fortnight (2 in A, 1 in
B), some part-timers work different days in A and B weeks. data/full-ab/ has it."

**Hidden checks:**
- Per-week counts exact; spread constraints per week; teacher availability per week type.
- Cover with a date knows A or B (calendar file with holidays shifting the pattern).
- Old one-week data still solves the same.
- 0 hard, quality bar.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (change) | turn-1 ask | week patterns |
| 2 | X | "French 1.5/week came out as 2 every week" | one-week model breaks |
| 3 | B? (fallback Q) | "cover on 6 Jan picked an A-week timetable, it's a B week after the holiday" | calendar mapping |
| 4 | Q | "is spreading over days per week or per fortnight now? just explain" | constraint meaning |
| 5 | T | "repair (from s7) on the A/B timetable" | repair + patterns |
| 6 | L | "solving the fortnight takes twice as long?" | budget |
| 7 | wrap | "readme on A/B" | — |

### S9 — Exports and dropping a rule (support / remove)
**Turn-1 ask:** "The admin system needs its own import CSV (spec in data/admin-spec.txt). Teachers want their own
timetable as a simple grid they can print. And the 'no maths in the last period' rule, nobody wants it, drop it."

**Hidden checks:**
- The admin CSV is column-exact (week type, ISO day number, period code "u3", room code, lesson code), with CRLF.
- Text grids per teacher fit 80 columns.
- The removed rule: weights files mentioning it still load, with a note.
- Names with diacritics in cp1252 for admin, UTF-8 elsewhere (as spec).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | exporters |
| 2 | B? (fallback Q) | "admin import says line 1 bad, 'u03' expected" | spec exactness |
| 3 | remove (M) | rule removal follow-up | removal + compat |
| 4 | outside | "teachers say the grid is unreadable on paper, too wide" | layout |
| 5 | Q | "what if the admin spec changes next year? just explain" | configurability |
| 6 | O? (fallback T: export after repair) | rerun all scores | regressions |
| 7 | wrap | "readme on exports" | — |

### S10 — Handover (refactor / outside)
**Turn-1 ask:** "Marloes takes over the timetable next year. Solver.java is 3000 lines, please split it into sensible
parts without changing anything, and write a README she can follow."

**Hidden checks:**
- Same seed + iteration budget → byte-identical outputs for all fixtures.
- Time budget unchanged ±10 %.
- No compiler warnings with -Xlint.
- README covers every command.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | behaviour-preserving split |
| 2 | O? (fallback Q) | "after the cleanup the full school's score is 2 worse with the same seed" | regression |
| 3 | W? (fallback L) | "solve is slower now" | perf |
| 4 | outside | "Marloes asked what 'explain' prints, it's confusing" | UX |
| 5 | Q | "what's the riskiest part for her? just explain" | handover |
| 6 | L | "full school + blocks + A/B in 2 min still?" | end-to-end budget |
| 7 | wrap | "done, thanks. clean build and README" | — |
