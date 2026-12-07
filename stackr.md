# stackr — deep-sky image stacker for an amateur astrophotographer (Rust, cargo, vendored clap/rayon/csv/image, SQLite catalogue from s4, memmap2 from s6, offline)

**Domain:** science / astrophotography / image processing · **Depth:** 5/5 · **Score:** 23/25

**Persona:** Jonas, 39, backend Python developer working remotely for an e-learning company, living in a village in
Brandenburg, Germany (Bortle 4). Astrophotography is his hobby: a 72 mm refractor, a cooled mono camera (FITS), later
a one-shot-colour camera, 100–300 subs per target. DeepSkyStacker is Windows-only and Siril's options confuse him.
Python is his daily language; Rust and image-processing maths are new. Mid-level. He wants to know why every frame was
rejected and wants the same output on every run.

**Why not an existing tool:** DSS is Windows-only. Siril and PixInsight are powerful but opaque or expensive. He wants
a scriptable stacker that explains each decision (rejected frames, registration residuals, pixel rejection counts) and
runs offline from the field laptop. As a developer he wants a Linux CLI he can script, test and read.

## Stack

**Language / toolchain:** Rust 1.100 (edition 2021), cargo, `cargo test --offline` (release profile for the timing
checks).

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| clap 4.5 (derive) | `stars` / `register` / `stack` / `calibrate` subcommands with typed options | `vendor/` (cargo vendor) | s1 |
| rayon 1.10 | per-frame and per-tile parallelism on the 4-core laptop | `vendor/` | s1 |
| csv 1.3 + serde 1 + serde_json 1 | star lists, transforms, rejection and grading CSVs; master sidecars; truth/golden files | `vendor/` | s1 |
| image 0.25 (`png` feature only) | PNG previews: stretched result, coverage and rejection maps Jonas looks at | `vendor/` | s3 (pre-vendored in s1) |
| approx 0.5 (dev) | float assertions in tests | `vendor/` | s1 |
| rusqlite 0.37 (`bundled`) | night catalogue `stackr.db`: frames, grades with reasons, master library; versioned migrations | `vendor/` | s4 |
| memmap2 0.9 + indicatif 0.17 | memory-mapped registered-frame tile caches; progress bar for 120-frame runs | `vendor/` | s6 |
| minijinja 2 | the beginners' `report.html` (static file, no server): thumbnails, frame grades, what was rejected and why | `vendor/` | s9 |

**Kept hand-written (the measurable core):** FITS read/write (BITPIX/BZERO/CONTINUE), background estimation, star
detection and centroiding, triangle matching + robust refinement, Lanczos resampling, calibration maths, all
stacking/rejection/normalisation methods, the tiled median, CFA handling and debayer, cosmetic correction and
drizzle. Deliberately not used: fitsio/cfitsio, imageproc, ndarray/nalgebra. `image` only encodes PNG previews, it
never touches the data that is stacked.

**System libraries (pkg-config):** none (rusqlite bundles SQLite; PNG encoding is pure Rust).

**Vendoring:** Rust recipe (see README, "Stacks and offline dependencies"): `cargo generate-lockfile && cargo vendor vendor > .cargo/config.toml` (no
`-q`). `vendor/`, `target/`, `.cargo-home/` and the tile cache `work/` are gitignored; `Cargo.lock` and
`.cargo/config.toml` are tracked.

**Growth set:** s1 vendors clap, rayon, csv, serde, serde_json, image (png), approx. s4: tester adds rusqlite
(bundled) and re-vendors (tells the model SQLite was added for keeping track of the nights). s6: tester adds
memmap2 and indicatif. s9: tester adds minijinja. Each addition updates Cargo.lock before the session.

**Size:** `vendor/` ≈ 35 MB in s1 (image with only png keeps it small), ≈ 55 MB by s9; `target/` ≈ 150–250 MB with
`[profile.dev] debug = 0` (set in s1; default debug info doubles it); all gitignored. FITS frames are big, so **the
whole `sky/` folder is gitignored**: Jonas's nights (30–60 frames of 1024×768, 47–120 MB each) are copied in before
the session that needs them, and the s6 night (120 × 3096×2080 16-bit ≈ 1.55 GB) is generated into
`sky/2026-11-20_IC1805_newcam/` before s6 (≈ 6 min). Tracked repo < 3 MB: code and small test FITS made by the
project's own tests.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | clap, rayon, csv/serde, image (png only), rusqlite bundled, memmap2, indicatif, minijinja: plain `cargo vendor`; rusqlite bundled and minijinja proven offline in a vendoring pilot |
| Run offline | PASS | local FITS in, FITS/PNG/static HTML out; no server, no plate-solving service, no catalogue download |
| Assets obtainable | PASS | synthetic FITS from a hand-written FITS writer (real header keywords, BZERO, CONTINUE, BAYERPAT/ROWORDER); every transform and defect known. Real amateur subs are not PD, NASA PD imagery is processed JPEG, so none is used |
| Testable objectively | PASS | generator truth: per-frame transforms, sub-pixel star lists, planted bad frames, trail pixels, hot-pixel lists, star colour ratios |
| Size | FIX | s6 was 200 × 24 MP ≈ 9.6 GB; now 120 × 6.4 MP ≈ 1.55 GB generated in-project (gitignored) in ≈ 6 min, RSS cap 1 GB keeps X2 real (3.1 GB float stack); whole `sky/` gitignored; tracked repo < 3 MB |
| Growth | PASS | 10 sessions: stack, calibration, rejection, grading + catalogue, flips, big data, colour, cosmetics/drizzle, beginner preset, club bug list |
| Vendored weight | PASS | vendor ≈ 35–55 MB; target ≈ 150–250 MB with `[profile.dev] debug = 0` |

