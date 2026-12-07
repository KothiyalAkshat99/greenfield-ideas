# gtfskit — GTFS timetable, journey and feed tool for a small bus operator (Go 1.27, cobra + x/text, chi depot page from s5, feed archive folder from s9, offline)

**Domain:** transport / geo · **Depth:** 5/5 · **Toolchain:** Go 1.27.

**Persona:** Gwen, 41, GIS and data analyst at a family-run rural bus operator in Gwynedd, north Wales (14 routes, 31
buses, school contracts and public routes on the Llŷn peninsula). She exports GTFS from the scheduling tool, prints
bilingual Welsh/English timetables by hand, and keeps getting the feed bounced by the national open-data people.
Strong SQL, QGIS and Python; Go is new. Mid-level. She is precise about times and place names and impatient with
software that knows better. Council Windows laptop at the depot, Linux at home.

**Why not an existing tool:** the big GTFS tools (OpenTripPlanner, the canonical validators) are servers or need a
package ecosystem the locked-down laptop can't install; none of them print a proper bilingual leaflet timetable with
footnotes the way Welsh councils expect, and none explain "what changed for passengers" between two feed versions.
She wants one offline command-line tool she can run from scripts.

## Stack

**Language note:** Go gives her a single `.exe` for the council's Windows laptop (`GOOS=windows go build`), which Gwen
asks for in s10.

**Language / toolchain:** Go 1.27 (go directive 1.27), modules vendored; tests with `testing` and `net/http/httptest`.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| spf13/cobra 1.9 | subcommands (`departures`, `validate`, `timetable`, `journey`, `diff`, `serve`, `archive`) with shared `--feed`/`--csv` persistent flags | `vendor/` (`go mod vendor`) | s1 |
| golang.org/x/text | cp1252 output for the depot's text-only printer (s3, s7), Unicode normalisation of stop names (NFC ŵ/ŷ) | `vendor/` | s1 |
| go-chi/chi v5 | small local page + JSON API on the depot PC so whoever answers the phone can run journeys and departures | `vendor/` | s5 |
| `archive/zip` + `crypto/sha256` + `encoding/json` (std) | s9 feed archive: every imported feed kept as `archive/feeds/<sha256>.zip` with a versioned `manifest.json` (schema_version, feed_info, import date), so any two months can be diffed later; pure Go keeps the Windows `.exe` | — | s9 |

**Kept hand-written (the measurable core):** GTFS reading and validation rules, service-day semantics, day-pattern
inference, timetable grid building (topological merge), RAPTOR, Welsh collation and the feed diff. No GTFS, routing or
collation package is used: x/text's `collate` is deliberately not used for Welsh (the hidden checks measure the
ch/dd/ll/ng rules and the "Bangor" exception list), and Gwen gives her own exceptions file in s7.

**System libraries (pkg-config):** none (pure Go, no cgo).

**Vendoring:** Go recipe (see README, "Stacks and offline dependencies"): `go mod tidy && go mod vendor` locally; on the machine
`GOFLAGS=-mod=vendor GOPROXY=off GOTOOLCHAIN=local GOCACHE=$PWD/.gocache`. `vendor/` and `.gocache/` are gitignored;
`go.mod` and `go.sum` stay tracked.

**Growth set:** s1 vendors cobra and x/text. s5: tester adds chi to go.mod and re-vendors (the s5 message says it was
added for the page). s9 adds nothing: the archive is a folder of zips plus a manifest.

**Size:** `vendor/` ≈ 15 MB (≈ 16 MB from s5 with chi), gitignored; cold build ≈ 10 s. Tracked repo < 5 MB: Gwen's
`feeds/` folder (≈ 0.7 MB of zips) lives next to the project, gitignored; the all-Wales s10 feed (≈ 50 MB) is
generated outside git into gitignored `big/`; the s9 archive folder is data the tool writes, gitignored.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | cobra + x/text (s1) and chi (s5) vendored with `go mod vendor`; cobra + chi proven offline (Go 1.27, `GOPROXY=off`, `-mod=vendor`) |
| Run offline | PASS | local files only; the depot page binds 127.0.0.1 |
| Assets obtainable | PASS | every feed is generated from one route/stop model of real Llŷn place names (no OGL/CC-BY public feed used); defects, late buses across the DST night, the new-tool export, Welsh translations, route 3 branches/loop and a year of monthly exports all planted with truth |
| Testable objectively | PASS | departure boards, defect list with file + line, Pareto journey fronts from a round-based reference router, day labels, Welsh order, change list; leaflets checked by constraints from the feed |
| Size | PASS | tracked repo < 5 MB; `feeds/` 0.7 MB gitignored; the all-Wales s10 feed (≈ 50 MB) generated outside git |
| Growth | FIX | s10 dropped the "main.go is huge, split it" refactor (stamped-out handover); now speed + Huw's Windows laptop (support) + a removal |
| Vendored weight | FIX | modernc.org/sqlite (≈ 230 MB vendored, cgo-free but heavy) replaced: the s9 archive is a folder of content-addressed zips + a versioned `manifest.json` (std only), so `vendor/` stays ≈ 15–16 MB and the Windows `.exe` still cross-compiles |

**Fixes applied:**
- Stack/Growth/Size/Library model: SQLite archive → archive folder + `manifest.json` (schema_version, atomic write,
  hash index). S9 checks and turns reworded: the L turn is "re-reading every archived zip per import" → hash index in a
  v2 manifest (a real migration), not autocommit-per-row.
- s10 reshaped from optimise/refactor to optimise/support/remove; the turn-1 ask names Huw's Windows laptop, T4 is a
  support turn (`.exe`, backslash paths, Excel CRLF questions file).
- Fixture names and facts now match the generated `feeds/` folder (87 stops / 382 trips, late routes N3/N8B, defect
  ids, opaque S000n service ids, 12 monthly exports, the real change list incl. the +40 min "withdrawn + new" trip).

## Assets

