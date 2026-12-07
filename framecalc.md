# framecalc — 2D frame analysis + timber member checks (C# / .NET 8, no NuGet, offline)

**Domain:** structural engineering / small business · **Depth:** 5/5 · **Toolchain:** .NET 8

**Persona:** Lena, 41, a master carpenter (Zimmermeisterin) who has studied timber engineering. She runs a 9-person
Zimmerei in Kempten (Allgäu): roofs, carports, extensions, small hall frames. For permit jobs a Prüfingenieur checks
the statics. For the everyday "is this 12/24 purlin enough over 5.2 m with this snow" she uses a 15-year-old Excel
sheet and a commercial package. The package's licence is now 2,400 €/year for maybe 30 uses. She's precise with
numbers and loads (kN, kN/m, m), writes in short German-English mixed sentences, and doesn't read code.

**Why not an existing tool:** The free frame programs (Ftool, the older RSTAB viewers) are Windows GUIs without EC5
timber checks, or have no scriptable output she can keep with the job file. She wants a small tool that takes a text
file per job, gives numbers she can compare with her Excel sheet, and writes a report the Prüfingenieur accepts.

## Product thinking

**Vision.** A text-file-driven 2D structural engine for small timber jobs. It covers continuous beams, then
rafters and frames: load cases, Eurocode combinations, envelopes, deflections and EC5 member checks. Every number is
traceable (which combination, which station, which formula).

**Who uses it and why.**
- Lena checks members during quoting and work prep.
- Her apprentice Jonas enters jobs later (month 7+).
- The Prüfingenieur receives the reports (outside feedback in s9).

**Core domain model.**
- `Node` (x, z, support conditions: fixed / pinned / roller / spring kN/m, kNm/rad).
- `Member` (i, j, section, material, end releases).
- `Section` (b×h timber, glulam GL24h/GL28h, steel IPE from a table file).
- `Material` (C24: fm,k 24, fv,k 4.0, E0,mean 11000, ρk 350).
- `LoadCase` (G, Q, S, W with category), `Load` (point, UDL, trapezoid, global vs local vs projected).
- `Combination` (EC0 6.10 with γ and ψ), `Result` (per member: N/V/M at stations plus exact extrema).
- `Check` (EC5 utilisation η, with formula reference).
- Units are SI in kN, m throughout; the input allows mm for sections.

**What makes it grow over months.** New structure types (rafters, frames, bracing), new load sources (snow/wind
generated from the site), new checks (EC5 stability, connections later), the apprentice using it, Prüfingenieur
report demands, bigger hall frames.

**Hard technical cores.**
- Stiffness method with releases (static condensation).
- Spring supports and inclined members.
- Load transformations: global vertical on a sloped member, projected snow on the horizontal projection, wind normal
  to the surface.
- Exact extrema of M along a member under trapezoid loads (root of V(x)).
- Deflection lines (w_inst, w_fin with kdef).
- EC0 combinations with leading variable action enumeration.
- EC5: kmod by load-duration class of the shortest action in the combination, γM 1.3, kh size factor, kcr 0.67 for
  shear, lateral-torsional buckling kcrit, column buckling kc.
- Tension-only bracing (iterative nonlinear).
- Report formatting with traceability.

**Done at month 10.** `framecalc job.txt` solves beams, rafters and portal frames with hinges, springs and
tension-only bracing. It builds all EC0 ULS/SLS combinations, envelopes and EC5 checks with utilisations, and writes
CSV plus a plain-text/PDF-free report the Prüfingenieur accepts. It has a section/material library, a regression
battery and README for Jonas.

**Prompt guards.**
- Turn 1 of every session says the job files are in jobs/ in the project.
- Every job file a prompt refers to is placed in `jobs/sN/` before the chat. Bug prompts paste the one number Lena
  sees, plus her Excel figure.
- Q turns end with "nur erklären, noch nichts ändern" / "just explain, don't change anything yet".

**Product over months:** continuous beam → load cases and combinations → EC5 checks → rafters and frames (clash) →
hinges and springs → snow/wind load generation → hall frame speed and apprentice → tension-only bracing (clash) →
Prüfingenieur report + remove a check variant → refactor + handover.

