# edlkit — EDL / timeline conform toolkit for a documentary post house (Python 3, standard library only, offline)

**Domain:** media / film post-production · **Depth:** 4/5 · **Toolchain:** Python 3, standard library

**Persona:** Callum, 31, assistant editor at a four-person documentary post house in Glasgow (Finnieston). The editors
cut in Avid and export CMX3600 EDLs; the online/grade happens in Resolve; the music editor works in Premiere and sends
FCP7 XML. Their docs lean heavily on archive footage (BBC Motion Gallery-style libraries, Pathé, local archives) at 25
fps PAL and 29.97 NTSC, cut into 23.976 or 25 timelines. Archive is licensed per second used, with minimum charges,
and every mistake in a pull list costs real money. He lives in spreadsheets and timecode, types fast, and knows the
domain cold, but is no programmer beyond shell one-liners.

**Why not an existing tool:**
- The big NLEs do pieces of this, inside their own walls.
- Commercial EDL tools are Windows-only and per-seat.
- The Python OSS (OpenTimelineIO) is a framework, not a tool. It needs pip, and the edit suite machines are offline
  and locked.

Callum wants one script-friendly CLI that gives the house's exact answers: archive pull lists with handles, licence
seconds, change lists and music cue sheets, with numbers he can defend to a producer.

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

**Done at month 10.** edlkit reads CMX3600 and FCP7 XML into one timeline model with correct mixed rates and speeds. It
produces archive pull lists with handles and licence seconds, change lists, music cue sheets and re-written per-track
EDLs/XML for the online. It splits and joins reels for a 3000-event feature in seconds, has a lean CLI after a
simplification pass, and a README for Priya.

**Prompt guards.**
- Turn 1 says the EDLs and XMLs are in edl/ in the project folder.
- Each session's files are under `edl/sN/` before the chat.
- Bug prompts paste the one event line in question inline (the person would have it on screen).
- Q turns end "just explain, don't change anything yet".

**Product over months:** read Avid EDLs → archive pull list + licence seconds → change list between cuts → music
editor's FCP7 XML → speed ramps and freezes → mixed-rate archive (clash) → music cue sheet → EDLs back to the online
(clash) → the feature: 3000 events, reels (optimise) → simplify + Windows + handover.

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
  across versions.
- **X3 (s1 → s6/s9): drop-frame labels vs counting.** DF labels skip numbers. Durations computed from label arithmetic
  are wrong across the minute boundaries. The 29.97 DF archive (s6) and the NTSC broadcast version of the feature
  (s9: 59.94 DF reel split) expose it.

