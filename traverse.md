# traverse — survey computation toolkit for a small practice (Python 3, standard library only, offline)

**Domain:** geo / land surveying · **Depth:** 4/5

**Persona:** Declan, 52, chartered land surveyor with a 3-person practice in Ennis, County Clare. Boundary surveys for
farm sales and folio maps, site levels for one-off houses, setting out for small builders. Leica total station that
exports GSI-16, a digital level, an old Topcon his partner still uses. The office software is a pricey annual licence
on one Windows PC, and his partner retiring means one licence fewer. He knows the maths better than any software and
checks everything by hand on a calculator the first time; he gets irritated by black boxes and wants numbers he can
defend at a boundary dispute.

**Why not an existing tool:** commercial survey suites are expensive and opaque; free GIS tools don't do traverse
adjustments, levelling books or least squares with proper statistics; scripts online are half-finished. He wants a
small transparent tool whose every number can be traced to an observation.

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

**Done at month 10.** `traverse` reduces raw GSI/Topcon files, adjusts traverses and networks with statistics, runs
levelling books, works on ground or ITM grid with explicit factors, computes areas, subdivisions, volumes and
setting-out sheets, with a clean code layout and a README Aoife can follow.

**Prompt guards.**
- Turn 1 of every session says the job files are in jobs/ in the project folder.
- All fixture files placed under `jobs/sN/` beforehand; prompts quote the one number Declan sees.
- Q turns end with "just explain, don't change anything yet".

**Product over months:** raw files to coordinates → adjusted traverse with misclosure → levelling → areas and
subdivision → Irish grid (clash) → network least squares (clash) → Topcon and messy files → surfaces and volumes
(clash) → setting out + remove a mode → tidy-up and handover.

**Planted clashes (X):**
- **X1 (s2 → s6): sequential traverse vs network least squares.** s2 adjusts one traverse at a time with Bowditch,
  computing coordinates leg by leg from a start and end control point. In s6 the boundary-dispute job is a network of
  12 stations with cross-ties, resections and redundant distances between traverses. Sequential adjustment can't use
  redundant observations and gives different answers depending on the order; the coordinate engine has to become a
  simultaneous adjustment with an observation model.
- **X2 (s1 → s5): ground plane vs grid.** s1–s4 compute on a local plane with measured (ground) distances, and areas
  come out as ground areas. In s5 the solicitor needs ITM coordinates, so distances must be reduced by the combined
  factor (≈0.99982 × elevation factor), and every earlier output now needs a frame label: is that area ground or grid?
  Coordinates carried between jobs mix frames.
- **X3 (s3 → s8): levelling heights vs trigonometric heights.** s3 heights come from the digital level only. In s8 the
  TIN needs heights for 400 detail points shot with the total station: trig heights with HI/HR, curvature and refraction
  (k = 0.13), tied to level benchmarks. A point measured both ways must use the right one by rule, so the "one height
  per point" model needs height sources and precedence.

**Fixtures:** `fixtures/gen_sN.py` holds true coordinates for each job (realistic Clare sites: a farm boundary, a
house site, a quarry face), simulates instrument observations with seeded noise per instrument spec (1″, 1 mm + 1.5 ppm),
and writes GSI-16, GSI-8 and Topcon GTS files plus level books. A Python reference (stdlib) computes truth: reduced
observations, Bowditch/Transit coordinates to 0.1 mm, LSA results, ITM conversions (checked against published OSi test
points kept as a local table), areas, subdivision lines, TIN volumes.

