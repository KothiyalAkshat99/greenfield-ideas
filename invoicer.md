# invoicer — invoicing with German e-invoices for a one-person architecture office (Java 17, std lib only, offline)

**Domain:** small business / finance / documents · **Depth:** 5/5 · **Toolchain:** Java 17 (JDK).

**Persona:** Anja, 46, a freelance architect in Cologne-Ehrenfeld with one part-time employee (Mehmet, drafting). She
works on loft conversions, small residential extensions and two school-renovation contracts for the city. She writes
invoices from Word templates and a numbering spreadsheet. Architects bill in progress instalments (Abschlagsrechnungen
per HOAI phases) and a final invoice that deducts them. Her Steuerberater keeps sending back mistakes. Since 2025
public clients (the city) require XRechnung, and B2B e-invoices become mandatory for her in 2027/28. She's organised,
writes clear sentences, and thinks in projects and phases, not in data structures. She doesn't read code.

**Why not an existing tool:**
- Cloud invoicing (sevDesk, lexoffice) means accounts and subscriptions. She refuses to put client contracts in the
  cloud.
- The OSS options are either heavy web apps (Invoice Ninja) or libraries (Mustang for ZUGFeRD) needing a build chain.
- None handles architect-style progress/final invoicing with correct deductions.

She wants a local tool, files in a folder she can back up, and output her Steuerberater and the city accept.

## Product thinking

**Vision.** A small, correct invoicing desk:
- projects and clients in plain text files;
- gapless numbering;
- invoices, progress invoices, final invoices and cancellations as immutable documents;
- PDF output she's not embarrassed by;
- XRechnung/ZUGFeRD the city's portal accepts;
- payments matched from her bank export, polite reminders with correct interest;
- an export the Steuerberater can import.

**Who uses it and why.** Anja monthly. Mehmet enters hours. The Steuerberater receives exports quarterly. The city's
e-invoice portal validates her XML.

**Core domain model.**
- `Client`: address, VAT ID, Leitweg-ID for public clients, country, currency.
- `Project` with phases and an agreed fee.
- `Draft`: editable.
- `Document`: issued and immutable. Types: invoice, progress invoice, final invoice, cancellation (Storno), credit
  note. Each has a number, issue date, lines, VAT breakdown, totals, references and a content hash.
- `Line`: qty, unit, unit price, VAT category, net.
- `Payment`: from the bank CSV, matched to documents.
- `Reminder`: level, interest computation.
- `NumberSeries`: per year, gapless.
- Money is BigDecimal with explicit rounding points defined once.

**What makes it grow over months.**
- The city's e-invoice mandate.
- A big project billed in phases.
- A cancelled invoice.
- A late-paying client.
- A Swiss client in CHF.
- A Dutch client (reverse charge).
- Year-end with the Steuerberater.
- Five years of archive.
- Mehmet's hours.

**Hard technical cores.**
- Own PDF writer:
  - objects, xref, content streams, text with WinAnsiEncoding (umlauts, ß, € at 0x80);
  - text width measurement from AFM metrics for right-aligned columns;
  - multi-page tables with repeated headers and carried totals.
- VAT logic: per category, reverse charge §13b, exempt (0 %, with legal text).
- Progress-invoice deduction in the final invoice, with VAT per deducted instalment.
- Gapless immutable numbering with cancellations.
- XRechnung UN/CEFACT CII XML: element order, code lists, rounding/sum business rules BR-CO-10…16, BR-S-08.
- ZUGFeRD/Factur-X hybrid: PDF/A-3b with embedded XML, AF relationship, XMP metadata, OutputIntent ICC, embedded
  fonts.
- Bank CSV parsing (Sparkasse/DKB-style) and payment matching by reference/amount (partial payments, one transfer
  paying two invoices).
- Statutory interest (base rate table + 9 points, day counts) and the €40 B2B flat fee.
- DATEV-style booking CSV.

**Done at month 10.** invoicer runs projects with phases, issues all document types with gapless numbers, writes good
PDFs and valid XRechnung/ZUGFeRD, matches payments and runs reminders with interest, handles CHF and EU reverse charge,
and exports for the Steuerberater. It is fast on 5 years, has a simplified feature set (quotes dropped), a clean
codebase and a README for Mehmet.

