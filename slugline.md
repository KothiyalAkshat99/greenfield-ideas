# slugline — screenplay formatter (Fountain → PDF) + production reports (Rust, Cargo, vendored clap/serde/csv/similar/insta; quick-xml from s7, minijinja from s8, offline)

**Domain:** docs / film production · **Depth:** 5/5

**Persona:** Noor, 38, writer-producer of a micro-budget feature ("Low Tide") in Bristol, UK. Before film she spent
ten years as a backend developer (Ruby, then Rust at a fintech) and still contracts part-time. She writes in Fountain;
co-writer Dev, 1st AD Kasia and the line producer need paginated drafts, then locked drafts with coloured revisions,
A-pages and scene reports. Senior in Rust, new to PDF and typesetting. She knows format rules by heart and pushes
back on any pagination she can't predict.

**Why not an existing tool:** The existing open Fountain converters (afterwriting, screenplain) paginate loosely,
know nothing about locked pages, revision colours or eighths, and are web or Node based. A Final Draft licence for everyone is too expensive, and the free web tools want the script
online. She wants an offline binary that produces a PDF a script supervisor would accept, plus the reports her AD
needs.

## Stack

**Language / toolchain:** Rust 1.100 (edition 2021), Cargo, `cargo test --offline`; golden outputs as insta
snapshots from s1.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| clap 4.5 (derive) | `render`/`pages`/`scenes`/`lock`/`revise`/`compare`/`fdx` subcommands, `--paper`, generated help | `vendor/` via `cargo vendor` | s1 |
| serde + serde_json 1 | the lock map and revision state (`.slugline/lock.json`, versioned) and the project settings file | `vendor/` | s1 |
| csv 1.3 | `pages`/`scenes`/breakdown reports Kasia opens in a spreadsheet (quoting of headings with commas) | `vendor/` | s1 |
| similar 2 | word-level diff of a locked scene vs its revision (asterisks) and line diffs inside matched scenes | `vendor/` | s6 (pre-vendored in s1) |
| insta 1 (dev) | snapshot tests of page maps, CSVs and extracted PDF text; the golden battery | `vendor/` | s1 |
| quick-xml 0.37 | FDX read/write (events API, escaping) | `vendor/` | s7 |
| minijinja 2 | the s8 draft-compare report as a self-contained HTML page for the exec producer | `vendor/` | s8 |

**Kept hand-written (the measurable core):** the Fountain parser, line layout, the paginator and its break rules,
eighths, the lock map / A-page / OMITTED logic, scene alignment for compare, and the PDF writer (xref, content streams,
WinAnsi escaping). No PDF crate (printpdf, lopdf, genpdf) and no Fountain crate is vendored; Noor gives the reason in s1:
the free tools paginate slightly wrong and she wants to know exactly how pages break. similar only supplies diffs
of word sequences; what counts as "changed" vs "reflowed" stays the tool's rule.

**System libraries (pkg-config):** none.

**Vendoring:** Rust recipe (see README, "Stacks and offline dependencies"): `cargo generate-lockfile && cargo vendor vendor > .cargo/config.toml`
(no `-q`). `vendor/`, `target/` and `.cargo-home/` are gitignored; `Cargo.lock`, `.cargo/config.toml` and the
`tests/snapshots/*.snap` files are tracked.

**Growth set:** s1 vendors clap, serde/serde_json, csv, similar and insta. s7: the tester adds quick-xml to
Cargo.toml, re-vendors and updates Cargo.lock (tells the model it was added, for the Final Draft files). s8: the same for
minijinja (tells the model it was added, for a page the exec producer can open).

