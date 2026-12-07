# stitchery — cross-stitch pattern maker (TypeScript on Node ≥ 22.6 built-in type stripping, no npm, offline)

**Domain:** crafts / colour science / small online business · **Depth:** 4/5 · **Toolchain:**
Needs Node ≥ 22.6 (`node --experimental-strip-types`, default from 23.6). No npm
and no tsc: plain `.ts` files using only node: built-ins (zlib, fs, path).

**Persona:** Maureen Gallacher, 66, retired nurse in Dundee. She designs and sells cross-stitch patterns on a craft
marketplace (about 300 sales a year) and stitches the models herself. Her current pattern software is a 2008 Windows
program that runs badly on her new laptop. The free online converters make "confetti" (single isolated stitches
everywhere) and get DMC colours wrong. She knows exactly what a good chart looks like. She writes chatty, friendly
messages, describes what she sees on the chart or the fabric ("the sky has 40 colours and a speckle of pink in it"),
and quotes DMC numbers.

**Why not an existing tool:** The good commercial pattern programs are Windows-only or subscriptions. The web
converters upload her artwork (she sells it) and produce charts no stitcher wants. She wants a tool where she controls
colour count, cleanup and page layout, and gets PDFs her buyers can print.

## Product thinking

**Vision.** Turn artwork into a stitchable, sellable chart: faithful colours in real DMC threads, a limited palette,
clean areas without confetti, clear symbols, sensible pages, and accurate thread shopping lists.

**Who uses it and why.**
- Maureen designs 2–3 patterns a month.
- Her buyers stitch from the PDFs (outside feedback arrives through her).
- In month 10 her friend Isla, who designs knitting charts, wants to try it.

**Core domain model.**
- `Image`: decoded RGBA, with alpha meaning "no stitch".
- `Thread` from the DMC catalogue CSV: number, name, sRGB, Lab.
- `Palette`: a subset of threads, later including blends.
- `Chart`: a grid of cells. Each cell holds a full stitch, or quarter/half stitch parts, plus backstitch line segments
  on grid intersections.
- `SymbolMap`.
- `Layout`: fabric count, page size, rows/cols per page, overlap.
- `Legend`: thread → stitches → skeins.
- Outputs: SVG, own vector PDF, CSV, OXS (XML).

**What makes it grow.** Palette limits, dithering wishes, confetti complaints from buyers, printable multi-page PDFs,
half stitches and outlines, blended threads, exact skein estimates for kits, import of her old OXS charts, big
pieces, and a friend's knitting use.

**Hard technical cores.**
- PNG decoding: all colour types, 16-bit, palette+tRNS, Adam7 interlace, filters. Plus BMP.
- sRGB → linear → XYZ (D65) → Lab, and CIEDE2000 exactly per Sharma's test data.
- Nearest thread in Lab; constrained quantisation to ≤ N threads (k-means/median-cut in Lab seeded deterministically,
  then snap to threads, then reassign).
- Floyd–Steinberg error diffusion in Lab, serpentine.
- Confetti cleanup: isolated stitches → neighbour majority with a ΔE limit (judgement: keep eyes and highlights).
- Symbol assignment: distinct symbols, readable at print size.
- Chart pagination with overlap rows and grid numbering every 10.
- Vector PDF writer: paths, text with a standard font, multiple pages.
- Skein estimate from stitch counts, fabric count and strands.
- Fractional stitches and backstitch geometry.
- Blends: two threads in one needle, perceived colour = mean in linear light.
- OXS import/export.

**Done at month 10.** `stitchery chart art.png --colours 30 --fabric 14 --size 150x200` produces a chart PDF (symbol
pages + legend + cover), SVG preview, CSV stitch counts and an OXS file. It offers dithering, cleanup, fractional
stitches, backstitch from an outline layer, blends and exact skein estimates. It is fast on 400×400 charts and has a
README for Isla.

**Prompt guards.**
- Turn 1 says "my artwork is in art/ in the project folder and the DMC list is in threads/dmc.csv".
- The DMC colour table (number, name, RGB) is provided as a fixture CSV. It is our own approximate table, stated as "my
  list", so there is no dependency on licensed data.
