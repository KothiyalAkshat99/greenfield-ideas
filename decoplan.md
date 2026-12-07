# decoplan — decompression planner and dive-log analyser for teaching (Rust, std only, offline)

**Domain:** sport / physiology modelling · **Depth:** 4/5

**Persona:** Kemal, 44, technical diving instructor running a small dive centre in Kaş, Turkey. He teaches nitrox,
deco and trimix courses and reviews students' dive-computer downloads (UDDF exports, Subsurface XML). He wants a tool
that shows *why* a schedule has the stops it has: tissue loadings, gradient factors and gas switches. It must
reproduce the published Bühlmann ZHL-16C maths exactly so he can put tables in his course handouts. It is a
**teaching and planning-understanding tool**, not something anyone dives with. He says so himself, and the README
must say so. He is precise about units (msw, bar, ppO2) and knows the algorithm well, but not code.

**Why not an existing tool:** The free planners (Subsurface, MultiDeco) are black boxes for his students, use
different conventions, and don't show per-tissue workings or compare plan vs actual on a student's log. He wants
stated conventions and printable CSV workings.

## Product thinking

**Vision.** A transparent Bühlmann implementation with stated conventions (water density, ambient pressure model,
ascent rates, stop rounding). It plans, explains and compares, and every number in a handout can be reproduced.

**Who uses it and why.** Kemal for course material and reviewing students. Students read the CSVs. A colleague in
month 7 asks about altitude lake dives.

**Core domain model.**
- `Environment`: surface pressure, water density, metres-to-bar rule.
- `Gas`: O2/He/N2 fractions, MOD and switch depth.
- `Segment`: depth from→to, time, gas, rate. Constant-depth and linear segments are distinct.
- `TissueState`: 16 compartments × N2/He partial pressures.
- `Model`: ZHL-16C coefficients a/b and half-times, combined a/b for He+N2 weighted by partial pressures.
- `GF`: low/high and the interpolation anchor at the first stop.
- `Planner`: ascent schedule with stop rounding.
- `Oxygen`: CNS% (NOAA table interpolation) and OTU.
- `Profile`: logged samples.
- `Comparison`: plan vs log.

**What makes it grow over months.** New course levels (deco → trimix → CCR), real student logs, repetitive and
altitude dives, gas logistics, and handout formatting.

**Hard technical cores.**
- Schreiner equation for linear depth change (not stepping).
- Exact Haldane for constant depth.
- The water-vapour pressure convention (0.0627 bar).
- Combined He/N2 M-values.
- GF interpolation from the first stop depth (fixed once the first stop is found).
- The stop search: first stop = ceiling rounded up to 3 m; stop time minimal so the next stop is allowed, at
  1-minute granularity.
- Ascent between stops at a set rate counted in the stop or not (a convention).
- Gas switch at MOD with the ppO2 limit 1.6 deco / 1.4 bottom.
- CNS from the NOAA ppO2 table with interpolation; OTU = t·((ppO2−0.5)/0.5)^0.83.
- SAC → gas volumes per cylinder with reserve rules.
- Parsing UDDF/Subsurface XML (std only, a hand-written XML subset) with units (K, Pa, s).
- Sampled profiles, with Schreiner between samples.
- CCR constant setpoint: inert fraction depends on depth, with the diluent hypoxic at the surface.

**Done at month 10.** `decoplan plan` (OC + trimix + CCR + bailout), `decoplan tissues`, `decoplan log FILE` (tissue
replay, ceiling violations, ascent-rate warnings, plan vs actual), repetitive and altitude dives, gas plans, and
handout CSV. Every convention is in one documented settings file, with a README stating teaching use only.

**Prompt guards.**
- Student logs and settings are placed in `dives/sN/` before the chat.
- Turn 1 says the student files are in dives/sN/.
- Prompts give the plan inline ("45 m for 25 min on 21/35, GF 30/80") and the numbers he expected from his own course
  tables.
- Q turns say "just explain".
- No life-support framing. Kemal always says "for the course handout" or "to show students".

**Product over months:** no-stop limits + tissue workings → deco stops + GF → trimix + gas switches → oxygen
exposure + gas planning → real logged profiles (clash) → CCR setpoint + bailout (clash) → repetitive + altitude →
student log review → speed + settings file + remove a table format → refactor + handover.

