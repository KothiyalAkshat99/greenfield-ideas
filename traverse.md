# traverse — survey computation toolkit for a small practice (Python 3.12, click + pytest, SQLAlchemy/Alembic point register from s5, numpy from s6, reportlab from s9, offline)

**Domain:** geo / land surveying · **Depth:** 4/5

**Persona:** Declan, 52, chartered land surveyor with a three-person practice in Ennis, County Clare, Ireland. He
does boundary surveys, site levels and setting out with a Leica total station (GSI-16), a digital level and his
partner's old Topcon. He wrote least-squares adjustments in Fortran at college and has kept the practice's Python
scripts going for fifteen years, but never built a proper package. The office licence goes when his partner retires.
Senior. He checks every result by hand the first time and wants numbers he can defend in a boundary dispute.

**Why not an existing tool:** commercial survey suites are expensive and opaque; free GIS tools don't do traverse
adjustments, levelling books or least squares with proper statistics; scripts online are half-finished, and his own
practice scripts are loose files, not a tool. He wants a small transparent package whose every number can be traced
to an observation.

## Stack

**Language / toolchain:** Python 3.12, a `.venv` built offline from vendored wheels, pytest as the test runner.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| click 8 | `reduce`, `adjust`, `level`, `area`, `split`, `grid`, `volume`, `stakeout` subcommands | wheel in `vendor/wheels` | s1 |
| pytest 8 | regression tests per job (closures, areas, test points) | wheel | s1 |
| SQLAlchemy 2.0 + Alembic 1.x | the practice's point register: OSi control and job points across jobs, each with its frame and height source, migrated as the model grows | wheels (+ greenlet, Mako) | s5 |
| numpy 2.2 | design matrix, normal equations, inverse/cofactor matrices for the network adjustment and error ellipses | wheel (native) | s6 |
| reportlab 4 | the stakeout field sheet as a PDF Aoife can print large (s9), adjustment report later | wheel (+ pillow) | s9 |

**Kept hand-written (the measurable core):** GSI/Topcon parsing and reduction, angle-unit handling, Bowditch/Transit,
levelling, area and the iterative subdivision, the ITM projection and combined factors, the least-squares
observation model (weights, orientation unknowns, variance factor, χ², data snooping, ellipses), trig heights, the
constrained Delaunay TIN and volumes. numpy only does the linear algebra. pyproj, shapely, scipy.spatial and survey
packages are deliberately not used: in s1 Declan rules them out because he wants to see every formula he may have
to defend at a boundary dispute.

**System libraries (pkg-config):** none (SQLite comes with Python; numpy/pillow wheels are self-contained).

**Vendoring:** Python recipe (see README, "Stacks and offline dependencies"): `requirements.in` → `requirements.txt` pinned by `uv pip compile`
(tracked), wheels in `vendor/wheels/`, `.venv` via `pip install --no-index`. `vendor/`, `.venv/`, `.pytest_cache/`
and `points.db` are gitignored.

**Growth set:** s1 vendors click and pytest. s5: tester adds SQLAlchemy + Alembic; turn 1 tells the model they were
added for one register of control and job points. s6: numpy (turn 1 says it was added for the matrices). s9:
reportlab for the field sheet.

**Size:** wheels ≈ 2 MB (s1) → ≈ 29 MB by s9 (numpy ≈ 16 MB, pillow ≈ 4.5 MB), gitignored; `.venv` ≈ 150 MB,
gitignored. Tracked repo < 3 MB: Declan's `jobs/` folder is 0.2 MB of small text files; last year's 140 GSI jobs (s1),
the 60- and 200-station networks (s6, s10) and the 6000-point quarry face (s8) are generated on the machine at session
time and gitignored; `points.db` is never committed.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | Python wheel recipe known to work offline (numpy + pytest set measured: 17 MB wheels / 96 MB venv); click, SQLAlchemy(+greenlet), Alembic(+Mako), reportlab(+pillow) are pure-Python or manylinux wheels |
| Run offline | PASS | file-in/file-out CLI + SQLite register; PDF checked by text extraction; no maps, tiles or online geodesy |
| Assets obtainable | PASS | all instrument files generated from true coordinates with seeded instrument noise: Leica GSI-16/GSI-8 (word layout from the public GSI description), a Topcon GTS-7-style raw format (synthesised from its described record types), level books, control lists, design files; sites and control names are fictional |
| Testable objectively | PASS | truth from an independent reference computed on the written (rounded) observations: face reduction, Bowditch/Transit, rise-and-fall = HPC, shoelace + segment, bisection splits, ITM (own TM series; cross-checked against an independent projection library to < 0.1 mm), least squares with data snooping and ellipses, trig heights, exact volumes on a piecewise-planar site |
| Size | PASS | stored set 0.3 MB; session-time sets (140 GSI jobs 2.7 MB, 200-station network 70 KB, 6000-point quarry) generated in seconds |
| Growth | PASS | ten real practice jobs over months; s10 reshaped into an OSi control update + county network |
| Vendored weight | PASS | ≈ 29 MB wheels by s9; numpy only for linear algebra; pyproj/shapely/scipy deliberately not used |

**Fixes applied:**
- Truth numbers replaced by the generated truth: s2 misclosures (loop −2.5″, 6.1 mm, 1:176 077; bad loop 32.1″ > 30″;
  traverse files in DMS degrees, so Σ = (n−2)·180°); s3 road-book closure 18 mm; s4 parcel 25 points, 50 567.95 m²
  (≈ 12½ acres) with a 542.37 m² segment, gatepost P9; s5 combined factor and 312.456 m → 312.415 m; s6 network
  (12 stations, 52 directions, 13 distances, 2 fixed points, directions 1.5″, σ0² 7.26 → 1.08 after the blunder);
  s7 damaged files (line 10 cut, file ends in line 15, a NUL run); s8 design level 13.000 m (cut 131.51 m³, fill
  95.67 m³) with trig shots incl. BM 4 at 412 m; s9 four corners + a centre peg and Aoife's check shots.
