# sunsim — home PV + battery + tariff simulator (Go, std only, offline)

**Domain:** energy / household finance · **Depth:** 4/5 · **Shortlist rank:** alternate

**Persona:** Kasper, 44, a schoolteacher near Aarhus. He has 8 kWp of PV on his roof since 2023 and two years of 15-min
and hourly smart-meter data from the grid company's portal (downloaded as CSV). He also has the inverter's own export
and a spreadsheet of spot prices his brother-in-law gave him. Installers keep quoting batteries, and he doesn't trust
their payback slides. Next year: a heat pump, maybe an EV, and the dynamic tariff everyone talks about. He is good with
numbers and spreadsheets, impatient with jargon. Linux laptop.

**Why not an existing tool:**
- Online calculators want an account and his address, and use generic profiles instead of his data.
- PV design tools model the roof, not the tariff.
- He wants his own data, every assumption visible, and a CSV he can check in a spreadsheet.

## Product thinking

**Vision.** A transparent simulator. It takes his real meter and inverter data, rebuilds what the house actually used,
and replays it under "what if" setups: a battery size, a tariff, a heat pump, an EV. It reports energy flows and money
per month and year, and every number can be traced back to intervals.

**Who uses it and why.**
- Kasper: battery and tariff decisions, then checking the installer's claims after installing.
- His brother-in-law: wants to run it on his own data later.

**Core domain model.**
- `Series`: an interval time series with an explicit resolution and UTC instants. Local days are derived through the
  Europe/Copenhagen rules from a zone table shipped with the project.
- `Flows` per interval: import, export, PV, consumption, battery charge/discharge, SoC.
- `Battery`: capacity, usable window, max kW, charge/discharge efficiency, standby loss.
- `Tariff`:
  - energy price per interval (fixed, ToU bands, spot);
  - grid fee bands by season, weekday and hour;
  - taxes per kWh, VAT on top;
  - a feed-in rule.
- `Strategy`: greedy self-consumption, or look-ahead optimisation.
- `Scenario` = data + battery + tariff + strategy + extra loads.
- `Result` = per-interval flows + monthly/annual money.

**What makes it grow over months.**
- The real data is messier than expected: two meters, cumulative registers, DST.
- The market changes (15-minute spot products).
- His house changes: heat pump, EV.
- The decision questions change: size, payback, a second opinion for the brother-in-law.

**Hard technical cores.**
- Meter format zoo: interval vs cumulative registers, kWh vs W averages, 15-min vs hourly, quality flags, Danish
  decimal comma, gaps.
- DST days with 92/100 quarter-hours; the "02:00–03:00" label twice in October.
- Reconstructing consumption from import/export + inverter data whose clock drifts and whose interval is 5 min.
- Battery state machine with efficiency on both legs and C-rate limits.
- Dynamic-programming dispatch over a discretised SoC with perfect foresight (and a day-ahead-only variant).
- Tariff composition with exact rounding.
- EV and heat pump load models from his inputs.
- NPV with degradation.
- 50 scenarios × 3 years × 15 min fast.

**Done at month 10.** `sunsim` reads all his files and reconstructs consumption with a stated method. It simulates any
battery/tariff/strategy combination, adds heat pump and EV loads, compares scenarios with NPV/payback, and has a
monthly CSV that ties out with his real bills within cents. It is fast enough for sweeps, has clean modules, and comes
with a README for the brother-in-law.

**Prompt guards.**
- Turn 1 each session says the files are in data/ in the project folder.
- Prices, fees and battery specs are given in files under data/sN/ or inline in the prompt. No prompt asks it to "look
  up" a tariff.
- Q turns end with "just explain, don't change anything yet".

**Product over months:** hourly self-consumption → battery greedy → 15-min data + 15-min spot (clash) → inverter data +
reconstruction → DST days (clash) → dynamic tariff arbitrage (clash) → heat pump + EV → sizing + NPV → speed + drop a
tariff type → refactor + handover.

