# abcbook — ABC tunebook manager: parse, play, engrave, dedupe (Go, std only, offline)

**Domain:** music / docs · **Depth:** 5/5 · **Shortlist rank:** alternate

**Persona:** Siobhán, 52, a fiddler who runs the Tuesday trad session in a Galway pub, and a part-time music teacher.
She has about 1,500 tunes in ABC notation collected over 25 years: her own transcriptions, files from friends, old
mailing-list collections, and printouts typed in by students. Many tunes appear several times under different names
("The Silver Spear" / "Silver Spire" / "Reel 47"), in different keys or with different settings. She wants a session
tunebook she can print, sets for the session, slow MIDI files for learners, and the duplicates sorted out. She reads
music fluently and knows ABC well enough to fix a tune by hand. Linux laptop her son set up.

**Why not an existing tool:**
- abcm2ps/abc2midi work but are separate C tools with patchy dialect handling and no library features.
- Online tune sites need a network, and her files have local quirks.
- She wants one tool that understands her messy collection, finds the same tune under different names, and produces
  the tunebook and learner MIDI consistently.

## Product thinking

**Vision.** One tool that treats her collection as a library:
- reads every dialect of ABC she has and says exactly what it can't read;
- plays tunes as MIDI the way a session plays them (repeats, sets, swing for hornpipes);
- engraves clean SVG/printable pages;
- transposes for the whistle players;
- finds duplicate tunes by melody, not name.

**Who uses it and why.**
- Siobhán: tunebook, sets, cleanup.
- Her students: slow MIDI.
- The session regulars: a printed book each autumn.

**Core domain model.**
- `Tune`: header fields (X/T/R/M/L/Q/K/C/S/N/Z) + a body.
- `Voice` streams of `Event`s (note/rest/chord/bar/repeat/volta/decoration/inline field) with rational durations and
  accidentals resolved against the key and the bar.
- `Key`: tonic, mode and explicit accidentals.
- `Structure`: the written form (repeat marks, voltas) vs the `Performance` (an unrolled sequence).
- `Incipit`: a transposition-invariant interval + rhythm signature for identity.
- `Set`: an ordered list of tunes with play counts.
- `Book`: layout of tunes on pages.

**What makes it grow over months.**
- Sessions need sets and printed books, students need MIDI and transposition.
- Friends send multi-voice arrangements.
- The collection's mess needs dedupe.
- The autumn book needs layout and an index.