**Planted clashes (X):**
- **X1 (s1 → s6): fixed gas fractions vs CCR setpoint.** Through s5 a gas is fixed fractions, and inspired inert
  pressure = (Pamb − PH2O) × f_inert, a constant per segment. That makes the Schreiner rate constant on linear
  segments. In s6, on a closed-circuit rebreather at setpoint 1.3, the inspired inert pressure is
  (Pamb − PH2O − 1.3) scaled by the diluent's inert ratio, and it changes non-linearly as the setpoint can't be held
  shallow (ppO2 = min(setpoint, Pamb−PH2O)). The fixed-fraction gas type and segment loader break. Bailout plans then
  switch from CCR to OC mid-ascent.
- **X2 (s1 → s5): square segments vs sampled profiles.** The planner models a dive as a few segments with exact
  Haldane/Schreiner per segment. In s5, students' computer logs are 2–10 s samples with jitter, surface intervals and
  gaps. They need per-sample Schreiner integration (thousands of steps), ceiling checks at every sample, ascent-rate
  computation with smoothing judgement, and a cumulative state carried across dives. The segment-based API, and any
  "plan only" assumptions in the output (like a single first stop), break.

**Fixtures:**
- `fixtures/gen_sN.py` with a pure-Python reference ZHL-16C (coefficients typed in from the published table, with
  the conventions fixed in truth.json):
  - surface 1.01325 bar;
  - 10 msw = 1 bar by default, with an optional density setting (salt 1.03, fresh 1.00) used from s7;
  - PH2O 0.0627;
  - descent 20 m/min, ascent 9 m/min, 3 m stops, last stop 3 m;
  - stop times rounded up to whole minutes.
- truth gives the stop schedule, runtimes, tissue pressures at chosen times, CNS/OTU and gas volumes.
- UDDF and Subsurface XML files generated from synthetic profiles with noise, including a planted fast ascent and a
  ceiling violation.
- All conventions are stated *in the turn-1 prompt* or in a settings file in the project, so the truth is fair.

**Test surface:**
- `decoplan plan --gas 21/35 --deco 50 --deco 100 --gf 30/80 --level 45:25` (CSV stops: depth, stop_min, runtime,
  gas).
- `decoplan tissues PLAN --at 30` (16 rows N2, He, ceiling).
- `decoplan log FILE` (warnings CSV + per-dive summary).
- `decoplan gas PLAN --sac 20`.
- `--script FILE`; a settings file `decoplan.conf`.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Tissues and no-stop limits** (add) | "own Bühlmann ZHL-16C in Rust for my course… square dive on air/nitrox: tissue pressures and no-stop time, as CSV" | Haldane exact; descent via Schreiner (not instant); PH2O; NDL to the minute (30 m air vs reference); nitrox 32 MOD 1.4 → refuse 40 m; 16 compartments incl. 1b (5.0 min, not 4.0) | conventions in prompt + truth | start, B?, Q, M, T, L, wrap |
| 2 | **Deco stops and gradient factors** (add) | "now dives past the no-stop: stops at 3 m steps, GF low/high like in my course" | first stop from GF-low ceiling rounded up; GF line anchored at first stop and fixed; stop times minimal whole minutes; ascent time between stops counted (stated); last stop 3 vs 6 m option; GF 100/100 = pure Bühlmann | gen_s2: 8 plans | start, B?, Q, M, C?, T, wrap |
| 3 | **Trimix + gas switches** (add) | "trimix 18/45 at 60 m, switch to 50% at 21 m and oxygen at 6 m" | He compartments + combined a/b; switch at MOD (ppO2 1.6) rounded to the stop grid; switch time (1 min) convention; isobaric counterdiffusion not modelled (stated); END/ppO2 warnings | gen_s3: 6 trimix plans | start, B?, Q, M, T, L, wrap |
| 4 | **Oxygen and gas planning** (add) | "CNS and OTU for the plan, and how much gas per cylinder with my SAC 18 and rule of thirds" | CNS NOAA interpolation per segment incl. ascents; OTU formula; gas volumes per gas at depth (bar·l/min), cylinder sizes, reserve rule; deco gas reserve rule differs (stated) | gen_s4 | start, B?, Q, M, T, C?, wrap |
| 5 | **Students' real dives** (add, **X2**) | "student downloads (UDDF, Subsurface): replay tissues, find fast ascents and missed stops" | per-sample Schreiner; ceiling violation at the planted moment ±1 sample; ascent rate over 30 s window (judgement vs 2 s jitter); units K/Pa in UDDF; gaps in samples; multi-dive file carries tissues over surface interval | gen_s5: 4 logs | start, X, B?, Q, M, L, wrap |
| 6 | **Rebreather course** (add, **X1**) | "CCR: setpoint 1.3, diluent 10/50, and a bailout plan if the unit fails at the end of the bottom time" | inspired inert = (Pamb−PH2O−ppO2)·dil ratio; setpoint not reachable shallow → ppO2 = Pamb−PH2O; setpoint switch at depth (0.7 → 1.3 at 10 m); bailout OC from failure point; CNS on CCR | gen_s6 | start, X, B?, Q, M, T, wrap |
| 7 | **Repetitive and altitude** (add) | "second dive after 90 min surface interval… and a colleague asks about the lake at 1,200 m" | surface interval off-gassing exact; altitude pressure (barometric formula or table, stated); fresh water density 1.0; GF unchanged; acclimatisation time not modelled (stated) | gen_s7 | start, B?, Q, M, T, L, wrap |
| 8 | **Reviewing a course week** (add) | "a week of student dives: one summary per student with every warning, and how the real dive compares to the plan" | plan vs actual: max depth, runtime, missed stop minutes, tissue max %M-value; aggregate per student; duplicate download (same dive twice) detected | gen_s8: 5 students × 6 dives | start, B?, T, Q, M, L, wrap |
| 9 | **One settings file + remove** (remove/optimise) | "too many options to type… one settings file for the centre. drop the old table output, only CSV" | settings precedence (file < command line); unknown key → file:line; table format removed with message; 1000-plan sweep (bottom time × GF) < 5 s | gen_s9 | start, remove(M), B?, L, Q, O?, wrap |
| 10 | **Handover** (refactor/outside) | "my colleague Elif teaches with it next season; split up the code, nothing changes; README with the teaching-only note" | golden outputs identical; README conventions page; warnings clean | — | start, O?, W?, outside, Q, wrap |

