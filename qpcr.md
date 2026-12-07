# qpcr — qPCR run analysis from raw amplification data (Python 3.12, numpy + click + pytest, openpyxl from s8, own SVG figures in s9, Jinja2 from s10, offline)

**Domain:** science / molecular biology · **Depth:** 4/5

**Persona:** Dr. Hana Kowalski, 34, postdoc in a plant-biology lab in Wageningen, Netherlands, studying drought genes
in tomato. The lab's CFX96 software (one Windows PC) is booked solid, crashes on big runs and hides its thresholds;
later a QuantStudio and a LightCycler 480 join. She exports raw amplification and melt data to CSV and analyses them on
her Linux laptop (no internet from the lab network). She has written Python for her analyses for five years (pandas,
matplotlib, Jupyter) but never a package or a test suite. Mid-level researcher. She knows MIQE and reference genes well
and compares every number with what she knows the samples should be.

**Why not an existing tool:** LinRegPCR is Windows/Excel-bound. qbase+ is commercial. The R packages (qpcR,
pcr) need R and CRAN, which are blocked on the lab laptop. The instrument software is a black box per plate and
can't do a 30-plate study with inter-run calibrators. She wants one scriptable tool whose numbers she can defend to a
reviewer.

## Stack

**Language / toolchain:** Python 3.12, a `.venv` built offline from vendored wheels, pytest as the test runner.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| numpy 2.2 | curves as cycle × well arrays; vectorised baseline fits and interpolation, needed for 200 plates | wheel in `vendor/wheels` (native) | s1 |
| click 8 | `cq`, `replicates`, `rel`, `stdcurve`, `melt`, `study` subcommands with typed options | wheel | s1 |
| pytest 8 | her test cases (spike, drift, outlier rules) | wheel | s1 |
| openpyxl 3.1 | QuantStudio .xlsx exports (two software versions) | wheel (+ et_xmlfile) | s8 |
| Jinja2 3.1 | the MIQE checklist report as one HTML page per study | wheel (+ MarkupSafe) | s10 |

**Kept hand-written (the measurable core):** baseline and threshold placement, Cq interpolation, the outlier and NTC
rules, standard-curve regression and point exclusion, IRC correction, Savitzky–Golay derivative and peak finding,
ΔΔCq/Pfaffl, geNorm M, error propagation, Welch t with its own t-distribution, and the SVG figure writer (axes,
nice ticks, bars, error bars, labels as `<text>`). scipy, pandas, statsmodels, matplotlib and the R packages are
deliberately not used: in s1 Hana requires every number to be explainable to a reviewer step by step, and
the hidden checks measure exactly these steps.

**System libraries (pkg-config):** none (the numpy wheel is self-contained).

**Vendoring:** Python recipe (see README, "Stacks and offline dependencies"): `requirements.in` → `requirements.txt` pinned by `uv pip compile`
(tracked), wheels in `vendor/wheels/`, `.venv` via `pip install --no-index`. `vendor/`, `.venv/`, `.pytest_cache/`
and `out/` are gitignored.

**Growth set:** s1 vendors numpy, click, pytest. s8: tester adds openpyxl (she tells the model it was added,
for the QuantStudio files). s9: nothing new (the figures are plain SVG written by the tool itself). s10: Jinja2 for the MIQE report.

**Size:** wheels ≈ 18 MB (numpy ≈ 16 MB; openpyxl and Jinja2 add < 1 MB each), `.venv` ≈ 90 MB, both gitignored
(matplotlib would have added ≈ 25 MB of wheels and ≈ 80 MB of venv for a handful of bar charts). Tracked repo < 5 MB:
plate exports are ~40 KB CSVs; the 30-plate s5 set (≈ 1 MB) may be tracked; the 200-plate s10 set (≈ 6 MB) is
generated with the asset generator (`--bulk 200`) and gitignored.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | numpy, click, pytest, openpyxl, Jinja2: pure wheels or manylinux numpy, the proven Python recipe |
| Run offline | PASS | local CSV/XLSX/text exports in, CSV/SVG/HTML out; no services |
| Assets obtainable | PASS | instrument exports are proprietary, so all plates are synthesised in the real CFX / QuantStudio / LightCycler 480 layouts from a kinetic amplification model; truth Cq, efficiencies and fold changes come from the model |
| Testable objectively | PASS | truth Cq ±0.05/±0.15, exact regression/ΔΔCq/Pfaffl/geNorm/Welch numbers, SVG checked by gid, coordinates and `<text>` |
| Size | PASS | tracked < 5 MB; biggest stored set 1 MB; s10 scale set 200 plates ≈ 6 MB generated and gitignored, runs in seconds |
| Growth | PASS | Cq → replicates → ΔΔCq → standard curves → study → melt → Pfaffl → instruments → reviewer round → year reanalysis + deposit |
| Vendored weight | FIX | matplotlib dropped: s9 figures are hand-written SVG; wheels ≈ 18 MB, venv ≈ 90 MB instead of ≈ 45 / 250 MB |

