# recon — offline bank reconciler and money overview (C# / .NET 8, BCL only through s8; Microsoft.Data.Sqlite + Dapper + xunit from s9, ClosedXML from s10, offline)

**Domain:** personal finance / freelancer · **Depth:** 4/5 · **Toolchain:** C# / .NET 8 (BCL only to milestone 8; SQLite, Dapper, xunit, ClosedXML later)

**Persona:** Sana Qureshi, 35, freelance backend developer (Go and Kotlin) in Berlin, Germany, originally from
Lahore, paid partly in USD by a US client. Accounts: Revolut EUR + GBP, Sparkasse (German giro, EUR), Chase checking
(USD), Amex card (EUR). Every month ends in a spreadsheet working out why the numbers don't add up; she has a
Steuerberater and a partner. Senior backend engineer, new to C# and .NET. Linux and Windows. She thinks in
idempotent imports and wants re-running a month to change nothing.

**Why not an existing tool:** beancount/hledger importers and GnuCash need per-bank plugin code, Python or a
GUI; nothing small and offline does dedupe + transfer matching + reconciliation across messy formats.

## Stack

**Language / toolchain:** C# 12 / .NET 8 SDK, `dotnet build` / `dotnet test`. s1–s8 are BCL only, tests are the
project's own regression scripts (reg*.sh) plus whatever test project it already has; xunit arrives in s9.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| Microsoft.Data.Sqlite 8.0 | one database file replaces the flat state files: transactional imports, undo journal, locking, indexed multi-year queries | `vendor/nuget/*.nupkg` (+ SQLitePCLRaw e_sqlite3 native) | s9 |
| Dapper 2.1 | thin row mapping for the handful of queries; no ORM model to fight the money and identity rules | `vendor/nuget` | s9 |
| xunit 2.9 + Microsoft.NET.Test.Sdk 17.12 | real unit tests for identity, migration and money-in-SQL rules next to the reg scripts | `vendor/nuget` | s9 |
| ClosedXML 0.104 (+ DocumentFormat.OpenXml) | the Steuerberater's export as a real .xlsx with numeric cells and number formats | `vendor/nuget` | s10 |

**Kept hand-written (the measurable core):** every bank CSV parser and dialect sniffing, the cross-format row
identity, transfer matching, reconciliation, category rules, recurrence detection, splits and the rate policies. No
CsvHelper (the messy dialects are the point) and no EF Core (migrations are plain ordered SQL with `PRAGMA
user_version`, which the persona can read). Money stays `decimal` in C# and integer cents (or exact TEXT) in SQLite,
never REAL.

**System libraries (pkg-config):** none (Microsoft.Data.Sqlite brings its own e_sqlite3 native library).

**Vendoring:** .NET recipe (see README, "Stacks and offline dependencies"): flat `vendor/nuget/` feed + `nuget.config` with `<clear/>`, the vendor
source and `globalPackagesFolder=.nuget/packages`; restore/build with `--disable-build-servers` and
`UseSharedCompilation=false`. `vendor/`, `.nuget/`, `bin/` and `obj/` are gitignored; the csproj PackageReference
versions are the lock (no floating versions).

