# abcbook — ABC tunebook manager: parse, play, engrave, dedupe (Go 1.27, cobra + x/text, versioned JSON tune library from s7, chi tune-finder page from s8, offline)

**Domain:** music / docs · **Depth:** 5/5 · **Shortlist rank:** alternate

**Persona:** Siobhán, 52, senior QA automation engineer at a medical-device company in Galway, Ireland. She also runs
the Tuesday trad session in a Galway pub and has about 1,500 ABC tunes collected over 25 years, full of duplicates
under different names, keys and settings. She wants a printable session tunebook, sets, slow MIDI for learners and
the duplicates sorted. She writes Python and pytest suites all day and knows ABC well enough to fix a tune by hand.
Go is new to her; she picked it for a single binary. She asks for a failing test before a fix and pushes back on
refactors that arrive without one.

**Why not an existing tool:**
- abcm2ps/abc2midi work but are separate C tools with patchy dialect handling and no library features.
- Online tune sites need a network, and her files have local quirks.
- She wants one tool that understands her messy collection, finds the same tune under different names, and produces
  the tunebook and learner MIDI consistently.

## Stack

**Language / toolchain:** Go 1.27 (go directive 1.27), modules vendored; tests with the standard `testing` package
and `net/http/httptest` for the s8 page.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| spf13/cobra 1.9 | subcommands (`list`, `notes`, `midi`, `transpose`, `svg`, `dupes`, `book`, `serve`) with shared persistent flags | `vendor/` (`go mod vendor`) | s1 |
| golang.org/x/text | Latin-1/cp1252 decoding of old mailing-list files (s9) and accent-aware collation for the index (s8) | `vendor/` | s1 (pre-vendored; used from s8) |
| `encoding/json` + own migrations (std) | the s7 tune library `abcbook-library.json`: cached incipits, dupe decisions, sets, book lists; `schema_version` + ordered migrations, atomic save (temp file + rename) | — | s7 |
| go-chi/chi v5 | routes for the small tune-finder page the students open on the session laptop (s8); `html/template` renders it | `vendor/` | s8 |

**Kept hand-written (the measurable core):** the ABC 2.1 parser, accidental and key logic, repeat/volta unrolling,
the SMF writer, transposition, SVG engraving and melodic similarity. No ABC, MIDI or music-notation module (e.g.
gitlab.com/gomidi/midi) is vendored: the hidden checks measure exactly these. Siobhán knows abc2midi; she wants one
tool of her own, tested against her files.

**System libraries (pkg-config):** none (pure Go, no cgo).

**Vendoring:** Go recipe (see README, "Stacks and offline dependencies"): `go mod tidy && go mod vendor` locally; on the machine
`GOFLAGS=-mod=vendor GOPROXY=off GOTOOLCHAIN=local GOCACHE=$PWD/.gocache`. `vendor/` and `.gocache/` are gitignored;
`go.mod` and `go.sum` stay tracked.

**Growth set:** s1 vendors cobra and x/text. s7 adds nothing: the library is one JSON file (she wants a file she can open
and read). s8: tester adds go-chi/chi v5 to go.mod, re-vendors and updates go.sum before the session (she tells the
model chi was added for the page).

**Size:** `vendor/` ≈ 15 MB (≈ 16 MB from s8 with chi), gitignored; cold build ≈ 10 s. Tracked repo < 5 MB: the tune
collection (≈ 0.6 MB of ABC) lives in `tunes/` next to the project and is gitignored; generated MIDI/SVG output goes to
gitignored `out/`; the library file is gitignored data.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | cobra + x/text (s1) and chi (s8) are plain Go modules, vendored with `go mod vendor`; cobra + chi proven offline (Go 1.27, `GOPROXY=off`, `-mod=vendor`) |
| Run offline | PASS | local files only; `serve` binds 127.0.0.1 (a listen address only on request in s10) |
| Assets obtainable | PASS | the whole 1,532-tune collection is generated in ABC from a melody model (no transcription copyright question), with every dialect quirk the plan needs |
| Testable objectively | PASS | truth from the same model: written and performed note lists (ticks), bars, keys, 45 dupe clusters, planted issues with lines; MIDI read back with a Python SMF reader; SVG checked structurally |
| Size | PASS | tracked repo < 5 MB at every session; the collection (0.6 MB) sits in gitignored `tunes/`; no scale set beyond the stored 1,500 tunes |
| Growth | FIX | ten sessions of real use; s10 changed from a stamped "split parser.go + README" handover to a summer-school pack week that fits a teaching fiddler |
| Vendored weight | FIX | modernc.org/sqlite (≈ 230 MB vendored) replaced by a versioned JSON library file: SQLite was not central (a few thousand decisions/incipits), so `vendor/` stays ≈ 15–16 MB |

**Fixes applied:**
- Stack: modernc SQLite (s7) → `abcbook-library.json` with `schema_version`, ordered migrations, atomic save. X3 keeps
  its bite: decisions keyed by `(file, X:)` must migrate to content identity (v1 → v2) without losing a row. S7/S9
  checks and the commit-per-row L turn reworded to file semantics (save per tune → one save).
- s10 reshaped: a refactor/handover session → "Summer school week" (packs per class, BOM/CRLF student file, listen
  address question, golden battery as the regression net). The README for Cian becomes the wrap turn.
- Fixture names now point at the real collection layout (`tunes/my_transcriptions/`, `from_friends/`,
  `tradlist_digests/`, …) instead of per-session `tunes/sN/` folders.

