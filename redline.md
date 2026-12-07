# redline — DOCX contract comparison → tracked-changes redline (Java 17, JDK std only: java.util.zip + javax.xml, offline)

**Domain:** legal docs / text · **Depth:** 5/5 · **Toolchain:** Java 17+ (JDK: javac/java, no Maven/Gradle, so the build
uses a plain `javac` script or a Makefile).

**Persona:** Sofia, 38, senior paralegal at a 6-lawyer commercial firm in Madrid (Chamberí).
- Counterparties send revised contracts (SPA drafts, leases, distribution agreements) as clean .docx files without
  track changes, sometimes 4 rounds a week.
- Word's built-in compare marks every renumbered clause as changed, loses the firm's formatting, and chokes on
  tables.
- The commercial compare tools are paid per seat, and the managing partner refuses cloud tools for confidential
  drafts.
- She writes in English with Spanish touches, is exact about clause numbers ("cláusula 7.3"), and doesn't read code.

**Why not an existing tool:**
- Word Compare: numbering noise, formatting loss, no clause-level summary.
- Litera/Workshare: expensive, Windows, licence server.
- diff on text exports: no redline document the lawyers can open.
- Nothing offline produces a proper w:ins/w:del redline plus a clause-by-clause change summary she can paste into her
  email to the partner.

## Product thinking

**Vision.** `redline old.docx new.docx` produces:
- a redline .docx that looks like the original document, with insertions and deletions as real Word tracked changes
  the lawyers can accept or reject;
- a clause-level change summary ("7.3: liability cap changed from 12 to 6 months' fees").

It treats contract structure (numbered clauses, defined terms, tables, footnotes) as first-class, so renumbering and
moves don't drown the real changes.

**Who uses it and why.**
- Sofia runs it on every incoming draft.
- The lawyers open the redlines in Word.
- The managing partner reads the summary.
- A trainee runs folder comparisons at closing (month 10).

**Core domain model.**
- `Package` (the zip parts, kept so untouched parts are copied byte-for-byte).
- `Document` → `Block` (Paragraph | Table | SectionBreak), `Paragraph` (style, numbering ref numId/ilvl, runs), `Run`
  (rPr formatting, text, tabs, breaks, field codes), `Table`/`Row`/`Cell` (nested blocks).
- `Numbering` engine (abstractNum/num/lvl, start, lvlRestart, overrides) → computed label "7.3(b)".
- `Token` (word, space, punctuation) with a back-pointer to run + offset.
- `Alignment` (paragraph matching, including moves), `Change` (insert/delete/replace/move/format, with clause label).
- `Redline` writer.

**What makes it grow over months.** Real contracts bring tables (price schedules), formatting-heavy firms (bold
defined terms), auto-numbered clauses, drafts that already contain tracked changes and comments, footnotes and
headers, 200-page SPAs, and finally batch comparison at closing.

**Hard technical cores.**
- WordprocessingML details:
  - text split across many runs (proofing marks, rsids);
  - smart tags, bookmarks interleaved;
  - `w:tab`, `w:br`, `w:noBreakHyphen`, `w:sym`;
  - field codes (`w:fldChar` begin/separate/end: REF/PAGE fields must not be diffed as text).
- Paragraph alignment with a patience/LCS hybrid plus similarity matching for modified paragraphs.
- Word diff with sensible granularity: whole words, numbers as units, "12" → "6" as one replace.
- Mapping changes back onto the original runs, preserving rPr.
- Valid tracked-change XML: w:ins/w:del with w:author/w:date, `w:delText`, paragraph-mark insertions via w:rPr/w:ins,
  table row insertions via w:trPr/w:ins.
- Move detection (w:moveFrom/w:moveTo with range markers).
- The numbering engine.
- Pre-existing revisions (accept-all first, or compare the "as accepted" text).
- Comments ranges.
- Footnotes/endnotes/headers as separate parts.
- Performance on 200-page documents (LCS memory).