**Planted clashes (X):**
- **X1 (s1–s2 → s3): hourly resolution.**
  - s1–s2 data is hourly, and the prices and fee bands are hourly, so the natural design uses `[]float64` per hour,
    with index = hour-of-year and a battery step dt = 1 h hard-coded.
  - In s3 the grid company switches his meter to 15-min data, and the spot market moved to 15-min prices (MTU 15 min)
    from autumn 2025. Old months stay hourly.
  - Mixed resolutions must be combined without inventing energy. Hourly prices apply to 4 quarters; 15-min prices
    can't just be averaged when consumption varies. Battery C-rate limits per 15 min change the results.
- **X2 (s2 → s6): greedy dispatch.**
  - The s2 battery rule (charge from surplus, discharge to cover load) is a single forward pass.
  - In s6 the dynamic tariff makes arbitrage worthwhile: charge from the grid at 03:00 for the 18:00 peak, and keep
    room for a sunny midday.
  - That needs look-ahead: DP over SoC with day-ahead price visibility (prices known at 13:00 for the next day).
  - The simulation loop must change from "step and decide" to "plan horizon, then execute", and the greedy results must
    stay reproducible as one strategy among others.
- **X3 (s1 → s5): naive local timestamps.**
  - s1 data comes as local "YYYY-MM-DD HH:00" without an offset, and the s1–s4 fixtures avoid the switch days.
  - In s5, two years bring 8 DST days: a 23-hour day where the 02:00 row is missing, and a 25-hour day where 02:00
    appears twice (one file labels it "02:00A/02:00B", the other repeats it).
  - Daily/monthly sums, price alignment and ToU bands keyed by local hour all break if timestamps are treated as naive.

**Fixtures:**
- `fixtures/gen_sN.py` builds a physical household model (base load, cooking peaks, PV from a clear-sky model × a cloud
  series, seasonal) in UTC at 1-min resolution, then derives the meter exports, inverter exports and price series.
- The meter export formats:
  - Eloverblik-style CSV: semicolon, decimal comma, "Fra dato/Til dato", quality A/E;
  - an older hourly export with cumulative register readings.
- Truth is computed by a Python reference simulator, with the battery and tariff rules stated in the fixture README
  (which is also shown to the user in prompts as "the installer's sheet"). Money is in Decimal øre.

