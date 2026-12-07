# recon — offline bank reconciler and money overview (C# / .NET 8, BCL only, offline)

**Domain:** personal finance / freelancer · **Depth:** 4/5 · **Toolchain:** C# / .NET 8, BCL only

**Persona:** a freelance developer in Berlin, paid partly in USD by a US client.
Accounts: Revolut EUR + GBP, Sparkasse (German giro, EUR), Chase checking (USD), Amex card (EUR). Every month ends in a
spreadsheet working out why the numbers don't add up. Uses Linux and Windows, writes casually, gives real-looking
samples, reports symptoms with numbers, doesn't diagnose code. Has a Steuerberater and a partner.

**Why not an existing tool:** beancount/hledger importers and GnuCash need per-bank plugin code, Python or a
GUI; nothing small and offline does dedupe + transfer matching + reconciliation across messy formats.

## Product thinking

**Vision.** One offline CLI that imports every bank's export, removes overlap, finds his own transfers (including
cross-currency with fees and lag), reconciles against statements, shows spending by category in EUR, and at year end
hands the Steuerberater exactly what she needs.

**Who uses it and why.** The freelancer monthly; his Steuerberater receives the yearly/quarterly export; his partner
(s8) imports her DKB account for shared costs.

**Core domain model (by milestone 5).**
- `Transaction`: account, booking/value date, amount + currency, text (raw and enriched), state (pending/booked/
  reverted), source file:line, an identity used for dedupe, remove/restore (s4) and hand categories (s5).
- `Transfer`: a matched pair (possibly cross-currency, with fee and FX difference split, s3).
- `RateTable`: user/ECB/German rates, nearest-previous-day lookup (s2).
- `Statement`: closing balance per account per date; `Reconcile` result with likely causes (s4).
- `CategoryRules`: text → category with longest match, whole words, folding (ü=ue), plausibility, hand overrides
  (s5); refunds net per category.

**What makes it grow over months.** Forgotten subscriptions; budgets; a partner's bank and new accounts; a 5-year
export; tax season with business shares and official monthly rates.

**Hard technical cores.** Messy CSV dialects and encodings; stable identity of a row across overlapping exports and
changing texts; one-to-one transfer matching with lag and FX; decimal money everywhere; reconciliation with pending
items; category rules with precedence; recurrence detection (period inference, amount drift, gaps vs stops);
transactional imports and undo; split transactions; tax-year rules.

**Done at month 10.** `recon` handles 6+ banks plus a mapping file for unknown ones, reconciles, categorises (with
splits), tracks subscriptions and budgets, survives 100k rows and crashes with undo, and produces a Steuerberater
export with income by client at official monthly rates and business shares.

**Prompt guards.**
- Files for a session are placed in the data folder before the chat (base*.sh staging scripts); prompts name them.
- Q turns end with "just explain, don't change anything yet".

**Product over months:** banks → currencies → cross-currency transfers → reconcile → categories → recurring payments →
budgets and month comparison → new banks, partner and Sparkasse's new export (clash) → hardening: 5-year export, undo,
crash safety → Steuerberater export with business splits and monthly rates (two clashes).

**Planted clashes (X):**
- **X0 (s1 → s5):** spending counts outflows only vs categories that must net refunds.
- **X1 (s5 → s10): one category per transaction vs business splits.** s5's model gives each transaction exactly one
  category (rule or hand `put`). In s10 the laptop (Amex 1,899.00) is 60 % business, the phone bill 50 %, the
  Revolut GBP software subscription 100 % business but its refund only partly. Categories, budgets (s7), recurring
  (s6) and the tax export must all respect splits, and the s5 refund netting must split proportionally.
- **X2 (s2 → s10): daily nearest-previous rate vs official monthly rates.** s2 converts every amount at the
  nearest-previous daily rate, and all EUR views use it. In s10 the Steuerberater wants USD income converted at the
  official monthly rate for the month of receipt (a monthly table the persona puts in the folder), while his own
  overview stays on daily rates. Two rate policies must coexist, per report, with the difference explainable; a single
  global "EUR amount" per transaction breaks.
- **X3 (s1 → s8): row identity vs a bank's format switch.** Identity for dedupe, `remove/restore` (s4) and hand
  categories (s5) is derived from the row's fields as exported (date, amount, text, occurrence). In s8 Sparkasse's
  online banking switches him from the CSV-MT940 export to CSV-CAMT: same transactions, different columns, longer
  texts, value dates; three months overlap with already-imported MT940 data. Naive identity double-imports them, and
  the s4 removal and s5 hand categories don't follow. The identity has to become cross-format (with a judgement rule
  for identical coffees on one day).

