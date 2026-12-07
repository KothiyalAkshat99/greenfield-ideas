# slugline — screenplay formatter (Fountain → PDF) + production reports (Rust, std only, offline)

**Domain:** docs / film production · **Depth:** 5/5

**Persona:** Noor, 38, writer-producer of a micro-budget feature ("Low Tide") in Bristol. She writes in plain text
(Fountain) in any editor. Her co-writer Dev, her 1st AD Kasia and the line producer all need properly paginated
drafts, and later locked production drafts with coloured revision pages, A-pages and scene reports. A Final Draft
licence for everyone is too expensive, and the free web tools want her script online. She knows screenplay format
rules by heart, notices a widowed scene heading instantly, and speaks in page counts and scene numbers.

**Why not an existing tool:** The existing open Fountain converters (afterwriting, screenplain) paginate loosely,
know nothing about locked pages, revision colours or eighths, and are web or Node based. She wants an offline binary
that produces a PDF a script supervisor would accept, plus the reports her AD needs.

## Product thinking

**Vision.** Plain-text screenplay in; an industry-correct, paginated PDF out. The tool carries the script through
production: scene numbers, locked pages with A-pages, revision marks and colours, and breakdown reports with page
eighths. All of it is reproducible, so the same input always gives the same pages.

**Who uses it and why.**
- Noor: writes and produces.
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
- `Lock state`: the stored page/scene map of the locked draft.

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
- A scene-level draft compare.
- A clean codebase and a README for Kasia.