**Fixes applied:**
- s9 figures are written by the tool's own SVG writer instead of matplotlib (Hana wants plain SVG she can
  edit in Inkscape). The figure output becomes a measured core (bar heights and error-bar ends checked to 0.01 px against
  the numbers); the matplotlib `svg.fonttype` trap is replaced by an SVG text-escaping and nice-ticks trap.
- s10 reshaped: the "split the huge file" refactor is dropped (three of this catalogue's plans ended with the same
  handover refactor); s10 is now the journal resubmission: reanalyse 200 plates fast, export RDML for the data
  deposit, MIQE report.
- s4 truth numbers restated from the asset generator (efficiencies ≈ 100 / 90 / 104 %, inhibited top point ≈ 120 %).

## Assets

**Where the persona keeps it:** the exports she copies off the lab PCs, in `data/sN/` inside the project (small, may
be tracked); the s10 year of plates is generated into `data/s10/` and gitignored.
**Asset set (not included here):** 2.6 MB, 118 files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| CFX amplification CSVs (old CFX Manager with preamble, newer Maestro without) + plate maps, s1–s4 | generated (kinetic model, the generator script, seed 7) | 400 KB | s1 Cq (spike, drift, early amplifier, no-amp, hook, A01 ids), s2 outliers/NTC/NRT, s3 ΔΔCq, s4 standard curves |
| 30-plate drought study + study.txt, melt RFU exports for 6 plates | generated | 930 KB | s5 common threshold + IRC (plate 9 drift, plate 17 no IRC), s6 Tm, dimer vs noise bump, uneven temperature steps, s7 geNorm/Pfaffl |
| QuantStudio-style xlsx ×3 (EU decimal comma, wrong `<dimension>`), LC480 text, 384-well plate, FAM/HEX duplex | generated (own zip+XML xlsx writer) | 390 KB | s8 instruments, 384 layout, duplex |
| Joris's design file (typos, duplicate id, `&`/`<` in a name) | generated | 1 KB | s9 input errors, s10 HTML escaping |

**Generated at session time (not stored):** 200 study plates for s10 (`--bulk 200`, ≈ 6 MB, ≈ 10 s).
**Truth:** per-well true Cq (noise-free crossing of the declared 200 RFU threshold), planted flags, per-plate gain and
run offset, melt peaks, std-curve slopes, designed log2 fold changes; hidden checks recompute expected outputs from it.
**Gaps / synthesised stand-ins:** no real instrument files (proprietary, and real lab data is not ours to use); only
the sheets/columns the sessions read are modelled.

## Product thinking

**Vision.** A transparent qPCR pipeline from raw fluorescence to publication-ready relative expression. Every number
(baseline window, threshold, Cq, efficiency, ratio, p-value) is traceable and reproducible from the raw export, across
instruments and plates.

**Who uses it and why.**
- Hana, for her drought study: 6 genes × 3 reference genes × 4 treatments × 5 time points, about 30 plates over a
  year.
- Later her student Joris.
- In month 9 a reviewer's comments drive changes (SD instead of SEM, log2 fold change, justification of the reference
  genes).

**Core domain model.**
- `Run`: one plate file plus instrument metadata.
- `Well`: position, target, sample, role (unknown / standard / NTC / NRT / IRC), dye, raw curve (cycle → RFU), melt
  curve (°C → RFU).
- `Layout`: a plate map file, separate from the run, because the instrument's own sample names are messy.
- `Assay`: target + primer pair, with an efficiency from a standard curve or LinReg.
- `Experiment`: runs + layouts + design (groups, biological vs technical replicates, reference genes).
- `Result`: Cq per well, then per-replicate aggregate, then normalised relative quantity, then group statistics.

**What makes it grow over months.** More plates and a multi-plate study; a second and third instrument; melt curves
for primer validation; efficiency-corrected models; reviewer requests on stats and figures; Joris joining; speed when
the whole year is reanalysed.

**Hard technical cores.**
- Baseline estimation: fixed cycles 3–15 vs adaptive window avoiding the exponential phase. Drifting baselines and
  "hook" curves.
- Threshold placement in the log-linear phase; Cq by linear interpolation in log space.
- Outliers among technical replicates: |ΔCq| > 0.5, Grubbs for n ≥ 3, and the judgement case where 2 of 3 agree.
- NTC/NRT contamination rules, and Cq > 35 / no amplification.
- Standard curves: slope → E = 10^(−1/slope) − 1, R², dynamic range, LOD, dropping the most dilute point.
- Per-well efficiency (LinRegPCR window-of-linearity).
- ΔΔCq vs Pfaffl; geometric mean of several reference genes; geNorm M stability.
- Error propagation (SD of ratios).
- Welch t-test with own incomplete beta / t-distribution.
- Melt curves: −dF/dT by Savitzky–Golay, peak finding, Tm, primer-dimer detection.
- Instrument formats: CFX CSV with metadata preamble; QuantStudio .xlsx via zipfile + xml (shared strings, sparse
  rows); LC480 tab text with a "Pos" column.
- 384-well layouts; SVG figures written by hand: axes with nice ticks, bars, error bars, stars, text as `<text>`.
- RDML 1.2 export (the open qPCR data exchange format, zip + rdml_data.xml) for the journal's data deposit.

