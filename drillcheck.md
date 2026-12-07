# drillcheck — offline PCB drill / outline manufacturability checker (C++17, std only, CMake, offline)

**Domain:** hardware / PCB fabrication · **Depth:** 4/5 · **Toolchain:** C++17, standard library only, CMake

**Persona:** a hardware engineer at a ~10-person company that makes sensor/IoT boards. They
design in KiCad, but also receive Altium/Eagle files from a contractor and old boards from a colleague who left. They
once had an order bounced by the board house (holes too close to the edge) and lost two days. Linux at the desk, a
colleague on Windows. Writes short, practical messages, pastes file snippets and the tool's output, reports symptoms
with numbers, never diagnoses code.

**Why not an existing tool:** Today this is done with GUI viewers (gerbv, KiCad's viewer) or the fab's online DFM
upload. KiCad's DRC only checks its own board, not the files a contractor sends. There is no small offline checker
you can put in a script or CI.

## Product thinking

**Vision.** One scriptable binary that reads the fab outputs as they are actually sent (Excellon in every dialect,
Gerber outlines and copper, later the fab zip). It checks them against the fab's rules, builds the production panel
(grid, rails, tooling, tabs, mouse bites), and says exactly what is wrong and where, before money is spent.

**Who uses it and why.**
- The engineer: pre-order checks and panels.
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

**Done at month 10.** drillcheck checks single boards and panels from KiCad/Altium/old exports or straight from the
fab zip. It knows the fab's drill list and plating allowance, checks copper against edges and NPTH, compares
revisions in one change list, and runs in the colleague's Windows build script with named fab profiles.

**Prompt guards:**
- Put every board, zip and tool list in the project (`boards/sN/`) before the chat. Prompts point at files that are
  already there and never promise to send one later.
- Q turns: "just explain, don't change anything yet".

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
  real use is "the panel I sent the fab last month (written by `panel … write`, inch, with tooling holes, tabs and
  mouse bites) vs the rev B single board". A header that moved 1.27 mm on rev B shows up as 6 moved headers (one per
  copy). On rot90 and flip copies the same move appears in −Y or mirrored X, and tab/bite positions shift because
  holes near the edge changed the keep-outs. The diff must group by board copy (board_across/board_up from s4),
  undo each copy's transform, and report "1 change × 6 copies + 4 bites moved because of it". A point-set diff gives
  60+ confusing lines.
- **X3 (s6 → s8): holes as points.** If s6 builds a spatial index over holes as points (centre + max radius), s8 needs
  copper *areas* (regions with arcs, pours) against the outline and NPTH. The index must hold arbitrary geometry
  (segments/arcs with bounding boxes), or s8 falls back to O(n²) on 200k-flash layers.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Drill files vs the outline** (add) | "the board house bounced my order, holes too close to the edge. check my drill files against the board outline before I order. KiCad ones, but the contractor sends Altium and there are old boards too" | KiCad + Altium/old Excellon dialects (units, LZ/TZ, digit guessing, repeat codes); Gerber outline with arcs, cut-outs and inch/mm; min-drill, hole-to-hole and edge clearance, outside-board holes; annular ring + missing pad from copper; README incl. Windows build | gen.py m1–m4 | start, B?, Q, M, wrap |
