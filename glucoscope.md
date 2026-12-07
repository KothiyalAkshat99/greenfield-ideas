# glucoscope — CGM and pump data reports for a family (TypeScript on Node ≥ 22.6, no npm, offline)

**Domain:** health (reporting only) · **Depth:** 4/5 · **Toolchain:** Needs
Node ≥ 22.6 for built-in type stripping (no npm, no tsc). Node's built-in `zlib` and full-ICU `Intl` are used.
**Scope rule:** reports and statistics only. The tool never suggests insulin doses or treatment; prompts must never ask
for that (the persona asks "show", "how often", "what does the report say").

**Persona:** Daniel, 43, a secondary-school maths teacher in Ghent. His son Lars (9) has had type 1 diabetes for three
years: a FreeStyle Libre sensor (later a Dexcom), an insulin pump, and a shared-care arrangement with Lars's mum. Every
three months the paediatric diabetes team looks at an AGP report; Daniel wants to see the same picture himself, plus
school days vs weekends and night lows, without uploading his child's data to yet another cloud. He is numerate,
careful, and wants to know exactly how each number is computed.

**Why not an existing tool:** the manufacturers' portals are cloud accounts tied to one device brand; when Lars switched
brands and pumps, the history split across portals. Open tools need a server or a phone app. Daniel wants one offline
report across all exports, with documented formulas.

## Product thinking

**Vision.** Drop all exports (sensor, pump, fingersticks, notes) into a folder and get consistent, documented reports:
time in ranges, GMI, variability, AGP, overnight lows, school vs weekend, with every number traceable.

**Who uses it and why.** Daniel weekly; Lars's mum (Windows laptop) from month 10; the diabetes team receives a PDF-ish
report each quarter (reads, never runs it).

**Core domain model.**
- `Reading`: instant (UTC), mg/dL value, source (device, serial, record type: historic/scan/strip), flags (warm-up,
  compression-suspect, calibration).
- `SensorSession`: device serial, start/end, warm-up window.
- `Stream`: the de-duplicated, time-ordered CGM series used for statistics (one value per slot).
- `InsulinEvent` / `CarbEvent`: pump records (bolus, basal changes), food entries — displayed and summed, never
  advised on.
- `Period` and `DayClass` (school day, weekend, holiday from a calendar file).
- `Report`: metrics with stated definitions and data sufficiency.

**What makes it grow over months.** Sensor and pump changes (new formats), a holiday abroad and DST, a second sensor
overlapping, the team asking for tighter ranges, a night-time pattern that worries Daniel, handing it to Lars's mum.

**Hard technical cores.**
- Export parsing: LibreView-style CSVs with preamble lines, record types, locale date formats (MM-DD vs DD-MM),
  mg/dL vs mmol/L, Dexcom-style exports with event rows.
- Time: device local timestamps without zone, DST duplicates and gaps, device time changes (record type 6),
  travel offsets.
- Statistics by time, not by reading count: 5- vs 15-minute cadence, gaps, scans vs historic readings.
- Consensus metrics: TIR 70–180, TBR <70 / <54, TAR >180 / >250, GMI = 3.31 + 0.02392 × mean (mg/dL), CV, data
  sufficiency (≥ 70 % of 14 days).
- AGP: per-time-of-day percentiles (5/25/50/75/95) with a stated binning/smoothing method; SVG rendering.
- Hypo/hyper episodes per consensus definitions (≥ 15 min below threshold, ends after ≥ 15 min above).
- Overlapping sensor sessions, warm-up, compression lows (rapid night drop and recovery) as a flagged judgement.
- Insulin-on-board curve display (exponential activity model with parameters the user states) — display only.

**Done at month 10.** `glucoscope` reads Libre, Dexcom, pump and fingerstick exports across brand switches, produces
documented TIR/GMI/CV/AGP/episode reports by period and day class, handles DST, travel and overlapping sensors, flags
likely compression lows, renders SVG charts, and is split into modules with a README for Lars's mum.

**Prompt guards.**
- All files under `exports/sN/` before the chat; prompts quote one reading line or one number from the report.
- Q turns end with "just explain, don't change anything yet".
- No prompt asks about doses, corrections or what to do; only what the data shows.

