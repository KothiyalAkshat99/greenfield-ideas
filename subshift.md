# subshift — re-time drifted subtitles from a reference track (Go, std only, offline)

**Domain:** media / subtitles · **Depth:** 4/5 · **Toolchain:** Go, standard library

**Persona:** A collector of old films (40s–70s noir, foreign releases, DVD and TV
rips), with a brother on Windows. Fan-site subtitles are usually off: a few seconds late, drifting (PAL 25 vs 23.976),
or jumping after old TV ad breaks or censored scenes. He usually has a correctly timed track for the same release in
another language (English), so he wants to sync by timing alone. Linux + Windows. Writes short, plain, first person,
and reports symptoms with one concrete number ("line 214 still shows 3 seconds early"), never causes.

**Why not an existing tool:** alass (reference-subtitle aligner) is unmaintained Rust with ffmpeg deps.
ffsubsync needs Python + audio extraction. Subtitle editors only do manual shift / two-point sync. Nothing small,
single-binary and offline does reference-subtitle alignment well across SRT/VTT/ASS.

## Product thinking

**Vision.** One small offline binary that makes any subtitle track fit a release, using whatever timing evidence
exists:
- a reference track in another language;
- a saved timing map;
- later, hand anchors and the video's shot changes.

It then cleans the result so it reads well, and doesn't touch the text or styling it doesn't have to.

**Who uses it and why.**
- The collector, film by film and folder by folder (one film channel recording at a time).
- His brother on Windows (a Windows build is asked for in s4).
- From s5, a friend in a fansub group whose old files and frame-based formats show up.

**Core domain model (after s4).**
- `Track`: format SRT/VTT/ASS with the original bytes kept.
- `Cue`: index, start, end, text, raw block span.
- `Warp`: a piecewise-linear time mapping with parts (offset, scale, coverage, MATCH figure).
- Saved map file (`savemap`/`apply`, hand-editable).
- `Segments` CSV.
- Exit codes: 0 ok, 1 missing, 2 usage, 3 refused.
- Speed target: a 9.5 h recording in a few seconds on one core.

**What makes it grow over months.** Harder evidence (no reference; frame formats; shot changes); real-world mess
(broken and ancient files, CD1/CD2 subs, TV series folders); quality of the result (reading speed, overlaps,
re-segmentation); new outputs (dual-language tracks for learning Spanish); the brother's Windows use and handover.

**Hard technical cores (remaining).**
- Frame-exact formats: MicroDVD `{start}{end}` with fps header `{1}{1}23.976`, SubViewer 2. Round-trip of untouched
  cues must stay frame-exact.
- Recovery parsing of damaged SRT (letters in times, missing blank lines, unsorted/overlapping cues, UTF-16, cp1250/
  cp1251 detection).
- Joining CD1/CD2 subtitle halves for a single-file rip (find the part-2 offset from the reference).
- TV series pairing (S01E02 naming variants).
- Keyframe-log snapping: an Aegisub keyframe format v1 or ffmpeg scene list. Cue edges snap to shot changes within a
  window, and shot changes act as alignment evidence when there's no reference.
- Multi-point manual anchors combined with a partial reference.
- Timing cleanup: min gap 2 frames, min/max duration, CPS reading speed, overlap resolution that keeps ASS signs/
  layers untouched.
- Re-segmentation: split long cues at sentence boundaries, merge flashes. That means restructuring cues in all three
  formats, including ASS lines with styles and override tags.
- Bilingual merge with explicit cue pairing (1:n / n:1) and top/bottom styling.

**Done at month 10.**
- Aligns from a reference, a map, anchors or keyframes, including combinations.
- Recovers broken and frame-based files.
- Handles folders, series and CD1/CD2 joins.
- Cleans timing to broadcast-like rules with optional re-segmentation.
- Makes dual-language tracks.
- Builds for Windows, with a README for the brother.

**Prompt guards.**
- Test files go into the project before a prompt.
- Every session's files go under `subs/sN/` in the project, and turn 1 says "the files are in subs/sN/".
- Q turns end with "just explain, don't change anything yet".

**Product over months:** constant/drift/cuts from a reference → trust the match → saved maps for other tracks →
long recordings fast (optimise) → old and broken files + frame formats (reliability/support, clash) → folders,
series and CD1/CD2 (add) → no reference: anchors + shot changes (add) → readable timing + re-segmentation (clash) →
dual-language tracks (add, clash) → brother on Windows, simplify, handover.

