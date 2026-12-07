# icsdiff — offline calendar export lister / diff / clash / free / merge tool (Go, stdlib only, offline)

**Domain:** productivity / calendars · **Depth:** 4/5 · **Toolchain:** Go, standard library

**Persona:** Maren, engineering team lead at a ~40-person software company in Berlin; half her
platform team is in New York. She uses Google Calendar for the team, Outlook for company stuff (HR, all-hands) and a
Mac at home. She exports calendars monthly to check what moved, what got cancelled and where she is double-booked, and
compares with her deputy Jonas's calendar. She writes short, practical prompts with concrete dates/times and never
diagnoses code. Jonas is on Windows (s10).

**Why not an existing tool:** OSS mostly *parses* .ics. Expansion is a separate library, and none diff two
exports by occurrence or merge with override/SEQUENCE semantics. Desktop apps do this only inside their own sync.
Nothing small, offline and scriptable does diff + clash + free + merge with correct recurrence and DST.

## Product thinking

**Vision.** The calendar truth-teller across Google, Outlook and Apple. It expands every export exactly like the apps
do, then answers a manager's monthly questions:
- what changed;
- where am I double-booked;
- when can Berlin and NY meet;
- one importable calendar of everything;
- a busy-only copy to share;
- how much of my week is meetings.

**Who uses it and why.** Maren monthly and before planning weeks. Jonas receives busy-only copies and in s10 runs it
himself on Windows. Her boss reads the hours report.

**Core domain model.**
- `Calendar` (file, owner, source app).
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
- cross-platform builds, JSON output, per-command help and a README.

**Prompt guards:**
- Inputs are put in the project as `exports/*.ics` before the prompt.
- Q turns say "just explain, don't change anything yet".
- Never ask for a file "later".

**Product over months:** list/diff → clashes → free slots Berlin+NY → merge part 1 → busy-only sharing →
meeting-load hours → field-level diff + 3-way field merge (clash X1) → huge and broken exports, duplicate UIDs (clash
X2, optimise/reliability) → stale zone rules + Outlook "this and following" (clash X3, support) → Jonas on Windows +
simplify + handover.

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
  RECURRENCE-ID; a synthetic stable UID when missing), applied consistently.
- **X3 (s2/s4 → s9): embedded VTIMEZONE always wins vs current tzdata.** The s2/s4 design rightly trusts an embedded
  VTIMEZONE, which is required for "Customized Time Zone" and pre-2007 Eastern. A 2019 export from a Mexico City
  contractor has `TZID:America/Mexico_City` with an embedded VTIMEZONE that still has DST. Mexico abolished DST in
  October 2022, and Google shows the 2026 meetings an hour different from icsdiff in summer. The policy has to become:
  - IANA-named TZIDs → current tzdata, unless told otherwise;
  - custom names → embedded rules.
  That must not break the s4 custom-zone and pre-2007 fixtures, which use non-IANA or Windows names.

**Fixtures:** `fixtures/gen.py`, gen_m2/m3, gen_s2…gen_s6 + truth (python dateutil/zoneinfo, never by parsing
generated text), cmp_sN.py, qa_sN.sh. Later: gen_s7 (3 monthly Google + Outlook exports + base merged file), gen_s8
(10-year export, broken file, Notes archive), gen_s9 (Mexico 2019 export, Outlook RANGE=THISANDFUTURE, RDATE PERIOD),
gen_s10 (golden battery).