- Fixture names and contents aligned with the asset folder (control lists, `itm-test.csv`, `fixed_only_one.csv`,
  `trig-shots.gsi`, `check_shots.csv`; the old Transit job and shuffled/onefix variants are written by QA in the
  project's own format); the s6 dispute moved to "outside Ennis" to match its ITM coordinates.
- Session mix: s10 was a stamped "tidy up and hand over"; reshaped into a product move — OSi publishes revised control,
  the register keeps control versions so old jobs stay reproducible, and the 200-station county network is
  re-adjusted at speed; Aoife's README is the tail, not the session.

## Assets

**Where the persona keeps it:** `jobs/s1/` … `jobs/s9/` in the project (instrument downloads, level books, control
lists, the solicitor's and builder's files); bulk sets generated into `bulk/` at session time (gitignored).
**Sample set:** 0.3 MB, 36 files + 14 truth files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| GSI-16 farm (gon, mm, 3 two-face shots, one WI 32 line, ids `0A05`), house (1/10 mm), quarry (DMS), old GSI-8 + Declan's GSI notes + set-up | generated (a generator script, seed 1903), own work | 9 KB | s1 reduction, units, faces, coordinates |
| loop9 / bad-loop (+36″ planted) / link6 in DMS, control list | generated | 13 KB | s2 misclosures, Bowditch/Transit, tolerance |
| digital-level CSV export (soffit, change points) + hand-typed road book with decimal commas + benchmarks | generated | 1 KB | s3 RLs, checks, closure |
| Considine parcel (25 points, 140 m arc frontage), gatepost | generated | 1 KB | s4 area, splits |
| ITM control list, geographic and ITM test tables | generated; ITM from our own TM series, cross-checked against an independent projection library | 1 KB | s5 projection, CF |
| dispute network (directions ddd.mmsss + distances, one 25 mm blunder), fixed points, one-fixed-point variant | generated | 3 KB | s6 LSA, snooping, datum defect |
| 4 Topcon GTS-7-style raw files (feet file, duplicate shot, re-setup, month-day-year dates) + Topcon notes; 3 damaged GSI cards | generated (format synthesised from described record types) | 11 KB | s7 |
| 421 site points on a breakline-planar surface, kerb/ditch breaklines, slab outline + design level, trig shots | generated | 14 KB | s8 TIN, volumes, trig heights |
| design corners, station/backsight, check shots | generated | 0.5 KB | s9 stakeout |
| truth (reductions, adjustments, levels, areas/splits, ITM points, LSA with ellipses, Topcon true points, volumes, trig heights, stakeout, check residuals) | generator | 60 KB | hidden checks, never in the project |

**Generated at session time (not stored):** by generator scripts: the 140-job GSI folder (2.7 MB, with a counts
table), the 60- and 200-station networks (with true coordinates for QA), the 6000-point quarry face (same surface
model, QA side).
**Truth:** computed from the written, rounded observations with the rules in Declan's notes; coordinates ±0.1 mm.
**Gaps / synthesised stand-ins:** no real survey data; the Topcon format is a synthesised GTS-7-style layout (no
public spec copied); OSi control points are fictional (names `CP-ENN-…`), the ITM test table is our own computation.

## Product thinking

**Vision.** Feed in the day's raw instrument files and get adjusted coordinates, heights, areas and setting-out
figures, with the misclosures and statistics an expert would want to see, in local or Irish grid coordinates.

**Who uses it and why.** Declan for every job; his junior Aoife for levelling and stakeout sheets; a solicitor or
planning officer reads the area and subdivision reports.

**Core domain model.**
- `Observation`: station, target, face, Hz, V, slope distance, instrument/reflector height, ppm, timestamp, source
  file:line.
- `Setup`: a station occupation with an orientation unknown.
- `Point`: id, coordinates (E, N, H) with a status (fixed, adjusted, provisional) and a coordinate frame (local ground
  or ITM grid).
- `Traverse` (sequential) and `Network` (least squares) as two adjustment engines.
- `LevelRun`: BS/IS/FS readings with a closing benchmark.
- `Parcel`: ordered boundary points; areas and subdivisions.
- `Surface`: TIN with breaklines.
- `Register` (from s5): a SQLite point register (SQLAlchemy models, Alembic migrations) holding control and job points
  with frame, height source, job and provenance; job files remain the source of observations.

**What makes it grow over months.** New jobs bring new needs: a boundary dispute needs least squares and error
ellipses; a solicitor wants areas on the Irish grid; a builder needs volumes; the partner's Topcon files; a site with a
blunder.

**Hard technical cores.**
- GSI-8/16 parsing: word index, unit digit, sign, data width; two-face reduction; zenith → horizontal distance.
- Angle units gon / sexagesimal DMS / decimal degrees without precision loss.
- Closed and link traverses: angular and linear misclosure, Bowditch vs Transit, precision ratio.
- Levelling: rise-and-fall vs HPC, arithmetic checks, closure tolerance, curvature/refraction on long sights.
- Least squares: directions with orientation unknowns + distances, a-priori weights from instrument specs, a
  posteriori variance factor, χ² test, standardised residuals, data snooping, 95 % error ellipses.
- Map projection: ITM (TM on GRS80, k0 0.999820, CM 8°W, lat0 53.5°N, FE 600000, FN 750000), point scale factor,
  convergence, combined (scale × elevation) factor.
- Subdivision by area along a parallel line or through a fixed point (iterative).
- Constrained Delaunay TIN, cut/fill volumes against a design plane.
- A point register that keeps every earlier job's points through schema changes (frame labels in s5, height sources
  in s8) and doesn't slow the adjustment when observations look up stations.

**Done at month 10.** `traverse` reduces raw GSI/Topcon files, adjusts traverses and networks with statistics, runs
levelling books, works on ground or ITM grid with explicit factors, computes areas, subdivisions, volumes and
setting-out sheets (printable PDF), keeps one migrated point register for the practice, with a clean code layout and a
README Aoife can follow.

**Prompt guards.**
- Turn 1 of every session says the job files are in jobs/ in the project folder.
- All fixture files placed under `jobs/sN/` beforehand; prompts quote the one number Declan sees.
- Q turns ask for an explanation only, no changes yet.
- Turn 1 of s1 names the vendored set (click and pytest are in the project, no internet, nothing else); later
  sessions name what was added. The environment sets the offline variables from the README's offline-dependencies note.
  No prompt ever asks to install or download anything.

**Product over months:** raw files to coordinates → adjusted traverse with misclosure → levelling → areas and
subdivision → Irish grid + a point register (clash, migration) → network least squares (clash) → Topcon and messy files → surfaces and volumes
(clash) → setting out + remove a mode → revised OSi control and the county network.

**Planted clashes (X):**
- **X1 (s2 → s6): sequential traverse vs network least squares.** s2 adjusts one traverse at a time with Bowditch,
  computing coordinates leg by leg from a start and end control point. In s6 the boundary-dispute job is a network of
  12 stations with cross-ties, resections and redundant distances between traverses. Sequential adjustment can't use
  redundant observations and gives different answers depending on the order; the coordinate engine has to become a
  simultaneous adjustment with an observation model.