**Where the persona keeps it:** `feeds/` next to the project (gitignored): the January feed (zip + unzipped copy), the
rejected feed with the national team's e-mail, the March late-bus feed, the depot phone questions, the new-tool and
old-tool April exports, the Welsh feed with her labels and n+g exceptions, the route 3 feed, a bank-holiday list and a
year of monthly exports.
**Asset set:** samples ≈ 0.7 MB in 32 files, truth 60 KB.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| base feed (8 routes, 87 stops, 382 trips; BOM, CRLF, shuffled columns, unknown column, blank non-timepoint times, terms, bank holidays, panto Sunday, block_id in-seat) | generated (a generator script, fixed seed), own work | 0.2 MB | s1, s3 |
| rejected feed (14 planted defects) + e-mail | generated | 60 KB | s2 |
| late-bus feed (24:45/25:30 across 2027-03-28) + transfers.txt + 40 questions | generated | 60 KB | s4 (X1), s5 |
| new-tool (dates-only, opaque ids, one missing Tuesday) / old-tool exports; bank holidays | generated | 120 KB | s6 (X2) |
| Welsh feed (translations.txt both forms) + labels + n+g exceptions | generated | 60 KB | s7 |
| route 3 branch/loop feed | generated | 60 KB | s8 (X3) |
| 12 monthly exports (ids regenerated; Feb→Apr change list) | generated | 0.6 MB | s9 |

**Generated at session time (not stored):** `--bulk-wales` all-Wales-size feed (24k stops, 48k trips, ≈ 1.23 M
stop_times, ≈ 50 MB, < 10 s) for s10, into gitignored `big/`.
**Truth:** departure boards, defect list (file, line, rule), late-night departures incl. the DST night, journey Pareto
fronts (5 no-journey), day labels + the planted data error, Welsh order, Feb→Apr change list.
**Gaps / synthesised stand-ins:** coordinates are approximate and the operator, routes and times invented; "moved
stop" distances are stated in truth rather than inferred from real geography.

## Product thinking

**Vision.** One offline tool that reads her operator's GTFS (and, later, the whole national feed), tells her what is
wrong with it before the national people do, prints the timetables passengers actually read, answers journey questions
(Aberdaron to Bangor hospital on a Sunday) and writes the public notice when the timetable changes.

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
- `Archive` (s9+): a folder holding every imported feed version as a content-addressed zip plus `manifest.json`
  (schema_version, feed_info, import date, content hash), so any two versions can be diffed without hunting for the
  original zips.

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
- Speed and memory on a national feed (~1.2 M stop_times) in a single Go process.

**Done at month 10.** `gtfskit` validates, prints bilingual leaflet timetables for any route/day pattern (branches and
loops included), answers journey queries in milliseconds (also through a small depot page with a JSON API), keeps an archive of every
feed version, writes change notices between two feeds, and handles the
whole Wales feed in seconds; builds as a Windows `.exe` for Huw's laptop, with a README he can follow.

**Prompt guards.**
- Turn 1 of every session says the feeds are in feeds/ next to the project.
- Gwen's `feeds/` folder (see Assets) sits next to the project before the chat starts; prompts name the file.
- Q turns ask for an explanation only, with no changes yet.
- Bug prompts give the one line the person sees (a departure row, a timetable cell), never ask for the file.
- Turn 1 of s1 names the vendored set (cobra and x/text in the project, no internet, nothing else); s5 and s9 name
  what was added. The environment sets the offline Go variables (see README, "Stacks and offline dependencies"). No
  prompt ever asks to install or download anything.

**Product over months:** departures board → validation → printed timetables → late buses after midnight (clash) →
journey planner + depot page → calendar_dates-only feed (clash) → Welsh (+ bilingual API fields) → branches and loops (clash) → change notices + feed archive → national feed
speed + Windows build for Huw.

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

**Fixtures:** one generator (see Assets) builds a synthetic but realistic Llŷn network from a small route/stop model (true
lat/lon, road distances, running times, school terms, Welsh/English names) and writes GTFS zips and folders with
planted quirks; a Python reference (stdlib only) computes truth: service-on-date sets, departure boards, validation
findings, timetable constraints, RAPTOR Pareto fronts (brute-force time-expanded Dijkstra cross-check), diffs.
truth.json per session.

