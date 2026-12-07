# routercam — 2.5D CAM for a hobby/shop CNC router: DXF → G-code (C++17, std only, CMake, offline)

**Domain:** maker / CNC / geometry · **Depth:** 5/5 (risk: broad geometry, scoped to 2.5D)

**Persona:** Ben, 47, runs a small sign and cabinet shop in Vermont with one employee and a 4×8 ft CNC router (GRBL-based
controller, later a used Mach3 machine). He draws in an old CAD program and exports DXF: sign lettering, cabinet sides
with shelf-pin holes, inlays. The subscription CAM went up in price and needs an online login, and the shop's
internet is flaky. He knows woodworking, feeds and bits inside out. He doesn't write code. He reports in shop terms:
"the bit went into the letter", "the tabs are on the curve", "the job took 40 minutes, not 25".

**Why not an existing tool:** The free CAMs are either web-based, abandoned, or weak at pockets with islands and
tabs. He wants a small tool that reads his DXFs and writes G-code for his machine. He wants to check its paths
before cutting expensive walnut.

## Product thinking

**Vision.** A trustworthy 2.5D CAM. Every toolpath it writes provably stays outside the part (or inside the pocket)
within tolerance. It tells you what it assumed when the drawing is messy, and its time estimates match the machine.

**Who uses it and why.** Ben and his employee Sam, daily, for one-offs and small runs. In month 9 a friend with a
Mach3 router. The output goes straight to the controller over USB stick.

**Core domain model.**
- `Drawing` = entities after DXF parse, with units resolved and block INSERTs expanded.
- `Contour` = a closed chain of segments, which are line or arc *primitives* (arcs stay arcs), with orientation.
- `Region` = an outer contour minus islands.
- `Operation` = profile in/out/on, pocket, drill, with depth, step-down, tool, tabs and ramp.
- `Tool` = diameter, flutes, feed, plunge, stepover.
- `Toolpath` = ordered moves (rapid / linear / arc) with Z.
- `Job` = sheet + placed parts + operations, ordered.
- `Post` = the dialect writer (GRBL, Mach3).
- `Simulator` = a heightmap of the stock for verification and timing.

**What makes it grow over months.** Messier drawings, a second tool, real arcs for finish quality, holding parts
down (tabs), many parts on one sheet, a second machine, and checking before cutting.

**Hard technical cores.**
- DXF group-code parsing: LWPOLYLINE bulges, ARC angles in degrees CCW, CIRCLE, SPLINE (control points and fit
  points → flattening), INSERT with scale, rotation and mirroring (negative x scale flips arc direction), $INSUNITS
  and missing units.
- Contour chaining with a gap tolerance (endpoint snapping judgement, duplicated and overlapping lines).
- Robust polygon offsetting with arcs (corner arcs on outside offsets, removing self-intersection loops on inside
  offsets).
- Pocket clearing (contour-parallel offsets until empty, islands, linking without rapids across islands).
- Tab placement on straights and away from curves.
- Ramp entries.
- Rest machining (what a big tool left).
- Irregular nesting with rotation.
- Heightmap simulation for gouge and leftover checks.
- A trapezoidal motion time model with acceleration.

**Done at month 10.** `routercam` reads real shop DXFs and produces profiles, pockets with islands, drills, tabs,
ramps, two-tool rest machining, nested sheets, GRBL and Mach3 output with true arcs, a verification report
(gouge/leftover) and time estimates within 10 % of the machine model. There is a job file format and a README for
Sam.