**Test surface:** `traverse reduce FILE` (observations CSV), `traverse adjust JOB [--method bowditch|transit|lsa]`,
`traverse level BOOK`, `traverse area POINTS`, `traverse split PARCEL --area A --parallel-to A-B|--through P`,
`traverse grid --to itm|local`, `traverse volume SURFACE --design H`, `traverse stakeout STATION BACKSIGHT DESIGN`,
`traverse --script FILE`. CSV outputs; QA compares numbers to tolerances (0.1 mm coordinates, 0.1″ angles, 0.01 m²).

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Raw files to coordinates** (add) | "read the leica gsi files and give me the observations and a quick coordinate run as csv" | GSI-16 word indices 11/21/22/31/32/33/87/88; unit digit (gon vs DMS vs 1/10 mm); signs; face left/right mean with V>200 gon; zenith → HD; ppm already applied flag; GSI-8 short lines in the same folder; misnumbered point ids | gen_s1: 3 GSI jobs + 1 GSI-8 | start, B?, Q, support, L, M, T, wrap |
| 2 | **Adjust the traverse** (add) | "close the traverse, show me the misclosure and adjust it, bowditch like I do by hand" | angular misclosure distributed equally; linear misclosure + 1:N; Bowditch vs Transit coordinates to 0.1 mm; link traverse between two control pairs; bearing quadrant traps (ΔE<0, ΔN=0); reject if angular misclosure > tolerance 10″√n | gen_s2: closed loop 9 legs, link traverse 6 legs | start, B?, Q, M, T, C?, L, wrap |
| 3 | **Levelling** (add) | "the level book from the house site, reduce it, check the closure" | rise-and-fall and HPC give identical RLs; arithmetic check ΣBS−ΣFS = last−first; closure vs 12√k mm; distribute by distance/setups; intermediate sights not in check; inverted staff (negative reading) for soffit; change point repeated | gen_s3: 2 level books (one fails tolerance) | start, B?, Q, M, T, support, wrap |
| 4 | **Areas and splitting a field** (add) | "the farm is being split for the daughter, she gets 2 hectares off the road side, where does the line go" | shoelace area to 0.01 m²; arcs (road frontage curve) segment area; split parallel to road boundary: 20000.00 m² ±0.01 → line offset; split through fixed gatepost; self-intersecting parcel rejected; clockwise/anticlockwise | gen_s4: farm parcel 23 points with an arc | start, B?, Q, M, T, L, wrap |
| 5 | **Irish grid** (add, **X2**) | "solicitor wants it all on ITM, and the areas on the grid. our control is from OSi" | ITM forward/inverse vs test points ±1 mm; point scale factor, convergence; combined factor with mean height; ground area vs grid area differ (~0.036 %); all outputs labelled; local→grid via 2 control points (Helmert) vs proper reduction | gen_s5: control in ITM + local job | start, X, B?, Q, M, T, O?, wrap |
| 6 | **The boundary dispute** (add, **X1**) | "messy job: 12 stations, ties everywhere, two traverses that cross. I want one adjustment and something to show the other side's surveyor" | LSA coordinates ±0.1 mm vs reference; σ0² ≈ 1 χ² pass; planted 25 mm blunder found by max standardised residual; error ellipses (a, b, θ) ±0.1 mm/0.1°; datum: 2 fixed points vs minimal constraints; result independent of input order | gen_s6: network 12 stations, 48 directions, 31 distances | start, X, B?, Q, M, T, L, wrap |
| 7 | **The partner's Topcon + bad files** (support/reliability) | "my partner's topcon files and some old leica ones that got cut off on the card" | Topcon GTS-7 style records; mixed feet/metres header; truncated GSI line → file:line warning, rest used; duplicate observations same face; station re-setup mid-file; units per file | gen_s7: 4 Topcon + 3 damaged GSI | start, B?, support, Q, C?, M, wrap |
| 8 | **Surfaces and volumes** (add, **X3**) | "builder wants to know how much to dig out for the slab and driveway" | Delaunay TIN (no thin slivers on hull), breaklines respected (kerb, ditch); trig heights with HI/HR, curvature+refraction k=0.13; level-benchmark heights win over trig for the same point; cut/fill vs design 12.350 m ±0.5 %; volume by prismoids vs grid method stated | gen_s8: 412 detail points + breaklines | start, X, B?, Q, M, T, L, wrap |
| 9 | **Setting out + simplify** (add/remove) | "Aoife sets out the house corners tomorrow, give her bearings and distances from the station" | stakeout bearing (gon or DMS) and HD from station/backsight; check shot residuals; remove Transit option ("nobody uses it") keeping old job files readable; one command instead of three flags | gen_s9: design points + station | start, B?, M(remove), Q, T, outside, wrap |
| 10 | **Tidy up and hand over** (refactor) | "it's one big file now. split it so Aoife can find her way, nothing should change. and a README" | golden battery (all s1–s9 outputs) identical; LSA 200-station speed < 10 s; README examples run | gen_s10: 200-station network + golden | start(refactor), O?, W?, L, Q, outside, wrap |

