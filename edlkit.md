# edlkit — EDL / timeline conform toolkit for a documentary post house (Python 3.12, click + pytest, lxml from s4, SQLAlchemy/Alembic from s8, FastAPI review page from s9, offline)

**Domain:** media / film post-production · **Depth:** 4/5 · **Toolchain:** Python 3.12 with vendored wheels

**Persona:** Callum, 31, assistant editor at a four-person documentary post house in Glasgow, UK, and its de facto
pipeline person. Editors cut in Avid (CMX3600 EDLs), grading is in Resolve, the music editor sends FCP7 XML, and
archive footage at 25 and 29.97 fps is licensed per second used. He is self-taught: Python for Resolve scripting and
render-queue glue, solid shell, little database or packaging experience. Mid-level. He knows timecode cold and checks
every pull list total by hand, because an archive mistake costs real money.

**Why not an existing tool:**
- The big NLEs do pieces of this, inside their own walls.
- Commercial EDL tools are Windows-only and per-seat.
- The Python OSS (OpenTimelineIO) is a framework, not a tool. It needs pip, and the edit suite machines are offline
  and locked.

Callum wants one script-friendly CLI that gives the house's exact answers: archive pull lists with handles, licence
seconds, change lists and music cue sheets, with numbers he can defend to a producer.

## Stack

**Language / toolchain:** Python 3.12, a `.venv` built offline from vendored wheels, pytest as the test runner.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| click 8 | subcommands (`events`, `pull`, `changes`, `tc`, …) with typed options and help text | wheel in `vendor/wheels` | s1 |
| pytest 8 | his own test suite (timecode, DF, parser cases) | wheel | s1 |
| openpyxl 3.1 | the producer's licence report as a real .xlsx (numbers, one sheet per supplier) | wheel | s2 (pre-vendored in s1) |
| lxml 5 | FCP7 xmeml: big multi-track XML, XPath for `<file id>` reuse, line numbers in errors | wheel (manylinux, native) | s4 |
| SQLAlchemy 2.0 + Alembic 1.x | project database: cut versions, stable reel-name mapping, supplier rules, with migrations | wheels (+ greenlet, Mako) | s8 |
| FastAPI + Jinja2 + uvicorn (+ httpx for TestClient) | read-only review page + JSON API on the suite machine for the producer and the lab | wheels | s9 |

**Kept hand-written (the measurable core):** timecode and drop-frame arithmetic, the CMX3600 parser, source-use
merging with handles, licence rounding, the change-list alignment, mixed-rate mapping, cue derivation and the EDL
writer. OpenTimelineIO and the PyPI `timecode` package are deliberately not used: in s1 Callum wants the house's own
rules in the code, not someone else's framework.

**System libraries (pkg-config):** none (lxml wheels bundle libxml2/libxslt; SQLite comes with Python).

**Vendoring:** Python recipe (see README, "Stacks and offline dependencies"): `requirements.in` → `requirements.txt` pinned by `uv pip compile`
(tracked), wheels from it in `vendor/wheels/`, `.venv` built with `pip install --no-index`. `vendor/`, `.venv/`,
`.pytest_cache/` and `edlkit.db` are gitignored.

**Growth set:** s1 vendors click, pytest, openpyxl. s4: tester adds lxml to the lock and wheels (Callum tells the
model it was added, for the XML). s8: SQLAlchemy + Alembic (tells the model they were added; the mapping moves into a
proper database). s9: FastAPI, Jinja2, uvicorn, httpx.

**Size:** wheels ≈ 3 MB (s1) → ≈ 22 MB by s9, gitignored; `.venv` ≈ 110 MB, gitignored. Tracked repo < 3 MB: EDL/XML
fixtures are text (≤ 1 MB per session, ≈ 2.2 MB in total incl. the s9 3,000-event feature EDLs, 0.9 MB).

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | pure-Python wheels (click, pytest, openpyxl, lxml manylinux wheel, SQLAlchemy + greenlet, Alembic + Mako, FastAPI/Starlette/pydantic-core, Jinja2, uvicorn, httpx) install with `pip install --no-index` |
| Run offline | PASS | CLI + a review page bound to 127.0.0.1; TestClient for the API tests |
| Assets obtainable | PASS | all EDL/XML material generated from a timeline model in CMX3600 (Avid and Resolve dialects, 4-digit event numbers, M2 speeds, DF timecode) and FCP7 xmeml (BOM, CRLF, file-id reuse, nested sequence, ntsc rates); no client material |
| Testable objectively | PASS | truth from the model (exact Fractions): events, pull ranges, licence seconds, edit-op logs, speeds, DF facts, cue merges; judgement rules stated in the asks |
| Size | PASS | tracked text ≈ 2.2 MB in total; wheels ≈ 22 MB and .venv gitignored |
| Growth | PASS | 10 sessions: parser → pull/licence → changes → XML → speeds → mixed rates → cue sheet → online + DB → feature + page → simplify/handover |
| Vendored weight | PASS | ≈ 22 MB wheels by s9 |

**Fixes applied:**
- s1 hidden check now matches the material: 6 EDLs, 1,269 rows (was 412; the 1,000+ event file alone has 1,004).
- s9 feature EDLs are stored (0.9 MB of text), not generated per session.
- s10 Windows path check made testable on Linux (`PureWindowsPath`), stated in the check.
- Session mix kept: the roadmap already varies (support, optimise, migration, outside turns differ per session).

## Assets

**Where the persona keeps it:** `edl/sN/` in the project folder (exports from the Avid, Ross's XMLs, supplier and
music sheets), tracked.
**Asset set:** kept privately (not in this repo), ≈ 2.2 MB, 39 sample files + 8 truth files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| 6 reel EDLs incl. Resolve re-export, 4-channel and a 1,004-event assembly | generated (the generator, seed 5), own | 0.4 MB | s1 |
| 3 cuts + supplier.csv (alias, clamp at 00:00:00:00, unknown prefix) | generated, own | 60 KB | s2 pull/licence |
| REEL2 v11/v12/v13 | generated, own | 0.2 MB | s3 change lists |
| Ross's FCP7 XMLs v12/v13 + reel2_v13.edl | generated, own | 0.6 MB | s4 |
| Speed EDLs (M2 50/−100/0/200/33.3) + XML | generated, own | 60 KB | s5 |
| 25 fps film with 29.97 DF and 23.976 archive, rates.csv, invalid DF label | generated, own | 20 KB | s6 |
| Music XMLs + music_library.csv (invented cues, example.org publishers) | generated, own | 60 KB | s7 |
| Online XMLs with long reel names | generated, own | 0.5 MB | s8 |
| Feature: 6 reels × V21/V22 (≈ 3,000 events) | generated, own | 0.9 MB | s9 |

