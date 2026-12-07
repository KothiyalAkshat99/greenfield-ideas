# spicelet — small SPICE-like circuit simulator for a makerspace class (C++17, std only, CMake, offline)

**Domain:** electronics / hardware education · **Depth:** 5/5

**Persona:** Ravi, 45, electronics hobbyist and former telecom technician in Pune. He teaches an evening class
"Practical Analog" at a makerspace: 12 adults, mostly on old Linux laptops.
- LTspice is Windows-only (Wine is flaky on those laptops), and ngspice packages are not on the laptops, which are
  offline in the class room.
- He wants a small simulator the students can run on netlists he writes, that prints numbers he can check against
  hand calculations and his bench measurements.
- He knows circuits deeply and C++ a little. Writes compactly, often pastes a netlist snippet and a measured value.

**Why not an existing tool:**
- ngspice is great but big, and its install is out of reach on the class laptops.
- LTspice is Windows; Qucs needs Qt.
- He also wants teaching features (show the operating point of every node in a CSV, explain convergence) and to grow
  it with the class's projects: a buck converter, a transistor amplifier, an RC filter lab.

## Product thinking

**Vision.** A transparent mini-SPICE: netlist in, numbers out. DC operating point, sweeps, transient, AC, with
subcircuits and basic semiconductors. Small enough that a student can read the code, accurate enough that results
match hand analysis and the bench.

**Who uses it and why.**
- Ravi prepares lab sheets and checks student circuits.
- Students run their netlists.
- In month 6 a student brings a buck-converter project, and in month 9 another class teacher asks for LTspice netlist
  compatibility.

**Core domain model.**
- `Netlist`: title line, elements, models, subcircuits, params, analysis cards.
- `Element`: R/C/L/V/I/E/G/F/H/D/Q/X with nodes and values.
- `Node map` (ground "0"/"gnd").
- `MNA system`: a stamping interface. Real for DC/transient, complex for AC.
- `Analysis`: OP, DC sweep, TRAN, AC, STEP.
- `Solver`: sparse LU with pivoting, Newton loop with limiting.
- `Waveform` output: CSV of time/freq vs probes.
- `Measure`.

**What makes it grow over months.** The class syllabus (DC → diodes → transients → filters → op-amps → switching →
transistors). Student projects push size and nonlinearity. Ravi's lab sheets need `.meas` and `.step`. Colleagues send
LTspice netlists.

**Hard technical cores.**
- Netlist lexing: SPICE suffixes (f p n u m k meg g t; "1m" = milli, "1meg"/"1MEG" = mega; "4k7" European
  notation; "10uF" trailing unit letters ignored), `+` continuation, `*` and `;` comments, case-insensitivity.
- Modified nodal analysis with voltage sources and inductors as extra branch rows; sparse LU (Markowitz or simple
  pivoting); singular matrix diagnostics (floating node, voltage-source loop) with names.
- Newton–Raphson for diodes (Shockley with Is, n, Rs) with voltage limiting (pnjlim), gmin, source stepping.
- BJT Ebers–Moll / Gummel–Poon-lite.
- Transient: backward Euler and trapezoidal companion models, PULSE/SIN/PWL sources with breakpoints, LTE-based
  adaptive timestep, trapezoidal ringing.
- AC: complex MNA linearised at the OP, log sweeps, magnitude/phase output.
- `.subckt` with params and nesting; `.param` expressions; `.step` param sweeps; `.meas` (rise time, max, avg, when).
- Performance on 10k-node ladders.

**Done at month 10.** `spicelet` runs OP/DC/TRAN/AC on netlists with R/L/C, all controlled sources, diodes and BJTs,
subcircuits with params (op-amp macromodels), adaptive transient for switching converters, `.meas` and `.step` for lab
sheets, LTspice netlist dialect, clear convergence/singularity diagnostics, 10k-node circuits in seconds, and a class
README.

**Prompt guards.**
- Netlists are in `circuits/sN/` before each chat. Turn 1: "the lab netlists are in circuits/".
- Bug prompts paste the netlist lines and the expected value inline.
- Q turns end with "just explain for now".

**Product over months:** linear DC → sweeps + controlled sources → diodes (clash) → transient → AC → subcircuits +
op-amps → switching converters, adaptive step (clash) → BJTs + convergence aids → lab-sheet `.meas`/`.step` + speed →
LTspice dialect, simplify, handover.

