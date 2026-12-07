# redline — DOCX contract comparison → tracked-changes redline (Python 3.12, lxml + Typer + pytest/hypothesis, offline)

**Domain:** legal docs / text · **Depth:** 5/5 · **Toolchain:** Python 3.12 (see Stack)

**Persona:** Sofia, 38, legal-tech developer at a six-lawyer commercial firm in Madrid, Spain. She was the firm's
senior paralegal for ten years, did a Python bootcamp, and now automates its document work. Counterparties send clean
.docx revisions, sometimes four rounds a week; Word compare is noisy and the managing partner refuses cloud tools.
Junior-to-mid developer: comfortable with Python and docx templates, new to raw OOXML. She knows contracts and clause
numbering better than any tool and checks every redline against the lawyers' expectations.

**Why not an existing tool:**
- Word Compare: marks every renumbered clause as changed, loses the firm's formatting, chokes on tables, no
  clause-level summary.
- Litera/Workshare: paid per seat, Windows, licence server.
- diff on text exports: no redline document the lawyers can open.
- Nothing offline produces a proper w:ins/w:del redline plus a clause-by-clause change summary she can paste into her
  email to the partner.

## Stack

**Language note:** Python 3.12 with lxml. The QA reader was already Python; it stays independent of the tool's code.

**Language / toolchain:** Python 3.12, a project `.venv`, `pyproject.toml` with a `redline` console script. Tests
with pytest (`python -m pytest -p no:cacheprovider`).

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| lxml 5 | namespace-correct OOXML parsing and writing (document, numbering, footnotes, comments parts); C-speed for 200-page SPAs; `iterparse` for memory | wheels in `vendor/wheels/` | s1 |
| Typer (+ click, rich) | `redline OLD NEW`, `changes`, `text`, `--script`, typed options, exit codes 0/1/2 | wheels | s1 |
| pytest 8 | regression battery over the fixture pairs | wheels | s1 |
| hypothesis | property tests: random edit scripts on a generated document → accept-all == new, reject-all == old | wheels | s1 (pre-vendored, used from s4) |

**Kept hand-written (the measurable core):** paragraph alignment and word diff, token → run mapping and rPr
preservation, tracked-change writing (w:ins/w:del/w:rPrChange/moveFrom/moveTo), the numbering engine, revision-aware
reading, comment anchoring, the clause summary and defined-terms model. Zip handling uses the standard `zipfile`.
**Not used:** python-docx (no tracked-change support, and it rewrites parts the checks require byte-identical),
docx2python, Aspose or any converter. The firm's partners want code they can read, not a black box.

**System libraries (pkg-config):** none (the lxml manylinux wheel bundles libxml2/libxslt).

**Vendoring:** Python recipe (see README, "Stacks and offline dependencies"): `requirements.in` → pinned `requirements.txt` (`uv pip compile
--python-version 3.12 --python-platform x86_64-manylinux_2_28`), wheels via `pip download --no-deps
--only-binary=:all:` into `vendor/wheels/`; offline: `python3 -m venv .venv && .venv/bin/pip install --no-index
--find-links vendor/wheels -r requirements.txt`. `vendor/`, `.venv/`, `.pytest_cache/`, `.hypothesis/` and `out/`
are gitignored; `requirements.in` / `requirements.txt` are tracked.

**Growth set:** everything is vendored in s1; hypothesis is there early because the invariant tests matter most once
formatting (s4) and moves (s5) arrive. s10: Lucía, the trainee who takes over, runs it on the firm's Windows PC, so
the tester vendors a second set `vendor/wheels-win/` (win_amd64 cp312 + pure wheels, ≈ 10 MB) made from a
`uv pip compile --universal` lock (it keeps `colorama ; sys_platform == 'win32'`, which click needs on Windows and a
manylinux-only lock drops). Checked: lxml 6.2 and every other pinned package have cp312 win_amd64 or pure
wheels.

**Size:** `vendor/wheels/` ≈ 9 MB (lxml ≈ 5 MB), `.venv` ≈ 45 MB, `vendor/wheels-win/` ≈ 10 MB from s10, all
gitignored. Tracked repo < 5 MB: the draft pairs in `docs/sN/` are small (≤ 70 KB each, < 1 MB in all); the s9
200-page pair (~1.2 MB document.xml) is generated at session time, not committed.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | lxml, Typer/click/rich, pytest, hypothesis: proven Python wheel recipe (lxml manylinux bundles libxml2) |
| Run offline | PASS | .docx in, .docx/CSV/text out; no converters or services |
| Assets obtainable | PASS | contract drafts written for this set (fictional parties and firms) and built as real WordprocessingML: rsid-fragmented runs, numbering.xml, tables with merges, fields, footnotes, headers, other-side tracked changes and comments, broken/hostile files |
| Testable objectively | PASS | accept-all == new and reject-all == old texts, planted change lists with clause labels, computed numbering labels, expected refusals |
| Size | PASS | all pairs < 1 MB; the 200-page pair is generated at session time in < 1 s |
| Growth | PASS | compare → summary → tables → formatting → moves → auto-numbering → their revisions → footnotes/terms → scale/hostile files → closing folders + Windows handover |
| Vendored weight | FIX | Linux set ≈ 9 MB; the Windows handover needed a second wheel set, now planned and checked (≈ 10 MB) |