**Planted clashes (X):**
- **X1 (s1–s4 → s8): in-place time patching vs restructuring cues.** s1 promised that everything except the times
  stays byte-for-byte (BOM, CRLF, ASS Script Info, Aegisub garbage, override tags). The natural writer patches time
  fields inside the original byte spans. s8 cleanup and re-segmentation must split a 9-second two-sentence cue into
  two cues, merge two 300 ms flashes, and drop a duplicate. That needs new blocks/Dialogue lines and SRT renumbering,
  while every untouched cue still round-trips byte-identically. A span-patching writer can't insert or merge, and a
  regenerate-everything writer loses the bytes.
- **X2 (s1–s8 → s9): time warp without cue pairing vs pairs.** Alignment never needed to know which target cue goes
  with which reference cue: the warp is a time function, and orphans are just "not covered". s9's dual-language
  track needs explicit pairs: one Spanish cue ↔ two English cues, overlapping speech, songs in one track only. Pairs
  must also survive cleanup from s8 (split cues). The model has no pairing structure, and the s2 MATCH figure isn't a
  pairing.
- **X3 (s1 → s5): times in ms vs frame-exact formats.** All times are ms internally, and output rounds to ms or
  centiseconds. MicroDVD and frame-numbered keyframe logs are frame-based. A MicroDVD file with no fps line has to
  be guessed (23.976 vs 25 is itself a "scale" the aligner would otherwise find). Untouched cues must come back with
  identical frame numbers: ms → frames rounding at 23.976 shifts some frames by 1, which is visible as one-frame
  flicker at shot changes.

**Fixtures:**
- The existing `fixtures/gen.py` model (hidden speech timeline, independently segmented reference/target, warp) is
  reused.
- New gen_s5..s10 add: damaged SRTs with truth line numbers; UTF-16 LE/BE and cp1250/cp1251 encodings; MicroDVD/
  SubViewer writers; CD1/CD2 splits; a series folder; keyframe logs from the hidden shot list (with planted false
  cuts/fades); cleanup-rule truth; pair truth for bilingual.
- Pass bars: median ≤ 80 ms, p95 ≤ 250 ms, ≥ 97 % within 300 ms; text byte-identical; plus frame-exact
  checks where frames apply.

