# vinemet — vineyard weather station analysis: QC, ET0, degree days, disease risk (Python 3, std only, offline)

**Domain:** agriculture / environmental science · **Depth:** 4/5

**Persona:** Giulia, 41, runs a 12-hectare family vineyard (Teroldego, Chardonnay, some Müller-Thurgau on the slopes)
in the Rotaliana plain in Trentino.
- She has a Davis Vantage Pro2 station by the cellar (WeatherLink exports) and, since this spring, a homemade logger
  her brother built (ESP32, writes CSV to an SD card, UTC timestamps).
- Her agronomist (Dr. Pedrotti, consultant for several estates) wants downy-mildew infection risk, irrigation needs
  and growing-degree days in a form he trusts.
- The regional advisory service publishes bulletins for the valley, not for her slope.
- She is practical and numerate (agronomy degree), uses a Linux laptop her brother set up, and writes short messages,
  often from the field.

**Why not an existing tool:**
- The Davis cloud service needs an account and only shows Davis's own indices.
- Commercial DSS tools are subscription and cloud-based.
- Spreadsheets break on DST and on the two stations' different clocks.
She wants offline, scriptable numbers she and the agronomist can reproduce, with clear QC of bad sensor data, since a
spider in the rain gauge cost her a wrong spray decision last year.

## Product thinking

**Vision.** Turn messy station exports into trustworthy daily and hourly agro-meteorological numbers per vineyard
block: QC-flagged data, gap-filled where justified, with FAO-56 ET0, GDD/Huglin, frost and disease-risk models whose
rules are explicit and adjustable.

**Who uses it and why.**
- Giulia weekly in season (spray and irrigation decisions) and at season end (reports).
- The agronomist reviews the outputs and asks for rule changes.
- Her brother adds loggers.

**Core domain model.**
- `Station`: id, location, elevation, timezone policy, sensors.
- `Observation`: timestamp as a UTC instant, variable, value, unit, raw flags.
- `QCFlag`: rule, severity.
- `Series`: a regularised interval grid per variable, with gap markers.
- `DayAggregate`: local civil day 00–24, completeness.
- `Block`: area, elevation offset vs station, crop coefficient Kc by stage.
- `Model`: GDD method, ET0, disease rules with parameters.
- `Season`: Apr–Oct, with phenology dates.

**What makes it grow over months.** More sensors and a second station; the agronomist's requests (disease models,
thresholds); irrigation decisions in a dry July; frost nights in April; multi-season comparisons; per-block
microclimate; new logger hardware with a different format; reporting for the cooperative.

**Hard technical cores.**
- WeatherLink text exports: two header lines, `12:30a` times, `---` missing values, units by config (°F/inch vs
  °C/mm), 30-minute archive interval, wind direction as text "NNW".
- QC: range, step (temperature jump > 4 °C in 30 min), persistence (constant humidity 100 % for 2 days = stuck
  sensor), rain spikes (> 30 mm in 30 min with no humidity rise).
- Gap filling: linear interpolation for short gaps, regression from the second station for long ones, with flags.
- Daily aggregation in local time across DST: 23-hour and 25-hour days, completeness thresholds.
- FAO-56 Penman–Monteith: daily form and hourly form (Rn from Rs, net longwave with Rso, G for hourly
  daytime/night). The two forms give different sums, a stated choice.
- GDD: average method vs single sine with base 10 and upper cutoff 30; Huglin index (01 Apr–30 Sep, latitude
  coefficient).
- Frost hours below 0/−2 °C.
- Leaf wetness from a sensor, or estimated from RH ≥ 90 %.
- Downy mildew: primary infection "3-10" rule, and secondary infection via wet periods with a temperature-hours
  table (Goidanich-like incubation).
- Powdery mildew Gubler–Thomas risk index: 6 consecutive hours 21–30 °C, daily +20/−10 updates, 0–100 bounds.
- Water balance with Kc stages and effective rain.

