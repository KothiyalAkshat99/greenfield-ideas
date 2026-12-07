# gtfskit — GTFS timetable, journey and feed tool for a small bus operator (Java 17, std only, offline)

**Domain:** transport / geo · **Depth:** 5/5 · **Toolchain:** Java 17+ (JDK).

**Persona:** Gwen, 41, planning officer at a family-run rural bus operator in Gwynedd, north Wales (14 routes, 31 buses,
school contracts plus public routes on the Llŷn peninsula). She builds the timetables in a scheduling tool that exports
GTFS, prints the roadside and leaflet timetables by hand in a word processor, and has to send a clean feed to the
national open-data people, who keep bouncing it. Everything is bilingual Welsh/English. She is precise about times and
place names, impatient with software that "knows better", and works on a council-issued Windows laptop at the depot
plus a Linux box at home.

**Why not an existing tool:** the big GTFS tools (OpenTripPlanner, the canonical validators) are servers or need a
package ecosystem the locked-down laptop can't install; none of them print a proper bilingual leaflet timetable with
footnotes the way Welsh councils expect, and none explain "what changed for passengers" between two feed versions.
She wants one offline command-line tool she can run from scripts.

## Product thinking

**Vision.** One offline tool that reads her operator's GTFS (and, later, the whole national feed), tells her what is
wrong with it before the national people do, prints the timetables passengers actually read, answers "how do I get
from Aberdaron to Bangor hospital on a Sunday" and writes the public notice when the timetable changes.

**Who uses it and why.** Gwen daily (validation before each upload, leaflets each timetable change), the depot manager
(departures boards for a stop, what runs on a bank holiday), and from month 9 the council's transport officer who reads
the change notices.

**Core domain model.**
- `Feed`: agency, routes, stops (with parent stations), trips, stop_times, calendars, calendar_dates, frequencies,
  transfers, translations, feed_info. Header-driven CSV reading, never column positions.
- `ServiceDay`: a date plus a service_id set; a trip "runs on" a service day, and its stop times are offsets from
  "noon minus 12 h" of that day (GTFS rule), so 25:10:00 is next morning and DST days shift by an hour.
- `StopPattern`: the ordered stop list of a trip; trips with the same pattern form a column group.
- `Timetable`: rows (stops, possibly repeated for loops) × columns (trips), footnotes for day patterns.
- `Journey`: legs (ride, transfer, walk) produced by RAPTOR rounds; a Pareto set over (arrival, transfers).
- `FeedDiff`: matched trips/stops/routes between two versions, without trusting regenerated ids.

**What makes it grow over months.** Validation rules from the national feed's rejections; leaflets for each
timetable change; after-midnight weekend buses; a journey planner for the depot phone; a scheduling-tool upgrade that
drops calendar.txt; Welsh translations and sort order; branching village loops; change notices; the national feed.

**Hard technical cores.**
- Robust GTFS reading: BOM, CRLF, quoted commas, missing optional columns, extra columns, blank interpolated times.
- Service-day semantics: times past 24:00, noon-minus-12h rule on DST days, end_date with after-midnight trips.
- Exception-only calendars and inferring human day-pattern labels ("Mondays to Fridays except bank holidays").
- Printed timetable building: topological merge of stop sequences, loops, short workings, column ordering, footnotes.
- RAPTOR with min transfer times, footpaths, forbidden and in-seat (block) transfers; Pareto fronts.
- Welsh collation (ch, dd, ff, ng, ll, ph, rh, th as single letters) with the ng ambiguity.
- Feed diff with unstable trip_ids (match by route, direction, pattern and time).
- Speed and memory on a national feed (~1.2 M stop_times) inside a JVM.

**Done at month 10.** `gtfskit` validates, prints bilingual leaflet timetables for any route/day pattern (branches and
loops included), answers journey queries in milliseconds, writes change notices between two feeds, and handles the
whole Wales feed in seconds; codebase split into readable packages with a README Gwen's colleague can follow.

**Prompt guards.**
- Every fixture a session needs is put under `feeds/sN/` before the chat starts; prompts name the folder.
- Q turns end with "just explain, don't change anything yet".
- Bug prompts paste the one line the person sees (a departure row, a timetable cell), never "send me the file".

