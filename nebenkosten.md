# nebenkosten — annual utility cost statements for small landlords (C# / .NET 8, no NuGet, offline)

**Domain:** property / small business (German tenancy law) · **Depth:** 4/5 · **Shortlist rank:** 3

**Persona:** Herr Wolfgang Becker, 71, retired electrical engineer in Leipzig. He owns two old apartment buildings
(Gohlis, 6 units; Plagwitz, 9 units, one of them a small shop on the ground floor). For twenty years he has done
the yearly *Betriebskostenabrechnung* in a growing Excel workbook that nobody else understands. Last year two tenants
disputed theirs: one moved out in July and was charged a full year of the elevator, the other questioned the heating
split. He is precise and patient but no programmer. He writes German-flavoured English, mixing in the German terms
(Umlageschlüssel, Wohnfläche, HKV, Vorauszahlung) because that is what his invoices say. He works on a Linux laptop his
grandson set up. His invoices, meter readings and tenant list are in the project folder as CSV and text files he
typed or exported.

**Why not an existing tool:** The commercial landlord packages are subscriptions built for property managers with
hundreds of units, are web-based (he refuses to upload tenant data), and hide the arithmetic. He needs every euro to be
traceable on the statement so he can defend it, and he wants the rules (HeizkostenV, BetrKV) applied the way his
Mieterverein lawyer explained them, not a black box.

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
keys.csv) and produces per-tenancy statements (text/PDF + CSV) that reconcile to the cent with the invoices (plus
vacancy and owner shares). It supports HeizkostenV with HKV or heat meters, meter exchanges, a shared plant, the shop's
VAT, non-calendar periods, corrections, and an `explain` command for any line. It has a README Katrin can follow.

**Prompt guards.**
- Turn 1 of each session says the files for this year are in `daten/2025/` in the project folder.
- Every number a bug report needs is pasted inline (unit, line, amount), and fixtures are put in the project before
  the session.
- Q turns end with "just explain, don't change anything yet".
- Payments are just "Vorauszahlungen received" in prompts.

**Product over months:** one building, whole-year tenants → HeizkostenV heating → tenant changes + persons over time
(clash) → meter exchange + estimates → shared boiler for both buildings (clash) → shop with VAT → statement letters +
explain → accounting period Jun–May (clash) → corrections + remove a key → Katrin + refactor + handover.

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

