# chiptime — race timing results engine (C# / .NET 8, no NuGet, offline)

**Domain:** sports events / small business ops · **Depth:** 4/5 · **Score:** 24/25

**Persona:** Yusuf, 41, runs a two-person race timing business in Leeds with his sister Amira. They time about 40
local events a year: parkrun-style 5ks, a 10k, a canal half-marathon, cross-country relays and a summer track
league. Kit: UHF RFID mats at start, split and finish, two readers (a main and a backup). The readers write plain text
logs. The vendor's Windows results software is from 2011, crashes on big fields and can't do relays or series points.
He is fast with spreadsheets, knows the UK Athletics (UKA) rules well and is ruthless about wrong results because
runners complain on Facebook the same evening.

**Why not an existing tool:** The commercial packages are subscription and online-first, and he times in fields with
no signal. The open-source ones are tied to specific hardware. He wants an offline engine fed by the reader's text
logs and his entries spreadsheet, producing results he can defend line by line.

## Product thinking

**Vision.** An offline results engine. It turns raw chip reads and an entries file into correct, explainable results:
gun and chip times, categories, clubs, series, relays. It can re-run any race after corrections and always says why
each runner got the time they got.

**Who uses it and why.** Yusuf on race day, on a laptop in a van; Amira doing corrections the next day; a club
secretary who receives the series tables; later a second timer Yusuf trains.

**Core domain model.**
- `Read` (reader id, antenna, chip, raw timestamp, RSSI).
- `ReaderClock` (offset, drift).
- `Mat` (start/split/finish, position along the course).
- `Entry` (bib, chip assignment over time, name, DOB, gender, club, wave).
- `Wave` (gun time).
- `Passing`: deduped reads per mat per lap.
- `Result` (status FIN/DNF/DNS/DQ, gun, chip, splits, flags).
- `Category` rules (age on race day vs age on 31 Dec, V35/V40…).
- `TeamRule`, `Series`, `Correction` (audited, re-applicable).

**What makes it grow over months.**
- Every event type brings new rules: waves, team scoring, relays, laps, series.
- Kit problems (backup reader with a bad clock, a split mat that died).
- Corrections and disputes.
- Bigger fields (a 9k-runner half).
- Live results on a screen at the finish.

**Hard technical cores.**
- Read dedupe and lap detection: min gap, best-RSSI read, "passed twice" at a lap mat.
- Reader clock offset and drift estimation from shared passings.
- UKA rounding (times rounded up to the next whole second; chip and gun both).
- Ties in places.
- Missing-split estimation versus course-cut detection (judgement: an impossible pace between mats).
- Category assignment rules.
- Team scoring with incomplete teams and runners who don't count.
- Series points with best-N-of-M and ties.
- Relays: chip handover, leg times, team totals.
- Time-dependent bib↔chip mapping.
- Incremental recompute for live results.
- A correction log that replays deterministically.

**Done at month 10.** `chiptime` takes reader logs + entries + an event config and produces results/splits/teams/
series as CSV and printable text. It handles backup readers with clock drift, relays and multi-lap races, chip
reassignments, an audited corrections file and a 30-second live results loop for 10k runners. It has a clean codebase,
a README for the second timer, and one removed scoring option.

**Prompt guards.**
- Turn 1 of each session says the logs and entries are in `events/<race>/` in the project.
- Every race folder is placed in the project before the chat.
- Bug prompts paste the bib, the shown time and the expected time inline.
- Q turns end with "just explain, don't change anything yet".

**Product over months:** finish results → categories + club teams → splits, missing mats, course cuts → corrections
workflow → backup reader with a drifting clock (clash) → series/league → relays + multi-lap (clash) → chip swaps over
the season (clash) → live results + 10k field speed → remove a scoring option + refactor + handover.

**Planted clashes (X):**
- **X1 (s1 → s5): one read stream, one clock.** s1–s4 have one finish reader, so a read's timestamp *is* the time. In
  s5 the main finish reader fails for 6 minutes and the backup reader's log covers the gap. The backup's clock is
  +2.8 s off and drifts 40 ms/hour since its morning sync, so its times must be mapped onto the main clock, estimated
  from runners both readers saw. That breaks "timestamp = time". Readings must also be merged per runner without
  double counting, and every result must say which reader its finish came from.
