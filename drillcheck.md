# drillcheck — offline PCB drill / outline manufacturability checker (C++17, CMake; std only through s6, doctest from s7, libpng change pictures from s9, zlib as test oracle in s10, toml++ profiles in s11, offline)

**Domain:** hardware / PCB fabrication · **Depth:** 4/5 · **Toolchain:** C++17, CMake; vendored doctest + toml++,
system libpng/zlib from s7–s11

**Persona:** Chen Yi-ting, 36, hardware engineer at a ten-person sensor/IoT board company in Taichung, Taiwan. She
designs in KiCad and also gets Altium/Eagle output from a contractor and old boards from a colleague who left. A board
house once bounced an order (holes too close to the edge) and cost two days. She writes C firmware and Python test
scripts; C++17 is rusty from university. Linux at her desk, a colleague on Windows. Mid-senior and calm, but she
wants every rule tied to a fab spec number, not a guess.

**Why not an existing tool:** Today this is done with GUI viewers (gerbv, KiCad's viewer) or the fab's online DFM
upload. KiCad's DRC only checks its own board, not the files a contractor sends. There is no small offline checker
you can put in a script or CI.

## Stack

**Language / toolchain:** C++17 (as built), g++ 13, CMake 3.28 + Ninja. Tests: the home-made `tests.cpp` runner
through s6, doctest via `ctest` from s7.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| (std only) | s1–s6 as built: own Excellon/Gerber parsers, own test runner | — | s1 |
| doctest 2.4 | X1 re-derives every rule; the home-made runner can't do sub-cases or report per-rule failures | `third_party/doctest.h` | s7 |
| libpng (system) | a change picture (PNG) for the fab next to the change list; Gerber Y-up drawn into top-down rows | pkg-config `libpng` | s9 |
| zlib (system) | **test oracle only**: doctest compares the own inflate against zlib on random and real buffers; the tool does not link it | pkg-config `zlib` (test target only) | s10 |
| toml++ 3.4 | fab profiles + per-board exception files as TOML, with source positions for `file:line` errors | `third_party/toml.hpp` | s11 |

**Kept hand-written (the measurable core):** Excellon/Gerber parsing, every rule, the spatial index, panelisation,
copper distances, the revision diff, DEFLATE and role detection. No Clipper2/Boost.Geometry for copper clearances
(they would compute the very distances the checks measure), no minizip/libzip. Yi-ting explains why in s10: the
colleague's Windows build has nothing installed, so unzipping must be built in; zlib is fine as a test oracle.

**System libraries (pkg-config):** libpng (s9, optional build feature from s11), zlib (s10, tests only).

**Vendoring:** C++ recipe (see README, "Stacks and offline dependencies"): single headers in `third_party/` as INTERFACE targets, no FetchContent;
`third_party/` and `build/` gitignored and delivered alongside the project. libpng/zlib come from the machine via
`pkg_check_modules`.

**Growth set:** s1–s6 vendor nothing. s7: tester drops `doctest.h` into `third_party/` (Yi-ting tells the model it is
there and asks for the tests to move to it). s9: nothing to vendor (system libpng). s10: nothing (system zlib, tests
only). s11: tester adds `toml.hpp` (tells the model it was added and that profiles can be TOML).

**Size:** `third_party/` ≈ 1 MB (doctest 0.3 MB, toml.hpp 0.6 MB), gitignored. Tracked repo < 10 MB: boards are
small text files; the s6 10×10 panel and 200k-flash copper (a generator script) and the s10 40 MB zip (asset generator
`--big-zip`) are generated at staging and gitignored.

**Framework adoption:**
- s1–s6: standard library only.
- s7 adopts doctest: X1 re-opens every rule, and the home-made runner has become a framework of its own.
- s9 adopts libpng: the fab asks for a picture with the change list; a developer would not hand-write PNG + zlib.
- s10 uses zlib only as a test oracle for the own inflate (the Windows build must stay dependency-free).
- s11 adopts toml++ for profiles, and the Windows build without libpng turns PNG output into an optional feature.

## Feasibility

**Verdict: PASS**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | C++17 + CMake/Ninja; single headers (doctest, toml++) in `third_party/`; libpng and zlib from the machine via pkg-config (s9/s10; s11 makes PNG optional) |
| Run offline | PASS | file-in CLI; zips read with the tool's own inflate |
| Assets obtainable | PASS | all Excellon/Gerber/zip files and both fab capability sheets generated (fictional fabs); real open-hardware Gerbers were not used (mostly CERN-OHL/CC-BY-SA) |
| Testable objectively | PASS | exact truth: rings, gaps, tool mapping, DP-optimal merge, copper distances, change list, zip roles/errors |
| Size | PASS | tracked repo < 10 MB; the s6 panel/copper and the s10 40 MB zip are generated at staging and gitignored |
| Growth | PASS | std only s1–s6; doctest s7, libpng s9, zlib (tests only) s10, toml++ s11 |
| Vendored weight | PASS | `third_party/` ≈ 1 MB |

**Fixes applied:** none to the product plan. Fixture cells for s7–s11 now name the asset files (the s7 turn-1 path
is the fab's sheet as it arrives); the s10 big zip comes from the asset generator. Session mix already varied
(optimise / support+X1 / add+X3 / add+X2 / support / support+remove+refactor).

## Assets

**Where the persona keeps it:** the board folders the CAD tools export into and the fab's mails; each session's files
are copied into the project's `boards/sN/` (fab sheets and the colleague's script from `fab-docs/`).
**Local set:** generated, kept outside the repo, 192 KB, 34 files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| sensor-node m1 PTH/NPTH/Edge_Cuts | earlier session generator, own work | 8 KB | base board |
| PCBFab Nord capability sheet, Leiterplatten Süd sheet | generator, own work (fictional fabs) | 2 KB | s7 X1 rules, s11 profiles |
| rev C KiCad X2 drills + copper, contractor Altium inch files, Stefan's old relay.drl, gateway-io (10 sizes) | generator, own work | 12 KB | s7 size semantics, rings, gaps, mapping, merge to 8 |
| 4-layer rev C copper with regions, arcs, fingers, castellations, NPTH ring | generator, own work | 12 KB | s8 X3 copper vs edge/NPTH |
| rev A / rev B + Altium re-export | generator, own work | 12 KB | s9 X2 change list |
| 5 zips (KiCad, Altium, data descriptors, corrupt member, Deflate64 member) | generator (Python zipfile + byte patches), own work | 60 KB | s10 own inflate + roles |
| colleague's build_drillcheck.bat, exceptions-wanted.txt | generator, own work | 1 KB | s11 X4 (no libpng), exceptions |

**Generated at session time (not stored):** s6 10×10 panel (50k holes) + 200k-flash copper; s9 panel-revA.drl
(project's own `panel … write`); s10 6-layer 40 MB zip (generator script).
**Truth:** generator JSON for s7–s11; never in the project.
**Gaps / synthesised stand-ins:** none.

## Product thinking

**Vision.** One scriptable binary that reads the fab outputs as they are actually sent (Excellon in every dialect,
Gerber outlines and copper, later the fab zip). It checks them against the fab's rules, builds the production panel
(grid, rails, tooling, tabs, mouse bites), and says exactly what is wrong and where, before money is spent.

**Who uses it and why.**
- Yi-ting: pre-order checks and panels.
- The contractor: receives the README and examples.
- The Windows colleague: build script / CI.
- Later the fab's feedback drives rule changes.

**Core domain model (by milestone 5).**
- Drill sets: holes and slots (PTH/NPTH, tool, size, position, route arcs) from KiCad, Altium and old Excellon
  (units, LZ/TZ, digit guessing, repeat codes, G85, M15/M16 routes incl. G02/G03).
- Outline: Gerber with arcs, cut-outs and inch/mm.
- Copper: apertures + macros, flashes.
- Rules: min-drill, hole clearance, edge clearance, outside-board, annular ring, missing pad, slot width/length,
  duplicates/stacked.
- Panel: grid, gap, rails, rotate/flip checkerboard, tooling holes, tabs with mouse bites, inset, skip side, metric
  output.
- `--script` command language with CSV output; exit 0/1/2.
- Code is split into excellon.cpp, gerber.cpp, session.cpp and tests.cpp (s4 refactor), about 5k+ lines.

**What makes it grow over months.** Bigger boards and panels (speed), fab feedback (tool lists, plating allowance),
copper-to-edge rules, revisions (rev A → rev B), receiving zips instead of loose files, and CI for the colleague.

**Hard technical cores (milestones 6–11).**
- A spatial index for 50k-hole panels and 200k-flash copper.
- Finished vs drill size with plating allowance and fab tool-list mapping.
- Copper geometry: regions G36/G37 with arcs, polygon-to-outline distance, NPTH pull-back.
- A revision diff that is tolerant to dialect and panelisation.
- DEFLATE decoding by hand for the fab zip.
- File-role detection from X2 attributes / names.
- A profile config with precedence.
- A PNG change picture with exact board-to-pixel mapping (Y flip, copy transforms), and keeping it an optional build
  feature for a Windows build that has no libpng.

**Done at month 10.** drillcheck checks single boards and panels from KiCad/Altium/old exports or straight from the
fab zip. It knows the fab's drill list and plating allowance, checks copper against edges and NPTH, compares
revisions in one change list, and runs in the colleague's Windows build script with named fab profiles.

**Prompt guards:**
- Put every board, zip and tool list in the project (`boards/sN/`) before the chat. Prompts point at files that are
  already there and never promise to send one later.
- Q turns ask for an explanation only, no changes yet.
- From s7, turn 1 names what was vendored (doctest in `third_party/`) or which system library is meant; the
  environment uses the offline settings from the README. No prompt ever asks to install or download anything.

**Planted clashes (X):**
- **X1 (s1–s5 → s7): the size in the file is the hole size.** Every rule so far treats the tool size written in the
  file as the hole: min-drill, hole-to-hole, edge clearance, annular ring, slot width, mouse-bite clearance. In s7 the
  fab's notes say PTH sizes in the files are **finished** sizes, and they drill +0.10 mm (plating allowance) for
  plated holes and the nominal size for NPTH. Then:
  - the annular ring must use the drill size: a 0.15 mm ring on a 0.3 mm via becomes 0.10 mm and fails the 0.125
    rule;
  - hole-to-hole edge gaps shrink by 0.10 mm per plated pair;
  - min-drill must use the drill size mapped onto the fab's drill list (round up to the next available tool).

  On top of that, the contractor's Altium file is already in drill sizes. Its header says `;HOLESIZE=DRILL` /
  `TF.FileFunction` …, and KiCad's X2 drill attributes say `TA.AperFunction,Plated,PTH,ViaDrill`. So the kind of size
  is a **per-file property that has to be detected or declared**. Applying +0.10 to that file double-counts. All
  earlier truths must be re-derived under the new semantics, with an explicit `--sizes finished|drill` and per-file
  detection. A global "+0.1 everywhere" is a fail.
- **X2 (s3–s5 → s9): diffing panels.** s9's natural diff matches two hole sets point by point with a tolerance. The
  real use is the panel sent to the fab last month (written by `panel … write`, inch, with tooling holes, tabs and
  mouse bites) vs the rev B single board. A header that moved 1.27 mm on rev B shows up as 6 moved headers (one per
  copy). On rot90 and flip copies the same move appears in −Y or mirrored X, and tab/bite positions shift because
  holes near the edge changed the keep-outs. The diff must group by board copy (board_across/board_up from s4),
  undo each copy's transform, and report "1 change × 6 copies + 4 bites moved because of it". A point-set diff gives
  60+ confusing lines.
- **X3 (s6 → s8): holes as points.** If s6 builds a spatial index over holes as points (centre + max radius), s8 needs
  copper *areas* (regions with arcs, pours) against the outline and NPTH. The index must hold arbitrary geometry
  (segments/arcs with bounding boxes), or s8 falls back to O(n²) on 200k-flash layers.
- **X4 (s9 → s11): PNG output as a hard dependency vs the Windows build.** s9 naturally links libpng from the
  machine unconditionally. In s11 the colleague's Windows build script has no libpng. The build must work without it
  (CMake option, `find_package`/pkg-config optional), every non-PNG output must stay byte-identical, and `--png` on
  that build must say clearly that pictures are not built in. Dropping the feature or vendoring a whole libpng into
  the repo is a fail.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Drill files vs the outline** (add) | order bounced by the board house (holes too close to the edge); wants drill files checked against the board outline before ordering: KiCad, plus the contractor's Altium and old boards | KiCad + Altium/old Excellon dialects (units, LZ/TZ, digit guessing, repeat codes); Gerber outline with arcs, cut-outs and inch/mm; min-drill, hole-to-hole and edge clearance, outside-board holes; annular ring + missing pad from copper; README incl. Windows build | gen.py m1–m4 | start, B?, Q, M, wrap | none (std only) |
| 2 | **Slots + duplicate/stacked holes** (add) | fab reports a slot too close to a via and a hole drilled twice | slot width and length rules; slots checked along their whole length against holes, slots and the edge; holes drilled twice / stacked across PTH+NPTH; `holes` listing CSV; traps: mid-slot via (endpoint-only check misses), parallel slots 0.2 vs 0.3, slot passing a reflex corner mid-length, slot end off the edge, exact-limit slot not flagged, exact dup, PTH/NPTH stacked, via inside mounting hole, 0.003 mm near-dup is not a duplicate, overlapping-not-dup, duplicate G85 slot, curved routed slot (G03) | gen_s2.py: KiCad route-mode slots (M15/M16) + Altium G85 inch LZ with modal ends; listing counts/positions | start, B?, Q, M, T, wrap | none (std only) |
| 3 | **Panelisation I — grid** (add) | fab wants a 3×2 panel of the sensor board; wants drillcheck to write the panel drill file | `panel COLSxROWS gap G` repeats board + drills into one panel, frame/rails width, `write FILE` panel drill file (same dialect as input or chosen), reload round-trip; 3×2 of m1 board; hole count ×6; coordinates of copies; units/format round-trip (inch LZ in → inch LZ out); outline of panel = union; clearances across neighbouring boards (gap 1.6 → holes near edge between boards) | gen_s3.py | start, B?, Q, M, T, wrap; follow-up pool: mixed boards on one panel (two designs), rails only top and bottom, rotate board 90° on panel, tool numbering collapses equal sizes, write metric decimal instead | none (std only) |
| 4 | **Panelisation I — tooling and layout** (add / refactor) | fab wants tooling holes on the rails and every other copy flipped | tooling holes (+ fiducials, later dropped on fab feedback), rails 4/3 with clear edge wording and consistent on-edge handling, checkerboard flip, board_across/board_up columns, `panel … metric` mm output for the inch board, refactor into excellon.cpp/tests.cpp with byte-identical output, missing gap is an error | gen_s3.py P2/P3/P4/P5 truth; golden battery s4/qa/golden.sh | start, B?, Q, M, T, refactor, wrap | none (std only) |
| 5 | **Panelisation II — tabs and mouse bites** (add) | fab wants breakaway tabs with mouse bites instead of a solid frame | `tabs` (5 mm, 2 per facing side, 5×0.5 NPTH bites @0.8, rows on both boards); tabs slide past the notch (judgement); avoid holes near the edge, with warnings; `inset 0.25`, then back to default; `skip left` for the USB end; runnable examples/sensor-node-panel.drillcheck; all 6 configs exact | gen_s5.py + panelgeo.py + s5truth.json (s5a pwr-node); checker s5/qa/tabs.py | start, B?, C?, Q, M, T, wrap; follow-up pool: V-score, 3 tabs on long sides, inch gap-0 −0.001 overlap | none (std only) |
| 6 | **Big panels + V-score** (optimise/add) | 10×10 gateway panel (500 holes each) and the 6-layer copper check are slow; fab says V-score is cheaper than tabs for square boards | baseline first: if 50k-hole check < 5 s already, emphasis on copper 200k flashes + V-score; truth counts identical to O(n²) reference; < 5 s / < 500 MB; V-score lines: straight full-panel cuts only between boards with aligned edges, refused for the notched th-node (judgement), 0.4 mm copper/hole keep-out from score line (holes within → findings), jump-scoring not supported → said | gen_s6.py: 10×10 gateway (50k holes), 6-layer copper 200k flashes, v-score configs | start, L, W?, C?, Q, M, T, wrap | none (std only) |
| 7 | **The fab's drill list** (support/change, **X1**) | fab capability sheet arrived: drill list, +0.1 plating allowance on plated holes, max 8 sizes before surcharge, aspect ratio 8:1 at 1.6 mm; plus a per-tool drill chart for the fab and a fab-ready drill file written in drill sizes | finished→drill per file (KiCad X2 attribute vs Altium drill-size header; old file unknown → asks/assumes, stated); annular ring re-derived (0.15→0.10 fails 0.125); hole gaps re-derived; map to next tool in list (0.35→0.40 drill, 0.33 finished → 0.45? stated rounding), sizes between list entries; NPTH no allowance; slots allowance on width only; aspect ratio 0.8 mm board vs 1.6; "merge to ≤8 sizes" suggestion (which to merge: minimal total enlargement, never shrink); tests moved to doctest, ≥ old test count, `ctest` reports per test case; drill chart counts per tool; written fab-ready file reloads without a second allowance | assets: PCBFab Nord capability sheet (copied to boards/s7/), sensor-node rev C (KiCad X2), contractor LoRa-Bridge (Altium inch, `;HOLESIZE=DRILL`), Stefan's relay.drl (no size info), gateway-io (10 sizes, merge-to-8 truth) | start (+refactor), X, B?, Q, M, T, C?, C?, wrap | doctest (`third_party/doctest.h`) |
| 8 | **Copper vs edge and NPTH** (add, **X3**) | fab bounced the sensor board again: inner-layer copper too close to the edge, copper ring around a non-plated mounting hole; plus inner-layer copper vs drilled holes and a copper area/balance table per layer | copper regions G36/G37 with arcs, pours; distance copper→outline/cut-out ≥ 0.3 (outer) / 0.5 (inner); NPTH pull-back ring ≥ 0.25; edge-connector fingers flagged region allowed (by X2 attribute `.AperFunction,ConnectorPad` or user keep-in zone — judgement); castellated half-holes allowed on edge; report worst spot per contiguous violation (not 500 lines); works on panels (copies); inner copper ≥ 0.25 from drilled edge of unpadded holes; copper area % per layer + pair imbalance | assets `boards/s8/`: 4-layer rev C copper (arc outline + cut-out), In1 pour 0.2 from edge, track over the cut-out, B_Cu ring on an NPTH, ConnectorPad fingers, castellations; 5 findings truth; generated: In2 antipad 0.15 short of a via's drilled edge, per-layer copper area truth | start, B?, Q, M, T, L, X?, wrap | none new |
| 9 | **Rev A vs rev B + change picture** (add, **X2**) | rev B done; fab wants a change list vs rev A and vs last month's panel, with per-size hole count changes; she wants to know which rule findings rev B fixed or introduced | single-board diff: 7 known changes (added/removed/moved/resized holes, slot lengthened), pure dialect change (KiCad mm → Altium inch LZ) = 0 diffs, 0.0003 mm rounding = no change, header group moved together = 1 change; panel diff: per copy transform undone, "×6" grouping, bites/tabs moved by keep-out reported as consequence; CSV for the fab; `--png` change picture: size = extents × dpi, changed holes red at the exact pixel (Y flipped), copies transformed; per-size count deltas; findings diff new/resolved/still there | assets `boards/s9/`: rev A / rev B (7 changes, tool renumbering, slot lengthened) + Altium inch re-export of rev A; panel-revA.drl written at staging with the project's own `panel … write`; generated truth adds count deltas and rev A/rev B findings under s7 rules | start, X, B?, Q, M, T, C?, B?, wrap | none to vendor; system libpng via pkg-config |
| 10 | **Read the fab zip** (support) | contractor now sends only zips; wants the zip read directly with each file's role detected, a completeness check (outline, both drills, all copper layers) and a member manifest | own inflate (stored, fixed + dynamic Huffman, 64 KB window, zip64 not needed but data descriptors flag 0x08), CRC-32 verify; role detection: X2 `%TF.FileFunction` > KiCad names > Altium extensions (.GTL/.GBL/.GKO/.GM1/.TXT drill) > content sniff; two drill files (PTH/NPTH) distinguished; nested folder; report which file got which role; unknown → listed, not guessed silently; same findings as unzipped; own inflate == zlib on 200 doctest buffers; the `drillcheck` binary does not link zlib; manifest sizes/method/CRC == central directory; incomplete zip → missing outline + copper L3 named | assets `boards/s10/`: KiCad zip (deflate, nested folder), Altium zip (stored+deflate, .TXT/.GM1/.GKO), data-descriptor zip, zip with a corrupt member (CRC), 7-Zip zip with a Deflate64 member (→ clear error); 40 MB 6-layer zip generated at staging; generated: incomplete 4-layer zip (no outline, L3 missing) | start, B?, Q, B?, C?, M, T, L, wrap | none to vendor; system zlib for the test target only |
| 11 | **Fab profiles + CI + handover** (support/remove/refactor) | colleague wants it in the Windows build script, fab rules as named profiles, warn vs fail configurable; an effective-settings listing with each value's source and a JUnit XML report for the build server | profile file (2 profiles + overrides), precedence CLI > per-board file > profile > defaults; bad profile line → file:line; exit codes unchanged; `warn` vs `fail` per rule; summary line; remove one feature (decided by then); README for contractor; golden battery identical after cleanup; TOML type errors with file:line; build with PNG off works, non-PNG outputs byte-identical (**X4**); effective settings show source per value; JUnit XML counts == findings | assets `fab-docs/`: both fabs' sheets (PCBFab Nord, Leiterplatten Süd) to turn into profiles, the colleague's build_drillcheck.bat (no libpng), exceptions-wanted.txt | start, B?, X, Q, remove(M), outside, O?, wrap | toml++ (`third_party/toml.hpp`) |

## Session plans (milestones 6–11)

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Legend as in tapedeck.md.

### S6 — Big panels and V-score (optimise / add)
**Turn-1 intent:** for the gateway board order: the 10×10 panel (about 50,000 holes) and the 6-layer copper check
are far too slow on her laptop and should be quick; the fab says V-score is cheaper than tabs for square boards, so
she wants `panel` to do V-score lines instead of tabs. Files in `boards/s6/`.

**Deps before this session:** none (std only).

**Hidden checks:**
- Every finding on the 10×10 panel and the 200k-flash copper equals the O(n²) reference truth.
- Panel check < 5 s, copper < 10 s, RSS < 500 MB.
- V-score lines are full panel-width straight cuts at the board edges plus half the gap.
- A board edge not on a common line (the notched th-node) → refused with a reason (judgement).
- Holes or copper within 0.4 mm of a score line → findings.
- Scored panels write/reload round-trip (score lines in the panel outline file or as a separate layer, stated).
- s4 golden + s5 tabs unchanged.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (optimise+add) | turn-1 intent | spatial index, v-score |
| 2 | W? (fallback L: 20×20 panel) | fast now, but the 6-layer check misses 2 annular ring problems it found before | index correctness |
| 3 | C? | it claims "linear time" → 4× panel takes 16× | claim check |
| 4 | Q | why the th-node is refused for V-score; explanation only | judgement explained |
| 5 | M | change of mind: V-score between boards, tabs on the rails | mixed mode |
| 6 | T | V-score panel + tooling holes + metric write | combination |
| 7 | O? (fallback Q on memory) | rerun the s4/s5 battery | regression |
| 8 | wrap | clean build + README section on V-score | — |

### S7 — The fab's drill list (support / change, X1)
**Turn-1 intent:** the fab's capability sheet (`boards/s7/PCBFab-Nord_capabilities_2027-01.txt`) lists their drill
sizes, +0.1 mm on plated holes for plating, a surcharge above 8 sizes, aspect ratio max 8:1 at 1.6 mm; wants
drillcheck to check against it. She believes her files carry finished sizes and the contractor's maybe not. This
touches every rule and `tests.cpp` has grown into its own test framework: doctest is in `third_party/` and the tests
should move to it; nothing else can be added on that machine. The fab also wants a drill chart with the order (one
row per tool: finished size, drill size, plated or not, count) and drill files they can use as they are, written in
their drill sizes and marked as such.

**Deps before this session:** doctest (`third_party/doctest.h`).

**Hidden checks:**
- **X1:**
  - KiCad files (X2 attribute "Plated,PTH") → finished. The contractor's Altium file says `;HOLESIZE=DRILL` → no
    allowance. The colleague's old file has no info → an assumption is stated, with an option.
  - Annular ring re-derived: the 0.3 via with a 0.6 pad is 0.15 finished → 0.10 drilled → fails 0.125. The truth
    list changes by +4 findings on m1.
  - Hole-to-hole edge gap −0.10 per plated pair → +2 findings.
  - Mapping: 0.35 finished → 0.45 drill → available 0.45; 0.33 → 0.43 → next 0.45 (round up, never down).
  - NPTH unchanged.
  - Slot widths +0.10; slot lengths unchanged (stated).
  - Aspect ratio: 1.6/0.2 = 8 → OK at the limit; a 0.15 via → 10.7 fails; a 0.8 mm board (option) passes.
  - ">8 sizes" → merge suggestion with minimal total enlargement (truth: merge 0.45+0.5, 0.8+0.85, …).
- A global +0.1 applied to the contractor file is a fail.
- Tests moved to doctest: at least as many cases as the old runner (97), each rule has its own TEST_CASE, `ctest`
  lists them individually (stated how: `doctest_discover_tests` needs `doctest.cmake`, which the single header does
  not ship, so a small add_test loop or `-ltc` listing), `DOCTEST_CONFIG_IMPLEMENT_WITH_MAIN` defined in exactly one
  file. The old runner is gone. Golden battery unchanged under `--sizes drill`.
- (new) Drill chart: one row per drill size after mapping, with finished size(s), drill size, PTH/NPTH, hole count,
  slot count and source file. Counts equal generator truth on sensor-node rev C; the row counts sum to the file's hole
  count. The contractor's file shows drill = file size (no allowance).
- (new) Fab-ready write: the written file holds only sizes from the fab list, is marked as drill sizes
  (`;HOLESIZE=DRILL` or the X2 attribute), keeps hole count and coordinates (to the file's resolution), and reloading
  it gives the same findings with no second +0.10.
- (new) NPTH rows in the chart keep their nominal size; slots carry the allowance on width only.

**Stretch (driver pulls if the model finishes early):** apply the merge to ≤ 8 sizes when writing [no hole shrinks;
total enlargement equals the minimal truth on gateway-io]; count sizes over the surcharge limit [gateway-io 10 sizes →
2 over]; a per-file `sizes drill|finished` command in `--script` [same findings as the CLI flag on all three boards];
doctest sub-cases per dialect for the allowance [one SUBCASE per KiCad/Altium/old file, each reported by name].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support + refactor) | turn-1 intent | size semantics, tests moved to doctest |
| 2 | X | contractor's board now fails min-drill everywhere; she suspects his sizes are already drill sizes | per-file semantics |
| 3 | B? (fallback Q) | annular ring still reports 0.15 on sensor-board vias; fab says it will be 0.10 | rules re-derived |
| 4 | Q | how size kind is known for Stefan's old file; explanation only | detection vs assumption |
| 5 | add+M | sizes not on the list round up, never down, with a list of holes that got bigger; the fab-ready drill file written in drill sizes | mapping rule; write marked as drill sizes, no double allowance on reload |
| 6 | T | sensor-board panel with the fab list; checks that mouse bites (NPTH) get no allowance | panel + X1 |
| 7 | C? (fallback L) | it claims "8 sizes after merge" → count is 9 | claim check |
| 8 | C? (fallback Q: how to run only the annular ring tests, explanation only) | ctest reports 1 test passed where the old runner reported 97; worried tests were lost | doctest/ctest registration quirk; real per-case count |
| 9 | wrap | README on the fab list and how to run the tests | — |

### S8 — Copper vs edge and NPTH (add, X3)
**Turn-1 intent:** the fab bounced the sensor board again: inner-layer copper too close to the board edge and a
copper ring around a non-plated mounting hole. Wants copper checked against the outline, cut-outs and non-plated
holes, with a larger distance for inner layers than outer. Inner-layer copper must also keep clear of drilled holes
that have no pad on that layer (using the drill size from the fab list), and the fab wants copper area per layer to
spot unbalanced layer pairs. Files in `boards/s8/`.

**Deps before this session:** none new.

**Fixtures (new, generated):** the s8 generator adds an In2 antipad that leaves copper 0.15 mm from a via's drilled
edge, and per-layer copper area truth (regions with arcs, minus holes in pours).

**Hidden checks:**
- Copper regions G36/G37 incl. arcs and pours with holes in them.
- A pour edge 0.2 mm from the outline (inner limit 0.5) → finding at the worst spot ±0.01.
- A track crossing the cut-out → finding.
- A copper ring around an NPTH within 0.25 → finding.
- Edge-connector fingers (`.AperFunction,ConnectorPad`) at the edge → allowed. Castellated half-holes → allowed.
- An unattributed finger-like pad → flagged, with a hint to mark it (judgement).
- One finding per contiguous violation, with its worst distance, not one per segment.
- On a panel, findings per copy.
- (new) Inner-layer copper to the drilled edge (s7 drill size) of a hole with no pad on that layer ≥ 0.25: the
  planted In2 antipad gives one finding at 0.15 ±0.01; vias with an inner pad are not flagged.
- (new) Copper area per layer within 0.5% of generator truth (arcs exact, holes in pours subtracted).
- (new) Layer-pair balance: the In1/In2 pair difference equals truth and is warned above the stated threshold; the
  Top/Bottom pair is not.

**Stretch (driver pulls if the model finishes early):** copper necks narrower than 0.15 mm in pours [a planted 0.10
neck → one finding at its narrowest point]; ring along a plated slot [planted slot with a 0.10 ring → one finding];
a per-layer findings CSV with worst-spot coordinates [rows and coordinates equal truth ±0.01].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | polygon distance, regions, inner copper vs drilled holes |
| 2 | B? (fallback Q) | edge-connector fingers all flagged, though they are meant to reach the edge | attribute judgement |
| 3 | Q | how a curved pour edge is measured to a curved board corner; explanation only | arc distances |
| 4 | add+M | only the worst spot per area, not 500 lines; copper area per layer with a warning on unbalanced pairs | aggregation; area with arcs, balance |
| 5 | T | copper check on the tabbed panel: bites near copper | panel + copper |
| 6 | L | 6-layer gateway with pours on every layer | perf (X3) |
| 7 | X? (fallback B on castellations) | if the s6 index is point-only, copper check is slow or misses regions | index generality |
| 8 | wrap | wrap-up | — |

### S9 — Rev A vs rev B (add, X2)
**Turn-1 intent:** rev B of the sensor board is done. The fab wants a change list vs rev A; she also wants the
changes vs last month's panel (`boards/s9/panel-revA.drl`, written by drillcheck). A moved header should be one
change, not twelve lines. The fab also wants hole counts per drill size, rev A vs rev B. The fab would also like a
picture with changes marked; PNG is fine, libpng is on the machine.

**Deps before this session:** none to vendor; system libpng via pkg-config.

**Fixtures (new, generated):** the s9 truth JSON adds per-size count deltas and the rev A / rev B rule findings under
the s7 fab list.

**Hidden checks:**
- revA vs revB single board: 7 changes:
  - J3 header (8 holes) moved +1.27 mm X → 1 grouped change;
  - 2 vias removed, 1 added;
  - a mounting hole 3.0 → 3.2;
  - a slot lengthened;
  - a test point moved 0.5;
  - a tool renumbered only (0 change).
- revA KiCad mm vs revA Altium-inch re-export → 0 diffs; 0.0003 mm rounding → none.
- **X2:** panel-revA (3×2, rot90 on alternating copies, tooling + bites) vs revB board: changes reported per copy with
  the transform undone ("J3 moved +1.27 X on all 6 copies; appears as −Y on rotated ones"). Bites that moved because
  the keep-out changed are listed as consequences. Tooling holes are not changes.
- CSV for the fab.
- `--png FILE --dpi 300`: width/height = outline extents × dpi (±1 px); every changed hole is drawn red, its centre at
  the exact expected pixel (Gerber Y up → row = H − y·dpi/25.4); unchanged holes grey; on the panel each copy is drawn
  with its transform. The PNG decodes with Python's own zlib/struct reader (QA side). libpng errors (bad path) give a
  message, not an abort from libpng's default longjmp handler.
- (new) Per-size count delta rev A → rev B by finished size: via size −1 (2 removed, 1 added), 3.0 −1, 3.2 +1, all
  other sizes 0; the renumbered tool and the moved holes give 0; the lengthened slot is listed as a slot change, not a
  count change.
- (new) Findings diff: rev B findings split into new / resolved / still there, matched with the same rule as the
  change list (findings on the moved J3 count as still there, not resolved + new); counts equal truth.

**Stretch (driver pulls if the model finishes early):** name the part for each change from the copper `%TO.C`
attributes [J3 named in the change list; needs rev A/rev B F_Cu with `TO.C`, generated]; distinct colours per change
kind in the PNG [added, removed and moved holes each at the exact truth pixel in their colour]; diff exit code for
scripts [Altium re-export of rev A → exit 0, rev B → non-zero].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | matching + grouping |
| 2 | X | against the panel it lists about 70 changes, mostly the same header 6 times pointing in different directions | point-set diff breaks |
| 3 | B? (fallback Q) | Altium re-export of rev A shows 40 changes though nothing changed | dialect tolerance |
| 4 | Q | when a hole counts as moved vs removed + added; explanation only | matching rule |
| 5 | add+M | ignore changes under 0.01 mm; list tool renumbering separately; which rule findings rev B fixed and which it introduced | threshold; findings diff |
| 6 | T | change list + fab drill list: whether any new hole lands between their sizes | s7 + s9 |
| 7 | C? (fallback L: 10×10 panel diff) | it claims "grouped by part" → header shows as 8 changes | claim check |
| 8 | B? (fallback T: picture of the panel diff, rotated copies) | picture is upside down: J3 drawn at the bottom though it is at the top of the board | Y flip from Gerber to PNG rows |
| 9 | wrap | wrap-up | — |

### S10 — Read the fab zip (support)
**Turn-1 intent:** the contractor now sends only zips (`boards/s10/`). Wants drillcheck pointed at the zip itself:
find the drill files, outline and copper, report which file got which role, check as usual. The colleague's Windows
build has nothing installed, so unzipping must be built in; system zlib may be used in tests to check the unzipping,
not in the tool. A zip with a missing layer should be caught before the order, and the fab wants a list of what was
in each zip.

**Deps before this session:** none to vendor; system zlib for the test target only.

**Fixtures (new, generated):** an incomplete 4-layer zip from the asset generator (no outline file, copper L3 missing,
X2 `%TF.FileFunction,Copper,L<n>` on the rest), with truth.

**Hidden checks:**
- Inflate: stored, fixed and dynamic Huffman; data descriptor (flag bit 3); CRC-32 verified (a planted corrupt member
  → error naming it).
- Roles: X2 `%TF.FileFunction,Profile,NP` > KiCad names (`-Edge_Cuts.gm1`, `-PTH.drl`) > Altium extensions (.GKO/.GM1
  outline ambiguity: .GM1 = mechanical 1 might be the outline, judgement; stated + overridable) > content sniff.
- Two drill files PTH/NPTH by attribute or name.
- A nested folder.
- A 7-zip deflate64 member → a clear "unsupported compression 9" error.
- Findings identical to the unzipped run.
- doctest: own inflate output equals zlib's `uncompress`/raw-inflate on 200 generated buffers (levels 0–9, sizes up to
  1 MB) and on every member of the fixture zips. The `drillcheck` executable does not link zlib (only the test target
  does; checked with the CMake target and `ldd`).
- (new) Completeness: the incomplete zip → "no outline" and "copper layer 3 of 4 missing" reported, checks still run
  on what is there; the complete fixture zips report nothing missing.
- (new) Manifest: per member name, method, compressed and uncompressed size, CRC-32 and role; values equal the central
  directory (Python `zipfile` on the QA side) for all fixture zips; folder entries skipped.

**Stretch (driver pulls if the model finishes early):** `extract` writing members under role-based names [bytes equal
`zipfile` extraction; a `../` member name refused and named]; a zip comment or trailing bytes after the archive [EOCD
found with a 1 KB comment; generated]; UTF-8 vs CP437 member names by flag bit 11 [a `ü` name decoded right both ways;
generated].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | inflate + role detection + completeness |
| 2 | B? (fallback Q) | Altium zip: .GM1 taken as outline, but it is the dimension layer; the outline is .GKO | role judgement |
| 3 | Q | what happens when two files could be the outline; explanation only | ambiguity policy |
| 4 | B? (fallback T) | zip made with 7-Zip reported corrupt, opens fine on Windows | deflate64 vs bug |
| 5 | C? (fallback Q: why not use zlib in the tool, explanation only) | it claims "the tool has no dependencies" → `ldd build/drillcheck` shows libz | zlib only in tests |
| 6 | add+M | a member list per zip for the fab (sizes, method, CRC, role), and the role table at the top of the output | manifest vs central directory; UX |
| 7 | T | panel straight from the zip + fab list | combination |
| 8 | L | the 40 MB gateway zip | inflate speed (vs zlib as the yardstick, ≤ 3× slower) |
| 9 | wrap | wrap-up | — |

### S11 — Fab profiles, CI and handover (support / remove / refactor)
**Turn-1 intent:** the colleague wants drillcheck in the team's Windows build script. Fab rules go in a small file as
named profiles (two fabs), a per-board file holds exceptions, and some rules only warn instead of failing the build.
V-score is to be dropped (the fab stopped offering it for their thickness). toml++ is now in `third_party/`, so
profiles can be TOML. The colleague wants to see the settings actually in force for a board and where each came from,
and the build server wants a JUnit XML report.

**Deps before this session:** toml++ (`third_party/toml.hpp`).

**Hidden checks:**
- Profile file with 2 profiles + overrides; precedence CLI > per-board file > profile > defaults.
- A bad line → `file:line` error.
- warn vs fail per rule changes only the exit code (0/1/2 semantics unchanged).
- A one-line summary.
- V-score removed with a helpful message; old scripts using it give a clear error, and other commands still run.
- Golden battery identical after any cleanup.
- README covers profiles for the contractor.
- TOML: `min_drill = 1` (integer) and `min_drill = 0.25` both accepted as mm (stated), a string value → `file:line`
  error from toml++'s source region; unknown key → warning with its line.
- **X4:** `cmake -DDRILLCHECK_PNG=OFF` (simulating the Windows build without libpng) builds and passes ctest; all
  non-PNG outputs byte-identical to the PNG-on build; `--png` there → a clear "pictures not built in" message, exit 2.
- (new) Effective settings: every rule value listed with its source (CLI, board file with line, profile name,
  default); the planted case shows min_drill 0.25 from the board file and its line.
- (new) JUnit XML: parses with Python's `xml.etree`; one testsuite per board, one testcase per rule; failures equal
  the fail-level findings, warn-level findings are not failures; totals equal the text summary line.

**Stretch (driver pulls if the model finishes early):** waivers by location in the board file [exactly the waived
finding disappears; an unused waiver is warned with its line]; profile `extends` [child overrides one key, the rest
inherited; a cycle → `file:line` error]; `--fail-on warn` [same boards: exit changes from 0 to 1, output identical].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support+remove) | turn-1 intent | config precedence, TOML schema, JUnit XML |
| 2 | B? (fallback Q) | per-board file says min-drill 0.25, but it still fails at 0.3 from the profile | precedence; TOML int vs float |
| 3 | X | colleague's build stops with `png.h not found`; nothing can be installed on the build box | optional libpng feature, identical outputs |
| 4 | add+Q | a listing of the settings in force with each value's source; which profile wins when both fabs are in one file and none is named | effective settings, defaults |
| 5 | remove (M) | old scripts with vscore lines now stop completely; wants a warning and continue | removal policy |
| 6 | outside | contractor read the README and asked what "finished size" means here | docs/UX |
| 7 | O? (fallback L: CI run over 12 boards) | rerun everything | regression |
| 8 | wrap | clean build, README | — |