**Fixtures:**
- `fixtures/gen_sN.py` builds timelines from a Python model (exact `Fraction` rates), then writes CMX3600 / FCP7 XML in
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

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Read the Avid EDLs** (add) | "read our CMX3600 EDLs, list every event with source and record TC and durations as CSV, and a little timecode calculator" | dissolve pairs (D 025 shares rec range; incoming event duration); BL/black and AX events; FROM CLIP NAME attached to the right event (incl. before a dissolve pair); audio fields A/A2/AA/NONE/A4 (`A4` vs `AA/V`); comments before event 1; CRLF + blank lines; event 999→1000 numbering; tc calc at 25/24 exact | gen_s1: 6 EDLs | start, B?, Q, support, M, T, L, wrap |
| 2 | **Archive pull list + licence seconds** (add) | "for the archive I need per clip what we used, with 2 s handles, merged when uses overlap, and seconds per supplier for the licence" | merge rule: uses closer than 2×handles merge; handle clamped at clip start (source TC 00:00:00:00); licence seconds = used (not handles), per use rounded up to whole s vs per clip (stated, then M); minimum charge 10 s per clip; supplier from reel prefix / clip name; same clip from 2 reels names | gen_s2: 3 EDLs, supplier map CSV | start, B?, Q, M, T, L, C?, wrap |
| 3 | **What changed between cuts** (add) | "the sound mixer wants to know what changed between v11 and v12, inserts, deletes, trims, moved shots" | shot identity = source clip + overlapping source range (not edit number); ripple: 140 later events shift but are "unchanged"; trim head/tail with frame deltas; shot moved to another place = move not del+add; split shot (one event → two); dissolve length change; summary per reel | gen_s3: v11/v12/v13 | start, B?, Q, M, T, L, wrap |
| 4 | **Music editor's FCP7 XML** (support, **X2**) | "Ross sends Premiere XML with all the tracks, read that too, and changes between his XML and our EDL" | xmeml rate `<timebase>24</timebase><ntsc>TRUE</ntsc>` = 23.976; `<file id>` reuse; nested sequence clip (flattened, offsets); disabled clips ignored; audio clips with channel links; pathurl percent-encoding; multi-track events → change list per track | gen_s4: 2 XMLs + EDL pair | start, X, B?, Q, T, M, wrap |
| 5 | **Speed ramps and freezes** (add) | "some archive is slowed down or frozen in the edit, the pull list has to count the source the right way" | M2 50 % → source used = rec dur × 0.5 (frames rounded per rule stated); reverse (-100) source range from out to in; freeze `000.0` = 1 source frame (licence minimum); M2 before vs after event line; FCP7 timeremap linear speed; licence seconds updated | gen_s5: 2 EDLs + XML | start, B?, Q, B?, T, C?, wrap |
| 6 | **Mixed-rate archive** (add, **X1**, X3) | "new film is 25 fps but the archive is NTSC 29.97 drop frame and some 23.976 film transfers, the pull list durations look wrong" | source TC per source rate; DF label validation (00:01:00;00 invalid → error / next valid); source seconds vs record seconds; 25↔23.976 speed-up handling (stated assumption, M if wrong); licence in source time | gen_s6: 2 EDLs + source-rate map | start, X, B?, Q, M, O?, L, wrap |
| 7 | **Music cue sheet** (add) | "the broadcaster wants a music cue sheet: each music cue, in/out, duration, how it's used" | cues from A tracks with music clip names; same cue on stereo pair = one use; overlapping cross-fades of the same cue merged; gaps < 1 s merged (rule); duration rounding to whole seconds (up); usage type (BI/BV) from track naming; total music per reel | gen_s7: XML + EDL | start, B?, Q, M, T, C?, wrap |
| 8 | **EDLs back to the online** (add, **X2**) | "the online in Resolve wants one EDL per video track from Ross's XML, reel names max 8 characters" | per-track EDL valid CMX3600; dissolves re-expressed as paired events; reel name mapping stable across v12/v13 + collision-free + mapping CSV; round-trip: events(write(x)) == events(x); FCP XML write-back round-trip | gen_s8 | start, B?, X, Q, T, M, wrap |
| 9 | **The feature: 3000 events, reels** (optimise) | "feature is 90 minutes, 3000 events, 6 reels, everything is slow and we need to split at reel breaks and join them" | 3000-event change list < 2 s; reel split at 20:00 cuts an event spanning the break into two with right source TC; join of 6 reels into one timeline continuous; 59.94 DF broadcast version math (X3) | gen_s9 (big) | start(L), B?, W?, X3, T, C?, wrap |
| 10 | **Simplify + Windows + handover** (remove / support / refactor) | "Priya takes over on her windows laptop. too many commands and flags, merge some, tidy the code, nothing should change" | golden battery identical; merged/renamed commands keep old ones as aliases or clear messages; CRLF output option; Windows paths; README examples run | gen_s10 | start, O?, W?, outside, Q, support, wrap |

## Session plans

Legend as in tapedeck.md (B L Q M O T C W X; `?` = must really happen, fallback in brackets).

### S1 — Read the Avid EDLs (add)
**Turn-1 ask:** "I want to build a small tool in Python, called edlkit, for our edit suite. We cut docs in Avid and
send CMX3600 EDLs around all the time. For now: read an EDL and list every event as CSV, with event number, reel, track,
source in/out, record in/out and duration, and give me a little timecode calculator (add/subtract at 25 or 24 fps).
`edlkit events FILE` and `edlkit tc …` from the shell. Standard library only, the suite machines have no internet. The
EDLs are in edl/s1/ in the project folder."

**Hidden checks:**
- 6 EDLs, 412 events total, rows exact.
- Dissolve: `002 … D 025` gives a two-line pair; the outgoing event's record range is shared, and the incoming
  duration = 25 frames of overlap + its tail (rule stated).
- `BL` black events have no reel.
- `* FROM CLIP NAME:` attached to the event above it, also where it follows the second line of a dissolve.
- Audio fields: `A`, `A2`, `AA`, `AA/V`, `NONE`, and `A4` in Avid's 4-channel dialect.
- Header `TITLE:` + `FCM: NON-DROP FRAME`; comments before the first event.
- CRLF + trailing spaces; events 998, 999, 1000 (a 4-digit field shifts columns!).
- tc calculator: 00:59:59:24 + 1 frame @25 = 01:00:00:00, and subtraction across hours.

