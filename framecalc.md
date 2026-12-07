# framecalc — 2D frame analysis + timber member checks (C# / .NET 8, vendored Spectre.Console/xunit, ASP.NET Core Razor Pages from s7, Markdig from s9, offline)

**Domain:** structural engineering / small business · **Depth:** 5/5 · **Toolchain:** .NET 8

**Persona:** Lena, 41, timber structural engineer (Dipl.-Ing.) and master carpenter who runs a nine-person Zimmerei in
Kempten, Germany: roofs, carports, extensions, small halls. A Prüfingenieur checks permit jobs; for everyday member
checks she uses a 15-year-old Excel sheet and a package that now costs 2,400 € a year. She wrote MATLAB frame solvers
at university and maintains the firm's VBA sheets; C# and .NET are new. Strong on mechanics and units (kN, kN/m, m),
weak on software structure. She checks every result against a hand calculation before trusting it.

**Why not an existing tool:** The free frame programs (Ftool, the older RSTAB viewers) are Windows GUIs without EC5
timber checks, or have no scriptable output she can keep with the job file. She wants a small tool that takes a text
file per job, gives numbers she can compare with her Excel sheet, and writes a report the Prüfingenieur accepts.

## Stack

**Language / toolchain:** C# 12 / .NET 8 SDK; `Framecalc.Core` (class library), `framecalc` (console), from s7
`Framecalc.Web` (Razor Pages), plus one xunit test project. Tests via `dotnet test`.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| Spectre.Console + Spectre.Console.Cli 0.50 | `solve`/`check`/`report` subcommands, aligned result tables in the terminal | `vendor/nuget/*.nupkg` | s1 |
| xunit 2.9 + Microsoft.NET.Test.Sdk 17.12 | closed-form beam cases (qL²/8, three-moment) as unit tests next to the solver | `vendor/nuget/` | s1 |
| ASP.NET Core Razor Pages (shared framework) | s7 local job-entry page for the apprentice on the workshop PC: paste/edit a job, see errors with line numbers and the results | no package (Microsoft.AspNetCore.App 8.0) | s7 |
| Microsoft.AspNetCore.Mvc.Testing 8.0 | WebApplicationFactory tests: POST a job, compare the HTML/JSON numbers with the CLI | `vendor/nuget/` | s7 |
| Markdig 0.40 | s9 report written as Markdown for the Prüfingenieur and rendered to HTML on the local page (pipe tables) | `vendor/nuget/` | s9 |

**Kept hand-written (the measurable core):** the stiffness method (assembly, releases/static condensation, springs,
banded/sparse solve in s7), load transformations, exact extrema, EC0 combination generator, the tension-only iteration,
snow/wind generation and all EC5 checks. No FE or linear-algebra package (MathNet.Numerics etc.): Lena's s1 intent
says she has to be able to follow every number, so the calculation stays in the project.

**System libraries (pkg-config):** none.

**Vendoring:** .NET recipe (see README, "Stacks and offline dependencies"): every `.nupkg` flat in `vendor/nuget/`, `nuget.config` with `<clear/>` +
the vendor feed + `globalPackagesFolder=.nuget/packages`; build with `--disable-build-servers
-p:UseSharedCompilation=false`; no `dotnet new` (csproj files written by hand). `vendor/`, `.nuget/`, `bin/`, `obj/`
are gitignored; `nuget.config` and the PackageReference versions stay tracked.

**Growth set:** s1 vendors Spectre.Console(.Cli), xunit, test SDK. s7: tester adds Microsoft.AspNetCore.Mvc.Testing to
the feed (the s7 message says the web parts come with the installed framework and the test package was added). s9:
tester adds Markdig (the s9 message says it was added for the report).