**Fixtures:**
- `fixtures/gen_sN.py` writes the persona's files: units.csv, tenancies.csv, invoices.csv (semicolon, decimal comma,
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

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **One building, one year** (add) | "my Gohlis house, 6 flats, all tenants the whole year 2025… split the invoices by Wohnfläche, persons or flats like my list says, minus the Vorauszahlungen" | area key incl. balcony ¼ rule given in units.csv (heated vs living area columns); persons key; per-unit key (cable TV); garden only for ground-floor units (key with subset); cent rounding so Σ lines + rounding note = invoice; not-allocable costs (repairs, Verwaltung) refused with reason; cp1252 + decimal comma; reconcile exact | gen_s1: Gohlis 2025 (6 units, 14 invoices, 1 repair invoice that is not Betriebskosten) | start, B?, Q, M, add, L, C?, wrap |
| 2 | **Heating per HeizkostenV** (add) | "heating is the big one. the oil and the Wartung split 70 % by the HKV readings, 30 % by area, and hot water from the formula because there's no meter on it" | §9 (2) hot-water heat Q = 2.5 × V × (tw−10) kWh (60 °C, 312 m³); §7 70/30; HKV rating factors per radiator; HKV reading 0 in a flat (allowed, not estimated); total heating cost incl. electricity of the burner, chimney sweep, meter rental; heated area ≠ living area | gen_s2: heizung.csv (oil deliveries + stock), hkv.csv (38 radiators), water meters | start, B?, Q, T, M, L, C?, wrap |
| 3 | **Tenants move** (add, **X1**) | "2025 was busy: Frau Krause moved out 15.07., the flat was empty till 01.09., the Yilmaz family had a baby in March. last year I charged Krause the whole elevator and she was right to complain" | unit-days with inclusive ends (15.07 = 196 days in 2025); vacancy → owner line; persons 2→3 from 12.03.; §9b heating split at change by Gradtagszahlen (table given; July/Aug ≈ 0) for heating, days for hot water; Vorauszahlungen per tenancy and month (partial month of July); leap year file 2024 as regression | gen_s3: Gohlis 2025 with 2 tenant changes, a baby, a Zwischenablesung on 15.07. | start, X, B?, Q, T, M, O?, wrap |
| 4 | **Meter exchange + estimates** (reliability) | "the Stadtwerke changed all the water meters in April, so each flat has an old and a new meter. and flat 4 couldn't be read in December, the reading is estimated" | consumption = old (start→removal) + new (install→end); meter reset/rollover 99999→00012; estimate flagged on statement + ratio method from the prior year's share; when the real reading comes in (s4 T6) → difference only; impossible reading (lower than previous) refused with line | gen_s4: readings.csv with exchanges, rollover, estimate, a typo reading | start, B?, Q, reliability, T, M, C?, wrap |
| 5 | **Shared boiler** (add, **X2**) | "I forgot to say, the boiler in Gohlis also heats the little Hinterhaus I bought last year, 3 flats. there's a heat meter where the pipe goes over" | first split by heat-meter share (incl. pipe-loss rule stated), then HeizkostenV inside each building; hot water also shared (water meter at the Hinterhaus inlet); Hinterhaus tenancy started 01.04. (owner-borne Q1); reconciliation across both buildings to the cent | gen_s5: hinterhaus units/tenancies/HKV, Wärmezähler readings | start, X, B?, Q, T, L, wrap |
| 6 | **The shop and VAT** (add) | "Plagwitz has the bakery on the ground floor. I opted for VAT on that unit, so their share needs 19 % on top, and the residential tenants get gross amounts" | input-VAT share by commercial area; net vs gross invoices (some invoices have 7 %); commercial share of water by sub-meter; bakery uses its own key for trash (Gewerbemüll) excluded from residential; statements in net + VAT for the shop | gen_s6: Plagwitz 9 units, invoices with mixed VAT | start, B?, Q, M, T, C?, wrap |
| 7 | **Letters + explain** (add/outside) | "I need the actual letters to send, with every line traceable, and when a tenant calls I want to show how her number came about" | letter text/PDF per tenancy: periods, keys, totals, Vorauszahlungen, balance, payment deadline (30 days), §556 note; `explain` shows numerator/denominator/days for any line; umlauts; two-page layout; amounts identical to CSV | gen_s7: both buildings 2025 complete | start, B?, outside, Q, M, T, wrap |
| 8 | **Period Jun–May** (change, **X3**) | "for Plagwitz I'm switching to June–May from now on, the oil comes in autumn and that fits better. the transition period is Jan–May 2026" | short transition period (151 days); yearly invoices apportioned by days; property tax quarters; oil: Anfangsbestand + deliveries − Endbestand at FIFO prices; insurance Mar–Feb split; Gohlis still calendar year (two regimes side by side) | gen_s8: Plagwitz 2026 short period + 2026/27 | start, X, B?, Q, T, O?, wrap |
| 9 | **Corrections + remove** (reliability/remove) | "Krause's statement from last year had the wrong trash amount, the city sent a corrected invoice. I need a correction letter with only the difference. also drop the 'Pauschale' key, nobody has that anymore" | correction = new − old per line, balance difference only; original statement preserved (immutable archive); removing the key: old years still recompute identically; deadline check (12 months) warning | gen_s9: corrected invoice, archived 2025 statements | start, B?, Q, remove, T, C?, wrap |
| 10 | **Katrin + refactor** (outside/refactor) | "my daughter Katrin takes over Plagwitz next year. Abrechnung.cs is enormous, can you tidy it without changing any numbers, and write her a README" | golden battery byte-identical (all CSVs s1–s9); warnings clean; README example = real output; Windows paths (Katrin on Windows) + CRLF input | gen_s10: Katrin's CRLF/Excel copies | start(refactor), O?, W?, outside, support, Q, wrap |

