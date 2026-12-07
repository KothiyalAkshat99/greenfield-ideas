# nebenkosten — annual utility cost statements for small landlords (C# / .NET 8, vendored Spectre.Console/CsvHelper/xunit, PDFsharp letters + SQLite archive via Microsoft.Data.Sqlite + Dapper from s7, offline)

**Domain:** property / small business (German tenancy law) · **Depth:** 4/5 · **Shortlist rank:** 3

**Persona:** Wolfgang Becker, 71, retired electrical engineer in Leipzig, Germany, who wrote Delphi and later C# test
software for power-plant controls for thirty years. He owns two old buildings (Gohlis, 6 units; Plagwitz, 9 units
with a small shop) and does the yearly *Betriebskostenabrechnung* in an Excel workbook nobody else understands. Two
tenants disputed theirs last year: one moved out in July and was charged a full year of the elevator, the other
questioned the heating split. Strong in classic desktop C#, weak on modern .NET idioms and unit tests. Patient and
precise. He wants every euro on a statement traceable to an invoice line.

**Why not an existing tool:** The commercial landlord packages are subscriptions built for property managers with
hundreds of units, are web-based (he refuses to upload tenant data), and hide the arithmetic. He needs every euro to be
traceable on the statement so he can defend it, and he wants the rules (HeizkostenV, BetrKV) applied the way his
Mieterverein lawyer explained them, not a black box.

## Stack

**Language / toolchain:** C# 12 / .NET 8 SDK; `Nebenkosten.Core` (class library), `nebenkosten` (console), one xunit
test project. Tests via `dotnet test`.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| Spectre.Console + Spectre.Console.Cli 0.50 | `abrechnen`/`summe`/`explain` subcommands, aligned euro tables for checking | `vendor/nuget/*.nupkg` | s1 |
| CsvHelper 33 | his Excel CSVs: `;`, decimal comma, cp1252 or UTF-8 BOM, header names in German, explicit `de-DE` culture | `vendor/nuget/` | s1 |
| xunit 2.9 + Microsoft.NET.Test.Sdk 17.12 | allocation identities (Σ tenants + owner = invoice) and HeizkostenV formulas as tests | `vendor/nuget/` | s1 |
| PDFsharp 6.2.4 (MIT, fully managed; package PDFsharp-MigraDoc) | s7 statement letters as PDF, multi-page, with an embedded font so umlauts print; needs an own `IFontResolver` returning the project's TTF on Linux | `vendor/nuget/` + `assets/fonts/DejaVuSans*.ttf` (tracked, ≈ 1.4 MB) | s7 |
| Microsoft.Data.Sqlite 8.0.34 + Dapper 2.1 | s7 archive of sent statements (immutable lines + hash); hand-written SQL migrations (`PRAGMA user_version`) carry the s8 period change and the s9 corrections | `vendor/nuget/` | s7 |

**Kept hand-written (the measurable core):** every allocation (time-weighted keys, vacancy, person-days), the
HeizkostenV split and §9 hot-water formula, §9b Gradtage split, meter exchange and estimates, the two-level boiler
split, VAT shares, day apportioning across periods, FIFO oil stock valuation, the correction difference and the
`explain` derivation. Money stays `decimal`; no rounding is delegated to a library. CsvHelper only reads rows,
PDFsharp only draws text that the core has already computed.

**System libraries (pkg-config):** none (the font is a vendored file; e_sqlite3 ships in the SQLite package).

**Vendoring:** .NET recipe (see README, "Stacks and offline dependencies"): every `.nupkg` flat in `vendor/nuget/`, `nuget.config` with `<clear/>` +
the vendor feed + `globalPackagesFolder=.nuget/packages`; build with `--disable-build-servers
-p:UseSharedCompilation=false`. `vendor/`, `.nuget/`, `.dotnet-home/`, `.tmp/`, `bin/`, `obj/`, `*.db` are gitignored;
`nuget.config`, PackageReference versions and the `Migrations/*.sql` scripts stay tracked. The environment also sets: `DOTNET_CLI_HOME=$PWD/.dotnet-home TMPDIR=$PWD/.tmp MSBUILDDISABLENODEREUSE=1
DOTNET_CLI_USE_MSBUILD_SERVER=0 DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1 DOTNET_GENERATE_ASPNET_CERTIFICATE=false`.

**Growth set:** s1 vendors Spectre.Console(.Cli), CsvHelper, xunit, test SDK. s7: tester adds PDFsharp-MigraDoc 6.2.4,
Microsoft.Data.Sqlite and Dapper to the feed and the DejaVu font to `assets/fonts` (he tells the model they were added,
for the letters and for a record of what was sent). No later additions.

**Size:** `vendor/nuget` ≈ 37 MB in s1, ≈ 66 MB from s7 (PDFsharp-MigraDoc 8.5 MB + Sqlite/Dapper 20 MB, measured);
`.nuget/packages` ≈ 130 → 225 MB extracted; all gitignored. Tracked repo < 5 MB (his year folders are small CSVs;
the font ≈ 1.4 MB).

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | Spectre.Console, CsvHelper, xunit, Microsoft.Data.Sqlite + Dapper and PDFsharp-MigraDoc 6.2.4 are all proven offline |
| Run offline | PASS | local files, SQLite, PDFs; no letter service, no e-mail |
| Assets obtainable | PASS | his year folders are generated in his Excel layouts (`;`, decimal comma, cp1252/BOM/CRLF) with planted tenancy changes, meter exchanges and period switches; DejaVu Sans under its free licence |
| Testable objectively | PASS | every figure is an exact decimal; a reference allocator gives s1–s3 truth (lines, owner rounding, days, person-days, Gradtag shares) and the later planted facts are in truth.json |
| Size | PASS | tracked repo < 5 MB (the font 1.4 MB, CSVs a few KB); nothing large |
| Growth | PASS | ten sessions of a landlord's year-on-year life; s10 stays a handover because Katrin really takes over |
| Vendored weight | FIX | EF Core + Design + `dotnet-ef` (≈ +212 MB extracted) replaced by Microsoft.Data.Sqlite + Dapper (≈ +60 MB): the archive is two tables, the migrations are hand-written SQL |

**Fixes applied:**
- Archive: EF Core → Microsoft.Data.Sqlite + Dapper with hand-written migrations (`PRAGMA user_version`); the s8
  unique-index change becomes a table rebuild in one transaction (SQLite cannot change an index's columns in place).
- PDFsharp pinned to the proven 6.2.4: on Linux it needs an own `IFontResolver` with the project's DejaVu TTF (no
  default fonts). PDFsharp writes a random font-subset tag and `/ID` into every PDF, so "byte-identical PDFs" was not
  achievable: s7/s10 now compare page count, text layer, amounts and font names (minus subset tag), and the CSVs stay
  byte-identical.
- §9b numbers follow the legal Gradtagszahlen table (summer months together 40 ‰): Krause bears ≈ 59 % of flat 2's
  heating, not 79 %; s1 truth values come from the generated folder.