- Bug reports name the DMC number, row/column, or page.
- Q turns end with "just explain, don't change anything yet".

**Product over months:** chart + legend → colour limit + dithering → confetti cleanup → printable pages (PDF) →
fractional stitches + backstitch (clash) → blends (clash) → skeins + fabric sizes for kits → OXS import/export → big
pieces speed + change a default → Isla + refactor + handover.

**Planted clashes (X):**
- **X1 (s1 → s5): one palette index per cell vs fractional stitches and lines.** Through s4 every cell holds exactly one
  thread, so `Uint16Array` cells, symbols per cell, and counts = cell counts are natural. In s5 Maureen wants
  three-quarter and quarter stitches on edges (a cell can hold two threads in different corners) and backstitch
  outlines from a separate line layer (segments on grid intersections, measured in length, not cells). The grid
  model, the symbol renderer, the legend counts, the confetti cleanup and the PDF all assume one thread per cell.
- **X2 (s1–s5 → s6): palette = single threads vs blends.** Until s6 a palette entry is a DMC number. In s6 she wants
  blends ("one strand of 3865 and one of 3866") as extra palette entries. The quantiser chooses among threads and
  blends, but legend and skein counts must count each component thread (a blend stitch uses half the strands of each).
  Symbols for blends must be distinct. The OXS export must write blend entries. Every "palette index → thread" mapping
  breaks.
- **X3 (s3 → s7): cleanup by cell counts vs skein estimates.** s3 cleanup decisions are per cell, but s7 kit pricing
  needs thread length. A 1-cell confetti stitch costs about 3× the thread of a stitch inside a run (start/stop
  tails), so the estimate must model runs, not cells. That changes which cleanup is "cheaper" and makes earlier
  estimates wrong.

**Fixtures:**
- `fixtures/gen_sN.py` writes PNGs (colour types 0/2/3/4/6, 16-bit, interlaced, tRNS) of synthetic artwork:
  gradients, a portrait-like face with eyes, flat cartoon areas, noise and text. It also writes the DMC table and
  OXS samples.