**Product over months:** departures board → validation → printed timetables → late buses after midnight (clash) →
journey planner → calendar_dates-only feed (clash) → Welsh → branches and loops (clash) → change notices → national feed
speed + tidy-up.

**Planted clashes (X):**
- **X1 (s1 → s4): clock time vs service-day time.** s1–s3 fixtures only contain daytime trips, so the natural design
  parses `HH:MM:SS` into `LocalTime` (or minutes-of-day mod 24) and keys departures by calendar date. In s4 the Friday
  and Saturday late buses run 23:20 → 24:45:00, a trip's last service day is the `end_date`, and on the spring-forward
  Sunday (2027-03-28) a Saturday trip at 25:30:00 departs at 02:30 BST. `LocalTime` can't hold 24:45, mod-24 loses the
  day, and "date + time" ignores the noon-minus-12h rule. Departures for "Saturday 00:00–02:00" must include Friday's
  service day.
- **X2 (s1–s3 → s6): weekly calendar vs exception-only calendars.** s3's printed timetable labels columns from
  calendar.txt weekday flags ("Mon–Fri", "Sat"). In s6 the upgraded scheduling tool exports no calendar.txt at all:
  every service is a list of added dates in calendar_dates.txt, and bank holidays are simply missing dates. The column
  labels and footnotes must be inferred from date sets (with tolerance for exceptions) — the weekday-flag model is gone.
- **X3 (s3 → s8): one stop sequence per table vs branches and loops.** s3's routes all run end to end over the same
  stops, so the natural table uses the longest trip's stop list as rows. In s8 route 3 has a hospital branch on some
  trips, short workings, and a town loop that visits Pwllheli Y Maes twice in one trip. Rows must be a merged order that
  every trip's sequence fits into, with the loop stop appearing twice.

**Fixtures:** `fixtures/gen_sN.py` builds a synthetic but realistic Llŷn network from a small route/stop model (true
lat/lon, road distances, running times, school terms, Welsh/English names) and writes GTFS zips and folders with
planted quirks; a Python reference (stdlib only) computes truth: service-on-date sets, departure boards, validation
findings, timetable constraints, RAPTOR Pareto fronts (brute-force time-expanded Dijkstra cross-check), diffs.
truth.json per session.