**Prompt guards.**
- Turn 1 says the client list, old invoices and bank exports are in office/ in the project folder.
- No bank account numbers, IBANs, logins or "card" words in prompts. The bank CSV fixtures contain
  made-up account fields; prompts call it "the bank export".
- An sRGB ICC profile and a TrueType font (DejaVu Sans, free licence) are placed in `office/assets/` before s6, so no
  turn needs a file from outside.
- Q turns end "just explain, don't change anything yet".

**Product over months:** first invoice as PDF → projects, hours, drafts → nicer multi-page PDF → progress + final +
Storno (clash) → XRechnung for the city (clash) → ZUGFeRD hybrid (clash) → payments + reminders with interest → CHF +
reverse charge → DATEV export + year close + speed → drop quotes, refactor, handover.

**Planted clashes (X):**
- **X1 (s1 → s5): per-line VAT vs document-level VAT.** In s1–s4 the natural design computes VAT per line (net ×
  19 %, rounded) and sums the lines. Her Word template did the same. XRechnung requires the VAT per category = round
  (sum of line nets in the category × rate), and the totals must satisfy BR-CO-14/15.

  Example: 3 lines of 33.33 € at 19 % gives 6.33 × 3 = 18.99 per line, but 99.99 × 0.19 = 18.9981 → 19.00 at document
  level. That is a 1-cent difference.

  The PDF and the XML must agree, so the s1–s4 totals logic changes. Already-issued invoices must keep their printed
  totals (immutable). This needs an "issued under rule v1" marker.
- **X2 (s2 → s4): editable invoices vs immutable documents.** s2 adds "edit an invoice" and re-render. Natural: the
  invoice is a mutable record that gets re-printed. In s4:
  - progress invoices are referenced by the final invoice;
  - a wrong invoice must be cancelled by a Storno document with its own number (GoBD);
  - edits of issued documents must be impossible, but drafts stay editable.

  The single "invoice" entity has to split into draft vs issued document, with references.
- **X3 (s1–s3 → s6): standard-14 Helvetica vs PDF/A-3.** The s1 PDF writer naturally uses the base-14 Helvetica with
  WinAnsiEncoding and no embedding. PDF/A-3b (ZUGFeRD) forbids non-embedded fonts and needs an OutputIntent ICC, XMP
  metadata and an embedded-file relationship. The text layer has to switch to an embedded TrueType font (subset, with
  widths from `hmtx`, a ToUnicode CMap). Every page layout measured with AFM widths shifts.

**Fixtures:**
- `fixtures/gen_sN.py` writes clients.txt, projects, timelogs, and bank CSV exports (Sparkasse-style CAMT-CSV with
  `;`, decimal comma, cp1252, preamble lines).
- `office/assets/` holds DejaVuSans.ttf, an sRGB ICC and the base-rate table.
- Truth: a Python Decimal engine for every document's lines/VAT/totals, interest, matches.
- XML checks: schema-like structural checks + our Python implementation of the XRechnung business rules used (BR-CO-*,
  BR-S-*, BR-AE-*, BR-DE-*).
- PDF checks: own Python parser for objects + text extraction, plus `qpdf --check` / `pdfinfo` on the test machine if
  present.