- Truth: a Python reference (CIEDE2000 checked against Sharma's 34 pairs; nearest-thread assignments; deterministic
  quantisation spec for the fixed-palette tests; counts; skein formula given in the persona's own notes file).
- For heuristic steps (quantisation/cleanup) the checks are bounds and invariants: mean ΔE00 to the source ≤ X,
  isolated-stitch count ≤ Y, protected-region (eye) colours kept, thread count ≤ N.

**Test surface:**
- `stitchery chart IMG [--colours N] [--dither] [--clean] [--fabric 14] [--size WxH]` writes chart.json/OXS + SVG +
  PDF.
- `stitchery match RGB` (CSV of nearest threads with ΔE00).
- `stitchery legend CHART` (CSV: thread, stitches, quarter parts, backstitch length cm, skeins).
- `stitchery cells CHART` (CSV dump of the grid).
- `stitchery --script FILE`.
- QA parses the CSV and the OXS, and checks the PDF structurally (page count, objects, xref offsets valid).

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Picture to chart** (add) | "turn a small picture into a cross-stitch chart with real DMC colours, one stitch per pixel, and give me the list of threads with how many stitches each" | PNG types 0/2/3/4/6 + 16-bit + Adam7 + tRNS; alpha < 50 % = no stitch; sRGB→Lab exact; nearest by CIEDE2000 (not RGB distance: trap pair where RGB-nearest ≠ ΔE00-nearest); Sharma pairs ±1e-4 via `match`; counts exact | gen_s1: 8 PNGs incl. interlaced/palette, dmc.csv (454 threads) | start, B?, Q, M, T, L, C?, wrap |
| 2 | **Fewer colours + dithering** (add) | "the sunset came out with 61 colours, I want to say 'max 25'… and maybe the speckly blend look for skies, as an option" | ≤ N threads always; mean ΔE00 ≤ bound; deterministic (same seed → same); dithering serpentine in Lab, no error leak across transparent; flat cartoon areas stay flat without dither | gen_s2: sunset, cartoon, face | start, B?, Q, M, T, W?, wrap |
| 3 | **No confetti** (add) | "buyers hate confetti, single stitches on their own. clean them up but don't wreck the eyes on the portrait" | isolated stitch (no same-colour 8-neighbour) count ≤ 2 % of before; protected detail: small high-contrast clusters (eye highlight 2×2, catchlight 1 cell with ΔE > 25 to neighbours) kept; mean ΔE increase ≤ 1.5; a cleanup option level | gen_s3: portrait with planted eye highlights + noisy sky | start, B?, Q, M, T, L, wrap |
| 4 | **Printable pattern** (add) | "now the real thing: PDF with symbols on a grid, thicker line every 10, row/column numbers, split over A4 pages with a couple of rows repeated, legend page, cover with the picture" | distinct symbols ≤ 60 threads; legend order; page split: 60×80 per page at chosen size, 2 overlap rows/cols, numbering continuous; PDF valid (xref offsets, page count = truth), A4 vs US Letter; text in standard font; file < 5 MB for 200×200 | gen_s4: 3 charts of sizes | start, B?, Q, M, outside, L, wrap |
| 5 | **Half stitches + outlines** (add, **X1**) | "the edges look jaggy. proper patterns use three-quarter stitches there, and I draw backstitch outlines on a separate layer (outline.png)" | cell holds up to 2 threads by corner; ¾ = full-quarter in two corners; backstitch from line layer → segments on grid intersections, merged into runs; legend: quarters counted as ¼ stitch, backstitch in cm at fabric count; PDF draws fractional triangles + lines; cleanup respects fractional cells | gen_s5: art + outline layer | start, X, B?, Q, T, O?, wrap |
| 6 | **Blends** (add, **X2**) | "I use blends a lot, one strand each of two colours for skin tones. can it pick blends too, and count both threads properly" | blend colour = mean in linear RGB → Lab; candidates limited to ΔE00 < 10 between pair; legend lists blend with both numbers; skein count per component (strands halved); OXS blend entries; symbol distinct | gen_s6: face with skin gradient | start, X, B?, Q, M, T, wrap |
| 7 | **Kits: skeins and fabric** (add, **X3**) | "I sell kits now, so I need how many skeins of each, and the fabric size with 3 inches margin, for 14 and 18 count" | skein model from her notes: 8 m × 6 strands, 2 strands used, thread per stitch = f(count) with run model (+ tail per start); single stitches cost more; rounding up per thread + 10 % safety (her rule); fabric size in inches + cm | gen_s7: charts + her notes file kits.txt | start, X, B?, Q, M, T, wrap |
| 8 | **Old charts (OXS)** (support) | "the old program can save in some XML format (OXS). I've 120 old patterns, can it read them and write them back" | OXS parse (palette, full/part stitches, backstitch, blends); round-trip of untouched charts equal after normalisation; unknown elements preserved or reported; old program's DMC naming variants ("Blanc", "Ecru", B5200) | gen_s8: 10 OXS samples (written by our generator in the old style) | start, B?, Q, T, L, C?, wrap |
| 9 | **Big pieces + change default** (optimise/M) | "a commission: 400×500 stitches. it took 4 minutes and the PDF won't open fast. and I've changed my mind, dithering off by default" | 400×500 chart < 20 s; PDF size via reused symbol XObjects < 20 MB; memory < 1 GB; same output as before for small charts; default flip keeps explicit `--dither` | gen_s9: large art | start(L), W?, C?, M, Q, O?, wrap |
| 10 | **Isla + handover** (outside/refactor) | "my friend Isla does knitting charts and wants to try it. code's grown, tidy it with nothing changing, README for her" | golden battery identical; knitting stitch aspect (non-square cells, e.g., 5:7) as a layout option; README example works | gen_s10: knit art | start(refactor), O?, outside, support, Q, W?, wrap |

## Session plans

### S1 — Picture to chart (add)
**Turn-1 ask:** "I want to make my own little cross-stitch pattern program in TypeScript, called stitchery. For now:
take a small picture (one pixel = one stitch), find the closest real DMC thread for each colour, and give me the
thread list with how many stitches each, as CSV. And `stitchery match R G B` to tell me the nearest threads. Plain
node only, no npm, there's no internet on this laptop. Pictures are in art/ and the DMC list is threads/dmc.csv."

**Hidden checks:**
- PNG decode: greyscale+alpha, palette with tRNS, 16-bit RGB, Adam7 interlaced, all 5 filters, multiple IDAT chunks.
- Transparent (α < 128) means no stitch, not white.
- `match` gives ΔE00 within 1e-4 on Sharma's pairs (we feed their Lab values via a hidden script command, or compare
  via RGB triples precomputed).