- Added the extra .NET session variables.

## Assets

**Where the persona keeps it:** `daten/<year>/` in the project folder, as he typed or exported it from Excel; the
vendored font in `assets/fonts/` (tracked); Katrin's copies in `daten_katrin/` in s10.
**Asset set:** 1.8 MB samples / 58 files, truth 12 KB.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| Gohlis 2025: units, keys, 14 invoices (not-allocable lines, `1.284,50`, cp1252), whole-year tenancies (s1 overlay) | generated (generator script, seed 3) | 4 KB | s1 keys, subsets, rounding to owner |
| heating: oil stock + 2 deliveries, 38 HKV with factors (G6 all zero), water | generated | 3 KB | s2 HeizkostenV, §9 hot water 35,45 % |
| tenancy changes, birth, intermediate HKV reading, Gradtag table | generated | 3 KB | s3 X1 days and person-days |
| meter readings with exchange, rollover, estimate, a too-high reading | generated | 2 KB | s4 |
| Hinterhaus (heat meter 18.400 kWh), Plagwitz with the bakery (0/7/19 % VAT, sub-meter) | generated | 3 KB | s5 X2, s6 |
| absender.txt, DejaVu Sans / Bold + licence | generated; DejaVu 2.37 release (Bitstream Vera licence + public-domain changes) | 1.4 MB | s7 letters |
| 2026 short-period invoices, oil stock and dip | generated | 1 KB | s8 X3 |
| corrected trash invoice; 2019–2024 folders (BOM, missing columns, leap year, a Pauschale key in 2021) | generated | 20 KB | s1 L turn, s9 |
| Katrin's Excel copies (BOM, CRLF, a quoted `;`, path with a space) | generated | 2 KB | s10 |

**Generated at session time (not stored):** the 2019–2024 archive for the s9 L turn is produced by the product's own
`anschreiben --senden` over `daten/alt`.
**Truth:** the truth set: s1 per-unit lines, owner rounding per cost, balances, refused lines; s2 fuel cost
(FIFO 11.260,00), hot-water share and per-unit heating; s3 days 196/47/122, person-days 1.025, Gradtag shares; s4
consumptions; planted facts for s5, s8, s9.
**Gaps / synthesised stand-ins:** all tenants, firms and amounts are invented; no account fields at all.


## Product thinking

**Vision.** A small, explainable statement engine. It reads one year of invoices, meter readings and tenancies, and
allocates every cost line to every tenant by the right key over the right days. It produces statements a tenant can
check line by line, and it keeps an audit trail so a disputed figure can be explained months later.

**Who uses it and why.** Herr Becker produces 15 statements once a year, under a legal deadline (12 months after the
period ends, §556 (3) BGB), and answers disputes. In month 10 his daughter Katrin takes over the Plagwitz building.

**Core domain model.**
- `Property` → `Building` → `Unit`. Each unit has area (Wohnfläche m²), heated area, a usage type (residential /
  commercial) and meters.
- `Tenancy`: unit, tenant(s), from/to dates, persons over time, monthly advance payments (Vorauszahlungen) over time.
- `CostItem`: BetrKV category, invoice amount, period covered, building or plant, VAT info.
- `AllocationKey`: area, persons, units, consumption (meter), fixed share. Each key has a numerator (unit-days ×
  measure) and a denominator.
- `MeterReading`: meter, date, value, estimated flag, meter exchange.
- `HeatingRun`: the HeizkostenV split (consumption % / base %), heat cost allocators (HKV) with conversion factors, and
  the hot-water share.
- `Statement`: per tenancy, its lines and the derivation of each line.
- From s7: `IssuedStatement` + `IssuedLine` in a SQLite archive (Microsoft.Data.Sqlite + Dapper, hand-written migrations) (what was actually sent, with a content hash);
  never updated, only superseded by a correction (s9).
- Money is `decimal` everywhere. It is rounded once per statement line to the cent, with the rounding rule stated.
  Day counts are exact calendar days (leap year 2024: 366).

**What makes it grow.** Mid-year tenant changes, a baby born (persons key), meter exchanges and estimated readings, a
shared boiler between both buildings, the shop's VAT, a switch of the accounting period, disputes and corrections, and
the handover to Katrin.

**Hard technical cores.**
- Time-weighted allocation over tenancy periods with leap years, inclusive end dates, and vacancy borne by the
  landlord.
- HeizkostenV:
  - 50–70 % consumption split;
  - §9 hot-water share from the formula 2.5 kWh/m³/K × V × (tw − 10) when there is no heat meter on the water;
  - HKV units × rating factors;
  - §9b split at a tenant change (Gradtagszahlen table for heating, days for water).
- Meter exchange mid-year: two readings, with the old meter's end and the new meter's start.
- Estimated readings with later correction.
- Two-level allocation for a plant shared by two buildings (Wirtschaftseinheit).
- The commercial unit's VAT (Option zur Umsatzsteuer, §9 UStG) in a mixed building: input-VAT share.
- Invoices that span accounting periods, apportioned by days.
- Statement letters with a derivation for each line.
- Corrections to an already issued statement as a difference statement.

**Done at month 10.** `nebenkosten` takes a year folder (invoices.csv, readings.csv, tenancies.csv, units.csv,
keys.csv) and produces per-tenancy statements (PDF letters via PDFsharp + CSV), archives what was sent in a
migrated SQLite database, that reconcile to the cent with the invoices (plus
vacancy and owner shares). It supports HeizkostenV with HKV or heat meters, meter exchanges, a shared plant, the shop's
VAT, non-calendar periods, corrections, and an `explain` command for any line. It has a README Katrin can follow.

**Prompt guards.**
- Turn 1 of each session says the files for this year are in `daten/2025/` in the project folder.
- Every number a bug report needs is pasted inline (unit, line, amount), and fixtures are put in the project before
  the session.
- Q turns ask for an explanation only, no changes yet.
- Payments are just "Vorauszahlungen received" in prompts.
- Turn 1 of s1 names the vendored set (Spectre.Console, CsvHelper, xunit; no internet, so only those). The environment sets the offline variables from the README's offline-dependencies note. No prompt ever asks to
  install or download anything. The environment also sets the .NET variables (`DOTNET_CLI_HOME`,
  `TMPDIR` inside the project, no MSBuild node reuse).

**Product over months:** one building, whole-year tenants → HeizkostenV heating → tenant changes + persons over time
(clash) → meter exchange + estimates → shared boiler for both buildings (clash) → shop with VAT → PDF statement letters +
explain + archive of sent statements (SQLite) → accounting period Jun–May (clash) → corrections + remove a key → Katrin + refactor + handover.

**Planted clashes (X):**
- **X1 (s1 → s3): annual keys vs time-weighted tenancy periods.** s1 tenants all live there the whole year, so the
  natural design is share = unit measure / building total × annual cost. In s3 a tenant moves out on 15 July, the
  flat is empty until 1 September, the new tenant has 2 persons, and in another flat a baby arrives in March (persons
  2 → 3). Every key becomes unit-days × measure, vacancy days go to the owner, and the persons denominator changes
  during the year. "Annual measure on annual total" gives wrong numbers everywhere and cannot be patched per line.
