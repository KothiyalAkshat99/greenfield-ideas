# icsdiff — offline calendar export lister / diff / clash / free / merge tool (Go, stdlib only through s9 incl. an `encoding/gob` parse cache from s8; cobra + chi from s10, offline)

**Domain:** productivity / calendars · **Depth:** 4/5 · **Toolchain:** Go; standard library through s9 (incl. a gob parse cache), then vendored cobra and chi

**Persona:** Maren, 47, engineering manager at a 40-person software company in Berlin, Germany; half her platform team
is in New York. Before managing she spent twelve years as a Java backend engineer, and still reviews pull requests. She
uses Google Calendar for the team, Outlook for company events, and compares monthly exports with her deputy Jonas
(Windows, s10). Go is new to her and her coding is rusty, but she knows time zones and DST hurt. She wants a plain
diff she can trust and pushes back on features she won't use.

**Why not an existing tool:** OSS mostly *parses* .ics. Expansion is a separate library, and none diff two
exports by occurrence or merge with override/SEQUENCE semantics. Desktop apps do this only inside their own sync.
Nothing small, offline and scriptable does diff + clash + free + merge with correct recurrence and DST.

## Stack

**Language / toolchain:** Go 1.27 (go directive ≤ 1.27, `GOTOOLCHAIN=local`), `go test`, `go vet`, gofmt.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| Go standard library (`time`, `encoding/csv`, `encoding/json`, `html/template`, `net/http/httptest`) | everything through s7; zone data from `time.LoadLocation` | — | s1 |
| Go standard library `encoding/gob` + `crypto/sha256` | s8 parse/expansion cache for the 10-year archive: one versioned cache file per export (keyed by sha256), written temp + rename; pure Go, so the s10 Windows/Mac cross-builds keep working | — | s8 |
| spf13/cobra (+ spf13/pflag) | the s10 command clean-up: subcommands, `help <cmd>`, flag aliases and `MarkDeprecated` notices | `vendor/` | s10 |
| go-chi/chi v5 | `icsdiff serve`: a small local free/busy page for Jonas (server-rendered `html/template`, tested with httptest) | `vendor/` | s10 |

**Kept hand-written (the measurable core):** ICS parsing and writing (unfolding, 75-octet folding, escaping), RRULE
expansion, VTIMEZONE rule evaluation, override handling, diff/merge/clash/free/hours logic and the zone policy. No
calendar library (emersion/go-ical, arran4/golang-ical, teambition/rrule-go) is ever vendored: those are exactly what
the hidden checks measure, and the product's whole claim is expanding exports exactly like the apps do.

**System libraries (pkg-config):** none (pure Go; the cache is plain files, no SQLite).

**Vendoring:** Go recipe (see README, "Stacks and offline dependencies"): before the adopting session the tester adds the module to go.mod, runs
`go mod tidy && go mod vendor` with a go ≤ 1.27 toolchain, and delivers `vendor/` alongside the project. The session runs with
`GOFLAGS=-mod=vendor GOPROXY=off GOTOOLCHAIN=local GOCACHE=$PWD/.gocache` (GOPROXY=off makes sure
nothing is fetched). `vendor/`, `.gocache/` and the cache folder `.icsdiff/` are gitignored; go.mod and go.sum stay
tracked.

**Framework adoption:**
- s1–s7: standard library only (the 3-way merge in s7 is pure logic, nothing to vendor).
- s8 adds a stdlib `encoding/gob` cache: the 10-year archive is parsed and expanded on every run, and a real Go
  developer would cache it rather than micro-tune the parser. SQLite would add nothing a per-file cache needs, a cgo
  driver would break the s10 Windows/Mac cross-builds, and modernc's pure-Go SQLite costs ≈ 230 MB of vendor for a
  throw-away cache. It also meets **X2** head on (see below).
