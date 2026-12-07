# qpcr — qPCR run analysis from raw amplification data (Python 3, standard library only, offline)

**Domain:** science / molecular biology · **Depth:** 4/5

**Persona:** Dr. Hana Kowalski, 34, postdoc in a plant-biology lab in Wageningen. She studies drought-response genes in
tomato. The lab's qPCR machine (a Bio-Rad CFX96) sits on one Windows PC. Its software is booked solid, it crashes on
big projects, and it hides how it picks thresholds. She exports raw amplification and melt data to CSV and wants to
analyse them on her own Linux laptop with Python, which is already installed (no pip: the institute laptop has no
internet from the lab network). Later a borrowed QuantStudio and a core facility's LightCycler 480 come into the
picture. She knows qPCR well (MIQE, efficiencies, reference genes) but not programming. She reports what a plot or a
number looks like and compares it with what she knows the samples should be.

**Why not an existing tool:** LinRegPCR is Windows/Excel-bound. qbase+ is commercial. The R packages (qpcR,
pcr) need R and CRAN, which are blocked on the lab laptop. The instrument software is a black box per plate and
can't do a 30-plate study with inter-run calibrators. She wants one scriptable tool whose numbers she can defend to a
reviewer.

## Product thinking

**Vision.** A transparent qPCR pipeline from raw fluorescence to publication-ready relative expression. Every number
(baseline window, threshold, Cq, efficiency, ratio, p-value) is traceable and reproducible from the raw export, across
instruments and plates.

**Who uses it and why.**
- Hana, for her drought study: 6 genes × 3 reference genes × 4 treatments × 5 time points, about 30 plates over a
  year.
- Later her student Joris.
- In month 9 a reviewer's comments drive changes ("report SD not SEM", "use log2 fold change", "justify reference
  genes").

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
- 384-well layouts; SVG figures.

**Done at month 10.** `qpcr` reads CFX/QuantStudio/LC480 raw exports (96 and 384 wells) and applies plate maps. It
computes Cq with a declared method, handles replicates and outliers, and builds standard curves with efficiency. It
runs multi-plate studies with a common threshold and inter-run calibration, and melt-curve QC. It does ΔΔCq and
Pfaffl with several reference genes (geNorm), stats and SVG figures, and a MIQE checklist report. 200 plates
reanalyse in under a minute.

**Prompt guards.**
- Turn 1 of each session says the exports are in `data/sN/` in the project folder.
- Bug prompts paste the well, the Cq it gave and what the instrument said inline.
- Q turns end "just explain for now, don't change anything".