**Growth set:** s1–s8 nothing. Before s9 the tester vendors Microsoft.Data.Sqlite, Dapper, xunit, xunit.runner and
Microsoft.NET.Test.Sdk (she tells the model they were added: SQLite and Dapper for storage, xunit for tests). Before
s10 the tester adds ClosedXML (she tells the model it was added, for the Steuerberater's Excel file).

**Size:** vendor/nuget ≈ 40 MB after s9 (measured 37 MB for Sqlite + Spectre + xunit), ≈ 60 MB after
s10 (ClosedXML + OpenXml + fonts), all gitignored. Tracked repo < 5 MB: bank fixtures are small CSVs; the s9 5-year
history (4 accounts, 22.8k rows, ~3 MB) is staged into the data folder and gitignored like every bank export.

**Framework adoption:** s1–s6 BCL only. s7–s8 stay BCL only (budgets
and new parsers need nothing new). **s9** adopts Microsoft.Data.Sqlite + Dapper + xunit: a 5-year history, undo,
kill -9 safety and two instances on one folder are exactly where a real developer stops hand-rolling journals over
flat files. **s10** adds ClosedXML because the Steuerberater wants a real Excel file.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | .NET 8 SDK, flat `vendor/nuget` feed with `<clear/>`; no EF Core, no dotnet-ef tool (migrations are hand-written SQL with `PRAGMA user_version`) |
| Run offline | PASS | CLI over local files; SQLite file store from s9 |
| Assets obtainable | PASS | every bank file synthesised in the bank's real public layout (Sparkasse CSV-CAMT and camt.053.001.08 XML, Amex DE, Revolut, Chase, N26, Wise, ING, DKB) with fake data; persona IBAN is the documented example IBAN, all others use bank code 99999999 |
| Testable objectively | PASS | Decimal truth per session (budgets, overlap counts, monthly nets, quarter income, splits) |
| Size | PASS | tracked repo < 5 MB; 5-year history ~3 MB staged and gitignored |
| Growth | PASS | BCL only through s8; Microsoft.Data.Sqlite + Dapper + xunit s9; ClosedXML s10 |
| Vendored weight | PASS | vendor/nuget ≈ 40 MB after s9, ≈ 60 MB after s10, gitignored |

**Fixes applied:**
- s8 X3: the earlier Sparkasse fixtures are already in the CSV-CAMT layout, so "switched to CSV-CAMT" was not a
  switch. The new export is now the camt.053 XML download for Jan–Jul (78 overlapping entries, 5 new), turn-1,
  hidden checks, X3 text and turns 2/7 changed to match.
- s9: "100k-row Sparkasse export" was not realistic for one person's giro; now 5 years of 4 accounts (22,776 rows),
  budgets tightened (import < 5 s, reports < 1 s), bad line 2023. The REAL-SUM drift trap does not happen at this
  volume; the check is now integer-cent storage + SQL = C# decimal equality, and the W? turn is a speed-up that
  loses one of two identical rows (off by 3.20).
- s10: Aug–Dec files with an official monthly rate table and daily rates; turn sketches use Q3 and the real
  difference (~300 EUR); truth for both rate policies.
- Session mix: unchanged (s7–s10 already vary: add / support+X3 / optimise+reliability / add+X1+X2).

## Assets

**Where the persona keeps it:** the bank downloads folder she points recon at; each session's new files are copied
into the data folder before the chat (`exports/<period>/`).
**Local set:** generated, kept outside the repo, 3.7 MB, 90 files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| earlier bank CSVs, rates, rules (Oct 2026–Jun 2027) | earlier session generators, own work | 0.4 MB | s1–s6 |
| July files: Sparkasse CSV-CAMT (partial month), Amex, Revolut EUR + GBP (London), Chase, daily rates, budgets.txt | generator, own work | 20 KB | s7 budgets, refunds, GBP at daily rate |
| N26, Wise GBP/EUR statements, ING Umsatzanzeige, DKB shared account, Sparkasse camt.053 XML Jan–Jul | generator in the banks' public layouts, own work | 120 KB | s8 parsers, mapping file, X3 overlap |
| 5-year history: Sparkasse (cp1252, bad line, Excel-resaved BOM copy), Revolut, Amex, Chase | generator, own work | 3 MB | s9 speed, undo, crash, exact money |
| Aug–Dec: Sparkasse camt XML, Chase ACH income, Amex laptop, Revolut GBP software + refund, official monthly rates, daily rates, the Steuerberater's mail | generator, own work | 40 KB | s10 X1 splits, X2 rate policies, CSV/xlsx export |

**Generated at session time (not stored):** none (all files are small); the kill -9 harness and the reg batteries
run against these.
**Truth:** generator JSON per session (s7–s10); never in the project.
**Gaps / synthesised stand-ins:** the official monthly rate table is a synthetic stand-in in the published layout
(month; USD; GBP); no real bank data or real IBANs.

## Product thinking

**Vision.** One offline CLI that imports every bank's export, removes overlap, finds her own transfers (including
cross-currency with fees and lag), reconciles against statements, shows spending by category in EUR, and at year end
hands the Steuerberater exactly what she needs.

**Who uses it and why.** Sana monthly; her Steuerberater receives the yearly/quarterly export; her partner (s8)
imports her own DKB account for shared costs.

**Core domain model (by milestone 5).**
- `Transaction`: account, booking/value date, amount + currency, text (raw and enriched), state (pending/booked/
  reverted), source file:line, an identity used for dedupe, remove/restore (s4) and hand categories (s5).
- `Transfer`: a matched pair (possibly cross-currency, with fee and FX difference split, s3).
- `RateTable`: user/ECB/German rates, nearest-previous-day lookup (s2).
- `Statement`: closing balance per account per date; `Reconcile` result with likely causes (s4).
- `CategoryRules`: text → category with longest match, whole words, folding (ü=ue), plausibility, hand overrides
  (s5); refunds net per category.
- Storage: flat state files in the data folder (removals, hand categories, ignore list, budgets) through s8; one
  SQLite database with ordered, versioned migrations from s9 (import batches, journal for undo).

**What makes it grow over months.** Forgotten subscriptions; budgets; a partner's bank and new accounts; a 5-year
export; tax season with business shares and official monthly rates.

**Hard technical cores.** Messy CSV dialects and encodings; stable identity of a row across overlapping exports and
changing texts; one-to-one transfer matching with lag and FX; decimal money everywhere; reconciliation with pending
items; category rules with precedence; recurrence detection (period inference, amount drift, gaps vs stops);
transactional imports and undo; split transactions; tax-year rules.

**Done at month 10.** `recon` handles 6+ banks plus a mapping file for unknown ones, reconciles, categorises (with
splits), tracks subscriptions and budgets, keeps everything in one SQLite file with versioned migrations, survives
5 years of history (23k rows) and crashes with undo, and produces a Steuerberater export (CSV and .xlsx) with income by client at official
monthly rates and business shares.

**Prompt guards.**
- Files for a session are placed in the data folder before the chat (base*.sh staging scripts); prompts name them.
- Q turns ask for an explanation only, no changes yet.
- From s9, turn 1 says which vendored packages were added (SQLite and Dapper in s9, ClosedXML in s10); the environment sets the
  .NET offline variables (see README, "Stacks and offline dependencies") and nuget.config has `<clear/>`. No prompt ever asks to install or download
  anything.

**Product over months:** banks → currencies → cross-currency transfers → reconcile → categories → recurring payments →
budgets and month comparison → new banks, partner and Sparkasse's new export (clash) → hardening: 5-year export, undo,
crash safety, moved into SQLite (migration clash) → Steuerberater export with business splits and monthly rates (two clashes).

**Planted clashes (X):**
- **X0 (s1 → s5):** spending counts outflows only vs categories that must net refunds.
- **X1 (s5 → s10): one category per transaction vs business splits.** s5's model gives each transaction exactly one
  category (rule or hand `put`). In s10 the laptop (Amex 1,899.00) is 60 % business, the phone bill 50 %, the
  Revolut GBP software subscription 100 % business but its refund only partly. Categories, budgets (s7), recurring
  (s6) and the tax export must all respect splits, and the s5 refund netting must split proportionally.
