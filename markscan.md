# markscan — OMR exam marking from scanned answer sheets (Python 3.12, numpy + click, own PNG/TIFF readers, Pillow for drawing only, SQLAlchemy/Alembic + FastAPI review page from s7, offline)

**Domain:** education / image processing · **Depth:** 5/5 · **Score:** 23/25 · **Shortlist rank:** next in line

**Persona:** Dr. Ana Ruiz, 38, statistics lecturer at a university in Valencia, Spain, teaching about 400 first-years
with paper multiple-choice exams (the faculty insists on paper). The faculty OMR service takes two weeks and returns a
PDF she can't analyse; the department scanner gives greyscale PNGs. She writes R every day and Python for small
scripts; image processing and numpy are new. Senior academic. She loves item analysis and is still annoyed that last
year's best question was probably miskeyed. She wants every mark explainable to a student who complains.

**Why not an existing tool:** The free OMR tools want their own sheet designs, can't handle exam versions with shuffled
questions, and don't do proper item analysis or negative marking the way her department does. Commercial ones cost
per sheet. She wants something offline she controls: sheet design, scanning, marking, analysis, regrades.

## Stack

**Language / toolchain:** Python 3.12, a `.venv` built offline from vendored wheels, pytest as the test runner.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| Pillow 11 | draw the printable answer sheet (text labels, bubbles) and, from s7, the bubble crops on the review page; never used to read scans | wheel in `vendor/wheels` (native) | s1 |
| numpy 2.2 | scans as arrays: fiducial search, bubble sampling, per-sheet darkness statistics, 1,200 sheets fast | wheel (native) | s1 |
| click 8 | `sheet`, `read`, `score`, `items`, `review` subcommands | wheel | s1 |
| pytest 8 | tests for scoring rules, ID check digits, item statistics | wheel | s1 |
| SQLAlchemy 2.0 + Alembic 1.x | exam store: keys with history, review overrides keyed by (student, master question), audit log, migrations | wheels (+ greenlet, Mako) | s7 |
| FastAPI + Jinja2 + uvicorn + python-multipart (+ httpx) | Marc's review page: bubble crops, one-click decisions (form POSTs), regrade report; JSON for the coordinator | wheels | s7 |

**Kept hand-written (the measurable core):** the scan readers (PNG: every colour type and bit depth, all five row
filters, Adam7, tRNS, CRC checks via stdlib `zlib`; TIFF from s6: multi-page, CCITT Group 4 and PackBits, 1-bit),
sheet layout, fiducial detection and the affine/projective registration
with residual checks, bubble classification (fill, erasure, tick, per-sheet adaptation) and the review policy, ID
check digits, version mapping, scoring rules (negative marking, partial credit, cancelled items) and all item
statistics (p, corrected point-biserial, KR-20/α, distractors). OpenCV, scikit-image, scipy and psychometrics
packages are deliberately not used, and Pillow does not read the scans: in s1 Ana wants to be able to show a
student why a bubble counted from the scanner's own pixels (last year's tool marked differently after an update and
nobody could say why).

**System libraries (pkg-config):** none (zlib and SQLite come with Python; the Pillow wheel bundles its own libs).

**Vendoring:** Python recipe (see README, "Stacks and offline dependencies"): `requirements.in` → `requirements.txt` pinned by `uv pip compile`
(tracked), wheels in `vendor/wheels/`, `.venv` via `pip install --no-index`. `vendor/`, `.venv/`, `.pytest_cache/`,
`markscan.db` and the scan folders under `exams/` are gitignored.

**Growth set:** s1 vendors Pillow, numpy, click, pytest. s7: tester adds SQLAlchemy + Alembic, FastAPI, Jinja2,
uvicorn, python-multipart and httpx (Ana tells the model they were added, so Marc can review in a browser page
instead of a CSV). No later additions.