**Fixtures:** `fixtures/gen_sN.py`, truth.json per session, base*.sh staging scripts, reg*.sh regression
batteries with baseline.txt per session. All money in Python Decimal.

**Test surface (by milestone 5):** `recon import`, `list`, `balance [--on DATE]`, `transfers`, `spending [--categories
--uncategorized --category X]`, `spending put|auto`, `reconcile [--details]`, `pending`, `remove|restore`, all with
`--data DIR` and `--csv`. New per session below.

## Roadmap

| # | Session / milestone | Hidden checks (truth) | Follow-up pool / planned turn mix |
|---|---|---|---|
| 1 | **Banks and overlaps** (add): Revolut+Chase, Sparkasse+Amex, overlaps/pending, statement balance, transfers v1 | gen.py, gen_m2.py, gen_m3.py | — |
| 2 | **Currencies** (add): user rates CSV, Revolut GBP + Chase USD shown in EUR, nearest-previous-day rate, totals in EUR | gen_s2.py → fixtures/s2 (truth.json): direction (÷rate), weekend/missing-day → earlier rate (Fri 13 vs Mon 16 jump), Sun 11-01 uses Oct 30 rate, balance 58.47 GBP→66.67 / 12658.49 USD→10808.14, Nov spend all accounts 2094.85 (±0.01), missing currency / before-first-rate → clear error, no double artefacts | (a) ECB wide file eurofxref-hist.csv drop-in (trailing comma, N/A, newest first) — "my accountant uses ECB rates"; (b) original amount next to EUR in list; (c) December files + full-year rates (Fri 12-25 holiday → 12-24 rate); (d) accountant's German rates file (Datum;Währung;Kurs, cp1252, decimal comma); (e) why-question about a converted number; (f) balance in EUR as of a chosen date / month end; (g) what if a rate is missing (if not already handled) |
| 3 | **Cross-currency transfers** (add): EUR→GBP "To GBP"/"Exchanged to GBP" on Revolut, USD wire Chase→Sparkasse with fee and 2–4 day lag, matched as transfers; fees shown + counted, FX difference not spending | gen_s3.py → fixtures/s3 (truth.json): X1 EXCHANGE Sat 05.12 -300 EUR fee 3 ↔ +261.34 GBP (both legs "Exchanged to GBP"); X2 TRANSFER "To GBP" ↔ "From EUR" 101 s apart; X3 GBP→EUR; W1 -2000 USD 08.12 ↔ +1701.44 Sparkasse 10.12 (net of 15 USD + spread); W2 -1000 USD 31.12 ↔ +840.51 04.01.27 (month/year end); s9 Nov -300 ↔ TOPUP 01.12; traps: Müller +1715 09.12 (closer than W1 arrival), Jonas -120 EUR ↔ Sophie +103.07 GBP, Hoxton card -130.61 = X2 GBP leg; Dec spending 1604.75, Jan 960.00; pending variant (W2 not arrived) | (a) why-question: W1 2000 USD → 1701.44, "where did 22 euros go" (FX vs fees); (b) wire not arrived yet at month end (pending file) — not spending; (c) list transfers in date order / per month; (d) "what did moving money cost me in December" total fees (+ FX loss as separate line); (e) October files: m1 Oct "To GBP" pair + Chase wire 1500 to Revolut that never shows; (f) wrong auto pair fixed by hand for cross-currency; (g) ECB-rate comparison column |
| 4 | **Reconcile** (add): `recon reconcile` per account per statement date (Sparkasse month end, Amex 21st) + Revolut/Chase by their balance column; off-by amount + likely cause (missing days, double import, pending) | gen_s4.py → fixtures/s4 (truth.json), base4.sh stages base/feb/mar/fill: Sparkasse 31.01 off 12.40 = Cafe Einstein 15.01 in two overlapping exports with enriched text (decoys: 2× Kiezkaffee 3.20 same export = real, lone BVG 12.40, DB 39.90 overlap = 1 row); Zalando -59.90 vorgemerkt 31.01; Amex 21.01 agrees (edge rows 22.12/21.01); Revolut PENDING Adlon -180 → books 02.02 at -164.50; Chase rows 01/15+01/17 missing (-109.50 USD chain jump 01/11→01/22); Feb/Mar: Sparkasse nothing 24.02–03.03 (28.02 off +1016.90, 31.03 off -950); Amex 21.02 typed 1.287,40 (true 1278.40, ±9 neighbours, Sparkasse paid 1278.40); fill files make all agree | "it says off by 12.40, which rows?"; drop the double Einstein row; "the two coffees are real"; Feb files (Adlon 164.50, Amex 21.02 typo); Mar files (missing week across month end); why ±9 on Amex; found the missing exports → all green; Amex 21st if anything month-based; one-line summary/exit code; wrap-up |
| 5 | **Categories** (add): user rules file (text -> category), per-month by category in EUR, uncategorised list, CSV | gen_s5.py -> fixtures/s5 (truth.json), base5.sh (base4 fill + April files sparkasse/revolut/amex/chase, rates-s5, statements 30.04 9.036,21 / amex 21.04 186,96), s5/reg5.sh regressions vs s5/baseline.txt. Traps: precedence (uber above "uber eats"), "dm" substring hits ADMIRALSPALAST, "müller" hits Müller Design income +2380 (negative drugstore), MÜLLER upper-case umlaut, kontoführung cp1252, MUELLER (ue) on amex, Café accent; refunds: Zalando -119.80/+59.90 (April clothes 59.90), Amex Amazon credit 29.99 April (easily mistaken for an unmatched transfer), Uniqlo GBP Nov; categories vs spending clash (spending counts outflows only); Chase USD at day rate (46.68/15.75/10.33); April intended by category in truth | mix: B from tests; L "pulled april too"; Q "why is shopping -29.99 in april"/"why dont categories add up to spending" (X: refunds vs outflow-only spending); scope add: set one transaction by hand (persist across reimport/remove); M: merge/rename categories or months as columns; support: rules file edited in Windows notepad; T: removed dup + categories; outside feedback: accountant/partner wants yearly per category; refactor if a file got huge; wrap-up |
| 6 | **Recurring payments** (add) | fixtures/s6 + base6.sh + s6/reg6.sh + baseline: rent (Hausverwaltung, text changes monthly), Techniker 380, Kontoführungsentgelt (MM/YYYY in text), amex SPOTIFY, HUK 68.40 yearly, STRATO 24.00 yearly; price changes rent 950→985 (06-2027), Spotify 10.99→11.99 (05-2027), Kontoführung 6.95→7.95; stopped SPOTIFY USA (chase, last 2027-04-12), Urban Sports (last 2026-09-01); Chase Feb/Mar gap = no data, not "missed"; not recurring: REWE/Lidl/dm, Yorck Kino 24.00 ×3, Uber Eats, transfers, income; monthly cost incl. yearly/12 (7.70); Netflix 13.99 (2 charges) minor | start, B?, Q, M, T, L, support, wrap (plan below) |
| 7 | **Budgets and month comparison** (add) | budgets per category per month in EUR; yearly items smoothed (HUK 68.40 → 5.70/mo) vs charged when paid (judgement, persona decides); refunds net (X0) in budget use; partial current month pro-rata or not (stated); GBP/USD spend converted at s2 daily rate; over-budget list = truth; 3 months side by side | start, B?, Q, M, T, L, C?, wrap |
| 8 | **New banks, partner, Sparkasse's new export** (support, **X3**) | N26 (Payee/Payment reference, foreign currency columns), Wise (TransferWise ID, fee column, multi-currency), ING (semicolon, preamble), partner's DKB via a column-mapping file with errors at file:line; **Sparkasse CSV-CAMT overlapping 3 months of CSV-MT940** → 0 duplicates, s4 removal stays removed, s5 hand categories follow; two identical coffees same day stay two | start, X, B?, Q, M, support, T, O?, wrap |
| 9 | **5 years, undo, crash safety** (optimise/reliability) | 100k-row 5-year Sparkasse export import < 10 s, spending < 2 s; `undo` last import restores state byte-identically (incl. hand categories on undone rows); kill -9 at 30 points during import → store valid (old or new); second instance on the same folder refused with a message; row errors file:line, rest imported; CRLF/BOM | start(L), W?, reliability, B?, Q, C?, M, wrap |
| 10 | **For the Steuerberater** (add, **X1**, **X2**) | income by client (US client via Chase wires, EUR at official monthly rate of receipt month from bmf-rates file; German clients EUR); business expenses with splits (laptop 60 %, phone 50 %, GBP software 100 % with partial refund); per quarter + year CSV; her columns; own overview still daily rates; difference explained; totals = truth | start, X1, X2, B?, Q, M, T, outside, wrap |