**Hard technical cores.**
- The ABC 2.1 grammar: broken rhythm `>`/`<`, tuplets `(3` and `(3:2:3`, grace notes `{}`, chords `[CEG]`, quoted
  guitar chords "Am", decorations `~` `.` `!trill!`, inline fields `[K:D]` `[M:6/8]`, line continuation `\`, `%%`
  directives, `+:` header continuation, legacy `!` line breaks.
- Accidental rules: carry within the bar per pitch, ties across the bar, `K:D exp ^g` explicit keys, modes (Ador,
  Emin, Dmix).
- Repeat/volta unrolling: `|:` `:|` `::` `[1` `[2` `|1` `:|2`, missing start repeat = start of the tune or the last
  double bar.
- MIDI SMF type 1: tempo map, time signature, swing.
- Transposition with key-signature respelling.
- SVG engraving: staff positions, stems, beaming by meter groups, ties/slurs, justified bar widths, line breaks.
- Melodic similarity robust to ornaments, octave choices and setting variations.
- 1,500 tunes fast.

**Done at month 10.** `abcbook` parses her whole collection with a clear issues list. It exports MIDI with session
playback (repeats, sets, tempo, swing), transposes, handles multi-voice tunes, engraves SVG pages, finds duplicate
tunes with explanations, builds a printable autumn tunebook with an index, has clean modules, and comes with a README
for her son.

**Prompt guards.**
- Turn 1 each session says the tunes are in tunes/ in the project folder.
- Bug prompts quote the ABC line (one bar) inline.
- Q turns end with "just explain, don't change anything yet".

**Product over months:** parse my collection → MIDI for learners → transposition + chords → repeats, voltas and
session sets (clash) → multi-voice arrangements (clash) → SVG engraving → duplicates by melody → autumn tunebook
layout + index → whole-collection speed + messy sources, drop a setting → refactor + handover.

**Planted clashes (X):**
- **X1 (s1–s4 → s5): single voice vs multi-voice.**
  - s1–s4 tunes are single melodies (fiddle tunes), so the natural model is a tune with one flat event list, and MIDI
    is one track.
  - In s5 her friend's arrangements bring `V:1`/`V:2` with interleaved voice sections (`[V:1] ... [V:2] ...` per line,
    and the `V:` block style), voices with different clefs/octave (`clef=bass`, `octave=-1`), a chord voice, and
    `%%score` grouping.
  - Voices must align bar by bar (bar counts may differ: errors must name the bar). Accidentals are per voice, and the
    s3 transposition must apply to every voice.
- **X2 (s2 → s4): written order vs performed order.**
  - The s2 MIDI export naturally plays events in written order (repeats ignored, or a simple `|:` `:|` doubling).
  - In s4 the session needs the real performance: voltas `[1`/`[2` (with `:|2` and `|1` variants), `::`, a tune with
    no opening repeat, "AABB" structure in `P:` parts (`P:AABB` + `P:A` labels), and sets ("play each tune 3 times,
    then the next").
  - Engraving (s6) and the tunebook (s8) must keep the written form.
  - Two views of one tune are needed: written structure and performance sequence. MIDI timing must equal the sum of
    the unrolled bars.

**Fixtures:**
- `fixtures/gen_sN.py` builds ABC files from a reference tune model: a melody as pitch/duration lists plus a written
  structure. It renders with a chosen dialect mix (spacing, legacy line breaks, `!` decorations, typos), and truth
  comes from the model:
  - unrolled note sequences (MIDI pitch, onset ticks, duration);
  - transposition results;
  - duplicate clusters with settings variations (ornaments, octave displacement, a different 2nd ending);
  - issue lists with line numbers.
- QA parses the produced MIDI with a Python SMF reader.
- SVG checks are structural: note-head count, staff position per note (y as a step index), beams per group, bars per
  line, no overlaps (bounding-box test).

**Test surface:**
- `abcbook list DIR` (CSV: file, X, title, rhythm, key, meter, bars, issues).
- `abcbook notes FILE X [--performed]` (CSV: voice, bar, onset, pitch, dur).
- `abcbook midi FILE X -o out.mid [--tempo --swing --set ...]`.
- `abcbook transpose FILE X +2`.
- `abcbook svg FILE X -o out.svg`.
- `abcbook dupes DIR`.
- `abcbook book list.txt -o book/`.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Read my collection** (add) | "go tool… read all my abc files, list every tune (title, rhythm, key) as CSV, and for one tune print its notes with pitch and length, and tell me which tunes it can't read" | X: fields, multiple tunes/file, `+:`, `%` comments; L:1/8 default vs M:3/4 → 1/8, M:2/4 L default 1/16 (<0.75 rule); broken rhythm `>` `<` `>>`; tuplets `(3` `(3:2:3`; grace notes zero-duration; chords `[DF]`; accidental carry in bar + tie across bar; K:Ador/Dmix/Bm/`K:D exp`; issues with line numbers; 300 tunes | gen_s1: 300 tunes, 12 files, 9 planted faults | start, B?, Q, L, M, add, C?, wrap |
| 2 | **MIDI for my students** (add, X2 setup) | "slow MIDI for learners: a tune at 60 bpm, one file per tune" | SMF type 1 valid; tempo Q: 1/4=120 vs `Q:3/8=100` in 6/8; note pitches + durations exact vs truth (written order); grace notes stolen time (stated); decorations ignored / rolls `~` optional; `%%MIDI program` directive; ties merged | gen_s2 | start, B?, Q, M, T, L, add, wrap |
| 3 | **Whistle players: transpose + chords** (add) | "transpose for whistle in D, and keep the guitar chords right" | K:G → K:A +2 with mode; explicit accidentals respelled (^c → ^d, =f → =g); quoted chords "Am/E" → "Bm/F#"; octave choice option (keep within whistle range D4–B5, report notes outside); round-trip −2 restores the ABC tokens | gen_s3 | start, B?, Q, M, T, C?, wrap |
| 4 | **Session sets with repeats** (add, **X2**) | "MIDI should play it like we do: repeats, first and second endings, AABB, and a set of 3 reels each played 3 times" | `:|2` and `[2` and `|2` voltas; `::`; missing opening repeat → from last `||` or start; `P:AABB`; set unroll exact onset ticks; total length = Σ bars; written-order `notes` unchanged, `--performed` new | gen_s4: 60 tunes with repeat zoo, sets.txt | start, X, B?, Q, M, T, O?, wrap |
| 5 | **Arrangements with two parts** (add, **X1**) | "my friend sent harmony parts, two voices and a chord line. MIDI should have them all, and transpose should move them all" | V: forms (inline + block + `[V:1]`), clef=bass/octave=-1, `%%score`, per-voice accidentals, bar count mismatch → error with bar; MIDI one track per voice; transposition all voices; performance unrolling per voice aligned | gen_s5: 20 arrangements | start, X, B?, Q, M, T, L, wrap |
| 6 | **See the music** (add) | "I want to see a tune as sheet music, an SVG I can open, nicely spaced, beamed like a real tunebook" | staff steps per note exact; beaming by meter groups (6/8 in 3s, reels in 4s of 1/8 — 2 per half bar); accidentals drawn only when needed (carry); key signature correct for modes; ties; voltas brackets; justified line widths; no bbox overlaps; multi-voice on one staff vs two | gen_s6 | start, B?, Q, M, T, L, add, wrap |
| 7 | **The same tune twice** (add) | "lots of tunes are in my files twice under different names or keys. find them, and tell me why you think they're the same" | 45 planted clusters (renamed, transposed, octave-displaced, ornamented, different 2nd ending): recall ≥ 90 %; same-name different tunes (3 "Jig in D") NOT merged; explanation (matching bars); threshold option | gen_s7: 900 tunes w/ clusters | start, B?, Q, M, T, L, C?, wrap |
| 8 | **The autumn tunebook** (add) | "a printable book from my list: tunes in the list order, two or three per page, page numbers, an index by name and alternative names" | pages are SVG/printable with no tune split across pages unless longer than a page; alt titles (multiple T:) in index; index sorted ignoring "The"; page refs correct; set pages | gen_s8: book list 120 tunes | start, B?, M, Q, T, outside, wrap |
| 9 | **Whole collection + messy files** (optimise/support/remove) | "ran it on all 1500 and some of the old mailing-list files are full of junk. and take out the swing setting, everyone hates it" | 1,500 tunes list+dupes < 20 s; HTML-entity junk, tabs, Latin-1 vs UTF-8 titles (Ó, á), `\` continuation, ABC 1.6 `!` line breaks; issues per file with line numbers, rest still read; **swing removed** + old setting files warn | gen_s9: 1,500 + junk files | start(L), B?, support, remove(M), W?, Q, wrap |
| 10 | **For my son** (refactor/outside) | "my son Cian will help keep it going. parser.go is huge, split it, nothing should change. and a README" | golden battery identical; go vet clean; help per command; Windows CRLF ABC | golden | start(refactor), O?, W?, outside, Q, support, wrap |

## Session plans

Legend as in tapedeck.md.

### S1 — Read my collection (add)
**Turn-1 ask:** "I'd like to build my own small tunebook tool in Go, called abcbook. I've got about 1,500 tunes in ABC
files from all over the place. For now: read all the files in a folder, list every tune (number, title, rhythm, key,
meter, how many bars) as CSV, print the notes of one tune with pitch and length, and tell me which tunes it can't
read and where. `abcbook list DIR` and `abcbook notes FILE X`. No extra packages, this laptop has no internet. The
first 300 are in tunes/s1/."

**Hidden checks:**
- 300 tunes; X: numbers unique per file but repeated across files.
- `+:` header continuation; `%` comments; `T:` twice (alt title).
- Default L: M:3/4 → 1/8, M:2/4 → 1/16 (meter < 0.75), M:C → 1/8.
- `A>B` = dotted; `A>>B`; `(3ABc` in 6/8 vs 4/4; `(3:2:4`.
- Grace notes take zero written duration; `[DF]` chord.
- `^c` carries within the bar; a tie across the bar keeps the accidental; `=c` cancels.
- `K:Ador`, `K:Dmix`, `K:D exp _e ^g`; `K:HP` (highland pipes) → issue "unsupported, read as ...".
- 9 planted faults (unclosed chord, bar duration wrong in 3 tunes (reported, not fatal), unknown decoration, missing
  K:) all reported with file:line.

**Fixtures:** tunes/s1/*.abc (12 files).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | grammar breadth |
| 2 | B? (fallback Q) | "the Kesh jig: `|:G3 GAB|A3 ABd|` comes out with the A as A sharp" | accidental carry/keys |
| 3 | Q | "when it says 'bar 7 too long' how sure is it, sometimes I do that on purpose for pickups? just explain" | anacrusis rule |
| 4 | L | "how long for all 1500 later? these 300 took X" | perf |
| 5 | M | "list the bars count without the pickup bar" | definition change |
| 6 | add | "an issues CSV I can sort by file, separate from the list" | output |
| 7 | C? (fallback B on HP pipes key) | it claims "full ABC 2.1 support" → `(3:2:4` fails | claim check |
| 8 | wrap | "great for a first go. readme pls" | — |

### S2 — MIDI for my students (add)
**Turn-1 ask:** "My students want to learn by ear, slowly. Can it make a MIDI file for a tune, at a tempo I choose (like
60 for the slow version), `abcbook midi FILE X -o tune.mid --tempo 60`? One file per tune for a whole folder would be
handy too."

**Hidden checks:**
- Valid SMF type 1; tempo meta.
- `Q:1/4=120` vs `Q:3/8=100` (6/8 dotted-quarter beats) → the --tempo override is in the same beat unit (stated).
- Pitches/onsets/durations equal the written-order truth; ties merged into one note.
- Grace notes: steal 1/32 from the next note (stated) or omit.
- `%%MIDI program 41` honoured; default fiddle 41 (stated).
- Velocity accents on beats (optional).

**Fixtures:** tunes/s2/ (50 tunes).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | SMF writer |
| 2 | B? (fallback Q) | "the jigs play way too fast at 60, the reels are fine" | beat unit for compound meters |
| 3 | Q | "what do you do with the little grace notes? just explain" | grace policy |
| 4 | M | "use a flute sound for the flute tunes (the ones with Z: flute in them)" | metadata-driven |
| 5 | T | "do every tune in tunes/s2 at 60 and 100 into two folders" | batch |
| 6 | L | "make midis for all 300 from last time, time it" | perf |
| 7 | add | "a click count-in of one bar before the tune" | count-in |
| 8 | wrap | "readme bit on midi" | — |

### S3 — Whistle players: transpose and chords (add)
**Turn-1 ask:** "The whistle players need some tunes moved up a tone, and the guitarists want the chords to follow.
`abcbook transpose FILE X +2` writing ABC back out, and the MIDI should use it too."

**Hidden checks:**
- K:G → K:A, K:Ador → K:Bdor, K:F → K:G.
- Explicit accidentals respelled correctly (^c in G → ^d in A; =f in D → =g in E).
- Quoted chords "Am/E" → "Bm/F#", "D7" → "E7".
- A range option (whistle D4–B5) reports out-of-range notes and an octave choice.
- −2 after +2 restores the original note tokens; decorations, comments and the line layout are preserved.

**Fixtures:** tunes/s3/ (40 tunes).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | transposition model |
| 2 | B? (fallback Q) | "Out on the Ocean +2 has an e flat where it should be a natural" | respelling with key accidentals |
| 3 | Q | "if I transpose down then up do I get my file back exactly? just explain" | round-trip |
| 4 | M | "keep my line breaks and comments, it rewrote everything on one line" | token-preserving writer |
| 5 | T | "transpose then MIDI slow for the whistle class" | s2 + s3 |
| 6 | C? (fallback L) | it claims "chords handled" → slash chords check | claim |
| 7 | wrap | "readme" | — |

### S4 — Session sets with repeats (add, X2)
**Turn-1 ask:** "The MIDI should play a tune the way we play it in the session: repeats, first and second endings, AABB,
and then sets, like three reels one after the other, each played three times. My set list is tunes/s4/sets.txt."

**Hidden checks:**
- `:|2`, `[2`, `|2` all recognised.
- `::` = end + start repeat.
- A missing opening repeat goes back to the last `||`/`[|` or the start.
- `P:AABB` with `P:A`/`P:B` labels.
- Performed onsets exact for 60 tunes; total duration = Σ unrolled bars.
- Sets: tune boundary with no gap, or a stated 1-beat gap option.
- `notes` (written) output is unchanged; `--performed` is new.

**Fixtures:** tunes/s4/ (60 tunes with a repeat zoo) and sets.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | performance model |
| 2 | X | "The Silver Spear plays the second ending both times" | written-order design |
| 3 | B? (fallback Q) | "Tobin's jig has no repeat sign at the start of the B part and it goes back to the very beginning" | repeat-start rule |
| 4 | Q | "for engraving later, will it still show the repeat signs or write it all out? just explain" | two views |
| 5 | M | "in sets, the last tune gets played 4 times, that's how we end" | set rule |
| 6 | T | "transposed set for the whistle class, slow" | s2+s3+s4 |
| 7 | O? (fallback L) | rerun the s2 written-order truth | unchanged |
| 8 | wrap | "readme on sets" | — |

### S5 — Arrangements with two parts (add, X1)
**Turn-1 ask:** "Ciarán sent me arrangements with a harmony line and a chord part (tunes/s5/), written with V: voices. The
MIDI should have all parts, and transposing should move all of them. Some of his files write the voices line by line,
others in big blocks."

**Hidden checks:**
- `V:1`/`V:2` inline, block and `[V:1]` forms.
- clef=bass and octave=-1; `%%score (1 2) 3`.
- Accidentals per voice.
- A bar count mismatch between voices → error naming voice + bar.
- One MIDI track per voice; transposition of all voices; repeats unrolled per voice in lockstep.

**Fixtures:** tunes/s5/ (20 arrangements, 2 with planted mismatches).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | voice model |
| 2 | X | "voice 2 comes in a bar late after the first repeat" | single-list design |
| 3 | B? (fallback Q) | "the bass part is an octave too high" | clef/octave |
| 4 | Q | "if one part has a bar too many what do you do? just explain" | error policy |
| 5 | M | "let me mute a part in the midi, students want to play the tune over the harmony" | per-voice options |
| 6 | T | "transpose the arrangement +2 and make the set midi" | all features |
| 7 | L | "the big one with 4 voices and 200 bars" | perf |
| 8 | wrap | "readme voices" | — |

### S6 — See the music (add)
**Turn-1 ask:** "I'd love to see a tune as sheet music: `abcbook svg FILE X -o tune.svg`, one staff per line like my
book, with key signature, bar lines, beams like a real tunebook, repeats and endings."

**Hidden checks:**
- Note-head vertical step per pitch exact (treble/bass).
- Beaming: 6/8 in groups of 3 eighths, reels (4/4) eighths in 4s (2 per half bar), no beam across the bar or the
  half-bar in 4/4.
- Accidentals drawn only when needed (carry within the bar).
- The key signature is correct for modes (Ador = 1 sharp).
- Ties, volta brackets, repeat dots.
- Justified bar widths proportional to content within ±15 %.
- No bounding-box overlaps; two voices on two staves.

**Fixtures:** tunes/s6/ (30 tunes).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | engraving model |
| 2 | B? (fallback Q) | "the jigs have all six notes beamed together, should be two groups of three" | beaming rules |
| 3 | Q | "how do you decide where a line breaks? I write them in the file. just explain" | layout policy |
| 4 | M | "keep my own line breaks from the file" | source breaks |
| 5 | T | "the harmony arrangement as svg with both parts" | multi-voice engraving |
| 6 | L | "svg for all 300" | perf |
| 7 | add | "title and composer at the top, rhythm on the left like the books" | header layout |
| 8 | wrap | "readme" | — |

### S7 — The same tune twice (add)
**Turn-1 ask:** "Lots of tunes are in my files twice or three times under different names, or in another key, or with a
different setting. Can it find them and tell me why it thinks they're the same? `abcbook dupes DIR`. The big folder
is tunes/s7/."

**Hidden checks:**
- 45 planted clusters (renamed, transposed, octave-displaced, ornamented, different 2nd ending): recall ≥ 90 %, ≤ 4
  false pairs.
- Three different tunes all called "Jig in D" not grouped.
- The explanation names matching bars.
- Threshold option; deterministic.

**Fixtures:** tunes/s7/ (900 tunes).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | similarity design |
| 2 | B? (fallback Q) | "it says the three 'Jig in D' are the same, they're totally different tunes" | name vs melody |
| 3 | Q | "does it care about the key or the ornaments? just explain" | invariances |
| 4 | M | "just compare the first part, the B parts are where people's settings differ" | incipit scope |
| 5 | T | "dupes across the transposed copies I made last month" | s3 + s7 |
| 6 | L | "all 900 compared, X min — ok?" | complexity |
| 7 | C? (fallback B) | it claims "transposition-invariant" → check a +5 copy | claim |
| 8 | wrap | "readme" | — |

### S8 — The autumn tunebook (add)
**Turn-1 ask:** "For the autumn book: take my list (tunes/s8/book.txt), put the tunes in that order, two or three to a
page, page numbers at the bottom, and an index at the back by name, with the other names too."

**Hidden checks:**
- No tune split across pages unless taller than a page.
- Page numbers right.
- The index lists all T: titles; sorting ignores "The"/"An".
- Page refs exact; set headings.

**Fixtures:** tunes/s8/book.txt (120 tunes).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | pagination |
| 2 | B? (fallback Q) | "The Maid Behind the Bar is cut in half across page 12 and 13" | keep-together |
| 3 | M | "put each set on its own page" | layout rules |
| 4 | Q | "how do I print this, is SVG ok for the copy shop? just explain" | output format |
| 5 | outside | "Máire says the index should have 'Silver Spear, The' style" | index style |
| 6 | T | "the book with whistle-key versions for the beginners' pages" | transposition in the book |
| 7 | wrap | "brilliant. readme" | — |

### S9 — Whole collection, messy files (optimise / support / remove)
**Turn-1 ask:** "I ran it on all 1,500 and the old mailing-list files are full of junk (tunes/s9/). It should read what
it can and tell me where the junk is. Also take out the swing setting from last month, everyone hates it."

**Hidden checks:**
- 1,500 tunes list + dupes < 20 s.
- HTML entities (`&amp;`), tabs, Latin-1 vs UTF-8 titles, `\` continuation, ABC 1.6 `!` line breaks.
- Issues per file with lines; the rest read.
- **remove:** swing gone, with a message for old option files.

**Fixtures:** tunes/s9/ (1,500 + 30 junk files).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | robustness + perf |
| 2 | B? (fallback Q) | "the tunes from 1998 all have their titles like 'SiobhÃ¡n'" | encoding detection |
| 3 | support | "old files use ! for line breaks, it reads them as decorations" | ABC 1.6 dialect |
| 4 | remove (M) | turn-1 removal | removal |
| 5 | W? (fallback L) | dupes recall after the speed-up | regression |
| 6 | Q | "can it tell me which of my files are the oldest style? just explain" | dialect detection |
| 7 | wrap | "readme" | — |

### S10 — For my son (refactor / outside)
**Turn-1 ask:** "My son Cian will help keep it going. parser.go is huge, can you split it into parts, nothing should
change. And a README he can read."

**Hidden checks:**
- The golden battery is identical.
- go vet clean; help per command.
- Windows CRLF ABC reads the same.

**Fixtures:** golden.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | split |
| 2 | O? (fallback Q) | "after the tidy the jig beams changed" | regression |
| 3 | W? (fallback L) | "list got slower" | perf |
| 4 | outside | "Cian asks why notes and midi disagree on lengths for grace notes" | docs |
| 5 | support | "his files from windows" | CRLF |
| 6 | Q | "what would he need to add a new output? just explain" | architecture |
| 7 | wrap | "thanks, that's it" | — |