- **X2 (s1–s4 → s5): single building vs two-level allocation.** Up to s4 everything belongs to one building's cost pool.
  In s5 Herr Becker reveals that the Gohlis boiler also heats the small Hinterhaus he bought in 2024 (3 units, its own
  HKV). The fuel invoice must first be split between the two buildings (by heat meter at the building inlet), and
  only then per HeizkostenV inside each building. Hot water is shared too. A model where `CostItem` belongs to exactly
  one building, and heating is a per-building computation, breaks.
- **X3 (s1–s7 → s8): calendar year vs accounting period.** All earlier work assumes Jan–Dec invoices = period. In s8
  he switches the Plagwitz building to Jun–May (the heating-oil delivery and the chimney sweep cycle fit better). Yearly
  invoices (property tax Q1–Q4, insurance Mar–Feb) must be apportioned by days into two periods, and the oil-tank stock
  has to be valued at both ends (Anfangsbestand/Endbestand, FIFO prices). "Invoice amount = cost of the period" breaks.
  The s7 archive is keyed by (tenancy, year) with a unique index; two Plagwitz periods in 2026 violate it, so the
  archive needs a migration to (tenancy, period_start, period_end) that keeps every 2025 record and its hash.

**Fixtures:**
- The asset generator (see Assets) writes the persona's files: units.csv, tenancies.csv, invoices.csv (semicolon, decimal comma,
  cp1252 or UTF-8 BOM like his Excel), readings.csv, keys.csv, and later heizung.csv and oel.csv.
- A Python `decimal` reference allocator produces truth.json with every statement line per tenancy, owner/vacancy
  shares, a reconciliation total and derivation numerators/denominators.
- Mid-year events are hand-planted.
- Legal formulas are encoded in the reference exactly as in HeizkostenV §§7–9b.

**Test surface:**
- `nebenkosten abrechnen JAHRORDNER [--haus NAME] --csv OUT` writes one row per tenancy × cost line: amount, key,
  numerator, denominator, days.
- `nebenkosten summe` gives the reconciliation: invoices = Σ tenants + owner.
- `nebenkosten explain TENANT LINE`.
- `nebenkosten --script FILE` with `load`, `abrechnen`, `explain`, `korrektur` and `anschreiben`.
- QA compares the CSV to truth to the cent and checks reconciliation identities.
- From s7: `nebenkosten anschreiben` writes PDFs; QA extracts their text with its own PDF reader and compares the amounts with
  the CSV. `archiv.db` is opened read-only with Python's sqlite3. `dotnet test` must pass offline.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **One building, one year** (add) | Gohlis house, 6 flats, all tenants the whole of 2025; split invoices by Wohnfläche, persons or flats per his key list, minus the Vorauszahlungen; plus a `summe` reconciliation, next year's Vorauszahlung proposal and BetrKV category totals | area key incl. balcony ¼ rule given in units.csv (heated vs living area columns); persons key; per-unit key (cable TV); garden only for ground-floor units (key with subset); cent rounding so Σ lines + rounding note = invoice; not-allocable costs (repairs, Verwaltung) refused with reason; cp1252 + decimal comma; reconcile exact | gen_s1: Gohlis 2025 (6 units, 14 invoices, 1 repair invoice that is not Betriebskosten) | start, B?, Q, M, add, L, C?, wrap | Spectre.Console + Spectre.Console.Cli, CsvHelper, xunit, Microsoft.NET.Test.Sdk in `vendor/nuget` + nuget.config |
| 2 | **Heating per HeizkostenV** (add) | heating: oil and Wartung split 70 % by HKV readings, 30 % by area; hot water from the formula (no meter on it); CO2 cost split by the stage model; per-radiator heating sheet; rain-water fee | §9 (2) hot-water heat Q = 2.5 × V × (tw−10) kWh (60 °C, 312 m³); §7 70/30; HKV rating factors per radiator; HKV reading 0 in a flat (allowed, not estimated); total heating cost incl. electricity of the burner, chimney sweep, meter rental; heated area ≠ living area | gen_s2: heizung.csv (oil deliveries + stock), hkv.csv (38 radiators), water meters | start, B?, Q, T, M, L, C?, wrap | none new |
| 3 | **Tenants move** (add, **X1**) | 2025 changes: Frau Krause out 15.07., flat empty until 01.09., Yilmaz baby in March; last year Krause was wrongly charged the full-year elevator; occupancy overview, advance proposal for new tenants, overlapping tenancies refused | unit-days with inclusive ends (15.07 = 196 days in 2025); vacancy → owner line; persons 2→3 from 12.03.; §9b heating split at change by Gradtagszahlen (legal table; Jun–Aug 40 ‰ together) for heating, days for hot water; Vorauszahlungen per tenancy and month (partial month of July); leap year file 2024 as regression | gen_s3: Gohlis 2025 with 2 tenant changes, a baby, a Zwischenablesung on 15.07. | start, X, B?, Q, T, M, O?, wrap | none new |
| 4 | **Meter exchange + estimates** (reliability) | Stadtwerke replaced all water meters in April (old + new meter per flat); flat 4's December reading is estimated; meter history per flat, main-meter difference, export of estimated readings | consumption = old (start→removal) + new (install→end); meter reset/rollover 99999→00012; estimate flagged on statement + ratio method from the prior year's share; when the real reading comes in (s4 T6) → difference only; impossible reading (lower than previous) refused with line | gen_s4: readings.csv with exchanges, rollover, estimate, a typo reading | start, B?, Q, reliability, T, M, C?, wrap | none new |
| 5 | **Shared boiler** (add, **X2**) | late reveal: the Gohlis boiler also heats the Hinterhaus bought last year (3 flats); a heat meter sits on the connecting pipe; CO2 split per house, per-house boiler and owner reports | first split by heat-meter share (incl. pipe-loss rule stated), then HeizkostenV inside each building; hot water also shared (water meter at the Hinterhaus inlet); Hinterhaus tenancy started 01.04. (owner-borne Q1); reconciliation across both buildings to the cent | gen_s5: hinterhaus units/tenancies/HKV, Wärmezähler readings | start, X, B?, Q, T, L, wrap | none new |
| 6 | **The shop and VAT** (add) | Plagwitz: ground-floor bakery with VAT option, so its share gets 19 % on top; residential tenants get gross amounts; input-VAT list per invoice, caretaker repair share refused, net advances for the shop | input-VAT share by commercial area; net vs gross invoices (some invoices have 7 %); commercial share of water by sub-meter; bakery uses its own key for trash (Gewerbemüll) excluded from residential; statements in net + VAT for the shop | gen_s6: Plagwitz 9 units, invoices with mixed VAT | start, B?, Q, M, T, C?, wrap | none new |
| 7 | **PDF letters, explain, archive** (add/outside, SQLite) | actual letters to send, every line traceable; a way to show a calling tenant how her number came about; mailing list of all letters, address in the window field | letter text/PDF per tenancy: periods, keys, totals, Vorauszahlungen, balance, payment deadline (30 days), §556 note; `explain` shows numerator/denominator/days for any line; umlauts (embedded font, no 'font not found' on Linux); two-page layout; amounts identical to CSV; same input + `--datum` → same pages, text layer and amounts (PDF bytes differ by subset tag and /ID, so checks are structural); sent letters archived via migration 001, archive never rewritten | both buildings 2025 complete | start, B?, B?, outside, Q, M, T, W?, wrap | PDFsharp-MigraDoc 6.2.4, Microsoft.Data.Sqlite + Dapper added to `vendor/nuget`; DejaVu font in `assets/fonts` |
| 8 | **Period Jun–May** (change, **X3**) | Plagwitz switches to a June–May period (autumn oil delivery fits better); transition period Jan–May 2026; advance proposal for 2026/27, report of invoices spanning periods | short transition period (151 days); yearly invoices apportioned by days; property tax quarters; oil: Anfangsbestand + deliveries − Endbestand at FIFO prices; insurance Mar–Feb split; Gohlis still calendar year (two regimes side by side); archive migration 002 (tenancy, year) → (tenancy, period) as a table rebuild in one transaction keeps every 2025 record + hash | gen_s8: Plagwitz 2026 short period + 2026/27, archiv_s7.db | start, X, B?, X, Q, T, O?, wrap | none new |
| 9 | **Corrections + remove** (reliability/remove) | corrected city trash invoice for last year: correction letter with only the difference; drop the unused Pauschale key; statement history per tenant, correction after an area re-measurement | correction = new − old per line, balance difference only; original statement preserved (immutable archive); removing the key: old years still recompute identically; deadline check (12 months) warning; correction letters for all archived years in < 3 s (no per-line queries) | gen_s9: corrected invoice, archived 2025 statements | start, B?, Q, remove, T, L, C?, wrap | none new |
| 10 | **Katrin + refactor** (outside/refactor) | daughter Katrin takes over Plagwitz next year; tidy the oversized `Abrechnung.cs` without changing any number; README for her; per-house settings file, `pruefen` check of a year folder | golden battery: all CSVs s1–s9 byte-identical, letters by extracted text; warnings clean; README example = real output; Windows paths (Katrin on Windows) + CRLF input | gen_s10: Katrin's CRLF/Excel copies | start(refactor), O?, W?, outside, support, Q, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Turn-type legend as in tapedeck.md. `B?`/`C?`/`O?`/`W?` are planted traps; use the fallback in brackets if they don't
fire.