- **X2 (s1 → s7): one person, one finish.** The model is one entry → one result with one finish time. s7 brings a
  3-leg relay (team of 3 bibs, chip handover at the change zone, team result = sum, leg results too) and a 4-lap
  track 10k (finish mat crossed 4 times; laps before the bell are passings, not finishes). Neither fits "first
  finish-mat read = finish".
- **X3 (s1 → s8): bib = chip = person, fixed.** The entries map bib → chip for the whole file. In s8 the summer
  league reuses chips: chip 4471 is Jo Smith at races 1–3 and Sam Ali from race 4, and two runners swapped bibs on
  race day (a correction with a time window). Series points keyed by chip or bib give points to the wrong person. A
  stable person id and time-bounded assignments are needed.

**Fixtures:**
- `fixtures/gen_sN.py` simulates a race: course, mats, runner pace distributions, wave starts, chip read bursts (3–12
  reads per pass, RSSI shape), missed reads (2 %), ghost reads (chips in the start pen before the gun, spectators'
  bibs near the finish), reader clocks (offset/drift) and a few misbehaving runners (course cut, DNF, early
  starter).
- It writes the reader logs in the vendor format (`READER;ANT;CHIP;YYYY-MM-DD HH:MM:SS.mmm;RSSI`) plus a second
  vendor's CSV in s5, an entries CSV (Excel-saved: cp1252, BOM in some, DD/MM/YYYY dates) and truth.json (true
  crossing times, expected results with UKA rounding, categories, teams, series).

**Test surface:**
- `chiptime results EVENTDIR [--out results.csv]`, `chiptime splits`, `chiptime teams`, `chiptime series SERIESDIR`,
  `chiptime explain BIB` (why this time: which reads, which reader, which rules).
- `chiptime --script FILE` with `load`, `correct`, `results`, `export`, `live` steps; all print CSV.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Finish results** (add) | "reader log + entries → results with gun and chip time, places, CSV" | dedupe bursts (keep first read per pass, min gap 30 s); pre-gun reads in start pen ignored; start-mat read = chip start; no start read → chip = gun (flagged); UKA round up (59:59.01 → 60:00); ties share place; DNS (no reads) vs DNF (start only); unknown chip reported; cp1252 names | canal5k (412 runners) | start, B?, Q, support, B?, M, L, wrap |
| 2 | **Categories + club teams** (add) | "age groups and the club team prize, first 4 runners count, mixed team any gender" | age on race day vs 31 Dec rule per event config; DOB 29 Feb; missing DOB → "Senior" + flag; V35..V70 boundaries; team: first 4 finishers per club, incomplete team not ranked, a runner counts for one team only; "unattached" variants (U/A, n/a, blank) | canal5k + xc-relay-free 10k (690) | start, B?, Q, M, T, C?, wrap |
| 3 | **Splits, missing mats, cuts** (add) | "half marathon has 5k, 10k, 15k mats. show splits, and flag people who cut the course" | missing split estimated only when the surrounding pace is plausible (flag "est."); impossible pace between mats (< 2:30/km) = cut flag, not auto-DQ; split mat dead 9:14–9:21 → 63 estimated, not cuts; chip time to each split; negative split column | canal-half (1,840) | start, B?, Q, M, T, L, wrap |
| 4 | **Corrections next day** (reliability) | "Amira does the fixes next day: wrong bib, DQ, manual time from the stopwatch, someone in the wrong race" | corrections file replayed deterministically; every correction audited; manual time with source; moving a runner between 10k and 5k; re-running gives identical results; a bad correction line → line no. | canal-half + corrections.txt | start, B?, Q, M, reliability, T, wrap |
| 5 | **Backup reader** (support, **X1**) | "main finish reader froze for 6 minutes at the 10k, backup was running. its clock is a bit off" | offset estimated from overlap (+2.8 s, drift 40 ms/h) to ±0.1 s; merged finishes, no doubles; per-result "source reader"; rounding after correction; runners only on the backup placed correctly; refuse when overlap < 20 runners | leeds10k (2,950), 2 readers, 2 vendor formats | start, X, B?, Q, C?, L, wrap |
| 6 | **Summer league series** (add) | "summer league: 6 races, best 4 count, points 100,99,98… per gender" | best-4-of-6; ties in a race share points; tie in series broken by head-to-head then last race (config); missed races; guest runners don't take points; age category for the series = first race | league/r1..r6 | start, B?, Q, M, T, L, wrap |
| 7 | **Relays + laps** (add, **X2**) | "XC relay: teams of 3, each runs a lap. and the track 10k is 4 laps of the field, mat at the finish only" | handover detected by next leg's chip at the change mat; leg times; team total; a leg runner missing reads → leg estimated + flag; lap race: crossing count = laps, early leaver = DNF with laps done; lapped runners; bell lap ignore | xc-relay (88 teams), field10k-laps (140) | start, X, B?, Q, M, T, wrap |
| 8 | **Chips over a season** (support, **X3**) | "we reuse chips. Jo had 4471 in races 1–3, it's Sam's since race 4. and two lads swapped bibs" | time-bounded chip assignments; bib swap correction with a window; series points move to the right person; person id stable across name spelling ("Jon"/"Jonathan" same DOB + club) — judgement: merge only with confirmation file | league r1..r6 + assignments.csv | start, X, B?, Q, M, C?, wrap |
| 9 | **Live results + big field** (optimise) | "the city half has 9k runners. I want results on a screen at the finish, updating every 30 s" | incremental: tail logs, recompute < 1 s per tick for 9k; final == batch results byte-identical; RSS < 300 MB; partial last line in a growing log; reader restarts mid-race (log reset) | city-half (9,200), growing log replay | start(L), W?, C?, B?, Q, O?, wrap |
| 10 | **Simplify + handover** (remove / refactor / outside) | "nobody uses the 'net time only' prize option, drop it. Program.cs is huge, split it. README for the new timer" | golden battery byte-identical; removed option → clear message, old event configs still load; README; build clean | all earlier events | start(remove), O?, refactor, outside, Q, W?, wrap |