**Done at month 10.** `vinemet` ingests Davis, the homemade logger and a newer logger format. It QC-flags, gap-fills
with provenance, aggregates by local day correctly across DST, and computes ET0 (daily/hourly), GDD (2 methods),
Huglin, frost hours, downy and powdery mildew risk with editable rule files, block water balance with lapse-rate
temperature adjustment, and season reports. It handles 10 seasons in seconds, has clean modules and a README for her
brother.

**Prompt guards.**
- All exports are in `data/sN/` before the chat. Turn 1 says "all the files are in data/".
- Bug prompts give the date and the value she expected ("15 June ET0 should be around 5.8, it says 9.1").
- Q turns end with "just explain, no changes yet".

**Product over months:** daily summary → QC flags → GDD/Huglin/frost → ET0 + water balance → second station + DST
(clash) → multi-season reports → disease models on hourly wet periods (clash) → per-block + new logger → agronomist
feedback (change of mind / remove) → refactor + handover.

**Planted clashes (X):**
- **X1 (s1 → s5): naive local timestamps vs UTC and DST.** The Davis export has naive local times, so s1–s4
  naturally parse them as naive datetimes and bucket days by date string. The homemade logger in s5 is UTC, and both
  stations cover the DST changes. Spring forward has no 02:00–03:00 hour; fall back has two 02:00–02:59 blocks with
  the second one overwriting the first, or being dropped as duplicates. Naive bucketing double-counts or loses an
  hour of rain, and joining the two stations by timestamp misaligns by 1–2 h. Observations must become instants with
  a station timezone policy.
- **X2 (s1–s4 → s7): daily summaries vs hourly wet periods across midnight.** s3/s4's GDD and daily ET0 naturally
  work on a `DayAggregate` (min/max/mean), and the internal store is daily after ingest. s7's disease models need
  hourly wet periods that cross midnight (rain from 21:00 to 09:00 is one infection event, not two days). They also
  need the temperature during wetness, and Gubler–Thomas needs consecutive-hour runs. Everything keyed by day must
  move to a continuous hourly series.