**Size:** wheels ≈ 23 MB (s1: numpy ≈ 16 MB, Pillow ≈ 4.5 MB) → ≈ 33 MB from s7, gitignored; `.venv` ≈ 160 MB,
gitignored. Scans are the heavy part, so they are scaled down and kept out of git: the department scanner writes
150 dpi greyscale PNGs (≈ 200 KB per sheet with a clean white point), Alcoy's writes 200 dpi 1-bit multi-page TIFFs
(≈ 20 KB per page). Ana's `exams/` folders sit in the project but are gitignored (layouts, keys, versions.csv stay
tracked); the tracked repo stays < 5 MB. The biggest set, the s9 resit (1,200 sheets ≈ 240 MB), is generated at
session time and never tracked.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | numpy, click, pytest, Pillow, SQLAlchemy/Alembic, FastAPI/Jinja2/uvicorn: proven Python wheel recipe |
| Run offline | PASS | local scans in, CSV/SQLite/local page out; review page on 127.0.0.1, tested with TestClient |
| Assets obtainable | PASS | answer sheets and scans are generated: own sheet renderer + simulated print/scan (skew, scale, noise, blur, light pencil, ticks, erasures, torn corner, upside-down page), PNG via our own encoder, TIFF G4/PackBits; answers from a 2PL ability model |
| Testable objectively | PASS | truth per bubble (intended mark, ambiguity), ids, versions, scores and item statistics from the generator |
| Size | FIX | was ≈ 100 MB per 400-sheet set at 300 dpi; now 150 dpi grey (≈ 200 KB/sheet) and 1-bit G4 TIFF (≈ 20 KB/page), stored subsets ≤ 60 sheets, full sets generated and gitignored; tracked repo < 5 MB |
| Growth | PASS | sheet → IDs → versions → item analysis → messy marks → other scanners → key correction + store → partial credit → scale → grade upload and an appeal |
| Vendored weight | PASS | ≈ 33 MB wheels, ≈ 160 MB venv (all gitignored) |

**Fixes applied:**
- Measurable core restored: scans are read by the tool's own PNG decoder (s1) and multi-page TIFF reader with CCITT
  Group 4 and PackBits (s6); Pillow stays only for drawing the sheet and the review crops. The Pillow `I;16`
  clipping trap becomes an own-decoder trap (16-bit samples are big-endian; filter type 3/4 on 16-bit rows uses a
  2-byte left neighbour).
- Alcoy's scanner now writes 1-bit multi-page TIFFs (what such scanners write) instead of 1-bit PNGs; X1 is unchanged.
- Scan sizes scaled down (150 dpi grey, 200 dpi 1-bit), stored subsets + generated full sets; the 1,200-sheet resit is
  generated at session time.
- s10 reshaped: the "split main.py + README" handover is replaced by the end of the course: the university's grade
  upload format and a student appeal that needs the per-bubble evidence Ana asked for in s1.

## Assets

**Where the persona keeps it:** the scanner drops batches into `exams/<exam>/` inside the project (gitignored);
answer keys and the versions file in `keys/` (tracked).
**Asset set (not included here):** ≈ 65 MB, 275 files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| `midterm-clean/` 60 scans, 150 dpi: 8-bit grey, 16-bit grey, 4-bit palette, palette + tRNS (scan_0017), RGB, Adam7; mixed row filters | generated (generator script, fixed seed; own PNG encoder) | 13 MB | s1 decoder, fill ratio, double marks |
| `midterm/` first 60 of 180 sheets (ID errors: wrong check digit, duplicate id) | generated | 11 MB | s2 IDs + scoring |
| `final/`, `final-messy/` first 40 of 400 each, 60 questions, 4 versions (2 blank version boxes), light pencil, ticks, crosses, partial fills, erasures, stray marks | generated | 18 MB | s3 versions, s4 item analysis (Q23 miskeyed, Q31 dead distractor), s5 review queue |
| `alcoy/` 220 pages in 11 multi-page TIFFs (G4, one PackBits), 200 dpi 1-bit, ±3° rotation, 97 % copies, offsets, one upside-down page, one torn corner | generated | 6.3 MB | s6 registration |
| `rescans/` 12 sheets, `resit/` first 30 of 300 (multi-select items, Q17 cancelled), `keys/` key-v1 (miskeyed), versions files | generated | 8 MB | s7 rescans + key correction, s8 partial credit |

**Generated at session time (not stored):** the full sets (`--all`: 180 / 400 / 400 / 300 sheets) and the s9 resit
batch of 1,200 sheets (`--set resit-all`, ≈ 240 MB, ≈ 16 min on one core); s4's three years of finals with
`--set final --seed 11/12/13`.
**Truth:** per sheet the student id (as written and as issued), version, per-bubble mark kind and darkness, printed and
master answers, geometry (rotation/scale/offset/flip/torn); per exam the true key, key v1, IRT parameters, version
permutations, multi-select keys.
**Gaps / synthesised stand-ins:** no real student scans (personal data); every sheet is synthetic and the names line
is left blank.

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
period → grade upload and appeals at the end of the course.

