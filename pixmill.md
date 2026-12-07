# pixmill — image derivative maker with hand-written codecs (C# / .NET 8, no NuGet, offline)

**Domain:** media / archives · **Depth:** 5/5 · **Toolchain:** .NET 8

**Persona:** Ines, 58, a retired secondary-school chemistry teacher in Porto. She volunteers two days a week at the
local-history society (Associação de História Local do Bonfim). The society is digitising about 30,000 items: glass
plate negatives, albumen prints, postcards, a few newspapers. A volunteer scans them on a flatbed into big master
TIFFs. Ines has to turn those masters into access JPEGs, thumbnails and, later, zoomable tiles for the catalogue
viewer a students' group built. The society's Windows laptop is locked down by the parish IT person (nothing can be
installed). She has her own Linux laptop at home with .NET on it from a course. She is careful and methodical, notices
colour shifts ("the sepia looks greenish"), and counts files. She doesn't read code.

**Why not an existing tool:** ImageMagick/vips can't be installed on the society machine, and the volunteers can't
drive them. Ines wants one tool with a recipe file the next volunteer can run, which:
- never touches the masters;
- keeps 16-bit and colour right;
- handles the scanner's odd TIFFs (LZW with predictor, 16-bit big-endian from the old Mac scanning station);
- runs on both her machine and a self-contained Windows build.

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
- `Manifest`: one row per master per derivative (pixel size, bytes, checksum, warnings).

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
and gamma-correct when resizing. It streams huge masters in < 1.5 GB RAM, builds zoom pyramids, auto-crops and deskews
flatbed scans, and is driven by a simple recipe file. It writes a manifest, has a Windows self-contained build and a
README for Sr. Abílio.

**Prompt guards.**
- Turn 1 says the scans are in `masters/` in the project folder.
- Every session's input files are placed under `masters/sN/` before the chat starts.
- Q turns end "just explain, don't change anything yet".
- Visual complaints always name a file and what she sees (one number at most, e.g. "about 2 % darker").

**Product over months:** resize the PNG/TIFF masters → read phone/scanner JPEGs → write JPEGs that keep orientation →
quality (Lanczos, gamma, sharpen) → 16-bit + colour (clash) → donated progressive/CMYK JPEGs (support) → the newspaper
scan and 30k files (optimise, clash) → zoom tiles for the catalogue → auto-crop/deskew + remove the watermark text →
recipe file, Windows build, handover.

**Planted clashes (X):**
- **X1 (s1–s4 → s5): 8-bit RGB vs 16-bit and colour management.** s1–s4 bring only 8-bit sRGB-ish material, so the
  natural `Raster` is `byte[] RGB/RGBA` with sRGB assumed everywhere. Resampling, JPEG encode and sharpening all take
  bytes. In s5 the masters are 16-bit AdobeRGB TIFFs (embedded ICC), and the photographer friend sees banding in
  sky gradients plus a dull, greenish sepia. The pipeline has to carry 16-bit (or float) linear data and convert colour
  space before the 8-bit encode. Every op changes signature.
- **X2 (s1–s6 → s7): whole image in memory vs huge scans.** Each decoder returns a full raster. The 1890s newspaper
  page is 42000×31000 × 16-bit RGB (≈ 7.8 GB decoded), and the memory budget is 1.5 GB RSS. Decode, resample
  and encode have to stream by strips/rows. Lanczos needs a rolling row window, and TIFF strips are read on demand.
- **X3 (s3 → s8): orientation applied at decode vs tiles.** s3 naturally bakes EXIF orientation in at decode time. The
  s8 tile pyramid must match the catalogue's stored annotation coordinates (rectangles drawn on the rotated access
  image), and masters with orientation 6/8 must produce tiles in the displayed geometry. Orientation-at-decode inside a
  streamed strip pipeline (s7) can't rotate without the full image. Rotation has to become a tiled transpose step.