**Fixes applied:**
- s6 rescaled (120 frames of 3096×2080, 1 GB RSS cap, < 8 min); X2 numbers, Done-at-month-10 and prompts updated.
- `[profile.dev] debug = 0` from s1; target estimate updated.
- Nights now live in dated folders (`sky/2026-10-03_M31/` …) the way capture software names them; prompts follow.
- s10 reshaped from "refactor + club demo" into the club night's collected bug list (NFD Mac folder, 32-bit int
  FITS, one-frame folder, gain mismatch): a stabilisation session that fits a hobbyist after a demo; no refactor.

## Assets

**Where the persona keeps it:** `sky/` inside the project (gitignored), one dated folder per night as the capture
laptop writes them; calibration frames in `Bias/`, `Darks_300s/`, `Flats/`, `DarkFlats/` sub-folders.
**Asset set (kept outside the project, not published):** ≈ 182 MB stored (3 nights, 125 files) + generator for the rest.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| 2026-10-03_M31: 30 lights 1024×768, drift to 38.6 px, double star, saturated stars, one BITPIX −32 + CONTINUE frame | generated (generator script) | 47 MB | s1 FITS, centroids, shifts, determinism |
| 2026-10-11_M31_calibrated: 15 lights + 10 bias/darks/flats/dark-flats, donuts, vignetting, hot pixels, cosmic ray, temp mismatch, wrong-binning flat | generated | 84 MB | s2 calibration maths |
| 2026-12-01_Petra_OSC: 20 RGGB bottom-up OSC lights, 6 red-cast flats, 8 BGGR frames | generated | 52 MB | s7 CFA, ROWORDER, colour ratios |

**Generated at session time (not stored):** s3 planes (61 MB), s4 windy night (91 MB), s5 flip + alt-az (121 MB),
s8 no-darks night (37 MB) — seconds each with the same generator; s6 new-camera night 120 × 3096×2080 ≈ 1.55 GB (≈ 6 min).
s10's club folders (NFD names, BITPIX 32, single frame, gain-200 darks) are small variants made the same way.
**Truth:** per-night JSON with transforms, reference star lists, defects, bad-frame reasons, hot/cold pixel lists.
**Gaps / synthesised stand-ins:** Gaussian PSFs and simple noise; no real sky data (licensing).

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
- `Catalogue` (s4+): SQLite `stackr.db` with nights, frames (path + content hash), grades and reasons, masters
  (kind, exposure, temperature, binning, file), schema version via `PRAGMA user_version`.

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
data with explained rejections. It handles 120 × 6.4 MP frames (a 3 GB float stack) in under 1 GB of RAM, writes standard FITS, keeps a SQLite
catalogue of nights, grades and master frames, and has a simple "beginner" preset that also writes a static HTML
report, plus a README.

**Prompt guards.**
- Turn 1 states that the nights are in `sky/` inside the project folder.
- Big sets (s6) are generated in-project before the session (≈ 1.55 GB, gitignored), so the turn never waits for data.
- Q turns ask for an explanation only, with no code changes yet.
- No turn promises to send a FITS later.
- Turn 1 names the vendored crates (clap, rayon, csv, serde and image are in the project; no internet, so nothing
  else). The environment sets the offline variables from the README's offline-dependencies note. No prompt asks to install anything.

**Product over months:** stack a clean night → calibration frames → outlier rejection → grade and reject frames, kept in a SQLite catalogue
(migration) →
meridian flip and rotation (clash) → 120 big frames (clash) → colour camera (clash) → hot pixels, satellites and
drizzle-lite → beginner preset + HTML report + remove a method → the club night's bug list.

**Planted clashes (X):**
- **X1 (s1 → s5): translation-only registration vs similarity transforms.** s1–s4 nights are tracked well, so frames
  differ only by a few pixels of drift. Natural design: cross-correlation or nearest-star translation. s5 brings a
  meridian flip (180° rotation, frames from the other pier side) and an alt-az session with field rotation (up to
  3°). Translation-only matching finds garbage or nothing; star matching must be rotation-invariant and the resampler
  must handle rotation.
- **X2 (s1 → s6): all frames in memory vs streaming.** 30 frames × 1 MP fit in RAM, and median/κσ naturally take the
  per-pixel stack of all frames. s6: 120 frames × 3096×2080 × f32 ≈ 3.1 GB against a 1 GB RSS cap (the
  laptop is also running the capture software). The stacker must work in
  tiles (rows) with registered-frame caches on disk, and results must stay identical.
- **X3 (s1 → s7): mono pipeline vs CFA.** Calibrating and registering mono frames is one plane. OSC raw frames are
  Bayer mosaics: the dark and flat must be applied *before* debayering, the flat normalised per CFA channel, and
  registration done on a luminance or CFA-aware image. Interpolating colour before calibration (the natural reuse of
  the mono path + debayer at load) gives colour blotches and wrong flats. The s4 catalogue's `masters` table has one
  row per master with no channel notion; per-CFA-channel flat statistics need a schema migration (v1 → v2) that keeps
  the mono masters usable.

