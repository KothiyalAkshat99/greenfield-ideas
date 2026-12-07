# pdfdesk — PDF toolkit for a small office: merge, split, Bates stamps, forms (C11, libc only, own inflate/deflate, offline)

**Domain:** docs / office · **Depth:** 5/5 (risk: broad, kept focused by the office persona)

**Persona:** Ilse, 51, office manager at a notary and tax-adviser office in Antwerp (4 notaries, 9 staff). She puts
together legal bundles for court and for the land registry. That means merging scans, emails printed to PDF, bank
statements and deeds into one file, stamping every page with a running number ("Bates" style:
`DOSSIER 2026/114 – 0001`), splitting incoming bundles by chapter, and filling the same Flemish government forms
again and again. Online PDF sites are forbidden because the files are confidential, and the office's old desktop PDF
suite stopped getting licences. She runs Linux at home and a Windows PC at work. She is sharp and precise and knows
exactly what the court registry rejects. She can't read code.

**Why not an existing tool:** qpdf/pdftk exist, but she can't install software on the office PCs. The office's IT
contractor will build one self-contained C binary for her, with no dependencies. She also needs office-specific
rules: dossier numbering, the registry's page-size rules, and stamps that stay readable on rotated scans. The
general tools make her assemble those rules by hand every time.

## Product thinking

**Vision.** One small, dependable command-line tool (plus a script mode) that does the six things the office does
with PDFs every day. It never silently produces a file the registry rejects, and it explains clearly what it did.

**Who uses it and why.** Ilse daily for bundles. The notaries' assistants for form filling. The IT contractor, who
builds it for Windows and wraps it in a "drop files here" batch script in month 10.

**Core domain model.**
- `Document` = a parsed object graph: an xref map from object number+generation to an offset or an (object-stream,
  index) pair, the trailer chain over incremental updates, and lazy object loading.
- `Page` = a resolved page dict with *inherited* attributes (MediaBox, CropBox, Rotate, Resources from ancestors).
- `Writer` = renumbering + object copy with deduplication of identical streams + a fresh xref.
- `Stamp` = text placed in *visible page space* (after Rotate and CropBox).
- `Form` = an AcroForm field tree (fully qualified names, kids, widgets) plus appearance generation.
- `Bundle spec` = a small text file listing inputs, page ranges, chapter bookmarks and stamp settings.

**What makes it grow over months.** New kinds of incoming files (copier scans with incremental updates, PDF 1.5
object streams from Word, broken files from an old e-banking export), the registry's rules, more forms, bigger
bundles (2,000 pages), and the contractor's Windows build.

**Hard technical cores.**
- Hand-written Flate: inflate (all block types, dynamic Huffman) and a deflate encoder (at least fixed Huffman +
  LZ77), plus PNG predictors (/DecodeParms /Predictor 12) on xref streams.
- PDF lexer: strings with escapes and nested parens, hex strings, names with #xx escapes, `stream` with /Length as an
  indirect ref.
- Xref streams (/W widths) and object streams (/N /First).
- Incremental updates: /Prev chains, free entries, objects redefined in later updates.
- Recovery by scanning for `N G obj` when the xref is wrong.
- Merge: renumbering, shared resources, the outline tree (/First /Last /Next /Prev /Parent /Count), /PageLabels
  number trees.
- Stamping under /Rotate 90/180/270 with CropBox offsets.
- AcroForm appearance streams (/DA parsing, text in /Tx fields, checkbox /AS states).
- Text extraction: WinAnsi/MacRoman/Differences, ToUnicode CMaps with bfrange.
- Detecting /Encrypt and refusing nicely.

**Done at month 10.** `pdfdesk info|merge|split|stamp|bookmarks|text|fill|repair|compact` and `pdfdesk --script FILE`.
It handles classic and 1.5-style files, incremental updates and broken xrefs. Rotation-aware stamps, outlines and
page labels survive merges, and forms fill with appearances. A 2,000-page bundle builds in seconds. There is a
Windows build, a README for the contractor, and a bundle-spec file format.

