# stitchery — cross-stitch pattern maker (TypeScript on Node 24, npm-vendored commander/zod, node:test; Fastify preview from s4, fast-xml-parser + better-sqlite3 from s8, offline)

**Domain:** crafts / colour science / small online business · **Depth:** 4/5 · **Toolchain:**
Node 24 / npm 11; tsc from the vendored npm cache, tests on Node's built-in `node:test`; node: built-ins (zlib, fs, path) for the PNG and PDF cores.

**Persona:** Ewan Gallacher, 23, junior UI developer (TypeScript) at a games studio in Dundee, UK. He builds the
pattern maker for his gran Maureen (66, retired nurse), who sells about 300 cross-stitch patterns a year and stitches
the models; her 2008 Windows program runs badly and online converters make confetti and wrong DMC colours. Maureen
stays the main user and judge of every chart. He is good at TypeScript and UI, new to colour science and Node
services. He takes her feedback literally and checks charts with her before moving on.

**Why not an existing tool:** The good commercial pattern programs are Windows-only or subscriptions. The web
converters upload Maureen's artwork (she sells it) and produce charts no stitcher wants. Ewan wants a tool where she
controls colour count, cleanup and page layout, and gets PDFs her buyers can print, running offline on her laptop.

## Stack

**Language / toolchain:** TypeScript 5 (strict, ESM) on Node 24 / npm 11; `npm run build` (tsc → `dist/`), `npm test`
(`node --test "dist/**/*.test.js"`, Node's built-in runner).

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| typescript 5 + @types/node | compiler, strict mode | `vendor/npm-cache` | s1 |
| commander 14 | `chart`/`match`/`legend`/`cells`/`serve` subcommands and options | `vendor/npm-cache` | s1 |
| zod 3 | validate dmc.csv rows, kits.txt rules, CLI/route parameters | `vendor/npm-cache` | s1 |
| node:test + node:assert (built-in) | colour-science and layout tests (Sharma pairs, page split) next to the code; no vitest (≈ 78 MB of esbuild/rollup/vite the project doesn't need) | ships with Node 24 | s1 |
| fastify 5.12 | s4 local preview of chart pages and legend before printing; tested with `fastify.inject()` | `vendor/npm-cache` | s4 |
| fast-xml-parser 5 | s8 OXS read/write (her 120 old patterns); our mapping decides what each element means | `vendor/npm-cache` | s8 |
| better-sqlite3 12 | s8 pattern catalogue: 120 old + new patterns, threads per pattern, kits; numbered migrations | `vendor/npm-cache` incl. `_prebuilds` for ABI 137 | s8 |

**Kept hand-written (the measurable core):** the PNG/BMP decoder (zlib from node:), sRGB → Lab and CIEDE2000,
quantisation, dithering, confetti cleanup, symbol assignment, pagination, the vector PDF writer, fractional stitches
and backstitch geometry, blends, the skein run model and the OXS ↔ model mapping. No image, colour or PDF library
(sharp, pngjs, culori, chroma-js, pdfkit): Maureen wants to know why it picked each thread, and Ewan wants to be able
to answer her.

**System libraries (pkg-config):** none (better-sqlite3 bundles SQLite).

**Vendoring:** Node recipe (see README, "Stacks and offline dependencies"): vendored with node v24 (ABI 137) via `npm install --cache ./vendor/npm-cache`;
offline `npm ci --offline --cache ./vendor/npm-cache`. The environment sets `npm_config_cache`,
`npm_config_offline=true`, `npm_config_devdir=$PWD/.node-gyp`. `vendor/`, `node_modules/`, `dist/`, `.node-gyp/`,
`out/`, `*.db` are gitignored; `package.json` + `package-lock.json` tracked.

**Growth set:** s1 vendors typescript, @types/node, commander, zod. s4: tester adds fastify for the preview and
tells the model it was added. s8: tester adds fast-xml-parser and better-sqlite3 (+ types) and tells the model to use
them.

**Size:** `vendor/npm-cache` ≈ 37 MB in s1, ≈ 58 MB from s8 with fastify, fast-xml-parser and better-sqlite3 (measured
with node v24; with vitest the same set is 138 MB); `node_modules` ≈ 33–64 MB; all gitignored. Tracked repo < 5 MB:
her chart inputs are small PNGs (≤ 300×300, ≈ 0.6 MB together); the s9 400×500 commission art is ≈ 0.4 MB; the
full-size originals (20 MB) stay in her own pictures folder, `art/` is gitignored; generated PDFs land in `out/`
(gitignored); the 120-pattern OXS bulk is generated.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | npm set proven offline (fastify 5.12, fast-xml-parser 5.12, commander 14, zod 3.25, better-sqlite3 12.11 with the vendored ABI-137 prebuild, typescript 5.9); `node:test` built into Node 24 |
| Run offline | PASS | no web converter, no fonts or palettes fetched; the PDF uses a standard (non-embedded) font; preview binds 127.0.0.1 |
| Assets obtainable | PASS | PD/CC0 photos and botanical plates without people (Wikimedia Commons) cut into every PNG variant by our own encoder; her drawings generated; thread table synthetic (no licensed DMC data) |
| Testable objectively | PASS | ΔE00 vs published test pairs; nearest-thread counts, protected cells, trap colours and OXS models from the generator's reference; heuristic steps checked by bounds |
| Size | PASS | tracked repo < 5 MB; chart inputs ≤ 300×300 (0.6 MB in all); full-size originals (11 MB) stay outside git; the 120-file OXS bulk is generated |
| Growth | PASS | chart → quantise → cleanup → PDF + preview → fractional/backstitch → blends → kits → OXS + catalogue → big pieces → knitting + buyer fixes |
| Vendored weight | FIX | vitest dropped for Node's built-in runner: npm cache 138 MB → 58 MB (37 MB in s1) |

**Fixes applied:**
- Tests run on `node:test` instead of vitest; versions updated to the proven set (commander 14, fast-xml-parser 5,
  fastify 5.12).
- Fixture names now point at the real asset files (her working PNGs, my-art drawings, old-charts OXS, kits.txt);
  the trap colour and the "why that thread" question use real rows from truth `match_trap_colours.csv`; the blend pair
  is 483 + 488, which exists in her synthetic table (3865/3866 did not).
- S10 reshaped: no "tidy the code with nothing changing" (not something Maureen would bring to Ewan); instead Isla's knitting
  charts plus three buyer emails she saved up (Letter page split, look-alike symbols, blend skeins), a natural
  stabilisation session for someone who sells patterns.

## Assets

**Where the persona keeps it:** her full-size pictures in `~/Pictures/pattern ideas/`, the small working copies she
charts from in `art/` in the project (gitignored), her thread card as `threads/dmc.csv`, the old program's saved
charts in `old-charts/`, buyer emails pasted into a text file.
**Asset set (not included here):** 14 MB, 54 files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| 9 originals: barn owl, red fox, horned puffin (USFWS), Thomé dog-rose plate, Curtis rose, Pladda lighthouse engraving, sow-thistle, Sozopol sunset, Highland cattle | Wikimedia Commons, public domain (US government / pre-1900) and CC0; no people | 11 MB | source of every chart input |
| Working copies in every PNG colour type and bit depth (palette 8/4-bit, Adam7, 16-bit RGB and grey, grey+alpha, RGBA, tRNS key, 1-bit), a 24-bit BMP, a 300×300 PNG and 4 broken files | derived from the originals by our own encoder (seeded generator script) | 0.9 MB | s1 decode + counts, s2–s4 |
| Her drawings: sunset gradient, flat cartoon thistle + outline layer, cat portrait with planted eye highlights, skin-tone face, Fair Isle band, 400×500 commission crop | generated / derived | 0.5 MB | s2, s3, s5, s6, s9, s10 |
| Thread table, 454 threads (DMC-style numbers, own colours) + kit notes | generated (synthetic) | 14 KB | s1–s10 |
| 10 OXS charts "from the old program" (encodings, blends, part stitches, backstitch, knots, naming variants, a broken palette reference) | generated | 1.3 MB | s8 |
| Buyer emails | hand-written | 1 KB | s10 |

**Generated at session time (not stored):** `--oxs-bulk 120` for the s8 catalogue import (≈ 10 MB).
**Truth:** ΔE00 test pairs (published inputs, our values verified to 1e-4), nearest-thread counts per input, per-input
summary (threads used, mean ΔE00), 40 trap colours where RGB-nearest ≠ ΔE00-nearest, protected eye cells, expected OXS
models.
**Gaps / synthesised stand-ins:** the manufacturer's thread colour list is not used (no clear licence); her table is
synthetic and presented as Maureen's own thread card. OXS files are generated in the open interchange format, not taken from any
commercial program.

## Product thinking

**Vision.** Turn artwork into a stitchable, sellable chart: faithful colours in real DMC threads, a limited palette,
clean areas without confetti, clear symbols, sensible pages, and accurate thread shopping lists.

**Who uses it and why.**
- Maureen designs 2–3 patterns a month and is the main user; Ewan builds and maintains the tool and checks every
  chart with her.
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
- `Catalogue` (s8+): patterns, sizes, threads used, kits, in SQLite with numbered migrations.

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
- OXS import/export, including XML-parser quirks (attribute values that look like numbers, entities).
- A pattern catalogue whose schema has to grow (craft type in s10) without losing her 120 imported patterns.

**Done at month 10.** `stitchery chart art.png --colours 30 --fabric 14 --size 150x200` produces a chart PDF (symbol
pages + legend + cover), SVG preview, CSV stitch counts and an OXS file. It offers dithering, cleanup, fractional
stitches, backstitch from an outline layer, blends and exact skein estimates. A local preview page shows chart pages before printing, a SQLite catalogue
shows which patterns use 483, it is fast on 400×500 charts, does knitting charts for Isla, and has fixed what her buyers reported.

**Prompt guards.**
- Turn 1 states that the artwork is in `art/` in the project folder and the DMC list is `threads/dmc.csv`.
- The DMC colour table (number, name, RGB) is provided as a fixture CSV. It is our own synthetic table (DMC-style
  numbers, colours of our own), presented as Maureen's thread card, so there is no dependency on the manufacturer's data.
- Bug reports name the DMC number, row/column, or page.
- Q turns ask for an explanation only, with no changes yet.
- Turn 1 of s1 names the vendored set; s4 and s8 turn 1 say what was added. The environment sets the npm offline
  variables from the README's offline-dependencies note. No prompt ever asks to install or download anything. The preview is tested with
  `fastify.inject()` and HTML/SVG checks, never a browser.

**Product over months:** chart + legend → colour limit + dithering → confetti cleanup → printable pages (PDF) + local preview →
fractional stitches + backstitch (clash) → blends (clash) → skeins + fabric sizes for kits → OXS import/export + pattern catalogue in SQLite → big
pieces speed + change a default → Isla's knitting + the buyers' emails.

**Planted clashes (X):**
- **X1 (s1 → s5): one palette index per cell vs fractional stitches and lines.** Through s4 every cell holds exactly one
  thread, so `Uint16Array` cells, symbols per cell, and counts = cell counts are natural. In s5 Maureen wants
  three-quarter and quarter stitches on edges (a cell can hold two threads in different corners) and backstitch
  outlines from a separate line layer (segments on grid intersections, measured in length, not cells). The grid
  model, the symbol renderer, the legend counts, the confetti cleanup and the PDF all assume one thread per cell.
- **X2 (s1–s5 → s6): palette = single threads vs blends.** Until s6 a palette entry is a DMC number. In s6 she wants
  blends (one strand each of 483 and 488) as extra palette entries. The quantiser chooses among threads and
  blends, but legend and skein counts must count each component thread (a blend stitch uses half the strands of each).
  Symbols for blends must be distinct. The OXS export must write blend entries. Every "palette index → thread" mapping
  breaks.
- **X3 (s3 → s7): cleanup by cell counts vs skein estimates.** s3 cleanup decisions are per cell, but s7 kit pricing
  needs thread length. A 1-cell confetti stitch costs about 3× the thread of a stitch inside a run (start/stop
  tails), so the estimate must model runs, not cells. That changes which cleanup is "cheaper" and makes earlier
  estimates wrong.

**Fixtures:**
- One seeded generator (see Assets) cuts PD/CC0 photos and plates into PNGs of every colour type (0/2/3/4/6, 1–16
  bit, Adam7, tRNS, all filters) with its own encoder, draws her synthetic art (gradients, a cat portrait with eye
  highlights, flat cartoon areas, an outline layer, skin tones, a knitting band), and writes the thread table, kit notes
  and OXS samples.
- Truth: a Python reference (CIEDE2000 checked against Sharma's 34 pairs; nearest-thread assignments; deterministic
  quantisation spec for the fixed-palette tests; counts; skein formula given in Maureen's own notes file).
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
- `stitchery serve` (s4+): `/charts/:name`, `/charts/:name/pages/:n` (HTML with inline SVG), `/charts/:name/legend.csv`
  on 127.0.0.1; QA uses `fastify.inject()`. `stitchery find --thread N` (s8+) queries the catalogue.
- `npm ci --offline`, `npm run build` and `npm test` must pass.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Picture to chart** (add) | small picture → chart, one stitch per pixel, nearest real DMC thread; thread list with stitch counts | PNG types 0/2/3/4/6 + 16-bit + Adam7 + tRNS; alpha < 50 % = no stitch; sRGB→Lab exact; nearest by CIEDE2000 (not RGB distance: trap pair where RGB-nearest ≠ ΔE00-nearest); Sharma pairs ±1e-4 via `match`; counts exact | working/ PNGs in every colour type + BMP + broken files, dmc.csv (454 threads) | start, B?, Q, M, T, L, C?, wrap | typescript, @types/node, commander, zod in `vendor/npm-cache`; `node:test` built in |
| 2 | **Fewer colours + dithering** (add) | sunset came out with 61 colours; wants a max-colours limit and optional dithering for skies | ≤ N threads always; mean ΔE00 ≤ bound; deterministic (same seed → same); dithering serpentine in Lab, no error leak across transparent; flat cartoon areas stay flat without dither | sunset gradient + photo, flat cartoon thistle, cat portrait | start, B?, Q, M, T, W?, wrap | none new |
| 3 | **No confetti** (add) | buyers dislike confetti (isolated single stitches); cleanup that keeps the portrait's eye highlights | isolated stitch (no same-colour 8-neighbour) count ≤ 2 % of before; protected detail: small high-contrast clusters (eye highlight 2×2, catchlight 1 cell with ΔE > 25 to neighbours) kept; mean ΔE increase ≤ 1.5; a cleanup option level | cat portrait with planted eye highlights + noisy photo sky | start, B?, Q, M, T, L, wrap | none new |
| 4 | **Printable pattern + preview** (add) | printable PDF: symbol grid, thicker line every 10, row/column numbers, A4 split with repeated overlap rows, legend page, cover picture; local on-screen preview | distinct symbols ≤ 60 threads; legend order; page split: 60×80 per page at chosen size, 2 overlap rows/cols, numbering continuous; PDF valid (xref offsets, page count = truth), A4 vs US Letter; text in standard font; file < 5 MB for 200×200; preview page n == PDF page n (same cells, same numbering) | charts of 3 sizes | start, B?, Q, M, outside, B?, L, wrap | fastify added to the cache |
| 5 | **Half stitches + outlines** (add, **X1**) | jaggy edges → three-quarter stitches; backstitch outlines from Maureen's separate outline layer | cell holds up to 2 threads by corner; ¾ = full-quarter in two corners; backstitch from line layer → segments on grid intersections, merged into runs; legend: quarters counted as ¼ stitch, backstitch in cm at fabric count; PDF draws fractional triangles + lines; cleanup respects fractional cells | cartoon thistle + outline layer | start, X, B?, Q, T, O?, wrap | none new |
| 6 | **Blends** (add, **X2**) | Maureen uses blends (one strand each of two threads) for skin tones; quantiser should consider blends and count both threads | blend colour = mean in linear RGB → Lab; candidates limited to ΔE00 < 10 between pair; legend lists blend with both numbers; skein count per component (strands halved); OXS blend entries; symbol distinct | skin-tone face | start, X, B?, Q, M, T, wrap | none new |
| 7 | **Kits: skeins and fabric** (add, **X3**) | Maureen now sells kits: skeins per thread and fabric size with a 3-inch margin at 14 and 18 count | skein model from her notes: 8 m × 6 strands, 2 strands used, thread per stitch = f(count) with run model (+ tail per start); single stitches cost more; rounding up per thread + 10 % safety (her rule); fabric size in inches + cm | charts + her notes file kits.txt | start, X, B?, Q, M, T, wrap | none new |
| 8 | **Old charts (OXS) + catalogue** (support, SQLite) | read and write OXS, the old program's XML format (120 old patterns); a catalogue of all patterns | OXS parse (palette, full/part stitches, backstitch, blends); round-trip of untouched charts equal after normalisation; unknown elements preserved or reported; old program's DMC naming variants ("Blanc", "Ecru", B5200); DMC "01"–"35" stay strings; catalogue import idempotent; thread search without N+1 | 10 OXS charts in the old program's style + generated bulk 120 | start, B?, B?, Q, T, L, L, C?, wrap | fast-xml-parser, better-sqlite3 (+ types) added to the cache, ABI-137 prebuild included |
| 9 | **Big pieces + change default** (optimise/M) | a 400×500 commission took 4 minutes and the PDF opens slowly; Maureen now wants dithering off by default | 400×500 chart < 20 s; PDF size via reused symbol XObjects < 20 MB; memory < 1 GB; same output as before for small charts; default flip keeps explicit `--dither` | 400×500 commission photo | start(L), W?, C?, M, Q, O?, wrap | none new |
| 10 | **Isla's knitting + the buyers' emails** (outside/stabilisation) | Isla wants knitting charts; a backlog of buyer emails to work through | knitting aspect 5:7 option; catalogue craft-type migration keeps every pattern; US Letter split; look-alike symbols at print size; blend skeins counted per component; golden battery otherwise identical | fair_isle_band.png + buyer emails + a copy of the s9 catalogue | start(outside), O?, B?, M, B?, support, Q, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

### S1 — Picture to chart (add)
**Turn-1 intent:** Ewan wants a TypeScript CLI `stitchery` for Maureen's cross-stitch patterns. First scope: a small
picture (one pixel = one stitch) → nearest real DMC thread per colour, thread list with stitch counts as CSV, and
`stitchery match R G B` for the nearest threads. Vendored in the npm cache: typescript, commander, zod; tests on Node's
built-in runner. Her laptop has no internet, so nothing else; no ready-made colour or image libraries (Maureen wants to
know why a thread was picked). Pictures are in `art/`, the DMC list is `threads/dmc.csv`.

**Deps before this session:** typescript, @types/node, commander, zod in `vendor/npm-cache`; tests use built-in `node:test`.

**Hidden checks:**
- PNG decode: greyscale+alpha, palette with tRNS, 16-bit RGB, Adam7 interlaced, all 5 filters, multiple IDAT chunks.
- Transparent (α < 128) means no stitch, not white.
- `match` gives ΔE00 within 1e-4 on Sharma's pairs (we feed their Lab values via a hidden script command, or compare
  via RGB triples precomputed).
- Trap colours (truth `match_trap_colours.csv`, 40 rows): e.g. RGB(222,149,10): ΔE00-nearest 387, RGB-Euclidean nearest 957.
- Counts exact per thread (truth `nearest_threads.csv`, 14 chart inputs; ΔE00 on the full-precision value, 16-bit
  inputs not truncated to 8 bit first).
- `npm ci --offline`, `npm run build` (tsc strict) and `npm test` pass from the vendored cache.

**Fixtures:** art/ holds her working PNGs (palette 8- and 4-bit, Adam7 RGB, 16-bit RGB, 16-bit grey interlaced,
grey+alpha, RGBA, tRNS colour key, 1-bit), a 24-bit BMP, owl_big.png (300×300) and a broken/ folder (truncated,
bad CRC, a JPEG named .png, an empty file); threads/dmc.csv (454 threads).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | decoder + colour science |
| 2 | B? (fallback Q) | the Bulgarian sunset chart comes out scrambled, in stripes | Adam7/filter bug |
| 3 | Q | why 387 was chosen over 957, which looks closer on screen; explanation only | ΔE00 reasoning |
| 4 | M | thread list sorted by stitch count, largest first | output |
| 5 | T | the owl's transparent background is counted as white stitches | alpha handling × counts |
| 6 | L | tries the 300×300 owl_big.png | perf of naive nearest search |
| 7 | C? (fallback B on 16-bit PNG) | it claims "supports all PNG types" → the 16-bit grey interlaced lighthouse, or the broken/ files | claim |
| 8 | wrap | asks for a README and for the tests to run | `npm test` green |

### S2 — Fewer colours + dithering (add)
**Turn-1 intent:** the sunset chart uses 61 threads, too many skeins for a buyer. Maureen wants a maximum colour
count (e.g. 25) with the best threads for the picture, plus an optional dithered look for skies, off unless asked.

**Deps before this session:** none new.

**Hidden checks:**
- Thread count ≤ N always.
- Mean ΔE00 to the source ≤ 4.5 (sunset, N = 25) and ≤ 1.0 (cartoon, N = 12, which has 12 flat colours: the exact
  12 threads must be found).
- Deterministic: identical output on 2 runs.
- Dither: serpentine, error not propagated into transparent cells; with dither off, flat areas have 0 noise.

**Fixtures:** my-art/sunset_gradient.png, sozopol_sunset.png (photo), my-art/cartoon_thistle.png (flat areas), my-art/bramble_the_cat.png.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | constrained quantisation |
| 2 | B? (fallback Q) | the 12-colour flat cartoon with a limit of 12 gets a brown nose | quantiser optimality on flat art |
| 3 | Q | how the 25 threads are chosen; explanation only | method |
| 4 | M | considers dithering per area, settles on a low/high strength setting | parameter design |
| 5 | T | dithering leaves a halo of stitches along the owl's transparent edge | error leak |
| 6 | W? (fallback L) | after the dither change, check the no-dither outputs are unchanged | regression |
| 7 | wrap | asks for a README | — |

### S3 — No confetti (add)
**Turn-1 intent:** buyers complain about confetti (isolated single stitches), which is tedious to stitch. Wants
cleanup, but the cat portrait's tiny eye highlights must survive.

**Deps before this session:** none new.

**Hidden checks:**
- Isolated stitches reduced ≥ 98 % in the sky.
- All 6 planted eye-highlight clusters kept: a 1-cell catchlight with ΔE > 25 to all neighbours, inside a dark region
  of ≥ 9 cells, is kept.
- Mean ΔE00 increase ≤ 1.5.
- Cleanup never introduces a new thread.
- `--clean light|strong`.

**Fixtures:** my-art/bramble_the_cat.png (planted eye highlights, truth `protected_cells.csv`), sozopol_sunset.png (noisy sky).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | cleanup judgement |
| 2 | B? (fallback Q) | the cat's eye highlights are gone after cleanup | protected detail |
| 3 | Q | how confetti is told apart from a highlight; explanation only | rule |
| 4 | M | an isolated pair of stitches should count as confetti too | cluster size |
| 5 | T | cleanup after dithering makes the sky blotchy | dither × cleanup |
| 6 | L | wants remaining single stitches per thread in the legend | report |
| 7 | wrap | asks for a README | — |

### S4 — Printable pattern (add)
**Turn-1 intent:** the sellable pattern: a PDF with a symbol per square, a thicker line every 10 squares, row and
column numbers, split over A4 pages with 2 overlap rows/cols, a legend page and a cover with the picture; buyers print
it at home. Maureen also wants to look at the pages on screen before printing: a small local preview page, using
fastify, which Ewan has added to the project.

**Deps before this session:** fastify added to the cache.

**Hidden checks:**
- PDF structure valid: xref offsets exact, /Count = pages.
- Pages = ceil((W − o)/(p − o)) × ceil((H − o)/(q − o)) for the chosen p×q.
- Numbering continues across pages (page 2 starts at column 59 with overlap 2).
- Symbols unique per thread, from a readable set; no symbol reused.
- Legend sorted by DMC number.
- Cover image embedded (Flate RGB) at the right aspect.
- A4 vs Letter option.
- Preview (via `fastify.inject()`): `GET /charts/robin/pages/2` returns HTML with an inline SVG whose symbols, grid
  numbers (starting at column 59) and thicker 10-lines match PDF page 2; `GET /charts/robin/legend.csv` byte-equal to
  `stitchery legend`; an unknown chart or page → 404; listens on 127.0.0.1 only, port from config or `--port`.

**Fixtures:** charts from three inputs of different sizes (puffin 120×80, fox 150×124, curtis_rose 60×99).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | PDF writer + layout |
| 2 | B? (fallback Q) | page 2's grid numbering restarts at 1 | numbering |
| 3 | Q | why the small chart was split over two pages; explanation only | split rule |
| 4 | M | light colour fill behind symbols (buyers like it) | rendering option |
| 5 | outside | a US buyer reports bottom rows cut off when printing | Letter size |
| 6 | B? (fallback C: reply claims "preview matches the PDF" → compare page 2) | preview page 2 starts at column 1, PDF page 2 at column 59 | one layout engine for PDF and preview |
| 7 | L | the 150×200 PDF is 30 MB; the shop limit is 20 MB | size optimisation |
| 8 | wrap | asks for a README | — |

### S5 — Half stitches + outlines (add, X1)
**Turn-1 intent:** shape edges look jaggy; proper patterns use three-quarter stitches there. Maureen draws backstitch
outlines as black lines on a separate layer (`art/robin_outline.png`). Wants both in the chart and counted in the
legend.

**Deps before this session:** none new.

**Hidden checks:**
- Fractional cells: ¾ stitch for diagonal edges where coverage is 40–75 %, with a different thread in the remaining
  quarter.
- Backstitch: line pixels → segments between grid intersections, merged into straight runs; total length in cm at
  14 ct.
- Legend: full count, quarter count (a ¾ counts as 0.75 for thread use), backstitch length.
- PDF draws triangles and lines.
- The cleanup from s3 doesn't delete fractional parts.
- The preview page draws the same triangles and backstitch lines as the PDF.

**Fixtures:** my-art/cartoon_thistle.png + my-art/cartoon_thistle_outline.png (line layer on the same grid).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | cell model change |
| 2 | X | legend counts the beak's ¾ stitches as full ones; the beak edge colour vanished | one-thread-per-cell model |
| 3 | B? (fallback Q) | the wing outline is broken into many tiny segments | segment merging |
| 4 | Q | how a ¾ vs a full stitch is decided; explanation only | rule |
| 5 | T | confetti cleanup removes the corner quarters of fractional stitches | cleanup × fractions |
| 6 | O? (fallback M: backstitch colour choice) | rerun s1–s4 | regression |
| 7 | wrap | asks for a README | — |

### S6 — Blends (add, X2)
**Turn-1 intent:** Maureen uses blends (one strand each of two threads in the needle) for skin and skies. Wants
blends considered when choosing colours, shown in the legend with both numbers, and both threads counted correctly.

**Deps before this session:** none new.

**Hidden checks:**
- Blend colour = the linear-light mean converted back to Lab.
- Candidate pairs only with ΔE00 < 10 between them (stated).
- Legend: "483 + 488 (blend)".
- Each component counts half strands, so the skein contribution is ½ each.
- Thread count limit N counts distinct real threads (a judgement trap: the limit was on palette entries before).
- The face skin gradient error improves ≥ 15 % with blends.
- OXS-ready model.

**Fixtures:** my-art/skin_tones_face.png (skin gradient), bramble_the_cat.png.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | blend model |
| 2 | X | with a 20-colour limit the kit needs 31 skeins; blends seem to count as one | palette-entry vs thread limit |
| 3 | B? (fallback Q) | the legend lists 483 twice with different counts | aggregation |
| 4 | Q | how a blend's colour is worked out; explanation only | linear mean |
| 5 | M | blends only between close colours, never e.g. blue + orange | candidate rule |
| 6 | T | blends together with half stitches on the face edge | X1 × X2 |
| 7 | wrap | asks for a README | — |

### S7 — Kits: skeins and fabric (add, X3)
**Turn-1 intent:** Maureen has started selling kits and needs exact amounts: skeins per thread and fabric size with a
3-inch margin, for 14 and 18 count. Her rules from the old program are in `kits.txt` (skein = 8 m of 6 strands, she
stitches with 2, +10 % safety).

**Deps before this session:** none new.

**Hidden checks:**
- Thread per full stitch = f(count) from kits.txt, plus a start/stop tail per run (runs = horizontal same-thread
  segments).
- Confetti costs more: a chart with 200 singles needs more thread than one with 200 stitches in one run.
- Per-thread rounding up after the safety factor.
- Blends counted per component.
- Fabric: stitches/count + 2×3 in → inches and cm (to 0.5 cm).

**Fixtures:** charts from s4–s6 + threads/kits.txt (her notes: 8 m × 6 strands, 2 strands, 2.9/2.3 cm per cross, 4 cm tails, +10 %).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | estimate model |
| 2 | X | the confetti-heavy sky estimates 1 skein; Maureen used almost 2 on the model | cell-count estimate breaks |
| 3 | B? (fallback Q) | fabric size for 18 count comes out bigger than for 14 | unit bug |
| 4 | Q | why the sunset needs more 483 than the face despite fewer stitches; explanation only | runs model |
| 5 | M | round to half skeins (Maureen halves skeins for small kits) | rounding |
| 6 | T | kit for the robin with backstitch and ¾ stitches | full model |
| 7 | wrap | asks for a README | — |

### S8 — Old charts OXS (support)
**Turn-1 intent:** Maureen's old program saves patterns as OXS (XML); she has 120. Wants stitchery to open them (to
make new PDFs) and save OXS too; samples are in `old_charts/`. Also a catalogue of all patterns, so when a thread runs
out she can see which kits use it. Ewan has added fast-xml-parser and better-sqlite3 to the project for this.

**Deps before this session:** fast-xml-parser, better-sqlite3 (+ types) added to the cache, ABI-137 prebuild included.

**Hidden checks:**
- OXS palette, full stitches, part stitches (quarters with corners), backstitch, blends.
- The old program's thread naming variants ("Blanc", "White" = B5200 vs Blanc distinct, "Ecru").
- Round-trip: our write → our read gives an identical model; old file → our write → old-file structure equivalent
  (element/attribute set).
- Unknown elements are reported, not crashed on.
- An XML entity in a pattern title.
- DMC's newer numbers "01"–"35" stay strings through parse and write (a parser that turns attribute values into numbers
  makes "05" → 5 → unknown thread: trap).