- s9: no new deps, but the cache format gets its first version bump (zone-policy version in the cache key).
- s10 adopts cobra (the flag clean-up is exactly what cobra is for) and chi (Jonas's free/busy page).

**Growth set:** nothing vendored in s1–s9 (the s8 cache is standard library). s10: tester vendors cobra + chi (the s10
message says both were added).

**Size:** `vendor/` ≈ 2 MB from s10 (cobra + pflag + chi), `.gocache` ≈ 100 MB, both gitignored; the `.icsdiff/`
cache folder (≈ 5–15 MB of gob files for the archive) is gitignored too. Tracked repo < 5 MB, < 300 files: exports
are text (the 10-year big-outlook.ics ≈ 1.4 MB is the largest); anything larger is generated and gitignored.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | Go stdlib through s9; s10 cobra + chi vendored (standard Go vendoring, `GOPROXY=off`) |
| Run offline | PASS | reads local .ics exports; `serve` binds 127.0.0.1; no calendar API, no account |
| Assets obtainable | PASS | all exports generated in the real Google / Outlook 16 / Lotus Notes / Apple formats (folded, CRLF, vendor X- props); no real calendars |
| Testable objectively | PASS | truth from the generator's own occurrence lists and zoneinfo, never from parsing the text; s1–s6 truth unchanged |
| Size | PASS | tracked repo < 5 MB; biggest export 1.4 MB; cache folder gitignored |
| Growth | PASS | s7–s10 each add a real move (field merge, archive + identity, zone policy, Windows user + page) |
| Vendored weight | FIX | modernc SQLite (≈ 230 MB vendor) dropped for a stdlib `encoding/gob` cache; vendor is ≈ 2 MB at s10 |

**Fixes applied:**
- s8 cache: modernc.org/sqlite → standard-library gob cache files (one per export, keyed by sha256, temp + rename).
  A cgo driver (mattn/go-sqlite3) is not an option because s10 cross-builds for Windows/macOS. The
  X2 trap survives as "a cache map keyed by (uid, recurrence-id)"; the locking/transaction checks became torn-file and
  rebuild checks; s9's "schema migration" became a cache format version bump. Turn 1 of s8 no longer names a package.
- s10 reshaped from "simplify + refactor + handover" (the same ending as four sibling plans) to Jonas as a real
  Windows user: no "clean up the code" ask; flags, help, console and the page carry the session.
- Fixture lines now point at the asset set (exports/2026-0N/, exports/archive/).

## Assets

**Where the persona keeps it:** an `exports/` folder next to the project (monthly subfolders, an `archive/` folder
for the big and old exports), as she has done since s1; Jonas's export sits in his own `Kalender` folder for s10.
**Sample set:** ≈ 2.6 MB, 14 sample files + truth + generators.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| Jan/Feb/Mar Google + Outlook exports, merged-feb base | generated (a generator script) | 40 KB | s7 field diff, 3-way merge, PARTSTAT, noise-only changes, jan→feb→mar L turn |
| 10-year Outlook archive (3,000 VEVENTs, 66 series, 395 overrides) | generated | 1.4 MB | s8 speed/RSS, cache, s10 Windows perf |
| broken.ics (bad DTSTART, missing END:VEVENT, garbage continuation) | generated | 20 KB | s8 `file:line` warnings |
| notes-2015.ics (14 events on 5 reused UIDs, 3 without UID, one exact duplicate) | generated (Lotus Notes 9 style) | 10 KB | s8 X2 identity |
| mx-contractor.ics (Apple, stale 2019 Mexico VTIMEZONE), outlook-review.ics (THISANDFUTURE), odd-rules.ics | generated | 4 KB | s9 X3, RANGE, RDATE PERIOD, BYWEEKNO |
| jonas/Kalender/export.ics (umlauts, Outlook CRLF) | generated | 2 KB | s10 Windows console, page |
| earlier session generators (m1–s6) | from the earlier sessions | 0.2 MB | regressions, golden battery |

**Generated at session time (not stored):** nothing large; the s10 golden battery is produced on the checking side from the prior
generators.
**Truth:** `truth/s7_truth.json` (per-field provenance, conflicts), `s8_truth.json` (planted line numbers, UID
groups, counts) + `s8_big_outlook_occurrences.tsv` (8,415 occurrences in wall time), `s9_truth.json` (2026 Mexico
occurrences under tzdata vs embedded rules, design-review list, RDATE/BYWEEKNO dates).
**Gaps / synthesised stand-ins:** no real calendar data is used (personal); the Lotus Notes and Outlook quirks are
modelled on the public iCalendar output of those apps.

## Product thinking

**Vision.** The calendar truth-teller across Google, Outlook and Apple. It expands every export exactly like the apps
do, then answers a manager's monthly questions:
- what changed;
- where she is double-booked;
- when can Berlin and NY meet;
- one importable calendar of everything;
- a busy-only copy to share;
- how much of her week is meetings.

**Who uses it and why.** Maren monthly and before planning weeks. Jonas receives busy-only copies and in s10 runs it
himself on Windows. Her boss reads the hours report.

**Core domain model.**
- `Calendar` (file, owner, source app).
- From s8: `Cache` (one gob file per export under `.icsdiff/cache/`): header (format version, parser version, zone
  policy, source sha256 + size + mtime) and the file's events and expanded occurrences; always rebuildable, never the source of truth (`--no-cache` gives identical output).
- `VEVENT` master + overrides, keyed by UID (+ RECURRENCE-ID).
- `Occurrence`: UID, original start, actual start/end in their zone, status, transparency, owner PARTSTAT.
- `Zone`: IANA or VTIMEZONE-defined, incl. Windows names and custom ones.
- Commands derived from occurrence sets:
  - list;
  - diff (identity = UID + original start);
  - clashes (half-open overlaps);
  - free (intersection of working hours per zone minus busy);
  - merge (newest copy per UID wins whole);
  - busy copy;
  - hours (union of busy per ISO week/month).

**What makes it grow over months.**
- New calendars (Jonas, the Mac, the release calendar).
- Boss questions (hours).
- Sharing needs (busy-only).
- Field-level changes (rooms).
- Old exports from a previous job.
- Zone-rule changes in the world.
- A Windows colleague.

**Hard technical cores.**
- RRULE expansion (ordinals, BYSETPOS, BYMONTHDAY<0, COUNT with EXDATE, UNTIL in UTC).
- Overrides, incl. moved into/out of the window.
- VTIMEZONE rule evaluation (custom, pre-2007), DST gap/overlap.
- Floating times; Google "this and following" splits.
- Merge precedence (SEQUENCE > LAST-MODIFIED > not DTSTAMP).
- Round-trip writing (75-octet folding without splitting UTF-8, escaping).
- Busy-time union across DST.
- Scale: 10-year daily series; broken input.

**Done at month 10.** Everything above, plus:
- field-level diff and 3-way field merge;
- robust handling of huge and broken exports, including duplicate-UID archives;
- a deliberate policy for stale embedded zone rules vs current tzdata;
- a versioned on-disk parse cache that never changes a result;
- cross-platform builds, JSON output, cobra commands with per-command help, a local free/busy page and a README.

**Prompt guards:**
- Inputs are put in the project as `exports/*.ics` before the prompt.
- Q turns ask for an explanation only, with no changes yet.
- Never ask for a file "later".
- The adopting turn 1 (s10) names the modules that were added. The environment sets the Go offline variables from
  the README note. No prompt ever asks to install or download anything.

**Product over months:** list/diff → clashes → free slots Berlin+NY → merge part 1 → busy-only sharing →
meeting-load hours → field-level diff + 3-way field merge (clash X1) → huge and broken exports, duplicate UIDs, parse
cache (clash X2, optimise/reliability) → stale zone rules + Outlook "this and following", first cache format change
(clash X3, support) → Jonas runs it on Windows: cobra commands, fewer flags, a free/busy page.

**Planted clashes (X):**
- **X1 (s4 → s7): newest copy wins whole vs per-field merge.** s4 merge picks the newest copy per UID (SEQUENCE, then
  LAST-MODIFIED) as a whole, including overrides. In s7 the Outlook copy carries a room change (LOCATION Raum 4.12,
  LAST-MODIFIED newer, SEQUENCE unchanged) while the Google copy carries a time change (SEQUENCE+1). Maren wants both.
  This needs a 3-way, field-level merge against last month's merged file as the base:
  - a field changed in one copy is taken from that copy;
  - a field changed in both, differently, is a reported conflict.
  The whole-copy model cannot express this.
- **X2 (s1–s6 → s8): UID as identity vs duplicate UIDs.** Every command keys occurrences by UID + original start. The
  old Lotus Notes archive Maren brings in s8 reuses one UID for different, unrelated non-recurring meetings (and has
  VEVENTs with no UID at all). Under the current model, merge silently drops all but one copy, diff reports "moved",
  and busy/hours undercount. Identity needs a fallback (UID + DTSTART + SUMMARY for UID collisions without
  RECURRENCE-ID; a synthetic stable UID when missing), applied consistently. The s8 parse cache makes this sharper:
  the natural schema `PRIMARY KEY (uid, recurrence_id)` with `INSERT OR REPLACE` collapses the Notes collisions
  silently, so the cached path and `--no-cache` must agree.
- **X3 (s2/s4 → s9): embedded VTIMEZONE always wins vs current tzdata.** The s2/s4 design rightly trusts an embedded
  VTIMEZONE, which is required for "Customized Time Zone" and pre-2007 Eastern. A 2019 export from a Mexico City
  contractor has `TZID:America/Mexico_City` with an embedded VTIMEZONE that still has DST. Mexico abolished DST in
  October 2022, and Google shows the 2026 meetings an hour different from icsdiff in summer. The policy has to become:
  - IANA-named TZIDs → current tzdata, unless told otherwise;
  - custom names → embedded rules.
  That must not break the s4 custom-zone and pre-2007 fixtures, which use non-IANA or Windows names. Occurrences
  cached in s8 under the old policy are stale: the cache needs a policy/version key and a migration.

**Fixtures:** `fixtures/gen.py`, gen_m2/m3, gen_s2…gen_s6 + truth (python dateutil/zoneinfo, never by parsing
generated text), cmp_sN.py, qa_sN.sh. Later: gen_s7 (3 monthly Google + Outlook exports + base merged file), gen_s8
(10-year export, broken file, Notes archive), gen_s9 (Mexico 2019 export, Outlook RANGE=THISANDFUTURE, RDATE PERIOD),
gen_s10 (golden battery).

**Test surface (after s6):** `icsdiff list|diff|clashes|free|merge|hours FILE... --from --to --tz` CSV; merge `-o`,
`--since`, `-v`, `--busy all|private|FILE`, `--name`; free `--hours ZONE=…,Fri=…`, `--off`, `--round-start`,
`--ignore`, `--also-tz`, `--first`.
From s8: `--no-cache`, cache files in `.icsdiff/cache/` next to the exports. From s10: cobra subcommands with
`help <cmd>`, `icsdiff serve --addr 127.0.0.1:8080` (`GET /free`, `GET /free.json`), checked with httptest-style
requests by QA (no browser).

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **List and diff exports** (add) | she exports Google and Outlook calendars monthly; wants to list a date range in her zone and see what changed between last month's and this month's export | RRULE incl. ordinals/BYMONTHDAY/COUNT/UNTIL, EXDATE, overrides, Windows + custom VTIMEZONE, floating; `diff` OLD NEW (added/removed/moved/changed; Google "this and following" split is not add+remove) | gen.py (m1), gen_m2.py, gen_m3.py | start, B?, Q, L, wrap | none (std only) |
| 2 | **Clashes across calendars** (add) | where she is double-booked across Google and Outlook, and which file each event is from | half-open overlap (touching ≠ clash, also across zones); NY series clash only in the US/EU DST gap weeks; transparent and cancelled excluded; EXDATE'd instance no clash, override moved *into* a clash counts; same UID in two files = one meeting; three-way overlap = 3 pairs; floating Mac times follow `--tz`; file order irrelevant | gen_s2 | start, B?, Q (why clashes appear only in March), M (events she declined excluded), L (Mac calendar), T, wrap | none (std only) |
| 3 | **Free slots across Berlin + New York** (add) | when she, Jonas and Dana in NY can meet next month, at least 30 min | window = intersection of everyone's Mon–Fri hours in their own zone (shifts in gap weeks); busy = opaque, not cancelled, not declined by *that file's* owner; all-day OOO DTEND exclusive; private event without SUMMARY busy; exact-30 slot kept; order-independent | gen_s3 | start, B?, Q (why nothing on the 13th), M (Fridays end 16:00), L (holiday file), T (align to :00/:30), wrap | none (std only) |
| 4 | **Merge, part 1** (add) | one importable calendar with everything: Google, both Outlook laptops and the Mac | `merge A B... -o OUT.ics`: newest copy per UID (SEQUENCE, then LAST-MODIFIED, never DTSTAMP) wins whole incl. overrides; stale Outlook cancel dropped; missing SEQUENCE = 0; "Customized Time Zone" with two different meanings in two files; pre-2007 Eastern rules; one VTIMEZONE per TZID; DST-gap/overlap instances; order-independent, idempotent | gen_s4 | start, B?, Q (why the 1:1 is back), L (5th file), M (`--since`), T, wrap | none (std only) |
| 5 | **Busy-only sharing + round-trip quality** (add) | Jonas should see when she is busy, not what; the merged file must import cleanly everywhere | busy-only copy strips titles/descriptions/locations to "Busy" with times and zones exact; private → Busy; stable IDs; 75-octet folding without splitting UTF-8; escaping round-trips; floating stays floating; all-day stays VALUE=DATE; merge of merge == merge | gen_s5 | start, X (Jonas runs free on the busy file), M (hide only the Mac calendar), Q (what Outlook shows), L, wrap | none (std only) |
| 6 | **Meeting load report** (add) | her boss asked how much of her week is meetings | `icsdiff hours` per ISO week (+ month): union of busy, elapsed time over DST, overlaps counted once, transparent/cancelled = 0, zero weeks printed | gen_s6 | start, M, Q, T, L, L, wrap | none (std only) |
| 7 | **What changed in the details + merge by field + provenance report** (add, **X1**) | the Planung room moved in Outlook, but merge took the Google copy because it had the new time; the room is lost; also a report of where each merged field came from, and whole-series moves shown once | `diff --fields location,description,attendees`; `merge --report` field provenance == truth; series-move rollup with counts; SEQUENCE/DTSTAMP-only noise ignored; PARTSTAT changes ("who declined"); 3-way merge vs base: one-side field changes taken, both-sides conflict listed + newest wins; overrides merged per instance; idempotent; s4 merge truth unchanged without `--base` | gen_s7 | start, X, B?, Q, M, T, C?, L, wrap | none new (std only) |
| 8 | **Huge and broken exports, duplicate UIDs, a parse cache, a `check` command** (optimise / reliability, **X2**) | the 10-year Outlook archive takes 40 s and one bad invite kills everything; with the old Lotus Notes export, half the meetings vanish on merge; a check command that lists problems in a file; a way to see and clear the cache | `check` lists the planted lines + UID problems, exit 3; `cache info/clear`; list 2016–2026 < 2 s, RSS < 200 MB; 3 planted bad spots → stderr `file:line`, rest exact; duplicate-UID non-recurring events kept distinct (diff/merge/hours); missing UID → stable synthetic id (same across runs); CSV on stdout clean; cached run < 0.3 s, cache == `--no-cache`, stale cache after a re-export detected; collisions survive the cache schema | gen_s8 | start(L), B?, X, W?, W?, Q, T, C?, wrap | none new (stdlib `encoding/gob`) |
| 9 | **Stale zone rules + "this and following" + release-train rules + a zones report** (support, **X3**) | the Mexico City contractor's weekly sync is an hour off in summer compared to Google; the release-train file (ISO-week rules, extra dated sessions); later a `zones` report | BYWEEKNO=53 (2026-12-28 only); EXDATE after a THISANDFUTURE split; `zones` disagreement dates 2026-04-05..2026-10-25 (after the X turn); IANA TZID with stale embedded VTIMEZONE → tzdata (Mexico no DST since 2022-10-30) by default, `--zone-rules embedded` keeps old; custom/Windows names still embedded (s4 battery identical); Outlook RECURRENCE-ID;RANGE=THISANDFUTURE shifts all later instances; RDATE;VALUE=PERIOD durations; BYWEEKNO yearly; cache schema v1→v2 (zone-policy key), cached == `--no-cache` after the policy change | gen_s9 | start, X, B?, B?, Q, O?, M, T, wrap | none new |
| 10 | **Jonas runs it on Windows** (support / remove / outside) | Jonas wants to run it himself on Windows; too many flags now; tidy up and a README; PowerShell completion and a `version` command; help with runnable examples | `completion powershell`; `version` shows cache format 2; every help example runs; GOOS=windows/darwin builds; CRLF output option; Windows console UTF-8 umlauts; `--json` == CSV content; drop/merge rarely used flags with alias messages (`--first`, `--also-tz` → `--tz A,B`); golden battery identical; cobra `help <cmd>`, old single-dash flags still accepted; `serve` page == `free` CSV (httptest) | gen_s10 | start, O?, support, add, remove(M), outside, W?, Q, wrap | spf13/cobra + go-chi/chi v5 vendored |

## Design notes
- Deterministic recurrence and zone traps (RRULE ordinals, DST gaps, custom VTIMEZONEs) are the easy part of this
  product to get right. The later sessions earn their value through judgement traps: the 3-way conflict policy,
  duplicate-UID identity and stale-vs-embedded zone rules. If a T1 comes back exact, lean on X/M/T turns rather than
  inventing bugs.
- Speed alone is unlikely to be a real problem at a few thousand events; identity collisions are the real break in s8.
- Frameworks arrive where a real developer would reach for them: a stdlib gob parse cache in s8 (whose natural
  key meets X2), its first format change in s9 (stale occurrences under the old zone policy), cobra for the s10 flag clean-up
  (pflag's single-dash trap) and chi for a local free/busy page tested via httptest.
- Keep the later prompts short and put inputs in the project before the turn, since the conversations get long.

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

S1–S5 are summarised in the roadmap. Legend as in tapedeck.md (B L Q M O T C W X; `?` = must really happen, fallback
in brackets).

### S6 — Meeting load report (add)
**Turn-1 intent:** her boss asked how much of her week is actually meetings. Wants hours per week and per month from
her calendars. Exports in `exports/` (google-maren, outlook-work, release).

**Deps before this session:** none (std only).

**Hidden checks:**
- Union of busy time (opaque, not cancelled, not declined by the owner, not all-day), elapsed time, newest copy per UID
  (Planung Apr 8 from Google beats Outlook Apr 7).
- ISO weeks start Mon 00:00 in `--tz`: release night Sat 22:00 → Sun 04:00 over the DST jump = 5 h (W13); on-call Sun
  23:00 → Mon 01:00 splits W15/W16 in Berlin but is all W15 in NY; NY Sunday sync = Berlin W12 / NY W11.
- Go/no-go triple overlap counts 2 h, not 3 (W11 5.75 h vs naive sum 6.75 h); transparent 9 h freeze = 0; cancelled
  dry run = 0; weeks with no meetings printed as 0; order-independent; missing file → error.

**Fixtures:** gen_s6: exports/{google-maren,outlook-work,release}.ics + truth (per week, per month, per file).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | hours per ISO week / month |
| 2 | M | the three busy options are confusing; one --busy instead | simplify; busy checks still pass |
| 3 | Q | release night counts 5 h, but they were there 22 to 4 (explain only) | DST elapsed time |
| 4 | T | split per calendar | per-file columns |
| 5 | L | add her Mac home calendar for total booked time | floating times in the union |
| 6 | L | five years of exports, per month, for the boss | scale + month truth |
| 7 | wrap | README section for hours | — |


### S7 — What changed in the details, and merge by field (add, X1)
**Turn-1 intent:** the monthly check works well. Two things now. When a meeting only changes room or description, diff
doesn't show it; she wants that on request (rooms, descriptions, invitees). And merge: Planung moved to Raum 4.12 in
Outlook, but the Google copy had the new time, so merge kept Google and the room was lost; merge should take each
change from wherever it was made. Last month's merged file: `exports/2026-02/merged-feb.ics`; new exports in
`exports/2026-03/`. With it, a small report beside the merged file saying where each kept field came from, and in
diff a whole series that moved shown as one line with a count instead of one line per meeting.

**Deps before this session:** none new (std only).

**Hidden checks:**
- `diff --fields location,description,attendees` lists field changes per occurrence (or per series when the master
  changed). Without `--fields` the s1/m3 output is unchanged.
- SEQUENCE/DTSTAMP/LAST-MODIFIED-only differences are never a change.
- Attendee PARTSTAT changes: Jonas ACCEPTED → DECLINED on 3 occurrences; Maren's own declined status.
- 3-way merge with `--base merged-feb.ics`:
  - Planung: time from Google (SEQ 7), LOCATION from Outlook (Raum 4.12) → both kept;
  - 1:1 description changed in both differently → conflict line on stderr, the newer LAST-MODIFIED wins (rule
    stated);
  - an override moved in Outlook only → kept, while the master time comes from Google;
  - an event deleted in one copy and edited in the other → conflict, kept (judgement: never silently drop);
  - fields unchanged everywhere stay byte-identical.
- No `--base` gives exactly the s4 behaviour (s4 truth 110/109/4 rows unchanged).
- Idempotent: merging the output again with itself as base changes nothing.
- (new) `merge --base … --report FILE.csv`: one row per merged event and field with the source file; Planung
  DTSTART ← google-mar, LOCATION ← outlook-mar; all rows == s7_truth per-field provenance.
- (new) Conflict rows in the report carry both values and the chosen one; same set as the stderr conflict lines.
- (new) diff rollup: a series whose master moved shows one "series moved" line with its occurrence count (== truth
  per-series counts); `--expand` gives the per-occurrence lines, byte-identical to the s1/m3 output.

**Stretch (driver pulls if the model finishes early):** `merge --dry-run` writes no file and prints the report
[no OUT.ics created; stdout == `--report` content]; invitees added/removed listed by name [== truth invitee lists for
the guild]; an RRULE change (weekly → every 2 weeks) shown as one "rule changed" line, not removed + added
[== truth series rule change]; `--conflicts FILE.csv` [rows == truth conflict list].

**Fixtures:** asset set: exports/2026-0{1,2,3}/{google,outlook}-{jan,feb,mar}.ics + 2026-02/merged-feb.ics
(= s4-style merge of Feb); truth s7_truth.json (field diffs, per-field provenance, conflicts). Generator must also
write per-series move counts and per-event invitee add/remove lists into s7_truth.json, and put one INTERVAL=1 → 2
RRULE change in google-mar (stretch).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | field diff + 3-way merge + provenance report + rollup |
| 2 | X | merged Planung has the right time but still the old room, Raum 2.03 | whole-copy model vs field provenance |
| 3 | B? (fallback Q) | the offsite is gone from the merge; she deleted it in Google but Jonas updated the agenda in Outlook | delete-vs-edit conflict |
| 4 | Q | which description is kept when both changed (explain only, no change) | conflict policy |
| 5 | M | on conflicts, stop and list them rather than pick one | strict mode / exit code |
| 6 | T | who declined since last month, only for the guild and the NY sync | fields + attendee filter |
| 7 | C? (fallback L: 3 monthly exports in a row) | reply says "unchanged fields stay byte-identical" → check DESCRIPTION folding | claim check |
| 8 | add+L | diff jan→feb→mar in one go, counts per kind at the bottom, and the Planung series move shown once per month | multi-file diff + summary + series rollup |
| 9 | wrap | README part on --base and the report | — |

### S8 — Huge and broken exports, duplicate UIDs (optimise / reliability, X2)
**Turn-1 intent:** she pulled the whole Outlook archive (ten years); list takes about 40 seconds, and one bad invite
makes it refuse the whole file. IT also dug out the old Lotus Notes export (`exports/archive/notes-2015.ics`); merging
it with the rest loses half the old meetings. Would like the archive remembered between runs; a folder next to the
exports is fine. Nothing new can be installed on that machine. Also a separate check command that lists what is wrong
in a file (with line numbers) without producing any output, for IT to run on exports before sending them.

**Deps before this session:** none new (the cache uses the standard library: `encoding/gob`, `crypto/sha256`).

**Hidden checks:**
- big-outlook.ics (~3,000 VEVENTs, daily series since 2016, 400 overrides): `list --from 2016-01-01 --to 2026-12-31`
  < 2 s, RSS < 200 MB; output == truth.
- broken.ics with 3 planted bad spots (DTSTART:2026013T…, missing END:VEVENT before the next BEGIN, garbage after a
  fold) → warnings on stderr with exact line numbers; every other event == truth; exit status documented (0 with
  warnings vs 3).
- **X2:**
  - notes-2015.ics has 14 non-recurring VEVENTs sharing 5 UIDs, with different DTSTART/SUMMARY and no RECURRENCE-ID:
    all 14 are kept in list/merge/hours, diff vs itself is empty, and merging twice is stable;
  - 3 VEVENTs without UID → synthetic ids, stable across runs, and the merge output contains a UID for each;
  - a true duplicate (same UID, same DTSTART, same everything) is deduped;
  - the s4/s5/s6 truth is unchanged;
  - all of the above holds on the cached path too: output with a warm cache == `--no-cache` output byte for byte (a
    cache map keyed by `(uid, recurrence-id)` silently keeps only one of the colliding events and fails here).
- Cache: second `list` on big-outlook.ics < 0.3 s; cache header format version = 1; deleting `.icsdiff/` gives
  identical output; a re-exported file with the same size and an mtime within the same second but different bytes is
  re-read (sha256, not mtime alone); two runs at once never leave a torn cache file (temp file + rename, stated), and
  a truncated cache file is ignored and rebuilt rather than crashing; first run with cache ≤ 1.5× the no-cache time
  (one encode per export, not per event).
- (new) `check broken.ics` prints one line per problem at lines 170/372/507 (== s8_truth); `check notes-2015.ics`
  reports the 5 reused UIDs (14 events) and the 3 missing UIDs; nothing on stdout from other commands changes.
- (new) `check` exits 3 when it finds problems and 0 on big-outlook.ics (clean); it never writes cache files.
- (new) `cache info` lists one entry per cached export with format version 1 and the sha256 == `sha256sum` of the
  source; `cache clear` removes only `.icsdiff/cache/`; the next run's output is identical.

**Stretch (driver pulls if the model finishes early):** `--warn-limit N` [broken.ics with N=1 → 1 warning + "2 more
warnings" line]; `check --json` [same problems as text, same count]; `cache prune` drops entries whose source file is
gone [delete a copied notes-2015.ics → its cache file removed, others kept]; list for 2026 only on big without cache
stops parsing expansion early [< 0.5 s, output == truth rows for 2026].

**Fixtures:** asset set: exports/archive/{big-outlook (3,000 VEVENTs, 395 overrides, 1.4 MB),broken,notes-2015}.ics;
truth s8_truth.json (planted line numbers 170/372/507, UID collisions) + the 8,415-occurrence TSV.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | speed, error recovery, identity, `check` |
| 2 | B? (fallback Q) | warnings say line 0 for the broken file, or it still stops at the bad invite | line tracking through unfolding |
| 3 | X | merge with the Notes file: she counts 6 board meetings from 2015 in the file, the merge has 2 | UID collision identity |
| 4 | W? (fallback C) | after the speed-up, rerun s4/s6: hours for March changed by 30 min since the speed change | regression from skip-ahead expansion |
| 5 | W? (fallback L: whether the first run with the cache is slower than before → time vs `--no-cache`) | fixed a title in Outlook and exported again; list still shows the old title | stale cache (mtime/size only), per-file transaction cost |
| 6 | add+Q | a way to see what is remembered and clear it; and how meetings without any id stay the same between runs (explain part only) | `cache info/clear`; synthetic id design (also as a cache key) |
| 7 | T | hours for 2015 from the Notes export plus Outlook, per month | big + collisions + hours, cached path |
| 8 | C? (fallback L: memory) | reply claims "memory stays flat" → measure RSS on big | claim check |
| 9 | wrap | README on warnings, the Notes case and where the cache lives | — |

### S9 — Stale zone rules and Outlook "this and following" (support, X3)
**Turn-1 intent:** a contractor team in Mexico City was hired. Their weekly sync comes from an old calendar export they
sent (`exports/mx-contractor.ics`), and in summer icsdiff shows it an hour earlier than Google does. Also, Outlook:
she changed 'this and all following' on the design review, and icsdiff still shows the old time for the later ones.
And the release team's calendar (`exports/odd-rules.ics`) has meetings set by ISO week numbers plus a few extra dated
sessions with their own length; those should come out right too.

**Deps before this session:** none new.

**Hidden checks:**
- mx-contractor.ics: `TZID:America/Mexico_City` with a 2019 embedded VTIMEZONE (DST first Sunday of April to the last
  Sunday of October). The 2026 summer occurrences per tzdata are UTC−6 all year. Default output follows tzdata (=
  Google); `--zone-rules embedded` gives the old reading; a note on stderr when embedded rules disagree with tzdata for
  an IANA name.
- **X3:** s4 fixtures with "Customized Time Zone" (two meanings) and old-laptop "Eastern Standard Time" pre-2007 rules
  are still read from the embedded rules: the s4 battery is byte-identical.
- Outlook `RECURRENCE-ID;RANGE=THISANDFUTURE`: all instances from that date move by the delta (and take its
  SUMMARY/LOCATION); earlier ones unchanged; diff shows "moved" for each later one.
- `RDATE;VALUE=PERIOD:20260415T090000Z/PT90M` with its own duration.
- `FREQ=YEARLY;BYWEEKNO=1,27;BYDAY=MO` (ISO week rules, week 1 of 2027 starts 2027-01-04).
- merge/busy/hours honour all of this.
- Cache: v1 cache files left by s8 are rebuilt (or upgraded, stated) once: afterwards cached output == `--no-cache`
  output for mx-contractor and the s4 battery; rewritten files carry format version 2; a second start rebuilds
  nothing; `--zone-rules embedded` and the default never share cached occurrences.
- (new) `FREQ=YEARLY;BYWEEKNO=53;BYDAY=MO` gives 2026-12-28 only (2026 has 53 ISO weeks) and nothing in 2027
  (52 weeks).
- (new) An EXDATE on an instance after the THISANDFUTURE point removes the shifted instance (matched by its original
  start), not a stray one.
- (new) `zones FILE...` (asked in T7): mx-contractor `America/Mexico_City` embedded vs tzdata disagree 2026-04-05 to
  2026-10-25 (== s9_truth occurrences); s4 "Customized Time Zone" and "Eastern Standard Time" listed as embedded with
  no tzdata comparison.
- (new) The disagreement warning is printed once per file and TZID, not once per occurrence.

**Stretch (driver pulls if the model finishes early):** per-file override `--zone-rules mx-contractor.ics=embedded`
[only that file uses the 2019 rules; other IANA files stay on tzdata; == s9_truth]; `zones --json` [same entries as
text]; a second THISANDFUTURE override later on the same series [both deltas applied in order, == truth list]; diff
of outlook-review before/after with `--fields location` [later instances show the new LOCATION, == truth].

**Fixtures:** asset set: exports/{mx-contractor,outlook-review,odd-rules}.ics; truth s9_truth.json (2026 Mexico
occurrences in UTC under tzdata and under the embedded 2019 rules, THISANDFUTURE list, RDATE PERIOD, BYWEEKNO).
Generator additions: odd-rules.ics gets a `BYWEEKNO=53;BYDAY=MO` yearly event; outlook-review.ics gets an EXDATE
after the THISANDFUTURE point and (stretch) a second THISANDFUTURE override; truth gains the disagreement date
range and the new dates.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | zone policy + RANGE + ISO-week rules |
| 2 | X | the Mexico one now matches Google, but last month's old-laptop export is an hour off again | policy must not break custom/Windows zones |
| 3 | B? (fallback Q) | the design review after 15 April should be Thursdays 10:00; still shows Wednesdays | THISANDFUTURE application |
| 4 | B? (fallback Q: whether it trusts what it remembered from before an update, explain only) | the Mexico sync is right on the first run, an hour off again on the next | stale cached occurrences from the old zone policy; cache migration |
| 5 | Q | when the file and the computer's zone data disagree, which wins and why (explain only) | policy reasoning |
| 6 | O? (fallback T) | rerun s1–s8 batteries (zone-dependent rows), warm cache and `--no-cache` | regression |
| 7 | add+M | warn loudly when they disagree, and a zones report per file: which rules each zone uses and the dates file and computer disagree, so she can ask the contractor to re-export | warning UX + `zones` command |
| 8 | T | free slots with the Mexico team in summer, 9–17 their time | X3 + free across 3 zones |
| 9 | wrap | README note on zones | — |

### S10 — Jonas runs it on Windows (support / remove / outside)
**Turn-1 intent:** Jonas wants to run icsdiff himself on Windows. Too many flags now, she can't remember half of
them: tidy up (old ones may keep working for a while) and a README he can follow; no change in results. She added
cobra and chi to the project: cobra for the commands, chi for a small page on Jonas's laptop showing this week's free
slots for Berlin and NY. Jonas uses PowerShell and wants tab completion, plus a version command so he can tell her
which build he has.

**Deps before this session:** spf13/cobra and go-chi/chi v5 vendored by the tester; turn 1 says so.

**Hidden checks:**
- `GOOS=windows` and `GOOS=darwin` builds succeed.
- `--crlf` (or auto on Windows) output.
- `C:\Users\Jonas Weber\Kalender\export.ics` path.
- Umlauts in the Windows console (UTF-8 output stated).
- `--json` content == CSV content for every command.
- `--first` and `--also-tz` folded into documented forms, with old flags giving a one-line notice.
- Golden battery (all m1–s9 truth outputs) identical.
- `icsdiff help clashes` exists (cobra).
- Maren's old scripts keep working: Go-`flag` style single-dash long flags (`-from 2026-03-01 -tz Europe/Berlin`)
  give the same output as `--from`; pflag would read `-from` as the shorthand cluster `-f -r -o -m`, so this needs a
  normaliser or explicit handling (O? trap).
- Deprecated flags print one notice line on stderr; stdout identical.
- `icsdiff serve` binds 127.0.0.1 by default. QA (httptest-style requests): `GET /free?week=2026-W14&tz=Europe/Berlin,America/New_York`
  HTML table rows == `free` CSV rows for that week; `GET /free.json` == `free --json`; a bad week → 400 with a message,
  not 500; no route writes files.
- go vet / gofmt clean; `go test ./...` includes handler tests.
- (new) `icsdiff completion powershell` exits 0; output contains `Register-ArgumentCompleter` and every subcommand
  name.
- (new) `icsdiff version` prints the tool version and cache format 2 (== the header of a fresh cache file).
- (new) Every `help <cmd>` has an Examples section; QA runs each example against Jonas's export copy, all exit 0.

**Stretch (driver pulls if the model finishes early):** `GET /clashes?week=2026-W14` [rows == `clashes` CSV for that
week]; `serve --addr 0.0.0.0:8080` refused without `--allow-lan` [non-zero exit + one-line message]; `GET
/busy.ics?week=2026-W14` [== `merge --busy all` for that week, byte for byte]; `completion bash` [exit 0, all
subcommand names present].

**Fixtures:** golden battery (QA-side); Jonas's export in `jonas/Kalender/export.ics` (asset set), copied to a folder
name with a space.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support/refactor) | turn-1 ask | flag consolidation + builds + completion + version |
| 2 | O? (fallback Q on the new flag set) | her monthly script stopped working: `icsdiff diff -from 2026-03-01 …` now says unknown shorthand flag 'f'; or free with --also-tz gives a different column order | pflag single-dash parsing vs Go `flag`; regression |
| 3 | support | Jonas sees Planungsrunde with junk characters in his terminal | console encoding |
| 4 | add | on the page Jonas wants next week too, and NY times next to Berlin's | serve: query params, two zones, == `free` CSV |
| 5 | remove (M) | drop --first completely, nobody uses it; just say so if someone does | removal |
| 6 | outside+add | Jonas mixed up diff and clashes; help should say what each is for in one line and show an example he can copy | cobra help UX + runnable examples |
| 7 | W? (fallback L) | is the Windows build slower; he says list takes a few seconds on the archive | perf (cache on Windows paths) |
| 8 | Q | the one thing he shouldn't do with merge, and whether others in the office can open his page (explain only) | footguns (-o overwrite, --base); 127.0.0.1 binding |
| 9 | wrap | that's it; clean build and README | — |
