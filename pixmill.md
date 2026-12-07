# pixmill — image derivative maker with hand-written codecs (C# / .NET 8, vendored Spectre.Console/xunit, SQLite job ledger from s7, ASP.NET Core tile preview from s8, offline)

**Domain:** media / archives · **Depth:** 5/5 · **Toolchain:** .NET 8

**Persona:** Ines, 58, semi-retired software engineer in Porto, Portugal, who wrote C# instrument-control and
spectroscopy software for a lab-equipment maker for twenty years. She volunteers two days a week at the local-history
society (Associação de História Local do Bonfim), which is digitising about 30,000 glass plates, prints, postcards and
a few newspapers into master TIFFs that need access JPEGs, thumbnails and later zoom tiles for the catalogue viewer a
students' group built. The society's Windows laptop is locked down by the parish IT person; her own Linux laptop has
.NET. Strong in C# and colour science, new to image codecs. She counts files and notices colour shifts before anyone
else.

**Why not an existing tool:** ImageMagick/vips can't be installed on the society machine, and the volunteers can't
drive them. Ines wants one tool with a recipe file the next volunteer can run, which:
- never touches the masters;
- keeps 16-bit and colour right;
- handles the scanner's odd TIFFs (LZW with predictor, 16-bit big-endian from the old Mac scanning station);
- runs on both her machine and the society's Windows laptop (the parish IT person did install the .NET 8 runtime
  there for the parish accounts program).

## Stack

**Language / toolchain:** C# 12 / .NET 8 SDK, one `pixmill` console project + one xunit test project in a `.sln`.
Tests via `dotnet test`.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| Spectre.Console + Spectre.Console.Cli 0.50 | typed subcommands (`info`, `convert`, `run`), readable errors, a progress bar for long batches | `vendor/nuget/*.nupkg` | s1 |
| xunit 2.9 + Microsoft.NET.Test.Sdk 17.12 | unit tests for codec pieces (Huffman, LZW, IDCT, filters) and golden-pixel tests | `vendor/nuget/` | s1 |
| Microsoft.Data.Sqlite 8.0 | s7 job ledger for 30k-file runs: done/failed per master+derivative, resume after a kill, WAL | `vendor/nuget/` (SQLitePCLRaw e_sqlite3 native included) | s7 |
| ASP.NET Core minimal API (shared framework) | s8 `pixmill serve`: local tile/DZI preview + JSON item list for the students' viewer | no package (Microsoft.AspNetCore.App 8.0) | s8 |
| Microsoft.AspNetCore.Mvc.Testing 8.0 | WebApplicationFactory tests of the tile server (no real browser) | `vendor/nuget/` | s8 |
| YamlDotNet 16 | s10 recipe file in YAML with line:column errors, replacing the ad-hoc s4-era recipe format | `vendor/nuget/` | s10 |

**Kept hand-written (the measurable core):** PNG/TIFF/JPEG decoders and encoders (incl. progressive JPEG, LZW,
PackBits), the Lanczos3 linear-light resampler, unsharp mask, ICC matrix/TRC conversion, strip streaming, the
DZI/IIIF pyramid and auto-crop/deskew. No ImageSharp, SkiaSharp, Magick.NET or System.Drawing: In s1 Ines rules
out picture libraries: she wants to know exactly what happens to the scans. PNG inflate/deflate may use the
BCL's `ZLibStream` (stated); everything the hidden checks measure is own code.

**System libraries (pkg-config):** none (e_sqlite3 ships inside the Microsoft.Data.Sqlite package).

**Vendoring:** .NET recipe (see README, "Stacks and offline dependencies"): every `.nupkg` (incl. transitive) flat in `vendor/nuget/`, `nuget.config`
with `<clear/>` + the vendor feed + `globalPackagesFolder=.nuget/packages`; restore/build with
`--disable-build-servers -p:UseSharedCompilation=false`. `vendor/`, `.nuget/`, `bin/`, `obj/` are gitignored;
`nuget.config` and the csproj PackageReference versions stay tracked (the pinned list).

**Growth set:** s1 vendors Spectre.Console(.Cli), xunit, test SDK. Later the tester drops extra `.nupkg` into the feed
before the session: s7 Microsoft.Data.Sqlite (she tells the model it was added, for tracking job state),
s8 Microsoft.AspNetCore.Mvc.Testing (the server itself needs no package), s10 YamlDotNet (she tells the model it was
added and the recipe may become YAML).