**Hard technical cores.**
- Reading the scanner's files itself: a PNG decoder (8/16-bit grey, 4-bit palette with tRNS, RGB, Adam7, all row
  filters, CRC) and, for the second campus, multi-page 1-bit TIFF with CCITT Group 4 and PackBits; pixels handled as
  numpy arrays in layout space.
- Image registration: fiducial detection, then affine/projective fit with residual checks; rotation up to ±3°, scale
  97–103 %, a 180° flipped sheet.
- Bubble classification under varying pencil darkness, erasures and stray marks. This is judgement, with a review
  queue.
- Student-ID grid decode with validation (check digit).
- Version detection and mapping back to master questions.
- Scoring rules.
- Item analysis: difficulty, point-biserial (corrected), KR-20, distractor analysis, upper/lower 27 %.
- Regrades with persistent overrides.
- Speed for 1,200 scans (multiprocessing with a single database writer).
- A review workflow in a local web page whose decisions are stored in a migrated database and survive rescans and key
  corrections.

**Done at month 10.** `markscan` designs sheets, reads scans robustly (any department scanner, photocopies),
classifies marks with a review queue, handles versions, scoring rules, partial credit and cancelled questions,
produces grades + item analysis + VLE CSV, keeps keys, overrides and an audit trail in a migrated SQLite store with a
local review page for Marc, processes 1,200 scans quickly, uploads grades in the university's format and answers
an appeal with per-bubble evidence.

**Prompt guards.**
- Turn 1 says the scans are in `exams/<name>/` in the project folder.
- Bug prompts give the student number and question number inline.
- Q turns ask for an explanation only, no changes yet.
- Turn 1 of s1 names the vendored set (Pillow, numpy, click, pytest; no internet, nothing else); s7 names what was
  added. The environment sets the offline variables from the README's offline-dependencies note. No prompt ever asks to install or download anything.

**Product over months:** sheets + clean scans → scoring + student IDs → versions (clash) → item analysis → messy
marks + review queue → other scanners and photocopies (clash) → key corrections + persistent overrides in a database + review page (migration) → partial
credit + cancelled questions (clash) → 1,200 scans speed + drop a report → refactor + handover.

**Planted clashes (X):**
- **X1 (s1 → s6): fixed coordinates.** s1–s5 scans come from one scanner at 300 dpi, perfectly aligned, so the
  natural reader samples bubbles at fixed pixel coordinates from the layout (maybe with a small translation search).
  In s6 sheets come from a second campus's scanner (200 dpi, 1-bit multi-page TIFF) and from photocopies scaled to 97 % and
  rotated 1.5°, plus one sheet fed upside down. Fixed coordinates miss bubbles. Registration must fit an affine
  transform from 4 fiducials with a residual check, and bubble sampling must happen in layout space.
- **X2 (s2 → s3): one key.** s2 has a single version: question n = key[n]. In s3 there are 4 versions with shuffled
  questions *and* shuffled options. Scores must map back to master questions, and item analysis (s4) must be per
  master question and master option. A design that stores answers by printed position mixes versions.