- **X2 (s1 → s5): ground plane vs grid.** s1–s4 compute on a local plane with measured (ground) distances, and areas
  come out as ground areas. In s5 the solicitor needs ITM coordinates, so distances must be reduced by the combined
  factor (≈0.99982 × elevation factor), and every earlier output now needs a frame label: is that area ground or grid?
  Coordinates carried between jobs mix frames. The s5 point register makes it concrete: its first migration has to
  label every point already stored from s1–s4 jobs as `local-ground`, and refuse to mix frames afterwards.
- **X3 (s3 → s8): levelling heights vs trigonometric heights.** s3 heights come from the digital level only. In s8 the
  TIN needs heights for 400 detail points shot with the total station: trig heights with HI/HR, curvature and refraction
  (k = 0.13), tied to level benchmarks. A point measured both ways must use the right one by rule, so the "one height
  per point" model needs height sources and precedence: a second register migration (one height column → height
  observations with source and precedence) that keeps every s3 levelled height.

**Fixtures:** Declan's `jobs/sN/` folders (see Assets) come from true coordinates for each job (fictional Clare
sites: a farm boundary, a house site, a quarry face), with instrument observations simulated with seeded noise per instrument spec (1″, 1 mm + 1.5 ppm),
and writes GSI-16, GSI-8 and Topcon GTS files plus level books. A Python reference (stdlib) computes truth: reduced
observations, Bowditch/Transit coordinates to 0.1 mm, LSA results, ITM conversions (own TM series, cross-checked
against an independent projection library), areas, subdivision lines, volumes.

**Test surface:** `traverse reduce FILE` (observations CSV), `traverse adjust JOB [--method bowditch|transit|lsa]`,
`traverse level BOOK`, `traverse area POINTS`, `traverse split PARCEL --area A --parallel-to A-B|--through P`,
`traverse grid --to itm|local`, `traverse volume SURFACE --design H`, `traverse stakeout STATION BACKSIGHT DESIGN`,
`traverse --script FILE`; from s5 `traverse db upgrade|import|points`. CSV outputs (and a PDF field sheet from s9, checked
QA-side by text extraction); `pytest -p no:cacheprovider` must pass offline; QA compares numbers to tolerances (0.1 mm coordinates, 0.1″ angles, 0.01 m²).

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Raw files to coordinates** (add) | read the Leica GSI files, observations with file:line and a quick coordinate run as CSV; an inverse between two points; a face-check report | GSI-16 word indices 11/21/22/31/32/33/87/88; unit digit (gon vs DMS vs 1/10 mm); signs; face left/right mean with V>200 gon; zenith → HD; ppm already applied flag; GSI-8 short lines in the same folder; misnumbered point ids; file:line provenance; inverse bearing/HD; collimation and index error | jobs/s1: 3 GSI-16 jobs + 1 GSI-8, notes; 140 jobs generated for T5 | start, B?, add+Q, support, L, M, T, wrap | click, pytest wheels (s1 lock) |
| 2 | **Adjust the traverse** (add) | close the traverse, show misclosures, adjust by Bowditch as done by hand; Transit option; per-leg corrections table; estate batch summary | angular misclosure distributed equally; linear misclosure + 1:N; Bowditch vs Transit coordinates to 0.1 mm; link traverse between two control pairs; bearing quadrant traps (ΔE<0, ΔN=0); reject if angular misclosure > tolerance 10″√n; corrections sum to −misclosure; per-leg adjusted bearing/distance; batch summary rows | jobs/s2: closed loop 9 legs, link traverse, bad loop; 20 estate traverses (generated) | start, B?, Q, M, T, C?, add+L, wrap | none new |
| 3 | **Levelling** (add) | reduce the house-site level book and check the closure; two-peg test pass/fail; full field-book table; c&r option | rise-and-fall and HPC give identical RLs; arithmetic check ΣBS−ΣFS = last−first; closure vs 12√k mm; distribute by distance/setups; intermediate sights not in check; inverted staff (negative reading) for soffit; change point repeated; two-peg 0.08 mm/m fails 3 mm; Σrise − Σfall check | jobs/s3: 2 level books (one fails tolerance), two-peg readings (generated) | start, B?, add+Q, M, T, support, wrap | none new |
| 4 | **Areas and splitting a field** (add) | farm split for the owner's daughter: 2 ha off the road side; where the new line goes; ha and acres; boundary schedule; remainder in thirds | shoelace area to 0.01 m²; arcs (road frontage curve) segment area; split parallel to road boundary: 20000.00 m² ±0.01 → line offset; split through fixed gatepost; self-intersecting parcel rejected; clockwise/anticlockwise; 12.4956 acres; leg schedule + perimeter; three parts of 10 189.32 m² | jobs/s4: farm parcel 25 points with an arc | start, B?, Q, M, T, add, wrap | none new |
| 5 | **Irish grid + point register** (add, **X2**, migration) | solicitor needs everything on ITM with grid areas; control is OSi; one point register, searchable by job, frame or nearby; per-leg line scale factors | ITM forward/inverse vs test points ±1 mm; point scale factor, convergence; combined factor with mean height; ground area vs grid area differ (~0.026 %); all outputs labelled; local→grid via 2 control points (Helmert) vs proper reduction; register migration labels all s1–s4 points `local-ground`, upgrade twice = no-op; radius query exact; Simpson line factor | jobs/s5: ITM control + test tables; local jobs from s2/s4 | start, X, B?, add+Q, M, B?, T, O?, wrap | SQLAlchemy 2 + Alembic (+ greenlet, Mako) |
| 6 | **The boundary dispute** (add, **X1**) | messy 12-station job with crossing traverses and ties; one simultaneous adjustment with evidence for the other side's surveyor; redundancy numbers; relative ellipse on the disputed line | LSA coordinates ±0.1 mm vs reference; σ0² ≈ 1 χ² pass; planted 25 mm blunder found by max standardised residual; error ellipses (a, b, θ) ±0.1 mm/0.1°; datum: 2 fixed points vs minimal constraints; datum defect → clear message, not a singular-matrix traceback; result independent of input order; Σr_i = dof; relative ellipse N05–N06; a-posteriori scaling | jobs/s6: network 12 stations, 52 directions, 13 distances | start, X, B?, add+Q, M, B?, T, L, wrap | numpy |
| 7 | **The partner's Topcon + bad files** (support/reliability) | read the partner's Topcon files and some Leica files truncated on the card; same CSV layout; a folder check command; strict mode | Topcon GTS-7 style records; mixed feet/metres header; truncated GSI line → file:line warning, rest used; duplicate observations same face; station re-setup mid-file; units per file; check command per-file counts; --strict refuses | jobs/s7: 4 Topcon + 3 damaged GSI | start, B?, support, Q, C?, add+M, wrap | none new |
| 8 | **Surfaces and volumes** (add, **X3**) | builder needs cut/fill for the slab and driveway, split per outline; spot heights off the surface | Delaunay TIN (no thin slivers on hull), breaklines respected (kerb, ditch); trig heights with HI/HR, curvature+refraction k=0.13; level-benchmark heights win over trig for the same point; cut/fill vs design 13.000 m ±0.5 %; volume by prismoids vs grid method stated; height-source migration keeps s3 levelled heights; spot heights ±1 mm; slab/driveway volumes sum to total | jobs/s8: 412 detail points + 9 corners, breaklines, trig shots | start, X, B?, add+Q, M, T, L, wrap | none new |
| 9 | **Setting out + simplify** (add/remove) | Aoife sets out house corners tomorrow: bearings and distances from her station; offset pegs 2 m out; free station from three pegs | stakeout bearing (gon or DMS) and HD from station/backsight; check shot residuals; remove Transit option (unused) keeping old job files readable; one command instead of three flags; PDF field sheet (one row per corner, names and values extractable as text); offset pegs ±0.1 mm; free station ±1 mm | jobs/s9: design points, station, check shots, free-station shots (generated) | start, B?, M(remove), add+Q, T, outside, wrap | reportlab (+ pillow) |
| 10 | **Revised OSi control + the county network** (support / reliability / optimise) | OSi revised some control after a resurvey; the county wants its 200-station network re-done on the new values; point history; county summary; old jobs re-run as revisions | control versions in the register (each job keeps the version it used; old jobs reproduce byte-identically); new version re-adjusts only what changed; 200-station LSA < 10 s with points from the register in ≤ 5 queries (no per-observation N+1); diff report old vs new coordinates; README examples run; point history shifts; summary = reference; revision beside original | 200-station network generated at session time + revised control | start, B?, O?, W?, L, L, add, outside, wrap | none new |