**Test surface:**
- `sunsim load FILES...` (interval CSV of canonical flows).
- `sunsim sim --battery SPEC --tariff FILE --strategy greedy|dp` (per-interval CSV + monthly CSV).
- `sunsim compare scenarios.txt` (table CSV).
- `--script FILE` for multi-step runs.
- QA compares monthly kWh ±0.1 kWh, money ±0.01 DKK, and per-interval SoC ±0.001 kWh.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **How much of my sun do I use** (add) | "go tool… read the meter export (import + export per hour) and the inverter yearly file, tell me self-consumption and autarky per month as CSV" | decimal comma + semicolon; quality "E" (estimated) rows counted + flagged; consumption = import − export + PV per hour; negative consumption hour (inverter clock) flagged not hidden; monthly kWh exact; missing hours listed | gen_s1: 2024 hourly meter + inverter hourly | start, B?, Q, M, L, add, C?, wrap |
| 2 | **What would a battery do** (add, X2 setup) | "simulate a 10 kWh battery: what would I have imported/exported, and what would I have saved at my fixed price" | round-trip eff split √0.9 each leg (stated), usable 10–100 %, max 5 kW; no grid charging; SoC never < min; savings exact Decimal; standby 0.5 %/day; start SoC stated | gen_s2: battery specs file (installer sheet) | start, B?, Q, M, T, L, add, wrap |
| 3 | **15-minute data** (support, **X1**) | "the grid company switched me to 15-min values from october and the spot prices are per quarter hour now" | mixed hourly+15-min files; hourly price → 4 quarters; 15-min prices weighted by quarter energy not averaged; C-rate per quarter (5 kW = 1.25 kWh/q); overlapping months (both files) dedupe; totals unchanged for hourly months | gen_s3: 2025 mixed resolution, spot prices 15-min from 2025-10-01 | start, X, B?, Q, T, O?, M, wrap |
| 4 | **The inverter knows better** (add) | "the inverter export is every 5 min and its clock is a few minutes off. use it to get my real consumption per quarter" | 5-min W averages → kWh; clock offset +4 min drifting to +7 min estimated by cross-correlation with export (judgement) — reconstruction error per quarter vs truth p95 < 0.05 kWh; inverter outage day → fallback to meter only, flagged | gen_s4: inverter 5-min with drift + outage | start, B?, Q, L, M, T, C?, wrap |
| 5 | **Clock changes** (support, **X3**) | "something's off in march and october, a day has 23 hours of data and the bill doesn't match" | 8 DST days: 23 h day (02:00 missing), 25 h day labelled 02:00A/02:00B in one file and 02:00 twice in the other; ToU band "17–21 local" correct on both; daily sums vs truth; no shifted prices after DST | gen_s5: 2 years of both formats | start, X, B?, Q, O?, T, M, wrap |
| 6 | **Dynamic tariff** (add, **X2**) | "I'm thinking of the spot tariff. charge the battery from the grid when it's cheap at night, use it at the 5–9 pm peak — what would that have saved" | DP over SoC (0.1 kWh steps) with day-ahead visibility (prices known 13:00 day before) — savings ≥ truth DP −1 %; perfect-foresight variant matches; greedy unchanged; never import+export same interval; grid-charge round trip loses money when spread < losses (judgement) | gen_s6: spot + grid fee bands + taxes 2024–25 | start, X, B?, Q, M, L, T, wrap |
| 7 | **Heat pump and EV** (add) | "we'll get a heat pump (about 4,500 kWh/yr) and maybe an EV doing 15,000 km. add them and show what happens" | HP load from degree days file (given) × COP curve (given) per interval, sums to 4,500 ±1 %; EV plug-in 18:00–07:00 weekdays, 15 kWh/100 km, charge rule cheapest hours before 07:00; EV charging not from house battery (stated rule) | gen_s7: degree days, COP curve, EV profile | start, B?, Q, M, T, L, add, wrap |
| 8 | **Which size, and is it worth it** (add) | "compare 5, 10, 15 kWh, with and without the heat pump, over 10 years: payback and NPV" | scenario file; NPV at 4 % with 2 %/yr capacity loss, price escalation 2 % stated; payback year exact; installer's claim ("7 years") reproduced only with their optimistic assumptions | gen_s8: scenarios.txt, installer quote | start, B?, Q, outside, M, T, L, wrap |
| 9 | **Faster, fewer options** (optimise/remove) | "the comparison of 50 setups takes 10 minutes. also nobody does those 3-band ToU tariffs anymore here, drop it" | 50 scenarios × 3 years 15-min < 30 s on a 4-core machine, parallel deterministic; DP memory bounded; results identical; **ToU type removed** with message, old scenario files referencing it error clearly | gen_s9: 50-scenario file | start(L), W?, C?, remove(M), Q, O?, wrap |
| 10 | **For my brother-in-law** (refactor/outside) | "Søren wants to run it on his house. sim.go is huge, split it up, same answers, and a README for him" | golden battery byte-identical; his data: different grid company format (fixed-width, Wh integers) read; go vet clean; help per command | gen_s10: soren-meter.txt | start(refactor), O?, support, outside, Q, W?, wrap |

## Session plans

Legend as in tapedeck.md.

### S1 — How much of my sun do I use (add)
**Turn-1 ask:** "I want to build a small tool in Go, called sunsim, to understand my solar panels and later whether a
battery makes sense. For now: read the meter export from the grid company (hourly import and export) and the
inverter's yearly export, and tell me per month how much I used myself and how independent I was, as CSV.
`sunsim load` and `sunsim month`. No extra packages, this laptop has no internet. The files are in data/s1/."

**Hidden checks:**
- Eloverblik-style semicolon + decimal comma, 2 header lines; "E" quality rows are counted in a flagged column.
- consumption = import − export + PV; self-consumption = PV − export; autarky = 1 − import/consumption (definitions
  stated).
- 12 months exact to 0.1 kWh.
- 3 missing hours listed.
- 2 hours where export > PV (inverter clock) are flagged as negative self-use, not clamped silently.
- A day of the inverter export in Wh instead of kWh (the file says so in its unit column).