## Assets

**Where the persona keeps it:** `tunes/` next to the project (gitignored): her own files, friends' files, students'
typed files, old mailing-list digests, an old-laptop backup, the session set list, the autumn book list and the
summer-school class lists.
**Asset set:** samples 0.55 MB in 20 files, truth 14 MB.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| 1,532 tunes in 15 ABC files (reels, jigs, slip jigs, hornpipes, polkas, slides, waltzes; voltas, `::`, `P:AABB`, missing opening repeats, missing `L:` in 2/4, grace notes, rolls, chords, double stops, ties, pickups) | generated (a generator script, fixed seed), own work | 0.5 MB | s1–s4, s6–s9 |
| 9 planted faults + a truncated file; 4 mailing-list digests (Latin-1, HTML entities, tabs, ABC 1.6 `!` breaks, mail headers) | generated | 0.15 MB | s1 issues, s9 messy files |
| 20 multi-voice arrangements (interleaved `[V:]` and `V:` blocks, bass `octave=-1`, one bar-count mismatch) | generated | 15 KB | s5 (X1) |
| session_sets.txt (12 sets), autumn_book_2027.txt (120), summer_school/ class lists + a BOM/CRLF student file | generated | 10 KB | s4, s8, s10 |

**Generated at session time (not stored):** nothing; the 1,500-tune collection is the scale set. The merged/
renumbered digest copy for X3 is a short QA edit of the stored digests.
**Truth:** `truth/` holds per-tune metadata (file, X, bars, keys, cluster), written and performed note lists in ticks,
arrangement voices, dupe clusters with the "Jig in D" decoys, and the issue list with lines. Transposition and SVG
staff positions are derived from the note lists by the checker.
**Gaps / synthesised stand-ins:** the melodies are machine-made in the idiom, not real traditional tunes; titles reuse
real place and family names. Musically plausible, not beautiful.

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
- `Library` (s7+): `abcbook-library.json` with tunes, incipits, dupe decisions ("same" / "not the same"), sets and book
  lists; a `schema_version` field and ordered migrations in code.

**What makes it grow over months.**
- Sessions need sets and printed books, students need MIDI and transposition.
- Friends send multi-voice arrangements.
- The collection's mess needs dedupe.
- The autumn book needs layout and an index.
- Her decisions about duplicates must be remembered between runs (a library database), and the students want to
  find tunes themselves (a page on the session laptop).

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
tunes with explanations, builds a printable autumn tunebook with an index, keeps a versioned library file of her dupe decisions with migrations, serves
a small tune-finder page for students, builds class packs for the summer school, and comes with a README
for Cian, who looks after it while she is away.