## Session plans

Turn-type legend as in tapedeck.md. `B?`/`C?`/`O?`/`W?` are planted traps; use the fallback in brackets if they don't
fire.

### S1 — One building, one year (add)
**Turn-1 ask:** "I want to build a small program in C#, called nebenkosten, to do the yearly Betriebskostenabrechnung
for my two houses in Leipzig, Excel has become a mess. For now: the Gohlis house, 6 flats, all tenants stayed the whole
of 2025. Read my invoices, units and keys, split each cost by its key (Wohnfläche, persons, flats), subtract the
Vorauszahlungen and give me the balance per flat. I also want `nebenkosten abrechnen daten/2025 --csv out.csv` with
one line per flat and cost so I can check every number. No extra packages, no internet here. My files are in
daten/2025/."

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
- Truth: 6 balances, e.g. flat 3 Nachzahlung 187,46.

**Fixtures:** daten/2025/ holds units.csv, tenancies.csv, invoices.csv (14 lines), keys.csv (cost type → key) and
vorauszahlungen.csv.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | model, keys, reconciliation |
| 2 | B? (fallback Q on rounding) | "garden for flat 2 is way too high, they don't even have a garden, its only the 3 downstairs" | key subsets |
| 3 | Q | "if I add up all the flats for the Grundsteuer I get 2 cents less than the invoice. where did they go? just explain" | rounding owner line |
| 4 | M | "actually I'd like the repairs listed at the bottom so tenants see I didn't charge them" | not-allocable section |
| 5 | add | "the cable TV: Herr Lange has no cable, he shouldn't pay" | per-unit key with exclusion |
| 6 | L | "ran it on my 2019–2024 folders too, they're in daten/alt/. do they still add up?" | 6 years, older file quirks (UTF-8 BOM, missing key column) |
| 7 | C? (fallback T: CSV vs balance) | it claims "reconciles to the cent" → check Plagwitz-free Gohlis sum | claim check |
| 8 | wrap | "good for today. make it build clean and put a short README" | — |

### S2 — Heating per HeizkostenV (add)
**Turn-1 ask:** "The heating is the big part and where tenants argue. In Gohlis the oil, burner electricity, Wartung,
chimney sweep and HKV rental are heating costs. 70 % goes by the HKV readings, 30 % by heated area. Hot water has no
heat meter, so the share comes from the formula with 60 degrees and the cold water amount. Files are in daten/2025/,
heizung.csv and hkv.csv."

**Hidden checks:**
- Fuel cost = Anfangsbestand 1,200 l @ 1,02 + deliveries − Endbestand 900 l valued FIFO (stated).
- §9 (2): Q = 2.5 · 312 m³ · (60 − 10) = 39,000 kWh against the 11,000 l oil × 10 kWh/l = 110,000 kWh, so the hot-water
  share is 35.45 %. Hot water itself splits 70/30 by water consumption and area.
- HKV units × rating factor (Bewertungsfaktor 0.85–1.6).
- A flat with HKV total 0 gets base cost only (no estimate).
- Heated area excludes the stairwell storage room.
- Reconciliation: Σ = total heating cost.

**Fixtures:** heizung.csv, hkv.csv (38 radiators, factors), wasser.csv.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | HeizkostenV pipeline |
| 2 | B? (fallback Q) | "heating for flat 5 is 30 € more than my Excel, hot water share looks too big" | §9 formula / oil stock |
| 3 | Q | "why does flat 6 pay heating although the HKV all show 0? just explain" | base share |
| 4 | T | "and the cold water: by meters, sewage the same amount" | water + sewage linked keys |
| 5 | M | "Mieterverein says 50/50 is fairer for this old house since it's badly insulated, can I choose per house?" | configurable split, §7(1) bounds 50–70 |
| 6 | L | "radiator factors from the old list, daten/hkv_alt.csv, 2022 had different ones" | multi-year factors |
| 7 | C? (fallback B on stock valuation) | it says "oil valued FIFO" → check with 2 deliveries at different prices | claim |
| 8 | wrap | "thanks. readme part about heating" | — |