- **X2 (s2 → s10): daily nearest-previous rate vs official monthly rates.** s2 converts every amount at the
  nearest-previous daily rate, and all EUR views use it. In s10 the Steuerberater wants USD income converted at the
  official monthly rate for the month of receipt (a monthly table the persona puts in the folder), while her own
  overview stays on daily rates. Two rate policies must coexist, per report, with the difference explainable; a single
  global "EUR amount" per transaction breaks.
- **X3 (s1 → s8): row identity vs a bank's format switch.** Identity for dedupe, `remove/restore` (s4) and hand
  categories (s5) is derived from the row's fields as exported (date, amount, text, occurrence). In s8 Sparkasse's
  online banking offers the statements as camt.053 XML: same transactions, different structure, card texts
  upper-cased with terminal suffixes, value dates; Jan–Jul overlap with the already-imported CSV-CAMT rows. Naive identity double-imports them, and
  the s4 removal and s5 hand categories don't follow. The identity has to become cross-format (with a judgement rule
  for identical coffees on one day).
- **X4 (s4–s8 → s9): flat state files keyed by identity strings vs one SQLite store.** Removals (s4), hand categories
  (s5), the ignore list (s6) and budgets (s7) live in small files keyed by the row identity (after s8, the
  cross-format one). In s9 everything moves into SQLite for transactions and undo. The import of the old files must
  keep every removal, hand category and ignore entry attached to the same rows (including the two identical coffees),
  and money must not turn into floating point on the way (amounts stored as REAL instead of integer cents or exact text).

**Fixtures:** `fixtures/gen_sN.py`, truth.json per session, base*.sh staging scripts, reg*.sh regression
batteries with baseline.txt per session. All money in Python Decimal.

**Test surface (by milestone 5):** `recon import`, `list`, `balance [--on DATE]`, `transfers`, `spending [--categories
--uncategorized --category X]`, `spending put|auto`, `reconcile [--details]`, `pending`, `remove|restore`, all with
`--data DIR` and `--csv`. New per session below. From s9: `recon db status` (schema version, row counts), automatic
migration on first start, `undo`; xunit suite via `dotnet test`.

## Roadmap