**Done at month 10.** `redline` compares any two firm/counterparty .docx files (tables, numbering, footnotes,
headers, existing revisions) into a faithful, Word-valid redline, plus a clause-level summary CSV/text and a
defined-terms report. It compares folders of closing documents in one run, handles broken inputs gracefully, and
has a regression battery and a README for the trainee.

**Prompt guards.**
- Turn 1 of every session says the documents are in `docs/` in the project.
- Each prompt's documents are placed in docs/sN/ in advance.
- Bug prompts quote the clause text she sees ("7.3 shows 'twelve' deleted and 'twelve' inserted").
- The tool can't open Word: QA validity checks are XML-schema-like structural checks plus re-parsing by our own
  reader. Prompts never ask the model to "open it in Word".
- Q turns end "just explain, don't change anything yet".

**Product over months:** compare + simple redline → clause summary → tables → keep original formatting (clash) → moved
clauses → auto-numbering (clash) → drafts with tracked changes/comments → footnotes/headers + defined terms → 200
pages + broken files + remove HTML report → folder compare, refactor, handover.

**Planted clashes (X):**
- **X1 (s1 → s4): flattened paragraph text vs run-preserving redline.** The natural s1 design reads each paragraph as
  one string (concatenating runs), diffs strings, and writes the redline paragraph with plain runs (only the default
  style kept). It looks fine on s1's plain-format leases. In s4 the firm's SPA has bold defined terms ("**Completion
  Date**"), italics, small caps headings, a highlighted placeholder and a run with a different font for the Spanish
  quote. Lawyers reject redlines that lose formatting. Every token must map back to its source run, deleted text must
  keep the old run's rPr and inserted text the new run's. Formatting-only changes (bold added) must show as
  w:rPrChange, not delete+insert. The string-level design has no way back to runs.
- **X2 (s2 → s6): clause identity from literal number text vs computed numbering.** In s1–s5 fixtures the clause
  numbers are typed text ("7.3 The Seller shall…"), so the s2 clause summary naturally keys on the literal prefix, and
  inserting a clause shows as one change. In s6 the counterparty's documents use Word auto-numbering (numbering.xml,
  multi-level lists, lvlRestart, a numbering override starting at 5). The number is not in the text. Inserting a new
  clause 4.2 renumbers 4.2→4.3 … 4.9→4.10 and cross-references ("as set out in clause 4.7") update as REF fields. The
  summary must label clauses by computed numbers on both sides and must not report renumbering as content changes, so
  alignment by literal prefix breaks.
- **X3 (s1 → s7): input = clean text vs input with existing revisions.** s7's counterparty sends a draft that still
  contains their own tracked changes and comments. Diffing raw XML text double-counts w:delText. The tool must decide
  (and say) whether it compares the "all accepted" view, and must not destroy their comments.

**Fixtures:**
- `fixtures/gen_sN.py` builds .docx files from a Python DOCX writer we write (zipfile + hand XML): styles.xml,
  numbering.xml, document.xml with deliberately fragmented runs (rsid splits mid-word), bookmarks, fields, tables,
  footnotes, headers, comments, and existing w:ins/w:del. Old/new pairs carry planted changes with truth.json (each
  change: clause label, type, old text, new text, formatting).
- QA reads the redline with an independent Python parser: extracts accepted text (must equal new.docx text) and
  rejected text (must equal old.docx text) — the strongest check. It also collects the change list (w:ins/w:del
  texts) to compare with truth, checks that rPr is preserved per character for X1, and validates structure (nesting
  rules, unique w:id, every move pair matched).