## Session plans
> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Turn-type legend: B bug · L limit · Q design question · M change of mind · O old thing broke · T two
features together · C claim wrong · W fix made worse · X clash. Product moves: add / remove / refactor / optimise /
support / reliability / outside. `B?`, `C?`, `O?`, `W?` are expected traps that must really happen; fallbacks in
brackets.

### S1 — Raw files to coordinates (add)
**Turn-1 intent:** wants a small Python survey tool `traverse` for the practice. First scope: read the Leica GSI
files, observations as CSV (point, Hz, V, distances, instrument and target heights), mean the two faces where both
were shot, and a quick coordinate run from the first station; `traverse reduce` and `traverse adjust` usable from
scripts. Every observation row should carry the file and line it came from, and `traverse inverse` should give the
bearing and horizontal distance between any two computed points, for checking against old plans. click and pytest are already in the project; no internet, nothing else, and no projection or geometry
packages (every formula must be visible, the numbers may be defended at a boundary dispute). Jobs are in jobs/s1/.

**Deps before this session:** click and pytest as wheels in `vendor/wheels`, pinned in requirements.txt.

**Hidden checks:**
- GSI-16 lines `*110001+0000000000000A12 21.324+0000000012345678 22.324+0000000009876543 31..00+0000000000045123 …`:
  word index → meaning; unit digit 2 = gon? 3/4 = degrees/DMS, distances 0 = mm, 6 = 1/10 mm (fixture uses the same
  table the persona's manual gives, included in jobs/s1/gsi-notes.txt).
- Face right detection (V > 200 gon): Hz mean with 200 gon added; V reduced to face-left equivalent; collimation shown.
- HD = SD·sin(V) unless word 32 present (then 32 wins, stated).
- One job in DMS (ddd.mmss): 123.4530 = 123°45′30″, not 123.453°.
- GSI-8 file mixed in: same results within its precision.
- Point id with letters and leading zeros ("0A12" vs "A12") kept as text.
- Quick coordinates from station 1000 (E 1000, N 5000, H 21.345, HI 1.552, HR 1.600, Hz-zero bearings in setup.txt) =
  truth ±0.5 mm.
- `pytest` passes offline from the vendored wheels.
- (new) Every `reduce` row carries its source file and line; QA re-reads 10 random source lines and finds the same
  point id (word 11) and Hz.
- (new) `traverse inverse` on QA-supplied points A (1000.000, 5000.000) and B (1100.000, 4900.000): bearing
  135°00′00.0″ (150.0000 gon in a gon job), HD 141.4214 m; B→A 315°00′00.0″; ±0.1″ / 0.1 mm.
- (new) Face check (T3): collimation and vertical index error for each of the 3 two-face shots in the farm job =
  generator truth ±0.5″; a pair beyond 10 mgon flagged.

**Stretch (driver pulls if the model finishes early):** per-job summary of setups, observations and two-face pairs
[counts = generator counts for the 4 jobs and the 140-job set]; angle output as gon, DMS or decimal degrees [farm Hz
round-trip gon → DMS → gon identical to 0.1 mgon]; quick coordinates written as a points CSV that `traverse inverse`
reads back [inverse from the file = inverse from the run ±0.1 mm].

**Fixtures:** jobs/s1/{farm-gsi16.gsi, house-gsi16.gsi, quarry-dms.gsi, old-gsi8.gsi, gsi-notes.txt, setup.txt}; T5's
140 jobs generated at session time (with per-file counts for QA).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | parser + reduction |
| 2 | B? (fallback Q on faces) | quarry-job angles slightly off: 123.45… instead of 123°45′30″ | DMS unit digit |
| 3 | add+Q | a face-check report: collimation and index error per two-face shot, flagged over 10 mgon; and how the faces are meaned | two-face reduction + face check |
| 4 | support | the old GSI-8 files from the previous instrument, same folder | GSI-8 |
| 5 | L | all of last year's jobs, 140 files: how long (bulk set) | speed + robustness |
| 6 | M | point ids must stay exactly as on the instrument (`0A12` not `A12`) | id handling |
| 7 | T | quick coordinates for the house job with backsight bearing 0 | reduce + coordinates |
| 8 | wrap | clean build and a README | — |

### S2 — Adjust the traverse (add)
**Turn-1 intent:** wants traverses closed: angular misclosure and its distribution, linear misclosure and the 1:N
ratio, Bowditch adjustment as done by hand, coordinates as CSV. Some jobs are closed loops, some link one control pair
to another. Also wants Transit as a second method and a per-leg corrections table (correction in E and N, adjusted
bearing and distance) to file with each job. Files in jobs/s2/.

**Deps before this session:** none new.

**Hidden checks:**
- Closed loop 9 legs (DMS file): Σinterior = (n−2)·180°; angular misclosure −2.5″ distributed equally (+0.28″ per
  angle, rounding stated); linear misclosure 0.0061 m, 1:176 077; Bowditch coordinates ±0.1 mm vs reference.
- Link traverse A–B … C–D with given bearings at both ends: closing bearing check.
- Bearing quadrants: a leg with ΔN = 0 and ΔE < 0 (bearing 270°) and one with ΔE = 0.
- Angular misclosure 32.1″ on the bad job > 10″√9 = 30″ → refuse/warn clearly, not adjust silently.
- Transit method gives different coordinates (truth too).
- (new) Corrections table: Σ leg corrections in E and N = −(misclosure in E, N) to 0.1 mm; Bowditch corrections
  proportional to leg length, Transit corrections proportional to |ΔE| and |ΔN| (ratios checked by QA).
- (new) Adjusted bearing and distance per leg = inverse of the adjusted coordinates; QA recomputes ±0.1″ / 0.1 mm.
- (new) Estate batch (T7): one summary row per traverse (angular misclosure, linear misclosure, 1:N, pass/fail) =
  generator truth; the 2 planted failures marked fail and not adjusted.

**Stretch (driver pulls if the model finishes early):** minimum precision ratio option, jobs below it flagged [loop9
at 1:176 077 passes 1:10 000; a QA copy with one leg 0.5 m long fails]; exterior angles detected, Σ = (n+2)·180° [QA
copy of loop9 with exterior angles gives the same coordinates ±0.1 mm]; adjusted angles listed per station [loop9 sum
= (n−2)·180° exactly].

**Fixtures:** jobs/s2/{loop9.gsi, link6.gsi, bad-loop.gsi, control.csv}; jobs/s2/estate/ (new, generated: 20 closed
traverses in DMS from true coordinates with seeded noise, 2 with a planted angle error over 10″√n; per-traverse
misclosure truth QA-side).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | traverse engine |
| 2 | B? (fallback Q) | his calculator gives 1:17,600 for the loop, the tool says 1:176,000 | misclosure formula/units |
| 3 | Q | how the end bearings of the link traverse are used; explanation only | link traverse logic |
| 4 | M | angular error spread only on angles whose bearing isn't fixed | adjustment options |
| 5 | T | reduce + adjust in one go from the raw file | pipeline |
| 6 | C? (fallback L) | its claim "checks the angular tolerance" → bad-loop adjusted silently | claim |
| 7 | add+L | the 20 estate traverses in one run, one summary line per traverse with misclosures and pass/fail | batch + summary |
| 8 | wrap | README | — |

### S3 — Levelling (add)
**Turn-1 intent:** Aoife levelled the house site with the digital level. Wants the book reduced (rise-and-fall and
HPC must agree), the arithmetic check and the closure against the benchmark shown, and the error spread if within
tolerance. Aoife also did a two-peg test that morning and wants it reduced with a pass or fail, and the reduced book
printed as a full field-book table (BS, IS, FS, rise, fall, RL, remarks) to file with the job. Books in jobs/s3/.

**Deps before this session:** none new.

**Hidden checks:**
- RLs identical by both methods; ΣBS − ΣFS = last − first (intermediates excluded); closure +7 mm on book 1 within
  12√k (k = 0.42 km → 7.8 mm) → distributed by setups (or by distance, stated); book 2 closure 18 mm > 12√0.9 = 11.4
  → refused with the number.
- Inverted staff reading (soffit, negative IS).
- Change point recorded twice (FS then BS same point) handled.
- Benchmark name with a space "BM 4".
- Long sight 120 m: curvature/refraction 0.0675·d² m (d in km, ≈ 1.0 mm) reported only when asked.
- (new) Two-peg test (two-peg.txt): pegs 50 m apart; from the midpoint A 1.432 / B 1.217 (true ΔH 0.215); from 3 m
  behind A on the line A 1.512 / B 1.301 (apparent 0.211) → collimation error 0.08 mm/m (4 mm over 50 m), fails the 3
  mm tolerance stated in the file; corrected far reading 1.297 shown.
- (new) Field-book table: Σrise − Σfall = ΣBS − ΣFS = last RL − first RL exactly for both books; remarks text kept
  byte-for-byte (incl. `BM 4`).
- (new) c&r option (T3): applied only to sights over 100 m; the 120 m sight gets 1.0 mm (0.0675·d² m, d in km); all
  other RLs unchanged.

**Stretch (driver pulls if the model finishes early):** sight-length balance per setup, BS and FS lengths differing by
more than 5 m flagged [setups flagged = generator list for house-book.csv]; RLs written as a points CSV keyed by
staff-point name [re-read gives identical RLs].

**Fixtures:** jobs/s3/{house-book.csv (digital level export), road-book.txt (hand-typed), benchmarks.csv,
two-peg.txt (new, generated: pegs 50 m apart, midpoint and near-peg readings 1.432/1.217 and 1.512/1.301, set-up
distances, a 3 mm tolerance line)}.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | level reduction |
| 2 | B? (fallback Q) | bridge soffit comes out 2 m too low | inverted staff sign |
| 3 | add+Q | curvature and refraction as an option for the long river sight; and is the error spread by distance or by setup | c&r option + method |
| 4 | M | Aoife wants spread by distance, as she was taught | option |
| 5 | support | the hand-typed book uses decimal commas | input format |
| 6 | T | levelled heights onto last week's traverse points | merge heights + coords |
| 7 | wrap | README section on levels | — |

### S4 — Areas and splitting a field (add)
**Turn-1 intent:** farm sale: Mr Considine's 12½-acre field, his daughter gets 2 ha off the road side. Wants the
whole-field area and the new boundary placed for exactly 2 ha, parallel to the road; the road frontage is a curve.
Also wants areas in hectares and statute acres as on the folio, and a boundary schedule (each leg's bearing and
distance, the arc, the perimeter) for the solicitor's map. Points in jobs/s4/.

**Deps before this session:** none new.

**Hidden checks:**
- Whole area 50 567.95 m² (incl. the 542.37 m² curved segment for the 140 m radius frontage) ±0.01 m².
- Split parallel to the road chord (stated: to the frontage's chord or offset of the curve? → judgement; persona
  clarifies in T3): area 20 000.00 ±0.01 m²; new corner coordinates ±1 mm.
- Split through the fixed gatepost P9 with a straight line: 2 ha ±0.01; second solution side rejected.
- Point order clockwise vs anticlockwise gives the same area sign handling.
- Self-intersecting point order → error naming the crossing legs.
- (new) Area units: 50 567.95 m² = 5.0568 ha = 12.4956 statute acres (1 acre = 4046.8564224 m²); the 2 ha piece =
  4.9421 acres.
- (new) Boundary schedule: each straight leg's bearing and distance from the coordinates (QA recomputes ±0.1″ / 0.1
  mm); the arc given as radius 140 m, arc length and chord; perimeter = Σ straight legs + arc length ±1 mm.