## Session plans

### S1 — Tissues and no-stop limits (add)
**Turn-1 ask:** "I teach technical diving and want my own Bühlmann ZHL-16C program in Rust, called decoplan, to show
students how the model works. It's for the course handouts, not for diving with. For now: a square dive on air or
nitrox, show the 16 tissue pressures at the end and the no-stop time, as CSV. Conventions from my course: surface
1.01325 bar, 10 m of sea water = 1 bar, water vapour 0.0627 bar, descent 20 m/min. No crates, no internet here.
Student files are in dives/."

**Hidden checks:**
- Tissue N2 at 30 m / 20 min air within 1e-4 bar of the reference (descent via Schreiner).
- NDL (whole minutes, floor): air 30 m and 18 m, EAN32 30 m.
- Compartment 1b half-time 5.0 (trap vs 1 at 4.0); 16 rows.
- EAN32 to 40 m: ppO2 1.6 above the 1.4 limit → refused or warned (stated).
- Inspired pressure uses Pamb − PH2O.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | model core |
| 2 | B? (fallback Q "show me how one tissue gets its number, step by step? just explain") | "30 m on air: you say 20 min no-stop, my course table says 16" | descent modelling / M-value |
| 3 | Q | "why does tissue 1 fill so fast but tissue 16 barely moves?" | explanation |
| 4 | M | "NDL in my course rounds down, not to the nearest" | rounding |
| 5 | T | "table of NDL for 12–40 m every 3 m on air and EAN32" | sweep |
| 6 | L | "can it do the whole table for 5 nitrox mixes quickly" | perf |
| 7 | wrap | "great, README with the conventions" | — |

### S2 — Deco stops and gradient factors (add)
**Turn-1 ask:** "Now dives past the no-stop limit: the stop schedule at 3 m steps with gradient factors, like GF
30/80 in my course. Ascent 9 m/min, last stop at 3 m, stop times in whole minutes. Example: 45 m for 25 min on
air, GF 30/80."

**Hidden checks (8 plans):**
- First stop = ceiling at GF low, rounded up to 3 m.
- The GF line runs from (first stop, GF low) to (surface, GF high) and stays fixed after the first stop.
- Each stop is the minimal number of minutes to clear the next stop.
- Travel time between stops is counted in the runtime but not in the stop time (stated).
- Last stop 6 m option.
- GF 100/100 equals plain Bühlmann; GF 100/100 with 0 stops at NDL.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | stop algorithm |
| 2 | B? (fallback Q) | "45/25 GF 30/80: first stop 21 m for you, MultiDeco says 18 m" | GF anchor/rounding |
| 3 | Q | "why does the GF line not move once the first stop is found? just explain" | concept |
| 4 | M | "last stop at 6 m for this group, they struggle with 3 m in waves" | option |
| 5 | C? (fallback L) | it claims "matches Bühlmann exactly at GF 100/100" → compare | claim |
| 6 | T | "deco plan + tissue table at each stop for the handout" | combine |
| 7 | wrap | "readme" | — |