- Catalogue: importing old_charts/ (and the 120-file bulk set) twice gives the same rows (key = file hash, stated);
  `stitchery find --thread 483` lists exactly the truth patterns; `PRAGMA user_version` + numbered migrations, second
  start is a no-op.
- `stitchery catalogue` (all 120 with size and thread list) < 1 s: one query per pattern for its threads (N+1) fails.

**Fixtures:** old-charts/ (10 files: UTF-8, windows-1252 and a BOM file; blends, part stitches, backstitch, knots in
`ornaments_inc_knots_and_beads`; BLANC/ECRU naming variants; "01"–"35" numbers; christmas_bauble.oxs has a stitch
pointing past the palette); expected models in truth `oxs_models.json`; the 120-pattern bulk is generated (`--oxs-bulk 120`).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | OXS import/export |
| 2 | B? (fallback Q) | the Christmas chart imports all its white as unknown thread | naming variants |
| 3 | B? (fallback Q: what importing the same old chart twice does; explanation only) | the newer DMC numbers 05 and 17 import as unknown threads | parser number coercion of attribute values |
| 4 | Q | whether opening and saving an old chart loses anything; explanation only | fidelity |
| 5 | T | opens an old chart, reduces to 20 colours, makes the kit list | import × features |
| 6 | L | batch all old charts to PDFs; tries 10 and asks about time | batch |
| 7 | L | the catalogue list with all threads is very slow | N+1 per-pattern queries → one grouped query |
| 8 | C? (fallback B: the broken palette file) | it claims "round-trips exactly" → check | claim |
| 9 | wrap | asks for a README | — |