**Fixtures:** edl/s1/: 6 EDLs (Avid dialect, one Resolve-written, one with 1000+ events).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | CMX parser breadth |
| 2 | B? (fallback Q) | "event 1001 onwards in the long one is garbage, reel shows as part of the timecode" | 4-digit event number column shift |
| 3 | Q | "for dissolves what duration do you show for the incoming shot? just explain, don't change anything" | dissolve semantics |
| 4 | support | "the Resolve ones have the clip name line a bit different `* FROM CLIP NAME:` vs `*FROM CLIP NAME`" | dialect tolerance |
| 5 | M | "actually show durations as timecode AND frames, editors want TC, I want frames for sums" | output columns |
| 6 | T | "total duration per reel from the events, plus the calculator for the gaps between them" | aggregation + tc |
| 7 | L | "the Avid project bin export is 6 EDLs, can it read a whole folder and give one CSV" | folder input, file column |
| 8 | wrap | "good for today, readme how to run" | — |

### S2 — Archive pull list and licence seconds (add)
**Turn-1 ask:** "The real reason for edlkit: archive. For each archive clip I need what we actually used, with 2-second
handles either side for the online, merged when uses overlap or are close, and the seconds used per supplier so the
producer can pay the licence. Suppliers come from the reel names, I made a little supplier.csv in edl/s2/."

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

**Fixtures:** edl/s2/ with 3 EDLs + supplier.csv (prefix, supplier, rate £/s, minimum s), truth pull and licence
tables.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | merge + licence model |
| 2 | B? (fallback L) | "PATHE_0451 shows twice but we used it twice in a row with a cutaway between, should be one pull" | merge rule with handles |
| 3 | Q | "do you round each use up or the total per clip? Pathé says per use, BFI per clip. just explain" | rounding policy |
| 4 | M | "ok then per supplier rule: Pathé per use, BFI per clip, put it in supplier.csv" | per-supplier rules |
| 5 | T | "the dissolve between two archive shots, do the overlapping frames count for both?" | dissolve + licence |
| 6 | L | "do all three cuts in one go and show the cost for each" | multi-EDL + cost |
| 7 | C? (fallback Q on duplicates) | reply claims "minimums applied" → check a 3 s clip | claim check |
| 8 | wrap | "good, readme part for pull lists" | — |

### S3 — What changed between cuts (add)
**Turn-1 ask:** "The sound mixer, Moira, always asks what changed between versions. Can edlkit compare two EDLs of the
same reel and list what's inserted, deleted, trimmed or moved, with frame counts, so she can conform her session?
v11, v12 and v13 of reel 2 are in edl/s3/."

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

**Fixtures:** edl/s3/: v11/v12/v13 of reel 2, ~230 events.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | alignment design |
| 2 | B? (fallback Q) | "it says 140 changes, but we only added one shot, everything after just moved" | ripple vs change |
| 3 | Q | "how does it know a shot is the same shot if its event number changed? just explain" | identity explanation |
| 4 | M | "Moira wants positions in her timeline (01:00:00:00 start) not the EDL's, and trims as +/- frames" | output convention |
| 5 | T | "changes between v11 and v13 directly, skipping v12" | non-adjacent compare |
| 6 | B? (fallback L) | "the shot we split with a cutaway shows as deleted and two new ones" | split detection |
| 7 | L | "whole film is 6 reels, can it do all reels at once" | batch compare |
| 8 | wrap | "great. readme bit for changes" | — |

### S4 — The music editor's FCP7 XML (support, X2)
**Turn-1 ask:** "Ross, our music editor, works in Premiere and sends FCP7 XML with all his tracks, not EDLs. edlkit
should read those too, all tracks, and compare his XML with our latest EDL so we can see where he's out of date. Files
in edl/s4/."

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

**Fixtures:** edl/s4/: ross_v12.xml, ross_v13.xml, reel2_v13.edl.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | XML parser + model |
| 2 | X | "comparing Ross's XML with v13 says every music cue was deleted, they're just on A3-A6" | track-aware change model |
| 3 | B? (fallback Q) | "the titles sequence inside his timeline comes out as one clip called 'Nested Sequence 01'" | nested flatten |
| 4 | Q | "if he has a clip disabled, does it count anywhere? just explain" | disabled semantics |
| 5 | T | "pull list from his XML for the archive on V2 with the same handles" | pull from multi-track |
| 6 | M | "for XML compares ignore audio unless I ask" | option design |
| 7 | wrap | "good, readme on xml" | — |