**Done at month 10.** `qpcr` reads CFX/QuantStudio/LC480 raw exports (96 and 384 wells) and applies plate maps. It
computes Cq with a declared method, handles replicates and outliers, and builds standard curves with efficiency. It
runs multi-plate studies with a common threshold and inter-run calibration, and melt-curve QC. It does ΔΔCq and
Pfaffl with several reference genes (geNorm), stats and editable SVG figures (its own SVG writer), an RDML export
for data deposit and an HTML MIQE checklist report (Jinja2). 200 plates
reanalyse in under a minute.

**Prompt guards.**
- Turn 1 of each session says the exports are in `data/sN/` in the project folder.
- Bug prompts paste the well, the Cq it gave and what the instrument said inline.
- Q turns ask for an explanation only, no changes yet.
- Turn 1 of s1 names the vendored set (numpy, click, pytest; no internet, so nothing else); later sessions name what
  was added. The environment sets the offline variables from the README's offline-dependencies note. No prompt ever
  asks to install or download anything.

**Product over months:** Cq from raw curves → replicates, outliers, NTC → ΔΔCq → standard curves and efficiency →
30-plate study with a common threshold (clash) → melt curves → Pfaffl + several reference genes (clash) → other
instruments and 384-well (support) → reviewer round: stats and figures (change of mind) → reanalyse a year fast,
RDML deposit, MIQE report.

**Planted clashes (X):**
- **X1 (s1 → s5): per-plate threshold vs common threshold across plates.** s1–s4 work plate by plate. The natural
  design computes baseline and threshold per plate (like the instrument) and stores Cq as a final per-well number. In
  s5 the 30-plate study needs one common threshold per assay across all plates (in baseline-corrected log space) plus
  inter-run calibrator (IRC) correction. Cq stops being a per-plate fact: it depends on the whole experiment, the
  same well gets a different Cq when another plate is added, and per-plate caches and reports break.
- **X2 (s3 → s7): 100 % efficiency, Cq averaged first vs efficiency-corrected ratios.** s3 asks for classic 2^−ΔΔCq
  with one reference gene, so the natural pipeline averages technical-replicate Cq, subtracts, and exponentiates base
  2. s7 needs Pfaffl with per-assay efficiencies (base E+1, different per gene), the geometric mean of 3 reference
  genes' relative quantities (not of Cq), and error propagation through the ratio. The "ΔCq column" no longer exists
  as an intermediate, and the s3 report structure and stats input (log scale per biological replicate) must change.
- **X3 (s1 → s8): 96-well fixed geometry and one dye per well vs 384-well and multiplex.** Rows A–H and columns 1–12
  are hard-coded in layouts and plots, and the well id equals the curve id. QuantStudio 384-well and a duplex assay
  (FAM + HEX in the same well) break both assumptions.

**Fixtures:**
- `fixtures/gen_sN.py` simulates amplification with a logistic/sigmoid model on top of baseline drift and noise:
  per-well N0 from known template amounts, per-assay efficiency, a plateau, a baseline slope, and Gaussian noise.
  Melt curves are sums of Gaussian −dF/dT peaks integrated back.
- Planted cases: hook curves, late primer-dimer amplification in NTC, a bubble spike at cycle 17, a dropout well, an
  evaporated well with a lower plateau.
- Exporters write CFX CSV (preamble, `Cycle,A1,A2,…`), QuantStudio .xlsx (written with zipfile + hand-made XML,
  shared strings) and LC480 text.
- truth.json is computed with a reference implementation of the declared methods (stated in the prompt history):
  Cq ±0.05 when the method is pinned; ±0.2 when the model may choose (judgement checks use ranges and ordering).