### S3 — Tenants move (add, X1)
**Turn-1 ask:** "2025 had changes. Frau Krause (flat 2) moved out on 15 July, the flat was empty until 1 September,
then the Neumanns moved in, 2 persons. The Yilmaz family had a baby on 12 March, so 3 persons from then. Last year I
charged a leaver the full year of the elevator and she was right to complain. Each tenant should only pay for their
days, and empty days are mine. Updated files are in daten/2025/."

**Hidden checks:**
- Days: Krause 01.01–15.07 = 196, vacancy 16.07–31.08 = 47, Neumann 01.09–31.12 = 122. The sum is 365.
- Persons key: denominator = Σ person-days (not persons at year end).
- Heating at a tenant change, §9b:
  - heating part by Gradtagszahlen (monthly table in the file; July/August weight 0), so Krause bears ~ 79 % of flat
    2's heating for half a year;
  - hot water by days;
  - the Zwischenablesung on 15.07. used for the HKV split.
- Vorauszahlungen: Krause paid Jan–Jul (July full month, 150 €), Neumann Sep–Dec.
- Owner line = vacancy costs + rounding.
- Regression: the s1/s2 whole-year files give identical results.

**Fixtures:** daten/2025/tenancies.csv v2, personen.csv, zwischenablesung.csv, gradtage.csv.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | time model |
| 2 | X | "Krause's elevator is still the full year share, and flat 2 doesn't appear as empty anywhere" | annual keys break |
| 3 | B? (fallback Q) | "Yilmaz pays for 3 persons all year? the baby came in March" | person-days |
| 4 | Q | "why does Krause pay 79 % of the heating when she only lived there half a year? just explain" | Gradtage |
| 5 | T | "Neumann: heating, water and the new persons key together, can you show me how his number is made" | combined keys |
| 6 | M | "I'd rather show the vacancy as its own line on my owner summary, not hidden in rounding" | owner report |
| 7 | O? (fallback L: 2024 leap-year file) | rerun s1/s2 | regressions |
| 8 | wrap | "ok good. readme bit on moving in/out" | — |

### S4 — Meter exchange and estimated readings (reliability)
**Turn-1 ask:** "The Stadtwerke changed all water meters on 8 April, so each flat has an old meter until that day and a
new one after. Flat 4 couldn't be read in December, the reading is estimated by the Ablesedienst. Can it handle both
and mark estimated values on the statement?"

**Hidden checks:**
- Consumption = (old removal − old start) + (new end − new install).
- One old meter rolled over 99999 → 00012 (5 digits).
- The estimate is flagged on the statement; it uses the prior-year share method (stated).
- A typo reading (new 154 lower than previous 451) is refused with its file line, not silently negative.
- A meter installed with a start value of 3.2 (not 0).
- Later, at T6, the real reading arrives: a difference-only result.

**Fixtures:** readings.csv v3, ablesung_nachtrag.csv.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 ask | meter model |
| 2 | B? (fallback Q) | "flat 1 used minus 99 thousand litres? the old meter went round I think" | rollover |
| 3 | Q | "how did it estimate flat 4? the Ablesedienst used last year's share, is that the same? just explain" | estimate method |
| 4 | reliability | "I typed one reading wrong (451 instead of 154) and it still printed a statement" | refuse with line |
| 5 | T | "meter exchange in flat 2 happened while Krause still lived there, does that matter" | exchange × tenancy split |
| 6 | add | "flat 4's real reading came now: 87,4. what changes?" | re-run, difference |
| 7 | M | "show estimated values with a * instead of the word, the letter gets too wide" | output |
| 8 | wrap | "fine, readme" | — |

### S5 — Shared boiler (add, X2)
**Turn-1 ask:** "I forgot something important. The Gohlis boiler also heats the small Hinterhaus I bought last year (3
flats, tenants since 1 April). There's a heat meter where the pipe goes over, and a water meter for their hot water.
The oil bill has to be split between the two houses first, then each house as usual. Files in daten/2025/hinterhaus/."