**Size:** `vendor/nuget` ≈ 32 MB in s1, ≈ 38 MB by s9 (gitignored); `.nuget/packages` ≈ 130 MB extracted
(gitignored). Tracked repo < 3 MB (Lena's `jobs/` and `tables/` are 0.3 MB; hall_12 is generated at session time).

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | .NET 8 flat nupkg feed known to work offline; Microsoft.AspNetCore.Mvc.Testing + xunit known to work offline (WebApplicationFactory test run); Spectre.Console(.Cli) and Markdig are plain managed packages; Razor Pages come with the shared framework; no EF Core, no database |
| Run offline | PASS | text job in, CSV/report out; the job page binds localhost and is checked with WebApplicationFactory + local HTTP |
| Assets obtainable | PASS | all jobs generated in Lena's own notation (German notes) plus a neutral JSON form per job for the QA adapter; her tables (materials, ψ DE-NA, kmod/kdef, snow zones, simplified wind) written from the published values; an old Excel purlin sheet |
| Testable objectively | PASS | independent Python reference stiffness solver (subdivided members, releases, springs, mechanism detection by conditioning, tension-only iteration) validated against closed forms (qL²/8, 5qL⁴/384EI, three-moment), EC0 combination generator, EC5 checks per the stated formulas |
| Size | PASS | 0.35 MB stored (1.5 MB truth kept apart); the 480-member hall job is generated at session time (< 1 MB) |
| Growth | PASS | beam → combos → EC5 → frames → hinges → site loads → hall + apprentice page → bracing → Prüfingenieur report → a winter of Jonas's issues |
| Vendored weight | PASS | ≈ 38 MB nupkgs / ≈ 130 MB extracted by s9, gitignored |

**Fixes applied:**
- DE-NA snow load duration corrected: up to 1000 m snow is short-term (kmod 0.9), above 1000 m medium-term (0.8);
  the old text had it reversed. X3 restated on that basis: per-combination kmod (G only 0.6, snow 0.9/0.8) vs a
  job-level "medium" kmod that overstates η by 12.5 % on the six sites ≤ 1000 m; truth per site.
- Hidden-check numbers replaced by the generated truth (s1 purlin 4.8 + 5.2 m: support −6.594 kNm, field maxima at
  the V = 0 roots; s3 `pfette_knapp` η = 1.002; s4 snow on plan ×cos α; collar in compression with restrained feet;
  s5 springs 850/500 kN/m and 1200/800 kNm/rad; s6 sk values per site); the hall job is 12 frames × 40 = 480 members.
- Job files: jobs are described in Lena's notation (`notes_de.txt`) with a neutral JSON form for QA; the project
  chooses its own format in s1 (unchanged idea), QA translates.
- Session mix: s10 was a stamped "refactor + handover"; reshaped into a reliability/support session driven by the
  issues Jonas collected over the winter (member direction, cantilever limits, German Excel CSV, page errors), with
  the README as its tail.

## Assets

**Where the persona keeps it:** `jobs/s1/` … `jobs/s9/` and `tables/` in the project (her job notes, the tables she
typed from the standards, Jonas's first entries, the old Excel sheet); the hall job generated into `jobs/s7/` at
session time.
**Sample set:** 0.35 MB, 74 files + 61 truth files (1.5 MB).

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| tables: materials (C24/C30/GL24h/GL28h, rod steel), ψ DE-NA, kmod/kdef, snow zones, simplified wind qp, README | written from published characteristic values (own work) | 5 KB | every check session |
| s1: 9 beams (purlin 4.8 + 5.2, overhang, point load near support, 3-span, trapezoid, section in mm, reactions only) | generated (a generator script) | 20 KB | s1 forces, extrema, deflection |
| s2: 8 G/Q/S jobs (category A and H imposed loads, cantilevers) | generated | 20 KB | s2 combinations, envelopes |
| s3: 10 EC5 members (C24/C30/GL24h/GL28h, NKL 1/2, kh, cantilever, one at η = 1.002) | generated | 20 KB | s3 utilisations |
| s4: rafter pair 35°, collar roof 40°, carport portal, mono-pitch, 45° roof, a roller-foot entry error | generated | 30 KB | s4 2-D frame, load directions, N+M |
| s5: Gerber purlin, springs, rotational springs, a mechanism | generated | 25 KB | s5 releases, springs, clear error |
| s6: 8 Allgäu sites (altitude, snow/wind zone, pitch, shape) + one purlin per site | generated | 20 KB | s6 sk, μ1, kmod per combination |
| s7: Jonas's first six entries (typos, decimal comma) | generated | 1 KB | s7 diagnostics, culture |
| s8: 5 gable walls with tension-only rods (one unstable without rods) | generated | 25 KB | s8 iteration, stability error |
| s9: 4 report jobs + Lena's old Excel purlin sheet | generated | 30 KB | s9 governing table |
| truth: per-job JSON (cases, combinations, station tables, extrema, EC5 checks with combo/kmod), site loads, kmod comparison, governing table | reference solver | 1.5 MB | hidden checks, never in the project |

**Generated at session time (not stored):** by a generator script, the riding-hall job (12 frames × 40 members, 480 members,
G/S/W) in the neutral JSON form; truth by the reference solver on the QA side.
**Truth:** reference solver + EC0/EC5 per the stated tables; tolerances 0.1 % forces, 0.5 % utilisations, ±1 mm for
extremum positions.
**Gaps / stand-ins:** the standards' tables are restated by Lena (no copyrighted standard text is copied); wind is
her simplified table, not the full EN 1991-1-4 procedure; the job text format is the project's own, so QA uses a
thin adapter from the neutral JSON.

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
- From s7 the core is a class library shared by the CLI and a local Razor Pages site; both parse job text with the
  invariant culture, so a German workshop PC gives the same numbers.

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
CSV plus a plain-text/PDF-free report the Prüfingenieur accepts. It has a section/material library, a local job-entry page for Jonas
(Razor Pages, tested with WebApplicationFactory), the report rendered from Markdown on that page, a regression battery
and README for Jonas.

**Prompt guards.**
- Turn 1 of every session says the job files are in jobs/ in the project.
- Every job file a prompt refers to is placed in `jobs/sN/` before the chat. Bug prompts give the one number Lena
  sees, plus her Excel figure.
- Q turns ask for an explanation only, with no changes yet.
- Turn 1 of s1 names the vendored set (Spectre.Console and xunit, no internet, nothing else). The environment sets the
  offline variables from the README's offline-dependencies note. No prompt ever asks to install or download anything.

**Product over months:** continuous beam → load cases and combinations → EC5 checks → rafters and frames (clash) →
hinges and springs → snow/wind load generation → hall frame speed and a local job page for the apprentice (support, web) → tension-only bracing (clash) →
Prüfingenieur report + remove a check variant → Jonas's winter issue list.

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
  class and "medium-term". s6 generates snow (short-term up to 1000 m, medium-term above 1000 m in DE NA) and wind
  (instantaneous). kmod must follow the shortest-duration action in each combination (G only 0.6, with snow 0.9 or
  0.8), which changes every utilisation and, on a G-heavy job, which combination governs.
- **X4 (s1 → s7, framework): CLI parsing in the current culture vs a web form on a German PC.** s1–s6 parse numbers
  with `double.Parse` as the developer's shell (en_US) happens to allow. The s7 job page runs on the workshop PC
  with `de-DE` culture and Jonas types decimal commas: model binding and `double.Parse` now read "3.2" as 32 or
  reject it. Parsing must become explicit (invariant + an accepted decimal-comma rule) and CLI and web must give
  identical results under both cultures.

**Fixtures:**
- Lena's `jobs/sN/` folders (see Assets): each job as a note in her own notation plus a neutral JSON form; the text
  format is proposed by the model in s1 and QA translates via a thin adapter, so the format is the model's.
- Truth comes from an independent Python reference stiffness solver (numpy) plus closed-form checks: single span qL²/8, 2-span continuous 0.125qL² at the support, cantilevers, three-hinged frame statics.
- EC5 utilisations are computed by our own Python following the stated formulas. Tolerances are 0.1 % for forces and
  0.5 % for utilisations, and extrema locations are within ±1 mm.

**Test surface:**
- `framecalc solve JOB [--csv OUT]`: node displacements, member end forces, and station tables with M/V/N at 10
  stations plus exact max/min with x.
- `framecalc check JOB`: utilisations per member and combination.
- `framecalc --script FILE` with commands `load JOB`, `case NAME`, `combo NAME`, `results MEMBER`, `envelope`,
  `check`, `report OUT`. Everything prints CSV.
- From s7: `framecalc serve --port N` (local Razor Pages). QA posts job text over HTTP to `/jobs/check` and `/api/solve`
  and compares the numbers with the CLI; no browser is needed. `dotnet test` must pass offline.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Continuous purlin** (add) | purlin over 3 rafters, 2 spans 4.8 + 5.2, line loads; wants M, V, deflection, CSV; plus area loads × spacing and max deflection per span with its position | 2-span qL² values exact; unequal spans support moment by 3-moment eq.; cantilever overhang 0.6 m sign; point load at span end exact; max field M location by V=0 root, not station max; units mm vs m in section; 1-span roller-roller reactions | jobs/s1: 9 beams | start, B?, Q, add, L, M, T, wrap | Spectre.Console + Spectre.Console.Cli, xunit, Microsoft.NET.Test.Sdk in `vendor/nuget` + nuget.config |
| 2 | **Load cases + combinations** (add, X2 setup) | G, Q and snow as separate cases, then Eurocode combinations and the worst case per member; plus pattern loading span by span and the frequent SLS combination | 6.10 with leading action enumeration: 1.35G+1.5S+1.5·0.7Q etc.; G favourable 1.0 on cantilever (uplift case!); envelope max/min per station with combo id; SLS characteristic/quasi-permanent; ψ values from a table file (DE NA) | jobs/s2: 8 jobs; tables/psi_DE.csv | start, B?, Q, M, T, L, C?, wrap | none new |
| 3 | **EC5 checks** (add, X3 setup) | timber checks (bending, shear, deflection) with kmod etc., utilisation shown; plus lateral torsional buckling (kcrit) and bearing at supports (kc,90) | σm,d/fm,d with kh for h<150 (glulam 600 ref); shear kcr 0.67, fv; w_inst ≤ l/300, w_fin with kdef 0.6 (NKL1) / 0.8 (NKL2) on quasi-perm part only; cantilever l/150 with 2l; kmod table NKL×KLED; γM 1.3 timber 1.25 glulam | jobs/s3: 10 members incl. glulam, cantilever | start, B?, Q, M, T, C?, add, wrap | none new |
| 4 | **Rafters + small frames** (add, **X1**) | 35° rafter roof with collar tie and a carport portal; roof-surface vs horizontal loads; plus station tables with exact extrema on sloped members, local + global end forces, knee-braced carport | inclined members axial N exact vs reference; snow per horizontal projection ×cos vs self-weight per surface length; wind normal; collar tie in tension; N+M interaction (EC5 6.17/6.19); portal sway | jobs/s4: 6 jobs (rafter pair, collar roof, carport portal, mono-pitch, 45° roof, roller-foot error) | start, X, B?, Q, T, L, M, wrap | none new |
| 5 | **Hinges + springs** (add) | Gerber purlin with hinges; rafter on a wall plate that yields a little; plus a settlement load case, fixity factor → rotational spring, spring displacements | released end moments 0; mechanism detection (too many hinges → clear error, not NaN); rotational spring kNm/rad; vertical spring support settlement; Gerber hinge positions; 1e-12 stiffness hack forbidden (exact zero) | jobs/s5: 7 jobs incl. one mechanism | start, B?, Q, reliability, T, C?, wrap | none new |
| 6 | **Snow and wind from the site** (add, **X3**) | loads generated from site altitude, snow zone and roof shape; plus the snow guard force and a per-site load CSV | DIN EN 1991-1-3 NA: sk = 0.25+1.91((A+140)/760)² zone 2, min 0.85; μ1 0.8 to 30°, linear to 60°; drift for mono-pitch vs duo; wind qp from zone + terrain simplified table; kmod by shortest action per combo (snow ≤ 1000 m short 0.9, above medium 0.8) vs job-level kmod | jobs/s6: 8 sites + 8 site purlins; tables | start, X, B?, Q, M, T, L, wrap | none new |
| 7 | **Hall frames + apprentice page** (optimise/outside, X4) | hall with 12 frames × 40 members; Jonas starts entering jobs with typos, wants a small page on the workshop PC; plus `validate` listing all errors, per-frame CSV, job list on the page | 480-member job < 2 s, all combinations; input errors with line numbers (unknown node, zero-length member, duplicate id); same results as before; web page: same line-numbered errors and same numbers as the CLI (WebApplicationFactory + QA HTTP); CLI and web identical under de-DE and en-US culture; form POST works (antiforgery) | hall job generated at session time; jobs/s7: Jonas's 6 entries | start(L), B?, outside, Q, W?, O?, X, B?, add, wrap | Microsoft.AspNetCore.Mvc.Testing added to `vendor/nuget`; Razor Pages from the shared framework |
| 8 | **Tension-only bracing** (add, **X2**) | gable wall with crossed tension-only rods; the compressed one must drop out; plus mixed rods and timber diagonals, active rods per combo, rod sizes M12–M20 | per-combination iterative solve; result differs from superposition by >10 % on planted job; convergence with 2 crosses toggling; envelope built from per-combo results; all-compression case → stability error | jobs/s8: 5 gable/hall jobs | start, X, B?, Q, L, W?, T, wrap | none new |
| 9 | **Report for the Prüfingenieur** (outside, remove, Markdig) | Prüfingenieur wants inputs, combos and governing check per member with formula refs; unused 'simplified' deflection check to go; plus job-file hash in the header, characteristic reactions per case, numbered sections with cross-refs | report sections deterministic; governing combo per member exact; removed option → clear message, old job files still load; units printed; Markdown report renders to HTML on the job page with real tables, numbers identical | jobs/s9: 4 jobs + Lena's old Excel sheet | start, B?, remove(M), Q, T, B?, C?, add, wrap | Markdig added to `vendor/nuget` |
| 10 | **Jonas's winter list** (reliability / support) | Jonas's winter list of things that annoyed him or looked wrong; plus a mm/m span guard, a rerun-and-compare command, several jobs in one run | a member entered right-to-left gives identical results (sign convention per member stated); cantilever deflection limit on 2l everywhere; `--csv-de` (`;` + decimal comma) opens in German Excel; page shows a clear message (not NaN) for a missing section; golden battery otherwise unchanged; README for Jonas | Jonas's list (QA writes the flipped/broken jobs in the project's format) | start, B?, B?, O?, W?, Q, outside, L, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Turn-type legend as in tapedeck.md (B/L/Q/M/O/T/C/W/X; `?` = must really happen, fallback in brackets).

### S1 — Continuous purlin (add)
**Turn-1 intent:** wants her own small C# statics tool `framecalc` for everyday timber jobs in the Zimmerei. First
scope: a continuous beam over several supports (purlin over 3 rafters); input spans, supports, section b × h in mm,
line or point loads in kN; output support reactions, M, V and deflection along the beam with max values and their
positions. Scriptable: `framecalc solve job.txt`, CSV out. Spectre.Console and xunit are already in the project, the
machine has no internet, so nothing else and no ready-made calculation library (she has to follow every number).
Example jobs in `jobs/s1/`. Two more things her Excel sheet does: loads given as kN/m² of roof with the purlin
spacing, turned into kN/m; and the largest deflection in each span with where it sits, not only a station value.

**Deps before this session:** Spectre.Console + Spectre.Console.Cli, xunit, Microsoft.NET.Test.Sdk in `vendor/nuget` + nuget.config.

**Hidden checks:**
- Purlin 4.8 + 5.2 m, g = 2.1 kN/m: support M = −6.594 kNm (three-moment equation), field maxima 3.200 kNm at
  x = 1.746 m and 4.184 kNm at 3.204 m into span 2 — at the V = 0 roots, not at stations (station max 4.176).
- Single span 5.2 m, 1.8 kN/m: M = qL²/8 = 6.084 kNm exactly.
- 4.20 + 4.20 m with a 0.60 m overhang, 2.4 kN/m: −0.432 kNm over the last support, sign convention stated.
- 12 kN point load 0.15 m from a support (+0.4 kN/m): reactions 12.35 / 1.25 kN.
- Trapezoid 0.8 → 2.6 kN/m over 4.60 m: reactions 3.22 / 4.60 kN, Mmax 4.531 kNm at 2.498 m.
- Section given in mm (100 × 200), 3.85 m, 2.75 kN/m: deflection 10.73 mm, ±0.1 %.
- Reactions-only job 6.10 m, 3.3 kN/m: 10.065 kN each.
- `dotnet build`/`dotnet test` pass offline from `vendor/nuget`; the test project contains at least the qL²/8 and
  2-span cases.
- (new) Area load: `pfette_flaeche` (the 4.8 + 5.2 purlin as 0.75 kN/m² at 2.80 m spacing) gives exactly the
  2.10 kN/m results.
- (new) Max deflection per span of the 4.8 + 5.2 purlin (12/24 C24, E 11000): 3.50 mm at x = 1.958 m in span 1 and
  5.99 mm at 2.959 m into span 2, at the zero-slope root (±0.1 %, ±1 mm), not at a station.
- (new) End rotations of the 100 × 200 mm job (3.85 m, 2.75 kN/m): qL³/24EI = 8.917 mrad at each support.

**Stretch (driver pulls if the model finishes early):** influence line of the middle-support moment of the
4.8 + 5.2 purlin [unit load at 1.0 / 2.4 / 3.6 m in span 1: −0.2296 / −0.4320 / −0.3780 kNm per kN]; section
properties per member [12/24: A 288 cm², I 13 824 cm⁴, W 1 152 cm³]; reactions listed per load as well as summed
[sum of reactions equals total load to 1e-9].

**Fixtures:** jobs/s1/ holds 9 job descriptions in Lena's own notation (`notes_de.txt`: "Pfette ueber 3 Sparren,
Feld 4,80 + 5,20, 12/24 C24, g = 2,1 kN/m") plus the neutral JSON per job. The model chooses the file format; QA
adapts. Truth: per-job JSON. New (generated): `pfette_flaeche`, the 4.8 + 5.2 purlin given as 0.75 kN/m² at 2.80 m
spacing, with its neutral JSON and truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | stiffness core, extrema, units |
| 2 | B? (fallback Q) | her Excel has max field moment 4.18 in field 2, the tool 4.17 | station max vs exact V=0 extremum |
| 3 | Q | asks (explain only) why the rafters are modelled as supports rather than just giving spans | support modelling reasoning |
| 4 | add | adds the 60 cm overhang at the gable end, verge board as a point load | cantilever, sign convention |
| 5 | L | a 9-span, 45 m purlin for the barn; is that a problem | many spans, numeric stability |
| 6 | add (M) | end rotations at each support in mrad next to the deflection; all output in mm, kN, kNm, never N·mm | rotation output, units cleanup |
| 7 | T | trapezoid load on span 2 only plus a point load; her Excel gives 4.12 kNm | load superposition within a case |
| 8 | wrap | done for the day: clean build, green tests, short README with one example job | clean build, `dotnet test` green |

### S2 — Load cases and combinations (add, X2 setup)
**Turn-1 intent:** moments are right now. Wants separate load cases (self-weight, roof build-up, snow, maintenance
load), the Eurocode combinations built from them, and per member the worst value with the combination it comes from.
ψ values in `tables/psi_DE.csv`. SLS combinations for deflection too. Also: the imposed load on the floor joists
placed span by span (pattern loading), since one loaded span can give the bigger field moment; and the frequent SLS
combination next to characteristic and quasi-permanent.

**Deps before this session:** none new.

**Hidden checks:**
- Full 6.10 set with each variable action as leading in turn: 1.35G + 1.5S + 1.5·ψ0Q·Q, and so on.
- G favourable at 1.0 on the cantilever jobs (Vordach, balcony, purlin with overhang): the minimum support reactions
  come from the 1.0G combinations (truth combo ids); a negative reaction would be reported as uplift.
- Category H roof maintenance load on the purlins (ψ0 = 0, so Q is never accompanying); category A on the floors.
- Snow ψ0 0.5 below 1000 m.
- Envelope per station: max and min with the combination id.
- SLS characteristic and quasi-permanent: ψ2 for snow = 0 below 1000 m.
- The number of combinations is exactly as in truth, with no duplicates.
- Combination results equal a direct solve of the factored loads (linear, so they agree; this is checked again in
  s8).
- (new) Pattern loading on `zweifeld_feldweise` (2 × 4.50 m, G 1.5, Q category A 2.0 kN/m): max field M 8.649 kNm
  at x = 1.855 m from 1.35G + 1.5Q on span 1 only; Q on both spans gives only 7.155 kNm; min support M −12.720 kNm
  with Q on both spans. G keeps one factor on all spans.
- (new) Which cases are patterned is a stated job setting; the combination count with patterns equals truth, no
  duplicates.
- (new) Frequent SLS: G + ψ1·Q1 + Σψ2·Qi, with ψ1 = 0.5 for category A and 0.2 for snow below 1000 m; values per
  truth.
- (new) Combination list printed as formula lines with factors (e.g. 1.35·G + 1.5·S + 1.05·Q) and the same id the
  envelope uses; factors equal truth.

**Stretch (driver pulls if the model finishes early):** wind directions as a mutually exclusive group [no combination
holds two wind cases; count equals truth]; unfactored per-case result table [equals a single-case solve]; reaction
envelope per support with combo id, uplift marked [min/max equal truth].

**Fixtures:** jobs/s2/ holds 8 jobs; tables/psi_DE.csv; truth: per-job combinations, envelopes, combo ids. New
(generated): `zweifeld_feldweise`, a 2 × 4.50 m floor joist with G 1.5 and Q category A 2.0 kN/m, plus truth with
patterns and frequent SLS.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | combination generator, envelope |
| 2 | B? (fallback L) | Vordach: the back support's smallest force comes from 1.35 × self-weight, but with 1.0 it should be smaller | favourable G = 1.0 |
| 3 | Q | 14 combinations for a small purlin looks like a lot; why | enumeration logic, dedupe |
| 4 | add (M) | combination list as readable formula lines with factors and ids to tick off against her sheet; maintenance load never with snow (category H) | combo listing, category rules |
| 5 | T | worst M per span with its combo, next to the deflection combo | ULS + SLS together |
| 6 | L | a job with 6 load cases and wind from 4 directions: do the combos explode | combination count + speed |
| 7 | C? (fallback Q) | it claims "SLS uses ψ2"; w_fin for the purlin seems to include full snow | verify the SLS claim |
| 8 | wrap | README on load cases | — |

### S3 — EC5 checks (add, X3 setup)
**Turn-1 intent:** the timber checks her Excel sheet does: bending, shear and deflection per EC5 with the German
annex, kmod, γM, the glulam size factor and creep via kdef for final deflection. Utilisation per member and the
governing combination. Service class goes in the job file. Two more checks from her sheet: lateral torsional
buckling of slender beams (kcrit) and bearing at the supports (compression perpendicular to grain, kc,90).

**Deps before this session:** none new.

**Hidden checks:**
- σm,d = M/W, fm,d = kmod·kh·fm,k/γM. kh for solid timber with h < 150 mm is min((150/h)^0.2, 1.3); for glulam with
  h < 600 it is min((600/h)^0.1, 1.1).
- Shear τ = 1.5 V/(kcr·b·h) with kcr 0.67 (solid and glulam per the DE NA as stated by Lena).
- kmod NKL1/2: permanent 0.6, long 0.7, medium 0.8, short 0.9, instantaneous 1.1; NKL3 lower.
- γM is 1.3 for timber and 1.25 for glulam.
- w_fin = w_inst,G(1+kdef) + w_inst,Q(1+ψ2·kdef), with kdef 0.6 (NKL1) and 0.8 (NKL2).
- Limits: l/300 inst, l/200 fin, cantilever on 2l (l/150).
- `pfette_knapp` (12/24 C24, 5.4 m) has bending η = 1.002: flagged, not rounded down to "1.00 OK"; the glulam
  beams and the C30 beam fail deflection (η up to 1.50), reported as such.
- (new) kcrit per EC5 6.3.3: σm,crit = 0.78·b²·E0,05/(h·lef), λrel,m = √(fm,k/σm,crit), kcrit = 1 / 1.56 − 0.75λ /
  1/λ². `kipp_traeger` (C24 6/24, l = 4.00 m, lef = 0.9·l = 3.60 m, E0,05 7400): σm,crit 24.05 N/mm²,
  λrel,m 0.999, kcrit 0.811; bending η divided by kcrit, η per truth.
- (new) Bearing per EC5 6.1.5: σc,90,d = Fd/Aef, contact length + 30 mm each side where the timber runs on,
  ≤ kc,90·fc,90,d; kc,90 = 1.0 unless the job states another; C24 fc,90,k 2.5 N/mm²; η per truth for
  `auflager_pfette` (inner and end support).
- (new) Summary table of all members sorted by their highest η with check name and combo: order equals truth; no
  η ≥ 1.000 is shown as ≤ 1.00.

**Stretch (driver pulls if the model finishes early):** notched support end shear with kv per EC5 6.5.2 [η per
truth]; smallest section from a standard size list that passes every check [equals truth's sizing run]; the kcrit and
bearing lines in the per-member output with formula refs [present for every member, values per truth].

**Fixtures:** jobs/s3/ holds 10 members (C24, C30, GL24h, GL28h, an 8/12 batten for kh, a cantilever, NKL 1/2);
kmod/kdef in tables/. New (generated): `kipp_traeger` (C24 6/24, 4.00 m, lef 3.60 m), `auflager_pfette` (12/24
purlin on 10 cm wide rafters); the materials table gains E0,05 and fc,90,k columns (C24 7400 / 2.5) if missing;
for the stretch, `tables/standard_sizes.csv` (the usual sawn and glulam sizes).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | check engine design (traceable formulas) |
| 2 | B? (fallback Q) | glulam purlin: tool says 0.82, her sheet 0.78 | kh glulam vs solid / γM 1.25 |
| 3 | Q | which kmod applies when snow and self-weight act together (explain only) | kmod by the shortest action (X3 seed) |
| 4 | add (M) | a summary table of all members sorted by worst utilisation with check and combo; 2 decimals, but 1.004 must never round down to 1.00 (that is a fail) | summary ordering, rounding judgement |
| 5 | T | deflection check with last session's combos; final deflection uses quasi-permanent snow | SLS combos + kdef |
| 6 | C? (fallback L) | it claims "cantilever limits handled" → overhang check uses l not 2l | claim verification |
| 7 | add | service class 3 for the carport (outdoors) | NKL3 kmod/kdef |
| 8 | wrap | README: which checks it does and which not | — |

### S4 — Rafters and small frames (add, X1)
**Turn-1 intent:** the real roofs: a 35° rafter pair with collar tie on the wall plates, and a small carport portal
(posts + beam). Loads: roof build-up per m² of roof surface, snow per m² of plan (horizontal projection), wind normal
to the roof. N is needed now (collar tie in tension, rafter in compression and bending). Jobs in `jobs/s4/`. She
also wants N, V and M along each sloped member at stations with the exact extremum (the rafter's max M is not at a
station), and the member end forces in local and global axes for the connections.

**Deps before this session:** none new.

**Hidden checks:**
- Rafter pair span 8.0 m, 35° (8/20): foot thrust 2.394 kN (G) / 5.706 kN (S); collar roof 40°, 9.0 m, collar at
  2.40 m: collar N and rafter N/M within 0.1 % of the reference.
- Snow 1.6 kN/m on plan: along the rafter 1.6·cos35° = 1.311 kN/m of rafter length; applying 1.6 per rafter length
  is a fail (+22 %).
- Self-weight per surface length is vertical.
- Wind is normal (local z).
- Carport portal (fixed feet, 14/14 posts, GL24h 14/32 beam, NKL 2): sway under wind 1.1 kN/m on the left post.
- The roller-foot entry (Jonas's mistake): no thrust, the rafters bend (η ≈ 2.9) — shown, not crashed or "fixed".
- The collar is in compression with restrained feet (−2.54 kN G, −5.67 kN S); a tool that flips the sign to make it
  "pull" fails.
- EC5 N+M: (σc,0,d/fc,0,d)² + σm,d/fm,d ≤ 1 (no stability yet; stated).
- The s1–s3 beams give identical results in the new model (old jobs still load).
- (new) Station tables of N/V/M along each inclined member; the exact max M on each rafter at V = 0 per truth
  (±1 mm along the member, 0.1 %).
- (new) End forces: local N/V and global Fx/Fz per member end are the same vector turned by the member angle
  (to 1e-9) and equal truth; at every node the member end forces plus applied loads and reactions sum to zero
  (|residual| < 1e-9 kN).
- (new) `carport_kopfband` (the carport with 45° knee braces, 0.80 m legs, pinned ends): braces carry N only
  (M = 0); sway and brace N per truth; sway smaller than the unbraced portal.

**Stretch (driver pulls if the model finishes early):** eaves overhang of 0.60 m beyond the wall plate
[M at the wall plate per truth for `sparren_ueberstand`]; asymmetric 30/45 roof with a ridge purlin [forces per
truth]; connection export, one row per node and combination [node sums zero to 1e-9].

**Fixtures:** jobs/s4/ holds a rafter pair, a collar roof, the carport portal, a 15° mono-pitch, a 45° roof and the
roller-foot entry. New (generated): `carport_kopfband` (carport portal with 45° knee braces, 0.80 m legs, pinned);
for the stretch, `sparren_ueberstand` (rafter with 0.60 m eaves overhang) and an asymmetric 30/45 roof with a ridge
purlin.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | 2D frame element, load directions |
| 2 | X | old purlin jobs no longer load or give different numbers, or rafter snow is 20 % above her sheet | 1D→2D migration, projection |
| 3 | B? (fallback Q) | collar shows −5.7 kN compression in the snow case; she expected the collar to pull | N sign convention + judgement (compression is right here) |
| 4 | Q | how the rafter foot on the wall plate is modelled, pinned or roller (explain only, no change) | support modelling |
| 5 | T | rafter checks with combos and kmod; which combo governs the rafter | N+M interaction + combos |
| 6 | add | knee braces at both carport corners to stiffen it; how much does the sway drop | pinned brace members, frame stiffening |
| 7 | M | wants to enter a roof as span, pitch, spacing and have the rafter built, not node coordinates | input ergonomics (generator) |
| 8 | wrap | README with the rafter example | — |

### S5 — Hinges and springs (add)
**Turn-1 intent:** two things from real jobs. Gerber purlins: continuous with hinges at set positions, moment zero
there. The rafter foot sits on a wall plate on an old wall that yields a bit: a spring support in kN/m, plus
rotational springs for a bolted joint. Jobs in `jobs/s5/`. Two more: a support settlement as its own load case
(the old wall settles a few mm), and partial fixity entered as a fixity factor 0–1 that becomes a rotational spring.
Spring supports report their displacement.

**Deps before this session:** none new.

**Hidden checks:**
- Hinges: M = 0 exactly at the hinge (|M| < 1e-9).
- Gerber purlin with 3 spans and 2 hinges: the moments equal the statically determinate hand solution.
- A member released at both ends with a transverse load is still loaded correctly (fixed-end forces condensed).
- A mechanism (too many hinges) gives a clear "unstable, hinge at node 4 + 5" message, not NaN or huge numbers.
- Vertical springs 850 kN/m (wall plate) and 500 kN/m (a yielding downstand beam under the middle support) change
  the reaction shares by the reference amounts.
- Rotational springs 1200 kNm/rad (bolted joint) and 800 kNm/rad (frame foot).
- Using 1e-6 stiffness instead of a real release is detected by M at the hinge being exactly 0, not 1e-4.
- (new) Settlement case `setzung_zweifeld` (2 × 4.50 m, 12/24 C24, EI 1520.64 kNm², middle support settles 10 mm):
  M at the middle support = 3EIΔ/L² = +2.253 kNm (sagging, it reduces the hogging of the load cases); reactions per
  truth.
- (new) Fixity factor f → k = 3EI/L · f/(1 − f): f = 0.5 on the 12/24 C24 member of 4.80 m gives 950.4 kNm/rad;
  f = 0 equals a hinge and f = 1 a rigid joint exactly (no huge or tiny spring).
- (new) Spring supports print their displacement u = R/k (to 1e-9) next to the reaction.
- (new) Semi-rigid hinge (a hinge with a rotational spring): M at the joint = k·Δθ (to 1e-9); a hinge on a support
  node still solves.

**Stretch (driver pulls if the model finishes early):** the mechanism message lists the free DOFs or hinge nodes
[set equals truth]; a vertical spring from a bedding modulus × contact area [20 000 kN/m³ × 0.12 × 0.10 m² =
240 kN/m, results equal a 240 kN/m spring].

**Fixtures:** jobs/s5/ holds 7 jobs including `zu_viele_gelenke` (Jonas put both hinges on the middle support and
forgot the support). New (generated): `setzung_zweifeld` (2 × 4.50 m, 12/24 C24, 10 mm settlement at the middle
support) and `teileinspannung` (4.80 m 12/24 C24 member with fixity factor 0.5 at one end).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | releases, condensation, springs |
| 2 | B? (fallback Q) | mechanism.txt gives moments of 10^14; it should just say the structure doesn't stand | singularity detection |
| 3 | Q | where Gerber hinges go for equal moments (explain how, no change) | engineering reasoning |
| 4 | add (reliability) | the bolted Gerber joint as a hinge with a small rotational spring; and Jonas put a hinge on a support node, what happens | semi-rigid hinge, edge: hinge + support |
| 5 | T | spring support plus a settlement case in the combos | springs × combos |
| 6 | C? (fallback L) | it claims "M at hinges is exactly 0" → print with 6 decimals | claim check |
| 7 | add | a moment-only hinge with shear continuing; output marks 'G' at that node | output detail |
| 8 | wrap | README on hinges and springs | — |

### S6 — Snow and wind from the site (add, X3)
**Turn-1 intent:** typing snow and wind by hand is where mistakes happen. Wants to give site altitude, snow zone, wind
zone and roof shape and get the snow and wind load cases generated (German annex), with the right kmod per
combination (snow vs wind vs self-weight only). Sites in `jobs/s6/baustellen.csv`, one purlin per site. With the site
loads she also needs the snow guard force at the eaves (Schneefang), and one CSV per run listing sk, μ1, s and qp per
site.

**Deps before this session:** none new.

**Hidden checks:**
- Zone 2, Memmingen 600 m: sk = 0.25 + 1.91·((600+140)/760)² = 2.06 kN/m²; zone 3, Kempten 680 m:
  0.31 + 2.91·((680+140)/760)² = 3.70 kN/m² (truth per site from the formulas); minima 0.85 / 1.10.
- Zone 1 min 0.65; zone 2a ×1.25 (table, not in the site list).
- μ1 = 0.8 for α ≤ 30°, 0.8(60−α)/30 for 30–60°, 0 for ≥ 60°.
- Up to 1000 m snow is short-term in DE NA → kmod 0.9; Balderschwang (1045 m) and Oberjoch (1130 m) are
  medium-term → 0.8 (and ψ values of the "above 1000 m" row).
- Wind is simplified from Lena's table (zone, height ≤ 10 m → qp 0.65 kN/m² in zone 2).
- **X3:** η of each site purlin with its own kmod per combination equals truth; a job-level "medium" kmod overstates
  η by 12.5 % on the six sites ≤ 1000 m (e.g. Kaufbeuren 0.540 vs 0.607).
- (new) Snow guard per EN 1991-1-3 6.4: Fs = s·b·sin α per m of eaves, s = μ1·sk. `schneefang` (Kempten, zone 3,
  680 m, 35°, b = 5.00 m on plan): sk 3.698, μ1 0.667, s 2.465 kN/m², Fs 7.07 kN/m.
- (new) Site load CSV: one row per site with sk, μ1, s, qp equal to the truth site loads (3 decimals) and to the values
  the solver uses.
- (new) Per-site summary line: governing combination, the kmod it used and η, all per truth.

**Stretch (driver pulls if the model finishes early):** a zone 2a site [×1.25: 600 m gives 2.576 kN/m²]; a site above
the table's altitude range (1600 m) [clear message, no number]; anchor uplift per wall-plate support from 1.0G + 1.5W
[per truth].

**Fixtures:** jobs/s6/baustellen.csv (8 sites) + 8 site purlins; tables/schnee_zonen.csv, wind_qp_vereinfacht.csv;
truth: site loads + per-site kmod comparison. New (generated): `schneefang` (35° roof in Kempten with a snow guard
5.00 m on plan below the ridge); for the stretch, `baustellen_extra.csv` (a zone 2a site at 600 m and a 1600 m site).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | load generation + per-combo kmod |
| 2 | X | Oberstdorf barn: tool says self-weight governs, but snow at kmod 0.8 should be worse | kmod per combination |
| 3 | B? (fallback Q) | sk for 1100 m zone 3 differs from her map table: 4.1 vs 3.9 | zone formula / rounding |
| 4 | Q | why the half-snow case matters on a symmetric roof (explain only) | asymmetric case |
| 5 | M | wants to see the generated loads before it calculates, to check them | dry-run of the load generator |
| 6 | T | 45° rafter roof in zone 3 with wind suction lifting: uplift at the wall plate? | generator + frame + uplift |
| 7 | add (L) | all 8 sites in one run, plus one summary line per site: governing combo, its kmod, η | batch, per-combo kmod surfaced |
| 8 | wrap | README: which annex values are built in | — |

### S7 — Hall frames and the apprentice (optimise / outside)
**Turn-1 intent:** a riding-hall job: 12 glulam frames, about 40 members each with purlins, many combos, and it is
slow now. Jonas starts entering jobs; he makes typos and the tool should say where, not crash. He is not at home on
the command line, so a small local page on the workshop PC (no internet there) where he pastes or types a job and
sees errors and results. The web parts come with the installed framework; she added the test package. Bernd exported
the hall from CAD into `jobs/s7/`; Jonas's first entries are listed in `jobs/s7/jonas_eingaben.txt`. Also a
`validate` command that lists every error in a job at once (Jonas fixes one, runs again, finds the next), and the
results per frame as their own CSV.

**Deps before this session:** Microsoft.AspNetCore.Mvc.Testing added to `vendor/nuget`; Razor Pages from the shared framework.

**Hidden checks:**
- The 480-member hall job (12 frames, G/S/W, all combinations) solves in < 2 s (sparse or banded solve; dense O(n³)
  on ~1,400 DOF is borderline).
- Results identical to the reference.
- Typo jobs:
  - unknown node id → line number;
  - member with zero length;
  - duplicate member id;
  - a section not in the library ("12/24" vs "120x240");
  - a load on a nonexistent member;
  - unit typo "3,2" decimal comma, accepted or rejected clearly as stated.
- Earlier jobs have the same numbers (O).
- Job page (Razor Pages, `framecalc serve`): POST of each typo job returns the same line-numbered messages as the CLI
  (status 200 with the errors shown, or 422 for the JSON route, stated); POST of hall_12 returns the per-frame result
  table whose numbers equal the CLI CSV to 1e-9. Checked with WebApplicationFactory in its own tests and by QA's HTTP
  client.
- **X4:** with `LANG=de_DE.UTF-8` / `CultureInfo` de-DE and with en-US, the CLI and the page give identical results for
  "3.2" and the accepted "3,2" form; a thousands-separator trap "1.200" (de: 1200, en: 1.2) is rejected or resolved by
  a stated rule, never silently read two ways.
- The form works from a real form submission (antiforgery token present; a POST without it is refused with 400, not
  accepted silently).
- (new) `validate` on Jonas's 7th entry (three mistakes) reports all three with line numbers in one run and exits
  non-zero; a clean job exits 0.
- (new) Per-frame CSV (12 files or one file with a frame column): numbers equal the full CSV to 1e-9.
- (new) The page lists the job files in `jobs/` (GET /jobs); opening one gives the CLI numbers; a name with `../` is
  refused.

**Stretch (driver pulls if the model finishes early):** CSV download from the page [byte-identical to the CLI CSV];
the JSON route returns the full error list [same lines and messages as `validate`].

**Fixtures:** the hall job generated at session time (neutral JSON → the project's format via the adapter);
jobs/s7/jonas_eingaben.txt describing 6 typo jobs, which QA writes in the project's format. New: a 7th entry in
jonas_eingaben.txt with three mistakes in one job (unknown node, duplicate member id, missing section), written by QA
in the project's format.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | performance + diagnostics |
| 2 | B? (fallback Q) | Jonas's job says 'index out of range' and nothing else | error with a line number |
| 3 | outside | Jonas writes decimal commas (3,2 kN/m); can it accept that | locale input decision |
| 4 | add | the page lists the saved jobs so Jonas can open one instead of pasting | job list, path handling |
| 5 | W? (fallback C) | after the sparse solver, small purlin results changed in the 4th digit | numeric regression |
| 6 | O? (fallback T: hall + EC5 checks of all frames) | rerun the s1–s6 battery | regressions |
| 7 | X | Jonas typed the same job on the page and got 32 kN/m where the CLI says 3.2 (de-DE workshop PC) | culture-dependent parsing, CLI vs web |
| 8 | B? (fallback Q: whether anything on the page is reachable from outside the workshop, explain only) | Jonas pressed Berechnen and got 'Bad Request 400' | antiforgery token / hand-written form |
| 9 | add | a summary line per frame (max utilisation and which member), on the page too | report aggregate, CLI + web |
| 10 | wrap | README for Jonas: entering a job and starting the page | — |

### S8 — Tension-only bracing (add, X2)
**Turn-1 intent:** the hall gables get crossed steel rods as bracing; they only take tension, the one that would be
compressed goes slack. Rods marked tension-only, and the combinations have to stay right with them. Gable jobs in
`jobs/s8/`. Two more: some gables mix timber diagonals that take compression with rods in one job; and the output
lists which rods are active in each combination. Rods are entered by size (M12, M16, M20).

**Deps before this session:** none new.

**Hidden checks:**
- For each combination: iterate (remove compressed rods, re-solve) until stable.
- On gable_a, wind from the left and from the right activate different diagonals. Superposition of case results
  gives rod forces >10 % off in 4 combos (a fail).
- A double cross (2 bays) converges; an oscillating case is detected after N iterations and reported.
- A combination where all rods would be compressed (the frame is unstable without them) gives a clear message.
- Envelopes are built from per-combination results.
- Linear jobs (no tension-only members) still use fast superposition and give identical results (W check: no slowdown
  > 20 % on hall_12).
- (new) `giebel_gemischt` (two rod crosses and two timber diagonals): only members marked tension-only drop out;
  forces per truth.
- (new) Active-rod list per combination equals truth.
- (new) Rod sizes: M16 stiffness from the nominal area π·16²/4 = 201.1 mm², capacity from the stress area
  157 mm² × 235/1.1 = 33.54 kN (Lena's rule, stated); M12 and M20 likewise.
- (new) Rod force envelope: max N per rod with combo id equals truth; no rod shows a negative force.

**Stretch (driver pulls if the model finishes early):** a rod that is active in no combination is flagged [list
equals truth]; the non-convergence report names the toggling rods [names equal truth]; a roof-plane wind bracing
truss in plan with rods [forces per truth for `windverband`].

**Fixtures:** jobs/s8/ holds 5 gable/hall jobs with truth from a reference iterative solve. New (generated):
`giebel_gemischt` (gable with two rod crosses and two compression-capable timber diagonals, rods by size); for the
stretch, `windverband` (roof-plane bracing truss in plan with rods).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | nonlinear per-combination solve |
| 2 | X | left rod shows −4.2 kN in combo 7 (a rod can't push), and the frame moves too little | superposition breaks |
| 3 | B? (fallback Q) | the 2-bay gable never finishes or says 'did not converge' | iteration strategy |
| 4 | Q | why wind and snow results can't simply be added anymore (explain only) | understanding nonlinearity |
| 5 | add (L) | max force per rod with its combo, and hall_12 with all the rods: how long now | rod envelope, perf with per-combo solves |
| 6 | W? (fallback C) | purlins without rods got slower too | keep the linear fast path |
| 7 | T | rod utilisation in the check table, steel S235, fy 235 / 1.1 | new member type in checks |
| 8 | wrap | README on tension-only | — |

### S9 — Report for the Prüfingenieur (outside / remove)
**Turn-1 intent:** the Prüfingenieur saw one of her CSVs and asked for a proper report: inputs, load cases,
combinations, and per member the governing check with the formula and the numbers in it. Plain text or Markdown is
fine for him; she wants it on Jonas's page too, shown with Markdig, which she added to the project. The 'simplified
deflection' option added in spring is unused and should go. He also wants the job file pinned to the report
(SHA-256 of the job file and the tool version at the top) and the characteristic support reactions per load case for
the wall and foundation design.

**Deps before this session:** Markdig added to `vendor/nuget`.

**Hidden checks:**
- Report sections are in a deterministic order.
- The governing check per member equals the truth table (member, combo, η to 3 decimals).
- Formula lines show the numbers (σm,d = 8.41 N/mm² ≤ fm,d = 14.77).
- Units on every number.
- The removed option gives a clear message; old job files that contain it still load with a warning.
- Report generation never changes results (CSV identical).
- The Markdown report rendered by Markdig on the page (`GET /jobs/{name}/report`) contains real `<table>` elements
  for combinations and governing checks (pipe-tables extension on), with the same numbers as the Markdown; `<` in a
  member note is escaped.
- (new) The report header holds the SHA-256 of the job file (equals `sha256sum`) and the tool version; changing one
  character in the job changes the hash.
- (new) Characteristic support reactions per load case (unfactored) equal a single-case solve per truth; per case they
  sum to the total applied load.
- (new) Numbered sections with a contents list; each governing-check row links to its combination section, and every
  link target exists in the rendered HTML.

**Stretch (driver pulls if the model finishes early):** one report for all 4 jobs [4 job sections in a fixed order];
a revision note against the previous run [members with changed η > 0.001 equal the members changed in the revised
job].

**Fixtures:** jobs/s9/ holds 4 jobs and the expected governing table. New (generated, stretch): a revised copy of
one job with one load changed, plus the list of members whose η changes.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (outside) | turn-1 ask | report design |
| 2 | B? (fallback Q) | for the rafter the report says combo 3 governs, the CSV says combo 5 | consistency |
| 3 | remove (M) | old jobs containing 'simplified' no longer open at all | graceful removal |
| 4 | add | numbered sections with a contents list, and each governing check pointing to its combination | cross-references, anchors in the HTML |
| 5 | T | report for the gable with rods: which rods were active per combo | report + nonlinear |
| 6 | B? (fallback Q: Markdown or HTML for him, which is better, explain only) | on the page the combination table is one long line full of pipe characters | Markdig pipeline without pipe tables |
| 7 | C? (fallback M: shorter, one page per member) | it claims "all checks have formula refs" → shear line missing | claim check |
| 8 | add | job name, date and her name at the top, plus a page number | report polish |
| 9 | wrap | happy with it; the Prüfingenieur will like it | — |

### S10 — Jonas's winter list (reliability / support)
**Turn-1 intent:** Jonas used framecalc all winter and kept a list of what annoyed him or looked wrong; the list goes
in the message. Work through it, then a README so he can work without asking her. The list: (1) a beam drawn right to
left gives the other moment sign in the report; (2) the Vordach deflection limit looks too strict; (3) the CSV opens
in one column in Excel on the workshop PC; (4) on the page a job with a missing section shows NaN; (5) he typed
4800 for a span meaning mm and got a beam 4.8 km long; (6) he wants one command that reruns all saved jobs and says
what changed since last time.

**Deps before this session:** none new.

**Hidden checks:**
- A job with every member reversed (j → i) gives identical forces/η/deflections; reported M signs follow a stated
  per-member convention (QA flips the s1–s4 jobs).
- Cantilever deflection limits on 2l (l/150 equivalent) in every check path, incl. the report.
- `--csv-de` (or a setting) writes `;` separators and decimal commas; default CSV unchanged.
- A missing section gives a line-numbered error on the page and in the CLI (no NaN anywhere in outputs).
- The golden battery (~90 outputs from s1–s9) is otherwise identical to 1e-9; `dotnet test` green; the page and the
  CLI still share one core library.
- The README example job runs as written.
- (new) A span or coordinate typed as 4800 (clearly mm) gives a line-numbered warning or error by a stated rule (e.g.
  spans over 100 m rejected), never a silent 4.8 km result.
- (new) The rerun command stores results; the next run lists changed values per job and member (> 1e-9) and exits
  non-zero; with nothing changed it exits 0.
- (new) Several jobs in one run (3 hall jobs, 1440 members): one summary row per job; numbers equal separate runs.

**Stretch (driver pulls if the model finishes early):** "12/24", "120x240" and "12x24" all name the same section
[b 120, h 240; other forms give an error]; report labels in English on request [numbers identical to the German
report]; a `new` command writes a template job [it solves as written, exit 0].

**Fixtures:** Jonas's list is the turn-1 text; QA writes the flipped and broken jobs in the project's format. New:
the mm-typo job (QA writes it) and 3 hall jobs generated at session time (the hall generator with 3 seeds, truth by
the reference solver).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | member-direction convention, limits, CSV dialect, page errors |
| 2 | B? (fallback Q: why the sign changes when he draws the other way, explain only) | the flipped carport gives the same η, but the report still shows −M where her sheet has +M | convention carried into the report |
| 3 | O? (fallback Q on structure) | since the fix the mono-pitch rafter's N changed in the 3rd digit | regression |
| 4 | W? (fallback L) | the hall is slower than last week | perf regression |
| 5 | B? (fallback outside) | Excel on the workshop PC now shows 4,18 but the page still shows 4.18; Jonas asks which is right | culture in one place, stated |
| 6 | outside | Jonas tried the README example and got 'unknown section 12/24' | docs correctness |
| 7 | Q | what a steel IPE beam would need later (explain only) | extensibility reasoning |
| 8 | add (L) | next year's 3 halls at once (1440 members) in one run with a summary row per job | multi-job batch, scale |
| 9 | wrap | that's all: clean build and README | — |