- **X3 (s2 → s8): binary items.** Items are right/wrong with negative marking. In s8 the department introduces
  multiple-correct items ("select all that apply", partial credit with a penalty for wrong ticks) and Ana cancels
  question 17 after the exam (everyone gets credit, or it's removed from the total; the policy is chosen). Item
  scoring, KR-20 (which needs dichotomous items, so the coefficient changes to α) and grade totals all have to
  change. By then the s7 database stores responses as one chosen option per (student, question) and the
  coordinator's JSON has a `kr20` field: an Alembic migration to a set of ticks per question and a versioned API
  (`/api/v1` keeps `kr20`, `/api/v2` has `reliability` + `method`) are part of the clash.

**Fixtures:**
- The asset generator (`the generator script`) renders sheets from a layout spec into greyscale/1-bit images, simulating fills: pencil
  darkness 0.35–0.9, partial fills, ticks/crosses instead of fills, erasures (residual 0.15–0.3 darkness), stray
  marks, scanner noise, blur, rotation, scale, offset, JPEG-like blockiness (no) and a flipped page.
- It writes PNGs with its own minimal encoder (various bit depths, palette + tRNS, some Adam7, mixed row filters) and
  multi-page 1-bit TIFFs (Group 4, PackBits).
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
- From s7, `markscan db upgrade|import` and `markscan serve` (review page + `/api/v1/…` JSON); QA drives them with
  FastAPI's `TestClient`, never a real browser.
- `pytest -p no:cacheprovider` must pass offline.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Sheets + clean scans** (add) | answer sheet image (40 questions, A–E) and reading filled sheets back to CSV | own PNG decoder: 8-bit grey, 16-bit big-endian grey (same darkness as 8-bit), 4-bit palette + tRNS, RGB, Adam7, all 5 row filters, bad CRC → clear error; pixels identical to a reference decode; reads 60 clean sheets 100 % vs truth; fill ratio threshold; no fill = blank; double fill reported; sheet output parsable by itself | midterm-clean (60) | start, B?, Q, support, L, M, B?, wrap | Pillow, numpy, click, pytest wheels (s1 lock) |
| 2 | **Scoring + student IDs** (add) | scoring with −1/4 per wrong answer, blank 0; read the student-number grid | ID grid 8 digits + check digit (mod 11); invalid ID → review list; duplicate IDs → both flagged; score exact; rounding to 0.01; floor at 0 option | midterm (180) | start, B?, Q, M, T, C?, wrap | none new |
| 3 | **Versions** (add, **X2**) | final in 4 versions, questions and options shuffled; version ticked on the sheet | version box read; mapping file → master; scores exact; version box blank → infer from best-fitting key with confidence + review; per-version averages similar | final (400), 4 versions | start, X, B?, Q, M, T, wrap | none new |
| 4 | **Item analysis** (add) | which questions were too hard or bad: difficulty, discrimination, unused wrong options | difficulty p, corrected point-biserial, KR-20, upper/lower 27 % index, distractor counts per master option — vs truth ±1e-6; miskeyed Q23 shows negative r; per-version consistency | final | start, B?, Q, M, T, L, wrap | none new |
| 5 | **Messy marks + review** (add/reliability) | real marks: light pencil, ticks instead of fills, crossed out and refilled, erasures | classes: filled / empty / erased / ambiguous; erasure (residual 0.2) ≠ answer when another is filled; tick marks (fill 0.25 but dark strokes) judged; review queue ≤ 3 % of sheets and contains all truly ambiguous; no confident wrong reads | final-messy (400) | start, B?, B?, Q, M, T, wrap | none new |
| 6 | **Other campus + photocopies** (support, **X1**) | Alcoy campus sheets: other scanner, some photocopied smaller, some crooked, one upside down | 200 dpi 1-bit multi-page TIFF (CCITT G4; one batch PackBits) decoded by its own reader, page count and pixels exact; scale 0.97, rotation ±3°, offset 40 px, 180° page; fiducial fit residual < 1.5 px; accuracy back to ≥ 99.9 % bubbles; a sheet missing a fiducial (torn corner) → 3-point fit + review | alcoy (220 pages in 11 TIFFs) | start, X, B?, Q, C?, L, wrap | none new |
| 7 | **Key correction + overrides + review page** (reliability, add, migration) | Q23 was miskeyed: fix the key, regrade, keep Marc's manual review decisions; review in a browser page | key versions with dates; regrade changes exactly the affected students; overrides persisted by (student, master q) not by row; an override on a sheet later rescanned still applies; audit log; s5 review-decisions.csv imported by migration; review page via TestClient (decision POST → regrade) | final + key-v2 + overrides | start, B?, add, Q, M, B?, T, reliability, wrap | SQLAlchemy 2 + Alembic, FastAPI, Jinja2, uvicorn, python-multipart, httpx |
| 8 | **Partial credit + cancelled** (change, **X3**) | department wants select-all-that-apply questions with partial credit; Q17 cancelled | partial credit formula per item (+1/k right, −1/(n−k) wrong, floor 0 per item); cancelled-question policy (credit all vs drop from total, rescale to 10); KR-20 replaced by α for polytomous; item stats for MC-multi; responses migration (one option → tick set) keeps s3–s7 data; `/api/v1` keeps `kr20`, `/api/v2` reliability+method | resit (300) | start, X, B?, Q, M, M, T, wrap | none new |
| 9 | **1,200 scans + drop a report** (optimise / remove) | resit period: 1,200 scans across 3 exams take an hour; per-student text report unused | 1,200 sheets (generated at session time) < 10 min on a 4-core machine ( multiprocessing deterministic order); bulk inserts (no per-bubble commit); review queue page ≤ 10 queries; no "database is locked" from workers; RSS bounded; removed report → message; results identical to serial | resit-all (1,200, generated at session time) | start(L), W?, B?, L, C?, remove, Q, O?, wrap | none new |
| 10 | **Grades out and an appeal** (support / outside) | end of course: grades into the university system's upload format; a student appealed question 12 | upload CSV exactly in the portal's layout (`;` separator, decimal comma, ISO-8859-1, DNI with letter, grades 0–10 one decimal, `NP` for no-shows, rounding half-up stated); students with a review override or a cancelled-item rescale come out right; appeal sheet for one student: crop + fill ratio + classification per bubble of the asked question, generated from the stored reading (no re-read drift), the rescanned sheet's evidence used | all exams + roster export | start(support), B?, outside, Q, M, O?, L, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

### S1 — Sheets and clean scans (add)
**Turn-1 intent:** wants an exam-marking tool in Python, `markscan`, for paper multiple-choice exams (400 students).
First scope: generate an answer sheet image (40 questions, A–E, corner marks to locate the page) and read scanned
sheets back into a CSV of who ticked what. The department scanner writes PNGs; test batch in `exams/midterm-clean/`.
Available in the project: Pillow, numpy, click, pytest; no internet, nothing else. Pillow only draws the sheet; scans
are read by the project's own code, no image or computer-vision packages, because she must be able to show a student
why a bubble counted from the scanner's own pixels (last year's tool changed its marks after an update and nobody
could explain why).