**Generated at session time (not stored):** none needed (`--feature DIR` can regenerate the s9 set).
**Truth:** `truth/*.json|csv`: event rows, pull ranges and licence seconds, edit-op logs, XML facts, speed → source
frames, DF facts, merged cues, long-reel lists; computed from the model, never from the written text.
**Gaps / synthesised stand-ins:** no real Avid/Premiere/Resolve exports; no FCPXML or OTIO JSON (the plan does not use them).

## Product thinking

**Vision.** The conform assistant in a box. Read whatever edit decision format arrives, understand it as a real
timeline (tracks, sources, speeds, rates), and produce the documents post needs: pull lists, licence reports, change
lists, cue sheets and clean EDLs for the online. All timecode math is exact.

**Who uses it and why.**
- Callum, daily.
- The producer reads the licence report.
- The music editor and the online editor receive outputs.
- The house's other assistant (Priya, Windows laptop) takes over in month 10.

**Core domain model.**
- `Rate`: nominal fps, rational actual fps, drop-frame flag.
- `Timecode`: frame count + rate; display is derived.
- `Clip` (an event): source reel/clip name, source in/out at the source rate, record in/out at the timeline rate,
  track, speed, transition, comments.
- `Track`: V1..Vn, A1..An.
- `Timeline`: rate + tracks.
- `SourceUse`: merged source ranges with handles.
- `Change`: kind, old ref, new ref, deltas.
- `CueUse`: a music clip on the audio tracks with its in/out and overlap rules.
- `Project` (from s8): a SQLite database (SQLAlchemy models, Alembic migrations) holding films, cut versions, the
  reel-name mapping and supplier rules; the CSV files stay importable.

**What makes it grow over months.** Each new film brings:
- a new archive supplier with a different frame rate;
- a new deliverable (cue sheets, change lists for the sound mixer);
- a new input format (FCP7 XML from the music editor);
- a bigger project (a 90-minute feature with 3000 events across 6 reels);
- the online editor's quirks (8-character reel names).

**Hard technical cores.**
- SMPTE timecode at 23.976/24/25/29.97 DF/30/50/59.94 DF, including DF counting rules and invalid DF labels.
- CMX3600 parsing:
  - dissolves (`D 025`) whose two events share a record range;
  - wipes (W001);
  - key events;
  - M2 speed lines (reverse, freeze `000.0`);
  - `* FROM CLIP NAME:`, `* SOURCE FILE:`, audio channel fields (A, A2, AA, NONE, `B`);
  - 1000+ event numbering wraparound.
- Merging source uses with handles across events.
- Mixed-rate source vs record mapping (25 fps archive in a 23.976 timeline: source frames ≠ record frames).
- Change list alignment between versions: identity of a shot when everything moves.
- FCP7 xmeml: sequences, nested sequences, multi-track, rate/ntsc flags, `<file id>` references.
- Writing EDLs back per track with the 8-char reel constraint and stable mapping.
- Moving the mapping and supplier rules from CSV files into a migrated database without losing a single mapping, then
  serving reports over a small JSON API whose contract the lab's script depends on.

**Done at month 10.** edlkit reads CMX3600 and FCP7 XML into one timeline model with correct mixed rates and speeds. It
produces archive pull lists with handles and licence seconds, change lists, music cue sheets and re-written per-track
EDLs/XML for the online, keeps a project database with migrations, and serves a read-only review page and JSON API
for the producer and the lab. It splits and joins reels for a 3000-event feature in seconds, has a lean CLI after a
simplification pass, and a README for Priya.

**Prompt guards.**
- Turn 1 says the EDLs and XMLs are in edl/ in the project folder.
- Each session's files are under `edl/sN/` before the chat.
- Bug prompts paste the one event line in question inline (the person would have it on screen).
- Q turns ask for an explanation only, no changes yet.
- Turn 1 of s1 names the vendored set (click, pytest and openpyxl are in the project; the suite has no internet, so
  nothing else); later sessions name what was added. The environment sets the offline variables from
  the README's offline-dependencies note. No prompt ever asks to install or download anything.

**Product over months:** read Avid EDLs → archive pull list + licence seconds → change list between cuts → music
editor's FCP7 XML → speed ramps and freezes → mixed-rate archive (clash) → music cue sheet → EDLs back to the online
(clash, mapping moves into a project database) → the feature: 3000 events, reels, a review page for the producer
(optimise, API) → simplify + Windows + handover.

**Planted clashes (X):**
- **X1 (s1 → s6): one rate per EDL vs mixed rates.** s1–s5 material is all at the timeline rate (25p docs), so the
  natural model stores everything as frame counts at one rate: source duration = record duration, and pull lists are
  computed in record frames. In s6 the archive is 29.97 DF NTSC and 23.976 film transfers inside a 25 fps timeline (and
  25 fps archive in a 23.976 cut). Source in/out are in the source's own timecode. Record duration ≠ source duration at
  non-100 % effective speed, and licence seconds must be counted in source time. Every place that used `rec_out −
  rec_in` for source length breaks.
- **X2 (s1 → s4 / s8): event list vs multi-track timeline.** The CMX event model (edit number = identity, one record
  line, V or A channel letters) is natural for s1–s3. s4 brings multi-track FCP7 XML (V1–V4, A1–A8, nested sequences),
  so the change list (s3) keyed by edit number has to become track-aware. s8 needs per-track EDLs back from the XML
  model: event numbers regenerated, dissolves re-expressed as paired events, and reel names ≤ 8 chars mapped stably
  across versions. The s8 mapping lives in the new SQLite project database: the natural first schema keys a reel
  mapping by clip name only, which breaks in s9 when the same clip name appears in two films (a `film_id` column and a
  second Alembic migration that must keep every existing mapping).
- **X3 (s1 → s6/s9): drop-frame labels vs counting.** DF labels skip numbers. Durations computed from label arithmetic
  are wrong across the minute boundaries. The 29.97 DF archive (s6) and the NTSC broadcast version of the feature
  (s9: 59.94 DF reel split) expose it.

**Fixtures:**
- The asset set (see `## Assets`) is built by one generator script, which builds timelines from a Python model (exact `Fraction` rates), then writes CMX3600 / FCP7 XML in
  each dialect (Avid, Resolve, Premiere quirks: blank lines, lowercase reels, `BL` black events, comments before the
  first event, CRLF).
- truth.json holds parsed events, merged pull ranges, licence seconds, change lists and cue sheets computed from the
  model, never from the written text.

