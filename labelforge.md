# labelforge — barcode + label generator for a small food producer (Go 1.27, cobra + x/text + yaml.v3, bbolt counters + print log from s7, chi run page in s10, offline)

**Domain:** small manufacturing / standards · **Depth:** 4/5 · **Score:** 23/25 · **Shortlist rank:** 10

**Persona:** Marta Etxeberria, 46, automation and maintenance engineer at a twelve-person sheep's-cheese dairy in the
Basque Country, Spain. She keeps the PLCs and weigh scales running and also covers production planning. Retailers want
GS1-128 case labels, shop packs need EAN-13, the cooperative wants QR codes, and a pallet was just rejected because a
label didn't scan. She writes PLC Structured Text and Python; Go is new. Senior. She reads the GS1 spec line by line
and won't ship a label until a real scanner reads it.

**Why not an existing tool:** The free generators do one symbology each and know nothing about her weights, lots or
sheets. The commercial label designers are per-seat and Windows-only. She wants one offline tool that makes correct
codes and prints the same label on the Zebra and on A4 sheets.

## Stack

**Language / toolchain:** Go 1.27 (go directive ≤ 1.27), modules vendored, `CGO_ENABLED=0` so the office Windows PC
gets a plain `.exe`. Tests with `go test` (+ `net/http/httptest` in s10).

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| spf13/cobra 1.9 | `encode`, `render`, `check`, `run` subcommands with shared device/template flags | `vendor/` | s1 |
| golang.org/x/text (`encoding/charmap`) | the cp1252 product CSV from the old Windows label tool (€, Ñ) | `vendor/` | s1 |
| gopkg.in/yaml.v3 | label templates and device profiles as files Marta edits (mm positions, fonts, sheets); `KnownFields(true)` to catch typos | `vendor/` | s1 |
| go.etcd.io/bbolt 1.4 | crash-safe SSCC/serial counters (s7), then the production-run and print log the quality manager audits (s9): one file, ACID transactions, a file lock so a second process waits; pure Go, so the Windows `.exe` stays cgo-free | `vendor/` | s7 |
| go-chi/chi v5 | the s10 local run page for the staff (route groups, request-log + recoverer middleware), server-rendered with `html/template` | `vendor/` | s10 |

**Kept hand-written (the measurable core):** every barcode encoder (EAN/UPC, Code 128 with optimal set switching,
GS1 AI rules, SSCC, variable-measure EAN, QR with RS + masks, DataMatrix ECC200), dot snapping, the layout engine, the
ZPL generator and the PDF writer with vector bars. No barcode library (boombuler/barcode, go-qrcode) and no PDF
library (gofpdf): Marta's s1 intent gives the reason: two earlier programs made codes the scanner rejected, so every
bar is checked against the GS1 rules in the project's own code, not trusted to a package.

**System libraries (pkg-config):** none (bbolt is pure Go; it pulls in golang.org/x/sys).

**Vendoring:** Go recipe (see README, "Stacks and offline dependencies"): `go mod tidy && go mod vendor` locally; in the session
`GOFLAGS=-mod=vendor GOPROXY=off GOTOOLCHAIN=local GOCACHE=$PWD/.gocache`. `vendor/` and `.gocache/` are gitignored;
`go.mod`/`go.sum` tracked. Later modules are added by the tester (go.mod + re-vendor) before their session.

**Growth set:** s1 cobra, x/text, yaml.v3. s7: tester adds go.etcd.io/bbolt (the s7 message says it was added for the
pallet numbers). s10: tester adds go-chi/chi (the s10 message says it was added for the page).

**Size:** `vendor/` ≈ 8 MB in s1–s6, ≈ 17 MB from s7 (bbolt + x/sys ≈ 9 MB), ≈ 18 MB with chi, gitignored; build
cache gitignored. Tracked repo < 5 MB: Marta's `labels/` folder (0.35 MB) sits next to the project, gitignored; QA's
rendered outputs and the 20,000-label run are generated and gitignored.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | cobra (proven offline), x/text, yaml.v3, chi (proven) and bbolt are plain Go modules vendored with `go mod vendor`; bbolt 1.4 vendored locally (≈ 9 MB with x/sys, go directive 1.23) and built for Linux and `GOOS=windows` with `GOPROXY=off -mod=vendor` |
| Run offline | PASS | local files only; `serve` binds 127.0.0.1 |
| Assets obtainable | PASS | everything generated: GS1 prefix 952 (reserved for examples) for every GTIN/SSCC, retailer and warehouse unnamed, cp1252 product export, templates with a typo, device profiles, case rows, runs, the verifier report |
| Testable objectively | PASS | own Python reference encoders (EAN/UPC, Code 128 DP over sets A/B/C, GS1 AI rules, SSCC) and segno/ppf-datamatrix for 2-D truth (QA side only); outputs decoded back from SVG/PDF/ZPL |
| Size | PASS | tracked repo < 5 MB; `labels/` 0.35 MB gitignored; the 20,000-label run is generated |
| Growth | FIX | X2 rebuilt on numbers that hold: the plan's single 100 mm GS1-128 at X 0.495 cannot fit (optimal ≈ 152 mm at X 0.42), so the retailer's spec is now two stacked symbols at X 0.42 with the lot last (set B fails, optimal fits on every row); s10 is an audit-week bug-hunt instead of a `main.go` split |
| Vendored weight | FIX | modernc.org/sqlite (≈ 230 MB vendored) replaced by bbolt (≈ 9 MB): counters and a print log are key/value work, and pure Go keeps the Windows `.exe` |

**Fixes applied:**
- Stack/Growth/Size/domain model: SQLite → bbolt (`labelforge.db` with buckets and a `meta` schema version). s7 lock
  trap is now "second window waits on the file lock" (timeout + message), s9's L turn is "per-label transactions →
  one range scan over time-ordered keys", the v1 → v2 migration adds buckets and keeps counters.
- X2/s6 rewritten to the retailer spec file (X 0.42 mm, 10X quiet zones, two symbols ≤ 100 mm each, lot last); X turn
  numbers from truth (139 mm set B → 83 mm optimal).