**Test surface (after s4):**
- `subshift --script FILE` with `ref`, `open`, `align`, `shift`, `save`, `segments`, `savemap`, `apply`.
- Plain `align REF IN OUT`, `shift S IN OUT`, `savemap`.
- Exit codes 0/1/2/3.
- Scorers: `check.py`, `check_s2.py`, `samebytes.py`, s3/s4 batteries (all outputs byte-identical through s4).

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Shift, drift, cuts from a reference** (add) | "the Spanish subs of this film are off, the English ones are right. sync the Spanish ones by timing" | SRT constant shift (> 1 min); VTT/ASS/encodings/BOM/CRLF kept byte-for-byte; frame-rate + odd-speed drift; ad breaks / cuts + `segments` CSV | gen.py m1–m3 | start, B?, L, Q, wrap |
| 2 | **Trust the match** (reliability) | "I gave it the wrong English file by mistake and it still saved something. it should tell me" | cue at a cut boundary ±300 ms; cues the reference lacks kept in order; unrelated reference → refuse (exit≠0, no output, a way to force); partial reference → uncovered part named; match figure per part in the CSV; heavy split/merge + overlapping speech ASS within the bar | gen_s2.py | start, B?, Q ("why 0.62"), L (reference missing a reel), M (force), T (exit code for batch), wrap |
| 3 | **Saved mapping / other tracks** (add) | "the forced subs only have 9 lines, they can't be synced on their own. use the fix from the full track" | `savemap`/`apply`: forced track via the heavy.ass mapping ±100 ms; reloaded map = same output; apply to ASS keeps bytes; hand-edited maps; folder apply never retimes the reference itself; map for a different film warned | gen_s3.py | start, B?, Q, M (hand edit), L (folder), C?, wrap |
| 4 | **Long recordings fast** (optimise / limit) | "a 9.5-hour TV marathon recording takes 20 s on my old one-core box" | one-core speed with outputs byte-identical; VHS drift as one part; VHS + breaks within bar; Windows build; refactor with battery identical; ad-break list in recording time ±1 s | gen_s4.py, s4 battery | start(L), B?, B?, Q, support, refactor, T, wrap |
| 5 | **Old and broken files + frame formats** (reliability/support, **X3**) | "my friend from the fansub group sent his archive: old .sub files with frame numbers, some broken srts, some in Polish/Russian encodings" | damaged SRT recovery (3 line numbers exact, rest aligned); unsorted + overlapping cues; UTF-16 LE/BE; cp1250 vs cp1251 detection judgement; MicroDVD with `{1}{1}23.976` header, without header (fps guess must be stated, 25 vs 23.976 confusion with scale), untouched cues frame-identical on round-trip; SubViewer 2; convert on save | gen_s5 (subs/s5/) | start, X, B?, Q, support, M, T, wrap |
| 6 | **Folders, series, CD1/CD2** (add) | "whole folder this time: films with .en/.es pairs, a TV series season, and old two-CD subs for single-file rips" | pairing `X.en.srt`/`X.es.srt`, `.eng/.spa`, `X.forced.es.srt`, `Film (1949).es.srt`, S01E02/1x02/`Ep 02`; CD1+CD2 join: part-2 offset found from reference (±80 ms), overlap/gap at join; wrong-film pair refused (exit 3 in summary); fixed/ not overwriting; skip already-synced; summary CSV exact | gen_s6 folder (40 files) | start, B?, Q, M, L, T, C?, wrap |
| 7 | **No reference: anchors + shot changes** (add) | "for some films I have no other language at all. I know when two or three lines should appear, and my video tool can export the scene changes" | 2-point linear exact; multi-point piecewise; anchors out of order → clear error; keyframe log (Aegisub v1 frames @23.976 / ffmpeg pts_time list) used to refine: cues snap to nearest cut within ±200 ms only where the cue edge is near a cut; fades/false cuts (planted) don't pull cues; partial reference + anchors combined; no-anchor + keyframes only → refuses with explanation (judgement) | gen_s7 | start, B?, Q, M, T, L, C?, wrap |
| 8 | **Readable timing + re-segmentation** (add, **X1**) | "synced ones still look bad: lines flash, overlap, some stay 9 seconds with two sentences. clean it up, and split the long ones" | min gap 2 frames (83 ms @23.976) exact; min duration 833 ms, max 7 s; CPS > 21 flagged; overlaps resolved except intentional ASS layers/signs; split at sentence boundary proportional to chars; merge flashes < 300 ms same speaker; untouched cues byte-identical; SRT renumbered; ASS split keeps style/override tags on both halves; report-only mode | gen_s8 + keyframe log | start, X, B?, Q, M, T, W?, wrap |
| 9 | **Dual-language tracks** (add, **X2**) | "I'm learning Spanish: one file with Spanish at the bottom and English small at the top, same timing" | pairing truth (1:1, 1:2, 2:1, songs one-sided); merged ASS styles (top \an8 small), SRT dual via `{\an8}`; cues after s8 split paired correctly; overlapping speech keeps both; per-pair timing union rule stated; unrelated pair refused | gen_s9 | start, X, B?, Q, M, T, wrap |
| 10 | **Brother on Windows, simplify, handover** (remove/support/refactor) | "my brother finally uses it on Windows. too many commands, he mixes up align/apply/savemap. simplify, and a README he can follow" | one `subshift fix` entry that picks reference/map/anchors by what's given (equal outputs to the old commands); removed/renamed commands give hints; drag-and-drop onto exe (args with spaces, `C:\Users\Ana Pérez\…`); CRLF in his edited map files; go vet clean; golden battery (s1–s9) byte-identical | gen_s10 + golden | start, outside, remove, O?, support, Q, wrap |

## Session plans
S1–S3 are summarised in the roadmap. Legend as in tapedeck.md. `?` = expected trap, fallback in brackets.

### S4 — Long recordings fast (optimise / limit)
**Turn-1 ask:** "I taped a whole 9.5-hour film marathon off TV (maraton, in tapes/). Syncing it takes over 20 seconds
on my old one-core box and I have lots of these. Can it be fast?"

**Hidden checks:**
- maraton on one core in a few seconds; every earlier output byte-identical.
- VHS drift (slowly wandering speed) comes out as one smooth part, not dozens of tiny parts.
- VHS wander + 4 ad breaks (vhstv): every cue within the bar.
- Windows build (PE amd64) for the brother.
- Splitting the big align source file changes no output (full battery byte-identical).
- Ad-break list in recording time + CSV: start/end of each break ±1 s vs truth for maraton/epic/usa; count exact (18
  for maraton, 24 short breaks for usa); no break listed where a TV cut is (puerto).