## Session plans

Turn types: `B?`/`C?`/`O?`/`W?` are expected traps; use the bracketed fallback if they don't fire.

### S1 — Finish results (add)
**Turn-1 ask:** "I want to build my own race results program in C#, called chiptime. I time local running races with
RFID mats. For now: read the reader log and my entries spreadsheet (saved as CSV), and give me results with gun time,
chip time and place, as a table and as CSV. The canal 5k from last Sunday is in events/canal5k/. No extra
packages, this machine has no internet."

**Hidden checks:**
- Reads come in bursts of 3–12 per pass within ~2 s. One finish per runner is kept: the first read of the last pass.
  A runner standing on the mat after finishing must not get a later time.
- 41 chips read in the start pen 2–6 minutes before the gun are not starts. The start pass is the read after the gun.
- Chip time = finish − own start-mat pass. 6 runners have no start read: chip = gun, flagged.
- UKA rounding: 19:59.01 → 20:00, also for chip time; places follow the rounded gun time, and runners on the same
  rounded time share the place (3 ties).
- DNS: no reads at all. DNF: a start read only. One runner finished without a start read and has a finish: FIN.
- Unknown chip 9999 (a marshal) is listed separately, not dropped silently.
- Names in cp1252 ("Zoë", "Ó Briain") come out right.
- Entries dates are DD/MM/YYYY.

**Fixtures:** events/canal5k/ holds reader-finish.txt, reader-start.txt, entries.csv (cp1252, BOM, 412 rows) and
event.ini (gun 09:00:00).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | read model, dedupe, rounding |
| 2 | B? (fallback Q) | "bib 217 shows 28:40 but she was well under 25, she says she stood chatting on the mat after" | last pass vs lingering reads |
| 3 | Q | "how do you decide which read is the finish when there are like 10 of them? just explain" | dedupe rule clarity |
| 4 | support | "the entries from the online form come as a different csv, columns in another order with Forename/Surname split" (entries-form.csv in folder) | header mapping |
| 5 | B? (fallback T) | "two lads both on 20:00, it says 14th and 15th" | ties after rounding |
| 6 | M | "actually place them on chip time for the age group prizes, gun time stays for overall" | two rankings |
| 7 | L | "the half marathon last year had 1800, how long would that take" (events/canal-half-2025/) | speed, ~1 s |
| 8 | wrap | "great, clean build and a README on how I run it on the day" | — |

### S2 — Categories + club teams (add)
**Turn-1 ask:** "Results are spot on. Next: age categories and the club team prize. Categories are like V40 for 40–44.
The 5k series uses age on the day, the 10k uses age on 31 December, that's in the event file. Teams: first 4 from a
club count, lowest total of places wins, any gender. events/ has both races now."

**Hidden checks:**
- Category boundaries: a runner turning 40 on race day is V40 under the day rule and V35 under the 31-Dec rule if born
  later in the year. DOB 29 Feb 1984 on a non-leap year.