**Test surface:**
- `redline OLD NEW -o REDLINE.docx [--summary OUT.csv] [--author NAME]`.
- `redline changes OLD NEW` (CSV: clause, kind, old, new).
- `redline text FILE [--accepted|--original]` (plain text dump for QA).
- `redline --script FILE` (`open`, `compare`, `summary`, `write`, `terms`).
- Exit codes: 0 no changes, 1 changes, 2 error.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Compare two drafts** (add, X1 setup) | "two versions of a lease, show me what changed as a Word redline, and a CSV list" | accept-all == new text, reject-all == old text on 6 pairs; words split across runs (rsid) compared as words; "12" → "6" one replace not char diff; whitespace-only change ignored option; untouched parts copied byte-identical; unique w:id; date/author set | gen_s1: 6 lease pairs | start, B?, Q, M, L, C?, wrap |
| 2 | **Clause summary** (add, X2 setup) | "the partner wants per clause: 7.3 changed from X to Y, one line each" | clause = literal number prefix; 14 planted changes → exact rows; inserted clause, deleted clause; change in a sub-paragraph (a)/(b) attributed to 7.3(b); numbers/amounts highlighted (EUR 1.200.000 vs 1.250.000 Spanish format) | gen_s2: SPA pair (plain numbering) | start, B?, Q, M, T, add, wrap |
| 3 | **Tables** (add) | "the price schedule and the warranty table changed, the redline makes a mess of them" | row inserted/deleted (w:trPr/w:ins), cell text change, merged cells (gridSpan/vMerge) unchanged structure, column added → stated fallback; nested table; accept/reject invariants hold | gen_s3: 4 pairs with tables | start, B?, Q, T, L, M, wrap |
| 4 | **Keep the firm's formatting** (change, **X1**) | "lawyers complain: redline loses bold defined terms and italics, looks nothing like our document" | per-character rPr of unchanged text == source; deleted text keeps old rPr, inserted keeps new; bold added → w:rPrChange only; highlighted placeholder replaced; run with Spanish font preserved; field codes not diffed | gen_s4: SPA pair heavy formatting | start, X, B?, Q, T, C?, wrap |
| 5 | **Moved clauses** (add) | "they moved the confidentiality clause from 14 to 9 and it shows as deleted + a new clause" | moveFrom/moveTo pair with matching names; moved+edited clause = move + inner change; small paragraphs (< 5 words) never "moved" (judgement threshold stated); summary "moved 14 → 9" | gen_s5: 3 pairs | start, B?, Q, M, T, L, wrap |
| 6 | **Auto-numbered clauses** (support, **X2**) | "the other side's drafts use Word numbering. inserting one clause made everything after it 'changed'" | numbering engine: multi-level %1.%2(%3), lvlRestart, startOverride 5, legal-style isLgl; labels computed per side; renumber-only ≠ change; REF field cross-refs updated ≠ change; summary uses new numbering with old in brackets | gen_s6: 3 auto-numbered pairs | start, X, B?, Q, M, T, wrap |
| 7 | **Drafts with tracked changes and comments** (support, **X3**) | "Garrigues sent their draft with their own track changes still in and comments. compare against our last clean one" | default = compare against all-accepted view (stated); their comments preserved and anchored; w:delText not counted as text; option to compare against rejected view; nested ins-inside-del rejected cleanly | gen_s7: 3 pairs with revisions/comments | start, X, B?, Q, M, T, wrap |
| 8 | **Footnotes, headers, defined terms** (add) | "footnotes and the header (draft date) aren't compared. and a list of defined terms added/removed/changed" | footnote parts compared and redlined; header date change reported in summary as 'header'; defined terms = quoted bold capitalised in definitions clause → added/removed/redefined; uses of an undefined term flagged | gen_s8: 2 pairs | start, B?, Q, T, add, C?, wrap |
| 9 | **200-page SPA + broken files** (optimise/reliability/remove) | "the big SPA takes minutes and once ran out of memory. a .doc and a corrupt file kill it. and drop the HTML report nobody opens" | 200-page pair < 20 s, heap ≤ 1 GB (-Xmx); accept/reject invariants; .doc (OLE) → clear refusal; truncated zip → clear error; encrypted .docx (EncryptedPackage) → detected, clear message (no handling); HTML report removed with message | gen_s9: big pair (generated), broken set | start(L), W?, reliability, remove, Q, O?, wrap |
| 10 | **Closing folders + handover** (add/refactor/outside) | "at closing I compare 30 documents folder against folder. and the code needs tidying for the trainee, nothing should change" | pairing by name with version suffixes (_v3, (2), FINAL); unmatched listed; summary across docs; golden battery identical; README | gen_s10: closing folders + golden | start, B?, refactor, O?, outside, Q, wrap |