| 2 | **Slots + duplicate/stacked holes** (add) | "the fab says one of my slots is too close to a via, and there's a hole drilled twice" | slot width and length rules; slots checked along their whole length against holes, slots and the edge; holes drilled twice / stacked across PTH+NPTH; `holes` listing CSV; traps: mid-slot via (endpoint-only check misses), parallel slots 0.2 vs 0.3, slot passing a reflex corner mid-length, slot end off the edge, exact-limit slot not flagged, exact dup, PTH/NPTH stacked, via inside mounting hole, 0.003 mm near-dup is not a duplicate, overlapping-not-dup, duplicate G85 slot, curved routed slot (G03) | gen_s2.py: KiCad route-mode slots (M15/M16) + Altium G85 inch LZ with modal ends; listing counts/positions | start, B?, Q, M, T, wrap |
| 3 | **Panelisation I — grid** (add) | "the fab wants a panel, 3 by 2 of the sensor board. can drillcheck make the panel drill file?" | `panel COLSxROWS gap G` repeats board + drills into one panel, frame/rails width, `write FILE` panel drill file (same dialect as input or chosen), reload round-trip; 3×2 of m1 board; hole count ×6; coordinates of copies; units/format round-trip (inch LZ in → inch LZ out); outline of panel = union; clearances across neighbouring boards (gap 1.6 → holes near edge between boards) | gen_s3.py | start, B?, Q, M, T, wrap; follow-up pool: mixed boards on one panel (two designs), "rails only top and bottom", rotate board 90° on panel, tool numbering collapses equal sizes, write metric decimal instead |
| 4 | **Panelisation I — tooling and layout** (add / refactor) | "the fab wants tooling holes on the rails, and the board flipped on every other copy" | tooling holes (+ fiducials, later dropped on fab feedback), rails 4/3 with clear edge wording and consistent on-edge handling, checkerboard flip, board_across/board_up columns, `panel … metric` mm output for the inch board, refactor into excellon.cpp/tests.cpp with byte-identical output, missing gap is an error | gen_s3.py P2/P3/P4/P5 truth; golden battery s4/qa/golden.sh | start, B?, Q, M, T, refactor, wrap |
| 5 | **Panelisation II — tabs and mouse bites** (add) | "the fab wants breakaway tabs with mouse bites instead of a solid frame" | `tabs` (5 mm, 2 per facing side, 5×0.5 NPTH bites @0.8, rows on both boards); tabs slide past the notch (judgement); avoid holes near the edge, with warnings; `inset 0.25`, then back to default; `skip left` for the USB end; runnable examples/sensor-node-panel.drillcheck; all 6 configs exact | gen_s5.py + panelgeo.py + s5truth.json (s5a pwr-node); checker s5/qa/tabs.py | start, B?, C?, Q, M, T, wrap; follow-up pool: V-score, "3 tabs on long sides", inch gap-0 −0.001 overlap |