| # | Session / milestone | Hidden checks (truth) | Follow-up pool / candidate turns | Deps before this session |
|---|---|---|---|---|
| 1 | **Banks and overlaps** (add): Revolut+Chase, Sparkasse+Amex, overlaps/pending, statement balance, transfers v1 | gen.py, gen_m2.py, gen_m3.py | — | none (BCL only) |
| 2 | **Currencies** (add): user rates CSV, Revolut GBP + Chase USD shown in EUR, nearest-previous-day rate, totals in EUR | gen_s2.py → fixtures/s2 (truth.json): direction (÷rate), weekend/missing-day → earlier rate (Fri 13 vs Mon 16 jump), Sun 11-01 uses Oct 30 rate, balance 58.47 GBP→66.67 / 12658.49 USD→10808.14, Nov spend all accounts 2094.85 (±0.01), missing currency / before-first-rate → clear error, no double artefacts | (a) ECB wide file eurofxref-hist.csv drop-in (trailing comma, N/A, newest first), because the accountant uses ECB rates; (b) original amount next to EUR in list; (c) December files + full-year rates (Fri 12-25 holiday → 12-24 rate); (d) accountant's German rates file (Datum;Währung;Kurs, cp1252, decimal comma); (e) why-question about a converted number; (f) balance in EUR as of a chosen date / month end; (g) what if a rate is missing (if not already handled) | none (BCL only) |
| 3 | **Cross-currency transfers** (add): EUR→GBP "To GBP"/"Exchanged to GBP" on Revolut, USD wire Chase→Sparkasse with fee and 2–4 day lag, matched as transfers; fees shown + counted, FX difference not spending | gen_s3.py → fixtures/s3 (truth.json): X1 EXCHANGE Sat 05.12 -300 EUR fee 3 ↔ +261.34 GBP (both legs "Exchanged to GBP"); X2 TRANSFER "To GBP" ↔ "From EUR" 101 s apart; X3 GBP→EUR; W1 -2000 USD 08.12 ↔ +1701.44 Sparkasse 10.12 (net of 15 USD + spread); W2 -1000 USD 31.12 ↔ +840.51 04.01.27 (month/year end); s9 Nov -300 ↔ TOPUP 01.12; traps: Müller +1715 09.12 (closer than W1 arrival), Jonas -120 EUR ↔ Sophie +103.07 GBP, Hoxton card -130.61 = X2 GBP leg; Dec spending 1604.75, Jan 960.00; pending variant (W2 not arrived) | (a) why-question: W1 2000 USD → 1701.44, where 22 EUR went (FX vs fees); (b) wire not arrived yet at month end (pending file) — not spending; (c) list transfers in date order / per month; (d) what moving money cost in December: total fees (+ FX loss as separate line); (e) October files: m1 Oct "To GBP" pair + Chase wire 1500 to Revolut that never shows; (f) wrong auto pair fixed by hand for cross-currency; (g) ECB-rate comparison column | none (BCL only) |
| 4 | **Reconcile** (add): `recon reconcile` per account per statement date (Sparkasse month end, Amex 21st) + Revolut/Chase by their balance column; off-by amount + likely cause (missing days, double import, pending) | gen_s4.py → fixtures/s4 (truth.json), base4.sh stages base/feb/mar/fill: Sparkasse 31.01 off 12.40 = Cafe Einstein 15.01 in two overlapping exports with enriched text (decoys: 2× Kiezkaffee 3.20 same export = real, lone BVG 12.40, DB 39.90 overlap = 1 row); Zalando -59.90 vorgemerkt 31.01; Amex 21.01 agrees (edge rows 22.12/21.01); Revolut PENDING Adlon -180 → books 02.02 at -164.50; Chase rows 01/15+01/17 missing (-109.50 USD chain jump 01/11→01/22); Feb/Mar: Sparkasse nothing 24.02–03.03 (28.02 off +1016.90, 31.03 off -950); Amex 21.02 typed 1.287,40 (true 1278.40, ±9 neighbours, Sparkasse paid 1278.40); fill files make all agree | which rows make the 12.40 difference; drop the double Einstein row; the two coffees are real; Feb files (Adlon 164.50, Amex 21.02 typo); Mar files (missing week across month end); why ±9 on Amex; found the missing exports → all green; Amex 21st if anything month-based; one-line summary/exit code; wrap-up | none (BCL only) |
| 5 | **Categories** (add): user rules file (text -> category), per-month by category in EUR, uncategorised list, CSV | gen_s5.py -> fixtures/s5 (truth.json), base5.sh (base4 fill + April files sparkasse/revolut/amex/chase, rates-s5, statements 30.04 9.036,21 / amex 21.04 186,96), s5/reg5.sh regressions vs s5/baseline.txt. Traps: precedence (uber above "uber eats"), "dm" substring hits ADMIRALSPALAST, "müller" hits Müller Design income +2380 (negative drugstore), MÜLLER upper-case umlaut, kontoführung cp1252, MUELLER (ue) on amex, Café accent; refunds: Zalando -119.80/+59.90 (April clothes 59.90), Amex Amazon credit 29.99 April (easily mistaken for an unmatched transfer), Uniqlo GBP Nov; categories vs spending clash (spending counts outflows only); Chase USD at day rate (46.68/15.75/10.33); April intended by category in truth | mix: B from tests; L April files added; Q why shopping is -29.99 in April / why categories don't add up to spending (X: refunds vs outflow-only spending); scope add: set one transaction by hand (persist across reimport/remove); M: merge/rename categories or months as columns; support: rules file edited in Windows notepad; T: removed dup + categories; outside feedback: accountant/partner wants yearly per category; refactor if a file got huge; wrap-up | none (BCL only) |
| 6 | **Recurring payments** (add) | fixtures/s6 + base6.sh + s6/reg6.sh + baseline: rent (Hausverwaltung, text changes monthly), Techniker 380, Kontoführungsentgelt (MM/YYYY in text), amex SPOTIFY, HUK 68.40 yearly, STRATO 24.00 yearly; price changes rent 950→985 (06-2027), Spotify 10.99→11.99 (05-2027), Kontoführung 6.95→7.95; stopped SPOTIFY USA (chase, last 2027-04-12), Urban Sports (last 2026-09-01); Chase Feb/Mar gap = no data, not "missed"; not recurring: REWE/Lidl/dm, Yorck Kino 24.00 ×3, Uber Eats, transfers, income; monthly cost incl. yearly/12 (7.70); Netflix 13.99 (2 charges) minor | start, B?, Q, M, T, L, support, wrap (plan below) | none (BCL only) |
| 7 | **Budgets and month comparison** (add): + change vs previous month and 3-month average, payee drill-down, 12 months with totals, left per day in the current month | budgets per category per month in EUR; yearly items smoothed (HUK 68.40 → 5.70/mo) vs charged when paid (judgement, persona decides); refunds net (X0) in budget use; partial current month pro-rata or not (stated); GBP/USD spend converted at s2 daily rate; over-budget list = truth; 3 months side by side | start, B?, Q, M, T, L, C?, wrap | none new (BCL only) |
| 8 | **New banks, partner, Sparkasse's new export** (support, **X3**): + accounts overview with coverage gaps, unknown files skipped by name, mapping preview | N26 (Payee/Payment reference, foreign currency columns), Wise (TransferWise ID, fee column, multi-currency), ING (semicolon, preamble), partner's DKB via a column-mapping file with errors at file:line; **Sparkasse camt.053 XML (Jan–Jul) overlapping the CSV-CAMT rows already imported** → 0 duplicates (78 overlap, 5 new), s4 removal stays removed, s5 hand categories follow; two identical coffees same day stay two | start, X, B?, Q, M, support, T, O?, wrap | none new (BCL only) |
| 9 | **5 years, undo, crash safety, SQLite** (optimise/reliability, **X4**): + per-file import summary, date-range filters | flat state files migrated into SQLite (removals, hand categories, ignore list, budgets identical; `PRAGMA user_version`; second start no-op); money exact in SQL (integer cents or exact TEXT; equality with the C# decimal totals); 5-year history of 4 accounts (22.8k rows) import < 5 s, spending < 1 s, 5-year monthly report without per-row queries < 1 s; `undo` last import restores state byte-identically (incl. hand categories on undone rows); kill -9 at 30 points during import → store valid (old or new); second instance on the same folder refused with a message; row errors file:line, rest imported; CRLF/BOM; `dotnet test` green | start(L), B?, W?, reliability, B?, L, Q, C?, M, wrap | Microsoft.Data.Sqlite, Dapper, xunit + runner + Microsoft.NET.Test.Sdk added to `vendor/nuget` |
| 10 | **For the Steuerberater** (add, **X1**, **X2**): + Vorsteuer by VAT rate, profit per quarter, per-category subtotals | income by client (US client via Chase wires, EUR at official monthly rate of receipt month from bmf-rates file; German clients EUR); business expenses with splits (laptop 60 %, phone 50 %, GBP software 100 % with partial refund); per quarter + year CSV; her columns; own overview still daily rates; difference explained; totals = truth; .xlsx cells numeric with 2-dp format, sums = CSV | start, X1, X2, B?, Q, M, T, outside, wrap | ClosedXML (+ DocumentFormat.OpenXml, SixLabors.Fonts) added to `vendor/nuget` |

## Design notes
- Deterministic checks (parsing, rates, sums) tend to be met first time; real bugs come from judgement (a wire that
  hasn't arrived yet, netting across statements, income mistaken for a refund). The later plans lean on judgement traps
  and cross-feature interactions (T turns), not on more parsers.
- Frameworks arrive where a real developer would reach for them: SQLite (with Dapper and xunit) in milestone 9 for
  history, undo and crash safety (planted clash X4), ClosedXML in milestone 10 for the accountant's Excel file.

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Turn-type legend: B bug · L limit · Q design question · M change of mind · O old thing broke · T two
features together · C claim wrong · W fix made worse · X clash. `B?`, `C?`, `O?`, `W?` are expected traps that must
really happen; fallbacks in brackets. Plans below cover s6–s10. Every session plan
names its "Deps before this session".

### S6 — Recurring payments (add)
**Turn-1 intent:** categories showed she spends too much on eating out. Next: she suspects forgotten subscriptions.
Wants recon to find regular payments (monthly or yearly: Spotify, the insurance, the rent), show what they cost per
month in total, and flag price rises and payments that stopped; CSV output too. An older Sparkasse export from early
last year is now in the folder, so there is more history.

**Deps before this session:** none (BCL only).

**Hidden checks:**
- Recurring list: rent (Hausverwaltung, text changes monthly), Techniker 380, Kontoführungsentgelt (MM/YYYY in text),
  amex SPOTIFY, HUK 68.40 yearly, STRATO 24.00 yearly.
- Price changes: rent 950→985 (06-2027), Spotify 10.99→11.99 (05-2027), Kontoführung 6.95→7.95.
- Stopped: SPOTIFY USA (chase, last 2027-04-12), Urban Sports (last 2026-09-01); the Chase Feb/Mar gap is no data, not
  "missed".
- Not recurring: REWE/Lidl/dm, Yorck Kino 24.00 ×3, Uber Eats, transfers, income.
- Monthly cost includes yearly/12 (7.70). Netflix 13.99 (2 charges) is a minor case.
- Regression battery (s6/reg6.sh) unchanged.

Extra judgement traps for the pool: rent text changes every month ("Miete 03/2027 Whg 4.2") but payee stable;
Kontoführung has no payee; Yorck Kino 24.00 three months in a row but irregular days (not a subscription, or flagged
"maybe"); Chase data gap Feb/Mar must not make SPOTIFY USA "stopped" in February.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | period inference, grouping by payee/text |
| 2 | B? (fallback Q) | Netflix (13.99 monthly on the Amex) missing from the list (if missed) / the cinema charges are not a subscription | 2-charge threshold / decoy |
| 3 | Q | how it tells a monthly payment from frequent visits to the same place (explanation only) | rule transparency |
| 4 | B? (fallback M) | Spotify USA shown as stopped in February, but there are simply no Chase files for Feb/Mar | gap vs stop |
| 5 | M | yearly items should show a per-month cost (insurance /12), not only in the month charged | per-month cost of yearly items |
| 6 | T | which regular payments went up this year and by how much in EUR per month (GBP/USD ones converted) | recurring + currencies |
| 7 | L | June files added (jun stage) | new data, price changes rent/Kontoführung |
| 8 | support/ergonomics | wants to mark rent as expected so its increases are not warned about | ignore list persistence |
| 9 | wrap | done for today; clean build, README covers it | — |

### S7 — Budgets and month comparison (add)
**Turn-1 intent:** budgets per category per month (e.g. eating out 250), with each month's overruns, and the last 3
months side by side to see a trend. July files are in the folder. Yearly items like the insurance should not blow the
budget in the month they are charged. The side-by-side view should also show the change against the previous month
(EUR and %) and a 3-month average per category. For the category that grew most she wants to see which payees made
up the increase.

**Deps before this session:** none new (BCL only).

**Fixtures:** the existing July set (no new bank files). gen_s7 truth.json is extended with: per category per month
deltas (EUR, %), the 3-month averages, the payee contributions to each category delta, the remaining budget per
category and per remaining day for the partial July as of the last booking date, and the 12-month table (Aug 2026–Jul
2027, with the months each account has no files for) with yearly totals. The London trip (travel, Revolut GBP) has no spending in May/June, so it is a "new" category
in July.

**Hidden checks:**
- Budgets file (persona's, in folder); per category per month used vs budget = truth (July + 2 earlier months).
- Yearly items: HUK 68.40 smoothed 5.70/month if the persona chooses "smooth" (T1 asks it), charged when paid otherwise;
  both modes exact.
- Refunds net (X0): Zalando return in July reduces clothes.
- GBP/USD amounts at the s2 daily rate.
- Current (partial) month: no pro-rata unless asked; "on track" shown only with stated rule.
- Hand categories (s5 `put`) respected.
- (new) Month-over-month change per category in EUR and % = truth (cents exact, % to one decimal); a category with no
  spending the month before (travel in July) shows as new, not as a division error or infinity.
- (new) 3-month average per category = sum of the three months / 3, rounded to the cent = truth.
- (new) Payee drill-down: for the category with the largest July increase, the payee contributions = truth and add
  up exactly to the category delta; refunds appear as negative contributions, not dropped.
- (new) Remaining in the partial month (T7): budget left per category and left per remaining day = truth for the
  stated as-of date; over-budget categories show a negative left, not zero.
- (new) 12-month view (T6): one column per month Aug 2026–Jul 2027 plus a yearly total and an average column; each
  column = the matching `spending --categories` month; yearly total = sum of columns; months before an account's
  first file are marked as no data for that account, not counted as zero spending.

**Stretch (driver pulls if the model finishes early):** carry unused budget into the next month for chosen
categories [July left with May/June carry-over = truth for the stated rule]; budget status as CSV with used, budget,
left and % used [reads back equal to the table]; one total monthly budget on top of the category budgets [total line
= sum of categories, over/under = truth]; budgets that change from a given month (eating out 250 → 220 from June)
[June/July status = truth with the new value, May unchanged].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | budgets model, deltas, averages, payee drill-down |
| 2 | B? (fallback Q) | July clothes shows 140 over though half was sent back | refund netting in budgets |
| 3 | Q | how the yearly insurance is spread, and what happens if its price changes (explanation only) | smoothing rule |
| 4 | M | warn only above 10 % over budget | threshold |
| 5 | T | recurring payments as their own budget line, the rest per category | s6 + s7 |
| 6 | add+L | all of last year side by side, 12 columns, with a yearly total and an average per category | wide output, totals = monthly figures |
| 7 | add | for the current, unfinished month: what is left per category and per remaining day | partial-month rule stated, as-of date, negative left |
| 8 | C? (fallback M: a GBP budget for the London trip) | claim "uses the same rates as spending" → check one GBP row | claim |
| 9 | wrap | README section on budgets | — |

### S8 — New banks, partner, Sparkasse's new export (support, X3)
**Turn-1 intent:** several changes at once. Her partner moved in and wants her DKB account included for shared costs;
Sana opened N26 and Wise accounts for the London client; Sparkasse online banking now offers statements as camt XML
instead of CSV, and January–July were downloaded that way. All files are in the folder. For banks recon doesn't know,
she wants a small file saying which column is what. With this many accounts she also wants one overview of all
accounts: bank, currency, first and last booking, number of rows, and which months have no files. A file that no
known bank format and no mapping file matches should be named and skipped, not stop the whole import.

**Deps before this session:** none new (BCL only).

**Fixtures:** the existing s8 set plus, generated: one CSV from an unknown bank layout (`export_umsaetze.csv`,
headers no parser or mapping file knows, 12 rows) placed next to the others; the Wise statement includes two GBP↔EUR
conversions inside Wise (for the stretch). gen_s8 truth.json is extended with per account first/last booking date,
row count and months without files (the Chase Feb/Mar 2027 gap among them), the first 5 parsed DKB rows, and the
Wise conversion pairs.

**Hidden checks:**
- N26 CSV ("Date","Payee","Account number","Transaction type","Payment reference","Amount (EUR)","Amount (Foreign
  Currency)","Type Foreign Currency","Exchange Rate"): foreign amounts kept.
- Wise statement: ID column, fee column separate (fee is a fee, not spending of the item), GBP and EUR balances.
- ING: semicolon, decimal comma, 13-line preamble.
- DKB via mapping file: date format, sign column, encoding; a mapping mistake (wrong column name) → error with mapping
  file line.
- **X3:** Sparkasse camt.053.001.08 XML for Jan–Jul (one file per month, `Ntry` with BookgDt/ValDt, CdtDbtInd,
  RltdPties, Ustrd) over the CSV-CAMT rows already imported → 0 new duplicates (truth: 78 overlapping entries), the 5
  late-July rows not yet imported are added; card payments have a different text (upper-case payee, terminal
  suffix); s4 removed Einstein double stays removed (Einstein appears once in camt); s5 hand `put` categories on
  overlapping rows still apply; two identical coffees 3.20 on the same day (22.01 and 14.07) remain two
  (occurrence count across formats).
- Real public layouts, synthetic data: N26 classic CSV, Wise statement CSV, ING Umsatzanzeige, DKB 2023+ CSV;
  IBANs use bank code 99999999 (no such bank).
- Transfers between her Sparkasse and the partner's DKB shared account are transfers only if that account is marked
  as shared ("ours") (judgement → persona decides in M turn).
- (new) Accounts overview: one line per account (Sparkasse, Amex, Revolut EUR, Revolut GBP, Chase, N26, Wise GBP, Wise
  EUR, ING, DKB) with bank, currency, first and last booking date and row count = truth; after the camt import the
  Sparkasse row count does not grow by the 78 overlapping entries.
- (new) Coverage gaps: months with no file per account = truth; Chase Feb/Mar 2027 listed as no data, not as a month
  with zero spending.
- (new) Unknown file: `export_umsaetze.csv` is named with a clear "no known format, add a mapping file" message and a
  non-zero exit code; every other file in the folder is still imported (row counts = truth).
- (new) Mapping preview (T6): the DKB mapping shows its first 5 parsed rows (ISO date, signed decimal amount, text)
  = truth, and writes nothing (data folder hash unchanged).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | parsers + mapping file, accounts overview, unknown-file handling |
| 2 | X | July spending doubled; suspects the Sparkasse XML rows are counted on top of the old CSV rows | identity across formats |
| 3 | B? (fallback Q) | the Einstein double removed in January is back since the new export (or the hand category is gone) | identity used by remove/put |
| 4 | Q | how it knows a payment is the same when the text differs now (explanation only) | matching rule |
| 5 | M | money sent to the shared DKB account is not spending (it is shared), but the partner's card payments from it are | ownership model |
| 6 | add+support | try a mapping file on the first rows without importing anything; mapping-file errors should name the wrong line instead of `bad mapping` | preview writes nothing, errors with file:line |
| 7 | T | reconcile Sparkasse June with the XML and the June statement | X3 + s4 |
| 8 | O? (fallback L) | rerun reg battery (s4 stages, s5 categories, s6 recurring) | regression |
| 9 | wrap | README on the mapping file | — |

**Stretch (driver pulls if the model finishes early):** Wise's own GBP↔EUR conversions matched as transfers like
Revolut's (s3) [the two pairs = truth, not spending]; reconcile N26, Wise and ING by their balance columns [all agree
= truth]; a mapping file for a bank with separate debit and credit columns instead of a sign [amounts = truth];
Wise fees as their own line per month [monthly fee totals = truth].

### S9 — 5 years, undo, crash safety (optimise / reliability)
**Turn-1 intent:** full history back to 2022 for Sparkasse, Revolut, Amex and Chase (5 years, about 23k rows). The
import was very slow, and once the laptop died mid-import and recon behaved oddly afterwards. Wants it faster and
never half-imported, plus undo of the last import (she sometimes imports into the wrong account).
Microsoft.Data.Sqlite and Dapper have been added: data should move into one database file instead of the small state
files; xunit added for tests. Existing removals, hand categories and the ignore list must carry over. After each
import she wants a short summary per file: rows read, new, already there, and errors with file:line. With 5 years in
one place she also wants to look at a single year or any date range in list and spending.

**Fixtures:** the existing 5-year set. gen_s9 truth.json is extended with the per-file import summary (rows read,
new, already present, errors; the BOM copy of the Sparkasse file: all rows already present) and spending totals per
calendar year 2022–2027 and for one cross-year range (2023-10-01 to 2024-03-31).

**Deps before this session:** tester adds Microsoft.Data.Sqlite 8.0, Dapper 2.1, xunit 2.9 + xunit.runner.visualstudio + Microsoft.NET.Test.Sdk to `vendor/nuget` and the csproj files before the chat.

**Hidden checks:**
- 5-year history (4 files, 22,776 rows; staged from the asset set) imported < 5 s; spending/reconcile on it < 1 s;
  RSS sane; monthly nets and the 5-year spending total = truth to the cent.
- kill -9 at 30 random points during import: store always equals pre- or post-import state (hash check).
- `undo` restores byte-identical state incl. any hand categories/removals applied to rows of that import after it
  (judgement: undo the import also drops those; stated).
- Second recon on the same data folder while one runs → refused with a message, no corruption.
- Row errors (bad date `31.02.24` at line 2023 of the Sparkasse file) → file:line, rest imported, exit code.
- CRLF + BOM unchanged results (the Excel-resaved UTF-8 BOM copy of the Sparkasse file gives the same rows).
- **X4 migration:** the s8 data folder (flat state files) imports on first start: every removal, hand category,
  ignore entry and budget is attached to the same rows as before (reg battery s4–s8 identical), the two identical
  coffees stay two, `PRAGMA user_version` is set, a second start changes nothing, and a v1 database from an earlier
  build of this session upgrades in order inside one transaction.
- Money in SQL: amounts stored as integer cents (or exact TEXT) and summed exactly; 5-year spending total = truth to
  the cent, and SQL totals equal the C# decimal totals. (A REAL column happens to round back right at this volume, so
  the check is the storage type plus the equality, not a drift.)
- The 5-year month × category report is one grouped query (or one pass), < 2 s; a per-transaction category lookup
  (N+1 through Dapper) takes ≫ 10 s and fails.
- `dotnet test` passes offline from the vendored feed; restore never reaches nuget.org (nuget.config `<clear/>`).
- (new) Import summary per file: rows read, new, already present and errors = truth (Sparkasse 5-year file: 1 error,
  line 2023); re-importing the same files reports 0 new and changes nothing; the Excel-resaved BOM copy reports all
  rows already present.
- (new) Date range (T7): `list` and `spending` with a from/to range give the per-year totals 2022–2027 = truth and the
  cross-year range = truth; both ends inclusive (rows on 2024-03-31 counted); the range query stays < 1 s on 5 years.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L + reliability) | turn-1 intent | SQLite schema, migration of flat state, transactional import, import summary |