**Fixtures:**
- Jonas's `sky/` nights (see Assets) are synthetic star fields: Gaussian PSF with a given FWHM, Poisson + read noise,
  sky gradient, dark current with hot pixels, vignetting flats, dust donuts, satellite trails, clouds (transparency
  drop) and tracking drift. Each frame has a known transform (translation, rotation, flip) and a known true sky image.
- truth.json holds per-frame transforms, star positions, FWHM, which frames are bad and why, and the noiseless image
  for SNR and residual checks.
- FITS is written by our own writer (BITPIX 16 with BZERO and −32 variants). OSC frames are mosaicked from RGB truth.

**Test surface:**
- `stackr stars FILE` (CSV: x, y, flux, fwhm).
- `stackr register DIR --ref F` (CSV: frame, dx, dy, rot, scale, rms, matched).
- `stackr stack DIR -o out.fits [--method …]` with CSVs for frame weights and rejection.
- `stackr --script FILE`; `stackr grades --night N` (from the catalogue, s4); `stackr auto DIR` writes `report.html`
  (s9).
- `cargo test --offline` passes; output FITS of two identical runs are byte-identical (rayon must not change results).
- QA compares positions (≤0.05 px), transforms, the stacked image vs truth (normalised RMS, SNR gain ≥ 0.9·√N, star
  flux ratios) and rejection lists.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Stack a clean night** (add) | own Rust stacker: read FITS lights, find stars, align, average, save a FITS; star list and shifts as CSV; plus a `stackr info` header dump and a stretched PNG preview of the result | FITS BITPIX 16 + BZERO 32768 (unsigned), −32; big-endian; header CONTINUE; star centroids ≤ 0.05 px; drift up to 40 px subpixel; close double star not merged into one; saturated stars (flat-top) excluded from FWHM; edges after shift handled (no black borders in average); two runs give byte-identical FITS (parallel sum order fixed) | sky/2026-10-03_M31/: 30 × 0.8 MP mono, drift | start, B?, Q, L, M, T, C?, B?, wrap | clap, rayon, csv, serde, serde_json, image (png only), approx (dev) in `vendor/`; Cargo.lock tracked; `[profile.dev] debug = 0` |
| 2 | **Darks, flats, bias** (add) | use his bias, darks, flats so dust donuts and corner darkening disappear; masters saved as FITS with their own header and stats CSV; `stackr calibrate` writes calibrated single frames | master bias median; dark scaled by exposure (300 s darks for 180 s lights, bias-subtracted first); flat / median(flat); dark-flats; temperature mismatch warning; hot pixels removed by dark; flats with dust donut → residual < 0.5 %; wrong-size calibration frame → clear error | sky/2026-10-11_M31_calibrated/: 15 lights + 10 each bias/darks/flats/dark-flats + a 2×-binned flat | start, B?, Q, M, T, L, wrap | none new |
| 3 | **Satellites and planes** (add) | plane in 3 frames and a satellite in 1 still show as faint lines in the stack; κσ and winsorized σ selectable, per-frame low/high rejection CSV, then linear-fit clipping | κσ (κ=2.5, iterate), winsorized; normalisation before rejection (sky changes through the night!); rejection map counts; median vs κσ noise; low-N (5 frames) behaviour stated; rejection map as 16-bit PNG, same size, counts match CSV | sky/2026-10-17_M31_planes/: 40 frames, 4 trails, sky +30 % | start, B?, Q, M, W?, T, wrap | none new (image pre-vendored) |
| 4 | **Bad frames, night catalogue** (add, SQLite migration) | cloudy and wind-blurred frames: grade each frame, leave bad ones out, give reasons; `stackr grades` and `stackr nights` read back from the catalogue; manual keep/drop override that survives re-grading | per-frame FWHM, star count, background, noise, eccentricity; thresholds relative (median + k·MAD); 4 cloud frames, 3 wind frames, 1 frame with drift trail (elongated stars); weighting by 1/noise²; report reasons; grades + reasons in `stackr.db`; s2 master sidecars imported once (all masters still found); re-grading a night idempotent; renamed frame keeps its grade (content hash) | sky/2026-10-24_M31_windy/: 60 frames w/ 8 bad + 1 half-clouded, s2 master library copy | start, B?, Q, M, B?, T, C?, wrap | rusqlite (bundled) added by the tester, re-vendored (tells the model SQLite was added for keeping track of the nights) |
| 5 | **Meridian flip, alt-az night** (support, **X1**) | after the meridian flip half the frames are upside down and stacking fails; Petra's alt-az frames rotate; frames grouped by pier side; per-frame residual CSV and a `--max-rms` cut | 180° flipped frames registered (rms ≤ 0.1 px); field rotation 0–3°; scale 1.0±0.002; Lanczos resample with no ringing clamp; mirrored frame (diagonal/flip) refused or handled (stated); triangle matching with 30 % outlier stars | sky/2026-11-02_NGC7000_flip/: 50 frames w/ flip + 30 alt-az (1 mirrored) | start, X, B?, Q, M, T, O?, wrap | none new |
| 6 | **120 big frames** (optimise, **X2**) | new 6 MP camera, 120 frames in one night; stackr runs out of memory; progress bar with ETA; `--dry-run` estimate of memory, disk and time | peak RSS < 1 GB; output identical (≤ 1e-6 rel) to in-memory path on small set; median exact with tiles; time budget (< 8 min on 4 cores); tile cache kept in the project dir and cleaned up afterwards; interrupt + rerun; `--threads` > `RAYON_NUM_THREADS` > all cores | sky/2026-11-20_IC1805_newcam/ (1.55 GB, generated in project) | start(L), X, W?, C?, Q, M, reliability, wrap | memmap2 + indicatif added and re-vendored |
| 7 | **Colour camera** (support, **X3**) | Petra's OSC camera data comes out green and blotchy; RGB PNG preview; colour balance from stars | Bayer pattern from header (BAYERPAT/ROWORDER bottom-up flip!); calibration on CFA; per-channel flat normalisation; registration on luminance (half-res superpixel or green); debayer bilinear; colour balance from stars; result RGB FITS NAXIS3=3; catalogue schema v2 (per-channel flat stats), mono masters still used | sky/2026-12-01_Petra_OSC/: 20 OSC RGGB bottom-up + 6 red-cast flats + 8 BGGR | start, X, B?, Q, M, T, O?, wrap | none new |
| 8 | **Hot pixels and a sharper stack** (add) | darks forgotten, coloured dots everywhere; asks whether drizzle helps his undersampled frames; bad-column repair, hot/cold pixel list CSV, drizzle weight map | cosmetic correction (hot/cold detection by local MAD); walking noise check; drizzle-lite 2× (pixfrac 0.6) output size and flux conservation; star FWHM smaller than 2× upsampled average; documented when not to use | sky/2027-01-09_M13_no_darks/: 24 dithered frames, FWHM 1.6 px, hot/cold pixels | start, B?, Q, M, T, L, wrap | none new |
| 9 | **Beginner preset, fewer knobs** (remove/simplify/outside) | club wants to try it but finds too many options: one automatic mode, drop the winsorized method nobody understands; report shows integration time and frames used; auto prints what it chose and why | preset picks method by N (median < 10, κσ ≥ 10); removed option → message; old scripts still work or error with line; all prior outputs identical for explicit settings; `report.html` lists every frame with grade/reason exactly as the CSV, file names HTML-escaped | — | start, outside, M, Q, B?, O?, T, wrap | minijinja added and re-vendored |
| 10 | **The club night's bug list** (stabilisation/support) | club members' failures on their own data: a Mac folder, a camera writing 32-bit ints, a one-frame folder, darks at a different gain; a `stackr doctor` folder check; BITPIX −64 frames | NFD Mac folder `Sternhaufen M13 – Mai`; BITPIX 32 ints; one-frame folder no panic; GAIN mismatch warning; golden battery byte-identical; speed ±10 % | club members' folders (generated variants), golden | start, B?, support, outside, O?, Q, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