**Test surface (after s6):** `icsdiff list|diff|clashes|free|merge|hours FILE... --from --to --tz` CSV; merge `-o`,
`--since`, `-v`, `--busy all|private|FILE`, `--name`; free `--hours ZONE=…,Fri=…`, `--off`, `--round-start`,
`--ignore`, `--also-tz`, `--first`.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **List and diff my exports** (add) | "I export my Google and Outlook calendars every month. I want to list what's in them for a date range in my zone, and see what changed between last month's and this month's export" | RRULE incl. ordinals/BYMONTHDAY/COUNT/UNTIL, EXDATE, overrides, Windows + custom VTIMEZONE, floating; `diff` OLD NEW (added/removed/moved/changed; Google "this and following" split is not add+remove) | gen.py (m1), gen_m2.py, gen_m3.py | start, B?, Q, L, wrap |
| 2 | **Clashes across my calendars** (add) | "where am I double-booked across Google and Outlook, and which file is each from?" | half-open overlap (touching ≠ clash, also across zones); NY series clash only in the US/EU DST gap weeks; transparent and cancelled excluded; EXDATE'd instance no clash, override moved *into* a clash counts; same UID in two files = one meeting; three-way overlap = 3 pairs; floating Mac times follow `--tz`; file order irrelevant | gen_s2 | start, B?, Q ("why only in March"), M (declined by me excluded), L (Mac calendar), T, wrap |
| 3 | **Free slots across Berlin + New York** (add) | "when can me, Jonas and Dana in NY meet next month, 30 min at least?" | window = intersection of everyone's Mon–Fri hours in their own zone (shifts in gap weeks); busy = opaque, not cancelled, not declined by *that file's* owner; all-day OOO DTEND exclusive; private event without SUMMARY busy; exact-30 slot kept; order-independent | gen_s3 | start, B?, Q ("why nothing on the 13th"), M (Fridays end 16:00), L (holiday file), T (align to :00/:30), wrap |
| 4 | **Merge, part 1** (add) | "I want one calendar I can import with everything: Google, both Outlook laptops and the Mac" | `merge A B... -o OUT.ics`: newest copy per UID (SEQUENCE, then LAST-MODIFIED, never DTSTAMP) wins whole incl. overrides; stale Outlook cancel dropped; missing SEQUENCE = 0; "Customized Time Zone" with two different meanings in two files; pre-2007 Eastern rules; one VTIMEZONE per TZID; DST-gap/overlap instances; order-independent, idempotent | gen_s4 | start, B?, Q ("why is the 1:1 back"), L (5th file), M (`--since`), T, wrap |
| 5 | **Busy-only sharing + round-trip quality** (add) | "Jonas should see when I'm busy, not what. and the merged file should import cleanly everywhere" | busy-only copy strips titles/descriptions/locations to "Busy" with times and zones exact; private → Busy; stable IDs; 75-octet folding without splitting UTF-8; escaping round-trips; floating stays floating; all-day stays VALUE=DATE; merge of merge == merge | gen_s5 | start, X (Jonas runs free on the busy file), M (hide only the Mac calendar), Q (what Outlook shows), L, wrap |
| 6 | **Meeting load report** (add) | "my boss asked how much of my week is meetings" | `icsdiff hours` per ISO week (+ month): union of busy, elapsed time over DST, overlaps counted once, transparent/cancelled = 0, zero weeks printed | gen_s6 | start, M, Q, T, L, L, wrap |
| 7 | **What changed in the details + merge by field** (add, **X1**) | "the room for the Planung moved in Outlook but merge took the Google copy because it had the new time, now I've lost the room" | `diff --fields location,description,attendees`; SEQUENCE/DTSTAMP-only noise ignored; PARTSTAT changes ("who declined"); 3-way merge vs base: one-side field changes taken, both-sides conflict listed + newest wins; overrides merged per instance; idempotent; s4 merge truth unchanged without `--base` | gen_s7 | start, X, B?, Q, M, T, C?, L, wrap |
| 8 | **Huge and broken exports, duplicate UIDs** (optimise / reliability, **X2**) | "my 10-year Outlook archive takes 40 s and one bad invite kills everything; also the old Lotus Notes export, half the meetings vanish when I merge" | list 2016–2026 < 2 s, RSS < 200 MB; 3 planted bad spots → stderr `file:line`, rest exact; duplicate-UID non-recurring events kept distinct (diff/merge/hours); missing UID → stable synthetic id (same across runs); CSV on stdout clean | gen_s8 | start(L), B?, X, W?, Q, T, C?, wrap |
| 9 | **Stale zone rules + "this and following"** (support, **X3**) | "the Mexico City contractor's weekly sync is an hour off in summer compared to Google" | IANA TZID with stale embedded VTIMEZONE → tzdata (Mexico no DST since 2022-10-30) by default, `--zone-rules embedded` keeps old; custom/Windows names still embedded (s4 battery identical); Outlook RECURRENCE-ID;RANGE=THISANDFUTURE shifts all later instances; RDATE;VALUE=PERIOD durations; BYWEEKNO yearly | gen_s9 | start, X, B?, Q, O?, M, T, wrap |
| 10 | **Jonas on Windows, simplify, handover** (support / remove / refactor) | "Jonas wants to run it himself on Windows; there are too many flags now, I forget them; tidy the code and a README" | GOOS=windows/darwin builds; CRLF output option; Windows console UTF-8 umlauts; `--json` == CSV content; drop/merge rarely used flags with alias messages (`--first`, `--also-tz` → `--tz A,B`); golden battery identical; `help <cmd>` | gen_s10 | start, O?, support, remove(M), outside, W?, Q, wrap |