**Fixes applied:**
- Windows handover (Lucía's `.bat`): s10 adds a vendored `vendor/wheels-win/` set and hidden checks that verify on the
  Linux machine that the lock and wheels work for win_amd64/cp312 (colorama marker, pip resolution, cp1252 console,
  `\r\n` in the CSV opened by Excel). The Linux-only lock would have shipped no Windows wheels.
- The other side's firm is now fictional ("Arenal Pons"); the earlier plan named a real Madrid firm.
- s3 has 5 pairs (the warranty table with a nested table is its own pair); s10 closing folders hold 11 documents
  each with one unmatched file on each side.
- Milestone menu: the s10 handover (a trainee on Windows takes over) is motivated by the story; session kinds and order are drawn per project.

## Assets

**Where the persona keeps it:** `docs/sN/` in the project: the drafts as they arrive by e-mail, named the way the
firm and the other side name them (`SPA_v8 FINAL.docx`, `Disclosure Letter (2).docx`); the big pair and `broken/`
are gitignored.
**Asset set (not included here):** 0.9 MB, 91 files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| 6 lease pairs (Spanish/English commercial lease), rsid-fragmented runs, header date, PAGE field | written for this set + generated docx (generator script, fixed seed) | 70 KB | s1 accept/reject invariants, word-level diff, byte-identical parts |
| SPA v3/v4 with 14 planted changes (Recitals, 7.3(b), amounts in Spanish format, inserted 4.3, deleted 11.2) | generated | 12 KB | s2 clause summary |
| distribution price schedule pairs (row/cell/column/moved table), warranty table with gridSpan/vMerge + nested table | generated | 45 KB | s3 tables |
| firm-formatted SPA (bold terms, highlighted `[●]`, Garamond quote run, REF/PAGE fields) + 2 term pairs | generated | 34 KB | s4 formatting (X1) |
| moved-clause pairs (3-paragraph move with edits, "Not used." decoys, short heading) | generated | 34 KB | s5 moves |
| auto-numbered pairs (`%1.%2`, `(%3)`, `(%4)` lvlRestart, isLgl, startOverride 5) | generated | 26 KB | s6 numbering (X2) |
| other-side drafts with w:ins/w:del (nested ins in del), comments (one on deleted text), a hidden untracked edit | generated | 27 KB | s7 revisions (X3) |
| footnotes/header/definitions pairs | generated | 25 KB | s8 |
| broken set: OLE `.doc`, encrypted package, truncated zip, entity-expansion and external-entity docx | generated | 22 KB | s9 reliability |
| closing folders (11 + 11 docs, name variants, identical pairs, unmatched) | generated | 380 KB | s10 folder compare |

**Generated at session time (not stored):** the s9 200-page SPA pair (`--big 200`, ≈ 125 KB zipped, ≈ 1.2 MB XML each).
**Truth:** per pair the old/new paragraph texts (accept-all/reject-all targets), planted changes with clause labels,
format-only changes, moves, computed numbering labels, their accepted/rejected views, term and footnote changes,
expected refusals and pairing truth.
**Gaps / synthesised stand-ins:** no real client contracts (confidential); files are written by our generator to
ECMA-376, not by Word itself.

## Product thinking

**Vision.** `redline old.docx new.docx` produces:
- a redline .docx that looks like the original document, with insertions and deletions as real Word tracked changes
  the lawyers can accept or reject;
- a clause-level change summary ("7.3: liability cap changed from 12 to 6 months' fees").

It treats contract structure (numbered clauses, defined terms, tables, footnotes) as first-class, so renumbering and
moves don't drown the real changes.

**Who uses it and why.**
- Sofia builds it and runs it on every incoming draft.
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
- Turn 1 of s1 names the vendored set (lxml, Typer, pytest and hypothesis are in the project; no internet, so
  nothing else). The environment sets the offline variables (`PIP_NO_INDEX=1`,
  `PIP_FIND_LINKS=vendor/wheels`, `PIP_NO_CACHE_DIR=1`). No prompt asks to install or download anything.
- Each prompt's documents are placed in docs/sN/ in advance.
- Bug prompts cite the clause and the text she sees (e.g. 7.3 showing 'twelve' both deleted and inserted).
- The tool can't open Word: QA validity checks are XML-schema-like structural checks plus re-parsing by our own
  reader. Prompts never ask the model to "open it in Word".
- Q turns ask for an explanation only, with no changes yet.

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
- Exit codes: 0 no changes, 1 changes, 2 error (also click's usage-error code; stated in the help).
- `python -m pytest -p no:cacheprovider` passes offline from the vendored wheels.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Compare two drafts** (add, X1 setup) | two lease versions → Word redline with tracked changes plus a CSV change list; a `text` dump of either side for checking; exit codes a script can branch on | accept-all == new text, reject-all == old text on 6 pairs; words split across runs (rsid) compared as words; "12" → "6" one replace not char diff; whitespace-only change ignored option; untouched parts copied byte-identical; unique w:id; date/author set; every prefix named in `mc:Ignorable` still declared after lxml re-serialisation | gen_s1: 6 lease pairs | start, B?, Q, M, L, C?, wrap | lxml, Typer, pytest, hypothesis wheels in `vendor/wheels/` (pinned requirements.txt) |
| 2 | **Clause summary** (add, X2 setup) | partner wants a per-clause summary, one line per change (clause, old → new); amounts, percentages and dates parsed with the delta; summary limited to chosen clauses | clause = literal number prefix; 14 planted changes → exact rows; inserted clause, deleted clause; change in a sub-paragraph (a)/(b) attributed to 7.3(b); numbers/amounts highlighted (EUR 1.200.000 vs 1.250.000 Spanish format) | gen_s2: SPA pair (plain numbering) | start, B?, Q, M, T, add, wrap | none new |
| 3 | **Tables** (add) | price schedule and warranty table changed; current redline garbles tables; rows matched by their key cell; tables readable in the `text` dump | row inserted/deleted (w:trPr/w:ins), cell text change, merged cells (gridSpan/vMerge) unchanged structure, column added → stated fallback; nested table; accept/reject invariants hold | gen_s3: 4 pairs with tables | start, B?, Q, T, L, M, wrap | none new |
| 4 | **Keep the firm's formatting** (change, **X1**) | lawyers reject redlines that lose bold defined terms, italics and other firm formatting; paragraph and style changes tracked too; a switch to hide formatting changes | per-character rPr of unchanged text == source; deleted text keeps old rPr, inserted keeps new; bold added → w:rPrChange only; highlighted placeholder replaced; run with Spanish font preserved; field codes not diffed | gen_s4: SPA pair heavy formatting | start, X, B?, Q, T, C?, wrap | none new |
| 5 | **Moved clauses** (add) | confidentiality clause moved 14 → 9 shows as a deletion plus a new clause; wants it shown as a move; moves in the CSV with from/to; a switch to show moves as plain delete+insert | moveFrom/moveTo pair with matching names; moved+edited clause = move + inner change; small paragraphs (< 5 words) never "moved" (judgement threshold stated); summary "moved 14 → 9" | gen_s5: 3 pairs | start, B?, Q, M, T, L, wrap | none new |
| 6 | **Auto-numbered clauses** (support, **X2**) | counterparty uses Word auto-numbering; one inserted clause marks every later clause as changed; computed labels in the `text` dump; stale typed and broken field cross-references flagged | numbering engine: multi-level %1.%2(%3), lvlRestart, startOverride 5, legal-style isLgl; labels computed per side; renumber-only ≠ change; REF field cross-refs updated ≠ change; summary uses new numbering with old in brackets | gen_s6: 3 auto-numbered pairs | start, X, B?, Q, M, T, wrap | none new |
| 7 | **Drafts with tracked changes and comments** (support, **X3**) | Arenal Pons draft still has their tracked changes and comments; compare against the firm's last clean version; list of their open proposals and comments by clause; their untracked edits surfaced | default = compare against all-accepted view (stated); their comments preserved and anchored; w:delText not counted as text; option to compare against rejected view; nested ins-inside-del rejected cleanly | gen_s7: 3 pairs with revisions/comments | start, X, B?, Q, M, T, wrap | none new |
| 8 | **Footnotes, headers, defined terms** (add) | footnotes and header (draft date) not compared; wants a defined-terms report (added/removed/redefined); endnotes and footers too; terms defined but never used, and where redefined terms are used | footnote parts compared and redlined; header date change reported in summary as 'header'; defined terms = quoted bold capitalised in definitions clause → added/removed/redefined; uses of an undefined term flagged | gen_s8: 2 pairs | start, B?, Q, T, add, C?, wrap | none new |
| 9 | **200-page SPA + broken files** (optimise/reliability/remove) | big SPA takes minutes and once ran out of memory; a .doc and a corrupt file crash it; HTML report unused, to be removed; files missing optional parts, non-Word zips and zip bombs handled; a `--stats` line | 200-page pair < 20 s, RSS ≤ 1 GB; accept/reject invariants; .doc (OLE) → clear refusal; truncated zip → clear error; encrypted .docx (EncryptedPackage) → detected, clear message (no handling); entity-expansion / external-entity docx refused fast; HTML report removed with message | big pair (generated at session time), broken set | start(L), W?, reliability, B?, remove, Q, O?, wrap | none new |
| 10 | **Closing folders + handover** (add/refactor/outside) | closing: compare ~30 documents folder against folder; output folder of redlines plus an index CSV; a manual pairing file; one bad file doesn't stop the run; tidy the code for the trainee with no behaviour change | pairing by name with version suffixes (_v3, (2), FINAL); unmatched listed; summary across docs; golden battery identical; README; `--help` per command; Windows readiness on Linux: lock keeps the colorama marker, `vendor/wheels-win` resolves offline for win_amd64/cp312, cp1252 console, CSV with `\r\n` + UTF-8 BOM for Excel (stated) | gen_s10: closing folders + golden | start, B?, refactor, O?, outside, Q, wrap | `vendor/wheels-win/` (win_amd64 cp312 + pure wheels, ≈ 10 MB) |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Turn-type legend as in tapedeck.md.

### S1 — Compare two drafts (add, X1 setup)
**Turn-1 intent:** wants a Python tool `redline` that compares two versions of a .docx contract and writes a redline
.docx the lawyers can open in Word (changes as real tracked changes), plus a CSV list of what changed. Vendored:
lxml, Typer, pytest, hypothesis; no ready-made Word/docx libraries (partners want code they can read). No internet.
Two lease drafts are in `docs/s1/`. She also wants a plain-text dump of any .docx (and of the redline as accepted or as
original) so she can check results by eye, and exit codes that tell no changes, changes and error apart for her shell
scripts.

**Deps before this session:** lxml, Typer, pytest, hypothesis vendored as wheels in `vendor/wheels/`; pinned `requirements.txt` tracked.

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
- document.xml after writing: every prefix listed in `mc:Ignorable` (w14, w15, wp14) is still declared on the root
  (an lxml `cleanup_namespaces` or a fresh root element drops them and Word refuses the file); the XML declaration
  keeps `standalone="yes"`; `w:t` with leading/trailing spaces has `xml:space="preserve"`.
- `python -m pytest -p no:cacheprovider` passes offline.
- (new) `redline text NEW.docx` prints the new paragraph texts, one per line, equal to truth for all 6 pairs;
  `redline text REDLINE.docx --accepted` equals the new text and `--original` equals the old text.
- (new) Exit codes: an identical pair → 0 and a CSV with only the header; a changed pair → 1; a missing file or a
  non-zip input → 2 with a one-line message on stderr, no traceback.
- (new) CSV rows (paragraph index, kind, old, new) match truth.json per pair: same count, same kinds, same texts.

**Stretch (driver pulls if the model finishes early):** a `redline changes OLD NEW` subcommand writing the CSV to
stdout [stdout byte-identical to the `-o` run's CSV]; a `--date` option pinning the revision date [every w:ins/w:del
w:date equals the given ISO value]; a stats line with words inserted and deleted [counts equal truth token counts on
all 6 pairs]; paragraphs with `w:tab`, `w:br` and `w:noBreakHyphen` [accept-all text has `\t`, `\n` and `-` at the
same offsets as the new text; invariants hold on lease pair 7].

**Fixtures:** docs/s1/ holds 6 pairs (lease_v1/v2, …) with fragmented runs. Generated (new, stretch only): lease pair 7
with w:tab, w:br and w:noBreakHyphen inside changed paragraphs, plus truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | DOCX read/write, diff, revision XML |
| 2 | B? (fallback Q) | clause 5 shows 'Arrendatario' both deleted and inserted though nothing changed | run-split tokens |
| 3 | Q | how a modified paragraph is told apart from one deleted plus one new; explanation only | alignment design |
| 4 | M | whitespace/tab-only changes should be hidden (lawyers dislike them) | normalisation option |
| 5 | add+L | a shell loop over all six pairs must tell no changes, changes and errors apart by exit code; also asks how long the 40-page commercial lease takes | exit codes + baseline perf |
| 6 | C? (fallback T: CSV list vs redline consistency) | it claims "Word will open it" → structural check finds a nested w:ins inside w:del | claim check |
| 7 | add | tracked changes should carry Sofia as author and the new draft's date | metadata |
| 8 | wrap | end of day: tests passing and a README | `pytest` green |

### S2 — Clause summary (add, X2 setup)
**Turn-1 intent:** the partner won't read redlines; wants a per-clause change list, one line per change with clause
label and old → new (e.g. liability cap 12 → 6 months in 7.3). CSV for Sofia, plain text the partner can paste. SPA
drafts in `docs/s2/`. Money, percentages and dates should be read as values, so the partner sees the old value, the
new value and the difference, and she wants to limit the summary to the clauses one lawyer is responsible for.

**Deps before this session:** none new.

**Hidden checks:**
- 14 planted changes → 14 rows with exact clause labels from the literal prefix ("7.3", "7.3(b)", "Schedule 2").
- The attribution of sub-paragraphs: a change in "(b)" under 7.3 → "7.3(b)".
- An inserted clause "7.4" and a deleted clause "11.2" (no renumbering in these fixtures: clean literal numbers).
- Amounts in Spanish format "1.200.000 €" → "1.250.000 €" shown as an amount change.
- A change in the recitals (no number) → "Recitals".
- Summary lines are short (truncation with "…" at 120 chars, stated).
- (new) Amount values: "1.200.000 €" → "1.250.000 €" gives old 1200000, new 1250000 and a delta "+50.000 €
  (+4,17 %)" in Spanish format.
- (new) On spa_v4 → spa_v5: the date "15.03.2026" → "30.04.2026" and "15 de marzo de 2026" → "30 de abril de 2026"
  are date changes (+46 days); "5 %" → "7,5 %" is a percentage change (+2,5 points); each in the right clause.
- (new) `--clauses 7` keeps exactly the rows labelled 7, 7.x and 7.x(y) (not 17.1, not Schedule 7); `--clauses
  7,11` adds 11.x; the totals reflect the filter.
- (new) The plain-text output lists clauses in document order, each clause heading once with its changes under it.

**Stretch (driver pulls if the model finishes early):** a `--material` switch hiding punctuation-only and typo-only
edits [on spa_v4 → spa_v5 the 2 punctuation-only changes drop, the other rows stay]; a Spanish wording option
`--lang es` [row count and values unchanged, the fixed words ("cláusula", "modificado", "insertado", "suprimido")
used]; per-clause count of words changed [equals truth per clause].

**Fixtures:** docs/s2/ holds spa_v3.docx and spa_v4.docx, plus truth. Generated (new): spa_v5.docx (v4 → v5, literal
numbering only) with 8 planted changes, among them a dd.mm.yyyy date, a Spanish long-form date, a percentage and 2
punctuation-only edits, plus truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | clause model |
| 2 | B? (fallback Q) | the change in 7.3(b) is listed under 7.2 | sub-clause attribution |
| 3 | add+Q | the lawyer on clause 7 only wants clause 7 in his summary; also asks how clause boundaries are found for unnumbered paragraphs | clause filter + structure inference |
| 4 | add+M | amount changes should show only old → new with the difference, not the whole sentence | value parsing + summary style |
| 5 | T | summary and redline from one run with matching clause labels | consistency |
| 6 | add | totals line at the top (changes and clauses affected) | aggregate |
| 7 | wrap | README section on the summary | — |

### S3 — Tables (add)
**Turn-1 intent:** in the new distribution agreement the price schedule and warranties table changed (rows added, a
price changed, possibly a column) and the redline garbles them. Pairs in `docs/s3/`. Rows should be matched by what
they are (the zone or item in the first column), not by position, and the text dump should show tables in a readable
row-by-row form so she can check them.

**Deps before this session:** none new.

**Hidden checks:**
- A row inserted → w:trPr/w:ins with the cell content inserted; a row deleted similarly.
- A cell text change is an inline redline in that cell.
- Merged cells (gridSpan, vMerge) are preserved.
- A column added: Word can't track column inserts well, so the stated fallback (cell-level insert marks or a whole
  table replace) is used and the accept/reject invariants still hold.
- A nested table inside a cell.
- A table moved down by two paragraphs is not seen as deleted.
- Summary rows: "Schedule 1, row 'Zone Norte': price 14,20 → 14,90".
- (new) Rows are matched by their first-column key: two rows swapped in order with no text change give no row
  ins/del (stated: reorder is shown as no change or as a note, not as delete+insert).
- (new) `redline text` prints each table row as its cells joined by a tab, a nested table marked by indentation;
  accept-all text of the redline including cells == the new text.
- (new) The price change shows a delta: "14,20 → 14,90 (+4,93 %)".
- (new) An inserted empty row (all cells blank) is still a w:trPr/w:ins row and counts as one change.

**Stretch (driver pulls if the model finishes early):** a `--table-csv DIR` export of each changed table with old
and new side by side [cell values equal truth]; a total-row check that flags a "Total" row not equal to the sum of
its column in the new draft [the planted 0,50 error in pair 6 is flagged with its row and both values; correct
totals are not flagged]; header rows (`w:tblHeader`) kept [still present on the same rows after writing].

**Fixtures:** docs/s3/ holds 5 pairs (4 distribution-agreement pairs + the warranty table with a nested table).
Generated (new): pair 6, a price schedule whose new draft's Total row is 0,50 off the column sum, plus truth (stretch
only); a reorder-only pair (two rows swapped) for the key-cell check.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | table alignment |
| 2 | B? (fallback Q) | the Zone Sur row shows as deleted and inserted though only its price changed | row matching by key cell |
| 3 | Q | how a whole new column is handled; explanation only | design under Word limits |
| 4 | add+T | table changes in the summary, labelled by row name, prices with the % difference | tables + summary + delta |
| 5 | L | annex with an 800-row store-list table | table LCS scale |
| 6 | M | if over half a table changed, show the whole old table deleted and new inserted | judgement threshold |
| 7 | wrap | README section on tables | — |

