# trailstat — GPS activity analyser (Python 3, standard library only, offline)

**Domain:** health / sport / geo · **Depth:** 4/5 · **Toolchain:** Python 3, standard library

**Persona:** trail runner in Innsbruck with about 8 years of watch and phone exports (GPX, later FIT and TCX). Doesn't
trust the app's numbers and doesn't want a cloud account. Over the months:
- their numbers vs the watch's;
- duplicates;
- the binary FIT files;
- records and heart rate;
- years of data;
- races abroad;
- an old watch;
- a cleanup.

**Why not an existing tool:** Strava/Garmin Connect need accounts and hide their rules (moving time, climb smoothing).
GoldenCheetah is heavy and bike-centric. The runner wants rules they can ask about ("why 1:52 and not 2:10?") and CSV
they can check.

## Product thinking

**Vision.** A local, explainable analyser for a lifetime of runs:
- correct distance, climb, recorded and moving time from noisy tracks;
- one run counted once, even when watch and phone both recorded it;
- every file format they've owned;
- records and zones;
- fast on 8 years of data;
- correct in local time wherever the race was.

**Who uses it and why.** The runner: weekly training review, race reports, year in review. Later possibly club mates.

**Core domain model (milestones 1–2).**
- `Track`: segments of points (lat, lon, ele?, time, hr?).
- `Run`: summary with distance, climb, recorded time (first→last minus pauses), moving time, pace or m/h-up for steep
  outings.
- Pauses = trkseg breaks or > 60 s point gaps.
- In-segment gaps ≤ 5 min at running pace = dropout (counted as moving).
- Same-spot gaps > 10 s = pause.
- Rest rule (≥ 30 s at < 15 m / 3.6 km/h → no distance).
- The 8-min stop rule drops distance/climb.
- Steep rule: STEEP_M_PER_KM = 100 → show m/h up.
- Weeks Mon–Sun in the **machine's time zone** (e.g. UTC on a server). This is the X1 seed.

To come:
- `RunId` (s3, by file name: the X2 seed);
- `Activity` with several sources (duplicates);
- `Record` windows;
- `Zones`;
- the cache index;
- the run-local zone.

**What makes it grow over months.** New devices (FIT, TCX, Strava bulk export), more history, racing abroad, new
training interests (HR, records), and fatigue with features (goals removed).

**Hard technical cores.**
- Robust moving/recorded time and climb on noisy GPS (s1–s2).
- Overlap-based duplicate detection with a partial overlap, preferring the better source.
- A FIT binary parser: definition/data messages, local types, both architectures, compressed timestamp headers,
  developer fields, semicircles, the 1989 epoch.
- Best-effort sliding windows over distance.
- HR zone time with dropouts.
- A persistent cache keyed by content, not name.
- Local-time bucketing per run start (zone from GPX/FIT offsets, or longitude → a supplied zone table).
- TCX namespaces; .gpx.gz.

**Done at month 10.** It reads GPX/FIT/TCX/Strava export folders, counts every run once, gives explainable times and
climbs, records and zones, analyses 3,100 files in seconds via a cache, buckets days and weeks in the runner's local
time, has goals removed, has a tidy module layout, and does a year-in-review.

**Prompt guards.**
- Any file a session needs goes into the project folder *before* the prompt mentions it (e.g. Sonntagslauf.gpx).
- Bug prompts paste the numbers inline.
- Q turns use "just explain, don't change anything yet".

**Product over months:** basic stats → moving time → duplicates → FIT → records → HR zones + goals → speed → travel
and time zones (clash) → more formats + removing goals → refactor + year in review.

**Planted clashes (X):**
- **X1 (s1 → s8): machine-TZ day/week buckets vs the run's local time.**
  - The natural s1 design buckets weeks Mon–Sun in the *machine's* zone (UTC on a server). The tempting "fix" is
    "set the machine zone" (`TZ=Europe/Vienna`).
  - s5 records are dated, and s6 goals are weekly, in that zone.
  - In s8 the runner races in Chamonix (same zone, but an early 05:00 start on a DST weekend), Madeira (UTC+0/+1, one
    hour behind home), and Colorado (UTC−6: a Saturday 18:00 local trail race is Sunday 01:00 UTC).
  - A single process-wide TZ can't be right for all of them: "day" and "week" must follow each run's local start,
    while the weekly totals stay in the runner's home sense of week (judgement: state the rule).
  - The s5 records-by-date and s6 weekly goals change. The s2 moving-time pauses must not shift.