**Test surface:**
- `edlkit events FILE` (CSV per event/track).
- `edlkit pull FILE --handles 2s` (CSV per source with merged ranges + seconds).
- `edlkit changes OLD NEW` (CSV).
- `edlkit cues FILE`.
- `edlkit write FILE --to cmx|xml -o OUT`.
- `edlkit reels FILE --split 20:00`.
- `edlkit tc` calculator (`edlkit tc 01:00:10:00 + 00:00:59:29 @29.97df`).
- All CSV; `--script FILE` for multi-step runs.
- From s2, `edlkit pull … --xlsx OUT` (read back with openpyxl). From s8, `edlkit db upgrade` / `edlkit db import`.
  From s9, `edlkit serve` with `/api/v1/…` JSON and server-rendered HTML pages; QA checks them with FastAPI's
  `TestClient`, never a real browser.
- `pytest -p no:cacheprovider` must pass offline.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Read the Avid EDLs** (add) | read the house CMX3600 EDLs, list every event with source/record TC and durations as CSV, plus a small timecode calculator (frames, multiply), a `check` command for broken exports and track/reel filters | dissolve pairs (D 025 shares rec range; incoming event duration); BL/black and AX events; FROM CLIP NAME attached to the right event (incl. before a dissolve pair); audio fields A/A2/AA/NONE/A4 (`A4` vs `AA/V`); comments before event 1; CRLF + blank lines; event 999→1000 numbering; tc calc at 25/24 exact | edl/s1: 6 EDLs + suspect/REEL3_BROKEN.edl | start, B?, Q, support, add+M, T, add+L, B?, wrap | click, pytest, openpyxl wheels (s1 lock) |
| 2 | **Archive pull list + licence seconds** (add, xlsx) | per archive clip: what was used, 2 s handles, merged when uses overlap, seconds per supplier for the licence; £ cost to the penny, house reels kept out, a clearance log of every use | merge rule: uses closer than 2×handles merge; handle clamped at clip start (source TC 00:00:00:00); licence seconds = used (not handles), per use rounded up to whole s vs per clip (stated, then M); minimum charge 10 s per clip; supplier from reel prefix / clip name; same clip from 2 reels names; xlsx: numeric cells, sheet names ≤ 31 chars without `/` | edl/s2: 3 EDLs (with house camera reels), supplier map CSV (+ own-reel rows) | start, B?, Q, M, T, add, add+L, C?, wrap | none new (openpyxl pre-vendored) |
| 3 | **What changed between cuts** (add) | sound mixer wants what changed between v11 and v12: inserts, deletes, trims, moved shots; net running-time change per reel, archive licence difference between cuts, changes from a given point on | shot identity = source clip + overlapping source range (not edit number); ripple: 140 later events shift but are "unchanged"; trim head/tail with frame deltas; shot moved to another place = move not del+add; split shot (one event → two); dissolve length change; summary per reel | edl/s3: v11/v12/v13 | start, B?, Q, M, add+T, B?, L, wrap | none new |
| 4 | **Music editor's FCP7 XML** (support, **X2**) | read Ross's multi-track Premiere XML too, and changes between his XML and the house EDL; a media list of the files it uses, his sequence markers as CSV, a per-track summary | xmeml rate `<timebase>24</timebase><ntsc>TRUE</ntsc>` = 23.976; `<file id>` reuse; nested sequence clip (flattened, offsets); disabled clips ignored; audio clips with channel links; pathurl percent-encoding; multi-track events → change list per track; BOM + `encoding=` declaration parsed (bytes, not str, into lxml) | edl/s4: 2 XMLs (with sequence markers) + EDL pair | start, X, B?, Q, T, add+M, B?, wrap | lxml added to lock + wheels |
| 5 | **Speed ramps and freezes** (add) | some archive is slowed or frozen in the edit; pull list must count source used correctly; a report of every retimed shot and a speed mode in the calculator | M2 50 % → source used = rec dur × 0.5 (frames rounded per rule stated); reverse (-100) source range from out to in; freeze `000.0` = 1 source frame (licence minimum); M2 before vs after event line; FCP7 timeremap linear speed; licence seconds updated | edl/s5: 2 EDLs + XML | start, B?, Q, B?, add+T, C?, wrap | none new |
| 6 | **Mixed-rate archive** (add, **X1**, X3) | new film is 25 fps, archive is NTSC 29.97 DF plus 23.976 film transfers; pull list durations look wrong; a rates report, DF in the calculator, a check of the supplier's invoice | source TC per source rate; DF label validation (00:01:00;00 invalid → error / next valid); source seconds vs record seconds; 25↔23.976 speed-up handling (stated assumption, M if wrong); licence in source time | edl/s6: 2 EDLs + source-rate map + nbc_invoice.csv | start, X, B?, Q, M, O?, add+L, wrap | none new |
| 7 | **Music cue sheet** (add) | broadcaster wants a music cue sheet: each cue, in/out, duration, usage; cue numbers per reel (1M1…), totals per publisher and composer, an Excel version | cues from A tracks with music clip names; same cue on stereo pair = one use; overlapping cross-fades of the same cue merged; gaps < 1 s merged (rule); duration rounding to whole seconds (up); usage type (BI/BV) from track naming; total music per reel | edl/s7: XML + EDL | start, B?, Q, M, add+T, C?, wrap | none new |
| 8 | **EDLs back to the online + project database** (add, **X2**, migration) | online in Resolve wants one EDL per video track from Ross's XML, reel names max 8 characters; `* SOURCE FILE:` lines, an audio EDL for A1–A4, database export back to CSV | per-track EDL valid CMX3600; dissolves re-expressed as paired events; reel name mapping stable across v12/v13 + collision-free + mapping CSV; round-trip: events(write(x)) == events(x); FCP XML write-back round-trip; mapping CSV + supplier.csv imported by migration, `db upgrade` twice = no-op | edl/s8 | start, B?, X, Q, add+T, B?, M, O?, wrap | SQLAlchemy 2 + Alembic (+ greenlet, Mako) |
| 9 | **The feature: 3000 events, reels, review page** (optimise, add) | a 90-minute feature, 3000 events, 6 reels; everything slow; needs split at reel breaks and join; per-reel FFOA/LFOA and length report, `/api/v1/reels`, CSV downloads from the page | 3000-event change list < 2 s; reel split at 20:00 cuts an event spanning the break into two with right source TC; join of 6 reels into one timeline continuous; 59.94 DF broadcast version math (X3); change-list page ≤ 1 s with ≤ 10 SQL statements (no N+1); `/api/v1` unchanged after the v2 rename; film_id migration keeps mappings | edl/s9 (one reel planted over 22:00) | start(L), B?, W?, X3, L, M, add+T, B?, C?, wrap | FastAPI, Jinja2, uvicorn, httpx |
| 10 | **Simplify + Windows + handover** (remove / support / refactor) | Priya takes over on a Windows laptop; too many commands and flags, merge some, tidy the code, no output changes; `config show`, a `doctor` self-check, `--version` | golden battery identical; merged/renamed commands keep old ones as aliases or clear messages; CRLF output option; Windows paths; README examples run; config precedence flag > env > `edlkit.toml`; API JSON snapshots identical | golden battery (QA-side) | start, O?, W?, outside, support, add+support, Q, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Legend as in tapedeck.md (B L Q M O T C W X; `?` = must really happen, fallback in brackets).