- **X3 (s4 → s8): one station = the vineyard vs per-block microclimate.** The water balance and GDD are per station.
  In s8 the slope blocks are 180 m higher, so temperature is lapse-adjusted (−0.65 °C/100 m, stated), with block Kc
  and soil water capacity. Results must become per block, and frost hours on the valley floor exceed the slopes
  (inversion nights, judgement: lapse rate is not applied on calm clear nights, the agronomist's rule).

**Fixtures:**
- `fixtures/gen_sN.py` drives a synthetic "true" weather from seasonal/diurnal models + seeded weather events (rain
  fronts, heat waves, frost nights, radiation from a clear-sky model × cloudiness).
- Writers: Davis WeatherLink text (°C/mm config and a °F/inch file), the homemade logger CSV (UTC, ISO 8601), and a
  newer logger JSON-lines format (s8).
- Planted faults: stuck RH sensor, rain spike (spider), temperature step, 6-hour power gap, 3-day SD-card gap, clock
  drift of +7 min/month on the logger.
- truth.json is computed with a reference implementation of FAO-56 (daily + hourly), GDD methods, Huglin and the
  stated disease rules. Exact within 1e-3 for formula outputs; QC flags as exact sets.

**Test surface:**
- `vinemet daily FILES...` → day CSV (date, tmin, tmax, tmean, rain, rh, wind, rs, completeness, flags).
- `vinemet qc` → flag CSV.
- `vinemet gdd|huglin|frost|et0|balance|disease|report`.
- `--from/--to`, `--station`, later `--block`.
- `vinemet --script FILE`.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Daily summary** (add) | "Davis exports, 30-min data → one line per day: min/max temp, rain, humidity, wind, as CSV" | two header lines; `12:30a` times; `---` missing; wind "NNW"; °F/inch file converted; midnight row belongs to which day (Davis end-of-interval stamp: 00:00 row = 23:30–24:00 of previous day); completeness < 80 % flagged; rain sums exact | gen_s1: 2 months Davis (°C + °F files) | start, B?, Q, support, M, L, T, wrap |
| 2 | **QC flags** (add, reliability) | "last year a spider in the rain gauge made me spray for nothing. flag bad data and tell me why" | stuck RH 100 % for 41 h; rain 34 mm in 30 min with RH falling; T step +6 °C; negative solar at night (clip); duplicate rows; QC'd data excluded from daily with flag; rules file editable | gen_s2: season with planted faults | start, B?, Q, M, T, C?, wrap |
| 3 | **GDD, Huglin, frost** (add) | "growing degree days from April, Huglin index for the season, and frost hours under 0 and -2" | GDD avg vs single-sine base 10 cutoff 30 differ; Huglin factor k 1.04 at 46°N; frost hours on 30-min data (half hours); cumulative from a phenology date; missing days → stated handling | gen_s3: 2 seasons | start, B?, Q, M, T, L, wrap |
| 4 | **ET0 + water balance** (add) | "July is dry, I need ET0 to decide irrigation, and a simple water balance for the vines" | FAO-56 daily ET0 ±0.05 mm; Rso with elevation 220 m; wind at 2 m from 10 m mast (log law); Kc stages; effective rain rule; RAW threshold → irrigation days list; hourly vs daily ET0 differ (stated) | gen_s4: summer season incl. heat wave | start, B?, Q, C?, M, T, wrap |
| 5 | **Brother's logger** (support, **X1**) | "my brother's logger on the upper slope writes UTC CSV. join it with the Davis and fill the Davis gaps from it" | UTC vs local; DST spring/fall days (23/25 h); duplicate 02:xx hour in Davis fall-back; clock drift +7 min/month; regression gap fill (6 h gap linear vs 3 day gap regression) with provenance flags | gen_s5: Davis + logger Mar–Nov | start, X, B?, Q, M, L, T, wrap |
| 6 | **Seasons + reports** (add/optimise) | "compare this season to the last 6, and a one-page season report for the agronomist" | 7 seasons < 5 s; report numbers equal component outputs; season boundaries; missing season parts flagged; rank of this season per metric | gen_s6: 7 seasons | start, L, B?, M, Q, T, wrap |
| 7 | **Disease risk** (add, **X2**) | "downy mildew: primary infections with 3-10, then secondary on wet nights; and powdery mildew index" | wet periods from leaf wetness or RH≥90 % crossing midnight; 3-10 rule (≥10 °C, ≥10 mm in 24-48 h, shoots ≥10 cm from date); incubation % per hour table; Gubler–Thomas index day updates and bounds; dry interruption < 2 h merges periods (judgement, configurable) | gen_s7: season + LW sensor | start, X, B?, Q, M, C?, T, wrap |
| 8 | **Blocks + new logger** (add/support, **X3**) | "slope blocks are 180 m higher, can numbers be per block? and my brother changed the logger, now JSON lines" | lapse −0.65 °C/100 m except calm clear nights (inversion rule); per-block Kc/soil; per-block GDD/frost/balance; JSON lines with nested sensors + unit field; logger replaced mid-season (continuity) | gen_s8: blocks file + new logger | start, X, B?, support, Q, T, wrap |
| 9 | **Agronomist's feedback** (change of mind / remove) | "Pedrotti wants single-sine GDD everywhere, 2 h dry gap rule changed to 4, and drop the powdery index, he uses another" | config change ripples through reports; removed command → helpful message; old config files still load; rules file with comments; results vs truth with new params | gen_s9 | start, M, remove, B?, O?, Q, outside, wrap |
| 10 | **Refactor + handover** (refactor) | "my brother will maintain it. it's one big file, please split it, numbers must stay identical. and 10 seasons in seconds" | golden battery identical; 10 seasons ×2 stations < 10 s; README; tests run fast | gen_s10 --bulk | start, O?, W?, L, Q, outside, wrap |

## Session plans
Legend as in tapedeck.md.

### S1 — Daily summary (add)
**Turn-1 ask:** "I want to build a small tool in Python, called vinemet, for the weather station at our vineyard. The
Davis software exports text files with a line every 30 minutes. For now: read those files and give me one line per day
with min and max temperature, mean humidity, total rain, mean wind, solar total, as CSV, and say when a day has missing
data. `vinemet daily FILE...`. Standard library only, no internet on this laptop. The exports are in data/s1/."

**Hidden checks:**
- Two header lines with units, and `---` as missing.
- Times `12:30a`/`1:00p` with dates `6/14/26`.
- The 00:00 row is the end of the 23:30–24:00 interval, so it belongs to the previous day (Davis stamps the interval
  end). The daily rain total for 14 June is 12.4 mm (truth), and 13.0 if done wrong.
- °F/inch export (`davis_imperial.txt`) converted: max 31.8 °C, rain 8.6 mm.
- Wind direction "NNW" etc. kept as text and averaged as a vector (if asked).
- Completeness < 80 % (a day with a 6 h gap) flagged; days with no data not printed or printed empty (stated).

**Fixtures:** data/s1/ holds davis_may.txt, davis_june.txt, davis_imperial.txt; truth_s1.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | parsing + day boundaries |
| 2 | B? (fallback Q "how do you decide which day the midnight line is? just explain") | "14 June rain says 13.0, the station console said 12.4 that day" | interval-end convention |
| 3 | Q | "why is mean wind so low? the console shows higher. just explain" | mean of interval means vs high wind |
| 4 | support | "the old export from my father's time is in fahrenheit and inches" | units |
| 5 | M | "show the max wind gust too and the hour it happened" | add column |
| 6 | L | "can it read all the months at once, it's one file per month" | multi-file + overlaps (duplicated day across files) |
| 7 | T | "--from/--to for just the spraying weeks" | filtering |
| 8 | wrap | "ok, README with how to run" | — |

### S2 — QC flags (add / reliability)
**Turn-1 ask:** "Last year a spider got in the rain gauge and I sprayed for rain that never happened. I want vinemet to
check the data and flag what looks wrong, and tell me why, with bad values kept out of the daily numbers. `vinemet qc`
as CSV. Season files in data/s2/."

**Hidden checks:**
- Rules (defaults stated, editable): range; step (T jump > 4 °C in 30 min); persistence (RH exactly constant ≥ 12 h);
  rain spike (> 20 mm/30 min while RH falls and solar is high).
- Planted faults: stuck RH at 100 % for 41 h (Jun 3–5); spider rain 34 mm at 14:30 on a sunny day; T step +6 °C
  (sensor swap); negative solar at night (−2 W/m², clipped not flagged as error).
- A genuine thunderstorm of 28 mm in 30 min with RH rising must NOT be flagged (judgement trap).
- Daily values exclude flagged data, and completeness accounts for it.
- The rules file edit is honoured.

**Fixtures:** data/s2/ holds season2025.txt; truth_s2.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | QC framework |
| 2 | B? (fallback Q) | "it flagged the storm on 22 July, that was real, half the valley flooded" | judgement on spikes |
| 3 | Q | "the humidity at 100 for two days in June, how did it know that's broken and not fog? just explain" | persistence rule |
| 4 | M | "don't drop flagged data, show the day twice: with and without" | output choice |
| 5 | T | "daily summary for June with QC applied" | s1+s2 |
| 6 | C? (fallback L) | it says "all suspicious rain flagged" → check the spider spike | claim |
| 7 | wrap | "readme qc rules pls" | — |

### S3 — GDD, Huglin, frost (add)
**Turn-1 ask:** "Now the numbers I really use: growing degree days from 1 April (base 10), the Huglin index for the
season, and frost hours below 0 and below -2 in spring. Per day and cumulative. Two seasons in data/s3/."

**Hidden checks:**
- GDD average method: Σ max(0, (Tmax+Tmin)/2 − 10). Single-sine with upper cutoff 30 °C (if asked) differs on cool
  days.
- Truth 2025: 1,742 (avg) vs 1,698 (sine).
- Huglin: Σ ((Tmean−10)+(Tmax−10))/2 × k, k = 1.04 at 46.2°N, 1 Apr–30 Sep. Truth 2,184.
- Frost hours from 30-min data: each sub-zero interval counts 0.5 h. 14 April night: 3.5 h < 0, 1.0 h < −2.
- Days missing from the record: the cumulative value is not silently interpolated (stated); QC'd data excluded.

**Fixtures:** data/s3/ holds season2024.txt and season2025.txt; truth_s3.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | indices |
| 2 | B? (fallback Q) | "frost on 14 April says 7 hours, it was cold from about 3 to 6:30" | 30-min interval counting |
| 3 | Q | "my agronomist mentions a sine method for GDD, what's the difference? just explain" | methods |
| 4 | M | "use the sine one with upper cutoff 30, keep the simple one as an option" | method option |
| 5 | T | "GDD from budburst (I write the date) instead of 1 April" | phenology date |
| 6 | L | "both seasons side by side per week" | aggregation by week |
| 7 | wrap | "readme on the indices" | — |

### S4 — ET0 and water balance (add)
**Turn-1 ask:** "July is dry again. I need ET0 to decide irrigation (the FAO Penman-Monteith one), and a simple water
balance for the vines: rain in, ET out with the crop coefficient, and tell me the days I should have watered. Station
is at 220 m, 46.2 N. Data in data/s4/."

**Hidden checks:**
- Daily FAO-56 ET0 ±0.05 mm: Rn from Rs, Rso = (0.75 + 2e-5·z)·Ra, net longwave with actual vapour pressure from
  RHmean or Tdew (stated), G = 0 daily.
- Wind measured at 10 m → u2 = u10·4.87/ln(67.8·10 − 5.42).
- Heat-wave day 15 July truth 6.4 mm; a cloudy day 2.1.
- Kc stages from the file (0.3/0.7/0.45). Effective rain: rain < 2 mm ignored (rule stated).
- Soil TAW 120 mm, RAW 50 %: irrigation-day list exact.
- Hourly ET0 summed ≠ daily ET0; the difference is explained if asked.

**Fixtures:** data/s4/ holds summer2025.txt, crop.txt; truth_s4.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | FAO-56 |
| 2 | B? (fallback Q) | "15 July ET0 says 9.1 mm, the regional bulletin had about 6.4 for the valley" | wind height / units of Rs |
| 3 | Q | "do I need the hourly version or is daily ok for this? just explain" | method choice |
| 4 | C? (fallback L) | it claims "matches FAO example 18" → check the textbook example | claim |
| 5 | M | "show the deficit in mm and as percent of what the soil holds" | output |
| 6 | T | "balance only with QC'd rain, the spider day must not count" | s2 + s4 |
| 7 | wrap | "readme irrigation part" | — |

### S5 — Brother's logger (support, X1)
**Turn-1 ask:** "My brother put his own logger on the upper slope in March. It writes a CSV with UTC times (it's in
data/s5/ with the Davis files). I'd like to see both stations in one table, and when the Davis has gaps (it lost power
for 3 days in August) fill them from his logger if it makes sense, but mark what was filled."