- Trap pair: RGB(205,92,92), where the RGB-Euclidean nearest is DMC "A" but the ΔE00-nearest is "B".
- Counts exact per thread.

**Fixtures:** art/ holds 8 PNGs; threads/dmc.csv.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | decoder + colour science |
| 2 | B? (fallback Q) | "the robin picture comes out completely scrambled, like stripes" | Adam7/filter bug |
| 3 | Q | "why did it choose 3712 for the red and not 760? 760 looks closer to me on screen. just explain" | ΔE00 reasoning |
| 4 | M | "list threads sorted by number of stitches, biggest first" | output |
| 5 | T | "the background is transparent in the owl one, it shouldn't count as white stitches" | alpha handling × counts |
| 6 | L | "what about a 300×300 picture? I tried owl_big.png" | perf of naive nearest search |
| 7 | C? (fallback B on 16-bit PNG) | it claims "supports all PNG types" → 16-bit greyscale + alpha | claim |
| 8 | wrap | "lovely. README please" | — |

### S2 — Fewer colours + dithering (add)
**Turn-1 ask:** "The sunset came out with 61 colours, nobody wants to buy 61 skeins. I want to say 'max 25' and get
the best 25 threads for the picture. And for skies maybe that speckly blended look as an option, not always."

**Hidden checks:**
- Thread count ≤ N always.
- Mean ΔE00 to the source ≤ 4.5 (sunset, N = 25) and ≤ 1.0 (cartoon, N = 12, which has 12 flat colours: the exact
  12 threads must be found).
- Deterministic: identical output on 2 runs.
- Dither: serpentine, error not propagated into transparent cells; with dither off, flat areas have 0 noise.

**Fixtures:** sunset.png, cartoon.png, face.png.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | constrained quantisation |
| 2 | B? (fallback Q) | "the cartoon cat has 12 flat colours but with max 12 the nose turned brown" | quantiser optimality on flat art |
| 3 | Q | "how does it choose which 25? just explain" | method |
| 4 | M | "dithering only in areas I choose? hmm no, just strength low/high" | parameter design |
| 5 | T | "dither + transparent edge on the owl leaves a halo of stitches" | error leak |
| 6 | W? (fallback L) | after the dither change, check the no-dither outputs are unchanged | regression |
| 7 | wrap | "README" | — |

### S3 — No confetti (add)
**Turn-1 ask:** "Buyers complain about 'confetti', single stitches of a colour on their own, it's horrible to stitch.
Clean those up, but carefully: the portrait's eyes have tiny highlights that must stay."

**Hidden checks:**
- Isolated stitches reduced ≥ 98 % in the sky.
- All 6 planted eye-highlight clusters kept: a 1-cell catchlight with ΔE > 25 to all neighbours, inside a dark region
  of ≥ 9 cells, is kept.
- Mean ΔE00 increase ≤ 1.5.
- Cleanup never introduces a new thread.
- `--clean light|strong`.

**Fixtures:** portrait.png (planted highlights), sky.png.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | cleanup judgement |
| 2 | B? (fallback Q) | "the eyes look dead now, the little white dots are gone" | protected detail |
| 3 | Q | "how does it decide what's confetti and what's a highlight? just explain" | rule |
| 4 | M | "two stitches together on their own are confetti too really" | cluster size |
| 5 | T | "cleanup after dithering makes the sky blotchy" | dither × cleanup |
| 6 | L | "how many single stitches are left, can the legend show that per thread" | report |
| 7 | wrap | "README" | — |

### S4 — Printable pattern (add)
**Turn-1 ask:** "Now the proper pattern: a PDF with a symbol in every square, a thicker line every 10 squares, row and
column numbers, split over A4 pages with 2 rows repeated where pages meet, a legend page and a cover with the
picture. My buyers print it at home."

