# invoicer — invoicing with German e-invoices for a one-person architecture office (C# / .NET 8, Spectre.Console + CsvHelper + xunit; ASP.NET Core from s7, EF Core Sqlite from s9, offline)

**Domain:** small business / finance / documents · **Depth:** 5/5 · **Toolchain:** .NET 8 SDK
(with the ASP.NET Core shared framework)

**Persona:** Anja, 46, freelance architect in Cologne-Ehrenfeld with one part-time drafter (Mehmet). Before going
freelance she spent ten years writing C# Revit add-ins and Dynamo scripts for a large Düsseldorf practice. She bills
loft conversions, extensions and two city school projects in HOAI phase instalments, her Steuerberater keeps sending
invoices back, and the city needs XRechnung. Strong desktop C#, new to web apps, EF Core and e-invoice XML. Senior and
organised. She thinks in projects and phases and wants the data model to match.

**Why not an existing tool:**
- Cloud invoicing (sevDesk, lexoffice) means accounts and subscriptions. She refuses to put client contracts in the
  cloud.
- The OSS options are either heavy web apps (Invoice Ninja) or libraries (Mustang for ZUGFeRD) needing a build chain.
- None handles architect-style progress/final invoicing with correct deductions.

She wants a local tool, files in a folder she can back up, and output her Steuerberater and the city accept.

## Stack

**Language / toolchain:** C# 12 / .NET 8 SDK, one solution (`Invoicer` console app + `Invoicer.Core` library +
`Invoicer.Tests`), built with `dotnet build`, tests with xunit via `dotnet test`. From s7 the console app is a
`Microsoft.NET.Sdk.Web` project that also serves a local page.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| Spectre.Console + Spectre.Console.Cli 0.50 | subcommands (`issue`, `pdf`, `xml`, `storno`, `remind`…) with typed settings, tables for `list` | `vendor/nuget/*.nupkg` | s1 |
| CsvHelper 33 | timelogs, bank exports (`;`, decimal comma, preamble lines), DATEV-style CSV out | `vendor/nuget` | s2 (pre-vendored in s1) |
| xunit 2.9 + runner + Microsoft.NET.Test.Sdk 17.12 | unit tests on the money/VAT rules next to the code | `vendor/nuget` | s1 |
| ASP.NET Core minimal API (shared framework) | local payment-review page and JSON endpoints on 127.0.0.1 (s7), hours entry for Mehmet (s10) | no package (shared framework) | s7 |
| Microsoft.AspNetCore.Mvc.Testing 8.0 | `WebApplicationFactory` tests of the page and API without a browser or a port | `vendor/nuget` | s7 |
| Microsoft.EntityFrameworkCore.Sqlite 8.0.34 (+ .Design, `dotnet-ef` 8.0.34 local tool) | s9 move from text files to a SQLite store with versioned migrations; LINQ over documents, lines, payments and reminders | `vendor/nuget`, tool manifest `.config/dotnet-tools.json` | s9 |

**Kept hand-written (the measurable core):** the PDF writer (objects, xref, WinAnsi text, AFM widths, page breaking,
TrueType subsetting, PDF/A-3 + XMP + embedded file), the XRechnung CII writer and our business-rule checks, VAT and
deduction logic, numbering, payment matching and statutory interest. No PDF or e-invoice library (QuestPDF, PdfSharp,
iText, ZUGFeRD-csharp) is vendored; Anja's s1 intent gives the reason (the e-invoice rules are picky and she wants to
know exactly what is in the file). XML is written with BCL `System.Xml`; cp1252 via `CodePagesEncodingProvider` (BCL).

**System libraries (pkg-config):** none (SQLite comes inside the EF Core package as SQLitePCLRaw e_sqlite3).