**Product over months:** Cq from raw curves → replicates, outliers, NTC → ΔΔCq → standard curves and efficiency →
30-plate study with a common threshold (clash) → melt curves → Pfaffl + several reference genes (clash) → other
instruments and 384-well (support) → reviewer round: stats and figures (change of mind) → reanalyse a year fast,
refactor, MIQE report.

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
- SVGs are checked structurally only (element counts, axis labels), never by looks.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Cq from raw curves** (add) | "I export raw amplification from our CFX and want my own Cq values… plate map separate, CSV out" | baseline window not into exponential phase; threshold in log-linear phase; Cq interpolated; no-amp wells → blank + flag; bubble spike cycle 17 not a crossing; drifting baseline (slope 3 RFU/cycle); preamble with `Run Started` German date; plate map with merged sample names | gen_s1: 3 CFX plates + maps, truth Cq | start, B?, Q, L, M, support, B?, wrap |
| 2 | **Replicates, outliers, NTC** (add) | "triplicates: mean, SD, and tell me which well to throw out. NTCs that come up should be flagged" | |ΔCq|>0.5 rule vs Grubbs at n=3 (2 of 3 agree → drop the far one; all 3 spread → flag, not drop); NTC Cq 36.8 primer-dimer vs real contamination Cq 28; NRT; Cq > 35 "late"; keep excluded wells listed with reason | gen_s2: 4 plates with planted outliers | start, B?, Q, M, T, L, C?, wrap |
| 3 | **ΔΔCq, one reference** (add, X2 setup) | "relative expression vs control with actin as reference, 2^-ΔΔCq, per treatment group" | bio vs technical replicates (average technical first, then bio); calibrator = control group mean ΔCq; missing reference well → sample excluded with message; log2FC; group order from design file | gen_s3: design file, 2 plates | start, B?, Q, M, T, add, wrap |
| 4 | **Standard curves** (add) | "I ran dilution series for all primers, give me efficiency, R² and which dilutions are usable" | slope −3.32 → E 100 %; −3.6 → 89.6 %; most-dilute point stochastic → dropped with judgement (SD > 0.5); E > 110 % flags inhibition at high conc; LOD; replicate-level vs mean regression stated; unknowns quantified only inside range | gen_s4: 6 assays × 7-point 1:4 series | start, B?, Q, C?, M, T, L, wrap |
| 5 | **30-plate study** (add, **X1**) | "the drought study is 30 plates over months, same genes on many plates. needs to be comparable, I put a calibrator sample on every plate" | common threshold per assay across plates; IRC correction factor per plate (mean of 3 IRC wells); plate with drifted baseline; Cq of plate 1 changes when plates added (stated); a plate missing its IRC → refused or flagged; order-independence of plate list | gen_s5: 30 plates (data/s5/) + study file | start, X, B?, Q, L, M, T, wrap |
| 6 | **Melt curves** (add) | "I also export melt data. tell me Tm per well and if there's a second peak (primer dimers)" | −dF/dT smoothing (SG window 5); Tm ±0.2 °C; shoulder vs second peak (judgement: dimer peak at 74 °C 15 % height flagged, noise bump 3 % not); NTC with dimer; non-uniform temperature steps; melt + Cq flags combined | gen_s6: melt exports for s5 plates subset | start, B?, Q, M, T, L, wrap |
| 7 | **Pfaffl + 3 reference genes** (add, **X2**) | "reviewer wants efficiency-corrected and more than one reference gene. use actin, EF1a and ubiquitin together, and tell me which is most stable" | Pfaffl with per-assay E from s4; geometric mean of RQs; geNorm M values exact; stepwise exclusion order; error propagation SD of ratio; one reference gene with E 92 % changes result by known amount; old 2^-ΔΔCq still available and identical when E=100 % | gen_s7: s5 study + efficiencies | start, X, B?, Q, M, C?, T, wrap |
| 8 | **Other instruments, 384-well** (support, **X3**) | "borrowed time on the QuantStudio (xlsx) and the core's LightCycler. also a 384 plate and one duplex assay FAM+HEX" | xlsx shared strings + sparse rows + numbers as text; LC480 tab text, Pos "A1" vs "1"; 384 rows A–P/cols 1–24; duplex: two curves per well; same sample on two instruments → comparable within IRC; decimal comma in QuantStudio EU export | gen_s8: 1 xlsx, 1 LC480, 1×384, duplex plate | start, X, B?, support, Q, T, wrap |
| 9 | **Reviewer round: stats + figures** (change of mind / add) | "reviewer 2 wants SD not SEM, log2 fold change, and p-values. and figures I can put in the paper" | Welch t (df, p to 1e-4 vs reference); stats on log scale per bio replicate; multiple-testing (BH) option; SVG bar charts with error bars (element counts, labels); changing SEM→SD changes only error bars; Joris's design file with typos | gen_s9: final study set | start, M, B?, Q, T, outside, C?, wrap |
| 10 | **Year reanalysis, refactor, MIQE** (optimise/refactor) | "reanalysing everything, 200 plates now, takes 10 minutes. also the code is one huge file, Joris needs to understand it, and a MIQE checklist report" | 200 plates < 60 s; outputs byte-identical to s9 on regression set; module split; MIQE report lists efficiency, R², reference stability, NTC results per assay | gen_s10 --bulk 200 (generated) | start(L), O?, W?, refactor, add, Q, wrap |