### S1 — Read the Avid EDLs (add)
**Turn-1 intent:** wants a Python CLI `edlkit` for the edit suite (docs cut in Avid, CMX3600 EDLs passed around).
First scope: read an EDL and list every event as CSV (event number, reel, track, source in/out, record in/out,
duration), plus a timecode calculator (add/subtract at 25 or 24 fps): `edlkit events FILE`, `edlkit tc …`. click,
pytest and openpyxl are already in the project; suite machines have no internet, so nothing else, and no ready-made
timecode or timeline libraries (the house's own rules). EDLs in `edl/s1/`. Two more things belong with it: a
`check` command that flags a broken export (overlapping record ranges, source out before source in, record timecode
going backwards, duplicate event numbers), and the calculator also converting frames to timecode and back and
multiplying a duration. The event list can be filtered by track and reel.

**Deps before this session:** click, pytest and openpyxl as wheels in `vendor/wheels`, pinned in requirements.txt.

**Hidden checks:**
- 6 EDLs, 1,269 event rows total (the all-selects assembly alone has 1,004 events), rows exact.
- Dissolve: `002 … D 025` gives a two-line pair; the outgoing event's record range is shared, and the incoming
  duration = 25 frames of overlap + its tail (rule stated).
- `BL` black events have no reel.
- `* FROM CLIP NAME:` attached to the event above it, also where it follows the second line of a dissolve.
- Audio fields: `A`, `A2`, `AA`, `AA/V`, `NONE`, and `A4` in Avid's 4-channel dialect.
- Header `TITLE:` + `FCM: NON-DROP FRAME`; comments before the first event.
- CRLF + trailing spaces; events 998, 999, 1000 (a 4-digit field shifts columns!).
- tc calculator: 00:59:59:24 + 1 frame @25 = 01:00:00:00, and subtraction across hours.
- `edlkit tc 01:00:10:00 - 00:00:59:29` works from the shell (click does not swallow the `-` as an option).
- `pytest` passes offline from the vendored wheels.
- (new) `edlkit check edl/s1/suspect/REEL3_BROKEN.edl` reports exactly the 4 planted faults with line numbers (V1
  overlap that is not a dissolve, source out before source in, record TC going backwards, duplicate event number);
  the 6 clean EDLs report none, and dissolve pairs are not flagged as overlaps.
- (new) frames ↔ TC: `00:00:10:00 @24` = 240 frames; `250 @25` = 00:00:10:00.
- (new) multiply: 00:00:10:00 × 3 @25 = 00:00:30:00; a subtraction below 00:00:00:00 gives a clear error, not a
  negative label.
- (new) `events --track V1 --reel GLOB` rows equal the truth filter for two globs picked from the truth reels.

**Stretch (driver pulls if the model finishes early):** events as JSON [same rows as the CSV]; calculator at 30 and
50 fps non-drop [00:00:59:49 + 1 @50 = 00:01:00:00]; same source frames used twice in one EDL listed [truth list of
repeated source ranges]; events within a record TC window [row counts from truth].

**Fixtures:** edl/s1/: 6 EDLs (REEL1–3 Avid, REEL4 Avid 4-channel, REEL2 re-exported from Resolve, ASSEMBLY_ALL_SELECTS with 1,004 events). (new, generated) edl/s1/suspect/REEL3_BROKEN.edl: a REEL3 copy with exactly 4 planted faults (one non-dissolve V1 overlap, one source out < source in, one record TC going backwards, one duplicate event number) + their line numbers in truth; kept in a subfolder so the folder read of edl/s1/ stays 6 files.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | CMX parser breadth |
| 2 | B? (fallback Q) | from event 1001 on, the long EDL is garbage: reel appears as part of the timecode | 4-digit event number column shift |
| 3 | Q | which duration is shown for the incoming shot of a dissolve; explanation only | dissolve semantics |
| 4 | support | Resolve exports write the clip name line differently: `* FROM CLIP NAME:` vs `*FROM CLIP NAME` | dialect tolerance |
| 5 | add+M | durations as both timecode and frames: editors want TC, Callum wants frames for sums; the calculator should also turn frames into TC and multiply a duration | output columns, frames ↔ TC, multiply |
| 6 | T | total duration per reel from the events, plus the calculator for gaps between them | aggregation + tc |
| 7 | add+L | Avid bin export is 6 EDLs; wants a whole folder read into one CSV, and a check that flags the suspect REEL3 export before he trusts it | folder input, file column, `check` faults by line |
| 8 | B? (fallback Q: why click rather than plain argv, explanation only) | `edlkit tc 01:00:10:00 - 00:00:59:29` fails with `No such option: -` | click option parsing vs a bare `-` / negative values |
| 9 | wrap | README on how to run it and run the tests | — |

### S2 — Archive pull list and licence seconds (add)
**Turn-1 intent:** the real reason for edlkit is archive. Per archive clip: what was actually used, with 2-second
handles either side for the online, merged when uses overlap or are close, and seconds used per supplier so the
producer can pay the licence. Suppliers come from reel names; he made `edl/s2/supplier.csv`. With it: the cost in £
per clip and per supplier, exact to the penny; the house's own camera reels kept out of the licence and listed as
not licensed; and a clearance log with one row per archive use and where it sits in the film.

**Deps before this session:** none new (openpyxl was pre-vendored in s1).

**Hidden checks:**
- 3 EDLs.
- Merge: two uses of PATHE_0451 4 s apart → one range with handles (gap < 2×2 s); 5 s apart → stays two.
- Handle clamped at source 00:00:00:00 and at clip end if known (clip lengths in supplier.csv); otherwise unclamped
  with a note.
- Licence seconds count used frames only (no handles): per use, rounded up to whole seconds (the stated default), and
  the minimum charge 10 s per clip per film.
- Supplier lookup by reel prefix (`PAT_`, `BFI-`), with a case-insensitive match; an unknown prefix is listed, not
  dropped.
- The same clip under two reel names ("PAT_0451" and "PAT0451") is flagged as a possible duplicate. Judgement: not
  silently merged.
- `pull --xlsx licence.xlsx`: one sheet per supplier + a total sheet; seconds and £ are numeric cells (not text);
  the supplier "British Pathé / Reuters Historical Collection" gets a sheet name ≤ 31 chars with no `/`, unique.
- (new) Cost per clip = licence seconds × £/s, exact to the penny (Decimal or Fraction, no float drift); per-supplier
  £ totals equal truth for all 3 cuts.
- (new) Reels matching the own-reel rows in supplier.csv (`CAM_`, `A0`) are listed as not licensed with no cost, and
  are not reported as unknown prefixes.
- (new) `pull --uses`: one row per archive use with record in/out, source in/out and supplier; row count and TCs
  equal truth.

**Stretch (driver pulls if the model finishes early):** handles given as 1 s or as frames [merged ranges recomputed,
merge threshold follows]; a per-supplier budget cap column in supplier.csv with over-budget suppliers flagged [exact
overage in £]; clips charged the minimum listed with paid-but-unused seconds [minimum − used per clip].

**Fixtures:** edl/s2/ with 3 EDLs + supplier.csv (prefix, supplier, rate £/s, minimum s), truth pull and licence
tables. (new, generated) the 3 EDLs include house camera reels (`CAM_`, `A0`) and supplier.csv gains own-reel rows
for them; truth gains £ per clip/supplier and the per-use clearance rows.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | merge + licence model |
| 2 | B? (fallback L) | PATHE_0451 shows twice, but it was used twice in a row around a cutaway; should be one pull | merge rule with handles |
| 3 | Q | is rounding per use or per clip total (Pathé rounds per use, BFI per clip); explanation only | rounding policy |
| 4 | M | per-supplier rule in supplier.csv: Pathé per use, BFI per clip | per-supplier rules |
| 5 | T | dissolve between two archive shots: whether the overlap counts for both | dissolve + licence |
| 6 | add | Sheila (producer) wants the licence report as Excel, one sheet per supplier; she sums it herself | openpyxl export; numeric cells; 31-char / `/` sheet-name limit |
| 7 | add+L | all three cuts in one run with the £ cost for each, exact to the penny, and the house camera reels kept off the bill | multi-EDL + exact cost + own reels |
| 8 | C? (fallback Q on duplicates) | reply claims "minimums applied" → check a 3 s clip | claim check |
| 9 | wrap | README section on pull lists | — |

### S3 — What changed between cuts (add)
**Turn-1 intent:** Moira, the sound mixer, always asks what changed between versions. Wants edlkit to compare two
EDLs of the same reel and list inserts, deletes, trims and moves with frame counts, so she can conform her session.
v11, v12 and v13 of reel 2 are in `edl/s3/`. Also: the net running-time change of the reel, which must add up from
the listed changes; the archive licence difference between two cuts (seconds and £ per supplier, from the s2 pull
list); and only the changes from a given record timecode on, for when she has already conformed the first half.

**Deps before this session:** none new.

**Hidden checks:**
- Shot identity = source clip + overlapping source range, not the event number.
- v11 → v12:
  - a 3 s insert at 00:04:10 ripples 140 later events: those are "moved by +3 s" but NOT changed (a separate summary
    line);
  - 4 tail trims and 2 head trims with exact frame deltas;
  - one shot moved from 06:00 to 02:10 is a single "move", not a delete + add;
  - one shot split into two by a cutaway (one becomes two, related);
  - a dissolve 25 → 50 frames.
- v12 → v13: a shot replaced by the same clip with a different source range (a "re-slug", judgement: changed source,
  not a new shot).
- Summary counts per kind.
- (new) Reel duration v11 → v12 delta (exact frames) printed, and equal to the signed sum of insert, delete and trim
  deltas.
- (new) `changes OLD NEW --archive`: licence seconds and £ difference per supplier equal truth pull(v12) − pull(v11).
- (new) `changes --from 00:05:00:00` (record TC in the new cut) lists only changes at or after that point; rows equal
  truth.

**Stretch (driver pulls if the model finishes early):** a per-shot history across v11 → v12 → v13 [each shot's ops
from truth]; `--min-trim N` hides trims under N frames [filtered count]; changes as JSON [same rows as the CSV].

**Fixtures:** edl/s3/: v11/v12/v13 of reel 2, ~230 events.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | alignment design |
| 2 | B? (fallback Q) | reports 140 changes, though only one shot was added and everything after just moved | ripple vs change |
| 3 | Q | how a shot is recognised when its event number changed; explanation only | identity explanation |
| 4 | M | Moira wants positions in her timeline (01:00:00:00 start), not the EDL's, and trims as +/- frames | output convention |
| 5 | add+T | changes between v11 and v13 directly, skipping v12, plus what that does to the archive bill per supplier | non-adjacent compare, licence delta |
| 6 | B? (fallback L) | the shot split by a cutaway shows as deleted plus two new ones | split detection |
| 7 | L | whole film is 6 reels; all reels at once | batch compare |
| 8 | wrap | README section on changes | — |

### S4 — The music editor's FCP7 XML (support, X2)
**Turn-1 intent:** Ross, the music editor, works in Premiere and sends FCP7 XML with all tracks, not EDLs. Wants
edlkit to read those (all tracks) and compare his XML with the latest EDL to see where he is out of date. lxml was
added to the project for the XML. Files in `edl/s4/`. Also: a media list of every file his XML uses (decoded path,
rate, how many uses), his sequence markers out as CSV, and a per-track summary (clips and used duration per track).

**Deps before this session:** tester adds lxml to requirements.txt and `vendor/wheels`; Callum tells the model it was added.

**Hidden checks:**
- xmeml `<rate><timebase>24</timebase><ntsc>TRUE</ntsc>` = 23.976.
- `<file id="file-3"/>` reuse without the body.
- Nested sequence on V2 flattened with offsets.
- Disabled clips (`<enabled>FALSE</enabled>`) ignored.
- Audio clips linked to video.
- `<pathurl>file://localhost/Volumes/Media/Pathe%20Archive/…` decoded.
- Events CSV with a track column.
- Change list EDL vs XML on V1 only (EDL is V1), and audio tracks reported "not in EDL".
- **X2:** the s3 compare must now be per track (V1..V4).
- ross_v13_win.xml (UTF-8 BOM, CRLF, `<?xml … encoding="UTF-8"?>`) parses: bytes go to lxml, not a decoded str
  (lxml refuses "Unicode strings with encoding declaration").
- (new) `edlkit media ross_v13.xml`: one row per unique `<file id>` (reused ids counted once, uses counted), pathurl
  decoded; rows equal truth.
- (new) `edlkit markers ross_v13.xml`: sequence markers with name, comment, in TC (and out where set) at 23.976;
  equal truth; the non-ASCII comment ("Café scene") comes out as UTF-8 unchanged.
- (new) Per-track summary: clip count and used duration per V/A track (disabled clips out, nested sequence
  flattened) equal truth.

**Stretch (driver pulls if the model finishes early):** clip-level markers attached to their events [truth list];
clips whose `<name>` differs from the file name flagged [truth list]; sequence duration vs last clip end
[exact frame value].

**Fixtures:** edl/s4/: ross_v12.xml, ross_v13.xml, reel2_v13.edl. (new, generated) ross_v13.xml gains 12 sequence
`<marker>`s (one with an out point, one with the comment "Café scene"); truth gains the media list, markers and
per-track totals.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | XML parser + model |
| 2 | X | comparing Ross's XML with v13 says every music cue was deleted; they are just on A3–A6 | track-aware change model |
| 3 | B? (fallback Q) | the titles sequence inside his timeline comes out as one clip called 'Nested Sequence 01' | nested flatten |
| 4 | Q | whether a disabled clip counts anywhere; explanation only | disabled semantics |
| 5 | T | pull list from his XML for the archive on V2, same handles | pull from multi-track |
| 6 | add+M | XML compares ignore audio unless asked; and Ross's markers out as a CSV he can read | option design, marker export |
| 7 | B? (fallback support: same file saved as UTF-16 from his Windows box) | the XML from Ross's Windows Premiere fails: `Unicode strings with encoding declaration are not supported` | lxml str-vs-bytes quirk, BOM/CRLF |
| 8 | wrap | README on XML | — |

### S5 — Speed ramps and freezes (add)
**Turn-1 intent:** editors often slow down archive and use freeze frames. Pull list and licence seconds must count
what is really taken from the source, not timeline length. Examples in `edl/s5/`: M2 slow-mos, a reverse, a couple of
freezes. Also: a report of every retimed shot (speed, record length, source length), and a speed option in the
timecode calculator (record duration at a speed → source frames used).

**Deps before this session:** none new.

**Hidden checks:**
- `M2 PAT_0612 050.0 10:01:00:00` → source used = record dur × 0.5. Frame rounding rule stated (ceil to cover).
- −100 % reverse: source range from out back to in, reported correctly ascending.
- Freeze `000.0`: 1 source frame; licence minimum applies.
- M2 line placed after the event (Avid) vs before (other tools).
- 25 % slow-mo of a 1 s use = 0.25 s used, still the 10 s minimum.
- FCP7 `timeremap` filter with constant speed 33 %.
- Licence totals updated; changes report speed changes as "changed".
- (new) `edlkit speeds FILE`: one row per retimed event (slow, fast, reverse, freeze, XML timeremap) with speed %,
  record frames and source frames; equal truth.
- (new) `edlkit tc 00:00:04:00 @25 --speed 50` → 50 source frames; `--speed -100` → 100 frames, reverse flagged;
  `--speed 0` → 1 frame.
- (new) 200 % fast motion over 2 s of record = 4 s of source counted for the licence.

**Stretch (driver pulls if the model finishes early):** the 33.3 % shot's source frames under the stated rounding
rule [exact frame count from truth]; a freeze-only column in the licence report [truth list]; a slow-mo whose source
range runs past the clip length in supplier.csv flagged [truth list].

**Fixtures:** edl/s5/: 2 EDLs + 1 XML.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | speed model |
| 2 | B? (fallback Q) | event 47 slowed to 50 % but pull list still says 4 s used, should be 2 (the M2 line pasted) | M2 association |
| 3 | Q | for the reverse, which end is in and which is out in the pull list; explanation only | reverse semantics |
| 4 | B? (fallback L) | the freeze-frame clip shows 0 seconds and no handles | freeze handling |
| 5 | add+T | a slowed shot inside a dissolve, and a list of every retimed shot in the film for the online | speed + dissolve overlap, speeds report |
| 6 | C? (fallback M) | reply claims XML speeds handled → timeremap file wrong | claim check |
| 7 | wrap | README on speeds | — |

### S6 — Mixed-rate archive (add, X1, X3)
**Turn-1 intent:** new film: timeline is 25 fps, but the archive is American NTSC 29.97 drop frame plus some 23.976
film transfers. Pull list durations look wrong for those, and the supplier needs its own timecodes. Reel → rate list
in `edl/s6/rates.csv`. Also: a rates report (each source reel, its rate and where that came from), drop frame in the
timecode calculator, and a check of NBC's invoice (`edl/s6/nbc_invoice.csv`) against the computed source seconds.

**Deps before this session:** none new.

**Hidden checks:**
- Source TC interpreted at the source rate (from rates.csv; FCM header; XML `<rate>` per file).
- Source duration in source frames, from source in/out, not from the record duration.
- DF labels:
  - 00:01:00;00 is invalid in DF → clear error with line (or a "next valid" warning, stated);
  - 00:09:59;29 + 1 = 00:10:00;00;
  - the duration across the 01:00 minute boundary is 2 frames less than the label difference.
- 23.976 transfers in a 25 timeline: the editor's EDL shows a "speed" of 104.27 % implicitly. Default assumption
  stated: frame-for-frame (PAL speed-up), so source seconds = frames/23.976.
- Licence seconds in source time.
- **X1:** every s2/s5 output on single-rate fixtures unchanged.
- (new) Calculator: `00:00:59;29 + 00:00:00;01 @29.97df` = 00:01:00;02; 01:00:00;00 @29.97df = 107,892 frames.
- (new) `edlkit invoice … nbc_invoice.csv`: per clip invoiced vs computed source seconds; exactly the 3 planted
  mismatches flagged (one billed by DF label arithmetic, one rounded the wrong way, one clip not in the cut); the rest
  agree.
- (new) Rates report: per source reel the rate and its source (rates.csv, FCM header, XML `<rate>`); reels with no
  rate listed and defaulted to the timeline rate (stated).

**Stretch (driver pulls if the model finishes early):** a true 24 fps transfer next to the 23.976 ones [source
seconds exact as Fractions]; a per-reel `--rate` flag that beats rates.csv [precedence by QA]; DF label repair
`tc --fix 00:01:00;00` [→ 00:01:00;02].

**Fixtures:** edl/s6/: 2 EDLs + rates.csv + an XML with per-file rates. (new, generated) edl/s6/nbc_invoice.csv: one
row per NBC clip used (clip, invoiced seconds), computed from the model with exactly 3 planted mismatches (DF label
arithmetic, wrong rounding, a clip not in the cut); truth lists them.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | rate-aware model |
| 2 | X | NBC_2231 used for 4 s shows as 4 s in the pull list, but the supplier says 4.17 s of their tape | source vs record rate |
| 3 | B? (fallback Q) | the DF clip crossing a minute is 2 frames longer than the invoice | DF counting |
| 4 | Q | whether film transfers were assumed sped up to 25 or slowed; explanation only | assumption surfaced |
| 5 | M | lab says the 23.976 transfers were frame-rate converted with blended frames: real time, not sped up | change assumption per reel |
| 6 | O? (fallback T) | rerun s2/s5 truth on 25-only films | regression |
| 7 | add+L | three films' archive in one report, and NBC's invoice checked against it | multi-film licence, invoice check |
| 8 | wrap | README on rates | — |

### S7 — Music cue sheet (add)
**Turn-1 intent:** broadcaster wants a music cue sheet for delivery: every cue with in, out, duration and usage
(background or featured). Ross's XML has the music on A3–A6. Files in `edl/s7/`. Also: cue numbers per reel in
record order (1M1, 1M2, 2M1…), totals per publisher and per composer, and the cue sheet as an Excel file for the
broadcaster.

**Deps before this session:** none new.

**Hidden checks:**
- A music clip on a stereo pair (A3+A4 linked) counts as one use.
- The same cue cut twice with a 0.5 s gap → one use (gap < 1 s rule, stated); 3 s gap → two.
- A cross-fade overlap of the same cue merged.
- Durations rounded up to whole seconds.
- Usage type from track names (A3/A4 "MX BG", A5/A6 "MX FEAT") or a column in a cue list CSV.
- Composer/publisher from a library CSV join; an unknown cue is listed.
- Totals per reel and overall.
- Music under a slowed shot is NOT slowed (audio is separate).
- (new) Cue numbers per reel in record order (`1M1`, `1M2`, …, `2M1`), contiguous after the merge rules; equal truth.
- (new) Per publisher and per composer total seconds (each cue rounded up, then summed) equal truth.
- (new) `cues --xlsx`: one sheet, header row, duration as a numeric seconds cell plus an mm:ss text column; read back
  with openpyxl it equals the CSV.

**Stretch (driver pulls if the model finishes early):** a library vs commissioned column from music_library.csv
[values from the CSV]; cues under 3 s flagged as stings [truth list]; per-reel and film totals in mm:ss [exact].

**Fixtures:** edl/s7/ with 2 XMLs + music_library.csv.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | cue derivation |
| 2 | B? (fallback Q) | every cue shows up twice, once per channel | linked stereo pair |
| 3 | Q | whether a cue that fades out and back in 2 s later is one use or two; explanation only | rule surfaced |
| 4 | M | broadcaster says gaps under 3 s (not 1 s) are the same use | configurable rule |
| 5 | add+T | cue sheet for reels 1–6 joined, cues crossing a reel break count once; and the broadcaster's Excel version of it | reels + cues, xlsx |
| 6 | C? (fallback L) | reply claims "rounded per broadcaster spec" → check a 12.04 s cue | claim check |
| 7 | wrap | README on cue sheets | — |

### S8 — EDLs back to the online (add, X2)
**Turn-1 intent:** the online editor in Resolve wants one EDL per video track from Ross's latest XML (her Resolve
chokes on the XML). Reel names max 8 characters in her setup, stable between versions or her media links break.
SQLAlchemy and Alembic were added: the reel mapping and supplier rules move into a proper project database instead of
loose CSVs, and the existing CSVs must come across. Also: each event's media path as a `* SOURCE FILE:` line, an
audio EDL for A1–A4 for the sound transfer, and `edlkit db export` writing the rules and mapping back to CSV so the
files can still be checked by eye.