**Size:** `vendor/nuget` ≈ 32 MB in s1, ≈ 45 MB by s10 (gitignored); `.nuget/packages` ≈ 140 MB extracted
(gitignored). Tracked repo < 5 MB. `masters/` is gitignored (inputs, not source; ≤ 40 MB per session); the s7 huge
TIFF (1.3 GB) and the 6,000-file bulk set (0.85 GB) are generated on the machine at session time into `bulk/`
(gitignored) and never committed.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | .NET 8 flat nupkg feed known to work offline; Microsoft.Data.Sqlite + Microsoft.AspNetCore.Mvc.Testing + xunit known to work offline (no EF Core); Spectre.Console(.Cli) and YamlDotNet are plain managed packages; the Windows deliverable is a framework-dependent build (no RID-specific runtime packs to vendor) |
| Run offline | PASS | file in/file out; `serve` binds localhost and is tested with `WebApplicationFactory` + local HTTP; no browser |
| Assets obtainable | PASS | real public-domain archive scans (Emilio Biel's 1880s–1900s Porto/Douro photographs on Wikimedia Commons, no identifiable people) and the Kodak test set, plus generated masters in every container variant (own PNG/TIFF writer, 16-bit, ICC-tagged, EXIF orientations, broken files) |
| Testable objectively | PASS | exact pixels for PNG/TIFF (hashes), reference decodes with tolerance for JPEG, analytic patterns (checkerboard mean, zone plate, slanted edge), analytic AdobeRGB→sRGB patch values (cross-checked with LittleCMS), planted crop boxes/angles, DZI geometry |
| Size | FIX | huge scan scaled from 42000×31000×16-bit RGB (7.8 GB decoded) to 30000×22000 16-bit grey (1.32 GB file and decoded) with a 400 MB RSS budget; bulk run 6,000 files / 0.85 GB instead of 30,000; both generated at session time in about a minute |
| Growth | PASS | ten sessions following the society's real material: masters, phone JPEGs, quality, 16-bit colour, donations, the newspaper, tiles, flatbed crops, the next volunteer |
| Vendored weight | PASS | ≈ 45 MB nupkgs / ≈ 140 MB extracted by s10 (gitignored); no image libraries; self-contained/trimmed publish dropped, so no runtime packs |

**Fixes applied:**
- s7 scale: newspaper 30000×22000 16-bit greyscale uncompressed MM TIFF (1.32 GB), RSS budget < 400 MB (so the
  whole raster can't be held), < 4 min; bulk 6,000 small masters (~0.85 GB) at ≥ 15 files/s; both from session-time
  generators. "Done at month 10" memory claim adjusted.
- s10: a self-contained win-x64 publish and a trimmed linux publish need RID runtime/host/ILLink packs that are not
  part of the known offline set; replaced by a framework-dependent build that runs on the society laptop's installed
  .NET 8 runtime (stated in the persona), with Windows path/BOM/CRLF behaviour checked on Linux. The X4 trimming
  sub-trap is dropped; X4 stays the ad-hoc → YAML recipe migration.
- Session mix: s10's "tidy the code, nothing should change" removed; the session is support/outside (Abílio's
  machine, recipe, README). Golden battery stays as a regression check.
- Fixture counts aligned with the asset set (s5 13 masters; s6 CMYK only, no YCCK; s9 35 planted + 12 real album
  cards without truth).

## Assets

**Where the persona keeps it:** `masters/s1/` … `masters/s10/` next to the project (gitignored), copied from the
society's scan drive; `bulk/` for the s7 newspaper and bulk run (generated at session time, gitignored).
**Sample set:** 178 MB, 226 files + 10 truth files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| 21 archive scans: 12 album cards from Emilio Biel's 1885 "20 phot. de Porto et des environs" (BnF scans; the 8 cards with people left out), 8 Biel railway/bridge photographs, 1 Porto postcard | Wikimedia Commons, public domain (each file page checked; exact URLs listed with the asset set) | 20 MB | source material for s1/s4/s8/s9/s10 masters; s9 real-scan decoys |
| 12 Kodak test images without people (kodim01, 02, 03, 06, 07, 08, 13, 16, 21, 22, 23, 24) | Kodak lossless true-colour suite, released for unrestricted use | 7.5 MB | photo content for s2/s4/s6 |
| s1: 13 PNG + 9 TIFF (all PNG filters, Adam7, palette+tRNS, 16-bit, II/MM, LZW+predictor, PackBits, strips, ExtraSamples) | generated (a generator script, seed 1890; own PNG/TIFF writer) | 24 MB | s1 decode hashes, fit-inside sizes |
| s2: 18 JPEGs (444/422/420, 1001×667, DRI, q12/q100/custom tables, grey, truncated, EXIF 6/3) | generated | 2.9 MB | s2 decode vs reference |
| s3: 8 orientation JPEGs + lossless twins, colour chart, grey ramp | generated | 8.2 MB | s3 upright pixels, PSNR |
| s4: checkerboard, zone plate, slanted edge, 20 photos | generated | 40 MB | s4 gamma-correct mean, Lanczos RMSE |
| s5: 10 16-bit sepia plates (AdobeRGB-compatible ICC), sky gradient, colour chart, a ProPhoto-compatible plate | generated; ICC v2 built from published primaries | 23 MB | s5 patch values, banding |
| s6: 40 donated files (6 progressive, 3 CMYK, 1 SOF9 marker, big-endian EXIF, EXIF thumbnail, `.JPG`, PNG named `.jpeg`, zero-byte, `(1)` duplicate) | generated | 3.5 MB | s6 support/refusals |
| s8: 6 tile masters (1025×769 … 3000×2000, orientation 6/8) | generated from the scans | 15 MB | s8 DZI geometry |
| s9: 30 planted border/skew scans + 5 decoys + 12 real album-card scans | generated from the scans | 34 MB | s9 crop ±4 px, angle ±0.15° |
| s10: old recipe, Notepad YAML (BOM+CRLF), YAML with an error, NFD folder `Coleção Çerveira/Postais da Ribeira 1905` | generated | 2.8 MB | s10 recipes, Unicode paths |
| truth (info rows, decoded-pixel hashes, fit sizes, orientation, quality numbers, patch values, expectations, DZI tables, crop/deskew) | generator | 72 KB | hidden checks, never in the project |

**Generated at session time (not stored):** s7 newspaper by a generator script (30000×22000 16-bit grey, 64-row strips,
1.32 GB, ~1 min; a 3000×2200 copy for in-chat tests); s7 bulk by a generator script (6,000 jpg/png/tif in `lote_NNN/`,
0.85 GB, with an expected-sizes table QA-side).
**Truth:** pixel hashes and tables computed from the generated masters; JPEG decode checks against a reference
decoder with tolerance.
**Gaps / synthesised stand-ins:** the "arithmetic-coded" JPEG is a SOF9 marker over Huffman data (refusal is
checked, not decoding); no YCCK JPEG; ICC profiles are self-built matrix/TRC profiles compatible with Adobe RGB
(1998) / ProPhoto primaries; the 16-bit masters are derived from 8-bit public-domain JPEG scans (as a digitising shop
converting old files would), so fine tonal detail is synthetic.

## Product thinking

**Vision.** A small, dependable derivative factory. Masters go in, catalogue-ready derivatives come out (access JPEG,
thumbnail, web PNG, zoom tiles), with correct colour and orientation, predictable sizes, a manifest CSV, and no
surprises with odd files.

**Who uses it and why.** Ines runs batches weekly. A second volunteer (Sr. Abílio, 77) runs the recipe on the society
laptop. The students' catalogue viewer consumes the tiles and manifest.

**Core domain model.**
- `Raster`: width, height, channels, bit depth, colour space tag, pixel storage (later tiled/strip-backed).
- `Decoder` / `Encoder` per format: PNG, TIFF, JPEG.
- `Metadata`: EXIF orientation, ICC profile bytes, resolution, description; carried or stripped by rule.
- `Op` pipeline: orient → colour-convert → crop/deskew → resample → sharpen → encode.
- `Recipe`: named derivatives with sizes, formats and quality.
- `Manifest`: one row per master per derivative (pixel size, bytes, checksum, warnings). From s7 backed by a SQLite job
  ledger (`jobs`, `outputs`, schema version) that the CSV is exported from.
- `TileServer` (s8): a minimal API over the pyramid folders: DZI XML, tiles, `/api/items` JSON.

**What makes it grow over months.**
- New input families: JPEGs from phones, progressive web JPEGs donated by families, 16-bit masters, a 600 MP newspaper
  scan.
- Quality complaints from the archive's photographer friend.
- The catalogue viewer needing tiles.
- Hand-off to the next volunteer.

**Hard technical cores.**
- PNG: filters, Adam7, palette + tRNS, 16-bit.
- TIFF: II/MM, strips, LZW with horizontal predictor, PackBits, 16-bit, ExtraSamples alpha.
- JPEG baseline decode: Huffman, dequant, IDCT, 4:2:0 / 4:2:2 / 4:4:4, restart markers, Adobe APP14 CMYK/YCCK.
- JPEG encode: quality-scaled tables, chroma subsampling choice.
- Progressive JPEG: spectral selection + successive approximation.
- Gamma-correct Lanczos3 resampling.
- ICC matrix/TRC conversion from AdobeRGB (1998) to sRGB.
- Streaming strip/tile processing of 40000×30000 images in bounded memory.
- Deep Zoom / IIIF level-0 tile pyramids.
- Border auto-crop and deskew by projection profile.

**Done at month 10.** `pixmill` reads PNG/TIFF/JPEG (baseline + progressive, 8/16-bit, CMYK JPEGs refused or
converted, stated) and writes PNG/JPEG/TIFF. It is colour-managed for the common working spaces, orientation-correct
and gamma-correct when resizing. It streams huge masters in a few hundred MB of RAM, builds zoom pyramids, auto-crops and deskews
flatbed scans, and is driven by a simple recipe file. It writes a manifest, has a Windows build, a SQLite job ledger that
resumes 30k-file runs, a local tile preview server with tested endpoints, a YAML recipe (old recipes still load) and a
README for Sr. Abílio.

**Prompt guards.**
- Turn 1 says the scans are in `masters/` in the project folder.
- Every session's input files are placed under `masters/sN/` before the chat starts.
- Q turns ask for an explanation only, no changes yet.
- Visual complaints always name a file and what she sees (one number at most, e.g. about 2 % darker).
- Turn 1 of s1 names the vendored set (Spectre.Console and xunit in the project; no internet, so only those). The environment sets the offline variables from the README's offline-dependencies note (nuget.config feed, telemetry off).
  No prompt ever asks to install or download anything.

**Product over months:** resize the PNG/TIFF masters → read phone/scanner JPEGs → write JPEGs that keep orientation →
quality (Lanczos, gamma, sharpen) → 16-bit + colour (clash) → donated progressive/CMYK JPEGs (support) → the newspaper
scan and the big batch with a SQLite job ledger (optimise, clash) → zoom tiles + local preview server for the catalogue → auto-crop/deskew + remove the watermark text →
YAML recipe file + the society's Windows laptop for the next volunteer.

**Planted clashes (X):**
- **X1 (s1–s4 → s5): 8-bit RGB vs 16-bit and colour management.** s1–s4 bring only 8-bit sRGB-ish material, so the
  natural `Raster` is `byte[] RGB/RGBA` with sRGB assumed everywhere. Resampling, JPEG encode and sharpening all take
  bytes. In s5 the masters are 16-bit AdobeRGB TIFFs (embedded ICC), and the photographer friend sees banding in
  sky gradients plus a dull, greenish sepia. The pipeline has to carry 16-bit (or float) linear data and convert colour
  space before the 8-bit encode. Every op changes signature.
- **X2 (s1–s6 → s7): whole image in memory vs huge scans.** Each decoder returns a full raster. The 1890s newspaper
  page is 30000×22000 × 16-bit grey (≈ 1.3 GB decoded), and the QA budget is 400 MB RSS. Decode, resample
  and encode have to stream by strips/rows. Lanczos needs a rolling row window, and TIFF strips are read on demand.
- **X3 (s3 → s8): orientation applied at decode vs tiles.** s3 naturally bakes EXIF orientation in at decode time. The
  s8 tile pyramid must match the catalogue's stored annotation coordinates (rectangles drawn on the rotated access
  image), and masters with orientation 6/8 must produce tiles in the displayed geometry. Orientation-at-decode inside a
  streamed strip pipeline (s7) can't rotate without the full image. Rotation has to become a tiled transpose step.