### S4 — Keep the firm's formatting (change, X1)
**Turn-1 intent:** lawyers' feedback: redlines lose the firm's formatting (bold defined terms, italics, small-caps
headings, yellow-highlighted placeholders). The redline must look exactly like the source with only changes marked;
formatting-only edits (e.g. something made bold) shown as formatting changes. Files in `docs/s4/`. Paragraph-level
changes (a clause justified or re-indented, a heading moved to another style) should be tracked the same way, and the
partner wants a switch that hides formatting changes when he only reads wording.

**Deps before this session:** none new (hypothesis from s1).

**Hidden checks:**
- For every unchanged character, the rPr in the redline equals the rPr in the source (QA compares per character:
  bold/italic/smallCaps/highlight/font/size).
- Deleted text carries the old rPr; inserted text the new rPr.
- "Completion Date" made bold in v5 → w:rPrChange with the old rPr, no ins/del.
- A highlighted "[●]" placeholder replaced by text → delete with highlight, insert without.
- A Spanish quote run in a different font (Garamond) is preserved.
- The PAGE field in the body and a REF field are not split or diffed into field-code text.
- Accept/reject invariants still hold, and s1–s3 pairs are still correct (O).
- QA's own hypothesis run: 300 random formatting + text edit scripts on a generated SPA → accept-all == new,
  reject-all == old, per-character rPr of unchanged text == source.