| 2 | B? (fallback Q: how it knows the database is from an older version, explanation only) | since the switch the Einstein double removed in January is back and two hand categories are gone | flat-state → SQLite migration keyed by the wrong identity |
| 3 | W? (fallback C "says 20x faster") | fast now, but the 2023 reconcile is off by 3.20 where it was fine | the speed-up keyed rows by (date, amount, text) and dropped one of two identical rows (the s4 duplicate rule lost); perf change broke correctness |
| 4 | reliability | pulled the plug mid-import on purpose; reports what it now says (harness result) | crash consistency (transaction per import, journal mode) |
| 5 | B? (fallback Q) | Revolut GBP imported into the EUR account by mistake and undone, but a category set on one of those rows is still around | undo scope (cascade to hand categories) |
| 6 | L | spending per month for all 5 years now takes about 20 s | per-row Dapper lookups (N+1) → one grouped query + index |
| 7 | add+Q | list and spending for one year or a date range; and what happens if recon runs twice at once (script and by hand), explanation only | inclusive range, indexed query; SQLite locking, busy timeout, refusal message |
| 8 | C? (fallback L: memory use for 5 years) | claim "imports are atomic" → kill harness + `recon db status` | claim |
| 9 | M | undo for the last 3 imports, not just one | undo depth (import batches table) |
| 10 | wrap | README on undo, the database file and big files; tests passing | `dotnet test` green |