**Product over months:** time in range → AGP → pump and meals on the timeline → Dexcom switch and units → DST and travel
(clash) → school vs weekend and night lows → overlapping sensors and fingersticks (clash) → compression lows → report for
the team, tighter ranges, remove a chart → tidy-up and handover.

**Planted clashes (X):**
- **X1 (s1 → s5): local wall-clock keys vs real instants.** s1–s4 exports cover months without a DST change and no
  travel, so readings keyed by the device's local timestamp string (or parsed as local "naive" time) sort and bucket
  fine. In s5 the export spans 2027-10-31 (Belgian fall-back: 02:00–03:00 happens twice, 4 historic readings share
  timestamps), 2027-03-28 (spring forward, an hour missing — not a sensor gap), and a holiday in Lisbon where Daniel
  changed the reader's time (record type 6 "time changed" rows; readings jump −1 h). Keyed-by-local-time designs
  overwrite duplicates, report a fake 1 h gap, and put Lisbon nights in the wrong AGP bins.
- **X2 (s1 → s7): one sensor stream vs overlapping sources.** s1–s6 have one sensor at a time, so "all readings in time
  order" is the stream and TIR = share of readings. In s7 a new sensor runs during the old one's last day (two serials
  overlapping 22 h), the Libre scans (record type 1) duplicate historic readings, and fingerstick strip values appear.
  Counting everything double-counts the overlap and skews TIR/CV; the model needs per-session streams, a merge rule and
  time-weighted statistics.

**Fixtures:** `fixtures/gen_sN.py` simulates a child's glucose curve (meals, school PE, night patterns, planted lows),
samples it per device (15-min historic, scans, 5-min Dexcom, noise, warm-up gaps), writes exports in the real-looking
formats (preamble, record types, locale dates, units), plus pump CSVs and a school calendar. A Python reference computes
truth: per-period metrics, AGP percentiles with the stated method, episodes, merges. Tolerances: metrics ±0.1 %, means
±0.5 mg/dL, percentiles ±2 mg/dL.

**Test surface:** `glucoscope summary --from --to [--by week|month|dayclass] --csv`, `glucoscope agp --from --to
--csv|--svg FILE`, `glucoscope episodes --low 70 --csv`, `glucoscope timeline DATE --svg`, `glucoscope import DIR`,
`glucoscope --script FILE`.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Time in range** (add) | "read the libreview export, time in range, below, above, GMI, CV per week and month, csv" | preamble lines; record types 0/1/4/5/6; historic only for stats (scans not double counted); MM-DD-YYYY vs DD-MM-YYYY locale; TIR by time vs count stated; GMI formula; CV; data sufficiency % | gen_s1: 90 days Libre (Belgian locale) | start, B?, Q, M, L, T, support, wrap |
| 2 | **The AGP picture** (add) | "the team shows us that percentile chart, I want the same, svg" | per-15-min-of-day bins over 14 days; 5/25/50/75/95 with stated method; smoothing stated; days with < 70 % data; SVG renders | gen_s2: 14 + 90 days | start, B?, Q, M, T, L, wrap |
| 3 | **Pump and meals** (add) | "add the pump export: boluses, basal, carbs on the day view; and how much insulin per day" | pump CSV (bolus normal/extended, temp basal, suspends); daily totals (basal integral + bolus) exact; carbs per day; IOB curve display with stated params; timestamps aligned with CGM | gen_s3: pump 60 days | start, B?, Q, M, T, C?, wrap |
| 4 | **New sensor brand** (support) | "Lars switched to a Dexcom, different export, and it's in mmol for some reason" | Dexcom-style CSV (event rows, 5-min EGV, "Low"/"High" strings = 40/400 caps); mmol/L → mg/dL ×18.016 (stated); combining Libre history + Dexcom with no overlap; 5 vs 15 min time weighting | gen_s4: Dexcom 60 days mmol | start, B?, Q, M, T, L, wrap |
| 5 | **Clocks and holidays** (support, **X1**) | "since the clock change and our week in Lisbon the night chart looks weird, and there's a gap that wasn't a gap" | fall-back duplicate hour kept (8 readings, not 4); spring-forward not a gap; record type 6 time changes; Lisbon week bins by local time at the location (stated) vs home time option; metrics exact | gen_s5: Sep–Nov + Mar exports | start, X, B?, Q, M, T, O?, wrap |
| 6 | **School days and nights** (add) | "compare school days and weekends, and show me every night low, how long and how deep" | school calendar file (Flemish holidays); day class per local date; episodes <70 ≥15 min, end after ≥15 min ≥70; <54 level-2; night 00:00–06:00 by start time; episode durations exact | gen_s6: 120 days + calendar | start, B?, Q, M, T, L, wrap |
| 7 | **Two sensors at once** (add, **X2**) | "new sensor started while the old one was still going, and there are fingerprick values now. the numbers jumped" | 22 h overlap by serial; merge rule (newer sensor after warm-up, stated); scans vs historic dedupe; strip values shown but excluded from CGM stats; warm-up hour excluded; TIR = truth | gen_s7: overlap + strips | start, X, B?, Q, M, T, O?, wrap |
| 8 | **Was that a real low?** (add, judgement) | "some night lows, he's lying on the sensor arm I think. can it tell those apart?" | compression suspect: drop > 2 mg/dL/min to <70 and recovery within 30 min without carbs; 6 planted compression vs 5 real lows (one real one recovers fast after juice = carbs logged); report both counts | gen_s8: 60 nights | start, B?, Q, M, T, C?, wrap |
| 9 | **Report for the team** (add/remove) | "the clinic wants tighter ranges too (70–140), a one-page report, and drop the weekly chart nobody reads" | TITR 70–140 alongside TIR; report layout (SVG/HTML file) sections; removal + old config compat; per-quarter period | gen_s9: 1 year | start, B?, M, remove, Q, T, wrap |
| 10 | **Tidy up for Lars's mum** (refactor/outside) | "she'll run it on her windows laptop. main.ts is huge, split it, nothing should change. README for her" | golden battery identical; 3 years of data < 5 s; Windows paths/CRLF exports; README | gen_s10: 3 years + golden | start(refactor), O?, W?, support, outside, L, wrap |