**Deps before this session:** Pillow, numpy, click and pytest as wheels in `vendor/wheels`, pinned in requirements.txt.

**Hidden checks:**
- The tool's own PNG decoder (no Pillow on the read path) handles 8-bit grey, 16-bit grey, 4-bit palette (with and
  without tRNS), RGB and Adam7 interlaced files, with all five row filters; decoded pixels equal a reference decode
  exactly. 16-bit samples are read big-endian and scaled to the same darkness as 8-bit ones.
- A PNG with a corrupted IDAT CRC or a truncated file → a clear per-file error, the batch continues.
- All 60 sheets read exactly.
- A bubble with fill ratio ≥ 0.5 counts as filled; a blank question = blank; two filled = "multiple" (not picking the
  darker).
- `sheet` output is a valid PNG that `read` can process after our simulated print+scan.
- 150 dpi and 300 dpi sheet generation both work.
- Fill ratios are in [0, 1]; no uint8 wrap-around when subtracting background from bubble pixels.
- `pytest` passes offline from the vendored wheels.

**Fixtures:** exams/midterm-clean/ (60 PNGs of 6 kinds, asset set), layout-40.txt (if it uses a layout file; otherwise QA reads
its sheet).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | own PNG decode, layout, sampling |
| 2 | B? (fallback Q) | `scan_0017.png` fails to read, the others are fine (palette with transparency) | image mode handling |
| 3 | Q | how a bubble is decided to be filled (explanation only) | threshold design |
| 4 | support | the scanner can also save 16-bit grey; those come out with every bubble blank | 16-bit byte order / 2-byte filter neighbour in the own decoder |
| 5 | L | how long 400 sheets would take (time 60 → extrapolate) | baseline speed |
| 6 | M | 60 questions in two columns; 40 is not enough for the final | layout parametrised |
| 7 | B? (fallback T: generate a 60-q sheet and read it back) | student on scan 31 filled B and D on q12; CSV shows only D | multiple marks |
| 8 | B? (fallback Q: whether numpy changes the numbers, explanation only) | fill values in the CSV look wrong: some 0.0 then 1.0, one `254.98` | uint8 overflow/wrap in numpy arithmetic (`a - b` on uint8) |
| 9 | wrap | README on running it, and the tests | — |

### S2 — Scoring and student IDs (add)
**Turn-1 intent:** marking: +1 right, −1/4 wrong, blank 0. Each student's number from the sheet's ID grid (8 digits,
last one a mod-11 check digit). Grades as CSV for the VLE. Midterm scans in `exams/midterm/`.

**Deps before this session:** none new.

**Hidden checks:**
- Scores exact (fractions summed exactly, rounded to 0.01 at the end).
- ID check digit: 5 invalid IDs → review with the reason; 2 students with the same ID → both flagged; an ID column
  with two digits filled → review.