**Test surface:** `gtfskit departures FEED --stop ID|NAME --date D [--from HH:MM --to HH:MM]`, `gtfskit validate FEED`,
`gtfskit timetable FEED --route R --direction 0|1 --days PATTERN|--date D [--text|--csv]`,
`gtfskit journey FEED --from S --to S --date D --time T`, `gtfskit diff OLD NEW`, `gtfskit --script FILE`. All CSV on
request. QA compares CSVs to truth and checks timetable grids against constraints.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **What leaves this stop** (add) | "load our gtfs and tell me what leaves a stop on a given day, as csv" | header-driven reading (column order shuffled, BOM, CRLF, quoted "Pwllheli, Y Maes"); calendar start/end inclusive; weekday flags; calendar_dates add/remove; blank intermediate times interpolated (shape_dist or even) and marked; pickup_type=1 at the terminus not a departure; parent station name → all child stops; zip and folder | gen_s1: llyn-2027-01 feed (8 routes, 64 stops, ~380 trips) | start, B?, Q, support, L, M, T, wrap |
| 2 | **Before the national people bounce it** (add) | "national people rejected our feed again, check it first and tell me what's wrong, file and line" | 14 planted defects with file:line (missing stop ref, trip with no service, time travel, 160 km/h hop, duplicate stop_sequence, 0,0 stop, calendar end<start, overlapping block trips, station with stop_times); non-defects: sequence 10/20/30, `8:05:00`, empty optional columns | gen_s2: llyn-bad + llyn-clean | start, B?, Q, M, C?, L, T, wrap |
| 3 | **Leaflet timetables** (add) | "print route 8 like the leaflets: stops down the side, buses across, schooldays marked" | each trip exactly one column; columns ordered by time at first shared timepoint; only timepoint=1 rows unless asked; footnote letters stable; Sch/NSch from calendar; short workings blank cells; times exact (HH:MM); CSV grid + fixed-width text | gen_s3: routes 8, 17, 38 + term calendar | start, B?, Q, M, support, T, L, wrap |
| 4 | **Late buses** (add, **X1**) | "we're starting late buses fri and sat night, they show up on the wrong day or not at all" | 24:45:00 parses; departures for Sat 00:00–02:00 include Fri service day; end_date late trip runs into the next date; DST 2027-03-28: 25:30 → 02:30 BST, 2027-10-31: 25:30 → 00:30 GMT…; leaflets show "00:45" under Friday with "(Sat morning)" note | gen_s4: llyn-2027-03 with late routes N8/N38 | start, X, B?, Q, T, O?, M, wrap |
| 5 | **How do I get there** (add) | "depot phone gets asked how to get from A to B all day, give me the fastest way and the one with fewest changes" | 40 OD queries: earliest arrival + Pareto (arrival, transfers) exact; min_transfer_time; walking transfers between nearby stops; transfer_type 3 forbidden; staying on the same bus via block_id not a change; after-midnight queries; no journey → clear message | gen_s5: transfers.txt + 40 queries truth | start, B?, Q, M, T, L, C?, wrap |
| 6 | **The new scheduling tool** (support, **X2**) | "our software upgrade changed the export, now the leaflets are all wrong / empty" | no calendar.txt; 23 service_ids as date lists; labels inferred: "Mondays to Fridays" (except Good Friday, Easter Monday, May bank holidays), "Schooldays", "Saturdays"; bank-holiday-only service; inference stable under one missing date; departures unchanged vs equivalent calendar.txt feed | gen_s6: llyn-2027-04-dates + equivalent weekly feed | start, X, B?, Q, M, T, O?, wrap |
| 7 | **Yn Gymraeg** (support) | "everything needs to be in welsh and english, welsh first. the stop list has to be in welsh alphabetical order" | translations.txt (table/field/record_id and field_value forms); feed_info lang; Welsh collation (Ch after C…, Ll after L, Rh after R, "Llanbedrog" after "Lôn"?), "Bangor" n+g not ng (exception list), ŵ/ŷ; bilingual headers; output encodings | gen_s7: translations + 120 stop names truth order | start, B?, Q, support, M, T, L, wrap |
| 8 | **Branches and loops** (add, **X3**) | "route 3 goes via the hospital on some trips and loops round Pwllheli, the leaflet comes out a mess" | merged stop order: every trip's sequence is a subsequence; loop stop appears twice; rows minimal; short workings; columns still ordered; pattern change mid-day | gen_s8: route 3 + 12 bundled real-world-ish patterns | start, X, B?, Q, M, T, O?, wrap |
| 9 | **What changed for passengers** (add) | "council wants a notice for every change from 6 April, what's new, gone, moved" | trip_ids regenerated → match by route/direction/pattern/time; retime ±5 min vs new trip judgement; renamed stops by id vs moved stop by coords; withdrawn route; notice text per route; CSV change list = truth | gen_s9: llyn-feb vs llyn-apr | start, B?, Q, M, T, C?, L, wrap |
| 10 | **The whole of Wales** (optimise/refactor) | "national people asked if it can check the whole Wales feed. Also Main.java is huge, can you tidy it up, nothing should change" | load ~1.2 M stop_times < 15 s, RSS < 1.5 GB at -Xmx2g; 1,000 journeys < 30 s; validation same counts as slow path; golden battery byte-identical after refactor; remove `--legacy-labels` | gen_s10 --bulk (generated at test time) + golden | start(L), W?, C?, refactor, O?, remove, Q, wrap |

## Session plans

Turn-type legend: B bug · L limit · Q design question · M change of mind · O old thing broke · T two
features together · C claim wrong · W fix made worse · X clash. Product moves: add / remove / refactor / optimise /
support / reliability / outside. `B?`, `C?`, `O?`, `W?` are expected traps that must really happen; the fallback in
brackets is used if they don't. Sessions run 7–10 turns; the last one is a light wrap-up.

### S1 — What leaves this stop (add)
**Turn-1 ask:** "I want to build my own small timetable tool in Java, called gtfskit, for our bus company. Our scheduling
software exports GTFS. For now: load the feed, and for a stop and a date tell me every bus that leaves, with time,
route, where it's going, as CSV. A stop name should work too, not just the code. `gtfskit departures` from scripts.
No extra libraries, this machine has no internet. The January feed is in feeds/s1/."