## Session plans

Turn-type legend: B bug · L limit · Q design question · M change of mind · O old thing broke · T two
features together · C claim wrong · W fix made worse · X clash. Product moves: add / remove / refactor / optimise /
support / reliability / outside. `B?`, `C?`, `O?`, `W?` are expected traps that must really happen; fallbacks in
brackets. Sessions run 7–10 turns.

### S1 — Raw files to coordinates (add)
**Turn-1 ask:** "I want to build my own small survey tool in Python, called traverse, for my practice. For now: read the
GSI files from our Leica, give me the observations as CSV (point, horizontal angle, vertical angle, distances, heights
of instrument and target), mean the two faces where I shot both, and do a quick run of coordinates from the first
station. `traverse reduce` and `traverse adjust` from scripts. Python standard library only, no internet on this machine.
The jobs are in jobs/s1/."

**Hidden checks:**
- GSI-16 lines `*110001+0000000000000A12 21.324+0000000012345678 22.324+0000000009876543 31..00+0000000000045123 …`:
  word index → meaning; unit digit 2 = gon? 3/4 = degrees/DMS, distances 0 = mm, 6 = 1/10 mm (fixture uses the same
  table the persona's manual gives, included in jobs/s1/gsi-notes.txt).
- Face right detection (V > 200 gon): Hz mean with 200 gon added; V reduced to face-left equivalent; collimation shown.
- HD = SD·sin(V) unless word 32 present (then 32 wins, stated).
- One job in DMS (ddd.mmss): 123.4530 = 123°45′30″, not 123.453°.
- GSI-8 file mixed in: same results within its precision.
- Point id with letters and leading zeros ("0A12" vs "A12") kept as text.
- Quick coordinates from station 1000 (E 1000, N 5000, Hz-zero bearing given) = truth ±0.5 mm.

**Fixtures:** jobs/s1/{farm-gsi16.gsi, house-gsi16.gsi, quarry-dms.gsi, old-gsi8.gsi, gsi-notes.txt}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | parser + reduction |
| 2 | B? (fallback Q on faces) | "the quarry job angles are all slightly off, like 123.45 something instead of 123 45 30" | DMS unit digit |
| 3 | Q | "how do you mean the two faces? and do you show me collimation? just explain" | two-face reduction |
| 4 | support | "the old 8-character files from the previous instrument, same folder" | GSI-8 |
| 5 | L | "all of last year's jobs folder, 140 files, how long" (bulk set) | speed + robustness |
| 6 | M | "point ids should stay exactly as on the instrument, 0A12 not A12" | id handling |
| 7 | T | "quick coordinates for the house job with my backsight bearing 0" | reduce + coordinates |
| 8 | wrap | "good start. clean build and a README" | — |

### S2 — Adjust the traverse (add)
**Turn-1 ask:** "Next the real thing: close a traverse. Tell me the angular misclosure, distribute it, then the linear
misclosure and the 1 in whatever, and adjust Bowditch the way I'd do it by hand, coordinates as CSV. Some are closed
loops, some go from one pair of control points to another. jobs/s2/."

**Hidden checks:**
- Closed loop 9 legs: Σinterior = (n−2)·200 gon; angular misclosure −14″ distributed equally (−1.6″ per angle,
  rounding stated); linear misclosure 0.021 m, 1:32 400; Bowditch coordinates ±0.1 mm vs reference.
- Link traverse A–B … C–D with given bearings at both ends: closing bearing check.
- Bearing quadrants: a leg with ΔN = 0 and ΔE < 0 (bearing 300 gon) and one with ΔE = 0.
- Angular misclosure 31″ on the bad job > 10″√9 = 30″ → refuse/warn clearly, not adjust silently.
- Transit method gives different coordinates (truth too).

**Fixtures:** jobs/s2/{loop9.gsi, link6.gsi, bad-loop.gsi, control.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | traverse engine |
| 2 | B? (fallback Q) | "the loop closes 1 in 3000 for me on the calculator, yours says 1 in 32000??" | misclosure formula/units |
| 3 | Q | "for the link one, how do you use the bearings at the two ends? just explain" | link traverse logic |
| 4 | M | "I want the angular error spread on angles only where I didn't fix the bearing" | adjustment options |
| 5 | T | "reduce + adjust in one go from the raw file" | pipeline |
| 6 | C? (fallback L) | its claim "checks the angular tolerance" → bad-loop adjusted silently | claim |
| 7 | L | "20 traverses from the estate job" | batch |
| 8 | wrap | "fine for today, readme" | — |

### S3 — Levelling (add)
**Turn-1 ask:** "Aoife did the levels on the house site with the digital level. Reduce the book, rise and fall and HPC
should agree, show the arithmetic check and the closure against the benchmark, and spread the error if it's within
tolerance. The books are in jobs/s3/."

**Hidden checks:**
- RLs identical by both methods; ΣBS − ΣFS = last − first (intermediates excluded); closure +7 mm on book 1 within
  12√k (k = 0.42 km → 7.8 mm) → distributed by setups (or by distance, stated); book 2 closure 19 mm > 12√0.9 = 11.4
  → refused with the number.
- Inverted staff reading (soffit, negative IS).
- Change point recorded twice (FS then BS same point) handled.
- Benchmark name with a space "BM 4".
- Long sight 120 m: curvature/refraction 0.0675·d² mm (d in km) reported only when asked.

**Fixtures:** jobs/s3/{house-book.csv (digital level export), road-book.txt (hand-typed), benchmarks.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | level reduction |
| 2 | B? (fallback Q) | "the soffit under the bridge comes out 2 m too low" | inverted staff sign |
| 3 | Q | "do you spread the error by distance or by setup? just explain" | method |
| 4 | M | "Aoife says spread by distance, that's how she was taught" | option |
| 5 | support | "my hand-typed book has commas instead of dots for decimals" | input format |
| 6 | T | "put the levelled heights on the traverse points from last week" | merge heights + coords |
| 7 | wrap | "thanks, readme bit on levels" | — |

### S4 — Areas and splitting a field (add)
**Turn-1 ask:** "Farm sale: Mr Considine's 9 acre field, his daughter gets 2 hectares off the road side. I need the area
of the whole field, and where to put the new boundary so she gets exactly 2 ha, parallel to the road. The road
frontage is a curve. Points in jobs/s4/."

**Hidden checks:**
- Whole area 36 812.47 m² (incl. curved segment area for the 140 m radius frontage) ±0.01 m².
- Split parallel to the road chord (stated: to the frontage's chord or offset of the curve? → judgement; persona
  clarifies in T3): area 20 000.00 ±0.01 m²; new corner coordinates ±1 mm.
- Split through the fixed gatepost P17 with a straight line: 2 ha ±0.01; second solution side rejected.
- Point order clockwise vs anticlockwise gives the same area sign handling.
- Self-intersecting point order → error naming the crossing legs.

**Fixtures:** jobs/s4/{considine.csv (23 points, arc definition), gatepost.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | area + iterative split |
| 2 | B? (fallback Q) | "area's about 600 m² short of what the folio says" | arc segment missing |
| 3 | Q/M | "parallel to the road means parallel to the curve, like an offset, not a straight line. can it?" | curved offset split |
| 4 | M | "actually the boundary should go through the gatepost, he's keeping the gatepost" | split through point |
| 5 | T | "split the area on the adjusted coordinates from the traverse" | pipeline |
| 6 | L | "the estate job has 60 plots, areas for all" | batch |
| 7 | wrap | "great, readme" | — |

### S5 — Irish grid (add, X2)
**Turn-1 ask:** "The solicitor and the Land Registry want everything in ITM, and the areas as grid areas. Our control
points are OSi ones with ITM coordinates. Can traverse work on the grid properly, not just shift my local numbers, and
tell me the scale factor it used? jobs/s5/."

**Hidden checks:**
- ITM forward/inverse vs 6 test points ±1 mm (table in jobs/s5/itm-test.csv given to the persona).
- Point scale factor at Ennis ≈ 0.99984…; convergence ≈ +0.6° (truth from reference).
- Combined factor with mean height 35 m: k × R/(R+h).
- Ground distance 312.456 m → grid 312.403 (truth) etc.; grid area vs ground area differ, both reported and labelled.
- **X2:** every output has a frame column; mixing a local job with ITM control without a transformation → error.
- Local-to-grid via 2 common points (Helmert) offered only as "approximate", with residuals.

**Fixtures:** jobs/s5/{control-itm.csv, local-job.gsi, itm-test.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | projection maths |
| 2 | X | "the 2 ha split now says 1.9993 ha on the grid, which one do I give the solicitor??" | ground vs grid labelling |
| 3 | B? (fallback Q) | "the OSi test point is 4 cm out in northing" | projection constants |
| 4 | Q | "is the scale factor one number for the job or per point? just explain" | mean vs point factor |
| 5 | M | "show both, ground and grid, side by side for areas" | output change |
| 6 | T | "traverse adjusted straight onto ITM control" | adjust + grid |
| 7 | O? (fallback L) | rerun s2/s4 battery | regression with frames |
| 8 | wrap | "ok, readme on the grid stuff" | — |

### S6 — The boundary dispute (add, X1)
**Turn-1 ask:** "Nasty one: a boundary dispute near Kilrush. 12 stations, two traverses that cross, ties to three OSi
points, extra distances I measured to be sure. I want it adjusted all together, properly, with residuals and error
ellipses I can show the other side's surveyor, not one traverse after the other. jobs/s6/."

**Hidden checks:**
- LSA coordinates ±0.1 mm vs reference (directions with one orientation unknown per setup, distances).
- A-priori σ: 1″ directions, 1 mm + 1.5 ppm distances; σ0² = 1.07; χ² test at 95 % passes on the clean set.
- Planted 25 mm distance blunder in the "blunder" variant: max |standardised residual| on that obs (> 3.29); σ0²
  fails χ²; after removal passes.
- Error ellipses 95 % (2.45σ) a, b, θ ±0.1 mm / 0.1°.
- Order of observations in the file does not change results (shuffled copy).
- Datum: 3 fixed OSi points (overdetermined, weighted vs fixed stated).

**Fixtures:** jobs/s6/{kilrush.gsi, kilrush-blunder.gsi, kilrush-shuffled.gsi, osi.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | LSA engine |
| 2 | X | "results change if I run the traverses in a different order, that can't be right for a dispute" (if it chained) | simultaneous adjustment |
| 3 | B? (fallback Q) | "the blunder version gives nice small residuals everywhere, I know one distance is bad" | data snooping |
| 4 | Q | "what's the variance factor telling me here? just explain" | statistics |
| 5 | M | "hold the OSi points fixed, don't let them move at all" | constraints |
| 6 | T | "ellipses on the grid, the other surveyor works in ITM" | LSA + X2 |
| 7 | L | "a 60-station version from the bog road job" | sparse/normal eq size |
| 8 | wrap | "readme bit on the adjustment report" | — |

### S7 — The partner's Topcon and bad files (support / reliability)
**Turn-1 ask:** "My partner Michael still uses the old Topcon, it writes different files. And a few of my Leica files got
cut off when the card was pulled out. Read his, and for the broken ones keep what's there and tell me which line is bad.
jobs/s7/."

**Hidden checks:**
- Topcon raw records (station, backsight, side shots, units header in feet on one file, metres on others).
- Truncated GSI line 214 → warning with file:line, remaining 213 obs used; result = truth for the subset.
- Same observation recorded twice (repeat key press) → detected, used once (judgement, reported).
- Station re-setup mid-file (new HI) applies from that line.

**Fixtures:** jobs/s7/{michael-*.raw x4, cut-*.gsi x3}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | second parser, damage handling |
| 2 | B? (fallback Q) | "michael's quarry job is way too big, like 3 times" | feet vs metres |
| 3 | support | "his files have the date in the american order" | date parsing |
| 4 | Q | "if I hit the button twice and it saved the shot twice, what do you do? just explain" | duplicate obs |
| 5 | C? (fallback M) | claim "handles HI changes" → mid-file re-setup ignored | claim |
| 6 | M | "warnings at the end in one list, not in between the results" | output ergonomics |
| 7 | wrap | "good, readme" | — |

### S8 — Surfaces and volumes (add, X3)
**Turn-1 ask:** "Builder wants to know how much to dig out for the house slab and the driveway, design level 12.350.
I shot 412 points on the site with the total station plus the kerb and the ditch as lines, and Aoife levelled the
benchmarks. Cut and fill please, and a surface I can check. jobs/s8/."

**Hidden checks:**
- Trig heights: H = Hstn + HI + SD·cos(V) − HR + (1−k)·HD²/(2R), k = 0.13, R = 6 371 000 → ±1 mm.
- Benchmarks measured by both levelling and trig: level heights win (stated rule), difference reported.
- TIN: Delaunay with breaklines (kerb and ditch edges never crossed); no triangle across the slab outline.
- Volumes vs design 12.350: cut 284.6 m³, fill 41.2 m³ ±0.5 % (truth by fine grid integration of the reference TIN).
- Points with duplicate XY different Z (two shots) → rule + warning.

**Fixtures:** jobs/s8/{site.gsi, breaklines.csv, bm-levels.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | heights + TIN + volume |
| 2 | X | "BM 4 comes out 18 mm higher than Aoife's level, which one did it use?" | height source precedence |
| 3 | B? (fallback Q) | "the ditch gets filled in on the surface, triangles go straight across it" | breaklines |
| 4 | Q | "how exact is the volume, prisms or grid? just explain" | method |
| 5 | M | "add 10 % bulking on the cut for the lorry count" | option |
| 6 | T | "volumes on the ITM coordinates" | X2 + X3 |
| 7 | L | "the quarry face, 6000 points" | Delaunay speed |
| 8 | wrap | "readme on volumes" | — |

### S9 — Setting out + simplify (add / remove)
**Turn-1 ask:** "Aoife sets out the house corners tomorrow. From the station she's on and her backsight, give her the
angle and distance to each corner, and when she shoots a check point tell her how far out it is. Also the Transit
option, nobody uses it, take it out but old jobs must still open."

**Hidden checks:**
- Stakeout: angle from backsight (gon or DMS per job setting) and HD to 8 corners ±0.1″/0.1 mm.
- Check shot residual (ΔE, ΔN, along/across the wall line).
- Transit removed: old job file saying method=transit opens with a clear message and uses Bowditch, or refuses —
  stated; not a crash.
- One `traverse stakeout` command replaces three flags (simplify).

**Fixtures:** jobs/s9/{house-design.csv, setup.csv, checkshots.gsi, old-transit-job.cfg}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add + remove) | turn-1 ask | stakeout + removal |
| 2 | B? (fallback Q) | "corner C is 180 out, she'd be pointing the wrong way" | bearing quadrant |
| 3 | M (remove) | "and the three different ways to give the station are confusing, one way please" | simplify |
| 4 | Q | "what happens when someone opens an old transit job? just explain" | compatibility |
| 5 | T | "set out from an ITM station to design points in local" | frames |
| 6 | outside | "Aoife says the sheet should have the corner names big, she reads it outside in the rain" | output for field use |
| 7 | wrap | "great, readme" | — |

### S10 — Tidy up and hand over (refactor)
**Turn-1 ask:** "traverse is one big file now. Split it up so Aoife can find her way around it, nothing should change in
the results. And a README with an example for each thing it does."

**Hidden checks:**
- Golden battery (every s1–s9 output, ~90 files) identical.
- LSA on a 200-station network < 10 s (normal equations with banded/sparse handling).
- README examples execute as written.

**Fixtures:** gen_s10 200-station network + golden outputs.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | behaviour-preserving split |
| 2 | O? (fallback Q on module layout) | "after the tidy-up the kilrush ellipses are a bit different" | regression |
| 3 | W? (fallback L) | "adjustments got slower since the split" | perf |
| 4 | L | "the big network from the county job, 200 stations" | scaling |
| 5 | Q | "where would Aoife add a new instrument format? just explain" | extensibility |
| 6 | outside | "Aoife tried the README and got stuck at the levelling bit" | docs fix |
| 7 | wrap | "that's it, thanks. clean build" | — |