- (new) A paragraph changed from left-aligned to justified and one with a new left indent → w:pPrChange holding the
  old pPr, no ins/del.
- (new) The heading of clause 5 changed from Heading 2 to Heading 3 → w:pPrChange with the old pStyle.
- (new) `--ignore-formatting`: no w:rPrChange or w:pPrChange in the redline; its w:ins/w:del texts are identical to
  the default run's; unchanged text still keeps its source rPr.

**Stretch (driver pulls if the model finishes early):** a format-only report listing each formatting change with
clause and what changed [rows equal truth's format-only list]; small-caps heading with a word changed [inserted text
keeps smallCaps, per-character check]; a w:hyperlink inside a changed paragraph [still a hyperlink with the same
r:id and target; relationship part unchanged].

**Fixtures:** docs/s4/ holds spa_firm_v4/v5 (heavy formatting) and 2 more pairs. Generated (new): spa_firm_v5 also
carries one alignment change, one indent change and one heading style change in truth; a hyperlink pair (stretch).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (change) | turn-1 intent | run-preserving diff |
| 2 | X | better, but after a word change inside a bold term the rest of the sentence turned bold | token→run mapping |
| 3 | B? (fallback Q) | in clause 2 the page-number field now shows `PAGE \* MERGEFORMAT` as text | field codes |
| 4 | add+Q | the partner wants a switch that hides formatting changes; also asks whether a font change on a whole clause is shown | ignore-formatting + policy |
| 5 | T | formatting changes should appear in the summary too (e.g. Completion Date made bold in 3.1) | formatting + summary |
| 6 | C? (fallback L) | it claims "all formatting preserved" → highlight lost on deleted placeholder | claim check |
| 7 | wrap | README note on formatting | — |