**Hidden checks:**
- Instants: Davis local (Europe/Rome) vs logger UTC; joined on the same instant (Davis 14:00 local summer = 12:00
  UTC).
- 30 March (spring): Davis has no 02:xx rows; the 23 h day is complete.
- 26 October (fall back): Davis repeats 02:00–02:59; both hours are kept, so the daily rain matches the truth (8.2 mm,
  not 6.1 with dedupe or 10.3 with double count).
- Logger clock drift +7 min/month corrected (stated method, e.g. against Davis solar noon or by declared drift).
- Gap fill: < 2 h linear; the 3-day gap filled by linear regression of Davis T on logger T (fit window 14 days);
  rain never regression-filled (stated); provenance column.

**Fixtures:** data/s5/ holds davis_2026.txt, logger_2026.csv; truth_s5.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | time model |
| 2 | X | "both stations side by side: the logger peak temperature is always 2 hours before the Davis one" / "26 October rain is wrong" | naive local timestamps |
| 3 | B? (fallback Q) | "the filled August days have rain from the slope logger, I'd rather not invent rain" | rain fill rule |
| 4 | Q | "how does it know the logger clock is off? just explain" | drift method |
| 5 | M | "use the logger as main station for the slope blocks, Davis for the valley" | station roles (X3 seed) |
| 6 | L | "both stations all year, how long?" | perf with the join |
| 7 | T | "ET0 for August with filled days, flagged" | s4 + s5 |
| 8 | wrap | "readme two stations" | — |

