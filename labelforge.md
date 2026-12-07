# labelforge — barcode + label generator for a small food producer (Go, standard library only, offline)

**Domain:** small manufacturing / standards · **Depth:** 4/5 · **Score:** 23/25 · **Shortlist rank:** 9

**Persona:** Marta Etxeberria, 46, production lead at a small sheep's-cheese dairy in the Basque Country (12 staff).
Retailers demand GS1-128 case labels (GTIN, lot, best-before, net weight). Shop packs need EAN-13, and the cooperative
wants a QR code on packs. They print on a Zebra thermal printer (203 dpi) and on A4 sticker sheets on the office laser
printer. The current label software is a Windows trial that expired. A retailer's warehouse rejected a pallet last
month because the case label didn't scan. Marta isn't a programmer, but she is exacting and reads the GS1 rules.

**Why not an existing tool:** The free generators do one symbology each and know nothing about her weights, lots or
sheets. The commercial label designers are per-seat and Windows-only. She wants one offline tool that makes correct
codes and prints the same label on the Zebra and on A4 sheets.

## Product thinking

**Vision.** Correct-by-construction labels. Every barcode follows its standard to the module, every GS1 element
string is valid, and the same label design comes out right on a 203-dpi thermal printer and on an A4 sheet.

**Who uses it and why.**
- Marta designs the labels.
- Production staff print each day's run from a CSV (lot, weights).
- The quality manager audits what was printed.
- An IT-minded nephew, later.

**Core domain model.**
- `Symbol`: an abstract barcode (1-D: a sequence of module widths with a quiet zone; 2-D: a module matrix).
- `Encoder`s per symbology.
- `GS1ElementString` (AIs with formats, FNC1 rules, check digits).
- `Label` template (size in mm, elements placed in mm: text, barcode, box, line).
- `Renderer` (SVG/PDF vector; ZPL printer commands; raster for preview).
- `Device` profile (dpi, darkness, offsets, sheet layout).
- `Run` (a CSV of variable data → N labels, serials, a print log).

**What makes it grow over months.**
- New customer demands: case labels, QR, SSCC on pallets, DataMatrix for a pharma-style retailer audit.
- New printers: Zebra, then A4.
- Production runs, reprints, and the label width limit on the small case labels.

**Hard technical cores.**
- EAN-13/UPC-A/EAN-8: check digits, parity patterns, guard bars, human-readable layout.
- Code 128: sets A/B/C with *optimal* switching (minimum symbol length), check character, FNC1.
- GS1-128 element strings: AI tables, fixed vs variable length, FNC1 separators only after variable AIs (not after
  the last), decimal-point AIs (3103 = kg with 3 decimals), dates YYMMDD with DD=00.
- SSCC-18 check digit.
- Variable-measure EAN-13 (prefix 20–29 with weight/price and its internal check digit).
- QR encoder: mode selection (numeric/alphanumeric/byte) with mixed segments, version choice, Reed–Solomon over
  GF(256), interleaving blocks, all 8 masks with the 4 penalty rules, format/version info BCH.
- DataMatrix ECC200: C40/text/ASCII encodation, RS, placement algorithm, regions for larger sizes.
- Snapping module widths to integer printer dots while keeping the X-dimension within spec.
- ZPL generation.
- A PDF writer with vector bars.

**Done at month 10.** `labelforge` produces EAN-13/8, UPC-A, Code 128, GS1-128, SSCC, variable-weight EAN, QR and
DataMatrix. Label templates render identically on Zebra (ZPL), PDF A4 sheets and SVG. CSV production runs have
serials and a print log, reprints are safe, the codebase is clean, and there is a README for the staff.

**Prompt guards.**
- Turn 1 says the label specs and data are in labels/ in the project folder.
- No turn asks her to scan anything: "the warehouse scanner says…" bug reports carry the decoded text or error inline.
- Q turns end with "just explain, don't change anything yet".