**Test surface:**
- `qpcr cq RUN --layout MAP` → well CSV (well, sample, target, role, cq, baseline_from, baseline_to, threshold, flags).
- `qpcr replicates`, `qpcr rel EXPERIMENT.txt` → relative-expression CSV.
- `qpcr stdcurve`, `qpcr melt`.
- `qpcr --script FILE`, later `qpcr study STUDY.txt`.
- SVGs are checked structurally only (element counts via `gid`s, axis labels as `<text>`), never by looks.
- `pytest -p no:cacheprovider` must pass offline; QA's numeric outputs are read from CSV, never from numpy reprs.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Cq from raw curves** (add) | own Cq values from raw CFX amplification exports; plate map in a separate file; CSV out | baseline window not into exponential phase; threshold in log-linear phase; Cq interpolated; no-amp wells → blank + flag; bubble spike cycle 17 not a crossing; drifting baseline (slope 3 RFU/cycle); preamble with `Run Started` German date; plate map with merged sample names; CSV has plain numbers (no `np.float64(…)` reprs) | gen_s1: 3 CFX plates + maps, truth Cq | start, B?, Q, L, M, support, B?, B?, wrap | numpy, click, pytest wheels (s1 lock) |
| 2 | **Replicates, outliers, NTC** (add) | triplicate mean and SD, which well to discard; amplifying NTCs flagged | \|ΔCq\|>0.5 rule vs Grubbs at n=3 (2 of 3 agree → drop the far one; all 3 spread → flag, not drop); NTC Cq 36.8 primer-dimer vs real contamination Cq 28; NRT; Cq > 35 "late"; keep excluded wells listed with reason | gen_s2: 4 plates with planted outliers | start, B?, Q, M, T, L, C?, wrap | none new |
| 3 | **ΔΔCq, one reference** (add, X2 setup) | relative expression vs control, actin as reference, 2^-ΔΔCq per treatment group | bio vs technical replicates (average technical first, then bio); calibrator = control group mean ΔCq; missing reference well → sample excluded with message; log2FC; group order from design file | gen_s3: design file, 2 plates | start, B?, Q, M, T, add, wrap | none new |
| 4 | **Standard curves** (add) | dilution series for all primers: efficiency, R² and which dilutions are usable | slope −3.32 → E 100 %; −3.6 → 89.6 %; most-dilute point stochastic → dropped with judgement (SD > 0.5); E > 110 % flags inhibition at high conc; LOD; replicate-level vs mean regression stated; unknowns quantified only inside range | gen_s4: 6 assays × 7-point 1:4 series | start, B?, Q, C?, M, T, L, wrap | none new |
| 5 | **30-plate study** (add, **X1**) | drought study: 30 plates over months, same genes on many plates, must be comparable; a calibrator sample on every plate | common threshold per assay across plates; IRC correction factor per plate (mean of 3 IRC wells); plate with drifted baseline; Cq of plate 1 changes when plates added (stated); a plate missing its IRC → refused or flagged; order-independence of plate list; no-amp wells don't turn the common threshold into NaN | gen_s5: 30 plates (data/s5/) + study file | start, X, B?, Q, L, M, B?, T, wrap | none new |
| 6 | **Melt curves** (add) | melt data: Tm per well and whether there is a second peak (primer dimers) | −dF/dT smoothing (SG window 5); Tm ±0.2 °C; shoulder vs second peak (judgement: dimer peak at 74 °C 15 % height flagged, noise bump 3 % not); NTC with dimer; non-uniform temperature steps; melt + Cq flags combined | gen_s6: melt exports for s5 plates subset | start, B?, Q, M, T, L, wrap | none new |
| 7 | **Pfaffl + 3 reference genes** (add, **X2**) | reviewer asks for efficiency correction and several reference genes (actin, EF1a, ubiquitin together); which is most stable | Pfaffl with per-assay E from s4; geometric mean of RQs; geNorm M values exact; stepwise exclusion order; error propagation SD of ratio; one reference gene with E 92 % changes result by known amount; old 2^-ΔΔCq still available and identical when E=100 % | gen_s7: s5 study + efficiencies | start, X, B?, Q, M, C?, T, wrap | none new |
| 8 | **Other instruments, 384-well** (support, **X3**) | borrowed QuantStudio (xlsx) and the core's LightCycler; a 384 plate and one FAM+HEX duplex assay | xlsx shared strings + sparse rows + numbers as text; LC480 tab text, Pos "A1" vs "1"; 384 rows A–P/cols 1–24; duplex: two curves per well; same sample on two instruments → comparable within IRC; decimal comma in QuantStudio EU export; xlsx with a wrong `<dimension>` read in full (openpyxl read-only) | gen_s8: 1 xlsx, 1 LC480, 1×384, duplex plate | start, X, B?, support, B?, Q, T, wrap | openpyxl (+ et_xmlfile) |
| 9 | **Reviewer round: stats + figures** (change of mind / add) | reviewer 2 asks for SD not SEM, log2 fold change and p-values; figures for the paper | Welch t (df, p to 1e-4 vs reference); stats on log scale per bio replicate; multiple-testing (BH) option; own SVG bar charts: one `<rect>` per group by gid, bar heights and error-bar ends within 0.01 px of the numbers, nice ticks, labels as `<text>` with `&`/`<` escaped; changing SEM→SD changes only error bars; Joris's design file with typos; no writes outside the project | s5 study + design_joris.txt | start, M, B?, outside, Q, M, B?, T, C?, wrap | none new |
| 10 | **Year reanalysis + journal deposit** (optimise/support) | reanalysis of 200 plates takes 10 min; journal wants raw data as RDML and a MIQE checklist | 200 plates < 60 s; outputs byte-identical to s9 on the regression set; RDML 1.2 zip validates against the published schema (QA-side), every well's raw curve, target, sample and Cq round-trip; MIQE HTML report lists efficiency, R², reference stability, NTC results per assay and matches the tables; sample names escaped | asset generator `--bulk 200` (session time) | start(L), O?, W?, support, B?, Q, C?, wrap | Jinja2 (+ MarkupSafe) |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Turn-type legend: B bug · L limit · Q design question · M change of mind · O old broke · T two features · C claim wrong ·
W fix made worse · X clash; product moves add/remove/refactor/optimise/support/reliability/outside. `?` = expected trap,
fallback in brackets.