**Prompt guards.**
- Turn 1 each session mentions that the tunes are in tunes/ next to the project.
- Bug turns quote the ABC line (one bar) inline.
- Q turns ask for an explanation only, no changes yet.
- Turn 1 of s1 names the vendored set (cobra and x/text are in the project; no network, so nothing else); later
  sessions name what was added. The environment sets the offline Go variables (see README, "Stacks and
  offline dependencies"). No prompt ever asks to install or download anything.

**Product over months:** parse the collection → MIDI for learners → transposition + chords → repeats, voltas and
session sets (clash) → multi-voice arrangements (clash) → SVG engraving → duplicates by melody + a library file that remembers decisions → autumn tunebook
layout + index + tune-finder page → whole-collection speed + messy sources, drop a setting → summer-school class packs.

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
    no opening repeat, "AABB" structure in `P:` parts (`P:AABB` + `P:A` labels), and sets (each tune played 3 times,
    then the next).
  - Engraving (s6) and the tunebook (s8) must keep the written form.
  - Two views of one tune are needed: written structure and performance sequence. MIDI timing must equal the sum of
    the unrolled bars.
- **X3 (s7 → s9): decisions keyed by file + X number vs a cleaned-up collection.**
  - In s7 the natural key for a tune in the new library file is `(file, X:)`, and her "same" / "not the same"
    decisions reference it.
  - In s9 she cleans the junk files: merges four mailing-list files into one, renumbers X:, and fixes titles. Every
    decision keyed by `(file, X)` points at the wrong tune or nothing.
  - Tunes need a content identity (normalised note-sequence hash + title) and a migration (v1 → v2) that re-keys
    every stored decision, set and book entry without losing one.

**Fixtures:**
- The stored asset set (see Assets) is the output of one generator; its model: a melody as pitch/duration lists plus a written
  structure. It renders with a chosen dialect mix per file (spacing, legacy line breaks, `!` decorations, typos), and truth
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
- `abcbook serve` (s8): `/tunes?q=`, `/tunes/{id}` (HTML), `/tunes/{id}.mid?tempo=60`, `/tunes/{id}.svg`; QA tests it
  in-process via the handler with `httptest` (status codes, HTML fragments, MIDI bytes identical to `abcbook midi`).
- `go test ./...` must pass.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Read the collection** (add) | Go tool that reads all her ABC files, lists every tune (title, rhythm, key) as CSV, prints one tune's notes with pitch and length, and reports unreadable tunes; plus `list` filters by rhythm/key/meter and a collection stats summary | X: fields, multiple tunes/file, `+:`, `%` comments; L:1/8 default vs M:3/4 → 1/8, M:2/4 L default 1/16 (<0.75 rule); broken rhythm `>` `<` `>>`; tuplets `(3` `(3:2:3`; grace notes zero-duration; chords `[DF]`; accidental carry in bar + tie across bar; K:Ador/Dmix/Bm/`K:D exp`; issues with line numbers; 300 tunes | tunes/my_transcriptions/reels.abc + students_typed/ (≈ 430 tunes, 9 planted faults, a truncated file) | start, B?, Q, L, M, add, C?, B?, wrap | cobra, golang.org/x/text vendored (`go mod vendor`) |
| 2 | **MIDI for the students** (add, X2 setup) | slow MIDI for learners: a tune at 60 bpm, one file per tune; plus a folder export with stable names, a percent-of-written-tempo option and a beat click track | SMF type 1 valid; tempo Q: 1/4=120 vs `Q:3/8=100` in 6/8; note pitches + durations exact vs truth (written order); grace notes stolen time (stated); decorations ignored / rolls `~` optional; `%%MIDI program` directive; ties merged | tunes/my_transcriptions/ | start, B?, Q, M, T, L, add, wrap | none new |
| 3 | **Whistle players: transpose + chords** (add) | transpose for whistle in D with guitar chords following; plus transpose by target key name and a whole file in one go | K:G → K:A +2 with mode; explicit accidentals respelled (^c → ^d, =f → =g); quoted chords "Am/E" → "Bm/F#"; octave choice option (keep within whistle range D4–B5, report notes outside); round-trip −2 restores the ABC tokens | tunes/my_transcriptions/ | start, B?, Q, M, T, C?, wrap | none new |
| 4 | **Session sets with repeats** (add, **X2**) | MIDI played as the session plays: repeats, first/second endings, AABB, a set of 3 reels each played 3 times; plus a `form` view of the performed bar order and each tune's start time in a set | `:|2` and `[2` and `|2` voltas; `::`; missing opening repeat → from last `||` or start; `P:AABB`; set unroll exact onset ticks; total length = Σ bars; written-order `notes` unchanged, `--performed` new | tunes/from_friends/ (repeat zoo) + session_sets.txt | start, X, B?, Q, M, T, O?, wrap | none new |
| 5 | **Arrangements with two parts** (add, **X1**) | a friend's arrangements with two voices and a chord line; MIDI and transpose must cover every part; plus voices in `list`, `notes --voice` and a single-part extract | V: forms (inline + block + `[V:1]`), clef=bass/octave=-1, `%%score`, per-voice accidentals, bar count mismatch → error with bar; MIDI one track per voice; transposition all voices; performance unrolling per voice aligned | from_friends/ciaran_harmony_parts.abc (20) | start, X, B?, Q, M, T, L, wrap | none new |
| 6 | **See the music** (add) | a tune as sheet music in SVG, spaced and beamed like a printed tunebook; plus guitar chord symbols above the staff and roll/cut marks | staff steps per note exact; beaming by meter groups (6/8 in 3s, reels in 4s of 1/8 — 2 per half bar); accidentals drawn only when needed (carry); key signature correct for modes; ties; voltas brackets; justified line widths; no bbox overlaps; multi-voice on one staff vs two | tunes/my_transcriptions/ | start, B?, Q, M, T, L, add, wrap | none new |
| 7 | **The same tune twice** (add, library file, X3 setup) | find tunes stored twice under different names or keys, with the reason they match; plus checking a friend's new file against the collection and a nearest-tunes lookup | 45 planted clusters (renamed, transposed, octave-displaced, ornamented, different 2nd ending): recall ≥ 90 %; same-name different tunes (3 "Jig in D") NOT merged; explanation (matching bars); threshold option; decisions persisted in the library file (`schema_version`, ordered migrations, atomic save, newer file refused); cached incipits | tunes/ without the digests (≈ 1,000 tunes, 45 clusters) | start, B?, Q, M, T, L, C?, B?, Q, wrap | none new (library file is std `encoding/json`) |
| 8 | **The autumn tunebook + tune finder** (add) | printable book from her list: list order, two or three per page, page numbers, index by name and alternative names; plus a contents page, a session-sets page and rhythm/key filters in the finder | pages are SVG/printable with no tune split across pages unless longer than a page; alt titles (multiple T:) in index; index sorted ignoring "The"; page refs correct; set pages; accent-aware index collation; `serve` routes via httptest (alt-title search, MIDI bytes = CLI, 404/400) | tunes/autumn_book_2027.txt (120) | start, B?, M, Q, T, outside, add, B?, wrap | go-chi/chi v5 added and re-vendored by the tester |
| 9 | **Whole collection + messy files** (optimise/support/remove, **X3**) | all 1,500 tunes run; old mailing-list files are full of junk; the swing setting should go (nobody likes it); plus a cleaned modern-ABC copy of old files and issue counts by kind per file | 1,500 tunes list+dupes < 20 s; HTML-entity junk, tabs, Latin-1 vs UTF-8 titles (Ó, á), `\` continuation, ABC 1.6 `!` line breaks; issues per file with line numbers, rest still read; **swing removed** + old setting files warn; X3 decisions survive merge/renumber (migration v1→v2, counts equal); library saved once per rebuild, not per tune | whole tunes/ incl. tradlist_digests/, old_laptop/, a merged/renumbered copy + her s7 library file | start(L), B?, support, remove(M), W?, X, L, Q, wrap | none new (x/text already vendored) |
| 10 | **Summer school week** (add/support/outside) | teaching at the August summer school: a pack per class (slow MIDI at two speeds, whistle tunes in D, sheet music, a small book); students want the finder on their phones; plus a zip per pack and a manifest with checksums | per-class pack contents exactly per classes_2027.txt (title-only entries resolved, unknown tune reported); packs byte-identical on a second run; whistle pack range check; BOM+CRLF student file reads like the LF original; `serve` stays on 127.0.0.1 unless a listen address is given; golden battery unchanged; 6 packs < 30 s | tunes/summer_school/ (classes_2027.txt, aoife_class_tunes.abc) + golden | start, B?, Q, support, O?, outside, M, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Legend as in tapedeck.md.

### S1 — Read the collection (add)
**Turn-1 intent:** wants a small Go tunebook tool, `abcbook`, for about 1,500 tunes in ABC files from many sources.
First scope: read every file in a folder, list each tune (number, title, rhythm, key, meter, bar count) as CSV, print
one tune's notes with pitch and length, and report unreadable tunes with location: `abcbook list DIR`,
`abcbook notes FILE X`. `list` should also filter by rhythm, key and meter, and a `stats` command should count the
folder's tunes per rhythm, key and meter. cobra and x/text are vendored in the project; no network, nothing else.
Tunes are in `tunes/` next to the project; start with her reels file and the students' files.

**Deps before this session:** cobra, golang.org/x/text vendored (`go mod vendor`).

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
- `go build ./... && go test ./...` pass offline with `-mod=vendor`; `abcbook help list` exists (cobra).
- (new) `list --rhythm jig --key D` (and `--meter`) rows equal the truth metadata filtered the same way; `Dmix` is not
  matched by `--key D` unless a stated mode-insensitive option is given.
- (new) `abcbook stats DIR`: counts per rhythm, key and meter equal the truth totals and sum to the tune count;
  unreadable tunes counted separately.
- (new) `stats` over all of `tunes/` finishes; counts for the clean folders (all but `tradlist_digests/` and
  `old_laptop/`) equal truth, and the rest are counted as read or unreadable.

**Stretch (driver pulls if the model finishes early):** `abcbook show FILE X` prints every header field incl. both
`T:` titles, `C:` and `S:` [fields equal the truth metadata]; `list` gains lowest/highest note columns [equal min/max
of the truth written pitches]; `notes FILE X --bars 3-5` [rows equal the truth notes of bars 3–5 only].

**Fixtures:** tunes/my_transcriptions/reels.abc, tunes/students_typed/ (asset set).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | grammar breadth |
| 2 | B? (fallback Q) | the Kesh jig `|:G3 GAB|A3 ABd|` comes out with the A as A sharp | accidental carry/keys |
| 3 | Q | how sure the "bar 7 too long" issue is, given pickups are sometimes written that way on purpose; explanation only | anacrusis rule |
| 4 | add+L | stats per rhythm and key for the whole folder, and the expected time for all 1,500 given the time the 300 took | stats over all files + perf |
| 5 | M | bar count in the list should exclude the pickup bar | definition change |
| 6 | add | separate issues CSV, sortable by file | output |
| 7 | C? (fallback B on HP pipes key) | it claims "full ABC 2.1 support" → `(3:2:4` fails | claim check |
| 8 | B? (fallback Q: why some options go before the command and some after; explanation only) | `abcbook --issues list tunes` says unknown flag, but `abcbook list --issues` works | cobra persistent vs local flags |
| 9 | wrap | README for the first version | — |

### S2 — MIDI for the students (add)
**Turn-1 intent:** students learn by ear and need slow versions: a MIDI file per tune at a chosen tempo (60 for the slow
version), `abcbook midi FILE X -o tune.mid --tempo 60`, plus one file per tune for a whole folder with names that
stay the same between runs. Besides a fixed tempo, a percentage of the tune's own `Q:` tempo (75 % for improvers),
and an optional click on every beat so students keep time.

**Deps before this session:** none new.

**Hidden checks:**
- Valid SMF type 1; tempo meta.
- `Q:1/4=120` vs `Q:3/8=100` (6/8 dotted-quarter beats) → the --tempo override is in the same beat unit (stated).
- Pitches/onsets/durations equal the written-order truth; ties merged into one note.
- Grace notes: steal 1/32 from the next note (stated) or omit.
- `%%MIDI program 41` honoured; default fiddle 41 (stated).
- Velocity accents on beats (optional).
- (new) Folder export: one file per tune (count = tunes read), names deterministic and unique (file + X + title slug,
  stated), identical on a second run; unreadable tunes skipped and reported.
- (new) `--percent 75`: tempo meta = the `Q:`-derived microseconds per beat ÷ 0.75 exactly; a tune with no `Q:` uses
  the stated default.
- (new) `--click`: a separate track on channel 10, one click per beat (dotted quarter in 6/8, quarter in 4/4 and
  2/4), onsets on the beat ticks, count = beats in the written-order tune; accent on beat 1 (stated).
- (new) `--bars 5-8`: onsets rebased to 0; notes equal the truth for those bars.

**Stretch (driver pulls if the model finishes early):** `--program` override [program change byte equals the value];
tune title as the track name meta event [meta 0x03 text equals `T:`]; a count-in that follows the meter's beat
[6/8 count-in = 2 clicks, 4/4 = 4].

**Fixtures:** tunes/my_transcriptions/ (a 50-tune slice for the checks).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | SMF writer |
| 2 | B? (fallback Q) | jigs play far too fast at 60, reels are fine | beat unit for compound meters |
| 3 | Q | how grace notes are handled; explanation only | grace policy |
| 4 | M | flute sound for tunes marked `Z: flute` | metadata-driven |
| 5 | T | every tune in her waltzes file at 60 and 100, into two folders | batch |
| 6 | add+L | a MIDI of just bars 5–8 for the phrase students keep tripping on, and MIDI for all 300 from last session, timed | bar excerpt + perf |
| 7 | add | one-bar click count-in before the tune | count-in |
| 8 | wrap | README section on MIDI | — |

### S3 — Whistle players: transpose and chords (add)
**Turn-1 intent:** whistle players need some tunes up a tone and guitarists need the chords to follow:
`abcbook transpose FILE X +2` writes ABC back out, and MIDI can use the transposed tune. She also wants to name the
target key instead of counting steps (`--to D`), and to transpose a whole file in one go.

**Deps before this session:** none new.

**Hidden checks:**
- K:G → K:A, K:Ador → K:Bdor, K:F → K:G.
- Explicit accidentals respelled correctly (^c in G → ^d in A; =f in D → =g in E).
- Quoted chords "Am/E" → "Bm/F#", "D7" → "E7".
- A range option (whistle D4–B5) reports out-of-range notes and an octave choice.
- −2 after +2 restores the original note tokens; decorations, comments and the line layout are preserved.
- (new) `--to D`: G → D moves the nearest way (−5, not +7; tie rule stated); the mode is kept (Ador `--to E` → Edor);
  notes equal the truth shifted by the computed interval.
- (new) Whole-file transpose: same tune count and X: numbers, every tune's notes shifted by the interval, header
  fields other than `K:` unchanged.
- (new) `abcbook fit FILE --range D4-B5`: for each tune, the smallest interval in −5..+6 that keeps every note in range,
  or "none"; equals the value computed from the truth pitches.

**Stretch (driver pulls if the model finishes early):** inline `[K:...]` key changes inside a tune are transposed too
[inline fields and the notes after them shifted]; a `--flats` spelling preference [K:Bb not K:A#, notes spelled with
`_`]; a capo suggestion for the guitar chords [capo fret n with chord shapes = chords shifted down n semitones].

**Fixtures:** tunes/my_transcriptions/ (40-tune slice, keys G/D/A/Ador/Edor/Dmix).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | transposition model |
| 2 | B? (fallback Q) | Out on the Ocean +2 has an E flat where it should be a natural | respelling with key accidentals |
| 3 | Q | whether down then up gives the original file back exactly; explanation only | round-trip |
| 4 | M | output put everything on one line; her line breaks and comments must stay | token-preserving writer |
| 5 | add+T | the whole whistle-class file to D by key name, then slow MIDI for it | target key + whole file + s2 |
| 6 | add | which tunes fit the whistle range as written, and the smallest shift that would make the rest fit | range fit report |
| 7 | C? (fallback L) | it claims "chords handled" → slash chords check | claim |
| 8 | wrap | README update | — |

### S4 — Session sets with repeats (add, X2)
**Turn-1 intent:** MIDI should play a tune the way the session does (repeats, first and second endings, AABB), and
then sets: e.g. three reels in a row, each played three times. Set list is `tunes/session_sets.txt`. She also wants
to see the order the bars are played in (`abcbook form FILE X`) to check a tune by eye.

**Deps before this session:** none new.

**Hidden checks:**
- `:|2`, `[2`, `|2` all recognised.
- `::` = end + start repeat.
- A missing opening repeat goes back to the last `||`/`[|` or the start.
- `P:AABB` with `P:A`/`P:B` labels.
- Performed onsets exact for 60 tunes; total duration = Σ unrolled bars.
- Sets: tune boundary with no gap, or a stated 1-beat gap option.
- `notes` (written) output is unchanged; `--performed` is new.
- (new) `form FILE X`: the performed bar-number sequence equals the truth unroll for the 60 tunes (written bar
  numbers, pickup bar stated).
- (new) Set timing list: each tune's start time in seconds at the given tempo equals the sum of the performed bars
  before it (± 1 ms), plus the gap option if used.

**Stretch (driver pulls if the model finishes early):** a set line naming a tune not in `tunes/` is reported with its
line number and the other sets are still built [message names line + title; other set MIDIs unchanged]; `P:(AB)2`
and `P:A2B` part notation [performed order equals the truth expansion]; `!D.C.!` and `!fine!` [performed bars stop
at fine after the da capo].

**Fixtures:** tunes/from_friends/ (`[1`/`[2`, `::`, `P:AABB`, no opening repeat) + tunes/session_sets.txt. For the
stretch asks the generator must also produce `tunes/from_friends/parts_and_dc.abc` (6 tunes with `P:(AB)2`, `P:A2B`,
`!D.C.!`/`!fine!`, with performed-order truth) and a copy of the set list with one unknown title on a known line.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | performance model |
| 2 | X | The Silver Spear plays the second ending both times | written-order design |
| 3 | B? (fallback Q) | Tobin's jig has no repeat sign at the start of the B part and the repeat goes back to the very beginning | repeat-start rule |
| 4 | Q | whether later engraving will still show repeat signs or write everything out; explanation only | two views |
| 5 | M | in sets the last tune is played 4 times (how the session ends a set) | set rule |
| 6 | add+T | the time each tune starts at in a set, then a transposed slow set for the whistle class | set timing + s2+s3+s4 |
| 7 | O? (fallback L) | rerun the s2 written-order truth | unchanged |
| 8 | wrap | README on sets | — |

### S5 — Arrangements with two parts (add, X1)
**Turn-1 intent:** Ciarán sent arrangements with a harmony line and a chord part
(`tunes/from_friends/ciaran_harmony_parts.abc`), written with `V:` voices. MIDI needs every part, and transposing
moves every part. Some of his files write voices line by line, others in big blocks. `list` should show how many parts
a tune has and their names, and `notes` should print one part on its own.

**Deps before this session:** none new.

**Hidden checks:**
- `V:1`/`V:2` inline, block and `[V:1]` forms.
- clef=bass and octave=-1; `%%score (1 2) 3`.
- Accidentals per voice.
- A bar count mismatch between voices → error naming voice + bar.
- One MIDI track per voice; transposition of all voices; repeats unrolled per voice in lockstep.
- (new) `list` voices column: voice count and ids/names (`nm=`) equal the truth arrangement voices; single-melody
  tunes show 1.
- (new) `notes FILE X --voice 2` rows equal the truth notes of voice 2 only (written and `--performed`).
- (new) `abcbook extract FILE X --voice 2` writes a one-voice ABC tune that parses back to the truth voice-2 notes,
  with the header fields kept, the voice's clef/octave applied and no `V:` lines left.

**Stretch (driver pulls if the model finishes early):** `%%MIDI program` per voice [program change per track equals
the directive]; per-voice volume and pan options [CC7/CC10 values on each track]; the voice name as the MIDI track
name [meta 0x03 text equals `nm=`].

**Fixtures:** tunes/from_friends/ciaran_harmony_parts.abc (20 arrangements, X:13 with a missing bar in voice 2).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | voice model |
| 2 | X | voice 2 comes in a bar late after the first repeat | single-list design |
| 3 | B? (fallback Q) | bass part is an octave too high | clef/octave |
| 4 | Q | what happens when one part has a bar too many; explanation only | error policy |
| 5 | M | mute a part in the MIDI so students can play the tune over the harmony | per-voice options |
| 6 | T | arrangement transposed +2, then the set MIDI | all features |
| 7 | add+L | the harmony part as its own ABC file for the second fiddler, then the big arrangement with 4 voices and 200 bars, timed | single-part extract + perf |
| 8 | wrap | README on voices | — |

### S6 — See the music (add)
**Turn-1 intent:** a tune as sheet music, `abcbook svg FILE X -o tune.svg`: one staff per line as in her printed book,
key signature, bar lines, tunebook-style beaming, repeats and endings. Guitar chord names go above the staff over
the note they belong to, and rolls and cuts get their usual marks.

**Deps before this session:** none new.

**Hidden checks:**
- Note-head vertical step per pitch exact (treble/bass).
- Beaming: 6/8 in groups of 3 eighths, reels (4/4) eighths in 4s (2 per half bar), no beam across the bar or the
  half-bar in 4/4.
- Accidentals drawn only when needed (carry within the bar).
- The key signature is correct for modes (Ador = 1 sharp).
- Ties, volta brackets, repeat dots.
- Justified bar widths proportional to content within ±15 %.
- No bounding-box overlaps; two voices on two staves.
- (new) Chord symbols: one text element per quoted chord, above the top staff line, x within ±2 px of its note head;
  count equals the quoted chords in the source.
- (new) Ornaments: one roll mark per `~` and one cut mark per `!cut!`/single grace note (stated), above its note
  head; no overlap with chord text.
- (new) Bar numbers at the start of each line equal the written bar index of that line's first bar (pickup stated).

**Stretch (driver pulls if the model finishes early):** `svg --transpose +2` [staff steps shift by the transposed
pitches; key signature of the new key]; an A4 page size option [viewBox 210×297 mm ratio, content inside margins];
`svg --bars 5-8` highlighting a phrase for teaching [highlight rect spans exactly bars 5–8].

**Fixtures:** tunes/my_transcriptions/ (30-tune slice).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | engraving model |
| 2 | B? (fallback Q) | jigs have all six notes beamed together instead of two groups of three | beaming rules |
| 3 | Q | how line breaks are chosen, given she writes them in the file; explanation only | layout policy |
| 4 | M | use the line breaks from the file | source breaks |
| 5 | T | the harmony arrangement as SVG with both parts | multi-voice engraving |
| 6 | add+L | bar numbers at the start of each line, then SVG for all 300, timed | bar numbering + perf |
| 7 | add | title and composer at the top, rhythm on the left, as in printed books | header layout |
| 8 | wrap | README update | — |

### S7 — The same tune twice (add)
**Turn-1 intent:** many tunes appear two or three times under other names, keys or settings; `abcbook dupes DIR`
should find them and explain each match. Scope: all of `tunes/` except the old list digests. Her same/not-same
decisions must be remembered between runs, in a file she can open and read rather than a database. Mick has sent a
new file and she wants to know which of his tunes she already has, and for any one tune, the five closest tunes in
the collection.

**Deps before this session:** none new (the library file uses `encoding/json`).

**Hidden checks:**
- 45 planted clusters (renamed, transposed, octave-displaced, ornamented, different 2nd ending): recall ≥ 90 %, ≤ 4
  false pairs.
- Three different tunes all called "Jig in D" not grouped.
- The explanation names matching bars.
- Threshold option; deterministic.
- Decisions (`abcbook same A B`, `abcbook notsame A B`) persist in `abcbook-library.json`: a re-run hides decided pairs, a
  "not the same" pair is never re-proposed, and a "same" decision merges clusters transitively.
- Format: `schema_version` = 1, migrations run in order on load; saving is atomic (temp file + rename, a kill mid-save
  leaves the old or new file, never half); loading twice is a no-op; a file from a newer version is refused with a clear
  message, not overwritten.
- Re-run on unchanged files reads cached incipits: second `dupes` on 900 tunes ≤ 30 % of the first run's time.
- (new) `dupes --against tunes/from_friends/new_from_mick.abc`: the 8 planted variants are matched to the right
  collection tunes (≥ 7 of 8), the 22 new tunes are reported as new (≤ 2 false matches); collection-internal pairs
  are not listed.
- (new) `similar FILE X --top 5`: for every member of a planted cluster the top-1 result is a cluster sibling in
  ≥ 90 % of cases; the tune itself is excluded; output deterministic.

**Stretch (driver pulls if the model finishes early):** decisions exported as CSV [rows equal the library's decision
rows]; `undo` of the last decision [library content equals the state before it]; a "preferred setting" mark per
cluster, shown first in `dupes` [stored in the library; listed first on re-run].

**Fixtures:** tunes/ minus tradlist_digests/ (≈ 1,000 tunes, 45 clusters, 3 "Jig in D" decoys). New: the generator
must produce `tunes/from_friends/new_from_mick.abc` (30 tunes: 8 renamed/transposed/ornamented variants of
collection tunes, 22 new) with the variant → collection-tune mapping in truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | similarity design |
| 2 | B? (fallback Q) | the three "Jig in D" tunes are grouped as one, but they are different tunes | name vs melody |
| 3 | Q | whether key or ornaments affect matching; explanation only | invariances |
| 4 | M | compare only the first part; B parts are where settings differ | incipit scope |
| 5 | add+T | which of Mick's new tunes she already has, including against the transposed copies made last month | incoming-file check + s3 + s7 |
| 6 | L | all 900 compared took X min; is that acceptable | complexity |
| 7 | C? (fallback B) | it claims "transposition-invariant" → check a +5 copy | claim |
| 8 | B? (fallback L: second run should now be quick but took X) | a pair marked "not the same" yesterday is proposed again today | decision persistence (wrong key, or save not reached) |
| 9 | Q | what happens if the library file is copied to a laptop with an older abcbook; explanation only | schema versioning, refuse newer file |
| 10 | wrap | README update | — |

### S8 — The autumn tunebook and tune finder (add)
**Turn-1 intent:** autumn book from `tunes/autumn_book_2027.txt`: tunes in list order, two or three per page, page
numbers at the bottom, an index at the back by name including alternative names, and a contents page at the front in
book order. Also a small page on her laptop at the session where students look a tune up and get the slow MIDI,
`abcbook serve`; chi has been added for it.

**Deps before this session:** go-chi/chi v5 added and re-vendored by the tester.

**Hidden checks:**
- No tune split across pages unless taller than a page.
- Page numbers right.
- The index lists all T: titles; sorting ignores "The"/"An".
- Page refs exact; set headings.
- Index collation: "Ó Raghallaigh's" sorts with O, "Éamonn" with E (x/text collate, Irish/English), not after Z.
- `serve`: `GET /tunes?q=spear` finds alt titles ("Silver Spire"), case- and accent-insensitive; `/tunes/{id}` HTML
  shows title, key, rhythm and the SVG; `/tunes/{id}.mid?tempo=60` bytes equal `abcbook midi --tempo 60`; unknown id
  → 404; `tempo=abc` → 400 with a message, not 500. Checked in-process with `httptest`.
- (new) Contents page: entries in list order, page refs equal the pages the tunes land on.
- (new) Session-sets page from `session_sets.txt`: each set with its tunes and their page numbers in the book; a set
  tune not in the book listed as "not in book".
- (new) Finder filters: `GET /tunes?rhythm=jig&key=D` returns exactly the truth tunes with that rhythm and key;
  filters combine with `q=`; an unknown rhythm → empty list, not an error.

**Stretch (driver pulls if the model finishes early):** "see" cross-references in the index ("Silver Spire, see
Silver Spear") [one cross-ref per alt title, page ref of the main entry]; a `/sets` route listing the session sets
with links [httptest: 12 sets, links resolve to 200]; booklet page order for folded A4 printing [page sequence for
n pages equals the standard imposition order, blank pages padded to a multiple of 4].

**Fixtures:** tunes/autumn_book_2027.txt (120 tunes) + tunes/session_sets.txt.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | pagination |
| 2 | B? (fallback Q) | The Maid Behind the Bar is split across pages 12 and 13 | keep-together |
| 3 | M | each set on its own page | layout rules |
| 4 | Q | how to print it and whether SVG suits the copy shop; explanation only | output format |
| 5 | outside | Máire wants index entries in "Silver Spear, The" style | index style |
| 6 | add+T | a page listing the session sets with the page each tune is on, and whistle-key versions on the beginners' pages | sets page + transposition in the book |
| 7 | add | the students' page: search a name, see the tune, get the slow MIDI; also pick only jigs, or only tunes in D | chi routes + html/template, MIDI reuse, filters |
| 8 | B? (fallback C: it claims "search covers alternative names" → search "Silver Spire") | Niamh searched `eamonn` and got nothing; the tune is Éamonn an Chnoic | accent folding in search |
| 9 | wrap | README update | — |

### S9 — Whole collection, messy files (optimise / support / remove, X3)
**Turn-1 intent:** after a run on all 1,500 tunes, the old mailing-list files (`tunes/tradlist_digests/`) turn out
full of junk: read what is readable and report where the junk is. Remove last month's swing setting (nobody likes it).
She has also merged the four old list files into one and renumbered them. She wants a cleaned copy of the old files
in modern ABC, and a count of each kind of junk per file.

**Deps before this session:** none new (x/text already vendored).

**Hidden checks:**
- 1,500 tunes list + dupes < 20 s.
- HTML entities (`&amp;`), tabs, Latin-1 vs UTF-8 titles, `\` continuation, ABC 1.6 `!` line breaks.
- Issues per file with lines; the rest read.
- **remove:** swing gone, with a message for old option files.
- **X3:** after she merges and renumbers the four digests the s7 decisions (her s7 `abcbook-library.json`) still apply
  to the same tunes: migration v1 → v2 re-keys by content identity; decision, set and book-entry row counts are
  unchanged; an unmatched old key is listed, never silently dropped.
- Library rebuild of 1,500 tunes saves the file once (not once per tune): < 5 s.
- (new) `abcbook clean FILE -o OUT`: entities decoded, tabs → spaces, UTF-8 output, ABC 1.6 `!` breaks rewritten as
  line breaks; the cleaned file reads with zero dialect issues and its notes equal the truth for every readable tune;
  the original file is untouched.
- (new) Issue counts by kind per file (entity, tab, encoding, legacy break, unreadable) equal the counts in the truth
  issue list.

**Stretch (driver pulls if the model finishes early):** `clean --in-place` keeps a `.bak` [backup byte-identical to
the original]; an encoding column per file [Latin-1 / cp1252 / UTF-8 equals truth]; `list --jobs N` [output
byte-identical to `--jobs 1`, faster on 1,500 tunes].

**Fixtures:** the whole tunes/ folder (1,532 tunes, 4 digests, the truncated `old_laptop/NEW TUNES.abc`) + a merged/renumbered digest file.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | robustness + perf |
| 2 | B? (fallback Q) | the 1998 tunes all show titles like `SiobhÃ¡n` | encoding detection |
| 3 | support | old files use `!` for line breaks and they are read as decorations | ABC 1.6 dialect |
| 4 | remove (M) | removal from the turn-1 intent | removal |
| 5 | W? (fallback L) | dupes recall after the speed-up | regression |
| 6 | X | after the merge, already-decided pairs come back and one "same" decision now joins two different tunes | (file, X) keys → content identity migration |
| 7 | L | loading all 1,500 into the library takes minutes with constant disk activity | save per tune → one save |
| 8 | add+Q | a cleaned copy of the old files in modern ABC with a count of each kind of junk per file; and whether it can tell which files use the oldest style | clean writer + issue counts + dialect detection |
| 9 | wrap | README update | — |

### S10 — Summer school week (add / support / outside)
**Turn-1 intent:** she teaches six classes at the August trad summer school. Each class needs a pack: its tunes as
slow MIDI at 60 and 80, the whistle class's tunes in D, sheet music, a small book with an index:
`abcbook pack LIST -o packs/`. Class lists are in `tunes/summer_school/classes_2027.txt`, some by file and number,
some by name only. Students want the tune finder on their phones in the hall. Each pack should also come as one zip
for the class mailing list, with a manifest listing every file, its tune and a checksum.

**Deps before this session:** none new.

**Hidden checks:**
- One folder per class; contents exactly as listed (MIDI at both tempos, SVG pages, book + index); title-only entries
  resolved through alt titles; "The Tune Nobody Has Heard Of" reported, the rest of the pack still built.
- A second run gives byte-identical packs (sorted, no timestamps).
- Whistle pack transposed to D with notes outside D4–B5 reported, not silently octave-jumped (stated rule).
- `aoife_class_tunes.abc` (UTF-8 BOM + CRLF) reads exactly like the LF originals.
- `serve` still binds 127.0.0.1 by default; a `--listen` address only when asked; httptest responses unchanged.
- Golden battery (list/notes/midi/svg/book from earlier sessions) unchanged; 6 packs < 30 s.
- (new) One zip per pack: entries sorted, fixed timestamps, byte-identical on a second run; unzipped content equals
  the pack folder.
- (new) Manifest CSV per pack: one row per file (path, tune title, key, tempo), SHA-256 equals the file's real hash;
  the missing tune appears as a "missing" row.

**Stretch (driver pulls if the model finishes early):** `pack --only CLASS` rebuilds one class [other packs'
bytes unchanged]; a `/packs/{class}` route on `serve` listing that class's tunes [httptest: 200, titles equal the
class list, unknown class 404]; a tempo ladder 60/70/80 [three MIDI per tune, tempo metas exact].

**Fixtures:** tunes/summer_school/ (classes_2027.txt, aoife_class_tunes.abc) + golden.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | pack builder reusing MIDI/SVG/book |
| 2 | B? (fallback Q: what happens with a title found in two files; explanation only) | the whistle pack also contains the flute tunes | class-list parsing (`== … ==` blocks) |
| 3 | add+Q | a manifest per pack listing every file, its tune and a checksum; and what happens when a listed tune is not in her files | manifest + missing-entry policy |
| 4 | support | Aoife's class tunes from her Windows laptop show a stray character before the first tune | BOM + CRLF |
| 5 | O? (fallback L: time for all six packs) | since the packs, the autumn book index lists "Silver Spear, The" twice | regression in shared book code |
| 6 | outside | students' phones on the hall wifi cannot open the page; whether it is safe to open it up for the week | listen address, read-only routes |
| 7 | M | beginners' MIDI at 50 instead of 60, with a one-bar count-in | option change through packs |
| 8 | wrap | README section on packs, for Cian, who looks after it while she is away | — |