**Vendoring:** .NET recipe (see README, "Stacks and offline dependencies"): flat `vendor/nuget/` feed + `nuget.config` with `<clear/>`, the vendor feed
and `globalPackagesFolder=.nuget/packages`; build with `--disable-build-servers -p:UseSharedCompilation=false`; no
`dotnet new`. `vendor/`, `.nuget/`, `.dotnet-home/`, `.tmp/`, `bin/`, `obj/` are gitignored; `vendor/nuget` is delivered
alongside the project. The csproj `PackageReference` versions are the lock (plus `packages.lock.json` with
`RestorePackagesWithLockFile`). The environment also sets: `DOTNET_CLI_HOME=$PWD/.dotnet-home
TMPDIR=$PWD/.tmp MSBUILDDISABLENODEREUSE=1 DOTNET_CLI_USE_MSBUILD_SERVER=0 DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1
DOTNET_GENERATE_ASPNET_CERTIFICATE=false`. From s9: `dotnet tool restore` (offline from the feed), then
`dotnet build --disable-build-servers` and `dotnet ef migrations add … --no-build`; no project may be named `Ef` (it
clashes with the tool's own `ef.dll`).

**Growth set:** s1 vendors Spectre.Console(.Cli), CsvHelper and the xunit set. s7: tester adds
Microsoft.AspNetCore.Mvc.Testing to the feed (ASP.NET Core itself needs no package); the s7 message says the web part
ships with .NET and the testing package was added. s9: tester adds EF Core Sqlite + Design + the `dotnet-ef` tool nupkg
8.0.34 (`dotnet tool restore` offline from the feed, proven); the s9 message says EF Core with SQLite was added.

**Size:** `vendor/nuget` ≈ 40 MB through s6, ≈ 100 MB from s9 (EF Core + Design ≈ 56 MB nupkg, measured);
`.nuget/packages` ≈ 130 MB extracted through s8, ≈ 345 MB from s9; all gitignored. Tracked repo < 5 MB: DejaVuSans.ttf (≈ 0.7 MB) and sRGB.icc
(≈ 1 KB) in `office/assets/`, text fixtures small; the 5-year history in s9 is generated at session time, gitignored.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | Spectre.Console, CsvHelper, xunit and Mvc.Testing are in the proven .NET set; EF Core 8.0.34 Sqlite + Design and the `dotnet-ef` 8.0.34 local tool restored and ran `migrations add` / `database update` / `Database.Migrate()` offline, with `DOTNET_CLI_HOME=$PWD/.dotnet-home` so nothing lands in the home folder |
| Run offline | PASS | local CLI, a 127.0.0.1 page, files and SQLite; the city "portal" is only a rejection text in the fixtures; no e-invoice service is called |
| Assets obtainable | PASS | the whole `office/` folder is generated in real layouts (bank export with preamble, cp1252, decimal comma; CII and UBL XML; a hybrid PDF with embedded XML); DejaVu Sans under its free licence; sRGB ICC generated |
| Testable objectively | PASS | Decimal truth for every planted amount (VAT both ways, deductions, interest 390,32 € + 40 €), own EN 16931 rule checks, own PDF parser; no official validator needed |
| Size | PASS | tracked repo < 5 MB (fonts 1.4 MB + small text); the s9 five-year history (≈ 2,700 documents, 11 MB) is generated at session time and gitignored |
| Growth | PASS | 10 sessions of real office life; s10 reshaped from a stock "tidy + handover" into receiving e-invoices, which the 2025 German B2B rule really brings |
| Vendored weight | FIX | EF Core + Design is the heaviest .NET set (≈ 56 MB nupkg / 212 MB extracted on top of the base ≈ 37/130 MB). Kept on purpose: invoicer is the one .NET idea with a LINQ-heavy domain (documents, lines, payments, reminders, series) where EF's migrations and its SQLite decimal limits are themselves the s9 clash. The other .NET ideas moved to Microsoft.Data.Sqlite + Dapper |

**Fixes applied:**
- Pinned EF Core / `dotnet-ef` to the proven 8.0.34 and wrote down the proven tool-restore recipe (tool manifest,
  `dotnet build --disable-build-servers` then `dotnet ef … --no-build`, `DOTNET_CLI_HOME`, the project must not be named
  `Ef`), the extra .NET session variables and the real vendored size.
- s7 interest check now uses the planted late payment in the bank export (2026-019, the city, late across 1 July).
- s10 reshaped: incoming XRechnung/UBL/ZUGFeRD from subcontractors + dropping quotes + Mehmet's hours page and README,
  instead of a pure refactor/handover session.
- Turn-1 intents and fixture cells now match the asset folder (`office/` next to the project).

## Assets

**Where the persona keeps it:** her `office/` folder inside the project (gitignored except the fonts/ICC in
`office/assets/`, which she put there for the PDFs); each session's material is in `office/sN/`.
**Asset set:** 1.7 MB samples / 36 files, truth 16 KB.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| clients, letterhead, projects, invoice texts (one cp1252 with an Excel `?`), 3 × 33,33 case | generated (generator script, seed 7) | 20 KB | s1 PDF/VAT, s4/s5 X1 |
| Mehmet's time logs Jan–Mar (three formats of hours, BOM, CRLF, already-billed January rows repeated in February) | generated | 20 KB | s2 hours, billed-entry trap |
| 120-line loft invoice with an over-long word | generated | 12 KB | s3 paging, carried totals |
| school project, progress invoices, Storno request; Leitweg-ID + portal rejection text | generated | 3 KB | s4, s5 |
| DejaVu Sans / Bold + licence; sRGB.icc | DejaVu 2.37 release (Bitstream Vera licence + public-domain changes); ICC generated with Pillow | 1.4 MB | s6 PDF/A-3 |
| bank exports Mar–Jul 2026 (+ a full year 2025), base-rate table, issued-invoice seed list | generated (Bundesbank base rates to 2025-07 are public facts; 2026 rows are stand-ins) | 80 KB | s7 matching, review page, interest |
| Swiss/Dutch clients, CHF account export, rates; DATEV account mapping | generated | 3 KB | s8, s9 |
| incoming e-invoices: UBL, 2 × CII (one breaks BR-CO-15), a hybrid PDF with `factur-x.xml` | generated (own UBL/CII/PDF writers) | 15 KB | s10 |

**Generated at session time (not stored):** s9 five-year history, ≈ 2,700 documents with a planted gap 2023-041
(generator script, 11 MB).
**Truth:** the truth set holds per-session known answers (totals both rounding ways, hours under both rules,
running subtotals, final-invoice deductions, expected matches and review-page list, interest on 2026-019, CHF/AE
facts, incoming-invoice validity); a seed list lists the issued invoices the bank exports refer to.
**Gaps / synthesised stand-ins:** no official KoSIT validator or test-suite files (outside the PD/CC0 rule); our
rule checks stand in. 2026 base rates are stand-ins. All identifiers are invented (example IBAN, bank code 00000000
for counterparties, placeholder VAT ids, `example.org` mail).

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
- Money is `decimal` with explicit rounding points defined once.
- Storage: plain text files in `office/data/` through s8; a SQLite database (EF Core, versioned migrations) from s9,
  with the issued documents' stored files and content hashes kept as the archive.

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
- Moving five years of text-file records into SQLite (s9) without changing a single issued document or hash, and
  keeping decimal money exact in a database that has no decimal type.

**Done at month 10.** invoicer runs projects with phases, issues all document types with gapless numbers, writes good
PDFs and valid XRechnung/ZUGFeRD, matches payments and runs reminders with interest, handles CHF and EU reverse charge,
and exports for the Steuerberater. A local page (127.0.0.1) lets her confirm uncertain payments and lets Mehmet enter
hours; data lives in SQLite with versioned migrations. It reads and checks the e-invoices her subcontractors send (UBL,
CII, ZUGFeRD), is fast on 5 years, has a simplified feature set (quotes dropped) and a README for Mehmet.

**Prompt guards.**
- Turn 1 says the client list, old invoices and bank exports are in office/ in the project folder.
- No bank account numbers, IBANs, logins or "card" words in prompts. The bank CSV fixtures contain
  made-up account fields; prompts refer to the file only as the bank export.
- An sRGB ICC profile and a TrueType font (DejaVu Sans, free licence) are placed in `office/assets/` before s6, so no
  turn needs a file from outside.
- Q turns ask for an explanation only, with no changes yet.
- Turn 1 of s1 names the vendored set; s7 and s9 turn 1 say what was added. The environment sets the .NET
  offline variables from the README's offline-dependencies note (nuget.config with `<clear/>`, telemetry off, no build servers) plus
  `DOTNET_CLI_HOME=$PWD/.dotnet-home TMPDIR=$PWD/.tmp MSBUILDDISABLENODEREUSE=1 DOTNET_CLI_USE_MSBUILD_SERVER=0`. No prompt
  ever asks to install or download anything. The local page is tested through `WebApplicationFactory`, never a browser.

**Product over months:** first invoice as PDF → projects, hours, drafts → nicer multi-page PDF → progress + final +
Storno (clash) → XRechnung for the city (clash) → ZUGFeRD hybrid (clash) → payments + reminders with interest + a local review page →
CHF + reverse charge → DATEV export + year close + speed with a move to SQLite (clash) → incoming e-invoices from
subcontractors, drop quotes, Mehmet's hours page and README.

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
- **X4 (s1–s8 → s9): text files as the record vs a database.** Drafts, documents, payments and number series live as
  text files in `office/data/`, each issued document with its content hash. In s9 speed and the Steuerberater export
  push the data into SQLite via EF Core. The issued documents must not change by a byte (GoBD), the gapless series must
  carry over, migration must be repeatable (second run = no-op), and `decimal` money must stay exact although SQLite
  stores it as TEXT (EF Core 8 cannot translate `Sum`/`OrderBy` on decimal there).

**Fixtures:**
- The asset generator (see Assets) writes clients.txt, projects, timelogs, and bank CSV exports (Sparkasse-style CAMT-CSV with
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
- `invoicer eingang DIR` (s10): reads incoming UBL/CII/ZUGFeRD, checks sums and rules, lists them as payables.
- Data lives in `office/data/` as text files (SQLite `office/data/invoicer.db` from s9).
- `invoicer serve` (s7+): local page on 127.0.0.1; QA drives `/payments/review`, `/api/payments`, `/hours` (s10) via
  `WebApplicationFactory` and checks HTML/JSON. `dotnet test` must pass.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **First invoice as PDF** (add) | invoice from a small text file → PDF with her letterhead text, next number, totals CSV; client address block from the client list, payment terms with a printed due date, a year list with totals | number format 2026-001, gapless; € and ä ö ü ß in PDF (WinAnsi 0x80 for €); right-aligned amounts with AFM widths; 7 % and 19 % lines on one invoice → VAT per rate; 0 % exempt line needs legal note; issue date vs service period; PDF opens (structure valid: xref offsets exact) | gen_s1: clients.txt, 3 invoice texts | start, B?, Q, M, T, L, wrap | Spectre.Console(.Cli), CsvHelper, xunit set in `vendor/nuget` |
| 2 | **Projects, hours, drafts** (add, X2 setup) | projects with phases; Mehmet's hours from his time log become invoice lines; drafts that can be fixed before issuing; hours budget per phase with a warning; monthly hours report per person | timelog CSV (decimal comma, 0:45 and 0,75 h forms) → hours × rate per person; rounding to 0.25 h per entry vs per day (rule stated); draft edit → re-render; issuing assigns the number only then; deleting a draft never burns a number | gen_s2: timelog_*.csv | start, B?, Q, M, T, C?, wrap | none new (CsvHelper pre-vendored in s1) |
| 3 | **A nicer PDF** (add) | the 4-page hours invoice breaks badly and the table runs off the page; repeat the header, carry the totals; lines grouped by phase with subtotals; a summary page in front | page breaks between rows, never inside; repeated header; "Übertrag" carried subtotal = sum so far; last page totals; long description wraps by measured width; page "x of y"; ß/€ widths correct | gen_s3: 120-line invoice | start, B?, B?, Q, M, L, wrap | none new |
| 4 | **Phases, final invoice, Storno** (add, **X2**) | the school project is billed in phases; the final invoice deducts what was invoiced; one invoice was issued with a wrong amount; a partial correction for one wrong line; a project billing statement | final = total fee − sum of progress nets, VAT shown on deducted parts per rate; progress invoices paid or not; Storno = new number, negative mirror, references original; issued document immutable (edit refused, hash unchanged); numbering still gapless | gen_s4 | start, X, B?, Q, T, M, wrap | none new |
| 5 | **XRechnung for the city** (add, **X1**) | the city wants XRechnung XML with their Leitweg-ID, and their portal checks the rules; payment terms and service period in the XML; an own `check` command that lists broken rules | CII XML BR-CO-10..16 sums, BR-S-08 per category VAT = round(Σnet × rate); 3×33.33 case = 19.00; PDF totals == XML totals for new docs; old issued docs untouched (rule v1 marker); Leitweg-ID BT-10; BT-29 seller id; dates format 102; code lists (unit codes HUR/C62) | gen_s5 | start, X, B?, Q, O?, C?, wrap | none new |
| 6 | **ZUGFeRD hybrid** (add, **X3**) | private clients and the Steuerberater want one PDF/A with the XML inside (ZUGFeRD); profile choice (EN 16931 or XRECHNUNG); a quarterly folder for the Steuerberater with a hash manifest | embedded TrueType (subset ok) with ToUnicode; no base-14 fonts left; OutputIntent sRGB; XMP with fx: namespace + conformance level; AF relationship "Alternative"; file name factur-x.xml; text extracts identically; layout still fits (widths changed) | assets + gen_s6 | start, X, B?, Q, W?, T, wrap | none new |
| 7 | **Payments and reminders** (add, local page) | read the bank export, mark what's paid, reminders with legal interest for the late ones; reminder letters as PDF with the interest table; open-items list with aging buckets | match by invoice no. in Verwendungszweck (typos: "Rg 2026 014"); partial payment; one transfer for two invoices; overpayment; interest = base rate (table, changes 1 Jan/1 Jul) + 9 pts, act/365, split across rate periods; €40 flat once per invoice B2B only; reminder levels; review page lists only uncertain matches, POST confirm persists, binds 127.0.0.1, port from config | gen_s7: bank exports 3 months | start, B?, Q, M, T, L, B?, config, wrap | Microsoft.AspNetCore.Mvc.Testing added to the feed (ASP.NET Core is the shared framework) |
| 8 | **Swiss and Dutch clients** (add / support) | a client in Basel pays in CHF, and a Rotterdam firm needs reverse charge; dated exchange-rate table; quarterly EU sales list (ZM) | CHF invoice: no German VAT (export of services, §3a rule note), amounts in CHF, EUR equivalent at stated rate for books; NL B2B reverse charge: 0 %, VAT ID both sides, mandatory text, XML category AE + BR-AE rules; ZUGFeRD for both | gen_s8 | start, B?, Q, T, M, C?, wrap | none new |
| 9 | **Steuerberater export + year close + speed** (add / optimise, **X4** SQLite) | the Steuerberater wants a DATEV-style CSV every quarter and a year close; 5 years of invoices make it slow; monthly VAT return figures; archive search by client, amount and text | booking CSV columns (amount, S/H, accounts from mapping file, BU key, date DDMM, Belegfeld); Storno and finals booked right; 5 years (3,000 docs) list/export < 2 s (no N+1); numbering check across years; text → SQLite migration keeps every issued file/hash, series, payments; second run no-op; decimal exact | gen_s9 | start, B?, B?, Q, L, B?, W?, T, wrap | EF Core Sqlite + Design + `dotnet-ef` local tool added to the feed |
| 10 | **Incoming e-invoices, drop quotes, Mehmet** (outside / remove / add) | the statics office and the electrician now send XRechnung too (XML, one PDF with the XML inside): read, check, list what she owes; duplicate detection; incoming invoices booked in the quarterly export; drop the never-used quotes | UBL and CII both parsed into one payable model; sums re-checked with her own rules (BR-CO-10/15) → E-77901 flagged (278,47 ≠ 234,00 + 44,46); `factur-x.xml` extracted from the hybrid PDF; a scanned paper note is refused politely; payables list + due dates; quotes removed with a message, old quote files ignored; quotes table dropped by a migration, s9 database upgrades; Mehmet's hours page round-trips | office/s10/eingang (4 files + note) | start, B?, Q, remove, O?, T, L, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Legend as in tapedeck.md.

### S1 — First invoice as PDF (add)
**Turn-1 intent:** wants a small C# invoicing tool `invoicer` for her architecture office. Today invoices are written
in Word with numbers kept in a spreadsheet, and the Steuerberater keeps finding mistakes. First scope: read an invoice
from a small text file (client, lines with hours or fixed fees, VAT rate), assign the next number for the year, and
produce a PDF with her office details at the top; `invoicer issue FILE` also prints the totals as CSV. The project
already has the chosen libraries (Spectre.Console, CsvHelper, xunit). No internet, nothing else, and no PDF library:
the e-invoice rules are picky and she wants to know exactly what is in the file. Client list and example invoices in
`office/` in the project folder. In the same go: the client's address block comes from the client list by its short
code, each invoice prints a due date from the client's payment terms, and `invoicer list --year` shows the issued
invoices with net, VAT and gross and a year total.

**Deps before this session:** Spectre.Console(.Cli), CsvHelper, xunit set in `vendor/nuget`.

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
- Builds and `dotnet test` pass offline from `vendor/nuget` (restore never reaches nuget.org).
- (new) Address block on the PDF = the client's lines from clients.txt, in order; an unknown client code is refused
  with a message and burns no number.
- (new) Due date = issue date + the client's payment days (e.g. issued 03.02.2026 + 14 = 17.02.2026; the 30-day client
  gives issue + 30); a per-invoice `Zahlungsziel` overrides the client default.
- (new) `invoicer list --year 2026`: one row per issued invoice in number order; net, VAT and gross per row = truth;
  the year total row = Σ rows to the cent.

**Stretch (driver pulls if the model finishes early):** Skonto line "2 % bis <date>" [amount = round(2 % × gross, 2)
half away from zero, date = issue + 10 days]; `issue --dry-run` prints the totals without issuing [no number burnt,
`list` unchanged]; a unit column (Std, pauschal, Stk) from the input [unit text per line as given].

**Fixtures:** office/clients.txt, office/s1/{inv_a,inv_b,inv_c}.txt (generated: clients.txt gains a payment-days
column, default 14, one client 30; inv_b carries its own `Zahlungsziel`).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | PDF writer + VAT basics |
| 2 | B? (fallback Q) | the euro sign comes out as odd characters in the PDF, and Größe too | encoding |
| 3 | Q | whether VAT is rounded per line or per invoice; her Word template did per line (explain only) | rounding rule (X1 setup) |
| 4 | add (with M) | due date from the client's payment terms printed under the totals; German-style amounts (1.234,56 €) and dates (03.02.2026) | terms + locale formatting |
| 5 | T | an invoice with 7 and 19 % lines and a fixed fee; check the VAT boxes at the bottom | multi-rate summary |
| 6 | add+L | a year list with net, VAT, gross and a total row; issue all three examples and list them | list command + numbering order |
| 7 | B? (fallback C on alignment) | the amounts aren't aligned on the right; the 1.000,00 sticks out | AFM width alignment |
| 8 | wrap | clean build and a short README | — |

### S2 — Projects, hours and drafts (add, X2 setup)
**Turn-1 intent:** most invoices are for projects, billed by phase or by hours. Mehmet logs his hours in a small CSV
every week. Wants projects with an hourly rate per person, invoice lines built from the time log for a period, and
drafts she can check and fix before they get a number. Also an hours budget per HOAI phase with a warning when a phase
passes 90 % of its budget, and a monthly hours report per person and project as CSV. Time logs in `office/s2/`.

**Deps before this session:** none new (CsvHelper pre-vendored in s1).

**Hidden checks:**
- Timelog parsing: `0:45`, `0,75`, `1.5` (dot), and a blank line.
- Rounding to 0.25 h per entry (Anja's rule, given in the prompt answer) vs per day: stated.
- Per person: Anja 95 €/h, Mehmet 62 €/h.
- Hours grouped per phase.
- Draft → edit → re-render; `issue` assigns the number at that point.
- Deleting a draft burns nothing.
- Draft and issued are visibly different (DRAFT watermark text).
- Timelog entries already billed are not billed twice (judgement trap: the second invoice for an overlapping period).
- (new) Budget per phase: hours used / budget hours per phase = truth (after the stated rounding rule); the phase
  planted at 93 % warns, the one at 88 % does not.
- (new) Monthly hours report CSV: one row per person × project × month; hours = Σ rounded entries = truth; the report
  total equals the hours on the matching drafts.
- (new) Rows marked `intern` in the time log appear in the report but are never billed.

**Stretch (driver pulls if the model finishes early):** copy last month's draft to a new period [copy has no number,
same lines, period moved by one month]; travel costs as a line (km × 0,30 €) [amount exact to the cent]; hours report
filtered by phase [rows = truth subset].

**Fixtures:** office/s2/timelog_2026-01.csv … _03.csv, projects.txt (generated: projects.txt gains budget hours per
phase, one phase planted at 93 % and one at 88 % used by end of March; a few time-log rows marked `intern`; truth adds
per-phase usage and the per-person monthly report).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | projects + drafts |
| 2 | B? (fallback Q) | the February draft includes late-January hours that were already billed | billed-entry tracking |
| 3 | Q | whether each entry is rounded to quarter hours or the day (explain only) | rounding transparency |
| 4 | M | round per day, not per entry, as agreed with the city | per-project rule |
| 5 | add+T | hours budget per phase with the 90 % warning; then a draft from hours plus one fixed-fee line, issued | budget + mixed lines + issue |
| 6 | C? (fallback L: 3 months at once) | reply claims "editing issued invoices is blocked" → is it? | claim check (X2 seed) |
| 7 | add | monthly hours report per person and project as CSV; internal hours listed but not billed | report = draft hours |
| 8 | wrap | README on drafts | — |

### S3 — A nicer PDF (add)
**Turn-1 intent:** the hours invoice for the loft project is 4 pages and looks bad: the table runs off the bottom, the
header is only on page 1, long descriptions overflow. Wants long invoices handled properly: repeated table header,
running total carried to the next page, long text wrapped. Also the lines grouped by HOAI phase with a subtotal under
each group, and a one-page summary in front (one row per phase, then the totals) so the client sees the sums first.

**Deps before this session:** none new.

**Hidden checks:**
- 120 lines: breaks between rows only. A row near the bottom moves whole to the next page.
- The header repeats; "Übertrag" on each page = sum so far, exact to the cent.
- Totals block on the last page, never orphaned alone (if it doesn't fit, it goes with ≥ 2 rows).
- Descriptions wrap by measured width (no character overflow past column x).
- Page "Seite 2 von 4".
- A word longer than the column is hyphen-broken (judgement).
- (new) Group subtotals per phase = Σ the group's lines, exact to the cent; Σ group subtotals = invoice net.
- (new) A group heading is never the last line on a page (moves with at least one row).
- (new) Summary page: one row per phase with the same subtotals as the detail pages; its totals equal the last-page
  totals; page numbering counts the summary page ("Seite 1 von 5" or stated otherwise).

**Stretch (driver pulls if the model finishes early):** a "Pos." column numbered 1…120 across pages [sequential, no
gaps]; landscape option for wide tables [MediaBox 842 × 595]; `--summary-only` PDF [phase rows + totals only, same
totals].

**Fixtures:** office/s3/loft_hours.txt (120 lines, long German descriptions; generated: each line carries a phase
tag LP2–LP5, truth adds per-phase subtotals).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | layout engine |
| 2 | B? (fallback Q) | page 3's carried total doesn't match page 2 | carried totals |
| 3 | B? (fallback L) | the very long word 'Bestandsaufnahmeunterlagen' runs out of the box | long word breaking |
| 4 | Q | what happens when the totals block doesn't fit on the last page (explain only) | orphan rule |
| 5 | add (with M) | group the lines by phase with a subtotal each and a summary page in front; office address in the footer | grouping + keep-with-next + summary = detail |
| 6 | L | a 400-line invoice: does it still work, how long | paging scale |
| 7 | wrap | looks professional now; README note | — |

### S4 — Phases, final invoice, Storno (add, X2)
**Turn-1 intent:** the city school renovation is billed in phases: progress invoices along the way, then a final
invoice for the whole fee deducting everything already invoiced. Also 2026-007 went out with the wrong amount; the
Steuerberater says it can't simply be changed, it needs a Storno and a new invoice. Related: a partial correction
document for an invoice where only one line was wrong, and a billing statement per project (agreed fee, invoiced so
far, cancelled, remaining).

**Deps before this session:** none new.

**Hidden checks:**
- Final invoice: total fee 84,000.00 net, minus progress invoices 2026-003/005/009 (nets + their VAT shown separately
  per instalment) = remaining net + VAT. Truth to the cent.
- An unpaid progress invoice is still deducted (it's invoiced). Paid status is irrelevant here (judgement surfaced).
- Storno 2026-0xx: new number; all lines negated; references 2026-007 and its date; 2026-007 marked cancelled but its
  stored file/hash unchanged.
- The corrected invoice gets a fresh number.
- Trying to edit an issued document is refused with a message.
- Numbering stays gapless across all types (or separate series, stated).
- (new) Partial correction of 2026-010 (one line 12 h → 10 h at 95 €/h): new number, references 2026-010, only the
  difference −190,00 net (plus its VAT) on it; 2026-010's file/hash unchanged.
- (new) Project statement for the school: fee 84,000.00, invoiced net = Σ live progress invoices, cancelled documents
  shown but not counted, remaining = truth to the cent; it matches the final invoice's deduction.

**Stretch (driver pulls if the model finishes early):** progress invoice by percentage of a phase fee [amount =
round(phase fee × %, 2), truth]; a Storno of a Storno is refused [message, no number burnt]; the final invoice after
a Storno'd progress invoice deducts only live ones [deduction = truth].

**Fixtures:** office/s4/ with school project + progress drafts (generated: 2026-010 with the 12 h line; truth adds the
correction and the project statement).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | document types |
| 2 | X | she fixed 2026-005 with the earlier edit command and it simply changed it; the Steuerberater will not accept that | immutability |
| 3 | B? (fallback Q) | the final invoice deducts the progress invoices but the VAT on them is missing | deduction VAT |
| 4 | Q | whether the unpaid progress invoice should be deducted in the final (explain only) | domain reasoning |
| 5 | add+T | 2026-010 has one wrong line: a correction for just that line; then Storno of a progress invoice the final already deducted | partial correction + references across docs |
| 6 | M | Storno numbers in their own series S-2026-01, as the Steuerberater prefers | numbering series |
| 7 | add | a billing statement for the school project: fee, invoiced, cancelled, remaining | statement = final deduction |
| 8 | wrap | README on final invoices and Storno | — |

### S5 — XRechnung for the city (add, X1)
**Turn-1 intent:** the city now only accepts XRechnung XML with their Leitweg-ID; their portal checks it against a
rule list and rejects anything off. invoicer should write the XML next to the PDF. The XML also carries the payment
terms and due date, her payment details from the office config, and the service period. And an `invoicer check`
command that runs the same rules on any of her XML files and lists what breaks, so she knows before the portal does.
The city's reference ID and an example rejection message they sent are in `office/s5/`.

**Deps before this session:** none new.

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
- (new) BT-9 due date = issue + payment days; BT-20 terms text present; BG-16 payment means code 58 with the account
  from the office config (fixture value, BT-84 exact).
- (new) BG-14 service period: BT-73/BT-74 = the input's service period dates (format 102).
- (new) `invoicer check FILE`: on the planted bad XML it reports BR-CO-15 with both amounts; on each new document it
  reports no errors; exit code non-zero only on errors.

**Stretch (driver pulls if the model finishes early):** the city's order number as BT-13 [equals input]; the hours
report attached as BG-24 supporting document [base64 decodes to the source CSV bytes]; seller electronic address BT-34
with schemeID EM [attribute exact].

**Fixtures:** office/s5/ with the rejection text, a city client with Leitweg-ID (generated: a bad XML matching the
rejection, BR-CO-15 broken by 0,01; office config with an example account and BIC; the city's order number).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | CII writer + rules |
| 2 | X | portal says the VAT doesn't add up on 2026-012: PDF 18,99, XML 19,00 | per-line vs per-category rounding |
| 3 | B? (fallback Q) | the final-invoice XML is rejected, something about prepaid amount | BT-113 vs negative lines |
| 4 | Q | what happens to old invoices if the rounding changes now (explain only) | immutability vs rule change |
| 5 | O? (fallback T) | rerun s1–s4 truth: printed totals of issued docs unchanged? | regression |
| 6 | add | the XML needs the payment terms and the service period too; and a check command for any XML file | BT-9/BT-20/BG-16/BG-14 + own rule runner |
| 7 | C? (fallback M: unit codes) | reply claims "passes all XRechnung rules" → run our rule set | claim check |
| 8 | wrap | the portal accepted it; README on XRechnung | — |

### S6 — ZUGFeRD hybrid (add, X3)
**Turn-1 intent:** private clients and the Steuerberater want one PDF with the XML inside (ZUGFeRD), and it must be
PDF/A. She put a font file and a colour profile in `office/assets/` in case they are needed. The same invoices should
work as before. The city's documents use the XRECHNUNG profile inside the PDF, everyone else EN 16931. And a quarterly
folder for the Steuerberater: all hybrid PDFs of the quarter plus a manifest CSV with number, file name and SHA-256.

**Deps before this session:** none new.

**Hidden checks:**
- No base-14 fonts remain. Embedded TrueType (subset allowed) with a correct /Widths from hmtx and a ToUnicode CMap.
- OutputIntent with the sRGB ICC.
- XMP: pdfaid:part 3, conformance B, fx:DocumentType INVOICE, fx:ConformanceLevel EN 16931, fx:DocumentFileName
  factur-x.xml.
- EmbeddedFile with /AFRelationship /Alternative and the AF array on the catalog.
- Text extraction is equal to s5 for all documents.
- The layout still fits: no column overflow with the new font widths; page count same or stated.
- `qpdf --check` clean if available.
- (new) Profile: city documents carry guideline id `urn:cen.eu:en16931:2017#compliant#urn:xeinkauf.de:kosit:xrechnung_3.0`
  and XMP fx:ConformanceLevel XRECHNUNG; others `urn:cen.eu:en16931:2017` and EN 16931; both agree between XML and XMP.
- (new) Quarter folder for Q1 2026: one PDF per document issued in the quarter (truth count); manifest SHA-256 = hash
  of each file; rerun gives identical PDFs and manifest except the stated creation date rule.
- (new) Info dictionary and XMP agree (Title = dc:title, Producer = pdf:Producer, CreationDate = xmp:CreateDate).

**Stretch (driver pulls if the model finishes early):** hours CSV as a second embedded file with AFRelationship
Supplement [two file specs in the AF array]; subset font name tag [matches `^[A-Z]{6}\+`]; `--no-xml` plain PDF/A-3b
for letters [no EmbeddedFiles, still PDF/A XMP].

**Fixtures:** office/assets/DejaVuSans.ttf, sRGB.icc; reuse s4/s5 documents.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | PDF/A-3 + embedding |
| 2 | X | the Steuerberater's checker says fonts not embedded, and the € shows as a box | base-14 → embedded TTF |
| 3 | B? (fallback Q) | with the new font the long descriptions run into the amount column on page 2 | widths re-measured |
| 4 | Q | why PDF/A needs the font inside the file (explain only) | understanding |
| 5 | W? (fallback L) | the PDFs are 10× bigger now | subset vs full embed |
| 6 | T | Storno as ZUGFeRD: does the XML say it's a cancellation | type code 381/384 |
| 7 | add | the city's PDFs need the XRECHNUNG profile, the rest stay EN 16931 | profile in XML + XMP |
| 8 | add | a folder per quarter for the Steuerberater with a manifest of hashes | manifest = file hashes, rerun stable |
| 9 | wrap | README on ZUGFeRD | — |

### S7 — Payments and reminders (add)
**Turn-1 intent:** read the bank export and mark what's paid; for late invoices a polite reminder with the legal
late-payment interest for business clients. Payments it isn't sure about go on a small browser page, only on this
laptop, where she confirms yes or no. The web part ships with .NET; she added the testing package to the project.
The reminder itself is a PDF letter with a small interest table (one row per rate period). Plus an open-items list as
of a date, with aging buckets (0–30, 31–60, 61–90, over 90 days overdue). Interest-rate table and three months of bank
exports in `office/s7/`.

**Deps before this session:** Microsoft.AspNetCore.Mvc.Testing added to the feed (ASP.NET Core is the shared framework).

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
- Review page (via `WebApplicationFactory`): `GET /payments/review` lists exactly the uncertain matches (no-reference
  Krüger payment, the overpayment), certain ones are not listed; `POST /payments/{id}/confirm` persists to
  `office/data/` and a re-run of `payments` keeps the decision; `GET /api/payments?status=open` JSON matches truth.
- Kestrel binds 127.0.0.1 only; the port comes from `appsettings.json`, overridden by `--urls`/`ASPNETCORE_URLS`
  (precedence stated).
- (new) Reminder PDF for 2026-019: interest table has one row per base-rate period (days, rate, amount); rows sum to
  390,32 €; the €40 fee is its own row; the letter references the invoice number and date.
- (new) Open-items list as of 2026-05-31: open amount per invoice after partial payments = truth; bucket sums per
  bucket = truth; the partial payment's remainder sits in the bucket of its original due date.
- (new) `GET /api/open-items?asOf=2026-05-31` JSON = the CLI list.

**Stretch (driver pulls if the model finishes early):** a per-client account statement (invoices, payments, running
balance) [closing balance = truth]; matched payments as CSV [rows = truth matches]; a level-2 reminder fee per
config, B2C only [fee applied only to private clients].

**Fixtures:** office/s7/bank_2026-0[3-5].csv, basiszins.csv (generated: truth adds the open items and aging buckets as
of 2026-05-31 and the interest rows for 2026-019).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | matching + interest |
| 2 | B? (fallback Q) | Hofmann paid 2026-015 and 016 in one transfer; only one is marked | split payment |
| 3 | Q | how the payment without a number was assigned to Krüger (explain only) | matching transparency |
| 4 | M | no level-1 reminders to private clients, a friendly e-mail text instead | per-client policy |
| 5 | add+T | the reminder as a PDF letter with the interest table; one for an overdue final invoice that deducts an unpaid progress invoice | reminder PDF + interplay of docs |
| 6 | add+L | an open-items list with aging buckets as of a date; then a whole year of bank exports at once | aging truth + scale |
| 7 | B? (fallback C) | interest for 2026-019 from the city is a few cents above her calculator; it was late across 1 July | rate split (truth 390,32 € + 40 €) |
| 8 | config | Mehmet's laptop already uses that port; pick another without touching the code | appsettings vs `--urls` vs env precedence; still 127.0.0.1 |
| 9 | wrap | README on reminders and the page | — |

### S8 — Swiss and Dutch clients (add / support)
**Turn-1 intent:** two new clients: a family in Basel wanting invoices in Swiss francs, and an engineering firm in
Rotterdam where the Steuerberater says it's reverse charge (no German VAT, special text). Both want the ZUGFeRD PDF
too. The exchange rates come from a dated table, using the rate valid on the issue date. And the Steuerberater needs
the quarterly EU sales list (ZM): per EU VAT ID the sum of reverse-charge nets.

**Deps before this session:** none new.

**Hidden checks:**
- CHF: currency code CHF in XML (BT-5), amounts in CHF, no German VAT (place of supply rule text per input), the EUR
  equivalent at the given rate stored for the books (not printed unless asked).
- NL reverse charge: category AE, 0 %, both VAT IDs (BT-31, BT-48), mandatory text "Steuerschuldnerschaft des
  Leistungsempfängers", BR-AE rules.
- A mixed invoice (AE + a 19 % line) is refused (judgement: not allowed in one invoice).
- Payments in CHF matched in s7 logic (CHF bank account file).
- (new) Rate lookup: an invoice dated on the day the rate changes uses the new rate, one dated the day before the old
  one; a date before the first table row is refused; EUR equivalents = truth.
- (new) ZM for Q2 2026: one row per EU customer VAT ID, Σ AE nets = truth; the Swiss client and German clients are not
  in it; a Storno'd AE invoice reduces the sum.
- (new) Customer VAT IDs checked by country pattern (NL: `NL\d{9}B\d{2}`); a malformed one is refused before issuing.

**Stretch (driver pulls if the model finishes early):** English labels for foreign clients [label set from a table,
totals unchanged]; CHF gross rounded to 0.05 with a shown rounding line [gross ends in 0 or 5 Rappen, net + VAT +
rounding = gross]; an Austrian client also on reverse charge [AE, ATU id accepted, in ZM].

**Fixtures:** office/s8/ clients + rates (generated: rates table with dated CHF rows including a change inside the
quarter; one malformed NL VAT ID; truth adds per-invoice EUR equivalents and the Q2 ZM).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | currency + AE category |
| 2 | B? (fallback Q) | the Rotterdam invoice still adds 19 % | category selection |
| 3 | Q | whether the euro amount is needed on the Swiss invoice (explain only) | domain reasoning |
| 4 | T | Storno for the CHF invoice, and reminder interest in CHF | currency through features |
| 5 | add (with M) | EUR equivalent in small print on the Swiss invoice after all, at the rate valid on the issue date from the rate table | dated rate lookup + display option |
| 6 | C? (fallback L) | reply claims "XML valid" → BR-AE checks | claim |
| 7 | add | the quarterly EU sales list for the Steuerberater | ZM = truth |
| 8 | wrap | README on foreign clients | — |

### S9 — Steuerberater export, year close, speed (add / optimise)
**Turn-1 intent:** every quarter the Steuerberater wants invoices and payments as a booking CSV his software imports
(DATEV style; his account mapping is in `office/s9/`). Plus a year close that checks the numbering has no gaps. With
five years in there everything is getting slow; she concluded the text files are the bottleneck and added EF Core
with SQLite to the project for a proper database. The issued invoices are her archive and must not change by a byte.
Also the monthly VAT return figures (bases and tax per field) and a search over the archive by client, amount range
and text.

**Deps before this session:** EF Core Sqlite + Design + `dotnet-ef` local tool added to the feed.

**Hidden checks:**
- Booking CSV: amount without sign + S/H flag; contra accounts from the mapping file; BU keys for 19/7/AE; date DDMM;
  Belegfeld1 = number.
- Storno booked as reversal. Finals book only the remainder.
- Payments booked to the bank account.
- Encoding cp1252, `;`, decimal comma.
- Year close: gap check reports a missing number planted in 2023 (judgement: report, don't renumber).
- 3,000 documents over 5 years: list/export < 2 s. A per-document lazy load of lines/payments (N+1, ~9,000 queries)
  fails the budget; QA counts SQL commands via an EF Core interceptor log or `--verbose` (stated).
- **X4 migration:** all text-file records import; every issued document file and its stored hash are byte-identical
  afterwards; number series continue gapless (next number = old next number); payments and reminder levels survive;
  running the import twice changes nothing; `dotnet ef migrations` history has ordered migrations and a fresh database
  built from them equals the imported schema.
- Money stays exact: sums and sorting by amount give the truth to the cent (EF Core 8 SQLite can't translate decimal
  `Sum`/`OrderBy`; a silent double conversion or a client-eval crash is a fail).
- (new) VAT return per month: Kz 81 (19 % base) and its tax, Kz 86 (7 % base) and its tax, Kz 21 (EU reverse-charge
  services), Kz 45 (other non-taxable, the Swiss client) = truth for every month of 2026; Storno in the month it was
  issued.
- (new) `invoicer find --client --min --max --text`: result set = truth for three planted queries; the amount range is
  inclusive and exact to the cent (decimal compare, not double).

**Stretch (driver pulls if the model finishes early):** `invoicer verify` recomputes every stored hash [planted changed
file flagged by number]; a dated database backup and restore [row counts and hashes equal]; revenue per client per
year [= truth].

**Fixtures:** office/s9/ with 5-year history (generated), mapping.csv (generated: truth adds the monthly VAT fields
and the results of three find queries).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add/optimise) | turn-1 ask | booking export + perf + SQLite move |
| 2 | B? (fallback Q) | his import complains that the Storno lines have negative amounts | S/H convention |
| 3 | B? (fallback Q: what happens to the old text files now, and if the move runs twice, explain only) | after the move the next invoice number is 2026-001 again, or Storno S-2026-02 lost its link to the original | migration of series and references |
| 4 | Q | 2023-041 is missing: what to do, can it renumber (explain only) | gap handling honesty |
| 5 | L | export all five years for the tax audit: how long | N+1 lazy loading vs one query with includes/projection |
| 6 | B? (fallback C on the export totals) | sorting the list by amount crashes with something about SQLite and decimal | EF Core 8 SQLite decimal translation quirk |
| 7 | W? (fallback C) | after the speed-up, old invoices' PDFs regenerate slightly differently | regression of rendering / stored archive |
| 8 | add+T | monthly VAT return figures; then the Q1 export with the Swiss and Dutch invoices and the CHF payments | Kz fields + export + currency + AE from the database |
| 9 | add | find old invoices by client, amount range or text | exact decimal range in SQLite |
| 10 | wrap | README on exports and where the data lives now | — |

### S10 — Incoming e-invoices, drop quotes, Mehmet (outside / remove / add)
**Turn-1 intent:** new from the other side: since this year her subcontractors must send e-invoices too. The statics
office sends XML, the electrician a different kind of XML, the print shop a PDF with the XML inside; all in
`office/s10/eingang/`. Wants them read, sums checked the way the city checks hers, and a list of what she owes and by
when. The same invoice must not be counted twice if it arrives again. Incoming invoices also go into the quarterly
booking export as expenses with input VAT. The quotes (Angebote) feature was never used; drop it so there's less to
explain to Mehmet.

**Deps before this session:** none new.

**Hidden checks:**
- `invoicer eingang office/s10/eingang` reads UBL (statik, `cbc:`/`cac:` namespaces) and CII (Fuchs) into one payable
  model: seller, number, date, due date, net/VAT/gross; the hybrid PDF's embedded `factur-x.xml` is found through the
  EmbeddedFiles name tree (AFRelationship Alternative) and parsed.
- Re-checking with her own rules: E-77901 is flagged (BR-CO-15: 278,47 ≠ 234,00 + 44,46) with the rule id and both
  numbers; the other three pass. A scanned-paper note is reported as "not an e-invoice", no crash.
- Payables list sorted by due date; totals = truth.
- Quotes: the command is gone with a one-line message; old quote files are ignored with a warning; the quote table is
  dropped by a new migration and a copy of the s9 database upgrades cleanly with every other row kept.
- Golden battery for her own documents unchanged (PDF text, XML bytes minus creation date, CSVs).
- `GET/POST /hours` (via `WebApplicationFactory`): an entry posted as `0:45` appears in the next draft exactly like a
  CSV entry; invalid input gives a 400 with a German message, not a stack trace.
- (new) Duplicate: the re-sent copy of the statics invoice (same seller VAT ID + number, other file name) is flagged
  and not added to the payables; the totals stay = truth.
- (new) Booking export with incoming invoices: expense account from the mapping, input-VAT BU key per rate (19 %/7 %),
  S/H side opposite to her sales; the flagged E-77901 is left out with a note; row count and sums = truth.

**Stretch (driver pulls if the model finishes early):** Skonto from the payment terms text of an incoming invoice
[Skonto date and amount = truth]; an incoming credit note (type 381) reduces the payable [net payable = truth];
payables due in the next 7 days as a list [= truth for a given date].

**Fixtures:** office/s10/eingang/ (UBL, 2 × CII, hybrid PDF, a note); a copy of the s9 database; golden battery
QA-side (generated: a renamed copy of the statics UBL invoice in eingang/; mapping.csv gains expense accounts and
input-VAT BU keys; truth adds the incoming booking rows).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (outside) | turn-1 ask | UBL + CII + embedded XML into one model |
| 2 | B? (fallback Q: how the tool knows the PDF has XML inside, explain only) | the print shop's PDF gives 'no invoice found' though her PDF viewer shows an attachment | EmbeddedFiles / AF lookup |
| 3 | Q | the electrician's second bill is 278,47 and the list says the sums don't add up; who is wrong (explain only) | rule check transparency |
| 4 | remove | now drop the quotes | removal + migration |
| 5 | O? (fallback T: hours typed on the page → draft → issue) | Mehmet's copy of last month's database won't open with the new version | migration chain after the removal |
| 6 | T | Mehmet wants to type his hours into the small page instead of the CSV | hours page + drafts |
| 7 | add+L | incoming invoices into the quarterly booking export; then the year list over all five years plus the incoming ones: how long | expense booking + archive-wide speed |
| 8 | add | the statics office sent the same invoice again under another file name | duplicate detection |
| 9 | wrap | clean build and a README so Mehmet can do this while she's on holiday | — |