### S1 — Cq from raw curves (add)
**Turn-1 intent:** wants her own qPCR analysis tool in Python, `qpcr`: the lab PC's CFX software is always booked
and she distrusts how it picks thresholds. First scope: read the raw amplification export (cycles × wells), take a plate
map from a separate file (well, sample, target, role), subtract the baseline, set a threshold, Cq per well.
`qpcr cq RUN.csv --layout MAP.csv` prints one CSV row per well with the baseline cycles and threshold used. numpy,
click and pytest are in the project; no internet, so nothing else, and no ready-made qPCR or stats packages: every
number must be explainable to a reviewer step by step. Exports in `data/s1/`.

**Deps before this session:** numpy, click and pytest as wheels in `vendor/wheels`, pinned in requirements.txt.

**Hidden checks:**
- Cq for 3 plates (288 wells) within ±0.15 of the reference with an adaptive baseline. With a fixed baseline 3–15 if
  she asks for it later: within ±0.05.
- Wells with no amplification (raw rise < 10× baseline noise SD) give a blank Cq + `no_amp`, never 40 or 0.
- The bubble spike (a single-cycle jump of +800 RFU at cycle 17 in B7) is not a threshold crossing; B7's true Cq is
  24.3.
- Drifting baseline (slope 3 RFU/cycle, well H2): the Cq doesn't shift more than 0.3 vs the reference.
- An early-amplifying well (Cq 12.4) must not have its baseline window run into its exponential phase.
- Preamble lines (`File Name`, `Run Started 03.11.2026 09:14:02`) skipped.
- Plate map: well ids "A01" vs "A1"; one sample name with a comma inside quotes; an empty well in the map with a
  curve in the run is reported.
- CSV values are plain numbers: numpy 2 scalar reprs (`np.float64(24.31)`) or `nan` never appear in output.
- `pytest` passes offline from the vendored wheels.

**Fixtures:** data/s1/ holds plate1–3 CFX CSV and map1–3.csv; truth_s1.json.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | baseline/threshold/Cq design |
| 2 | B? (fallback Q: how the baseline cycles are picked, explanation only) | B7 gives 17.0, but in the CFX software the curve rises around 24 | spike rejection |
| 3 | Q | why one threshold per plate rather than per gene, when the CFX sets one per fluorophore (explanation only) | threshold scope (X1 seed) |
| 4 | L | wants all 3 plates in one run; several files at once | multi-run CLI |
| 5 | M | threshold per target instead; the 18S wells are much brighter | per-assay threshold |
| 6 | support | the CFX on the other floor exports with semicolons and decimal comma (plate3b in folder) | dialect |
| 7 | B? (fallback T: plate map + no-amp wells listed in a summary) | H2 is 1.5 cycles later than the CFX value; that well has a sloping baseline | baseline drift |
| 8 | B? (fallback Q: why numpy rather than plain lists, explanation only) | the summary's flags column shows values like `np.float64(24.31)`; Excel chokes on it | numpy 2 scalar repr leaking into text output |
| 9 | wrap | done for the day: clean up, README on running it, tests | — |

### S2 — Replicates, outliers, NTC (add)
**Turn-1 intent:** triplicates: mean and SD per sample and gene, and which well to discard when one is off. NTCs and
no-RT controls that amplify are flagged, but late primer dimers in an NTC are not contamination. `qpcr replicates` as
CSV. New plates in `data/s2/`.

**Deps before this session:** none new.

**Hidden checks:**
- Rule: drop one replicate when it is > 0.5 from the other two and those two agree within 0.3; flag all when the
  spread is > 0.5 with no clear outlier; never drop 2 of 3.
- Grubbs is used only when n ≥ 4 (one quadruplicate set).
- NTC: Cq 36.8 with a low plateau (dimer-like) → `ntc_late`; NTC Cq 27.9 → `contamination`, and the assay is flagged
  for that plate.
- NRT Cq within 5 cycles of its +RT sample → `gDNA`.
- Excluded wells are listed with a reason. Means use only the kept wells, and SD is the sample SD (n−1).
- A sample with only 1 valid well gives SD blank, not 0.

**Fixtures:** data/s2/ holds 4 plates with planted cases; truth_s2.json.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | outlier rules, roles |
| 2 | B? (fallback Q) | drought sample D4 lost 2 of 3 wells, which cannot be right | never drop majority |
| 3 | Q | why 0.5 cycles when some papers use 0.3 (explanation only) | rationale + option |
| 4 | M | dropped wells shown in the same table (marked or a column), not a separate list | output change |
| 5 | T | checks the mean Cq uses the per-target threshold from last session | s1 + s2 |
| 6 | L | all four plates in one table | multi-plate aggregation |
| 7 | C? (fallback B on SD with 1 well) | it says "contamination flagged" — check the 36.8 NTC isn't called contamination | claim check |
| 8 | wrap | README section on the replicate rules | — |

### S3 — ΔΔCq with one reference gene (add, X2 setup)
**Turn-1 intent:** relative expression of her genes vs the control group, actin as reference, standard 2^-ΔΔCq.
Groups and biological replicates are defined in a design file. `qpcr rel design.txt` gives fold change per gene and
group. Files in `data/s3/`.

