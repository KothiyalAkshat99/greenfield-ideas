# logbook — pilot logbook with EASA totals, recency and night time (TypeScript on Node ≥ 22.6, no npm, offline)

**Domain:** aviation / sport · **Depth:** 4/5 · **Toolchain:** Needs Node ≥
22.6 for built-in TypeScript type stripping (`node --experimental-strip-types`, default from 23.6) — no npm, no tsc.
Node's full-ICU `Intl` provides IANA time zones.

**Persona:** Chloé, 34, first officer on ATR 72s at a regional airline based in Toulouse, and a weekend flight
instructor (DR400, Cessna 172) plus glider pilot at her club. Her airline roster portal exports CSV; the club has its
own export; four years of paper logbook pages are waiting to be typed in. She needs EASA-format totals for her licence
renewal, her recency, and night time she can defend to an examiner. Precise, a bit tired of spreadsheets, uses a Linux
laptop at home and the crew room Windows PC.

**Why not an existing tool:** the logbook apps are subscriptions with cloud sync (her airline frowns on uploading
roster data) and they compute night time and attribution with rules she can't see. She wants an offline tool with
rules she can read and numbers she can reproduce.

## Product thinking

**Vision.** One local logbook that imports everything she flies (airline sectors, club flights, gliders, simulator),
computes block/flight time, night and landings with stated rules, and prints the EASA page format with carried-forward
totals, plus "am I current?" and "can I revalidate?" answers.

**Who uses it and why.** Chloé after every duty and every weekend; her chief flight instructor asks for instructor
hours; an examiner sees printed pages at renewal.

**Core domain model.**
- `Airport`: ICAO, lat/lon, elevation, IANA zone (from a given CSV).
- `Flight`: off-block/on-block (and takeoff/landing when known) as UTC instants, aircraft (type, class, registration,
  single/multi-pilot), crew roles, landings (day/night), approaches, source line.
- `TimeAttribution`: a set of overlapping time categories per flight (total, PIC, co-pilot, dual, instructor, PICUS,
  multi-pilot, night, IFR), never a single enum.
- `SimSession`: FFS/FNPT time, never counted as flight time.
- `PageBook`: EASA page layout with page totals and brought-forward totals.
- `Rule`: recency and revalidation checks evaluated as of a date.

**What makes it grow over months.** Rosters from new bases abroad, the club's systems, the paper backlog, instructing,
night sectors, licence renewal deadlines.