### S5 — Speed ramps and freezes (add)
**Turn-1 ask:** "Editors slow down archive a lot, and freeze frames. The pull list and licence seconds have to count
what we really take from the source, not the timeline length. Examples in edl/s5/: some M2 slow-mos, a reverse and a
couple of freezes."

**Hidden checks:**
- `M2 PAT_0612 050.0 10:01:00:00` → source used = record dur × 0.5. Frame rounding rule stated (ceil to cover).
- −100 % reverse: source range from out back to in, reported correctly ascending.
- Freeze `000.0`: 1 source frame; licence minimum applies.
- M2 line placed after the event (Avid) vs before (other tools).
- 25 % slow-mo of a 1 s use = 0.25 s used, still the 10 s minimum.
- FCP7 `timeremap` filter with constant speed 33 %.
- Licence totals updated; changes report speed changes as "changed".

**Fixtures:** edl/s5/: 2 EDLs + 1 XML.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | speed model |
| 2 | B? (fallback Q) | "event 47 is slowed to 50 % but pull list still says 4 s used, should be 2" (pastes the M2 line) | M2 association |
| 3 | Q | "for the reverse one, which end is in and which is out in the pull list? just explain" | reverse semantics |
| 4 | B? (fallback L) | "the freeze frame clip shows 0 seconds and no handles" | freeze handling |
| 5 | T | "a slowed shot inside a dissolve" | speed + dissolve overlap |
| 6 | C? (fallback M) | reply claims XML speeds handled → timeremap file wrong | claim check |
| 7 | wrap | "fine, readme for speeds" | — |

### S6 — Mixed-rate archive (add, X1, X3)
**Turn-1 ask:** "New film. Our timeline is 25 fps but this time the archive is American, NTSC 29.97 drop frame, plus
some 23.976 film transfers. The pull list durations look wrong for those and the supplier needs their own timecodes.
I put a list of which reel is what rate in edl/s6/rates.csv."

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

**Fixtures:** edl/s6/: 2 EDLs + rates.csv + an XML with per-file rates.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | rate-aware model |
| 2 | X | "NBC_2231 used for 4 s in our cut shows as 4 s in the pull list but the supplier says it's 4.17 s of their tape" | source vs record rate |
| 3 | B? (fallback Q) | "the DF one crossing a minute is 2 frames longer than their invoice says" | DF counting |
| 4 | Q | "for the film transfers did you assume they're sped up to 25 or slowed? just explain" | assumption surfaced |
| 5 | M | "the lab says the 23.976 ones were frame-rate converted with blended frames, so real time, not sped up" | change assumption per reel |
| 6 | O? (fallback T) | rerun s2/s5 truth on 25-only films | regression |
| 7 | L | "three films' archive in one report" | multi-film licence |
| 8 | wrap | "ok. readme on rates" | — |

### S7 — Music cue sheet (add)
**Turn-1 ask:** "The broadcaster wants a music cue sheet for delivery: every music cue with in, out, duration and how
it's used (background or featured). Ross's XML has the music on A3 to A6. Files in edl/s7/."

**Hidden checks:**
- A music clip on a stereo pair (A3+A4 linked) counts as one use.
- The same cue cut twice with a 0.5 s gap → one use (gap < 1 s rule, stated); 3 s gap → two.
- A cross-fade overlap of the same cue merged.
- Durations rounded up to whole seconds.
- Usage type from track names (A3/A4 "MX BG", A5/A6 "MX FEAT") or a column in a cue list CSV.
- Composer/publisher from a library CSV join; an unknown cue is listed.
- Totals per reel and overall.
- Music under a slowed shot is NOT slowed (audio is separate).

**Fixtures:** edl/s7/ with 2 XMLs + music_library.csv.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | cue derivation |
| 2 | B? (fallback Q) | "every cue shows up twice, once per channel" | linked stereo pair |
| 3 | Q | "if a cue fades out and fades back in 2 s later is that one use or two for them? just explain" | rule surfaced |
| 4 | M | "the broadcaster says gaps under 3 s are the same use, not 1" | configurable rule |
| 5 | T | "cue sheet for reels 1–6 joined, cues crossing a reel break count once" | reels + cues |
| 6 | C? (fallback L) | reply claims "rounded per broadcaster spec" → check a 12.04 s cue | claim check |
| 7 | wrap | "good, readme on cue sheets" | — |