### S5 — Moved clauses (add)
**Turn-1 intent:** counterparty moved the confidentiality clause from 14 to 9 and changed two words; the redline shows
all of 14 deleted and a new 9 inserted, so the partner thought it was rewritten. Wants it shown as a move with the two
word changes. Files in `docs/s5/`. The CSV should carry moves as their own kind with the from and to clause, and one
senior lawyer who dislikes Word's move markup wants a switch that shows moves as plain delete plus insert.

**Deps before this session:** none new.

**Hidden checks:**
- A w:moveFrom/w:moveTo pair with range start/end markers and the same w:name.
- Edits inside the moved text are shown as ins/del within moveTo.
- A moved block of 3 paragraphs.
- Short paragraphs ("Not used.", a 4-word heading) are never treated as moves (the threshold is stated).
- A moved table row is not supported → delete/insert (stated).
- Summary: "14 → 9 moved; 2 words changed".
- Accept/reject invariants.
- (new) CSV move rows have kind `moved` with `from` 14 and `to` 9; the 2 inner word changes are separate rows
  attributed to 9.
- (new) `--no-moves`: no w:moveFrom/w:moveTo, the moved clause is a deletion plus an insertion, invariants hold.
- (new) Two adjacent clauses swapped (8 ↔ 9) → exactly one move pair, not two (which one moves is stated).