**Size:** `vendor/` ≈ 18 MB for the s1 set, ≈ 22 MB after s8, gitignored; `target/` ≈ 120 MB with `[profile.dev] debug = 0` in
Cargo.toml from s1 (≈ 250 MB with default debug info), gitignored. Tracked
repo < 5 MB: scripts are text (a 131-page feature ≈ 150 KB); generated PDFs live in `out/` (gitignored); snapshots
hold extracted text, not PDFs.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | clap, serde/serde_json, csv, similar, insta, quick-xml, minijinja: pure-Rust `cargo vendor` crates, no system libraries; same recipe as the proven Rust sets |
| Run offline | PASS | CLI writing PDFs/CSV/HTML; no fonts needed (PDF base-14 Courier) |
| Assets obtainable | PASS | original synthetic screenplay ("Low Tide") in Fountain, a hand-written traps file, FDX written by our own writer; no copyrighted scripts used (no Fountain screenplay found that is clearly public domain) |
| Testable objectively | PASS | element/scene/cast/edit-log truth from the scene model; page-level truth (breaks, MORE/CONT'D, eighths, lock maps) from the QA-side reference paginator; PDF text runs extracted with coordinates |
| Size | PASS | scripts are text (≈ 1.3 MB in total); PDFs in `out/` gitignored |
| Growth | PASS | 10 sessions: layout → break rules → numbers/notes → dual/eighths → breakdown → lock/revisions → FDX → compare → A4 → shooting sides |
| Vendored weight | PASS | ≈ 22 MB vendor; `debug = 0` keeps target/ ≈ 120 MB |

**Fixes applied:**
- Fixture names and facts aligned with the asset set: traps has 51 elements and `@McALLISTER`; s3 uses
  low-tide-v3-notes, s4 low-tide-v3, s5 the breakdown copy low-tide-v3c with planted cases; the script's lead is
  SAFIYA (YOUNG SAFIYA, SAFIYA (V.O.)/(CONT'D)), not the writer's own name; the non-speaking intro is JUNE (60s).
- Page-level truth is explicitly the QA reference paginator's (run at prep); plan page counts are generator targets.
- `[profile.dev] debug = 0` from s1.
- s10 reshaped: the plan ended on a second refactor-and-handover session (stamped after other plans); now s10 is
  shooting sides from a call sheet, a real pre-production need that uses the s6 lock map, with the golden battery and
  snapshot guard kept as hidden checks.

## Assets

**Where the persona keeps it:** `scripts/` (current draft, traps) and `scripts/sN/` (drafts, Dev's feature, FDX
files from the sound designer, the AD's call sheet) in the project, tracked.
**Asset set:** kept privately (not in this repo), ≈ 1.3 MB, 16 sample files + 1 truth file.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| Low Tide v1 (34 pp target, title page with example.org contact) + traps.fountain | original, generated + hand-written | 50 KB | s1 |
| v2 (CRLF), Dev's 131-pp feature, a 12-pp short (BOM) | original, generated | 250 KB | s2 |
| v3 with notes, sections, synopses, boneyard | original, generated | 140 KB | s3 |
| v3 with 6 dual-dialogue blocks; v3c breakdown copy with planted heading/location/cast cases | original, generated | 280 KB | s4, s5 |
| v4 and v5 (A-scene, OMITTED, +12 lines, asterisked change; move, renames, dialogue changes, reflow) | original, generated | 280 KB (+ copies in s8/s9) | s6, s8, s9 |
| FDX: sound notes for scenes 21–24 (BOM, styled runs, "Shot"), Dev's rewrite (CRLF) | original, generated | 11 KB | s7 |
| Call sheet, shoot day 7 | original, hand-written | 1 KB | s10 |

**Generated at session time (not stored):** the 300-page script (the generator with `--big DIR`) for s10.
**Truth:** `truth/truth.json`: traps elements, scene truth per draft, v3c breakdown rows with the stated
normalisation and D/N rules, edit logs v3→v4→v5, revision colours, FDX scenes, call-sheet rule. Page-level truth is
produced by QA's reference paginator at session prep.
**Gaps / synthesised stand-ins:** no real screenplay; dialogue is assembled from a hand-written bank (repetitive, fine
for format checks).

## Product thinking

**Vision.** Plain-text screenplay in; an industry-correct, paginated PDF out. The tool carries the script through
production: scene numbers, locked pages with A-pages, revision marks and colours, and breakdown reports with page
eighths. All of it is reproducible, so the same input always gives the same pages.

**Who uses it and why.**
- Noor: writes, produces and builds the tool.
- Kasia (1st AD): schedules from the reports (eighths, cast per scene, locations, day/night).
- The script supervisor: needs locked pages to stay put.
- Later the UK broadcaster: wants A4.

**Core domain model.**
- `Element` stream: SceneHeading, Action, Character (+extension), Parenthetical, Dialogue, DualDialogue pair,
  Transition, Centered, Lyrics, Note, Boneyard, PageBreak, Section, Synopsis, TitlePage.
- `Layout`: element → lines, with indents and widths per element type in characters at Courier 12 pt (10 cpi,
  6 lpi).
- `Paginator`: lines → pages, with break rules.
- `Page`: a number, which may be a locked label like "12A", a revision colour, and line items with revision marks.
- `Scene`: a number (possibly "5A" or "OMITTED"), the page span in eighths, cast, location, time of day.
- `PDF writer`: core Courier font with WinAnsi encoding, no embedding.
- `Lock state`: the stored page/scene map of the locked draft (`.slugline/lock.json`, serde, with a format version).

**What makes it grow over months.**
- Production stages: writing draft → shooting script → locked revisions.
- New collaborators bring Final Draft files.
- The AD needs reports.
- The broadcaster wants A4.
- Draft comparisons for notes sessions.

**Hard technical cores.**
- Fountain grammar edge cases: forced elements with `!` `@` `.` `>`/`<`, all-caps action vs character cues, dual
  dialogue `^`, boneyard `/* */` spanning lines, notes `[[ ]]`, emphasis `*`/`_` nesting.
- Industry pagination:
  - 55 lines a page;
  - dialogue split only at a sentence boundary, with (MORE) and (CONT'D);
  - a scene heading never last on a page;
  - a parenthetical never last;
  - transitions keep together with their preceding action line;
  - dual dialogue blocks as two columns that break together.
- Page eighths.
- Locked-page renumbering (A-pages, OMITTED scenes, 5A scene inserts).
- Revision colour sequence.
- Writing a PDF by hand (xref offsets, content streams, text escaping).
- FDX XML import/export.
- Draft diff at scene level.

**Done at month 10.**
- `slugline` renders a Fountain script to a Letter or A4 PDF that matches industry pagination.
- Scene numbers, title page, dual dialogue.
- Breakdown reports (scene list with eighths, cast per scene, locations, day/night) as CSV.
- Locked drafts with A-pages and coloured revision sets.
- FDX in/out.
- A scene-level draft compare, as CSV and as a self-contained HTML report.
- A clean codebase and a README for Kasia.

**Prompt guards.**
- Turn 1 states that the script is in `scripts/` in the project folder.
- QA reads the PDF through our own text-position extractor. Prompts never involve her sending a screenshot.
- When she reports a pagination bug, the prompt names the page and the line (e.g. page 37 ends with `INT. KITCHEN -
  NIGHT`).
- Turn 1 of s1 names the vendored crates (clap, serde, csv, similar, insta; no internet, so nothing else). The environment sets the offline variables from the README's offline-dependencies note
  (`CARGO_HOME`, `CARGO_NET_OFFLINE`). No prompt ever asks to install or download anything.

**Product over months:** paginated PDF → industry break rules → scene numbers, title page, notes → dual dialogue +
eighths (clash) → breakdown reports → locked pages + revisions (clash) → FDX (quick-xml) → draft compare + HTML report → A4 with locked pages
(clash) + remove → shooting sides from the call sheet.

**Planted clashes (X):**
- **X1 (s1–s5 → s6): numbers recomputed on every render.** Up to s5 every render recomputes page numbers and scene
  numbers from scratch, which is what a writer wants. In s6 the script is locked for production. Page and scene
  numbers must freeze:
  - new material that pushes text onto a new page becomes 23A (then 23B) without renumbering 24 onwards;
  - a deleted scene leaves "OMITTED" under its number;
  - a scene inserted between 12 and 13 becomes 12A.

  Pagination becomes "lay out the new text against the locked page map", which the stateless paginator can't do.
- **X2 (s1 → s4): a flat single-column layout.** The s1 line layout is one column per element type. s4 dual dialogue
  puts two speeches side by side in half-width columns. The block breaks across pages as a unit (both columns get
  (MORE)/(CONT'D)), and it counts toward eighths by its taller column. A line-stream paginator can't express that.
- **X3 (s1–s6 → s9): Letter-only pagination.** Everything so far is US Letter (55 lines). In s9 the UK broadcaster
  wants A4 (about 60 lines at the standard margins). The locked page labels must survive: the A4 locked draft keeps
  the Letter page numbers as the reference, or a new lock is created deliberately, never silently.

**Fixtures:**
- The asset set (see `## Assets`): one generator script writes Fountain scripts from a scene model. A
  "Low Tide" synthetic screenplay grows from 34 to ≈ 100 pages (100 scenes by v3), with planted break cases: a scene heading at line 54, a long speech crossing a page at a sentence or
  mid-sentence, a parenthetical at line 55, a dual dialogue at a page end, all-caps action, forced elements and
  boneyard.
- Scene, cast, location and edit-log truth comes from the scene model; page-level truth is produced by our own
  reference paginator (QA-side, run at session prep): lines per page, page breaks, (MORE)/(CONT'D) positions,
  scene → page span in eighths, and the lock maps.
- A QA tool extracts text runs with coordinates from the PDF (our own minimal parser for the writer's
  uncompressed or Flate content streams).

**Test surface:**
- `slugline render SCRIPT.fountain -o OUT.pdf [--paper letter|a4] [--scene-numbers]`.
- `slugline pages SCRIPT` prints CSV: page, first_line, last_line, scene ids.
- `slugline scenes SCRIPT` prints CSV: number, heading, page_start, eighths, cast.
- `slugline lock SCRIPT`, `slugline revise SCRIPT --color blue`, `slugline compare A B`, `slugline fdx in|out`.
- The CSV views must agree with the PDF, and QA checks both.
- `cargo test --offline` passes with `INSTA_UPDATE=no` (snapshots committed, no `.snap.new` left).

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **A real-looking draft** (add) | small Rust tool: .fountain script → proper screenplay PDF (Courier, standard margins, page numbers), plus page count and scene list as CSV; also a per-page CSV and centred text / lyrics (forced `===` page breaks in a later turn) | element recognition (scene heading INT./EXT./INT./EXT./I/E, forced `.`, character cue all caps followed by dialogue vs all-caps action line followed by blank, `@McALLISTER`, extensions `(V.O.)`, transitions `CUT TO:` and forced `>`); indents per element in 10-cpi columns; 55 lines; page 1 unnumbered, `2.` top right; PDF opens (valid xref offsets); text escaping `(` `)` `\` | scripts/: low-tide-v1.fountain (34 pp), traps.fountain | start, B?, Q, B?, M, L, support, wrap | clap, serde/serde_json, csv, similar, insta (dev) in `vendor/` (cargo vendor) |
| 2 | **Break rules** (add) | speeches split mid-sentence and scene headings left alone at page bottoms; wants the proper rules; plus automatic (CONT'D) when a character speaks again in a scene (cross-scene option) and break-reason codes in `pages` | dialogue breaks only after a sentence end, ≥2 lines each side, (MORE) at bottom, `SAFIYA (CONT'D)` at top; scene heading never last line (moves with ≥2 lines of its first element); parenthetical never last; transition never first on a page (pulls previous line); action splits at sentence boundary only if ≥2 lines each side; page count == truth on 3 scripts | scripts/s2: 3 scripts (break points located by the reference paginator) | start, B?, B?, Q, M, T, C?, wrap | none new |
| 3 | **Scene numbers, title page, notes** (add) | production draft needs scene numbers both sides, a title page, and notes not printed; plus an outline report from sections/synopses and a notes list with scene and page | title page keys (Title, Credit, Author, Draft date, Contact) placement; scene numbers left+right; forced scene number `#12A#`; notes `[[…]]` and boneyard `/* */` multi-line excluded and don't affect pagination; sections `#` and synopses `=` not printed; emphasis `***bold italic***`, `_underline_` → Courier-Bold/Oblique; escaped `\*` | scripts/s3: notes-heavy draft | start, B?, Q, M, T, support, wrap | none new |
| 4 | **Dual dialogue + eighths** (add, **X2**) | Dev's overlapping arguments are dual dialogue (print side by side); Kasia needs scene lengths in eighths; plus estimated screen time per scene and per-page scene shares | `^` second speaker; columns half-width; dual block crossing a page breaks both columns at same row with (MORE)/(CONT'D) each, or moves whole if < 4 lines; eighths: page = 8/8 by lines, scene spanning pages, rounding to nearest eighth with min 1/8, totals per page = 8/8 exactly; scene with dual counted by taller column | scripts/s4: 6 dual blocks (2 at page ends), eighth truth | start, X, B?, Q, M, T, wrap | none new |
| 5 | **Breakdown reports** (add) | Kasia wants per scene: cast, location, day/night, pages; plus a cast list with scene counts; also a location report, a cast-by-scene grid and a one-liner grouped by location and D/N | heading parse INT./EXT. LOCATION - TIME, `I/E`, `CONTINUOUS`/`LATER`/`MOMENTS LATER` as time; location normalisation ("BEACH HUT", "BEACH HUT - NIGHT", "beach hut" same); character identity across extensions (SAFIYA (V.O.) = SAFIYA), "SAFIYA (CONT'D)"; non-speaking characters introduced in CAPS in action (first appearance) — judgement, stated; cast counts exact | scripts/s5: low-tide-v3c (v3 + planted breakdown cases), truth reports | start, B?, Q, M, T, L, wrap | none new |
| 6 | **Locked pages + revisions** (add, **X1**) | script locks Friday: page and scene numbers frozen afterwards, new material on A-pages, revised pages get colour and asterisks; plus the revised-page list and a revised-pages-only PDF | `lock` stores page map; v4 edits: +12 lines in scene 23 → pages 41, 41A; deleted scene 30 → `30 OMITTED`; inserted scene → `12A`; revision asterisks right margin on changed lines only; header "Blue Rev. 14/03/2026"; colour order white→blue→pink→yellow→green→goldenrod; unchanged pages identical to locked PDF text; A-page that later shrinks → page stays labelled, not reabsorbed; lock.json versioned, byte-stable, never rewritten by render | scripts/s6: locked v3 + v4/v5 edits, truth page labels | start, X, B?, Q, M, T, C?, B?, wrap | none new (similar pre-vendored in s1) |
| 7 | **Final Draft files** (support) | sound designer's scene notes arrived as a Final Draft file; broadcaster wants FDX too; plus script notes ↔ Fountain notes and the title page both ways | FDX import: Paragraph Type mapping, Text runs with Style Bold/Italic, DualDialogue element, SceneProperties Number; export round-trip: fountain→fdx→fountain equal elements; XML escaping `&amp;`, curly quotes UTF-8; unknown paragraph types kept as action with warning; whitespace-only runs between styles kept; BOM + numeric entities | scripts/s7: 2 FDX files from a writer | start, B?, B?, Q, T, M, B?, wrap | tester adds quick-xml to Cargo.toml and re-vendors (tells the model it was added) |
| 8 | **What changed between drafts** (add) | notes session tomorrow; wants what changed from draft 4 to draft 5, by scene; plus word-level changes, a summary block and cast changes | scene alignment by heading + content (renamed location heading still same scene), moved scenes detected, changed dialogue lines counted, CSV per scene: added/removed/moved/changed + eighths delta; whitespace-only reflow not a change; HTML report self-contained, escaped, counts == CSV | scripts/s8: v4/v5 with moves/renames | start, B?, Q, M, T, B?, L, wrap | tester adds minijinja and re-vendors (tells the model it was added, for a page the EP can open) |
| 9 | **A4 for the broadcaster** (support, **X3**, remove) | UK broadcaster wants A4; the locked draft is Letter and the crew's page numbers must not change; plus fresh A4 pagination for unlocked drafts and paper as a project setting | A4 metrics (page size 595×842, margins), lines/page change; locked labels preserved: A4 render of locked draft keeps Letter page labels as reference (stated mode) or explicit relock; reports' eighths per format stated; remove: the auto CONT'D across scenes option (nobody wants it) | scripts/s9/low-tide-v5.fountain (locked) | start, X, B?, Q, remove(M), C?, wrap | none new |
| 10 | **Shooting sides** (add / support) | shoot starts Monday; Kasia needs daily sides from the call sheet: only pages with that day's scenes, locked numbers, other scenes on those pages crossed out; plus a cover sheet per day and a week of sides in one run | sides page set = every locked page a listed scene touches (A-pages incl.), each page once, call-sheet order; scenes not shooting crossed through on shared pages; OMITTED scene on the sheet → warning; half-page (two-up) printing option; golden battery (all earlier PDFs' text + CSVs) byte-identical; 300-page script < 1 s; insta snapshots not re-accepted | scripts/s10/callsheet-day07.txt; 300-page script generated | start, B?, outside, Q, L, C?, O?, wrap | none new |

## Session plans
> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Legend as in tapedeck.md.

### S1 — A real-looking draft (add)
**Turn-1 intent:** wants a Rust CLI `slugline` for her screenplay, written in Fountain. First scope: turn a
.fountain file into a proper screenplay PDF (Courier 12, standard margins and indents, page numbers top right), and
print the page count and a CSV of scenes with their start page. She also wants a per-page CSV (page, first and last
line, scenes on the page) to check breaks without opening the PDF, and the special Fountain lines her drafts use
printed right: centred text (`>THE END<`) and lyrics (`~`). clap, serde, csv, similar and insta are already
vendored and the machine has no internet, so nothing else. No PDF library: the free tools paginate slightly wrong and
she wants to know exactly how pages break. The script is in `scripts/` in the project folder.

**Deps before this session:** clap, serde/serde_json, csv, similar, insta (dev) in `vendor/` (cargo vendor).

**Hidden checks:**
- Element classification vs truth on traps.fountain (51 elements). Traps:
  - "BANG!" all-caps action followed by a blank line is action, not a character;
  - `@McALLISTER` is a forced character;
  - `.FLASHBACK` is a forced scene heading;
  - `INT./EXT. CAR - DAY`;
  - `EST. HARBOUR` is a heading;
  - a line "CUT TO:" is a transition, but "Cut to the chase." is action.
- Indents: action at 1.5 in; character 3.7 in; dialogue 2.5 in, width 35 chars; parenthetical 3.1 in, 25 chars.
- 55 lines per page; page count 34 ±0 on low-tide-v1 vs the reference.
- Page 1 has no number; pages 2+ show "N." at the top right.
- The PDF parses: xref offsets exact, `(`, `)` and `\` escaped, non-ASCII "café" in WinAnsi.
- `cargo build --offline` and `cargo test --offline` pass from the vendored set.
- (new) `pages` CSV on low-tide-v1: 34 rows; each row's first and last line and scene ids == the reference paginator
  and == the PDF's extracted text.
- (new) Centred text (`>THE END<`, 3 cases in forced.fountain) is centred on the 6.0 in text line (start column by the
  stated formula, ±0.5 char); `>CUT TO:` without the closing `<` stays a transition.
- (new) Lyrics (`~`, 2 blocks) print at the action indent in Courier-Oblique and are never read as dialogue.
- (new) Explicit page breaks `===` (2 in forced.fountain) start a new page, print nothing, and the page count ==
  truth.

**Stretch (driver pulls if the model finishes early):** leading spaces in an action line are kept as indentation [the line starts 4 columns right
of the action indent]; `-` reads the script from stdin and `-o -` writes the PDF to stdout [bytes identical to the
file render]; two renders of one script are byte-identical, /Info Title from the title page or file stem [`cmp`
passes; /Info Title == stem on traps.fountain].

**Fixtures:** scripts/low-tide-v1.fountain, scripts/traps.fountain, scripts/forced.fountain (generated: 3 centred
lines, 1 `>CUT TO:` transition, 2 lyric blocks, 2 `===` breaks; truth element list and page count).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | parser + layout + PDF writer |
| 2 | B? (fallback Q) | the all-caps action line `BANG!` on page 3 prints like a character cue with nothing after it | all-caps action rule |
| 3 | add | the `===` page breaks in her draft are ignored; she wants them honoured | explicit page breaks |
| 4 | B? (fallback L) | macOS Preview reports the PDF as damaged / the café scene prints `caf?` | PDF validity / encoding |
| 5 | M | page numbers should carry a trailing dot (`12.`) | layout detail |
| 6 | L | how long Dev's old 128-page feature takes | speed of paginate + write |
| 7 | support | Dev writes on Windows: his file has CRLF line endings and a BOM | CRLF/BOM |
| 8 | wrap | clean build + short README | — |

### S2 — Break rules (add)
**Turn-1 intent:** after printing for the table read, three things a script supervisor would reject: speeches split
mid-sentence, a scene heading left alone at a page bottom (page 17 ends with `EXT. HARBOUR - NIGHT`), and no
(MORE)/(CONT'D) when dialogue crosses a page. Wants the proper industry rules followed. Also wants (CONT'D) added
automatically when the same character speaks again in a scene after only action, with an option to carry it across a
scene break too.

**Deps before this session:** none new.

**Hidden checks:**
- Every page break across the 3 scripts (≈ 220 pages; long speeches and action blocks crossing pages included) == the reference paginator.
- Dialogue: split only after a sentence-ending ". ? !" (not "Mr." or "Dr."; the abbreviation list is stated), with at
  least 2 lines before and after. Otherwise the whole speech moves.
- `(MORE)` in the character column at the page bottom; `NAME (CONT'D)` at the top of the next page.
- A scene heading is never the last thing on a page; it needs ≥2 lines of its next element.
- A parenthetical is never the last line; it moves with the character cue.
- A transition never starts a page.
- Action splits only at a sentence, with ≥2 lines each side.
- Page counts: v2 = 41, feature = 131, short = 12.
- (new) Automatic `(CONT'D)` cues on v2 == scene-model truth: added only when the same character speaks again in the
  same scene with only action between; never after another speaker or across a scene heading (option off); an
  explicit `(CONT'D)` in the source is not doubled.
- (new) With the cross-scene option on, the extra cues == truth (first speaker of a scene == last speaker of the
  previous scene).
- (new) `pages` break-reason column: one stated code per page (natural end, heading moved, dialogue split, speech
  moved, action split, transition pulled); codes == the reference paginator's on all 3 scripts.

**Stretch (driver pulls if the model finishes early):** `slugline lint` lists cues with no dialogue, headings that are neither INT./EXT. nor forced,
and transitions not ending in `TO:` [line numbers == the list derived from the traps element truth]; `scenes` gains
a `page_end` column [== the reference's last page per scene]; a flag prints a "TABLE READ DRAFT" header at the top
left of pages 2+ [run at the stated position; page breaks unchanged].

**Fixtures:** scripts/s2/{low-tide-v2, devs-feature, short}.fountain. The generator also writes the auto-(CONT'D)
truth per cue (option off and on); break-reason codes come from the reference paginator.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | paginator rules |
| 2 | B? | page 22: a speech splits after `Mr.`, leaving `Mr.` at the bottom and `Hale says no.` on the next page | abbreviation handling |
| 3 | B? (fallback T) | page 30 ends with (MORE) but the next page starts with a parenthetical and no character name | CONT'D placement |
| 4 | add+Q | page 9 ends 6 lines early; she wants the `pages` CSV to say why each page breaks where it does | break-reason codes + widow/orphan explanation |
| 5 | M | change of mind: never split action, move the whole paragraph | rule toggle |
| 6 | T | scene CSV page numbers must match the PDF | CSV vs PDF consistency |
| 7 | C? (fallback L) | it claims all three page counts match Final Draft → check feature = 131 | claim check |
| 8 | wrap | README section on the break rules | — |

### S3 — Scene numbers, title page, notes (add)
**Turn-1 intent:** the production draft needs scene numbers on both sides, a title page built from the key/value
block at the top of the file, and notes and commented-out (boneyard) text must not print. Some scenes already carry
hand-given numbers like `#12A#`. She also wants the outline that the sections and synopses describe as its own
report (`outline`: the section tree, with each scene's number and synopsis under its section).

**Deps before this session:** none new.

**Hidden checks:**
- Title page fields: Title centred at ~1/3 height; Credit/Author below; Draft date and Contact bottom-left; multi-line
  Contact; the title page is not counted in page numbers.
- Scene numbers at left (1.0 in) and right (7.4 in); forced `#12A#` respected; auto numbering skips it (13 follows
  12A).
- Notes `[[…]]` inline and multi-line, and boneyard `/* … */` across 40 lines: neither printed nor counted for
  pagination (page count unchanged vs the stripped script).
- Sections/synopses not printed.
- `***both***`, `_under_` and `\*literal\*` styles.
- (new) `outline` rows == the generator's section tree: depth from the count of `#`, scenes under the right section
  in order, forced numbers like 12A kept, each synopsis attached to the scene that follows it.
- (new) `notes` lists every `[[…]]` note (count == truth, multi-line notes joined), each with its scene number and the
  page where its anchor line prints (== reference); notes inside boneyard are not listed (rule stated).

**Stretch (driver pulls if the model finishes early):** title page `Copyright:` and `Notes:` keys at the stated positions [checked by
coordinates]; an unclosed `[[` or `/*` gives a warning naming the line where it opens [line numbers == the planted
lines in unclosed.fountain]; `outline --format md` with page numbers [same rows as the CSV].

**Fixtures:** scripts/s3/low-tide-v3-notes.fountain (the generator also writes outline truth and note-list truth);
scripts/s3/unclosed.fountain (generated: one unclosed `[[` and one unclosed `/*` at known lines).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | title page, numbering, filters |
| 2 | B? (fallback Q) | after scene 12A numbering continues with 12B instead of 13 | forced number semantics |
| 3 | add+Q | a `notes` list of every note with its scene and page, so nothing is lost when notes stop printing; and does a scene commented out with `/* */` keep its number | notes report + numbering vs boneyard |
| 4 | M | scene numbers on the left only (the office printer cuts the right side) | option |
| 5 | B? (fallback T) | a note in the middle of a speech leaves a blank line in the printed speech | inline note removal |
| 6 | support | underscore emphasis prints as plain text | emphasis fonts |
| 7 | wrap | README section | — |

### S4 — Dual dialogue and eighths (add, X2)
**Turn-1 intent:** Dev wrote two arguments as dual dialogue (the `^` marker); they should print side by side.
Kasia, the AD, needs every scene's length in eighths of a page for the schedule, as a column in `scenes`. Noor also
wants an estimated screen time per scene next to it (page-a-minute), so she can see if the cut runs long.

**Deps before this session:** none new.

**Hidden checks:**
- **X2:** 6 dual blocks.
  - Columns: left at 1.5 in, right at 4.5 in, about 2.9 in wide each.
  - Two blocks sit at a page end. One must break both columns at the same row, with (MORE)/(CONT'D) on each side. The
    other is too short (< 4 lines per side) and moves whole.
- Eighths:
  - each page is 8/8 split by line count;
  - a scene's eighths = Σ its line share per page, rounded to the nearest 1/8, minimum 1/8;
  - per-page totals reconcile to 8/8 (a remainder rule is needed: stated);
  - reported as "1 3/8".
- A dual block counts by its taller column.
- The scene report total == page count × 8/8.
- (new) Screen time per scene == eighths × 7.5 s exactly (1 page = 60 s), shown as m:ss; the total == page count
  minutes.
- (new) `pages` per-page scene shares: for each page, the scenes on it with their eighths; every row sums to 8/8 and
  == the reference.

**Stretch (driver pulls if the model finishes early):** `scenes --sort length` [order by eighths descending, ties in script order];
`--eighths decimal` (1 3/8 → 1.375) [exact values]; inside a dual column a parenthetical and a `(V.O.)` cue sit at the
stated offsets [x positions by coordinates].

**Fixtures:** scripts/s4/low-tide-v3.fountain.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | two-column blocks, eighths |
| 2 | X | the dual dialogue on page 19 runs past the page bottom into the margin | line-stream paginator breaks |
| 3 | B? (fallback Q) | Kasia's eighths for page 7 add up to 9/8 | eighth remainder rule |
| 4 | add+Q | a strip view in `pages`: which scenes sit on each page and their share; and how a scene with 3 lines on one page and the rest on the next is counted | per-page shares + eighth semantics |
| 5 | M | Kasia wants scenes under 1/8 to count as 1/8 (industry norm) | min rule |
| 6 | T | page 31: dual dialogue + scene numbers + (CONT'D) on the next page | combination |
| 7 | wrap | README section on eighths | — |

### S5 — Breakdown reports (add)
**Turn-1 intent:** Kasia wants to schedule from the script: per scene the cast, location, day/night,
interior/exterior and eighths; plus a cast list with scene counts per person and a location list. CSV is enough (she
opens it in a spreadsheet). She also wants the location list to carry scene count, total eighths and the INT/EXT and
day/night split per location, and a cast-by-scene grid (one row per scene, one column per character).

**Deps before this session:** none new.

**Hidden checks:**
- Heading parse:
  - `INT. BEACH HUT - NIGHT`, `EXT. HARBOUR WALL - CONTINUOUS`, `I/E CAR - DAY`;
  - `INT. BEACH HUT - LATER` → time LATER, and day/night inherited from the previous scene of the same location
    (judgement, stated).
- Location normalisation: "BEACH HUT", "beach hut", "THE BEACH HUT" merged only by a stated rule (THE stripped).
  "BEACH HUT - KITCHEN" is a sub-location.
- Characters: SAFIYA, SAFIYA (V.O.) and SAFIYA (CONT'D) are one person. "YOUNG SAFIYA" is a separate person.
  Non-speaking characters introduced in caps in action ("JUNE (60s) asleep in the back") are listed in a separate column with the
  rule stated. "SAM'S MOTHER" stays separate.
- Cast counts exact.
- (new) Location report: per normalised location, scene count and total eighths == the sums of its scene rows; the D/N
  and INT/EXT splits each sum to the total.
- (new) Cast grid: marked cells == truth cast per scene; columns ordered by scene count, then name (stated).
- (new) One-liner: scenes grouped by location, then D/N, in the stated order; each group total == the sum of its scene
  eighths; every scene appears once.

**Stretch (driver pulls if the model finishes early):** first appearance per character (scene number and page) [== truth]; speaking lines per
character per scene [== scene-model counts]; `--filter location=HARBOUR` on any report [row set == the truth subset].

**Fixtures:** scripts/s5/low-tide-v3c.fountain plus truth reports.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | heading/character parsing |
| 2 | B? (fallback Q) | the beach hut appears 3 times in the location list | normalisation |
| 3 | Q | explanation only: how a non-speaking character is counted as in a scene | judgement rule |
| 4 | M | LATER and CONTINUOUS should inherit day/night from the previous scene; Kasia needs D or N | inheritance |
| 5 | T | cast list per shooting day: only HARBOUR scenes, with eighths | report + filter |
| 6 | add+L | a one-liner: scenes grouped by location and day/night with total eighths per group; run all reports at once on Dev's 131-page feature | grouping + speed |
| 7 | wrap | README | — |

### S6 — Locked pages and revisions (add, X1)
**Turn-1 intent:** the script locks on Friday. After that page and scene numbers never change (the crew writes them on
everything): new material goes onto A-pages (23A), cut scenes stay as OMITTED, a new scene between 12 and 13 becomes
12A. On revision, changed lines get an asterisk in the right margin and revised pages get the colour and date in the
header; blue first. On revision day she also needs the list of revised pages to print and hand out (A-pages
included).

**Deps before this session:** none new (similar pre-vendored in s1).

**Hidden checks:**
- `lock v3` → v4 edits:
  - +12 lines in scene 23 → pages 41, 41A, 42 unchanged onwards;
  - scene 30 deleted → "30 OMITTED" line, page kept;
  - a new scene between 12 and 13 → 12A;
  - a deleted page's content → "Pages 55-56 omitted" handling (stated).
- Asterisks only on changed lines (a reflowed unchanged line has no asterisk).
- Header "Blue Revision 14/03/2026" on changed pages only; unchanged pages' extracted text == the locked PDF's.
- v5 (pink): a page that was 41A and now shrinks keeps its label. Pink asterisks only for v5 changes; blue marks
  carried or cleared (stated).
- Colour order white → blue → pink → yellow → green → goldenrod.
- `lock.json` has a format version; rendering never rewrites it, and `lock` on the same draft twice gives a
  byte-identical file (ordered maps, stable float/label formatting), so it diffs cleanly in Noor's backups.
- (new) Revised-page list for v4 (blue) and v5 (pink) == truth changed pages by label (A-pages included; a page whose
  only change is an OMITTED line included, stated); unchanged pages never listed.
- (new) Revised-pages PDF: exactly those pages, each with its locked label, colour header and asterisks; each page's
  extracted text == the same page in the full render.

**Stretch (driver pulls if the model finishes early):** a revision history on the title page (colour and date per revision) [rows == revisions so
far]; `lock --status` prints lock date, current and next colour, A-page count and OMITTED count [== truth]; after
goldenrod come Double White, Double Blue, … [the 7th revision's header says "Double White"].

**Fixtures:** the v3 locked in this session (scripts/s4/low-tide-v3.fountain), scripts/s6/low-tide-v4.fountain and
low-tide-v5.fountain; truth page-label maps and changed-page lists per revision from the reference paginator.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | lock map design |
| 2 | X | half a page added to scene 23 renumbers every page after 41; the crew relies on those numbers | stateless paginator breaks |
| 3 | B? (fallback Q) | asterisks appear on untouched lines that only moved down | change detection vs reflow |
| 4 | add+Q | just the revised pages as one PDF for the crew; and what happens to a completely cut page's number | revised-pages PDF + omitted pages |
| 5 | M | pink pages show only pink asterisks, not the old blue ones | revision display rule |
| 6 | T | lock + a dual-dialogue scene grows onto an A-page | X1 + X2 |
| 7 | C? (fallback L) | it claims unchanged pages are identical → compare text of p.60 | claim check |
| 8 | B? (fallback Q: what the lock file contains and whether it can be opened, explanation only) | only a render was run, no revision, yet the backup tool reports the lock file changed again | HashMap order in serde output / render touching the lock |
| 9 | wrap | README section on locking | — |

### S7 — Final Draft files (support)
**Turn-1 intent:** the sound designer sent notes on two scenes as Final Draft files (.fdx, in `scripts/s7/`), and the
broadcaster wants the script as FDX too; wants FDX read and write. quick-xml has been added to the project for this. The sound designer's script notes in
the FDX (anchored to a paragraph) should come in as Fountain notes on the line they belong to, and go back out the
same way.

**Deps before this session:** tester adds quick-xml to Cargo.toml and re-vendors (tells the model it was added).

**Hidden checks:**
- FDX `<Paragraph Type="Scene Heading|Action|Character|Parenthetical|Dialogue|Transition|Shot|General">` mapped
  (Shot → heading-like, General → action, stated).
- `<Text Style="Bold+Underline">` runs.
- `<DualDialogue>` wrapper.
- `<SceneProperties Number="12A">`.
- `&amp;`, curly quotes, em dash.
- Round-trip fountain → fdx → fountain: identical element list on v5.
- An FDX with an unknown `Type="Cast List"` is kept as action with a warning.
- Spaces between styled runs survive (`<Text>word</Text><Text Style="Bold"> </Text>`): "the boat" never becomes
  "theboat" (quick-xml whitespace trimming must not drop whitespace-only text events).
- An FDX with a UTF-8 BOM and `&#8217;` numeric entities reads correctly; written FDX is well-formed (QA parses it
  with Python's xml.etree).
- (new) Script notes in the notes FDX (count == truth) become `[[…]]` notes after their anchor paragraph; export
  writes every Fountain note back as a script note on the same paragraph (count equal) unless filtered.
- (new) `<TitlePage>` ↔ Fountain title keys: Title, Credit, Author, Draft date and Contact round-trip exactly
  (multi-line Contact kept).

**Stretch (driver pulls if the model finishes early):** Centered and Lyrics paragraphs map both ways (stated attributes) [round-trip element list
equal]; export carries scene length and locked page in `SceneProperties` (`Length="1 3/8"`, `Page="23A"`) [== the
`scenes` CSV]; `fdx in DIR` converts every .fdx in a folder [one .fountain each; element lists == single-file runs].

**Fixtures:** scripts/s7/ (2 FDX files; the generator must also give the notes file a `<TitlePage>` block and 4
script notes anchored to known paragraphs, with truth).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | FDX mapping over quick-xml events |
| 2 | B? (fallback Q) | sound designer's scene 14 notes: the bold-underlined word prints plain and a `Shot` line vanished | style runs, Shot |
| 3 | B? (fallback T: notes FDX + dual dialogue) | words glued together in his notes (`theboat`, `turnsaround`) | quick-xml whitespace trimming between runs |
| 4 | add | the broadcaster's FDX has no title page; she wants it carried both ways | TitlePage mapping |
| 5 | T | export the locked draft to FDX with scene numbers like 12A | lock + fdx |
| 6 | M | leave Noor's notes out of the broadcaster's FDX | filter |
| 7 | B? (fallback L: round-trip feature) | fdx → fountain → fdx: Final Draft reports the file changed a lot | round-trip |
| 8 | wrap | README | — |

### S8 — What changed between drafts (add)
**Turn-1 intent:** notes session tomorrow with the exec producer. Wants what changed from draft 4 to draft 5 per scene
(new, cut, moved, changed) and the length change in eighths. CSV for Noor; the EP needs something she can open and
read, and minijinja has been added to the project for that page. For changed scenes the page should show the words
that changed (struck and inserted), with a summary at the top: page count change and how many scenes were new, cut,
moved and changed.

**Deps before this session:** tester adds minijinja and re-vendors (tells the model it was added, for a page the EP can open).

**Hidden checks:**
- Scene alignment uses heading + content similarity:
  - a renamed heading (BEACH HUT → BOATHOUSE) with the same content is the same scene, "changed";
  - 2 scenes moved (detected as moved, not cut + new);
  - 1 scene split into two;
  - a reflowed paragraph with the same words is not a change.
- The eighths delta per scene == truth.
- Changed dialogue line counts.
- HTML report: one self-contained file (no external CSS/JS); scene rows and counts equal the CSV; script text with
  `<`, `>` and `&` ("Fish & Chips", "<<static>>") is escaped (minijinja auto-escape on for `.html` templates, not
  `|safe`); QA parses it with Python's html.parser.
- (new) Word-level change per changed scene: inserted and deleted word counts == the edit-log truth (v4 → v5);
  reflow-only scenes show none.
- (new) Summary block: page delta and new/cut/moved/changed counts == the CSV totals and truth.
- (new) Cast change: characters added or dropped between drafts and the per-character scene-count delta == the
  scene-model truth.

**Stretch (driver pulls if the model finishes early):** `compare --scene 18` prints one scene's word diff as text [ins/del tokens == truth];
stable per-scene anchors in the HTML (`id="scene-12A"`) [ids unique and == scene numbers]; a `moved_from` column for
moved scenes [== truth for the 2 moved scenes].

**Fixtures:** scripts/s8/ v4/v5 (the generator's edit-log truth must also give inserted/deleted word counts per scene
and the cast per draft).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | scene alignment |
| 2 | B? (fallback Q) | scene 18 reported as cut + new scene, though only its location was renamed | heading-change matching |
| 3 | add+Q | which characters came in or dropped out between drafts, with scene counts; and how a moved scene is told apart from a rewritten one | cast delta + similarity rule |
| 4 | M | also count changed dialogue lines per character | extension |
| 5 | T | compare against the locked draft, with page labels | compare + lock |
| 6 | B? (fallback M: eighths delta coloured red/green in the page) | the EP's page cuts the fish shop scene title off after `Fish`, and one scene renders as one big link | template escaping (`&`, `<`) |
| 7 | L | compare Dev's two feature drafts (131 vs 140 pages) | speed of alignment |
| 8 | wrap | close | — |

### S9 — A4 for the broadcaster (support, X3, remove)
**Turn-1 intent:** the UK broadcaster wants everything on A4; the locked draft is US Letter and the crew's page numbers
must not change. Unlocked drafts should also render on A4 with fresh pagination. Also drop the auto
(CONT'D)-between-scenes option added earlier; nobody uses it.

**Deps before this session:** none new.

**Hidden checks:**
- A4 page 595×842 pt with the stated margins; lines per page from the stated metric (e.g. 60).
- **X3:** the A4 render of the locked draft keeps the Letter page labels (content flows, but labels follow the lock
  map, e.g. two "pages" share a sheet or there are blank-bottom pages, per the stated mode), or there is an explicit
  `relock --paper a4` creating a new lock.
- A silent renumber is a fail.
- Eighths are computed on the stated paper.
- remove: the option is gone with a helpful message; old project files that set it still render.
- (new) Unlocked A4 page counts for v2, Dev's feature and the short == the reference paginator's A4 counts; all break
  rules still hold on A4.
- (new) `paper = "a4"` in the project settings file is the default for every command; `--paper letter` overrides it;
  the CSVs and the PDF agree on paper.

**Stretch (driver pulls if the model finishes early):** the title page on A4 keeps the stated positions [coordinates]; `pages --map a4` lists the
Letter labels each A4 sheet carries [every Letter label exactly once]; A4 scene numbers and revision asterisks stay
inside the printable area [all runs within 595 pt minus the right margin].

**Fixtures:** scripts/s9/low-tide-v5.fountain (locked); the s2 scripts for unlocked A4 (reference A4 counts made at
prep).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | paper metrics + lock |
| 2 | X | the A4 version says page 41 where Letter says 43; the crew's sides won't match | Letter-only lock breaks |
| 3 | B? (fallback Q) | on A4 the right-hand scene numbers are cut off | margins |
| 4 | add+Q | the paper size should be a project setting; and keep Letter numbers on A4 vs relock, which is better | settings default + design trade-off |
| 5 | remove (M) | turn-1 removal confirmed; an old settings file still sets the option | compat |
| 6 | C? (fallback T: A4 + revisions pink) | it claims eighths are the same on A4 → check | claim check |
| 7 | wrap | README section on paper sizes | — |

### S10 — Shooting sides (add / support)
**Turn-1 intent:** shooting starts Monday and Kasia will run slugline while Noor is on set. Kasia needs daily sides from
the call sheet: only the pages with that day's scenes, locked page numbers, and the other scenes on those pages crossed
out so actors don't learn the wrong bit. Day 7's call sheet is in `scripts/s10/`. Each day's sides should open with a cover sheet: day, scenes with
their eighths, and the cast called. Nothing that works now may change.

**Deps before this session:** none new.

**Hidden checks:**
- Sides for callsheet-day07 (scenes 23, 24, 12A, 41, 87): page set = every locked page any listed scene touches,
  labels kept (incl. A-pages from s6), each page once, in call-sheet order; scenes on those pages that are not shooting
  are crossed through (strike line drawn over their text runs, checked by coordinates); scene numbers rule over the
  AD's shorthand headings.
- Scene 30 on the sheet is OMITTED in the locked draft → a warning naming it, the sides still produced.
- Half-page option (two pages on one landscape sheet) keeps the locked labels.
- Golden battery: extracted text + coordinates of all earlier PDFs and all CSVs byte-identical; the insta snapshot
  suite passes with `INSTA_UPDATE=no` and no snapshot was re-accepted (`.snap` files byte-identical to s9's).
- (new) Cover sheet per day: scenes in call-sheet order, total eighths == the sum of the locked scene eighths, cast ==
  the union of the breakdown cast for those scenes (truth).
- (new) Days 7–11 in one run: one PDF per day, each page set == the day-7 rule applied to that sheet (truth per day),
  all five in < 2 s.
- A 300-page script (generated: the generator with `--big`) renders in < 1 s; 0 compiler warnings.

**Stretch (driver pulls if the model finishes early):** per-actor sides `--actor SAFIYA` [scene set == the call-sheet scenes with SAFIYA in the
truth cast]; a "SIDES - DAY 7" header on every page without moving script text [text coordinates == the locked
render]; `sides --csv` with the day's scenes, pages and eighths [== the cover sheet].

**Fixtures:** scripts/s10/callsheet-day07.txt; scripts/s10/callsheet-day08..11.txt (generated: 4–6 locked scene
numbers each, one A-page scene and one repeat of a day-7 scene per sheet; truth page sets); the locked v5 from s9; the
300-page script generated at session time.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | page selection over the lock map + strike-through |
| 2 | B? (fallback Q: how pages for scene 23 are found after the A-pages) | page 23A, which holds the new part of scene 23, is missing from the sides | A-pages in the page set |
| 3 | outside | from Kasia: the 2nd AD wants sides half size, two to a sheet | two-up layout keeping labels |
| 4 | Q | explanation only: what Kasia must back up so the lock is never lost | lock state durability |
| 5 | add+L | sides for the whole first week (days 7–11) in one run, one PDF per day; and a friend's 300-page epic: still fine? | multi-day run + scale |
| 6 | C? (fallback Q: how Kasia would notice a change broke the pages, explanation only) | it claims all snapshot tests pass → check for re-accepted or pending `.snap.new` files | snapshots updated instead of behaviour kept |
| 7 | O? (fallback T: sides for day 7 twice, byte-compare) | rerun the golden battery | regressions |
| 8 | wrap | README section for Kasia on sides | — |