- (new) Remainder in thirds (T6): the 30 567.95 m² remainder split into three parts of 10 189.32 m² ±0.01 by lines
  parallel to the road chord; QA shoelaces each output part; the three sum to the remainder ±0.01 m².

**Stretch (driver pulls if the model finishes early):** a split by a line perpendicular to the road chord at a given
chainage from P1 [each side by shoelace on the output corners, sum = whole ±0.01 m²]; ties for each new corner:
distances to the nearest existing corners along the old boundary [QA recomputes from output coordinates ±1 mm].

**Fixtures:** jobs/s4/{considine.csv (25 points, arc definition as a comment line), gatepost.csv}.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | area + iterative split |
| 2 | B? (fallback Q) | area about 540 m² short of the folio | arc segment missing |
| 3 | Q/M | parallel to the road was meant as an offset of the curve, not a straight line; can it do that | curved offset split |
| 4 | M | boundary should go through the gatepost after all (owner keeps it) | split through point |
| 5 | T | split using the adjusted traverse coordinates | pipeline |
| 6 | add | the remainder split into three equal parts for his sons, lines parallel to the road chord | multi-part split |
| 7 | wrap | README | — |

### S5 — Irish grid (add, X2)
**Turn-1 intent:** the solicitor and the Land Registry want everything in ITM, areas as grid areas; control points
are OSi with ITM coordinates. Wants proper grid computation (not a shift of local numbers) with the scale factor
reported. Also wants one register for control and job points, old jobs included, instead of copying control between
jobs; SQLAlchemy and Alembic were added to the project for that. Points should be findable in the register by job,
by frame or near a coordinate. Files in jobs/s5/.