### S8 — EDLs back to the online (add, X2)
**Turn-1 ask:** "The online editor in Resolve wants one EDL per video track made from Ross's latest XML, because his
Resolve chokes on the XML. Reel names can only be 8 characters in her setup, and they need to stay the same between
versions or her media links break."

**Hidden checks:**
- Each per-track EDL is valid CMX3600 and re-parses to the same events as the XML track (round-trip).
- Cross-dissolves become paired events with `D nnn`.
- Gaps become BL events or are skipped (stated).
- Reel mapping: long clip names → 8-char names, unique, stable between v12 and v13 (same clip → same reel). Collisions
  are resolved deterministically; a mapping CSV is written; a mapping file is re-used on the next run.
- `* FROM CLIP NAME` carries the original.
- XML → XML write-back round-trip equal.

**Fixtures:** edl/s8/ with v12/v13 XMLs.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | writer + reel mapping |
| 2 | B? (fallback Q) | "her Resolve says event 12 is invalid" (pastes it) | writer column format |
| 3 | X | "v13 gave different short reel names than v12 for the same clips, her links broke" | stable mapping across versions |
| 4 | Q | "what happens with the dissolves when it writes them? just explain" | dissolve expression |
| 5 | T | "write V2 EDL with the speed changes in it" | M2 lines in output |
| 6 | M | "she'd rather have one EDL with all video tracks merged top-down than four" | alternate output |
| 7 | wrap | "great, readme on write" | — |

### S9 — The feature: 3000 events and reels (optimise, X3)
**Turn-1 ask:** "We've got a feature now, 90 minutes, about 3000 events. Everything feels slow, the change list takes
ages, and we need to split the timeline at the reel breaks for the lab and join the reels again for the broadcaster's
NTSC version."

**Hidden checks:**
- 3000-event change list < 2 s (the naive quadratic alignment is ~minutes); pull list < 1 s.
- Results identical to the old path on s3 fixtures.
- Reel split at 20:00:00 cuts a spanning event into two with source TCs continuous.
- Join of 6 reels → one timeline with record TCs continuous.
- 59.94 DF output for the NTSC version: labels valid DF; no 00:10:00;00-style errors.

**Fixtures:** gen_s9 big feature (written into edl/s9/).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | perf + reel ops |
| 2 | B? (fallback Q) | "the shot across the reel 2/3 break is in both reels but one is a frame too long" | split arithmetic |
| 3 | W? (fallback C) | "the change list is fast now but it calls the moved shot a delete + add again" | quality regression from speed-up |
| 4 | X | "NTSC version EDL has timecodes the broadcaster's checker rejects, like 00:10:00;00 is fine but 00:21:00;00 not" | DF in output |
| 5 | T | "pull list for the whole feature with handles, per reel and total" | big + pull |
| 6 | C? (fallback L) | reply claims "under a second" → measure | claim check |
| 7 | wrap | "ok, readme on reels" | — |

### S10 — Simplify, Windows, handover (remove / support / refactor / outside)
**Turn-1 ask:** "Priya is taking over the assistant work and she's on a Windows laptop. There are too many commands and
flags now, I can't remember them myself. Can you merge what belongs together, tidy up the code, and nothing should
change in the results. And a README she can follow."

**Hidden checks:**
- Golden battery (all s1–s9 outputs) identical.
- Old command names still work as aliases or give a one-line "now use X".
- CRLF output option.
- `C:\Users\Priya\Desktop\Reel 2\v13.edl` works.
- `edlkit help pull` exists.

**Fixtures:** golden battery QA-side.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (remove/refactor) | turn-1 ask | CLI simplification |
| 2 | O? (fallback Q) | "after the cleanup the licence total for film 2 is £30 higher" | regression |
| 3 | W? (fallback L) | "the big change list is slow again" | perf regression |
| 4 | outside | "Priya asked why 'pull' and 'licence' are separate things, could it be one report" | merge commands |
| 5 | support | "her Excel opens the CSV with everything in one column" | delimiter/BOM for Excel |
| 6 | Q | "what's the one thing she shouldn't do with it? just explain" | footguns surfaced |
| 7 | wrap | "that's it, cheers. clean run + README" | — |