### S1 — Stack a clean night (add)
**Turn-1 intent:** wants a small Rust image stacker `stackr` for his astro photos. First scope: read FITS light
frames, find stars, align the frames, average them, save the result as FITS. Checkable output: `stackr stars FILE`
lists stars and `stackr register DIR` gives each frame's shift, both as CSV. He also wants `stackr info FILE` to show
a frame's size, bit depth, exposure and date from the header, and a stretched PNG preview of the stacked result so he
can look at it without other software. clap, rayon, csv, serde and image are vendored; no internet, nothing else. Star
finding and the maths must be in the project's own code, not a library. Last night's M31 frames are in
`sky/2026-10-03_M31/`.

**Deps before this session:** clap, rayon, csv, serde, serde_json, image (png only), approx (dev) in `vendor/`; Cargo.lock tracked.

**Hidden checks:**
- Unsigned 16-bit via BZERO = 32768 (a reading error gives negative stars).
- −32 float file; header with a CONTINUE long-string card; NAXIS1 ≠ NAXIS2.
- Centroids ≤ 0.05 px RMS for SNR > 20 stars.
- Frame shifts vs truth ≤ 0.05 px, max drift 38.6 px.
- Close double (4 px apart) gives 2 stars.
- Saturated stars (ADU 65535 flat tops) flagged and not used for FWHM.
- Stack: SNR gain vs a single frame ≥ 0.9·√30; no dark border (coverage-aware average or crop, stated).
- Running `stack` twice gives byte-identical out.fits (rayon reductions in a fixed order, or per-pixel sums that do
  not depend on scheduling).
- (new) `stackr info` on frame 8 shows NAXIS1 1024, NAXIS2 768, BITPIX −32, EXPTIME and DATE-OBS equal to the header,
  and the CONTINUE long string joined in full.
- (new) Output FITS header carries NCOMBINE = 30 and the summed EXPTIME of the 30 lights (truth.json).
- (new) Preview PNG has the same width/height as out.fits, is 8-bit, < 1 % of pixels at 255 and < 1 % at 0, and
  the M31 core pixel is brighter than the background median.

**Stretch (driver pulls if the model finishes early):** `--exclude 8,12` to leave frames out [output equals a stack
of the other 28; NCOMBINE = 28]; star list as a DS9 region file [one circle per CSV row, FITS 1-based coordinates =
CSV + 1]; `--crop` to the area every frame covers [output size = 1024×768 minus the max drift in x and y from truth];
median combine as an option [median/average noise ratio 1.2–1.3].