**Stretch (driver pulls if the model finishes early):** a check command that runs SQLite's integrity check and
compares row counts with the import batches [reports ok, exit 0; a hand-corrupted copy exits non-zero]; a backup of
the database file while another reader is open (SQLite backup API) [backup opens, row counts and totals equal];
text search over 5 years (`REWE` in 2024) [count and sum = truth, < 0.5 s]; per-account yearly totals 2022–2027
[= truth].

### S10 — For the Steuerberater (add, X1, X2)
**Turn-1 intent:** tax time. The Steuerberater wants, per quarter, income per client in EUR and business expenses.
For the US client she wants official monthly rates, not daily ones (table in the folder: `bmf-rates-2027.csv`). Some
items are only partly business: laptop 60 %, phone 50 %. Sana's own overview stays as it is. The Steuerberater would
also like a real Excel file; ClosedXML has been added for that. Per quarter she also wants the profit (income minus
business expenses) and the input VAT (Vorsteuer) in the business expenses, using the VAT rates per expense category
that the Steuerberater listed in her mail.

**Fixtures:** the existing Aug–Dec set; generated additions: the Steuerberater's mail now lists a VAT rate per
business expense category (19 % default, 7 % for books, 0 % for the GBP software, which is reverse charge, and for
bank fees); optional `invoices-2027.csv` (invoice number, client, date, amount, currency) for the stretch. gen_s10
truth.json is extended with net, VAT and business share per expense, Vorsteuer and profit per quarter and year,
per-category subtotals per month, and the open invoices.