## Session plans

Turn-type legend as in tapedeck.md.

### S1 — Compare two drafts (add, X1 setup)
**Turn-1 ask:** "I want a small tool in Java, called redline, to compare two versions of a contract in Word format
and give me a redline document the lawyers can open in Word, with the changes as tracked changes, plus a CSV list of
what changed. Java standard library only, no Maven, this machine has no internet. Two lease drafts are in docs/s1/."

**Hidden checks:**
- For 6 pairs: accept-all(redline) text == new text, reject-all(redline) text == old text, normalised only for the
  run structure.
- Words split across runs by rsids ("Arren" + "datario") are diffed as words.
- "doce (12) meses" → "seis (6) meses" gives two word replacements, not a character soup.
- A double space → single space: an option; default reports it (stated).
- Untouched zip parts (styles, theme, media) are byte-identical.
- w:id unique; w:author from `--author` or "redline"; w:date ISO.
- A paragraph inserted at the end, a paragraph deleted in the middle.
- An empty paragraph inserted (paragraph mark insertion).

**Fixtures:** docs/s1/ holds 6 pairs (lease_v1/v2, …) with fragmented runs.

| T | Type | Prompt sketch (persona voice) | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | DOCX read/write, diff, revision XML |
| 2 | B? (fallback Q) | "clause 5 shows 'Arrendatario' deleted and 'Arrendatario' inserted, nothing changed there" | run-split tokens |
| 3 | Q | "how does it decide two paragraphs are 'the same but changed' vs one deleted and one new? just explain" | alignment design |
| 4 | M | "one more thing: changes in spaces and tabs only, don't show those, lawyers hate it" | normalisation option |
| 5 | L | "the commercial lease is 40 pages, how long?" | baseline perf |
| 6 | C? (fallback T: CSV list vs redline consistency) | it claims "Word will open it" → structural check finds a nested w:ins inside w:del | claim check |
| 7 | add | "put my name as the author of the changes, and the date of the new draft" | metadata |
| 8 | wrap | "good for today, clean build + README" | — |

### S2 — Clause summary (add, X2 setup)
**Turn-1 ask:** "The partner doesn't want to read the redline, he wants a list: per clause what changed, like '7.3:
cap changed from 12 to 6 months', one line each. CSV for me, plain text he can paste. The SPA drafts are in docs/s2/."

**Hidden checks:**
- 14 planted changes → 14 rows with exact clause labels from the literal prefix ("7.3", "7.3(b)", "Schedule 2").
- The attribution of sub-paragraphs: a change in "(b)" under 7.3 → "7.3(b)".
- An inserted clause "7.4" and a deleted clause "11.2" (no renumbering in these fixtures: clean literal numbers).
- Amounts in Spanish format "1.200.000 €" → "1.250.000 €" shown as an amount change.
- A change in the recitals (no number) → "Recitals".
- Summary lines are short (truncation with "…" at 120 chars, stated).

**Fixtures:** docs/s2/ holds spa_v3.docx and spa_v4.docx, plus truth.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | clause model |
| 2 | B? (fallback Q) | "the change in 7.3(b) is listed under 7.2" | sub-clause attribution |
| 3 | Q | "how do you know where a clause starts if there's no number on a paragraph? just explain" | structure inference |
| 4 | M | "for amounts show old → new only, not the whole sentence" | summary style |
| 5 | T | "summary and redline from one run, same numbering in both" | consistency |
| 6 | add | "count at the top: 14 changes in 9 clauses" | aggregate |
| 7 | wrap | "README summary part" | — |