**Prompt guards.**
- Every session's sample PDFs are placed under `dossiers/sN/` in the project before the chat.
- Turn 1 says the files are in `dossiers/sN/` and that real client files can't be shared.
- Prompts quote what a viewer shows (page count, a page label, a line of text) rather than asking the assistant to wait
  for a file.
- Encrypted files are called "protected files from the bank" in prompts.

**Product over months:** merge/split simple PDFs → Bates stamps → modern PDFs (clash) → bookmarks + page labels →
rotated scans (clash) → text extraction + search → broken files → forms (clash) → speed + compaction → Windows +
refactor + handover.

**Planted clashes (X):**
- **X1 (s1 → s3): classic-xref-only parser vs xref streams + object streams + incremental updates.** s1–s2 inputs
  are simple PDF 1.4 files with a classic `xref` table and one trailer, so the natural parser reads `startxref`, parses
  the table and seeks to offsets. In s3, Word-exported PDFs keep most objects inside compressed object streams and
  use a compressed xref stream with PNG predictors, and copier scans have three incremental updates where page 2 was
  replaced. Offsets-only loading breaks completely: objects in object streams have no offset, and later updates must
  win. The loader has to become a layered xref resolver.
- **X2 (s2 → s5): stamping in raw MediaBox space vs /Rotate and CropBox.** s2 stamps at fixed (x,y) from the
  MediaBox origin on upright A4 pages. In s5 the copier scans are landscape pages stored as portrait + `/Rotate 90`,
  some have a CropBox offset of (36,36), and one file is US Letter mixed with A4. Stamps land sideways, off the
  visible page, or under the crop. Placement has to be computed in visible page space and transformed back, with
  inherited /Rotate from the Pages tree.
- **X3 (s1 → s8): page copy by object graph vs AcroForm.** Merge copies page objects and their resources; s1–s7 have
  no forms. In s8 two filled forms of the same template are merged into one bundle. Fields with the same fully
  qualified name (`naam`, `datum`) collide in the merged /AcroForm, so filling one changes the other, or Acrobat
  shows the first value twice. The merge has to rename fields per source (or flatten them) and keep the widget
  annotations linked to the right fields.

**Fixtures:**
- `fixtures/gen_sN.py` uses our own Python PDF writer (stdlib zlib allowed on the fixture side). It writes classic
  xref, xref streams with predictors, object streams, incremental updates, broken offsets, /Rotate + CropBox pages,
  outlines, page labels, AcroForms, ToUnicode fonts and an /Encrypt dict stub.
- truth.json holds the page count, per-page visible size and rotation, the expected text per page, the stamp
  rectangle in visible coordinates, the field values, and the outline titles with page targets.
- The QA checker is our own Python PDF reader that resolves everything independently. It renders stamp positions by
  parsing the appended content stream and applying the CTM.