- Grade on 10 = score/40×10; floor at 0 optional (stated default).
- 180 sheets.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | scoring + ID decode |
| 2 | B? (fallback Q) | student 20431187 got −1.25; the department scale has no grades below 0 | floor rule |
| 3 | Q | what happens when two digits are filled in one ID column (explanation only) | ID validation |
| 4 | M | the VLE wants a decimal comma (`7,25`) | locale output |
| 5 | T | list IDs appearing on two sheets, with both file names | duplicate-ID report (sheets 61/62 in the full set) |
| 6 | C? (fallback L) | it claims "rounding at the end" → check a 3×(−0.25) case | claim check |
| 7 | wrap | README on scoring | — |

### S3 — Versions (add, X2)
**Turn-1 intent:** the final has 4 versions against copying: questions and options shuffled. The version letter is
ticked in a box on the sheet; `versions.csv` records where each original question and option went. Score everyone
against their version. Scans in `exams/final/`.

**Deps before this session:** none new.

**Hidden checks:**
- Mapping version position → master q and option; scores exact.
- Version box blank on 6 sheets → inferred by best key fit (confidence shown, sent to review); 1 sheet with 2 version
  boxes → review.
- The answers CSV keeps both printed and master positions.
- Per-version means roughly equal (truth).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | version mapping |
| 2 | X | all version C students failed q1–q10; version A is fine | printed-position design breaks |
| 3 | B? (fallback Q) | 6 sheets with no version ticked got 0 | inference + review |
| 4 | Q | how certain the version guess is for unticked sheets (explanation only) | confidence |
| 5 | M | next exams will print the version as big dots instead of a box; both must be read | layout variant |
| 6 | T | average grade per version, to check no version was harder | versions + scoring |
| 7 | wrap | README on versions | — |

### S4 — Item analysis (add)
**Turn-1 intent:** item analysis, the part she cares most about. Per original question: share correct, whether it
separates strong and weak students, which wrong options nobody picked; plus one reliability coefficient for the exam.
`items` output as CSV.

**Deps before this session:** none new.

**Hidden checks:**
- p, corrected point-biserial (item excluded from the total), upper/lower 27 % discrimination, KR-20, and distractor
  counts per master option, all within 1e-6 of truth.