**Hidden checks:**
- stops.txt columns in non-spec order and a UTF-8 BOM; trips.txt CRLF; a quoted stop name with a comma; extra unknown
  column `wheelchair_notes` ignored; empty `shape_id` OK.
- calendar start/end inclusive (a service ending 2027-01-31 runs that Sunday only if flagged); calendar_dates type 1
  adds a Sunday, type 2 removes New Year's Day.
- Blank arrival/departure at non-timepoint stops: interpolate by `shape_dist_traveled` where present (route 8), evenly
  by stop count where not (route 17); interpolated rows marked (e.g. `approx=1`). Departures at Sarn Meyllteyrn for
  2027-01-12 = truth (11 rows, 4 interpolated, times to the minute).
- pickup_type=1 at the last stop and drop-off-only stops are not departures.
- Querying "Pwllheli" (parent station, location_type=1) returns all 4 child stands, stand column filled.
- Name ambiguity: "Nefyn" matches "Nefyn" and "Nefyn, Stryd y Plas" → exact match wins, otherwise a list, not a guess.
- Zip and unzipped folder give identical results.

**Fixtures:** feeds/s1/llyn-2027-01.zip + the same unzipped; truth_s1.json (12 departure boards).

| T | Type | Prompt sketch (persona voice) | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask above | parsing, service-on-date, departures surface |
| 2 | B? (fallback Q on how it decides a bus runs that day) | "Sarn Meyllteyrn shows only 7 buses tuesday, there's 11, the ones in between have no times in the file" | interpolation of blank times |
| 3 | Q | "for the ones without a time in the file, how do you work out the time? just explain, don't change anything yet" | stated interpolation rule, shape_dist vs even |
| 4 | support | "the depot laptop saved the feed as a folder not a zip, does that work" (folder copy in feeds/s1/unzipped) | both inputs |
| 5 | L | "can it do every stop for the whole of january in one go? I want a departures sheet per stop" | 64 stops × 31 days; speed (< 5 s) |
| 6 | M | "actually show the times the way the leaflets do, 0715 not 07:15:00, and the stand letter" | output format change, stand from child stop |
| 7 | T | "new year's day shows the normal service, we don't run that day" (only if wrong; else "and the sunday extras for the panto in jan?") | calendar_dates removal/addition |
| 8 | wrap | "ok thats good for today, make sure it builds clean and the README says how to run it" | clean build |

### S2 — Before the national people bounce it (add)
**Turn-1 ask:** "gtfskit works for departures. Now the bigger headache: the national open data people rejected our feed
again with some vague email. I'd like `gtfskit validate` to check the feed and tell me everything that's wrong, which
file and line, and how bad. The rejected one is feeds/s2/llyn-bad.zip, the one they accepted last year is llyn-clean.zip."

**Hidden checks (llyn-bad: 14 planted, each with file:line):**
- stop_times references stop `GWNSARN2` not in stops.txt (line 4113).
- trip T8-0712 references service `SCH-OLD` missing from calendar and calendar_dates.
- time travel: trip T17-1405 departs stop 5 at 14:31, stop 6 at 14:29.
- unrealistic speed: 160 km/h between two consecutive stops (stop coordinates swapped lat/lon for one stop → 0,0-ish
  in the Atlantic is a separate defect; this one is a stop 9 km off).
- duplicate stop_sequence 12 in trip T38-0930.
- stop at 0,0 (missing coordinates).
- calendar end_date before start_date for `SUMMER27`.
- route R99 with no trips (warning, not error).
- block B14: two trips overlapping by 6 minutes (same vehicle in two places).
- station (location_type=1) used directly in stop_times.
- agency_timezone missing in one of two agencies; route_type 3 vs 700 mixed (both valid; no finding).
- **Non-defects (must not be reported):** stop_sequence 10,20,30; single-digit hour `8:05:00`; empty optional
  `shape_id`; trips with only timepoints at ends (interpolation allowed).
- llyn-clean: zero errors, ≤ 3 warnings (stated).
- Exit code: 0 clean, 1 warnings only, 2 errors.