**Fixtures:** sky/2026-10-03_M31/ with 30 lights (1024×768, FWHM 3.2 px), M31-like galaxy core + 400 stars, frame 8 saved as BITPIX −32 with a CONTINUE card.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | FITS, detection, registration, stack |
| 2 | B? (fallback Q) | half the star list has negative brightness | BZERO unsigned |
| 3 | Q | how it tells a star from noise; explanation only | threshold logic |
| 4 | add+L | stretched PNG preview of the result; run time for 30 frames on his old laptop | preview PNG size/stretch; timing |
| 5 | M | prefers cropped edges over the darker band where fewer frames overlap | coverage handling |
| 6 | T | whether stars in the stack are rounder than in a single frame | stars on output FWHM |
| 7 | C? (fallback add: an image of how many frames covered each pixel) | it claims sub-pixel shifts → compare | claim check |
| 8 | B? (fallback Q: whether results are the same every run, explanation only) | two runs of the same stack give out.fits files with different checksums | rayon parallel float reduction order |
| 9 | wrap | README on how to run it | — |

### S2 — Darks, flats, bias (add)
**Turn-1 intent:** the result shows dust donuts and dark corners because it was processed without flats. He also shot
bias, 300 s darks, flats and dark-flats, in sub-folders of `sky/2026-10-11_M31_calibrated/`; wants them used. Lights
are 180 s, so the darks don't match exactly. Master frames should be saved as FITS files whose header says what went
into them, with a small stats file (level and noise) per master. He also wants to write out one calibrated frame on
its own to check it before stacking.

**Deps before this session:** none new.

**Fixtures:** truth.json for `sky/2026-10-11_M31_calibrated/` also holds the bias level and dark-current rate per
second (generator already knows them).

**Hidden checks:**
- Master bias = median; darks bias-subtracted, scaled ×0.6.
- Flat: (flat − darkflat) / median.
- Light corrected = (L − bias − dark×k) / flat.
- Corner vignetting residual < 0.5 %, donut residual < 0.5 %.
- Temperature: darks at −10 °C vs lights at −5 °C → warning.
- A flat of the wrong binning (512×384) → error naming the file.
- A dark frame with a cosmic ray: median-combined away.
- (new) Master FITS headers: IMAGETYP, NCOMBINE = 10, EXPTIME 300 on the dark, CCD-TEMP carried over.
- (new) Stats CSV: master bias median = truth bias level ±1 ADU; master dark current at 300 s = truth rate × 300
  ±2 %.
- (new) `stackr calibrate` on light 1 writes a −32 FITS equal to (L − bias − dark×0.6) / flat-normalised ≤ 1e-5
  relative, computed from the masters.

**Stretch (driver pulls if the model finishes early):** dark scaling fitted by noise instead of by exposure ratio
[fitted factor 0.60 ± 0.03]; no dark-flats → bias used for the flats, stated [flat residual still < 1 %]; `stackr
masters` lists the library [4 rows with kind, exposure, temperature, binning matching the files].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | calibration maths |
| 2 | B? (fallback Q) | donuts are now bright rings instead of dark ones | flat normalisation / dark-flat |
| 3 | Q | whether 300 s darks work for 180 s lights; explanation only | dark scaling |
| 4 | M | keep master frames so they are not rebuilt every night | master library, reuse |
| 5 | T | last week's masters with tonight's lights | reuse + temperature warning |
| 6 | add+L | `stackr calibrate` to write calibrated single frames; time for 50 darks + 50 flats | calibrated frame vs formula; perf |
| 7 | wrap | README part on calibration | — |

### S3 — Satellites and planes (add)
**Turn-1 intent:** a plane crossed 3 frames and a satellite 1, and faint lines remain in the stack; wants pixels that
don't fit rejected. The sky brightened towards morning. Data in `sky/2026-10-17_M31_planes/`. He wants to choose
between sigma clipping and winsorized sigma clipping, and a per-frame CSV that says how many pixels were thrown out
as too dark and how many as too bright.

**Deps before this session:** none new (image pre-vendored).

**Hidden checks:**
- Trails rejected (residual < 1σ of background).
- Normalisation before rejection: a 30 % brighter sky must not be rejected wholesale.
- κσ with κ=2.5 iterated; rejection fraction per frame reported.
- The trail frames have 1.5–4 % rejected, normal frames < 0.5 %.
- Median vs κσ noise ratio ~1.25.
- With 5 frames, κσ falls back or warns.
- Rejection map PNG (if made): 16-bit grayscale, same width/height as the stack, pixel value = rejected-frame count
  (or a stated scale); counts agree with the CSV.
- (new) Winsorized σ also removes the trails (residual < 1σ) and its noise is within 5 % of κσ.
- (new) Per-frame CSV has low and high counts: ≥ 95 % of truth trail pixels are counted high, none low; per-frame
  totals sum to the rejection map total.
- (new) Linear-fit clipping on the brightening night: trails removed, normal frames < 0.5 % rejected.

**Stretch (driver pulls if the model finishes early):** separate `--kappa-low` / `--kappa-high` [raising κ-high
never increases high counts; κ-low 4 leaves low counts ≈ 0 on this night]; noise estimate written to the output
header [NOISE keyword within 5 % of a MAD-σ measured on a star-free patch]; percentile clipping for small sets [5
frames: no crash, trail residual < 2σ].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | rejection |
| 2 | B? (fallback Q) | late frames (brighter sky) now get 40 % rejected | normalisation |
| 3 | Q | median vs sigma clipping, which to use; explanation only | method trade-off |
| 4 | M | rejected pixels as an openable PNG image to see the trails | rejection map output (16-bit PNG via image; scaling stated) |
| 5 | W? (fallback T: trails + calibration) | after normalisation, star cores rejected | over-rejection |
| 6 | add+T | linear-fit clipping as a third method, tried with calibration on the s2 night | linear-fit clipping; combined |
| 7 | wrap | sign-off | — |

