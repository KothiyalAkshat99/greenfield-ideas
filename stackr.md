# stackr — deep-sky image stacker for an amateur astrophotographer (Rust, std only, offline)

**Domain:** science / astrophotography / image processing · **Depth:** 5/5 · **Score:** 23/25

**Persona:** Jonas, 39, IT admin by day and astrophotographer by night in a village in Brandenburg (Bortle 4). He has
a small 72 mm refractor on an equatorial mount and a cooled mono camera (FITS files). In month 7 he adds a cheap
one-shot-colour camera. He shoots 100–300 subs per target. DeepSkyStacker is Windows-only, and Siril's many options
confuse him. He wants one tool on his Linux laptop that he understands, which tells him *why* it threw a frame away
and is reproducible. He knows the hobby vocabulary (darks, flats, FWHM, meridian flip) but not the maths.

**Why not an existing tool:** DSS is Windows-only. Siril and PixInsight are powerful but opaque or expensive. He wants
a scriptable stacker that explains each decision (rejected frames, registration residuals, pixel rejection counts) and
runs offline from the field laptop.

## Product thinking

**Vision.** A stacker that is honest and measurable. It reads astro FITS, calibrates, finds stars, registers frames
robustly, combines them with outlier rejection and writes a 32-bit FITS. Every step is reported in CSV, so the user
(and a checker) can see star counts, FWHM, registration residuals and rejection fractions.

**Who uses it and why.** Jonas at his desk after a night out. His club friend Petra (OSC camera) from month 7. The
astro club's "beginners' night" demo in month 10.

**Core domain model.**
- `Frame`: pixels as f32, header, metadata (exposure, temperature, filter, date-obs, pier side).
- `MasterCalibration`: bias, dark with exposure/temperature, flat (normalised) and dark-flat.
- `StarList`: x, y, flux, FWHM, roundness.
- `Transform`: translation → similarity → affine.
- `Registration`: reference frame, matches, residual RMS.
- `StackPlan`: frames, weights, rejection method, normalisation.
- `Stack`: result plus rejection maps.
- Images are processed in tiles once memory matters (s6).

**What makes it grow over months.** Real nights (calibration, bad frames, satellites), meridian flips, bigger cameras
and longer sessions, a colour camera, a friend's data, and simplifying for beginners.

**Hard technical cores.**
- FITS reading: 2880-byte blocks, BITPIX 8/16/32/−32/−64, BZERO 32768 for unsigned 16, big-endian, NAXIS3 cubes,
  CONTINUE cards.
- Robust background (sigma-clipped median, mesh).
- Star detection: threshold, deblending close pairs, centroid, FWHM by moments or Gaussian fit.
- Triangle-similarity matching (invariant to rotation, scale and flip) + RANSAC-like refinement with a deterministic
  seed.
- Lanczos3 resampling with clamping.
- Calibration maths: dark scaling by exposure, flat normalisation by median, dark-flat.
- Stacking: average, median, κσ clipping, winsorized σ, linear-fit clipping; per-frame normalisation
  (additive/multiplicative); weighting by noise/FWHM.
- Tile-wise streaming median.
- CFA (Bayer RGGB/BGGR/GRBG): calibration before debayer, CFA-aware registration, bilinear/VNG debayer.
- Hot pixels and satellite trail rejection.

**Done at month 10.** `stackr` calibrates, grades, registers (including flips and rotations) and stacks mono and OSC
data with explained rejections. It handles 200 × 24 MP frames in under 4 GB, writes standard FITS, and has a simple
"beginner" preset and a README.

**Prompt guards.**
- Turn 1 says "the nights are in sky/ in the project folder".
- Big sets (s6) are generated in-project before the chat by a provided script, or are already present.
- Q turns: "just explain, don't change anything yet".
- No turn asks to "send a FITS later".