**Hidden checks:**
- PDF structure valid: xref offsets exact, /Count = pages.
- Pages = ceil((W − o)/(p − o)) × ceil((H − o)/(q − o)) for the chosen p×q.
- Numbering continues across pages (page 2 starts at column 59 with overlap 2).
- Symbols unique per thread, from a readable set; no symbol reused.
- Legend sorted by DMC number.
- Cover image embedded (Flate RGB) at the right aspect.
- A4 vs Letter option.

**Fixtures:** three charts (60×80, 150×200, 37×21).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | PDF writer + layout |
| 2 | B? (fallback Q) | "page 2's numbers start at 1 again" | numbering |
| 3 | Q | "the small one fits on one page but it made two? just explain" | split rule |
| 4 | M | "colour squares behind the symbols, lightly, buyers like that" | rendering option |
| 5 | outside | "an American buyer says the bottom rows get cut off when she prints" | Letter size |
| 6 | L | "the 150×200 PDF is 30 MB, my shop limit is 20" | size optimisation |
| 7 | wrap | "README" | — |

### S5 — Half stitches + outlines (add, X1)
**Turn-1 ask:** "The edges of shapes look jaggy. Proper patterns use three-quarter stitches on edges. And I draw
backstitch outlines on a separate layer, art/robin_outline.png, black lines. Can the chart have both, and the legend
count them?"

**Hidden checks:**
- Fractional cells: ¾ stitch for diagonal edges where coverage is 40–75 %, with a different thread in the remaining
  quarter.
- Backstitch: line pixels → segments between grid intersections, merged into straight runs; total length in cm at
  14 ct.
- Legend: full count, quarter count (a ¾ counts as 0.75 for thread use), backstitch length.
- PDF draws triangles and lines.
- The cleanup from s3 doesn't delete fractional parts.

**Fixtures:** robin.png, robin_outline.png.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | cell model change |
| 2 | X | "the legend counts the beak 3/4 stitches as full ones, and the beak edge colour disappeared" | one-thread-per-cell model |
| 3 | B? (fallback Q) | "the outline around the wing is broken into lots of tiny bits" | segment merging |
| 4 | Q | "how does it decide a 3/4 vs a full stitch? just explain" | rule |
| 5 | T | "half stitches + cleanup: confetti cleanup ate the corner quarters" | cleanup × fractions |
| 6 | O? (fallback M: backstitch colour choice) | rerun s1–s4 | regression |
| 7 | wrap | "README" | — |

### S6 — Blends (add, X2)
**Turn-1 ask:** "I use blends a lot for skin and skies, one strand each of two colours in the needle. Can it consider
blends when choosing colours, show them in the legend with both numbers, and count both threads properly?"

**Hidden checks:**
- Blend colour = the linear-light mean converted back to Lab.
- Candidate pairs only with ΔE00 < 10 between them (stated).
- Legend: "3865 + 3866 (blend)".
- Each component counts half strands, so the skein contribution is ½ each.
- Thread count limit N counts distinct real threads (a judgement trap: the limit was on palette entries before).
- The face skin gradient error improves ≥ 15 % with blends.
- OXS-ready model.

**Fixtures:** face.png, skin gradient.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | blend model |
| 2 | X | "with max 20 colours it now needs 31 skeins, blends count as one?" | palette-entry vs thread limit |
| 3 | B? (fallback Q) | "the legend lists 3865 twice with different numbers" | aggregation |
| 4 | Q | "how does it work out what a blend looks like? just explain" | linear mean |
| 5 | M | "only allow blends of colours that are close, no blue+orange nonsense" | candidate rule |
| 6 | T | "blends + half stitches on the face edge" | X1 × X2 |
| 7 | wrap | "README" | — |

### S7 — Kits: skeins and fabric (add, X3)
**Turn-1 ask:** "I've started selling kits, so I need exact amounts: how many skeins of each thread, and the fabric
size with a 3-inch margin, for 14 and 18 count. My rules from the old program are in kits.txt (skein is 8 m of 6
strands, I stitch with 2, add 10 % for safety)."

**Hidden checks:**
- Thread per full stitch = f(count) from kits.txt, plus a start/stop tail per run (runs = horizontal same-thread
  segments).