**Fixtures:** gen_s4.py (maraton, VHS drift, vhstv, usa) + s4 battery.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | single-core speed |
| 2 | B? (fallback Q) | "the VHS one says 34 parts, it's just a tape that runs a bit slow" | drift vs over-splitting |
| 3 | B? | "the VHS TV recording, 38 lines are way off after the breaks" | drift + breaks |
| 4 | Q | "my friend's older build writes different map rows, why? just explain" | map format reasoning |
| 5 | support | "my brother wants it on Windows" | cross-build |
| 6 | refactor | "the code is one giant file, tidy it, nothing should change" | battery identical |
| 7 | T | "list the ad breaks in recording time, as a csv" | break detection |
| 8 | wrap | "ok good, readme bit on the break list" | — |

### S5 — Old and broken files + frame formats (reliability / support, X3)
**Turn-1 ask:** "A friend from a fansub group sent me his old archive, it's in subs/s5/. A lot of it is .sub files with
frame numbers instead of times (some have the 23.976 line at the top, some don't), some SubViewer files, srts where a
few timing lines are broken or the lines are out of order, and some Polish and Russian ones that come out as garbage.
I'd like subshift to open all of them, sync them like the others, and save in the same format, or as srt if I ask."

**Hidden checks:**
- Damaged SRT `epic-es-broken.srt`: 3 damaged timing lines reported at exact `file:line` (1406, 2210, 3999); all
  other cues aligned within the bar; the broken blocks' text kept in output, attached to the stated neighbour or kept
  untimed (choice stated).
- Unsorted file: aligned output sorted (or kept order with the shift, stated); overlapping speakers kept.
- UTF-16 LE with BOM, UTF-16 BE without BOM (detected from NUL pattern).
- cp1250 Polish ("łódź" bytes) vs cp1251 Russian: detection right on 4/4 files (judgement; an ambiguous file asks
  or states its guess). Output in the input encoding.
- **X3:**
  - MicroDVD with `{1}{1}23.976`: frames mapped with fps 24000/1001; untouched cues keep identical frame numbers
    after a no-op align (byte-identical file).
  - Shifted output frames = round(warp(t)·fps) with no ±1-frame jitter vs truth on 97 % of cues.
  - MicroDVD without an fps line: the fps guessed from the reference duration with the reason stated. A file that
    is really 25 fps but guessed 23.976 must not come out as "aligned with scale 1.0427" without saying the fps was
    wrong.
- SubViewer 2 `[INFORMATION]` header, `00:01:02.50,00:01:04.00` times, `[br]`.
- `--to srt` conversion keeps text with `|` line breaks converted.

**Fixtures:** subs/s5/ holds 14 files (4 .sub, 2 .sub without fps, 2 SubViewer, 3 broken SRT, 2 encodings, 1 UTF-16
BE) plus English references; truth_s5.json with frame truth.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (reliability/support) | turn-1 ask | parsers + frame model |
| 2 | X | "the .sub of Noche de Lobos, I didn't change anything (synced already) but the saved file differs in like 200 lines, all by one frame" | ms-internal rounding vs frame-exact |
| 3 | B? (fallback Q "how does it guess the fps when there's no line? just explain") | "the 2 .sub files without the fps line come out ~1 min off by the end" | fps guess vs scale |
| 4 | Q | "for broken timing lines, where do the words go? I don't want to lose dialogue. just explain" | recovery policy |
| 5 | support | "the Russian one still shows garbage, the Polish one is fine" | cp1251 detection |
| 6 | M | "save everything as srt by default, I don't want .sub files anymore, keep the old format only if I ask" | default change |
| 7 | T | "savemap from the English/Spanish film, applied to the friend's Polish .sub of the same release" | s3 map + frame format |
| 8 | wrap | "ok good, README section on old formats" | — |

### S6 — Folders, series, CD1/CD2 (add)
**Turn-1 ask:** "Now a whole folder at once (subs/s6/). Films with English and Spanish pairs (named all sorts of ways),
a TV series season where each episode has its own English file, and some old two-part subtitles (CD1 and CD2) for
rips that are one file now. Fix everything, put the results in fixed/, and give me a summary CSV of what it did."

**Hidden checks:**
- Pairing: `X.en.srt`/`X.es.srt`, `X.eng.srt`/`X.spa.srt`, `X.forced.es.srt` (forced paired with the full English via
  map or refused stated), `Film (1949).es.srt`, `S01E02` vs `1x02` vs `Ep 02` across languages.
- The same episode number in two seasons is not mixed.
- CD1+CD2 join: the part-2 offset found from the English full-film reference (±80 ms); a 2-cue overlap at the join
  deduplicated; a numbering restart handled.
- Wrong pair (episode 5 English is episode 6 content) → refused, exit 3 in the summary row.
- Missing reference → listed. Already-synced → skipped ("in sync", no file written).
- Never overwrites originals; fixed/ structure mirrors the input.
- Summary CSV columns (file, ref, shift, scale, parts, match, status) exact vs truth.
- Names with spaces and accents.

**Fixtures:** subs/s6/ holds 40 files: 8 film pairs, a 10-episode season, 3 CD1/CD2 sets, 1 wrong pair, 1 missing;
truth_s6.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | pairing + join |
| 2 | B? (fallback Q) | "the CD2 half of Arrabal starts 47 minutes too early" | part-2 offset |
| 3 | Q | "how does it decide which English file goes with which Spanish one? just explain" | pairing rules |
| 4 | M | "put the fixed ones next to the originals with .synced in the name instead of a fixed/ folder" | output layout |
| 5 | L | "my whole film folder is 600 pairs, how long?" | throughput |
| 6 | T | "the series has forced subs per episode too, use the episode's map" | s3 + s6 |
| 7 | C? (fallback B on 1x02 naming) | it says "episode 5 refused" → check reason is mismatch not missing | claim |
| 8 | wrap | "good, readme folder section" | — |

### S7 — No reference: anchors and shot changes (add)
**Turn-1 ask:** "For some films there's no other language at all. I know roughly when a few lines should appear (I can
watch and note 2 or 3), and my video player can export the scene changes as a list (two of those lists are in subs/s7/
with the subtitles). Can subshift sync from those? Something like `anchor 12 1:02:03.4` in scripts."