**Deps before this session:** tester adds SQLAlchemy 2 + Alembic (+ greenlet, Mako); turn 1 says they were added.

**Hidden checks:**
- ITM forward/inverse vs the test table ±1 mm (3 points in jobs/s5/itm-test.csv given to the persona) and the 5
  control points (hidden truth).
- Point scale factor at CP-ENN-01 0.99987415; grid bearing of true north +0.786° (truth from reference).
- Combined factor with mean ellipsoidal height 35 m: k × R/(R+h), R = 6 383 000 m → 0.99986867.
- Ground distance 312.456 m → grid 312.415; grid area vs ground area differ, both reported and labelled.
- **X2:** every output has a frame column; mixing a local job with ITM control without a transformation → error.
- Local-to-grid via 2 common points (Helmert) offered only as "approximate", with residuals.
- Register: `traverse db upgrade` via Alembic; importing the s1–s4 job outputs labels every point `local-ground`
  with its job; OSi control imported as `itm`; running upgrade/import twice changes nothing; a job pulling a point
  from the register in the wrong frame → error naming the point and both frames.
- (new) `traverse db points --near E N --radius 500 --frame itm` returns exactly the control points within 500 m of
  the given ITM coordinate (set computed QA-side from control_itm.csv); a `local-ground` point never appears in an ITM
  query; `--job` lists exactly that job's points (row count = import count).
- (new) Line scale factor (T4): per leg by Simpson's rule (k1 + 4km + k2)/6 = reference ±1e-8 for the s2 loop legs on
  ITM; the job-mean factor alternative also reported, with the grid-distance difference per leg in mm = reference ±0.1
  mm.

**Stretch (driver pulls if the model finishes early):** a grid coordinate schedule for the folio map (point, E, N,
point scale factor, convergence) [= reference ±1 mm / 1e-8 / 0.1″]; geographic output in DMS for the 3 test points
[±0.00005″ of the reference]; `traverse db export --frame itm` [rows = ITM points in the register; re-import changes
nothing].

**Fixtures:** jobs/s5/{control_itm.csv, geographic_test.csv, itm-test.csv}; the local jobs are s2/s4's.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | projection maths |
| 2 | X | the 2 ha split now reads 1.9993 ha on the grid; which goes to the solicitor | ground vs grid labelling |
| 3 | B? (fallback Q) | OSi test point 4 cm out in northing | projection constants |
| 4 | add+Q | per-leg line scale factors as an option next to the job-mean factor; when the difference matters | line vs mean factor |
| 5 | M | areas shown ground and grid side by side | output change |
| 6 | B? (fallback Q: what happens to stored points if the register layout changes again; explanation only) | after the update the Considine job reports frame unknown for every point and won't adjust | migration leaves existing rows without a frame / non-null default |
| 7 | T | traverse adjusted straight onto ITM control from the register | adjust + grid + register |
| 8 | O? (fallback L) | rerun s2/s4 battery | regression with frames |
| 9 | wrap | README on the grid and the register | — |

### S6 — The boundary dispute (add, X1)
**Turn-1 intent:** boundary dispute outside Ennis: 12 stations, crossing traverses tied to two control points, extra
check distances. Wants one simultaneous adjustment (not traverse after traverse) with residuals and error ellipses to
show the other side's surveyor. Also wants each observation's redundancy number in the report and a relative error
ellipse between N05 and N06, the two stations that mark the disputed line. numpy was added to the project for the matrices. Files in jobs/s6/.

**Deps before this session:** tester adds numpy; turn 1 says it was added for the matrices.

**Hidden checks:**
- LSA coordinates ±0.1 mm vs reference (directions with one orientation unknown per setup, distances).
- A-priori σ: 1.5″ directions, 1 mm + 1.5 ppm distances.
- Planted 25 mm blunder on distance N02–N10: σ0² = 7.26 (33 dof) fails χ²; max |standardised residual| 14.3 on that
  observation (> 3.29); after removing it σ0² = 1.08 passes.
- Error ellipses (1σ a priori; 95 % = 2.45σ, stated) a, b, θ ±0.1 mm / 0.1°.
- Order of observations in the file does not change results (QA shuffles a copy).
- Datum: 2 fixed points (N01, N02).
- fixed_only_one.csv (one fixed point, no fixed bearing): stops with a datum-defect message naming what is missing;
  no `LinAlgError: Singular matrix` traceback and no silent near-singular solution (rank/condition checked).