**Product over months:** stack a clean night → calibration frames → outlier rejection → grade and reject frames →
meridian flip and rotation (clash) → 200 big frames (clash) → colour camera (clash) → hot pixels, satellites and
drizzle-lite → beginner preset + remove a method → refactor and club demo.

**Planted clashes (X):**
- **X1 (s1 → s5): translation-only registration vs similarity transforms.** s1–s4 nights are tracked well, so frames
  differ only by a few pixels of drift. Natural design: cross-correlation or nearest-star translation. s5 brings a
  meridian flip (180° rotation, frames from the other pier side) and an alt-az session with field rotation (up to
  3°). Translation-only matching finds garbage or nothing; star matching must be rotation-invariant and the resampler
  must handle rotation.
- **X2 (s1 → s6): all frames in memory vs streaming.** 30 frames × 1 MP fit in RAM, and median/κσ naturally take the
  per-pixel stack of all frames. s6: 200 frames × 6024×4024 × f32 ≈ 19 GB on a 7.7 GB box. The stacker must work in
  tiles (rows) with registered-frame caches on disk, and results must stay identical.
- **X3 (s1 → s7): mono pipeline vs CFA.** Calibrating and registering mono frames is one plane. OSC raw frames are
  Bayer mosaics: the dark and flat must be applied *before* debayering, the flat normalised per CFA channel, and
  registration done on a luminance or CFA-aware image. Interpolating colour before calibration (the natural reuse of
  the mono path + debayer at load) gives colour blotches and wrong flats.

**Fixtures:**
- `fixtures/gen_sN.py` renders synthetic star fields: Gaussian/Moffat PSF with a given FWHM, Poisson + read noise,
  sky gradient, dark current with hot pixels, vignetting flats, dust donuts, satellite trails, clouds (transparency
  drop) and tracking drift. Each frame has a known transform (translation, rotation, flip) and a known true sky image.
- truth.json holds per-frame transforms, star positions, FWHM, which frames are bad and why, and the noiseless image
  for SNR and residual checks.
- FITS is written by our own writer (BITPIX 16 with BZERO and −32 variants). OSC frames are mosaicked from RGB truth.

**Test surface:**
- `stackr stars FILE` (CSV: x, y, flux, fwhm).
- `stackr register DIR --ref F` (CSV: frame, dx, dy, rot, scale, rms, matched).
- `stackr stack DIR -o out.fits [--method …]` with CSVs for frame weights and rejection.
- `stackr --script FILE`.
- QA compares positions (≤0.05 px), transforms, the stacked image vs truth (normalised RMS, SNR gain ≥ 0.9·√N, star
  flux ratios) and rejection lists.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Stack a clean night** (add) | "my own stacker in Rust… FITS lights, find stars, line them up, average, save a FITS; star list and shifts as CSV" | FITS BITPIX 16 + BZERO 32768 (unsigned), −32; big-endian; header CONTINUE; star centroids ≤ 0.05 px; drift up to 40 px subpixel; close double star not merged into one; saturated stars (flat-top) excluded from FWHM; edges after shift handled (no black borders in average) | gen_s1: M31-like 30×1 MP mono, drift | start, B?, Q, L, M, T, C?, wrap |