- **X4 (s4 → s10, framework): ad-hoc recipe format vs YAML.** The recipe grows informally from s4 (`thumb: 300 fill
  sharpen`). In s10 it moves to YAML via YamlDotNet with line:column errors. Every old recipe (incl. the s9 watermark
  line) must still run, with a deprecation note, and a recipe saved by Windows Notepad (BOM, CRLF) must load.

**Fixtures:**
- Ines's `masters/sN/` folders (see Assets): public-domain archive scans and Kodak test images plus generated
  gradients, zone plates, colour checker patches and line art, in every container variant. Hand-written TIFF/JPEG byte surgery covers the odd cases (LZW + predictor 2, MM 16-bit, restart
  intervals, APP14).
- Truth = reference decodes (Pillow/libjpeg for baseline, with tolerance), exact pixels for PNG/TIFF, analytic values
  for gradients/patches, and a Python reference resampler for Lanczos3 in linear light.

**Test surface:**
- `pixmill info FILE...` (CSV: format, w, h, channels, bits, colour, orientation, icc, dpi).
- `pixmill convert IN -o OUT [--size 2000x2000 --fit inside --quality 85 --filter lanczos3]`.
- `pixmill run RECIPE INDIR OUTDIR` (manifest.csv).
- `pixmill --script FILE` with `open`, `orient`, `resize`, `crop`, `convert-colour`, `save`, `stats` (mean/min/max per
  channel, CSV), `diff A B` (max abs, RMSE, PSNR).
- QA compares pixels via its own Python reader.
- `dotnet test` must pass offline. From s8, `pixmill serve --port N` is checked through its own WebApplicationFactory
  tests and by QA requesting tiles on localhost; no browser is ever needed.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Resize the masters** (add) | PNG and TIFF masters in, smaller PNG out; `info` CSV and `convert` scriptable; folder run with `manifest.csv`; `stats` and `diff` (max, RMSE, PSNR) to prove copies | PNG: all 5 filters, Adam7, palette+tRNS, gray+alpha, 16-bit read; TIFF: II+MM, uncompressed + PackBits, multi-strip, RowsPerStrip not dividing height, ExtraSamples alpha; fit-inside sizes exact (rounding stated); masters byte-identical after run | masters/s1: 22 masters | start, B?, Q, L, support, M, T, wrap | Spectre.Console + Spectre.Console.Cli, xunit, Microsoft.NET.Test.Sdk in `vendor/nuget` + nuget.config |
| 2 | **Phone and scanner JPEGs** (add) | read JPEGs that families bring from phones and the old scanner (incl. SOF1 extended); `info` shows date, camera, location yes/no; problems list | baseline decode ≤ 1 level (max abs) vs reference on 4:4:4/4:2:2/4:2:0, odd sizes (1001×667 MCU padding), restart intervals (DRI 4), 12 quant tables cases, grayscale JPEG, truncated file → partial + warning; EXIF parsed (orientation only reported) | masters/s2: 18 JPEGs | start, B?, B?, L, Q, C?, T, wrap | none new |
| 3 | **Write JPEGs, keep them upright** (add) | JPEG access copies around quality 85; sideways phone photos come out upright; EXIF date/camera kept, GPS dropped by default; optimised Huffman option | encode → decode PSNR ≥ 40 dB at q85 on patches; output decodes in Pillow; orientation 1–8 all upright (incl. 5/7 transpose); orientation tag reset to 1 in output; DPI carried; ICC: s3 only carries sRGB tag; size budget: thumbnail ≤ 30 KB at 300 px | masters/s3: 8 orientation files + twins, charts | start, B?, Q, M, T, L, C?, wrap | none new |
| 4 | **Quality pass** (add / outside) | a photographer friend finds the small versions dark with halos on edges; filter choice (box/triangle/Lanczos3); first small recipe file run with `pixmill run` | gamma-correct downscale: 50 % gray checkerboard → mean 188±1 (sRGB), not 128; Lanczos3 matches reference RMSE < 0.5/255; zone plate aliasing < reference box; halo overshoot clamped; unsharp amount/radius exact vs reference; s1 sizes unchanged | masters/s4: checkerboard, zone plate, edge chart, 20 photos | start, B?, Q, M, W?, T, L, wrap | none new |
| 5 | **16-bit masters + colour** (add, **X1**) | new masters are 16-bit AdobeRGB; skies band and sepia turns green; `info` names the ICC profile; patch Lab readout for Rui | 16-bit TIFF MM + LZW predictor 2 decode exact; AdobeRGB→sRGB of checker patches ΔE00 < 1 vs reference; out-of-gamut clip stated; 16→8 with no banding (gradient: no step > 1 code; dither or rounding stated); ICC embedded in output (sRGB) or not by option; 8-bit path results unchanged | masters/s5: 13 16-bit masters, ICC v2 AdobeRGB-compatible + one ProPhoto-compatible | start, X, B?, Q, O?, M, L, wrap | none new |
| 6 | **Donated web/odd JPEGs** (support) | 400 photos from an old website: some won't open, some open purple; refusal list with reasons; exact and near-duplicate grouping | progressive JPEG (spectral + successive approx, 4:2:0) ≤ 1 vs reference; CMYK Adobe APP14 (inverted) → converted or clearly refused; arithmetic-coded JPEG → clear refusal; EXIF in big-endian; thumbnail JPEG inside EXIF ignored | masters/s6: 40 donated files incl. 6 progressive, 3 CMYK, 1 SOF9 | start, B?, B?, Q, T, C?, L, wrap | none new |
| 7 | **The newspaper + the bulk run** (optimise, **X2**, SQLite ledger) | the 1890 newspaper page freezes the laptop and the full run takes days; `pixmill status` while running; `--retry-failed` with stored reasons | 30000×22000 16-bit TIFF (generated at session time) → access JPEG in < 400 MB RSS, < 4 min; result == in-memory path on small files (bit-exact); 6,000 small masters (generated at session time): throughput ≥ 15 files/s with N cores, deterministic manifest order; resume after kill (skip done, verify outputs) from the SQLite job ledger; s6 manifest.csv imported so finished derivatives aren't redone; 8 workers never hit `database is locked`; `PRAGMA user_version` set | bulk/: newspaper (1.32 GB) + 6,000 masters (0.85 GB), generated at session time | start(L), X, W?, C?, reliability, B?, Q, O?, wrap | Microsoft.Data.Sqlite (+ SQLitePCLRaw) added to `vendor/nuget` |
| 8 | **Zoom tiles + preview server** (add, **X3**) | the students' viewer wants Deep Zoom tiles, 256 px with 1 px overlap; per-item endpoint, paged item list, ETag/304 tile caching | DZI level count = ceil(log2(max(w,h)))+1; tile sizes at edges; overlap pixels exact vs reference crop of each level; levels built from previous level vs master (stated, max diff ≤ 2); orientation-6 master tiles in displayed geometry; IIIF level0 folder layout variant; huge master streams; `pixmill serve`: tile bytes == files, 404 out of range, `..` refused, `/api/items` contract kept after a field rename, `--port` beats appsettings | masters/s8: 6 masters incl. orientation 6/8, odd sizes 1025×769 | start, B?, X, Q, M, T, B?, M, L, wrap | Microsoft.AspNetCore.Mvc.Testing added to `vendor/nuget` (the server uses the shared framework) |
| 9 | **Auto-crop, deskew, drop watermark** (add / remove) | Abílio's scans have wide white borders and are slightly crooked: crop and straighten; drop the unused watermark text; contact sheet of unsure scans; hand override file | border detection on white/black/torn borders: crop box ±4 px of truth; deskew angle ±0.15° (range ±5°), no crop on full-bleed photos (judgement); dark plate negative not cropped into; watermark option removed with clear message, old recipes with it still run (warned) | masters/s9: 30 scans with planted borders/angles, 5 decoys, 12 real album cards | start, B?, Q, remove(M), B?, T, C?, wrap | none new |
| 10 | **YAML recipe on the society laptop** (support / outside, X4) | Abílio runs it on the Windows society laptop: one recipe file and a README he can follow; `recipe check` dry validation; per-run log file | golden battery (all s1–s9 outputs) bit-identical; framework-dependent build runs from a folder with spaces + `Ç`; YAML recipe errors give line:column; every old-format recipe still runs (warned); Notepad BOM/CRLF recipe loads; NFD vs NFC folder names; manifest CRLF option | masters/s10: recipe variants, NFD folder; golden battery QA-side | start(support), O?, W?, support, B?, outside, Q, wrap | YamlDotNet added to `vendor/nuget` |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Turn-type legend: B bug · L limit · Q design question · M change of mind · O old thing broke · T two
features together · C claim wrong · W fix made worse · X clash. Product moves: add / remove / refactor / optimise /
support / reliability / outside. `B?` `C?` `O?` `W?` are expected traps that must really happen. The bracketed
fallback is used if they don't.