## Session plans

Turn-type legend: B bug · L limit · Q design question · M change of mind · O old thing broke · T two
features together · C claim wrong · W fix made worse · X clash. Product moves: add / remove / refactor / optimise /
support / reliability / outside. `B?`, `C?`, `O?`, `W?` are expected traps that must really happen; fallbacks in
brackets. Sessions run 7–10 turns.

### S1 — Time in range (add)
**Turn-1 ask:** "I want to build my own small tool in TypeScript, called glucoscope, run with plain node, no npm, this
machine has no internet. My son has type 1 and wears a Libre sensor. For now: read the LibreView export, and give me
time in range (70–180), below 70 and below 54, above 180 and above 250, the GMI and the variability, per week and per
month, as CSV. `glucoscope summary` from scripts. Exports are in exports/s1/."

**Hidden checks:**
- Preamble line "Glucose Data,Generated on,…,Generated by" before the header.
- Record types: 0 historic (15-min), 1 scan, 4 insulin, 5 food, 6 time change; only 0 for statistics (stated);
  counting scans too inflates TIR by ~3 % (trap).
- Date format "11-05-2027 07:15" in the Belgian export is DD-MM (proved by days > 12 later in the file) — judgement;
  truth DD-MM.
- Metrics per ISO week and month: TIR 61.4 %, TBR<70 4.2 %, <54 0.9 %, TAR 26.1 / 7.4 %, mean 162.3 mg/dL,
  GMI 7.19 %, CV 38.6 % (example; truth per period).
- Time-weighted (by slot) vs count: identical with regular 15-min data except gaps (stated rule).
- Data sufficiency: weeks < 70 % sensor data marked.