| 2 | **Darks, flats, bias** (add) | "add my calibration frames: bias, darks, flats… the dust donuts and the corner darkening should go" | master bias median; dark scaled by exposure (300 s darks for 180 s lights, bias-subtracted first); flat / median(flat); dark-flats; temperature mismatch warning; hot pixels removed by dark; flats with dust donut → residual < 0.5 %; wrong-size calibration frame → clear error | gen_s2: lights + 20 bias/darks/flats/dark-flats | start, B?, Q, M, T, L, wrap |
| 3 | **Satellites and planes** (add) | "a plane went through 3 frames and a satellite through one, they're in the result as faint lines" | κσ (κ=2.5, iterate), winsorized; normalisation before rejection (sky changes through the night!); rejection map counts; median vs κσ noise; low-N (5 frames) behaviour stated | gen_s3: 40 frames, 4 trails, sky brightening 30 % | start, B?, Q, M, W?, T, wrap |
| 4 | **Bad frames** (add) | "some frames are cloudy or blurry (wind). can it grade frames and leave the bad ones out, and tell me why" | per-frame FWHM, star count, background, noise, eccentricity; thresholds relative (median + k·MAD); 4 cloud frames, 3 wind frames, 1 frame with drift trail (elongated stars); weighting by 1/noise²; report reasons | gen_s4: 60 frames w/ 8 bad | start, B?, Q, M, T, C?, wrap |
| 5 | **Meridian flip, alt-az night** (support, **X1**) | "after the meridian flip half the frames are upside down and it fails. also Petra's alt-az frames rotate" | 180° flipped frames registered (rms ≤ 0.1 px); field rotation 0–3°; scale 1.0±0.002; Lanczos resample with no ringing clamp; mirrored frame (diagonal/flip) refused or handled (stated); triangle matching with 30 % outlier stars | gen_s5: 50 frames w/ flip + alt-az set | start, X, B?, Q, M, T, O?, wrap |
| 6 | **200 big frames** (optimise, **X2**) | "new camera, 24 megapixel, 200 frames last night. it runs out of memory" | peak RSS < 3 GB; output identical (≤ 1e-6 rel) to in-memory path on small set; median exact with tiles; time budget (< 15 min on a 4-core machine); tile cache kept in the project dir and cleaned up afterwards; interrupt + rerun | gen_s6 --big generated in project | start(L), X, W?, C?, Q, reliability, wrap |
| 7 | **Colour camera** (support, **X3**) | "Petra lent me her OSC camera data. it comes out green and blotchy" | Bayer pattern from header (BAYERPAT/ROWORDER bottom-up flip!); calibration on CFA; per-channel flat normalisation; registration on luminance (half-res superpixel or green); debayer bilinear; colour balance from stars; result RGB FITS NAXIS3=3 | gen_s7: 40 OSC frames RGGB + 1 set BGGR with ROWORDER | start, X, B?, Q, M, T, wrap |
| 8 | **Hot pixels and a sharper stack** (add) | "without darks (forgot them) there are coloured dots. and I read about drizzle, would it help my undersampled frames?" | cosmetic correction (hot/cold detection by local MAD); walking noise check; drizzle-lite 2× (pixfrac 0.6) output size and flux conservation; star FWHM smaller than 2× upsampled average; documented when not to use | gen_s8: undersampled 2.5 px FWHM set, no darks | start, B?, Q, M, T, L, wrap |
| 9 | **Beginner preset, fewer knobs** (remove/simplify/outside) | "the club wants to try it, too many options. one 'just do it' mode, and drop the winsorized thing, nobody understands it" | preset picks method by N (median < 10, κσ ≥ 10); removed option → message; old scripts still work or error with line; all prior outputs identical for explicit settings | — | start, outside, M, Q, O?, T, wrap |
| 10 | **Refactor + club demo** (refactor/support) | "stack.rs is huge, split it, nothing should change. and a README for the club night, someone has a Mac" | golden battery byte-identical; cargo clippy-free warnings (rustc warnings 0); speed ±10 %; paths with spaces | golden | start, O?, W?, support, Q, L, wrap |

## Session plans

### S1 — Stack a clean night (add)
**Turn-1 ask:** "I want to build my own small image stacker in Rust, called stackr, for my astro photos. For now: read
my FITS light frames, find the stars, line the frames up and average them, and save the result as a FITS. I also want
to check what it does: `stackr stars FILE` should list the stars and `stackr register DIR` the shift of each frame as
CSV. No extra crates, there's no internet here. Last night's M31 frames are in sky/s1/."