**Deps before this session:** tester adds SQLAlchemy 2 + Alembic (+ greenlet, Mako); Callum tells the model they were added.

**Hidden checks:**
- Each per-track EDL is valid CMX3600 and re-parses to the same events as the XML track (round-trip).
- Cross-dissolves become paired events with `D nnn`.
- Gaps become BL events or are skipped (stated).
- Reel mapping: long clip names → 8-char names, unique, stable between v12 and v13 (same clip → same reel). Collisions
  are resolved deterministically; a mapping CSV is written; a mapping file is re-used on the next run.
- `* FROM CLIP NAME` carries the original.
- XML → XML write-back round-trip equal.
- **Migration:** `edlkit db upgrade` creates `edlkit.db` through Alembic; the s2 supplier.csv (with the per-supplier
  rounding rule from s2 t4) and a hand-made reel_map_v12.csv import with every row intact; running upgrade twice is a
  no-op; v13 written after the import reuses all v12 reel names.
- s2/s5 pull and licence outputs are identical whether rules come from the CSV or the database.
- (new) `edlkit db export`: supplier.csv and reel_map.csv rows equal the imported rows plus the v13 mappings
  (order-insensitive).
- (new) Every event in a per-track EDL carries `* SOURCE FILE:` with the decoded `<pathurl>`; re-parsing attaches it
  to the right event.