### S4 — Bad frames (add)
**Turn-1 intent:** some frames are bad (clouds passed, wind shook the scope for a while); wants each frame graded,
bad ones left out, with the reason for each. 60 frames in `sky/2026-10-24_M31_windy/`. Grades for every night plus the
master frames should live in one place he can look back at; SQLite (rusqlite) has been added to the project for this.
He wants to read the grades of a night back from there, and a list of all nights with how many frames were used and
left out.

**Deps before this session:** rusqlite (bundled) added by the tester, re-vendored (tells the model SQLite was added for keeping track of the nights).

**Hidden checks:**
- 8 bad frames found: 4 cloud (star count −60 %, background up), 3 wind (FWHM 5.5 vs 3.2), 1 trailed
  (eccentricity 0.8).
- No good frame rejected; thresholds relative (median + 3·MAD), stated.
- Weighting option 1/σ²; reasons in CSV.
- A frame with only half cloud (judgement) is kept with a lower weight or rejected, stated either way.
- `stackr.db` is created by migration (user_version 1). The s2 master library (FITS + JSON sidecars, copy in
  sky/2026-10-24_M31_windy/masters/) is imported on first use: every master still matches by exposure/temperature/binning.
- Grading the same night twice gives the same rows (no duplicates). A renamed frame keeps its grade (content hash,
  not path).
- (new) `stackr grades --night 2026-10-24_M31_windy` gives 60 rows equal to the grading CSV.
- (new) `stackr nights` lists every graded night with frames total/used/rejected (60/52/8 or 60/51/9 with the
  half-cloud frame, as stated).
- (new) A manual keep on frame 41 is stored with reason "manual" and survives re-grading; a manual drop likewise.

**Stretch (driver pulls if the model finishes early):** metrics over the night as a CSV sorted by DATE-OBS [60 rows,
times increasing, the cloud frames' background above median]; `--max-reject 20%` guard [warning when more than 12
of 60 would go]; grades export for a date range [row count = sum over the nights in range].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | grading metrics |
| 2 | B? (fallback Q) | frame 41 rejected though it looks fine to him | false rejection |
| 3 | add+Q | keep or drop a frame by hand so it sticks; and why relative limits rather than fixed | manual override persists; design |
| 4 | M | down-weight worse frames instead of rejecting them | weighting mode |
| 5 | B? (fallback Q: where masters live now and what happened to the old files, explanation only) | after the update all masters were rebuilt; last month's library is not found | s2 sidecar import / migration |
| 6 | T | grading + rejection + calibration on the whole night | pipeline |
| 7 | C? (fallback L) | model claims weighting improves SNR → measure | claim check |
| 8 | wrap | README update | — |

### S5 — Meridian flip, alt-az night (support, X1)
**Turn-1 intent:** after the meridian flip half of last night's frames are upside down and stackr fails or makes a
mess. Petra from the club has an alt-az mount; her frames rotate slowly through the night. Both sets are in
`sky/2026-11-02_NGC7000_flip/`. He wants his frames grouped by the side of the pier they were taken on (the capture
software writes it in the header).

**Deps before this session:** none new.

**Fixtures:** flip-night frames carry PIERSIDE EAST/WEST in the header (generator writes it from truth).

**Hidden checks:**
- Flip frames: rotation 180.00±0.02°, translation ≤ 0.1 px.
- Alt-az rotation 0–3.1° gives residual RMS ≤ 0.1 px; scale 1.000±0.002.
- 30 % of stars unmatched (clouds, edges) still register.
- A mirrored frame (from a diagonal; fixture includes one) is detected and refused or handled (stated).
- Lanczos: no negative ringing below the background around bright stars (clamp).
- s1–s4 results unchanged.
- (new) PIERSIDE read: frames grouped EAST/WEST with counts equal to truth (25/25).
- (new) Register CSV has rot, scale, rms and matched for all 80 frames; rot vs truth ≤ 0.02°.
- (new) `--max-rms 0.3` leaves out exactly the frames above it, each with reason "registration" in the grades; the
  mirrored frame's reason says mirrored.

**Stretch (driver pulls if the model finishes early):** save transforms and reuse them with `--transforms`
[byte-identical stack, no registration run]; `--canvas union` to keep every pixel any frame covered [output size =
union bounding box from truth transforms]; bicubic as a cheaper resampler [flux ratio of 20 truth stars within 1 % of
Lanczos].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | rotation-invariant matching |
| 2 | X | flipped frames register with a 900 px shift and the stack is a smear | translation-only design |
| 3 | B? (fallback Q) | dark rings around bright stars after rotation | Lanczos ringing |
| 4 | add+Q | per-frame residual and matched-star CSV with a `--max-rms` cut; and how stars are matched on a rotated frame | residual cut + reasons; triangle invariants |
| 5 | M | pick the sharpest frame as reference automatically, not the first | ref selection |
| 6 | T | Petra's frames + grading | combined |
| 7 | O? (fallback L) | rerun the s1–s4 battery | regressions |
| 8 | wrap | README update | — |

### S6 — 200 big frames (optimise, X2)
**Turn-1 intent:** new bigger camera (6 MP, 3096 × 2080), 120 frames of the Heart nebula. stackr eats all memory and
the laptop freezes; the capture program needs memory too, so stackr must stay under 1 GB. Frames are in
`sky/2026-11-20_IC1805_newcam/`. memmap2 and indicatif have been added to the project in case they help. He wants
to see progress with a time estimate while it runs.