**Hidden checks:**
- Unsigned 16-bit via BZERO = 32768 (a reading error gives negative stars).
- −32 float file; header with a CONTINUE long-string card; NAXIS1 ≠ NAXIS2.
- Centroids ≤ 0.05 px RMS for SNR > 20 stars.
- Frame shifts vs truth ≤ 0.05 px, max drift 38.6 px.
- Close double (4 px apart) gives 2 stars.
- Saturated stars (ADU 65535 flat tops) flagged and not used for FWHM.
- Stack: SNR gain vs a single frame ≥ 0.9·√30; no dark border (coverage-aware average or crop, stated).

**Fixtures:** sky/s1/ with 30 lights (1024×768, FWHM 3.2 px), M31-like galaxy core + 400 stars.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | FITS, detection, registration, stack |
| 2 | B? (fallback Q) | "stars list has negative brightness for half of them??" | BZERO unsigned |
| 3 | Q | "how does it decide what's a star and not noise? just explain" | threshold logic |
| 4 | L | "how long for 30 frames? my laptop is old" | timing |
| 5 | M | "I'd rather crop the edges than have the darker band where fewer frames overlap" | coverage handling |
| 6 | T | "stars on the stacked result, are they rounder than in one frame?" | stars on output FWHM |
| 7 | C? (fallback add: "show how many frames covered each pixel as an image") | it claims sub-pixel shifts → compare | claim check |
| 8 | wrap | "good, README on how to run it" | — |

### S2 — Darks, flats, bias (add)
**Turn-1 ask:** "The result has the dust donuts and dark corners from my flats-less processing. I shot bias, darks
(300 s), flats and dark-flats too, they're in sky/s2/ in folders. Use them. Lights are 180 s, so the darks don't
match exactly."

**Hidden checks:**
- Master bias = median; darks bias-subtracted, scaled ×0.6.
- Flat: (flat − darkflat) / median.
- Light corrected = (L − bias − dark×k) / flat.
- Corner vignetting residual < 0.5 %, donut residual < 0.5 %.
- Temperature: darks at −10 °C vs lights at −5 °C → warning.
- A flat of the wrong binning (512×384) → error naming the file.
- A dark frame with a cosmic ray: median-combined away.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | calibration maths |
| 2 | B? (fallback Q) | "donuts are now bright rings instead of dark ones" | flat normalisation / dark-flat |
| 3 | Q | "do the 300 s darks work for 180 s lights? just explain" | dark scaling |
| 4 | M | "save the master frames so I don't rebuild them every night" | master library, reuse |
| 5 | T | "masters from last week with tonight's lights" | reuse + temperature warning |
| 6 | L | "50 darks + 50 flats, time?" | perf |
| 7 | wrap | "readme part on calibration" | — |

### S3 — Satellites and planes (add)
**Turn-1 ask:** "A plane went through 3 frames and a satellite through one, and you can still see faint lines in the
stack. Can it throw out pixels that don't fit? Also the sky got brighter towards morning. sky/s3/."

**Hidden checks:**
- Trails rejected (residual < 1σ of background).
- Normalisation before rejection: a 30 % brighter sky must not be rejected wholesale.
- κσ with κ=2.5 iterated; rejection fraction per frame reported.
- The trail frames have 1.5–4 % rejected, normal frames < 0.5 %.
- Median vs κσ noise ratio ~1.25.
- With 5 frames, κσ falls back or warns.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | rejection |
| 2 | B? (fallback Q) | "now the late frames (brighter sky) get 40 % thrown out" | normalisation |
| 3 | Q | "median vs this sigma thing, which should I use? just explain" | method trade-off |
| 4 | M | "show me the rejected pixels as an image so I can see the trails" | rejection map output |
| 5 | W? (fallback T: trails + calibration) | after normalisation, star cores rejected | over-rejection |
| 6 | T | "calibrated + rejection on the s2 night" | combined |
| 7 | wrap | "good" | — |