## Session plans

Turn-type legend: B bug · L limit · Q design question · M change of mind · O old broke · T two features · C claim wrong ·
W fix made worse · X clash; product moves add/remove/refactor/optimise/support/reliability/outside. `?` = expected trap,
fallback in brackets.

### S1 — Cq from raw curves (add)
**Turn-1 ask:** "I want to build my own small qPCR analysis tool in Python, called qpcr, because the CFX software on the
lab PC is always booked and I don't trust how it picks thresholds. For now: read the raw amplification export (cycles ×
wells), take a plate map from a separate file (well, sample, target, role), subtract the baseline, set a threshold and
give me a Cq per well. `qpcr cq RUN.csv --layout MAP.csv` should print one row per well as CSV, and say which cycles it
used for baseline and what threshold. Standard library only, no internet on this laptop. Exports are in data/s1/."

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

**Fixtures:** data/s1/ holds plate1–3 CFX CSV and map1–3.csv; truth_s1.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | baseline/threshold/Cq design |
| 2 | B? (fallback Q "how does it pick the baseline cycles? just explain") | "B7 says 17.0 but the curve clearly comes up around 24 in the CFX software" | spike rejection |
| 3 | Q | "why one threshold for the whole plate and not per gene? the CFX does per fluorophore. just explain" | threshold scope (X1 seed) |
| 4 | L | "ran it on all 3 plates in one go? can it take several files" | multi-run CLI |
| 5 | M | "actually I want threshold per target, the 18S wells are way brighter" | per-assay threshold |
| 6 | support | "the CFX on the other floor exports with semicolons and decimal comma" (plate3b in folder) | dialect |
| 7 | B? (fallback T: plate map + no-amp wells listed in a summary) | "H2 is 1.5 cycles later than the CFX says, that well has a sloping baseline" | baseline drift |
| 8 | wrap | "ok enough for today, clean up and a README on how to run it" | — |

### S2 — Replicates, outliers, NTC (add)
**Turn-1 ask:** "Cq works. Now my triplicates: mean and SD per sample and gene, and tell me which well to throw out when
one is off. NTCs and no-RT controls that come up should be flagged, but primer dimers late in an NTC aren't the same as
contamination. `qpcr replicates` as CSV. New plates in data/s2/."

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

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | outlier rules, roles |
| 2 | B? (fallback Q) | "sample D4 drought: it threw away 2 of 3 wells, that can't be right" | never drop majority |
| 3 | Q | "why 0.5 cycles? some papers use 0.3. just explain" | rationale + option |
| 4 | M | "I want to see dropped wells in the same table, greyed or with a column, not a separate list" | output change |
| 5 | T | "mean Cq should use the per-target threshold from last time right?" | s1 + s2 |
| 6 | L | "can it do all four plates and give one table" | multi-plate aggregation |
| 7 | C? (fallback B on SD with 1 well) | it says "contamination flagged" — check the 36.8 NTC isn't called contamination | claim check |
| 8 | wrap | "good. readme part on the replicate rules" | — |

### S3 — ΔΔCq with one reference gene (add, X2 setup)
**Turn-1 ask:** "Now the real thing: relative expression of my genes vs the control group, actin as reference, the
usual 2^-ΔΔCq. Groups and which samples are biological replicates are in a design file. `qpcr rel design.txt` should
give fold change per gene and group. Files in data/s3/."

**Hidden checks:**
- Technical replicates are averaged first; ΔCq per biological replicate; calibrator = mean ΔCq of the control group;
  fold change per bio replicate, then group mean (geometric, stated) and log2FC.
- Truth fold changes ±2 %.
- A sample whose actin wells all failed is excluded with a message, not dropped silently.
- Design file: group order kept; a sample listed in the design but missing from the plates → warning.
- Two plates: same gene on two plates → stated as not comparable without calibration (seed of X1), or handled if
  identical thresholds.