**Hidden checks:**
- Building split by the heat meter: Hinterhaus 18,400 kWh of 110,000. Pipe losses go by the stated rule (to the main
  house).
- Hot water split by the inlet meter.
- Each building's HeizkostenV run is independent: the Hinterhaus uses 70/30 like the main house unless it is set
  otherwise.
- Hinterhaus Q1 (empty) is owner-borne.
- Reconciliation: Σ both buildings + owner = oil invoice exactly.
- Gohlis tenants' values change by exactly the moved amount (no other drift).

**Fixtures:** hinterhaus/{units,tenancies,hkv}.csv, waermezaehler.csv.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | two-level allocation |
| 2 | X | "the Hinterhaus flats got split together with the Gohlis flats as if one house, now flat 1 Gohlis pays the Hinterhaus radiators" | single-pool model breaks |
| 3 | B? (fallback Q) | "oil for both houses together is 4 € more than the invoice" | reconciliation |
| 4 | Q | "who pays for the heat lost in the pipe across the yard? just explain what it does now" | loss rule |
| 5 | T | "Hinterhaus was empty Jan–Mar, that heating is mine right?" | vacancy + building split |
| 6 | L | "do it for 2024 too, the Hinterhaus didn't exist then for me — should just ignore it" | period-dependent membership |
| 7 | wrap | "good. readme: houses that share a boiler" | — |

### S6 — The shop and VAT (add)
**Turn-1 ask:** "Now Plagwitz. Ground floor is Bäckerei Sommer, a commercial tenant. I opted for VAT on that unit, so
their statement is net plus 19 %. Residential tenants get the gross amounts as before. Their trash is separate
(Gewerbemüll, only theirs). Files in daten/2025/plagwitz/."

**Hidden checks:**
- Invoices with 19 %, 7 % (water) and 0 % (property tax): the shop share is net, then VAT on top per rate (19 % on
  services, stated per §9 UStG option; water 7 %).
- Residential shares gross.
- Gewerbemüll to the shop only; residential trash excludes the shop's area.
- The shop's water from its sub-meter; the residential share = main − shop.
- The bakery's high hot-water use.
- Owner summary shows recoverable input VAT.

**Fixtures:** plagwitz/ with 9 units, invoices with VAT columns, a sub-meter.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | VAT model |
| 2 | B? (fallback Q) | "the bakery got 19 % on the Grundsteuer too, there's no VAT on that" | per-rate VAT |
| 3 | Q | "why do my flats pay gross but the bakery net? just explain so I can tell the tax adviser" | explanation |
| 4 | M | "actually the trash: the bakery also uses the normal bins a bit, give them 10 % of normal trash too" | mixed key |
| 5 | T | "the bakery moved in on 01.05. — does the VAT still work with the days" | VAT × time split |
| 6 | C? (fallback L: both houses together) | it claims "input VAT 412,18" → check | claim |
| 7 | wrap | "thanks, readme" | — |

### S7 — Letters and explain (add / outside)
**Turn-1 ask:** "I need the actual letters now, one per tenant, with the period, every cost, the key, their share, the
Vorauszahlungen and what they owe or get back, and a payment deadline. And when Frau Neumann calls, I'd like
`nebenkosten explain Neumann Heizung` to show me how her number came about."

**Hidden checks:**
- Letter amounts are identical to the CSV.
- Period and days shown; payment deadline = letter date + 30 days.
- Umlauts correct (PDF WinAnsi or UTF-8 text, stated).
- Multi-page when > 20 lines.
- `explain` gives numerator / denominator / days / factors, and the arithmetic reproduces the amount.
- Owner and vacancy lines are never on tenant letters.

**Fixtures:** both buildings 2025 complete; the letterhead text in absender.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | document output |
| 2 | B? (fallback Q) | "the letter for the bakery says 0,00 VAT but the csv has it" | consistency |
| 3 | outside | "showed Frau Neumann the letter, she asked what 'Gradtagszahlen' means and why July counts nothing" | explanatory text |
| 4 | Q | "explain for Yilmaz persons gives 2,83 persons? just explain" | person-days display |
| 5 | M | "put the balance at the top, people only read the first lines" | layout change |
| 6 | T | "letter for Krause who moved out — period 01.01.–15.07. and her new address from tenancies.csv" | leaver letters |
| 7 | wrap | "good, readme how to print them" | — |