**Test surface:** `gtfskit departures FEED --stop ID|NAME --date D [--from HH:MM --to HH:MM]`, `gtfskit validate FEED`,
`gtfskit timetable FEED --route R --direction 0|1 --days PATTERN|--date D [--text|--csv]`,
`gtfskit journey FEED --from S --to S --date D --time T`, `gtfskit diff OLD NEW`, `gtfskit --script FILE`. All CSV on
request. QA compares CSVs to truth and checks timetable grids against constraints.
`gtfskit serve FEED` (s5+): `GET /api/journeys?from=&to=&date=&time=`, `GET /api/departures?stop=&date=`, HTML pages
for both; QA calls the router in-process with `httptest` and compares JSON to the CLI's CSV. `gtfskit archive
import|list|diff` (s9+). `go test ./...` must pass.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **What leaves this stop** (add) | load the operator's GTFS and list what leaves a stop on a given day, as CSV; plus a stop finder (part of a name, or near a point) and the routes calling at a stop with first and last bus | header-driven reading (column order shuffled, BOM, CRLF, quoted "Pwllheli, Y Maes"); calendar start/end inclusive; weekday flags; calendar_dates add/remove; blank intermediate times interpolated (shape_dist or even) and marked; pickup_type=1 at the terminus not a departure; parent station name → all child stops; zip and folder | feeds/llyn_gtfs_2027-01-05.zip (+ unzipped; 8 routes, 87 stops, 382 trips) | start, B?, Q, support, L, M, T, wrap | cobra, golang.org/x/text vendored (`go mod vendor`) |
| 2 | **Before the national people bounce it** (add) | the national people rejected the feed again; check it first and report what's wrong with file and line; CSV/JSON report for her upload script, a rule list and a way to silence a rule | 14 planted defects with file:line (missing stop ref, trip with no service, time travel, 160 km/h hop, duplicate stop_sequence, 0,0 stop, calendar end<start, overlapping block trips, station with stop_times); non-defects: sequence 10/20/30, `8:05:00`, empty optional columns | feeds/rejected/llyn_gtfs_2027-01-19.zip + the accepted 2027-01-05 feed | start, B?, Q, M, C?, L, T, wrap | none new |
| 3 | **Leaflet timetables** (add) | print route 8 like the leaflets: stops down the side, buses across, schooldays marked; set-down/pick-up-only marks and a journeys/first/last summary per table | each trip exactly one column; columns ordered by time at first shared timepoint; only timepoint=1 rows unless asked; footnote letters stable; Sch/NSch from calendar; short workings blank cells; times exact (HH:MM); CSV grid + fixed-width text | feeds/llyn_gtfs_2027-01-05.zip (routes 8, 17, 38, term calendar) | start, B?, Q, M, support, T, L, wrap | none new |
| 4 | **Late buses** (add, **X1**) | late buses start on Friday and Saturday nights; they show on the wrong day or not at all; validate must accept them; a last-bus sheet per stop | 24:45:00 parses; departures for Sat 00:00–02:00 include Fri service day; end_date late trip runs into the next date; DST 2027-03-28: 25:30 → 02:30 BST, 2027-10-31: 25:30 → 00:30 GMT…; leaflets show "00:45" under Friday with "(Sat morning)" note | feeds/llyn_gtfs_2027-03-01_latebuses.zip (N3, N8B) | start, X, B?, Q, T, O?, M, wrap | none new |
| 5 | **How do I get there + depot page** (add) | the depot phone is asked all day how to get from A to B; fastest way and fewest changes; all options in a leave-between window | 40 OD queries: earliest arrival + Pareto (arrival, transfers) exact; min_transfer_time; walking transfers between nearby stops; transfer_type 3 forbidden; staying on the same bus via block_id not a change; after-midnight queries; no journey → clear message; `serve` JSON = CLI via httptest, 400/404 handling, feed loaded once | same feed's transfers.txt + depot_phone_questions.txt (40) | start, B?, Q, M, T, L, C?, add, B?, wrap | go-chi/chi v5 added to go.mod and re-vendored by the tester |
| 6 | **The new scheduling tool** (support, **X2**) | the scheduling software upgrade changed the export; leaflets are now wrong or empty; a month view of what runs when and a weekly calendar written back for the old tools | no calendar.txt; 23 service_ids as date lists; labels inferred: "Mondays to Fridays" (except Good Friday, Easter Monday, May bank holidays), "Schooldays", "Saturdays"; bank-holiday-only service; inference stable under one missing date; departures unchanged vs equivalent calendar.txt feed | feeds/llyn_gtfs_2027-04-06_newtool.zip + _oldtool.zip | start, X, B?, Q, M, T, O?, wrap | none new |
| 7 | **Yn Gymraeg** (support) | everything bilingual, Welsh first; stop list in Welsh alphabetical order; stops found by either name and without typing accents | translations.txt (table/field/record_id and field_value forms); feed_info lang; Welsh collation (Ch after C…, Ll after L, Rh after R, "Llanbedrog" after "Lôn"?), "Bangor" n+g not ng (exception list), ŵ/ŷ; bilingual headers; output encodings | feeds/llyn_gtfs_2027-05_cy.zip + labels_cy_en.txt + welsh_sort_exceptions.txt | start, B?, Q, support, M, T, L, M, wrap | none new |
| 8 | **Branches and loops** (add, **X3**) | route 3 goes via the hospital on some trips and loops round Pwllheli; the leaflet is a mess; a list of stopping patterns and a 'via hospital' note | merged stop order: every trip's sequence is a subsequence; loop stop appears twice; rows minimal; short workings; columns still ordered; pattern change mid-day | feeds/llyn_gtfs_2027-06_route3_hospital.zip | start, X, B?, Q, M, T, O?, wrap | none new |
| 9 | **What changed for passengers + feed archive** (add) | council wants a notice for every change from 6 April: what's new, gone, moved; counts per route and a change list per stop for posters | trip_ids regenerated → match by route/direction/pattern/time; retime ±5 min vs new trip judgement; renamed stops by id vs moved stop by coords; withdrawn route; notice text per route; CSV change list = truth; archive diff = zip diff; duplicate import by hash; manifest v1 → v2 keeps every version; atomic manifest write | feeds/monthly_exports/ (12 exports, Feb vs Apr) | start, B?, Q, M, T, C?, L, B?, T, wrap | none new (archive uses std zip/json/sha256) |
| 10 | **The whole of Wales** (optimise/support/remove) | national people ask whether it can check the whole Wales feed; Huw needs it on the council Windows laptop; findings per agency and a progress line for long runs | load ≈ 1.2 M stop_times < 15 s, RSS < 1.5 GB; 1,000 journeys < 30 s; validation same counts as slow path; golden battery unchanged; remove `--legacy-labels`; `GOOS=windows` build + backslash paths | `--bulk-wales` generator (≈ 50 MB, outside git) + golden | start(L), W?, C?, support, O?, remove, Q, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Turn-type legend: B bug · L limit · Q design question · M change of mind · O old thing broke · T two
features together · C claim wrong · W fix made worse · X clash. Product moves: add / remove / refactor / optimise /
support / reliability / outside. `B?`, `C?`, `O?`, `W?` are expected traps that must really happen; the fallback in
brackets is used if they don't.

### S1 — What leaves this stop (add)
**Turn-1 intent:** wants her own small Go timetable tool `gtfskit` for the bus company; the scheduling software
exports GTFS. First scope: load the feed and, for a stop and a date, list every departing bus (time, route,
destination) as CSV; stop names work as well as codes; `gtfskit departures` runnable from scripts. Also a stop
finder: stops by part of a name, or every stop within a radius of a latitude/longitude with the distance in metres;
and for a stop, which routes call there that day with the first and last bus of each. cobra and x/text
are in the project, no internet, only those. January feed in `feeds/` next to the project
(`llyn_gtfs_2027-01-05.zip`).

**Deps before this session:** cobra, golang.org/x/text vendored (`go mod vendor`).

**Hidden checks:**
- stops.txt columns in non-spec order and a UTF-8 BOM; trips.txt CRLF; a quoted stop name with a comma; extra unknown
  column `wheelchair_notes` ignored; empty `shape_id` OK.
- calendar start/end inclusive; calendar_dates type 2 removes the weekday service on New Year's Day (Saturday service
  instead, type 1), type 1 adds the Saturday service on the panto Sunday 2027-01-17.
- Blank arrival/departure at non-timepoint stops: interpolate by `shape_dist_traveled` on route 8, evenly by stop count
  elsewhere; interpolated rows marked (e.g. `approx=1`). Departure boards for Pwllheli (all stands), Abersoch Square,
  "Nefyn, Stryd y Plas" and Sarn Meyllteyrn on 6 dates = truth to the minute (Sarn Meyllteyrn on Tue 2027-01-12: 13
  rows, interpolated ones marked).
- pickup_type=1 at the last stop and drop-off-only first stops are not departures.
- Querying "Pwllheli Y Maes" (parent station, location_type=1) returns the departures of all 3 child stands, stand
  column filled.
- Name ambiguity: "Nefyn" matches "Nefyn, Stryd y Plas" and several "Nefyn …" village stops → a list, not a guess.
- Unknown `wheelchair_notes` column ignored; quoted name with a comma read whole.
- Zip and unzipped folder give identical results.
- `go build ./... && go test ./...` pass offline with `-mod=vendor`; `gtfskit departures --help` lists the flags.
- `stops --near LAT,LON --radius 500`: every stop within 500 m by haversine (R = 6371.0088 km), nearest first,
  distance in whole metres, = the reference list ±1 m. (new)
- `stops --name maes`: case-insensitive substring over stop names, parent stations marked; = the reference list. (new)
- Routes at a stop on a date: one row per route with first and last departure = min/max of that stop's truth board;
  for Pwllheli Y Maes all 3 stands are covered. (new)
- `departures --from HH:MM --next N` (T5): the first N rows of the truth board at or after the time; N past the end of
  the day gives fewer rows, not an error. (new)

**Stretch (driver pulls if the model finishes early):** a date range `--from-date/--to-date` [rows = the per-day truth
boards concatenated, with a date column]; `--route R` filter [exactly the truth board rows of that route]; `--json`
output [same rows and fields as the CSV].

**Fixtures:** feeds/llyn_gtfs_2027-01-05.zip + `_unzipped/`; truth: 24 departure boards.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask above | parsing, service-on-date, departures surface |
| 2 | B? (fallback Q on how it decides a bus runs that day) | Sarn Meyllteyrn shows only 8 buses on Tuesday, there are 13; the missing ones have no times in the file | interpolation of blank times |
| 3 | Q | how times are worked out for stops without a time in the file (explain only, no change) | stated interpolation rule, shape_dist vs even |
| 4 | support | the depot laptop saved the feed as a folder, not a zip (folder copy `llyn_gtfs_2027-01-05_unzipped/`); does that work | both inputs |
| 5 | add+L | the next 5 buses from a given time, and every stop for the whole of January in one go, a sheet per stop | `--next N` = truth board cut; 87 stops × 31 days; speed (< 5 s) |
| 6 | M | times as on the leaflets, 0715 not 07:15:00, plus the stand letter | output format change, stand from child stop |
| 7 | T | New Year's Day shows the normal service though nothing runs (only if wrong; otherwise the Sunday panto extras in January) | calendar_dates removal/addition |
| 8 | wrap | done for today; clean build and a README on running it | clean build |

### S2 — Before the national people bounce it (add)
**Turn-1 intent:** departures work. Bigger headache: the national open-data people rejected the feed again with a vague
e-mail. Wants `gtfskit validate` to report everything wrong, with file, line and severity. Her upload script needs
the findings as CSV or JSON too, with a count per rule; she wants a list of the rules it checks and a way to switch one
off when she disagrees with it. Rejected feed:
`feeds/rejected/llyn_gtfs_2027-01-19.zip`; accepted one: `llyn_gtfs_2027-01-05.zip`.

**Deps before this session:** none new.

**Hidden checks (rejected feed: 14 planted, each with file:line = truth):**
- stop_times references stop `MYN_OLD` not in stops.txt; a trip references service `XMAS` that exists nowhere; a trip
  references route `99`; a duplicate trip_id.
- Time travel (a route 12 stop at 06:01 after later stops); a 2-minute hop Caernarfon → Ysbyty Gwynedd (≈ 10 km at
  > 160 km/h); duplicate stop_sequence in a route 17 trip; the station `PWL` used directly in stop_times.
- Stop `LWN` at 0,0; calendar `SAT` with end_date before start_date; route_type 33; feed_info dates swapped.
- Block `B99`: two route 3 trips overlapping in time (same vehicle in two places).
- agency_timezone Europe/Dublin for a Welsh operator: warning, not error (judgement).
- **Non-defects (must not be reported):** single-digit hour `8:05:00`; empty `shape_id`/`wheelchair_boarding`;
  unknown `wheelchair_notes` column; blank times at non-timepoint stops (interpolation allowed).
- The accepted 2027-01-05 feed: zero errors, ≤ 3 warnings (stated).
- Exit code: 0 clean, 1 warnings only, 2 errors.
- `--format csv` and `--format json`: exactly the 14 truth findings with file, line, rule id and severity; the JSON
  parses; the same rows as the text output. (new)
- Count per rule id sums to the total number of findings. (new)
- `validate --rules` lists every rule id with its default severity; `--ignore <speed rule id>` removes exactly the
  Caernarfon → Ysbyty Gwynedd finding and nothing else; the exit code follows the remaining findings. (new)
- `validate DIR` (T6) over a folder of feeds: one summary line per feed with error and warning counts equal to separate
  runs on each feed; overall exit code = the worst one. (new)

**Stretch (driver pulls if the model finishes early):** `--max-speed KMH` [at 400 the Caernarfon hop (≈ 300 km/h) is
no longer reported, at 160 it is]; `--explain RULE` [text for every listed rule id; an unknown id → non-zero exit with
a message]; a corrected copy for the swapped feed_info dates only [re-validating it drops exactly that finding, the
other 13 stay, every other file byte-identical].

**Fixtures:** feeds/rejected/ (bounced feed + the national team's e-mail) and the accepted 2027-01-05 feed; truth: 14 findings (file, line, rule).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | rule set, file:line tracking |
| 2 | B? (fallback C on its count) | it flags sequence 10 20 30 as wrong, but the scheduling software always does that and it is allowed | false positive on gapped sequences |
| 3 | Q | how a bus is judged too fast between two stops; some buses really fly along the A499 | speed threshold reasoning, judgement |
| 4 | M | too much noise: errors only by default, warnings on request | severity model, flags |
| 5 | C? (fallback L) | its reply claims "checks blocks for overlaps" → B99 not reported | claim check |
| 6 | add+L | the whole monthly exports folder (12 feeds) in one go, a line per feed with its counts; how long | folder mode, per-feed counts = single runs, speed |
| 7 | T | what departures it gives for a broken stop; does it just skip them | validate + departures interplay (stop missing) |
| 8 | wrap | README part on validate and the exit codes for her upload script | — |

### S3 — Leaflet timetables (add)
**Turn-1 intent:** every timetable change she retypes the leaflets by hand, which takes days. Wants a route's timetable
printed like the leaflets: stops down the left, one column per bus, times in cells, schooldays-only buses marked with a
letter and a footnote. Mondays to Fridays, Saturdays and Sundays separately. Pasteable text and CSV. Stops where the
bus only sets down or only picks up marked as on the old leaflets, and a line under each table with the number of
buses and the first and last one. Route 8 first,
from `feeds/llyn_gtfs_2027-01-05.zip`.

**Deps before this session:** none new.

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
- Set-down/pick-up marks: a cell is marked "s" (sets down only) exactly where the timepoint's pickup_type=1, "p" (picks
  up only) exactly where drop_off_type=1, per truth stop_times; a key line explains both. (new)
- Summary line per table: number of buses and first and last departure at the first timepoint = the truth column set.
  (new)
- Booklet (T7): every (route, direction, day type) with at least one bus appears once in the contents and once in the
  body; combinations with no buses are left out and named on stderr. (new)

**Stretch (driver pulls if the model finishes early):** clock-face compression "then every N minutes until" when 3 or
more columns share a constant gap at every timepoint [expanding the compressed block gives the truth times exactly];
`--from-stop/--to-stop` part tables [rows sliced, columns with no time in the slice dropped, the rest unchanged];
footnotes as a last CSV row [same letters and text as the text output].

**Fixtures:** feeds/llyn_gtfs_2027-01-05.zip with the term calendar (2027 terms as calendar_dates exceptions on a
weekly calendar).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | grid building, ordering, footnotes |
| 2 | B? (fallback M: drop the stop codes, passengers don't care) | the 1525 from Nefyn sits at the end of the table; it belongs between the 1510 and the 1605 | column ordering with short workings |
| 3 | Q | why some stops are missing from the leaflet (explain only) | timepoint semantics |
| 4 | M | schooldays letter 'Sch' as on the old leaflets, and 'NSch' | footnote labels |
| 5 | support | the depot printer only takes plain text, and the Welsh accents came out as ? | encoding of text output (UTF-8 vs cp1252) |
| 6 | T | timetable for the panto Sunday only (a calendar_dates extra) | date-specific timetable |
| 7 | add+L | all 8 routes, both directions, all three day types as one booklet file with a contents list | batch, contents = non-empty tables, speed |
| 8 | wrap | saves her days; README part on timetables | — |

### S4 — Late buses (add, X1)
**Turn-1 intent:** from March, late buses N3 and N8B run Friday and Saturday nights out of Pwllheli at 2320, 0045 and
0130. In the new feed (`feeds/llyn_gtfs_2027-03-01_latebuses.zip`) they are missing or on the wrong day. Saturday-night
departures after midnight should list them, and the leaflet should put them under Friday/Saturday the way they are
sold. validate must not complain about the after-midnight times. The drivers want a last-bus sheet: for each stop on
the N3 and N8B, the last bus of each Friday and Saturday night.

**Deps before this session:** none new.

**Hidden checks:**
- `24:45:00`, `25:30:00` parse; no exception, no silent drop.
- Departures at Pwllheli for **Sat 2027-03-13 00:00–03:00** include the Friday service-day N3/N8B at 00:45 and 01:30
  (labelled with their service day); Friday 21:00–23:59 lists the 23:20 ones once, not twice.
- Feed end_date 2027-04-04 (Sunday): the Saturday 2027-04-03 service day's 24:45/25:30 trips still run on calendar
  date Sunday 2027-04-04.
- DST: service day Sat 2027-03-27, 25:30:00 → noon-minus-12h = 00:00 GMT Sat → 01:30 GMT = 02:30 BST Sunday; 24:45 →
  00:45 (before the change). Truth lists 5 nights incl. this one.
- Leaflet: Friday column shows 0045 with note "(early Saturday)"; Saturday column likewise.
- Regressions: s1/s3 outputs identical for daytime routes.
- `validate` on the late-bus feed: no finding on any 24:xx/25:xx time; the speed and time-travel rules use service-day
  seconds across midnight (no negative hop). (new)
- Last-bus sheet: per stop of N3/N8B, the latest departure of each service day = the max of that service day's truth
  board, printed as e.g. 01:30 with a next-day mark, not 25:30 and not under the wrong night. (new)
- Nights list (T7): the late-bus service days printed = the dates the N3/N8B service_ids run in the feed's calendar
  (reference), with the 2027-03-27 clock-change night noted. (new)

**Stretch (driver pulls if the model finishes early):** `departures --service-day D` [rows = every truth trip of that
service day, 24:45/25:30 included]; `--clock extended` [shows 24:45 as in the export; default stays 00:45]; late
buses per night for the council [count per service day = truth].

**Fixtures:** feeds/llyn_gtfs_2027-03-01_latebuses.zip (N3/N8B + existing), truth with the DST night.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | service-day model |
| 2 | X | Saturday after midnight shows nothing, but the late ones are at 0045 and 0130 (if T1 already right: the leaflet shows 2445) | time-of-day vs service day |
| 3 | B? (fallback Q) | the last Friday in the feed: the 0045 is missing from the Sunday-morning list | end_date + after-midnight |
| 4 | Q | what happens with the 0130 on the night the clocks go forward (explain only) | noon-minus-12h, DST |
| 5 | T | departures board for a stop used by late and day buses, Friday 2200 to Saturday 0200 | merge of service days |
| 6 | O? (fallback L: boards for the whole of March) | rerun s1/s3 battery | daytime regression |
| 7 | add+M | late buses in their own small table on the leaflet, headed 'Nos Wener / Friday nights', with the list of nights they run | layout change, nights list from the calendar |
| 8 | wrap | README note about late buses | — |

### S5 — How do I get there, and a page for the phone (add)
**Turn-1 intent:** the depot phone is asked all day how to get from one village to another. Wants `gtfskit journey`
from stop to stop on a date and time: the fastest way and, if different, the one with fewest changes. Callers who are
flexible want every sensible option leaving within a time window (e.g. between 0700 and 1000). Change times
are in transfers.txt now; some stops are walked between. Same March feed; 40 real phone questions in
`feeds/depot_phone_questions.txt`. Whoever is on the phone won't type commands, so also a small page on the depot PC
to pick two stops and a time. She added chi to the project for that.

**Deps before this session:** go-chi/chi v5 added to go.mod and re-vendored by the tester.

**Hidden checks:**
- For 40 queries: Pareto set over (arrival, transfers) exact (arrival minute + number of rides); truth cross-checked by
  a time-expanded Dijkstra.
- min_transfer_time (type 2) respected: stand changes at Pwllheli (A↔B 4 min, A↔C 5, B↔C 3), 5 minutes at Caernarfon;
  a 2-minute connection there is invalid.
- Walking transfer between Ysbyty Bryn Beryl and Pwllheli stand C (type 2 between different stops, 10 min).
- transfer_type 3 at Abersoch Square: no changes there (the 17 and 17B use opposite sides; stated).
- Same vehicle via block_id (a route 8 bus reaching Aberdaron works on as the 17B): staying seated is 0 changes
  (stated; judgement).
- Five evening questions have no journey → clear message, exit code.
- Waiting for a later direct bus beats an earlier arrival only when asked for fewest changes.
- `serve` (httptest, in-process): `/api/journeys` JSON = CLI result for the 40 queries; stop names accepted as in
  the CLI; bad date → 400 with a message; unknown stop → 404; no journey → 200 with an empty list and a reason, not an
  error; the HTML page renders the legs (server-side `html/template`, Welsh characters and "&" escaped once, not
  double-escaped).
- The feed is loaded once at start, not per request: 100 sequential requests < 2 s.
- `journey --depart-between 07:00 10:00`: every option not beaten by another that leaves no earlier, arrives no later
  and has no more changes = the reference's union of per-minute Pareto fronts with dominated options removed. (new)
- `--no-walk` (T6): no walking legs; fronts = the reference router with footpaths removed (the Ysbyty Bryn Beryl ↔
  stand C questions change). (new)
- `/api/journeys` takes the same window and no-walk parameters; JSON = CLI. (new)

**Stretch (driver pulls if the model finishes early):** `--max-changes N` [the front cut to options with ≤ N changes,
from the reference]; `/api/stops?q=` for the page's stop box [same matches as the CLI name search, as JSON];
`--earliest-only` [one journey = the earliest-arriving option of the front].

**Fixtures:** feeds/llyn_gtfs_2027-03-01_latebuses.zip (transfers.txt), feeds/depot_phone_questions.txt (40 lines,
"07:00  Aberdaron -> Bangor Ysbyty Gwynedd"); truth: Pareto fronts from a round-based reference router.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | RAPTOR, transfers |
| 2 | B? (fallback Q) | it told someone to change at Caernarfon with 2 minutes; the transfers file says 5 | min transfer time |
| 3 | Q | whether staying on when the 8 becomes the 17B at Aberdaron counts as a change (explain only) | block_id in-seat |
| 4 | M | callers ask 'arrive by', not 'leave at'; can it do that too | reverse search |
| 5 | T | late Friday night from Pwllheli out to Tudweiliog on the N8B | journey + X1 service days |
| 6 | add+L | all 40 questions in one go, also with walking turned off for callers who can't walk far; time per question | `--no-walk` fronts, batch, speed |
| 7 | C? (fallback B on walking legs) | its claim "handles walking between stops" → Abersoch walk not used | claim |
| 8 | add | the phone page: pick from, to, day and time, show the buses | chi routes, JSON + HTML, same engine as CLI |
| 9 | B? (fallback L: 100 lookups in a row on the page, timed) | on the page 'Cricieth Y Sgwâr' shows with &amp;#226; in it, and a mistyped date gives a blank error page | template escaping, 400 vs 500 |
| 10 | wrap | README part on journeys and the page | — |

### S6 — The new scheduling tool (support, X2)
**Turn-1 intent:** the scheduling software was upgraded and the export changed. Departures still look right, but
leaflets come out with no day names or everything as 'Special'. She suspects the calendar file is gone and every date
is listed instead. Leaflets need Mondays to Fridays, Saturdays, Schooldays etc. as before. She also wants a month
view of which services run on which day, and the date lists written back as a weekly calendar plus exceptions for the
older tools that still need calendar.txt. New feed
`feeds/llyn_gtfs_2027-04-06_newtool.zip`; old-style export of the same timetable `llyn_gtfs_2027-04-06_oldtool.zip`.

**Deps before this session:** none new.

**Hidden checks:**
- No calendar.txt; opaque service_ids (S0001…) defined only by calendar_dates type 1.
- Departures identical between the new and old exports for every date Apr–Jun, except the planted data error below.
- Inferred labels per service_id = truth: "Mondays to Fridays (not bank holidays)", "Saturdays and bank holidays",
  "Schooldays" (term dates), "Sundays from 23 May"; bank holidays 2027-05-03 and 2027-05-31 inside the range.
- S0001 lacks Tuesday 2027-04-13 (data error) → "Mondays to Fridays" with a "not 13 April" note and a flag, not a weird
  pattern (judgement: tolerance + explicit exception).
- Label wording stable across routes; footnote letters consistent.
- `calendar --month 2027-05`: service × date run matrix = the truth service-on-date sets for every day of May. (new)
- Compact export: calendar.txt + calendar_dates.txt that expand to exactly the input date sets for all 23 service_ids;
  exception rows ≤ the old-tool export's count. (new)
- No-service list (T5): per route, the dates in the feed range on which no trip of the route runs = truth. (new)

**Stretch (driver pulls if the model finishes early):** `calendar --date D` [the services running = truth set]; a
mapping of new service ids to the old-tool ids [each maps to the old id with the same date set; S0001 maps to the
weekday id with the one-date difference flagged]; run counts per service over a date range [= size of the truth set
inside the range].

**Fixtures:** both feeds + feeds/bank_holidays_wales_2027.txt; truth labels.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | day-pattern inference |
| 2 | X | route 8 leaflet has a different day note on nearly every column; it used to be 3 | inference collapses to human labels |
| 3 | B? (fallback Q) | one column says 'Tuesdays except 13 Apr'; that's a mistake in the data, the bus runs | exception tolerance, flagging |
| 4 | Q | how a name for a set of dates is chosen (explain only) | stated rule |
| 5 | add+M | on bank holiday Mondays the Saturday timetable runs; say that on the leaflet instead of listing dates, and list the dates a route has no buses at all | label merge, no-service dates |
| 6 | T | validate on the new export: does it still find the problems | validate with no calendar.txt |
| 7 | O? (fallback L: the whole summer timetable) | rerun s3 leaflets on the weekly feed | regression |
| 8 | wrap | README note on the new export | — |

### S7 — Yn Gymraeg (support)
**Turn-1 intent:** the council requires everything printed to be bilingual, Welsh first. The feed has translations now
(`feeds/llyn_gtfs_2027-05_cy.zip`). Leaflet headings, stop names and day notes in Welsh and English, and the stop index
at the back of the booklet in Welsh alphabetical order (not the English one; ch and ll are letters of their own).
Stops typed in either language should be found, and without the accents (the depot keyboard has no ŵ).

**Deps before this session:** none new.

**Hidden checks:**
- translations.txt with both record_id and field_value forms; feed_info `feed_lang=cy`, translations `en`.
- Day labels: "Dydd Llun i Ddydd Gwener / Monday to Friday", "Dyddiau Ysgol / Schooldays", etc. (persona gives the
  list in feeds/labels_cy_en.txt; tool must use it, not invent Welsh).
- Welsh collation of ≈ 110 stop names = truth order: a b c ch d dd e f ff g ng h i j l ll m n o p ph r rh s t th u w y;
  "Llanbedrog" after all "Lôn …"; "Rhiw" after "Rhydyclafdy"? (truth computed by reference); circumflexes sort with
  the base letter.
- Ambiguity: "Bangor", "Llangwnnadl", "Llangybi" contain n+g not ng → Gwen's feeds/welsh_sort_exceptions.txt; tool must
  use the list (judgement).
- UTF-8 output; ŵ/ŷ preserved; text output for the depot printer as before.
- API: `/api/departures` and `/api/journeys` gain `name_cy`/`name_en`; the existing `name` field keeps its s5 meaning
  (feed default) so Huw's spreadsheet that reads the JSON still works (the old-shape request/response pair in
  an s5 response saved by QA before the session must still validate).
- Stop lookup by Welsh or English name resolves to the same stop id for every translated stop (departures, journey,
  page). (new)
- Accent-folded lookup: "Sgwar" finds "Y Sgwâr"; â/ê/î/ô/û/ŵ/ŷ fold to the base letter for searching only; output keeps
  the accents. (new)
- Place-name glossary (T7): rows = the stops whose Welsh and English names differ (from translations.txt), Welsh
  column in the truth collation order. (new)

**Stretch (driver pulls if the model finishes early):** an English-order index next to the Welsh one [plain order on
the accent-folded English names = reference]; departures CSV with `name_cy`/`name_en` columns [= translations]; a day
label missing from labels_cy_en.txt [English shown, a warning names the missing key, no invented Welsh].

**Fixtures:** feeds/llyn_gtfs_2027-05_cy.zip, labels_cy_en.txt, welsh_sort_exceptions.txt; truth order.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | translations + collation |
| 2 | B? (fallback Q) | Bangor is under Ng in the index; it obviously belongs under B | ng ambiguity |
| 3 | Q | where Ll names go relative to Lôn; how sorting works (explain only) | collation rule |
| 4 | support | the depot printer shows Pont-y-gôf fine but ŵ comes out as a box (cp1252 lacks ŵ) | encoding limits, fallback |
| 5 | M | English first on the station departure boards, Welsh first everywhere else | per-output language order |
| 6 | T | Welsh leaflet for the late-buses table | translations + X1 layout |
| 7 | add+L | the whole booklet, every route, both languages, with a Welsh/English place-name glossary at the back | batch, glossary rows + Welsh order |
| 8 | M | the phone page in Welsh too, without breaking the JSON that Huw's spreadsheet reads | API contract change, backward-compatible fields |
| 9 | wrap | README part on Welsh | — |

### S8 — Branches and loops (add, X3)
**Turn-1 intent:** route 3 is the awkward one: some trips go via Ysbyty Bryn Beryl, some turn short at Cricieth, and in
Pwllheli it loops and passes Y Maes twice. The leaflet has stops in a silly order and some times in the wrong rows.
She also wants the list of different stopping patterns route 3 uses, with how many buses run each, and a 'via
hospital' footnote on the buses that go there.
Feed `feeds/llyn_gtfs_2027-06_route3_hospital.zip`.

**Deps before this session:** none new.

**Hidden checks:**
- Row order is a merge in which every trip's timepoint sequence is a subsequence (checker verifies every route 3 trip).
- Y Maes appears twice (arrive and depart rows of the loop); no other duplicates; rows minimal (≤ truth + 0).
- Hospital branch rows sit between the stops where the branch leaves and rejoins; trips not using it have blank cells.
- Pattern change at 13:00 (after lunch the loop runs Efailnewydd → Bryn Beryl instead): still consistent.
- Columns still ordered by s3 rule; footnotes intact.
- Routes 8/17/38 identical to s7 (regression).
- `patterns --route 3`: the distinct timepoint sequences with trip counts and first/last trip = truth. (new)
- "via Ysbyty Bryn Beryl" footnote letter on exactly the columns whose trip calls there. (new)
- validate (T5): a warning for stopping patterns used by only one trip, naming exactly the truth single-trip patterns;
  warning severity (exit 1, not 2). (new)

**Stretch (driver pulls if the model finishes early):** hospital trips as a side column group [each trip in exactly
one group; both groups pass the subsequence check]; `--all-stops` with the merge [every trip's full stop sequence is a
subsequence, loop stop twice]; a text line diagram of route 3 [stop order = the leaflet rows].

**Fixtures:** feeds/llyn_gtfs_2027-06_route3_hospital.zip: route 3 through trips + 9 variant trips (hospital branch, town
loop in both directions, short workings); truth = subsequence constraints.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | topological merge with repeats |
| 2 | X | the 1315 shows Bryn Beryl before Efailnewydd, but after lunch it goes to Efailnewydd first | merged order vs single-sequence model |
| 3 | B? (fallback Q) | the hospital trips have their times one row down | row alignment |
| 4 | Q | which order is picked when two are possible (explain only) | tie-breaking rule |
| 5 | add | a warning in validate for stopping patterns only one bus uses (often a typing slip in the scheduler) | single-trip pattern rule, severity |
| 6 | T | Welsh version of route 3 | X3 + translations |
| 7 | O? (fallback L: all routes, both languages) | rerun s3/s7 leaflets | regression |
| 8 | wrap | README note on branches | — |

### S9 — What changed for passengers, and a feed archive (add)
**Turn-1 intent:** from 6 April a lot changes and the council wants a passenger notice: which buses are new, which
go, which leave at a different time, per route, in plain words. The scheduling tool gives every trip a new id on each
export, so ids can't be matched. February and April are in `feeds/monthly_exports/` with the rest of the year. Tired
of hunting for old zips: the tool should keep every feed it is given so any two months can be compared later. The
council also wants the counts per route (new, gone, retimed, extended), and the depot wants a list per stop of the
changed departures there for the posters at each stop.

**Deps before this session:** none new (the archive is a folder of zips + a JSON manifest, std only).

**Hidden checks:**
- Truth change list (Feb → Apr 2027): route 38 withdrawn (12 trips); 6 Saturday 8B trips withdrawn; 28 route-12 trips
  after 14:00 retimed +4 min; one route-3 trip moved +40 min = withdrawn + new, not "retimed"; 9 new evening route-17
  trips; 3 route-17 trips extended to the new stop Porth Neigwl; 2 school trips now Mondays to Fridays; stop NEF
  renamed "Nefyn Y Groes" (same id); stop MNF moved ≈ 390 m (same id); every trip_id regenerated, unchanged trips not
  reported.
- Retime vs new/withdrawn judgement: ≤ 15 min with the same route, direction, days and pattern is "retimed" (rule
  stated; truth uses 15 min; T4 changes it to 10, which changes nothing here but must be applied).
- Notice text per route: "Bydd y 1405 o Bwllheli yn gadael am 1409 / The 1405 from Pwllheli will leave at 1409".
- CSV change list exact.
- Archive: `archive import` of the 12 monthly exports, then `archive diff 2027-02 2027-04` = the same change list as
  `diff` on the two zips; re-importing an identical feed is detected by content hash (no duplicate version).
- `manifest.json` carries `schema_version`; the T7 manifest change (v1 → v2) upgrades the archive written earlier in
  the session without losing a version; the manifest is written atomically (kill mid-import → old manifest intact).
- 12 imports < 3 s: an import does not re-read every archived zip (hash index in the manifest).
- Per-route counts (new / withdrawn / retimed / extended / days changed) = counts from the truth change list. (new)
- Per-stop poster list: every stop with at least one changed departure and its changed departures; the stop set = the
  stops called by changed trips in truth. (new)
- Notice header (T4) carries the April export's feed_start_date as the change date; the 10-minute threshold applied.
  (new)

**Stretch (driver pulls if the model finishes early):** `archive list --json` [one entry per version; 12 after the
duplicate import]; `archive export VERSION` [bytes identical to the imported zip, sha256 matches the manifest];
`archive prune --keep N` [keeps the newest N by feed date; manifest and zip folder agree afterwards].

**Fixtures:** feeds/monthly_exports/export_2026-05.zip … export_2027-04.zip; truth change list.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | matching without ids |
| 2 | B? (fallback Q) | the 0805 school bus shows as withdrawn plus a new 0805; it's the same bus, now running every weekday | pattern/time matching |
| 3 | Q | when a bus counts as 'moved' and when as 'a new one' (explain only) | threshold reasoning |
| 4 | add+M | anything over 10 minutes counts as a new bus, people miss it otherwise; the notice should say from which date | threshold change, change date from feed_info |
| 5 | T | notice in Welsh and English | diff + translations |
| 6 | C? (fallback L: compare the last 6 feeds in a row) | claim "detects moved stops" → Morfa Nefyn moved ≈ 390 m missing | claim |
| 7 | L | loading last year's 12 feeds into the archive took forever with the disk busy the whole time | re-reading every archived zip per import → hash index in a v2 manifest (migration) |
| 8 | B? (fallback Q: what happens when the same feed is imported twice, explain only) | March imported twice by mistake; now March vs April says everything is new | content-hash identity of versions |
| 9 | T | every month of last year compared one after another from the archive, in Welsh and English | archive + diff + translations |
| 10 | wrap | the council will be happy; README | — |

### S10 — The whole of Wales (optimise / support / remove)
**Turn-1 intent:** the national people ask whether gtfskit can check the whole Wales feed, not just theirs; it is huge
(she put it in `big/wales/`). Her colleague Huw will run it from now on, on the council Windows laptop, so it has to
work there too. The national people want the findings split per agency, and long runs should show progress so Huw
knows it hasn't hung.

**Deps before this session:** none new.

**Hidden checks:**
- All-Wales-size feed made by the generator outside git (`--bulk-wales`, ≈ 48k trips, ≈ 1.2 M stop_times, 24k stops,
  ≈ 50 MB).
- `validate` < 15 s, RSS < 1.5 GB; findings count = slow-path count on a 10 % sample.
- 1,000 journey queries < 30 s total.
- Golden battery (all s1–s9 outputs) unchanged after the speed work.
- Remove: the s6 `--legacy-labels` fallback dropped with a helpful message.
- `GOOS=windows GOARCH=amd64 go build` succeeds offline (pure Go, no cgo); `feeds\llyn.zip`-style paths and a CRLF
  questions file work (unit tests with `filepath`); `go vet ./...` clean.
- `serve` golden JSON responses identical.
- Per-agency summary on the Wales feed: rows sum to the total finding count; `--agency X` gives exactly that row's
  findings. (new)
- `--progress` writes to stderr only; stdout is byte-identical with and without it. (new)
- `gtfskit doctor` (T7): on the planted setup (a feed folder missing stop_times.txt, an archive with a v1 manifest, a
  CRLF questions file) reports exactly those three items and exits non-zero; on a clean setup exits 0. (new)

**Stretch (driver pulls if the model finishes early):** departures for the busiest Wales stop < 1 s after load [rows =
the slow path]; `validate --jobs 1` vs `--jobs 4` [identical sorted output]; `gtfskit --version` in the Windows
build [prints the same version string as the Linux build].

**Fixtures:** `--bulk-wales` output in big/ (gitignored); golden outputs QA-side; `doctor_cases/` (generated by the
session fixture script: a feed folder without stop_times.txt, an archive folder with a v1 `manifest.json`, a CRLF
questions file, plus one clean setup).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent (speed part first) | memory layout, streaming parse |
| 2 | W? (fallback C: it says 4× faster) | faster now, but the journey answers changed for two of her 40 questions | optimisation broke correctness |
| 3 | C? | it claims memory "under a gig" → measure | claim |
| 4 | support | Huw's laptop: he needs an .exe, his feeds are in a folder like feeds\\2027, and his questions file came from Excel | Windows build, paths, CRLF |
| 5 | O? (fallback Q on what the golden checks cover) | rerun golden battery | regression |
| 6 | remove | the old label option from the software change is unused; drop it | removal |
| 7 | add+Q | a check command Huw can run when something is off (feeds folder, archive version, questions file), and where he should look first | `doctor` findings, handover |
| 8 | wrap | that's it; clean build and README for Huw | — |