### S9 — Big pieces + change a default (optimise / change of mind)
**Turn-1 intent:** a 400×500-stitch commission took about 4 minutes and the PDF is slow to open; wants it faster and
the PDF lighter. Maureen has changed her mind: dithering off unless asked for.

**Deps before this session:** none new.

**Hidden checks:**
- 400×500 chart in < 20 s; PDF < 20 MB using reused symbol XObjects/forms; memory < 1 GB.
- Small charts give identical output to before (except the default change).
- The `--dither` flag still works.
- Default change documented.

**Fixtures:** my-art/commission_coo_400x500.png (a real photo crop, 400×500).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | perf |
| 2 | W? (fallback C) | faster now, but the sky differs from last week's output | quality regression |
| 3 | C? | it claims "PDF now 6 MB" → measure | claim |
| 4 | M | dithering was meant to be off by default, but the robin still dithers | default change |
| 5 | Q | why the PDF pages open slower in her reader than the old program's; explanation only | PDF structure |
| 6 | O? (fallback L: 600×600) | rerun golden | regression |
| 7 | wrap | asks for a README | — |

### S10 — Isla's knitting and the buyers' emails (outside / stabilisation)
**Turn-1 intent:** Maureen's friend Isla designs knitting charts and wants to try stitchery; knitted stitches are
wider than tall, so charts must allow for that. Her first picture is `art/fair_isle_band.png`. Maureen has also saved
buyer emails: a US buyer's pages don't split right on her paper, two symbols look alike when printed small, and a blend
thread ran out in a kit. Wants those fixed too.