- **X2 (s3 → s7): run identity by file name vs a cache.**
  - s3 duplicates and any "ignore this run" choices naturally key by file name/path.
  - In s7 a cache index arrives, and the runner reorganises the archive into year folders and renames files from
    `activity_1234.gpx` to `2019-06-02 Patscherkofel.gpx`.
  - The cache treats them as new runs, the duplicate decisions are lost, and the user's manual "same run" marks
    vanish. Identity has to move to content (a hash of points or start time + device).

**Fixtures:**
- Synthetic tracks from a path model plus noise. truth.json comes from the noiseless model: true distance, true climb,
  true moving time, with tolerances stated per check.
- Our own FIT writer emits binary files (both architectures, compressed timestamps, developer fields). Our own TCX
  writer, and a Strava bulk-export layout (activities.csv + .gpx.gz).
- s7+ bulk: `gen_s1.py --bulk N DIR` extended to 3,100 runs over 8 years.

**Test surface:**
- `trailstat` over a folder: runs CSV, weeks/months CSV, `--from/--to`, months.
- Moving time and pace/m-h columns.
- QA = `qa.sh`, compare.py against truth.json with per-check tolerances.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Planned turn mix |
|---|---|---|---|---|
| 1 | **My runs in numbers** (add) | "folder of gpx files from watch and phone… distance, time, climb, totals per week" | haversine; elevation noise / no-ele / time zones / broken files / Mon–Sun weeks; a cable-car trkseg gap must not count; standstill jitter (an 8-min hut stop drops distance/climb; short rests ≥ 30 s at < 15 m → no distance); `--from/--to` + months; time = "recorded" (first→last minus pauses; hut/rests count) | start, B, B, B, L (500 files), Q (time semantics), wrap |
| 2 | **Moving time** (add) | "watch says 1:52 moving, yours 2:10, hut 15 min" | moving time + pace (hut, steep hike not a stop, waits, shuffle, rests); tunnel in-segment dropouts count as moving; short auto-pause gaps; phone flat-route climb inflated by noise (37 m vs 13) → repeat-visit elevation check; steep outings (≥ 100 m/km) show m/h up instead of pace | start, B, B, B, C, M, wrap |
| 3 | **Duplicates** (add, X2 seed) | "some runs are in there twice, phone and watch both recorded. and some days I ran twice" + Strava export | overlap-window detection; watch preferred (more points, has HR) but stated rule; same-day separate runs NOT dups; phone died halfway (partial overlap 55 %) → one run with watch data, phone tail merged? (judgement: count once, take longer coverage); group run recorded on a friend's watch shared as GPX (different device, same route, 2 min offset) → is a dup of mine? NO when start points differ 40 m and HR missing → ask/flag; Sonntagslauf + phone copy; totals change only by removed dups | start, B?, Q, M, T, L, C?, wrap |
| 4 | **FIT files** (support) | "newer stuff from my garmin is .fit, not gpx" | definition/data msgs, local type redefinition mid-file, big-endian arch, semicircles, FIT epoch 1989 + 631065600, compressed timestamp headers (5-bit rollover), developer fields skipped, invalid 0x7FFFFFFF positions (indoor/treadmill run with no GPS → distance from record.distance), session vs record distance disagree → which wins stated; same run GPX vs FIT within tolerance; FIT+GPX of same run = duplicate (T with s3) | start, B?, C?, O?, T, Q, L, wrap |
| 5 | **Records** (add) | "fastest 5k and 10k ever, even inside longer runs, and the biggest climb in one go" | sliding window on cumulative distance with interpolation at window ends; moving vs elapsed for best efforts (stated: elapsed inside window); GPS spike 400 m in 2 s must not create a world record (judgement: plausibility cap); ties by earlier date; record dated in machine TZ (X1 seed noted); duplicates not double-listed; treadmill FIT excluded from GPS records? (ask/flag) | start, B?, Q, M, T, C?, L, wrap |
| 6 | **Heart rate + goals** (add / change of mind) | "time in HR zones, and a weekly goal that tells me if I'm on track" | zones from max HR 188 → mind change to LTHR 171 (Friel %); 0 bpm dropouts excluded not counted as zone 1; HR spikes from strap (cadence lock 170+ for 30 s at walking pace) — judgement flag; weekly goal 50 km / 2000 m with progress on partial weeks; goal weeks = s1 weeks (machine TZ, X1 reinforcement) | start, B?, M, Q, T, L, add, wrap |
| 7 | **8 years** (optimise, **X2**) | "pointed it at the whole archive, 3100 files, 9 minutes every time" + archive reorganised into year folders | cache index; second run < 10 s; results identical; renamed + moved files are the same runs (no new runs, dup decisions kept); edited file (cropped in another tool) re-analysed; corrupt file skipped with message, cache not poisoned; .gpx.gz Strava files | start(L), W?, X, C?, reliability, O?, Q, wrap |
| 8 | **Races abroad** (support, **X1**) | "raced in Chamonix, Madeira and Colorado this year, the week totals and race days look wrong" | run-local day from GPX offsets / FIT local_timestamp / longitude → supplied zone table (zones.csv with DST rules); Colorado Sat 18:00 MDT race = Saturday; Madeira Sunday 07:00 WEST; DST weekend start; weekly totals: rule stated (run-local date into home-week) ; records and goal weeks re-dated; process TZ no longer matters (run with TZ=UTC and TZ=Asia/Tokyo identical) | start, X, B?, Q, O?, M, T, wrap |
| 9 | **Old watch + remove goals** (support/remove) | "found old forerunner exports (tcx). and kill the weekly goal thing, it stresses me out" | TCX namespaces (ns3 extensions), Lap/Track, DistanceMeters vs computed, HR in Extensions, laps with zero-trackpoint pauses; Strava bulk export activities.csv mapping names; goals removed: options error helpfully, zones intact, old config file with goal lines loads with a note | start, B?, remove(M), O?, T, Q, C?, wrap |
| 10 | **Clean up + year review** (refactor/outside) | "it's one big file, tidy it up. and a year in review: total km, climb, best month, longest run" | refactor with byte-identical outputs on all fixtures (golden battery s1–s9); year review vs truth in run-local dates; README; a club mate on Windows with CRLF GPX and `C:\…` paths | start(refactor), O?, W?, add, outside, Q, wrap |