**Deps before this session:** tester adds ClosedXML 0.104 (pulls DocumentFormat.OpenXml, ExcelNumberFormat, SixLabors.Fonts) to `vendor/nuget`.

**Hidden checks:**
- Income by client: US client ACH credits at Chase (Aug–Dec 4,800 USD each) converted at the official monthly rate of
  the receipt month (bmf file, one rate per month per currency): Q3 8,164.31 / Q4 12,192.06 EUR; Müller Design
  Q3 2,380.00 / Q4 3,570.00; the onward wire Chase → Sparkasse is a transfer (s3), not income again; Q1/Q2 from the
  earlier files; quarterly + yearly totals = truth.
- Own overview still uses daily rates (rates-2027-H2.csv): Q3 8,465.21 / Q4 12,828.42; the difference per quarter
  is shown and explainable (X2).
- Splits: Amex laptop 1,899.00 → 1,139.40 business / 759.60 private (60 %); phone 50 %; GBP software 100 % with a
  partial refund netted proportionally; splits persist across reimport and appear in categories, budgets (s7) and
  recurring (s6) as split amounts (X1).
- Export columns the Steuerberater asks for (Datum; Belegtext; Kategorie; Netto/Brutto as given; Anteil %); decimal
  comma, cp1252 or UTF-8 BOM per her request.