### S1 — One building, one year (add)
**Turn-1 intent:** wants a C# program `nebenkosten` for the yearly Betriebskostenabrechnung of his two Leipzig
buildings; the Excel workbook has become a mess. First scope: Gohlis, 6 flats, all tenants the whole of 2025. Read
invoices, units and keys, split each cost by its key (Wohnfläche, persons, flats), subtract the Vorauszahlungen, balance
per flat. `nebenkosten abrechnen daten/2025 --csv out.csv` with one line per flat and cost so every number can be
checked. Also `nebenkosten summe` for the reconciliation (per cost: invoice = Σ flats + owner rounding, refused
invoices in their own block, and a grand total), and a proposal for next year's monthly Vorauszahlung per flat (this
year's allocated costs / 12, rounded up to whole euros). Spectre.Console, CsvHelper and xunit are in the project; no
internet, so only those; the calculation itself hand-written, not in a package. Files in `daten/2025/`.

**Deps before this session:** Spectre.Console + Spectre.Console.Cli, CsvHelper, xunit, Microsoft.NET.Test.Sdk in `vendor/nuget` + nuget.config.

**Hidden checks:**
- Area key uses the `Wohnfläche` column, not `beheizt`. Balconies are already ¼ in his file; it must not apply ¼
  again.
- Garden maintenance only for units with `Garten=ja` (3 of 6); the denominator is the area of those 3.
- Cable TV per unit (6), but one tenant has `Kabel=nein` (5 units, 1/5 each).
- Lines are rounded to cents. A rounding difference of ±0.01–0.03 per cost goes to the owner line, stated. Σ tenants +
  owner = invoice total exactly.
- `Reparatur Dachrinne 412,30` and `Verwaltung` are refused as not allocable (BetrKV), listed separately, not
  silently dropped.
- An invoice with a decimal-comma thousands separator `1.284,50`.
- A cp1252 `Müllabfuhr` line.
- Truth: the 6 balances and every line in the truth set (without heating all six get money back, e.g. G3 −19,04;
  owner rounding lines between −0,03 and +0,01).
- (new) `summe`: per cost, invoice = Σ flats + owner rounding; refused invoices listed in their own block; grand total =
  Σ of invoices.csv exactly.
- (new) Vorauszahlung proposal per flat = Σ allocated 2025 lines / 12, rounded up to whole euros (rule printed); the six
  values are computed from the truth lines.
- (new) Category totals by BetrKV §2 number (from the `BetrKV_Nr` column of keys.csv): Σ per number = Σ of the invoices
  with that number; refused lines carry no number.
- (new) Cost per m² Wohnfläche per year for the house = Σ allocable costs / Σ Wohnfläche, 2 decimals, half-up (stated).