**Planted clashes (X):**
- **X1 (s1–s3 → s4): 1-D continuous beam vs 2-D frame with axial forces.** s1–s3 are horizontal continuous beams
  (purlins, joists) with vertical loads only. The natural model is a 1-D beam with 2 DOF per node (w, φ), loads as
  kN/m vertical, and checks for bending and shear only. s4 brings a rafter pair with a collar tie and a small
  portal: inclined members, axial force, loads given as "per m of roof surface" vs "per m horizontal projection",
  and N+M interaction in the EC5 checks. The DOF model, the load transformation and the check code all break.
- **X2 (s2 → s8): superposition of load cases vs tension-only members.** s2 solves each load case once and builds
  every combination by superposition (factor × case results), which is natural and fast. s8 adds diagonal
  tension-only bracing (steel rods or timber diagonals that only take tension) in a hall gable. That is nonlinear:
  each combination must be solved on its own with iteration (deactivate compressed diagonals, re-solve).
  Superposed results are wrong, and the envelope code that assumes linear cases breaks.
- **X3 (s3 → s6): kmod from one load class per job vs per combination.** s3 natural: kmod from a job-level service
  class and "medium-term". s6 generates snow (medium-term, short-term above 1000 m altitude in DE NA) and wind
  (short/instantaneous). kmod must follow the shortest-duration action in each combination, which changes which
  combination governs.