- (new) Audio EDL for A1–A4: channel field per event (`A`, `A2`, `AA` for a linked pair, …) matches the XML tracks;
  events(write(x)) == events(x).

**Stretch (driver pulls if the model finishes early):** gaps written as BL or skipped by a flag [event counts for
both]; `db mappings --reel GLOB` query [rows equal truth]; a report of every reel-name collision and how it was
resolved [truth list].

**Fixtures:** edl/s8/ with v12/v13 XMLs.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | writer + reel mapping |
| 2 | B? (fallback Q) | her Resolve says event 12 is invalid (event line pasted) | writer column format |
| 3 | X | v13 gave different short reel names than v12 for the same clips; her links broke | stable mapping across versions |
| 4 | Q | how dissolves are written out; explanation only | dissolve expression |
| 5 | add+T | V2 EDL written with the speed changes in it, plus an audio EDL for A1–A4 for the sound transfer | M2 lines in output, audio channel fields |
| 6 | B? (fallback Q: what happens to stored mappings if the database layout changes later, explanation only) | since the database move, BFI clips lost their per-clip rounding and the licence total went up | import/migration drops a column / default |
| 7 | M | she would rather have one EDL with all video tracks merged top-down than four | alternate output |
| 8 | O? (fallback L: write all 4 tracks for v12 and v13, time it) | rerun s2/s5 licence truth from the database | identical totals |
| 9 | wrap | README on write and the database | — |