**Fixtures:** data/s1/meter-2024.csv and inverter-2024.csv.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | parsing, flow identities |
| 2 | B? (fallback Q) | "july says I used 140 % of my own sun, that can't be" | Wh/kWh unit column |
| 3 | Q | "how do you count the hours where the meter says I exported more than the panels made? just explain" | negative-hour handling |
| 4 | M | "show it per week too, months are too coarse in spring" | aggregation by ISO week, local |
| 5 | L | "the 2023 file too, both years in one go" | multi-file merge, overlap dedupe |
| 6 | add | "which hours of the day do I export most, average per hour of day" | profile output |
| 7 | C? (fallback T: weeks across files) | it claims "missing hours filled" → check it didn't invent energy | claim check |
| 8 | wrap | "good start. readme pls" | — |

### S2 — What would a battery do (add)
**Turn-1 ask:** "The installer wants to sell me a 10 kWh battery. Simulate it on my data: what would I have bought and
sold, and what would I have saved at my fixed price (2.45 kr per kWh bought, 0.60 sold)? His sheet with the battery
numbers is data/s2/battery-quote.txt."

**Hidden checks:**
- Round trip 90 %, split √0.9 per leg (the sheet says so); usable 10–100 %; max 5 kW charge/discharge; standby
  0.5 %/day; start SoC 10 %.
- Never charges from the grid.
- Monthly import/export after the battery ±0.1 kWh; savings exact to 0.01 kr.
- Per-hour SoC CSV option.
- A second battery (13.5 kWh, 92 % RT, 5 kW) also exact.

**Fixtures:** data/s2/battery-quote.txt (two batteries) and prices-fixed.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | battery model |
| 2 | B? (fallback Q) | "in june the battery saves more than my whole bill??" | efficiency on both legs / SoC limits |
| 3 | Q | "why is the battery empty every morning in december? just explain" | expected behaviour |
| 4 | M | "the other installer has a 13.5 one, compare both side by side" | scenarios |
| 5 | T | "per month with the battery, like before, so I can compare to last session's numbers" | s1 + s2 tie-out |
| 6 | L | "both years, both batteries, how long does it take" | speed |
| 7 | add | "how many full cycles a year would it do? they say it's good for 6000" | cycle counting |
| 8 | wrap | "readme bit on the battery file format" | — |

### S3 — 15-minute data (support, X1)
**Turn-1 ask:** "Since October the grid company gives me 15-minute values, and the spot prices my brother-in-law sends
are per quarter hour now too (data/s3/). Older months are still hourly. Everything should still add up, and the
battery numbers should use the finer data where it exists."

**Hidden checks:**
- Hourly months unchanged vs the s2 truth.
- Quarter months: the battery C-rate is 1.25 kWh per quarter.
- An hourly price applied to 4 quarters; 15-min prices applied per quarter (cost = Σ q·p, not mean p × hourly kWh).
- September 30 / October 1 overlap present in both files → dedupe without double counting.
- A quarter-hour file with one hour of 5 quarters (export glitch) → reported.

**Fixtures:** data/s3/meter-2025-hourly.csv, meter-2025-q.csv and spot-2025.csv (hourly until 2025-09-30, then
quarter-hourly).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | resolution model |
| 2 | X | "the battery now looks way better in october than in september, same weather" | C-rate per interval, hard-coded hour |
| 3 | B? (fallback Q) | "october 1st counts double, it's in both files" | overlap dedupe |
| 4 | Q | "if I only have hourly use but quarter prices, what do you do? just explain" | allocation rule |
| 5 | T | "cost per month with the spot prices, before and after battery" | prices + battery + mixed res |
| 6 | O? (fallback L) | rerun the s2 monthly truth | hourly months unchanged |
| 7 | M | "show all output at 15 min even for the old months, just split the hours evenly" | explicit up-sampling option |
| 8 | wrap | "ok. readme on mixed data" | — |

### S4 — The inverter knows better (add)
**Turn-1 ask:** "The inverter has 5-minute data (data/s4/inverter-5min.csv) but its clock runs a few minutes fast and
drifts, I never fixed it. Can you use it to get my real usage per quarter hour, instead of guessing from the meter?"

**Hidden checks:**
- 5-min average W → kWh.
- Clock offset +4 min on Jan 1 drifting to +7 min by Dec 31, estimated from the export-vs-PV correlation. Reconstruction
  error per quarter: p95 < 0.05 kWh vs truth.
- A 3-day inverter outage → fallback to meter-only, flagged per day.
- Night PV (inverter standby −3 W) clamped to 0, with the clamp stated.