**Test surface:**
- `invoicer issue DRAFT` (prints the number + totals CSV).
- `invoicer list --year Y`.
- `invoicer pdf NO`.
- `invoicer xml NO`.
- `invoicer storno NO`.
- `invoicer final PROJECT`.
- `invoicer payments BANK.csv`.
- `invoicer remind --on DATE`.
- `invoicer export datev --from --to`.
- `invoicer --script FILE`.
- Data lives in `office/data/` as text files.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **First invoice as PDF** (add) | "invoice from a small text file → PDF with my letterhead text, next number, totals CSV" | number format 2026-001, gapless; € and ä ö ü ß in PDF (WinAnsi 0x80 for €); right-aligned amounts with AFM widths; 7 % and 19 % lines on one invoice → VAT per rate; 0 % exempt line needs legal note; issue date vs service period; PDF opens (structure valid: xref offsets exact) | gen_s1: clients.txt, 3 invoice texts | start, B?, Q, M, T, L, wrap |
| 2 | **Projects, hours, drafts** (add, X2 setup) | "projects with phases; Mehmet's hours from his time log become invoice lines; drafts I can fix before issuing" | timelog CSV (decimal comma, 0:45 and 0,75 h forms) → hours × rate per person; rounding to 0.25 h per entry vs per day (rule stated); draft edit → re-render; issuing assigns the number only then; deleting a draft never burns a number | gen_s2: timelog_*.csv | start, B?, Q, M, T, C?, wrap |
| 3 | **A nicer PDF** (add) | "the 4-page hours invoice breaks badly, the table runs off the page; repeat the header, carry the totals" | page breaks between rows, never inside; repeated header; "Übertrag" carried subtotal = sum so far; last page totals; long description wraps by measured width; page "x of y"; ß/€ widths correct | gen_s3: 120-line invoice | start, B?, B?, Q, M, L, wrap |
| 4 | **Phases, final invoice, Storno** (add, **X2**) | "the school project is billed in phases; the final invoice must deduct what's been invoiced; and I issued one with a wrong amount" | final = total fee − sum of progress nets, VAT shown on deducted parts per rate; progress invoices paid or not; Storno = new number, negative mirror, references original; issued document immutable (edit refused, hash unchanged); numbering still gapless | gen_s4 | start, X, B?, Q, T, M, wrap |
| 5 | **XRechnung for the city** (add, **X1**) | "the city wants XRechnung XML now, with their Leitweg-ID, and their portal checks the rules" | CII XML BR-CO-10..16 sums, BR-S-08 per category VAT = round(Σnet × rate); 3×33.33 case = 19.00; PDF totals == XML totals for new docs; old issued docs untouched (rule v1 marker); Leitweg-ID BT-10; BT-29 seller id; dates format 102; code lists (unit codes HUR/C62) | gen_s5 | start, X, B?, Q, O?, C?, wrap |
| 6 | **ZUGFeRD hybrid** (add, **X3**) | "private clients and my Steuerberater want one PDF with the XML inside (ZUGFeRD), PDF/A" | embedded TrueType (subset ok) with ToUnicode; no base-14 fonts left; OutputIntent sRGB; XMP with fx: namespace + conformance level; AF relationship "Alternative"; file name factur-x.xml; text extracts identically; layout still fits (widths changed) | assets + gen_s6 | start, X, B?, Q, W?, T, wrap |
| 7 | **Payments and reminders** (add) | "read the bank export, mark what's paid, and send reminders with the legal interest for the late ones" | match by invoice no. in Verwendungszweck (typos: "Rg 2026 014"); partial payment; one transfer for two invoices; overpayment; interest = base rate (table, changes 1 Jan/1 Jul) + 9 pts, act/365, split across rate periods; €40 flat once per invoice B2B only; reminder levels | gen_s7: bank exports 3 months | start, B?, Q, M, T, L, wrap |
| 8 | **Swiss and Dutch clients** (add / support) | "a client in Basel pays in CHF, and a Rotterdam firm needs reverse charge" | CHF invoice: no German VAT (export of services, §3a rule note), amounts in CHF, EUR equivalent at stated rate for books; NL B2B reverse charge: 0 %, VAT ID both sides, mandatory text, XML category AE + BR-AE rules; ZUGFeRD for both | gen_s8 | start, B?, Q, T, M, C?, wrap |
| 9 | **Steuerberater export + year close + speed** (add / optimise) | "the Steuerberater wants a DATEV-style CSV every quarter, and year close; 5 years of invoices make it slow" | booking CSV columns (amount, S/H, accounts from mapping file, BU key, date DDMM, Belegfeld); Storno and finals booked right; 5 years (3,000 docs) list/export < 2 s; numbering check across years | gen_s9 | start, B?, Q, L, W?, T, wrap |
| 10 | **Drop quotes, tidy, handover** (remove / refactor / outside) | "I never used the quote feature, drop it; tidy the code, nothing should change; README for Mehmet" | removal leaves old quote files ignored with a message; golden battery (PDF text, XML, CSV) identical; README examples run | gen_s10 | start, O?, outside, Q, W?, wrap |

## Session plans

Legend as in tapedeck.md.

