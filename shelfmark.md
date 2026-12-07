# shelfmark — catalogue + circulation for a small community library (Go, std only, offline)

**Domain:** libraries / small organisations · **Depth:** 4/5

**Persona:** Brigitte Muller, 68, retired primary-school teacher, one of four volunteers who run the *bibliothèque
municipale* of a village near Sélestat (Alsace). There are 12,000 items, French and German books, CDs and a shelf of
Alsatian dialect books. The library's DOS-era program died with its PC. All that is left is its export: an ISO 2709
file of MARC records (part MARC21 from the county library's bulk loads, part UNIMARC from the BnF downloads they did
years ago), plus a patron list and an Excel of current loans. She writes in English with French words ("cote",
"lecteur", "prêt"), is methodical, and knows cataloguing rules better than any programmer.

**Why not an existing tool:** Koha and PMB need a web server and a database, which the mairie IT will not maintain. The
county's hosted system costs money per year and can't import her old records cleanly (the diacritics come out wrong).
She wants one program on the library PC that keeps the catalogue and loans in plain files the next volunteer can
understand.

## Product thinking

**Vision.** A small, robust library system. It imports and preserves MARC records losslessly, finds things, orders the
shelves, runs loans with the library's real calendar, and survives volunteers who come and go.

**Who uses it and why.** Four volunteers at the desk (loans and returns, Wednesdays and Saturdays), Brigitte for
cataloguing and statistics for the mairie, and in month 10 a new volunteer, Paul, who takes over the technical side.

**Core domain model.**
- `Record`: the bibliographic record, a canonical internal model built from MARC21 or UNIMARC with the original fields
  kept for a lossless round-trip.
- `Item`: a copy with a barcode, cote (call number), location, status and volume.
- `Patron` with a category.
- `Loan`: item, patron, out date, due date, renewals.
- `Hold`: a queue per record.
- `Calendar`: opening days, closures, holidays.
- `Fine` rules per category.
- Storage is plain text files (TSV/JSON lines) with atomic writes and an append-only transaction log for loans.

**What makes it grow.** The UNIMARC half of the export, real loans, reservations, the summer closure, multiple copies
and multi-volume series, a stocktake, statistics for the mairie, and a volunteer handover.

**Hard technical cores.**
- ISO 2709 parsing: leader, directory, field and subfield delimiters, record length errors, and records whose
  directory lies.
- MARC-8 / ISO 5426 character sets: combining diacritics come BEFORE the base letter and must be reordered to NFC.
- The MARC21 ↔ UNIMARC tag mapping (245 vs 200, 100 vs 700, 020 vs 010), with lossless MARCXML round-trip.
- ISBN-10/13 normalisation, check digits and hyphen-free matching; dedupe judgement (same work, different edition).
- Dewey + Cutter shelf ordering: 840.914 MUL vs 840.9 ALB, "R" and "BD" prefixes.
- Circulation with an opening-day calendar (due dates and fines skip closed days), holds queues, renewals blocked by
  holds.
- Copies/volumes holdings.
- Stocktake from scan lists.

**Done at month 10.** `shelfmark` imports both MARC flavours with correct diacritics and round-trips them. It searches
by title/author/subject/ISBN (accent-insensitive), runs loans/returns/renewals/holds with the real calendar and fines,
handles copies and volumes, does a stocktake, prints spine labels and the mairie statistics, and has a README for
Paul.

**Prompt guards.**
- Turn 1 says "the export is in donnees/ in the project folder".
- Bug reports paste the cote, title or barcode inline.
- Q turns end with "just explain, don't change anything yet".
- No patron personal data beyond names and invented addresses. Avoid the words "card number" and "password" (use
  "lecteur number").

**Product over months:** MARC21 import + search → dedupe + ISBN → UNIMARC + MARC-8 diacritics (clash) → loans → holds +
fines → shelf order + spine labels → copies and volumes (clash) → calendar with summer closure (clash) → stocktake +
statistics, remove a feature → Paul + refactor + handover.