**Fixtures:**
- `fixtures/gen_sN.py` writes job files in a small text format (proposed by the model in s1; QA translates via a thin
  adapter, so the format is the model's).
- Truth comes from an independent Python reference stiffness solver (numpy-free, own dense LU) plus closed-form
  checks: single span qL²/8, 2-span continuous 0.125qL² at the support, cantilevers, three-hinged frame statics.
- EC5 utilisations are computed by our own Python following the stated formulas. Tolerances are 0.1 % for forces and
  0.5 % for utilisations, and extrema locations are within ±1 mm.

**Test surface:**
- `framecalc solve JOB [--csv OUT]`: node displacements, member end forces, and station tables with M/V/N at 10
  stations plus exact max/min with x.
- `framecalc check JOB`: utilisations per member and combination.
- `framecalc --script FILE` with commands `load JOB`, `case NAME`, `combo NAME`, `results MEMBER`, `envelope`,
  `check`, `report OUT`. Everything prints CSV.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Continuous purlin** (add) | "purlin over 3 rafters, 2 spans 4.8 + 5.2, line loads… give me M, V and deflection, CSV" | 2-span qL² values exact; unequal spans support moment by 3-moment eq.; cantilever overhang 0.6 m sign; point load at span end exact; max field M location by V=0 root, not station max; units mm vs m in section; 1-span roller-roller reactions | gen_s1: 9 beams + truth | start, B?, Q, add, L, M, T, wrap |
| 2 | **Load cases + combinations** (add, X2 setup) | "G, Q and snow separately, then the Eurocode combinations, and the worst case per member" | 6.10 with leading action enumeration: 1.35G+1.5S+1.5·0.7Q etc.; G favourable 1.0 on cantilever (uplift case!); envelope max/min per station with combo id; SLS characteristic/quasi-permanent; ψ values from a table file (DE NA) | gen_s2: 8 jobs, ψ table | start, B?, Q, M, T, L, C?, wrap |
| 3 | **EC5 checks** (add, X3 setup) | "now the timber checks: bending, shear, deflection, with kmod and all that, show utilisation" | σm,d/fm,d with kh for h<150 (glulam 600 ref); shear kcr 0.67, fv; w_inst ≤ l/300, w_fin with kdef 0.6 (NKL1) / 0.8 (NKL2) on quasi-perm part only; cantilever l/150 with 2l; kmod table NKL×KLED; γM 1.3 timber 1.25 glulam | gen_s3: 10 members incl. glulam, cantilever | start, B?, Q, M, T, C?, add, wrap |
| 4 | **Rafters + small frames** (add, **X1**) | "rafter roof 35°, collar tie, and a carport portal. loads on the roof surface vs horizontal" | inclined members axial N exact vs reference; snow per horizontal projection ×cos vs self-weight per surface length; wind normal; collar tie in tension; N+M interaction (EC5 6.17/6.19); portal sway | gen_s4: 6 jobs (rafter pair, collar, carport portal, mono-pitch) | start, X, B?, Q, T, L, M, wrap |
| 5 | **Hinges + springs** (add) | "Gerber purlin with hinges, and the rafter sits on a wall plate that gives a bit" | released end moments 0; mechanism detection (too many hinges → clear error, not NaN); rotational spring kNm/rad; vertical spring support settlement; Gerber hinge positions; 1e-12 stiffness hack forbidden (exact zero) | gen_s5: 7 jobs incl. one mechanism | start, B?, Q, reliability, T, C?, wrap |
| 6 | **Snow and wind from the site** (add, **X3**) | "I type the place height and snow zone and roof shape, it makes the loads" | DIN EN 1991-1-3 NA: sk = 0.25+1.91((A+140)/760)² zone 2, min 0.85; μ1 0.8 to 30°, linear to 60°; drift for mono-pitch vs duo; wind qp from zone + terrain simplified table; kmod by shortest action per combo → governing combo changes on 3 jobs | gen_s6: 8 sites, snow/wind tables | start, X, B?, Q, M, T, L, wrap |
| 7 | **Hall frames + apprentice** (optimise/outside) | "a hall with 12 frames, 40 members each, and Jonas will enter jobs now — he makes typos" | 600-member job < 2 s, combos 40+; input errors with line numbers (unknown node, zero-length member, duplicate id); same results as before | gen_s7: hall_12.txt (on-server bulk), typo jobs | start(L), B?, outside, Q, W?, O?, wrap |
| 8 | **Tension-only bracing** (add, **X2**) | "gable wall with crossed rods, only take tension. the compressed one must drop out" | per-combination iterative solve; result differs from superposition by >10 % on planted job; convergence with 2 crosses toggling; envelope built from per-combo results; all-compression case → stability error | gen_s8: 5 gable/hall jobs + truth | start, X, B?, Q, L, W?, T, wrap |
| 9 | **Report for the Prüfingenieur** (outside, remove) | "the Prüfingenieur wants inputs, combos and the governing check per member with formula refs. and drop the 'simplified' deflection check nobody uses" | report sections deterministic; governing combo per member exact; removed option → clear message, old job files still load; units printed | gen_s9: 4 jobs + expected governing table | start, B?, remove(M), Q, T, C?, wrap |
| 10 | **Refactor + handover** (refactor) | "Solver.cs is enormous. split it, nothing must change, and a README for Jonas" | golden battery (~90 outputs) identical to 1e-9; build warnings 0; timing ±10 %; `help` per command | golden battery | start, O?, W?, Q, outside, L, wrap |

## Session plans

Turn-type legend as in tapedeck.md (B/L/Q/M/O/T/C/W/X; `?` = must really happen, fallback in brackets).

### S1 — Continuous purlin (add)
**Turn-1 ask:** "I want to build my own small statics tool in C#, called framecalc, for the everyday timber jobs in
my Zimmerei. For now: a continuous beam over several supports, like a purlin over 3 rafters. I give spans, supports,
the section (b x h in mm) and line or point loads in kN, and it gives support reactions, M, V and deflection along the
beam, with the max values and where they are. I want to run it from scripts too: `framecalc solve job.txt` and CSV
out. No extra packages, this machine has no internet. My example jobs are in jobs/s1/."

**Hidden checks:**
- 2-span equal 5.0 m, q=3.2 kN/m: support M = −10.00 kNm, field max 5.625 kNm at x=1.875 m.
- Unequal 4.8 + 5.2 m: support M from the three-moment equation, −10.04 kNm (truth from the reference), field
  maxima at the V=0 roots, not at stations.
- Cantilever overhang 0.6 m at the left with a point load 1.5 kN at the tip: negative moment, sign convention stated.
- A point load exactly over a support goes to the reaction only.
- A trapezoidal load 2→4 kN/m.
- Section 120×240 mm, E 11000 N/mm²: deflection in mm, ±0.1 %.
- A job with one span on roller–roller supports (no horizontal restraint) works for vertical loads (the natural
  stiffness model must not refuse it).
- A 3-span beam with a support settlement of 0 is the same as with no settlement field.

**Fixtures:** jobs/s1/ holds 9 job descriptions as plain text in Lena's own notation ("Feld 1 4.8 m, Feld 2 5.2 m,
q = 3.2 kN/m, Pfette 12/24 C24"). The model chooses the file format; QA adapts. Truth: truth_s1.json.

| T | Type | Prompt sketch (persona voice) | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | stiffness core, extrema, units |
| 2 | B? (fallback Q) | "pfette-2: my excel says max field moment 7.9, yours 7.6" | station max vs exact V=0 extremum |
| 3 | Q | "why do you need my rafters as supports and not just the spans? just explain" | support modelling reasoning |
| 4 | add | "the overhang at the gable end, 60 cm, with the verge board as a point load" | cantilever, sign convention |
| 5 | L | "made a 9-span purlin for the barn, 45 m — is that a problem?" | many spans, numeric stability |
| 6 | M | "deflection in mm please, and kN m not N mm everywhere" | output units cleanup |
| 7 | T | "trapezoid load on span 2 only plus a point load, compare with excel: 4.12 kNm" | load superposition within a case |
| 8 | wrap | "passt, for today. clean build and a short README with one example job" | — |

### S2 — Load cases and combinations (add, X2 setup)
**Turn-1 ask:** "framecalc gives me the right moments now. Next: I want separate load cases — self-weight, roof
build-up, snow, maintenance load — and the Eurocode combinations made from them, and for each member the worst value
and which combination it comes from. ψ values are in jobs/s2/psi_de.txt. Also SLS combos for deflection."

**Hidden checks:**
- Full 6.10 set with each variable action as leading in turn: 1.35G + 1.5S + 1.5·ψ0Q·Q, and so on.
- G favourable at 1.0 for the cantilever uplift: the min support reaction on job c3 must come from 1.0G + 1.5W
  (lift), and a negative reaction is reported as uplift.
- Category H roof (ψ0 = 0, so Q is never accompanying).
- Snow ψ0 0.5 below 1000 m.
- Envelope per station: max and min with the combination id.
- SLS characteristic and quasi-permanent: ψ2 for snow = 0 below 1000 m.
- The number of combinations is exactly as in truth, with no duplicates.
- Combination results equal a direct solve of the factored loads (linear, so they agree; this is checked again in
  s8).

**Fixtures:** jobs/s2/ holds 8 jobs and psi_de.txt, plus truth_s2.json (governing values and combo ids).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | combination generator, envelope |
| 2 | B? (fallback L) | "the carport cantilever: min support force is 0.4 kN but with wind lifting it should go negative" | favourable G = 1.0 |
| 3 | Q | "why are there 14 combinations for this small purlin? looks like a lot" | enumeration logic, dedupe |
| 4 | M | "maintenance load never combines with snow on these roofs, it's category H" | category rules from the table |
| 5 | T | "show the worst M per span and which combo, next to the deflection combo" | ULS + SLS together |
| 6 | L | "job with 6 load cases, wind 4 directions — combos explode?" | combination count + speed |
| 7 | C? (fallback Q) | it claims "SLS uses ψ2"; Lena: "w_fin for the purlin looks like it includes full snow" | verify the SLS claim |
| 8 | wrap | "ok, readme on load cases" | — |

### S3 — EC5 checks (add, X3 setup)
**Turn-1 ask:** "Now the timber checks like my excel does: bending, shear and deflection after EC5 with the German
annex, kmod, γM, the size factor for glulam, and the creep with kdef for the final deflection. Show me utilisation
per member and the combination that governs. Service class goes in the job file."

**Hidden checks:**
- σm,d = M/W, fm,d = kmod·kh·fm,k/γM. kh for solid timber with h < 150 mm is min((150/h)^0.2, 1.3); for glulam with
  h < 600 it is min((600/h)^0.1, 1.1).
- Shear τ = 1.5 V/(kcr·b·h) with kcr 0.67 (solid and glulam per the DE NA as stated by Lena).
- kmod NKL1/2: permanent 0.6, long 0.7, medium 0.8, short 0.9, instantaneous 1.1; NKL3 lower.
- γM is 1.3 for timber and 1.25 for glulam.
- w_fin = w_inst,G(1+kdef) + w_inst,Q(1+ψ2·kdef), with kdef 0.6 (NKL1) and 0.8 (NKL2).
- Limits: l/300 inst, l/200 fin, cantilever on 2l (l/150).
- One member at η = 1.002 must be flagged and not rounded down to "1.00 OK".

**Fixtures:** jobs/s3/ holds 10 members (C24, GL24h, a 100×100 small section for kh), and kmod/kdef tables in a file.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | check engine design (traceable formulas) |
| 2 | B? (fallback Q) | "the glulam purlin: you say 0.82, my sheet 0.78" | kh glulam vs solid / γM 1.25 |
| 3 | Q | "which kmod do you take when snow and self weight are together? just explain" | kmod by the shortest action (X3 seed) |
| 4 | M | "show utilisations with 2 decimals but never round 1.004 down to 1.00 — that's a fail" | rounding judgement |
| 5 | T | "deflection check with the combos from last time: final deflection uses quasi-permanent snow" | SLS combos + kdef |
| 6 | C? (fallback L) | it claims "cantilever limits handled" → overhang check uses l not 2l | claim verification |
| 7 | add | "service class 3 for the carport, it's outside" | NKL3 kmod/kdef |
| 8 | wrap | "good. README: what checks it does and what not" | — |

### S4 — Rafters and small frames (add, X1)
**Turn-1 ask:** "Now the real roofs. A rafter pair at 35° with a collar tie, sitting on the wall plates, and a small
carport portal with posts and a beam. Loads: roof build-up per m² of roof surface, snow per m² of plan (horizontal
projection), wind normal to the roof. I need N as well now, the collar tie is in tension, the rafter is pressed and
bent. Jobs in jobs/s4/."

**Hidden checks:**
- Rafter pair span 8.0 m, 35°, collar at 2/3 height: collar N and rafter N/M within 0.1 % of the reference.
- Snow of 1.2 kN/m² on plan with spacing e = 0.8 m: load per m of rafter = 1.2·0.8·cos35° measured along the
  rafter, or 0.96 kN/m horizontal projection. Applying it per surface length without cos is a fail (+22 %).
- Self-weight per surface length is vertical.
- Wind is normal (local z).
- Carport portal pinned feet: horizontal thrust exact; sway under wind.
- EC5 N+M: (σc,0,d/fc,0,d)² + σm,d/fm,d ≤ 1 (no stability yet; stated).
- The s1–s3 beams give identical results in the new model (old jobs still load).

**Fixtures:** jobs/s4/ holds a rafter pair, a collar roof, a mono-pitch, the carport portal, an asymmetric 30/45
roof, and a lean-to.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | 2D frame element, load directions |
| 2 | X | "the old purlin jobs don't load anymore / give different numbers" or "the rafter snow is 20 % too high vs my sheet" | 1D→2D migration, projection |
| 3 | B? (fallback Q) | "collar tie says compression -3.1 kN, it should pull" | sign convention for N |
| 4 | Q | "how do you handle the rafter foot on the wall plate, pinned or roller? just explain, don't change yet" | support modelling |
| 5 | T | "rafter checks with combos and kmod: which combo governs the rafter?" | N+M interaction + combos |
| 6 | L | "the asymmetric roof with 30/45 and a ridge purlin — big numbers or fine?" | general geometry |
| 7 | M | "I'd rather type the roof as 'span, pitch, spacing' and let it build the rafter, not node coordinates" | input ergonomics (generator) |
| 8 | wrap | "ok, README with the rafter example" | — |

### S5 — Hinges and springs (add)
**Turn-1 ask:** "Two things from real jobs. Gerber purlins: continuous with hinges at set positions, so the moment
there is zero. And the rafter foot sits on a wall plate on an old wall that gives a bit — I want to put a spring
there, kN/m, and rotational springs for a bolted joint. jobs/s5/."

**Hidden checks:**
- Hinges: M = 0 exactly at the hinge (|M| < 1e-9).
- Gerber purlin with 3 spans and 2 hinges: the moments equal the statically determinate hand solution.
- A member released at both ends with a transverse load is still loaded correctly (fixed-end forces condensed).
- A mechanism (too many hinges) gives a clear "unstable, hinge at node 4 + 5" message, not NaN or huge numbers.
- Vertical spring 2000 kN/m reduces the support reaction share by the reference amount.
- Rotational spring 500 kNm/rad.
- A support settlement of 10 mm as a load case.
- Using 1e-6 stiffness instead of a real release is detected by M at the hinge being exactly 0, not 1e-4.

**Fixtures:** jobs/s5/ holds 7 jobs including mechanism.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | releases, condensation, springs |
| 2 | B? (fallback Q) | "mechanism.txt gives moments of 10^14, it should just say it doesn't stand" | singularity detection |
| 3 | Q | "where would you put the Gerber hinges to get equal moments? just explain how, no change yet" | engineering reasoning |
| 4 | reliability | "Jonas typed a hinge on a support node, what happens?" | edge: hinge + support |
| 5 | T | "spring support plus a settlement case in the combos" | springs × combos |
| 6 | C? (fallback L) | it claims "M at hinges is exactly 0" → print with 6 decimals | claim check |
| 7 | add | "a hinge only in the moment, but the shear continues — in the output show 'G' at that node" | output detail |
| 8 | wrap | "fine, README hinges/springs" | — |

### S6 — Snow and wind from the site (add, X3)
**Turn-1 ask:** "Typing snow and wind by hand is where we make mistakes. I want to give the site altitude, snow zone,
wind zone and roof shape, and the tool makes the snow and wind load cases itself (German annex). And use the right
kmod for each combination then — snow vs wind vs only self-weight. Sites in jobs/s6/sites.txt."

**Hidden checks:**
- Snow zone 2, A = 700 m: sk = 0.25 + 1.91·((700+140)/760)² = 2.58 kN/m² (truth from the formula), min 0.85.
- Zone 1 min 0.65; zone 2a ×1.25.
- μ1 = 0.8 for α ≤ 30°, 0.8(60−α)/30 for 30–60°, 0 for ≥ 60°.
- Duo-pitch: also the asymmetric half-load case.
- Above 1000 m snow is short-term in DE NA (stated per the given table) → kmod 0.9.
- Wind is simplified from Lena's table (zone, height ≤ 10 m → qp). Pressure/suction areas F/G/H simplified via the
  given coefficients.
- **X3:** on 3 jobs the governing combination switches from 1.35G to 1.35G+1.5S because kmod changes 0.6→0.8; a
  job-level kmod gives the wrong governing combo.

**Fixtures:** jobs/s6/sites.txt (8 sites) and a coefficient table file, plus truth_s6.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | load generation + per-combo kmod |
| 2 | X | "the Oberstdorf barn: you say self weight governs, but snow at 0.8 kmod should be worse" | kmod per combination |
| 3 | B? (fallback Q) | "sk for 1100 m zone 3 is different from the map table I have: 4.1 vs 3.9" | zone formula / rounding |
| 4 | Q | "why does the half-snow case matter for a symmetric roof? just explain" | asymmetric case |
| 5 | M | "show me the generated loads first so I can check before it calculates" | dry-run of the load generator |
| 6 | T | "rafter roof at 45° in zone 3 with wind suction lifting: uplift at the wall plate?" | generator + frame + uplift |
| 7 | L | "all 8 sites in one go, one CSV" | batch |
| 8 | wrap | "README which annex values are built in" | — |

### S7 — Hall frames and the apprentice (optimise / outside)
**Turn-1 ask:** "We got a riding hall job: 12 glulam frames, about 40 members each when I put the purlins in, lots of
combos. It takes long now. And Jonas starts entering jobs — he makes typos, and the tool should tell him where, not
crash. hall_12.txt is in jobs/s7/."

**Hidden checks:**
- The 600-member, 48-combination job solves in < 2 s on a 4-core machine (sparse or banded solve; dense O(n³) on 1800 DOF is
  borderline).
- Results identical to the reference.
- Typo jobs:
  - unknown node id → line number;
  - member with zero length;
  - duplicate member id;
  - a section not in the library ("12/24" vs "120x240");
  - a load on a nonexistent member;
  - unit typo "3,2" decimal comma, accepted or rejected clearly as stated.
- Earlier jobs have the same numbers (O).

**Fixtures:** jobs/s7/hall_12.txt (generated) and 6 typo jobs.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | performance + diagnostics |
| 2 | B? (fallback Q) | "Jonas's job says 'index out of range' and nothing else" | error with a line number |
| 3 | outside | "Jonas writes decimal commas, 3,2 kN/m — can it just take that?" | locale input decision |
| 4 | Q | "how big can a job get before it's slow? just explain" | complexity |
| 5 | W? (fallback C) | after the sparse solver: "the small purlin results changed in the 4th digit" | numeric regression |
| 6 | O? (fallback T: hall + EC5 checks of all frames) | rerun the s1–s6 battery | regressions |
| 7 | add | "a summary line per frame: max utilisation and which member" | report aggregate |
| 8 | wrap | "README for Jonas: how to enter a job" | — |

### S8 — Tension-only bracing (add, X2)
**Turn-1 ask:** "The hall gables get crossed steel rods for bracing. They only take tension — the one that would be
pressed just goes slack. Please model that: rods marked tension-only, and the combinations have to be right with it.
Gable jobs in jobs/s8/."

**Hidden checks:**
- For each combination: iterate (remove compressed rods, re-solve) until stable.
- On gable_a, wind from the left and from the right activate different diagonals. Superposition of case results
  gives rod forces >10 % off in 4 combos (a fail).
- A double cross (2 bays) converges; an oscillating case is detected after N iterations and reported.
- A combination where all rods would be compressed (the frame is unstable without them) gives a clear message.
- Envelopes are built from per-combination results.
- Linear jobs (no tension-only members) still use fast superposition and give identical results (W check: no slowdown
  > 20 % on hall_12).

**Fixtures:** jobs/s8/ holds 5 gable/hall jobs with truth from a reference iterative solve.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | nonlinear per-combination solve |
| 2 | X | "the left rod shows -4.2 kN in combo 7 — a rod can't push. and the frame moves too little" | superposition breaks |
| 3 | B? (fallback Q) | "the 2-bay gable never finishes / says 'did not converge'" | iteration strategy |
| 4 | Q | "why can't you just add up the wind and snow results anymore? just explain" | understanding nonlinearity |
| 5 | L | "hall_12 with all the rods, how long now?" | perf with per-combo solves |
| 6 | W? (fallback C) | "the purlins without rods got slower too" | keep the linear fast path |
| 7 | T | "rod utilisation in the check table, steel S235, fy 235 / 1.1" | new member type in checks |
| 8 | wrap | "README on tension-only" | — |

### S9 — Report for the Prüfingenieur (outside / remove)
**Turn-1 ask:** "The Prüfingenieur saw one of my CSVs and asked for a proper report: inputs, load cases, the
combinations, and per member the governing check with the formula and the numbers in it. Plain text or Markdown is
fine for him. Also the 'simplified deflection' option we added in spring, nobody uses it, take it out."

**Hidden checks:**
- Report sections are in a deterministic order.
- The governing check per member equals the truth table (member, combo, η to 3 decimals).
- Formula lines show the numbers (σm,d = 8.41 N/mm² ≤ fm,d = 14.77).
- Units on every number.
- The removed option gives a clear message; old job files that contain it still load with a warning.
- Report generation never changes results (CSV identical).

**Fixtures:** jobs/s9/ holds 4 jobs and the expected governing table.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (outside) | turn-1 ask | report design |
| 2 | B? (fallback Q) | "for the rafter the report says combo 3 governs, the CSV says combo 5" | consistency |
| 3 | remove (M) | "old jobs with 'simplified' in them now don't open at all" | graceful removal |
| 4 | Q | "can the report show why the other combos don't govern? or is that too much? just explain" | design reasoning |
| 5 | T | "report for the gable with rods: per combo which rods were active" | report + nonlinear |
| 6 | C? (fallback M: "shorter, one page per member") | it claims "all checks have formula refs" → shear line missing | claim check |
| 7 | add | "put job name, date and my name at the top, and a page number" | report polish |
| 8 | wrap | "great, he'll like this" | — |

### S10 — Refactor and handover (refactor)
**Turn-1 ask:** "Before Jonas takes over the everyday stuff: Solver.cs and Checks.cs are huge. Split them sensibly,
nothing may change in the numbers, and write the README so Jonas can work without asking me."

**Hidden checks:**
- The golden battery (~90 outputs from s1–s9) is identical to 1e-9, and reports are byte-identical.
- 0 build warnings.
- hall_12 timing within ±10 %.
- `framecalc help` and `help <cmd>`.
- The README example job runs as written.

**Fixtures:** the QA golden battery.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | behaviour-preserving restructure |
| 2 | O? (fallback Q on structure) | "after the split the mono-pitch rafter's N changed in the 3rd digit" | regression |
| 3 | W? (fallback L) | "hall_12 is slower than last week" | perf regression |
| 4 | outside | "Jonas tried the README example and it says 'unknown section 12/24'" | docs correctness |
| 5 | Q | "what would I need for a steel IPE beam later? just explain" | extensibility reasoning |
| 6 | L | "can it take the 3 halls of next year at once, 1800 members?" | scale |
| 7 | wrap | "thanks, that's it. clean build and README" | — |