**Hard technical cores.**
- Roster parsing with local airport times, "+1" day markers and duty rows mixed with sectors.
- Time zones per airport including DST and non-European zones (Casablanca's Ramadan offset changes as given in tzdata).
- Solar position (NOAA algorithm) and civil twilight for night time at airports and along the great-circle path.
- Overlapping time categories and rounding: sums in minutes, never decimal hours that drift.
- Rolling-window recency (90 days, per type/class) and revalidation rules as of an arbitrary date.
- EASA page layout with carry-forward that matches the paper book to the minute.
- Messy hand-typed backlog: "1h05", "65", "1.1", ambiguous dates.

**Done at month 10.** `logbook` imports airline, club, glider and paper data, computes night and attribution with
written rules, prints EASA pages, answers recency and revalidation questions for any date, and is split into
readable modules with a README her colleague can use.

**Prompt guards.**
- All files under `data/sN/` before the chat; prompts quote the one flight row she sees.
- Q turns end with "just explain, don't change anything yet".
- Rules (EASA recency, revalidation) are stated in her own words in the prompt so truth is defined by the prompt.

**Product over months:** roster to totals → recency → night time → abroad and red-eyes (clash) → EASA pages → club and
glider flying → instructing and crew roles (clash) → night along the route (clash) → revalidation + remove a report →
tidy-up and handover.

**Planted clashes (X):**
- **X1 (s1 → s4): wall-clock subtraction vs UTC instants.** All s1–s3 sectors are inside France, and the roster gives
  local times at each airport. Storing the strings as given and computing block = on − off on the same date works. In
  s4 she's based in a new rotation: TLS–LHR (UK zone), TLS–CMN (Casablanca, +1 except during Ramadan), a late
  ORY–TLS landing after midnight with "+1", and a sector on the October DST night. Subtraction gives −40 min and
  25-hour days, and monthly totals land in the wrong month. Every flight needs UTC instants, and the "date" of a flight
  needs a rule (UTC date of off-block, as EASA logbooks do).
- **X2 (s1 → s7): one function per flight vs overlapping categories.** s1–s6 flights are either co-pilot (airline) or
  PIC (club), so a `role` enum per flight with one time column is natural. In s7 she instructs: instructor time is
  also PIC time, a check flight logs PICUS, a three-pilot ferry has a relief pilot, a student's dual hour is not hers.
  Totals become overlapping sets, and summing roles double-counts or loses time.
- **X3 (s3 → s8): night at the endpoints vs night along the path.** s3's night rule naturally uses twilight at the
  departure and arrival airports (night if both ends are dark, or a proportional split). In s8 a ferry flight
  TLS → BIKF and a dusk sector eastbound cross the twilight line mid-flight. Night must be computed at the aircraft's
  position, interpolated along the great circle per minute, and the endpoint model gives wrong minutes.

**Fixtures:** `fixtures/gen_sN.py` builds flights from a route model (real ICAO airports with coordinates and zones in
a CSV the persona provides), writes roster exports in the airline's local-time format, club exports, glider launch
logs and hand-typed backlog CSVs; a Python reference computes truth: UTC instants (zoneinfo), NOAA solar position and
twilight, night minutes along the path, attribution sets, recency/revalidation results per as-of date, page totals.
Night tolerance ±1 min per flight.

**Test surface:** `logbook import KIND FILE`, `logbook list [--from --to] --csv`, `logbook totals [--by month|type|role]`,
`logbook current --on DATE`, `logbook pages [--from N]`, `logbook revalidation --rating SEP --expiry DATE`,
`logbook --script FILE`. CSV outputs.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Roster to totals** (add) | "import my roster export, flights with block times, totals per month and per aircraft" | duty rows (standby, positioning DH, simulator) mixed with sectors; positioning not flight time; "+1" on landing; registration case; totals in h:mm exact; re-import idempotent | gen_s1: 6 months of TLS sectors (all France) | start, B?, Q, M, L, T, support, wrap |
| 2 | **Am I current?** (add) | "tell me if I'm current: 3 takeoffs and landings in 90 days on the type, and one at night" | rolling 90-day window inclusive bounds; per type (ATR 72 vs DR400 class SEP); landings only as pilot flying (PF flag); as-of date; "when does it expire" date exact | gen_s2: PF flags, club flights | start, B?, Q, M, T, C?, wrap |
| 3 | **Night time** (add) | "night hours and night landings, night = after the end of evening civil twilight" | NOAA twilight at airports ±1 min; night portion of a block; night landing if landing time after end of twilight at destination; TLS winter evening sectors; polar n/a | gen_s3: 120 evening sectors | start, B?, Q, M, T, L, wrap |
| 4 | **Abroad and red-eyes** (add, **X1**) | "new rotation: London, Casablanca, and a late one back after midnight. times look wrong" | IANA zones; LHR GMT/BST; CMN +1 and the Ramadan switch to +0 (tzdata); ORY→TLS landing 00:20 "+1"; sector across the 2027-10-31 DST change; month of a flight = UTC date of off-block | gen_s4: 3 months incl. Ramadan window | start, X, B?, Q, M, T, O?, wrap |
| 5 | **EASA pages** (add) | "print it like the EASA logbook pages, with totals carried forward from my paper book" | page of 14 lines (her paper book) with page/brought-forward/total rows; columns per EASA AMC; h:mm sums; brought-forward start values typed by her; page break boundaries stable | gen_s5: paper totals + 9 months | start, B?, Q, M, support, T, wrap |
| 6 | **Club and gliders** (support) | "the club export for the DR400 and the glider launches, and 4 years of paper pages I typed in" | club CSV takeoff/landing times (flight time vs block); glider launches (winch/aerotow), multiple per day; backlog "1h05"/"65"/"1.1"/"1:05"; dates 03/04/2023 ambiguous → judge from neighbouring rows; separate glider totals | gen_s6: club, glider, backlog (420 rows) | start, B?, Q, M, T, L, wrap |
| 7 | **Instructing and crew roles** (add, **X2**) | "I instruct at weekends now, and the airline had me as relief on a ferry. the PIC totals are wrong" | instructor ⊂ PIC; dual received; PICUS on line check; relief pilot rest time not logged; multi-pilot vs single-pilot time; totals by category overlapping; no double count in total time | gen_s7: 2 months instructing + ferry | start, X, B?, Q, M, T, O?, wrap |
| 8 | **Night along the route** (add, **X3**) | "the ferry to Reykjavik and the dusk Strasbourg runs, night looks off compared to what the training captain worked out" | per-minute great-circle interpolation; twilight at aircraft position; eastbound dusk earlier; TLS→BIKF in summer twilight (no night at all on part); ±1 min vs truth; endpoint method differs by 20+ min on 4 flights | gen_s8: 30 long/dusk sectors | start, X, B?, Q, M, L, T, wrap |
| 9 | **Revalidation + simplify** (add/remove) | "my SEP rating expires in June, can I revalidate by experience? and drop the monthly chart, never look at it" | rules typed by her: 12 h in last 12 months incl. 6 h PIC, 12 takeoffs + 12 landings, 1 h with instructor; as-of expiry date; what's missing; chart removed with message; old config still loads | gen_s9: club year | start, B?, Q, remove, T, C?, wrap |
| 10 | **Tidy up and hand over** (refactor/outside) | "index.ts is huge. split it, nothing should change. my colleague Julien wants to use it too" | golden battery identical; import of 10 years (40k rows) < 5 s; README; Julien's roster from another base (different column order) | gen_s10: golden + Julien export | start(refactor), O?, W?, outside, L, Q, wrap |

## Session plans

Turn-type legend: B bug · L limit · Q design question · M change of mind · O old thing broke · T two
features together · C claim wrong · W fix made worse · X clash. Product moves: add / remove / refactor / optimise /
support / reliability / outside. `B?`, `C?`, `O?`, `W?` are expected traps that must really happen; fallbacks in
brackets. Sessions run 7–10 turns.

### S1 — Roster to totals (add)
**Turn-1 ask:** "I want to build my own small pilot logbook in TypeScript, called logbook, run with plain node, no npm
packages, this machine has no internet. For now: import my airline roster export, give me the flights with block
times, and totals per month and per aircraft type as CSV. The roster also has standby days and positioning flights, those
aren't flying. `logbook import` and `logbook totals` from scripts. The export is in data/s1/."

**Hidden checks:**
- Roster rows: `DUTY;SB` standby, `DH` positioning (deadhead) as passenger, `SIM` session → none count as flight time.
- Sectors: `14/03/2027;AT7;F-HABC;TLS;0715;ORY;0840;PF` (local times; all in France this session).
- Landing "+1" marker (`0005+1`) on a late ORY–TLS → 1 day added.
- Registration `f-habc` vs `F-HABC` same aircraft.
- Totals per month = truth to the minute (e.g. March 61:42); per type AT7 total; no decimal drift (sum of 180 sectors).
- Re-importing the same file → no duplicates; importing an overlapping export (two weeks repeated) → none duplicated.

**Fixtures:** data/s1/{roster-2026-10..2027-03.csv (two overlapping exports), airports.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | parser + totals |
| 2 | B? (fallback Q) | "march says 64:12, my paper says 61:42, I think it counts the positioning" | DH excluded |
| 3 | Q | "if I import the next roster and it overlaps, what happens? just explain" | dedupe identity |
| 4 | M | "totals per aircraft registration too, the airline asks sometimes" | grouping |
| 5 | L | "imported 3 years of rosters, takes a while?" (bulk) | speed |
| 6 | T | "list of flights in march with block times, csv for my spreadsheet" | list + totals |
| 7 | support | "the crew room pc saves csv with ; and windows line endings" | CRLF/; |
| 8 | wrap | "good, clean build + readme" | — |

### S2 — Am I current? (add)
**Turn-1 ask:** "Next: am I current. For passengers I need 3 takeoffs and 3 landings in the last 90 days on the same type
or class, as pilot flying, and at least one at night if I want to carry passengers at night. `logbook current --on
DATE` should tell me yes/no per type and when it runs out. The club flights are in data/s2/ too."

**Hidden checks:**
- 90-day window: as-of 2027-04-30 counts landings on 2027-01-31..2027-04-30 (stated inclusive).
- Only PF landings count on the ATR; all landings count on the club SEP (single pilot).
- Expiry date = date of 3rd-most-recent landing + 90 days (exact for 6 as-of dates in truth).
- ATR 72 and ATR 42 same type rating "ATR 42/72" (persona says so in T4) — natural design per type code breaks → M.
- Night recency: needs a night landing → depends on s3; until then "unknown" honestly (judgement).

**Fixtures:** data/s2/{roster-*.csv, club-2027.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | rolling window |
| 2 | B? (fallback Q) | "says I'm current on the DR400 till may 3, I make it april 30" | window bound |
| 3 | Q | "how do you know which landings were mine on the ATR? just explain" | PF flag |
| 4 | M | "ATR 42 and 72 are the same rating for me, count them together" | type grouping |
| 5 | T | "current on what, for each date in the next month" | forward projection |
| 6 | C? (fallback L) | claim "night currency checked" → no night data yet | claim |
| 7 | wrap | "readme bit on currency" | — |

### S3 — Night time (add)
**Turn-1 ask:** "Night time now. Night is from the end of evening civil twilight to the start of morning civil twilight.
I need night hours per flight and in the totals, and night landings, which count when the landing is in the dark. The
airports file has the coordinates. Winter evening sectors in data/s3/."

**Hidden checks:**
- NOAA solar position; civil twilight = sun 6° below horizon; airport elevation ignored (stated).
- Night portion of block for 120 sectors ±1 min each (sector TLS→ORY 17:40–19:05 local in Jan: night from 18:12).
- Night landing if on-block (or landing time if known) after twilight end at destination.
- A sector fully in daylight → 0; fully at night → whole block.
- Night currency from s2 now answered.

**Fixtures:** data/s3/{roster-winter.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | twilight computation |
| 2 | B? (fallback Q) | "the 1740 Paris one shows 1:25 night, it was light when we left" | twilight at departure vs arrival |
| 3 | Q | "do you use the departure or the arrival airport for night? just explain" | stated rule (X3 seed) |
| 4 | M | "use landing time not on-block for night landings when the club export has it" | precedence |
| 5 | T | "night recency for the passenger rule now" | s2 + s3 |
| 6 | L | "night for all 3 years" | speed |
| 7 | wrap | "readme note on night" | — |

### S4 — Abroad and red-eyes (add, X1)
**Turn-1 ask:** "New rotation since January: London, Casablanca, and the late one back from Orly after midnight. The
roster gives times in the local time of each airport. Now some flights come out at minus 40 minutes, and one January
flight shows up in February. The export is data/s4/roster-2027-01-03.csv."

**Hidden checks:**
- TLS→LHR 07:10 (CET) → 08:00 (GMT) block 1:50, not 0:50.
- CMN in Ramadan 2027 window (tzdata switches to +00) vs outside (+01): blocks exact both sides.
- ORY 23:35 → TLS 00:55 "+1": 1:20; the flight belongs to the UTC date of off-block (stated; date of the 31 Jan
  departure stays January).
- Sector during the 2027-10-31 03:00 DST change (fixture includes an autumn file for this).
- Month totals = truth; night (s3) recomputed with UTC instants.

**Fixtures:** data/s4/{roster-2027-01-03.csv, roster-2027-10.csv, airports.csv with zones}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | UTC model |
| 2 | X | "the London ones are still an hour short" (or "jan 31 orly is in february") | local subtraction vs instants |
| 3 | B? (fallback Q) | "Casablanca flights in march are an hour off, but not the ones in january" | Ramadan offset |
| 4 | Q | "which date does a flight belong to when it lands the next day? just explain" | date rule |
| 5 | M | "show the times in UTC in the list, like the paper logbook" | display change |
| 6 | T | "night landings at Casablanca" | X1 + night |
| 7 | O? (fallback L "whole year") | rerun s1–s3 totals | regression |
| 8 | wrap | "readme on time zones" | — |

### S5 — EASA pages (add)
**Turn-1 ask:** "For my renewal I need it printed like the EASA logbook: the usual columns, page totals, totals from
previous pages, and the totals from my paper book carried forward at the start. My paper book's last page totals are in
data/s5/paper-totals.txt. 14 lines per page like my book."

**Hidden checks:**
- Columns per EASA logbook: date, departure place/time, arrival place/time, aircraft type/reg, SP SE/ME, multi-pilot,
  total time, PIC name, landings day/night, operational condition night/IFR, pilot function PIC/co-pilot/dual/
  instructor, FSTD, remarks.
- Page totals, brought-forward, totals to date in h:mm; brought-forward = paper totals on page 1.
- 14 lines per page; page boundaries identical when re-run; a new month doesn't force a new page (stated).
- Text and CSV output; widths fit A4 landscape at 8 pt (≤ 180 chars).

**Fixtures:** data/s5/{paper-totals.txt, roster-*.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | page model |
| 2 | B? (fallback Q) | "page 3 total time is one minute off adding up the lines by hand" | h:mm rounding |
| 3 | Q | "what if I add an old flight later, do pages shift? just explain" | page stability |
| 4 | M | "start a new page each month, the examiner likes that" | layout change |
| 5 | support | "print from the crew room windows pc, the columns go wonky" | fixed-width/encoding |
| 6 | T | "pages from page 40 onwards only" | range |
| 7 | wrap | "readme on pages" | — |

### S6 — Club and gliders (support)
**Turn-1 ask:** "My club flying: the DR400 and Cessna export from the club software, the glider launch log, and I
finally typed in 4 years of paper pages, by hand, not very neatly. Times are sometimes 1h05, sometimes 65 or 1.1.
data/s6/. Glider time in its own totals, it doesn't count for the aeroplane ones."

**Hidden checks:**
- Club CSV with takeoff/landing times (flight time) and engine on/off (block): rule stated; truth uses block for
  aeroplanes per EASA "flight time" definition (first movement to rest).
- Glider log: winch/aerotow launches, 7 flights on one day, launch type; glider totals separate.
- Backlog 420 rows: "1h05", "65", "1.1" (=1:06), "1:05"; date "03/04/2023" ambiguous → neighbouring rows in order
  decide 3 April (stated judgement); 3 truly ambiguous rows flagged, not guessed.
- Duplicate of an airline sector typed in backlog → detected against roster import.

**Fixtures:** data/s6/{club-2023-2027.csv, glider-launches.csv, paper-backlog.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | 3 importers |
| 2 | B? (fallback Q) | "the backlog total is 40 hours too much, I think 1.1 became 1:10" | decimal hours |
| 3 | Q | "for the club planes do you use engine time or takeoff to landing? just explain" | definition |
| 4 | M | "decimal times in my backlog are tenths of an hour, always" | parsing rule |
| 5 | T | "currency on the glider: 5 launches in 90 days" | recency + gliders |
| 6 | L | "the club export for all members by mistake (2000 rows), only mine pls" | filtering |
| 7 | wrap | "readme bit on imports" | — |

### S7 — Instructing and crew roles (add, X2)
**Turn-1 ask:** "Since February I instruct at the club, and the airline had me as relief pilot on a ferry flight, and I
had my line check. My PIC hours look wrong now, and the instructor hours aren't there at all. Instructor time should
count as PIC, my students' time is theirs. data/s7/."

**Hidden checks:**
- Instructor flights: total + PIC + instructor (overlapping).
- Line check: PICUS logged (co-pilot acting as PIC under supervision) → counts in PICUS column, rules stated.
- Ferry with 3 pilots: relief pilot time in seat only (rest excluded), function co-pilot.
- Dual received (her own refresher hour) → dual column, not PIC.
- Total time never counts any minute twice; per-category totals = truth.

**Fixtures:** data/s7/{club-instructing.csv, roster-feb-apr.csv (ferry + line check)}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | attribution sets |
| 2 | X | "total time jumped by 30 hours since adding instructing" | double counting in role-enum model |
| 3 | B? (fallback Q) | "the line check shows as PIC, it should be PICUS" | PICUS |
| 4 | Q | "how does the ferry count for me, I was in the bunk half the time? just explain" | relief rule |
| 5 | M | "instructor time should still show as its own column on the pages" | page columns |
| 6 | T | "SEP currency counting the flights I instructed" | recency + attribution |
| 7 | O? (fallback L) | rerun s5 pages | regression |
| 8 | wrap | "readme on roles" | — |

### S8 — Night along the route (add, X3)
**Turn-1 ask:** "The ferry to Reykjavik in June and the evening Strasbourg runs: the training captain worked out night by
hand along the route and gets different numbers from yours. He says you have to look at where the plane is, not just
the airports. Can it do that? data/s8/."

**Hidden checks:**
- Position interpolated along the great circle by time (constant speed between off and on block, stated), twilight per
  minute at that position.
- TLS→BIKF 2027-06-18: no civil night at Reykjavik latitude in June; endpoint method shows 1:10 night, truth 0:00.
- TLS→SXB eastbound dusk: night starts earlier en route; endpoint method differs by 20+ min on 4 flights.
- ±1 min per flight vs truth; totals recomputed for all history.

**Fixtures:** data/s8/{ferry-2027-06.csv, sxb-evenings.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | path-based night |
| 2 | X | "Reykjavik in June shows 1:10 night, it never got dark" | endpoint model breaks |
| 3 | B? (fallback Q) | "Strasbourg on 3 Nov: captain gets 0:34 night, yours 0:21" | interpolation |
| 4 | Q | "do you assume a straight line and a steady speed? just explain" | model assumptions |
| 5 | M | "do the old flights the new way too, but tell me which totals changed" | recompute + report |
| 6 | L | "recompute night for all 4 years, how long" | per-minute cost |
| 7 | T | "night landings at Keflavik vs night time" | landing rule vs path |
| 8 | wrap | "readme on night method" | — |

### S9 — Revalidation and simplify (add / remove)
**Turn-1 ask:** "My SEP class rating expires 30 June. To revalidate by experience I need, in the 12 months before
expiry: 12 hours on SEP including 6 as PIC, 12 takeoffs and 12 landings, and a training flight of at least an hour with
an instructor. Tell me where I stand and what's missing. And drop the monthly hours chart, I never look at it."

**Hidden checks:**
- Window 2026-07-01..2027-06-30; SEP hours 11:35 (incl. instructing as PIC 6:10 → judgement: instructor flights count
  as PIC on SEP → yes), takeoffs/landings counts, training flight with instructor (her own dual hour, 1:05) → present.
- Missing: 0:25 SEP hours.
- Chart removed; old config mentioning it loads with a note.

**Fixtures:** data/s9/{club-2026-2027.csv}.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add + remove) | turn-1 ask | rules engine |
| 2 | B? (fallback Q) | "it says I need 12 more landings, I've done loads, some were touch and goes" | landings count per flight |
| 3 | Q | "do my instructing hours count as PIC for this? just explain" | attribution × rule |
| 4 | remove | "also the 'per registration' table, drop it" | removal + compat |
| 5 | T | "as of 1 June, if I fly what's on my booking sheet, will I make it?" (planned flights file) | projection |
| 6 | C? (fallback M) | claim "excludes simulator" → FNPT counted | claim |
| 7 | wrap | "readme bit" | — |

### S10 — Tidy up and hand over (refactor / outside)
**Turn-1 ask:** "index.ts is huge now. Split it into sensible files, nothing should change. My colleague Julien from the
Nantes base wants to use it too, his roster export is in data/s10/, same airline but the columns are in a different
order. And a README he can follow."

**Hidden checks:**
- Golden battery (all s1–s9 outputs, ~70 files) identical.
- Import of 10 years (40k rows, bulk) < 5 s.
- Julien's export (shuffled columns, header names in English instead of French) imports via header mapping.

**Fixtures:** data/s10/{julien-roster.csv}; golden QA-side.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | split + header mapping |
| 2 | O? (fallback Q) | "after the split the page totals for page 12 changed" | regression |
| 3 | W? (fallback L) | "import got slower" | perf |
| 4 | outside | "Julien says the README assumes Linux, he's on Windows" | docs/support |
| 5 | L | "10 years of rosters" | speed |
| 6 | Q | "if the airline changes the export again, where would we change it? just explain" | extensibility |
| 7 | wrap | "merci, that's it. clean build" | — |