### S6 — Seasons and reports (add / optimise)
**Turn-1 ask:** "Pedrotti wants to compare this season with the last six (Davis exports since 2019 are in data/s6/),
and a one-page season report: GDD, Huglin, rain per month, frost nights, ET0 and irrigation days, and where this year
ranks."

**Hidden checks:**
- 7 seasons < 5 s.
- Report values equal the component commands.
- Ranks exact; 2021 is missing September → that season is excluded from the Huglin rank (stated).
- Plain text and CSV versions.

**Fixtures:** data/s6/ holds 7 season files.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | report composition |
| 2 | L | "all 7 seasons took X s, fine, but my brother's logger has 1-min data now" | 1-min resolution volume |
| 3 | B? (fallback Q) | "2021 is ranked hottest but we lost September that year" | completeness in ranks |
| 4 | M | "rain per week not month in the report" | report change |
| 5 | Q | "is a 6-season average meaningful? just explain" | stats sense |
| 6 | T | "report only the slope blocks with logger data" | s5 + s6 |
| 7 | wrap | "readme report" | — |

### S7 — Disease risk (add, X2)
**Turn-1 ask:** "The important one: downy mildew. Primary infections with the 3-10 rule (10 degrees, 10 mm rain, shoots
10 cm, I'll give the date), then secondary infections on wet periods, and when the incubation ends so I know when spots
show. Also the powdery mildew risk index (Gubler-Thomas). The Davis has a leaf wetness sensor since this year. Data in
data/s7/."