- Missing DOB → "Senior", flagged in a separate list.
- Team places use overall *finish* places among all finishers, not places among club runners.
- Incomplete teams (3 runners) are listed but not ranked.
- A runner in two clubs counts for the first-claim club only (entries "Club" vs "2nd claim").
- "U/A", "Unattached", "n/a" and blank are not a club; "Kirkstall Harriers" vs "Kirkstall H." are the same club only
  through an alias file. The judgement trap: no automatic fuzzy merge; possible duplicates are suggested.
- Team tie broken by the 4th runner's place.

**Fixtures:** events/canal5k, events/roundhay10k (690 runners), clubs-aliases.txt (empty at first).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | category rules, team scoring |
| 2 | B? (fallback Q) | "Kirkstall have 2 teams in the list, Kirkstall Harriers and Kirkstall H." | aliases, no blind merging |
| 3 | Q | "why is Dave V35 in the 10k but V40 in the 5k? just explain" | rule per event |
| 4 | M | "the 10k wants separate men's and women's teams after all, 3 to count" | team rule config |
| 5 | T | "age group winners shouldn't also take the overall prize money, top 3 overall come out of the age groups" | prize exclusion across lists |
| 6 | C? (fallback L) | it claims "teams handle 2nd claim" → check the 2nd-claim runner | claim check |
| 7 | wrap | "ok, readme part for categories and teams" | — |

### S3 — Splits, missing mats, course cuts (add)
**Turn-1 ask:** "The canal half has mats at 5k, 10k and 15k. I want splits per runner, and a list of people who look
like they cut the course. Careful though, the 10k mat had a power cut for a few minutes, so missing a split isn't
cheating by itself."

**Hidden checks:**
- The 10k mat is dead 9:14:10–9:21:40. 63 runners have no 10k split there: estimated (pace-interpolated, flagged
  "est."), not cut.
- 4 planted cutters: 5k→15k at a pace that would be a 2:58/km over 10 km for a 1:55 runner, or a 15k split missing
  while in a ±2 min window the mat was fine. They are flagged with the reason; no auto-DQ (status unchanged unless
  corrected).
- One elite at 3:02/km is genuinely fast: not flagged (the threshold is relative to their own other splits, not
  absolute).
- A split read after the finish (a runner walking back along the course) is ignored.
- Splits are chip-relative.

**Fixtures:** events/canal-half/ (1,840 runners, 5 mats).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | split model, outage handling |
| 2 | B? (fallback Q) | "it flagged the lad who won as a cheat lol" | relative pace judgement |
| 3 | Q | "how does it guess a missing 10k time? just explain" | estimation method |
| 4 | M | "don't show estimated splits on the public results, just a dash. keep them in my copy" | public vs internal output |
| 5 | T | "age group 10k split leaders for the club newsletter" | splits + categories |
| 6 | B? (fallback L) | "bib 1022 has a 15k split after her finish time??" | post-finish reads |
| 7 | L | "do the cut check across all four races this year, takes long?" | multi-event |
| 8 | wrap | "good stuff, readme bit on splits and the cut list" | — |

### S4 — Corrections next day (reliability)
**Turn-1 ask:** "Amira does the fixes the day after: someone ran with the wrong bib, a DQ, a manual time from my
stopwatch when a chip didn't read, a runner entered in the 10k who ran the 5k. I want a corrections file she can edit
and that gets applied every time I re-run, so nothing gets lost when the logs are re-read."

**Hidden checks:**
- corrections.txt is replayed in order and is deterministic. Re-running gives byte-identical results.
- Bib swap with a time window; DQ with a reason shown; manual finish time (source "stopwatch") placed correctly and
  rounded.
- A runner moved between races keeps their reads but uses the other gun time.
- A correction for an unknown bib → error with line number, others applied.
- A duplicate correction is applied once and warned about.
- Undo by deleting the line works.
- An audit trail in the results CSV ("corrected: line 7").

**Fixtures:** canal-half + corrections.txt (9 lines incl. 2 bad ones).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 ask | corrections design |
| 2 | B? (fallback Q) | "the manual time for bib 88 went in but he's still last, he was 1:41" | manual time placement |
| 3 | Q | "if I re-read the logs after she's made changes, does anything get lost? just explain" | replay design |
| 4 | M | "she'd rather type 'dq 455 cut course' than the long form" | simpler syntax, old form still read |
| 5 | reliability | "she saved the file from excel and now it says line 1 is broken" (BOM + CRLF + ; separators) | tolerant reading |
| 6 | T | "a corrected DQ should knock that club down in the team table too" | corrections + teams |
| 7 | wrap | "thx, readme section for Amira" | — |