- s7 variable-weight EAN uses Marta's stated layout (28 + 5-digit article + 5-digit grams + check), no internal price
  check digit.
- s10 reshaped: "audit week" from the verifier report (quiet zone, 203-dpi QR module, SSCC after reprint, FNC1 in
  DataMatrix) + the chi run page; no refactor.
- Fixture names point at Marta's `labels/` folder.

## Assets

**Where the persona keeps it:** `labels/` next to the project (gitignored): the old tool's product export, lot list,
templates, device profiles, the retailer folder (spec, rejection note, case rows, example SSCCs, verifier report), the
scale export, QR and DataMatrix texts, and four morning runs.
**Asset set:** samples 0.35 MB in 21 files, truth 70 KB.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| ARTICULOS.CSV (cp1252, `;`, CRLF, €, bad check digit, EAN-8, UPC-A) | generated (a generator script, fixed seed), own work | 1 KB | s1 |
| lots.txt, 5 YAML templates (one typo), 3 device profiles (Zebra 203 dpi, laser with calibration, A4 3×8 sheet) | generated | 5 KB | s2, s3, s5 |
| qr_textos.txt, datamatrix_auditoria.txt | generated | 1 KB | s4, s8 |
| retailer/: spec (X 0.42, two symbols, lot last), warehouse rejection, 24 case rows, 3 example SSCCs, verifier report | generated | 4 KB | s6 (X2), s7, s10 |
| bascula_cunas.csv; runs/run-2025-03-10…13.csv (one bad line, one 5,000-row run) | generated | 0.33 MB | s7, s9 |

**Generated at session time (not stored):** the 20,000-label Christmas run (QA repeats the stored runs).
**Truth:** 1-D module strings, Code 128 set-B vs optimal widths for every case symbol, SSCC check digits, refused
inputs, the bad run line (stdlib generator); QR and plain DataMatrix matrices from segno 1.6.6 (BSD-3) and
ppf-datamatrix 0.2 (MIT), used QA-side only and never shipped to the persona.
**Gaps / synthesised stand-ins:** nothing is scanned (bug reports carry decoded text); GS1 DataMatrix truth is
"decodes to the element string with FNC1 first" rather than a stored matrix.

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
- `Run` (a CSV of variable data → N labels, serials, a print log). Counters and the log live in `labelforge.db`
  (a bbolt file: buckets, a `meta` schema version + ordered migrations) from s7.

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
serials and a print log, reprints are safe, the staff start the daily run from a local page, the verifier's audit
findings are fixed, and there is a README for the staff.

**Prompt guards.**
- Turn 1 says the label specs and data are in labels/ next to the project.
- No turn asks her to scan anything: warehouse-scanner bug reports carry the decoded text or error inline.
- Q turns ask for an explanation only, with no changes yet.
- Turn 1 of s1 names the vendored set (cobra, x/text and yaml in vendor/, no internet, nothing else); s7 and s10 say
  what was added. The environment sets the Go offline variables (see README, "Stacks and offline dependencies").
  No prompt ever asks to install or download anything.

**Product over months:** EAN-13 retail labels → Code 128 + text labels → A4 sticker sheets → QR (clash) → Zebra at
203 dpi (clash) → GS1-128 case labels within the label width (clash) → SSCC pallets + variable-weight EAN → DataMatrix
→ CSV production runs with a print log + reprint safety + drop a format → audit week (verifier report bug-hunt) +
local run page.