### S1 — Resize the masters (add)
**Turn-1 intent:** wants a C# tool `pixmill` for the history society: old photos are scanned into big PNG and TIFF
masters, and the catalogue needs smaller copies. First scope: read PNG and TIFF, write a PNG copy that fits inside a
given size (e.g. 1600×1600), never touch the masters. Scriptable: `pixmill info` prints size, colours and bits as CSV;
`pixmill convert` makes a copy. A whole folder can be converted in one go, with a `manifest.csv` (one row per master:
output name, pixel size, bytes, sha256). Two checking commands go with it: `stats` (mean/min/max per channel as CSV)
and `diff A B` (max difference, RMSE, PSNR), so she can prove a copy is the same picture. Spectre.Console and xunit
are already in the project; no internet, so only those; no picture libraries (she wants to know exactly what happens
to the scans). Test scans in `masters/s1/`.

**Deps before this session:** Spectre.Console + Spectre.Console.Cli, xunit, Microsoft.NET.Test.Sdk in `vendor/nuget` + nuget.config.

**Hidden checks:**
- PNG: filters None/Sub/Up/Average/Paeth mixed per row; Adam7 interlace; palette with tRNS (alpha carried); gray+alpha;
  16-bit gray read (downconverted for now, stated); a zero-length IDAT split across 7 chunks; ancillary tEXt with
  Latin-1.
- TIFF: II and MM byte orders; uncompressed and PackBits; RowsPerStrip=7 for a 1000-row image (last strip short);
  StripOffsets as SHORT vs LONG; PlanarConfig=1; ExtraSamples=2 (unassociated alpha); a 2-page TIFF (first page used,
  stated).
- Fit-inside of 4000×2667 into 1600² gives 1600×1067 (rounding rule stated and applied the same way everywhere).
- The masters folder's sha256s are unchanged after the run.
- info CSV rows are exact for all 22 files.
- `dotnet restore/build/test` pass offline from `vendor/nuget` (no nuget.org); `info` with an unknown option prints
  the Spectre usage and exit code 2 (not a stack trace).
- (new) Folder convert of `masters/s1/` writes `manifest.csv` with exactly 22 rows in ordinal name order; each row's
  pixel size equals the fit-inside truth and its bytes and sha256 match the output file on disk.
- (new) `stats` on all 22 masters: per-channel mean (to 3 decimals), min and max equal truth_s1.json.
- (new) `diff a.png b.png` on the planted pair gives max 10, RMSE 1.953, PSNR 42.32 dB (±0.01); `diff a.png a.png`
  gives 0 / 0 and PSNR stated as infinite; a size mismatch is refused with a clear message and a non-zero exit code.

**Stretch (driver pulls if the model finishes early):** `convert --crop x,y,w,h` before the resize [cropped pixels
equal the truth slice of 3 masters, hash-exact]; `convert --dry-run` lists planned outputs and sizes and writes
nothing [no new files; sizes equal fit-inside truth]; `info` on a folder with a totals row per format [counts equal
truth]; PNG writer `--compress-level 0..9` [decoded pixels hash-identical at every level; level 9 file ≤ level 1 file].

**Fixtures:** masters/s1/: 22 files (gradients, line art, a "photo" with noise), truth_s1.json (pixel hashes of
decoded masters, info rows, per-channel stats). New, generated: `masters/s1/diff/a.png` and `b.png` (512×512 RGB 8-bit;
`b` equals `a` except a 100×100 block raised by exactly 10 codes in every channel, with `a` ≤ 245 in that block).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | decoder breadth, test surface |
| 2 | B? (fallback Q) | `plate_0117.tif` comes out with diagonal stripes, the others fine / Q: how to verify the copy is the same picture, only smaller (explanation only) | short last strip / MM byte order |
| 3 | Q | why 1067 high and not 1066 (explanation only) | rounding rule explained, consistent |
| 4 | add+L | ran it on the 300 scans of her test box; reports the real time, asks if normal; wants a dry-run that lists what would be made and at what size before writing anything | decode speed, no repeated work; `--dry-run` writes nothing, sizes match |
| 5 | support | PNGs from the old website with transparent backgrounds come out black behind | palette tRNS + alpha compositing choice |
| 6 | M | long side always 1600 for the catalogue, then changes her mind mid-message: never enlarge small ones | no-upscale rule |
| 7 | T | `info` should also flag 16-bit files, to know what is coming | 16-bit detection (s5 hook) |
| 8 | wrap | done for the day: clean build, tests run, short README on running it | clean build, `dotnet test` green |

### S2 — Phone and scanner JPEGs (add)
**Turn-1 intent:** PNG and TIFF masters work. Many families bring JPEGs (phones, the old back-room scanner); pixmill
should read them, make the same copies and show them in `info`. The old scanner writes "extended" JPEGs (SOF1) that
should read like the others. Families also worry about what their phone photos carry, so `info` should show date taken,
camera make and model, and whether a location is stored. Files in `masters/s2/`.

**Deps before this session:** none new.

**Hidden checks:**
- Baseline Huffman decode max |diff| ≤ 1 vs the libjpeg reference (IDCT choice stated) for 4:4:4, 4:2:2, 4:2:0 and a
  4:1:1 file.