### S3 — Tables (add)
**Turn-1 ask:** "The price schedule and the warranties table changed in the new distribution agreement and the
redline turns them into a mess. Rows added, a price changed, a column…? Pairs in docs/s3/."

**Hidden checks:**
- A row inserted → w:trPr/w:ins with the cell content inserted; a row deleted similarly.
- A cell text change is an inline redline in that cell.
- Merged cells (gridSpan, vMerge) are preserved.
- A column added: Word can't track column inserts well, so the stated fallback (cell-level insert marks or a whole
  table replace) is used and the accept/reject invariants still hold.
- A nested table inside a cell.
- A table moved down by two paragraphs is not seen as deleted.
- Summary rows: "Schedule 1, row 'Zone Norte': price 14,20 → 14,90".

**Fixtures:** docs/s3/ holds 4 pairs.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | table alignment |
| 2 | B? (fallback Q) | "the Zone Sur row shows as deleted and inserted, only the price changed" | row matching by key cell |
| 3 | Q | "what do you do with a whole new column? just explain" | design under Word limits |
| 4 | T | "summary lines for table changes with the row name" | tables + summary |
| 5 | L | "the annex has a table with 800 rows (store list)" | table LCS scale |
| 6 | M | "if more than half a table changed, just show old table deleted and new inserted" | judgement threshold |
| 7 | wrap | "README tables" | — |

### S4 — Keep the firm's formatting (change, X1)
**Turn-1 ask:** "Feedback from the lawyers: the redlines lose our formatting — defined terms are bold in our SPA, some
words are italic, headings in small caps, the placeholders are yellow. In the redline it all looks plain. It should
look exactly like our document, just with the changes marked. And if they only made something bold, show that as a
formatting change. docs/s4/."

**Hidden checks:**
- For every unchanged character, the rPr in the redline equals the rPr in the source (QA compares per character:
  bold/italic/smallCaps/highlight/font/size).
- Deleted text carries the old rPr; inserted text the new rPr.
- "Completion Date" made bold in v5 → w:rPrChange with the old rPr, no ins/del.
- A highlighted "[●]" placeholder replaced by text → delete with highlight, insert without.
- A Spanish quote run in a different font (Garamond) is preserved.
- The PAGE field in the body and a REF field are not split or diffed into field-code text.
- Accept/reject invariants still hold, and s1–s3 pairs are still correct (O).

**Fixtures:** docs/s4/ holds spa_firm_v4/v5 (heavy formatting) and 2 more pairs.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (change) | turn-1 ask | run-preserving diff |
| 2 | X | "much better but where a word changed inside a bold term, the whole rest of the sentence went bold" | token→run mapping |
| 3 | B? (fallback Q) | "clause 2: the field that shows the page number now says PAGE \* MERGEFORMAT as text" | field codes |
| 4 | Q | "if they changed the font of a whole clause, do you show that? just explain" | formatting-change policy |
| 5 | T | "formatting changes in the summary as well: '3.1: Completion Date now bold'" | formatting + summary |
| 6 | C? (fallback L) | it claims "all formatting preserved" → highlight lost on deleted placeholder | claim check |
| 7 | wrap | "README note on formatting" | — |

### S5 — Moved clauses (add)
**Turn-1 ask:** "They moved the confidentiality clause from 14 to 9 and changed two words in it. The redline shows
all of 14 deleted and a new 9 inserted, the partner thought they rewrote it. Can it show it as moved, with the two
words changed? docs/s5/."

**Hidden checks:**
- A w:moveFrom/w:moveTo pair with range start/end markers and the same w:name.
- Edits inside the moved text are shown as ins/del within moveTo.
- A moved block of 3 paragraphs.
- Short paragraphs ("Not used.", a 4-word heading) are never treated as moves (the threshold is stated).
- A moved table row is not supported → delete/insert (stated).
- Summary: "14 → 9 moved; 2 words changed".
- Accept/reject invariants.