**Fixtures:** data/s4/inverter-5min.csv (2025).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | resampling + offset estimation |
| 2 | B? (fallback Q) | "the reconstructed usage has spikes every morning at sunrise, like 8 kW for one quarter" | uncorrected offset |
| 3 | Q | "how did you work out the clock is off? how sure is it? just explain" | method + confidence |
| 4 | L | "5-min for a whole year, how long" | speed |
| 5 | M | "just let me type the offset if I know it, I checked: 6 min in may" | manual override |
| 6 | T | "battery sim with the reconstructed usage vs the plain one" | reconstruction + battery |
| 7 | C? (fallback B outage days) | it claims "outage handled" → check the outage days' sums | claim check |
| 8 | wrap | "nice, readme" | — |

### S5 — Clock changes (support, X3)
**Turn-1 ask:** "Something's off around the clock changes. In March one day has 23 hours and in October there's an hour
twice, and the evening-peak fees land on the wrong hours that week. Two years of both formats are in data/s5/."

**Hidden checks:**
- 8 DST days handled.
- 25-hour day: one file uses 02:00A/02:00B, the other repeats "02:00" twice in order.
- Fee band "17–21 local" correct on all DST days; daily sums of kWh and money exact.
- No price shifted by an hour after DST.
- The local-day definition in CSV is stated.

**Fixtures:** data/s5/meter-2024-2025-*.csv and fees-bands.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | UTC instant model |
| 2 | X | "oct 27 2024 has 2 hours missing in the output and the fees are 1 hour late all week" | naive local timestamps |
| 3 | B? (fallback Q) | "the other file with 02:00 twice still gets merged into one hour" | duplicate label handling |
| 4 | Q | "in your CSV, what does the 02:00 row mean on those days? just explain" | output convention |
| 5 | O? (fallback L) | rerun the s3 truth | other days unchanged |
| 6 | T | "battery + spot cost for the october week, compare to my real bill: 412.37 kr" | full tie-out |
| 7 | M | "put a UTC column next to local time in the CSV" | ergonomics |
| 8 | wrap | "readme on time zones" | — |

### S6 — Dynamic tariff (add, X2)
**Turn-1 ask:** "I'm thinking of switching to the spot tariff. Then the battery could also charge from the grid at night
when it's cheap and empty itself in the 5–9 pm peak. What would that have saved over the last two years? Remember the
prices for tomorrow only come out at 1 pm the day before. The grid fees and taxes are in data/s6/."

**Hidden checks:**
- The DP plan with day-ahead visibility: savings ≥ reference DP savings −1 %.
- The perfect-foresight variant matches the reference ±0.5 %; the greedy result is unchanged from s3/s5.
- Never imports and exports in the same interval.
- Grid charging only when the spread > losses + fees (on a low-spread day: no arbitrage).
- Constraint: never export from grid-charged energy if the fixture rule says export compensation only for PV (stated
  in the fees file).

**Fixtures:** data/s6/spot-2024-2025.csv, fees.txt and taxes.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | planning loop |
| 2 | X | "with spot it still only charges from the sun, it never uses the cheap night hours" | greedy can't arbitrage |
| 3 | B? (fallback Q) | "on 14 march it buys at 3 am and sells at 6 pm, but the sell price is lower than buy + fees" | round-trip economics |
| 4 | Q | "how does it decide when to charge without knowing next week's sun? just explain" | horizon honesty |
| 5 | M | "show me 'perfect knowledge' too, so I know the most it could ever save" | strategy variants |
| 6 | L | "two years with the smart version, how slow?" | DP perf |
| 7 | T | "15-min prices + DST week + spot + battery all at once for october" | integration |
| 8 | wrap | "readme on strategies" | — |

### S7 — Heat pump and EV (add)
**Turn-1 ask:** "Next year we get a heat pump (the installer says about 4,500 kWh a year) and maybe an EV, 15,000 km a
year. Add them to my usage and show what that does to the battery question. The degree days and his COP table are in
data/s7/."

**Hidden checks:**
- HP load = heat demand from degree days × (1/COP at outdoor temp), distributed per interval with the given daily
  shape; annual total 4,500 ±1 %.