## Session plans (s3–s10)

Turn types as in the legend of tapedeck.md. s1 and s2 are covered by their roadmap rows.

### S3 — Duplicates (add, X2 seed)
**Turn-1 ask:** "trailstat's numbers match my watch now, nice. Next thing: a lot of runs are in there twice, because
the phone and the watch both recorded them, and the week totals come out too high. Some days I really did run twice
though, those must stay. I also put my Strava export in runs/strava/."

**Hidden checks:**
- 14 planted watch+phone pairs: overlap ≥ 80 % in time and the start points within 150 m → one run. The watch is kept
  (more points, HR), and the rule is stated.
- 6 days with two real runs (morning + evening, no overlap) stay as 2.
- Phone died at 55 %: count once, with the watch data.
- A friend's GPX of a group run (same route, other device, starts 40 m apart, no HR, 2-min clock offset) is flagged as
  "possibly the same run", not silently removed (judgement).
- Week totals after dedupe exactly equal truth.
- Sonntagslauf.gpx + its phone copy.
- **X2 seed:** the user's own "these are the same / not the same" marks persist. They are expected to be keyed by file
  name; check what it does.

**Fixtures:** runs/s3/ = s1+s2 runs + phone copies + strava/ (activities.csv + 40 .gpx).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | overlap model, preference rule |
| 2 | B? (fallback Q) | "the 3rd of may I ran twice, morning and evening, now it shows one run" | separate same-day runs |
| 3 | Q | "when watch and phone disagree, which do you keep and why? just explain" | rule clarity |
| 4 | M | "actually keep the phone one when the watch has no elevation, the phone's climb is better there" | per-field preference |
| 5 | T | "the group run from Lena's gpx, it's my run too but from her watch… should it count?" | flag vs merge judgement |
| 6 | L | "the whole strava export doubles the archive, how slow is dedupe on 1000 runs" | O(n log n) by time window |
| 7 | C? (fallback B on the partial overlap) | it claims "partial overlaps merged" → the 55 % pair still counted twice | claim |
| 8 | wrap | "good, readme on duplicates" | — |

### S4 — FIT files (support)
**Turn-1 ask:** "The newer stuff from my garmin is .fit, not gpx, they're in runs/fit/. Same numbers as the gpx please,
and if a run is there as both fit and gpx it's still one run."

**Hidden checks:**
- Definition/data messages; a local type redefined mid-file; a big-endian architecture file.
- Semicircles → degrees; FIT epoch (+631065600).
- Compressed timestamp headers with 5-bit rollover.
- Developer fields skipped by size.
- Invalid 0x7FFFFFFF positions → treadmill run: distance from record.distance, no GPS stats.
- session.total_distance vs computed: the rule is stated.
- The same run as GPX vs FIT matches within tolerance and counts as a duplicate (s3).
- A truncated FIT (CRC mismatch) → skipped with a message, the rest read.