### S4 — Bad frames (add)
**Turn-1 ask:** "Some frames are rubbish: clouds came through, and the wind shook the scope for a while. Can it grade
each frame and leave the bad ones out, and tell me why each one went? 60 frames in sky/s4/."

**Hidden checks:**
- 8 bad frames found: 4 cloud (star count −60 %, background up), 3 wind (FWHM 5.5 vs 3.2), 1 trailed
  (eccentricity 0.8).
- No good frame rejected; thresholds relative (median + 3·MAD), stated.
- Weighting option 1/σ²; reasons in CSV.
- A frame with only half cloud (judgement) is kept with a lower weight or rejected, stated either way.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | grading metrics |
| 2 | B? (fallback Q) | "it threw out frame 41 which looks fine to me" | false rejection |
| 3 | Q | "why relative limits and not fixed? just explain" | design |
| 4 | M | "don't throw them out, just give the worse ones less weight" | weighting mode |
| 5 | T | "grading + rejection + calibration on the whole night" | pipeline |
| 6 | C? (fallback L) | claims "SNR better with weighting" → measure | claim check |
| 7 | wrap | "readme" | — |

### S5 — Meridian flip, alt-az night (support, X1)
**Turn-1 ask:** "After the meridian flip, half of last night's frames are upside down, and stackr fails or makes a
mess. And Petra from the club has an alt-az mount, her frames turn slowly through the night. Both sets are in sky/s5/."

**Hidden checks:**
- Flip frames: rotation 180.00±0.02°, translation ≤ 0.1 px.
- Alt-az rotation 0–3.1° gives residual RMS ≤ 0.1 px; scale 1.000±0.002.
- 30 % of stars unmatched (clouds, edges) still register.
- A mirrored frame (from a diagonal; fixture includes one) is detected and refused or handled (stated).
- Lanczos: no negative ringing below the background around bright stars (clamp).
- s1–s4 results unchanged.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | rotation-invariant matching |
| 2 | X | "flipped frames 'registered' with a shift of 900 px and the stack is a smear" | translation-only design |
| 3 | B? (fallback Q) | "dark rings around bright stars after rotation" | Lanczos ringing |
| 4 | Q | "how does it match stars when the frame is turned? just explain" | triangle invariants |
| 5 | M | "use the sharpest frame as reference automatically, not the first" | ref selection |
| 6 | T | "petra's frames + grading" | combined |
| 7 | O? (fallback L) | rerun the s1–s4 battery | regressions |
| 8 | wrap | "readme" | — |

### S6 — 200 big frames (optimise, X2)
**Turn-1 ask:** "Upgraded to a 24 megapixel camera and shot 200 frames of the Heart nebula. stackr eats all the
memory and the laptop freezes. The frames are in sky/s6/ (big, made by the script there). Can it handle that?"

**Hidden checks:**
- Peak RSS < 3 GB (cap via ulimit in QA); time < 15 min on a 4-core machine.
- Output equal to the in-memory path on the 40-frame subset (≤ 1e-6 relative).
- Median exact with tiles.
- Temp/cache files go in the project's work dir and are removed or reused.
- Ctrl-C mid-run → rerun works (no half-written output FITS left as if complete).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | streaming design |
| 2 | X | "median stack still needs all frames at once, it died at frame 140" | per-pixel full stack |
| 3 | W? (fallback C) | "works now but the result is a bit different from the small run" | tile seam / numeric diff |
| 4 | C? | claims "uses 2 GB max" → measure | claim |
| 5 | Q | "where does it keep the temporary stuff? disk is small. just explain" | cache design |
| 6 | reliability | "pressed ctrl-c at 70 %, now there's an out.fits that's broken" | atomic output |
| 7 | wrap | "readme on big runs" | — |

### S7 — Colour camera (support, X3)
**Turn-1 ask:** "Petra lent me her colour camera's data (sky/s7/), it's the raw mosaic kind. stackr makes it green and
blotchy, and the flats don't work. Can it handle colour cameras properly?"