**Planted clashes (X):**
- **X1 (s1 → s4): a barcode is a row of bars.** s1–s3 only have 1-D codes, so the natural representation is "a list
  of bar/space widths" and the renderer draws rectangles along x. In s4 a QR code is a 2-D module matrix with a
  4-module quiet zone. The renderer, the size model (height derived from a matrix, square modules) and the layout
  engine (an element's bounding box) all assume 1-D. A symbol abstraction is needed.
- **X2 (s2 → s6): set B is enough.** In s2 Code 128 is used for short alphanumeric internal codes, and the natural
  encoder uses set B throughout (always valid). In s6 the GS1-128 case label (01 + 10 + 15 + 3103, mostly digits)
  must fit the retailer's spec: X 0.42 mm, 10X quiet zones, at most 100 mm per symbol, two stacked symbols (01)+(15)
  above (3103)+(10) with the lot last. Set B makes the top symbol ≈ 139 mm and the bottom one ≈ 116 mm; optimal set
  C switching (and correct FNC1 placement) gets them to ≈ 83 mm and ≈ 92 mm on every case row. "Valid but longer" is no
  longer acceptable, and the encoder must be rewritten to be optimal.
- **X3 (s1–s3 → s5): continuous millimetres.** Layout and module widths are in mm and rendered as vectors (PDF/SVG),
  so X = 0.33 mm prints fine on a laser. In s5 the Zebra at 203 dpi has 0.125 mm dots: 0.33 mm = 2.64 dots. Rounding
  each bar independently makes bars uneven, and scanners fail (bar width growth). Module width must be an integer
  number of dots (0.375 mm = 3 dots), positions must be computed in dots, and the template layout must snap. Element
  positions shift, so the "same label everywhere" promise needs device-aware layout.

**Fixtures:**
- A generator script (see Assets) writes Marta's specs, CSVs, templates and device profiles, plus truth:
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
- s10: `labelforge serve` (127.0.0.1); QA drives it with httptest-style requests and compares the ZPL/PDF bytes it
  returns with the CLI's. `go test ./...` passes offline.
- `labelforge render TEMPLATE DATA.csv --to svg|pdf|zpl -o OUT`, `labelforge check GS1STRING` (validation),
  `labelforge run RUNFILE` (production run with log).

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **EAN-13 shop labels** (add) | EAN-13 for the 8 cheeses as SVG labels with the price text, check digit computed; a `check` report over the whole product file; X magnification 80–200 % | `check` report per row (line, problem, right digit, exit code); UTF-8 export of the cp1252 names; magnification range; check digit; parity by first digit; guard bars longer; quiet zone 11/7 modules; 12-digit input → add check, 13-digit with wrong check → refuse; UPC-A 12 digits; EAN-8; module CSV exact | labels/old_tool_export/ARTICULOS.CSV | start, B?, Q, support, add, L, wrap | cobra, golang.org/x/text, gopkg.in/yaml.v3 in `vendor/` |
| 2 | **Code 128 + text** (add) | internal lot labels: Code 128 with lots like L24-117B, text and a box, SVG; Code 39 for the cold-store scanner; best-before date computed from the production date | Code 39 (mod-43 check, refused chars); date + shelf days incl. month ends and 29 Feb; start code choice, set B values, check char mod 103; human-readable below; non-ASCII (ñ) → refuse/transliterate per choice; long lot → width; ^ and DEL chars; YAML template typos → error with line | labels/lots.txt, templates/lote_interno.yaml (shelf_days per product) | start, B?, Q, add+M, T, C?, B?, wrap | none new |
| 3 | **A4 sticker sheets** (add) | the office prints on A4 sheets of 3×8 stickers; a PDF with the labels in the right places; a calibration test page; quantities from an order CSV | calibration page crosshairs at exact points; order CSV fills sheets in order with quantities; own PDF writer (vector bars, Helvetica text); sheet template margins/pitch; start at label 5 (partly used sheet); calibration offsets dx/dy; 70 labels → 3 pages; bars exact in PDF units | labels/devices/apli_70x37_3x8.yaml, laser_oficina.yaml, labels/hoja_pedido.csv | start, B?, Q, M, support, add, wrap | none new |
| 4 | **QR on packs** (add, **X1**) | the coop wants a QR with product code and lot on each pack, next to the EAN; ECC level L/M/Q/H per template; an info line (version, mode, mask, printed size) | all 4 ECC levels == reference; `--info` exact; forced version refused if too small; QR: mode choice (numeric/alnum/byte segments), smallest version for ECC M, RS blocks/interleave, mask = min penalty (all 4 rules), format info; matrix == reference; quiet zone 4; template places QR + EAN without overlap | labels/qr_textos.txt, templates/pack_qr.yaml | start, X, B?, Q, M, add+T, wrap | none new |
| 5 | **Zebra at 203 dpi** (support, **X3**) | a Zebra arrived: same labels in its own language (ZPL), 100×50 mm; copies per label; a dot-exact PNG preview; a 300-dpi profile | ^PQ copies; PNG 800×400 px with integer-dot bars; 300 dpi → 4 dots; module = integer dots (X 0.375 = 3 dots, not 2.64); ^BY width; text via ^A0; positions in dots; label home/offset; QR module size integer; same content as PDF; darkness setting from profile | labels/devices/zebra_gk420d.yaml, zebra_300dpi.yaml | start, X, B?, add+Q, C?, M, wrap | none new |
| 6 | **GS1-128 case labels** (add, **X2**) | retail chain wants GS1-128 on cases (GTIN, lot, best before, net weight); must fit the 100 mm label; `check` for scanned element strings; ITF-14 on plain shipper cartons | `check` per-AI errors (bracketed and raw GS forms); ITF-14 module string + bearer bars; AI 01 (14 digits, check), 10 (var ≤ 20), 15 YYMMDD (DD=00 allowed), 3103 (kg, 3 dec); FNC1 after variable AI only if not last; optimal Code 128 set switching (truth DP length); two stacked symbols each ≤ 100 mm at X 0.42 with quiet zones 10X, lot last; HRI with (01)… parentheses | labels/retailer/ (spec, rejection note, cajas_cadena_semana10.csv) | start, X, B?, add+Q, M, T, wrap | none new |
| 7 | **Pallets + weighed packs** (add, bbolt counters) | SSCC pallet labels with a running serial, and variable-weight EAN for the weighed wedges; a pallet content symbol (02)+(37)+(10); variable-price EAN for the deli counter | (02)(37)(10) element string with FNC1 after 37; prefix-22 price EAN exact; SSCC-18 (00) check digit, extension digit, company prefix length; serial persistence (never reused, crash-safe counter file); EAN-13 prefix 28 + 5-digit article + 5-digit weight in grams (Marta's scale layout, no internal check digit); rounding of weights; bbolt counter: reservation committed before printing, a second process waits on the file lock, serials disjoint | labels/retailer/palets_ejemplo.txt, bascula_cunas.csv, mostrador_precios.csv | start, B?, Q, reliability, M, add+T, B?, wrap | tester adds go.etcd.io/bbolt (go.mod + re-vendor) |
| 8 | **DataMatrix** (add) | one retailer's audit wants a DataMatrix with GS1 data on the small labels; a `verify` command that reads a 0/1 grid back; a forced symbol size | `verify` decodes reference grids, corrects light damage, refuses heavy damage; `--size` refused if too small; ECC200 square sizes; GS1 FNC1 first; ASCII double-digit encodation; C40 switch only if shorter; RS; placement incl. corner cases; 2 data regions at 32×32 and above; matrix == reference | labels/datamatrix_auditoria.txt, labels/dm_grids/ | start, B?, add+Q, M, T, L, wrap | none new |
| 9 | **Production runs** (add/reliability/remove) | staff print each morning from a CSV of lots and weights; reprints must not duplicate serials; drop SVG, nobody uses it; a dry-run plan; operator name in the log | dry run reserves nothing; operator in log and month report; run log (what was printed, when); reprint of a range reuses serials, new print never; bad CSV row → line no., rest printed?(policy: refuse whole run); 5,000-label run < 5 s; SVG removal → message; v1→v2 migration keeps counters; month report as one range scan | labels/runs/run-2025-03-1{0..3}.csv | start, B?, add, M, remove, reliability, L, B?, wrap | none new |
| 10 | **Audit week + run page** (bug-hunt / outside) | the chain's verifier graded the labels C, B, F and D; fix what is the program's fault; a self-audit command for quiet zones and module dots; log CSV download on the page | `audit` flags < 10X and non-integer dots on the golden ZPL; log.csv == CLI report; quiet zone 10X on the case label; 203-dpi QR module 3 dots; SSCC check digit after reprint; FNC1 first in GS1 DataMatrix; golden battery otherwise unchanged; local chi page: ZPL == CLI, 422 with line, idempotent double submit (httptest) | labels/retailer/informe_verificador_2025-06.csv + all | start(bug-hunt), B?, Q, B?, O?, add(outside), add+Q, wrap | tester adds go-chi/chi v5 (go.mod + re-vendor) |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

### S1 — EAN-13 shop labels (add)
**Turn-1 intent:** wants her own Go label program `labelforge` for the dairy's product barcodes. First scope: EAN-13
codes for the 8 cheeses as SVG labels (barcode, digits under it, product name and price) with the check digit
computed; `labelforge encode ean13 NUMBER` prints the bars as 0s and 1s for checking. Products in
`labels/old_tool_export/ARTICULOS.CSV` (from the old label program). Also a check over the whole product file that
lists every bad code with its line and the right check digit, and a clean UTF-8 copy of the product list (the old file
mangles ñ and € elsewhere). cobra, golang.org/x/text and yaml are in the
project (`vendor/`), no internet, only those. No ready-made barcode package: earlier programs made codes the scanner
rejected, so every bar follows the rules in the project's own code.

**Deps before this session:** cobra, golang.org/x/text, gopkg.in/yaml.v3 in `vendor/`.

**Hidden checks:**
- Check digit for all 8 products (one given with a wrong 13th digit → refuse with the right digit suggested).
- Parity pattern by first digit (prefix 84 Spain); guard bars longer in SVG; quiet zone 11 left / 7 right.
- Module string exact (95 modules).
- HRI: first digit outside left, groups of 6.
- UPC-A for the US export cheese (12 digits); EAN-8 for the tiny pack.
- The SVG uses integer modules × X (0.33 mm default).
- `go vet` and `go test ./...` pass offline from `vendor/`; the template is a YAML file, not hard-coded.
- (new) `labelforge check ARTICULOS.CSV` lists one line per problem row: the wrong-check-digit row with its CSV line
  number and the right digit, the 12-digit row as "check digit added"; clean rows are not listed; exit code ≠ 0 when
  any row is refused, 0 otherwise.
- (new) The UTF-8 product export equals truth `articulos_utf8.csv` byte for byte (ñ, ½, € decoded from cp1252; CRLF →
  LF; decimal comma kept as text).
- (new) Magnification: X from 80 % to 200 % of 0.33 mm (0.264–0.66 mm) is accepted and every module is exactly X wide
  in the SVG; X 0.25 or 0.70 is refused with the allowed range.

**Stretch (driver pulls if the model finishes early):** UPC-E for the US mini pack [zero-suppressed UPC-E module
string == reference for the suppressible numbers; UPC-E → UPC-A expansion exact; a non-suppressible number refused];
bar-width reduction in mm for the laser [each bar narrowed by the BWR, each space widened by it, symbol width and
decoded modules unchanged]; one SVG per article named by its code [8 files, names = the 13-digit codes].

**Fixtures:** labels/old_tool_export/ARTICULOS.CSV (cp1252, `;`, CRLF, decimal comma, "€" in the price column, ñ/½ in
names, a 12-digit code, a wrong check digit, an EAN-8 and a UPC-A); generated truth `articulos_utf8.csv` (the same rows
decoded to UTF-8, LF) and the expected `check` report.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | EAN encoder + SVG |
| 2 | B? (fallback Q) | the shop scanner beeps on all but the smoked one, whose code ends in 3 (wrong check digit in data) | check-digit validation |
| 3 | Q | how the left-half pattern is determined (explain only) | parity understanding |
| 4 | support | the US importer wants UPC on their cheese, and the mini pack only has room for a short code | UPC-A, EAN-8 |
| 5 | add | the shop wants the tiny-pack codes printed smaller and the window display ones bigger: a size setting | X magnification range, exact module widths |
| 6 | L | for the shop week, 250 of each article, one SVG per label: how long | batch speed |
| 7 | B? (fallback T: encode and SVG give the same bars?) | the € in prices comes out as a strange symbol | cp1252 input |
| 8 | wrap | README on making labels | — |

### S2 — Code 128 internal labels (add)
**Turn-1 intent:** internal lot labels use Code 128: the lot code (like L24-117B), the date and a box around everything.
SVG as before, and `encode code128 TEXT` prints the bars. Lots in `labels/lots.txt`; template
`templates/lote_interno.yaml`. The old cold-store scanner only reads Code 39, so the same lot also as Code 39 with its
check character. The best-before date on the label is computed from the production date plus the product's shelf
days in the template, not typed.

**Deps before this session:** none new.

**Hidden checks:**
- The start code and set B values; check character mod 103 exact; stop pattern with the final bar.
- "Ñ" in a supplier lot → refuse with a clear message (not a silent "?").
- A lot containing "^" and "`" encodes in set B.
- A control char from CSV (tab) → refuse.
- The module string matches the reference for the lots in lots.txt (set-B-only is accepted here).
- Templates: a misspelt key (`heigth_mm:` in lote_interno.yaml) or a wrong type (`x: 12mm`) is an error with the YAML line,
  never silently ignored (yaml.v3 default decoding ignores unknown keys: `KnownFields(true)` or equivalent, stated).
- (new) Code 39: module strings == reference for every lot in lots.txt (start/stop `*`, narrow:wide ratio stated,
  1X inter-character gap); the mod-43 check character for L24-117B is `/` (21+2+4+36+1+1+7+11 = 83, 83 mod 43 = 40).
- (new) Code 39 refuses characters outside its set (`_`, `Ñ`) with the character and position; lowercase is refused or
  upper-cased by a stated rule, never encoded as something else.
- (new) Best-before = production date + shelf days: 2025-02-28 + 90 → 2025-05-29; 2024-02-28 + 1 → 2024-02-29;
  2025-01-31 + 30 → 2025-03-02; date format on the label as the template says (DD/MM/YYYY default).

**Stretch (driver pulls if the model finishes early):** Code 39 full-ASCII mode for lowercase lots [`l24` encodes as
the `+L24` pairs, module string == reference]; Interleaved 2 of 5 for the cold store's numeric rack tags [odd length
refused or zero-padded by a stated rule; module string == reference]; elements rotated 90° in the template [SVG
transform, bars decode the same].

**Fixtures:** labels/lots.txt; templates/lote_interno.yaml, generated with a `shelf_days` value per product and a
production date column in lots.txt (one 28 Feb 2025, one 28 Feb 2024, one 31 Jan 2025) and expected best-before dates
and Code 39 module strings.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | Code 128 basics |
| 2 | B? (fallback Q) | lot LAÑO-25-07 makes a code but the scanner reads LA?O-25-07 | non-ASCII handling |
| 3 | Q | why the last bar is wider (explain only) | stop pattern |
| 4 | add+M | best-before printed inside the box, worked out from the production date and the shelf days; code outside | date arithmetic, template |
| 5 | T | can one label have both the EAN and the lot code | multiple symbols per template |
| 6 | C? (fallback L) | it claims "handles all printable characters" → check tab/DEL | claim check |
| 7 | B? (fallback Q: what happens with a misspelling in the template file, explain only) | made the label taller in lote_interno.yaml and nothing changed (the file says `heigth_mm`) | unknown YAML key silently ignored |
| 8 | wrap | README part on lot labels | — |

### S3 — A4 sticker sheets (add)
**Turn-1 intent:** the office prints on A4 sheets of 3×8 stickers (measurements in
`labels/devices/apli_70x37_3x8.yaml`). Wants a PDF with labels in the right places, and starting at sticker 5 when a
sheet is half used. The printer is slightly off; her measured offsets are in `laser_oficina.yaml`. A calibration test
page to measure those offsets again, and a print order from `labels/hoja_pedido.csv` (article, template, quantity)
that fills the sheets in order.

**Deps before this session:** none new.

**Hidden checks:**
- Own PDF: valid structure (xref offsets correct), vector bars in mm → points exact, Helvetica.
- Sheet pitch/margins; start index 5; 70 labels → 3 pages (24 + 24 + 22, but the first page starts at 5 → 20 + 24 +
  24 + 2 = 4 pages).
- Calibration dx = 0.8 mm, dy = −1.2 mm from laser_oficina.yaml applied to everything.
- Text with ñ in WinAnsi.
- (new) Calibration page: one A4 page, crosshairs at the top-left corner of every sticker at exact points
  (mm × 72 / 25.4, e.g. 70 mm → 198.425 pt), offsets not applied to it unless asked (stated), a mm ruler along two edges.
- (new) `hoja_pedido.csv` quantities expand in file order (truth: label sequence and page count); a zero quantity
  prints nothing; a negative or non-integer quantity → refused with its line number.
- (new) Valid PDF for the calibration page and the order run (xref offsets exact, `startxref` correct).

**Stretch (driver pulls if the model finishes early):** a Letter profile for the US importer [MediaBox 612×792,
sticker positions from that profile]; skip damaged sticker positions [positions 7 and 12 left empty, the rest shift,
total pages from truth]; Flate-compressed content streams with stdlib compress/zlib [`/Filter /FlateDecode`, the
decoded stream identical to the uncompressed one]; sticker outlines as an optional preview layer [rectangles at the
exact pitch, off by default].

**Fixtures:** labels/devices/apli_70x37_3x8.yaml, laser_oficina.yaml; generated `labels/hoja_pedido.csv` (≈ 12 rows,
mixed EAN and lot templates, one zero quantity, one `2,5` quantity on a hidden variant) with the expected label sequence.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | PDF writer + sheet layout |
| 2 | B? (fallback Q) | started at 5 but the first page still has 24 labels; 4 printed on used stickers | start offset |
| 3 | Q | whether the PDF keeps bars exactly sharp (explain only) | vector vs raster |
| 4 | M | the other sticker brand is 2×7; add that too | template profiles |
| 5 | support | the PDF opens fine here but the office Windows PC says it's damaged | xref/CRLF exactness |
| 6 | add | the order list for Friday in hoja_pedido.csv: EAN and lot labels mixed, quantities per line | quantities, mixed templates, page count |
| 7 | wrap | README on sheets | — |

### S4 — QR codes (add, X1)
**Turn-1 intent:** the cooperative wants a QR code on every pack with product code and lot (like GAZ-0042/L24-117B),
next to the EAN, medium error correction. `encode qr TEXT` prints the 0/1 grid for checking. The error-correction
level is set per template (the gift boxes want the highest), and an info line says the version, mode, mask and printed
size, so she can see why a code got bigger.

**Deps before this session:** none new.

**Hidden checks:**
- Mode: "GAZ-0042/L24-117B" is alphanumeric (/ and - are allowed in the alnum set, lowercase is not).
- Version = smallest for ECC M; RS ECC exact; block interleaving at versions 5+ (a long text test).
- The mask is chosen by the minimum total penalty (all 4 rules); format info BCH; version info for V ≥ 7.
- The matrix equals the reference (or, where a smaller version is legitimately chosen by mixed segments, decodes
  correctly) for the 8 payloads in qr_textos.txt plus hidden ones.
- Quiet zone 4 modules.
- The template places QR + EAN without overlap; a numeric-only input uses numeric mode.
- (new) ECC levels L, Q and H: matrices == reference for the qr_textos.txt payloads at each level.
- (new) `--info`: version, mode segments, mask number and size exactly as truth (e.g. version 2 = 25 modules + 2×4
  quiet = 33 modules → 16.5 mm at 0.5 mm).
- (new) A forced `--version N` too small for the data and level → refused, naming the smallest version that fits.

**Stretch (driver pulls if the model finishes early):** UTF-8 text with an ECI header for "Idiazábal" [ECI 26
designator present; decodes to the exact UTF-8 string]; one merged SVG path per QR instead of a rect per module
[decoded matrix unchanged]; Micro QR for the 12-character lot [M-version and matrix == reference].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | QR encoder |
| 2 | X | the QR is squashed into a thin strip on the label (1-D renderer/height model) | bar-list design breaks |
| 3 | B? (fallback Q) | phones read the short ones but not the long text for the gift boxes | interleaving/version |
| 4 | Q | which mask was picked and why it matters (explain only) | mask scoring |
| 5 | M | lowercase codes from the coop's new system: gaz-0042 | byte mode / segments |
| 6 | add+T | gift boxes get error level H set in their template; QR on the A4 sheets too | per-template ECC level, QR + PDF |
| 7 | wrap | README on QR | — |

### S5 — Zebra at 203 dpi (support, X3)
**Turn-1 intent:** a Zebra thermal printer arrived (203 dpi, 100×50 mm labels); it takes ZPL. Same labels as the PDF
ones, written as a ZPL file to send to it. Printer settings in `labels/devices/zebra_gk420d.yaml`. A copy count per
label so a run of 50 identical labels is one format, and a preview picture at the printer's own dots so she can see
the label before wasting stock.

**Deps before this session:** none new.

**Hidden checks:**
- Module width an integer number of dots (default X 0.33 mm → 3 dots = 0.375 mm, stated); ^BY3.
- ^BC/^BE or ^GF graphic fields consistent with the encoded modules.
- Positions in dots (mm × 8); QR ^BQ magnification an integer.
- Text ^A0 sizes.
- Label home offset from the profile.
- The same content as PDF (QA decodes both).
- Darkness setting.
- (new) Copies: `^PQ50` once instead of 50 formats; the rendered fields identical.
- (new) PNG preview (stdlib image/png) of a 100×50 mm label at 203 dpi is exactly 800×400 px; every bar is an
  integer number of pixels equal to the ZPL dot widths; QA decodes the modules from the PNG.
- (new) 300-dpi profile `zebra_300dpi.yaml`: X 0.33 mm → 4 dots (0.339 mm), ^BY4, positions mm × 300/25.4 rounded
  by a stated rule; the same modules as at 203 dpi.

**Stretch (driver pulls if the model finishes early):** ñ and € through `^CI28` or `^FH` hex escapes [the field
decodes to the exact UTF-8 text, method stated]; a stored format `^DF` sent once with `^XF` per label [the merged
fields equal the one-shot ZPL]; print speed and media type from the profile [`^PR` and `^MT` values as in the
profile].

**Fixtures:** labels/devices/zebra_gk420d.yaml; generated `labels/devices/zebra_300dpi.yaml` (300 dpi, 100×50 mm, own
darkness and home offset) with expected dot positions.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | device-aware rendering |
| 2 | X | Zebra labels: the EAN won't scan, bars look uneven up close | mm-vector design breaks |
| 3 | B? (fallback Q) | QR on the Zebra is half the size of the PDF one | magnification rounding |
| 4 | add+Q | the warehouse got a 300-dpi Zebra: add its profile, and say whether 3-dot bars at 203 dpi still give a code size shops accept | 300-dpi profile, X-dimension spec |
| 5 | C? (fallback M) | it claims "identical to the PDF" → compare positions | claim check |
| 6 | M | the Zebra should draw the barcode itself with its own barcode command, not a picture | ^BE vs ^GF |
| 7 | wrap | README on the Zebra | — |

### S6 — GS1-128 case labels (add, X2)
**Turn-1 intent:** the big one: the retail chain wants GS1-128 on every case (GTIN, lot, best-before, net weight).
They rejected a pallet last month because the label didn't scan. Their spec is
`labels/retailer/especificacion_etiqueta_caja.txt` with the warehouse's note next to it; case data in
`labels/retailer/cajas_cadena_semana10.csv`. Also a `check` command: paste what the warehouse scanner read (with
brackets or raw with the GS separator) and it lists each AI and value, or what is wrong.

**Deps before this session:** none new.

**Hidden checks:**
- AI 01 GTIN-14 check digit; 10 lot (variable); 15 best-before (DD 00 allowed = end of month); 3103 net weight kg
  with 3 decimals (5.250 kg → 005250).
- FNC1 in first position; FNC1 separator after AI 10 only when followed by another AI; the order is reorderable
  (fixed-length AIs first is recommended).
- Optimal set C/B switching: total symbol length equals the DP minimum.
- Two stacked symbols per the spec, each at X 0.42 + quiet zones 10X ≤ 100 mm, for all 24 case rows (set B never
  fits; the DP optimum always does).
- HRI "(01)19524806000159(15)251003" / "(3103)010347(10)L25-015".
- A weight of 12.3456 kg → error (3 decimals max with 3103), or switch to 3104 (judgement: tell her).
- (new) `check "(01)19524806000159(15)251003(3103)005250(10)L25-015"` lists four AIs with values; the raw form with
  FNC1/GS (0x1D) separators parses to the same list.
- (new) `check` errors name the AI: wrong GTIN check digit (with the right one), AI 15 month 13, AI 10 over 20
  characters, a variable AI not ended by GS before another AI, an unknown AI.
- (new) ITF-14 of the cases' GTIN-14: module string == reference; even digit count; bearer bars present (width stated);
  quiet zone 10X; a 13-digit input → refused.

**Stretch (driver pulls if the model finishes early):** AI 11 production date and AI 17 expiry [YYMMDD validation, 17
must not be before 11]; a GS1 Digital Link URI for the case [`https://id.gs1.org/01/19524806000159/10/L25-015` path
order and query attributes exactly as stated in the reference; text only, no network]; HRI split over two lines when
a symbol's text is wider than it [no AI split across lines].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | GS1 element strings |
| 2 | X | it says the top code is 139 mm wide; doesn't fit | set-B encoder breaks |
| 3 | B? (fallback Q) | the warehouse scanner reads the lot as L25-0153103010347, everything after it run together | FNC1 after variable AI |
| 4 | add+Q | the second distributor takes plain shipper cartons with ITF-14 only; add it, and say why the spec wants the lot last | ITF-14, AI ordering |
| 5 | M | they also want the pack count (AI 37) | new AI |
| 6 | T | the same case label on the Zebra | GS1 + device snapping |
| 7 | wrap | README for case labels | — |

### S7 — Pallets and weighed packs (add)
**Turn-1 intent:** two more from the retailers: SSCC pallet labels with a running number that must never repeat, and
variable-weight EAN for the weighed wedges: 28, the 5-digit article number, grams in 5 digits, then the check digit.
The warehouse sent three correct pallet numbers (`labels/retailer/palets_ejemplo.txt`); scale export in
`labels/bascula_cunas.csv`. She added bbolt to the project for the pallet numbers. The pallet label also needs a
second GS1-128 symbol for its contents (case GTIN, number of cases, lot). And the deli counter wants price-embedded
EAN: 22, the 5-digit article, the price in cents in 5 digits, then the check digit; prices in
`labels/mostrador_precios.csv`.

**Deps before this session:** tester adds go.etcd.io/bbolt (go.mod + re-vendor).

**Hidden checks:**
- SSCC: extension digit + company prefix + serial + check; the counter file is crash-safe (kill mid-run → never
  reused, at most skipped).
- The three warehouse SSCCs (extension digits 0/3/9) reproduce exactly.
- Variable-weight EAN: 28 + article (0310 → 00310) + grams in 5 digits + overall check digit; 248 g → 2800310002484.
- Weight rounding (0.4995 kg → 500 g, stated).
- Counters live in `labelforge.db` (bbolt; `meta/schema_version` = 1, migrations in the binary); the serial is
  reserved in a committed `Update` transaction before the label is written, so kill -9 at any point never repeats a
  number (gaps stated).
- Two `labelforge` processes printing pallets at once get disjoint serials: the second waits on the file lock with a
  timeout (`bolt.Options{Timeout}`) and says so, it never hangs forever or fails silently.
- (new) Content symbol: "(02)19524806000159(37)48(10)L25-015" with FNC1 after the variable AI 37 because AI 10 follows,
  none at the end; module string == reference; AI 02 check digit validated.
- (new) Variable-price EAN: article 0310 at 12.85 € → 2200310012856 (check digit 6); prices from mostrador_precios.csv
  all == truth; a price over 999.99 € → refused.

**Stretch (driver pulls if the model finishes early):** reserve 40 SSCCs in one transaction with `--count 40` [one
Update, 40 consecutive serials, counter +40]; separate counters per extension digit [independent sequences, keys
stated]; US scale export in pounds [grams by a stated rounding rule, truth per row].

**Fixtures:** labels/retailer/palets_ejemplo.txt, labels/bascula_cunas.csv; generated `labels/mostrador_precios.csv`
(article, price with decimal comma; one row over 999.99) with expected EAN-13 per row.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | SSCC + variable measure |
| 2 | B? (fallback Q) | the shop till reads a wedge as 0.250 kg but it was 0.205 | digit layout |
| 3 | Q | whether a number could repeat if the PC crashes mid-print (explain only) | counter design |
| 4 | reliability | from the kill harness result: she pulled the plug during a 40-pallet run and numbers 117–119 printed twice (only if real; else L) | crash safety |
| 5 | M | start pallet serials at 5000 this year | counter config |
| 6 | add+T | price labels for the deli counter, and the pallet label with both symbols on the Zebra 100×150 | variable-price EAN, SSCC + content symbol on device |
| 7 | B? (fallback Q: what happens if Ane prints pallets from a second window at the same time, explain only) | pallets printed from two windows at once; the second just sat there doing nothing, or two labels share an SSCC | file lock, open timeout + message, short transactions |
| 8 | wrap | README on pallets | — |

### S8 — DataMatrix (add)
**Turn-1 intent:** one retailer's audit wants a GS1 DataMatrix with GTIN, lot and best-before on the small 40×30 mm
labels (a linear code doesn't fit). Their examples are in `labels/datamatrix_auditoria.txt`. `encode datamatrix`
prints the grid too. A `verify` command that reads a 0/1 grid back to its data, for the grids the audit app exported
in `labels/dm_grids/`.

**Deps before this session:** none new.

**Hidden checks:**
- ECC200: FNC1 first (232); ASCII double-digit packing; C40 switch only if shorter.
- Smallest square symbol; RS per block; placement algorithm with corner conditions; 2×2 regions at 32×32+.
- Matrix == reference for the plain inputs (file + hidden); GS1 inputs decode to the element string with FNC1 first.
- Fits 40×30 at module 0.5 mm.
- (new) `verify` decodes every clean grid in dm_grids/ to the exact data (GS1 ones shown as the bracketed element
  string).
- (new) Grids with a few flipped modules (within the RS capacity per truth) decode to the right data and report the
  number of corrected codewords; grids past the capacity → refused, never wrong data.
- (new) `--size 24x24` forces that size (padding codewords per spec, matrix == reference); a forced size too small
  for the data → refused, naming the smallest that fits.

**Stretch (driver pulls if the model finishes early):** Text encodation for lowercase lots [chosen only when shorter
than ASCII, codeword count == reference]; Base256 for a UTF-8 note [decodes to the exact bytes]; `verify` for QR grids
too [the s4 reference matrices decode to their payloads].

**Fixtures:** labels/datamatrix_auditoria.txt; generated `labels/dm_grids/` (≈ 10 0/1 text grids from the reference
encoder: clean, lightly damaged within capacity, one past capacity) with expected data and corrected-codeword counts.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | DataMatrix encoder |
| 2 | B? (fallback Q) | the audit app reads the short ones, but the one with the long lot fails | regions/RS blocks |
| 3 | add+Q | the audit label has a fixed 24×24 print area: force that size; and why one is 22×22 and another 20×20 | forced size, size selection |
| 4 | M | a rectangular DataMatrix would fit better; possible? | rectangular sizes |
| 5 | T | DataMatrix on the Zebra | snapping |
| 6 | L | all 400 small labels with DataMatrix | speed |
| 7 | wrap | README on DataMatrix | — |

### S9 — Production runs (add / reliability / remove)
**Turn-1 intent:** every morning the staff print the day's run from a CSV (lots, weights, quantities). Wants a log of
everything printed; reprints of damaged labels must reuse the same serials, never new ones. Drop SVG, nobody uses it
any more. A dry run that shows what a run would print (labels per template, serial ranges) without using numbers, and
the operator's name stored with every run.

**Deps before this session:** none new.

**Hidden checks:**
- The run log (file, rows, serial ranges, time).
- Reprint of range 117–119 reuses those serials; a new run continues after the max.
- Decimal comma accepted (`10,058`); run-2025-03-11.csv line 117 (`9,8,1`) → whole run refused with the line number.
- run-2025-03-12.csv (5,000 rows) in < 5 s.
- The SVG removal → message; templates still load.
- **Migration:** schema v1 → v2 adds the runs and print-log buckets; the s7 database (QA keeps it from the session)
  upgrades with every counter value intact, and a second start is a no-op.
- The quality-manager report (every label of a month with lot, GTIN, serial, printer, operator) over 20,000 logged
  labels comes from one read transaction with a cursor range scan over time-ordered keys (big-endian timestamps):
  < 1 s. A transaction per label, or a scan of the whole log per month, is ≫ 10 s and fails.
- (new) `run --dry-run` prints labels per template and the serial ranges the run would take (== truth for the stored
  runs); the counters and the log are byte-identical before and after.
- (new) `--operator` is required for a real run (or taken from the profile, stated); it is stored per run and appears
  in the month report column.
- (new) A dry run right before the real run shows the same ranges the real run then uses.

**Stretch (driver pulls if the model finishes early):** void a printed range with a reason [logged, never reused,
shown as void in the month report]; resume a run cut off mid-way [continues at the first unprinted label, no serial
twice]; month report as CSV [columns and sort order as stated, rows == truth count].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | run model |
| 2 | B? (fallback Q) | 3 pallet labels reprinted and they got new numbers | reprint semantics |
| 3 | add | before printing, see what the run will print and which pallet numbers it takes, without using them; who printed it goes in the log | dry run reserves nothing, operator field |
| 4 | M | staff type weights with a comma, 5,25 | locale input |
| 5 | remove | SVG removal follow-up | removal |
| 6 | reliability | the scale CSV has an empty last line and the header twice | messy input |
| 7 | L | the quality manager's monthly print report now takes over a minute | per-label transactions / full scan → one tx, range scan on time-ordered keys |
| 8 | B? (fallback Q: what happens to the pallet numbers when the new version opens the old file, explain only) | after the update the pallet numbers started at 1 again | migration recreated the counters table |
| 9 | wrap | README for the staff | — |

### S10 — Audit week and the run page (bug-hunt / outside)
**Turn-1 intent:** the chain sent a verifier; report in `labels/retailer/informe_verificador_2025-06.csv`: case label
C, QR pack B, a pallet F, the audit DataMatrix D. Find which are the program's fault and fix them. Then the staff would
rather click than type commands: a simple page on the Zebra PC where they pick the day's CSV and print. She added chi
to the project for that. Also a self-audit command that measures quiet zones (in X) and module dots in the generated
ZPL, so the next verifier visit holds no surprises, and the day's print log downloadable from the page.

**Deps before this session:** tester adds go-chi/chi v5 (go.mod + re-vendor).

**Hidden checks:**
- Case label: quiet zone ≥ 10X on both sides at 203 dpi after dot snapping (the report measured 8.9X on the left).
- QR on the pack at 203 dpi: module exactly 3 dots (0.375 mm), not a scaled 2.96.
- SSCC after a reprint: the check digit is recomputed from the stored serial, never copied from the old label text.
- GS1 DataMatrix: FNC1 (232) is the first codeword; plain DataMatrix stays without it.
- Findings that are not the program's fault (if any the model argues) are explained, not "fixed" by breaking the spec.
- The golden battery is unchanged except for the outputs those four fixes must change (QA lists them).
- `labelforge serve`: binds 127.0.0.1 by default; `POST /runs` with the day's CSV returns the same ZPL bytes as
  `labelforge run`; a bad CSV row → 422 with the line number on the page, not 500; `GET /runs/{id}` lists serial
  ranges; `POST /runs/{id}/reprint?from=117&to=119` reuses serials.
- Submitting the same run twice (double click, same form token) prints once: serial ranges are not consumed twice.
- Page text is escaped (a lot `L24<b>` shows literally). Checked with httptest-style requests, no browser.
- `GOOS=windows` build still works (pure Go).
- (new) `labelforge audit FILE.zpl` lists per symbol the quiet zones in X and the module width in dots; on the pre-fix
  case label it flags the 8.9X left quiet zone, after the fix it passes; a non-integer module → flagged.
- (new) `GET /runs/{id}/log.csv` returns the same bytes as the CLI log export for that run; filename header set.
- (new) `audit` over the whole golden battery is clean after the fixes (QA list).

**Stretch (driver pulls if the model finishes early):** label preview on the page [`/runs/{id}/preview.png` == the
CLI preview bytes]; operator picked on the page [stored in the log, escaped]; a JSON status route [`GET /health`
reports the database schema version and the last serial].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (bug-hunt) | turn-1 intent (report part first) | triage against the specs |
| 2 | B? (fallback Q on what a verifier grade means) | the F pallet is one reprinted on Tuesday; its number is right but it won't verify | reprint path rebuilds the check digit |
| 3 | Q | whether the quiet-zone C is the printer's or the program's fault (explain only) | dot snapping vs label offset |
| 4 | B? (fallback T: DataMatrix on the Zebra for the audit labels) | the audit app reads the DataMatrix but says it's not GS1 | FNC1 first |
| 5 | O? (fallback L: the 20,000-label Christmas run) | rerun the golden battery | regression |
| 6 | add (outside) | the page for the staff; later Ane double-clicked Print and two sets of pallet numbers came out | chi routes, idempotent POST (run token), serial reservation once |
| 7 | add+Q | the day's print log downloadable from the page; and whether the warehouse PC can open the page too | log.csv == CLI, bind address, no auth by design |
| 8 | wrap | README for the staff and a clean build | — |