### S8 — Period June–May (change of mind, X3)
**Turn-1 ask:** "For Plagwitz I want to switch to June–May. The oil is delivered in autumn and the chimney sweep
comes in May, it fits better. So there's a short period Jan–May 2026, then June 2026–May 2027. Gohlis stays calendar
year. Files for 2026 are in daten/2026/."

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

**Fixtures:** daten/2026/ with invoices spanning periods, oel.csv and readings at 31.05.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (M) | turn-1 ask | period model |
| 2 | X | "the insurance for March to February was all put into the short period" | invoice = period breaks |
| 3 | B? (fallback Q) | "oil for Jan–May looks like the whole autumn delivery" | stock valuation |
| 4 | Q | "how do you split the Grundsteuer quarter that goes over the end of May? just explain" | day apportioning |
| 5 | T | "Neumann moves out 31.08.2026, that's in the new period, does that work" | tenancy × new period |
| 6 | O? (fallback L: Gohlis 2025 + 2026) | rerun the Gohlis calendar year | regression |
| 7 | wrap | "ok. readme on periods" | — |

### S9 — Corrections and removing a key (reliability / remove)
**Turn-1 ask:** "Krause's 2025 statement is already sent, but the city sent a corrected trash invoice (1.344,00 instead
of 1.434,00). I need a correction letter for everyone in Gohlis with only the difference. The sent statements must stay
as they were. And the old 'Pauschale' key, nobody has that anymore, please drop it."

**Hidden checks:**
- Correction per tenancy = new − old (sign and Vorauszahlung unchanged); vacancy correction to the owner.
- The archived statement files are unchanged (hash).
- A second correction stacks on the first, not on the original.
- Pauschale removed with a clear message if a file still uses it; 2019–2024 recompute identically (where no tenant
  used it) or refuse clearly.
- Deadline warning when a statement goes out > 12 months after the period end.

**Fixtures:** the archive from s7 and invoices_korrektur.csv.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 ask | immutable archive + difference |
| 2 | B? (fallback Q) | "Krause's correction shows the whole trash again, not the 90 € difference" | difference logic |
| 3 | remove | "the 2021 folder still has a Pauschale tenant. what happens now?" | removal compat |
| 4 | Q | "if I correct twice, what does the second letter show? just explain" | stacking |
| 5 | T | "correction for the shared oil too — Hinterhaus" | correction × two-level |
| 6 | C? (fallback M: correction letter wording) | it claims "archives untouched" → check hashes | claim |
| 7 | wrap | "good, readme" | — |

### S10 — Katrin takes over (outside / refactor)
**Turn-1 ask:** "My daughter Katrin takes over Plagwitz next year. Abrechnung.cs is enormous. Can you tidy the code
without changing any number, and write a README she can follow? She works on Windows and her Excel saves CSVs a bit
differently."

**Hidden checks:**
- Golden battery: all CSVs and letters from s1–s9 byte-identical.
- 0 warnings.
- Katrin's files (CRLF, UTF-8 BOM, `;` with quoted fields containing `;`) give the same results.
- Paths with spaces.
- The README's worked example matches the real output.

**Fixtures:** daten_katrin/ (Excel-saved copies).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | behaviour-preserving split |
| 2 | O? (fallback Q on layout) | "after the cleanup Neumann's heating is 1 cent different" | regression |
| 3 | support | "Katrin's csv from her Excel gives 'unknown column' for the tenancies" | quoted/BOM/CRLF |
| 4 | W? (fallback L: all years together) | "it got slow, all years take ages now" | perf regression |
| 5 | outside | "Katrin asked which file she has to fill in first, she got lost" | README / error messages |
| 6 | Q | "if she changes a key in the middle of a year, what happens? just explain" | domain question |
| 7 | wrap | "thank you, that's it. clean build and the README" | — |