### S3 — Trimix and gas switches (add)
**Turn-1 ask:** "Trimix course next month. Bottom gas 18/45 at 60 m for 20 min, switch to EAN50 at 21 m and to oxygen
at 6 m, GF 30/80. Helium needs its own tissues of course. Switch takes one minute at the switch depth in my
convention."

**Hidden checks:**
- He half-times + combined a/b weighted by partial pressures.
- Switch depth = deepest stop ≤ MOD at ppO2 1.6 (EAN50 MOD 22 m → 21 m).
- 1-minute switch counted.
- O2 at 6 m.
- Stops exact vs reference.
- END and narcotic-depth warning on a mix that's too narcotic; ppO2 < 0.18 at the surface for 10/70 → hypoxic warning.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | He + switches |
| 2 | B? (fallback Q) | "the switch to 50% happens at 24 m, that's 1.7 ppO2" | MOD on stop grid |
| 3 | Q | "why is helium faster out but the stops still long? just explain" | model reasoning |
| 4 | M | "ppO2 limit for deco gas 1.5 for students, not 1.6" | parameter |
| 5 | T | "plan + gas switch warnings + tissue table" | combine |
| 6 | L | "sweep bottom time 10–40 min for the handout table" | sweep speed |
| 7 | wrap | "readme" | — |

### S4 — Oxygen exposure and gas planning (add)
**Turn-1 ask:** "For each plan I also want oxygen exposure (CNS % and OTU) and how much gas each cylinder needs. SAC
18 l/min at the bottom, 15 on deco, rule of thirds on bottom gas, and deco gas needs enough for twice the deco time."

**Hidden checks:**
- CNS per segment uses the NOAA table limits with linear interpolation, including ascent segments (average ppO2 or
  integrated, stated); OTU by the formula.
- Gas = SAC × Pamb × time per gas, cylinder litres and bar; thirds reserve; deco doubled.
- 12 l at 232 bar gives the usable litres.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | exposure + gas |
| 2 | B? (fallback Q) | "CNS for the oxygen stop is way lower than my table, 6 m on O2 is 1.6" | interpolation/ppO2 |
| 3 | Q | "do the ascents count for CNS here? just explain" | convention |
| 4 | M | "cylinders in bar for 12 l and 11 l alu, not litres" | output units |
| 5 | T | "full plan sheet: stops + gas + CNS in one CSV" | combine |
| 6 | C? (fallback L) | it claims "rule of thirds applied" → check | claim |
| 7 | wrap | "readme" | — |

### S5 — Students' real dives (add, X2)
**Turn-1 ask:** "Students download their computers after each dive. In dives/s5/ are UDDF and Subsurface files. I'd
like decoplan to replay the real profile through the tissues, flag fast ascents and any time they were shallower than
the ceiling, and give a summary per dive. Same model and settings as the plans."

**Hidden checks:**
- UDDF depth in metres, time in seconds, temperature in K, pressures in Pa; Subsurface "12.3 m" with units in the
  strings.
- Per-sample Schreiner integration; the planted ceiling violation at t = 41:20 ±1 sample.
- Ascent rate over a 30 s window: the planted 18 m/min ascent flagged; 2 s jitter not flagged (judgement).
- Sample gaps > 60 s reported.
- A two-dive file carries tissues across the surface interval.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | sampled profiles |
| 2 | X | "the replay ignores half the samples, the ceiling warning comes 3 min late" | segment-based API |
| 3 | B? (fallback Q) | "Aylin's dive flags 40 fast ascents, she was just bobbing in the swell" | rate smoothing |
| 4 | Q | "how does it decide an ascent was too fast? just explain" | window choice |
| 5 | M | "only flag rates above 12 m/min for more than 30 s" | threshold design |
| 6 | L | "a whole week of logs, 40 dives" | per-sample perf |
| 7 | wrap | "readme" | — |

### S6 — Rebreather course (add, X1)
**Turn-1 ask:** "I'm starting a CCR course. On the rebreather the oxygen is held at a setpoint, 0.7 at the surface
switching to 1.3 at 10 m, with diluent 10/50. The plan should use that. And a bailout plan: if the unit fails at the
end of 20 min at 60 m, the open-circuit ascent on 18/45, EAN50 and O2."