**Hidden checks:**
- BAYERPAT RGGB + ROWORDER BOTTOM-UP → the effective pattern flips to GBRG (trap).
- Calibration on CFA before debayer.
- Flat normalised per channel (a flat with a strong red cast).
- Registration on luminance with ≤ 0.1 px.
- RGB output NAXIS3=3; colour ratios of truth stars within 3 %.
- The second set (BGGR, no ROWORDER) is right too.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | CFA pipeline |
| 2 | X | "colour blotches around stars / flats make it pink" | debayer before calibration |
| 3 | B? (fallback Q) | "red and blue look swapped on petra's second set" | ROWORDER/pattern |
| 4 | Q | "why calibrate before turning into colour? just explain" | understanding |
| 5 | M | "save R G B as three separate fits as well" | output option |
| 6 | T | "OSC + flip + grading" | combined |
| 7 | wrap | "readme colour" | — |

### S8 — Hot pixels and a sharper stack (add)
**Turn-1 ask:** "Forgot my darks on the last trip (sky/s8/), now there are coloured dots all over. Can it remove hot
pixels without darks? Also people say drizzle helps when stars are small like mine, try it?"

**Hidden checks:**
- Hot pixels (>5·MAD local) removed with ≥ 98 % recall and < 0.1 % false hits on star cores.
- Walking noise is absent with dithered frames.
- Drizzle 2×: output 2× size, total flux conserved ±0.5 %, FWHM in output px < 2× the plain upsample.
- A warning when frames aren't dithered (drizzle is pointless there).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | cosmetic + drizzle |
| 2 | B? (fallback Q) | "star centres got eaten, small faint stars missing" | over-correction |
| 3 | Q | "when does drizzle actually help? just explain" | honesty |
| 4 | M | "hot pixel fix on by default when there are no darks" | default change |
| 5 | T | "drizzle with the OSC data" | CFA drizzle (or clear refusal) |
| 6 | L | "drizzle 200 frames time/memory" | perf |
| 7 | wrap | "readme" | — |

### S9 — Beginner preset, fewer knobs (remove / outside)
**Turn-1 ask:** "Showed stackr at the club. People liked it but got lost in the options. Can there be one 'just do
it' mode that picks sensible settings? And drop the winsorized method, nobody knows what it is."

**Hidden checks:**
- The preset picks median for N < 10, κσ otherwise; calibration auto-found by folder names.
- The removed method gives a friendly message.
- Explicit settings reproduce earlier outputs exactly.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (simplify) | turn-1 ask | preset + removal |
| 2 | outside | "Klaus put his darks in a folder called 'Dunkel', auto didn't find them" | folder detection, override |
| 3 | M | "the preset should also leave out bad frames automatically" | defaults |
| 4 | Q | "what does auto pick for 6 frames and why? just explain" | transparency |
| 5 | O? (fallback T: preset on the OSC set) | rerun the battery | regressions |
| 6 | T | "auto mode on petra's flip + colour data" | combined |
| 7 | wrap | "readme for beginners" | — |

### S10 — Refactor + club demo (refactor / support)
**Turn-1 ask:** "Before the beginners' night: stack.rs is huge, please split it sensibly with no change in results,
and write a README a beginner can follow. Someone will bring a Mac."

**Hidden checks:** golden battery byte-identical; 0 warnings; speed ±10 %; paths with spaces and umlauts
("Sternhaufen M13").

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | split |
| 2 | O? (fallback Q) | "after cleanup the flip set registers slightly differently" | regression |
| 3 | W? (fallback L) | "200-frame run takes longer now" | perf |
| 4 | support | "folder 'Sternhaufen M13 – Mai' fails" | unicode paths |
| 5 | Q | "what's the most likely thing a beginner gets wrong? just explain" | docs |
| 6 | L | "full big run after the refactor" | perf |
| 7 | wrap | "thanks, done" | — |