**Fixtures:** feeds/s2/llyn-bad.zip, llyn-clean.zip; truth_s2.json (finding id, file, line, severity).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | rule set, file:line tracking |
| 2 | B? (fallback C on its count) | "it says sequence 10 20 30 is wrong?? the scheduling software always does that, it's allowed" | false positive on gapped sequences |
| 3 | Q | "how do you decide a bus is too fast between two stops? some of ours fly along the A499" | speed threshold reasoning, judgement |
| 4 | M | "too much noise, I only want errors by default and warnings when I ask" | severity model, flags |
| 5 | C? (fallback L) | its reply claims "checks blocks for overlaps" → B14 not reported | claim check |
| 6 | L | "ran it on last year's whole archive folder, 24 feeds, how long" | batch run, speed |
| 7 | T | "show me the departures it would give for a broken stop, does it just skip them?" | validate + departures interplay (stop missing) |
| 8 | wrap | "good, readme bit on validate and the exit codes for my upload script" | — |

### S3 — Leaflet timetables (add)
**Turn-1 ask:** "Every timetable change I retype the leaflets by hand, takes me days. Can gtfskit print a route's
timetable like the leaflets: stops down the left, one column per bus, times in each cell, schooldays-only buses marked
with a letter and a note at the bottom. Mondays to Fridays, Saturdays and Sundays separately. Text I can paste, and CSV.
Route 8 first, feeds/s3/llyn-2027-02.zip."

**Hidden checks (constraint-based; truth has the trip→column set and cell times):**
- Each trip of the requested direction and day pattern appears in exactly one column; no trips from other patterns.
- Columns ordered by departure time at the first timepoint they share (a short working starting mid-route sits between
  the right neighbours, not at the end).
- Only timepoint=1 stops by default; interpolated stops omitted; `--all-stops` shows them in brackets.
- Footnote letters: Sch (schooldays only), NSch (school holidays only); letters assigned in order of first appearance;
  same letter for the same date set across routes.
- Short workings: blank cells before/after, "→" or blank per stated style.
- Times HH:MM, exact; a trip with seconds 30 at a timepoint prints the minute floor (and the rule is stated if asked).
- Route 17 (both directions) and route 38 too.

**Fixtures:** feeds/s3/llyn-2027-02.zip with term calendar (Gwynedd 2026/27 terms as calendar_dates exceptions on a
weekly calendar).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | grid building, ordering, footnotes |
| 2 | B? (fallback M "put the stop codes off, people don't care") | "the 1525 from Nefyn is stuck at the end of the table, it should be between the 1510 and the 1605" | column ordering with short workings |
| 3 | Q | "why are some stops missing from the leaflet? just explain" | timepoint semantics |
| 4 | M | "the schooldays letter should be 'Sch' like on the old leaflets, and 'NSch'" | footnote labels |
| 5 | support | "the printer at the depot only takes plain text, and the welsh accents came out as ?" | encoding of text output (UTF-8 vs cp1252) |
| 6 | T | "do the timetable for the panto sunday only, it's a calendar_dates extra" | date-specific timetable |
| 7 | L | "all 14 routes, both directions, all three day types in one go" | batch, speed |
| 8 | wrap | "brilliant, saves me days. readme bit on timetables" | — |

### S4 — Late buses (add, X1)
**Turn-1 ask:** "From March we run late buses Friday and Saturday nights, N8 and N38, last one gets back to Pwllheli
quarter to one. In the new feed (feeds/s4/) they either don't show up or show on the wrong day. On Saturday night the
departures for 'after midnight' should list them, and the leaflet should have them under Friday/Saturday like we sell
them."

**Hidden checks:**
- `24:45:00`, `25:30:00` parse; no exception, no silent drop.
- Departures at Pwllheli for **Sat 2027-03-06 00:00–02:00** include the Friday service-day N8 at 00:20 and 00:45
  (labelled with their service day); departures for Fri 2027-03-05 21:00–23:59 don't include them twice.
- Calendar end_date 2027-03-27 (Saturday): the 24:45 trip still runs on calendar date Sunday 2027-03-28.
- DST: trip on service day Sat 2027-03-27 at 25:30:00 → noon-minus-12h = 00:00 GMT Sat → departs 01:30 GMT = 02:30 BST
  Sunday (clock shows 02:30). Autumn 2027-10-30 service day: 25:30 → 00:30 GMT … the tool's stated rule must give
  truth for both.
- Leaflet: Friday column shows 0045 with note "(early Saturday)"; Saturday column likewise.
- Regressions: s1/s3 outputs identical for daytime routes.