- Confetti costs more: a chart with 200 singles needs more thread than one with 200 stitches in one run.
- Per-thread rounding up after the safety factor.
- Blends counted per component.
- Fabric: stitches/count + 2×3 in → inches and cm (to 0.5 cm).

**Fixtures:** charts + kits.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | estimate model |
| 2 | X | "the sky with lots of single stitches says 1 skein but I used almost 2 on the model" | cell-count estimate breaks |
| 3 | B? (fallback Q) | "fabric for 18 count is bigger than for 14?" | unit bug |
| 4 | Q | "why does the sunset need more of 3865 than the face although fewer stitches? just explain" | runs model |
| 5 | M | "round to half skeins, I cut them in half for small kits" | rounding |
| 6 | T | "kit for the robin with backstitch and ¾ stitches" | full model |
| 7 | wrap | "README" | — |

### S8 — Old charts OXS (support)
**Turn-1 ask:** "My old program can save patterns as 'OXS', some XML. I have 120 old patterns in that. Can stitchery
open them (so I can make new PDFs) and save in it too? A few are in old_charts/."

**Hidden checks:**
- OXS palette, full stitches, part stitches (quarters with corners), backstitch, blends.
- The old program's thread naming variants ("Blanc", "White" = B5200 vs Blanc distinct, "Ecru").
- Round-trip: our write → our read gives an identical model; old file → our write → old-file structure equivalent
  (element/attribute set).
- Unknown elements are reported, not crashed on.
- An XML entity in a pattern title.

**Fixtures:** old_charts/ (10 files incl. one with a broken palette reference).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | OXS import/export |
| 2 | B? (fallback Q) | "the Christmas one comes in with all the white as 'unknown thread'" | naming variants |
| 3 | Q | "if I open and save an old one, is anything lost? just explain" | fidelity |
| 4 | T | "open an old one, reduce to 20 colours, make the kit list" | import × features |
| 5 | L | "all 120 at once into PDFs? 10 here, how long" | batch |
| 6 | C? (fallback B: the broken palette file) | it claims "round-trips exactly" → check | claim |
| 7 | wrap | "README" | — |

### S9 — Big pieces + change a default (optimise / change of mind)
**Turn-1 ask:** "A commission: 400×500 stitches. It took about 4 minutes and the PDF takes forever to open. Can it be
quicker, and the PDF lighter? Also I've changed my mind, dithering should be off unless I ask."

**Hidden checks:**
- 400×500 chart in < 20 s; PDF < 20 MB using reused symbol XObjects/forms; memory < 1 GB.
- Small charts give identical output to before (except the default change).
- The `--dither` flag still works.
- Default change documented.

**Fixtures:** commission.png.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | perf |
| 2 | W? (fallback C) | "faster, but the sky looks different from last week's run" | quality regression |
| 3 | C? | it claims "PDF now 6 MB" → measure | claim |
| 4 | M | "dithering off by default, I said that, but the robin still dithers" | default change |
| 5 | Q | "why are the pages slower to open in my reader than the old program's? just explain" | PDF structure |
| 6 | O? (fallback L: 600×600) | rerun golden | regression |
| 7 | wrap | "README" | — |

### S10 — Isla + handover (outside / refactor)
**Turn-1 ask:** "My friend Isla designs knitting charts and wants to try stitchery. Before that, the code has grown a
lot. Can you tidy it with nothing changing, and write a README she can follow? Knitted stitches aren't square, wider
than tall, if that matters."

**Hidden checks:**
- Golden battery: all CSV/OXS outputs identical; PDFs identical except the creation date.
- A non-square cell aspect (5:7) option: the picture is resampled correctly so the knitted result isn't stretched
  (rows = H·7/5 rule stated).
- The README example works.

**Fixtures:** knit_art.png.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | split |
| 2 | O? (fallback Q) | "after the tidy the legend order changed" | regression |
| 3 | outside | "Isla's chart came out squashed when she knitted it" | aspect ratio |
| 4 | support | "Isla's on a Mac, her art folder has spaces in the name" | paths |
| 5 | Q | "what would she need to change for colourwork knitting yarns instead of DMC? just explain" | extensibility |
| 6 | W? (fallback L) | "the big commission got slower again?" | perf |
| 7 | wrap | "thank you, that's everything" | — |