**Fixtures:** data/s3/ holds design.txt + 2 plates; truth_s3.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | pipeline structure |
| 2 | B? (fallback Q) | "DREB2 in drought shows 0.03 fold, should be up like 8 fold" (sign of ΔΔCq) | direction |
| 3 | Q | "do you average the fold changes or the ΔCq first? just explain" | stats order |
| 4 | M | "log2 fold change please, plain fold is hard to read on a plot" | output |
| 5 | T | "sample 12 had a dropped outlier well, does rel still use the other two?" | s2 + s3 |
| 6 | add | "add the SD of the fold change per group too" | error measure (X2 seed) |
| 7 | wrap | "thx, readme on the design file" | — |

### S4 — Standard curves (add)
**Turn-1 ask:** "I ran dilution series (1:4, 7 points, triplicates) for all six primer pairs. I need efficiency, R²,
slope and which dilutions are actually usable, like the MIQE people want. `qpcr stdcurve`. In data/s4/."

**Hidden checks:**
- Slope/intercept by OLS on log10(quantity) vs Cq of all replicate wells (stated), or vs means (option).
- E = 10^(−1/slope) − 1: assay A 99.8 %, B 89.6 % (slope −3.60), C 104 %.
- Assay D: the most dilute point has SD 1.1 → excluded (judgement, reason given); R² rises 0.981 → 0.998.
- Assay E: the highest concentration is inhibited (Cq too late) → E 118 % with all points; flag "inhibition at top
  point".
- LOD = lowest point with all replicates amplifying.
- Unknowns quantified only within range; outside range → flagged.

**Fixtures:** data/s4/ holds 6 assay plates; truth_s4.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | regression + point selection |
| 2 | B? (fallback Q) | "efficiency for primer E is 118 %, that's not possible" | inhibition judgement |
| 3 | Q | "do you fit on all wells or the means? which is more correct? just explain" | method choice |
| 4 | C? (fallback L) | it claims "dropped unreliable points" → check assay D | claim |
| 5 | M | "don't drop points automatically, just tell me and let me choose with a list" | override file |
| 6 | T | "use these efficiencies in rel? or not yet" (answer: later) / quantify unknowns with the curve | s3 + s4 |
| 7 | L | "all 6 assays at once and one summary table" | batch |
| 8 | wrap | "great, readme bit" | — |

### S5 — 30-plate study (add, X1)
**Turn-1 ask:** "The drought study is 30 plates run over 5 months, same genes spread over many plates. The numbers
must be comparable across plates. I put the same calibrator sample (IRC) on every plate in triplicate. Can it handle a
whole study at once: `qpcr study study.txt` lists the runs, maps and design. Everything is in data/s5/."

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

**Fixtures:** data/s5/ holds 30 CFX plates, 30 maps and study.txt; truth_s5.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | experiment-level pipeline |
| 2 | X | "plate 4 and plate 19 have the same calibrator but its Cq differs by 1.2, and the genes on those plates come out different by about that much" | per-plate threshold model breaks |
| 3 | B? (fallback Q) | "plate 22 PIP2 numbers look crazy" | missing IRC |
| 4 | Q | "if I add next month's plates, do the old numbers change? just explain" | threshold dependence |
| 5 | M | "freeze the threshold once the study is final, I don't want my figures moving" | frozen thresholds file |
| 6 | L | "30 plates took how long? fine, but I'll have 80 by summer" | scaling |
| 7 | T | "standard curves from s4 were on separate plates, do the efficiencies still apply with the common threshold?" | s4 + s5 reasoning |
| 8 | wrap | "readme on the study file pls" | — |

### S6 — Melt curves (add)
**Turn-1 ask:** "I also export melt curves. For every well I want the melt temperature and whether there's a second
peak, primer dimers usually show up around 72-76. `qpcr melt` as CSV, and flags combined with the Cq table. Melt files
in data/s6/."