**Fixtures:**
- `fixtures/gen_sN.py` uses Python + Pillow + numpy on the fixture machine (check they are installed). It writes
  synthetic gradients, zone plates, colour checker patches, text-like line art and photographic noise, in every
  container variant. Hand-written TIFF/JPEG byte surgery covers the odd cases (LZW + predictor 2, MM 16-bit, restart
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

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Resize the masters** (add) | "PNG and TIFF masters in, smaller PNG out, `info` CSV and `convert` from scripts" | PNG: all 5 filters, Adam7, palette+tRNS, gray+alpha, 16-bit read; TIFF: II+MM, uncompressed + PackBits, multi-strip, RowsPerStrip not dividing height, ExtraSamples alpha; fit-inside sizes exact (rounding stated); masters byte-identical after run | gen_s1: 22 masters | start, B?, Q, L, support, M, T, wrap |
| 2 | **Phone and scanner JPEGs** (add) | "families bring JPEGs from phones and the old scanner, read them too" | baseline decode ≤ 1 level (max abs) vs reference on 4:4:4/4:2:2/4:2:0, odd sizes (1001×667 MCU padding), restart intervals (DRI 4), 12 quant tables cases, grayscale JPEG, truncated file → partial + warning; EXIF parsed (orientation only reported) | gen_s2: 18 JPEGs | start, B?, B?, L, Q, C?, T, wrap |
| 3 | **Write JPEGs, keep them upright** (add) | "access copies as JPEG, quality like 85, and the sideways phone photos should come out upright" | encode → decode PSNR ≥ 40 dB at q85 on patches; output decodes in Pillow; orientation 1–8 all upright (incl. 5/7 transpose); orientation tag reset to 1 in output; DPI carried; ICC: s3 only carries sRGB tag; size budget: thumbnail ≤ 30 KB at 300 px | gen_s3: 8 orientation files, patch charts | start, B?, Q, M, T, L, C?, wrap |
| 4 | **Quality pass** (add / outside) | "photographer friend says the small versions look dark and the edges have halos" | gamma-correct downscale: 50 % gray checkerboard → mean 188±1 (sRGB), not 128; Lanczos3 matches reference RMSE < 0.5/255; zone plate aliasing < reference box; halo overshoot clamped; unsharp amount/radius exact vs reference; s1 sizes unchanged | gen_s4: checkerboard, zone plate, edge chart, 20 photos | start, B?, Q, M, W?, T, L, wrap |
| 5 | **16-bit masters + colour** (add, **X1**) | "the new masters are 16-bit and the scanner says AdobeRGB, the sky bands and the sepia goes green" | 16-bit TIFF MM + LZW predictor 2 decode exact; AdobeRGB→sRGB of checker patches ΔE00 < 1 vs reference; out-of-gamut clip stated; 16→8 with no banding (gradient: no step > 1 code; dither or rounding stated); ICC embedded in output (sRGB) or not by option; 8-bit path results unchanged | gen_s5: 12 16-bit masters, ICC v2 AdobeRGB + ProPhoto one | start, X, B?, Q, O?, M, L, wrap |
| 6 | **Donated web/odd JPEGs** (support) | "a family sent 400 photos from an old website, some won't open, some open purple" | progressive JPEG (spectral + successive approx, 4:2:0) ≤ 1 vs reference; CMYK/YCCK Adobe APP14 (inverted) → converted or clearly refused; arithmetic-coded JPEG → clear refusal; EXIF in big-endian; thumbnail JPEG inside EXIF ignored | gen_s6: 40 web JPEGs incl. 6 progressive, 3 CMYK, 1 arithmetic | start, B?, B?, Q, T, C?, L, wrap |
| 7 | **The newspaper + 30k files** (optimise, **X2**) | "the 1890 newspaper page won't open (laptop freezes) and the full run of 30k takes days" | 42000×31000×16-bit TIFF (generated) → access JPEG in < 1.5 GB RSS, < 4 min; result == in-memory path on small files (bit-exact); 30k small masters (generated bulk): throughput ≥ 15 files/s with N cores, deterministic manifest order; resume after kill (skip done, verify outputs) | gen_s7 --bulk + --huge (generated) | start(L), X, W?, C?, reliability, Q, O?, wrap |
| 8 | **Zoom tiles** (add, **X3**) | "the students' viewer wants Deep Zoom tiles, 256 px with 1 px overlap" | DZI level count = ceil(log2(max(w,h)))+1; tile sizes at edges; overlap pixels exact vs reference crop of each level; levels built from previous level vs master (stated, max diff ≤ 2); orientation-6 master tiles in displayed geometry; IIIF level0 folder layout variant; huge master streams | gen_s8: 6 masters incl. orientation 6/8, odd sizes 1025×769 | start, B?, X, Q, M, T, L, wrap |
| 9 | **Auto-crop, deskew, drop watermark** (add / remove) | "Abílio scans with a big white border and a bit crooked, can it crop and straighten? and drop the watermark text, nobody wants it" | border detection on white/black/torn borders: crop box ±4 px of truth; deskew angle ±0.15° (range ±5°), no crop on full-bleed photos (judgement); dark plate negative not cropped into; watermark option removed with clear message, old recipes with it still run (warned) | gen_s9: 30 scans with planted borders/angles, 5 decoys | start, B?, Q, remove(M), B?, T, C?, wrap |
| 10 | **Recipe, Windows, handover** (refactor / support / outside) | "Abílio runs it on the society laptop (windows). one recipe file, a README he can follow, and the code tidied, nothing should change" | golden battery (all s1–s9 outputs) bit-identical; self-contained win-x64 publish builds; Windows paths with spaces + `Ç`; recipe errors give line numbers; manifest CRLF option | gen_s10: recipe variants, golden battery | start(refactor), O?, W?, support, outside, Q, wrap |

## Session plans

Turn-type legend: B bug · L limit · Q design question · M change of mind · O old thing broke · T two
features together · C claim wrong · W fix made worse · X clash. Product moves: add / remove / refactor / optimise /
support / reliability / outside. `B?` `C?` `O?` `W?` are expected traps that must really happen. The bracketed
fallback is used if they don't.

### S1 — Resize the masters (add)
**Turn-1 ask:** "I want to build a small tool in C#, called pixmill, for the history society where I volunteer. We
scan old photos into big master files, PNG and TIFF, and I need smaller copies for our catalogue. For now: read PNG and
TIFF, make a copy that fits inside a size I give (like 1600x1600) as PNG, and never touch the masters. I also want to
run it from scripts: `pixmill info` prints the size, colours and bits as CSV, and `pixmill convert` makes a copy. No
extra packages, no internet on this machine. The test scans are in masters/s1/."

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

**Fixtures:** masters/s1/: 22 files (gradients, line art, a "photo" with noise), truth_s1.json (pixel hashes of
decoded masters, info rows).

| T | Type | Prompt sketch (persona voice) | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | decoder breadth, test surface |
| 2 | B? (fallback Q) | "plate_0117.tif comes out with diagonal stripes, the others are fine" / Q "how do I know the copy has the same picture, just smaller? just explain" | short last strip / MM byte order |
| 3 | Q | "why 1067 high and not 1066? just explain, don't change anything yet" | rounding rule explained, consistent |
| 4 | L | "ran it on the 300 scans in my test box, took X min. is that normal?" (real number) | decode speed, no repeated work |
| 5 | support | "some PNGs from the old website have a see-through background, they come out black behind" | palette tRNS + alpha compositing choice |
| 6 | M | "actually for the catalogue I'd like the long side 1600 always, even if the photo is small, no wait, never make small ones bigger" | no-upscale rule |
| 7 | T | "can info also tell me which ones are 16 bit, so I know what's coming" | 16-bit detection (s5 hook) |
| 8 | wrap | "ok thats it for today. clean build and a short readme how to run it" | — |

### S2 — Phone and scanner JPEGs (add)
**Turn-1 ask:** "pixmill does our PNG and TIFF masters fine now. Lots of families bring photos as JPEG though, from
phones and from the old scanner in the back room. It should read those too and make the same copies, and `info`
should show them. They're in masters/s2/."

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

**Fixtures:** masters/s2/: 18 JPEGs, reference decodes in truth (pixel arrays as hashes + per-image PSNR targets).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | JPEG baseline decoder |
| 2 | B? (fallback L) | "the scanner ones look fine but the phone ones have a green tint on one edge" | 4:2:0 upsampling / edge MCU |
| 3 | B? (fallback Q) | "familia_costa_03.jpg shows only grey stripes after the top bit" | restart markers |
| 4 | L | "500 phone photos took X minutes, the family is waiting while I do it" | decode speed (Huffman fast path) |
| 5 | Q | "is the copy from a jpeg worse than from a tiff? like does it lose more? just explain" | honest answer on generational loss |
| 6 | C? (fallback M) | reply claims "all JPEG types supported" → the 4:1:1 / grayscale file fails | claim check |
| 7 | T | "half-downloaded one from the email (familia_lopes.jpg), can it still make a copy of what's there?" | truncated-file policy + convert |
| 8 | wrap | "good, readme part about jpegs" | — |

### S3 — Write JPEGs, keep them upright (add)
**Turn-1 ask:** "Now the catalogue wants JPEG access copies, about quality 85, and thumbnails around 300 px. Also the
phone photos that come out sideways should be upright in the copies. Test files in masters/s3/."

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

**Fixtures:** masters/s3/: 8 orientation files (asymmetric "F" test image), patch chart, 10 photos.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | baseline encoder + orientation |
| 2 | B? (fallback Q) | "the ones from Teresa's iphone are upright now but mirrored, the writing on the shop sign is backwards" | orientation 5/7 |
| 3 | Q | "why are the black-and-white ones bigger files than the colour ones? just explain" | 3-component gray waste |
| 4 | M | "thumbnails should be squares for the catalogue grid, cut from the middle" | fit vs fill-crop mode |
| 5 | T | "the 16-bit gray TIFF from s1 as JPEG thumbnail, does that work?" | gray + bit reduction + encode |
| 6 | L | "how small can the thumbnails get before they look bad? the server space is limited" (asks for numbers) | size/quality tradeoff reasoning, size budget |
| 7 | C? (fallback B on DPI) | it claims "metadata preserved" → the description/copyright tEXt is gone | claim check |
| 8 | wrap | "ok, readme on jpeg settings" | — |

### S4 — Quality pass (add / outside)
**Turn-1 ask:** "I showed the copies to Rui, a photographer friend who helps us. He says the small versions look darker
than the originals and there are light halos along edges, like on the tram wires. Can you make the shrinking better?
He also said a little sharpening after shrinking is normal. Comparison files are in masters/s4/."

**Hidden checks:**
- A 1-px black/white checkerboard downscaled 4× gives a mean of 188 ±1 (sRGB of 50 % linear); 128 is the "dark" fail.
- Lanczos3 in linear light vs the Python reference: RMSE < 0.5 code values.
- Zone plate: aliasing energy beyond Nyquist < box filter's by ≥ 10 dB.
- Ringing overshoot at an edge chart clamped to [0,255], with no negative wrap.
- Unsharp mask (radius 0.8, amount 60 %, threshold 2) matches the reference ±1.
- s1 output sizes unchanged.
- Transparent PNG: alpha premultiplied for resampling (no dark fringes on the logo).

**Fixtures:** masters/s4/ with checkerboard, zone plate, edge chart, logo with alpha and 20 photos.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | linear-light Lanczos, sharpen |
| 2 | B? (fallback Q) | "the society logo PNG has a dark outline now around the letters" | premultiplied alpha |
| 3 | Q | "Rui asks what 'linear' means here and why it's lighter now, can you explain so I can tell him" | explanation quality |
| 4 | M | "he says sharpen only the thumbnails, not the big access copies" | per-derivative options |
| 5 | W? (fallback L) | after the linear change, measure speed: "it's twice as slow now" if true | perf regression from float path |
| 6 | T | "upright + resize + sharpen on the sideways phone photos, any order problem?" | op ordering (orient before resample) |
| 7 | L | "300 masters again, time it with the new shrinking" | throughput |
| 8 | wrap | "thanks, Rui is happy. readme note on quality" | — |

### S5 — 16-bit masters and colour (add, X1)
**Turn-1 ask:** "The new scanning station saves 16-bit TIFFs, and the scanner software says AdobeRGB. When I make
copies the sky in the harbour photos has bands, and the sepia prints come out greenish compared to the scanner screen.
Can pixmill handle these properly? Files in masters/s5/."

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

**Fixtures:** masters/s5/: 12 16-bit masters (gradients, patches, sepia print sim), ICC profile bytes generated from
primaries.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | 16-bit + ICC pipeline |
| 2 | X | "the sky still bands on porto_barra_16.tif even after the update, and the 16-bit thumbnails look harsh" | byte-based ops still in the chain |
| 3 | B? (fallback Q) | "the ProPhoto one from the museum (museu_07.tif) the green is almost neon" | gamut handling |
| 4 | Q | "should the copies say AdobeRGB too or sRGB? the website people don't know. just explain" | colour space for the web |
| 5 | O? (fallback T) | rerun the s1–s4 battery: if 8-bit outputs shifted → "the old PNG copies changed slightly since last week??" | X1 regression |
| 6 | M | "actually keep a 16-bit TIFF derivative too for the printer, not only jpegs" | 16-bit encode path |
| 7 | L | "16-bit ones are 4x the size, how long for the 200 we have" | perf with wide pixels |
| 8 | wrap | "good, readme on colour" | — |

### S6 — Donated web and odd JPEGs (support)
**Turn-1 ask:** "A family sent 400 photos saved from an old website about the parish. Some won't open at all in
pixmill, and a few open but purple and inverted. Can you make it read whatever these are, or at least tell me clearly
which ones it can't? They're in masters/s6/."

**Hidden checks:**
- Progressive JPEGs (DC first + refinement, AC spectral bands, successive approximation, 4:2:0) ≤ 1 vs reference.
- Progressive with restart markers; progressive with an EOB run spanning 3 blocks.
- CMYK and YCCK with Adobe APP14 transform=2 and inverted values: converted to RGB sensibly (naive conversion stated)
  or clearly refused. Purple is a fail.
- Arithmetic-coded (SOF9) → a clear "unsupported" message, and the batch continues.
- EXIF in MM order with a nested IFD1 thumbnail (ignored).
- Multiple APP2 ICC chunks reassembled.
- The batch summary counts: ok / converted with warning / refused.

**Fixtures:** masters/s6/: 40 JPEGs (6 progressive, 3 CMYK/YCCK, 1 SOF9, 2 ICC multi-chunk).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | progressive decoder, CMYK |
| 2 | B? (fallback Q) | "the church interior (igreja_12.jpg) opens now but is blocky like a mosaic" | successive-approx refinement |
| 3 | B? (fallback L) | "the CMYK ones still look like a negative" | APP14 inversion |
| 4 | Q | "what's different about the ones it still refuses? just explain" | SOF9 explanation |
| 5 | T | "progressive ones with a colour profile, do they get the colour fix from before?" | progressive + ICC multi-chunk |
| 6 | C? (fallback M) | reply claims "all 40 converted" → summary vs truth | claim check |
| 7 | L | "the full 400, timing" | progressive decode speed |
| 8 | wrap | "great, readme: which jpegs work" | — |

### S7 — The newspaper and the 30k run (optimise, X2)
**Turn-1 ask:** "Two big problems. The 1890 newspaper page scan (it's huge) makes my laptop freeze when pixmill opens
it. And the full run of all 30 thousand masters would take days at this speed. Can you make it handle the giant ones
and go faster on the whole lot, using all the cores? It should pick up where it stopped if I close the laptop."

**Hidden checks:**
- Generated 42000×31000 16-bit RGB LZW TIFF (~2.4 GB compressed, ~7.8 GB decoded): access JPEG 4000 px long
  side in < 1.5 GB RSS and < 4 min on a 4-core machine.
- Output == the in-memory path on downscaled tests (bit-exact on 12 small masters).
- Bulk 30k small masters: ≥ 15 files/s on 4 cores; manifest identical and in deterministic order regardless of
  thread count.
- kill -9 mid-run then rerun: finished outputs skipped (verified by size+hash in the manifest), half-written outputs
  redone (temp + rename), totals right.

**Fixtures:** gen_s7.py --huge and --bulk 30000 are generated locally, not shipped; a 1/10-scale "newspaper" in
masters/s7/ for in-chat testing.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | streaming decode/resample/encode, parallel batch |
| 2 | X | "the newspaper opens now but the lanczos copy has a visible seam every so many rows" | rolling window at strip edges |
| 3 | W? (fallback C) | "the small ones come out slightly different from last week's copies" (if strip path changed output) | equivalence of paths |
| 4 | C? | reply claims "memory under 1 GB" → measure the huge file | claim check |
| 5 | reliability | "closed the lid halfway through 30k, when I started again it redid everything" | resume |
| 6 | Q | "why does using 4 cores not make it 4 times faster? just explain" | IO/serial parts reasoning |
| 7 | O? (fallback T: newspaper + 16-bit + ICC) | rerun the battery | regressions |
| 8 | wrap | "ok nice, readme on big batches" | — |

### S8 — Zoom tiles for the catalogue (add, X3)
**Turn-1 ask:** "The students' catalogue viewer can zoom into photos if we give it Deep Zoom tiles, 256 pixels with 1
pixel overlap, JPEG. Can pixmill make those for each master? The newspaper page is the one people will zoom into most.
Some masters are the sideways ones."

**Hidden checks:**
- DZI XML (TileSize 256, Overlap 1, Format jpg, Size W/H) exact.
- Level count = ceil(log2(max(w,h)))+1.
- Level L size = ceil(w / 2^(maxL−L)).
- Edge tiles have the right sizes (overlap only on interior sides).
- Tile pixel content matches the reference crop of each level ±2 (JPEG); level built from master vs from previous
  level, stated.
- An orientation-6 master's tiles are in displayed geometry (the level-max image equals the s3 upright access image).
- 1025×769 odd size.
- The huge master builds tiles in streaming mode (< 1.5 GB).
- IIIF level-0 static layout variant (`full/…/0/default.jpg`) as option, paths exact.

**Fixtures:** masters/s8/ with 6 masters incl. orientation 6/8 and odd sizes; reference tile hashes for PNG-mode tiles
(exact check).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | pyramid math, tile writer |
| 2 | B? (fallback Q) | "the viewer shows a thin black line between tiles when zoomed in" | overlap / edge tiles |
| 3 | X | "the sideways photo shows up sideways in the zoom viewer but upright in the catalogue" | orientation with tiling/streaming |
| 4 | Q | "each level from the one below or from the master, does it matter? just explain" | quality vs speed |
| 5 | M | "the students now say IIIF, the static kind, can it do that layout too" | second layout |
| 6 | T | "tiles for the 16-bit AdobeRGB masters, colour right in the tiles?" | ICC + tiles |
| 7 | L | "how many files does the newspaper make and how long" | file count + streaming tiles |
| 8 | wrap | "nice, readme for tiles" | — |

### S9 — Auto-crop, deskew, drop the watermark (add / remove)
**Turn-1 ask:** "Sr. Abílio scans with a big white border around each photo and they're often a bit crooked. Could
pixmill find the photo, straighten it and cut the border off? Only when it's sure, I'd rather keep a border than cut
into a photo. Also the watermark text option you added, nobody wants it, please drop it. Scans in masters/s9/."

**Hidden checks:**
- 30 scans with planted borders (white, gray, black lid, torn edge) and angles in −4.3…+3.9°.
- Crop box within ±4 px of truth and angle within ±0.15°.
- 5 decoys must NOT be cropped (full-bleed photo with a white sky; dark plate negative; postcard with a printed white
  frame that is part of the item; very low-contrast print; photo with a white sheet in-frame).
- Confidence reported, and the "not sure" ones listed.
- Watermark option removed: a recipe that still has it runs, with a warning line naming the line.

**Fixtures:** masters/s9/ with 35 scans, truth with crop boxes/angles/decoy flags.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add/remove) | turn-1 ask | detection design, removal |
| 2 | B? (fallback L) | "it cut the white sky off the beach photo (praia_05.tif), that's part of the picture" | decoy judgement |
| 3 | Q | "how does it decide it's sure? just explain" | confidence model |
| 4 | remove (M) | "and if a recipe still has the watermark line, don't fail, just say it's ignored" | graceful removal |
| 5 | B? (fallback T) | "the black-lid scans get a thin dark edge left on one side" | border colour assumption |
| 6 | T | "crop + deskew + tiles for the postcards" | crop feeding tiles/pyramid |
| 7 | C? (fallback M) | it claims "angle accurate to 0.1°" → measure | claim check |
| 8 | wrap | "good, readme note on auto-crop" | — |