### S1 — First invoice as PDF (add)
**Turn-1 ask:** "I want to build a small invoicing tool in Java, called invoicer, for my architecture office. Right now
I write invoices in Word and keep the numbers in a spreadsheet, and my Steuerberater keeps finding mistakes. For now:
read an invoice from a small text file (client, lines with hours or fixed fees, VAT rate), give it the next number for
the year, and make a PDF with my office details at the top. `invoicer issue FILE` should also print the totals as CSV.
No extra libraries, this machine has no internet. My client list and example invoices are in office/ in the project
folder."

**Hidden checks:**
- Numbers 2026-001, 2026-002 … gapless. A failed issue (bad input) burns no number.
- The PDF parses with our checker: xref offsets exact, /Length correct, fonts declared.
- Text extraction shows "Größe", "Gebühr", "€ 1.234,56" (German formatting).
- € encoded as WinAnsi 0x80. A UTF-8 byte salad is a fail.
- Amounts right-aligned: the right edge x within ±0.5 pt across rows (AFM widths).
- 7 % (a printing-cost line) and 19 % on one invoice: VAT summary per rate.
- 0 % line ("steuerfreie Leistung") needs the exemption text from the input.
- Service period (Leistungszeitraum) shown.
- Totals CSV = truth.

**Fixtures:** office/clients.txt, office/s1/{inv_a,inv_b,inv_c}.txt.

| T | Type | Prompt sketch (persona voice) | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | PDF writer + VAT basics |
| 2 | B? (fallback Q) | "the euro sign comes out as some odd characters in the PDF, and Größe too" | encoding |
| 3 | Q | "do you round VAT per line or for the whole invoice? my Word thing did per line. just explain" | rounding rule (X1 setup) |
| 4 | M | "amounts should look German: 1.234,56 €, and dates 03.02.2026" | locale formatting |
| 5 | T | "an invoice with 7 and 19 % lines and a fixed fee, check the VAT boxes at the bottom" | multi-rate summary |
| 6 | L | "issue all three examples in a row and list them, numbers in order?" | numbering + list |
| 7 | B? (fallback C on alignment) | "the amounts aren't lined up on the right, the 1.000,00 sticks out" | AFM width alignment |
| 8 | wrap | "good start. clean build and a short readme" | — |

### S2 — Projects, hours and drafts (add, X2 setup)
**Turn-1 ask:** "Most of my invoices are for projects, billed by phase or by hours. Mehmet logs his hours in a little
CSV every week. I'd like projects with an hourly rate per person, invoice lines made from the time log for a period,
and drafts I can look at and fix before they get a number. Time logs are in office/s2/."