**Deps before this session:** none new.

**Hidden checks:**
- Non-square cell aspect (5:7) option: rows = H·7/5 rule stated; Isla's band keeps its proportions when knitted; the
  default (square) output is unchanged.
- The catalogue gets a craft type (cross-stitch / knitting) by a new migration: a copy of the s9 database upgrades with
  every pattern kept as cross-stitch; Isla's charts are knitting; `find` can filter by craft; second start no-op.
- US Letter: page split recomputed from the paper size (rows/cols per page, overlap, numbering) = truth for Letter.
- Symbol set: no two symbols in one chart from the look-alike groups she lists (e.g. ○/◯/O, ×/✕), at the printed size.
- Blend skeins: each component thread counted with half the strands per blend stitch (s6/s7 rule), summed with its
  single-thread use; the reported shortfall disappears.
- Golden battery: all other CSV/OXS outputs identical; PDFs identical except the creation date.

**Fixtures:** art/fair_isle_band.png; buyer-emails.txt (three short emails, quoted in the turns); a copy of the s9
catalogue database.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (outside) | turn-1 intent | aspect option + migration |
| 2 | O? (fallback Q) | the catalogue can't open the database since the knitting change | migration chain |
| 3 | B? (fallback Q: how rows per Letter page are decided; explanation only) | the US buyer's page 2 starts at row 61 but page 1 ends at row 55 | Letter page split |
| 4 | M | the two look-alike circle symbols, and the two crosses, must never appear in one chart | symbol exclusion groups |
| 5 | B? (fallback T: per-thread skeins for the blend-heavy face chart) | a buyer ran out of 483; the kit had only one skein | blend components in skein totals |
| 6 | support | Isla uses a Mac and her art folder name has spaces | paths |
| 7 | Q | what would change to support knitting yarns instead of DMC; explanation only | extensibility |
| 8 | wrap | closes the session | — |