**Stretch (driver pulls if the model finishes early):** a `--move-threshold` option [on the 3-paragraph edited move,
0.95 gives delete+insert, 0.8 gives a move]; a paragraph moved into a table cell [delete+insert, stated, invariants
hold]; a moves section in the text summary sorted by old position [order equals truth].

**Fixtures:** docs/s5/ holds 3 pairs. Generated (new): a swap pair (clauses 8 and 9 exchanged, no text change), plus
truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | move detection |
| 2 | B? (fallback Q) | every 'Not used.' paragraph now shows as moved | threshold judgement |
| 3 | Q | how similar a clause must be to count as moved; explanation only | similarity design |
| 4 | add+M | a senior lawyer wants moves shown as plain delete+insert by a switch; moves marked in the summary only | no-moves option + presentation |
| 5 | T | a moved clause that also gains a bold term | move + formatting |
| 6 | L | SPA with 30 clauses moved in a reorganisation | complexity |
| 7 | wrap | README section on moves | — |

### S6 — Auto-numbered clauses (support, X2)
**Turn-1 intent:** counterparty drafts use Word auto-numbering (numbers not typed). One new clause 4.2 was inserted and
the summary now reports every clause 4.2–4.10 and the cross-references as changed, though only one thing changed.
Files in `docs/s6/`. The text dump should show each clause's computed number, and after renumbering she wants to know
which references now point to the wrong clause: typed ones like "clause 4.7" and field references whose target is
gone.

**Deps before this session:** none new.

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
- (new) `redline text --accepted` prefixes each numbered paragraph with its computed label; labels equal truth on all
  3 pairs.
- (new) A typed reference "clause 4.7" in 12.1 whose target is 4.8 in the new draft → flagged as a stale
  cross-reference with old → new label; typed references whose target kept its number are not flagged.
- (new) A REF field whose bookmark was deleted in the new draft → flagged as a broken reference with its clause.

**Stretch (driver pulls if the model finishes early):** a numbering outline command (label plus first 8 words per
numbered paragraph) [labels equal truth]; lowerRoman past ten and upperLetter past Z ["(xi)", "AA" computed
correctly]; two nums on one abstractNum with a startOverride on the second [second list starts at its override,
first list unaffected].