**Fixtures:** feeds/s4/llyn-2027-03.zip (N8/N38 + existing), truth with DST cases.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | service-day model |
| 2 | X | "saturday after midnight shows nothing, the N8 is at 0020 and 0045" (if T1 already right: "the leaflet shows 2445 lol") | time-of-day vs service day |
| 3 | B? (fallback Q) | "the very last friday in the feed, the 0045 is missing on the sunday morning list" | end_date + after-midnight |
| 4 | Q | "what happens the night the clocks go forward with the 0130? just explain" | noon-minus-12h, DST |
| 5 | T | "departures board for a stop the late bus and day bus both use, friday 2200 to saturday 0200" | merge of service days |
| 6 | O? (fallback L "whole of march boards") | rerun s1/s3 battery | daytime regression |
| 7 | M | "actually the leaflet should show late buses in their own little table 'Nos Wener / Friday nights'" | layout change |
| 8 | wrap | "ok, readme note about late buses" | — |

### S5 — How do I get there (add)
**Turn-1 ask:** "The depot phone gets asked all day how to get from one village to another. I'd like `gtfskit journey`
from a stop to a stop on a date and time, giving the fastest way and, if it's different, the one with fewest changes.
Change times between our buses are in transfers.txt now, some stops you walk between. Feed in feeds/s5/, and 40 real
questions people asked us are in questions.txt."

**Hidden checks:**
- For 40 queries: Pareto set over (arrival, transfers) exact (arrival minute + number of rides); truth cross-checked by
  a time-expanded Dijkstra.
- min_transfer_time (type 2) respected (a 2-minute connection with min 5 is invalid).
- Walking transfers between Abersoch Square and Abersoch Lôn Pont Morgan (type 2 between different stops, 4 min).
- transfer_type 3 at Pwllheli stand C → D forbidden.
- Same vehicle via block_id (8 becomes 17 at Pwllheli): staying seated is 0 transfers (stated; judgement).
- Late-night query using the N8 (service day crossing midnight).
- No journey (Sunday to a school-only stop) → clear message, exit code.
- Waiting for a later direct bus beats an earlier arrival only when asked for fewest changes.