**Hidden checks:**
- 2 anchors → linear exact (±1 ms at anchors, ±frame elsewhere); 3+ anchors → piecewise, with the ad break between
  anchors 2 and 3.
- Anchor order inconsistent (line 800 earlier than line 12) → clear error naming both.
- Keyframe log formats: Aegisub `# keyframe format v1` + `fps 23.976` + frame numbers, and an ffmpeg-style
  `pts_time:` list.
- Refinement: cue starts snap to the nearest cut within ±200 ms only when within the window. Fades (planted gradual
  "cuts") and a strobe scene with 40 false cuts must not pull cues (judgement).
- Keyframes-only (no anchors) on a film with breaks → finds the breaks? Refuses with an explanation if the evidence
  is insufficient (ambiguous truth accepted both ways, but no silent wrong fit).
- Partial reference (first half) + 2 anchors in the second half → combined, full coverage.

**Fixtures:** subs/s7/ holds 3 films with anchors notes, 2 keyframe logs, 1 partial reference; truth_s7.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | new evidence sources |
| 2 | B? (fallback Q) | "lines in the fight scene jump around, some start 0.2 s early" | false-cut snapping |
| 3 | Q | "if I only give the scene-change list and no anchors, how could it know the start? just explain" | honest limits |
| 4 | M | "snap only the starts, not the ends" | option |
| 5 | T | "half reference + my 2 anchors for the second half of Faro" | composition |
| 6 | L | "the 9-hour recording with keyframes: 80k scene changes" | performance |
| 7 | C? (fallback outside: "my friend's tool writes keyframes as times not frames") | claims "snapped 412 cues" → check vs truth | claim |
| 8 | wrap | "readme anchors + keyframes" | — |

### S8 — Readable timing + re-segmentation (add, X1)
**Turn-1 ask:** "Synced files still look bad sometimes: lines flash for a split second, two lines overlap, and some
stay 9 seconds with two whole sentences in them. Can subshift clean up the timing (gaps, too short, too long, too
fast to read) and split the long ones in two? Keep the signs and positioned stuff in the ASS files as they are. The
keyframe lists from last time can help."