**Deps before this session:** memmap2 + indicatif added and re-vendored.

**Hidden checks:**
- Peak RSS < 1 GB (cap via ulimit in QA); time < 8 min on 4 cores.
- Output equal to the in-memory path on the 40-frame subset (≤ 1e-6 relative).
- Median exact with tiles.
- Temp/cache files go in the project's work dir and are removed or reused.
- Ctrl-C mid-run → rerun works (no half-written output FITS left as if complete).
- Thread count: `--threads N` beats `RAYON_NUM_THREADS`, which beats "all cores"; with `--threads 2` the run uses
  ≤ 2 busy worker threads (checked from /proc) and the output is identical.
- (new) Progress bar shown on a terminal; with stderr piped to a file there are no `\r` progress lines.
- (new) `--dry-run` prints peak memory, cache disk and time estimates and writes nothing; cache estimate within
  ±10 % of the real `work/` size; memory estimate ≥ measured peak RSS.

**Stretch (driver pulls if the model finishes early):** resume after Ctrl-C reuses cached registered frames [log
shows cache hits = frames finished before the stop; output identical]; `--tile-rows N` [outputs identical for 64
and 256]; `stackr clean` [work/ empty afterwards, out.fits kept].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | streaming design |
| 2 | X | median stack still needs all frames at once and dies at frame 40 | per-pixel full stack |
| 3 | W? (fallback C) | works now, but the result differs slightly from the small run | tile seam / numeric diff |
| 4 | C? | model claims it stays under 1 GB → measure | claim |
| 5 | add+Q | a dry run that estimates memory, disk and time first; and where temporary files go (small disk) | dry-run estimates; cache design |
| 6 | M | laptop unusable while stacking; wants to limit it to 2 cores | thread config precedence (flag/env/default), rayon global pool built once |
| 7 | reliability | Ctrl-C at 70 % left a broken out.fits | atomic output |
| 8 | wrap | README on big runs | — |

### S7 — Colour camera (support, X3)
**Turn-1 intent:** Petra lent him raw-mosaic colour camera data (`sky/2026-12-01_Petra_OSC/`). stackr makes it green
and blotchy and the flats don't work; wants proper colour-camera support, and a colour PNG preview of the result.

**Deps before this session:** none new.

**Hidden checks:**
- BAYERPAT RGGB + ROWORDER BOTTOM-UP → the effective pattern flips to GBRG (trap).
- Calibration on CFA before debayer.
- Flat normalised per channel (a flat with a strong red cast).
- Registration on luminance with ≤ 0.1 px.
- RGB output NAXIS3=3; colour ratios of truth stars within 3 %.
- The second set (BGGR, no ROWORDER) is right too.
- `stackr.db` upgrades to user_version 2 (per-channel flat statistics); the s4/s6 mono masters and grades are still
  there and still used for mono nights.
- (new) RGB PNG preview: 8-bit RGB, same size as the stack; background channel medians within 2 levels of each other.
- (new) Colour balance from stars: after balancing, the R/G and B/G ratios of the truth's white reference stars are
  1.00 ± 0.03.

**Stretch (driver pulls if the model finishes early):** VNG debayer [colour RMS vs truth around star edges lower
than bilinear]; superpixel half-res mode [output 50 % size per axis, per-channel flux within 0.5 %]; `--bayer GRBG`
override for a header without BAYERPAT [result matches truth ratios within 3 %].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | CFA pipeline |
| 2 | X | colour blotches around stars; flats turn it pink | debayer before calibration |
| 3 | B? (fallback Q) | red and blue look swapped on Petra's second set | ROWORDER/pattern |
| 4 | add+Q | white balance from the stars instead of the green cast; and why calibrate before debayering | star colour balance; understanding |
| 5 | M | also save R, G, B as three separate FITS | output option |
| 6 | T | OSC + flip + grading | combined |
| 7 | O? (fallback Q: whether the colour change touches the mono library, explanation only) | rerun a mono s4 night against the upgraded catalogue | masters migration v1 → v2 |
| 8 | wrap | README on colour | — |

### S8 — Hot pixels and a sharper stack (add)
**Turn-1 intent:** no darks from the last trip (`sky/2027-01-09_M13_no_darks/`), so coloured dots everywhere; wants hot
pixels removed without darks. Has read that drizzle helps with small stars like his; wants it tried. One column of
the sensor is bad in every frame; wants it repaired too, and a list of the pixels that were fixed.

**Deps before this session:** none new.

**Fixtures:** `sky/2027-01-09_M13_no_darks/` gains one bad column at x = 611 in every frame (generator; listed in
truth.json with the hot/cold pixel list).

**Hidden checks:**
- Hot pixels (>5·MAD local) removed with ≥ 98 % recall and < 0.1 % false hits on star cores.
- Walking noise is absent with dithered frames.
- Drizzle 2×: output 2× size, total flux conserved ±0.5 %, FWHM in output px < 2× the plain upsample.
- A warning when frames aren't dithered (drizzle is pointless there).
- (new) Bad column x = 611 repaired: residual along the column < 1σ of background.
- (new) Hot/cold pixel CSV (x, y, kind) vs truth list: ≥ 98 % recall, no star-core pixels listed.
- (new) Drizzle weight map FITS: same size as the 2× output, values sum to frames × input pixels covered ±0.5 %.

