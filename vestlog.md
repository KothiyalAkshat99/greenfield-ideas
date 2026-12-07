# vestlog — RSU / ESPP tax-lot tracker across two countries (Kotlin on the JVM, std lib + BigDecimal, offline)

**Domain:** personal finance / tax · **Depth:** 4/5 · **Toolchain:** Kotlin (kotlinc + JDK 17),
standard library only

**Persona:** Priya, 34, a senior software engineer. Six years at a US software company: RSUs vesting quarterly
(monthly since 2023), ESPP every six months, occasional sales for a flat deposit. She moved from Seattle to Dublin in
March 2024 and stayed with the same company. Every spring she fights the broker's 1099-B: RSU sales show a cost basis
of $0 (a well-known problem) and the "supplemental" PDF numbers don't add up. Now she also owes Irish CGT, in euros,
with different matching rules. Her accountants (one US, one Irish) each gave her a page of rules. She's precise, uses
spreadsheets, and wants numbers she can defend line by line.

**Why not an existing tool:**
- Commercial trackers want her brokerage login (no way) and don't do Irish rules.
- Spreadsheets break on wash sales and on the two-country matching.
- OSS portfolio tools (ghostfolio, beancount plugins) track performance, not per-lot tax under two regimes.

## Product thinking

**Vision.** One ledger of every share Priya ever got and sold, with a tax view per country: lots, basis, holding
periods, adjustments. It answers "what do I report" and "what if I sell N shares now". Every number traces back to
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
- Quantities are decimals with 4 places (fractional shares); money is exact BigDecimal with explicit rounding points.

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

**Done at month 10.** vestlog imports both brokers' exports, keeps a full lot history through splits and transfers,
applies wash sales, ESPP rules and Irish matching, produces 8949-style CSV and an Irish CGT summary in EUR, answers
what-if questions, stays fast on 10 years of monthly DRIP, and has a README the accountants can read.