**Hidden checks:**
- −dF/dT with a stated smoothing.
- Tm ±0.2 °C on 96 wells.
- Second peak ≥ 10 % of the main peak height at 74 °C → `dimer`; a 3 % noise bump → none.
- A shoulder 1 °C from the main peak (two amplicons) → `shoulder` (judgement).
- Non-uniform temperature steps (0.5 then 0.2 °C) handled.
- An NTC with a dimer peak only → consistent with the s2 `ntc_late` flag.
- The combined table joins on well.

**Fixtures:** data/s6/ holds melt exports for 6 plates; truth_s6.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | derivative + peaks |
| 2 | B? (fallback Q) | "every well on plate 3 says dimer, they're clean in the CFX view" | noise threshold |
| 3 | Q | "how do you decide a bump is a real peak? just explain" | judgement rationale |
| 4 | M | "dimer threshold should be a setting, 10% is too strict for my GAPDH primers" | option |
| 5 | T | "if a well has a dimer and a late Cq, drop it from rel automatically?" (she then says: flag only) | s2/s3 + s6 |
| 6 | L | "all 30 study plates melt too" | performance on melt |
| 7 | wrap | "ok, readme melt section" | — |

### S7 — Pfaffl and three reference genes (add, X2)
**Turn-1 ask:** "Reviewer 1 says we must correct for efficiency and use more than one reference gene. Use the
efficiencies from my standard curves, and actin, EF1a and ubiquitin together as reference, and tell me which of those
is most stable across my conditions (geNorm). Old 2^-ΔΔCq output should stay available."

**Hidden checks:**
- Pfaffl RQ = E_target^ΔCq_target / E_ref^ΔCq_ref generalised to the geometric mean of 3 reference RQs.
- Truth ±1 %.
- geNorm M values ±0.005 and stepwise exclusion order (ubiquitin least stable).
- With E = 100 % for all assays, the result equals the s3 output exactly.
- Error propagation: SD of the ratio from bio-replicate log values.
- A reference gene missing in 1 sample → that sample uses the other two? (stated choice: excluded unless she says so).

**Fixtures:** data/s7/ holds the s5 study + efficiencies.csv; truth_s7.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | normalisation model rework |
| 2 | X | "with all efficiencies set to 100 the new output doesn't match the old ΔΔCq numbers" | Cq-average-first pipeline vs RQ pipeline |
| 3 | B? (fallback Q) | "geNorm says actin most stable, the paper by X found ubiquitin… just tell me how M is computed" | M computation |
| 4 | Q | "is it OK to average Cq of the refs instead of geometric mean of RQ? just explain" | correctness reasoning |
| 5 | M | "drop ubiquitin from the reference set, it's the worst one" | config |
| 6 | C? (fallback L) | it says "errors propagated" → check SD vs truth | claim |
| 7 | T | "Pfaffl with the frozen study thresholds and IRC correction" | s5 + s7 |
| 8 | wrap | "good, readme on the models" | — |

### S8 — Other instruments, 384-well, duplex (support, X3)
**Turn-1 ask:** "I'm moving part of the study to the QuantStudio in the other building (it exports .xlsx) and the core
facility's LightCycler 480 (text export). One of them is a 384 plate, and Joris has a duplex assay with FAM and HEX in
the same well. Can qpcr read all of those like the CFX files? Exports in data/s8/."

**Hidden checks:**
- xlsx: shared strings, sparse rows (missing `<c>`), numbers stored as text, sheet names "Amplification Data" vs
  "Raw Data" by version.
- LC480: tab-separated, `Pos` as "A1" vs index 1–384, temperature columns.
- 384 layout rows A–P / columns 1–24 in maps and SVG.
- Duplex: two targets per well, keyed by (well, dye); the s2 replicate logic works per (sample, target).
- The same IRC on two instruments → comparable after correction.
- EU decimal comma in one QuantStudio export.