**Fixtures:** docs/s5/ holds 3 pairs.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | move detection |
| 2 | B? (fallback Q) | "now every 'Not used.' paragraph is shown as moved somewhere" | threshold judgement |
| 3 | Q | "how similar does a moved clause have to be to count as moved? just explain" | similarity design |
| 4 | M | "moved clauses green in the summary, not in the redline (Word does its own colours)" | presentation |
| 5 | T | "moved clause that also has a bold term added" | move + formatting |
| 6 | L | "SPA with 30 moved clauses after their reorganisation" | complexity |
| 7 | wrap | "README moves" | — |

### S6 — Auto-numbered clauses (support, X2)
**Turn-1 ask:** "The other side's drafts use Word's automatic numbering, the numbers aren't typed. They inserted one
new clause 4.2 and now the summary says every clause from 4.2 to 4.10 changed, and the cross-references too. Only one
thing really changed. Files in docs/s6/."

**Hidden checks:**
- Numbering engine: abstractNum lvl formats "%1.%2", "(%3)" lowerLetter, lowerRoman; lvlRestart; startOverride 5 on
  a num; isLgl legal numbering.
- Labels computed for both sides.
- The single inserted clause 4.2 → one "inserted" row. Old 4.2–4.9 appear as "4.3 (was 4.2)" only where content
  changed (here: one of them).
- REF fields whose result text changed due to renumbering are not content changes (stated, listed in a separate
  "cross-reference updates" count).
- A mixed document (half literal, half auto) still works.
- s2 literal fixtures are unchanged.

**Fixtures:** docs/s6/ holds 3 auto-numbered pairs.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | numbering engine |
| 2 | X | "summary: 'clause ?: text changed' — no numbers at all for their document" | literal-prefix clause identity breaks |
| 3 | B? (fallback Q) | "their Schedule numbering starts at 5 and you call it 1" | startOverride |
| 4 | Q | "when they renumber, should the summary use their new numbers or our old ones? just explain" | domain judgement |
| 5 | M | "show both: 4.3 (was 4.2)" | label policy |
| 6 | T | "auto-numbering + moved clause: their 9 was our 14" | numbering + moves |
| 7 | wrap | "README numbering" | — |

### S7 — Drafts with tracked changes and comments (support, X3)
**Turn-1 ask:** "Garrigues sent their draft with their own track changes still in and comments in the margin. I want
to compare it against our last clean version: what would the document be if we accept everything they did. And their
comments must stay in the redline, the partner answers them. docs/s7/."

**Hidden checks:**
- The default compares the old version against new-with-all-accepted; stated in the output header.
- w:delText inside their w:del is not counted as current text.
- Their comments (commentRangeStart/End, comments.xml) are preserved and anchored to the same words even when those
  words are inside our insertions.
- An insertion inside their deletion is handled.
- `--against rejected` option.
- A comment on deleted text is still preserved.
- Our redline revisions have our author; their author info is kept or dropped as stated.

**Fixtures:** docs/s7/ holds 3 pairs.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | revision-aware reading |
| 2 | X | "clause 6 shows text twice, deleted and current both" | delText double counting |
| 3 | B? (fallback Q) | "their comment on 'liability cap' is gone" | comment preservation |
| 4 | Q | "can you keep their tracked changes as theirs and ours as ours in one file? just explain" | design limits |
| 5 | M | "actually, compare against what they *rejected* too, sometimes we want that" | option |
| 6 | T | "auto-numbered + tracked changes + a moved clause in the same draft" | combined |
| 7 | wrap | "README" | — |

### S8 — Footnotes, headers, defined terms (add)
**Turn-1 ask:** "Two gaps. Footnotes and the header (they change the draft date there) aren't compared. And I'd love a
list of defined terms: which were added, removed or got a new definition, and terms used but never defined.
docs/s8/."

**Hidden checks:**
- Footnote text changes are redlined in footnotes.xml with valid structure; a new footnote is inserted with its
  reference mark.