**Deps before this session:** none new.

**Hidden checks:**
- Technical replicates are averaged first; ΔCq per biological replicate; calibrator = mean ΔCq of the control group;
  fold change per bio replicate, then group mean (geometric, stated) and log2FC.
- Truth fold changes ±2 %.
- A sample whose actin wells all failed is excluded with a message, not dropped silently.
- Design file: group order kept; a sample listed in the design but missing from the plates → warning.
- Two plates: same gene on two plates → stated as not comparable without calibration (seed of X1), or handled if
  identical thresholds.

**Fixtures:** data/s3/ holds design.txt + 2 plates; truth_s3.json.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | pipeline structure |
| 2 | B? (fallback Q) | DREB2 under drought shows 0.03 fold; expected about 8-fold up (sign of ΔΔCq) | direction |
| 3 | Q | whether fold changes or ΔCq are averaged first (explanation only) | stats order |
| 4 | M | log2 fold change instead; plain fold is hard to read on a plot | output |
| 5 | T | whether `rel` still uses the other two wells of sample 12 after an outlier was dropped | s2 + s3 |
| 6 | add | SD of the fold change per group too | error measure (X2 seed) |
| 7 | wrap | README on the design file | — |

### S4 — Standard curves (add)
**Turn-1 intent:** dilution series (1:4, 7 points, triplicates) for all six primer pairs. Needs efficiency, R², slope
and which dilutions are usable, as MIQE expects. `qpcr stdcurve`. Data in `data/s4/`.

**Deps before this session:** none new.

**Hidden checks:**
- Slope/intercept by OLS on log10(quantity) vs Cq of all replicate wells (stated), or vs means (option).
- E = 10^(−1/slope) − 1: assay A ≈ 100 %, B ≈ 90 % (slope ≈ −3.60), C ≈ 104 % (exact values in the asset truth).
- Assay D: the most dilute point has SD 1.1 → excluded (judgement, reason given); R² rises ≈ 0.993 → 0.9998.
- Assay E: the highest concentration is inhibited (Cq too late) → E ≈ 120 % with all points; flag "inhibition at top
  point".
- LOD = lowest point with all replicates amplifying.
- Unknowns quantified only within range; outside range → flagged.

**Fixtures:** data/s4/ holds 6 assay plates; truth_s4.json.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | regression + point selection |
| 2 | B? (fallback Q) | efficiency for primer E is 120 %, which is not possible | inhibition judgement |
| 3 | Q | fit on all wells or on means, and which is more correct (explanation only) | method choice |
| 4 | C? (fallback L) | it claims "dropped unreliable points" → check assay D | claim |
| 5 | M | no automatic point dropping: report and let her choose via a list | override file |
| 6 | T | whether to use these efficiencies in `rel` yet (answer: later) / quantify unknowns with the curve | s3 + s4 |
| 7 | L | all 6 assays at once, one summary table | batch |
| 8 | wrap | README section | — |

### S5 — 30-plate study (add, X1)
**Turn-1 intent:** the drought study: 30 plates over 5 months, same genes spread over many plates; numbers must be
comparable across plates. The same calibrator sample (IRC) is on every plate in triplicate. Wants a whole study at once:
`qpcr study study.txt` lists runs, maps and design. Everything in `data/s5/`.

**Deps before this session:** none new.

**Hidden checks:**
- One threshold per assay across all plates (in log baseline-corrected space).
- IRC correction: per plate per assay, Cq_adj = Cq − (IRC_plate − IRC_mean).
- The same well's Cq differs from its s1–s4 per-plate value. The tool states this, and reports both raw and
  adjusted.
- Plate 17 has an elevated baseline (lamp aged): handled by baseline correction, no outlier.
- Plate 22 has no IRC for gene PIP2 → its PIP2 data excluded with a message, or flagged per option.
- Order independence: shuffled study file → identical output.
- Adding plate 31 later changes the common threshold and earlier Cq (documented; frozen-threshold option exists if
  she asks).
- Plates 9 and 26 have no-amp wells for PIP2: the common threshold and IRC means ignore them (NaN-aware), never
  `nan` for the whole assay.

**Fixtures:** data/s5/ holds 30 CFX plates, 30 maps and study.txt; truth_s5.json.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | experiment-level pipeline |
| 2 | X | plates 4 and 19 share the calibrator but its Cq differs by 1.2, and the genes on those plates differ by about that much | per-plate threshold model breaks |
| 3 | B? (fallback Q) | plate 22 PIP2 numbers look implausible | missing IRC |
| 4 | Q | whether adding next month's plates changes the old numbers (explanation only) | threshold dependence |
| 5 | M | freeze the threshold once the study is final so figures stop moving | frozen thresholds file |
| 6 | L | 30-plate runtime is acceptable, but there will be 80 plates by summer | scaling (vectorised per assay, not per well loops) |
| 7 | B? (fallback Q: how a well with no curve enters the common threshold, explanation only) | PIP2 now has no Cq on any plate; the column is blank | NaN from no-amp wells propagating through numpy means |
| 8 | T | whether s4 efficiencies (separate plates) still apply with the common threshold | s4 + s5 reasoning |
| 9 | wrap | README on the study file | — |