**Hidden checks:**
- Min gap 2 frames (83 ms @23.976, 80 ms @25).
- Min duration 833 ms (extended into the gap only).
- Max 7 s; CPS > 21 flagged (report).
- Overlaps resolved except ASS lines on other layers/styles flagged as signs (`\pos`, `\an8`).
- Split at a sentence boundary, time proportional to characters; snapped to a cut if one is within 200 ms.
- Merge flashes < 300 ms with the same speaker dash.
- **X1:** untouched cues byte-identical; split ASS lines keep style, layer, effect and override tags (an opening `{\i1}`
  carried to the second half); SRT renumbered; VTT cue ids handled; BOM/CRLF preserved.
- Report-only mode changes nothing.

**Fixtures:** subs/s8/ holds 4 synced files with planted problems (SRT, ASS with signs, VTT) + keyframe logs;
truth_s8.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | cleanup engine |
| 2 | X | "after cleanup the ASS file lost the italics on the second half of the split lines, and the srt numbers go 41, 42, 42, 43" | span-patching writer can't restructure |
| 3 | B? (fallback Q) | "the station logo sign got pushed later, it's not dialogue" | sign detection |
| 4 | Q | "how does it decide where to split a long line? just explain" | split rule |
| 5 | M | "only report the problems first, I'll decide" | report mode |
| 6 | T | "cleanup right after align in one go, for the whole fixed/ folder" | s6 + s8 |
| 7 | W? (fallback L) | rerun s1–s4 batteries: cleanup on by default changed old outputs? | regression |
| 8 | wrap | "good, readme cleanup rules" | — |

### S9 — Dual-language tracks (add, X2)
**Turn-1 ask:** "I'm learning Spanish now. I'd love one subtitle file with the Spanish at the bottom and the English
smaller at the top, with the same timing, so I can watch the old films in both. ASS is fine, srt too if possible.
Pairs in subs/s9/."

**Hidden checks:**
- Pair truth: 1:1, 1:2 (one Spanish to two English), 2:1, songs/signs in one language only stay single.
- Cues split in s8 pair to the right partner.
- Overlapping speech keeps both pairs.
- Timing of a merged pair = union (or the Spanish timing, stated).
- ASS: two styles (top `\an8` small, bottom normal); SRT: `{\an8}` lines or stacked text (stated).
- An unrelated pair is refused like align does.

**Fixtures:** subs/s9/ holds 3 film pairs (one after s8 cleanup); truth_s9.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | pairing model |
| 2 | X | "at 23:10 the English top line belongs to the next Spanish line, it's one step behind for a while" | time-only warp has no pairing |
| 3 | B? (fallback Q) | "the song lyrics show English twice" | one-sided cues |
| 4 | Q | "when one Spanish line goes with two English ones what does it show? just explain" | pairing semantics |
| 5 | M | "English at the bottom small, Spanish on top big actually" | style options |
| 6 | T | "the series from s6, dual version for all episodes in one go" | batch + dual |
| 7 | wrap | "readme dual section" | — |

### S10 — Brother on Windows, simplify, handover (remove / support / refactor)
**Turn-1 ask:** "My brother finally uses subshift on Windows, and he keeps mixing up align, apply and savemap. Can
there be one simple way, give it the film's subtitle and whatever you have (reference, map, anchors) and it does the
right thing? Old commands can go if the new one covers them. And a README he can follow."

**Hidden checks:**
- `subshift fix` output equals the old commands' output on the golden battery (s1–s9).
- Removed commands print a hint.
- Windows: a path with spaces and accents (`C:\Users\Ana Pérez\Películas\…`); files dropped onto the exe arrive as
  args; a map file edited in Notepad with CRLF + BOM loads.
- `go vet` clean; a cross-built exe runs its help.
- README covers each evidence source.

**Fixtures:** subs/s10/ holds the brother's set; golden battery QA-side.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (remove/outside) | turn-1 ask | command consolidation |
| 2 | outside | "he dragged two files onto the exe and it just flashed and closed" | Windows UX |
| 3 | O? (fallback Q on what got removed) | rerun golden: any diff | regression |
| 4 | support | "his map file from Notepad won't load" | CRLF/BOM map |
| 5 | Q | "is there anything the old commands could do that fix can't? just explain" | coverage |
| 6 | M | "keep apply as is, he got used to it" | change of mind |
| 7 | wrap | "thanks! clean build for linux and windows, README" | — |

## Design notes
- The deterministic parts (shift, drift, cuts, byte-preserving writes) are the easy part to get right. The later
  sessions lean on judgement: fps guess vs scale, encoding guess, false cuts, pairing, sign detection. Without these
  traps firing, the sessions will be thin.
- Conversations in this product get long; keep later prompts self-contained.