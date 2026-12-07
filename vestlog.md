# vestlog — RSU / ESPP tax-lot tracker across two countries (C# / .NET 8, Spectre.Console + CsvHelper + xunit; Microsoft.Data.Sqlite from s7, ASP.NET Core from s8, offline)

**Domain:** personal finance / tax · **Depth:** 4/5 · **Toolchain:** .NET 8 SDK
(with the ASP.NET Core shared framework)

**Persona:** Priya, 34, senior backend engineer (Java and Kotlin) at a US software company, who moved from Seattle to
Dublin, Ireland, in March 2024. Six years of RSUs and ESPP; every spring the broker's 1099-B shows $0 basis for RSU
sales, and now she also owes Irish CGT under different matching rules. Her US and Irish accountants each gave her a
page of rules. Strong engineer, new to C# and .NET. She wants numbers she can defend line by line and pushes back on
any rule not tied to an accountant's note.

**Why not an existing tool:**
- Commercial trackers want her brokerage login (no way) and don't do Irish rules.
- Spreadsheets break on wash sales and on the two-country matching.
- OSS portfolio tools (ghostfolio, beancount plugins) track performance, not per-lot tax under two regimes.

## Stack

**Language / toolchain:** C# 12 / .NET 8 SDK, solution with `Vestlog` (console, `Microsoft.NET.Sdk.Web` from s8),
`Vestlog.Core` (lot engine, regimes) and `Vestlog.Tests` (xunit), `dotnet build` / `dotnet test`.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| Spectre.Console + Spectre.Console.Cli 0.50 | `import`/`lots`/`gains`/`reconcile`/`whatif` commands with typed options; tables on screen, CSV on `--csv` | `vendor/nuget/*.nupkg` | s1 |
| CsvHelper 33 | the two broker dialects (`$1,234.50`, `($12.00)`, semicolons), 1099-B, ECB rates; class maps per dialect | `vendor/nuget` | s1 |
| xunit 2.9 + runner + Microsoft.NET.Test.Sdk 17.12 | rule tests (wash windows, ESPP, IE matching) next to the code | `vendor/nuget` | s1 |
| Microsoft.Data.Sqlite 8.0 | s7 ledger database for two owners and two brokers; plain SQL migrations with `PRAGMA user_version` | `vendor/nuget` (SQLitePCLRaw e_sqlite3 native) | s7 |
| ASP.NET Core minimal API (shared framework) | s8 local what-if page for Arjun and a JSON endpoint for Priya's spreadsheet, 127.0.0.1 only | no package | s8 |
| Microsoft.AspNetCore.Mvc.Testing 8.0 | `WebApplicationFactory` tests of the page and API without a browser | `vendor/nuget` | s8 |

**Kept hand-written (the measurable core):** the lot engine, per-regime matching (US FIFO/specific-ID, Irish same-day
/ 4-week / FIFO), wash-sale adjustments and chains, ESPP rules, 1099-B reconciliation, rate fallback, split handling,
transfer matching and the what-if optimiser. No ORM: the ledger SQL is plain and visible, because every number must
trace back to source rows.

**System libraries (pkg-config):** none (SQLite ships inside SQLitePCLRaw).

**Vendoring:** .NET recipe (see README, "Stacks and offline dependencies"): flat `vendor/nuget/` feed, `nuget.config` with `<clear/>` + the vendor
feed + `globalPackagesFolder=.nuget/packages`; build with `--disable-build-servers -p:UseSharedCompilation=false`; no
`dotnet new`. `vendor/`, `.nuget/`, `bin/`, `obj/` gitignored; `vendor/nuget` is delivered alongside the project;
`packages.lock.json` tracked.

**Growth set:** s1 vendors Spectre.Console(.Cli), CsvHelper and the xunit set. s7: tester adds Microsoft.Data.Sqlite;
s7 turn 1 says it was added to the project. s8: tester adds Microsoft.AspNetCore.Mvc.Testing
(ASP.NET Core itself is the shared framework).

**Size:** `vendor/nuget` ≈ 40 MB in s1, ≈ 50 MB from s8; `.nuget/packages` ≈ 150 MB extracted; all gitignored.
Tracked repo < 3 MB: Priya's `data/` and `rules/` folders are 250 KB in all (the s9 10-year export is 69 KB).

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | .NET 8 flat nupkg feed known to work offline; Microsoft.Data.Sqlite + Microsoft.AspNetCore.Mvc.Testing + xunit known to work offline (restore 4 s, build 10–12 s, tests 2.7 s, incl. a hand-written `PRAGMA user_version` migration); Spectre.Console(.Cli) and CsvHelper are plain managed packages; no EF Core |
| Run offline | PASS | file import + SQLite ledger; the s8 page/API runs on 127.0.0.1 and is tested with `WebApplicationFactory`; no broker login, no rate download (rates come as a file) |
| Assets obtainable | PASS | every export generated: broker CSV dialects synthesised from publicly described layouts (US broker history with `$1,234.50`/`($12.00)`, 1099-B + supplemental, a European broker with `;` and decimal commas), a euro reference-rate table in the ECB CSV layout with synthetic rates; fictional employer, tickers and people |
| Testable objectively | PASS | truth from an independent Python `Decimal` engine implementing the household's rules files exactly (FIFO + sell-to-cover specific-ID, anniversary rule, wash sales with lot splits and tacked dates, ESPP, split + cash in lieu, Irish same-day / 4-week / FIFO in EUR, exemption, carry-forward) |
| Size | PASS | 250 KB stored; nothing large needed (the s9 timing set is 674 rows) |
| Growth | PASS | ten tax-season sessions with real product moves (reconcile, ESPP, wash sales, split, second country, second person, planner, exports) |
| Vendored weight | PASS | Microsoft.Data.Sqlite (no EF Core): ≈ 20 MB / 60 MB extracted for the SQLite part, ≈ 47 MB / 165 MB with Mvc.Testing + xunit (measured), all gitignored |

**Fixes applied:**
- Fixed counts and dates to the generated history: 33 sales + 49 sell-to-cover rows (2019–2024); anniversary pair
  2024-03-15 short / 2024-03-18 long; fractional sell-to-cover quantities (e.g. 13.4512); 9 wash events in 2022–2023;
  cash in lieu 0.1788 share; the two 1099-B traps as generated.