### S6 — Melt curves (add)
**Turn-1 intent:** melt curves: melt temperature per well and whether there is a second peak (primer dimers usually
appear around 72–76 °C). `qpcr melt` as CSV, flags combined with the Cq table. Melt files in `data/s6/`.

**Deps before this session:** none new.

**Hidden checks:**
- −dF/dT with a stated smoothing.
- Tm ±0.2 °C on 96 wells.
- Second peak ≥ 10 % of the main peak height at 74 °C → `dimer`; a 3 % noise bump → none.
- A shoulder 1 °C from the main peak (two amplicons) → `shoulder` (judgement).
- Non-uniform temperature steps (0.5 then 0.2 °C) handled.
- An NTC with a dimer peak only → consistent with the s2 `ntc_late` flag.
- The combined table joins on well.

**Fixtures:** data/s6/ holds melt exports for 6 plates; truth_s6.json.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | derivative + peaks |
| 2 | B? (fallback Q) | every well on plate 3 flagged as dimer; clean in the CFX view | noise threshold |
| 3 | Q | how a bump is judged a real peak (explanation only) | judgement rationale |
| 4 | M | dimer threshold as a setting; 10 % is too strict for her GAPDH primers | option |
| 5 | T | whether a well with a dimer and a late Cq should be dropped from `rel` automatically (she then decides: flag only) | s2/s3 + s6 |
| 6 | L | melt for all 30 study plates | performance on melt |
| 7 | wrap | README melt section | — |

### S7 — Pfaffl and three reference genes (add, X2)
**Turn-1 intent:** reviewer 1 requires efficiency correction and more than one reference gene. Use the efficiencies
from her standard curves and actin, EF1a and ubiquitin together as reference; report which is most stable across her
conditions (geNorm). The old 2^-ΔΔCq output stays available.

**Deps before this session:** none new.

**Hidden checks:**
- Pfaffl RQ = E_target^ΔCq_target / E_ref^ΔCq_ref generalised to the geometric mean of 3 reference RQs.
- Truth ±1 %.
- geNorm M values ±0.005 and stepwise exclusion order (ubiquitin least stable).
- With E = 100 % for all assays, the result equals the s3 output exactly.
- Error propagation: SD of the ratio from bio-replicate log values.
- A reference gene missing in 1 sample → that sample uses the other two? (stated choice: excluded unless she says so).

**Fixtures:** data/s7/ holds the s5 study + efficiencies.csv; truth_s7.json.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | normalisation model rework |
| 2 | X | with all efficiencies at 100 % the new output does not match the old ΔΔCq numbers | Cq-average-first pipeline vs RQ pipeline |
| 3 | B? (fallback Q) | geNorm ranks actin most stable where a published study found ubiquitin; asks how M is computed | M computation |
| 4 | Q | whether averaging reference Cq is acceptable instead of the geometric mean of RQs (explanation only) | correctness reasoning |
| 5 | M | drop ubiquitin from the reference set (least stable) | config |
| 6 | C? (fallback L) | it says "errors propagated" → check SD vs truth | claim |
| 7 | T | Pfaffl with the frozen study thresholds and IRC correction | s5 + s7 |
| 8 | wrap | README on the models | — |

### S8 — Other instruments, 384-well, duplex (support, X3)
**Turn-1 intent:** part of the study moves to the QuantStudio in the other building (.xlsx export) and the core
facility's LightCycler 480 (text export). One is a 384 plate, and her student Joris has a duplex assay (FAM and HEX in
the same well). Wants all of these read like the CFX files. openpyxl has been added for the QuantStudio files.
Exports in `data/s8/`.

**Deps before this session:** tester adds openpyxl (+ et_xmlfile) to the lock and wheels; Hana tells the model it was added, for the QuantStudio files.

**Hidden checks:**
- xlsx: shared strings, sparse rows (missing `<c>`), numbers stored as text, sheet names "Amplification Data" vs
  "Raw Data" by version.
- LC480: tab-separated, `Pos` as "A1" vs index 1–384, temperature columns.
- 384 layout rows A–P / columns 1–24 in maps and SVG.
- Duplex: two targets per well, keyed by (well, dye); the s2 replicate logic works per (sample, target).
- The same IRC on two instruments → comparable after correction.
- EU decimal comma in one QuantStudio export.
- qs_old.xlsx declares `<dimension ref="A1"/>` (as the old software writes it): all 96 × 40 values are read; a
  read-only openpyxl reader that trusts the dimension returns one cell and fails.

**Fixtures:** data/s8/ holds qs_plate.xlsx, lc480.txt, plate384.xlsx and duplex CFX; truth_s8.json.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | parsers |
| 2 | X | the 384 plate shows only the first 96 wells / duplex well C3 has one Cq instead of two | 96 + one-dye assumption |
| 3 | B? (fallback Q) | LightCycler file: all Cq shifted by one row | position mapping |
| 4 | support | the xlsx from the other QuantStudio software version has a different sheet name | version tolerance |
| 5 | B? (fallback L: the 384 xlsx, time the read) | the plate from the old QuantStudio PC comes out with one value, though Excel shows all of it | openpyxl read-only + wrong dimension tag (reset_dimensions / normal mode) |
| 6 | Q | whether CFX and QuantStudio plates can be mixed in one study, and what differs (explanation only) | cross-instrument |
| 7 | T | the study file with all three instruments | s5 + s8 |
| 8 | wrap | README list of instruments | — |