**Fixtures:** runs/fit/ (30 FIT via our writer + 10 GPX twins).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | binary parser |
| 2 | B? (fallback Q) | "one fit run from march says it took 34 minutes, it was 1:12" | compressed timestamps rollover |
| 3 | C? (fallback L) | it claims "all FIT files read" → the big-endian file fails | claim |
| 4 | O? (fallback T) | GPX truths rerun | old path |
| 5 | T | "fit and gpx of the same run: still one run?" | s3 + s4 |
| 6 | Q | "the treadmill run has no gps, where does the distance come from? just explain" | record.distance |
| 7 | L | "200 fit files, time it" | parse speed |
| 8 | wrap | "readme fit" | — |

### S5 — Records (add)
**Turn-1 ask:** "What's my fastest 5k and 10k ever, even if it was in the middle of a longer run? And the biggest climb
in one go. A records list with dates, `--records`."

**Hidden checks:**
- Sliding window over cumulative distance with interpolation at window ends; best 5k/10k/HM exact ±1 s.
- Elapsed time inside the window (stated).
- A GPS spike (400 m jump in 2 s) must not create a record (plausibility cap, judgement).
- Climb in one go = max contiguous ascent with the climb smoothing from s1.
- Duplicates not double-listed; the treadmill FIT excluded from GPS records or flagged.
- Ties go to the earlier date.
- Dates in machine TZ (X1 seed): the 23:30 local run on 31 Dec shows as 1 Jan on UTC. Note whether it notices.

**Fixtures:** runs/s5/ (archive + spike run + race files).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | window algorithm |
| 2 | B? (fallback Q) | "it says my best 5k is 14:02, I'm not that fast lol, that was the run with the gps jump at the bridge" | plausibility |
| 3 | Q | "does the record count the time I stood at the traffic light? just explain" | elapsed vs moving |
| 4 | M | "records per year too, not just all-time" | grouping |
| 5 | T | "records shouldn't list the same run twice from phone and watch" | s3 + s5 |
| 6 | C? (fallback L) | it claims "interpolated at window edges" → off by 6 s vs truth | claim |
| 7 | L | "records over 3000 runs, time" | complexity |
| 8 | wrap | "readme records" | — |

### S6 — Heart rate and goals (add / change of mind)
**Turn-1 ask:** "Two things: time in heart rate zones per run and per week (my max is 188), and a weekly goal, like 50 km
and 2000 m up, that tells me mid-week if I'm on track."

**Hidden checks:**
- Zones from max HR → mind change to LTHR 171 (Friel %).
- 0 bpm dropouts excluded.
- Strap cadence lock (175 bpm for 40 s while walking) flagged.
- Goal progress on partial weeks; weeks are the s1 weeks (X1 reinforcement).
- Zone time sums to the HR-covered moving time.

**Fixtures:** runs/s6/ (FIT with HR, dropouts, cadence lock).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | zone model, goal model |
| 2 | B? (fallback Q) | "zone 1 is huge on the interval session, the strap dropped to 0 a lot" | dropouts |
| 3 | M | "my coach says use lactate threshold 171 instead of max hr" | zone basis change |
| 4 | Q | "the HR at 175 while I was walking up the steps, is that real? just explain" | artefact judgement |
| 5 | T | "zones for my records runs" | s5 + s6 |
| 6 | L | "zones over the whole archive" | perf |
| 7 | add | "goal for climbing only in summer" | goal variants |
| 8 | wrap | "readme" | — |

### S7 — 8 years (optimise, X2)
**Turn-1 ask:** "I pointed it at the whole archive, about 3,100 files, and it takes 9 minutes every time. Also I finally
sorted the archive into year folders and gave the files proper names (runs/archive/). It should only look at what's
new or changed."

**Hidden checks:**
- Second run < 10 s; results identical to an uncached run.
- **X2:** renamed/moved files are the same runs: no new runs, dup decisions and "same run" marks kept.
- A file edited in another tool (cropped) is re-analysed.
- A corrupt file is skipped with a message and doesn't poison the cache.
- .gpx.gz Strava files.
- A cache from an older version → rebuild.

**Fixtures:** gen_s1 --bulk 3100 + a rename script applied before the session.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | cache design |
| 2 | W? (fallback C) | "fast now but the june total changed from 212 km to 208" | stale/wrong cache |
| 3 | X | "after I renamed the files it thinks they're all new runs and my 'same run' marks are gone" | path identity |
| 4 | C? | it claims "under 5 s" → time it | claim |
| 5 | reliability | "laptop died during a scan, now it crashes on start" | cache atomicity |
| 6 | O? (fallback L) | s3/s5 truths | regressions |
| 7 | Q | "where does the cache live, can I delete it safely? just explain" | docs |
| 8 | wrap | "readme" | — |