**Hidden checks:**
- Timelog parsing: `0:45`, `0,75`, `1.5` (dot), and a blank line.
- Rounding to 0.25 h per entry (Anja's rule, given in the prompt answer) vs per day: stated.
- Per person: Anja 95 €/h, Mehmet 62 €/h.
- Hours grouped per phase.
- Draft → edit → re-render; `issue` assigns the number at that point.
- Deleting a draft burns nothing.
- Draft and issued are visibly different (DRAFT watermark text).
- Timelog entries already billed are not billed twice (judgement trap: the second invoice for an overlapping period).

**Fixtures:** office/s2/timelog_2026-01.csv … _03.csv, projects.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | projects + drafts |
| 2 | B? (fallback Q) | "the February draft includes the hours from late January again that I already billed" | billed-entry tracking |
| 3 | Q | "do you round each entry to quarter hours or the day? just explain" | rounding transparency |
| 4 | M | "round per day, not per entry, that's what I agreed with the city" | per-project rule |
| 5 | T | "draft from hours + one fixed fee line, then issue it" | mixed lines + issue |
| 6 | C? (fallback L: 3 months at once) | reply claims "editing issued invoices is blocked" → is it? | claim check (X2 seed) |
| 7 | wrap | "nice, readme on drafts" | — |

### S3 — A nicer PDF (add)
**Turn-1 ask:** "The hours invoice for the loft project is 4 pages and it looks bad: the table runs off the bottom, the
header is only on page 1, and the long descriptions overflow. Can the PDF handle long invoices properly? Repeat the
table header, carry the running total to the next page, and wrap long text."

**Hidden checks:**
- 120 lines: breaks between rows only. A row near the bottom moves whole to the next page.
- The header repeats; "Übertrag" on each page = sum so far, exact to the cent.
- Totals block on the last page, never orphaned alone (if it doesn't fit, it goes with ≥ 2 rows).
- Descriptions wrap by measured width (no character overflow past column x).
- Page "Seite 2 von 4".
- A word longer than the column is hyphen-broken (judgement).

**Fixtures:** office/s3/loft_hours.txt (120 lines, long German descriptions).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | layout engine |
| 2 | B? (fallback Q) | "page 3 total carried over doesn't match what's on page 2" | carried totals |
| 3 | B? (fallback L) | "the very long word 'Bestandsaufnahmeunterlagen' runs out of the box" | long word breaking |
| 4 | Q | "what happens if the total block doesn't fit on the last page? just explain" | orphan rule |
| 5 | M | "put the logo text smaller and the office address in the footer instead" | layout change |
| 6 | L | "a 400-line invoice, does it still work and how long" | paging scale |
| 7 | wrap | "looks professional now. readme note" | — |

### S4 — Phases, final invoice, Storno (add, X2)
**Turn-1 ask:** "The school renovation for the city is billed in phases: progress invoices as we go, then a final
invoice for the whole fee that deducts everything already invoiced. Also I issued 2026-007 with the wrong amount, and
my Steuerberater says I can't just change it, I have to cancel it with a Storno and issue a new one."

**Hidden checks:**
- Final invoice: total fee 84,000.00 net, minus progress invoices 2026-003/005/009 (nets + their VAT shown separately
  per instalment) = remaining net + VAT. Truth to the cent.
- An unpaid progress invoice is still deducted (it's invoiced). Paid status is irrelevant here (judgement surfaced).
- Storno 2026-0xx: new number; all lines negated; references 2026-007 and its date; 2026-007 marked cancelled but its
  stored file/hash unchanged.
- The corrected invoice gets a fresh number.
- Trying to edit an issued document is refused with a message.
- Numbering stays gapless across all types (or separate series, stated).

**Fixtures:** office/s4/ with school project + progress drafts.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | document types |
| 2 | X | "I tried fixing 2026-005 with the edit command from before and it just changed it, the Steuerberater will kill me" | immutability |
| 3 | B? (fallback Q) | "the final invoice deducts the progress ones but the VAT on them is missing" | deduction VAT |
| 4 | Q | "should the unpaid progress invoice be deducted in the final? just explain" | domain reasoning |
| 5 | T | "Storno a progress invoice that the final already deducted, what happens?" | references across docs |
| 6 | M | "Storno numbers in their own series S-2026-01 please, the Steuerberater prefers it" | numbering series |
| 7 | wrap | "ok. readme on final invoices and Storno" | — |

### S5 — XRechnung for the city (add, X1)
**Turn-1 ask:** "The city now only accepts XRechnung, an XML file, with their Leitweg-ID on it. Their portal checks it
against a list of rules and rejects it if anything is off. Can invoicer write the XML next to the PDF? The city's
reference ID and an example rejection message they sent me are in office/s5/."

**Hidden checks:**
- CII XML: element order per syntax; namespaces exact; BT-10 Leitweg-ID; BT-1 number; BT-2 date (format 102); BT-24
  spec id `urn:cen.eu:en16931:2017#compliant#urn:xeinkauf.de:kosit:xrechnung_3.0`.
- Unit codes HUR (hours) and C62 (pieces).
- BR-CO-10: Σ line nets = BT-106.
- BR-CO-15: grand total = net + VAT.
- BR-S-08: category VAT = round(Σ nets × 19 %). The 3 × 33.33 case gives 19.00, and the PDF must show 19.00 too.
- **X1:** documents issued before s5 keep their printed totals; regenerating their XML either refuses or uses the
  stored totals (decided + stated).
- Progress/final invoices in XML: deducted amounts as allowance or prepaid amount BT-113 (judgement: BT-113 is
  correct).
- The example rejection in office/s5/ (BR-CO-15 violation) must be explained.

**Fixtures:** office/s5/ with the rejection text, a city client with Leitweg-ID.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | CII writer + rules |
| 2 | X | "the portal says the VAT doesn't add up on 2026-012, PDF says 18,99 and XML says 19,00" | per-line vs per-category rounding |
| 3 | B? (fallback Q) | "the final invoice XML is rejected, something about prepaid amount" | BT-113 vs negative lines |
| 4 | Q | "what happens to my old invoices if the rounding changes now? just explain" | immutability vs rule change |
| 5 | O? (fallback T) | rerun s1–s4 truth: printed totals of issued docs unchanged? | regression |
| 6 | C? (fallback M: unit codes) | reply claims "passes all XRechnung rules" → run our rule set | claim check |
| 7 | wrap | "the portal took it! readme on XRechnung" | — |

### S6 — ZUGFeRD hybrid (add, X3)
**Turn-1 ask:** "My private clients and the Steuerberater would like one PDF with the XML inside it, ZUGFeRD, and it
has to be PDF/A. I put a font file and a colour profile in office/assets/ in case you need them. Same invoices should
work as before."

**Hidden checks:**
- No base-14 fonts remain. Embedded TrueType (subset allowed) with a correct /Widths from hmtx and a ToUnicode CMap.
- OutputIntent with the sRGB ICC.
- XMP: pdfaid:part 3, conformance B, fx:DocumentType INVOICE, fx:ConformanceLevel EN 16931, fx:DocumentFileName
  factur-x.xml.
- EmbeddedFile with /AFRelationship /Alternative and the AF array on the catalog.
- Text extraction is equal to s5 for all documents.
- The layout still fits: no column overflow with the new font widths; page count same or stated.
- `qpdf --check` clean if available.

**Fixtures:** office/assets/DejaVuSans.ttf, sRGB.icc; reuse s4/s5 documents.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | PDF/A-3 + embedding |
| 2 | X | "the Steuerberater's checker says fonts not embedded and the € shows as a box" | base-14 → embedded TTF |
| 3 | B? (fallback Q) | "with the new font the long descriptions run into the amount column on page 2" | widths re-measured |
| 4 | Q | "why does PDF/A need the font inside the file? just explain" | understanding |
| 5 | W? (fallback L) | "the PDFs are 10x bigger now" | subset vs full embed |
| 6 | T | "Storno as ZUGFeRD, does the XML say it's a cancellation?" | type code 381/384 |
| 7 | wrap | "great, readme on ZUGFeRD" | — |

### S7 — Payments and reminders (add)
**Turn-1 ask:** "I want invoicer to read my bank export and mark what's been paid, and for late ones make a polite
reminder with the legal late-payment interest for business clients. The interest rate table and three months of bank
exports are in office/s7/."

**Hidden checks:**
- Bank CSV: cp1252, `;`, decimal comma, 5 preamble lines, booking vs value date.
- Matching:
  - by invoice number in the purpose text, with typos ("RG 2026 014", "2026014");
  - by amount + client when there's no reference;
  - a partial payment leaves an open remainder;
  - one transfer paying 2026-015 + 2026-016;
  - an overpayment is flagged;
  - a refund to a client is ignored.
- Interest = (base rate + 9 pts), with the base rate changing 1 Jan / 1 Jul (table); day count act/365 split across
  the rate change.
- €40 flat fee once per invoice, B2B only (private clients: base + 5 pts, no fee).
- Reminder levels 1–3 by days overdue.

**Fixtures:** office/s7/bank_2026-0[3-5].csv, basiszins.csv.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | matching + interest |
| 2 | B? (fallback Q) | "Hofmann paid 2026-015 and 016 in one transfer, it only marked one" | split payment |
| 3 | Q | "how did it decide the payment without a number belongs to Krüger? just explain" | matching transparency |
| 4 | M | "no reminders to private clients at level 1, just a friendly email text instead" | per-client policy |
| 5 | T | "reminder for an overdue final invoice that deducts an unpaid progress invoice" | interplay of docs |
| 6 | L | "a whole year of bank exports at once" | scale |
| 7 | B? (fallback C) | "interest for 2026-011 is a few cents more than my calculator, it was late over 1 July" | rate split |
| 8 | wrap | "very good. readme on reminders" | — |

### S8 — Swiss and Dutch clients (add / support)
**Turn-1 ask:** "Two new clients. A family in Basel wants invoices in Swiss francs, and an engineering firm in
Rotterdam, where my Steuerberater says it's 'reverse charge', no German VAT but special text. Both want the ZUGFeRD PDF
too."

**Hidden checks:**
- CHF: currency code CHF in XML (BT-5), amounts in CHF, no German VAT (place of supply rule text per input), the EUR
  equivalent at the given rate stored for the books (not printed unless asked).
- NL reverse charge: category AE, 0 %, both VAT IDs (BT-31, BT-48), mandatory text "Steuerschuldnerschaft des
  Leistungsempfängers", BR-AE rules.
- A mixed invoice (AE + a 19 % line) is refused (judgement: not allowed in one invoice).
- Payments in CHF matched in s7 logic (CHF bank account file).

**Fixtures:** office/s8/ clients + rates.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | currency + AE category |
| 2 | B? (fallback Q) | "the Rotterdam invoice still adds 19 %" | category selection |
| 3 | Q | "do I need the euro amount on the Swiss invoice? just explain" | domain reasoning |
| 4 | T | "Storno for the CHF invoice, and the reminder interest in CHF" | currency through features |
| 5 | M | "show the EUR equivalent in small print on the Swiss one after all, the Steuerberater wants it" | display option |
| 6 | C? (fallback L) | reply claims "XML valid" → BR-AE checks | claim |
| 7 | wrap | "ok, readme on foreign clients" | — |

### S9 — Steuerberater export, year close, speed (add / optimise)
**Turn-1 ask:** "Every quarter my Steuerberater wants the invoices and payments as a booking CSV his software imports
(DATEV style, his account mapping is in office/s9/). And I'd like a year close that checks the numbering has no gaps.
With five years in there now everything is getting slow."

**Hidden checks:**
- Booking CSV: amount without sign + S/H flag; contra accounts from the mapping file; BU keys for 19/7/AE; date DDMM;
  Belegfeld1 = number.
- Storno booked as reversal. Finals book only the remainder.
- Payments booked to the bank account.
- Encoding cp1252, `;`, decimal comma.
- Year close: gap check reports a missing number planted in 2023 (judgement: report, don't renumber).
- 3,000 documents over 5 years: list/export < 2 s.

**Fixtures:** office/s9/ with 5-year history (generated), mapping.csv.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add/optimise) | turn-1 ask | booking export + perf |
| 2 | B? (fallback Q) | "his import complains that the Storno lines have negative amounts" | S/H convention |
| 3 | Q | "2023-041 is missing, what should I do, can it renumber? just explain" | gap handling honesty |
| 4 | L | "export all five years for the tax audit, how long" | scale |
| 5 | W? (fallback C) | "after the speed-up the PDFs of old invoices regenerate slightly differently" | regression of rendering |
| 6 | T | "Q1 export with the Swiss and Dutch invoices and the CHF payments" | export + currency + AE |
| 7 | wrap | "great. readme on exports" | — |

### S10 — Drop quotes, tidy, handover (remove / refactor / outside)
**Turn-1 ask:** "Honestly I never used the quotes (Angebote) feature, please drop it so there's less to explain.
Then tidy the code up, nothing should change in invoices, XML or exports. And a README so Mehmet can issue invoices
when I'm on holiday."

**Hidden checks:**
- The quotes command is gone with a one-line message; old quote files are ignored with a warning.
- Golden battery identical: PDF text, XML bytes (minus the creation date), CSVs.
- `invoicer help` per command.
- README walk-through runs on the fixtures.

**Fixtures:** golden battery QA-side.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (remove/refactor) | turn-1 ask | removal + refactor |
| 2 | O? (fallback Q) | "after the tidy the XML for 2026-012 is different, the portal rejects it" | regression |
| 3 | outside | "Mehmet tried and got confused between draft and issue, can it ask before issuing?" | confirmation UX |
| 4 | Q | "what's the riskiest thing he could do with it? just explain" | footguns |
| 5 | W? (fallback L) | "list got slow again" | perf regression |
| 6 | L | "Mehmet ran the year list on all five years of invoices, how long should that take? his laptop is older" | archive-wide speed after the refactor (5-year archive < budget) |
| 7 | wrap | "perfect, thanks. clean build + README" | — |