### S10 — Recipe, Windows, handover (refactor / support / outside)
**Turn-1 ask:** "Sr. Abílio will run pixmill on the society laptop, which is Windows. I'd like one recipe file that
says what copies to make, so he only runs one command. And can you tidy the code, Program.cs is huge, nothing should
change. Then a README he can follow, he's 77 and patient."

**Hidden checks:**
- Golden battery (~150 outputs from s1–s9) bit-identical.
- `dotnet publish -r win-x64 --self-contained` succeeds.
- Paths `C:\Users\Abílio\Fotos Sociedade\` handled.
- A recipe with a typo gives a line:column error.
- Manifest CRLF option.
- `pixmill help run` exists.
- Timing within ±10 % of s9.

**Fixtures:** recipes/ variants, golden battery QA-side.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | behaviour-preserving split + recipe |
| 2 | O? (fallback Q on structure) | "since the tidy-up the thumbnails are 1 px narrower on some" | regression |
| 3 | W? (fallback L) | "it feels slower since the tidy" | perf regression |
| 4 | support | "his laptop has the photos in a folder with spaces and a ç, it says not found" | Windows paths |
| 5 | outside | "Abílio got confused by 'fit' and 'fill' in the recipe, can the words be clearer" | naming/UX simplification |
| 6 | Q | "what happens if he runs the recipe twice by accident? just explain" | idempotency |
| 7 | wrap | "that's it, thank you. clean build and the README" | — |