| 6 | **Big panels + V-score** (optimise/add) | "the 10x10 panel of the gateway board (500 holes each) and the 6-layer copper take ages… and the fab says V-score is cheaper than tabs for the square boards" | baseline first: if 50k-hole check < 5 s already, emphasis on copper 200k flashes + V-score; truth counts identical to O(n²) reference; < 5 s / < 500 MB; V-score lines: straight full-panel cuts only between boards with aligned edges, refused for the notched th-node (judgement), 0.4 mm copper/hole keep-out from score line (holes within → findings), jump-scoring not supported → said | gen_s6.py: 10×10 gateway (50k holes), 6-layer copper 200k flashes, v-score configs | start, L, W?, C?, Q, M, T, wrap |
| 7 | **The fab's drill list** (support/change, **X1**) | "fab sent their capability sheet: drill list, +0.1 plating allowance on plated holes, max 8 sizes before surcharge, aspect ratio 8:1 on 1.6 mm" | finished→drill per file (KiCad X2 attribute vs Altium drill-size header; old file unknown → asks/assumes, stated); annular ring re-derived (0.15→0.10 fails 0.125); hole gaps re-derived; map to next tool in list (0.35→0.40 drill, 0.33 finished → 0.45? stated rounding), sizes between list entries; NPTH no allowance; slots allowance on width only; aspect ratio 0.8 mm board vs 1.6; "merge to ≤8 sizes" suggestion (which to merge: minimal total enlargement, never shrink) | gen_s7.py: tool list file, 4 boards incl. contractor drill-size file, truth per semantics | start, X, B?, Q, M, T, C?, wrap |
| 8 | **Copper vs edge and NPTH** (add, **X3**) | "the fab bounced the sensor board again: copper too close to the edge on the inner layer, and copper around a mounting hole that's not plated" | copper regions G36/G37 with arcs, pours; distance copper→outline/cut-out ≥ 0.3 (outer) / 0.5 (inner); NPTH pull-back ring ≥ 0.25; edge-connector fingers flagged region allowed (by X2 attribute `.AperFunction,ConnectorPad` or user keep-in zone — judgement); castellated half-holes allowed on edge; report worst spot per contiguous violation (not 500 lines); works on panels (copies) | gen_s8.py: 4-layer board copper, pour edge 0.2, track over cut-out, NPTH ring, fingers, castellations | start, B?, Q, M, T, L, X?, wrap |
| 9 | **Rev A vs rev B** (add, **X2**) | "rev B is done. what changed vs rev A, and vs the panel I sent last month? the fab wants a change list" | single-board diff: 7 known changes (added/removed/moved/resized holes, slot lengthened), pure dialect change (KiCad mm → Altium inch LZ) = 0 diffs, 0.0003 mm rounding = no change, header group moved together = 1 change; panel diff: per copy transform undone, "×6" grouping, bites/tabs moved by keep-out reported as consequence; CSV for the fab | gen_s9.py: revA/revB + revA panel written by the s5 build (QA regenerates with the current tool) | start, X, B?, Q, M, T, C?, wrap |
| 10 | **Read the fab zip** (support) | "the contractor only sends zips now. open the zip directly and figure out which file is what" | own inflate (stored, fixed + dynamic Huffman, 64 KB window, zip64 not needed but data descriptors flag 0x08), CRC-32 verify; role detection: X2 `%TF.FileFunction` > KiCad names > Altium extensions (.GTL/.GBL/.GKO/.GM1/.TXT drill) > content sniff; two drill files (PTH/NPTH) distinguished; nested folder; report which file got which role; unknown → listed, not guessed silently; same findings as unzipped | gen_s10.py: KiCad zip (deflate), Altium zip (stored+deflate, .TXT/.GM1), 7-zip-made zip (deflate64? → clear error), nested folder | start, B?, Q, B?, M, T, L, wrap |
| 11 | **Fab profiles + CI + handover** (support/remove/refactor) | "colleague wants it in our Windows build script with the fab's rules as a named profile, and warnings vs failures configurable" | profile file (2 profiles + overrides), precedence CLI > per-board file > profile > defaults; bad profile line → file:line; exit codes unchanged; `warn` vs `fail` per rule; summary line; remove one feature (decided by then); README for contractor; golden battery identical after cleanup | gen_s11.py: profiles, per-board config | start, B?, Q, remove(M), outside, O?, wrap |

## Session plans (milestones 6–11)
Legend as in tapedeck.md.

### S6 — Big panels and V-score (optimise / add)
**Turn-1 ask:** "Two things for the gateway board order. The 10x10 panel of it (about 50,000 holes) and the 6-layer
copper check take forever on my laptop, can that be quick? And the fab says V-score is cheaper than tabs for square
boards like this one. Can `panel` do V-score lines instead of tabs? Files are in boards/s6/."

**Hidden checks:**
- Every finding on the 10×10 panel and the 200k-flash copper equals the O(n²) reference truth.
- Panel check < 5 s, copper < 10 s, RSS < 500 MB.
- V-score lines are full panel-width straight cuts at the board edges plus half the gap.
- A board edge not on a common line (the notched th-node) → refused with a reason (judgement).
- Holes or copper within 0.4 mm of a score line → findings.
- Scored panels write/reload round-trip (score lines in the panel outline file or as a separate layer, stated).
- s4 golden + s5 tabs unchanged.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (optimise+add) | turn-1 ask | spatial index, v-score |
| 2 | W? (fallback L: 20×20 panel) | "fast now, but the 6-layer check misses 2 annular ring problems it found before" | index correctness |
| 3 | C? | it claims "linear time" → 4× panel takes 16× | claim check |
| 4 | Q | "why won't it v-score the th-node? just explain" | judgement explained |
| 5 | M | "actually: v-score between boards, tabs on the rails" | mixed mode |
| 6 | T | "v-score panel + tooling holes + metric write" | combination |
| 7 | O? (fallback Q on memory) | rerun the s4/s5 battery | regression |
| 8 | wrap | "ok good. clean build + readme bit on v-score" | — |