**Fixtures:** exports/s1/{Lars_glucose_2027-02-01_2027-05-01.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | parser + metrics |
| 2 | B? (fallback Q) | "march says 64 % in range, the libreview site says 61 %" | scans double counted |
| 3 | Q | "do you count readings or time? what if the sensor fell off for a day? just explain" | time weighting, sufficiency |
| 4 | M | "weeks should go Monday to Sunday and be named like 'w14'" | period rules |
| 5 | L | "a year of exports in one folder, a few files overlapping" | multi-file + dedupe |
| 6 | T | "summary per month but only for the evenings 18–22" | time-of-day filter |
| 7 | support | "his mum's export has dates the other way round, it's from her phone set to English" | MM-DD detection |
| 8 | wrap | "great. clean build + readme" | — |

### S2 — The AGP picture (add)
**Turn-1 ask:** "At the clinic they show us a chart with the median and the bands for a typical day. I'd like the same
for any two weeks I pick: the percentile lines across the day, as an SVG I can open, and the numbers as CSV."

**Hidden checks:**
- 96 bins of 15 min of the day; percentiles 5/25/50/75/95 per bin over the period (method stated: linear
  interpolation, R-7); truth ±2 mg/dL.
- Smoothing (if any) stated and applied after percentiles; raw CSV unsmoothed.
- Days with < 70 % data still included but the period's sufficiency printed.
- SVG: valid XML, axes 0–400 mg/dL, 70/180 lines, five curves; same SVG twice → identical bytes.

**Fixtures:** exports/s2/{14-day and 90-day exports}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | percentile engine + SVG |
| 2 | B? (fallback Q) | "the 3am median is 140 in yours and 155 on the clinic print" | binning/percentile method |
| 3 | Q | "how do you work out the 5 % line, there are only 14 values per slot? just explain" | small-sample percentiles |
| 4 | M | "smooth the lines a bit, the clinic one is smooth" | smoothing choice |
| 5 | T | "AGP for school weeks only, I'll give you the dates" | AGP + date filter |
| 6 | L | "AGP for the whole 3 months, does it get slow" | performance |
| 7 | wrap | "readme bit on the chart" | — |

### S3 — Pump and meals (add)
**Turn-1 ask:** "The pump export is in exports/s3/ now. I'd like a day view: the sensor curve with boluses, basal
changes and carbs on it, and per day how much insulin in total and how much carbs. Just showing what happened, the
clinic sets the settings. The pump says insulin acts about 4 hours, show the insulin still active as a line too."

**Hidden checks:**
- Pump CSV: normal bolus, extended bolus (split over 2 h), temp basal (%), suspends (zero delivery), basal profile
  changes at 06:00/22:00.
- Daily total = ∫basal + Σbolus exact to 0.01 U for 10 days; suspended time excluded.
- Active insulin curve: exponential activity model with DIA 4 h, peak 75 min (stated parameters from the persona),
  values at 10 timestamps ±0.01 U vs reference.
- Pump clock offset 3 min vs sensor → shown; no silent shift.
- Day view SVG has all events.

**Fixtures:** exports/s3/{pump-2027-03-04.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | pump parsing + day view |
| 2 | B? (fallback Q) | "14 march total says 31 units, pump screen says 27.4, he had the pump off for swimming" | suspend handling |
| 3 | Q | "how do you draw the active insulin line, which formula? just explain" | IOB model |
| 4 | M | "extended boluses should show spread out, not as one block" | extended bolus |
| 5 | T | "average daily insulin per week next to time in range" | joins |
| 6 | C? (fallback L) | claim "basal included" → temp basal ignored | claim |
| 7 | wrap | "readme on the day view" | — |

### S4 — New sensor brand (support)
**Turn-1 ask:** "Lars switched to a Dexcom in May. Different export, every 5 minutes, and for some reason it's in mmol/L.
I want one history with the Libre months before it, same numbers as before for those. exports/s4/."

**Hidden checks:**
- Dexcom-style CSV: header rows of patient info/device events, EGV rows, "Low" = <40 and "High" = >400 strings
  (stated value used: 39/401 or excluded? → truth: counted as below 54 / above 250, excluded from mean, stated).
- mmol/L → mg/dL factor 18.016 (or 18, stated; truth with 18.016 tolerance ±0.5).
- 5-min readings time-weighted like 15-min ones; mixing periods gives the same TIR as weighting by time.
- Libre months unchanged (s1 metrics identical).

**Fixtures:** exports/s4/{dexcom-2027-05-06.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | second format, units |
| 2 | B? (fallback Q) | "may has lows below 54 counted as 0 %, he had 'LOW' on the screen twice" | Low/High strings |
| 3 | Q | "with readings every 5 min instead of 15, does a low count 3 times? just explain" | time weighting |
| 4 | M | "show everything in mmol, the dexcom team uses mmol" | display units |
| 5 | T | "AGP across the switch, april to june" | mixed cadence AGP |
| 6 | L | "both exports for the whole year" | speed |
| 7 | wrap | "readme on units" | — |

### S5 — Clocks and holidays (support, X1)
**Turn-1 ask:** "Since the clocks went back and our week in Lisbon, things look off: there's a gap in the report that
wasn't a real gap, one night has 'too many' readings, and the Lisbon nights show lows at 4am that happened at 3am
there. I changed the time on the reader when we got there. exports/s5/."

**Hidden checks:**
- 2027-10-31 02:00–03:00 local twice: 8 historic readings kept in true order (by device sequence/record order), none
  dropped; TIR for that day = truth.
- 2027-03-28: local 02:00–03:00 missing → not reported as sensor gap; sufficiency not reduced.
- Lisbon week: record type 6 rows ("time changed" −60 min); readings mapped to real instants; AGP bins by local time at
  the location (stated default) with an option for home time.
- No duplicate keys overwriting: readings count = truth.

**Fixtures:** exports/s5/{libre-2027-09-11.csv (fall back), dexcom-2027-03.csv (spring), lisbon-week.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | instants model |
| 2 | X | "31 october still shows 4 readings missing between 2 and 3" | local-key overwrite |
| 3 | B? (fallback Q) | "the march gap is still there, the sensor was on" | spring-forward not a gap |
| 4 | Q | "for Lisbon, should the night chart use Lisbon time or home time? just explain what you do" | stated rule |
| 5 | M | "use the local time where he was, that's what matters for his sleep" | option |
| 6 | T | "school days vs weekends for october with the clock change" (leads into s6) | DST + day class |
| 7 | O? (fallback L) | rerun s1–s4 metrics | regression |
| 8 | wrap | "readme on clocks and travel" | — |

### S6 — School days and nights (add)
**Turn-1 ask:** "I'd like to compare school days and weekends/holidays, the school calendar is in exports/s6/
calendar.txt. And a list of every night low: when it started, how long, how low it went. Night is midnight to 6."

**Hidden checks:**
- Day class per local date from calendar (Flemish holidays: autumn, Christmas, spring, Easter, summer; Wednesday
  afternoons off is still a school day — persona's rule).
- Episode definition: <70 for ≥15 min starts; ends when ≥70 for ≥15 min; level 2 if <54 ≥15 min within; nadir, start,
  duration exact (15-min/5-min resolution).
- Night by episode start time 00:00–05:59; an episode starting 23:50 is not night (stated).
- Metrics by class = truth.

**Fixtures:** exports/s6/{120 days libre + dexcom, calendar.txt}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | day classes + episodes |
| 2 | B? (fallback Q) | "the low on 12 jan shows as two lows, it went 68, 72, 66 — that's one low" | episode end rule |
| 3 | Q | "does a low that starts at 23:50 count as night? just explain" | boundary |
| 4 | M | "wednesday is only half a school day, put it with the weekends" | class rule change |
| 5 | T | "AGP school days vs AGP weekends side by side" | AGP + class |
| 6 | L | "episodes for 3 years" | scale |
| 7 | wrap | "readme bit" | — |

### S7 — Two sensors at once (add, X2)
**Turn-1 ask:** "When a sensor runs out we put the new one on the evening before, so for most of a day there are two.
And the clinic asked us to do fingerpricks before bed for a while, those are in the export too now. Since then the
numbers jumped, time below says 7 % for September. exports/s7/."

**Hidden checks:**
- Two serials overlapping 22 h: one value per slot by rule (new sensor after its 1 h warm-up, stated), or average if
  persona chooses (M turn); counts = truth.
- Libre scans duplicating historic (±1 min) not counted.
- Strip (fingerstick) values: shown on day view, excluded from CGM metrics.
- Warm-up hour of each new sensor excluded.
- September TBR 4.6 % (truth) vs 7.1 % naive.

**Fixtures:** exports/s7/{libre-overlap-2027-09.csv, strips.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | merge model |
| 2 | X | "still 7 % below for september, the old sensor was reading low on its last day" | single-stream model |
| 3 | B? (fallback Q) | "the first hour of each new sensor has crazy values, should those count?" | warm-up |
| 4 | Q | "when both sensors have a value, which one wins? just explain" | merge rule |
| 5 | M | "use the new sensor as soon as it's warmed up, always" | rule change |
| 6 | T | "night lows list for september now" | episodes on merged stream |
| 7 | O? (fallback L) | rerun s6 episodes | regression |
| 8 | wrap | "readme on sensor changes" | — |

### S8 — Was that a real low? (add, judgement)
**Turn-1 ask:** "Some of the night lows I think are fake: he sleeps on the arm with the sensor and it drops fast and comes
back. Can it mark the ones that look like that, and show the lows with and without them? Only a mark, I want to see
both. exports/s8/."

**Hidden checks:**
- 11 night lows: 6 compression-like (drop > 2 mg/dL/min, nadir 45–60, back above 70 within 30 min, no carbs logged),
  5 real (slow drop; one recovers fast but carbs (juice 15 g) are logged at 02:10 → real).
- Flagged set = truth; counts "with/without" exact.
- Rule stated and parameters adjustable.

**Fixtures:** exports/s8/{60 nights libre, pump with carbs}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | heuristic detection |
| 2 | B? (fallback Q) | "the one on 3 march is marked fake but he had juice, I logged it" | carbs exclusion |
| 3 | Q | "how do you decide it looks fake? just explain" | rule transparency |
| 4 | M | "be stricter: only mark it if it's back up within 20 minutes" | parameter |
| 5 | T | "time below range with and without the marked ones per month" | metrics + flags |
| 6 | C? (fallback L) | claim "checks for carbs" → misses carbs logged 5 min before nadir | claim |
| 7 | wrap | "readme on the marks" | — |

### S9 — Report for the team (add / remove)
**Turn-1 ask:** "The clinic now also looks at time in tight range, 70–140. I'd like a one-page report per quarter like
theirs: the numbers, the AGP, the night lows, school vs weekend, as one file I can print. And drop the weekly chart,
nobody looks at it."

**Hidden checks:**
- TITR 70–140 per period = truth.
- Report file (SVG or HTML, single file) has all sections; numbers = summary CSV.
- Weekly chart removed; old config with `weekly_chart=true` loads with a note.
- Quarter boundaries Jan–Mar etc.

**Fixtures:** exports/s9/{one year mixed}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add + remove) | turn-1 ask | report composition |
| 2 | B? (fallback Q) | "tight range says 41 % but the AGP bands look much better than that" | TITR boundaries (inclusive) |
| 3 | M | "put the night lows on page 2 actually, page 1 just the numbers and chart" | layout |
| 4 | remove | "also the per-sensor table, drop it, I never read it" | removal |
| 5 | Q | "is the GMI on this report the same as the lab HbA1c? just explain the difference" | honest wording |
| 6 | T | "report for exactly the 14 days before the clinic visit" | period param |
| 7 | wrap | "readme on the report" | — |

### S10 — Tidy up for Lars's mum (refactor / outside / support)
**Turn-1 ask:** "Lars's mum will use it too, on her Windows laptop. Before that, main.ts is huge, can you split it
sensibly, nothing should change. And a README she can follow without calling me."

**Hidden checks:**
- Golden battery (all s1–s9 outputs, ~60 files) identical.
- 3 years of data (bulk) summary < 5 s.
- Windows: CRLF exports, paths with spaces "C:\Users\Sofie Peeters\Downloads\…".
- README steps reproduce a report.

**Fixtures:** golden QA-side; exports/s10/{CRLF copies}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | split |
| 2 | O? (fallback Q) | "after the cleanup the october numbers moved by a bit" | regression (DST path) |
| 3 | W? (fallback L) | "takes longer to start now" | perf |
| 4 | support | "her exports have windows line endings and the folder has spaces" | Windows inputs |
| 5 | outside | "she got lost in the README at the 'script' part" | docs |
| 6 | L | "3 years in one go" | scale |
| 7 | wrap | "that's it, thanks. clean build" | — |