**Prompt guards.**
- Turn 1 says "the script is in scripts/ in the project folder".
- QA reads the PDF through our own text-position extractor. Prompts never ask her to "send a screenshot".
- When she reports a pagination bug, the prompt quotes the page and the line ("page 37 ends with INT. KITCHEN -
  NIGHT").

**Product over months:** paginated PDF → industry break rules → scene numbers, title page, notes → dual dialogue +
eighths (clash) → breakdown reports → locked pages + revisions (clash) → FDX → draft compare → A4 with locked pages
(clash) + remove → refactor + handover.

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
- `fixtures/gen_sN.py` writes Fountain scripts from a scene model. A "Low Tide" synthetic screenplay grows to 110
  pages, with planted break cases: a scene heading at line 54, a long speech crossing a page at a sentence or
  mid-sentence, a parenthetical at line 55, a dual dialogue at a page end, all-caps action, forced elements and
  boneyard.
- truth.json is produced by our own reference paginator: lines per page, page breaks, (MORE)/(CONT'D) positions,
  scene → page span in eighths, and the lock maps.
- A QA tool extracts text runs with coordinates from the PDF (our own minimal parser for the writer's
  uncompressed or Flate content streams).

**Test surface:**
- `slugline render SCRIPT.fountain -o OUT.pdf [--paper letter|a4] [--scene-numbers]`.
- `slugline pages SCRIPT` prints CSV: page, first_line, last_line, scene ids.
- `slugline scenes SCRIPT` prints CSV: number, heading, page_start, eighths, cast.
- `slugline lock SCRIPT`, `slugline revise SCRIPT --color blue`, `slugline compare A B`, `slugline fdx in|out`.
- The CSV views must agree with the PDF, and QA checks both.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **A real-looking draft** (add) | "small tool in Rust… my script is a .fountain file, turn it into a proper screenplay PDF, Courier, right margins, page numbers, and tell me page count and scenes as CSV" | element recognition (scene heading INT./EXT./INT./EXT./I/E, forced `.`, character cue all caps followed by dialogue vs all-caps action line followed by blank, `@McCLANE`, extensions `(V.O.)`, transitions `CUT TO:` and forced `>`); indents per element in 10-cpi columns; 55 lines; page 1 unnumbered, `2.` top right; PDF opens (valid xref offsets); text escaping `(` `)` `\` | gen_s1: low-tide-v1.fountain (34 pp), traps.fountain | start, B?, Q, B?, M, L, support, wrap |
| 2 | **Break rules** (add) | "it splits speeches in the middle of a sentence and leaves scene headings alone at the bottom" | dialogue breaks only after a sentence end, ≥2 lines each side, (MORE) at bottom, `NOOR (CONT'D)` at top; scene heading never last line (moves with ≥2 lines of its first element); parenthetical never last; transition never first on a page (pulls previous line); action splits at sentence boundary only if ≥2 lines each side; page count == truth on 3 scripts | gen_s2: 3 scripts with 60 planted break points | start, B?, B?, Q, M, T, C?, wrap |
| 3 | **Scene numbers, title page, notes** (add) | "for the production draft I need scene numbers both sides, a title page, and my notes shouldn't print" | title page keys (Title, Credit, Author, Draft date, Contact) placement; scene numbers left+right; forced scene number `#12A#`; notes `[[…]]` and boneyard `/* */` multi-line excluded and don't affect pagination; sections `#` and synopses `=` not printed; emphasis `***bold italic***`, `_underline_` → Courier-Bold/Oblique; escaped `\*` | gen_s3: notes-heavy draft | start, B?, Q, M, T, support, wrap |
| 4 | **Dual dialogue + eighths** (add, **X2**) | "Dev wrote some overlapping arguments as dual dialogue, and Kasia needs scene lengths in eighths" | `^` second speaker; columns half-width; dual block crossing a page breaks both columns at same row with (MORE)/(CONT'D) each, or moves whole if < 4 lines; eighths: page = 8/8 by lines, scene spanning pages, rounding to nearest eighth with min 1/8, totals per page = 8/8 exactly; scene with dual counted by taller column | gen_s4: 6 dual blocks (2 at page ends), eighth truth | start, X, B?, Q, M, T, wrap |
| 5 | **Breakdown reports** (add) | "Kasia wants per scene: who's in it, where, day or night, and pages, plus a cast list with scene counts" | heading parse INT./EXT. LOCATION - TIME, `I/E`, `CONTINUOUS`/`LATER`/`MOMENTS LATER` as time; location normalisation ("BEACH HUT", "BEACH HUT - NIGHT", "beach hut" same); character identity across extensions (NOOR (V.O.) = NOOR), "NOOR (CONT'D)"; non-speaking characters introduced in CAPS in action (first appearance) — judgement, stated; cast counts exact | gen_s5: v3 script, truth reports | start, B?, Q, M, T, L, wrap |
| 6 | **Locked pages + revisions** (add, **X1**) | "we lock the script on Friday. after that page and scene numbers can't change, new stuff gets A-pages, and revised pages get the colour and asterisks" | `lock` stores page map; v4 edits: +12 lines in scene 23 → pages 41, 41A; deleted scene 30 → `30 OMITTED`; inserted scene → `12A`; revision asterisks right margin on changed lines only; header "Blue Rev. 14/03/2026"; colour order white→blue→pink→yellow→green→goldenrod; unchanged pages identical to locked PDF text; A-page that later shrinks → page stays labelled, not reabsorbed | gen_s6: locked v3 + v4/v5 edits, truth page labels | start, X, B?, Q, M, T, C?, wrap |
| 7 | **Final Draft files** (support) | "the sound designer sent his scene notes as a Final Draft file, and the broadcaster wants FDX too" | FDX import: Paragraph Type mapping, Text runs with Style Bold/Italic, DualDialogue element, SceneProperties Number; export round-trip: fountain→fdx→fountain equal elements; XML escaping `&amp;`, curly quotes UTF-8; unknown paragraph types kept as action with warning | gen_s7: 2 FDX files from a writer | start, B?, Q, T, M, wrap, +1 |
| 8 | **What changed between drafts** (add) | "notes session tomorrow: what changed from draft 4 to draft 5, by scene" | scene alignment by heading + content (renamed location heading still same scene), moved scenes detected, changed dialogue lines counted, CSV per scene: added/removed/moved/changed + eighths delta; whitespace-only reflow not a change | gen_s8: v4/v5 with moves/renames | start, B?, Q, M, T, L, wrap |
| 9 | **A4 for the broadcaster** (support, **X3**, remove) | "the UK broadcaster wants A4. our locked draft is letter. it can't mess up the page numbers the crew uses" | A4 metrics (page size 595×842, margins), lines/page change; locked labels preserved: A4 render of locked draft keeps Letter page labels as reference (stated mode) or explicit relock; reports' eighths per format stated; remove: "the 'auto CONT'D across scenes' option, nobody wants it" | gen_s9: locked v5 | start, X, B?, Q, remove(M), C?, wrap |
| 10 | **Clean up + handover** (refactor/outside) | "paginate.rs is a monster. split it up, nothing should change, and a README Kasia can follow" | golden battery (all PDFs' extracted text + CSVs) byte-identical; `cargo clippy`-free warnings if available / `cargo build` 0 warnings; 300-page script < 1 s; outside: Kasia confused by lock vs revise | gen_s10 golden | start(refactor), O?, W?, outside, Q, L, wrap |

## Session plans
Legend as in tapedeck.md.

### S1 — A real-looking draft (add)
**Turn-1 ask:** "I want to build a small tool in Rust, called slugline, for my screenplay. I write in Fountain (plain
text). For now: turn the .fountain into a proper screenplay PDF, Courier 12, standard margins and indents, page
numbers top right, and also print the page count and a list of scenes with the page they start on as CSV. No extra
crates, this machine has no internet. The script is in scripts/ in the project folder."

**Hidden checks:**
- Element classification vs truth on traps.fountain (90 elements). Traps:
  - "BANG!" all-caps action followed by a blank line is action, not a character;
  - `@McCLANE` is a forced character;
  - `.FLASHBACK` is a forced scene heading;
  - `INT./EXT. CAR - DAY`;
  - `EST. HARBOUR` is a heading;
  - a line "CUT TO:" is a transition, but "Cut to the chase." is action.
- Indents: action at 1.5 in; character 3.7 in; dialogue 2.5 in, width 35 chars; parenthetical 3.1 in, 25 chars.
- 55 lines per page; page count 34 ±0 on low-tide-v1 vs the reference.
- Page 1 has no number; pages 2+ show "N." at the top right.
- The PDF parses: xref offsets exact, `(`, `)` and `\` escaped, non-ASCII "café" in WinAnsi.

**Fixtures:** scripts/low-tide-v1.fountain, scripts/traps.fountain.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | parser + layout + PDF writer |
| 2 | B? (fallback Q) | "BANG! on page 3 is printed like a character name with nothing after it" | all-caps action rule |
| 3 | Q | "how does it decide something is a character name and not shouting in the action? just explain" | grammar understanding |
| 4 | B? (fallback L) | "my mac's preview says the pdf is damaged" / "the café scene shows caf? " | PDF validity / encoding |
| 5 | M | "page numbers should have a dot after them, like 12." | layout detail |
| 6 | L | "Dev's old feature script is 128 pages, how long does it take" | speed of paginate + write |
| 7 | support | "Dev writes on windows, his file has those \r line endings and a BOM at the start" | CRLF/BOM |
| 8 | wrap | "good start. clean build + short readme" | — |

### S2 — Break rules (add)
**Turn-1 ask:** "Printed it for the table read. A few things a script supervisor would kill me for: it splits
speeches in the middle of a sentence, it leaves a scene heading alone at the bottom of a page (page 17 ends with EXT.
HARBOUR - NIGHT), and there's no (MORE)/(CONT'D) when dialogue goes over a page. Can it follow the proper rules?"

**Hidden checks:**
- 60 planted break points across 3 scripts; page breaks == the reference paginator.
- Dialogue: split only after a sentence-ending ". ? !" (not "Mr." or "Dr."; the abbreviation list is stated), with at
  least 2 lines before and after. Otherwise the whole speech moves.
- `(MORE)` in the character column at the page bottom; `NAME (CONT'D)` at the top of the next page.
- A scene heading is never the last thing on a page; it needs ≥2 lines of its next element.
- A parenthetical is never the last line; it moves with the character cue.
- A transition never starts a page.
- Action splits only at a sentence, with ≥2 lines each side.
- Page counts: v2 = 41, feature = 131, short = 12.

**Fixtures:** scripts/s2/{low-tide-v2, devs-feature, short}.fountain.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | paginator rules |
| 2 | B? | "page 22: speech split after 'Mr.' — 'Mr.' at the bottom and 'Hale says no.' on the next page" | abbreviation handling |
| 3 | B? (fallback T) | "page 30 ends with (MORE) but the next page starts with a parenthetical, no name" | CONT'D placement |
| 4 | Q | "why did page 9 end 6 lines early? looks like a big gap" | widow/orphan explanation |
| 5 | M | "actually never split action at all, move the whole paragraph" | rule toggle |
| 6 | T | "the scene csv page numbers should match the pdf now" | CSV vs PDF consistency |
| 7 | C? (fallback L) | it claims "all three page counts match Final Draft" → check feature = 131 | claim check |
| 8 | wrap | "great. readme on the rules it follows" | — |

### S3 — Scene numbers, title page, notes (add)
**Turn-1 ask:** "For the production draft I need scene numbers on both sides, a proper title page from the stuff at
the top of the file, and my notes and the bits I commented out mustn't print. Some scenes already have numbers I gave
them by hand like #12A#."

**Hidden checks:**
- Title page fields: Title centred at ~1/3 height; Credit/Author below; Draft date and Contact bottom-left; multi-line
  Contact; the title page is not counted in page numbers.
- Scene numbers at left (1.0 in) and right (7.4 in); forced `#12A#` respected; auto numbering skips it (13 follows
  12A).
- Notes `[[…]]` inline and multi-line, and boneyard `/* … */` across 40 lines: neither printed nor counted for
  pagination (page count unchanged vs the stripped script).
- Sections/synopses not printed.
- `***both***`, `_under_` and `\*literal\*` styles.

**Fixtures:** scripts/s3/low-tide-v3.fountain.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | title page, numbering, filters |
| 2 | B? (fallback Q) | "after scene 12A it continues with 12B instead of 13" | forced number semantics |
| 3 | Q | "if I comment out a whole scene with /* */ does it keep its number? just explain" | numbering vs boneyard |
| 4 | M | "scene numbers only on the left please, the right side gets cut on our printer" | option |
| 5 | B? (fallback T) | "a note in the middle of a speech makes the speech print with a blank line" | inline note removal |
| 6 | support | "the italics with underscores come out as plain text" | emphasis fonts |
| 7 | wrap | "ok, readme part" | — |

### S4 — Dual dialogue and eighths (add, X2)
**Turn-1 ask:** "Dev wrote two arguments where they talk over each other as dual dialogue (the ^ thing). Those should
print side by side. And Kasia, our AD, needs every scene's length in eighths of a page for the schedule, `scenes`
should have that."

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

**Fixtures:** scripts/s4/low-tide-v3b.fountain.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | two-column blocks, eighths |
| 2 | X | "the dual dialogue on page 19 runs over the bottom of the page into the margin" | line-stream paginator breaks |
| 3 | B? (fallback Q) | "Kasia added up the eighths for page 7 and gets 9/8" | eighth remainder rule |
| 4 | Q | "how do you count a scene that's 3 lines on one page and the rest on the next? just explain" | eighth semantics |
| 5 | M | "Kasia wants a scene under 1/8 to still count as 1/8, she says that's the norm" | min rule |
| 6 | T | "dual dialogue + scene numbers + (CONT'D) on the next page, page 31" | combination |
| 7 | wrap | "good. readme on eighths" | — |

### S5 — Breakdown reports (add)
**Turn-1 ask:** "Kasia wants to schedule from the script. Per scene she needs who's in it, the location, day or
night, interior/exterior, and the eighths. Plus a cast list with how many scenes each person is in, and a location
list. CSV is fine, she puts it in a spreadsheet."

**Hidden checks:**
- Heading parse:
  - `INT. BEACH HUT - NIGHT`, `EXT. HARBOUR WALL - CONTINUOUS`, `I/E CAR - DAY`;
  - `INT. BEACH HUT - LATER` → time LATER, and day/night inherited from the previous scene of the same location
    (judgement, stated).
- Location normalisation: "BEACH HUT", "beach hut", "THE BEACH HUT" merged only by a stated rule (THE stripped).
  "BEACH HUT - KITCHEN" is a sub-location.
- Characters: NOOR, NOOR (V.O.) and NOOR (CONT'D) are one person. "YOUNG NOOR" is a separate person.
  Non-speaking characters introduced in caps in action ("SAM (40s) enters") are listed in a separate column with the
  rule stated. "SAM'S MOTHER" stays separate.
- Cast counts exact.

**Fixtures:** scripts/s5/low-tide-v3c.fountain plus truth reports.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | heading/character parsing |
| 2 | B? (fallback Q) | "the beach hut shows 3 times in the location list" | normalisation |
| 3 | Q | "how does it decide someone is in a scene if they don't talk? just explain" | judgement rule |
| 4 | M | "LATER and CONTINUOUS should get day or night from the scene before, Kasia needs D or N" | inheritance |
| 5 | T | "cast list per shooting day: only scenes at the HARBOUR, with eighths" | report + filter |
| 6 | L | "Dev's feature, 131 pages, all reports at once?" | speed |
| 7 | wrap | "thanks, readme" | — |

### S6 — Locked pages and revisions (add, X1)
**Turn-1 ask:** "We lock the script on Friday. After that the page numbers and scene numbers can never change, the
crew writes them on everything. New material should go onto A-pages (23A), cut scenes stay as OMITTED, a new scene
between 12 and 13 is 12A. And when I revise, changed lines get an asterisk in the right margin and the revised pages
get the colour and date in the header. Blue first."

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

**Fixtures:** scripts/s6/{v3-locked, v4, v5}.fountain; truth page-label maps.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | lock map design |
| 2 | X | "added half a page to scene 23 and now everything after page 41 has a new number, the crew will kill me" | stateless paginator breaks |
| 3 | B? (fallback Q) | "the asterisks are on lines I didn't touch, they only moved down" | change detection vs reflow |
| 4 | Q | "if I cut a page completely, what happens to its number? just explain" | omitted pages |
| 5 | M | "on pink pages only show pink asterisks, not the old blue ones" | revision display rule |
| 6 | T | "lock + dual dialogue scene grows onto an A-page" | X1 + X2 |
| 7 | C? (fallback L) | it claims "unchanged pages are identical" → compare text of p.60 | claim check |
| 8 | wrap | "great. readme on locking" | — |

### S7 — Final Draft files (support)
**Turn-1 ask:** "The sound designer sent his notes on two scenes as a Final Draft file (.fdx, in scripts/s7/), and the
broadcaster wants our script as FDX too. Can it read and write FDX?"

**Hidden checks:**
- FDX `<Paragraph Type="Scene Heading|Action|Character|Parenthetical|Dialogue|Transition|Shot|General">` mapped
  (Shot → heading-like, General → action, stated).
- `<Text Style="Bold+Underline">` runs.
- `<DualDialogue>` wrapper.
- `<SceneProperties Number="12A">`.
- `&amp;`, curly quotes, em dash.
- Round-trip fountain → fdx → fountain: identical element list on v5.
- An FDX with an unknown `Type="Cast List"` is kept as action with a warning.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | XML parse/write by hand |
| 2 | B? (fallback Q) | "his scene 14 notes: the bold underlined word is plain, and a 'Shot' line vanished" | style runs, Shot |
| 3 | Q | "does FDX keep my locked page numbers? just explain" | scope |
| 4 | T | "export the locked draft to fdx with scene numbers 12A etc." | lock + fdx |
| 5 | M | "for the broadcaster, leave my notes out of the fdx" | filter |
| 6 | B? (fallback L: round-trip feature) | "fdx → fountain → fdx and Final Draft says the file changed a lot" | round-trip |
| 7 | wrap | "good, readme" | — |

### S8 — What changed between drafts (add)
**Turn-1 ask:** "Notes session tomorrow with the exec producer. I need a list of what changed from draft 4 to draft 5,
per scene: new, cut, moved, changed, and how much longer or shorter in eighths."

**Hidden checks:**
- Scene alignment uses heading + content similarity:
  - a renamed heading (BEACH HUT → BOATHOUSE) with the same content is the same scene, "changed";
  - 2 scenes moved (detected as moved, not cut + new);
  - 1 scene split into two;
  - a reflowed paragraph with the same words is not a change.
- The eighths delta per scene == truth.
- Changed dialogue line counts.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | scene alignment |
| 2 | B? (fallback Q) | "it says scene 18 was cut and a new scene added, but I just renamed the place" | heading-change matching |
| 3 | Q | "how does it know a scene moved and wasn't rewritten? just explain" | similarity rule |
| 4 | M | "also count changed lines of dialogue per character" | extension |
| 5 | T | "compare against the locked draft and show page labels too" | compare + lock |
| 6 | L | "compare Dev's two feature drafts, 131 vs 140 pages" | speed of alignment |
| 7 | wrap | "great" | — |

### S9 — A4 for the broadcaster (support, X3, remove)
**Turn-1 ask:** "The UK broadcaster wants everything on A4. Our locked draft is US Letter. The crew's page numbers
must not change though. And the auto (CONT'D) between scenes option we added, drop it, nobody wants it."

**Hidden checks:**
- A4 page 595×842 pt with the stated margins; lines per page from the stated metric (e.g. 60).
- **X3:** the A4 render of the locked draft keeps the Letter page labels (content flows, but labels follow the lock
  map, e.g. two "pages" share a sheet or there are blank-bottom pages, per the stated mode), or there is an explicit
  `relock --paper a4` creating a new lock.
- A silent renumber is a fail.
- Eighths are computed on the stated paper.
- remove: the option is gone with a helpful message; old project files that set it still render.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | paper metrics + lock |
| 2 | X | "the A4 version says page 41 where the letter one says 43, the crew's sides won't match" | Letter-only lock breaks |
| 3 | B? (fallback Q) | "on A4 the scene numbers on the right are cut off" | margins |
| 4 | Q | "what's better, keep letter numbers on A4 or relock? just explain" | design trade-off |
| 5 | remove (M) | turn-1 removal confirmed; "old settings file still has it" | compat |
| 6 | C? (fallback T: A4 + revisions pink) | it claims "eighths are the same on A4" → check | claim check |
| 7 | wrap | "ok, readme on paper sizes" | — |

### S10 — Clean up and handover (refactor / outside)
**Turn-1 ask:** "We're in pre-production and Kasia will run slugline when I'm on set. paginate.rs is a monster, please
split it sensibly, nothing should change. And a README she can follow."

**Hidden checks:**
- Golden battery: extracted text + coordinates of all earlier PDFs and all CSVs are byte-identical.
- 0 compiler warnings.
- A 300-page script renders in < 1 s.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | behaviour-preserving split |
| 2 | O? (fallback Q on the module layout) | "after the cleanup page 41A is back to 42" | regression |
| 3 | W? (fallback L) | "rendering feels slower" | perf |
| 4 | outside | "Kasia mixed up lock and revise and locked the wrong draft, can it stop her" | guard rails |
| 5 | Q | "what should she back up so the lock never gets lost? just explain" | lock state durability |
| 6 | L | "a 300-page epic from a friend, still fine?" | scale |
| 7 | wrap | "that's it. clean build and README" | — |