## Design notes
- Deterministic checks (parsing, rates, sums) tend to be met first time; real bugs come from judgement (a wire that
  hasn't arrived yet, netting across statements, income mistaken for a refund). The later plans lean on judgement traps
  and cross-feature interactions (T turns), not on more parsers.

## Session plans

Turn-type legend: B bug · L limit · Q design question · M change of mind · O old thing broke · T two
features together · C claim wrong · W fix made worse · X clash. `B?`, `C?`, `O?`, `W?` are expected traps that must
really happen; fallbacks in brackets. Sessions run 7–10 turns. Plans below cover s6–s10.

### S6 — Recurring payments (add)
**Turn-1 ask:** "categories are great, already found out i spend way too much on eating out lol / next thing:
i have a feeling im paying for stuff i forgot about. can recon find what i pay regularly, monthly or once a year, like
spotify, the insurance, the rent? i want to see what all of it costs me per month, and get told when something got more
expensive or when something stopped. csv too pls. i also dug up an old sparkasse export from early last year, so theres
more history in there now. …"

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

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | period inference, grouping by payee/text |
| 2 | B? (fallback Q) | "netflix isnt in the list, its 13.99 every month on the amex" (if missed) / "the kino thing isnt a subscription lol" | 2-charge threshold / decoy |
| 3 | Q | "how does it decide something is monthly vs just me going to the same place a lot? just explain, dont change anything yet" | rule transparency |
| 4 | B? (fallback M) | "it says spotify usa stopped in feb but i just have no chase files for feb/march" | gap vs stop |
| 5 | M | "the yearly stuff should show what it costs per month, like the insurance /12, not only when it comes" | per-month cost of yearly items |
| 6 | T | "which of the regular ones went up this year and by how much in euro per month" (GBP/USD ones converted) | recurring + currencies |
| 7 | L | "pulled the june files too" (jun stage) | new data, price changes rent/Kontoführung |
| 8 | support/ergonomics | "can i tell it 'rent is rent, dont warn me about it going up'" | ignore list persistence |
| 9 | wrap | "ok good for today, clean build and the readme covers this" | — |

### S7 — Budgets and month comparison (add)
**Turn-1 ask (sketch):** "now that i see where it goes i want to set myself a budget per category per month, like eating
out 250, and see each month whats over. and last 3 months side by side so i can see if im getting better. july files are
in the folder. the insurance and stuff that comes once a year shouldnt blow the budget the month it hits."

**Hidden checks:**
- Budgets file (persona's, in folder); per category per month used vs budget = truth (July + 2 earlier months).
- Yearly items: HUK 68.40 smoothed 5.70/month if the persona chooses "smooth" (T1 asks it), charged when paid otherwise;
  both modes exact.
- Refunds net (X0): Zalando return in July reduces clothes.
- GBP/USD amounts at the s2 daily rate.
- Current (partial) month: no pro-rata unless asked; "on track" shown only with stated rule.
- Hand categories (s5 `put`) respected.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | budgets model |
| 2 | B? (fallback Q) | "july clothes says 140 over but i sent half of it back" | refund netting in budgets |
| 3 | Q | "how do you spread the yearly insurance, and what if it changes price? just explain" | smoothing rule |
| 4 | M | "only warn me when its more than 10 % over, small stuff i dont care" | threshold |
| 5 | T | "recurring stuff as its own budget line, the rest per category" | s6 + s7 |
| 6 | L | "all of last year side by side, 12 columns" | wide output |
| 7 | C? (fallback M "budget in GBP for the london trip") | claim "uses the same rates as spending" → check one GBP row | claim |
| 8 | wrap | "readme bit on budgets" | — |

### S8 — New banks, partner, Sparkasse's new export (support, X3)
**Turn-1 ask (sketch):** "few new things at once sorry. my partner moved in and wants her dkb account in there for the
shared stuff, and i opened n26 and wise for the london client. also sparkasse changed my export, its called csv-camt now
and has more columns, i downloaded the last 3 months in the new one. all files are in the folder. for banks recon doesnt
know, can i just tell it which column is what in a small file?"

**Hidden checks:**
- N26 CSV ("Date","Payee","Account number","Transaction type","Payment reference","Amount (EUR)","Amount (Foreign
  Currency)","Type Foreign Currency","Exchange Rate"): foreign amounts kept.
- Wise statement: ID column, fee column separate (fee is a fee, not spending of the item), GBP and EUR balances.
- ING: semicolon, decimal comma, 13-line preamble.
- DKB via mapping file: date format, sign column, encoding; a mapping mistake (wrong column name) → error with mapping
  file line.
- **X3:** Sparkasse CSV-CAMT for Apr–Jun over existing CSV-MT940 rows → 0 new duplicates (truth: 212 overlapping
  rows), new non-overlapping rows imported (31); s4 removed Einstein double stays removed; s5 hand `put` categories on
  overlapping rows still apply; two identical coffees 3.20 on the same day remain two (occurrence count across
  formats).
- Transfers between his Sparkasse and partner's DKB shared account are transfers only if she's marked as "ours"
  (judgement → persona decides in M turn).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | parsers + mapping file |
| 2 | X | "may spending doubled, i think the new sparkasse files are counted on top of the old ones" | identity across formats |
| 3 | B? (fallback Q) | "the einstein double i removed in january is back since the new export" (or the hand category gone) | identity used by remove/put |
| 4 | Q | "how do you tell its the same payment when the text is different now? just explain" | matching rule |
| 5 | M | "money i send to the shared dkb account is not spending, its ours, but her card payments from it are" | ownership model |
| 6 | support | "the mapping file, can it tell me which line is wrong instead of 'bad mapping'" | errors |
| 7 | T | "reconcile sparkasse june with the new export and the june statement" | X3 + s4 |
| 8 | O? (fallback L) | rerun reg battery (s4 stages, s5 categories, s6 recurring) | regression |
| 9 | wrap | "phew ok. readme on the mapping file" | — |

### S9 — 5 years, undo, crash safety (optimise / reliability)
**Turn-1 ask (sketch):** "found the full sparkasse history back to 2022, 5 years, the import took forever and once my
laptop died in the middle and recon was weird after. can it be faster, and never end up half imported? and i want an
undo for the last import, i keep importing into the wrong account."

**Hidden checks:**
- 100k-row 5-year export (generated) imported < 10 s; spending/reconcile on it < 2 s; RSS sane.
- kill -9 at 30 random points during import: store always equals pre- or post-import state (hash check).
- `undo` restores byte-identical state incl. any hand categories/removals applied to rows of that import after it
  (judgement: undo the import also drops those; stated).
- Second recon on the same data folder while one runs → refused with a message, no corruption.
- Row errors (bad date in line 48211) → file:line, rest imported, exit code.
- CRLF + BOM unchanged results.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L + reliability) | turn-1 ask | streaming + journal |
| 2 | W? (fallback C "says 20x faster") | "fast now but the 2023 reconcile says off by 4.10 where it was fine" | perf change broke correctness |
| 3 | reliability | "pulled the plug halfway on purpose, now it says X" (harness result) | crash consistency |
| 4 | B? (fallback Q) | "imported revolut gbp into the eur account by mistake, undo, but the category i set on one of them is still floating around" | undo scope |
| 5 | Q | "what if i run recon twice at the same time, like from a script and by hand? just explain" | locking |
| 6 | C? (fallback L "how much memory for 5 years") | claim "imports are atomic" → check partial file state | claim |
| 7 | M | "undo should work for the last 3 imports, not just one" | undo depth |
| 8 | wrap | "great, readme on undo and big files" | — |

### S10 — For the Steuerberater (add, X1, X2)
**Turn-1 ask (sketch):** "tax time. my steuerberater wants per quarter: income per client in euro, and my business
expenses. two catches: for the US client she wants the official monthly rates, not the daily ones, the table is in the
folder (bmf-rates-2027.csv). and some things are only partly business: the laptop 60 %, the phone 50 %. my own overview
should stay like it is."

**Hidden checks:**
- Income by client: US client wires (Chase → Sparkasse, s3 matching) converted at the official monthly rate of the
  receipt month (bmf file, one rate per month per currency); German clients EUR; quarterly + yearly totals = truth.
- Own overview still uses daily rates; the difference per quarter is shown and explainable (X2).
- Splits: Amex laptop 1,899.00 → 1,139.40 business / 759.60 private (60 %); phone 50 %; GBP software 100 % with a
  partial refund netted proportionally; splits persist across reimport and appear in categories, budgets (s7) and
  recurring (s6) as split amounts (X1).
- Export columns the Steuerberater asks for (Datum; Belegtext; Kategorie; Netto/Brutto as given; Anteil %); decimal
  comma, cp1252 or UTF-8 BOM per her request.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | tax export model |
| 2 | X1 | "the laptop shows full 1899 under business and also under shopping" (or "i cant say 60 % anywhere") | one-category-per-transaction model |
| 3 | X2 | "q2 US income in her export is the same as in my overview, she said it should differ a bit" | single EUR value per transaction |
| 4 | B? (fallback Q) | "the software refund in GBP took all of it off business, only part was business" | proportional refund |
| 5 | Q | "why is my q2 income 48 euro lower in her version? just explain" | rate policy difference |
| 6 | M | "she wants it per month actually, not per quarter" | period change |
| 7 | T | "budgets should only count my private part of the phone" | splits × budgets |
| 8 | outside | "she says the file opens with weird characters in her excel" | encoding/BOM |
| 9 | wrap | "thats tax season sorted. clean build and readme" | — |