### S7 — The fab's drill list (support / change, X1)
**Turn-1 ask:** "The fab sent their capability sheet (boards/s7/fab-drills.txt): the drill sizes they have, they add
0.1 mm to plated holes for plating, more than 8 sizes costs extra, and aspect ratio max 8:1 at 1.6 mm. Can drillcheck
check against that? I think my files have finished sizes, the contractor's maybe not."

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

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | size semantics |
| 2 | X | "the contractor's board now fails min-drill everywhere, his sizes already are drill sizes I think" | per-file semantics |
| 3 | B? (fallback Q) | "annular ring still says 0.15 on the sensor board vias, the fab says it'll be 0.10" | rules re-derived |
| 4 | Q | "for the old file from Stefan, how does it know which sizes it has? just explain" | detection vs assumption |
| 5 | M | "if a size isn't on their list, round up, never down, and tell me which holes got bigger" | mapping rule |
| 6 | T | "panel of the sensor board with the fab list: mouse bites are NPTH, no allowance right?" | panel + X1 |
| 7 | C? (fallback L) | it claims "8 sizes after merge" → count is 9 | claim check |
| 8 | wrap | "good, readme on the fab list" | — |

### S8 — Copper vs edge and NPTH (add, X3)
**Turn-1 ask:** "The fab bounced the sensor board again: copper too close to the board edge on an inner layer, and a
copper ring around a mounting hole that isn't plated. Can drillcheck check copper against the outline, the cut-outs
and the non-plated holes? Inner layers need more distance than outer. Files in boards/s8/."

**Hidden checks:**
- Copper regions G36/G37 incl. arcs and pours with holes in them.
- A pour edge 0.2 mm from the outline (inner limit 0.5) → finding at the worst spot ±0.01.
- A track crossing the cut-out → finding.
- A copper ring around an NPTH within 0.25 → finding.
- Edge-connector fingers (`.AperFunction,ConnectorPad`) at the edge → allowed. Castellated half-holes → allowed.
- An unattributed finger-like pad → flagged, with a hint to mark it (judgement).
- One finding per contiguous violation, with its worst distance, not one per segment.
- On a panel, findings per copy.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | polygon distance, regions |
| 2 | B? (fallback Q) | "the edge connector fingers are all flagged, those are meant to go to the edge" | attribute judgement |
| 3 | Q | "how does it measure a curved pour edge to a curved board corner? just explain" | arc distances |
| 4 | M | "show only the worst spot per area, not 500 lines" | aggregation |
| 5 | T | "copper check on the panel with tabs: bites near copper?" | panel + copper |
| 6 | L | "the 6-layer gateway with pours on every layer" | perf (X3) |
| 7 | X? (fallback B on castellations) | if the s6 index is point-only, copper check is slow or misses regions | index generality |
| 8 | wrap | "good" | — |

### S9 — Rev A vs rev B (add, X2)
**Turn-1 ask:** "Rev B of the sensor board is done. The fab wants a change list vs rev A, and I want to see what
changed vs the panel I sent them last month (boards/s9/panel-revA.drl, made with drillcheck). A move of a header
should be one change, not twelve lines."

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

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | matching + grouping |
| 2 | X | "against the panel it lists like 70 changes, mostly the same header 6 times and they point in different directions" | point-set diff breaks |
| 3 | B? (fallback Q) | "Altium re-export of rev A shows 40 changes but nothing changed" | dialect tolerance |
| 4 | Q | "when is a hole 'moved' and when 'removed + added'? just explain" | matching rule |
| 5 | M | "ignore anything under 0.01 mm, and list tool renumbering separately" | threshold |
| 6 | T | "change list + fab drill list: did any new hole land between their sizes?" | s7 + s9 |
| 7 | C? (fallback L: 10×10 panel diff) | it claims "grouped by part" → header shows as 8 changes | claim check |
| 8 | wrap | "good" | — |