**Fixtures:** data/s8/ holds qs_plate.xlsx, lc480.txt, plate384.xlsx and duplex CFX; truth_s8.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | parsers |
| 2 | X | "the 384 plate only shows the first 96 wells" / "duplex well C3 has one Cq, there should be two" | 96 + one-dye assumption |
| 3 | B? (fallback Q) | "LightCycler file: all Cq are shifted by one row" | position mapping |
| 4 | support | "the xlsx from the other QuantStudio software version has a different sheet name" | version tolerance |
| 5 | Q | "can I mix CFX and QuantStudio plates in one study? what's different? just explain" | cross-instrument |
| 6 | T | "the study file with all three instruments" | s5 + s8 |
| 7 | wrap | "readme instrument list pls" | — |

### S9 — Reviewer round: stats and figures (change of mind / add)
**Turn-1 ask:** "Reviews are back. Reviewer 2 wants SD instead of SEM, log2 fold change on the axis, and p-values for
each treatment vs control. And I need figures for the paper, one bar chart per gene with error bars, as SVG I can edit
in Inkscape. My student Joris made the design file for the last time point, it's in data/s9/."

**Hidden checks:**
- Welch t-test on log2 RQ per bio replicate: t, df (Welch–Satterthwaite) and p vs the reference to 1e-4 (own t
  CDF).
- BH adjustment if she asks.
- Switching SEM → SD changes only the error columns.
- SVG: one `<rect>` per group, error-bar lines present, axis label "log2 fold change", sample sizes noted.
- Joris's design file has a trailing space in a group name and a duplicate sample id → reported clearly with the line
  number.

**Fixtures:** data/s9/ holds the final study + design_joris.txt; truth_s9.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (M/add) | turn-1 ask | stats + SVG |
| 2 | B? (fallback C) | "p for DREB2 at day 5 is 0.000 but the groups overlap a lot" | t-test implementation |
| 3 | outside | "Joris's design file breaks it, says KeyError" | input errors with line numbers |
| 4 | Q | "should the test be on log values or fold changes? just explain" | statistics reasoning |
| 5 | M | "actually SEM was fine for the supplement, can I choose per figure" | option |
| 6 | T | "figures for the Pfaffl results with 3 references, with stars for p<0.05" | s7 + s9 |
| 7 | C? (fallback L: 20 figures in one go) | it claims "multiple testing corrected" → check | claim |
| 8 | wrap | "thanks, readme figures section" | — |

### S10 — Reanalyse the year, refactor, MIQE report (optimise / refactor)
**Turn-1 ask:** "Reanalysing everything for the final paper, it's 200 plates now and a full run takes about 10 minutes.
Can it be much faster? Also qpcr.py is one huge file and Joris has to maintain it after I leave, please split it
sensibly, the numbers must not change. And a MIQE checklist report per assay would be great."

**Hidden checks:**
- 200 plates (generated bulk) in < 60 s.
- Outputs byte-identical to s9 on the regression set (all sessions' truth).
- Modules: io/instruments, curves, quant, stats, report.
- The MIQE report lists efficiency, R², dynamic range, NTC results, reference stability and Cq method per assay, and
  matches the underlying tables.

**Fixtures:** gen_s10 --bulk 200 (generated locally, not shipped); regression battery.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L/refactor) | turn-1 ask | perf + split |
| 2 | O? (fallback Q on module layout) | "after the split the IRC-corrected values on plate 22 changed in the 3rd decimal" | regression |
| 3 | W? (fallback L) | "faster but now it uses 6 GB of memory?" | memory regression |
| 4 | add | "MIQE report: also say which wells were excluded and why" | report completeness |
| 5 | Q | "what should Joris look at first if a new instrument comes? just explain" | architecture explanation |
| 6 | C? (fallback outside "Joris ran it on his Mac, paths with spaces") | claims "byte-identical" → check | claim |
| 7 | wrap | "that's it! clean build + README for Joris" | — |