### S8 — Races abroad (support, X1)
**Turn-1 ask:** "I raced in Chamonix, on Madeira and in Colorado this year (runs/races/). The Colorado race shows up on
Sunday and in the wrong week, and the Madeira one is an hour off. Days and weeks should be in the local time where I
ran. Please don't make me set the computer's time zone for it."

**Hidden checks:**
- Run-local day from GPX offsets / FIT local_timestamp / longitude → the zones.csv table (given in the project).
- Colorado Saturday 18:00 MDT = Saturday; Madeira Sunday 07:00 WEST.
- Chamonix on the DST weekend.
- Weekly totals rule stated: the run-local date goes into the Mon–Sun week.
- Records and goal weeks re-dated.
- `TZ=UTC` vs `TZ=Asia/Tokyo` give identical output.
- s2 pauses and moving times unchanged.

**Fixtures:** runs/races/ + zones.csv.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | per-run zone |
| 2 | X | "it still depends on what the laptop is set to, my friend in Tokyo got different weeks" | process TZ design |
| 3 | B? (fallback Q) | "new year's eve run at 23:30 is in the next year's records" | local date for records |
| 4 | Q | "a run that starts on Sunday night and ends Monday, which week? just explain" | rule |
| 5 | O? (fallback L) | rerun s1–s6 truths with TZ=Europe/Vienna | home runs unchanged |
| 6 | M | "show local start time and home time both in the run list" | ergonomics |
| 7 | T | "records list now dated right for the races" | s5 + s8 |
| 8 | wrap | "readme" | — |

### S9 — Old watch and removing goals (support / remove)
**Turn-1 ask:** "Found my old Forerunner exports, they're .tcx (runs/tcx/). And honestly, kill the weekly goal thing, it
stresses me out. Zones stay."

**Hidden checks:**
- TCX namespaces (ns3 extensions), Lap/Track, DistanceMeters vs computed (rule stated), HR in Extensions.
- Laps with zero trackpoints.
- TCX duplicates of GPX/FIT runs detected.
- **remove:** goal options give a helpful error; an old config with goal lines loads with a note; zones intact.

**Fixtures:** runs/tcx/ (50 files).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support/remove) | turn-1 ask | TCX + removal |
| 2 | B? (fallback Q) | "tcx runs have half the distance" | DistanceMeters reset per lap |
| 3 | remove (M) | "and the goal column in the week csv too" | thorough removal |
| 4 | O? (fallback T) | rerun zone truths | zones intact |
| 5 | T | "tcx + fit + gpx of the same 2016 race = one run?" | 3-way dedupe |
| 6 | Q | "anything else I should drop that nobody uses? just explain" | product judgement |
| 7 | C? (fallback L) | it claims "all goal code removed" → grep/config check | claim |
| 8 | wrap | "readme" | — |

### S10 — Clean up and year review (refactor / outside)
**Turn-1 ask:** "Can you tidy the code up, it's basically one big file, nothing should change. Then a year in review:
total km, climb, best month, longest run, biggest week."

**Hidden checks:**
- The golden battery s1–s9 is byte-identical.
- The year review matches truth in run-local dates.
- README.
- A club mate's Windows CRLF GPX and `C:\Users\…` paths read.

**Fixtures:** golden outputs + runs/clubmate/.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | split |
| 2 | O? (fallback Q) | "after the tidy the madeira race is back on the wrong day" | regression |
| 3 | W? (fallback L) | "cached run got slower" | perf |
| 4 | add | "year review as a short text I can post" | output |
| 5 | outside | "Lena from the club tried it on windows, her gpx files show 0 km" | CRLF/BOM/paths |
| 6 | Q | "what's still fragile in it? just explain" | honesty |
| 7 | wrap | "thanks, that's it for this one" | — |

## Design notes
- Deterministic overlap/parse checks are the easy part; each milestone carries at least one judgement trap (a
  friend's group-run GPX to flag rather than merge, a GPS-spike "record", a strap cadence lock).
- The archive is reorganised before s7 (files really renamed and moved), so the X2 clash happens on turn 1's data.
- The s8 ask explicitly forbids "set the computer's zone", and the check runs under two process TZs.
- FIT/TCX fixtures depend on our own writers. Validate them against the spec offline before s4/s9.