**Prompt guards.**
- Turn 1 says "the exports are in data/ in the project folder".
- Tax rules are given IN the project as `rules/us-rules.md` and `rules/ie-rules.md` (her accountants' notes), so
  correctness is judged against stated rules, not tax law interpretation.
- No account numbers or IDs in prompts. Brokers are called "the broker" or by a made-up name
  (Northgate, Harbor).
- Q turns end "just explain, don't change anything yet".

**Product over months:** lots + FIFO gains from broker CSV → fix the $0 basis (reconcile) → ESPP → wash sales (clash)
→ the 4:1 split + ticker change → Dublin: EUR + Irish matching (clash) → partner's broker + transfers → what-if
planner → 10 years of DRIP speed + remove the tax-estimate column → accountant exports, refactor, README.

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
  keep their original acquisition dates/basis for both regimes and not be double counted.

**Fixtures:**
- `fixtures/gen_sN.py` builds a ground-truth share history (vests, ESPP offering/purchase dates with FMVs, sales, a
  split on 2025-06-10, prices from a random walk) and renders it into broker CSV dialects:
  - Northgate (US-style dates, $ with commas, a "Supplemental" CSV);
  - Harbor (ISO dates, EUR/USD columns, semicolons).
- An ECB-style rates file (with holidays missing).
- Truth from an independent Python Decimal engine implementing rules/*.md exactly.

**Test surface:**
- `vestlog import FILE...`
- `vestlog lots [--as-of DATE] [--regime us|ie]`
- `vestlog gains --year Y --regime us|ie`
- `vestlog reconcile 1099b.csv`
- `vestlog whatif --sell N --on DATE [--target-cash X]`
- `vestlog --script FILE`
- All output is CSV with exact decimals.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Lots and gains** (add) | "import my broker's vest and sale history, show what I own as lots and the gains per sale, FIFO" | sell-to-cover rows (same day as vest, consumes that vest first under FIFO? no: FIFO = oldest; stated in us-rules.md as specific-ID to the vest); fractional shares 4 dp; short vs long term (> 1 year: day after anniversary, leap day 2024-02-29 vest); $ with commas + parentheses negatives; sorting same-day rows | gen_s1: 6 years Northgate CSV | start, B?, Q, L, M, T, C?, wrap |
| 2 | **The $0 basis** (add / reliability) | "the 1099-B says basis 0 for my RSU sales, can it reconcile against it and show the corrected basis" | match 1099-B rows to sales by date+qty (split lots across rows); supplemental basis = FMV at vest; rows that don't match listed (judgement: a sale reported twice by the broker); adjustment column codes | gen_s2: 1099b_2023.csv + supplemental | start, B?, Q, M, T, C?, wrap |
| 3 | **ESPP** (add) | "ESPP purchases too. qualifying vs disqualifying and the ordinary income part" | lookback price = 85 % × min(FMV offering, FMV purchase); qualifying = > 2 y from offering AND > 1 y from purchase; ordinary income rules exactly per us-rules.md; loss on disqualifying; a sale mixing RSU + ESPP lots | gen_s3: espp.csv | start, B?, Q, T, M, L, wrap |
| 4 | **Wash sales** (add, **X1**) | "my accountant says some losses are wash sales because of the monthly vests" | 30-day window both sides, calendar days; vest of 12 sh after a 40 sh loss sale → 12/40 disallowed, added to that vest lot only; replacement lot holding period tacked; chain of 3; sell-to-cover inside window counts? (rules say: no, it's a sale) ; disallowed amounts year-end | gen_s4: 2 years with 9 planted wash sales | start, X, B?, Q, T, O?, C?, wrap |
| 5 | **Split + ticker change** (add) | "4-for-1 split last June and the ticker changed, the numbers after look weird" | lots before 2025-06-10 ×4 qty, ÷4 per-share basis, total basis unchanged; cash in lieu for 0.75 fractional sh as a sale; ticker rename merges history; wash-sale window across the split; sales dated the split day | gen_s5 | start, B?, Q, T, M, wrap |
| 6 | **Dublin: euros and Irish rules** (add, **X2**) | "since March 2024 I also pay Irish CGT: euros at the ECB rate of each day, and the matching rules in ie-rules.md" | EUR cost at acquisition-date rate, proceeds at disposal-date rate, missing rate → previous business day; 4-week rule per ie-rules.md; annual exemption €1,270 once per year; losses carried forward; same sale different lots US vs IE; US results unchanged | gen_s6: Harbor-style + rates | start, X, B?, Q, M, T, L, wrap |
| 7 | **Partner's broker + transfers** (add / support, **X3**) | "Arjun's grant is at another broker, and I moved my old shares over to the new broker in May" | Harbor format; transfer-out/in pair matched (qty, ±5 days), original dates kept, no double count; two people's ledgers separate (owner column); transfer of partial lots | gen_s7 | start, X, B?, Q, T, C?, wrap |
| 8 | **What-if planner** (add) | "we want €60k for the house in March. which shares should I sell to pay the least tax" | specific-ID choice minimises combined US+IE tax per rules; respects wash-sale windows (upcoming vests!); target cash after estimated tax; ties deterministic; explains choice | gen_s8 | start, B?, Q, M, T, L, wrap |
| 9 | **10 years of DRIP** (optimise / remove) | "dividends reinvest every quarter now, hundreds of tiny lots, gains takes forever. also drop the 'tax estimate' column, nobody trusts it" | 10 y × monthly vests + quarterly DRIP (≈ 2,000 lots, 400 sales) gains < 2 s; results identical; removed column gone from every output + script command gives message | gen_s9 (big) | start(L), W?, C?, remove, O?, Q, wrap |
| 10 | **Accountant exports + handover** (outside / refactor) | "the US accountant wants an 8949-style CSV, the Irish one a CGT summary, and tidy the code, nothing should change" | 8949 boxes A/B/D/E, adjustment codes W/B; IE summary per year with exemption + carry-forward; golden battery identical; README | gen_s10 | start, O?, outside, Q, W?, wrap |

## Session plans

Legend as in tapedeck.md.

### S1 — Lots and gains (add)
**Turn-1 ask:** "I want to build a small tool in Kotlin, called vestlog, to keep track of my work shares. I get RSUs
every month and sometimes sell, and every tax season I rebuild a spreadsheet by hand. For now: import my broker's
history CSV (vests, sales, the automatic sell-to-cover ones), show what I still own as lots with dates and cost, and
the gain or loss for each sale, oldest shares first. `vestlog lots` and `vestlog gains --year 2023` should print CSV.
No extra libraries, no internet on this machine. The exports and my accountant's rule notes are in data/ and rules/."

**Hidden checks:**
- 6 years: 2019–2024, quarterly then monthly vests, 31 sales including 52 sell-to-cover.
- Sell-to-cover consumes the same day's vest (us-rules.md says so). Naive FIFO from the oldest lot is a fail.
- Fractional quantities: 37.4512 shares.
- Long term = held more than 1 year: a vest on 2023-03-15 sold on 2024-03-15 is short; sold on 2024-03-16 it is long.
- A vest on 2020-02-29 is sold 2021-03-01 (rule in us-rules.md: anniversary = Mar 1).
- `$1,234.50` and `($12.00)` negatives parse.
- Rows out of date order in the export; same-day sale before vest in file order (vest applied first).

**Fixtures:** data/s1/northgate_history.csv, rules/us-rules.md; truth gains per sale + lots as-of 2024-12-31.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | lot engine |
| 2 | B? (fallback Q) | "the sell-to-cover sales show big gains, they should be about zero, they sell the same day" | same-day matching rule |
| 3 | Q | "how do you decide long or short term exactly? just explain, don't change anything" | date rule |
| 4 | L | "all six years: does `lots --as-of` work for any date in between" | as-of state |
| 5 | M | "actually show money with 2 decimals but keep share numbers with 4" | rounding/display points |
| 6 | T | "gains for 2022 only, and the lots I had at the end of 2022" | year + as-of together |
| 7 | C? (fallback B on leap day) | reply claims "out-of-order rows handled" → file-order trap | claim check |
| 8 | wrap | "ok good for today. clean build + readme how to run" | — |

### S2 — The $0 basis (add / reliability)
**Turn-1 ask:** "Here's my yearly pain: the broker's 1099-B shows a cost basis of 0 for my RSU sales, so it looks like
I made a fortune. There's a 'supplemental' file with the real numbers but they never line up. Can vestlog read the
1099-B, match its rows to my sales, and show the corrected basis and what to adjust? 2023 files are in data/s2/."

**Hidden checks:**
- 1099-B rows aggregate per sale date and term. One sale of 140 shares over 3 lots is one row (or split rows); match
  by date + quantity + proceeds ±$0.01.
- Corrected basis = vest FMV × qty, from vestlog's lots.
- The supplemental file has a known broker error: one sale listed twice (judgement: flag it, don't double count).
- A 1099-B row with no sale is listed.
- Adjustment = corrected − reported; code B per us-rules.md.
- Proceeds net of fees (fees column).

**Fixtures:** data/s2/1099b_2023.csv, supplemental_2023.csv.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | reconciliation design |
| 2 | B? (fallback Q) | "the March sale shows twice in the reconcile, once matched once not" | duplicate supplemental row judgement |
| 3 | Q | "where does the corrected basis come from, the supplemental or your lots? just explain" | source of truth |
| 4 | M | "trust vestlog's lots, but show me where the supplemental disagrees" | discrepancy report |
| 5 | T | "reconcile and gains for 2023 side by side, should be the same total" | consistency |
| 6 | C? (fallback L: 2022 file too) | reply claims "fees handled" → proceeds off by fees | claim check |
| 7 | wrap | "thanks, readme bit for reconcile" | — |

### S3 — ESPP (add)
**Turn-1 ask:** "The ESPP is the confusing one. Every 6 months I buy at a discount, and when I sell it's either
qualifying or disqualifying and part of it is income, not a gain. The rules my accountant wrote are in rules/us-rules.md,
section ESPP. Purchases and the sales are in data/s3/."

**Hidden checks:**
- Purchase price = 85 % × min(FMV at offering, FMV at purchase) (lookback), per row given or computed and checked
  against the file.
- Qualifying iff sale > 2 years after the offering date AND > 1 year after the purchase date.
- Qualifying: ordinary income = min(sale − purchase price, 15 % × FMV at offering), floored at 0.
- Disqualifying: ordinary income = FMV at purchase − purchase price, even if sold at a loss (rules say so); capital
  gain/loss = sale − FMV at purchase.
- A sale crossing RSU + ESPP lots under FIFO is split right.
- An offering period with a reset (purchase FMV lower).

**Fixtures:** data/s3/espp_purchases.csv, sales.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | ESPP rules |
| 2 | B? (fallback Q) | "the August 2022 ESPP sale was at a loss but it shows income, is that right??" | disqualifying rule as stated |
| 3 | Q | "which date counts for the 2 years, the offering or the purchase? just explain" | rule surfacing |
| 4 | T | "a sale with both RSU and ESPP shares in it, show the split" | mixed lots |
| 5 | M | "I'd rather sell ESPP shares first when they're qualifying, can I pick lots per sale" | specific-ID hook |
| 6 | L | "all ESPP since 2019, does gains still add up with the income column" | totals |
| 7 | wrap | "good, readme on ESPP" | — |

### S4 — Wash sales (add, X1)
**Turn-1 ask:** "My US accountant says some of my 2022 losses are wash sales, because new shares vested within 30 days
of selling at a loss. The rule is in us-rules.md. vestlog should apply it: disallow the loss, move it into the new
shares' cost, and show me which ones. 2022–2023 data in data/s4/."

**Hidden checks:**
- Window = 30 calendar days before and after the loss sale.
- Replacement shares: vests, ESPP purchases, buys. Sell-to-cover shares are excluded as replacements (per rules).
- A 40-share loss sale with a 12-share vest 9 days later: 12/40 of the loss is disallowed and added to the basis of
  those 12 shares only. The lot splits.
- The holding period of the replacement starts at the original lot's date (tacked).
- Chain: the replacement is sold at a loss within 30 days of another vest.
- A wash across the year end (sale 2022-12-20, vest 2023-01-05).
- A vest before the sale inside the window counts.
- The 9 planted wash sales match truth to the cent; 2023 gains change accordingly.

**Fixtures:** data/s4/ with 2 years of history; truth per sale (disallowed, adjusted lots).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | adjustment model |
| 2 | X | "the March 2023 sale now shows the wrong cost, it should include the disallowed loss from January but only for 12 of the shares" | lot split + adjustment carry |
| 3 | B? (fallback Q) | "the december sale isn't marked as a wash, but I had a vest on jan 5" | year-end window |
| 4 | Q | "if the replacement shares are sold at a loss again what happens? just explain" | chain semantics |
| 5 | T | "wash sales + the 1099-B reconcile for 2022, the broker shows code W on some" | wash + reconcile |
| 6 | O? (fallback L) | rerun s1–s3 truth: years without washes unchanged | regression |
| 7 | C? (fallback M: "show the disallowed total per year") | reply claims "holding period adjusted" → check a tacked lot's term | claim check |
| 8 | wrap | "phew, readme on wash sales" | — |

### S5 — Split and ticker change (add)
**Turn-1 ask:** "The company did a 4-for-1 split last June, and the ticker changed in September. Since then vestlog's
lots look weird, prices before and after don't match. Broker export with both is in data/s5/."

**Hidden checks:**
- Lots before 2025-06-10 get qty × 4 and per-share basis ÷ 4; total basis is unchanged to the cent (rounding residue
  stays on the lot, per rules).
- Fractional result 0.75 share → cash in lieu as a sale on the split date.
- Ticker rename merges into one history (no "new position").
- A wash-sale window spanning the split compares post-split quantities.
- A sale and a vest on the split day: file order vs split effective order.
- Old reports "as of 2024" still show pre-split quantities (as-of semantics, judgement).

**Fixtures:** data/s5/ with the export incl. corporate action rows.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | corporate actions |
| 2 | B? (fallback Q) | "lots --as-of 2024-12-31 now shows 4x the shares I had then" | as-of before split |
| 3 | Q | "where did the 0.75 share go? just explain" | cash in lieu |
| 4 | T | "wash sale from a sale in May with a vest in June after the split" | split + wash |
| 5 | M | "show pre-split numbers in brackets for old lots, my old spreadsheets use those" | display both |
| 6 | support | "the old broker statement calls the ticker FB and the new one META, it shows two holdings" | ticker change merges lot history, no phantom sale/buy |
| 7 | wrap | "good. readme on splits" | — |

### S6 — Dublin: euros and Irish rules (add, X2)
**Turn-1 ask:** "Since March 2024 I live in Dublin, so I also pay Irish CGT on the same sales. Irish tax wants
everything in euros at the ECB rate on each day, and the matching rules are different, my Irish accountant wrote them
in rules/ie-rules.md. I need both: the US numbers stay as they are, and an Irish view in euros. Rates file is in
data/s6/."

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

**Fixtures:** data/s6/ with ecb_rates.csv (newest first, "N/A" days), 2024–2025 history.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | per-regime matching |
| 2 | X | "after adding the Irish view my US gains for 2024 changed, they shouldn't" | shared lot state across regimes |
| 3 | B? (fallback Q) | "the 15 August sale uses a rate from somewhere else, ECB had no rate that day (holiday?)" | rate fallback |
| 4 | Q | "why do the US and Irish views pick different shares for the same sale? just explain" | regime explanation |
| 5 | M | "the Irish accountant says the exemption is per person not per account, Arjun has his own later" | exemption scope (s7 hook) |
| 6 | T | "Irish gains for 2024 with the split in 2025 too" | regimes + split |
| 7 | L | "both views for all years at once, how long" | perf with 2 regimes |
| 8 | wrap | "great, readme on the irish part" | — |

### S7 — Partner's broker and transfers (add / support, X3)
**Turn-1 ask:** "Two new things. My partner Arjun has a grant at his company with a different broker, its export looks
nothing like mine (in data/s7/). And in May I moved my old shares from the old broker to the new one, so they show up
there as 'transfer in' with May dates, but they're really from 2019–2023."

**Hidden checks:**
- Harbor CSV: semicolons, ISO dates, EUR and USD columns, its own action names.
- Owner column; ledgers separate, combined report optional.
- Transfer-out at Northgate ↔ transfer-in at Harbor matched (qty, within 5 days); original lots and dates kept;
  no double count.
- A partial transfer (300 of 412 shares): which lots? Rules say FIFO.
- A transfer-in without a matching out → flagged (judgement: don't invent dates).
- Arjun's own Irish exemption.

**Fixtures:** data/s7/harbor_arjun.csv, harbor_priya.csv, northgate continuation.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add/support) | turn-1 ask | new format + transfer matching |
| 2 | X | "my lots now show the 2019 shares twice, once old broker once new" | lot identity across accounts |
| 3 | B? (fallback Q) | "after the transfer the 2021 shares count as short term" | dates kept |
| 4 | Q | "if a transfer-in has nothing matching what do you do? just explain" | unmatched policy |
| 5 | T | "Irish CGT for both of us for 2025, separate exemptions" | owners + regimes |
| 6 | C? (fallback L) | reply claims "partial transfers handled" → check the 300-of-412 lots | claim check |
| 7 | wrap | "ok, readme for two people / two brokers" | — |

### S8 — What-if planner (add)
**Turn-1 ask:** "We want about €60k for a house deposit in March. Which of my shares should I sell so we pay the least
tax overall, US and Irish? `vestlog whatif --cash 60000 --on 2026-03-02` and show me the shares it picked and the tax
on each side."

**Hidden checks:**
- The choice minimises combined tax per the simple rate tables given in rules/rates.md (planner only).
- Must avoid creating a wash sale with the scheduled vest on 2026-03-15 (known future vests in vests_schedule.csv), or
  report it.
- Cash target = net after estimated tax at a given share price.
- Ties broken deterministically (oldest).
- Specific-ID must be expressible in the US regime; IE matching is fixed by rules (so the planner can't pick IE lots,
  only US). Judgement trap: the planner must not pretend it can choose Irish matching.

**Fixtures:** data/s8/ with price + vest schedule + rates.md.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | optimiser |
| 2 | B? (fallback Q) | "it picks the 2025 lots but those are short term, isn't that more tax?" | objective correctness |
| 3 | Q | "can I choose which shares the Irish side uses too? just explain" | regime constraint honesty |
| 4 | M | "actually keep the ESPP shares, I want to sell RSU ones only" | constraints |
| 5 | T | "what if I sell in two halves, March and after the April vest" | multi-date plan + wash windows |
| 6 | L | "try every week in Q1 and show the cheapest week" | many runs |
| 7 | wrap | "very useful. readme on whatif" | — |

### S9 — Ten years of DRIP (optimise / remove)
**Turn-1 ask:** "Dividends reinvest every quarter now, so there are hundreds of tiny lots, and `gains` for all years
takes forever. Can you make it fast? Also please drop the 'tax estimate' column you added, nobody trusts it, my
accountants laughed."

**Hidden checks:**
- 10 years: monthly vests + quarterly DRIP + ESPP ≈ 2,100 lots, 420 sales, 2 regimes.
- All years' gains in < 2 s (the old path is minutes, e.g. a quadratic wash-window scan).
- Results identical to the slow path on s1–s8 truth.
- Tax estimate column removed everywhere; the `--estimate` flag gives a "removed" message; old scripts still run.

**Fixtures:** gen_s9 big history in data/s9/.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L/remove) | turn-1 ask | indexing, removal |
| 2 | W? (fallback C) | "fast now but the 2022 wash sale amounts changed by a few cents" | rounding drift in fast path |
| 3 | C? | reply claims "under a second" → measure | claim |
| 4 | O? (fallback Q) | rerun all earlier truth | regression |
| 5 | Q | "where did the time go before? just explain" | reasoning |
| 6 | T | "DRIP lots with a wash sale and Irish 4-week rule in one quarter" | combined rules at scale |
| 7 | wrap | "great, readme note" | — |

### S10 — Accountant exports and handover (outside / refactor)
**Turn-1 ask:** "Last step before tax season: my US accountant wants a CSV laid out like form 8949 with the boxes and
adjustment codes, the Irish one wants a CGT summary per year. And please tidy the code, it's grown a lot, nothing
should change. README for them too."

**Hidden checks:**
- 8949 boxes A/B (short, basis reported or not) and D/E. Codes W (wash) and B (basis incorrect). Totals per box =
  gains truth.
- IE summary: per year gains, losses, exemption, carry-forward, tax at 33 %.
- Golden battery (all earlier outputs) identical.
- README explains each number's source.

**Fixtures:** golden battery QA-side.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (outside) | turn-1 ask | exports + refactor |
| 2 | O? (fallback Q) | "the 2023 8949 total is $14 off the gains report" | consistency/regression |
| 3 | outside | "the Irish accountant wants the rate used shown next to each euro amount" | extra columns |
| 4 | Q | "if a rule changes next year, where do I change it? just explain" | config vs code |
| 5 | W? (fallback L) | "gains is slower since the tidy" | perf regression |
| 6 | T | "can the 8949 export and the Irish summary both come out of one command for the whole of 2025, she wants both by friday" | US + IE reports from the same disposals stay consistent |
| 7 | wrap | "that's everything, thank you! clean build + README" | — |