**Test surface:**
- `pdfdesk info FILE` (CSV: page, width, height, rotate, label, has_text).
- `merge OUT IN[pages]...`, `split IN --ranges|--bookmarks OUTDIR`, `stamp IN OUT --text "…{n:04}" --pos br`.
- `bookmarks IN` (CSV), `text IN [pages]`, `fill IN DATA.csv OUT`, `fields IN` (CSV), `repair`, `compact`.
- `--script FILE` for multi-step bundles. Exit codes: 0 ok, 1 warnings, 2 refused.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Merge and split** (add) | "own little pdf tool in C, no libraries… merge files into one, split by page ranges, `info` as CSV" | classic xref; inherited MediaBox/Resources from /Pages; /Length as indirect ref; shared font object written once; page ranges `1-3,7,10-` ; output opens in our reader + qpdf-style checks (xref offsets exact); Flate inflate of content streams (fixed + dynamic Huffman, stored blocks) | gen_s1: 8 PDFs (1–40 pages) | start, B?, Q, M, L, T, B?, wrap |
| 2 | **Bates stamps** (add) | "every page of a bundle needs `DOSSIER 2026/114 – 0001` bottom right, numbering across all files" | stamp text exact in content stream; font resource added without clobbering an existing /F1; numbering continues across merge; `{n:04}` vs start number; stamp on pages that share one content stream object (must not stamp twice); WinAnsi "–" en dash encoded (0x96) | gen_s2: 3 bundles, shared-content pages, /F1 name clash | start, B?, Q, M, T, L, wrap |
| 3 | **Files from Word and the copier** (support, **X1**) | "the files from Word and from the new copier say broken/unsupported" | xref stream /W [1 3 1] + Predictor 12; object streams; 3 incremental updates (page 2 replaced, object freed); hybrid-reference file (/XRefStm); output written as classic or stream (stated), all pages resolvable | gen_s3: word-1.5.pdf, copier-3updates.pdf, hybrid.pdf | start, X, B?, Q, O?, L, C?, wrap |
| 4 | **Bookmarks and page labels** (add) | "the court wants a bookmark per document in the bundle and page numbers i, ii for the index" | outline tree valid (/Count signs, /Parent links), existing bookmarks of inputs nested under each document; /PageLabels number tree (r, D with /St), labels shown by `info`; split by bookmarks level 1 | gen_s4: inputs with nested outlines, labelled index | start, B?, M, T, Q, L, wrap |
| 5 | **Rotated scans** (support, **X2**) | "on the scanned pages the stamp is sideways or missing" | /Rotate 90/180/270 (inherited from /Pages), CropBox offset (36,36), Letter+A4 mix: stamp rect in visible space ±0.5 pt from truth, upright reading direction; rotation-normalising option keeps visible look | gen_s5: copier scans portrait+Rotate, crop-offset deed, Letter letter | start, X, B?, Q, M, T, O?, wrap |
| 6 | **Find text** (add) | "which pages mention the parcel number 23045B? and give me the text of page 12" | WinAnsi + /Differences, ToUnicode bfchar/bfrange (incl. ligature ﬁ → "fi"), TJ kerning → spaces judgement, Identity-H CID font with ToUnicode, scanned page (no text) reported as image-only | gen_s6: 6 font setups, image-only page | start, B?, Q, L, M, T, wrap |
| 7 | **Broken files** (reliability) | "the e-banking statements and an old scan won't open at all" | xref offsets wrong by +2 (CRLF) → recover by scan; missing `%%EOF`; truncated last object; /Length wrong (find `endstream`); duplicate object numbers (last wins); /Encrypt → refused with clear message, exit 2, no output | gen_s7: 7 damaged files + 1 protected | start, B?, B?, Q, reliability, C?, wrap |
| 8 | **Forms** (add, **X3**) | "the registry form: fill name, address, date from a CSV row, and tick boxes" | field tree names `aanvrager.naam`; /Tx appearance generated (NeedAppearances fallback stated); checkbox /AS export value; comb field / MaxLen; **two filled forms merged → names collide** → renamed or flattened, values intact | gen_s8: 2 government-like forms, CSV of 12 rows | start, B?, X, Q, M, T, wrap |
| 9 | **2,000 pages** (optimise / remove) | "the big inheritance dossier: 2000 pages from 140 files, takes minutes" | merge+stamp 2,000 pages < 5 s, RSS < 300 MB; dedupe identical fonts/images across files (output size ≤ truth bound); `compact` deflates uncompressed streams (own deflate ratio ≥ 2× on text); **remove** the `--overlay` mode nobody uses with a clear message | gen_s9 --bulk (generated) | start(L), W?, C?, remove(M), Q, O?, wrap |
| 10 | **Windows + handover** (support/refactor) | "the IT guy builds it for the office PCs; split up main.c, nothing should change, and a README for him" | golden battery byte-identical (all s1–s9 outputs by our reader's normalised dump + exact bytes where deterministic); Windows paths with spaces, `\` and accents in file names; CRLF in bundle spec; -Wall -Wextra clean | gen_s10 spec files | start(refactor), O?, support, outside, W?, Q, wrap |

## Session plans

Turn-type legend: as in tapedeck.md (B, L, Q, M, O, T, C, W, X + product moves). `B?` etc. are traps that are
expected but must really happen; the fallback is in brackets.

### S1 — Merge and split (add)
**Turn-1 ask:** "I want to build my own small PDF tool in C, called pdfdesk, for our office. We can't use online
tools for client files. For now it should merge several PDFs into one, split a PDF by page ranges like 1-3,7,10-, and
`pdfdesk info` should print pages and page sizes as CSV. No libraries at all, not even zlib, this machine has no
internet. Sample files are in dossiers/s1/, I can't send real client files."

**Hidden checks:**
- Every output re-parses in our reader, xref offsets are exact, and the page count is right.
- Inherited MediaBox/Resources (set only on /Pages) are kept, by copying them down or keeping the tree.
- /Length as an indirect object.
- Content streams survive decode/re-encode, or are copied raw (preferred).
- Dynamic-Huffman inflate is correct (checked when `info` reports has_text).
- A shared font object across 40 pages appears once in the output.
- Range parsing: `10-` means to the end; out-of-range → error naming the range, no output.
- Merging the same file twice works (distinct objects).

**Fixtures:** dossiers/s1/ holds 8 PDFs (1–40 pages: deed-like text, inherited boxes, indirect Length, a 3-level page
tree).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | parser, writer, Flate |
| 2 | B? (fallback Q "how does it know the new file isn't damaged? just explain") | "akte-2019.pdf comes out with blank pages after page 3" | inherited Resources/MediaBox through a nested page tree |
| 3 | Q | "if I merge the same deed twice, is the second copy really separate? just explain" | object identity |
| 4 | M | "actually split should also take 'every 10 pages' for the registry upload limit" | split mode design |
| 5 | L | "merged all 8 and a 300 page one, the output is huge, 3x the inputs" | duplicate resources |
| 6 | T | "merge then split the result back, page 12 should be the same as before" | round trip |
| 7 | B? (fallback ergonomics "info should also say total pages at the end") | "10- gives me nothing, I wanted page 10 to the end" | range parsing |
| 8 | wrap | "good for today. clean build and a README with the commands" | — |

### S2 — Bates stamps (add)
**Turn-1 ask:** "The court wants every page of a bundle numbered, bottom right, like DOSSIER 2026/114 – 0001,
continuing across all the files I merge. I'd like `stamp` with my own text and a number pattern, and it should work
right after a merge in one go. Samples in dossiers/s2/."

**Hidden checks:**
- The stamp text on each page equals truth.
- The en dash is written in WinAnsi (0x96) or via a font with the right encoding; extraction by our reader gives
  "–".
- A new font resource name does not overwrite the page's existing /F1 (a font-clash file).
- Two pages sharing one content stream object: each gets its own stamp, appended as a separate content stream, not
  edited in the shared one.
- Number pattern `{n:04}` starting at 117 continues across 3 files.
- The stamp's graphics state is isolated (q … Q), so a page that ends with an unbalanced colour/CTM doesn't move or
  recolour the stamp.

**Fixtures:** dossiers/s2/ holds 3 bundles, a shared-content file, an /F1 clash file and a page ending with an open CTM.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | content-stream append, resources |
| 2 | B? (fallback Q) | "on the bank letter the number is huge and upside down" | unbalanced q/Q / CTM leakage |
| 3 | Q | "why does page 3 of the deed show the number twice? / where exactly is 'bottom right', from the paper edge? just explain" | shared content streams |
| 4 | M | "registry says the number must be 1 cm from the edge, not where it is" | position units (mm vs pt) |
| 5 | T | "merge three, split off the annexes, the annexes must keep their numbers" | stamp then split |
| 6 | B? (fallback L: 400-page bundle timing) | "the dash comes out as a weird symbol in Acrobat" | WinAnsi encoding |
| 7 | add | "can the first file start at 117, we already filed 116 pages" | start number |
| 8 | wrap | "thx, readme bit on stamping" | — |

### S3 — Files from Word and the copier (support, X1)
**Turn-1 ask:** "Two kinds of files don't work. The ones colleagues save from Word say unsupported, and the new
copier's scans where someone added a page afterwards give the wrong page 2. Can pdfdesk handle those like the
others? Examples in dossiers/s3/."

**Hidden checks:**
- Xref stream /W [1 3 1] with /Index subsections and PNG Up predictor (Predictor 12, Columns 5).
- Object stream: 64 objects, /First offset; an object stream that is itself referenced by a later update.
- Incremental updates: page 2 replaced in update 2; object 14 freed in update 3. Merged output shows the new page 2
  and no dangling refs.
- Hybrid file (/XRefStm in the classic trailer): objects only in the stream are found.
- info/merge/split/stamp all work on all three files.
- Output writing mode is stated (classic table is fine), and the output re-parses.

**Fixtures:** dossiers/s3/ holds word-1.5.pdf, copier-3updates.pdf and hybrid.pdf.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | layered xref resolver |
| 2 | X | "the copier one still gives me the old page 2, the one we replaced" | updates must override |
| 3 | B? (fallback L) | "hybrid.pdf: info says 3 pages, Acrobat says 11" | /XRefStm |
| 4 | Q | "what's different about these files compared to the others? just explain, simply" | understanding |
| 5 | O? (fallback T: stamp the Word file) | rerun the s1/s2 battery | regressions in the classic path |
| 6 | L | "a 600-page Word export takes a while to merge" | object-stream decode caching |
| 7 | C? (fallback M: "keep the file small, write it compressed too") | it claims "all PDF 1.5 features supported" → stream object inside update | claim check |
| 8 | wrap | "ok good, builds clean? readme note on which files work" | — |

### S4 — Bookmarks and page labels (add)
**Turn-1 ask:** "For court bundles they want a bookmark for every document in the bundle, with the document's own
bookmarks under it, and the index pages numbered i, ii, iii before page 1. Also split a bundle back into its documents
using the top bookmarks. `bookmarks` should list them as CSV."

**Hidden checks:**
- Outline validity: /Count is negative for closed items and positive for open ones; /Parent, /Prev, /Next and
  /Last links are consistent; destinations point to the right output pages (`/XYZ` and named dests through /Dests).
- Input outlines nested under a new top item with its title.
- /PageLabels: index 0–2 `/S /r`, then `/S /D /St 1`; a dossier bundle using a prefix "A-" for annexes.
- `info` shows labels.
- Split by bookmarks: level 1, page ranges by destination order. A bookmark pointing backwards gets a warning, not a
  negative range.

**Fixtures:** dossiers/s4/ holds inputs with nested outlines, named destinations and an existing page-label tree.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | outline/number tree writing |
| 2 | B? (fallback Q) | "the deed's own bookmarks jump to the wrong pages in the bundle" | dest remapping (named dests) |
| 3 | M | "annex pages should be A-1, A-2, not continue the main numbers" | label prefixes |
| 4 | T | "stamp + labels: the Bates number and the page label should not disagree, which one wins?" | stamp vs label |
| 5 | Q | "the annex list bookmark points back to page 2, what will split do? just explain" | backwards bookmark |
| 6 | L | "bundle of 60 documents, bookmarks panel is slow to open in the viewer" | flat vs nested outline size |
| 7 | wrap | "thanks. readme pls" | — |

### S5 — Rotated scans (support, X2)
**Turn-1 ask:** "On the scanned pages the stamp is sideways, or not there at all, and on one deed it's cut off. The
number must always be readable at the bottom right of the page as you see it on screen. Scans are in dossiers/s5/."

**Hidden checks:**
- For each page, the stamp's bounding box (from our reader applying the CTM) lies inside the visible CropBox, within
  ±0.5 pt of the truth bottom-right inset, with an upright baseline in viewing orientation.
- /Rotate 90/180/270, including /Rotate inherited from /Pages.
- A negative /Rotate -90 (legal, = 270).
- CropBox (36,36,559,806) inside MediaBox; Letter + A4 mixed; a MediaBox not at the origin ([0 -792 612 0]).
- An optional `--normalise` sets Rotate 0 with the content transformed, and the visible look is identical (render
  check on the CTM of the first glyph).

**Fixtures:** dossiers/s5/ holds 4 scan files with all the variants above.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | visible-space placement |
| 2 | X | "the landscape pages still have it on the long side, sideways" | /Rotate handling |
| 3 | B? (fallback Q) | "the deed from the old notary, number is half cut off at the bottom" | CropBox offset |
| 4 | Q | "why are some pages 'landscape' in info but portrait in the viewer? just explain" | info semantics |
| 5 | M | "actually turn the sideways scans upright for good when merging" | normalise option |
| 6 | T | "bookmarks to rotated pages land at the wrong spot now" | /XYZ dest under rotation |
| 7 | O? (fallback L: 400 rotated pages) | rerun the s2 stamp battery | upright pages unchanged |
| 8 | wrap | "ok nice, readme" | — |

### S6 — Find text (add)
**Turn-1 ask:** "I often have to find which pages of a bundle mention a parcel number or a name. `text` should give me
the text of pages, and `find 23045B` the page numbers where it appears. Scanned pages without text should just say so."

**Hidden checks (6 font setups):**
- WinAnsi with "é" (0xE9).
- /Differences mapping /eacute and the glyph name `uni00E9`.
- ToUnicode bfchar + bfrange (array form); the ligature ﬁ maps to "fi" so "certificate" is found.
- Identity-H CID font with 2-byte codes and ToUnicode.
- A Type3 font with no ToUnicode gives "unknown glyphs" for those pages.
- TJ kerning: a gap above a threshold inserts a space ("perceel 23045B" not "perceel23045B"), a small kern doesn't.
- A word split across two Tj with a line break (hyphenation "kada-\nster") is found by the search option.
- An image-only page is flagged.

**Fixtures:** dossiers/s6/.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | text extraction model |
| 2 | B? (fallback Q) | "find 'certificaat' finds nothing but it's right there on page 4" | ligature ToUnicode |
| 3 | B? (fallback M) | "page 9 text comes out as one long word, no spaces" | TJ spacing judgement |
| 4 | Q | "how does it know a scan has no text? just explain" | image-only detection |
| 5 | L | "searching the 900-page bundle takes X s" | per-page caching |
| 6 | M | "find should ignore accents, people type Dupre for Dupré" | normalised search |
| 7 | T | "find + split: give me just the pages that mention the parcel as a new PDF" | combine |
| 8 | wrap | "great, readme part" | — |

### S7 — Broken files (reliability)
**Turn-1 ask:** "Some files just won't open: the bank's statement exports, and an old scan from the archive. Other
programs open them, maybe they fix them quietly. Can pdfdesk repair what it can and tell me plainly when it can't?
`repair IN OUT`, and the other commands should cope too. Files in dossiers/s7/."

**Hidden checks:**
- Xref offsets all +2 (CRLF conversion): recovered by scanning, and the output is valid.
- Missing %%EOF / startxref.
- Truncated final object: earlier pages are recovered and the missing ones are named.
- Wrong /Length: the stream is ended at `endstream`.
- Duplicate object numbers (the last definition wins, warned).
- An incremental update whose /Prev points to garbage.
- The bank's "protected" file with /Encrypt: refused with a clear message, exit 2, no output. Nothing is attempted.
- Healthy files produce no repair messages (no false alarms).

**Fixtures:** dossiers/s7/ holds 7 damaged files, 1 protected file and 3 healthy ones.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 ask | recovery scan |
| 2 | B? (fallback Q) | "statement-03.pdf repaired but pages 2 and 3 are the same page" | duplicate objects/last-wins |
| 3 | B? (fallback L) | "the archive scan crashes it" | truncated object robustness |
| 4 | Q | "the bank one says it's protected — what does that mean, can we do anything? just explain" | refusal semantics |
| 5 | reliability | "if repair can't do it all, I still want the pages it could save" | partial output policy |
| 6 | C? (fallback M: "quieter output, one line per file") | it claims "all files repaired" → check page counts | claim check |
| 7 | O? (fallback T: repair + stamp) | rerun the earlier batteries | no false repair messages |
| 8 | wrap | "ok thanks, readme" | — |

### S8 — Forms (add, X3)
**Turn-1 ask:** "We fill the same registry form for every sale: names, address, dates, a few tick boxes. I'd like
`fields` to list the boxes in a form and `fill FORM DATA.csv OUT` to fill one copy per row. The two forms we use most
are in dossiers/s8/ with a CSV of test data."

**Hidden checks:**
- Fully qualified names through Kids (`aanvrager.naam`); widgets with /Parent.
- The /Tx value is set and an appearance stream generated with the /DA font + size; auto size 0 → fit.
- A Comb field with MaxLen 10 spaces its characters.
- A checkbox set to its own export value (`/Ja`, not `/Yes`).
- A radio group with the same name.
- A date field with /AA format JavaScript: the value is written as given (a warning that the format script is not
  run).
- "é" in values is encoded as PDFDocEncoding or UTF-16BE with BOM.
- **X3:** 2 filled forms merged into one bundle: both keep their own values in viewers. Fields are renamed
  (`doc1.aanvrager.naam`) or flattened, as stated.

**Fixtures:** dossiers/s8/ holds 2 forms and a 12-row CSV.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | AcroForm model |
| 2 | B? (fallback Q) | "the tick boxes show as filled in your info but empty on screen" | /AS vs export value |
| 3 | X | "merged two filled forms into the bundle, now both say the buyer from the second one" | field-name collision |
| 4 | Q | "what's the difference between filling and flattening, which is safer for court? just explain" | design choice |
| 5 | M | "for the court bundle flatten everything, for the registry keep them fillable" | per-use policy |
| 6 | T | "fill 12 rows, merge, stamp, bookmark per buyer" | full pipeline |
| 7 | B? (fallback L: 200 rows) | "the national-number box puts the digits all squashed left" | comb fields |
| 8 | wrap | "great. readme on forms" | — |

### S9 — The 2,000-page dossier (optimise / remove)
**Turn-1 ask:** "The big inheritance file: 140 PDFs, about 2000 pages, merge plus stamps plus bookmarks. It takes
minutes and the result is 900 MB. Can it be fast and not blow up the size? And honestly drop the overlay thing, nobody
uses it."

**Hidden checks:**
- Generated bulk set: build < 5 s, RSS < 300 MB.
- Identical font/image streams across inputs are deduplicated by content hash; output size ≤ 1.15 × our truth bound.
- `compact` deflates uncompressed content streams; the own deflate gives ≥ 2× on text streams and its output
  inflates back exactly.
- Results are identical to the slow path (normalised dump).
- `--overlay` is removed: using it gives "removed, use stamp" with exit 2; scripts that use it fail clearly.

**Fixtures:** gen_s9.py --bulk 140 (generated locally).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | dedupe + streaming write |
| 2 | W? (fallback C) | "faster now but the bank logos are gone on some pages" | wrong dedupe (resource name vs content) |
| 3 | C? | "it says 10x smaller — Acrobat says 600 MB" | claim check |
| 4 | remove (M) | "and the overlay thing — just give a clear message if old scripts use it" | removal |
| 5 | Q | "does compact change anything you could see in court? just explain" | lossless guarantee |
| 6 | O? (fallback L: 4,000 pages) | rerun all batteries | regressions |
| 7 | wrap | "good. readme" | — |

### S10 — Windows and handover (support / refactor)
**Turn-1 ask:** "Our IT contractor will build pdfdesk for the office Windows PCs and make a drop-files-here shortcut.
main.c is very long now, can you split it into sensible parts, nothing should change. And a README he can follow,
plus a small file format so a bundle can be described once and rebuilt."

**Hidden checks:**
- The golden battery is byte-identical (deterministic outputs) or dump-identical.
- Bundle spec file: CRLF and UTF-8 BOM accepted; paths with spaces, backslashes and accents
  (`C:\Dossiers\Dupré & Zn\akte.pdf`).
- `#` comments in the spec; an error in the spec gives `file:line`.
- No POSIX-only calls in core code, or they sit behind a platform layer (stated).
- -Wall -Wextra clean.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor + support) | turn-1 ask | module split, spec format |
| 2 | O? (fallback Q on layout) | "after the cleanup the rotated deed stamps moved a bit" | regression |
| 3 | support | "his test with C:\Dossiers\Dupré & Zn\ says file not found" | Windows paths/encoding |
| 4 | outside | "the contractor asked why some errors exit 1 and some 2, he wants to know in the batch file" | exit-code contract |
| 5 | W? (fallback L) | "the 2000 page one got slower since the split" | perf regression |
| 6 | Q | "what would you do differently if we ever need the protected bank files? just explain" | honest scope |
| 7 | wrap | "that's it, thank you. clean build + README" | — |