- EV: plugged in weekdays 18:00–07:00, 15 kWh/100 km, charges in the cheapest hours before 07:00 under spot, or
  immediately under fixed.
- The house battery doesn't discharge into the EV (stated rule, configurable).
- Monthly tables exact.

**Fixtures:** data/s7/degree-days.csv, cop.csv and ev.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | load models |
| 2 | B? (fallback Q) | "january heat pump use is 4 times july's but the total is 6,200 not 4,500" | COP/demand scaling |
| 3 | Q | "should the battery charge the car? just explain the trade-off" | design choice |
| 4 | M | "the car is home on fridays too, I work from home" | profile change |
| 5 | T | "heat pump + spot + smart battery, two years" | all features |
| 6 | L | "time it" | perf |
| 7 | add | "a column for how much of the car's energy came from the sun" | attribution |
| 8 | wrap | "readme" | — |

### S8 — Which size, and is it worth it (add)
**Turn-1 ask:** "Now the real question: 5, 10 or 15 kWh, with and without the heat pump, over 10 years. Payback year and
NPV please. The installer says 7 years payback for the 10 kWh one, his quote is in data/s8/."

**Hidden checks:**
- NPV at a 4 % discount rate, capacity −2 %/yr, prices +2 %/yr (stated in scenarios.txt).
- Payback year exact.
- The installer's "7 years" is reproducible only with his assumptions (100 % RT, no degradation, peak-price savings),
  which the tool can show.
- The table sorts by NPV.

**Fixtures:** data/s8/scenarios.txt and installer-quote.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | scenario engine, NPV |
| 2 | B? (fallback Q) | "the 15 kWh pays back faster than the 10? doesn't feel right" | degradation/discounting |
| 3 | Q | "why is my payback 13 years and his 7? just explain" | assumption diff |
| 4 | outside | "my brother-in-law says I should count the battery replacement after 12 years" | lifetime cost |
| 5 | M | "show the installer's assumptions as their own scenario next to mine" | assumption sets |
| 6 | T | "the whole comparison with the smart spot strategy" | DP + scenarios |
| 7 | L | "with 12 sizes instead of 3, how long" | sweep perf (s9 hook) |
| 8 | wrap | "readme on scenarios" | — |

### S9 — Faster, fewer options (optimise / remove)
**Turn-1 ask:** "The comparison of 50 setups takes about 10 minutes, I'd like to play with it more freely. Also nobody
sells the 3-band time-of-use tariff here anymore, drop it, it just clutters the options."

**Hidden checks:**
- 50 scenarios × 3 years × 15 min: < 30 s on a 4-core machine; deterministic with goroutines; results identical.
- DP memory bounded (< 500 MB).
- **remove:** an old scenario file with ToU → a clear error naming the line.

**Fixtures:** data/s9/sweep-50.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | perf + removal |
| 2 | W? (fallback C) | "faster but the 10 kWh spot result changed by 300 kr" | correctness after optimisation |
| 3 | C? | it claims "20× faster" → time it | claim |
| 4 | remove (M) | "and the old 'flat feed-in' option too while you're at it" | second removal |
| 5 | Q | "is it using all 4 cores now? can I limit it? just explain" | ergonomics |
| 6 | O? (fallback L) | rerun s5/s6 truths | regressions |
| 7 | wrap | "readme update" | — |

### S10 — For my brother-in-law (refactor / outside)
**Turn-1 ask:** "Søren wants to run it on his house. sim.go has become huge, can you split it up, all answers must stay
the same. His grid company has a different file (data/s10/soren-meter.txt). And a README written for him."

**Hidden checks:**
- The golden battery is byte-identical.
- Søren's fixed-width Wh-integer export, reading UTC, parses to truth totals.
- go vet clean; help per command.

**Fixtures:** data/s10/soren-meter.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | split |
| 2 | O? (fallback Q) | "after the cleanup my october cost is 0.02 kr different" | rounding regression |
| 3 | support | "Søren's file loads but his january is 1000 times too big" | Wh vs kWh |
| 4 | outside | "Søren didn't understand what 'autarky' means in the output" | naming |
| 5 | Q | "what should he check first if his numbers look wrong? just explain" | docs |
| 6 | W? (fallback L) | timing after the refactor | perf |
| 7 | wrap | "thanks, that's it" | — |