## Design notes
- Deterministic recurrence and zone traps (RRULE ordinals, DST gaps, custom VTIMEZONEs) are the easy part of this
  product to get right. The later sessions earn their value through judgement traps: the 3-way conflict policy,
  duplicate-UID identity and stale-vs-embedded zone rules. If a T1 comes back exact, lean on X/M/T turns rather than
  inventing bugs.
- Speed alone is unlikely to be a real problem at a few thousand events; identity collisions are the real break in s8.
- Keep the later prompts short and put inputs in the project before the turn, since the conversations get long.

## Session plans

S1–S5 are summarised in the roadmap. Legend as in tapedeck.md (B L Q M O T C W X; `?` = must really happen, fallback
in brackets).

### S6 — Meeting load report (add)
**Turn-1 ask:** "My boss asked how much of my week is actually meetings. Can icsdiff give me hours per week, and per
month, from my calendars? The exports are in exports/ (google-maren, outlook-work, release)."

**Hidden checks:**
- Union of busy time (opaque, not cancelled, not declined by the owner, not all-day), elapsed time, newest copy per UID
  (Planung Apr 8 from Google beats Outlook Apr 7).
- ISO weeks start Mon 00:00 in `--tz`: release night Sat 22:00 → Sun 04:00 over the DST jump = 5 h (W13); on-call Sun
  23:00 → Mon 01:00 splits W15/W16 in Berlin but is all W15 in NY; NY Sunday sync = Berlin W12 / NY W11.
- Go/no-go triple overlap counts 2 h, not 3 (W11 5.75 h vs naive sum 6.75 h); transparent 9 h freeze = 0; cancelled
  dry run = 0; weeks with no meetings printed as 0; order-independent; missing file → error.

**Fixtures:** gen_s6: exports/{google-maren,outlook-work,release}.ics + truth (per week, per month, per file).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | hours per ISO week / month |
| 2 | M | "the three busy options are confusing, can they be one --busy?" | simplify; busy checks still pass |
| 3 | Q | "the release night counts 5 h, we were there 22 to 4? just explain" | DST elapsed time |
| 4 | T | "split it per calendar please" | per-file columns |
| 5 | L | "add my Mac home calendar for total booked time" | floating times in the union |
| 6 | L | "five years of exports, per month for the boss" | scale + month truth |
| 7 | wrap | "great, readme section for hours" | — |