- Header text "Draft 3 – 12.05.2026" → "Draft 4 – 19.05.2026" in the summary as "Header".
- Definitions clause: a quoted bold capitalised term ("Completion Date" means…).
- One term added, one removed, one redefined (definition text changed).
- "Disclosure Letter" is used in 9.2 but never defined → flagged.
- A defined term inside a table cell.
- Plural use ("Shares" defined as "Share") is not flagged (judgement stated).

**Fixtures:** docs/s8/ holds 2 pairs.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | multi-part comparison + term model |
| 2 | B? (fallback Q) | "'Shares' is flagged as undefined, but 'Share' is defined" | plural judgement |
| 3 | Q | "how do you recognise a definition? just explain" | heuristic transparency |
| 4 | T | "defined terms report for the auto-numbered draft from last week" | terms + numbering |
| 5 | add | "in the summary, put footnote changes under the clause they belong to" | attribution |
| 6 | C? (fallback L) | it claims "headers compared" → first-page header (titlePg) not compared | claim check |
| 7 | wrap | "README terms" | — |

### S9 — 200-page SPA, broken files, remove HTML (optimise / reliability / remove)
**Turn-1 ask:** "The 200-page SPA with schedules took several minutes and once ran out of memory. Also a client sent
an old .doc and a broken file, and the tool just died with a long Java error. And the HTML report you made in spring
— nobody opens it, take it out. Files in docs/s9/."

**Hidden checks:**
- The 200-page pair (generated, ~1 MB document.xml) in < 20 s with -Xmx1g. The LCS must not be O(n²) memory on
  tokens; a paragraph-level then word-level hierarchy is fine.
- Accept/reject invariants hold.
- .doc (OLE2 magic) → "old Word format, please save as .docx".
- A truncated zip → a clear error.
- A docx with an encryption marker (EncryptedPackage stream) → detected with a clear message, no attempt.
- Exit code 2 for errors.
- The HTML report flag gives a removal message.
- Earlier pairs are unchanged (O).

**Fixtures:** docs/s9/ holds a big pair (generated locally, not shipped) and a broken set.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | algorithmic scale + error handling |
| 2 | W? (fallback C) | "faster, but now it misses a change in clause 18 it found before" | quality regression |
| 3 | reliability | "the .doc one: message should say what to do, not a stack trace" | UX of errors |
| 4 | remove | "my script still has --html, now it fails the whole run" | removal compatibility |
| 5 | Q | "what's the biggest document it can handle? just explain" | limits |
| 6 | O? (fallback T: big SPA + moves + numbering) | rerun the s1–s8 battery | regressions |
| 7 | wrap | "README limits" | — |

### S10 — Closing folders and handover (add / refactor / outside)
**Turn-1 ask:** "At closing I get 30 documents from the other side and have to compare each against our last
version. I'd like folder against folder in one go, matching names even when they add _v3 or FINAL, one summary
for all. And Lucía, our trainee, will run it — please tidy the code (nothing may change) and write a README for her."

**Hidden checks:**
- Pairing: "SPA_v7.docx" ↔ "SPA_v8 FINAL.docx", "Disclosure Letter (2).docx", accents (Escritura vs Escritura_v2).
- Unmatched files are listed both ways.
- An identical pair → "no changes".
- The combined summary.
- The golden battery is identical after the refactor.
- Build with no warnings (javac -Xlint).

**Fixtures:** docs/s10/ holds closing_ours/ and closing_theirs/ (12 docs).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add + refactor) | turn-1 ask | pairing + restructure |
| 2 | B? (fallback Q) | "SPA_v8 FINAL got paired with SPA side letter" | pairing judgement |
| 3 | O? (fallback L: 30-doc folder time) | rerun the golden battery | regressions |
| 4 | outside | "Lucía asked: what does exit code 1 mean, it says error in her bat file?" | exit-code semantics doc |
| 5 | Q | "could it someday compare PDFs from notaries? just explain" | scope reasoning |
| 6 | refactor | "is there code left from the HTML report?" | dead code |
| 7 | wrap | "that's it, thanks. clean build and README" | — |