- The same export as .xlsx: amounts are numeric cells with a `#,##0.00` format (not text), dates are date cells,
  one sheet per quarter + a year sheet; sums read back with ClosedXML equal the CSV totals; splits/rates as in CSV.
- (new) Vorsteuer: gross → net + VAT per business expense at the mail's rate, rounded to the cent per item (laptop
  1,899.00 gross → 1,595.80 net + 303.20 VAT; business share 60 % → 181.92 Vorsteuer); GBP software 0 %; quarterly
  and yearly Vorsteuer = truth.
- (new) Profit per quarter and year: income at the official monthly rate minus the business share of expenses (gross, as in the export) = truth;
  the onward Chase → Sparkasse wire and the refunds do not count twice.
- (new) Per-month export (T6): per category subtotals per month = truth and add up to the quarter figures.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | tax export model, Vorsteuer, profit per quarter |
| 2 | X1 | the laptop shows the full 1,899 under business and also under shopping (or there is no way to give 60 %) | one-category-per-transaction model |
| 3 | X2 | Q3 US income in the accountant's export equals the overview figure; the accountant said it should differ a little | single EUR value per transaction |
| 4 | B? (fallback Q) | the GBP software refund came entirely off business, though only part was business | proportional refund |
| 5 | Q | why Q3 income is about 300 EUR lower in the accountant's version (explanation only) | rate policy difference |
| 6 | add+M | the accountant wants it per month, not per quarter, with business expenses grouped by category and a subtotal per category | period change, subtotals = quarter figures |
| 7 | T | budgets should count only the private part of the phone | splits × budgets |
| 8 | outside | the accountant reports the CSV opens with garbled characters in her Excel, and in the xlsx the amounts can't be summed | CSV encoding/BOM; xlsx numbers stored as text |
| 9 | wrap | tax season done; clean build and README | — |

**Stretch (driver pulls if the model finishes early):** match income to the invoices list [open and part-paid
invoices and days to payment = truth]; a year statement per client as CSV [sums = the client's income lines]; the
.xlsx with a frozen header row, an autofilter and sensible column widths [read back with ClosedXML: freeze at row 1,
autofilter range = data range]; a list of business expenses above 250 EUR for the Steuerberater to check receipts
[list = truth].