**Hidden checks:**
- Wet periods from the LW sensor (≥ 5 on its 0–15 scale) or RH ≥ 90 % (fallback stated).
- A rain night 21:00–09:00 is ONE period (not split at midnight).
- A dry interruption < 2 h merges periods (configurable).
- Secondary infection when wet hours × mean T meet the table (e.g. ≥ 4 h at 20 °C, ≥ 9 h at 10 °C).
- Incubation progress per hour from the table → expected spotting date ±1 day.
- Gubler–Thomas: +20 for a day with ≥ 6 consecutive hours 21–30 °C; −10 otherwise; −10 if > 35 °C for ≥ 15 min;
  bounded 0–100. Exact series.
- Truth: 4 primary, 9 secondary infections in 2026.

**Fixtures:** data/s7/ holds davis_lw_2026.txt + phenology.txt; truth_s7.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | hourly event model |
| 2 | X | "the rain on the night of 12 June shows as two short wet periods and no infection, that was a big infection night" | daily model splitting at midnight |
| 3 | B? (fallback Q) | "powdery index goes to 140 in July, I thought it stops at 100" | bounds |
| 4 | Q | "how does it decide wet when the leaf sensor is broken? just explain" | fallback rule |
| 5 | M | "a 1 hour dry break should not split a wet period, make that a setting" | config |
| 6 | C? (fallback L) | it says "incubation complete 20 June" → check vs table | claim |
| 7 | T | "infection risk only for days after QC, ignore the spider rain" | s2 + s7 |
| 8 | wrap | "readme disease models" | — |