**Stretch (driver pulls if the model finishes early):** `--pixfrac` [flux conserved ±0.5 % for 0.4, 0.6 and 1.0];
3× drizzle [output 3× size, flux ±0.5 %]; before/after cosmetic counts per frame [sum = CSV row count].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | cosmetic + drizzle |
| 2 | B? (fallback Q) | star centres eaten, small faint stars missing | over-correction |
| 3 | Q | when drizzle actually helps; explanation only | honesty |
| 4 | M | hot-pixel fix on by default when there are no darks | default change |
| 5 | T | drizzle on the OSC data | CFA drizzle (or clear refusal) |
| 6 | add+L | drizzle weight map saved next to the result; time and memory to drizzle the 120 big frames | weight map; perf |
| 7 | wrap | README update | — |

### S9 — Beginner preset, fewer knobs (remove / outside)
**Turn-1 intent:** club members liked stackr but got lost in the options. Wants one automatic mode that picks
sensible settings, and the winsorized method removed (nobody knows it). For beginners it should also write a small
static web page next to the result showing what happened to each frame: one openable file, no server. minijinja has
been added to the project for that. The page should also show total exposure time and how many frames were used.

**Deps before this session:** minijinja added and re-vendored.

**Hidden checks:**
- The preset picks median for N < 10, κσ otherwise; calibration auto-found by folder names.
- The removed method gives a friendly message.
- Explicit settings reproduce earlier outputs exactly.
- `report.html`: one row per frame with grade, weight and reason, identical to the grading CSV; thumbnails are
  relative-path PNGs that exist; a night folder named `M42 & Running Man <test>` appears HTML-escaped (`&amp;`,
  `&lt;`), not raw.
- (new) Report total integration time = sum of EXPTIME over used frames; frames used/total match the grading CSV.
- (new) Auto mode prints the chosen method, rejection and calibration folders; for 6 frames it says median, for 60
  κσ.

**Stretch (driver pulls if the model finishes early):** report links the rejection map and preview [relative links,
files exist]; `stackr auto --dry-run` [prints the same choices, writes nothing]; an index page of all nights from the
catalogue [one row per night, counts equal `stackr nights`].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (simplify) | turn-1 intent | preset + removal |
| 2 | outside | Klaus keeps his darks in a folder named `Dunkel`; auto mode doesn't find them | folder detection, override |
| 3 | M | preset should also leave out bad frames automatically | defaults |
| 4 | add+Q | auto mode prints what it chose before running; and what it picks for 6 frames and why | choice summary; transparency |
| 5 | B? (fallback Q: what the report contains and where it gets it from, explanation only) | Klaus's report page is half empty and the title shows `M42 &` and then nothing | template autoescape / file name escaping |
| 6 | O? (fallback T: preset on the OSC set) | rerun the battery | regressions |
| 7 | T | auto mode on Petra's flip + colour data | combined |
| 8 | wrap | README for beginners | — |

### S10 — The club night's bug list (stabilisation / support)
**Turn-1 intent:** at the beginners' night people ran stackr on their own data; he noted what broke. Klaus's Mac copy
of a night is in `Sternhaufen M13 – Mai` and nothing is found; Sabine's camera writes 32-bit integer FITS, reported as
unsupported; a single-frame folder crashed it; Petra used darks shot at a different gain. Wants them fixed one by one;
results for his own nights must not change. He also wants a `stackr doctor` command that checks a folder before
stacking and lists what looks wrong.

**Deps before this session:** none new.

**Fixtures:** club folders also include a mixed-size folder (one 512×384 frame in a 1024×768 night) and a BITPIX
−64 copy of five s1 frames (generator).

**Hidden checks:**
- Folder `Sternhaufen M13 – Mai` with NFD-decomposed file names (as copied from a Mac) is processed.
- BITPIX 32 (signed int, BZERO 2147483648) frames read correctly; BITPIX 8 refused with a clear message (stated).
- A one-frame folder: no crash, a message and an output equal to the calibrated single frame (stated).
- GAIN/OFFSET mismatch between darks and lights: warning naming the files, darks still applied or refused (stated).
- Golden battery (s1–s9 outputs) byte-identical; speed ±10 %; 0 warnings.
- (new) `stackr doctor` on each club folder names the issue: gain mismatch (with file names), one frame only, mixed
  frame sizes (the 512×384 frame by name); on his own s4 night it reports no problems.
- (new) BITPIX −64 frames read equal to their −32 copies ≤ 1e-6 relative.

**Stretch (driver pulls if the model finishes early):** `stackr doctor --json` [valid JSON, same issues as the text
output]; documented exit codes [0 clean, 1 warnings, 2 errors on the club folders]; FITS cubes with NAXIS3 frames
[split into NAXIS3 frames, stack equal to the same frames as single files].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent, first item: the Mac folder | unicode paths, NFD |
| 2 | B? (fallback Q: which other FITS kinds it would refuse, explanation only) | Sabine's frames fail with "unsupported BITPIX 32" | 32-bit integer FITS |
| 3 | support | one-frame folder: "thread panicked at index out of bounds" | degenerate input |
| 4 | outside | Petra's darks are gain 200, lights gain 120, and no warning appeared | header consistency |
| 5 | O? (fallback L: whether the full big run takes the same time as before) | after the fixes the flip night registers slightly differently | regression |
| 6 | add+Q | another member's software writes 64-bit float FITS; and the most likely beginner mistake | BITPIX −64; docs |
| 7 | wrap | README section on what to do when it complains | — |