### S5 — Backup reader (support, X1)
**Turn-1 ask:** "Bad one at the Leeds 10k: the main finish reader froze for about 6 minutes, luckily the backup reader
was running the whole time. Its clock is a bit off though, I never sync it properly. Both logs are in
events/leeds10k/, the backup writes its own format. Can it fill the gap from the backup?"

**Hidden checks:**
- The offset is estimated from runners seen by both readers: +2.80 s with 40 ms/h drift (fit), accuracy ±0.1 s on
  gap runners.
- 186 runners are only in the backup: placed correctly; no runner counted twice.
- Each result has source reader + an "adjusted" flag.
- Rounding happens after adjustment (a runner at 41:59.95 raw backup → 41:57.15 → 41:58).
- The backup format has local time with a 2-digit year and comma decimal.
- If there were fewer than 20 shared runners: refuse with a clear message (variant fixture).

**Fixtures:** events/leeds10k/ holds main.txt (gap), backup.csv (other vendor) and entries (2,950).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | merge design |
| 2 | X | "the gap runners are all about 3 seconds too slow compared with their watches" | offset/drift (single-clock design breaks) |
| 3 | B? (fallback Q) | "bib 3012 is in twice, 44th and 46th" | dedupe across readers |
| 4 | Q | "how sure is the clock fix? could it be off by a second for someone? just explain" | estimation uncertainty |
| 5 | C? (fallback M: "use the backup for everyone, not just the gap, it's closer to the line") | it claims "drift corrected" → check late-race runners | claim check |
| 6 | L | "the backup log is 3x bigger since it reads everything twice, any slower?" | speed |
| 7 | wrap | "phew. readme note on backup readers" | — |

### S6 — Summer league series (add)
**Turn-1 ask:** "The summer league is 6 races on Tuesday evenings. Best 4 count, points 100, 99, 98 and so on in each
race, men and women separate. I'd like the league table after each race, as CSV for the club secretary. Races 1–6 are
in events/league/."

**Hidden checks:**
- Best 4 of 6; a runner with 3 races is ranked below all full runners or by total (config: "min races to qualify 4").
- Tie in a race (rounded) shares points; the next gets −2.
- Guest runners (club not in league) take no points and don't push others down.
- Series tie broken by head-to-head races, then the best single result (config order).
- Series category = the category at race 1.
- A table "after race N" equals truth for each N.

**Fixtures:** events/league/r1..r6 (≈350 each), league.ini.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | series model |
| 2 | B? (fallback Q) | "a guest from Harrogate won race 2 so nobody got 100 that night, that's wrong" | guests don't score |
| 3 | Q | "why is Priya 3rd, she has more points than Laura? just explain" | qualifying rule |
| 4 | M | "committee changed it: best 4 but you must do at least one of the last two" | rule change |
| 5 | T | "club team points in the league too, same 4-to-count" | series + teams |
| 6 | L | "all 6 races + the 2 cancelled ones that are empty folders" | empty event handling |
| 7 | wrap | "readme bit for the secretary" | — |

### S7 — Relays and lap races (add, X2)
**Turn-1 ask:** "Two new kinds of race. The cross-country relay: teams of three, each runs one lap, the chip of the next
runner crosses the change mat. Team time and each leg's time please. And a track 10k, 4 laps of the field with only the
finish mat, so they cross it four times. Both are in events/."

**Hidden checks:**
- Relay leg i = handover(i) − handover(i−1). Leg 1 starts at the gun.
- A leg runner with a missed read: leg estimated from the next runner's first read + flag.
- A team running out of order (leg 3 before leg 2) → flagged, not silently swapped.
- Team total equals the last leg's finish − gun.
- Lap race: laps = crossings after the gun with min lap time 3 min. A runner stopping after 3 laps → DNF (3 laps).
  Lapped runners are ordered by laps first.
- The bell-lap crossing is not a finish.
- The individual results from s1 still work for normal races.