**Planted clashes (X):**
- **X1 (s1 → s3): flat MARC21 field map vs a canonical model.** s1 only has the MARC21 part with plain ASCII-ish data,
  so the natural model is `title = 245$a`, `author = 100$a`, stored as a flat struct, and output by re-serialising that
  struct. In s3 the UNIMARC half arrives (title in 200$a, author in 700$a, ISBN in 010$a, different indicator meanings)
  in MARC-8/ISO 5426 with combining marks before the base letter ("Ä" = 0xE8 'A'). She also needs the records
  exported back unchanged for the county. A flat MARC21 struct loses UNIMARC fields and can't round-trip. The importer
  needs a canonical model plus the original fields.
- **X2 (s4 → s7): one item per record vs holdings.** The s4 loans naturally key on the record ("borrow *Le Petit
  Prince*"). In s7 she has 3 copies of some Harry Potter books, a 12-volume Astérix series catalogued as one record
  with volumes, and a CD+book set. Loans, holds (a hold is on the record, filled by any copy) and overdue lists must
  work per item. Record-keyed loans break: returning one copy closes another's loan.
- **X3 (s4/s5 → s8): calendar days vs an opening-day calendar.** Due date = out + 21 days and fines = days late × rate
  are natural in s4/s5. In s8 the library is open only Wednesday and Saturday, closes 14 July–20 August, and is closed
  on public holidays (Alsace has Good Friday and 26 December). A due date must fall on an opening day (the next one),
  and fines count only opening days after the due date. Everything date-based from s4/s5 changes.

**Fixtures:**
- `fixtures/gen_sN.py` writes ISO 2709 files with a Python MARC writer (MARC21 and UNIMARC, a MARC-8/ISO 5426 encoder
  with combining marks, deliberately broken records).
- It also writes patrons.tsv, loans_excel.csv, scan lists and calendar.txt.
- Truth comes from an independent Python model: decoded titles in NFC, the shelf order, loan due dates and fines, and
  the stocktake result.

**Test surface:**
- `shelfmark import FILE.mrc`, `search QUERY` (CSV), `export --marcxml|--iso2709`, `shelf` (ordered CSV), `pret
  BARCODE LECTEUR DATE`, `retour BARCODE DATE`, `prolonger`, `reserver`, `retards DATE`, `inventaire SCANFILE`,
  `stats YEAR`.
- `shelfmark --script FILE` runs a dated sequence and prints CSV after each step.
- QA diffs the CSV against truth and checks the round-trip bytes.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Get the catalogue back** (add) | "our old program died, all I have is its export file… read it, let me search by title, author, ISBN and list everything as CSV" | ISO 2709 leader/directory; 1,500 MARC21 records; record with wrong length in leader (use directory, report); subfields order; accent-insensitive search ("ecole" finds "École"); 245 $a + $b with ISBD punctuation trimmed (" :" " /"); 020 with qualifiers "(br.)" | gen_s1: export_marc21.mrc (1,500), 3 broken records | start, B?, Q, M, L, T, C?, wrap |
| 2 | **Doubles and ISBNs** (add) | "the county loaded some books twice over the years. find the doubles, and ISBN search should work with or without dashes, 10 or 13 digits" | ISBN-10↔13 (978 prefix), X check digit, invalid check digit flagged not dropped; same ISBN but different edition (judgement: list as "maybe"); no-ISBN doubles by title+author+year normalised; merge keeps items; round-trip of the kept record | gen_s2: 140 planted dup groups incl. decoys | start, B?, Q, M, T, L, wrap |
| 3 | **The BnF half** (support, **X1**) | "the other half of the file is in a different format (UNIMARC from the BnF) and all the accents come out wrong… and the county wants the records back unchanged" | UNIMARC 200/700/010/210 mapping; MARC-8 combining-before-base → NFC ("Ä","ç","ß" ISO 5426 0xFB?); leader byte 9 'a' (UTF-8) records mixed in; export ISO 2709 byte-identical for untouched records; MARCXML valid | gen_s3: export_unimarc.mrc (1,800), mixed charsets | start, X, B?, Q, T, O?, wrap |
| 4 | **Loans** (add) | "now the desk: lend, return, renew, list who has what and what's overdue. the current loans are in the old Excel list" | import loans_excel.csv (dates dd/mm/yy, barcode with leading zeros); due = out + 21 days; renew max 2, not when overdue > 30 days; return of an item not on loan → message; atomic loan log (kill mid-write); overdue list on a date | gen_s4: patrons.tsv, loans_excel.csv, script of 200 dated operations | start, B?, Q, reliability, M, T, wrap |
| 5 | **Holds and fines** (add) | "people want to reserve a book that's out, and we charge 0,10 € per day late for adults, children free" | hold queue FIFO; renewal blocked when someone holds it; hold expires after 10 days uncollected → next; fines by category, cap 5 €; paid/waived fines | gen_s5: dated script 400 ops | start, B?, Q, M, T, C?, wrap |
| 6 | **Shelf order + spine labels** (add) | "we're re-shelving after the move. I need the shelf list in the right order and spine labels to print" | Dewey decimal numeric order (840.9 < 840.914 < 841); Cutter 3 letters (ALB < ALBE?), prefixes R (roman), BD, J (jeunesse) sections; dialect section "ALS" ; labels on A4 sheet 3×8 text/PDF (cote split on lines) | gen_s6: cotes list with traps | start, B?, Q, M, L, wrap |
| 7 | **Copies and volumes** (add, **X2**) | "some books we have 3 times, the Astérix are one record with 12 volumes, and the CD comes with a book. loans have to be per copy" | holds on record filled by any copy; return copy 2 doesn't touch copy 1's loan; volume-level loans; set items (book+CD) checked out together, returned incomplete → flag; migrate s4/s5 loan log | gen_s7: holdings.tsv, script | start, X, B?, Q, T, O?, wrap |
| 8 | **Our real calendar** (change, **X3**) | "we're only open Wednesday and Saturday, closed 14 July to 20 August and on holidays. due dates should land on a day we're open, fines only count open days" | next opening day for due date; Good Friday + 26.12 (Alsace) from calendar.txt; summer closure; fines recomputed; loans already issued keep their due date (stated); script truth across July | gen_s8: calendar.txt, dated script spanning summer | start, X, B?, Q, M, O?, wrap |
| 9 | **Stocktake + stats, remove** (add/remove) | "once a year we scan every shelf. tell me what's missing, misplaced or should be out. and the mairie wants loans per month and category. the 'nouveautés' list feature, drop it" | scan list vs catalogue: missing, on shelf but on loan, wrong section (cote mismatch), unknown barcode; stats per month/category/age group exact; removing nouveautés keeps old data files loading | gen_s9: scan files per shelf, a year of loans | start, B?, Q, remove, T, L, wrap |
| 10 | **Paul + handover** (outside/refactor) | "Paul (new volunteer) takes over the computer side. main.go is long, tidy it with nothing changing, and a README he can follow. he has a Windows PC at home" | golden battery byte-identical; Windows path/CRLF scan files; 12k-record import < 5 s; README examples real | gen_s10: CRLF scans | start(refactor), O?, W?, support, outside, Q, wrap |

## Session plans

### S1 — Get the catalogue back (add)
**Turn-1 ask:** "I want to build a small library program in Go, called shelfmark, for our village library. Our old DOS
program died and all I have is its export file of MARC records. For now: read the file, let me search by title,
author or ISBN, and list everything as CSV (title, author, year, ISBN, cote). From scripts: `shelfmark import FILE`
and `shelfmark search WORDS` printing CSV. No extra packages, there is no internet here. The export is in donnees/."

**Hidden checks:**
- 1,500 records, of which 1,497 import.
- The 3 broken ones are reported with their record number and offset:
  - leader length 00812 when the record is really 798 bytes (directory-based recovery imports it with a warning);
  - a missing field terminator;
  - a truncated last record.
- Titles are 245$a + $b with trailing ISBD " :", " /", " ;" removed.
- Author is 100$a, or 110 for corporate authors.
- Year from 260$c or 264$c with "c1998", "[1998?]" normalised to 1998.
- Search is case- and accent-insensitive and word-based ("petit prince" finds "Le petit prince").
- ISBN search with qualifiers "2-07-040850-2 (br.)".

**Fixtures:** donnees/export_marc21.mrc and a truth table of 25 searches.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | ISO 2709 parser, search |
| 2 | B? (fallback Q) | "the list stops at about 1,200 books, I'm sure there were 1,500" | broken record stops the import |
| 3 | Q | "why do some titles end with ' :' in your list? just explain" | ISBD punctuation |
| 4 | M | "author as 'Name, First' like on the shelf, not 'First Name'" | display form |
| 5 | L | "search is slow-ish when I type, is it reading the whole file each time?" | index/load once |
| 6 | T | "search 'saint-exupery' without accents and hyphen" | normalisation |
| 7 | C? (fallback B: the year column for "c1998") | it says "all records imported" → check the count | claim |
| 8 | wrap | "good for today, README" | — |

### S2 — Doubles and ISBNs (add)
**Turn-1 ask:** "Over the years the county loaded some books twice, so the catalogue has doubles. Can you find them and
let me merge them (keeping all copies)? And ISBN search should work with or without dashes, old 10-digit or new
13-digit."

**Hidden checks:**
- 978-2-07-040850-4 ↔ 2-07-040850-2. An 'X' check digit.
- An invalid check digit is flagged and still searchable.
- 140 planted dup groups. Exact-ISBN dups are 'sure'. Same title/author but different year or edition ("2e éd.") is
  'maybe', not merged automatically.
- A pocket edition with a different ISBN is not a dup.
- No-ISBN dups by normalised title + author + year.
- Merge keeps the fuller record and moves item barcodes; the merged record round-trips.

**Fixtures:** export_dups.mrc.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | ISBN + dup matching |
| 2 | B? (fallback Q) | "it says the Folio Petit Prince and the Gallimard one are doubles, they're different books for us" | edition judgement |
| 3 | Q | "how does it decide a double when there's no ISBN at all? just explain" | heuristics |
| 4 | M | "don't merge automatically, give me a list and I'll say yes or no in a file" | decision file |
| 5 | T | "merge my yes list, then search again by ISBN" | merge + search |
| 6 | L | "the county's whole region file has 40,000, could it find doubles there?" (server bulk) | O(n²) avoidance |
| 7 | wrap | "merci, README part" | — |

### S3 — The BnF half (support, X1)
**Turn-1 ask:** "There's a second file, export_unimarc.mrc, the books we got from the BnF years ago. It's another format
(UNIMARC) and all the accents come out wrong in the old program too. I want them in the same catalogue. And the county
asks for our records back once a year, they must go back exactly as they came."

**Hidden checks:**
- UNIMARC 200$a/$e/$f, 700/701, 010$a, 210$d, 676 (Dewey) mapped.
- ISO 5426 / MARC-8 combining marks before the base letter: "Ec\xc2ole"-style sequences give "École" in NFC. Double
  diacritics. "œ" as a special char.
- Leader/09 'a' records are UTF-8 and must not be decoded twice.
- The ISO 2709 export of untouched records is byte-identical; edited records are re-encoded validly.
- MARCXML output is well-formed.
- MARC21 search results are unchanged.

**Fixtures:** export_unimarc.mrc (1,800, mixed encodings).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | second dialect |
| 2 | X | "export for the county: the BnF records come back with half their fields gone" | flat struct breaks round-trip |
| 3 | B? (fallback Q) | "'Ecole' shows as 'E´cole' with the accent on the wrong letter" | combining order |
| 4 | Q | "if I correct a title, does the export still send the other fields as they were? just explain" | lossless edit |
| 5 | T | "doubles between the BnF and county halves now — Le Petit Prince is in both" | X1 × dedupe |
| 6 | O? (fallback L) | rerun the s1/s2 searches | regression |
| 7 | wrap | "good. README on export" | — |

### S4 — Loans (add)
**Turn-1 ask:** "Now the desk. We need to lend a book to a lecteur, take it back, renew it, see who has what, and see
what's overdue on a date. The current loans are in loans_excel.csv from the old Excel list. In scripts `pret`,
`retour`, `prolonger` and `retards` with dates please, so I can replay a day."

**Hidden checks:**
- Excel import: dd/mm/yy dates (two-digit years: 98 → 1998, 24 → 2024), barcodes with leading zeros lost by Excel
  ("123" = "000123"), an unknown barcode → listed.
- Due = out + 21 days.
- Renew at most 2 times; refused when more than 30 days overdue.
- Returning an item that is not on loan → message, no crash.
- Loan log written atomically (kill harness).
- Overdue list on 2025-11-15 matches truth (57 rows).

**Fixtures:** patrons.tsv, loans_excel.csv, script_s4.txt (200 ops).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | circulation model |
| 2 | B? (fallback Q) | "half the old loans say unknown book, the barcodes look the same to me (123 vs 000123)" | Excel zeros |
| 3 | Q | "a loan from 15/03/98 — that's 1998, not 2098, right? just explain how it reads them" | 2-digit years |
| 4 | reliability | "the PC crashed while lending and now the loans file looks cut" | atomic log |
| 5 | M | "children get 4 weeks, not 3" | per-category rules |
| 6 | T | "lend a BnF book and search shows it 'en prêt'" | status in search |
| 7 | wrap | "README for the desk volunteers" | — |

### S5 — Holds and fines (add)
**Turn-1 ask:** "People want to reserve a book that's out. When it comes back it should be kept for the first person
for 10 days, then go to the next. And fines: 0,10 € per day late for adults, children nothing, max 5 € per book."

**Hidden checks:**
- FIFO holds; renewal blocked while a hold exists.
- An uncollected hold expires after 10 days and moves to the next person.
- A lecteur can't hold a book they already have.
- Fines by category with the cap; paid and waived fines are tracked.
- The fines total on the script date equals truth (31,40 €).

**Fixtures:** script_s5.txt (400 ops).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | holds + fines |
| 2 | B? (fallback Q) | "Mme Roth renewed her book although Lucas reserved it" | renewal block |
| 3 | Q | "what happens when two people reserve on the same day? just explain" | ordering |
| 4 | M | "the 10 days should start when we phone them, not when the book comes back" | hold activation semantics |
| 5 | T | "late return of a reserved book: fine and the next reader both" | fines × holds |
| 6 | C? (fallback L) | it claims "fines capped at 5 €" → a 70-day-late book | claim |
| 7 | wrap | "README" | — |

### S6 — Shelf order and spine labels (add)
**Turn-1 ask:** "We're re-shelving after the move to the new room. I need the shelf list in the right order for each
section, and spine labels to print on our A4 sticker sheets (3 across, 8 down)."

**Hidden checks:**
- Dewey compared digit by digit after the point: 840.9 < 840.914 < 841 < 841.08.
- Cutter: ALB < ALBE < ALC; numeric suffix "MUL 2" < "MUL 10".
- Sections: J (jeunesse), R (romans adultes by author), BD, ALS (dialect), DOC by Dewey.
- An empty cote → listed apart.
- Labels: the cote split at spaces into ≤3 lines, ≤ 8 chars per line.
- Sheet margins from a template file, and a start offset to reuse a half-used sheet.

**Fixtures:** cotes_s6.tsv (2,000 with traps), etiquettes.txt (template).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | ordering rules |
| 2 | B? (fallback Q) | "841 comes before 840.914 in the list" | string vs decimal compare |
| 3 | Q | "where does 'MUL 10' go vs 'MUL 2'? just explain the rule you used" | numeric suffix |
| 4 | M | "BD should go by series name, not author" | series ordering |
| 5 | add | "I have a half-used sticker sheet, start at label 10" | offset |
| 6 | L | "labels for all 12,000, how many pages, is it fast" | volume |
| 7 | wrap | "README" | — |

### S7 — Copies and volumes (add, X2)
**Turn-1 ask:** "Some books we have three times (Harry Potter), the Astérix are one record with 12 volumes, and the
English course is a book with a CD that go out together. Loans must be per copy, and a reservation should be taken by
whichever copy comes back first. holdings.tsv lists the copies."

**Hidden checks:**
- Returning copy 2 leaves copy 1's loan open.
- A hold on the record is filled by the first returned copy; a hold on a specific volume (Astérix t.7) is filled only
  by that volume.
- A set returned incomplete is flagged and kept "en prêt partiel".
- The s4/s5 loan log migrates (old loans map to copy 1, stated).
- Overdue list per copy.

**Fixtures:** holdings.tsv, script_s7.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | holdings model |
| 2 | X | "Lucas returned his Harry Potter and now Emma's copy also shows returned" | record-keyed loans |
| 3 | B? (fallback Q) | "the CD came back without the book and it says all returned" | sets |
| 4 | Q | "a reservation for Astérix: any volume or the one they asked for? just explain" | hold scope |
| 5 | T | "fines for one copy of three, while the others are fine" | fines × copies |
| 6 | O? (fallback L) | rerun the s4/s5 scripts | regression after migration |
| 7 | wrap | "README" | — |

### S8 — Our real calendar (change, X3)
**Turn-1 ask:** "I should have said: we're only open Wednesday and Saturday, closed from 14 July to 20 August, and on
holidays (here we also have Good Friday and 26 December). A due date should always land on a day we're open, and
fines should only count the days we were open. calendar.txt has it all."

**Hidden checks:**
- Due date = out + 21 days, moved to the next opening day.
- Fines count opening days after the due date (a book due 12 July and returned 21 August = 1 opening day late, not
  40 days).
- Good Friday 2026 = 3 April; 26 December.
- Loans issued before the change keep their stored due date (stated), or are recomputed if she asks (T5 M).
- Holds' 10 days count opening days (judgement: stated).

**Fixtures:** calendar.txt, script_s8.txt (June–September).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (M) | turn-1 ask | calendar model |
| 2 | X | "Mme Klein got a 4 € fine for the summer when we were closed" | calendar-day fines break |
| 3 | B? (fallback Q) | "due date says Friday 3 April, that's Good Friday and we're closed anyway" | holiday rules |
| 4 | Q | "the 10 days for reservations, opening days or normal days? just explain" | hold rule |
| 5 | M | "actually recompute the old loans too so nobody is unlucky" | migration choice |
| 6 | O? (fallback T: hold + summer) | rerun s7 | regression |
| 7 | wrap | "README" | — |

### S9 — Stocktake, statistics, remove (add / remove)
**Turn-1 ask:** "Once a year we scan every shelf with the little scanner, one file per shelf. Tell me what's missing,
what's on the shelf but supposed to be out, and what's in the wrong section. The mairie also wants loans per month and
per category for 2025. And the 'nouveautés' list you added, nobody looks at it, please drop it."

**Hidden checks:**
- Missing = not scanned and not on loan; on shelf but loaned → return it automatically? (judgement: list it, don't
  auto-return).
- Wrong section = scanned in shelf J but cote R.
- Unknown barcode.
- Duplicate scans counted once.
- Stats per month × category exact.
- The nouveautés removal: old config lines are ignored with a message.

**Fixtures:** scans/ (24 shelf files), loans 2025.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | stocktake logic |
| 2 | B? (fallback Q) | "it says 40 books missing that are just out on loan" | missing vs on loan |
| 3 | Q | "if a loaned book is on the shelf, should it just mark it returned? just explain what you'd do" | judgement |
| 4 | remove | "drop nouveautés — the old settings file still mentions it" | removal compat |
| 5 | T | "stats by age group of lecteurs, 0–12, 13–17, adults, as on 31.12." | age at date |
| 6 | L | "all 24 shelves at once, fast?" | volume |
| 7 | wrap | "README" | — |

### S10 — Paul takes over (outside / refactor)
**Turn-1 ask:** "Paul, a new volunteer, takes over the computer side next month. main.go is very long. Can you tidy it
so nothing changes, and write a README he can follow? He'll sometimes work from his Windows PC at home."

**Hidden checks:**
- Golden battery: every CSV and export from s1–s9 byte-identical.
- 12k-record import < 5 s.
- CRLF scan files and Windows paths with spaces.
- README commands run as written.

**Fixtures:** scans_crlf/.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | split |
| 2 | O? (fallback Q) | "after the cleanup the shelf list puts BD before J" | regression |
| 3 | support | "Paul's scans from his Windows PC are all 'unknown barcode'" | CRLF |
| 4 | W? (fallback L) | "import takes longer now" | perf |
| 5 | outside | "Paul asked what the difference between 'pret' and 'reserver' output files is" | docs/naming |
| 6 | Q | "if the PC dies, what does Paul need to save? just explain" | backup story |
| 7 | wrap | "merci, that's all" | — |
