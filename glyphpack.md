# glyphpack — bitmap/SDF font atlas generator for a custom game engine (C++17, std only, CMake, offline)

**Domain:** games / fonts / graphics · **Depth:** 5/5

**Persona:** Lucía Ferreira, 31, solo indie developer in Montevideo. She is making a narrative pixel-art game with her
own small C++ engine. Her UI text comes from BMFont-style atlases she builds with an old Windows tool under Wine,
which crashes on some fonts and has no SDF. Later she needs Japanese (a publisher deal) and crisp pixel fonts at
integer scales. She's a capable programmer but wants to spend her time on the game: she reports what she sees in the
game ("the j's tail is cut off", "the kerning between T and o is huge") and pastes numbers from the .fnt.

**Why not an existing tool:** BMFont is Windows-only and closed. msdfgen does SDF but not packing/BMFont output the way
her engine reads it. FreeType-based tools need libraries she can't add to her minimal build. She wants one dependency-free
tool in her repo that builds atlases deterministically in CI, so atlas diffs are reviewable.

## Product thinking

**Vision.** A deterministic font-to-atlas compiler: reads TrueType/OpenType, rasterises exactly, packs tightly, and
writes BMFont-compatible output plus SDF variants. The same input always gives byte-identical PNG + .fnt, so it can
live in a build pipeline.

**Who uses it and why.** Lucía runs it whenever text or fonts change, and her CI runs it on every commit. In month 10 her
contract artist Bruno uses it to add a display font.

**Core domain model.**
- `Font`: the parsed tables (head, hhea, hmtx, maxp, cmap, loca/glyf or CFF, kern/GPOS).
- `Outline`: contours of segments; quadratic in s1, a generalised curve type after X1.
- `Glyph`: codepoint(s) → gid, advance, bearings, outline.
- `Raster`: a coverage bitmap, AA or binary.
- `AtlasPage`: the packed rects.
- `CharsetSpec`: ranges, plus a text-file scan of the game's strings.
- `AtlasJob`: font(s), size, padding, extrude, mode (AA/pixel/SDF), output formats.
- Outputs: PNG (own encoder with stored + fixed-Huffman deflate, deterministic) and .fnt text/XML/binary.

**What makes it grow.** Kerning, composite accents for Spanish/Portuguese, packing efficiency, SDF for scalable UI,
pixel fonts, an OTF display font, Japanese, fallback fonts, CI speed, and a contract artist.

**Hard technical cores.**
- TrueType parsing: cmap formats 4 and 12 (and 6); loca short/long; glyf with flags, repeat counts and implied
  on-curve points; composite glyphs with transforms (ARGS_ARE_XY_VALUES, scaled, USE_MY_METRICS).
- An exact-area anti-aliased rasteriser (signed-area accumulation, non-zero winding) and pixel-centre sampling for
  pixel fonts.
- Kerning: the kern format 0 table, and GPOS PairPos formats 1 and 2 with class defs and lookup extension.
- Packing: maxrects/skyline with deterministic tie-breaks, padding, extrusion, power-of-two sizes.
- SDF via exact distance to quadratic/cubic segments with sign from winding.
- CFF Type 2 charstrings: hints skipped, subrs/gsubrs with bias, flex, hintmask byte counts, CID-keyed fonts with
  FDSelect.
- Multi-page atlases for 3,000+ CJK glyphs.
- Fallback chains, speed.

**Done at month 10.** `glyphpack build job.txt` emits deterministic atlases (AA, pixel, SDF) with kerning, from
TTF/OTF/CFF, Latin + Japanese across pages with fallback fonts, plus a preview renderer that lays out a string exactly
as the engine would. CI checks the output hashes, and there is a README for Bruno.

**Prompt guards.**
- Turn 1 says the fonts and game text are in assets/ in the project folder.
- Fonts used: DejaVu Sans/Mono and Noto Sans JP subsets (OFL/free) copied into assets/ before sessions, plus our
  synthetic test fonts.
- Bug reports quote the .fnt line or glyph name.
- Q turns end with "just explain, don't change anything yet".

**Product over months:** ASCII atlas + metrics → kerning + composites (accents) → packing quality → SDF → pixel fonts
(clash) → OTF/CFF display font (clash) → Japanese multi-page (clash) → fallback fonts + preview → CI speed + remove a
format → Bruno + refactor + handover.