**Prompt guards.**
- DXFs are placed in `jobs/sN/` before each chat.
- Bug prompts quote coordinates or line numbers from the G-code he looked at, or a measured dimension ("the sign
  came out 3/16 smaller").
- Q turns end with "just explain".

**Product over months:** outside profiles → messy drawings + inside/outside + depth passes → pockets with islands →
true arcs (clash) → tabs + ramps → second tool rest machining (clash) → nesting a sheet (clash) → verify + time
estimate → Mach3 + blocks/splines + remove a setting → refactor + handover.

**Planted clashes (X):**
- **X1 (s1 → s4): arcs flattened to segments vs true arcs.** s1–s3 only ask for correct geometry, and the natural
  design flattens every ARC/bulge into short lines and offsets polygons (a polygon clipper is the easy path). In s4 Ben
  complains that the router stutters on curves and the G-code is 40 MB for a sign. The controller buffer starves on
  thousands of tiny segments. The finish needs G2/G3 arcs, and the offset of an arc has to stay an arc (radius ± r).
  A polygon-only offset core can't give that back. The geometry kernel must carry arc primitives through offsetting
  and pocketing.
- **X2 (s1 → s7): one part per job vs nesting.** Up to s6, a job is one drawing at its own origin, with operations
  ordered per contour. In s7 Ben wants twelve cabinet sides and the shelf parts nested on one 4×8 sheet with rotation,
  cut so small parts are cut before they lose hold-down, inner features before outer profiles, and with the minimum
  tool changes across the sheet. Per-drawing origin and per-part ordering assumptions break. Ordering becomes global
  over parts × operations × tools.
- **X3 (s1 → s6): single tool vs rest machining.** Pockets are cleared with one tool. In s6 a 1/2" bit clears the
  bulk and a 1/8" bit should only cut what the big one couldn't reach (inside corners, narrow gaps between letters).
  That needs a model of the material left (offset of the big tool's swept area, or the heightmap). The one-tool
  pocket generator has no such concept.

**Fixtures:**
- `fixtures/gen_sN.py` writes DXFs (R12 and 2000 dialects) with planted mess: gaps of 0.002–0.05", duplicate
  overlapping lines, reversed arcs, mirrored INSERTs, splines, missing $INSUNITS (mm drawing).
- truth.json holds the contour list, expected offset geometry (analytic for circles and rectangles), pocket areas and
  islands.
- QA uses our own Python G-code interpreter (G0/G1/G2/G3, G90/G91, G20/G21, arcs in I/J and R) to rasterise the swept
  tool on a 0.005" grid. Checks:
  - **no gouge:** no swept point inside the part by more than 0.001";
  - **clearance:** pocket area cleared ≥ 99.5 % at the final depth;
  - tab heights;
  - time with the trapezoidal model.

**Test surface:**
- `routercam contours DRAWING.dxf` (CSV: id, closed, area, orientation, parent).
- `routercam cam JOB.txt -o out.nc` (a job file lists the drawing, tools and operations).
- `--script FILE` with `load`, `tool`, `profile`, `pocket`, `drill`, `tabs`, `post`, `write`, `report`.
- `report` CSV: operation, tool, length, est_time.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Cut out a sign** (add) | "own CAM in C++… read my DXF, cut around the outside of each shape with a 1/4 bit, GRBL gcode" | LINE/ARC/CIRCLE/LWPOLYLINE bulges; outside offset exact by r (circle → r+0.125); corner rounding on outside corners; climb vs conventional (stated); depth 0.75 in 3 passes; no gouge on raster check; units inch; `contours` CSV truth | gen_s1: sign.dxf (8 shapes), plaque.dxf | start, B?, Q, M, T, L, wrap |
| 2 | **Messy drawings** (support) | "my real drawings have little gaps and double lines, it says open shape. letters with holes need the inside cut too" | snap gaps ≤ tolerance (0.005" default) but not 0.05" ones (warn with location); duplicate/overlapping lines removed; reversed arcs; nesting depth → inside of 'O'/'A' counters cut as islands profile-in; mm drawing without $INSUNITS → judgement + warning | gen_s2: lettering.dxf with 14 planted defects | start, B?, B?, Q, M, T, wrap |
| 3 | **Pockets** (add) | "now pockets: clear out the inside of a shape to a depth, leave islands standing" | contour-parallel clearing; stepover 40 %; islands untouched (no gouge); narrow neck smaller than tool → left + reported; cleared ≥ 99.5 %; no rapids across islands at depth (lift); finishing pass | gen_s3: inlay pocket w/ 3 islands, neck test | start, B?, Q, L, M, T, wrap |
| 4 | **Real arcs** (add, **X1**) | "the router stutters on curves and the file is 40 MB. other CAMs put out G2/G3" | arcs remain arcs through offset (radius exact ±1e-4); G2/G3 I/J relative, direction right after mirror; full circles split; tiny arcs < 0.0005" as lines; file size ≤ 1/10; raster checks unchanged | gen_s4: sign + mirrored INSERT | start, X, B?, Q, O?, C?, wrap |
| 5 | **Tabs and ramps** (add) | "small parts fly off at the end. leave tabs, and stop plunging straight down, it burns the bit" | 4 tabs/part default, 0.25 wide 0.1 high, on straights not curves, never at a corner; tabs absent on pockets; helix/ramp entry ≤ 3° in pockets, zig ramp on profiles; tab height checked by raster | gen_s5: cabinet parts with all-curve part | start, B?, M, Q, T, B?, wrap |
| 6 | **Second bit** (add, **X3**) | "clear with the 1/2 bit, then the 1/8 only where the big one couldn't get" | rest region = pocket minus big-tool reachable area; small tool path only there (path length ≤ 30 % of full); inside corners to 1/16 radius; tool change M6 + pause for GRBL (M0) | gen_s6: letter pockets 'M','W', narrow slots | start, X, B?, Q, L, T, wrap |
| 7 | **Nest a sheet** (add, **X2**) | "12 cabinet sides + shelves on one 4x8, as many as fit, cut small stuff first" | parts within sheet minus margin, no overlap (raster), 0/90° rotation, spacing ≥ tool+0.25; ordering: inside features before outer profile per part, small parts before big; tool changes minimised; utilisation ≥ truth − 5 % | gen_s7: cabinet set (23 parts) | start, X, B?, Q, M, L, wrap |
| 8 | **Check before cutting** (add) | "I want to know it's right before I put walnut on: a check that nothing cuts into a part, and a real time estimate" | heightmap sim catches a planted bad job (manually edited .nc gouging 0.03"); leftover report; time ±10 % of truth model (accel 10 in/s², feeds, rapids); per-op times | gen_s8: good + sabotaged .nc | start, B?, C?, Q, T, M, wrap |
| 9 | **Friend's Mach3 + messy CAD** (support/remove) | "a friend has a Mach3 machine… also my old drawings use blocks and splines" | Mach3 post (G20, arcs IJ incremental, M3 S, tool length comp G43 H), GRBL unchanged; SPLINE flattening within 0.001" chordal but output as arcs (biarc fit) or lines (stated); nested blocks with rotation; **remove** "conventional/climb per op" setting → global | gen_s9: blocks/splines dxf | start, B?, support, remove(M), Q, O?, wrap |
| 10 | **Handover to Sam** (refactor/outside) | "Sam will run it. the code is one big file… split it, nothing changes, README for Sam" | golden G-code byte-identical on all earlier jobs; job file errors file:line; timings not regressed | gen_s10 | start, O?, W?, outside, Q, L, wrap |

## Session plans

### S1 — Cut out a sign (add)
**Turn-1 ask:** "I want to build my own little CAM program in C++, called routercam, for my CNC router. For now: read a
DXF from my CAD program, cut around the outside of every closed shape with a 1/4 inch bit, 3/4 inch deep in a few
passes, and write gcode my GRBL controller takes. I also want `routercam contours FILE` to list the shapes it found as
CSV, so I can check. No extra libraries, no internet here. Drawings are in jobs/s1/."

**Hidden checks:**
- The swept-tool raster never enters a part (≤ 0.001").
- The circle of r = 1.0 is cut at r = 1.125 path radius, exact.
- Outside corners are rounded (an arc or a fillet path) or sharp-extended with the same no-gouge guarantee (stated).
- 3 equal passes of 0.25; safe Z before rapids; G20 G90 header; M3/M5.
- `contours` area/orientation matches truth; a shape inside a shape is reported with its parent.

**Fixtures:** jobs/s1/sign.dxf (letters as polylines with bulges, circles, a rectangle with an arc end) and
plaque.dxf.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | DXF + offset + post |
| 2 | B? (fallback Q "which way does it go around, climb or conventional? just explain") | "the bit cut into the 'S', around the middle of the curve" | bulge sign/arc offset |
| 3 | Q | "why does it go around the outside of the O but also the inside? I only wanted outside for now" | nested contours |
| 4 | M | "4 passes not 3, my 1/4 bit is getting old" | pass logic |
| 5 | T | "cut the plaque and the sign in one file, one after the other" | multi-drawing within job |
| 6 | L | "the big sign with 300 letters took X s to make" | perf of offset |
| 7 | wrap | "great, clean build and a short README" | — |

### S2 — Messy drawings (support)
**Turn-1 ask:** "My real drawings are messier: the CAD leaves tiny gaps, sometimes two lines on top of each other, and
it says 'open shape' and skips them. Letters with holes, like A and O, also need the hole cut from the inside. Have a
look with jobs/s2/lettering.dxf, that's a real one."

**Hidden checks:**
- 9 gaps ≤ 0.004" are snapped silently, counted in the summary.
- 2 gaps of 0.05" are *not* snapped: a warning with the coordinates, the shape skipped.
- 3 duplicate lines are removed; a partly overlapping line is merged.
- An arc stored CW is normalised.
- Counter holes are cut from the inside (profile-in) at the right offset; the island hole in 'B' twice.
- A drawing in mm without $INSUNITS (letters 300 units tall) → mm assumed with a warning.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | chaining tolerance |
| 2 | B? (fallback Q) | "the 'R' got joined to the 'K' next to it, the gcode cuts across both" | over-snapping |
| 3 | B? (fallback M) | "the inside of the 8 isn't cut, only one of the two holes" | multiple islands |
| 4 | Q | "how big a gap does it close on its own? just explain" | tolerance policy |
| 5 | M | "let me set the gap size myself, some old drawings are worse" | option |
| 6 | T | "contours list should say which shapes it closed for me" | report + chaining |
| 7 | support | "this one came out 25 times too big" (mm drawing) | units judgement |
| 8 | wrap | "good, readme" | — |

### S3 — Pockets (add)
**Turn-1 ask:** "Now pockets: I want to clear out the inside of a shape to a depth, like the recess for an inlay, and
leave islands standing (the letters inside the recess). `pocket` in the job file, depth and stepover settable.
jobs/s3/."

**Hidden checks:**
- No gouge into islands or the wall.
- ≥ 99.5 % cleared at final depth.
- A neck of 0.2" with a 1/4" bit: the area beyond it is unreachable and reported with its area, not plunged into.
- At depth the tool lifts to clearance between islands; no rapid moves at cutting depth.
- Finish pass along the walls.
- Stepover 40 % and 60 % both satisfy clearance.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | pocketing |
| 2 | B? (fallback Q) | "left a thin skin between the two islands in the middle" | linking/clearance |
| 3 | Q | "the narrow part on the left isn't cleared, is that on purpose? just explain" | unreachable areas |
| 4 | L | "big pocket 30x20 inches, gcode took X s and is huge" | path count |
| 5 | M | "go around in spirals not back and forth" (if zigzag) / vice versa | strategy option |
| 6 | T | "pocket the inlay recess then cut the outside of the plaque" | op ordering + depth |
| 7 | wrap | "nice. readme for pockets" | — |

### S4 — Real arcs (add, X1)
**Turn-1 ask:** "Cut a sign yesterday. The router stutters on every curve and the gcode for the 'Maple Hollow' sign
is 40 MB. The old CAM put out G2/G3 arcs and it ran smooth. Can routercam do arcs too? The finish matters, these are
for customers."

**Hidden checks:**
- Arc counts: every DXF arc/bulge becomes a G2/G3 in the output (path radius exact ±1e-4); offset corners are arcs.
- Mirrored INSERT (scale -1) gives the correct arc direction.
- Full circles are split in 2 (GRBL ambiguity).
- Arcs with radius < 0.0005" or sweep < 0.1° become lines.
- I/J relative to the start.
- File size ≤ 10 % of the s3 output.
- Raster no-gouge and clearance unchanged.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | arc primitives in the kernel |
| 2 | X | "pockets still come out as millions of tiny lines, only the outlines got arcs" | offsetting/pocketing keep arcs |
| 3 | B? (fallback Q) | "the mirrored logo cuts the curves the wrong way round, it gouged" | G2/G3 under mirror |
| 4 | Q | "is the arc version as accurate as the lines? just explain" | tolerance reasoning |
| 5 | O? (fallback L) | rerun s1–s3 raster checks | regressions |
| 6 | C? (fallback M: "option to force lines for my old controller") | it claims "all curves are arcs now" → count lines in curve regions | claim |
| 7 | wrap | "runs smooth now 👍 readme" | — |

### S5 — Tabs and ramps (add)
**Turn-1 ask:** "Small parts break loose at the end of the cut and fly. I need tabs, little bridges that hold the
part, and the bit should ramp in instead of plunging straight down, it's burning my bits."

**Hidden checks:**
- Default 4 tabs per outer profile, 0.25" wide × 0.1" high, evenly spaced along length.
- Tabs never on an arc (moved to the nearest straight); none within 0.5" of a corner.
- An all-curve part (circle) gets tabs on arcs with a warning, or arcs split (stated).
- No tabs on pockets or inside profiles.
- Ramp ≤ 3° on profiles (zig along the path); helix in pockets ≤ 3°, falling back to a zig if the helix doesn't fit.
- The raster checks tab height ±0.002".

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | tabs + ramps |
| 2 | B? (fallback Q) | "a tab landed right on the corner of the shelf, hard to sand" | placement rules |
| 3 | M | "3 tabs on small parts, 6 on the big sides" | size-based rule |
| 4 | Q | "the round coaster got tabs on the curve, how else would it work? just explain" | judgement |
| 5 | T | "tabs + arcs: the tab jumps look jagged in the file" | tabs on arc paths |
| 6 | B? (fallback L) | "the helix in the small pocket is bigger than the pocket" | helix fit |
| 7 | wrap | "great, readme" | — |

### S6 — Second bit (add, X3)
**Turn-1 ask:** "With the 1/4 bit the inside corners of the letters stay round and the gaps between thin letters
aren't cleared. I'd like to clear most of it with a 1/2 bit, fast, then a 1/8 bit only where the big one couldn't
reach. The machine needs to stop for me to change the bit."

**Hidden checks:**
- Rest region = pocket − the reachable area of the big tool (opening by r_big); small-tool path only there.
- The small-tool path length is ≤ 30 % of a full small-tool clear.
- Inside corners reach radius 1/16; nothing is cut twice beyond a 0.01" overlap.
- GRBL tool change: M5, M0 pause with a message comment, the tool number in a comment, Z safe.
- Final clearance ≥ 99.5 % with both tools.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | rest-machining model |
| 2 | X | "the 1/8 bit goes over the whole pocket again, takes forever" | true rest region |
| 3 | B? (fallback Q) | "between the M and the W there's still a ridge" | narrow gaps |
| 4 | Q | "how does it know what the big bit left? just explain" | model explanation |
| 5 | L | "a big sign with both bits, how long now vs before" | time/path budgets |
| 6 | T | "second bit + tabs + arcs on the plaque" | combination |
| 7 | wrap | "readme pls" | — |

### S7 — Nest a sheet (add, X2)
**Turn-1 ask:** "Kitchen job: 12 cabinet sides and the shelves, all from jobs/s7. I want them laid out on one 4x8
sheet, as many as fit, turned if that helps. Shelf-pin holes and dados first, outsides last, and small parts before
big ones so nothing moves."

**Hidden checks:**
- All parts are within the sheet minus a 0.5" margin, with no overlap (raster) and spacing ≥ tool diameter + 0.25.
- Rotation is 0/90 only (grain direction: a part flagged "grain" is not rotated).
- Utilisation ≥ truth heuristic − 5 %; leftovers go to a second sheet.
- Order: per tool, all inside features, then outer profiles from small to large; the tool-change count is minimal (2).
- G-code coordinates are sheet-relative.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | job model with placements |
| 2 | X | "it cut the outside of side 3 before its shelf holes, the part shifted" | global ordering |
| 3 | B? (fallback Q) | "the shelves with grain marked came out turned" | grain constraint |
| 4 | Q | "why did 3 shelves go to a second sheet? looks like room on the first. just explain" | nesting heuristic |
| 5 | M | "actually do all holes for the whole sheet first, then the outlines" | ordering mode |
| 6 | L | "a job with 80 small parts, how long does nesting take" | performance |
| 7 | wrap | "great, readme" | — |

### S8 — Check before cutting (add)
**Turn-1 ask:** "Before I put a $200 walnut board on I want to know the file is right: a check that nothing cuts into a
part and nothing's left that should be gone, and a time estimate I can quote customers. The machine does 200 in/min
rapids, acceleration is about 10 in/s²."

**Hidden checks:**
- A heightmap at 0.01" (or finer) catches the sabotaged .nc (a hand-edited G1 0.03" into a part), naming its line
  number.
- Leftover areas are reported with locations.
- Time estimate within ±10 % of the truth trapezoidal model per op (short segments dominate the arc jobs).
- The check works on external G-code (any .nc), not only its own output.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | simulator |
| 2 | B? (fallback Q) | "checked an old file I know is bad (bad.nc) — says all fine" | gouge detection |
| 3 | C? | "it said 22 min, the router took 31" | time model accel |
| 4 | Q | "how fine does the check look, could it miss a thin cut? just explain" | resolution reasoning |
| 5 | T | "check the nested kitchen sheet with both bits" | sim of multi-tool |
| 6 | M | "only show me problems, not the whole report" | output |
| 7 | wrap | "readme" | — |

### S9 — Friend's Mach3 and old drawings (support / remove)
**Turn-1 ask:** "My friend Dave has a Mach3 router and wants to use routercam too. And my older drawings use blocks
(the same logo stamped several times, some turned) and splines, those come out missing. Also drop the climb/conventional
setting per operation, I always use the same, make it one setting."

**Hidden checks:**
- Mach3 post: G20/G21, arcs I/J incremental (Mach3 default), M3 S, T M6 with tool length comp G43 H; GRBL output
  byte-identical to before.
- SPLINE (degree 3, 7 control points, knots) flattened within 0.001" chordal, then fitted to arcs (biarcs) or lines
  (stated).
- Nested INSERT with rotation 30° + scale 0.5.
- The per-op climb setting is removed: an old job file with it gives a clear message and uses the global setting.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | post abstraction, splines/blocks |
| 2 | B? (fallback Q) | "the turned logo in the block comes out unturned" | INSERT transforms |
| 3 | support | "Dave's machine wants tool length offsets after each tool change" | Mach3 specifics |
| 4 | remove (M) | "old job files still have climb on some ops, don't just crash" | removal compat |
| 5 | Q | "how close to the spline does it stay? just explain" | approximation |
| 6 | O? (fallback L) | rerun GRBL outputs | unchanged |
| 7 | wrap | "readme for Dave" | — |

### S10 — Handover to Sam (refactor / outside)
**Turn-1 ask:** "Sam will run routercam on the shop PC when I'm out. The code is mostly one huge file, please split it
up sensibly, nothing should change in the gcode. And a README Sam can follow, he's not a computer guy."

**Hidden checks:**
- Golden G-code from all earlier sessions is byte-identical.
- Job-file errors are given as `file:line`.
- Speed is within ±10 %.
- `routercam help` has one example per operation.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | split |
| 2 | O? (fallback Q) | "after the cleanup the tabs moved on the shelves" | regression |
| 3 | W? (fallback L) | "nesting takes longer now" | perf |
| 4 | outside | "Sam typed 'pocket depth .5' without the leading 0 and it said error, confused him" | friendlier input |
| 5 | Q | "what's the riskiest thing Sam could get wrong? just explain" | domain judgement |
| 6 | L | "the kitchen job from scratch, start to file, how long" | end-to-end |
| 7 | wrap | "that's it, thanks!" | — |