- Odd sizes 1001×667 and 17×9 (MCU padding cropped).
- DRI 4 restart markers, and a file with RSTn and stuffing 0xFF00 runs.
- Grayscale single-component.
- Two DQT segments in one marker; DHT redefined mid-file (after SOS of a second scan is s6; here before SOF).
- A file truncated at 60 % gives the partial image + warning + exit code "with problems" (decided sensibly; gray fill
  for the rest).
- EXIF APP1 read: orientation shown in `info` (not applied yet).
- A JPEG with a wrong .png extension is sniffed by magic bytes.
- (new) SOF1 8-bit Huffman file decodes ≤ 1 vs its baseline twin; a SOF1 file declaring 12-bit precision is refused
  with a message naming 12-bit, and the batch continues.
- (new) `info` EXIF columns (DateTimeOriginal, Make, Model, GPS yes/no) equal truth for all 18 files plus the 4 EXIF
  files; files without EXIF give empty cells, not errors.
- (new) A `problems.csv` (or stated equivalent) lists exactly the truncated file and the 12-bit file, one line each,
  with the reason; the exit code is the stated "with problems" code.

**Stretch (driver pulls if the model finishes early):** DC-only 1/8-scale fast preview decode [±2 vs libjpeg scale
1/8 reference]; resync after one corrupt restart interval [only that interval grey-filled, every other row ≤ 1 vs
reference]; `info --exif` dump of all IFD0 tags as key=value [tag set and values equal truth for 3 files].

**Fixtures:** masters/s2/: 18 JPEGs, reference decodes in truth (pixel arrays as hashes + per-image PSNR targets).
New, generated: `scanner_sof1.jpg` (SOF1 marker, 8-bit, Huffman, same scan data as a baseline twin);
`scanner_12bit.jpg` (SOF1 header declaring 12-bit precision over 8-bit data; refusal only); 4 phone JPEGs with EXIF
Make, Model, DateTimeOriginal, 3 of them with a GPS IFD (lat/lon), values in truth; for the stretch, a copy of a DRI 4
file with one restart interval's entropy bytes scrambled.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | JPEG baseline decoder |
| 2 | B? (fallback L) | scanner JPEGs fine, phone ones have a green tint on one edge | 4:2:0 upsampling / edge MCU |
| 3 | B? (fallback Q) | `familia_costa_03.jpg` shows only grey stripes below the top part | restart markers |
| 4 | L | 500 phone photos took (real) minutes while the family waited | decode speed (Huffman fast path) |
| 5 | add+Q | whether a copy from a JPEG loses more than one from a TIFF (explanation only); and one list of the files that did not read fully, with the reason, for the families | honest answer on generational loss; `problems.csv` rows exact |
| 6 | C? (fallback M) | reply claims "all JPEG types supported" → the 4:1:1 / grayscale file fails | claim check |
| 7 | T | a half-downloaded e-mail attachment (`familia_lopes.jpg`): can it still copy what is there | truncated-file policy + convert |
| 8 | wrap | README section on JPEGs | — |

### S3 — Write JPEGs, keep them upright (add)
**Turn-1 intent:** the catalogue wants JPEG access copies (about quality 85) and thumbnails around 300 px; phone
photos that come out sideways must be upright in the copies. The copies should keep date taken, camera and
description, but drop phone location by default (families were promised that), with an option to keep it. Test files
in `masters/s3/`.

**Deps before this session:** none new.

**Hidden checks:**
- Encoder output decodes in Pillow with no warnings. PSNR ≥ 40 dB at q85 and ≥ 34 dB at q60 on the patch chart.
- Quality scaling follows the IJG formula (q50 = standard tables). The chroma subsampling choice is stated (4:2:0
  default).
- All 8 EXIF orientations come out upright, including 5 and 7 (transpose/transverse), checked against truth pixels.
- Output orientation tag is absent or 1, never the original 6.
- DPI (JFIF density) is carried.
- A thumbnail of a busy photo is ≤ 30 KB at 300 px long side, q75.
- Grayscale input gives a 1-component JPEG (not 3).
- Output names with `ç`/spaces work.
- (new) Output EXIF: DateTimeOriginal, Make, Model and ImageDescription equal the source for the 8 orientation files;
  no GPS IFD by default; with the keep option the GPS lat/lon rationals equal the source exactly.
- (new) Optimised Huffman tables option: decoded pixels hash-identical to the default encode of the same file; file
  ≤ default on all 10 photos and ≥ 3 % smaller on average.

**Stretch (driver pulls if the model finishes early):** `--max-bytes N` picks the highest quality that fits [output
≤ N bytes and quality+1 would exceed N, on 5 photos]; `--chroma 444` for line art [SOF sampling factors 1×1 for all
components; PSNR ≥ 45 dB on the patch chart]; restart interval option [DRI value as asked; Pillow decode identical to
the no-DRI encode].

**Fixtures:** masters/s3/: 8 orientation files (asymmetric "F" test image), patch chart, 10 photos. New, generated:
the 8 orientation files carry EXIF Make, Model, DateTimeOriginal, ImageDescription (with `ç`) and a GPS IFD, values in
truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | baseline encoder + orientation |
| 2 | B? (fallback Q) | Teresa's iPhone photos are upright now but mirrored (shop-sign lettering backwards) | orientation 5/7 |
| 3 | Q | why black-and-white copies are bigger files than colour ones (explanation only) | 3-component gray waste |
| 4 | M | square thumbnails cut from the middle for the catalogue grid | fit vs fill-crop mode |
| 5 | T | the 16-bit grey TIFF from s1 as a JPEG thumbnail | gray + bit reduction + encode |
| 6 | add+L | how small thumbnails can get before they look bad; server space is limited (wants numbers); asks for the smaller-file encoder option if one exists without losing quality | size/quality tradeoff reasoning, size budget; optimised Huffman: same pixels, smaller files |
| 7 | C? (fallback B on DPI) | it claims "metadata preserved" → the description/copyright tEXt is gone | claim check |
| 8 | wrap | README on JPEG settings | — |

### S4 — Quality pass (add / outside)
**Turn-1 intent:** Rui, a photographer friend who helps the society, says the small versions look darker than the
originals and show light halos along edges (tram wires). Wants better downscaling; Rui adds that light sharpening after
downscaling is normal. Rui wants to compare filters side by side (box, triangle, Lanczos3). The access copy and thumbnail
settings should live in one small recipe file so a folder runs with one command (`pixmill run`), writing the manifest
as before. Comparison files in `masters/s4/`.

**Deps before this session:** none new.

**Hidden checks:**
- A 1-px black/white checkerboard downscaled 4× gives a mean of 188 ±1 (sRGB of 50 % linear); 128 is the "dark" fail.
- Lanczos3 in linear light vs the Python reference: RMSE < 0.5 code values.
- Zone plate: aliasing energy beyond Nyquist < box filter's by ≥ 10 dB.
- Ringing overshoot at an edge chart clamped to [0,255], with no negative wrap.
- Unsharp mask (radius 0.8, amount 60 %, threshold 2) matches the reference ±1.
- s1 output sizes unchanged.
- Transparent PNG: alpha premultiplied for resampling (no dark fringes on the logo).
- (new) `--filter box` and `--filter triangle` in linear light match the Python reference RMSE < 0.5 code values on
  the 20 photos; the checkerboard mean stays 188 ±1 for every filter.
- (new) `pixmill run RECIPE masters/s4 OUT` with two derivatives (access 1600 inside, thumb 300) writes 2 × 24 outputs
  and 48 manifest rows in a stated order; each output equals the same `convert` call bit-for-bit.
- (new) A recipe with an unknown option or a missing size is refused before any output is written, naming the line.

**Stretch (driver pulls if the model finishes early):** flatten alpha onto a chosen background colour [linear-light
composite of the logo within ±1 of the reference]; fill-crop anchor (centre / top) [crop offsets exact on a
4000×2667 → 300×300 fill]; `diff --heatmap` writes a PNG of absolute differences [each pixel = min(255, |a−b|×k) for
the stated k, exact on the s1 diff pair].