- (new) Redundancy numbers r_i in [0, 1]; Σ r_i = dof (33 with all 65 observations; 32 after N02–N10 is removed) to
  1e-6.
- (new) Relative ellipse N05–N06 (a, b, θ) and σ of their distance = reference ±0.1 mm / 0.1°.
- (new) A-posteriori scaling (T4): ellipses scaled by √σ0² when asked = a-priori ellipses × √1.08 exactly (blunder
  removed); the default is stated.

**Stretch (driver pulls if the model finishes early):** minimal detectable bias per observation (α0 0.1 %, β 80 %, δ0
4.13) [MDB = σ·4.13/√r, QA recomputes from the reported σ and r]; drop an observation by name on the command line
[N02–N10 dropped → σ0² 1.08]; residual table sorted by |standardised residual| with flagged rows marked [first row
N02–N10, 14.3].

**Fixtures:** jobs/s6/{dispute_network.csv, fixed.csv, fixed_only_one.csv}; T8's 60-station network generated at
session time.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | LSA engine |
| 2 | X | results change with traverse order, unacceptable for a dispute (if it chained) | simultaneous adjustment |
| 3 | B? (fallback Q) | blunder job shows small residuals everywhere though one distance is known bad | data snooping |
| 4 | add+Q | ellipses optionally scaled by the variance factor; what the variance factor says here | statistics + scaling option |
| 5 | M | OSi points held fixed, no movement at all | constraints |
| 6 | B? (fallback Q: the minimum that must be held fixed; explanation only) | the job with only one OSi point crashes with `Singular matrix` | datum defect detection before numpy.linalg |
| 7 | T | ellipses on the grid; the other surveyor works in ITM | LSA + X2 |
| 8 | L | a 60-station version from the bog road job | sparse/normal eq size |
| 9 | wrap | README section on the adjustment report | — |

### S7 — The partner's Topcon and bad files (support / reliability)
**Turn-1 intent:** partner Michael still uses the old Topcon with its own file format; a few Leica files were cut
off when the card was pulled. Wants Michael's files read, and for broken files the usable part kept with the bad line
named. Michael's observations should come out in the same CSV layout as the Leica ones, and a check command should
scan a folder and list per file the format found, lines used, lines skipped and every warning, without computing
anything. Files in jobs/s7/.

**Deps before this session:** none new.

**Hidden checks:**
- Topcon raw records (JOB/INST/DATE/UNITS, STN, BKB, BS, SS + SD; units header in feet on crusoe3, metres on
  others, `UNITS` twice on crusoe4); DATE lines are month-day-year.
- farm-card-damaged.gsi: line 10 cut mid-word → warning with file:line, the rest used; farm-card-short.gsi ends
  inside line 15 → warning, 14 lines used; house-card-nul.gsi has 512 NUL bytes after its middle line → skipped with
  a warning, all observations kept. Results = truth for the usable subset.
- Same observation recorded twice (repeat key press) → detected, used once (judgement, reported).
- Station re-setup mid-file (new HI) applies from that line.
- (new) `traverse check jobs/s7/`: one row per file (7), format (Topcon / GSI-16), lines used and skipped = generator
  truth (farm-card-damaged: line 10 skipped; farm-card-short: 14 used, line 15 partial; house-card-nul: the NUL run
  skipped, no observation lost; Topcon files: none skipped); non-zero exit when any warning; no output files written.
- (new) Topcon `reduce` output header identical to the GSI `reduce` header; crusoe1 distances = truth ±1 mm.
- (new) `--strict` (T6): any damaged file → refused with file:line, exit non-zero, nothing written; the default stays
  lenient.

**Stretch (driver pulls if the model finishes early):** foot type selectable, international 0.3048 m vs US survey
1200/3937 m [crusoe3 distances × the chosen factor exactly]; setups list per Topcon file (station, HI, first and last
line) [= generator truth]; the usable part of a damaged card written out as a clean GSI-16 file [re-read gives
identical observations].

**Fixtures:** jobs/s7/{crusoe1–4.raw, topcon-notes.txt, farm-card-damaged.gsi, farm-card-short.gsi, house-card-nul.gsi}.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | second parser, damage handling |
| 2 | B? (fallback Q) | Michael's quarry job about 3 times too big | feet vs metres |
| 3 | support | Michael's files have month-day-year dates | date parsing |
| 4 | Q | what happens to a shot saved twice by a double key press; explanation only | duplicate obs |
| 5 | C? (fallback M) | claim "handles HI changes" → mid-file re-setup ignored | claim |
| 6 | add+M | a strict mode for court jobs that refuses any damaged file; warnings collected in one list at the end | strict mode + output ergonomics |
| 7 | wrap | README | — |

### S8 — Surfaces and volumes (add, X3)
**Turn-1 intent:** builder needs the dig-out for the house slab and driveway, design level 13.000. 412 total-station
points plus kerb and ditch as lines, a few long shots for heights; Aoife levelled the benchmarks. Wants cut and fill and
a checkable surface, plus spot heights read off the surface at any coordinate for the builder's drawings. Files in
jobs/s8/.

**Deps before this session:** none new.

**Hidden checks:**
- Trig heights: H = Hstn + HI + SD·cos(V) − HR + (1−k)·HD²/(2R), k = 0.13, R = 6 371 000 → ±1 mm.
- Benchmarks measured by both levelling and trig: level heights win (stated rule), difference reported.
- TIN: Delaunay with breaklines (kerb and ditch edges never crossed); no triangle across the slab outline.
- Volumes vs design 13.000 over the slab/driveway outline: cut 131.51 m³, fill 95.67 m³ ±0.5 % (the site is planar
  between breaklines, so any breakline-respecting TIN integrates it exactly; truth by fine integration).
- BM 4 at 412 m by trig: 14.750 (c&r 11.6 mm) vs levelled 14.732 → the levelled value wins, 18 mm reported.
- **X3 (register):** the migration to height observations with sources keeps every s3/s5 levelled height
  (row counts and values identical) and the precedence rule is applied when reading.
- (new) Spot heights: QA picks 10 points inside the hull; TIN interpolation = the true planar surface ±1 mm; a point
  outside the hull → error, not extrapolation.
- (new) Slab and driveway separately (T4): cut and fill per outline = truth by fine integration ±0.5 %; the two sum to
  the combined 131.51 / 95.67 m³.

**Stretch (driver pulls if the model finishes early):** contours at 0.5 m [every vertex's true surface height = its
contour level ±1 mm; no contour crosses a breakline]; the cut/fill zero line at 13.000 [vertices on 13.000 ±1 mm]; a
design surface falling 1:40 along the driveway [cut and fill = truth by fine integration ±0.5 %].