### S7 — What changed in the details, and merge by field (add, X1)
**Turn-1 ask:** "icsdiff has been great for the monthly check. Two things now. When a meeting only changes its room or
the description, diff doesn't show it, and I'd like to see that when I ask (rooms, descriptions, who's invited). And
merge annoys me: Planung moved to Raum 4.12 in Outlook, but the Google copy had the new time, so merge kept Google and
I lost the room. Could merge take each change from wherever it was made? Last month's merged file is exports/merged-feb.ics,
the new exports are next to it."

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

**Fixtures:** gen_s7: exports/{google-mar,outlook-mar,google-feb,outlook-feb}.ics + merged-feb.ics (= s4-style merge
of Feb), truth_s7.json (field diffs, merged list + per-field provenance, conflicts).

| T | Type | Prompt sketch (persona voice) | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | field diff + 3-way merge |
| 2 | X | "merged planung has the right time but still the old room, Raum 2.03" | whole-copy model vs field provenance |
| 3 | B? (fallback Q) | "the offsite is gone from merged, I deleted it in google but Jonas updated the agenda in outlook??" | delete-vs-edit conflict |
| 4 | Q | "when both changed the description, which one do you keep? just explain, don't change anything yet" | conflict policy |
| 5 | M | "for conflicts I'd rather it stops and lists them than picks one" | strict mode / exit code |
| 6 | T | "who declined since last month, just for the guild and the NY sync" | fields + attendee filter |
| 7 | C? (fallback L: 3 monthly exports in a row) | reply says "unchanged fields stay byte-identical" → check DESCRIPTION folding | claim check |
| 8 | L | "diff jan→feb→mar in one go, counts per kind at the bottom" | multi-file diff + summary |
| 9 | wrap | "ok good. readme bit on --base pls" | — |

### S8 — Huge and broken exports, duplicate UIDs (optimise / reliability, X2)
**Turn-1 ask:** "I pulled my whole Outlook archive, ten years, and list takes like 40 seconds, and one bad invite
somewhere makes it refuse the whole file. Also IT dug out the export from the old Lotus Notes system (exports/notes-2015.ics),
and when I merge it with the rest half the old meetings vanish."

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
  - the s4/s5/s6 truth is unchanged.

**Fixtures:** gen_s8: exports/{big-outlook,broken,notes-2015}.ics + truth.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | speed, error recovery, identity |
| 2 | B? (fallback Q) | "the warnings say line 0 for the broken one" / "it still stops at the bad invite" | line tracking through unfolding |
| 3 | X | "merge with the notes file: the 2015 board meetings, I count 6 in the file, merged has 2" | UID collision identity |
| 4 | W? (fallback C) | after the speed-up, rerun s4/s6: "hours for march changed by 30 min since the speed change" | regression from skip-ahead expansion |
| 5 | Q | "for meetings with no id at all, how do you keep them the same between runs? just explain" | synthetic id design |
| 6 | T | "hours for 2015 from the notes export plus outlook, per month" | big + collisions + hours |
| 7 | C? (fallback L: memory) | reply claims "memory stays flat" → measure RSS on big | claim check |
| 8 | wrap | "great, readme on warnings and the notes thing" | — |

### S9 — Stale zone rules and Outlook "this and following" (support, X3)
**Turn-1 ask:** "We hired a contractor team in Mexico City. Their weekly sync comes from an old calendar export they
sent me (exports/mx-contractor.ics), and in summer icsdiff shows it an hour earlier than Google does. Also Outlook did
something odd: I changed 'this and all following' on the design review and icsdiff still shows the old time for the
later ones."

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

**Fixtures:** gen_s9: exports/{mx-contractor,outlook-review,odd-rules}.ics + truth (zoneinfo current + an
embedded-rules reference).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | zone policy + RANGE |
| 2 | X | "now the mexico one matches google, but the old laptop export from last month is an hour off again" | policy must not break custom/Windows zones |
| 3 | B? (fallback Q) | "design review after april 15 should be thursdays 10:00, still shows wednesdays" | THISANDFUTURE application |
| 4 | Q | "if the file says one thing and the computer's time zone data says another, who wins and why? just explain" | policy reasoning |
| 5 | O? (fallback T) | rerun s1–s8 batteries (zone-dependent rows) | regression |
| 6 | M | "actually warn me loudly when they disagree, I want to tell the contractor to re-export" | warning UX |
| 7 | T | "free slots with the mexico team in summer, 9–17 their time" | X3 + free across 3 zones |
| 8 | wrap | "good, readme note on zones" | — |

### S10 — Jonas on Windows, simplify, handover (support / remove / refactor / outside)
**Turn-1 ask:** "Jonas wants to run icsdiff himself, he's on Windows. And honestly there are too many flags now, I can't
remember half of them. Could you tidy that up (old ones can keep working for a while), clean up the code, and write a
README he can follow? Nothing should change in the results."

**Hidden checks:**
- `GOOS=windows` and `GOOS=darwin` builds succeed.
- `--crlf` (or auto on Windows) output.
- `C:\Users\Jonas Weber\Kalender\export.ics` path.
- Umlauts in the Windows console (UTF-8 output stated).
- `--json` content == CSV content for every command.
- `--first` and `--also-tz` folded into documented forms, with old flags giving a one-line notice.
- Golden battery (all m1–s9 truth outputs) identical.
- `icsdiff help clashes` exists.
- go vet / gofmt clean.

**Fixtures:** gen_s10 golden battery (QA-side), a Windows-path test folder name with a space.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support/refactor) | turn-1 ask | flag consolidation + builds |
| 2 | O? (fallback Q on the new flag set) | "after the cleanup free with --also-tz gives a different column order" | regression |
| 3 | support | "Jonas says Planungsrunde shows as Planungsrunde with junk in his terminal" | console encoding |
| 4 | remove (M) | "drop --first completely, nobody uses it, just say so if someone does" | removal |
| 5 | outside | "Jonas got confused by diff vs clashes, the help should say what each is for in one line" | help UX |
| 6 | W? (fallback L) | "is the windows build slower? he says list takes a few seconds on the archive" | perf |
| 7 | Q | "what's the one thing he shouldn't do with merge? just explain" | footguns (-o overwrite, --base) |
| 8 | wrap | "that's it, thanks! clean build and README" | — |