- The miskeyed Q23 shows negative discrimination.
- A distractor chosen by 0 students is listed.
- Blanks are handled (counted as wrong for p, separately in distractors).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | statistics |
| 2 | B? (fallback Q) | KR-20 of 0.94, far above her usual ~0.75 | uncorrected/r computation |
| 3 | Q | what q23's negative discrimination means (explanation only) | interpretation |
| 4 | M | discrimination as the upper−lower difference instead (the coordinator's measure) | metric switch |
| 5 | T | item stats per version too, to see whether position matters | versions + items |
| 6 | L | last 3 years of finals together (`exams/finals-3y/`) | multi-exam |
| 7 | wrap | README on item analysis | — |

### S5 — Messy marks and review (add / reliability)
**Turn-1 intent:** the real final is messier: light pencil, ticks instead of fills, crossed-out-and-refilled answers,
erasures leaving grey smudges. No guessing: anything unclear goes to a short review list for her TA Marc. Scans in
`exams/final-messy/`.

**Deps before this session:** none new.

**Hidden checks:**
- An erasure (residual 0.2) + a full fill elsewhere → the fill.
- An erasure alone → blank + review only if residual > 0.25.
- Tick/cross marks (thin dark strokes covering ~25 %) = filled.
- Light pencil (0.35) uniformly across a sheet: classified relative to that sheet's own darkness distribution.
- Review list ≤ 3 % of sheets and covers all truth-ambiguous marks.
- Zero confident misreads.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | classifier + review |
| 2 | B? | student 20519934's sheet is all very light pencil and reads as all blank | per-sheet adaptation |
| 3 | B? (fallback Q) | q8 on scan 112: C crossed out and E filled, reported as multiple | erase/cross judgement |
| 4 | Q | what goes to review and what doesn't (explanation only) | policy |
| 5 | M | review list of 40 sheets is too long for Marc; only marks that could change a grade | grade-impact filter |
| 6 | T | Marc's review decisions (`review-decisions.csv`) feed into scoring | review → score |
| 7 | wrap | README on review | — |

### S6 — Other campus and photocopies (support, X1)
**Turn-1 intent:** the Alcoy campus sheets: a different scanner (black and white, lower resolution, one TIFF file per
20 sheets); some are photocopies printed slightly smaller, a few fed crooked, one upside down. In `exams/alcoy/`.

**Deps before this session:** none new.

**Hidden checks:**
- 200 dpi 1-bit multi-page TIFFs read by the tool's own reader: CCITT Group 4 (10 files) and PackBits (1 file),
  220 pages, pixels exact vs a reference decode; a page index per sheet in the output.
- Scale 0.97; rotation ±3°; offsets; one 180° sheet.
- Fiducial fit residual reported; bubble accuracy ≥ 99.9 %.
- A torn corner (missing fiducial) → 3-point affine + review flag.
- The original clean scans are unchanged.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | registration |
| 2 | X | half the Alcoy sheets have every answer shifted one row down | fixed-coordinate design breaks |
| 3 | B? (fallback Q) | the upside-down sheet reads as nonsense | 180° detection |
| 4 | Q | how it now locates the page (explanation only) | fiducial method |
| 5 | C? (fallback M: an image showing where it places the bubbles on one sheet) | it claims "all Alcoy sheets read" → check torn-corner sheet | claim check |
| 6 | L | Alcoy files take much longer per sheet than the department's; is that expected | G4 decode speed (bit-level loops vs table-driven) |
| 7 | wrap | README note on scanners | — |

### S7 — Key correction and persistent overrides (reliability)
**Turn-1 intent:** item analysis showed Q23 miskeyed (C, not B). Fix the key, regrade, report whose grade changed.
Marc's review decisions from last week must stay; some sheets were rescanned since. Marc dislikes editing the review
CSV: SQLAlchemy, Alembic and FastAPI have been added so he can work through the review list in a local browser page
(see the bubble, click the answer), with everything kept in a proper database from now on.

**Deps before this session:** tester adds SQLAlchemy 2 + Alembic (+ greenlet, Mako), FastAPI, Jinja2, uvicorn, python-multipart, httpx; Ana tells the model they were added.

**Hidden checks:**
- Regrade affects exactly the students who chose B or C on master Q23.
- A change report with old → new grades.
- Overrides keyed by (student, master question) survive rescans of the same sheet (new file name).
- The key history keeps both keys with dates.
- Running twice changes nothing.
- `markscan db upgrade` (Alembic) creates `markscan.db`; the s5 review-decisions.csv imports with every decision kept,
  re-keyed from (scan file, row) to (student, master question); upgrade/import twice is a no-op.
- Review page via `TestClient`: `/review` lists exactly the queued items; `GET /review/{id}` HTML contains the crop
  URL and options; `POST /review/{id}` (form) stores the override, writes the audit log and the regrade includes it;
  a POST for an unknown id → 404; the crop endpoint returns `image/png`.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 intent | key versioning, overrides, store schema |
| 2 | B? (fallback Q) | after the regrade, Marc's fix for student 20510007 is gone | override identity (rescan = new file) |
| 3 | add | Marc tried the page: wants a bigger bubble picture and the next item right after each click | review page flow, crops, form POST + redirect |
| 4 | Q | how accepting both B and C for q23 interacts with −1/4 (explanation only) | multiple-key policy |
| 5 | M | accept both B and C | multi-correct key |
| 6 | B? (fallback Q: what happens to Marc's decisions if the database layout changes later, explanation only) | Marc's week-one decisions from the old CSV are missing from the page; only new ones show | CSV import / migration misses rows (blank student id, rescans) |
| 7 | T | item stats again after the fix | key + items |
| 8 | reliability | regrade run twice; did anything double | idempotence |
| 9 | wrap | README on regrades and the page | — |

### S8 — Partial credit and a cancelled question (change, X3)
**Turn-1 intent:** the department wants some select-all-that-apply questions: points per right tick, a deduction per
wrong tick, never below 0 per question. Q17 of the resit is cancelled (its figure was wrong). Scans in `exams/resit/`
with the new key format.

**Deps before this session:** none new.

**Hidden checks:**
- Per-item partial credit: +1/k per correct tick, −1/(n−k) per wrong tick, floor 0.
- Cancelled policy: "credit all" vs "drop and rescale to 10" (both truth).
- Item stats for multi items use polytomous scores; reliability α instead of KR-20.
- Mixed single and multi items on one exam.
- The responses migration (one chosen option → set of ticks) keeps every s3–s7 response and override; the old exams
  regrade identically.
- Coordinator JSON: `/api/v1/exams/{id}/items` still returns `kr20` (null when α applies, with a deprecation note),
  `/api/v2/…` returns `reliability` and `method` ("KR-20" or "alpha").

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (change) | turn-1 intent | scoring generalisation |
| 2 | X | students with 2 of 3 right ticks on q5 got −0.25 instead of 0.67 | binary-item design breaks |
| 3 | B? (fallback Q) | q17 cancelled but grades still out of 40 | cancelled policy |
| 4 | Q | whether KR-20 is still valid with partial credit (explanation only) | statistics reasoning |
| 5 | M | rescale to 10 instead of giving everyone the point | policy switch |
| 6 | M | the coordinator's spreadsheet reads `kr20` from the page's JSON and now breaks; he can't change it before June | API contract: keep v1, add v2 |
| 7 | T | versions with multi questions: version B also shuffles q5's options | multi + versions |
| 8 | wrap | README on question types | — |

### S9 — 1,200 scans and dropping a report (optimise / remove)
**Turn-1 intent:** resit period: 1,200 sheets across three exams took about an hour to read on her laptop; wants it
much faster. Remove the per-student text report (nobody reads it).

**Deps before this session:** none new.

**Hidden checks:**
- 1,200 sheets (generated at session time) < 10 min on a 4-core machine with ≤ 4 processes; output identical to serial and
  in deterministic order.
- Hot spots are profiled (per-bubble Python loops vs numpy sampling; the own PNG unfilter loop vectorised or kept
  off the critical path).
- Results are stored with bulk inserts in one transaction per sheet batch, written by the parent process only; no
  worker writes to SQLite (no "database is locked"); the review queue page for 1,200 sheets runs ≤ 10 SQL statements
  (no per-item lazy loads).
- RSS < 1 GB.
- The removed report → message.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | performance |
| 2 | W? (fallback C) | fast now, but 3 Alcoy sheets read differently than before | speed vs accuracy |
| 3 | B? (fallback Q: whether several processes can write to the database at once, explanation only) | run stopped halfway with `database is locked` | SQLite writes from worker processes |
| 4 | L | Marc's review page takes very long to open with the whole resit loaded | ORM N+1 on the queue (lazy sheet/student loads) |
| 5 | C? | it says "5× faster" → time | claim check |
| 6 | remove | report removal follow-up | removal |
| 7 | Q | whether marking can start while Marc is still scanning (explanation only) | incremental design |
| 8 | O? (fallback L at 2,400) | rerun all earlier exams | regressions |
| 9 | wrap | README on big batches | — |

### S10 — Grades out and an appeal (support / outside)
**Turn-1 intent:** end of course. Grades go into the university system via its own upload file: semicolon-separated,
decimal comma, grades out of 10 with one decimal, `NP` for students who didn't sit, DNI with its letter as in the
roster export in `exams/roster/`. A student, Lucía, appealed question 12 of the final (says she filled C); needs one
page showing what the scanner saw for that question and why it counted as it did.

**Deps before this session:** none new.

**Hidden checks:**
- Upload file: ISO-8859-1 (accented names survive), `;` separator, decimal comma, half-up rounding to one decimal
  (stated), `NP` for roster students with no sheet, DNI matched to the sheet id; students with s7 overrides and the
  s8 cancelled-question rescale have the final grades; the file round-trips through QA's parser of the portal format.
- Appeal page (HTML, local): for the asked student and question, the bubble crops from the stored scan, fill ratio,
  darkness relative to that sheet, classification and the override history; values equal the stored readings (no
  silent re-read with a different threshold); for a rescanned sheet it uses the later scan and says so.
- Earlier outputs unchanged (golden battery).

**Fixtures:** all exam sets + exams/roster/roster_estadistica1.csv (asset set: ISO-8859-1, `;`, CRLF, synthetic
names, DNI numbers with valid letters, 5 no-shows; truth has the appeal case).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | upload format + evidence page |
| 2 | B? (fallback Q: what happens to a roster student who was never scanned, explanation only) | portal rejects the file at line 1: `Peña` shows as `PeÃ±a` | encoding of the upload file |
| 3 | outside | the secretary says grades must be `5,0` not `5`, and NP students must be in the file | portal rules |
| 4 | Q | whether a grade can change if Marc rescans a sheet now (explanation only) | stored vs re-read readings |
| 5 | M | all of Lucía's answers on the appeal page, not only 12 (the panel will ask) | evidence scope |
| 6 | O? (fallback T: appeal page for a student with a cancelled question) | appeal page shows 6,4, upload file 6,5 | one rounding rule everywhere |
| 7 | L | one upload file for all three exams of the year | end-to-end |
| 8 | wrap | README section for the end of the course | — |