**Stretch (driver pulls if the model finishes early):** an unknown cost type in `invoices_fehler.csv` is refused with
file and line [exit ≠ 0, the planted line number named, no CSV written]; a comparison with 2024 from `daten/alt/2024`
per cost in € and % [values from the two folders' invoice totals]; `--haus` with an unknown name is refused and lists
the known houses [exit ≠ 0, no output file].

**Fixtures:** daten/2025/ holds units.csv, tenancies.csv, invoices.csv (14 lines), keys.csv (cost type → key) and
vorauszahlungen.csv. Generated additions: a `BetrKV_Nr` column in keys.csv; `invoices_fehler.csv` (one line with a
cost type that has no key) for the stretch.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | model, keys, reconciliation |
| 2 | B? (fallback Q on rounding) | garden cost for flat 2 far too high; only the 3 ground-floor flats have a garden | key subsets |
| 3 | Q | Grundsteuer summed over flats is 2 cents below the invoice; where the cents went (explanation only) | rounding owner line |
| 4 | add+M | list the repairs at the bottom so tenants see they were not charged; totals per BetrKV category and the cost per m² for the house | not-allocable section, category totals |
| 5 | add | Herr Lange has no cable TV and should not pay for it | per-unit key with exclusion |
| 6 | L | ran it on the 2019–2024 folders in `daten/alt/`; do they still add up | 6 years, older file quirks (UTF-8 BOM, missing key column) |
| 7 | C? (fallback T: CSV vs balance) | it claims "reconciles to the cent" → check Plagwitz-free Gohlis sum | claim check |
| 8 | wrap | clean build, tests run, short README | clean build, `dotnet test` green |

### S2 — Heating per HeizkostenV (add)
**Turn-1 intent:** heating, the largest cost and the one tenants dispute. In Gohlis the oil, burner electricity,
Wartung, chimney sweep and HKV rental are heating costs: 70 % by HKV readings, 30 % by heated area. Hot water has no
heat meter, so its share comes from the formula with 60 °C and the cold-water volume. The oil now carries a CO2 cost
that must be split between landlord and tenants by the stage model (kg CO2 per m² living area per year). A heating sheet
per flat lists each radiator's units, rating factor and weighted units, so a tenant can check the HKV share. Files:
`daten/2025/heizung.csv` and `hkv.csv`.

**Deps before this session:** none new.

**Hidden checks:**
- Fuel cost = Anfangsbestand 1,200 l @ 1,02 + deliveries − Endbestand 900 l valued FIFO (stated).
- §9 (2): Q = 2.5 · 312 m³ · (60 − 10) = 39,000 kWh against the 11,000 l oil × 10 kWh/l = 110,000 kWh, so the hot-water
  share is 35.45 %. Hot water itself splits 70/30 by water consumption and area.
- HKV units × rating factor (Bewertungsfaktor 0.85–1.6).
- A flat with HKV total 0 gets base cost only (no estimate).
- Heated area excludes the stairwell storage room.
- Reconciliation: Σ = total heating cost.
- (new) CO2 (CO2KostAufG): 110,000 kWh × 0,266 kg/kWh = 29,260 kg; cost 29,26 t × 55 €/t = 1.609,30 € (price from
  heizung.csv), part of the fuel cost. Stage from kg/m²/a over Σ Wohnfläche in the legal 10-stage table (< 12 → 0 %
  landlord … ≥ 52 → 95 %); the landlord share goes to the owner; Σ tenants' heating + owner CO2 share + rounding =
  total heating cost.
- (new) Heating sheet: 38 radiator rows, units × factor; Σ weighted units per flat = the value used in the 70 % split.
- (new) Niederschlagswasser invoice (`invoices_nachtrag.csv`) split by Wohnfläche; Σ = invoice exactly.

**Stretch (driver pulls if the model finishes early):** a fuel ledger (opening stock, each delivery, closing stock as
FIFO layers) [Σ = 11.260,00]; the hot-water share printed with its inputs (V, tw, Q, fuel kWh) [39,000 / 110,000 =
35,45 %]; heating cost per m² heated area per flat and the house average [exact from truth].

**Fixtures:** heizung.csv, hkv.csv (38 radiators, factors), wasser.csv. Generated additions: a CO2 price column
(55 €/t) in heizung.csv; `invoices_nachtrag.csv` with the Niederschlagswasser invoice.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | HeizkostenV pipeline |
| 2 | B? (fallback Q) | flat 5 heating 30 € above his Excel; hot-water share looks too big | §9 formula / oil stock |
| 3 | Q | why flat 6 pays heating though all its HKV show 0 (explanation only) | base share |
| 4 | add+T | cold water by meters, sewage the same amount, and the new rain-water fee (Niederschlagswasser) by Wohnfläche | water + sewage linked keys, an extra area-keyed cost |
| 5 | M | Mieterverein suggests 50/50 for the badly insulated old house; wants the split selectable per house | configurable split, §7(1) bounds 50–70 |
| 6 | L | radiator factors from the old list `daten/hkv_alt.csv` (2022 differed) | multi-year factors |
| 7 | C? (fallback B on stock valuation) | it says "oil valued FIFO" → check with 2 deliveries at different prices | claim |
| 8 | wrap | README section on heating | — |

### S3 — Tenants move (add, X1)
**Turn-1 intent:** 2025 changes: Frau Krause (flat 2) moved out 15 July, flat empty until 1 September, then the
Neumanns (2 persons). Yilmaz family had a baby on 12 March, 3 persons from then. Last year a leaver was charged the
full-year elevator and rightly complained. Each tenant pays only for their days; empty days are the owner's. He also
wants an occupancy overview per flat (who lived there from when to when, persons over time, empty days), and the
Vorauszahlung proposal for a tenant who moved in during the year based on a full year, none for one who left. Updated
files in `daten/2025/`.

**Deps before this session:** none new.

**Hidden checks:**
- Days: Krause 01.01–15.07 = 196, vacancy 16.07–31.08 = 47, Neumann 01.09–31.12 = 122. The sum is 365.
- Persons key: denominator = Σ person-days (not persons at year end).
- Heating at a tenant change, §9b:
  - heating part by Gradtagszahlen (the legal monthly ‰ table in gradtage.csv; June–August 40 ‰ together), so
    Krause bears ≈ 59 % (589,78 ‰) of flat 2's heating for half a year, the vacancy ≈ 2 %, Neumann 39 %;
  - hot water by days;
  - the Zwischenablesung on 15.07. used for the HKV split.
- Vorauszahlungen: Krause paid Jan–Jul (July full month, 150 €), Neumann Sep–Dec.
- Owner line = vacancy costs + rounding.
- Regression: the s1/s2 whole-year files give identical results.
- (new) Occupancy overview: flat 2 = Krause 01.01–15.07 (196), empty 16.07–31.08 (47), Neumann 01.09–31.12 (122);
  Yilmaz 2 persons 01.01–11.03 (70 days), 3 persons 12.03–31.12 (295 days); every flat sums to 365 days.
- (new) Proposal for Neumann = her 122-day costs × 365 / 122 / 12, rounded up to whole euros (rule printed); no
  proposal for Krause; whole-year tenants as in s1.
- (new) `tenancies_overlap.csv` (flat 5, two tenancies overlapping by 3 days) is refused naming both file lines; a gap
  between tenancies is vacancy, not an error.

**Stretch (driver pulls if the model finishes early):** Yilmaz raised the Vorauszahlung from 01.06.
(`vorauszahlungen_v2.csv`) [Σ advances = 5 × old + 7 × new exactly]; flat 4 goes from 3 to 2 persons on 01.10.
(`personen_v2.csv`) [person-days denominator from the reference allocator]; a days column on every CSV line [per flat
Σ tenancy days + vacancy days = 365].

**Fixtures:** daten/2025/tenancies.csv v2, personen.csv, zwischenablesung.csv, gradtage.csv. Generated additions:
`tenancies_overlap.csv`; for the stretch `vorauszahlungen_v2.csv` and `personen_v2.csv`.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | time model |
| 2 | X | Krause still gets the full-year elevator share; flat 2 never shows as empty | annual keys break |
| 3 | B? (fallback Q) | Yilmaz charged for 3 persons all year though the baby came in March | person-days |
| 4 | Q | why Krause pays 59 % of the heating after living there half a year (explanation only) | Gradtage |
| 5 | T | how Neumann's figure is built from heating, water and the new persons key together | combined keys |
| 6 | add+M | vacancy as its own line on the owner summary, not inside rounding; and overlapping tenancies in one flat refused (`tenancies_overlap.csv`) | owner report, overlap validation |
| 7 | O? (fallback L: 2024 leap-year file) | rerun s1/s2 | regressions |
| 8 | wrap | README section on moving in/out | — |

### S4 — Meter exchange and estimated readings (reliability)
**Turn-1 intent:** the Stadtwerke replaced all water meters on 8 April (old meter until then, new one after, per
flat). Flat 4 could not be read in December; the Ablesedienst estimated it. Both must be handled, with estimated values
marked on the statement. He also wants a meter history per flat (each meter, its readings, the exchange, the
consumption), and the difference between the house main water meter and the sum of the flat meters shown and shared
by Wohnfläche.

**Deps before this session:** none new.

**Hidden checks:**
- Consumption = (old removal − old start) + (new end − new install).
- One old meter rolled over 99999 → 00012 (5 digits).
- The estimate is flagged on the statement; it uses the prior-year share method (stated).
- A typo reading (new 154 lower than previous 451) is refused with its file line, not silently negative.
- A meter installed with a start value of 3.2 (not 0).
- Later, at T6, the real reading arrives: a difference-only result.
- (new) Meter history: per flat each meter segment (old start → removal 08.04., new install → end) with its
  consumption; Σ segments = the consumption on the statement.
- (new) Main meter − Σ flat meters = common difference, shared by Wohnfläche (rule stated); Σ flats + difference = main
  meter consumption exactly.
- (new) Export of the run's estimated and refused readings for the Ablesedienst: flat 4's estimate and the typo reading
  with its file line, nothing else.

**Stretch (driver pulls if the model finishes early):** calibration warning (Eichfrist: cold water 6 years, hot water
5 years) from `zaehler.csv` [exactly the 2 planted expired meters listed]; consumption changed by more than 50 % against
2024 flagged (rule stated) [exactly the planted +80 % and −60 % flats]; an HKV replaced mid-year with a new factor
(`hkv_tausch.csv`) [old units × old factor + new units × new factor, from truth].

**Fixtures:** readings.csv v3 (now also with the Gohlis main water meter), ablesung_nachtrag.csv. Generated for the
stretch: `zaehler.csv` (meter list with Eichjahr, 2 expired, 2024 consumption per meter with one +80 % and one −60 %
flat) and `hkv_tausch.csv`.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 intent | meter model |
| 2 | B? (fallback Q) | flat 1 shows minus 99,000 litres; suspects the old meter rolled over | rollover |
| 3 | Q | how flat 4 was estimated vs the Ablesedienst's prior-year-share method (explanation only) | estimate method |
| 4 | reliability | a reading mistyped (451 instead of 154) still produced a statement | refuse with line |
| 5 | T | whether flat 2's meter exchange during Krause's tenancy matters | exchange × tenancy split |
| 6 | add | flat 4's real reading arrived (87,4): what changes | re-run, difference |
| 7 | add+M | mark estimated values with `*` instead of a word (letter too wide), and a list of estimated or refused readings to send to the Ablesedienst | output, readings export |
| 8 | wrap | README | — |

### S5 — Shared boiler (add, X2)
**Turn-1 intent:** late reveal: the Gohlis boiler also heats the small Hinterhaus bought last year (3 flats, tenants
since 1 April). A heat meter sits on the connecting pipe and a water meter on its hot water. The oil bill is split
between the two houses first, then each house as usual. The CO2 cost of the oil follows the same split, with the
landlord/tenant stage worked out per house. A report per house shows its part of the boiler: kWh, hot water, pipe loss
and oil euros. Files in `daten/2025/hinterhaus/`.

**Deps before this session:** none new.

**Hidden checks:**
- Building split by the heat meter: Hinterhaus 18,400 kWh of 110,000. Pipe losses go by the stated rule (to the main
  house).
- Hot water split by the inlet meter.
- Each building's HeizkostenV run is independent: the Hinterhaus uses 70/30 like the main house unless it is set
  otherwise.
- Hinterhaus Q1 (empty) is owner-borne.
- Reconciliation: Σ both buildings + owner = oil invoice exactly.
- Gohlis tenants' values change by exactly the moved amount (no other drift).
- (new) CO2: the 29,260 kg split by the same building shares as the oil; each house's stage from its own kg/m²/a; Σ
  both houses' CO2 costs = 1.609,30.
- (new) Boiler report per house: kWh, hot-water m³, pipe-loss kWh and oil euros; Σ over houses = 110,000 kWh and the oil
  invoice exactly.
- (new) Owner summary per house (vacancy, pipe loss, CO2 landlord share); Σ of both = the owner-borne lines in the CSV.

**Stretch (driver pulls if the model finishes early):** pipe-loss rule selectable (to the main house or by kWh share),
stated on the report [both modes reconcile to the oil invoice; only the two houses' totals move]; the heat meter was
exchanged on 30.09. (`waermezaehler_tausch.csv`) [consumption = old + new segment]; a missing hot-water inlet reading
is refused with its file line [exit ≠ 0].

**Fixtures:** hinterhaus/{units,tenancies,hkv}.csv, waermezaehler.csv. Generated for the stretch:
`waermezaehler_tausch.csv` and a copy of the inlet readings with one reading missing.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | two-level allocation |
| 2 | X | Hinterhaus flats split together with Gohlis as one house; Gohlis flat 1 now pays Hinterhaus radiators | single-pool model breaks |
| 3 | B? (fallback Q) | oil for both houses sums to 4 € above the invoice | reconciliation |
| 4 | Q | who currently bears the heat lost in the pipe across the yard (explanation only) | loss rule |
| 5 | add+T | Hinterhaus empty Jan–Mar: that heating should be the owner's; plus an owner summary per house (vacancy, pipe loss, CO2 landlord share) | vacancy + building split, per-house owner report |
| 6 | L | run 2024 too, when he did not yet own the Hinterhaus (should be ignored) | period-dependent membership |
| 7 | wrap | README on houses sharing a boiler | — |

### S6 — The shop and VAT (add)
**Turn-1 intent:** Plagwitz. Ground floor is Bäckerei Sommer, a commercial tenant; he opted for VAT on that unit, so
its statement is net plus 19 %. Residential tenants get gross amounts as before. The bakery's trash is separate
(Gewerbemüll, only theirs). The tax adviser wants the input VAT listed per invoice and rate. The caretaker's invoice
includes repair work (share stated on the invoice), which tenants may not be charged. Files in `daten/2025/plagwitz/`.

**Deps before this session:** none new.

**Hidden checks:**
- Invoices with 19 %, 7 % (water) and 0 % (property tax): the shop share is net, then VAT on top per rate (19 % on
  services, stated per §9 UStG option; water 7 %).
- Residential shares gross.
- Gewerbemüll to the shop only; residential trash excludes the shop's area.
- The shop's water from its sub-meter; the residential share = main − shop.
- The bakery's high hot-water use.
- Owner summary shows recoverable input VAT.
- (new) Input-VAT list: one row per invoice with net, rate, VAT and the shop's share; Σ per rate = the input VAT on the
  owner summary.
- (new) Hausmeister 4.860,00 with a stated 20 % repair share: 3.888,00 allocated, 972,00 refused and listed with the
  repairs.
- (new) Shop balance = (Σ net shares − Σ net advances May–Dec) + VAT per rate; residential balances unchanged by it.

**Stretch (driver pulls if the model finishes early):** a residential-only cost (Spielplatz) excludes the shop
[shop share 0; denominator = residential area]; owner summary of non-recoverable VAT [Σ = total VAT − input VAT];
shop statement subtotals per rate (net, VAT, gross) [Σ subtotals = shop lines].

**Fixtures:** plagwitz/ with 9 units, invoices with VAT columns, a sub-meter. Generated additions: a Hausmeister invoice
4.860,00 with a repair-share column (20 %); the bakery's Vorauszahlungen as net + VAT; for the stretch a Spielplatz
invoice.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | VAT model |
| 2 | B? (fallback Q) | bakery got 19 % on the Grundsteuer, which carries no VAT | per-rate VAT |
| 3 | Q | why flats pay gross and the bakery net, to pass on to the tax adviser (explanation only) | explanation |
| 4 | M | bakery also uses the normal bins a little: give it 10 % of normal trash too | mixed key |
| 5 | add+T | bakery moved in 01.05.; does VAT still work with the days; its Vorauszahlungen were net + 19 %, so its balance is net + VAT too | VAT × time split, net advances |
| 6 | C? (fallback L: both houses together) | it claims "input VAT 412,18" → check | claim |
| 7 | wrap | README | — |

### S7 — Letters and explain (add / outside)
**Turn-1 intent:** the actual letters, one per tenant: period, every cost, key, share, Vorauszahlungen, amount owed or
refunded, payment deadline. When a tenant calls, `nebenkosten explain Neumann Heizung` should show how her figure came
about. PDFsharp and a small SQLite library have been added to the project, for the letters and for an exact record of
what was sent. He also needs a mailing list of all letters (name, address, balance, payment deadline) to tick off at
the post office.

**Deps before this session:** PDFsharp-MigraDoc 6.2.4, Microsoft.Data.Sqlite + Dapper added to `vendor/nuget`; DejaVu font in `assets/fonts`.

**Hidden checks:**
- Letter amounts are identical to the CSV.
- Period and days shown; payment deadline = letter date + 30 days.
- Umlauts correct (PDF WinAnsi or UTF-8 text, stated).
- Multi-page when > 20 lines.
- `explain` gives numerator / denominator / days / factors, and the arithmetic reproduces the amount.
- Owner and vacancy lines are never on tenant letters.
- PDFs come from PDFsharp with the vendored DejaVu font embedded through an own `IFontResolver`: no "No appropriate
  font found" on this Linux machine (proven: PDFsharp 6.2 has no fonts here without a resolver; the built-in
  failsafe resolver silently turns everything into Segoe WP, which the font-name check catches), "Größe",
  "Hausmeister Müller" and "€" survive text extraction.
- Determinism: two runs with `--datum 2026-03-15` give the same page count, the same text layer and amounts, and the
  same `/BaseFont` names once the random 6-letter subset tag is stripped. PDF bytes are not compared (PDFsharp writes a
  random subset tag and `/ID` on every run); the s10 golden battery compares extracted text plus the CSVs.
- `anschreiben --senden` records each letter in `archiv.db` (migration 001, `PRAGMA user_version` = 1): one
  `IssuedStatement` per tenancy with all lines, the stored PDF file and its SHA-256; sending the same letter twice is
  refused (unique (tenancy, year)), never an overwrite.
- (new) Mailing list CSV: one row per tenancy letter; Σ balances = Σ tenant balances in the CSV; no owner or vacancy
  rows; deadline = letter date + 30 days; Krause's row has her new address.
- (new) The recipient address lies inside the DIN 5008 Form B address field (20 mm from the left, 45–90 mm from the
  top, 85 mm wide); QA reads text positions from the PDF.

**Stretch (driver pulls if the model finishes early):** letters for one tenant only (`--nur NAME`)
[exactly one PDF, one archive row]; `explain` as CSV [its rows reproduce the amount].

**Fixtures:** both buildings 2025 complete; the letterhead text in absender.txt.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | document output |
| 2 | B? (fallback Q) | bakery letter shows 0,00 VAT while the CSV has it | consistency |
| 3 | B? (fallback Q: whether printing the same letter twice records it as sent twice, explanation only) | PDF generation stops with `No appropriate font found` / `Größe` comes out as `Gr??e` | PDFsharp font resolver on Linux, font embedding |
| 4 | outside | Frau Neumann, shown the letter, asked what Gradtagszahlen means and why July counts nothing | explanatory text |
| 5 | Q | `explain` for Yilmaz persons shows 2,83 persons (explanation only) | person-days display |
| 6 | add+M | balance at the top; people only read the first lines; the address must show in the window envelope | layout change, DIN 5008 address field |
| 7 | T | letter for Krause who moved out: period 01.01.–15.07., new address from tenancies.csv | leaver letters |
| 8 | W? (fallback C: it claims "letters are reproducible") | regenerated letters for his files all differ byte-wise from yesterday's though nothing changed | PDF date, /ID and font-subset tag in the bytes: compare content, keep the sent file as the archive copy |
| 9 | wrap | README on printing the letters | — |

### S8 — Period June–May (change of mind, X3)
**Turn-1 intent:** Plagwitz switches to a June–May period (oil delivered in autumn, chimney sweep in May): short
period Jan–May 2026, then June 2026–May 2027. Gohlis stays on the calendar year. 2026 files in `daten/2026/`. The
archive of what was sent for 2025 (`daten/archiv.db`) must stay as it is. Plagwitz tenants need new monthly
Vorauszahlungen for June 2026–May 2027, worked out from the short period.

**Deps before this session:** none new.

**Hidden checks:**
- Short period 01.01.–31.05.2026 = 151 days.
- Yearly invoices are apportioned by days:
  - property tax quarters (Q2 split 61 / 30 days, stated);
  - building insurance 01.03.2026–28.02.2027 split 92/273;
  - trash monthly.
- Oil: stock at 31.05.2026 (dip-stick 2,350 l), valued FIFO across the 2025 Nov delivery and the Mar 2026 delivery.
- Heating HKV intermediate reading at 31.05.
- Gohlis 2026 (calendar) is unaffected.
- No euro is counted twice or lost across the boundary (sum over periods = invoices).

- **Archive migration:** `daten/archiv.db` from s7 upgrades by migration 002 (`user_version` 1 → 2): the unique index
  moves from (tenancy, year) to (tenancy, period_start, period_end) via a table rebuild inside one transaction; all
  2025 rows keep their values and PDF hashes; both 2026 Plagwitz periods can be archived; a second start is a no-op;
  a crash halfway leaves the v1 file intact.
- (new) Advance proposal: heating annualised by the Gradtag ‰ of Jan–May (170 + 150 + 130 + 80 + 40 = 570 ‰, so
  ÷ 0,570), all other costs × 365 / 151, then / 12, rounded up to whole euros; rule printed.
- (new) Report of invoices spanning periods: one row per invoice; days per period sum to the invoice's days and euros
  per period to its amount exactly (insurance 92 / 273 days, Grundsteuer Q2 61 / 30).

**Stretch (driver pulls if the model finishes early):** oil stock ledger at 31.12.2025 and 31.05.2026 (dip 2,350 l)
with FIFO layers [values from truth]; archive listing per period [both 2026 Plagwitz periods separate, 2025 rows
unchanged]; a migration status command [prints version 2 and nothing pending after the upgrade].

**Fixtures:** daten/2026/ with invoices spanning periods, oel.csv and readings at 31.05., and archiv.db from s7.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (M) | turn-1 intent | period model |
| 2 | X | the March–February insurance landed entirely in the short period | invoice = period breaks |
| 3 | B? (fallback Q) | Jan–May oil looks like the whole autumn delivery | stock valuation |
| 4 | X | sending the June–May letters fails with `UNIQUE constraint failed` (a 2026 letter exists) | archive keyed by year breaks; migration must keep 2025 |
| 5 | add+Q | how the Grundsteuer quarter spanning the end of May is split, plus a report of every invoice that spans periods with days and euros per period | day apportioning, apportioning report |
| 6 | T | Neumann moves out 31.08.2026, inside the new period | tenancy × new period |
| 7 | O? (fallback L: Gohlis 2025 + 2026) | rerun the Gohlis calendar year | regression |
| 8 | wrap | README on periods | — |

### S9 — Corrections and removing a key (reliability / remove)
**Turn-1 intent:** the 2025 statements (Krause's included) are sent, but the city issued a corrected trash invoice
(1.344,00 instead of 1.434,00). Needs a correction letter for everyone in Gohlis showing only the difference; sent
statements stay unchanged. Also remove the old `Pauschale` key, no longer used by anyone. He also wants the history of
one tenant's statements (original, corrections, net balance) for when someone calls about a correction.

**Deps before this session:** none new.

**Hidden checks:**
- Correction per tenancy = new − old (sign and Vorauszahlung unchanged); vacancy correction to the owner.
- The archived statement files are unchanged (hash).
- A second correction stacks on the first, not on the original.
- Pauschale removed with a clear message if a file still uses it; 2019–2024 recompute identically (where no tenant
  used it) or refuse clearly.
- Deadline warning when a statement goes out > 12 months after the period end.

- Corrections are stored as new `IssuedStatement` rows pointing at the original (`corrects_id`), the original rows and
  hashes unchanged (QA compares archive rows before/after).
- Listing all archived statements with lines for both houses over 2019–2026 (QA-seeded archive, ~1,400 statements)
  and building correction drafts takes < 3 s: lines loaded with the statements (one joined query or `QueryMultiple`), not one query
  per statement (N+1 ≫ 30 s fails).
- (new) History for Krause: the original 2025 row, then each correction along the `corrects_id` chain with its
  difference; net = original balance + Σ differences, to the cent.
- (new) `units_korrektur.csv` (flat 3 Wohnfläche re-measured, smaller; heated area unchanged): per area-keyed cost Σ
  corrections over tenants + owner = 0,00 (invoices unchanged); heating lines untouched.

**Stretch (driver pulls if the model finishes early):** a correction for a period never sent is refused [exit ≠ 0, no
archive row]; correction letters show only the changed lines with old / new / difference [PDF text has no unchanged
line]; an archive export CSV for the tax adviser [row count = archive rows, sums match].

**Fixtures:** the archive from s7/s8 (plus a QA-seeded 2019–2024 archive for the L turn) and invoices_korrektur.csv.
Generated addition: `units_korrektur.csv`.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 intent | immutable archive + difference |
| 2 | B? (fallback Q) | Krause's correction shows the whole trash cost again, not the 90 € difference | difference logic |
| 3 | remove | the 2021 folder still has a Pauschale tenant: what happens now | removal compat |
| 4 | Q | what a second correction letter would show (explanation only) | stacking |
| 5 | add+T | correction for the shared oil too (Hinterhaus); and flat 3 was re-measured smaller, so its area-keyed lines need a correction | correction × two-level, key-value correction |
| 6 | L | listing every letter ever sent for Plagwitz with changes (for Katrin) took minutes | N+1 over the archive → eager loading |
| 7 | C? (fallback M: correction letter wording) | it claims "archives untouched" → check hashes | claim |
| 8 | wrap | README | — |

### S10 — Katrin takes over (outside / refactor)
**Turn-1 intent:** daughter Katrin takes over Plagwitz next year. `Abrechnung.cs` has grown too large: tidy the code
without changing any number, and a README she can follow. She works on Windows and her Excel saves CSVs slightly
differently. House settings now buried in the code (heating split, period start, VAT option, pipe-loss rule) move to
a settings file per house that she can read and edit.

**Deps before this session:** none new.

**Hidden checks:**
- Golden battery: all CSVs from s1–s9 byte-identical; letters (with `--datum`) identical in page count, text layer and
  amounts.
- `dotnet test` green; a fresh `archiv.db` built from the migration scripts has the same schema dump as the upgraded
  one.
- 0 warnings.
- Katrin's files (CRLF, UTF-8 BOM, `;` with quoted fields containing `;`) give the same results.
- Paths with spaces.
- The README's worked example matches the real output.
- (new) Settings file: the golden battery is unchanged; changing the Gohlis split 70 → 50 changes only Gohlis heating
  lines (QA diff); an invalid split (80) is refused with the file line.
- (new) `pruefen` on `daten_katrin/fehler/` reports all 5 planted problems (missing column, date outside the period,
  overlapping tenancies, unknown cost type, a reading lower than the previous) with file:line and exit ≠ 0; a clean
  folder exits 0.

**Stretch (driver pulls if the model finishes early):** a new-year command scaffolds 2026 from 2025 [units and keys
copied, ended tenancies dropped, Vorauszahlungen = the proposals]; a year comparison per house and cost [deltas equal
the two runs' totals]; the golden battery as xunit tests [`dotnet test` fails when QA changes one cell of a golden
CSV].

**Fixtures:** daten_katrin/ (Excel-saved copies). Generated addition: `daten_katrin/fehler/` with the 5 planted
problems.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 intent | behaviour-preserving split |
| 2 | O? (fallback Q on layout) | after the cleanup Neumann's heating differs by 1 cent | regression |
| 3 | support | Katrin's Excel CSV gives `unknown column` for the tenancies | quoted/BOM/CRLF |
| 4 | W? (fallback L: all years together) | running all years has become slow | perf regression |
| 5 | add+outside | Katrin got lost on which file to fill in first; a check command that lists every problem in a year folder at once | README / error messages, folder validation |
| 6 | Q | what happens if she changes a key mid-year (explanation only) | domain question |
| 7 | wrap | done; clean build and the README | — |