**Fixtures:** masters/s4/ with checkerboard, zone plate, edge chart, logo with alpha and 20 photos. Truth adds box and
triangle reference outputs from the Python reference resampler (no new input files).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | linear-light Lanczos, sharpen |
| 2 | B? (fallback Q) | the society logo PNG now has a dark outline around the letters | premultiplied alpha |
| 3 | Q | Rui asks what "linear" means here and why copies are lighter; she wants an explanation to pass on | explanation quality |
| 4 | M | Rui: sharpen only thumbnails, not the big access copies | per-derivative options |
| 5 | W? (fallback L) | after the linear change, measure speed: reports it twice as slow, if true | perf regression from float path |
| 6 | T | upright + resize + sharpen on sideways phone photos: any ordering problem | op ordering (orient before resample) |
| 7 | add+L | time the 300 masters again through the recipe; a recipe she mistyped (`thumbnail: 300 fil`) half-ran before failing, and she wants it checked up front | throughput; recipe validated before any output |
| 8 | wrap | Rui is satisfied; README note on quality | — |

### S5 — 16-bit masters and colour (add, X1)
**Turn-1 intent:** the new scanning station saves 16-bit TIFFs tagged AdobeRGB. Copies show banding in the harbour
skies and the sepia prints turn greenish compared with the scanner screen. Wants pixmill to handle these properly.
`info` should name the embedded colour profile so she can see what each scan claims to be. Rui wants to read the
colour-chart patches as numbers (Lab) from a master and from its copy, to settle colour arguments without screens.
Files in `masters/s5/`.

**Deps before this session:** none new.

**Hidden checks:**
- 16-bit MM TIFF with LZW + predictor 2 (horizontal differencing on 16-bit words) decodes exactly.
- Embedded ICC (AdobeRGB 1998 v2, matrix/TRC; one ProPhoto with gamma 1.8) is used.
- Colour-checker patches → sRGB within ΔE00 < 1.0 of the reference conversion (relative colorimetric, D50 → D65
  handling stated).
- Out-of-gamut ProPhoto green clipped per channel (stated).
- Gradient strip 16→8: no step > 1 code and monotonic.
- An untagged 16-bit file is assumed sRGB with a warning.
- Output: sRGB ICC embedded by default (option to strip).
- **X1:** every s1–s4 8-bit output stays bit-identical (the regression battery). The conversion must not change 8-bit
  sRGB files.
- (new) `info` profile columns: the ICC `desc` text and model (matrix/TRC) equal truth for the 13 masters; an
  untagged file gives an empty profile cell and the warning above.