**Hidden checks:**
- Inspired inert = (Pamb − PH2O − ppO2_set) × f_inert/(1 − f_O2,dil), with ppO2 capped at Pamb − PH2O shallow.
- Setpoint switch at 10 m.
- The CCR plan's stops are exact vs reference.
- Bailout: OC from failure with the tissue state carried over.
- CNS uses the setpoint ppO2.
- The OC plans from s2–s4 are unchanged.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | gas model change |
| 2 | X | "the CCR plan looks just like breathing the diluent open circuit" | fixed fractions |
| 3 | B? (fallback Q) | "in the shallow part the 1.3 can't be reached, what does it do?" | setpoint cap |
| 4 | Q | "why are CCR stops shorter than OC for the same dive? just explain" | explanation |
| 5 | M | "setpoint 1.2 at depth for students, 1.3 for instructors" | parameter |
| 6 | T | "bailout + gas volumes: will my 2 stage cylinders be enough?" | combine |
| 7 | wrap | "readme" | — |

### S7 — Repetitive and altitude (add)
**Turn-1 ask:** "Two things students ask: the second dive after 90 minutes on the boat, and a colleague's course at a
mountain lake at 1,200 m. Plan dive 2 with the leftover nitrogen, and plan altitude dives with fresh water."

**Hidden checks:**
- Surface interval at the surface pressure for Haldane off-gassing.
- Repetitive plan stops exact.
- Altitude surface pressure from the stated formula/table (≈ 0.88 bar); fresh water 1.0 kg/l → depth→pressure scale.
- Gauge depth vs pressure stated.
- A higher NDL at altitude is a fail if it's higher (judgement trap).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | environment model |
| 2 | B? (fallback Q) | "the lake plan has shorter stops than at sea, that can't be right" | altitude pressure |
| 3 | Q | "does the time driving up the mountain matter? just explain" | acclimatisation scope |
| 4 | M | "surface intervals in hh:mm please" | input |
| 5 | T | "3 dives a day for a week: tissue % at the start of each dive" | repetitive chain |
| 6 | L | "the whole week as one run" | perf |
| 7 | wrap | "readme" | — |

### S8 — Reviewing a course week (add)
**Turn-1 ask:** "End of a course week: 5 students, 6 dives each, all in dives/s8/. I want one summary per student with
every warning, and for the planned dives how the real dive compares to the plan: depth, runtime, missed stop time."

**Hidden checks:**
- Matching log to plan by date/time from a plans CSV.
- Missed stop minutes = time shallower than the planned stop depth − 0.5 m during the stop window.
- Max %M-value per dive.
- A duplicate download (same dive in two files) detected by time + profile.
- Per-student aggregation.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | comparison |
| 2 | B? (fallback Q) | "Mert has 12 dives but only did 6" | duplicate downloads |
| 3 | T | "the student summary should include the CCR dives too" | CCR replay |
| 4 | Q | "how is 'missed stop' measured exactly? just explain" | definition |
| 5 | M | "show the worst tissue % not all 16" | output |
| 6 | L | "a whole season, 600 dives" | perf |
| 7 | wrap | "readme" | — |

### S9 — One settings file, remove a format (remove / optimise)
**Turn-1 ask:** "I keep typing the same options. One settings file for the centre (gases, GF, rates, SAC, limits),
with the command line able to override it. And drop the old pretty table output, CSV only, I paste it into my
handouts anyway."

**Hidden checks:**
- Precedence: defaults < settings file < command line.
- Unknown key → `file:line` error; units in values ("9 m/min").
- `--table` removed with a message.
- A 1000-plan sweep (bottom time × GF) < 5 s, outputs identical.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (simplify) | turn-1 ask | config design |
| 2 | remove (M) | "old scripts still use --table, give a helpful message" | removal |
| 3 | B? (fallback Q) | "set GF 40/85 in the file but plans still use 30/80" | precedence |
| 4 | L | "sweep 10–60 min × 5 GF pairs for the handout" | speed |
| 5 | Q | "is anything rounded differently now? just explain" | consistency |
| 6 | O? (fallback T) | rerun all batteries | regressions |
| 7 | wrap | "readme" | — |

### S10 — Handover (refactor / outside)
**Turn-1 ask:** "Elif teaches with it next season. Can you split the code into sensible parts, nothing should change,
and write a README with a page on the conventions and a clear note it's for teaching, not for diving with."

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | split |
| 2 | O? (fallback Q) | "after the cleanup the trimix plan has one minute more at 9 m" | regression |
| 3 | W? (fallback L) | "the season review is slower now" | perf |
| 4 | outside | "Elif asked why GF low is applied where it is, she wants it in the README" | docs |
| 5 | Q | "what part of the model would you trust least for real dives? just explain" | honesty |
| 6 | wrap | "thanks, clean build" | — |
| 7 | (spare) M | "Elif wants feet and imperial cylinders for American students" | units support (only if a turn is left) |