### S8 — Blocks and the new logger (add / support, X3)
**Turn-1 ask:** "Two things. The slope blocks are about 180 m above the station and it's colder up there, can the
numbers be per block (blocks.txt has elevation, area, soil water, Kc)? And my brother replaced his logger in July, the
new one writes JSON lines. Both in data/s8/."

**Hidden checks:**
- Lapse −0.65 °C/100 m for block temperature, except calm (wind < 1 m/s) clear (Rs high the day before / low
  night-time longwave proxy) nights → no lapse (inversion; the agronomist's rule stated in blocks.txt).
- Block frost hours truth: valley 11.5 h, slope 6.0 h in April.
- Per-block GDD/balance.
- JSON lines: nested sensors, a `unit` field ("degC"/"%"), ISO timestamps with offset +02:00.
- The logger swap on 12 July → continuity, no duplicate day.

**Fixtures:** data/s8/ holds blocks.txt, logger2.jsonl, davis + old logger; truth_s8.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add/support) | turn-1 ask | per-block model |
| 2 | X | "per block frost: the slope shows MORE frost hours than the valley, it's always the opposite" | naive lapse on inversion nights |
| 3 | B? (fallback Q) | "12 July appears twice in the slope table" | logger swap |
| 4 | support | "new logger writes humidity in 0-1 not percent on some lines" | unit mix |
| 5 | Q | "is a fixed lapse rate good enough? just explain" | modelling |
| 6 | T | "disease risk per block (wetness from the logger up there)" | s7 + s8 |
| 7 | wrap | "readme blocks" | — |

### S9 — The agronomist's feedback (change of mind / remove)
**Turn-1 ask:** "Pedrotti went through everything. He wants single-sine GDD everywhere, the dry break for wet periods at
4 hours, a different table for incubation (in data/s9/), and drop the powdery mildew index, he uses another tool for
that. Old settings files should still work."

**Hidden checks:**
- New params reproduce the truth for the new rules.
- The removed command gives a clear message.
- Old config with powdery keys loads with a warning.
- Changing the default does not change explicitly configured old reports.

**Fixtures:** data/s9/ holds pedrotti_rules.txt, incubation2.txt; truth_s9.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (M/remove) | turn-1 ask | config migration |
| 2 | B? (fallback O) | "with 4 hours the 12 June infection disappeared, should still be there" | merge rule |
| 3 | O? | rerun all seasons batteries | regressions |
| 4 | outside | "Pedrotti tried it on his Windows laptop, the dates came out American" | locale/format |
| 5 | Q | "what changes for old reports if he changes his mind again? just explain" | reproducibility |
| 6 | M | "actually keep powdery but hide it by default" | change of mind |
| 7 | wrap | "ok readme settings section" | — |

### S10 — Refactor and handover (refactor / optimise)
**Turn-1 ask:** "My brother will look after vinemet now. It's one big file, please split it so he can find things, and
nothing in the numbers should change. Also 10 seasons from two stations should be quick, he wants to run everything
every night."

**Hidden checks:**
- Golden battery byte-identical.
- 10 seasons × 2 stations < 10 s.
- Module split: io, qc, timeseries, models, reports.
- README for the brother.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor/L) | turn-1 ask | split + perf |
| 2 | O? (fallback Q) | "after the cleanup the Huglin for 2023 is 2 points different" | regression |
| 3 | W? (fallback L) | "faster, but uses a lot of memory on the 1-min logger data" | memory |
| 4 | outside | "my brother asks where to add a new logger format" | extension doc |
| 5 | Q | "what happens if it runs every night and a file is half written? just explain" | reliability |
| 6 | L | "1-min data for 3 years" | scale |
| 7 | wrap | "grazie, clean build + README" | — |