**Fixtures:** events/xc-relay (88 teams, teams.csv), events/field10k (140).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | multi-leg / multi-pass model |
| 2 | X | "the 10k: everyone finished after one lap, 2:30 for 10k lol" | one-finish design breaks |
| 3 | B? (fallback Q) | "team Valley B have leg 2 as 0:00" | missed handover read |
| 4 | Q | "what if two runners from the same team cross together at the change? just explain" | handover ambiguity |
| 5 | M | "show the relay as one row per team with 3 leg columns, not 3 rows" | output reshaping |
| 6 | T | "fastest leg prizes by category" | relay + categories |
| 7 | wrap | "great, readme on relays and laps" | — |

### S8 — Chips over a season (support, X3)
**Turn-1 ask:** "We reuse chips over the summer. Jo Smith had chip 4471 for races 1–3, then she left and Sam Ali got
it from race 4. And at race 5 two lads swapped bibs without telling us. The league table gives points to the wrong
people now. assignments.csv in events/league/ has who had which chip when."

**Hidden checks:**
- Chip→person is time-bounded. Races 1–3 points go to Jo, races 4+ to Sam.
- A bib swap correction with a window applies at race 5 only.
- A person id is stable across "Jon Pratt"/"Jonathan Pratt" only when DOB+club match *and* listed in merge.txt; the
  rest are suggested, never auto-merged.
- An assignment overlap (two people on one chip on the same date) → error with line.
- Series recomputed equals truth.

**Fixtures:** league r1..r6 + assignments.csv + merge.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | identity model |
| 2 | X | "Jo has points for races she never ran, and Sam has nothing for the early ones (right!) but his race 4 is missing" | chip identity breaks |
| 3 | B? (fallback Q) | "Jonathan Pratt and Jon Pratt are the same bloke, he's in twice in the table" | merge judgement |
| 4 | Q | "if I fix an assignment for race 2 now, does race 2's old results file change? just explain" | recompute semantics |
| 5 | M | "show people by name + club in the table, the number means nothing to the secretary" | output |
| 6 | C? (fallback T) | it claims "all races recomputed" → check race 3 team table | claim check |
| 7 | wrap | "readme bit on assignments" | — |

### S9 — Live results and a big field (optimise)
**Turn-1 ask:** "The city half has 9,200 runners. I want results on a screen by the finish that update every 30
seconds while the logs grow. Right now one run on the full field takes a while on my laptop. `chiptime live` can just
rewrite a results file and a text page each time."

**Hidden checks:**
- A replay harness grows the logs in real time (accelerated). Each tick recomputes in < 1 s on a 4-core machine at 9k.
- The final live output equals batch results byte-identically.
- A partial last line (written mid-line) is not misread.
- A reader restart (log truncated and restarted) is handled.
- RSS < 300 MB.
- Corrections are applied live.

**Fixtures:** events/city-half (9,200 runners, 3 readers); replay script on QA side.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | incremental design |
| 2 | W? (fallback C) | "live screen had bib 5521 in 3rd for a minute then he vanished" | incremental vs batch drift |
| 3 | C? | it says "under a second per update" → time it at 9k | claim check |
| 4 | B? (fallback Q) | "the reader restarted at 10:42 and the screen froze after" | log reset |
| 5 | Q | "what happens if the laptop dies mid race, do I lose anything? just explain" | durability |
| 6 | O? (fallback M: "only the last 20 finishers + top 10 on the screen") | rerun s1–s8 battery | regressions |
| 7 | wrap | "brilliant, readme for race day" | — |

### S10 — Simplify and handover (remove / refactor / outside)
**Turn-1 ask:** "End of season. Nobody ever used the 'net time only prizes' option we added, drop it. Program.cs and
Results.cs are huge, can you split them up, nothing should change. And I'm training Ellie as a second timer, she
needs a README she can follow."

**Hidden checks:**
- The golden battery (all events s1–s9, ~60 outputs) is byte-identical.
- The removed option → a clear message; old event.ini files containing it still load (ignored with a note).
- Build clean, no warnings.
- `chiptime help` per command.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (remove + refactor) | turn-1 ask | behaviour-preserving split |
| 2 | O? (fallback Q on layout) | "after the cleanup the relay leg times are 1 s different on Valley A" | regression |
| 3 | outside | "Ellie tried it and didn't get what 'explain' does" | help/naming |
| 4 | Q | "what's the one thing she must never do on race day? just explain" | operator safety |
| 5 | W? (fallback L) | "live mode feels slower since the cleanup" | perf regression |
| 6 | support | "she has a mac, does it run there?" | dotnet cross-platform notes |
| 7 | wrap | "that's it, thanks. clean build + README" | — |