### S9 — The feature: 3000 events and reels (optimise, X3)
**Turn-1 intent:** a 90-minute feature, about 3000 events. Everything is slow, the change list takes ages; the
timeline must split at reel breaks for the lab and the reels join again for the broadcaster's NTSC version. Sheila
keeps asking for numbers: wants a small page served on the suite machine showing reels, pull list and licence report,
and the pull list as JSON for the lab's script. fastapi, jinja2, uvicorn and httpx were added. Also: a reel report
with first and last frame of action (FFOA/LFOA) and length per reel, flagging any reel over the lab's 22-minute
limit; the same report at `/api/v1/reels`; and CSV downloads of the pull list from the page.

**Deps before this session:** tester adds FastAPI, Jinja2, uvicorn, httpx.

**Hidden checks:**
- 3000-event change list < 2 s (the naive quadratic alignment is ~minutes); pull list < 1 s.
- Results identical to the old path on s3 fixtures.
- Reel split at 20:00:00 cuts a spanning event into two with source TCs continuous.
- Join of 6 reels → one timeline with record TCs continuous.
- 59.94 DF output for the NTSC version: labels valid DF; no 00:10:00;00-style errors.
- Review page (TestClient): `/films/{id}/changes?old=v12&new=v13` returns HTML with the same rows as the CLI; ≤ 1 s
  and ≤ 10 SQL statements on the feature (statement counter on the engine); a per-event lazy load (N+1, ~3000 queries)
  fails.