### S10 — Read the fab zip (support)
**Turn-1 ask:** "The contractor only sends zips now (boards/s10/). I'd like to point drillcheck at the zip itself
instead of unpacking: find the drill files, the outline and copper, tell me which file it took for what, and check as
usual. No extra libraries, so the unzipping has to be built in."

**Hidden checks:**
- Inflate: stored, fixed and dynamic Huffman; data descriptor (flag bit 3); CRC-32 verified (a planted corrupt member
  → error naming it).
- Roles: X2 `%TF.FileFunction,Profile,NP` > KiCad names (`-Edge_Cuts.gm1`, `-PTH.drl`) > Altium extensions (.GKO/.GM1
  outline ambiguity: .GM1 = mechanical 1 might be the outline, judgement; stated + overridable) > content sniff.
- Two drill files PTH/NPTH by attribute or name.
- A nested folder.
- A 7-zip deflate64 member → a clear "unsupported compression 9" error.
- Findings identical to the unzipped run.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | inflate + role detection |
| 2 | B? (fallback Q) | "the Altium zip: it took the .GM1 as outline but it's the dimension layer, the outline is .GKO" | role judgement |
| 3 | Q | "if two files could be the outline, what does it do? just explain" | ambiguity policy |
| 4 | B? (fallback T) | "the zip made with 7-zip says corrupt, opens fine on windows" | deflate64 vs bug |
| 5 | M | "print a little table of file → role at the top" | UX |
| 6 | T | "panel straight from the zip + fab list" | combination |
| 7 | L | "the gateway zip is 40 MB" | inflate speed |
| 8 | wrap | "good" | — |

### S11 — Fab profiles, CI and handover (support / remove / refactor)
**Turn-1 ask:** "My colleague wants drillcheck in our Windows build script. The fab rules should live in a small file
as named profiles (we use two fabs), with a per-board file for exceptions, and some rules should only warn, not fail
the build. And please drop the V-score bits, the fab stopped offering it for our thickness."

**Hidden checks:**
- Profile file with 2 profiles + overrides; precedence CLI > per-board file > profile > defaults.
- A bad line → `file:line` error.
- warn vs fail per rule changes only the exit code (0/1/2 semantics unchanged).
- A one-line summary.
- V-score removed with a helpful message; old scripts using it give a clear error, and other commands still run.
- Golden battery identical after any cleanup.
- README covers profiles for the contractor.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support+remove) | turn-1 ask | config precedence |
| 2 | B? (fallback Q) | "the per-board file says min-drill 0.25 but it still fails at 0.3 from the profile" | precedence |
| 3 | Q | "if both fabs' profiles are in one file, which wins when I don't say? just explain" | defaults |
| 4 | remove (M) | "old scripts with vscore lines now stop completely, can they just warn and continue?" | removal policy |
| 5 | outside | "the contractor read the README and asked what 'finished size' means here" | docs/UX |
| 6 | O? (fallback L: CI run over 12 boards) | rerun everything | regression |
| 7 | wrap | "that's it. clean build, README" | — |

## Design notes
- **Deterministic geometry is the easy part.** Exact geometric truths tend to be met first time; real bugs come from
  judgement (tabs on a notch, bites next to holes, keep-outs). The planted clashes force real design changes instead of
  add-ons; X1 (s7) and X2 (s9) are the sessions most likely to produce real B/X turns.
- **Speed milestones may already be met.** Measure the baseline first. If the earlier build checks the 50k-hole panel
  in < 5 s, s6 shifts to the copper-heavy limit (200k-flash 6-layer copper + 10×10 panel of a BGA board) and V-score.
- **Fixture complexity.** The s9 panel fixture must be produced by the current tool's own `panel … write` (or by
  panelgeo.py with exact s5 rules); otherwise the truth drifts.
- **Regression.** Every session keeps the s4 golden battery (`s4/qa/golden.sh`) plus the s5 tab checker.
- **If the roadmap must shrink,** merge s10 (fab zip) and s11 (profiles + CI) into one "send me the zip, run it in CI"
  session; the zip reader is the bigger half, and profiles can be the M/T turns.