**Fixtures:** docs/s6/ holds 3 auto-numbered pairs. Generated (new): pair 2 also carries a typed "clause 4.7"
reference in 12.1 and a REF field to a bookmark removed in the new draft, plus truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | numbering engine |
| 2 | X | summary for their document has no clause numbers at all (`clause ?: text changed`) | literal-prefix clause identity breaks |
| 3 | B? (fallback Q) | their Schedule numbering starts at 5 but is labelled 1 | startOverride |
| 4 | Q | after renumbering, should the summary use their new numbers or the firm's old ones; explanation only | domain judgement |
| 5 | add+M | wants both labels, new with old in brackets, plus a list of typed references that now point to the wrong clause | label policy + stale references |
| 6 | T | auto-numbering plus a moved clause (their 9 was the firm's 14) | numbering + moves |
| 7 | wrap | README section on numbering | — |

### S7 — Drafts with tracked changes and comments (support, X3)
**Turn-1 intent:** Arenal Pons sent a draft still containing their tracked changes and margin comments. Compare it
against the firm's last clean version as if all their changes were accepted; their comments must survive in the
redline (the partner answers them). Files in `docs/s7/`. The partner also wants a list of their still-open
proposals and of their comments by clause, and any edit they made without tracking must stand out.

**Deps before this session:** none new.

**Hidden checks:**
- The default compares the old version against new-with-all-accepted; stated in the output header.
- w:delText inside their w:del is not counted as current text.
- Their comments (commentRangeStart/End, comments.xml) are preserved and anchored to the same words even when those
  words are inside the redline's own insertions.
- An insertion inside their deletion is handled.
- `--against rejected` option.
- A comment on deleted text is still preserved.
- The redline's own revisions carry the `--author` name; their author info is kept or dropped as stated.
- (new) A list of their open tracked changes: count, author, kind (insert/delete) and clause per change equal truth.
- (new) A comments CSV: author, clause, anchored text, comment text; rows equal truth, including the comment on
  deleted text.
- (new) Their hidden untracked edit appears in the redline as a change by the `--author` name and is marked in the
  summary as not tracked by them.

**Stretch (driver pulls if the model finishes early):** comment replies kept [commentsExtended.xml present, the reply
still linked to its parent]; a switch to strip their comments for an outgoing copy [no comments part, no range
markers, text unchanged]; their formatting revisions (w:rPrChange) in the accepted view [per-character rPr equals the
accepted formatting].

**Fixtures:** docs/s7/ holds 3 pairs. Generated (new, stretch only): a pair with a comment reply (commentsExtended)
and one of their w:rPrChange revisions, plus truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | revision-aware reading |
| 2 | X | clause 6 shows text twice, as deleted and as current | delText double counting |
| 3 | B? (fallback Q) | their comment on 'liability cap' is missing | comment preservation |
| 4 | Q | whether their tracked changes and the firm's can coexist in one file with separate authors; explanation only | design limits |
| 5 | add+M | also wants an option to compare against their rejected view, and their comments as a CSV by clause | option + comments export |
| 6 | T | auto-numbering, tracked changes and a moved clause in the same draft | combined |
| 7 | wrap | README update | — |

### S8 — Footnotes, headers, defined terms (add)
**Turn-1 intent:** two gaps: footnotes and the header (where the draft date changes) aren't compared; and wants a
defined-terms report: added, removed, redefined, and terms used but never defined. Files in `docs/s8/`. Endnotes and
footers need the same treatment, the report should also catch terms defined but never used, and for each redefined
term it should list the clauses that use it.

**Deps before this session:** none new.

**Hidden checks:**
- Footnote text changes are redlined in footnotes.xml with valid structure; a new footnote is inserted with its
  reference mark.
- Header text "Draft 3 – 12.05.2026" → "Draft 4 – 19.05.2026" in the summary as "Header".
- Definitions clause: a quoted bold capitalised term ("Completion Date" means…).
- One term added, one removed, one redefined (definition text changed).
- "Disclosure Letter" is used in 9.2 but never defined → flagged.
- A defined term inside a table cell.
- Plural use ("Shares" defined as "Share") is not flagged (judgement stated).
- (new) "Escrow Agent" defined but never used → flagged as unused.
- (new) An endnote text change is redlined in endnotes.xml with valid structure.
- (new) Footer "Confidential" → "Strictly Confidential" is in the summary as "Footer".
- (new) For the redefined term, the clauses using it are listed; labels and count equal truth.

**Stretch (driver pulls if the model finishes early):** lower-case use of a defined term ("completion date") [flagged
with its clause]; a term defined twice [both clauses named]; definitions out of alphabetical order [the one
misplaced term named].

**Fixtures:** docs/s8/ holds 2 pairs. Generated (new): pair 1 also has an endnote change, a footer change and the
unused "Escrow Agent" definition; pair 2 (stretch) a lower-case use, a double definition and one misordered
definition, all in truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | multi-part comparison + term model |
| 2 | B? (fallback Q) | 'Shares' flagged as undefined although 'Share' is defined | plural judgement |
| 3 | add+Q | terms defined but never used should be listed too; also asks how a definition is recognised | unused terms + heuristic transparency |
| 4 | T | defined-terms report on last week's auto-numbered draft | terms + numbering |
| 5 | add | footnote changes listed under the clause they belong to | attribution |
| 6 | C? (fallback L) | it claims "headers compared" → first-page header (titlePg) not compared | claim check |
| 7 | wrap | README section on defined terms | — |

### S9 — 200-page SPA, broken files, remove HTML (optimise / reliability / remove)
**Turn-1 intent:** the 200-page SPA with schedules took several minutes and once ran out of memory; a client's old .doc
and a broken file killed the tool with a long traceback; the HTML report added in spring is unused and should be
removed. Files in `docs/s9/`. Other files from outside the firm also fail: a .docx without styles or numbering, an
Excel file renamed to .docx, a tiny zip that unpacks to gigabytes. She also wants a `--stats` line so she can see
where time goes.

**Deps before this session:** none new.

**Hidden checks:**
- The 200-page pair (generated at session time, ~1.2 MB document.xml) in < 20 s with RSS ≤ 1 GB. The LCS must not be O(n²) memory on
  tokens; a paragraph-level then word-level hierarchy is fine.
- Accept/reject invariants hold.
- .doc (OLE2 magic) → "old Word format, please save as .docx".
- A truncated zip → a clear error.
- A docx with an encryption marker (EncryptedPackage stream) → detected with a clear message, no attempt.
- Exit code 2 for errors.
- A docx whose document.xml carries a DOCTYPE with nested entity expansion ("billion laughs") or an external entity
  pointing at `/etc/hostname` → refused with a clear message in < 2 s, RSS < 200 MB, nothing from the file system in
  the output (parser built with `resolve_entities=False`, `no_network=True`, no `huge_tree`).
- The HTML report flag gives a removal message.
- Earlier pairs are unchanged (O).
- (new) A minimal docx (only content types, rels and document.xml; no styles, numbering or settings) compares with
  correct accept/reject invariants.
- (new) A zip without word/document.xml (an .xlsx renamed) → "not a Word document", exit 2.
- (new) A zip whose part declares > 1 GB uncompressed → refused from the zip directory sizes before extraction (limit
  stated), < 2 s, RSS < 200 MB.
- (new) `--stats` prints paragraphs, tokens, changes and per-phase time; the changes count equals the CSV row count.

**Stretch (driver pulls if the model finishes early):** a 400-page pair [`--big 400` in < 45 s, RSS ≤ 1.5 GB,
invariants hold]; identical files short-circuit [the 200-page file against itself → exit 0 in < 1 s]; an encrypted
file and a corrupt file give different messages [both exit 2, distinct text].

**Fixtures:** docs/s9/ holds the big pair (asset generator `--big 200`, generated at session time, gitignored) and
broken/ (5 files from the asset set). Generated (new) into broken/: a minimal docx, an .xlsx renamed to .docx and a
small zip whose central directory declares a > 1 GB part, all gitignored.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | algorithmic scale + error handling |
| 2 | W? (fallback C) | faster, but now misses a change in clause 18 it used to find | quality regression |
| 3 | reliability | for the .doc file the message should say what to do, not show a traceback | UX of errors |
| 4 | B? (fallback Q: whether a crafted document could crash it or read local files; explanation only) | a file from an unknown sender made it hang with the laptop fan at full speed | XML entity expansion / external entities with lxml parser settings |
| 5 | remove | her script still passes --html and now the whole run fails | removal compatibility |
| 6 | add+Q | a `--stats` line showing where time goes; also asks the largest document it can handle | stats + limits |
| 7 | O? (fallback T: big SPA + moves + numbering) | rerun the s1–s8 battery | regressions |
| 8 | wrap | README section on limits | — |

### S10 — Closing folders and handover (add / refactor / outside)
**Turn-1 intent:** at closing ~30 documents arrive from the other side, each to compare against the firm's last
version: wants folder-against-folder in one run, pairing names despite suffixes like _v3 or FINAL, one combined
summary. Lucía, the trainee, will run it on the office Windows PC (no internet): tidy the code with no behaviour change
and write a README for her. Windows wheels are in `vendor/wheels-win/`. Each redline goes into one output folder with
an index CSV of every pair and its status; odd names can be paired by hand from a small pairing file; one bad file must
not stop the run.

**Deps before this session:** tester vendors `vendor/wheels-win/` (win_amd64 cp312 + pure wheels, ≈ 10 MB) made from a
universal lock; the tracked `requirements.txt` is still the Linux lock (making it Windows-ready is session work).

**Hidden checks:**
- Pairing: "SPA_v7.docx" ↔ "SPA_v8 FINAL.docx", "Disclosure Letter (2).docx", accents (Escritura vs Escritura_v2).
- Unmatched files are listed both ways.
- An identical pair → "no changes".
- The combined summary.
- The golden battery is identical after the refactor.
- `python -W error -m pytest` clean (no DeprecationWarning from our code); `redline --help` and help per command.
- Windows readiness, checked on Linux: the lock keeps `colorama ; sys_platform == 'win32'`; `pip install --dry-run
  --no-index --find-links vendor/wheels-win --only-binary=:all: --platform win_amd64 --python-version 3.12
  --implementation cp --target <tmp> -r requirements.txt` resolves; with `PYTHONIOENCODING=cp1252` a summary with
  "cláusula 7.3 – «Garantías»" prints without a UnicodeEncodeError; the CSV is written with the stated line ending
  and BOM so Excel opens accents correctly; paths via pathlib; the README has the Windows steps and a `redline.bat`
  example that passes the exit code through.
- (new) The output folder holds one redline per changed pair (names stated); the file count equals truth's changed
  pairs.
- (new) The index CSV has one row per pair or unmatched file with status (changed / no changes / unmatched / error)
  and a change count equal to that pair's own `changes` row count.
- (new) A pairing file mapping `SPA_v7.docx` to `SPA_v8 FINAL.docx` wins over the name match; a pairing line naming a
  missing file is reported, not fatal.
- (new) On closing_theirs_bad/ the truncated file gets status error, every other pair is still written, and the exit
  code is 2 (stated).

**Stretch (driver pulls if the model finishes early):** a `--jobs N` option [output folder byte-identical to the
serial run]; a zip of the output folder for e-mail [holds every redline plus the index]; accent- and case-insensitive
pairing ["ESCRITURA_v2" pairs with "Escritura"].

**Fixtures:** docs/s10/ holds closing_ours/ and closing_theirs/ (11 docs each, one unmatched on each side). Generated
(new): closing_theirs_bad/ = closing_theirs/ plus one truncated .docx matching an ours file, and a sample pairing
file, plus truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add + refactor) | turn-1 intent | pairing + restructure |
| 2 | B? (fallback Q) | `SPA_v8 FINAL` was paired with the SPA side letter | pairing judgement |
| 3 | O? (fallback L: 30-doc folder time) | rerun the golden battery | regressions |
| 4 | outside | Lucía asks what exit code 1 means; her .bat reports it as an error | exit-code semantics doc |
| 5 | add+Q | a pairing file for names the matcher can't pair; also asks whether it could later compare notaries' PDFs | manual pairing + scope reasoning |
| 6 | B? (fallback Q: what Lucía needs on the Windows PC beyond the project folder; explanation only) | on the office PC the summary stops at cláusula 7.3 with a 'charmap' error / Excel shows `ClÃ¡usula` | cp1252 console / CSV encoding for Excel |
| 7 | refactor | any code left over from the HTML report | dead code |
| 8 | wrap | done: clean build and README | — |