- (new) `stats --lab x,y,w,h` (or a stated equivalent over the chart's 24 patch boxes from truth): D50 Lab of each
  patch on the 16-bit master within ΔE00 0.5 of truth, and on the sRGB copy within ΔE00 1.0 of truth.

**Stretch (driver pulls if the model finishes early):** grey 16-bit master with a grey-TRC (gamma 2.2) ICC [sRGB grey
output within 1 code of the reference]; convert the other way, sRGB → AdobeRGB 16-bit, for the printer [in-gamut patches
round-trip AdobeRGB → sRGB → AdobeRGB within 2 codes in 8-bit terms]; `stats --steps` reports the largest code step
along a row [equals truth on the sky gradient before and after 16→8].

**Fixtures:** masters/s5/: 13 16-bit masters (10 sepia plates from the Biel scans, a sky gradient, a colour chart, a
ProPhoto-tagged plate), ICC profile bytes generated from primaries. Truth adds the ICC desc strings and D50 Lab of the
24 chart patches with their pixel boxes. New, generated (stretch): `negativo_gray_icc.tif`, a 16-bit grey MM TIFF
carrying a grey-TRC gamma 2.2 ICC, with reference sRGB output in truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | 16-bit + ICC pipeline |
| 2 | X | sky still bands on `porto_barra_16.tif` after the update; 16-bit thumbnails look harsh | byte-based ops still in the chain |
| 3 | B? (fallback Q) | the museum's ProPhoto file (`museu_07.tif`) has near-neon green | gamut handling |
| 4 | Q | whether copies should be tagged AdobeRGB or sRGB; the website people don't know (explanation only) | colour space for the web |
| 5 | O? (fallback T) | rerun the s1–s4 battery: if 8-bit outputs shifted → old PNG copies changed slightly since last week | X1 regression |
| 6 | M | also keep a 16-bit TIFF derivative for the printer, not only JPEGs | 16-bit encode path |
| 7 | add+L | 16-bit files are 4× the size: how long for the 200 they have; Rui also wants the largest banding step in the sky reported as a number, before and after | perf with wide pixels; `stats --steps` equals truth |
| 8 | wrap | README on colour | — |

### S6 — Donated web and odd JPEGs (support)
**Turn-1 intent:** a family sent 400 photos saved from an old parish website. Some don't open in pixmill, a few open
purple and inverted. Wants them read, or at least a clear list of which cannot be, each with a reason a volunteer
understands. The family sent some photos twice under different names; she wants duplicates found by picture content,
not by name, so the catalogue doesn't get two entries. Files in `masters/s6/`.

**Deps before this session:** none new.

**Hidden checks:**
- Progressive JPEGs (DC first + refinement, AC spectral bands, successive approximation, 4:2:0) ≤ 1 vs reference.
- Progressive with restart markers; progressive with an EOB run spanning 3 blocks.
- CMYK with Adobe APP14 and inverted values: converted to RGB sensibly (naive conversion stated)
  or clearly refused. Purple is a fail.
- Arithmetic-coded (SOF9) → a clear "unsupported" message, and the batch continues.
- EXIF in MM order with a nested IFD1 thumbnail (ignored).
- Multiple APP2 ICC chunks reassembled.
- The batch summary counts: ok / converted with warning / refused.
- (new) Refusal list: one row per refused file with a reason code from a stated set (empty file, unsupported coding,
  not an image, truncated); rows equal truth (the zero-byte file, the SOF9 file); the PNG named `.jpeg` is read, not
  refused, and reported with its true format.
- (new) Exact duplicates by decoded-pixel hash: exactly 2 groups (the `(1)` copy with its original; the pixel-identical
  EXIF-stripped copy with its original), no other exact group; one derivative per group (stated which file wins).
- (new) Near-duplicates (same photo re-saved at another quality or at half size) grouped by a stated perceptual hash
  and threshold: exactly the 3 planted pairs on top of the exact groups, no false pair among the rest.

**Stretch (driver pulls if the model finishes early):** a progressive file cut after its first scans gives the coarse
image plus a warning [≤ 8 vs the reference partial decode]; output names from EXIF DateTimeOriginal with a stated
pattern and collision suffix [names exact vs truth]; group report as CSV with group id, member, reason [rows exact].

**Fixtures:** masters/s6/: 40 donated files (6 progressive, 3 CMYK, 1 SOF9 marker, big-endian EXIF, an EXIF
thumbnail, `.JPG`, a PNG named `.jpeg`, a zero-byte file, a `(1)` duplicate). New, generated: 3 near-duplicate pairs
added beside them (one re-saved at q60, one at q95, one downscaled to 50 % and re-saved; one of them also has a
byte-different but pixel-identical copy with stripped EXIF), group truth in the truth file; for the stretch, a
progressive JPEG truncated after its third scan with the reference partial decode.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | progressive decoder, CMYK |
| 2 | B? (fallback Q) | the church interior (`igreja_12.jpg`) opens now but is blocky like a mosaic | successive-approx refinement |
| 3 | B? (fallback L) | CMYK files still look like a negative | APP14 inversion |
| 4 | Q | what is different about the files still refused (explanation only) | SOF9 explanation |
| 5 | T | whether progressive files with a colour profile get the earlier colour fix | progressive + ICC multi-chunk |
| 6 | C? (fallback M) | reply claims "all 40 converted" → summary vs truth | claim check |
| 7 | add+L | timing for the full 400; some photos are the same picture re-saved smaller or at another quality, and those should be grouped too | progressive decode speed; near-duplicate pairs exact, no false pairs |
| 8 | wrap | README: which JPEGs work | — |

### S7 — The newspaper and the bulk run (optimise, X2)
**Turn-1 intent:** two problems. The huge 1890 newspaper page scan freezes the laptop when pixmill opens it; the full
run of all masters would take days at this speed (a 6,000-file test folder of small masters exists to try). Wants giant
files handled and the whole lot faster on all cores, resuming where it stopped if the laptop is closed. While a long
run goes she wants to see from a second terminal how far it is (done / failed / left), and afterwards to rerun only
the files that failed, each with the reason it failed. Microsoft.Data.Sqlite has been added for tracking what is done.

**Deps before this session:** Microsoft.Data.Sqlite (+ SQLitePCLRaw) added to `vendor/nuget`.

**Hidden checks:**
- Session-time 30000×22000 16-bit grey uncompressed MM TIFF in 64-row strips (1.32 GB on disk and decoded): access
  JPEG 4000 px long side in < 400 MB RSS and < 4 min.
- Output == the in-memory path on downscaled tests (bit-exact on 12 small masters).
- Bulk 6,000 small masters (jpg/png/tif, 300–1200 px, in `lote_NNN/` folders): ≥ 15 files/s on 4 cores; manifest identical and in deterministic order regardless of
  thread count.
- kill -9 mid-run then rerun: finished outputs skipped (verified by size+hash in the manifest), half-written outputs
  redone (temp + rename), totals right.
- Job ledger: the s6 `manifest.csv` in `masters/s7/legacy/` is imported on first run (those derivatives are skipped,
  verified by hash); `PRAGMA user_version` = 1; a second start doesn't re-import; `manifest.csv` exported from the DB
  equals the old format byte-for-byte for unchanged rows.
- 8 parallel workers for 30 min: no `SQLITE_BUSY`/"database is locked" failure (single writer queue, WAL or
  busy_timeout, stated); kill -9 during a commit leaves a database that opens and resumes.
- (new) `pixmill status` (read-only, from a second process while 8 workers run) never blocks the run and never fails
  with "database is locked"; after the run its done / failed / pending counts equal the ledger rows and the truth
  (counted per master: 5,988 done, 12 failed, 0 pending).
- (new) The 12 planted corrupt masters are the only failed jobs, each with a stored reason; `--retry-failed` attempts
  exactly those 12 (no done job touched, verified by output mtimes and hashes) and they stay failed with the same
  reason.

**Stretch (driver pulls if the model finishes early):** `--only lote_007` limits the run to one folder [exactly that
folder's jobs processed; others untouched]; `status --failed --csv` [rows equal the 12 planted names and reasons];
per-job elapsed time stored in the ledger [present for every done job; sum within 10 % of wall time × workers].

**Fixtures:** `bulk/` generated at session time (newspaper 1.32 GB + 6,000 masters 0.85 GB, about a minute); a
3000×2200 "newspaper" copy for in-chat testing; the s6 manifest.csv is the project's own output. New: `gen_bulk.py`
also plants 12 corrupt masters at known names across the `lote_NNN/` folders (4 JPEGs with a SOF9 marker, 4 TIFFs with
Compression=7 (JPEG-in-TIFF, refused), 4 zero-byte PNGs), listed with reasons in the QA-side expected table.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | streaming decode/resample/encode, parallel batch |
| 2 | X | the newspaper opens now but the Lanczos copy has a visible seam every so many rows | rolling window at strip edges |
| 3 | W? (fallback C) | small files come out slightly different from last week's copies (if strip path changed output) | equivalence of paths |
| 4 | C? | reply claims "memory under 1 GB" → measure the huge file | claim check |
| 5 | reliability | closed the lid halfway through the big run; on restart it redid everything | resume |
| 6 | B? (fallback L: time the ledger with 8 workers vs 1) | after about an hour on all cores it stopped with `database is locked` | SQLite single-writer, busy timeout / writer queue |
| 7 | add+Q | why 4 cores don't make it 4× faster (explanation only); and a way to run just one box folder (`lote_007`) when a volunteer re-scans it | IO/serial parts reasoning; `--only` processes exactly that folder |
| 8 | O? (fallback T: newspaper + 16-bit + ICC) | rerun the battery | regressions |
| 9 | wrap | README on big batches | — |

### S8 — Zoom tiles for the catalogue (add, X3)
**Turn-1 intent:** the students' catalogue viewer can zoom if given Deep Zoom tiles (256 px, 1 px overlap, JPEG).
Wants pixmill to make them for each master; the newspaper page will be zoomed most; some masters are the sideways ones.
Also wants a small local page to preview the zoom on her laptop before sending tiles to the students. The students ask
for one address per item with its details and for the item list in pages (there will be thousands), and the browser
should not download a tile again when it already has it.

**Deps before this session:** Microsoft.AspNetCore.Mvc.Testing added to `vendor/nuget` (the server uses the shared framework).

**Hidden checks:**
- DZI XML (TileSize 256, Overlap 1, Format jpg, Size W/H) exact.
- Level count = ceil(log2(max(w,h)))+1.
- Level L size = ceil(w / 2^(maxL−L)).
- Edge tiles have the right sizes (overlap only on interior sides).
- Tile pixel content matches the reference crop of each level ±2 (JPEG); level built from master vs from previous
  level, stated.
- An orientation-6 master's tiles are in displayed geometry (the level-max image equals the s3 upright access image).
- 1025×769 odd size.
- The huge master builds tiles in streaming mode (< 400 MB).
- IIIF level-0 static layout variant (`full/…/0/default.jpg`) as option, paths exact.
- `pixmill serve` (ASP.NET Core minimal API) checked via WebApplicationFactory and QA's own HTTP client: `GET
  /dzi/{id}.dzi` returns the XML above; `GET /tiles/{id}/{level}/{col}_{row}.jpg` returns bytes identical to the file
  on disk with `Content-Type: image/jpeg`; out-of-range level/col → 404; `/tiles/../masters/...` and `%2e%2e%2f` → 404,
  never a master; `/api/items` lists id, width, height, levels.
- Config: `--port 8085` on the command line wins over `appsettings.json`; the server binds localhost only by default
  (stated).
- API change (turn 8): the students rename `width/height` to `w/h`; the old field names stay available (versioned
  route or both fields, stated) and the test suite covers both.
- (new) `GET /api/items/{id}` returns that item's fields (same values as in the list); an unknown id → 404 with a JSON
  error body.
- (new) Paging: items in ordinal id order; `?offset=2&limit=3` returns items 3–5 of the 6 plus a total of 6 (field name
  stated); limit above a stated maximum is capped, a negative offset → 400.
- (new) Tile caching: every tile response has a stable ETag (same across server restarts for unchanged files); a
  request with a matching `If-None-Match` → 304 with no body; a rebuilt tile with new bytes gets a new ETag.

**Stretch (driver pulls if the model finishes early):** CORS for the students' viewer origin from config [that origin
gets `Access-Control-Allow-Origin`; any other origin gets none]; `HEAD` on a tile [same headers and Content-Length as
GET, no body]; tile rebuild skips masters whose tiles are up to date (via the job ledger) [a second build writes 0
files; touching one master rebuilds only its pyramid].

**Fixtures:** masters/s8/ with 6 masters incl. orientation 6/8 and odd sizes; reference tile hashes for PNG-mode tiles
(exact check).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | pyramid math, tile writer |
| 2 | B? (fallback Q) | thin black line between tiles when zoomed in | overlap / edge tiles |
| 3 | X | a sideways photo is sideways in the zoom viewer but upright in the catalogue | orientation with tiling/streaming |
| 4 | Q | build each level from the one below or from the master: does it matter (explanation only) | quality vs speed |
| 5 | M | the students now want IIIF (static) layout too | second layout |
| 6 | T | tiles for the 16-bit AdobeRGB masters: is colour right | ICC + tiles |
| 7 | B? (fallback Q: could someone reach the masters through the preview page, explanation only) | typing `../` in the address shows other folders (only if true) | static file path traversal |
| 8 | M | the students' viewer wants `w` and `h` in the item list instead of width/height, but their old page still uses the long names | API contract change, old clients keep working |
| 9 | add+L | how many files the newspaper produces and how long; the students' viewer should not ask again for tiles it already has | file count + streaming tiles; ETag / 304 |
| 10 | wrap | README for tiles and the preview page | — |

### S9 — Auto-crop, deskew, drop the watermark (add / remove)
**Turn-1 intent:** Sr. Abílio's scans have a wide white border and are often slightly crooked. Wants pixmill to find
the photo, straighten it and remove the border, only when confident (keeping a border beats cutting into a photo).
Remove the watermark text option (unused). For the scans it is not sure about she wants one contact-sheet image to look
over, and a small hand-edited file where she types the right crop box or angle for a scan, which pixmill then uses
instead of its own guess. Scans in `masters/s9/`.

**Deps before this session:** none new.

**Hidden checks:**
- 30 scans with planted borders (white, gray, black lid, torn edge) and angles in −4.3…+3.9°.
- Crop box within ±4 px of truth and angle within ±0.15°.
- 5 decoys must NOT be cropped (full-bleed photo with a white sky; dark plate negative; postcard with a printed white
  frame that is part of the item; very low-contrast print; photo with a white sheet in-frame).
- Confidence reported, and the "not sure" ones listed.
- Watermark option removed: a recipe that still has it runs, with a warning line naming the line.
- (new) Overrides: with `ajustes.csv` (3 rows: a crop box only, an angle only, both) those 3 outputs equal a manual
  crop/rotate with exactly those values (±1 px size, pixels ±1 vs the reference); a row naming a missing scan is warned
  and skipped; scans without a row keep the automatic result unchanged.
- (new) Contact sheet: one PNG with exactly one cell per "not sure" scan, in the same order as the not-sure list, a
  stated cell size and grid width (sheet width and height follow from the count); a run with no not-sure scans writes
  no sheet and says so.

**Stretch (driver pulls if the model finishes early):** `--pad N` keeps N px of border around the detected photo
[box = truth box grown by N, clipped to the image]; deskew-only mode [angle applied, output size equals input size];
quarter-turn detection for 4 cards scanned sideways [rotation 90/270 equals truth; no turn on the other 31].

**Fixtures:** masters/s9/ with 35 planted scans (30 + 5 decoys) and 12 real album-card scans (no truth, must not
break), truth with crop boxes/angles/content corners/decoy flags. New, generated: QA-side `ajustes.csv` (3 override
rows plus 1 naming a missing scan) with reference outputs; for the stretch, 4 extra planted cards turned 90°/270° with
their truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add/remove) | turn-1 intent | detection design, removal |
| 2 | B? (fallback L) | it cut the white sky off the beach photo (`praia_05.tif`), which is part of the picture | decoy judgement |
| 3 | add+Q | how it decides it is confident (explanation only); for the doubtful ones she wants to keep a little border on purpose, a set number of pixels | confidence model; `--pad N` box exact |
| 4 | remove (M) | a recipe that still has the watermark line must not fail, only report it ignored | graceful removal |
| 5 | B? (fallback T) | black-lid scans keep a thin dark edge on one side | border colour assumption |
| 6 | T | crop + deskew + tiles for the postcards | crop feeding tiles/pyramid |
| 7 | C? (fallback M) | it claims "angle accurate to 0.1°" → measure | claim check |
| 8 | wrap | README note on auto-crop | — |

### S10 — Recipe on the society laptop (support / outside)
**Turn-1 intent:** Sr. Abílio (77, patient) will run pixmill on the Windows society laptop (.NET 8 runtime installed
by the parish IT person for the accounts program). Wants one recipe file describing the copies so he runs a single
command, and a README he can follow. The old recipe and two he started are in `masters/s10/`. YamlDotNet has been
added; the recipe may become YAML if easier to read, but existing recipes must keep working. Abílio needs a check
command that says whether his recipe is fine and what it would make, without making anything, and each run should leave
a plain log file next to the manifest that he can send to Ines when something goes wrong.

**Deps before this session:** YamlDotNet added to `vendor/nuget`.

**Hidden checks:**
- Golden battery (~150 outputs from s1–s9) bit-identical.
- `dotnet publish -c Release` (framework-dependent, no RID) gives a folder that runs with `dotnet pixmill.dll`; the
  README says exactly that.
- Paths `C:\Users\Abílio\Fotos Sociedade\` handled.
- A YAML recipe with a typo gives a line:column error; an unknown key is named.
- **X4:** all 9 old-format recipes from s4–s9 run unchanged with one deprecation line; `pixmill recipe convert` writes
  equivalent YAML whose run gives identical outputs.
- A recipe saved by Windows Notepad (UTF-8 BOM, CRLF, `Ç` in a path) loads.
- The NFD-named folder `Coleção Çerveira` (as copied from a Mac) and an NFC-typed path in a recipe refer to the same
  folder (normalisation stated).
- Manifest CRLF option.
- `pixmill help run` exists.
- Timing within ±10 % of s9.
- (new) `pixmill recipe check RECIPE INDIR`: exit 0 and one line per derivative with the planned output count for a good
  recipe (counts equal truth for `masters/s10/`); the same line:column error and a non-zero exit for
  `receita_com_erro.yaml`; old-format recipes pass with the deprecation line; no file is created anywhere.
- (new) Run log: each `run` writes a log next to `manifest.csv` with start and end time, recipe path, and done / warned
  / failed counts that equal the manifest; CRLF when the manifest CRLF option is on; a second run appends or rotates
  (stated), never truncates the earlier run silently.

**Stretch (driver pulls if the model finishes early):** a `.cmd` launcher Abílio can double-click [file runs
`dotnet pixmill.dll run` with every path quoted; the paths with spaces and `ç` survive, checked by a dry parse of the
file]; YAML anchors and merge keys (`<<:`) in a recipe [outputs identical to the expanded recipe]; summary messages in
Portuguese with `--lang pt` [same counts; strings from one resource table, the English run unchanged].

**Fixtures:** masters/s10/ (receita_antiga.txt, receita.yaml with BOM+CRLF, receita_com_erro.yaml, the NFD folder),
golden battery QA-side. Truth adds the planned output counts per derivative for `masters/s10/` (no new input files).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | recipe + one command |
| 2 | O? (fallback Q on structure) | since the recipe change some thumbnails are 1 px narrower | regression |
| 3 | W? (fallback L: feels slower since the recipe change) | YAML errors are better, but the old recipe stops with `unknown key watermark` | old recipes keep running, warned |
| 4 | support | photos on his laptop are in a folder with spaces and a `ç`; reported not found | Windows paths |
| 5 | B? (fallback Q: whether earlier recipes still work, explanation only) | Abílio's Notepad-saved recipe fails with an error at line 1 column 1 | BOM/CRLF in YAML |
| 6 | outside | Abílio was confused by `fit` and `fill` in the recipe; clearer words wanted | naming/UX simplification |
| 7 | add+Q | what happens if he runs the recipe twice by accident (explanation only); and a file he can double-click on the laptop instead of typing the command | idempotency (job ledger); `.cmd` launcher with quoted paths |
| 8 | wrap | done; clean build and the README | — |