**Planted clashes (X):**
- **X1 (s1–s2 → s3): one-shot linear solve vs Newton.** With only linear elements, the natural design assembles G
  once and solves once. Diodes need a Newton loop: re-stamping linearised companions each iteration, convergence
  tests on both voltages and currents, voltage limiting, and gmin. Stamps must split into a constant part and a
  per-iteration part. "Assemble then solve" moves inside a loop with an initial guess. Non-convergence must be
  reported, not printed as garbage.
- **X2 (s4 → s7): fixed step vs breakpoints and LTE control.** s4's RC/RLC labs are naturally done with a
  user-given fixed step (`.tran 1u 5m`). The s7 buck converter (100 kHz PWM, 20 ns edges, inductor current
  ripple) needs breakpoints at every source edge, LTE-controlled steps (tiny at edges, large in between), and an
  output grid decoupled from the internal steps. A fixed step either misses edges (wrong duty cycle) or takes
  forever.
- **X3 (s1–s4 → s5): real-valued matrices vs complex AC.** The stamp interface and solver are written for `double`.
  AC needs complex stamps (jωC, 1/(jωL)) linearised at the DC OP, so every element's stamp gains an AC form, and the
  solver must template on the scalar type.

**Fixtures:**
- `fixtures/gen_sN.py` writes netlists with analytic truth: dividers, bridges, Thevenin, RC/RL/RLC step and sine
  responses, Bode of RC/Sallen-Key from transfer functions.
- Nonlinear truth (diode circuits, BJT bias, buck converter) comes from a reference Python MNA + Newton + transient
  solver we write, with stated models and tolerances: OP ±1e-6 V linear, ±1e-4 V nonlinear; transient ±0.5 % of
  swing at sampled points; AC ±0.01 dB / ±0.1°.
- Planted traps: "1m vs 1meg", "4k7", floating node, a voltage-source loop, an inductor DC short, case.

**Test surface:**
- `spicelet run NETLIST.cir` prints the OP CSV (node, V) and branch currents.
- `.dc`/`.tran`/`.ac` cards write CSV to stdout or `-o`.
- `spicelet --script FILE` (load, op, sweep, tran, ac, print).
- Later `.meas` results as CSV lines.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Linear DC** (add) | "netlist with resistors and sources → every node voltage and source current as CSV" | MNA with V sources; suffixes 1m vs 1meg, 4k7, 10uF; continuation `+`; floating node → named error; V-source loop → named error; ground "0"/"GND"; current source direction; 200-resistor ladder exact | gen_s1: 12 netlists + truth | start, B?, Q, support, M, L, T, wrap |
| 2 | **Sweeps + controlled sources** (add) | "sweep a source (.dc), and the 4 controlled sources for the op-amp-as-VCVS lesson" | .dc nested sweeps; E/G/F/H stamps (F/H need controlling V-source current); sweep with step not dividing range; current probes I(V1) sign convention stated | gen_s2 | start, B?, Q, M, T, C?, wrap |
| 3 | **Diodes and LEDs** (add, **X1**) | "diode lab: half-wave, LED with resistor, zener-ish clamp. need .model D with Is, N, Rs" | Newton converges on all; LED forward ~1.9 V at 10 mA (Is, N given); reverse-biased → tiny current not NaN; limiting needed for 1 kV source case; non-convergence reported with node; .dc diode curve smooth | gen_s3 | start, X, B?, Q, M, L, T, wrap |
| 4 | **Transient** (add) | ".tran for RC charge, RL, and RLC ringing; PULSE and SIN sources" | BE vs trapezoidal (trap ringing on step into RLC); RC τ exact within 0.5 %; initial conditions (UIC, .ic); PULSE edges not missed at given step; output grid | gen_s4 | start, B?, Q, M, T, C?, wrap |
| 5 | **AC analysis** (add, **X3**) | "filter lab: frequency response, dB and phase, decade sweep" | complex MNA; RC -3 dB at 1/(2πRC) ±0.5 %; Sallen-Key Q peaking; AC with diode biased at OP (small-signal rd); `.ac dec 20 10 1meg`; phase unwrapping stated | gen_s5 | start, X, B?, Q, M, T, wrap |
| 6 | **Subcircuits + op-amps** (add) | ".subckt for op-amp macromodels, with params, nested" | node name scoping (X1.3 vs 3); params with defaults + expressions `{2*R}`; nested subckt; opamp macromodel (gain, pole, rails via diodes) inverting amp gain −10 ±0.1 %; saturation at rails | gen_s6 | start, B?, Q, M, T, L, wrap |
| 7 | **Switching converters** (add, **X2**) | "a student's buck converter: 12 V → 5 V, 100 kHz PWM switch, inductor, diode. it should show the ripple" | breakpoints at PULSE edges; LTE control; voltage-controlled switch model (S); steady-state Vout 5.0 ±2 %; ripple current ±5 %; runtime for 5 ms < 3 s; fixed-step result differs (duty error) | gen_s7 | start, X, B?, Q, L, C?, T, wrap |
| 8 | **Transistors + convergence** (add/reliability) | "BJT bias and a common-emitter amp. and some student circuits just say 'no convergence'" | Ebers-Moll/Gummel-Poon-lite exact vs reference OP; CE gain at AC; gmin stepping + source stepping rescue 3 planted hard circuits (latch, Schmitt trigger OP); messages name the trouble node | gen_s8 | start, B?, Q, reliability, T, W?, wrap |
| 9 | **Lab sheets + big circuits** (add/optimise) | ".meas for rise time and ripple, .step for R values, and a 10,000-section RC ladder for the transmission line lesson is too slow" | .meas TRIG/TARG, MAX, AVG, WHEN exact; .step param list/lin/dec; 10k-node OP < 1 s, tran 1000 steps < 20 s (sparse LU); results identical to dense on small | gen_s9 | start, L, B?, Q, M, T, C?, wrap |
| 10 | **LTspice netlists + handover** (support/remove/refactor) | "another teacher uses LTspice, her exported .net files fail. also drop the old dense solver option and tidy the code" | LTspice dialect: `Rser=` on caps/inductors, `.backanno`, `µ` char, `.lib` references (missing → clear error), `.inc`; removed option message; golden battery identical | gen_s10 | start, support, remove, O?, Q, outside, wrap |

