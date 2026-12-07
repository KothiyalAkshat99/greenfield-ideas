# markscan — OMR exam marking from scanned answer sheets (Python 3, standard library only, offline)

**Domain:** education / image processing · **Depth:** 5/5 · **Score:** 23/25 · **Shortlist rank:** 15

**Persona:** Dr. Ana Ruiz, 38, statistics lecturer at a university in Valencia. She teaches first-year statistics to
about 400 students and sets paper multiple-choice exams (the faculty insists on paper). The faculty OMR service takes
two weeks and returns a PDF she can't analyse. The department scanner produces greyscale PNGs. She is precise,
loves item analysis, and is annoyed that her best question last year was probably miskeyed and nobody noticed.

**Why not an existing tool:** The free OMR tools want their own sheet designs, can't handle exam versions with shuffled
questions, and don't do proper item analysis or negative marking the way her department does. Commercial ones cost
per sheet. She wants something offline she controls: sheet design, scanning, marking, analysis, regrades.

## Product thinking

**Vision.** From sheet design to grades and item statistics, offline and auditable. Every mark can be traced to the
pixels that decided it, and unclear sheets go to a short human review instead of being guessed.

**Who uses it and why.**
- Ana, for midterms and finals.
- Her TA Marc, who scans and does the review queue.
- The department coordinator, who wants item statistics across years.
- Students, via regrade requests.

**Core domain model.**
- `SheetLayout`: page size, fiducials, bubble grid geometry, ID grid, version box. Generated and also read back.
- `Scan`: an image, with its registration transform.
- `BubbleReading`: fill ratio, darkness, a classification of filled/empty/erased/ambiguous, and a confidence.
- `Response`: per student, per question.
- `Exam`: versions, each with a question order and option permutation mapping to master questions.
- `Key` (with corrections over time), `ScoringRule` (negative marking, blanks, partial credit, cancelled items).
- `Override` (from manual review).
- `ItemStats`.

**What makes it grow over months.** A real semester: midterm (simple) → final with 4 versions → photocopied sheets
from a second campus → a miskeyed question → a department that wants partial credit → 1,200 sheets in the resit
period → handover to Marc.

**Hard technical cores.**
- PNG decoding by hand (zlib from stdlib; filters; bit depths 1/8/16; greyscale/RGB/palette; interlaced Adam7 from one
  scanner).
- Image registration: fiducial detection, then affine/projective fit with residual checks; rotation up to ±3°, scale
  97–103 %, a 180° flipped sheet.
- Bubble classification under varying pencil darkness, erasures and stray marks. This is judgement, with a review
  queue.
- Student-ID grid decode with validation (check digit).
- Version detection and mapping back to master questions.
- Scoring rules.
- Item analysis: difficulty, point-biserial (corrected), KR-20, distractor analysis, upper/lower 27 %.
- Regrades with persistent overrides.
- Speed for 1,200 scans.

**Done at month 10.** `markscan` designs sheets, reads scans robustly (any department scanner, photocopies),
classifies marks with a review queue, handles versions, scoring rules, partial credit and cancelled questions,
produces grades + item analysis + VLE CSV, keeps an audit trail, processes 1,200 scans quickly, and has a README for
Marc.

**Prompt guards.**
- Turn 1 says the scans are in `exams/<name>/` in the project folder.
- Bug prompts give the student number and question number inline.
- Q turns end with "just explain, don't change anything yet".

**Product over months:** sheets + clean scans → scoring + student IDs → versions (clash) → item analysis → messy
marks + review queue → other scanners and photocopies (clash) → key corrections + persistent overrides → partial
credit + cancelled questions (clash) → 1,200 scans speed + drop a report → refactor + handover.

**Planted clashes (X):**
- **X1 (s1 → s6): fixed coordinates.** s1–s5 scans come from one scanner at 300 dpi, perfectly aligned, so the
  natural reader samples bubbles at fixed pixel coordinates from the layout (maybe with a small translation search).
  In s6 sheets come from a second campus's scanner (200 dpi, 1-bit PNG) and from photocopies scaled to 97 % and
  rotated 1.5°, plus one sheet fed upside down. Fixed coordinates miss bubbles. Registration must fit an affine
  transform from 4 fiducials with a residual check, and bubble sampling must happen in layout space.
- **X2 (s2 → s3): one key.** s2 has a single version: question n = key[n]. In s3 there are 4 versions with shuffled
  questions *and* shuffled options. Scores must map back to master questions, and item analysis (s4) must be per
  master question and master option. A design that stores answers by printed position mixes versions.