**Planted clashes (X):**
- **X1 (s1 → s6): quadratic-only outlines vs cubic CFF.** Every font up to s5 is TrueType, so the natural `Outline` is
  a list of on/off quadratic points straight from glyf. The rasteriser and SDF distance code then work on quadratics
  only (closed-form nearest point on a quadratic). In s6 Lucía's display font is an OTF with CFF (cubic Béziers,
  subroutines, hintmasks). Approximating cubics by quadratics silently shifts SDF edges and breaks her exact-coverage
  truth. The outline type, rasteriser, SDF distance and bounding boxes all need a curve abstraction.
- **X2 (s1–s6 → s7): one page vs multi-page glyph sets.** With ≤ 300 Latin glyphs, a single 512×512 page with `page=0`
  hard-coded and the whole charset rasterised up front is natural. Japanese brings ~3,000 glyphs (JIS level 1 + kana +
  the game's kanji), needing multiple pages, page ids in .fnt, a per-page memory budget, charset discovery from the
  game's text files, and a deterministic page assignment that doesn't reshuffle every page when one string changes
  (stable diffs in CI).
- **X3 (s1 → s5): AA coverage vs a pixel-exact grid.** The s1 rasteriser computes exact-area coverage for AA. In s5 she
  wants a pixel font at 8/16 px rendered crisp with no AA: a binary decision per pixel centre (with a dropout rule),
  plus metrics snapped to integers. Thresholding AA coverage at 50 % gives different pixels from centre sampling on
  diagonals and thin stems. Bearings/advances rounded vs truncated change the layout.

**Fixtures:**
- `fixtures/gen_sN.py` builds:
  - synthetic TTF/OTF test fonts with a local minimal font writer (glyf with every flag combination, composite glyphs
    with scaled transforms, a cmap 12 with supplementary-plane codepoints, kern + GPOS class pairs, a CFF font with
    subrs, flex and hintmask, and a CID-keyed CFF);
  - text files of game strings.
- Truth: a Python reference parser/rasteriser (exact area via polygonised curves at 1/256 px subdivision, tolerance
  ±2/255 per pixel), metrics read independently, kerning pairs, and the packing validity rules (no overlap, padding
  respected).
- Real fonts (DejaVu, Noto Sans JP subset) are copied into assets/ for realism; truth for them is metrics only, plus
  rasters with tolerance.

**Test surface:**
- `glyphpack build JOB.txt` writes PNG pages and .fnt.
- `glyphpack metrics FONT --chars RANGE` (CSV: gid, cp, adv, lsb, bbox).
- `glyphpack kern FONT` (CSV pairs).
- `glyphpack raster FONT CHAR SIZE --mode aa|pixel|sdf` (PGM).
- `glyphpack preview JOB "text"` (PNG + a CSV of pen positions).
- QA decodes PNGs itself, checks rect overlap/padding, compares rasters to the reference, and hashes the outputs for
  determinism.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **First atlas** (add) | "make me a BMFont-style atlas from a TTF for ASCII at 32 px, PNG + .fnt my engine reads, and a metrics CSV" | cmap 4 segments incl. idRangeOffset glyphs; loca long + short; glyf flags (repeat, x/y short same/positive), implied on-curve midpoints; contour start off-curve; empty glyph (space) advance only; yoffset relative to line base; exact-area AA ±2/255; deterministic bytes over 2 runs | gen_s1: test1.ttf (synthetic), DejaVuSans.ttf, job file | start, B?, Q, M, L, T, C?, wrap |
| 2 | **Spanish + kerning** (add) | "game is in Spanish too: á é ñ ¿ ¡… accents look glued on, and AV/To kerning is missing" | composite glyphs with ARGS_ARE_XY_VALUES + WE_HAVE_A_SCALE + offsets in font units; USE_MY_METRICS; kern fmt 0; GPOS PairPos fmt 1 + fmt 2 class pairs, extension lookup type 9; GPOS preferred over kern (stated); kerning scaled + rounded per size | gen_s2: test2.ttf (composites, GPOS), DejaVu Latin-1 | start, B?, Q, T, M, C?, wrap |
| 3 | **Tight packing** (optimise) | "atlas is mostly empty space, and bilinear filtering bleeds neighbours into each other" | packing efficiency ≥ 80 % on 400 glyphs at 32 px into POT; padding p and extrude e honoured (QA checks gaps); no overlaps; rotation off (engine can't rotate); stable order ties; page size choice minimal POT | gen_s3: 3 jobs incl. very wide glyph (em dash), tiny glyphs | start, B?, Q, M, L, W?, wrap |
| 4 | **SDF for UI** (add) | "UI needs to scale, I want signed distance field atlases, spread 8 px" | SDF values vs reference ±1/255 at spread 8: exact distance to quadratic (not polyline), sign from non-zero winding (overlapping contours in DejaVu 'Å' composite), padding ≥ spread; inside/outside at contour joins; tiny features | gen_s4: test4.ttf (overlapping contours, sharp corners) | start, B?, Q, T, M, L, wrap |
| 5 | **Pixel font** (add, **X3**) | "the pixel font at 8 and 16 px has to be crisp, no grey pixels, exactly like the designer drew it" | centre-sample rule; dropout control for 1-px stems; integer metrics (advance rounding stated); pixel font made of square contours at units-per-em 1024 / 8 px grid → exact bitmap equality; AA path unchanged | gen_s5: pixelfont.ttf (designed on grid), expected bitmaps | start, X, B?, Q, M, O?, wrap |
| 6 | **Display font (OTF)** (support, **X1**) | "artist bought a fancy display font, it's .otf and the tool says unsupported" | CFF INDEX parse, Type 2 charstrings: rmoveto/rlineto/rrcurveto/hhcurveto/vvcurveto/hvcurveto/vhcurveto variants, callsubr/callgsubr with bias (107/1131/32768), hintmask bytes from stem count incl. implicit vstem, flex, endchar seac-like; width in first stack arg; CID-keyed FDSelect; AA ±2/255 and SDF ±1/255 vs reference cubic | gen_s6: test6.otf (subrs, flex, hintmask, CID variant), real OFL OTF | start, X, B?, Q, T, C?, wrap |
| 7 | **Japanese** (add, **X2**) | "publisher wants Japanese. my strings are in assets/text/ja/*.txt, only build the glyphs we use, multiple pages are fine" | charset from text (UTF-8, BOM, ignore markup tags `{name}`); cmap 12 / supplementary; ~2,800 glyphs across pages ≤ 1024²; .fnt `page id=` lines; adding one string changes ≤ 1 page (stable assignment); memory < 300 MB; time budget | gen_s7: Noto Sans JP subset + text files + one changed string variant | start, X, B?, Q, M, L, wrap |
| 8 | **Fallback + preview** (add) | "the Latin font has no kanji and the JP font has ugly Latin. use mine for Latin and the JP one only for the rest. and show me a preview of a line like the engine would draw it" | fallback order per codepoint; metrics normalised to the primary line height (baseline alignment across fonts); preview pen positions = engine rule (advance + kerning only within same font); missing glyph → .notdef from primary + report | gen_s8: two fonts + strings with mixed scripts | start, B?, Q, T, M, wrap |
| 9 | **CI speed + remove** (optimise/remove) | "CI builds all 14 atlases on every commit and it takes 3 minutes. also drop the binary .fnt, engine reads text now" | full set < 20 s on a 4-core machine; parallel per job, deterministic bytes; cache by input hash; removal message for `format binary` in old job files | gen_s9: 14 job files | start(L), W?, C?, remove, Q, O?, wrap |
| 10 | **Bruno + handover** (outside/refactor) | "Bruno, a contract artist, will add fonts himself. raster.cpp is huge, split things up, nothing should change. README he can follow" | golden battery hashes identical; -Wall -Wextra clean; job-file errors with line:col; README example output byte-identical | — | start(refactor), O?, W?, outside, Q, support, wrap |

## Session plans

### S1 — First atlas (add)
**Turn-1 ask:** "I want to build a small font atlas tool in C++, called glyphpack, for my game engine. For now: read a
TTF, rasterise the printable ASCII characters at a size I pick (32 px), pack them into one PNG and write a BMFont-style
.fnt text file my engine already reads. Also `glyphpack metrics FONT` printing advance and bearings per character as
CSV, so I can compare. No libraries, no internet on this machine. Fonts are in assets/fonts/."

**Hidden checks:**
- test1.ttf:
  - cmap 4 with one segment using idRangeOffset (codepoints 0x41–0x5A mapped through glyphIdArray), the others delta;
  - loca long format;
  - glyf flags: repeat count, X_SHORT with/without positive, Y same-as-previous;
  - a contour starting with an off-curve point;
  - two consecutive off-curve points (implied midpoint).
- DejaVu: loca short.
- Space has no rect but has an advance.
- .fnt: `xoffset`/`yoffset` relative to the line top (BMFont convention, `base=` line), `xadvance` rounded (rule
  stated).
- Raster within ±2/255 of the reference on 95 glyphs.
- Byte-identical PNG/.fnt across 2 runs.

**Fixtures:** assets/fonts/{test1.ttf, DejaVuSans.ttf}, assets/jobs/s1.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | parser + rasteriser + output |
| 2 | B? (fallback Q) | "in the test font the letters A–Z are all the same box glyph, lowercase is fine" | cmap idRangeOffset |
| 3 | Q | "how does it decide the yoffset in the fnt? mine sits 3 px too low in game. just explain" | baseline convention |
| 4 | M | "actually I'd like 1 px of space between glyphs, they touch" | padding (pre-s3) |
| 5 | L | "what about 128 px for the title screen?" | big sizes, page fit |
| 6 | T | "metrics CSV vs what's in the fnt — the advances don't match for 'm'" | rounding consistency |
| 7 | C? (fallback B on a contour that starts off-curve, the 'Q' tail) | it claims "bit-identical every run" → hash twice | claim |
| 8 | wrap | "good, README on the job file" | — |

### S2 — Spanish + kerning (add)
**Turn-1 ask:** "The game is also in Spanish, so I need á é í ó ú ñ ü ¿ ¡ and the capitals. In the old tool the accents
looked glued on wrong. And kerning: 'AV' and 'To' look awful. Can the .fnt get kerning pairs, and `glyphpack kern
FONT` print them as CSV?"

**Hidden checks:**
- Composite glyphs with point offsets in font units; a scaled composite (0.8) for superscripts; USE_MY_METRICS on
  'Ñ'.
- GPOS PairPos format 2 with ClassDef format 2, a value format with XAdvance only; an extension lookup (type 9)
  wrapping a PairPos.
- DejaVu has both kern and GPOS: GPOS wins (stated).
- Pairs scaled to px and rounded, and pairs that round to 0 are omitted (stated).
- Kern CSV vs truth (1,140 pairs for the Latin-1 set).

**Fixtures:** test2.ttf, DejaVuSans.ttf, job_s2.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | composites + kerning |
| 2 | B? (fallback Q) | "the ñ tilde floats way above the n in the test font" | composite offset/scale |
| 3 | Q | "the font has two kerning tables? which one is it using? just explain" | kern vs GPOS |
| 4 | T | "kerning pairs only for characters in the atlas please, the fnt is huge" | filter by charset |
| 5 | M | "drop pairs smaller than 1 px, engine rounds anyway" | threshold |
| 6 | C? (fallback L: 4 sizes) | it claims "1,140 pairs" → compare against the counted unique pairs | claim |
| 7 | wrap | "README kerning bit" | — |

### S3 — Tight packing (optimise)
**Turn-1 ask:** "The atlases are mostly empty, a 1024 page with stuff in one corner. And with bilinear filtering the
edges of neighbouring glyphs bleed in. I want them packed tight, with padding and edge extrusion I can set, and the
smallest power-of-two page that fits."

**Hidden checks:**
- Occupancy ≥ 80 % for 400 glyphs at 32 px.
- Padding p = 2 and extrude e = 1 respected exactly (QA scans the gaps).
- Extruded pixels copy the edge.
- No overlaps; no rotation.
- Same input → same layout; a glyph-order change in the job doesn't change the layout (sorted by stated key).
- Page = minimal POT, with a non-square 1024×512 when allowed.

**Fixtures:** three jobs, including the em dash and 1-px glyphs.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (optimise) | turn-1 ask | packer |
| 2 | B? (fallback Q) | "with extrude 1 there's still a grey line under the 'g'" | extrusion/padding interplay |
| 3 | Q | "how does it decide the order glyphs go in? just explain" | heuristic |
| 4 | M | "allow 1024×512, my engine is fine with non-square" | page shape |
| 5 | L | "800 glyphs at 48 px, does it still fit and how long" | scaling |
| 6 | W? (fallback T: packing + kerning output unchanged) | packing improved but the metrics CSV changed? | side effect |
| 7 | wrap | "README" | — |

### S4 — SDF for UI (add)
**Turn-1 ask:** "The UI has to scale on different screens, so I'd like signed distance field atlases too, `mode sdf`
with a spread I can set (8 px). My shader expects 0.5 at the edge."

**Hidden checks:**
- Distance vs reference ±1/255 at spread 8.
- Exact distance to quadratic segments: a polyline approximation fails on the 'O' (error > 0.3 px).
- Sign by non-zero winding: overlapping contours in a test glyph and in DejaVu 'Å'.
- Padding auto ≥ spread.
- Glyph rect grows by the spread, and the .fnt offsets are adjusted.
- Corners don't produce sign flips (no speckles).

**Fixtures:** test4.ttf, job_s4.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | SDF |
| 2 | B? (fallback Q) | "the Å has a dark spot where the ring meets the A" | winding sign |
| 3 | Q | "is it exact distance or an approximation? just explain" | method |
| 4 | T | "SDF + kerning: in game the SDF text is spaced wider than the normal one" | offsets with spread |
| 5 | M | "spread 4 for small UI text, 8 for titles, in one job" | per-entry settings |
| 6 | L | "SDF at 64 px for 400 glyphs takes how long?" | perf |
| 7 | wrap | "README" | — |

### S5 — Pixel font (add, X3)
**Turn-1 ask:** "The dialogue font is a pixel font, designed on an 8-pixel grid. At 8 and 16 px it has to be exactly
what the designer drew: no grey pixels, no blurry stems. Add `mode pixel`."

**Hidden checks:**
- At 8 px, every glyph's bitmap equals the designer's grid (from the font's square contours) exactly; at 16 px, an
  exact 2× repeat.
- Centre sampling + dropout for 1-px diagonal stems.
- Integer advances/bearings (rounding of units·scale with .5 cases stated).
- At 12 px (non-integer scale) it warns.
- The AA mode output is unchanged (regression).

**Fixtures:** pixelfont.ttf and expected bitmaps.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | binary raster |
| 2 | X | "pixel mode still gives grey-ish edges on the diagonal in 'k' and the 'i' stem is 2 px wide" | AA threshold ≠ grid |
| 3 | B? (fallback Q) | "the dot of the 'j' disappears at 8 px" | dropout |
| 4 | Q | "why does 12 px look uneven? just explain" | non-integer scale |
| 5 | M | "warn at 12 px instead of refusing, I'll decide" | ergonomics |
| 6 | O? (fallback T: pixel + kerning) | rerun the s1–s4 AA/SDF battery | regression |
| 7 | wrap | "README" | — |

### S6 — Display font OTF (support, X1)
**Turn-1 ask:** "Bruno bought a display font for the titles and it's an .otf, the tool says unsupported. It should work
like the TTFs: atlas, SDF, kerning. assets/fonts/display.otf, plus your test one."

**Hidden checks:**
- CFF: header, Name/TopDICT/String/GlobalSubr INDEX, CharStrings offset, Private DICT + local subrs.
- Type 2 operators: all curve variants; callsubr bias 107 (< 1240 subrs) and 1131; hintmask byte length counting
  implicit vstems before it; flex/hflex; endchar; width parsing.
- CID-keyed font with FDArray/FDSelect format 3 (per-FD subrs).
- Raster ±2/255 vs the cubic reference.
- SDF ±1/255; a quadratic approximation of cubics is a fail at this tolerance on the "S".

**Fixtures:** test6.otf, test6_cid.otf, display.otf (OFL).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | CFF parser |
| 2 | X | "SDF titles look slightly lumpy on the S compared to the font in a text editor" | cubic→quad approximation |
| 3 | B? (fallback Q) | "some glyphs in test6 come out as garbage spikes" | subr bias / hintmask |
| 4 | Q | "does it treat the otf curves differently from ttf ones now? just explain" | abstraction |
| 5 | T | "kerning for the otf (it has GPOS)" | GPOS reuse |
| 6 | C? (fallback L: all three OTFs at 4 sizes) | it claims "CID fonts supported" → test6_cid | claim |
| 7 | wrap | "README" | — |

### S7 — Japanese (add, X2)
**Turn-1 ask:** "Big news, a publisher wants a Japanese version. My strings are in assets/text/ja/*.txt. Only build the
glyphs those strings actually use, plus kana. That will be a few thousand, so several pages is fine. And when a writer
changes one line, I don't want every page to change in git."

**Hidden checks:**
- Charset from the text: UTF-8 with a BOM in one file, `{player}` markup ignored, full-width punctuation included,
  CRLF.
- ~2,800 glyphs.
- Pages ≤ 1024², with `page id` lines in the .fnt and correct page= on each char.
- Adding one new kanji changes ≤ 1 page file (stable assignment rule, e.g. by codepoint blocks).
- RSS < 300 MB; time < 30 s.
- cmap 12 used when present.

**Fixtures:** NotoSansJP-subset.ttf, assets/text/ja/ (12 files) plus a changed variant (in the project before T5).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | multi-page + discovery |
| 2 | X | "it put 'page=0' on everything and the png is 4096 wide, my engine can't load that" | single-page assumption |
| 3 | B? (fallback Q) | "the 「 」 quote marks are missing" | charset discovery |
| 4 | Q | "how does it decide which page a glyph goes on? just explain" | assignment |
| 5 | M | "I changed one line in chapter2.txt (it's in the folder now) and 3 pages changed in git" | stability |
| 6 | L | "full JIS level 1 just in case, ~3,000 kanji — time and memory?" | scale |
| 7 | wrap | "README" | — |

### S8 — Fallback fonts + preview (add)
**Turn-1 ask:** "The Japanese font has ugly Latin letters and my Latin font has no kanji. Use my font for everything it
has, and the JP font only for the rest, in one atlas set. And a preview: render a line of text to a PNG exactly how my
engine would draw it, so I can check without starting the game."

**Hidden checks:**
- Per-codepoint fallback order; .notdef from the primary for missing glyphs, plus a report.
- The fallback font is not rescaled to match cap heights: it uses the same px size, aligned on the baseline, with the
  line height taken from the primary (stated).
- Kerning only within the same font.
- Preview pen positions CSV = advance + kerning per engine rule; its PNG matches compositing of the atlas rects.

**Fixtures:** both fonts, strings with mixed scripts.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | fallback + layout |
| 2 | B? (fallback Q) | "in mixed lines the kanji sit 4 px higher than the latin" | baseline normalisation |
| 3 | Q | "what happens with a character neither font has? just explain" | notdef |
| 4 | T | "preview the SDF version at 2x scale" | preview × SDF |
| 5 | M | "the preview should also wrap at 300 px like my dialogue boxes" | wrap rule (spaces vs CJK) |
| 6 | L | "preview all 3,000 strings to check none overflow, ok on time?" | batch preview |
| 7 | wrap | "README" | — |

### S9 — CI speed + remove (optimise / remove)
**Turn-1 ask:** "CI builds all 14 atlas jobs on every commit, it takes about 3 minutes. Can it be much faster? Also
drop the binary .fnt output, the engine reads the text one now."

**Hidden checks:**
- 14 jobs < 20 s on a 4-core machine.
- Parallel jobs give byte-identical outputs (determinism under threads).
- Cache by input hash, invalidated on a font or job change.
- `format binary` in an old job → a clear message, the job continues for other formats.

**Fixtures:** jobs/ with 14 files.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | perf |
| 2 | W? (fallback C) | "after the speedup two pngs differ between runs" | thread nondeterminism |
| 3 | C? | it claims "8× faster" → time it | claim |
| 4 | remove | "an old job still says format binary and now the whole CI fails" | removal compat |
| 5 | Q | "is the cache safe if I swap a font file with the same name? just explain" | invalidation |
| 6 | O? (fallback M: cache dir location) | rerun golden | regression |
| 7 | wrap | "README" | — |

### S10 — Bruno + handover (outside / refactor)
**Turn-1 ask:** "Bruno will add fonts himself from now on. raster.cpp and main.cpp are huge. Split things up sensibly,
nothing should change. And a README he can follow, he's an artist, not a programmer."

**Hidden checks:**
- Golden hashes for all jobs from s1–s9 identical.
- -Wall -Wextra clean.
- A job-file typo gives a `line:col` error with a hint.
- The README example produces the documented files.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | split |
| 2 | O? (fallback Q) | "after the cleanup the SDF 'Å' spot is back" | regression |
| 3 | W? (fallback L) | "CI time went up again" | perf |
| 4 | outside | "Bruno wrote 'size: 32' with a colon and got 'bad job file'. could it say what's wrong?" | error messages |
| 5 | support | "Bruno's on a mac, his job file paths have spaces" | paths |
| 6 | Q | "what should he never touch in the job file? just explain" | docs |
| 7 | wrap | "thanks, done" | — |