**Product over months:** EAN-13 retail labels → Code 128 + text labels → A4 sticker sheets → QR (clash) → Zebra at
203 dpi (clash) → GS1-128 case labels within the label width (clash) → SSCC pallets + variable-weight EAN → DataMatrix
→ CSV production runs + reprint safety + drop a format → refactor + handover.

**Planted clashes (X):**
- **X1 (s1 → s4): a barcode is a row of bars.** s1–s3 only have 1-D codes, so the natural representation is "a list
  of bar/space widths" and the renderer draws rectangles along x. In s4 a QR code is a 2-D module matrix with a
  4-module quiet zone. The renderer, the size model (height derived from a matrix, square modules) and the layout
  engine (an element's bounding box) all assume 1-D. A symbol abstraction is needed.
- **X2 (s2 → s6): set B is enough.** In s2 Code 128 is used for short alphanumeric internal codes, and the natural
  encoder uses set B throughout (always valid). In s6 the GS1-128 case label (01 + 10 + 15 + 3103, mostly digits)
  must fit a 100 mm label at X ≥ 0.495 mm (GS1 minimum for logistics) with quiet zones. Set B makes the symbol 165 mm
  wide; optimal set C switching (and correct FNC1 placement) gets it to ~92 mm. "Valid but longer" is no longer
  acceptable, and the encoder must be rewritten to be optimal.
- **X3 (s1–s3 → s5): continuous millimetres.** Layout and module widths are in mm and rendered as vectors (PDF/SVG),
  so X = 0.33 mm prints fine on a laser. In s5 the Zebra at 203 dpi has 0.125 mm dots: 0.33 mm = 2.64 dots. Rounding
  each bar independently makes bars uneven, and scanners fail (bar width growth). Module width must be an integer
  number of dots (0.375 mm = 3 dots), positions must be computed in dots, and the template layout must snap. Element
  positions shift, so the "same label everywhere" promise needs device-aware layout.

**Fixtures:**
- `fixtures/gen_sN.py` writes label specs, CSV runs and truth.json:
  - expected module sequences (1-D: run-length strings; 2-D: matrices) from our Python reference encoders (EAN, Code
    128 optimal via DP, GS1 AI rules, QR with full mask scoring, DataMatrix ECC200);
  - expected human-readable text;
  - expected ZPL semantics (dots per module, positions).
- QA decodes outputs:
  - parses SVG/PDF rectangles back into modules (with tolerance);
  - interprets the ZPL `^BY`/`^BC`/`^BQ` fields, or the raster if Marta's printer driver raster is used;
  - decodes QR/DataMatrix matrices with our own decoder.
- Traps per session.

**Test surface:**
- `labelforge encode SYMBOLOGY DATA --modules` (CSV/text of modules; the main hidden-check surface).
- `labelforge render TEMPLATE DATA.csv --to svg|pdf|zpl -o OUT`, `labelforge check GS1STRING` (validation),
  `labelforge run RUNFILE` (production run with log).

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **EAN-13 shop labels** (add) | "EAN-13 for our 8 cheeses, as SVG labels with the price text, check digit worked out" | check digit; parity by first digit; guard bars longer; quiet zone 11/7 modules; 12-digit input → add check, 13-digit with wrong check → refuse; UPC-A 12 digits; EAN-8; module CSV exact | labels/s1 products.csv | start, B?, Q, support, M, L, wrap |
| 2 | **Code 128 + text** (add) | "internal lot labels: Code 128 with lot like L24-117B, text and a box, SVG" | start code choice, set B values, check char mod 103; human-readable below; non-ASCII (ñ) → refuse/transliterate per choice; long lot → width; ^ and DEL chars | labels/s2 | start, B?, Q, M, T, C?, wrap |
| 3 | **A4 sticker sheets** (add) | "the office prints on A4 sheets of 3×8 stickers. a PDF with the labels in the right place" | own PDF writer (vector bars, Helvetica text); sheet template margins/pitch; start at label 5 (partly used sheet); calibration offsets dx/dy; 70 labels → 3 pages; bars exact in PDF units | labels/s3 sheets.txt | start, B?, Q, M, support, T, wrap |
| 4 | **QR on packs** (add, **X1**) | "the coop wants a QR with our product code and lot on each pack, next to the EAN" | QR: mode choice (numeric/alnum/byte segments), smallest version for ECC M, RS blocks/interleave, mask = min penalty (all 4 rules), format info; matrix == reference; quiet zone 4; template places QR + EAN without overlap | labels/s4 | start, X, B?, Q, M, T, wrap |
| 5 | **Zebra at 203 dpi** (support, **X3**) | "we got a Zebra. same labels in its own language (ZPL), 100×50 mm" | module = integer dots (X 0.375 = 3 dots, not 2.64); ^BY width; text via ^A0; positions in dots; label home/offset; QR module size integer; same content as PDF; darkness setting from profile | labels/s5 zebra.txt | start, X, B?, Q, C?, M, wrap |
| 6 | **GS1-128 case labels** (add, **X2**) | "retail chain wants GS1-128 on cases: GTIN, lot, best before, net weight. must fit our 100 mm label" | AI 01 (14 digits, check), 10 (var ≤ 20), 15 YYMMDD (DD=00 allowed), 3103 (kg, 3 dec); FNC1 after variable AI only if not last; optimal Code 128 set switching (truth DP length); width ≤ 100 mm at X 0.495 with quiet zones 10X; HRI with (01)… parentheses | labels/s6 cases.csv | start, X, B?, Q, M, T, wrap |
| 7 | **Pallets + weighed packs** (add) | "SSCC pallet labels with a running serial, and variable-weight EAN for the weighed wedges" | SSCC-18 (00) check digit, extension digit, company prefix length; serial persistence (never reused, crash-safe counter file); EAN-13 prefix 28 with weight in grams + internal price check digit (5-digit weight check algorithm); rounding of weights | labels/s7 | start, B?, Q, reliability, M, T, wrap |
| 8 | **DataMatrix** (add) | "one retailer's audit wants a DataMatrix with GS1 data on the small labels" | ECC200 square sizes; GS1 FNC1 first; ASCII double-digit encodation; C40 switch only if shorter; RS; placement incl. corner cases; 2 data regions at 32×32 and above; matrix == reference | labels/s8 | start, B?, Q, M, T, L, wrap |
| 9 | **Production runs** (add/reliability/remove) | "staff print each morning from a CSV of lots and weights. reprints must not duplicate serials. and drop SVG, nobody uses it" | run log (what was printed, when); reprint of a range reuses serials, new print never; bad CSV row → line no., rest printed?(policy: refuse whole run); 5,000-label run < 5 s; SVG removal → message | labels/s9 run-*.csv | start, B?, Q, M, remove, reliability, wrap |
| 10 | **Handover** (refactor / outside) | "split up main.go, nothing should change; README for the staff" | golden: every encode/render output byte-identical; go vet clean; README; outside: staff confused by template coordinates | all | start(refactor), O?, W?, outside, Q, L, wrap |

## Session plans

### S1 — EAN-13 shop labels (add)
**Turn-1 ask:** "I want to build my own label program in Go, called labelforge. We're a small cheese dairy and need
barcodes for our products. For now: EAN-13 codes for our 8 cheeses as SVG labels (barcode, the numbers under it, the
product name and price), working out the check digit for me. And for checking, `labelforge encode ean13 NUMBER` should
print the bars as 0s and 1s. Products are in labels/s1/products.csv. No extra packages, no internet here."

**Hidden checks:**
- Check digit for all 8 products (one given with a wrong 13th digit → refuse with the right digit suggested).
- Parity pattern by first digit (prefix 84 Spain); guard bars longer in SVG; quiet zone 11 left / 7 right.
- Module string exact (95 modules).
- HRI: first digit outside left, groups of 6.
- UPC-A for the US export cheese (12 digits); EAN-8 for the tiny pack.
- The SVG uses integer modules × X (0.33 mm default).

**Fixtures:** labels/s1/products.csv (cp1252, "Idiazabal Ahumado", "€" in price column).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | EAN encoder + SVG |
| 2 | B? (fallback Q) | "the shop scanner beeps on all except the smoked one, its code ends in 3" (wrong check digit in data) | check-digit validation |
| 3 | Q | "how does it know the pattern for the left half? just explain" | parity understanding |
| 4 | support | "our US importer wants UPC on their cheese, and the mini one only has room for a short code" | UPC-A, EAN-8 |
| 5 | M | "price should be bigger and on top, name under" | template change |
| 6 | L | "make labels for all 400 article numbers in products-all.csv" | batch speed |
| 7 | B? (fallback T: "encode + svg same bars?") | "the € in prices comes out as a weird symbol" | cp1252 input |
| 8 | wrap | "great, README how to make labels" | — |

### S2 — Code 128 internal labels (add)
**Turn-1 ask:** "For our own lots we use Code 128 labels: the lot code like L24-117B, the date and a box around
everything. SVG like before, and `encode code128 TEXT` prints the bars. lots in labels/s2/."

**Hidden checks:**
- The start code and set B values; check character mod 103 exact; stop pattern with the final bar.
- "Ñ" in a supplier lot → refuse with a clear message (not a silent "?").
- A lot containing "^" and "`" encodes in set B.
- A control char from CSV (tab) → refuse.
- The module string matches the reference for 20 lots (set-B-only is accepted here).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | Code 128 basics |
| 2 | B? (fallback Q) | "lot L24-099Ñ makes a code but the scanner reads L24-099?" | non-ASCII handling |
| 3 | Q | "why is the last bar wider? just explain" | stop pattern |
| 4 | M | "put the date as text inside the box but the code outside" | template |
| 5 | T | "can a label have the EAN and the lot code both?" | multiple symbols per template |
| 6 | C? (fallback L) | it claims "handles all printable characters" → check tab/DEL | claim check |
| 7 | wrap | "readme bit on lot labels" | — |

### S3 — A4 sticker sheets (add)
**Turn-1 ask:** "In the office we print on A4 sheets with 3×8 stickers (the measurements are in labels/s3/sheets.txt).
I'd like a PDF with the labels in the right places, and to be able to start at sticker 5 when a sheet is half used.
Our printer puts everything about 1 mm too far right."

**Hidden checks:**
- Own PDF: valid structure (xref offsets correct), vector bars in mm → points exact, Helvetica.
- Sheet pitch/margins; start index 5; 70 labels → 3 pages (24 + 24 + 22, but the first page starts at 5 → 20 + 24 +
  24 + 2 = 4 pages).
- Calibration dx = −1.0 mm applied to everything.
- Text with ñ in WinAnsi.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | PDF writer + sheet layout |
| 2 | B? (fallback Q) | "started at 5 but the first page still has 24 labels, 4 got printed on used stickers" | start offset |
| 3 | Q | "does the PDF keep the bars exactly sharp? just explain" | vector vs raster |
| 4 | M | "the other sticker brand is 2×7, add that too" | template profiles |
| 5 | support | "the PDF opens fine here but the office Windows PC says it's damaged" | xref/CRLF exactness |
| 6 | T | "EAN + lot labels mixed on one sheet from one CSV" | mixed templates |
| 7 | wrap | "readme on sheets" | — |

### S4 — QR codes (add, X1)
**Turn-1 ask:** "The cooperative wants a QR code on every pack with our product code and the lot, like
GAZ-0042/L24-117B, next to the EAN. Medium error correction they said. `encode qr TEXT` should print the grid of 0s
and 1s for checking."

**Hidden checks:**
- Mode: "GAZ-0042/L24-117B" is alphanumeric (/ and - are allowed in the alnum set, lowercase is not).
- Version = smallest for ECC M; RS ECC exact; block interleaving at versions 5+ (a long text test).
- The mask is chosen by the minimum total penalty (all 4 rules); format info BCH; version info for V ≥ 7.
- The matrix equals the reference for 12 inputs.
- Quiet zone 4 modules.
- The template places QR + EAN without overlap; a numeric-only input uses numeric mode.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | QR encoder |
| 2 | X | "the QR is squashed into a thin strip on the label" (1-D renderer/height model) | bar-list design breaks |
| 3 | B? (fallback Q) | "phones read the short ones but not the long text for the gift boxes" | interleaving/version |
| 4 | Q | "which mask did it pick and why does it matter? just explain" | mask scoring |
| 5 | M | "lowercase codes from the coop's new system: gaz-0042" | byte mode / segments |
| 6 | T | "QR on the A4 sheets too" | QR + PDF |
| 7 | wrap | "readme on QR" | — |

### S5 — Zebra at 203 dpi (support, X3)
**Turn-1 ask:** "We bought a Zebra thermal printer (203 dpi, 100×50 mm labels). It takes its own language, ZPL. Same
labels as the PDF ones please, written as a ZPL file I can send to it. Printer settings are in labels/s5/zebra.txt."

**Hidden checks:**
- Module width an integer number of dots (default X 0.33 mm → 3 dots = 0.375 mm, stated); ^BY3.
- ^BC/^BE or ^GF graphic fields consistent with the encoded modules.
- Positions in dots (mm × 8); QR ^BQ magnification an integer.
- Text ^A0 sizes.
- Label home offset from the profile.
- The same content as PDF (QA decodes both).
- Darkness setting.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | device-aware rendering |
| 2 | X | "Zebra labels: the EAN won't scan, bars look uneven up close" | mm-vector design breaks |
| 3 | B? (fallback Q) | "QR on the Zebra is half the size of the PDF one" | magnification rounding |
| 4 | Q | "if the bars are 3 dots, is the code still the right size for shops? just explain" | X-dimension spec |
| 5 | C? (fallback M) | it claims "identical to the PDF" → compare positions | claim check |
| 6 | M | "the Zebra should print the barcode itself (its own barcode command), not a picture" | ^BE vs ^GF |
| 7 | wrap | "readme on the zebra" | — |

### S6 — GS1-128 case labels (add, X2)
**Turn-1 ask:** "Big one: the retail chain wants GS1-128 on every case: GTIN, lot, best-before and net weight. They
rejected a pallet last month because the label didn't scan. It must fit our 100 mm wide case label, they say bars at
least 0.495 mm. Cases data in labels/s6/cases.csv."

**Hidden checks:**
- AI 01 GTIN-14 check digit; 10 lot (variable); 15 best-before (DD 00 allowed = end of month); 3103 net weight kg
  with 3 decimals (5.250 kg → 005250).
- FNC1 in first position; FNC1 separator after AI 10 only when followed by another AI; the order is reorderable
  (fixed-length AIs first is recommended).
- Optimal set C/B switching: total symbol length equals the DP minimum.
- Width at X 0.495 + quiet zones 10X ≤ 100 mm for all 30 cases.
- HRI "(01)18412345678906(10)L24-117B…".
- A weight of 12.3456 kg → error (3 decimals max with 3103), or switch to 3104 (judgement: tell her).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | GS1 element strings |
| 2 | X | "it says the code is 165 mm wide, doesn't fit" | set-B encoder breaks |
| 3 | B? (fallback Q) | "the warehouse scanner reads the lot as L24-117B15240531… everything after runs together" | FNC1 after variable AI |
| 4 | Q | "why put the lot last? just explain" | AI ordering |
| 5 | M | "they also want the count of packs (AI 37)" | new AI |
| 6 | T | "same case label on the Zebra" | GS1 + device snapping |
| 7 | wrap | "readme for case labels" | — |

### S7 — Pallets and weighed packs (add)
**Turn-1 ask:** "Two more from the retailers: SSCC labels for pallets with a running number that must never repeat,
and the weighed wedges need the shop kind of EAN with the weight inside (prefix 28). labels/s7/."

**Hidden checks:**
- SSCC: extension digit + company prefix + serial + check; the counter file is crash-safe (kill mid-run → never
  reused, at most skipped).
- Variable-weight EAN prefix 28: weight in grams in 5 digits with the internal 4/5-digit weight check digit algorithm
  (truth); overall check digit.
- Weight rounding (0.4995 kg → 500 g, stated).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | SSCC + variable measure |
| 2 | B? (fallback Q) | "the shop till reads the wedge as 0.250 kg but it was 0.205" | digit layout |
| 3 | Q | "what if the PC crashes in the middle of printing pallets, could a number repeat? just explain" | counter design |
| 4 | reliability | kill harness result → "pulled the plug during a 40-pallet run, numbers 117–119 printed twice?" (only if real) / else L | crash safety |
| 5 | M | "start pallet serials at 5000 this year" | counter config |
| 6 | T | "SSCC on the Zebra 100×150 labels" | combination |
| 7 | wrap | "readme on pallets" | — |

### S8 — DataMatrix (add)
**Turn-1 ask:** "One retailer's audit wants a GS1 DataMatrix with GTIN, lot and best-before on our small 40×30 mm labels
(a linear one doesn't fit). `encode datamatrix` prints the grid too."

**Hidden checks:**
- ECC200: FNC1 first (232); ASCII double-digit packing; C40 switch only if shorter.
- Smallest square symbol; RS per block; placement algorithm with corner conditions; 2×2 regions at 32×32+.
- Matrix == reference for 10 inputs.
- Fits 40×30 at module 0.5 mm.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | DataMatrix encoder |
| 2 | B? (fallback Q) | "the audit app reads the short ones but the one with the long lot fails" | regions/RS blocks |
| 3 | Q | "why is it 22×22 for this one and 20×20 for that? just explain" | size selection |
| 4 | M | "rectangular DataMatrix would fit better, can it?" | rectangular sizes |
| 5 | T | "DataMatrix on the Zebra" | snapping |
| 6 | L | "make all 400 small labels with DataMatrix" | speed |
| 7 | wrap | "readme on DataMatrix" | — |

### S9 — Production runs (add / reliability / remove)
**Turn-1 ask:** "Every morning the staff print the day's run from a CSV (lots, weights, how many). I want a log of
everything printed, and reprints of damaged labels must reuse the same serials, never new ones. And drop SVG, nobody
uses it anymore."

**Hidden checks:**
- The run log (file, rows, serial ranges, time).
- Reprint of range 117–119 reuses those serials; a new run continues after the max.
- A bad CSV row (weight "5,2 kg" with a comma) → policy: decimal comma accepted, "abc" → whole run refused with line no.
- 5,000 labels in < 5 s.
- The SVG removal → message; templates still load.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | run model |
| 2 | B? (fallback Q) | "reprinted 3 pallet labels and they got new numbers" | reprint semantics |
| 3 | Q | "if two people print at the same time from two PCs? just explain" | concurrency (file lock) |
| 4 | M | "staff type weights with a comma, 5,25" | locale input |
| 5 | remove | SVG removal follow-up | removal |
| 6 | reliability | "the CSV from the scale has an empty last line and a header twice" | messy input |
| 7 | wrap | "readme for the staff" | — |

### S10 — Handover (refactor / outside)
**Turn-1 ask:** "Main.go is very long now. Can you split it up, nothing should change, and write a README the staff
can follow for the daily run. My nephew might help later."

**Hidden checks:**
- Every encode/render output in the battery is byte-identical; go vet clean; README.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | split |
| 2 | O? (fallback Q) | "after the cleanup the QR for gift boxes looks different" | regression |
| 3 | W? (fallback L) | "runs are slower" | perf |
| 4 | outside | "staff don't understand the mm coordinates in templates" | UX |
| 5 | Q | "which part should nobody touch? just explain" | handover |
| 6 | L | "a 20,000-label christmas run" | scale |
| 7 | wrap | "thanks, README and clean build" | — |