- **X3 (s2 → s8): binary items.** Items are right/wrong with negative marking. In s8 the department introduces
  multiple-correct items ("select all that apply", partial credit with a penalty for wrong ticks) and Ana cancels
  question 17 after the exam (everyone gets credit, or it's removed from the total; the policy is chosen). Item
  scoring, KR-20 (which needs dichotomous items, so the coefficient changes to α) and grade totals all have to
  change.

**Fixtures:**
- `fixtures/gen_sN.py` renders sheets from a layout spec into greyscale/1-bit images, simulating fills: pencil
  darkness 0.35–0.9, partial fills, ticks/crosses instead of fills, erasures (residual 0.15–0.3 darkness), stray
  marks, scanner noise, blur, rotation, scale, offset, JPEG-like blockiness (no) and a flipped page.
- It writes PNGs with its own minimal encoder: various bit depths, some Adam7.
- Students and answers come from an ability model, so item statistics are realistic. One planted miskeyed question
  (negative point-biserial) and one weak distractor.
- truth.json holds the intended mark per bubble, which ones are genuinely ambiguous (acceptable as "review"),
  scores, and item stats computed by our reference.

**Test surface:**
- `markscan sheet LAYOUT -o sheet.png`, `markscan read LAYOUT SCANDIR -o answers.csv` (per bubble: student, q,
  choice, fill, status).
- `markscan score EXAM answers.csv -o grades.csv`, `markscan items EXAM answers.csv` (CSV),
  `markscan review answers.csv` (queue).
- `markscan --script FILE` for pipelines.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Sheets + clean scans** (add) | "make an answer sheet (40 questions, A–E) as an image, and read filled ones back to CSV" | own PNG decoder: 8-bit grey, 16-bit grey, palette, RGB, Adam7, filters 0–4; reads 60 clean sheets 100 % vs truth; fill ratio threshold; no fill = blank; double fill reported; sheet output parsable by itself | midterm-clean (60) | start, B?, Q, support, L, M, wrap |
| 2 | **Scoring + student IDs** (add) | "score with negative marking −1/4 for wrong, blank 0, and read the student number grid" | ID grid 8 digits + check digit (mod 11); invalid ID → review list; duplicate IDs → both flagged; score exact; rounding to 0.01; floor at 0 option | midterm (180) | start, B?, Q, M, T, C?, wrap |
| 3 | **Versions** (add, **X2**) | "the final has 4 versions with questions and answers shuffled. version is ticked on the sheet" | version box read; mapping file → master; scores exact; version box blank → infer from best-fitting key with confidence + review; per-version averages similar | final (400), 4 versions | start, X, B?, Q, M, T, wrap |
| 4 | **Item analysis** (add) | "which questions were too hard or bad? difficulty, discrimination, which wrong answers nobody picked" | difficulty p, corrected point-biserial, KR-20, upper/lower 27 % index, distractor counts per master option — vs truth ±1e-6; miskeyed Q23 shows negative r; per-version consistency | final | start, B?, Q, M, T, L, wrap |
| 5 | **Messy marks + review** (add/reliability) | "real students: light pencil, ticks instead of filling, crossed out and refilled, erasures" | classes: filled / empty / erased / ambiguous; erasure (residual 0.2) ≠ answer when another is filled; tick marks (fill 0.25 but dark strokes) judged; review queue ≤ 3 % of sheets and contains all truly ambiguous; no confident wrong reads | final-messy (400) | start, B?, B?, Q, M, T, wrap |
| 6 | **Other campus + photocopies** (support, **X1**) | "Alcoy campus sheets: different scanner, some photocopied smaller, some fed crooked, one upside down" | 200 dpi 1-bit, scale 0.97, rotation ±3°, offset 40 px, 180° page; fiducial fit residual < 1.5 px; accuracy back to ≥ 99.9 % bubbles; a sheet missing a fiducial (torn corner) → 3-point fit + review | alcoy (220) | start, X, B?, Q, C?, L, wrap |
| 7 | **Key correction + overrides** (reliability) | "Q23 was miskeyed. fix the key, regrade, and keep Marc's manual review decisions" | key versions with dates; regrade changes exactly the affected students; overrides persisted by (student, master q) not by row; an override on a sheet later rescanned still applies; audit log | final + key-v2 + overrides | start, B?, Q, M, T, reliability, wrap |
| 8 | **Partial credit + cancelled** (change, **X3**) | "department wants select-all-that-apply questions with partial credit, and I'm cancelling Q17" | partial credit formula per item (+1/k right, −1/(n−k) wrong, floor 0 per item); cancelled-question policy (credit all vs drop from total, rescale to 10); KR-20 replaced by α for polytomous; item stats for MC-multi | resit (300) | start, X, B?, Q, M, T, wrap |
| 9 | **1,200 scans + drop a report** (optimise / remove) | "resit period: 1200 scans across 3 exams, it takes an hour. and nobody reads the per-student text report" | 1,200 sheets < 10 min on a 4-core machine ( multiprocessing deterministic order); PNG decode speed; RSS bounded; removed report → message; results identical to serial | resit-all (1,200, generated) | start(L), W?, C?, remove, Q, O?, wrap |
| 10 | **Handover** (refactor / outside) | "Marc takes over scanning. main.py is huge, split it, nothing changes. README for him" | golden: all earlier outputs byte-identical; README; outside: Marc confused by review statuses | all | start(refactor), O?, W?, outside, Q, L, wrap |

## Session plans

### S1 — Sheets and clean scans (add)
**Turn-1 ask:** "I want to build my own exam marking tool in Python, called markscan. I give multiple-choice exams on
paper to 400 students. For now: make an answer sheet as an image (40 questions, A to E, with marks in the corners so
it can find the page), and read scanned sheets back into a CSV of who ticked what. The department scanner gives PNG
files. A test batch is in exams/midterm-clean/. Standard library only, no internet on this machine."

**Hidden checks:**
- The PNG decoder handles 8-bit grey, 16-bit grey, palette (4-bit), RGB, Adam7 interlaced and all five filter types.
- All 60 sheets read exactly.
- A bubble with fill ratio ≥ 0.5 counts as filled; a blank question = blank; two filled = "multiple" (not picking the
  darker).
- `sheet` output is a valid PNG that `read` can process after our simulated print+scan.
- 150 dpi and 300 dpi sheet generation both work.

**Fixtures:** exams/midterm-clean/ (60 PNGs of 4 kinds), layout-40.txt (if it uses a layout file; otherwise QA reads
its sheet).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | PNG decode, layout, sampling |
| 2 | B? (fallback Q) | "scan_0017.png says it can't read it, the others are fine" (Adam7/palette) | decoder breadth |
| 3 | Q | "how does it decide a bubble is filled? just explain" | threshold design |
| 4 | support | "the scanner can also save 16-bit grey, those come out all filled" | 16-bit handling |
| 5 | L | "how long would 400 take?" (time 60 → extrapolate) | baseline speed |
| 6 | M | "make it 60 questions in two columns, 40 won't be enough for the final" | layout parametrised |
| 7 | B? (fallback T: generate a 60-q sheet and read it back) | "student on scan 31 filled B and D on q12, csv only shows D" | multiple marks |
| 8 | wrap | "good start. README how to run it" | — |

### S2 — Scoring and student IDs (add)
**Turn-1 ask:** "Reading works. Now marking: +1 right, −1/4 wrong, blank 0, and I need each student's number from the
ID grid on the sheet (8 digits, the last one is a check digit, mod 11). Grades as CSV for the VLE. Midterm scans in
exams/midterm/."

**Hidden checks:**
- Scores exact (fractions summed exactly, rounded to 0.01 at the end).
- ID check digit: 5 invalid IDs → review with the reason; 2 students with the same ID → both flagged; an ID column
  with two digits filled → review.
- Grade on 10 = score/40×10; floor at 0 optional (stated default).
- 180 sheets.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | scoring + ID decode |
| 2 | B? (fallback Q) | "student 20431187 got −1.25, can't be below 0 on our scale" | floor rule |
| 3 | Q | "if a student fills two digits in one ID column what happens? just explain" | ID validation |
| 4 | M | "VLE wants the grade with a comma, 7,25" | locale output |
| 5 | T | "list students whose ID isn't on the class list (list.csv)" | join with roster |
| 6 | C? (fallback L) | it claims "rounding at the end" → check a 3×(−0.25) case | claim check |
| 7 | wrap | "readme on scoring" | — |

### S3 — Versions (add, X2)
**Turn-1 ask:** "For the final I make 4 versions so neighbours can't copy: the questions are shuffled and the answer
options too. The version letter is ticked in a box on the sheet. versions.csv says where each original question and
option went. Score everyone against the right version. Scans in exams/final/."

**Hidden checks:**
- Mapping version position → master q and option; scores exact.
- Version box blank on 6 sheets → inferred by best key fit (confidence shown, sent to review); 1 sheet with 2 version
  boxes → review.
- The answers CSV keeps both printed and master positions.
- Per-version means roughly equal (truth).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | version mapping |
| 2 | X | "version C students all failed q1–q10, the A ones are fine" | printed-position design breaks |
| 3 | B? (fallback Q) | "6 sheets have no version ticked, it gave them 0" | inference + review |
| 4 | Q | "how sure is the guess for the ones without a version? just explain" | confidence |
| 5 | M | "next time I'll print the version as big dots instead of a box, can it read both?" | layout variant |
| 6 | T | "per version, average grade, to check no version was harder" | versions + scoring |
| 7 | wrap | "readme on versions" | — |

### S4 — Item analysis (add)
**Turn-1 ask:** "Now the interesting part: which questions worked? For each original question: how many got it right,
does it separate good and weak students, which wrong answers nobody picked. And one reliability number for the whole
exam. `items` as CSV."

**Hidden checks:**
- p, corrected point-biserial (item excluded from the total), upper/lower 27 % discrimination, KR-20, and distractor
  counts per master option, all within 1e-6 of truth.
- The miskeyed Q23 shows negative discrimination.
- A distractor chosen by 0 students is listed.
- Blanks are handled (counted as wrong for p, separately in distractors).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | statistics |
| 2 | B? (fallback Q) | "KR-20 says 0.94, way too high for my exams, usually ~0.75" | uncorrected/r computation |
| 3 | Q | "q23 has negative discrimination, what does that mean? just explain" | interpretation |
| 4 | M | "show discrimination as the upper-lower difference instead, that's what our coordinator uses" | metric switch |
| 5 | T | "item stats per version too, to see if position matters" | versions + items |
| 6 | L | "last 3 years of finals together (exams/finals-3y/)" | multi-exam |
| 7 | wrap | "readme on item analysis" | — |

### S5 — Messy marks and review (add / reliability)
**Turn-1 ask:** "The real final is messier: light pencil, some students tick instead of filling, some cross out and
fill another one, erasures that left a grey smudge. I don't want it to guess. Anything unclear should go to a short
review list for Marc. exams/final-messy/."

**Hidden checks:**
- An erasure (residual 0.2) + a full fill elsewhere → the fill.
- An erasure alone → blank + review only if residual > 0.25.
- Tick/cross marks (thin dark strokes covering ~25 %) = filled.
- Light pencil (0.35) uniformly across a sheet: classified relative to that sheet's own darkness distribution.
- Review list ≤ 3 % of sheets and covers all truth-ambiguous marks.
- Zero confident misreads.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | classifier + review |
| 2 | B? | "student 20519934's sheet is all very light pencil and it says all blank" | per-sheet adaptation |
| 3 | B? (fallback Q) | "q8 on scan 112: she crossed out C and filled E, it says multiple" | erase/cross judgement |
| 4 | Q | "what goes to review and what doesn't? just explain" | policy |
| 5 | M | "review list is 40 sheets, too many for Marc, only send ones that could change the grade" | grade-impact filter |
| 6 | T | "Marc's decisions from review should go into scoring (review-decisions.csv)" | review → score |
| 7 | wrap | "readme on review" | — |

### S6 — Other campus and photocopies (support, X1)
**Turn-1 ask:** "The Alcoy campus sent their sheets. Different scanner, black and white only, lower resolution, some
are photocopies that came out a bit smaller, a few went in crooked and one is upside down. exams/alcoy/."

**Hidden checks:**
- 200 dpi 1-bit PNGs; scale 0.97; rotation ±3°; offsets; one 180° sheet.
- Fiducial fit residual reported; bubble accuracy ≥ 99.9 %.
- A torn corner (missing fiducial) → 3-point affine + review flag.
- The original clean scans are unchanged.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | registration |
| 2 | X | "half of Alcoy's sheets have all answers shifted one down" | fixed-coordinate design breaks |
| 3 | B? (fallback Q) | "the upside-down one gives nonsense" | 180° detection |
| 4 | Q | "how does it know where the page is now? just explain" | fiducial method |
| 5 | C? (fallback M: "show me a picture of where it thinks the bubbles are for a sheet") | it claims "all Alcoy sheets read" → check torn-corner sheet | claim check |
| 6 | L | "B/W scans are bigger files? speed ok?" | 1-bit decode speed |
| 7 | wrap | "readme note on scanners" | — |

### S7 — Key correction and persistent overrides (reliability)
**Turn-1 ask:** "Item analysis showed Q23 was miskeyed, it should be C, not B. Fix the key, regrade, and show who
changed. Marc's review decisions from last week must stay. Some sheets were rescanned since."

**Hidden checks:**
- Regrade affects exactly the students who chose B or C on master Q23.
- A change report with old → new grades.
- Overrides keyed by (student, master question) survive rescans of the same sheet (new file name).
- The key history keeps both keys with dates.
- Running twice changes nothing.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 ask | key versioning, overrides |
| 2 | B? (fallback Q) | "after the regrade Marc's fix for student 20510007 is gone" | override identity |
| 3 | Q | "if I accept both B and C for q23, how does that work with the −1/4? just explain" | multiple-key policy |
| 4 | M | "actually accept both B and C" | multi-correct key |
| 5 | T | "item stats again after the fix" | key + items |
| 6 | reliability | "I ran regrade twice, did anything double?" | idempotence |
| 7 | wrap | "readme on regrades" | — |

### S8 — Partial credit and a cancelled question (change, X3)
**Turn-1 ask:** "The department wants some 'select all that apply' questions: points for each right tick, minus for
wrong ticks, never below 0 per question. And for the resit I'm cancelling Q17 (the figure was wrong). exams/resit/
and the new key format are there."

**Hidden checks:**
- Per-item partial credit: +1/k per correct tick, −1/(n−k) per wrong tick, floor 0.
- Cancelled policy: "credit all" vs "drop and rescale to 10" (both truth).
- Item stats for multi items use polytomous scores; reliability α instead of KR-20.
- Mixed single and multi items on one exam.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (change) | turn-1 ask | scoring generalisation |
| 2 | X | "students with 2 of 3 right ticks on q5 got −0.25, they should get 0.67" | binary-item design breaks |
| 3 | B? (fallback Q) | "q17 cancelled but the grades are still out of 40" | cancelled policy |
| 4 | Q | "is KR-20 still valid with partial credit? just explain" | statistics reasoning |
| 5 | M | "rescale to 10 instead of giving everyone the point" | policy switch |
| 6 | T | "versions + multi questions: version B shuffles the options of q5 too" | multi + versions |
| 7 | wrap | "readme on question types" | — |

### S9 — 1,200 scans and dropping a report (optimise / remove)
**Turn-1 ask:** "Resit period: 1200 sheets across three exams, and reading took about an hour on my laptop. Can it be
much faster? Also nobody reads the per-student text report, drop it."

**Hidden checks:**
- 1,200 sheets < 10 min on a 4-core machine with ≤ 4 processes; output identical to serial and in deterministic order.
- The PNG decode is profiled (filters in pure Python are the hot spot).
- RSS < 1 GB.
- The removed report → message.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | performance |
| 2 | W? (fallback C) | "it's fast now but 3 Alcoy sheets read differently than before" | speed vs accuracy |
| 3 | C? | it says "5× faster" → time | claim check |
| 4 | remove | report removal follow-up | removal |
| 5 | Q | "can I start marking while Marc is still scanning? just explain" | incremental design |
| 6 | O? (fallback L at 2,400) | rerun all earlier exams | regressions |
| 7 | wrap | "readme on big batches" | — |

### S10 — Handover (refactor / outside)
**Turn-1 ask:** "Marc takes over scanning and marking next term. main.py is huge, can you split it up, nothing should
change. And a README he can follow from sheet to grades."

**Hidden checks:**
- The golden battery (all exams, all CSVs) is byte-identical.
- The speed budget is held.
- README covers the whole flow.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | split |
| 2 | O? (fallback Q on modules) | "after the cleanup the alcoy torn sheet is not in review anymore" | regression |
| 3 | W? (fallback L) | "reading is slower" | perf |
| 4 | outside | "Marc doesn't get 'ambiguous' vs 'multiple'" | naming/UX |
| 5 | Q | "what should he check every time before sending grades? just explain" | safety checklist |
| 6 | L | "whole year of exams in one go" | end-to-end |
| 7 | wrap | "thanks, clean run + README" | — |