- Real tickers (FB/META) replaced by the fictional QZLT → QZLA rename (2025-09-08).
- The ECB rates file is synthetic in the ECB CSV layout (we do not redistribute the ECB series; its reuse terms add a
  notice condition we keep out of fixtures).
- s7's legacy `ledger.json` is the project's own s6 output (not a planted file); s8's rates notes moved to `data/s8/`.
- s9 reshaped: the 10-year DRIP export is Arjun's sister Meera's (a third user with the same broker), so it does not
  contradict Priya's own history; checks stay speed + identical results + the removed column.
- Session mix: s10's "tidy the code" tail replaced by a README the accountants can rerun from; the session is the
  exports product move (8949-style CSV, Irish summary, API v2), not a refactor.

## Assets

**Where the persona keeps it:** `data/s1/` … `data/s9/` and `rules/` in the project (broker downloads, the
accountants' rule notes, her planning notes); nothing is generated at session time.
**Sample set:** 250 KB, 16 files + 15 truth files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| accountants' rule notes `us-rules.md`, `ie-rules.md` | written for the project (own work) | 5 KB | every session: truth follows them exactly |
| Northgate history 2019–2024 (BOM, quoted, newest first, same-day swaps, masked account header) | generated (a generator script, seed 2019), fictional | 13 KB | s1 lots/gains, anniversary rule |
| 1099-B 2023 + supplemental (one unmatched row, a duplicated March row); 1099-B 2022 with code W | generated | 4 KB | s2 reconcile, s4 washes |
| ESPP purchases | generated | 1 KB | s3 |
| 2025 activity with the 4:1 split (2025-06-10), sale on split day, ticker rename | generated | 4 KB | s5 |
| euro reference rates in the ECB CSV layout (synthetic, TARGET holidays missing, `N/A` 2024-08-15) | generated | 65 KB | s6 EUR conversion + fallback |
| transfer-out file, Harbor exports for Priya and Arjun (`;`, ISO dates, decimal comma, unmatched TRANSFER_IN) | generated | 2.5 KB | s7 |
| vest schedule, price note, planning rates | generated | 0.5 KB | s8 what-if |
| Meera's 10-year export (120 vests, 120 sell-to-cover, 400 DRIP lots, 33 sales) | generated | 69 KB | s9 speed |
| truth (gains per sale per regime, lots as-of dates, reconcile, wash events, IE matches + yearly summary, transfers) | independent Decimal engine | 104 KB | hidden checks, never in the project |

**Generated at session time:** nothing.
**Truth:** `Decimal` engine over the same events, following the rules files; money to the cent, quantities to 4 dp.
**Gaps / synthesised stand-ins:** broker layouts are synthesised (no real export copied); ECB-layout rates are
synthetic; the s8 planner has no single "right" answer beyond the stated objective, so its checks are invariants
(target cash met, no new wash sale, CLI = API) plus the tax computed for the picked lots.

## Product thinking

**Vision.** One ledger of every share Priya ever got and sold, with a tax view per country: lots, basis, holding
periods, adjustments. It answers what to report and what selling N shares now would cost. Every number traces back to
source rows.

**Who uses it and why.** Priya before each tax deadline (US April, Irish October), and when planning sales. Her two
accountants receive exports. Her partner, who has a smaller grant at another company, joins in month 7 (second broker).

**Core domain model.**
- `Acquisition` (vest, ESPP purchase, buy, DRIP, transfer-in): date, qty, price, FMV, currency.
- `Lot` = acquisition remainder with adjustments (wash-sale basis add, holding-period start override).
- `Disposal` (sale, sell-to-cover, transfer-out).
- `Match` (disposal ↔ lot quantity, per regime).
- `Regime` (US, IE): its matching order, adjustment rules, currency and tax year.
- `RateTable` (ECB EUR/USD per day, file given).
- `CorporateAction`: split, ticker change, cash in lieu.
- Quantities are decimals with 4 places (fractional shares); money is exact `decimal` with explicit rounding points.
- Storage: imported source rows in a JSON ledger file (`System.Text.Json`) through s6; a SQLite ledger with owner,
  account and per-regime match tables from s7.

**What makes it grow over months.**
- Tax seasons in two countries.
- Brokers changing export formats.
- A 4:1 stock split.
- Moving countries.
- A partner with another broker.
- Planning a house deposit sale.
- Years of DRIP micro-lots slowing everything.

**Hard technical cores.**
- Lot engine with per-regime matching:
  - US: FIFO default or specific ID;
  - IE: the accountant's rules sheet (same-day, then 4-week rule, then FIFO).
- US wash sales:
  - 30 days before/after;
  - RSU vests and ESPP purchases count as replacement shares;
  - partial replacement;
  - chains;
  - basis and holding-period tacking.
- ESPP qualifying vs disqualifying dispositions, with ordinary-income split and lookback.
- Reconciliation against broker 1099-B with $0 basis.
- Currency conversion per date with a fallback rule.
- Splits retroactively changing quantities while keeping per-share history.
- Transfers between brokers keeping original dates.
- A what-if optimiser (choose lots to minimise tax or meet a cash target).
- Moving the ledger into SQLite (s7) with owners and accounts, without losing a source row, and keeping decimal money
  exact in a database that stores it as TEXT.

**Done at month 10.** vestlog imports both brokers' exports, keeps a full lot history through splits and transfers,
applies wash sales, ESPP rules and Irish matching, produces 8949-style CSV and an Irish CGT summary in EUR, answers
what-if questions (CLI, a local page and a JSON endpoint), keeps one SQLite ledger with versioned migrations, stays fast on 10 years of monthly DRIP, and has a README the accountants can read.

**Prompt guards.**
- Turn 1 says the exports are in `data/` in the project folder.
- Tax rules are given IN the project as `rules/us-rules.md` and `rules/ie-rules.md` (her accountants' notes), so
  correctness is judged against stated rules, not tax law interpretation.
- No account numbers or IDs in prompts. Brokers are called "the broker" or by a made-up name
  (Northgate, Harbor).
- Q turns ask for an explanation only, no changes yet.
- Turn 1 of s1 names the vendored set; s7 and s8 turn 1 say what was added. The environment sets the .NET
  offline variables from the README's offline-dependencies note. No prompt ever asks to install or download anything. The s8 page is tested via
  `WebApplicationFactory`, never a browser.

**Product over months:** lots + FIFO gains from broker CSV → fix the $0 basis (reconcile) → ESPP → wash sales (clash)
→ the 4:1 split + ticker change → Dublin: EUR + Irish matching (clash) → partner's broker + transfers + SQLite ledger (clash) →
what-if planner with a local page + JSON API → Meera's 10 years of DRIP: speed + remove the tax-estimate column → accountant exports + a README they can rerun.

**Planted clashes (X):**
- **X1 (s1 → s4): immutable FIFO queue vs wash sales.** s1–s3 make the natural lot model a FIFO queue of immutable
  acquisitions consumed by sales. In s4, wash sales add the disallowed loss to the basis of specific replacement lots
  (only the matched quantity, so a lot splits into an adjusted and an unadjusted part) and move their holding-period
  start. A disallowed loss can chain through several replacements. The queue needs lot splitting and adjustment records
  that later sales see. Gains reported in s1–s3 for later years change.
- **X2 (s1–s5 → s6): one matching per sale vs two regimes.** Up to s5 each sale has one match result. From March 2024
  the same disposal is matched twice: US FIFO/specific-ID in USD, and Irish rules in EUR. The two regimes match
  different lots, have different adjustments (no US wash-sale basis in Ireland; the 4-week rule instead) and different
  tax years. Storing "the" match on the sale or lot breaks. Matches must be per regime, with each regime's own lot
  state.
- **X3 (s1 → s7): lot identity per account vs transfers.** Lots implicitly belong to one broker export. In s7, shares
  transferred from the old broker to the new one arrive as "transfer in" with today's date at the new broker. They must
  keep their original acquisition dates/basis for both regimes and not be double counted. The same session moves the
  s1–s6 JSON ledger (no owner, no account) into SQLite: every old row must get an owner and account, keep its source
  file:line, and re-importing an already-imported file must not duplicate it.

**Fixtures:**
- Priya's `data/` folder (see Assets) comes from a ground-truth share history (vests, ESPP offering/purchase dates with FMVs, sales, a
  split on 2025-06-10, an anchored price path with noise) rendered into broker CSV dialects:
  - Northgate (US-style dates, $ with commas, a "Supplemental" CSV);
  - Harbor (ISO dates, EUR/USD columns, semicolons).
- An ECB-layout rates file with synthetic rates (holidays missing).
- Truth from an independent Python Decimal engine implementing rules/*.md exactly.

**Test surface:**
- `vestlog import FILE...`
- `vestlog lots [--as-of DATE] [--regime us|ie]`
- `vestlog gains --year Y --regime us|ie`
- `vestlog reconcile 1099b.csv`
- `vestlog whatif --sell N --on DATE [--target-cash X]`
- `vestlog --script FILE`
- All output is CSV with exact decimals.
- `vestlog serve` (s8+): `POST /api/whatif` (JSON), `GET /whatif` (form) and `POST /whatif` (server-rendered result)
  on 127.0.0.1; QA uses `WebApplicationFactory` and checks JSON/HTML. `dotnet test` must pass.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Lots and gains** (add) | import the broker's vest and sale history; show holdings as lots and the gain per sale, FIFO; short/long subtotals per year; RSU vest income per year; `--script` batch file | sell-to-cover rows (same day as vest, consumes that vest first under FIFO? no: FIFO = oldest; stated in us-rules.md as specific-ID to the vest); fractional shares 4 dp; short vs long term (> 1 year: day after anniversary, leap-day 2020-02-29 vest); $ with commas + parentheses negatives; sorting same-day rows | data/s1: 6 years Northgate CSV | start, B?, Q, L, add, T, C?, wrap | Spectre.Console(.Cli), CsvHelper, xunit set in `vendor/nuget` |
| 2 | **The $0 basis** (add / reliability) | 1099-B shows basis 0 for RSU sales; reconcile against it and show the corrected basis; per-term totals; unmatched rows on both sides; supplemental-vs-lots discrepancy report | match 1099-B rows to sales by date+qty (split lots across rows); supplemental basis = FMV at vest; rows that don't match listed (judgement: a sale reported twice by the broker); adjustment column codes | data/s2: 1099b_2023.csv + supplemental | start, B?, Q, add+M, T, C?, wrap | none new |
| 3 | **ESPP** (add) | add ESPP purchases: qualifying vs disqualifying and the ordinary-income part; ESPP income per year; qualifying date per held lot; qualifying calendar | lookback price = 85 % × min(FMV offering, FMV purchase); qualifying = > 2 y from offering AND > 1 y from purchase; ordinary income rules exactly per us-rules.md; loss on disqualifying; a sale mixing RSU + ESPP lots | data/s3: espp_purchases.csv | start, B?, Q, T, M, add+L, wrap | none new |
| 4 | **Wash sales** (add, **X1**) | US accountant says some losses are wash sales because of the monthly vests; per-event wash report + yearly disallowed totals; adjusted basis and tacked start in `lots`; chain trace | 30-day window both sides, calendar days; replacement vest smaller than the loss sale → only its share disallowed, added to that vest lot only; replacement lot holding period tacked; chain of 3; sell-to-cover inside window counts? (rules say: no, it's a sale) ; disallowed amounts year-end | data/s4: 1099-B 2022 + the s1 history; 9 wash events 2022–2023 | start, X, B?, add+Q, T, O?, C?, wrap | none new |
| 5 | **Split + ticker change** (add) | 4-for-1 split last June plus a ticker change; numbers after it look wrong; cash in lieu as a sale with its gain; corporate-actions list; pre-split figures on old lots | lots before 2025-06-10 ×4 qty, ÷4 per-share basis, total basis unchanged; cash in lieu for 0.1788 fractional sh as a sale; ticker rename merges history; wash-sale window across the split; sales dated the split day | data/s5: 2025 export | start, B?, Q, T, add+M, support, wrap | none new |
| 6 | **Dublin: euros and Irish rules** (add, **X2**) | Irish CGT since March 2024: euros at each day's ECB rate, matching per ie-rules.md; Irish gains split into the two payment periods; rates-file check; US/IE side-by-side view | EUR cost at acquisition-date rate, proceeds at disposal-date rate, missing rate → previous business day; 4-week rule per ie-rules.md; annual exemption €1,270 once per year; losses carried forward; same sale different lots US vs IE; US results unchanged | data/s6: ECB-layout rates (+ s1/s5 history); ie-rules.md payment-period section | start, X, B?, Q, M, T, add+L, wrap | none new |
| 7 | **Partner's broker + transfers + one ledger** (add / support, **X3**, SQLite) | partner Arjun's grant is at another broker; her old shares moved to the new broker in May; `--owner` on every command; `db status`; transfers report | Harbor format; transfer-out/in pair matched (qty, ±5 days), original dates kept, no double count; two people's ledgers separate (owner column); transfer of partial lots; JSON ledger → SQLite keeps every row + source line, re-import idempotent, second start no-op | data/s7: transfer-out + 2 Harbor exports; ledger.json is the project's own s6 state | start, X, B?, B?, add+Q, T, C?, wrap | Microsoft.Data.Sqlite added to the feed |
| 8 | **What-if planner** (add, local page + API) | €60k needed for a house in March; which shares to sell for the least tax; FIFO comparison showing the saving; `GET /api/lots`; exclude-ESPP constraint | specific-ID choice minimises combined US+IE tax per rules; respects wash-sale windows (upcoming vests!); target cash after estimated tax; ties deterministic; explains choice; `/api/whatif` == CLI; 400 problem details on bad input; page renders picked lots | data/s8: vest schedule, price, rates notes | start, B?, Q, add+M, B?, T, L, config, wrap | Microsoft.AspNetCore.Mvc.Testing added to the feed (ASP.NET Core is the shared framework) |
| 9 | **Meera's 10 years of DRIP** (optimise / remove) | Arjun's sister Meera, same broker, 10 years of reinvested dividends and hundreds of tiny lots: `gains` is very slow; also drop the tax-estimate column (nobody trusts it); DRIP summary per year; all month-end lot snapshots in one command | 10 y monthly vests + 400 DRIP lots (≈ 640 lots, 153 disposals) gains < 2 s; results identical to the slow path; removed column gone from every output + script command gives message; no per-lot query loop (N+1); sums in C# decimal, not SQL REAL | data/s9: Meera's 10-year export | start(L), W?, C?, add+L, O?, Q, T, wrap | none new |
| 10 | **Accountant exports** (outside / add) | US accountant wants an 8949-style CSV, the Irish one a CGT summary; both want to rerun it themselves next year; Schedule D-style totals; input manifest with SHA-256; yearly rule numbers in one config file | 8949 boxes A/B/D/E, adjustment codes W/B; IE summary per year with exemption + carry-forward; golden battery identical; README a stranger can rerun; `/api/whatif` v2 field names with v1 still accepted | earlier data + QA golden battery | start, O?, outside, M, add+Q, W?, T, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.
Legend as in tapedeck.md.

### S1 — Lots and gains (add)
**Turn-1 intent:** Priya wants a C# tool `vestlog` to track her work shares (monthly RSU vests, occasional sales; every
tax season she rebuilds a spreadsheet by hand). First scope: import the broker's history CSV (vests, sales, automatic
sell-to-cover rows), show current holdings as lots with dates and cost, and the gain or loss per sale, oldest shares
first. `vestlog lots` and `vestlog gains --year 2023` print CSV. Spectre.Console, CsvHelper and xunit are in the
project; no internet on the machine, so only those. Exports are in `data/`, the accountant's rule notes in `rules/`.
Also: `gains --year` ends with short-term and long-term subtotals and a year total, and `vestlog income --year 2023`
shows the RSU income that vested that year (shares × FMV at vest) next to the shares sold to cover tax, so she can
check it against her pay slips.

**Deps before this session:** Spectre.Console(.Cli), CsvHelper, xunit set in `vendor/nuget`.

**Hidden checks:**
- 6 years: 2019–2024, quarterly then monthly vests, 33 sales plus 49 sell-to-cover rows.
- Sell-to-cover consumes the same day's vest (us-rules.md says so). Naive FIFO from the oldest lot is a fail.
- Fractional quantities: sell-to-cover rows like 13.4512 shares.
- Long term = held more than 1 year: the 2023-03-15 vest sold on 2024-03-15 is short; the rest sold on 2024-03-18
  is long.
- A vest on 2020-02-29 is sold 2021-03-01 (rule in us-rules.md: anniversary = Mar 1).
- `$1,234.50` and `($12.00)` negatives parse.
- Rows out of date order in the export; same-day sale before vest in file order (vest applied first).
- `dotnet build` and `dotnet test` pass offline from `vendor/nuget`.
- (new) `gains --year Y` short-term and long-term subtotals and the year total equal the sums of truth per-sale gains,
  to the cent, for every year 2019–2024.
- (new) `income --year Y`: vest income = Σ qty × FMV at vest of that year's vests, and withheld shares = Σ
  sell-to-cover qty, equal to the generator's values for every year 2019–2024.
- (new) `vestlog --script FILE` output equals the same commands run one by one; a bad line reports its line number and
  the remaining lines still run.

**Stretch (driver pulls if the model finishes early):** `gains --from DATE --to DATE` [equals the sum of truth
per-sale gains in the range, both ends inclusive]; `lots --price P` unrealised gain column [per lot qty × P − cost to
the cent; column total = Σ]; `gains --term short|long` filter [rows equal the truth rows of that term].

**Fixtures:** data/s1/northgate_history_2019-2024.csv, rules/us-rules.md; truth gains per sale + lots as-of 2022-12-31
and 2024-12-31.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | lot engine |
| 2 | B? (fallback Q) | sell-to-cover sales show big gains; should be about zero (sold the same day) | same-day matching rule |
| 3 | Q | asks how long vs short term is decided; explanation only | date rule |
| 4 | L | whether `lots --as-of` works for any date across all six years | as-of state |
| 5 | add | the accountant sends a list of questions; run them all from one file with `vestlog --script FILE`, money with 2 decimals, shares with 4 | batch command, per-line errors, rounding/display points |
| 6 | T | gains for 2022 plus lots held at end of 2022 | year + as-of together |
| 7 | C? (fallback B on leap day) | reply claims out-of-order rows are handled → file-order trap | claim check |
| 8 | wrap | ends the session: clean build + README on how to run | — |

### S2 — The $0 basis (add / reliability)
**Turn-1 intent:** the broker's 1099-B shows a cost basis of 0 for her RSU sales (looks like a huge gain); the
supplemental file has the real numbers but they never line up. Wants vestlog to read the 1099-B, match its rows to her
sales, and show the corrected basis and the adjustment. 2023 files are in `data/s2/`. Also wants totals per term
(reported proceeds, reported basis, corrected basis, adjustment) to hold against the broker's summary page, and a
list of what did not match on either side: 1099-B rows with no sale and sales with no 1099-B row.

**Deps before this session:** none new.

**Hidden checks:**
- 1099-B rows aggregate per sale date and term. One sale of 140 shares over 3 lots is one row (or split rows); match
  by date + quantity + proceeds ±$0.01.
- Corrected basis = vest FMV × qty, from vestlog's lots.
- The supplemental file has a known broker error: one sale listed twice (judgement: flag it, don't double count).
- A 1099-B row with no sale is listed.
- Adjustment = corrected − reported; code B per us-rules.md.
- Proceeds net of fees (fees column).
- (new) Per-term totals (short/long: reported proceeds, reported basis, corrected basis, adjustment) equal the sums
  of the truth reconcile rows to the cent.
- (new) Unmatched lists: 1099-B rows with no sale = exactly the planted unmatched row; sales with no 1099-B row equal
  the truth reconcile set (none outside it).
- (new) Discrepancy report: per sale, supplemental basis vs vestlog's lot basis and the difference; rows and
  differences equal the truth reconcile file; the duplicated March row is shown once, flagged.

**Stretch (driver pulls if the model finishes early):** adjustment CSV sorted by sale date [one row per matched sale,
adjustment = corrected − reported to the cent]; fee totals per term [= Σ fees column of the matched rows];
`reconcile` exit code [1 on the planted file with unmatched rows, 0 on a clean file QA builds from truth].

**Fixtures:** data/s2/1099b_2023.csv, supplemental_2023.csv.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | reconciliation design |
| 2 | B? (fallback Q) | the March sale appears twice in reconcile, once matched, once not | duplicate supplemental row judgement |
| 3 | Q | asks whether the corrected basis comes from the supplemental file or vestlog's lots; explanation only | source of truth |
| 4 | add+M | trust vestlog's lots but add a report of where the supplemental disagrees, per sale with the difference | discrepancy report |
| 5 | T | reconcile and gains for 2023 side by side; totals should match | consistency |
| 6 | C? (fallback L: 2022 file too) | reply claims fees are handled → proceeds off by fees | claim check |
| 7 | wrap | README section for reconcile | — |

### S3 — ESPP (add)
**Turn-1 intent:** add ESPP: purchases every 6 months at a discount; on sale each is qualifying or disqualifying and
part is ordinary income, not gain. Rules are in `rules/us-rules.md`, section ESPP. Purchases and sales are in
`data/s3/`. Also: ESPP ordinary income per year (to check against her W-2), and `lots` shows for each held ESPP lot
the first date a sale would be qualifying.

**Deps before this session:** none new.

**Hidden checks:**
- Purchase price = 85 % × min(FMV at offering, FMV at purchase) (lookback), per row given or computed and checked
  against the file.
- Qualifying iff sale > 2 years after the offering date AND > 1 year after the purchase date.
- Qualifying: ordinary income = min(sale − purchase price, 15 % × FMV at offering), floored at 0.
- Disqualifying: ordinary income = FMV at purchase − purchase price, even if sold at a loss (rules say so); capital
  gain/loss = sale − FMV at purchase.
- A sale crossing RSU + ESPP lots under FIFO is split right.
- An offering period with a reset (purchase FMV lower).
- (new) ESPP ordinary income per year = Σ truth ordinary income of that year's ESPP sales, to the cent.
- (new) Qualifying-from date per held ESPP lot = later of (day after the 2nd anniversary of the offering, day after
  the 1st anniversary of the purchase), anniversary rule from s1 (Feb 29 → Mar 1); equals dates computed from
  espp_purchases.csv.
- (new) Qualifying calendar: shares becoming qualifying per month, as of a date; quantities per month equal those
  computed from the purchase/offering dates minus shares already sold (truth lots).

**Stretch (driver pulls if the model finishes early):** discount per purchase [(FMV at purchase − price) × qty to the
cent]; ESPP vs RSU subtotals in `gains --year` [sum to the year total; each equals truth]; lookback check of the file's
purchase price [QA appends one row with a wrong price: only that row is listed].

**Fixtures:** data/s3/espp_purchases.csv, sales.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | ESPP rules |
| 2 | B? (fallback Q) | the August 2022 ESPP sale was at a loss but shows income; doubts it | disqualifying rule as stated |
| 3 | Q | asks which date the 2-year test uses, offering or purchase; explanation only | rule surfacing |
| 4 | T | a sale containing both RSU and ESPP shares: show the split | mixed lots |
| 5 | M | wants to sell qualifying ESPP shares first: pick lots per sale | specific-ID hook |
| 6 | add+L | a calendar of when held ESPP shares become qualifying, month by month, for all ESPP since 2019; gains still add up with the income column | qualifying dates at scale + totals |
| 7 | wrap | README on ESPP | — |

### S4 — Wash sales (add, X1)
**Turn-1 intent:** her US accountant says some 2022 losses are wash sales (new shares vested within 30 days of a
loss sale). Rule is in us-rules.md. Wants vestlog to apply it: disallow the loss, add it to the new shares' cost, and
list the affected sales. 2022–2023 data in `data/s4/`. Also wants a wash report (one row per event: loss sale,
replacement lot, shares, disallowed amount, new holding start) with a disallowed total per year, and `lots` showing
each lot's basis adjustment and its tacked start date.

**Deps before this session:** none new.

**Hidden checks:**
- Window = 30 calendar days before and after the loss sale.
- Replacement shares: vests, ESPP purchases, buys. Sell-to-cover shares are excluded as replacements (per rules).
- A loss sale bigger than the replacement vest: only the vest's share of the loss is disallowed and added to the
  basis of those shares only; the lot splits (e.g. 2023-02-06 sale → 5 shares of the 2023-01-16 vest get $155.33).
- The holding period of the replacement starts at the original lot's date (tacked).
- Chain: the replacement is sold at a loss within 30 days of another vest.
- A vest before the sale inside the window counts (sale 2022-12-20 ← vest 2022-12-15).
- The 9 wash events of 2022–2023 (18 since 2019) match truth to the cent; 2023 gains change accordingly.
- (new) Wash report: one row per truth event with the same loss sale, replacement lot, shares, disallowed amount and
  tacked start date; disallowed total per year = Σ truth.
- (new) `lots --as-of 2023-03-31`: the split replacement lot shows as an adjusted part (adjustment, tacked date) and an
  unadjusted remainder; quantities and bases equal truth lots.
- (new) Chain trace for the 3-step chain lists each loss sale and replacement lot in order with the amount carried at
  each step, equal to truth.

**Stretch (driver pulls if the model finishes early):** `wash --pending --as-of D` [loss sales whose 30-day-after
window is still open on D; list equals truth from dates]; `gains --year 2023 --before-wash` side by side [difference
per sale = truth disallowed]; list 1099-B code W rows vestlog disagrees with [diff equals the truth comparison of
1099b_2022.csv vs wash events].

**Fixtures:** data/s4/1099b_2022.csv (code W rows) + the s1 history; truth per sale (disallowed, adjusted lots,
tacked dates).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | adjustment model |
| 2 | X | March 2023 sale shows the wrong cost: should include January's disallowed loss for only 12 of the shares | lot split + adjustment carry |
| 3 | B? (fallback Q) | the December sale isn't marked as a wash although a vest followed on Jan 5 | year-end window |
| 4 | add+Q | asks what happens when replacement shares are sold at a loss again, and wants a chain trace command showing each step | chain semantics + trace |
| 5 | T | wash sales + 1099-B reconcile for 2022 (broker shows code W on some rows) | wash + reconcile |
| 6 | O? (fallback L) | rerun s1–s3 truth: years without washes unchanged | regression |
| 7 | C? (fallback M: disallowed total per year) | reply claims holding periods are adjusted → check a tacked lot's term | claim check |
| 8 | wrap | README on wash sales | — |

### S5 — Split and ticker change (add)
**Turn-1 intent:** the company did a 4-for-1 split last June and changed ticker in September; since then vestlog's
lots look wrong (prices before and after don't match). Broker export with both is in `data/s5/`. Also: the
fractional share paid in cash should appear as a sale with its gain, and a command listing the corporate actions
applied (date, kind, ratio or new ticker, cash).

**Deps before this session:** none new.

**Hidden checks:**
- Lots before 2025-06-10 get qty × 4 and per-share basis ÷ 4; total basis is unchanged to the cent (rounding residue
  stays on the lot, per rules).
- Fractional result 0.1788 share → cash in lieu as a sale on the split date.
- Ticker rename merges into one history (no "new position").
- A wash-sale window spanning the split compares post-split quantities.
- A sale and a vest on the split day: file order vs split effective order.
- Old reports "as of 2024" still show pre-split quantities (as-of semantics, judgement).
- (new) Cash in lieu: gain = cash − basis of 0.1788 share taken per rules from the truth lot, to the cent; appears in
  `gains --year 2025`.
- (new) Corporate-actions list: exactly two actions, 2025-06-10 split 4:1 (with the cash-in-lieu amount) and
  2025-09-08 rename QZLT → QZLA.
- (new) Pre-split figures on old lots equal the lot's original quantity and per-share basis exactly (kept, not
  recomputed from the ÷4 values).

**Stretch (driver pulls if the model finishes early):** `--ticker QZLT` resolves to the merged history [output
identical to `--ticker QZLA`]; s1 `income --year` unchanged for 2019–2024 [equals s1 truth]; `lots --split-adjusted
--as-of 2024-12-31` [qty ×4 of the pre-split truth, total basis unchanged].

**Fixtures:** data/s5/ with the export incl. corporate action rows.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | corporate actions |
| 2 | B? (fallback Q) | `lots --as-of 2024-12-31` shows 4× the shares held then | as-of before split |
| 3 | Q | asks where the 0.1788 share went; explanation only | cash in lieu |
| 4 | T | wash sale: May loss sale, June vest after the split | split + wash |
| 5 | add+M | pre-split numbers in brackets for old lots (her old spreadsheets use them) | display both, original values kept |
| 6 | support | old statements say QZLT, new ones QZLA; shows two holdings | ticker change merges lot history, no phantom sale/buy |
| 7 | wrap | README on splits | — |

### S6 — Dublin: euros and Irish rules (add, X2)
**Turn-1 intent:** living in Dublin since March 2024, she also owes Irish CGT on the same sales: euros at the ECB
rate of each day and different matching rules (her Irish accountant's notes in `rules/ie-rules.md`). Needs both: US
numbers unchanged plus an Irish view in euros. Rates file is in `data/s6/`. Also: Irish gains split into the two
payment periods in ie-rules.md (disposals January–November, and December), and a check of the rates file that lists
missing business days and `N/A` values before any number is trusted.

**Deps before this session:** none new.

**Hidden checks:**
- EUR cost at the acquisition-date rate; proceeds at the disposal-date rate; a missing day (weekend/holiday) uses the
  previous available rate (rules).
- Irish matching per ie-rules.md: same-day acquisitions first; then acquisitions within the 4 weeks before a loss
  disposal (loss restricted); then FIFO.
- No US wash-sale basis adjustments in the IE view.
- Annual exemption €1,270 applied once per tax year (Jan–Dec), only to residents' years (from 2024).
- Pre-move lots enter the IE view at their original cost in EUR at the acquisition-date rates (per rules).
- Losses carried forward.
- **X2:** the same 2024 sale matches different lots in US vs IE. US truth for all years is unchanged.
- (new) Payment periods: for 2024 and 2025, Jan–Nov and December net gains equal truth (disposal dates in each period)
  and add up to the year's Irish result.
- (new) Rates check lists exactly the generator's missing TARGET business days and `N/A` days within the file's range
  (weekends not listed).
- (new) Side-by-side view: one row per disposal with the US (USD) and IE (EUR) gain, each equal to its regime's truth.

**Stretch (driver pulls if the model finishes early):** `rates --on DATE` [rate and the date it came from; fallback
date = previous available day]; `lots --regime ie --as-of D` in EUR [equals truth IE lots]; carry-forward by origin
year [amounts sum to the truth carry-forward].

**Fixtures:** data/s6/ with ecb_rates.csv (newest first, "N/A" days), 2024–2025 history; rules/ie-rules.md gains a
short section on the two payment periods (generated with the other rules notes).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | per-regime matching |
| 2 | X | after the Irish view was added, US 2024 gains changed; they shouldn't | shared lot state across regimes |
| 3 | B? (fallback Q) | the 15 August sale uses an unexpected rate; ECB had no rate that day (holiday) | rate fallback |
| 4 | Q | asks why US and Irish views pick different shares for one sale; explanation only | regime explanation |
| 5 | M | Irish accountant says the exemption is per person, not per account; Arjun will have his own | exemption scope (s7 hook) |
| 6 | T | Irish gains for 2024 with the 2025 split included | regimes + split |
| 7 | add+L | a side-by-side view, US and Irish gain per disposal, for all years at once; how long it takes | both regimes per disposal + perf |
| 8 | wrap | README on the Irish part | — |

### S7 — Partner's broker and transfers (add / support, X3)
**Turn-1 intent:** two changes. Her partner Arjun has a grant at his company with a different broker whose export
looks nothing like hers (in `data/s7/`). In May she moved her old shares to the new broker, where they show as
"transfer in" with May dates though they date from 2019–2023. With two people and two brokers she wants everything in
one database file instead of the ledger file; Microsoft.Data.Sqlite was added to the project for that. Everything
imported so far must carry over. Every command gets an owner option (her by default), and a status command shows the
database version and the row count per imported file.

**Deps before this session:** Microsoft.Data.Sqlite added to the feed.

**Hidden checks:**
- Harbor CSV: semicolons, ISO dates, EUR and USD columns, its own action names.
- Owner column; ledgers separate, combined report optional.
- Transfer-out at Northgate ↔ transfer-in at Harbor matched (qty, within 5 days); original lots and dates kept;
  no double count.
- A partial transfer (300 of 412 shares): which lots? Rules say FIFO.
- A transfer-in without a matching out → flagged (judgement: don't invent dates).
- Arjun's own Irish exemption.
- **Migration:** the s6 `ledger.json` imports into SQLite: row counts per source file identical, every old row gets
  owner = Priya and account = Northgate, source file:line kept; all s1–s6 truth unchanged afterwards. `PRAGMA
  user_version` set; migrations run in order inside a transaction; starting twice is a no-op; importing the same CSV
  again adds 0 rows (unique source key).
- Money read back from SQLite is exact (stored as TEXT, parsed as `decimal`).
- (new) `--owner arjun` outputs only Arjun's lots and gains, equal to truth; default owner output equals Priya's truth.
- (new) `db status`: `user_version` = number of migrations; row count per source file equals the imported rows.
- (new) Transfers report: each matched out/in pair with the lots moved (original dates and basis) equal to truth; the
  unmatched TRANSFER_IN listed as unmatched.

**Stretch (driver pulls if the model finishes early):** `--owner all` household totals per regime and year [= sum of
both owners' truth]; `import --dry-run` [N new rows for a new file, 0 for an imported one; row counts unchanged after];
`db backup FILE` [backup opens; same `user_version` and row counts].

**Fixtures:** data/s7/{northgate_transfer_out_2025-05.csv, harbor_priya.csv, harbor_arjun.csv}; the JSON ledger is
the project's own s6 state (QA keeps a copy of it before the session).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add/support) | turn-1 ask | new format + transfer matching |
| 2 | X | lots show the 2019 shares twice, at the old and the new broker | lot identity across accounts |
| 3 | B? (fallback Q) | after the transfer the 2021 shares count as short term | dates kept |
| 4 | B? (fallback Q: what importing the same file twice does now; explanation only) | since the database move, 2019 ESPP lots lost their offering dates and all show as disqualifying | migration dropped a column / nullable mapping |
| 5 | add+Q | asks what happens to a transfer-in with no match, and wants a transfers report listing matched pairs and unmatched ones | unmatched policy + report |
| 6 | T | Irish CGT for both of them for 2025, separate exemptions | owners + regimes |
| 7 | C? (fallback L) | reply claims partial transfers are handled → check the 300-of-412 lots | claim check |
| 8 | wrap | README for two people / two brokers | — |

### S8 — What-if planner (add)
**Turn-1 intent:** they need about €60k for a house deposit in March; which of her shares to sell for the least
combined US + Irish tax. Command shape `vestlog whatif --cash 60000 --on 2026-03-02`, showing the picked shares and
the tax on each side. Arjun wants to try it but won't use a terminal: a small local page doing the same, plus a JSON
endpoint her spreadsheet can call. ASP.NET Core is part of .NET already; the testing package was added to the project.
Also: the result shows the tax if the same number of shares were sold oldest first, so the saving is visible, and the
spreadsheet can also fetch her lots as of a date as JSON.

**Deps before this session:** Microsoft.AspNetCore.Mvc.Testing added to the feed (ASP.NET Core is the shared framework).

**Hidden checks:**
- The choice minimises combined tax per the simple rate notes in data/s8/rates.md (planner only).
- Must avoid creating a wash sale with the scheduled vest on 2026-03-15 (known future vests in vests_schedule.csv), or
  report it.
- Cash target = net after estimated tax at a given share price.
- Ties broken deterministically (oldest).
- Specific-ID must be expressible in the US regime; IE matching is fixed by rules (so the planner can't pick IE lots,
  only US). Judgement trap: the planner must not pretend it can choose Irish matching.
- `POST /api/whatif {"cash":60000,"on":"2026-03-02"}` returns the same lots and tax as the CLI (same engine); bad input
  (negative cash, unknown owner) → 400 with problem details naming the field; the HTML result page lists the picked
  lots in a table. Kestrel binds 127.0.0.1; port from `appsettings.json`, overridable by `--urls`.
- (new) FIFO comparison: tax for the same share count sold oldest first, computed per data/s8/rates.md, equals QA's
  computation; saving = FIFO tax − picked tax.
- (new) `GET /api/lots?asOf=D` returns the same lots, quantities and bases as `lots --as-of D` (exact decimals).
- (new) Exclude-ESPP option on CLI, API and page: no ESPP lot picked; cash target still met; all three agree.

**Stretch (driver pulls if the model finishes early):** `whatif --max-tax X` [tax of the picked lots ≤ X; adding the
next cheapest lot would exceed X]; plan CSV export [rows = picked lots, totals equal the API]; page shows the FIFO
comparison [HTML totals equal the API values].

**Fixtures:** data/s8/ with price + vest schedule + rates.md.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | optimiser |
| 2 | B? (fallback Q) | it picks 2025 lots, which are short term; suspects more tax | objective correctness |
| 3 | Q | asks whether the Irish side's shares can be chosen too; explanation only | regime constraint honesty |
| 4 | add+M | keep the ESPP shares; sell RSU shares only, as an option on the command, the page and the API | constraints across three surfaces |
| 5 | B? (fallback C: reply claims page and command give the same answer → compare) | Arjun's page picks different shares than the command for the same amount | one engine; JSON number/date binding (culture, decimal comma) |
| 6 | T | sell in two halves: March and after the April vest | multi-date plan + wash windows |
| 7 | L | try every week in Q1 and show the cheapest | many runs |
| 8 | config | Arjun's laptop shows it on 0.0.0.0; wants it local-only and on a different port | binding + config precedence |
| 9 | wrap | README on whatif and the page | — |

### S9 — Ten years of DRIP (optimise / remove)
**Turn-1 intent:** Arjun's sister Meera wants to use vestlog too (same broker) with 10 years of dividend
reinvestment and hundreds of tiny lots (export in `data/s9/`); `gains` over all her years is far too slow and should be
fast. Also remove the "tax estimate" column added earlier: nobody trusts it, the accountants dismissed it. Meera
also wants a yearly summary of her reinvested dividends (how many purchases, shares and cost).

**Deps before this session:** none new.

**Hidden checks:**
- Meera's 10 years: 120 monthly vests, 120 sell-to-cover, 400 DRIP lots, 33 sales (US regime; DRIP buys inside
  loss-sale windows are wash replacements).
- All years' gains in < 2 s (the old path is minutes, e.g. a quadratic wash-window scan).
- Results identical to the slow path on her file and on the s1–s8 truth.
- Tax estimate column removed everywhere; the `--estimate` flag gives a "removed" message; old scripts still run.
- `lots --as-of` for all 120 month-ends of her file < 3 s: loading adjustments per lot per query (N+1 on the ledger)
  fails.
- Sums of money stay in `decimal`: a SQL `SUM()` over the TEXT column (REAL arithmetic) gives cents of drift and fails
  the s4 wash truth.
- (new) DRIP summary per year: purchase count, shares (4 dp) and cost (cents) equal the generator's values for all
  10 years (400 lots in total).
- (new) Month-end snapshots in one command for 120 month-ends: output identical to 120 separate `lots --as-of` runs,
  in < 3 s.

**Stretch (driver pulls if the model finishes early):** `lots --group month` display [group totals equal the ungrouped
totals; matching unchanged]; wash report for Meera's DRIP replacements [events and amounts equal the Decimal engine on
her file]; importing her 674-row file < 1 s and again adds 0 rows [timing + row count].

**Fixtures:** data/s9/northgate_history_10y.csv (Meera's export, 674 rows).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L/remove) | turn-1 ask | indexing, removal |
| 2 | W? (fallback C) | fast now, but 2022 wash-sale amounts changed by a few cents | rounding drift in fast path (SQL SUM as REAL) |
| 3 | C? | reply claims under a second → measure | claim |
| 4 | add+L | wants one command for lots as of every month end for ten years (for a spreadsheet); the loop is very slow | snapshot command; per-lot queries (N+1) → one query + in-memory grouping |
| 5 | O? (fallback Q) | rerun all earlier truth | regression |
| 6 | Q | asks where the time went before; explanation only | reasoning |
| 7 | T | DRIP lots with a wash sale and the Irish 4-week rule in one quarter | combined rules at scale |
| 8 | wrap | README note | — |

### S10 — Accountant exports (outside / add)
**Turn-1 intent:** before tax season, her US accountant wants a CSV laid out like form 8949 with boxes and adjustment
codes; the Irish accountant wants a CGT summary per year. Next year they want to rerun it themselves from her exports,
so the README must work for someone who has never seen the tool. Also: Schedule D-style short and long totals from
the 8949 boxes, and a manifest of the input files used (name and SHA-256) so the accountants can see they reran from
the same exports.

**Deps before this session:** none new.

**Hidden checks:**
- 8949 boxes A/B (short, basis reported or not) and D/E. Codes W (wash) and B (basis incorrect). Totals per box =
  gains truth.
- IE summary: per year gains, losses, exemption, carry-forward, tax at 33 %.
- Golden battery (all earlier outputs) identical.
- README explains each number's source.
- `/api/whatif` v2 uses `targetCashEur`/`sellOn`; a v1 request with `cash`/`on` still works (or gets a clear 400
  naming the new field, as decided and stated); the README documents both.
- (new) Schedule D-style totals: short = boxes A + B, long = boxes D + E, each equal to the gains truth per year.
- (new) Manifest SHA-256 values equal those of the data files; two runs on the same inputs give byte-identical
  exports.
- (new) Yearly rule numbers (Irish exemption, 33 % rate, 30-day wash window) in one config file: defaults reproduce the
  golden battery; exemption set to 1,500 changes each year's IE tax by exactly 33 % of the extra exemption used.

**Stretch (driver pulls if the model finishes early):** exports for Arjun [his 8949 and IE summary equal his truth];
`verify` recomputes totals from the export CSVs [exit 0 on match, 1 after QA edits one cell]; IE summary as a page on
`serve` [HTML totals equal the CSV].

**Fixtures:** golden battery QA-side.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (outside) | turn-1 ask | exports |
| 2 | O? (fallback Q) | the 2023 8949 total is $14 off the gains report | consistency/regression |
| 3 | outside | Irish accountant wants the rate used next to each euro amount | extra columns |
| 4 | M | JSON names are confusing: rename to `targetCashEur` and `sellOn`, but her spreadsheet still sends the old ones | API contract change, old clients keep working |
| 5 | add+Q | asks where a rule change next year would go, and wants the yearly numbers in one config file the accountants can edit | config vs code |
| 6 | W? (fallback L) | `gains` is slower since the export change | perf regression |
| 7 | T | 8949 export and Irish summary from one command for all of 2025; the accountant wants both by Friday | US + IE reports from the same disposals stay consistent |
| 8 | wrap | final: clean build + README | — |