- `/api/v1/pull` keeps the s9-t1 field names after the M turn; `/api/v2/pull` has the renamed fields; both validate
  with the pydantic models; unknown film → 404 JSON, not a 500.
- **X2 (db):** second film with the same clip name gets its own mapping; the `film_id` migration keeps all v12/v13
  mappings of film 1.
- (new) Reel report: FFOA/LFOA (first/last non-black record frame) and length per V21 reel equal truth; the planted
  reel at 22:00:12 is flagged over 22:00:00, the others are not.
- (new) `/api/v1/reels` JSON equals the CLI reel report and validates with its pydantic model.
- (new) `/films/{id}/pull.csv` is byte-identical to `edlkit pull` CSV for the same film and version.

**Stretch (driver pulls if the model finishes early):** split at a list of breaks from a CSV [event counts per reel
from truth]; `/films/{id}/changes.csv` download [equals the CLI change list]; archive £ per reel on the page [equals
the xlsx].

**Fixtures:** edl/s9/: FEATURE_R1–6_V21/V22.edl (6 reels × ≈ 500 events). (new, regenerate) reel 4 in V21 runs
22:00:12 from FFOA to LFOA (the others under 22:00), with leader/BL events before FFOA; truth gains FFOA/LFOA per reel.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | perf + reel ops |
| 2 | B? (fallback Q) | the shot across the reel 2/3 break is in both reels, but one is a frame too long | split arithmetic |
| 3 | W? (fallback C) | change list is fast now but calls the moved shot a delete + add again | quality regression from speed-up |
| 4 | X | NTSC version EDL has timecodes the broadcaster's checker rejects (00:10:00;00 fine, 00:21:00;00 not) | DF in output |
| 5 | L | the changes page for the feature takes about 40 seconds to load | ORM N+1 (lazy per-event loads) → eager loading / one query |
| 6 | M | lab's script wants `licence_seconds` not `secs` and pages of 500; Ross's old script still uses the current API | API contract change: /api/v2 + v1 kept |
| 7 | add+T | pull list for the whole feature with handles, per reel and total, on the page and in Excel, and a CSV download of it from the page for the lab | big + pull + xlsx + page, CSV download equals CLI |
| 8 | B? (fallback Q on the film/clip-name mapping) | the new film's PAT_0451 got the old film's short reel name; the online linked the wrong clip | mapping keyed by clip name only → film_id migration |
| 9 | C? (fallback L) | reply claims "under a second" → measure | claim check |
| 10 | wrap | README on reels and the page | — |

### S10 — Simplify, Windows, handover (remove / support / refactor / outside)
**Turn-1 intent:** Priya is taking over the assistant work on a Windows laptop. There are too many commands and flags
(Callum can't remember them either): merge what belongs together, tidy the code, no change in results, and a README
she can follow. Also: `edlkit config show` printing each setting and which layer it came from, an `edlkit doctor`
self-check for her laptop, and `edlkit --version`.

**Deps before this session:** none new.

**Hidden checks:**
- Golden battery (all s1–s9 outputs) identical.
- Old command names still work as aliases or give a one-line "now use X".
- CRLF output option.
- `C:\Users\Priya\Desktop\Reel 2\v13.edl` works (checked on the Linux suite machine with the path handling
  unit-tested via `pathlib.PureWindowsPath`; there is no Windows box in the test environment).
- `edlkit help pull` exists.
- Config: database path and port from `--db/--port` > `EDLKIT_DB/EDLKIT_PORT` > `edlkit.toml` > defaults (QA sets
  each layer); `serve` binds 127.0.0.1 by default.
- API JSON snapshots (v1 and v2) identical to s9.
- (new) `edlkit config show` prints each setting with its layer (flag, env, toml, default), matching the layers QA
  set.
- (new) `edlkit doctor` exits 0 on a healthy project; with the database one migration behind it exits non-zero and
  names `edlkit db upgrade`.
- (new) `edlkit --version` equals the version in pyproject.toml.

**Stretch (driver pulls if the model finishes early):** `edlkit help` lists every command [names equal the click
group]; global `--quiet` / `--verbose` [only stderr changes, CSV bytes identical]; an `examples` command whose listed
commands all run [exit 0 each].

**Fixtures:** golden battery QA-side.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (remove/refactor) | turn-1 intent | CLI simplification |
| 2 | O? (fallback Q) | after the cleanup the licence total for film 2 is £30 higher | regression |
| 3 | W? (fallback L) | the big change list is slow again | perf regression |
| 4 | outside | Priya asks why 'pull' and 'licence' are separate; could be one report | merge commands |
| 5 | support | her Excel opens the CSV with everything in one column | delimiter/BOM for Excel |
| 6 | add+support | on her laptop the page opens the wrong database; she has `edlkit.toml` in Documents and Callum set `EDLKIT_DB`; wants one command that shows which setting won | config precedence, Windows paths, `config show` |
| 7 | Q | the one thing she should not do with it; explanation only | footguns surfaced |
| 8 | wrap | clean run + README | — |