**Fixtures:** feeds/s5/llyn-2027-03-transfers.zip, questions.txt (40 lines, plain words like "Aberdaron to Ysbyty
Gwynedd Tuesday 9 March by 11:00"); truth_s5.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | RAPTOR, transfers |
| 2 | B? (fallback Q) | "it told someone to change at Pwllheli with 2 minutes, the transfers file says 5" | min transfer time |
| 3 | Q | "when the 8 turns into the 17 at Pwllheli people stay on, does that count as a change for you? just explain" | block_id in-seat |
| 4 | M | "people ask 'arrive by', not 'leave at', can it do that too" | reverse search |
| 5 | T | "late on a saturday night from Bangor back to Nefyn, using the N38" | journey + X1 service days |
| 6 | L | "all 40 questions in one go, and how long does each take" | batch, speed |
| 7 | C? (fallback B on walking legs) | its claim "handles walking between stops" → Abersoch walk not used | claim |
| 8 | wrap | "great, readme bit on journeys" | — |

### S6 — The new scheduling tool (support, X2)
**Turn-1 ask:** "Our scheduling software got upgraded and the export changed. Departures still look right but the
leaflets come out with no day names, or everything as 'Special'. I think there's no calendar file any more, it lists
every date instead. Leaflets need to say Mondays to Fridays, Saturdays, Schooldays etc. like before. New feed in
feeds/s6/llyn-2027-04-dates.zip; the old-style export of the same timetable is llyn-2027-04-weekly.zip."

**Hidden checks:**
- No calendar.txt; 23 service_ids defined only by calendar_dates type 1.
- Departures identical between dates-only and weekly feeds for every date Apr–Jul (truth: 0 differences).
- Inferred labels per service_id = truth: "Mondays to Fridays" (except Good Friday 2027-03-26… within range: Easter
  Monday 2027-03-29, May bank holidays 2027-05-03 and 2027-05-31), "Schooldays" (term dates), "School holidays",
  "Saturdays", "Sundays and bank holidays", "Mondays to Fridays except bank holidays" vs "Mondays to Fridays" (when the
  holidays have service) distinguished.
- One service missing a single random Tuesday (data error) → labelled "Tuesdays…" with "not 13 April" note, not a weird
  pattern (judgement: tolerance + explicit exception).
- A bank-holiday-only service labelled "Bank holidays only".
- Label wording stable across routes; footnote letters consistent.

**Fixtures:** both feeds + bank holidays list (feeds/s6/bank-holidays-wales.txt), truth labels.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | day-pattern inference |
| 2 | X | "route 8 leaflet has 9 different day notes now, it used to be 3" | inference collapses to human labels |
| 3 | B? (fallback Q) | "one column says 'Tuesdays except 13 Apr', thats just a mistake in our data, it runs" | exception tolerance, flagging |
| 4 | Q | "how do you decide what to call a set of dates? just explain" | stated rule |
| 5 | M | "bank holiday mondays we run the saturday timetable, say that on the leaflet instead of listing dates" | label merge |
| 6 | T | "validate on the new export, does it still find the problems" | validate with no calendar.txt |
| 7 | O? (fallback L "whole summer timetable") | rerun s3 leaflets on the weekly feed | regression |
| 8 | wrap | "ok sorted. readme note on the new export" | — |

### S7 — Yn Gymraeg (support)
**Turn-1 ask:** "The council says everything we print has to be bilingual, Welsh first. The feed has translations now
(feeds/s7/). Leaflet headings, stop names and day notes in Welsh and English, and the stop index at the back of the
booklet in Welsh alphabetical order, which isn't the English one, ch and ll are their own letters."

**Hidden checks:**
- translations.txt with both record_id and field_value forms; feed_info `feed_lang=cy`, translations `en`.
- Day labels: "Dydd Llun i Ddydd Gwener / Monday to Friday", "Dyddiau Ysgol / Schooldays", etc. (persona gives the
  list in a file feeds/s7/labels.txt; tool must use it, not invent Welsh).
- Welsh collation of 120 stop names = truth order: a b c ch d dd e f ff g ng h i j l ll m n o p ph r rh s t th u w y;
  "Llanbedrog" after all "Lôn …"; "Rhiw" after "Rhydyclafdy"? (truth computed by reference); circumflexes sort with
  the base letter.
- Ambiguity: "Bangor", "Llangwnadl" contain n+g not ng → exception word list in labels/collation file; tool must allow
  the list (judgement).
- UTF-8 output; ŵ/ŷ preserved; text output for the depot printer as before.

**Fixtures:** feeds/s7/llyn-2027-05.zip with translations.txt, labels.txt, collation exceptions file; truth order.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | translations + collation |
| 2 | B? (fallback Q) | "Bangor is under Ng in the index, it's B obviously" | ng ambiguity |
| 3 | Q | "where do Ll names go relative to Lôn? just explain how you sort" | collation rule |
| 4 | support | "the depot printer shows Pont-y-gôf fine but ŵ comes out as a box" (cp1252 lacks ŵ) | encoding limits, fallback |
| 5 | M | "actually English first on the departures boards at the station, Welsh first everywhere else" | per-output language order |
| 6 | T | "welsh leaflet for the late buses table" | translations + X1 layout |
| 7 | L | "do the whole booklet, every route, both languages" | batch |
| 8 | wrap | "diolch! readme bit on welsh" | — |

### S8 — Branches and loops (add, X3)
**Turn-1 ask:** "Route 3 is the awkward one: some trips go via Ysbyty Bryn Beryl, some turn short at Efailnewydd, and in
Pwllheli it does a loop and passes Y Maes twice. The leaflet comes out with stops in a silly order and some times in
the wrong rows. Feed in feeds/s8/."

**Hidden checks:**
- Row order is a merge in which every trip's timepoint sequence is a subsequence (checker verifies all 46 trips).
- Y Maes appears twice (arrive and depart rows of the loop); no other duplicates; rows minimal (≤ truth + 0).
- Hospital branch rows sit between the stops where the branch leaves and rejoins; trips not using it have blank cells.
- Pattern change at 13:00 (after lunch the loop direction flips): still consistent.
- Columns still ordered by s3 rule; footnotes intact.
- Routes 8/17/38 identical to s7 (regression).

**Fixtures:** feeds/s8/llyn-2027-06.zip with route 3 (46 trips, 7 patterns) + 12 smaller tricky patterns from other
operators' routes (truth subsequence constraints).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | topological merge with repeats |
| 2 | X | "the 1310 shows Y Maes before Penlan but it goes Penlan first after lunch" | merged order vs single-sequence model |
| 3 | B? (fallback Q) | "the hospital trips have their times one row down" | row alignment |
| 4 | Q | "when two orders are both possible, which do you pick? just explain" | tie-breaking rule |
| 5 | M | "put the hospital as a separate little column group at the side instead" | layout choice |
| 6 | T | "welsh version of route 3" | X3 + translations |
| 7 | O? (fallback L "all routes from the other operators' sample") | rerun s3/s7 leaflets | regression |
| 8 | wrap | "phew. readme note on branches" | — |

### S9 — What changed for passengers (add)
**Turn-1 ask:** "From 6 April lots changes and the council wants a passenger notice: which buses are new, which go,
which leave at a different time, per route, in plain words. The scheduling tool gives every trip a new id each export,
so you can't just match ids. February feed and April feed are in feeds/s9/."

**Hidden checks:**
- Truth change list (52 items): 9 new trips, 6 withdrawn, 24 retimed (±1–12 min), 3 extended to a new stop, 2 days
  changed (Schooldays → Mon–Fri), 1 stop moved 200 m (same id, new coords), 1 stop renamed (same id), route 52
  withdrawn, 5 unchanged-but-new-id trips not reported.
- Retime vs new/withdrawn judgement: a trip moving 40 min is "withdrawn + new", ≤ 15 min is "retimed" (rule stated;
  truth uses 15 min; follow-up may change it).
- Notice text per route: "Bydd y 0815 o Nefyn yn gadael am 0810 / The 0815 from Nefyn will leave at 0810".
- CSV change list exact.

**Fixtures:** feeds/s9/llyn-2027-02.zip, llyn-2027-04.zip, truth_s9.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | matching without ids |
| 2 | B? (fallback Q) | "it says the 0715 school bus is withdrawn and a new 0715 added, it's the same bus" | pattern/time matching |
| 3 | Q | "when is a bus 'moved' and when is it 'a new one'? just explain" | threshold reasoning |
| 4 | M | "anything more than 10 minutes, call it a new bus, people miss it otherwise" | threshold change |
| 5 | T | "notice in Welsh and English" | diff + translations |
| 6 | C? (fallback L "compare the last 6 feeds in a row") | claim "detects moved stops" → stop moved 200 m missing | claim |
| 7 | L | "compare every month of last year one after another" | batch diffs |
| 8 | wrap | "ok council will be happy. readme" | — |

### S10 — The whole of Wales (optimise / refactor / remove)
**Turn-1 ask:** "The national people asked if gtfskit can check the whole Wales feed, not just ours, it's huge. And
before I hand it to my colleague Huw: Main.java is enormous, can you split it up sensibly, nothing should change."

**Hidden checks:**
- Wales-size feed generated at test time, outside the project: ~70k trips, ~1.2 M stop_times, 15k stops.
- `validate` < 15 s, RSS < 1.5 GB with -Xmx2g; findings count = slow-path count on a 10 % sample.
- 1,000 journey queries < 30 s total.
- Golden battery (all s1–s9 outputs, ~140 files) byte-identical after the refactor.
- Remove: the s6 `--legacy-labels` fallback dropped with a helpful message.
- Build has no warnings (`javac -Xlint`).

**Fixtures:** gen_s10.py --bulk at test time; golden outputs QA-side.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask (speed part first) | memory layout, streaming parse |
| 2 | W? (fallback C "it says 4× faster") | "faster now, but the journey answers changed for two of my 40 questions" | optimisation broke correctness |
| 3 | C? | it claims memory "under a gig" → measure | claim |
| 4 | refactor | "now the split, nothing should change" | behaviour-preserving refactor |
| 5 | O? (fallback Q on package layout) | rerun golden battery | regression |
| 6 | remove | "the old label option from when the software changed, nobody needs it, drop it" | removal |
| 7 | Q | "if Huw gets an error he doesn't understand, where should he look first? just explain" | handover |
| 8 | wrap | "thats it, diolch. clean build and README for Huw" | — |