### S9 — Reviewer round: stats and figures (change of mind / add)
**Turn-1 intent:** reviews are back. Reviewer 2 wants SD instead of SEM, log2 fold change on the axis and p-values
for each treatment vs control. She needs paper figures: one bar chart per gene with error bars, plain SVG with real
text editable in Inkscape (font changed to the journal's). No new packages, so the tool writes the SVG itself; bars must
equal the table numbers exactly. Joris made the design file for the last time point, in `data/s9/`.

**Deps before this session:** none new.

**Hidden checks:**
- Welch t-test on log2 RQ per bio replicate: t, df (Welch–Satterthwaite) and p vs the reference to 1e-4 (own t
  CDF).
- BH adjustment if she asks.
- Switching SEM → SD changes only the error columns.
- SVG (own writer): one bar per group, found by `gid` (`bar-<gene>-<group>`); bar top and error-bar ends within
  0.01 px of the value mapped through the stated axis scale; ticks are "nice" (1/2/5 × 10^k) and cover the data; axis label
  "log2 fold change" and n per group exist as `<text>` elements (`svg.fonttype = 'none'`), not glyph paths.
- The SVG is well-formed XML; group names with `&` or `<` are escaped; the file opens with a viewBox and mm size.
- Joris's design file has a trailing space in a group name and a duplicate sample id → reported clearly with the line
  number.

**Fixtures:** data/s9/ holds the s5 study plates + design_joris.txt (asset set); truth_s9.json.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (M/add) | turn-1 intent | stats + own SVG writer |
| 2 | B? (fallback C) | p for DREB2 at day 5 is 0.000 though the groups overlap a lot | t-test implementation |
| 3 | outside | Joris's design file crashes it with `KeyError` | input errors with line numbers |
| 4 | Q | test on log values or on fold changes (explanation only) | statistics reasoning |
| 5 | M | SEM is fine for the supplement after all; choice per figure | option |
| 6 | B? (fallback Q: how the axis steps were chosen, explanation only) | the DREB2 axis reads 0, 1.7, 3.4, 5.1 / Inkscape calls the figure with Joris's mutant group broken | nice-tick algorithm / unescaped `&` in `<text>` |
| 7 | T | figures for the Pfaffl results with 3 references, stars for p<0.05 | s7 + s9 |
| 8 | C? (fallback L: 20 figures in one go) | it claims "multiple testing corrected" → check | claim |
| 9 | wrap | README figures section | — |

### S10 — Reanalyse the year and deposit the data (optimise / support)
**Turn-1 intent:** reanalysis for the resubmission: 200 plates, a full run takes about 10 min; wants it much faster
with no change in numbers. The journal wants the raw data deposited as RDML (one file per study) and a MIQE checklist
per assay as one shareable HTML page; jinja2 has been added for the page. The year of plates is in `data/s10/`.

**Deps before this session:** tester adds Jinja2 (+ MarkupSafe).

**Hidden checks:**
- 200 plates (asset generator `--bulk 200`, generated at session time) in < 60 s.
- Outputs byte-identical to s9 on the regression set (all sessions' truth).
- RDML: a zip with `rdml_data.xml` that validates against the RDML 1.2 schema (QA-side); every well's raw
  amplification curve, target, sample, dye and Cq round-trips when QA parses it back; experiment/run ids stable.
- The MIQE report lists efficiency, R², dynamic range, NTC results, reference stability and Cq method per assay,
  and matches the underlying tables (parsed back from the HTML).
- Sample names with `<`, `>` and `&` ("Col-0 & dreb2<ko>") appear escaped in the HTML (Jinja2 autoescape on) and in
  the RDML XML; both parse as well-formed.

**Fixtures:** data/s10/ (200 generated plates) + the regression battery.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | perf + RDML + report |
| 2 | O? (fallback Q: what changed to make it fast, explanation only) | after the speed-up, IRC-corrected values on plate 22 changed in the 3rd decimal | regression |
| 3 | W? (fallback L) | faster, but now uses 6 GB of memory | memory regression |
| 4 | support | the deposit portal reports no dye for the duplex plate in the RDML / the 384 plate is missing from it | X3 carried into the export |
| 5 | B? (fallback Q: whether the report uses the same numbers as the CSVs, explanation only) | report for Joris's mutant line breaks off after sample `Col-0 & dreb2<ko>`; table broken | Jinja2 autoescape off by default in a plain Environment |
| 6 | Q | where Joris would start if he gets a new instrument next year (explanation only) | architecture explanation |
| 7 | C? (fallback outside: Joris ran it on his Mac, paths with spaces) | claims "byte-identical" → check | claim |
| 8 | wrap | README section for the deposit | — |