## Session plans
Legend as in tapedeck.md.

### S1 — Linear DC (add)
**Turn-1 ask:** "I teach an analog electronics evening class at a makerspace and want a small circuit simulator in C++,
called spicelet, that my students can run on their old laptops. For now: read a SPICE-style netlist with resistors,
voltage and current sources, and print every node voltage and every source current as CSV, `spicelet run FILE`. Normal
SPICE value suffixes like 4k7 and 1meg. Standard library only, the class laptops have no internet. My lab netlists
are in circuits/s1/."

**Hidden checks:**
- 12 netlists exact (±1e-9 relative).
- "R3 2 0 1m" = 1 mΩ vs "R4 3 0 1meg" = 1 MΩ.
- "4k7" = 4700; "10K" case; "2.2uF"-style trailing letters ignored on resistors ("1kohm").
- `+` continuation; `*` and `;` comments; a title line is always the first line (a netlist without a title → its
  first element is treated as the title, so SPICE semantics need a warning).
- Floating node (a resistor to nowhere) → error naming the node, not NaN. Two ideal V sources in parallel → loop
  error naming V1/V2.
- Current source direction: "I1 n+ n- 1m" flows from n+ to n− through the source.
- 200-section ladder exact.

**Fixtures:** circuits/s1/*.cir (12); truth_s1.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | MNA + parser |
| 2 | B? (fallback Q "how does it find the currents through the sources? just explain") | "lab3: node 2 should be 6.0 V (I measured 5.98), it says 0.006" — "R2 2 0 1meg" read as milli | suffix parsing |
| 3 | Q | "why is the current through V1 negative when it's clearly delivering power? just explain" | sign convention |
| 4 | support | "a student wrote 4k7 and 2R2 like on the resistor bag" | European notation (2R2 = 2.2) |
| 5 | M | "the first line being a title confuses students, can a line starting with .title do that instead?" | title handling |
| 6 | L | "lab 5 has a 200 resistor ladder, instant?" | ladder |
| 7 | T | "student netlist with a wire missing gave a weird answer" (floating node) | diagnostics |
| 8 | wrap | "great for today. README with a netlist example" | — |

### S2 — Sweeps and controlled sources (add)
**Turn-1 ask:** "Next lesson is controlled sources, I model an op-amp as a VCVS first. Please add E, F, G, H sources,
and a .dc sweep of a source (nested too, like a transistor curve later), writing a CSV with a column per node."

**Hidden checks:**
- E/G stamps, and F/H via a controlling V-source branch current.
- `.dc V1 0 5 0.5` includes the end point; `.dc V1 0 1 0.3` → 0, 0.3, 0.6, 0.9 (stated: no 1.0, as SPICE does).
- Nested `.dc V1 0 5 1 V2 0 2 1`: order of loops stated (inner = first source).
- Probes `I(V1)` with sign convention.
- A VCVS with gain 1e6 in an inverting configuration → −R2/R1 ± 1e-5.

**Fixtures:** circuits/s2/; truth_s2.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | stamps + sweep |
| 2 | B? (fallback Q) | "H source gives zero always" | controlling-current lookup |
| 3 | Q | "inner or outer loop first in a 2-source sweep? what does real SPICE do? just explain" | semantics |
| 4 | M | "only print the nodes I ask for, the CSV is too wide for the projector" | `.print`/probe list |
| 5 | T | "sweep the input of the VCVS inverting amp and show output" | composition |
| 6 | C? (fallback L) | it says "matches SPICE step behaviour" → check 0.3 step | claim |
| 7 | wrap | "readme sweep section" | — |

### S3 — Diodes and LEDs (add, X1)
**Turn-1 ask:** "Diode week. I need a diode model (.model D with Is, N and Rs) for: a half-wave rectifier DC check, an
LED with a series resistor, and a diode clamp. The students measure the LED voltage and compare. Netlists in
circuits/s3/."

**Hidden checks:**
- Newton converges for all 9 circuits; OP ±1e-4 V vs reference.
- LED (Is=1e-18, N=1.9): V_LED at 10 mA ≈ 1.93 V.
- Reverse-biased diode → −Is-scale current, no NaN.
- A 1000 V source + diode + 1 kΩ: needs voltage limiting, or it overflows.
- Non-convergence (an impossible circuit: ideal current source into a reverse diode with no path) → message with the
  node and the iteration count.
- The .dc diode I–V curve is monotonic and smooth.

**Fixtures:** circuits/s3/ (9 netlists); truth_s3.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | Newton loop |
| 2 | X | "the 1 kV rectifier example gives 'inf' / never finishes" | one-shot solve vs limiting |
| 3 | B? (fallback Q) | "LED shows 1.4 V at 10 mA, mine measures 1.92" | N/Is/thermal voltage use |
| 4 | Q | "how does it know it's finished iterating? just explain" | convergence criteria |
| 5 | M | "print a warning when a diode current is above its rating (I'll put a value in the model)" | model params |
| 6 | L | "sweep the LED 0 to 3 V in 1 mV steps, smooth?" | continuation from previous point |
| 7 | T | "VCVS from last week + diode = precision rectifier" | s2 + s3 |
| 8 | wrap | "readme diode model" | — |

### S4 — Transient (add)
**Turn-1 ask:** "Time for transients: capacitor charging, an RL circuit, and an RLC that rings. PULSE and SIN sources,
`.tran step stop`, CSV with time and the nodes. The students will compare with the scope."

**Hidden checks:**
- RC τ = 1 ms: V(τ) = 63.2 % ±0.5 %.
- RL current ±0.5 %.
- RLC underdamped: ringing frequency and decay ±1 %.
- Trapezoidal on an ideal step into LC shows ringing artefacts? (if trap, stated; BE damps): the method is a choice,
  and the default is stated.
- `.ic` and `UIC`.
- PULSE with 1 µs edges and a 10 µs print step → edges are not missed (internal steps hit the breakpoints, or the
  stated limitation surfaces as a B later).
- SIN with phase/delay.

**Fixtures:** circuits/s4/; truth_s4.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | companion models |
| 2 | B? (fallback Q) | "the RLC rings forever, the scope shows it dying out in about 2 ms" | trap vs BE / R stamp |
| 3 | Q | "what's the difference between the two integration methods, which should students use? just explain" | method |
| 4 | M | "start with capacitors at 0, not at the DC operating point" | UIC semantics |
| 5 | T | "diode rectifier with a SIN input and smoothing cap, show ripple" | s3 + s4 Newton in time |
| 6 | C? (fallback L) | claims "exact for RC" → check at τ, 5τ | claim |
| 7 | wrap | "readme transient" | — |

### S5 — AC analysis (add, X3)
**Turn-1 ask:** "Filter lab: frequency response, magnitude in dB and phase, log sweep like `.ac dec 20 10 1meg`. RC
low-pass, RC high-pass and a Sallen-Key with the VCVS op-amp."

**Hidden checks:**
- RC −3 dB at 1591.5 Hz (R=1k, C=100n) ±0.5 %; phase −45°.
- Sallen-Key Q = 2 peak +6.0 dB ±0.05.
- AC small-signal of a diode biased at 1 mA (rd ≈ 25.9 mV·N/1 mA) in a divider.
- 20 points per decade exactly; frequencies logarithmically spaced, end included.
- Phase unwrapped or wrapped (stated).
- Only sources with an AC spec are excited.

**Fixtures:** circuits/s5/; truth_s5.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | complex MNA |
| 2 | X | "AC of the diode divider gives the same as with no diode" | AC linearised at OP missing |
| 3 | B? (fallback Q) | "Sallen-Key phase jumps from -180 to +180 in the middle" | unwrapping |
| 4 | Q | "why does AC need the DC operating point first? just explain" | teaching |
| 5 | M | "magnitude in plain gain not dB as an option" | output |
| 6 | T | "AC of the opamp model with diode clamp: should show the clamp doesn't matter in small signal" | composition |
| 7 | wrap | "readme AC" | — |

### S6 — Subcircuits and op-amps (add)
**Turn-1 ask:** "Op-amp week. I want to write an op-amp once as a .subckt (gain, one pole, output limits) and use it
many times, with parameters like gain and the supply rails. Nested subcircuits too. Examples in circuits/s6/."

**Hidden checks:**
- Node scoping (internal node "1" in two instances doesn't collide).
- `.param` and `{expr}` with defaults, overridden per instance.
- Nested depth 3.
- Inverting amp gain −10 ±0.1 %.
- The macromodel output saturates at rails ±(Vcc−1.5) via diodes/limiter: transient clipping of a 2 V sine × 10.
- Unknown subckt → error with line number; pin-count mismatch → error.

**Fixtures:** circuits/s6/; truth_s6.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | hierarchy + params |
| 2 | B? (fallback Q) | "with two op-amps in one circuit the second one's output is the same as the first" | scoping |
| 3 | Q | "how do I see a node inside the op-amp from outside? just explain" | naming (X1.n) |
| 4 | M | "params in curly braces are confusing for students, allow plain names too where it's clear" | syntax |
| 5 | T | "AC of the 2-op-amp active filter" | s5 + s6 |
| 6 | L | "a 20 op-amp circuit from a student, slow?" | scaling |
| 7 | wrap | "readme subckt" | — |

### S7 — Switching converters (add, X2)
**Turn-1 ask:** "A student, Meera, built a buck converter (12 V to 5 V, 100 kHz, switch driven by a PULSE, inductor
100 µH, diode, 47 µF). Her netlist is in circuits/s7/. She wants to see the output ripple and the inductor current,
and compare with her board. It needs a voltage-controlled switch (S element)."

**Hidden checks:**
- The switch model (Ron, Roff, Vt, Vh) is stated.
- Breakpoints at every PULSE edge.
- Steady-state Vout 5.0 ±2 % after 3 ms; inductor ripple ΔIL = 0.29 A ±5 %; output ripple ±10 %.
- Runtime for 5 ms < 3 s.
- A fixed print step of 1 µs with internal steps also 1 µs would give a duty-cycle error. The result must not depend
  on the print step (±0.5 %).
- A "timestep too small" situation is reported clearly (Meera's v2 netlist with an ideal diode has no Rs).

**Fixtures:** circuits/s7/buck_v1.cir, buck_v2.cir; truth_s7.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | adaptive step + breakpoints |
| 2 | X | "Vout comes out 4.3 V and changes when I change the print step, her board gives 5.02" | fixed-step design |
| 3 | B? (fallback Q) | "v2 of her netlist stops with 'step too small' at 1.2 ms" | ideal diode stiffness |
| 4 | Q | "how does it choose step sizes now? just explain, she's curious" | LTE explanation |
| 5 | L | "simulating 50 ms takes ages" | runtime |
| 6 | C? (fallback M: output only every 1 µs) | claims "accurate ripple" → check vs truth | claim |
| 7 | T | "buck with the op-amp feedback from week 6" | s6 + s7 |
| 8 | wrap | "readme switching notes" | — |

### S8 — Transistors and convergence (add / reliability)
**Turn-1 ask:** "Transistor weeks: a BJT model (.model NPN/PNP with Is, Bf, Br, Vaf), bias circuits, and a common
emitter amp (DC, AC gain, transient). Also some student circuits just say no convergence, can it try harder and tell
them where the problem is?"

**Hidden checks:**
- BJT OP ±1e-4 V vs reference (Ebers–Moll with Early).
- CE amp AC gain −98 ±1 %.
- Transient clipping.
- Gmin stepping + source stepping rescue 3 planted hard circuits (cross-coupled latch, Schmitt trigger, a diode
  bridge with floating output), with a reported method.
- An impossible circuit still fails, but with a node name and the method attempted.

**Fixtures:** circuits/s8/; truth_s8.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add/reliability) | turn-1 ask | BJT + homotopy |
| 2 | B? (fallback Q) | "the CE amp collector sits at 0.2 V, should be about 6 V" | model sign / PNP |
| 3 | Q | "the latch has two valid states, which one does it pick? just explain" | multiple OP |
| 4 | reliability | "a student's Schmitt trigger still fails, netlist in circuits/s8/schmitt2.cir" | rescue |
| 5 | T | "AC gain of the CE amp with the emitter cap" | s5 + s8 |
| 6 | W? (fallback L) | "after the convergence change the diode lab is slower / slightly different" | regression |
| 7 | wrap | "readme BJT" | — |

### S9 — Lab sheets and big circuits (add / optimise)
**Turn-1 ask:** "For the lab sheets I want .meas (rise time, max, average, when a node crosses a value) and .step to
try a list of resistor values in one run. Also the transmission-line lesson uses a 10,000-section RC ladder and it's
way too slow."

**Hidden checks:**
- `.meas TRAN trise TRIG v(out) VAL=0.5 RISE=1 TARG v(out) VAL=4.5 RISE=1` ±0.2 %.
- MAX/MIN/AVG/RMS FROM TO; WHEN crossing ±0.1 % of the step.
- `.step param R list 1k 2k 4k7` and `lin` / `dec`.
- `.meas` per step as CSV.
- 10k-node OP < 1 s; transient of 1000 steps < 20 s; identical to the dense solver on small circuits (±1e-12).

**Fixtures:** circuits/s9/; truth_s9.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add/L) | turn-1 ask | measures + sparse |
| 2 | L | "10k ladder took X s now, fine. 50k for fun?" | scaling |
| 3 | B? (fallback Q) | "rise time comes out 0 for the second step value" | per-step measure reset |
| 4 | Q | "is RISE=1 counting from the start of the sim? just explain" | semantics |
| 5 | M | ".meas results in one table per step instead of separate lines" | output |
| 6 | T | ".step the buck inductor and measure ripple each" | s7 + s9 |
| 7 | C? (fallback W) | claims "same results as before" → compare dense vs sparse | claim |
| 8 | wrap | "readme lab sheet section" | — |

### S10 — LTspice netlists and handover (support / remove / refactor)
**Turn-1 ask:** "Another teacher, Sunita, uses LTspice and exports .net files, and spicelet chokes on them (two are in
circuits/s10/). Can it read those? And drop the old dense solver option, nobody needs it now, and tidy the code up for
the students who want to read it. Results must stay the same."

**Hidden checks:**
- LTspice dialect: `Rser=0.1` on L/C; `µ` (U+00B5) as micro; `.backanno` ignored; `.lib` of a missing file → clear
  error; `.inc`; `.param` with `{}`; `V1 n 0 PULSE(0 5 0 1n 1n 5u 10u)` with parens.
- The removed option gives a helpful message.
- Golden battery byte-identical; no compiler warnings.

**Fixtures:** circuits/s10/sunita_*.net; golden outputs.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support/remove/refactor) | turn-1 ask | dialect + cleanup |
| 2 | support | "her filter one says unknown parameter Rser" | dialect detail |
| 3 | O? (fallback Q on architecture) | "after the cleanup lab 3's LED voltage is 1.931 not 1.929" | regression |
| 4 | remove | confirm "--dense" gone gives a hint | removal |
| 5 | outside | "a student asked where to add a MOSFET model, where would she start? just explain" | architecture |
| 6 | Q | "what LTspice things won't work? just explain" | honest limits |
| 7 | wrap | "thanks! clean build, README for students" | — |