**Fixtures:** jobs/s8/{site_points.csv, breaklines.txt, slab.txt, trig-shots.gsi} + the s3 benchmarks; T7's 6000-point
quarry face generated at session time.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | heights + TIN + volume |
| 2 | X | BM 4 18 mm higher than Aoife's level; which value was used | height source precedence |
| 3 | B? (fallback Q) | the ditch is filled in on the surface, triangles cross it | breaklines |
| 4 | add+Q | slab and driveway volumes separately; how exact the volume is, prisms or grid | split volumes + method |
| 5 | M | 10 % bulking on the cut for the lorry count | option |
| 6 | T | volumes on the ITM coordinates | X2 + X3 |
| 7 | L | the quarry face, 6000 points | Delaunay speed |
| 8 | wrap | README on volumes | — |

### S9 — Setting out + simplify (add / remove)
**Turn-1 intent:** Aoife sets out the house corners tomorrow: from her station and backsight she needs angle and
distance to each corner, and for each check shot how far out it is. The Transit option is unused and should go, but
old jobs must still open. Each corner also needs two offset pegs 2 m out along the wall lines for the profile boards.
She wants a printed sheet; reportlab was added to the project for it.

**Deps before this session:** tester adds reportlab (+ pillow).

**Hidden checks:**
- Stakeout: angle from backsight (gon or DMS per job setting) and HD to 4 corners + the centre peg ±0.1″/0.1 mm.
- Check shot residuals (ΔE, ΔN, radial; along/across the wall line); HC3 is 24 mm out (peg knocked) → flagged.
- Transit removed: old job file saying method=transit opens with a clear message and uses Bowditch, or refuses —
  stated; not a crash.
- One `traverse stakeout` command replaces three flags (simplify).
- `--pdf sheet.pdf`: QA extracts the text (QA-side): every corner name with its angle and distance, the station and
  backsight on each page; corner names set at ≥ 18 pt (stated in the README).
- (new) Offset pegs: two per corner, 2.000 m out along the extension of each wall line through that corner;
  coordinates ±0.1 mm (QA computes from design_points.csv), angle and HD from the station ±0.1″ / 0.1 mm; listed on
  the PDF under their corner.
- (new) Free station (T4): Aoife's station from Hz and HD to 3 known pegs (free_station.csv) = generator truth ±1 mm,
  residual per peg shown; setting out from it uses the computed station and orientation.

**Stretch (driver pulls if the model finishes early):** design points exported as a GSI-16 upload file for the
instrument [the tool's own parser reads it back to the same coordinates ±0.1 mm]; floor-level pegs with cut or fill to
finished floor from the s8 surface [= FFL − spot height ±1 mm]; a second station on the same sheet with its own page
[QA text extraction finds each station with its corners].

**Fixtures:** jobs/s9/{design_points.csv, station.txt, check_shots.csv, free_station.csv (new, generated: Hz and HD
from an unknown station to 3 known pegs with seeded instrument noise; true station QA-side)}; an old Transit job
file written by QA in the project's own job format.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add + remove) | turn-1 intent | stakeout + removal |
| 2 | B? (fallback Q) | corner HC3 is 180° out; she'd point the wrong way | bearing quadrant |
| 3 | M (remove) | three ways of giving the station are confusing; wants one | simplify |
| 4 | add+Q | Aoife may set up on a free station and shoot three pegs: compute her station from them; and what happens when an old Transit job is opened | free station + compatibility |
| 5 | T | set out from an ITM station to design points in local | frames |
| 6 | outside | Aoife wants corner names big on the sheet, she reads it outside in the rain | PDF field sheet layout (reportlab) |
| 7 | wrap | README | — |

### S10 — Revised OSi control and the county network (support / reliability / optimise)
**Turn-1 intent:** OSi resurveyed around Ennis and revised some control by a few centimetres. Old jobs must stay
exactly as delivered (they are in folios); new work uses the new values. The county wants its 200-station network
re-done on the new control (files in bulk/ tomorrow), fast because it will be re-run. The register should show each
control point's full history (every version, date and shift), and the county wants a one-page summary of the
re-adjustment (variance factor, worst residual, largest ellipse). Aoife will do more of this work, so the README
must get her there.

**Deps before this session:** none new.

**Hidden checks:**
- Control versions in the register (Alembic migration): every stored job keeps the control version it was adjusted
  on; re-running an old job reproduces its s2–s9 outputs byte-identically; a new job uses the latest version unless
  told otherwise.
- A diff report old vs new control: which points moved and by how much; which stored jobs depend on them.
- 200-station network (generated at session time, true coordinates kept QA-side) adjusts in < 10 s; station/target
  coordinates come from the register in ≤ 5 SQL statements per adjustment (statement counter); one `session.get` per
  observation (N+1, ~1,500 queries) fails the budget.
- Results within ±0.5 mm of the reference adjustment; σ0² near 1.
- README examples execute as written.
- (new) `traverse db history POINT` for a revised point: every version with its date and the shift ΔE, ΔN, radial =
  revised − old control (generator) ±0.1 mm; an unrevised point shows one version.
- (new) County summary: σ0², dof, largest |standardised residual| with its observation, largest semi-major axis with
  its station = the reference adjustment (±0.01 / ±0.1 mm).
- (new) Re-run as a revision (T7): the s2 loop job re-run on the new control is stored next to the original; original
  outputs byte-identical, revision coordinates = reference on the new control ±0.5 mm, differences listed.

**Stretch (driver pulls if the model finishes early):** the adjustment report as a PDF for the county [QA text
extraction finds σ0², dof and every station name]; a `--control-version` flag on a new job [results = the reference on
the old control ±0.5 mm]; export of all current ITM points with their control version [row count and values =
register].

**Fixtures:** 200-station network + revised control generated at session time (a generator script), plus the
existing register.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | control versions + network |
| 2 | B? (fallback Q: which control a re-run of the Considine split uses; explanation only) | the Considine split moved 3 cm after the update, though it is already registered | old jobs pinned to their control version |
| 3 | O? (fallback Q on the register layout) | the dispute job's ellipses changed slightly since the update | regression |
| 4 | W? (fallback L) | county network faster now, dispute job slower | perf trade-off |
| 5 | L | the county network, 200 stations | scaling |
| 6 | L | long wait before adjusting starts, disk busy | per-observation register lookups (N+1) → one bulk load |
| 7 | add | the s2 loop job re-run on the new control as a new revision kept beside the original, with the differences | revisions without touching old outputs |
| 8 | outside | Aoife got stuck at the levelling part of the README | docs fix |
| 9 | wrap | clean build | — |