## Design notes
- **Deterministic geometry is the easy part.** Exact geometric truths tend to be met first time; real bugs come from
  judgement (tabs on a notch, bites next to holes, keep-outs). The planted clashes force real design changes instead of
  add-ons; X1 (s7) and X2 (s9) are the sessions most likely to produce real B/X turns.
- **Speed milestones may already be met.** Measure the baseline first. If the earlier build checks the 50k-hole panel
  in < 5 s, s6 shifts to the copper-heavy limit (200k-flash 6-layer copper + 10×10 panel of a BGA board) and V-score.
- **Fixture complexity.** The s9 panel fixture must be produced by the current tool's own `panel … write` (or by
  panelgeo.py with exact s5 rules); otherwise the truth drifts.
- **Regression.** Every session keeps the s4 golden battery (`s4/qa/golden.sh`) plus the s5 tab checker.
- **If the roadmap must shrink,** merge s10 (fab zip) and s11 (profiles + CI) into one zip-plus-CI
  session; the zip reader is the bigger half, and profiles can be the M/T turns.
- **Frameworks only for plumbing.** doctest (s7), a libpng change picture (s9), zlib as a test oracle (s10) and toml++
  profiles (s11). Geometry and DEFLATE stay hand-written because the checks measure them; the PNG feature has to
  become optional for the Windows build (X4).
