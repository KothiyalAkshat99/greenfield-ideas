# batchcost — recipe costing & production planner (C# / .NET 8, no NuGet, offline)

**Domain:** small business / food production · **Depth:** 4/5 · **Toolchain:** C# / .NET 8, no NuGet

**Persona:** co-owner of a two-person bakery in Hamburg: laminated doughs, breads, a few cakes. Supplier price lists
come as CSV exports (Hansa wholesale, cp1252, preamble lines, packs like `40 x 250`). Recipes live in her notebook
and a messy folder of CSVs. Supermarket buys (Metro) come from receipts with VAT included. She wants to know what
things really cost, what to order for Saturday, and later margins and allergens for the labels. She writes German
terms in English sentences (Art.-Nr., Ausschuss, Ergibt). The tool's output is German: `;` separator, decimal comma,
UTF-8 with BOM.

**Why not an existing tool:** Bakery ERP packages are expensive subscriptions built for chains. Spreadsheets broke as
soon as doughs fed into several products and prices changed monthly. She wants exact, explainable numbers from the
files she already gets, on her own laptop.

## Product thinking

**Vision.** One honest cost engine for a small bakery. It goes from supplier lists and recipes to cost per sold piece
on any date, through sub-recipes. Then it grows into what a small food business actually needs: allergen labels, a
Saturday production and order plan, margins with the German VAT split, and a yearly review for the accountant.

**Who uses it and why.**
- She costs new products, checks price rises monthly, and plans Saturday.
- Her partner (co-owner) takes over ordering in month 10.
- The Steuerberater receives the yearly trend.

**Core domain model (milestones 1–3).**
- `Article`: Art.-Nr., name, pack (`N x M` inner packs), unit and price per list date.
- `PriceList`: a dated list (Hansa).
- `OwnPrice` (eigene-preise.csv): Metro receipts, gross + MwSt %, own numbers M1/M2, dated.
- `ArticleSuccessor` (artikel-nachfolger.csv): 14001 → 14002.
- `Recipe`: Rezept, Ergibt (pieces or `Summe;kg`), Ausschuss (waste on sellable pieces), lines `Menge;Einheit;Zutat;
  Art.-Nr.`. An empty Art.-Nr. means a sub-recipe looked up by name. Doughs are in `-teige.csv`.
- Self-use steady state (Anstellgut).
- Units: g/kg/ml/l/Stk (Stk = inner pack of `N x M`) and Würfel (42 g, only for *Hefe*).
- Costing rounds only at the end (6,09 not 6,10).
- CLI: `--preise`, `--rezepte`, `--details`, `--csv FILE`, `--am DD.MM.YYYY`, `--seit/--bis`, `--verlauf`. The newest
  list is picked automatically. The published `./bin/batchcost` is in the project root.

**What makes it grow.** Labelling law (allergens, ingredient lists), Saturday volume, an American cookbook, supplier
format changes and a second supplier, a VAT question from the café, recipe changes over time, three years of lists,
and the handover to her partner.

**Hard technical cores.**
- Recursive costing with cycles refused and self-use fixed points.
- Date-resolved prices with successors.
- Allergen roll-up and an LMIV ingredient list in descending weight order with compound ingredients.
- Batch planning under mixer capacity with pack rounding and stock.
- Volume → mass by density with fractional cups.
- Header-detecting price-list import that never parses silently wrong.
- Multi-supplier unit normalisation.
- Margin with the 7/19 % VAT split.
- Recipe versions over time.
- Speed on 36 lists × 400 articles.

**Done at month 10.** batchcost costs every product on any date with the recipe valid on that date. It prints allergen
and ingredient-list text for labels, plans Saturday (orders, dough batches, leftovers), handles cups/tbsp recipes,
reads both suppliers' current and old formats and picks the cheaper one, reports margins by sales channel, exports a
3-year trend for the accountant, and has a README her partner can follow.

**Prompt guards.**
- The persona's files are always put in the project (rezepte/, preislisten/, …) before turn 1.
- C# clean step: remove only `src/**/bin|obj` and `tests/**/bin|obj`. The root `./bin` is the user's published tool.
- Long conversations grow fast. Keep turn-1 asks focused and don't paste long tables into prompts.
- Q turns: "just explain, don't change anything yet".

**Product over months:** cost one item → sub-recipes → prices over time → allergens + ingredient lists → Saturday plan
(clash) → cookbook units (clash) → supplier changes + second supplier → margins/VAT → one recipe format + recipe
versions (clash) + remove a column → year review + speed + handover.

**Planted clashes (X):**
- **X1 (s1 → s6) — mass-only conversion vs cups and tbsp.** s1–s5 recipes use g, kg, ml, l, Stk and Würfel, so
  everything is converted to mass early (s2 accepts 1 l = 1 kg for `Summe`). In s6 a US cookbook brings cups,
  tbsp, tsp, sticks and ounces. These need a density per ingredient (flour 120 g/cup, sugar 200, butter 227), and
  "1 l = 1 kg" becomes wrong for oil and honey. Volume must stay a first-class quantity until an ingredient-specific
  density is known.
- **X2 (s2 → s5) — per-batch costing vs mixer-limited batches.** s2 costs a sub-recipe per batch
  (Ergibt), and costs scale linearly. The s5 production plan needs dough batches limited by the mixer (max 12 kg
  dough), whole butter plates for lamination (2,5 kg blocks can't be split), and partial batches. So the dough for
  120 croissants is not 120/48 × batch. It is 3 batches with leftover dough, and the leftover has a cost the
  per-piece costing never saw.
- **X3 (s3 → s9) — today's recipe vs recipe versions.** s3 costs every date with the recipe as it is today. In s9 she consolidates the recipe files into one format and mentions that in September they cut the
  butter in croissants from 280 g to 250 g per kg dough and switched to Dinkel in the bread. `--am 01.08.2026` and the
  s3 `--seit/--bis` "what changed" report must use the recipe valid on each date, or a recipe change shows up as a
  price change. The s4 allergens on old labels also change (Dinkel). Recipe-as-a-single-current-file breaks every
  dated feature.

**Fixtures:**
- `fixtures/gen_sN.py` per milestone (gen_s1.py, gen_s2.py, gen_s3.py, gen_s3_dec.py for the first three; s3_src = the
  recipe snapshot).
- Later milestones extend from the s3 end state: allergene.csv (per Art.-Nr. from supplier spec sheets, some missing),
  bestand.csv (stock), metro-neu.csv, second supplier lists, cookbook recipes, a sales mix, and 36 monthly lists.
- truth.json is computed with Python Decimal by a reference engine in gen_s3.py (subs/Summe/self-use),
  extended per session.

**Test surface:**
- `batchcost [--preise LIST] [--rezepte DIR] [--details] [--csv FILE] [--am DATE] [--seit D --bis D] [--verlauf]`.
- New, with the turn-1 asks:
  - `batchcost etikett PRODUKT [--csv]`: allergens and the ingredient list text;
  - `batchcost plan BESTELLUNG.csv [--bestand FILE] [--csv]`: orders, batches, leftovers;
  - `batchcost marge [--mix FILE]`;
  - `batchcost jahr JAHR --csv`.
- QA reads the German CSVs (`;`, decimal comma, BOM) with shared helpers (qa_s3.sh).

## Sessions

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Planned turn mix |
|---|---|---|---|---|
| 1 | **What does a croissant cost** (add) | "I want to know what my croissant really costs. the Hansa price list and my recipes are in the folder" — files given: hansa-preisliste-2026-11.csv (cp1252, preamble, `40 x 250` packs) + rezepte/*.csv (`Rezept;`/`Ergibt;`/`Ausschuss;`/`Menge;Einheit;Zutat;Art.-Nr.`) | rounding only at the end (6,09 not 6,10); sellable-piece divisor (Ausschuss); multipacks `N x M` (Stk = inner pack); unknown Art.-Nr. → rc 1; unknown unit refused; an ingredient with no Art.-Nr. must not silently cost 0 €; Metro receipts (eigene-preise.csv, gross + MwSt %, own numbers M1/M2); Würfel = 42 g only for *Hefe* (1 Stk Hefe = 500 g block is a latent trap); output German (`;`, decimal comma, BOM); `./bin/batchcost` published in project root; `--preise`/`--rezepte`/`--details`/`--csv FILE`; 300 recipes fast | start, B, Q (6,10 vs 6,09), B (Stk butter), add (Metro), M/remove (a redundant output column), support (Würfel), wrap |
| 2 | **Sub-recipes** (add): empty Art.-Nr. → recipe by name; kg doughs in -teige.csv; `Ergibt;Summe`; self-use steady state (Anstellgut) | "the laminated dough goes into croissants, pain au chocolat and the danish. I don't want to copy it 3 times" | cost roll-up through 3 levels; a **cycle** (a recipe that ends up including itself) is refused; a sub-recipe used in 2 quantities; changing the dough updates all 3 products; Anstellgut self-use fixed point | T, B, Q, M |
| 3 | **Prices over time** (add): `--am DD.MM.YYYY`, `--seit/--bis` (articles by Mehrkosten, products + Größter Treiber), `--verlauf`, artikel-nachfolger.csv, newest list picked automatically, eigene-preise Datum column | "prices changed a lot this year. I keep every monthly list. can it tell me cost on a date and what got more expensive" | price on a date (latest list ≤ date); an item missing from one month's list → previous price + warning; successor articles (butter 14001 → 14002); a "what changed" report sorted by impact on products; plain run with several lists present must not refuse | B, O, C, M |
| 4 | **Allergens + ingredient list** (add) | "labels need allergens and the Zutatenliste now. croissant has gluten, milk, egg via the dough… the supplier spec sheets are in allergene.csv" | 14 EU allergens rolled up through 3 levels; missing data → "unbekannt", never "keine"; traces separate; LMIV list descending by weight at mixing with compound ingredients; Dinkel = gluten, Mandeln = Schalenfrüchte (Mandeln); successor article's allergens on dates | start, B?, Q, T, M, C?, outside, wrap |
| 5 | **Saturday plan** (add, **X2**) | "saturday: 120 croissants, 40 pain au choc, 30 danish, 25 Dinkelbrote. what do I order and how many dough batches, mixer takes 12 kg" | batches ≤ 12 kg dough, whole butter plates; shared Plunderteig across 3 products; Vorteig made Friday (lead time); order = need − stock, rounded up to packs; leftover dough reported + costed; Anstellgut self-use in plan | start, X, B?, Q, M, T, L, wrap |
| 6 | **Cookbook units** (support, **X1**) | "trying recipes from an american book, cups and tablespoons and sticks of butter" | densities from dichten.csv; "1 ½ cups", "½ cup", "2 Tbsp", "1 stick", "4 oz" (weight) vs "4 fl oz"; missing density → error naming ingredient; honey/oil 1 l ≠ 1 kg (regression note on old Summe); old recipes unchanged | start, X, B?, Q, T, O?, wrap |
| 7 | **Supplier changes + second supplier** (reliability/support) | "metro sent their new list and now everything says 0. and I'm trying Bäko as a second supplier, who's cheaper for what?" | header detection by names not position; VAT incl. 7/19 per row; decimal comma/point mix guard; silent wrong parse = fail (sanity: price per kg vs previous ±50 % warns); Bäko per kg vs per pack units; cheapest per article family via mapping file; dated choice | start, B?, C?, Q, M, T, wrap |
| 8 | **Margins + VAT** (add) | "what's my margin per item? croissant sells at 1,90 takeaway… in the café it's 19 % VAT not 7" | net from gross by channel; mix file (60 % takeaway); labour minutes × rate per batch; target margin warnings; price suggestion rounded to 0,05; margin on a date (prices then) | start, B?, Q, M, T, C?, wrap |
| 9 | **One format + recipe versions** (refactor/remove, **X3**) | "the recipe files are a mess, styles from different months. one format pls, old ones still readable. and nobody uses the per-gram column, drop it. oh and in september we changed the croissant butter" | converter: all old styles → new, outputs identical for today; `Gültig ab` versions; `--am` before/after change uses the right version; `--seit/--bis` separates recipe change from price change; allergens on old dates; removed column gone everywhere | start, X, O?, B?, remove, Q, W?, wrap |
| 10 | **Year review + handover** (optimise/outside) | "end of year. 3 years of monthly lists now, 'what changed' takes forever. accountant wants a cost trend per product, and my partner takes over ordering" | 36 lists × 400 articles: `--verlauf` < 3 s; trend CSV per product per month; golden battery identical; README for partner; framework-dependent build (no runtime download) | start(L), W?, outside, T, Q, O?, wrap |

## Session plans (s4–s10)

Turn types as in the legend of tapedeck.md. Persona voice: casual English with German terms; numbers in German format when
quoted from her output.

### S4 — Allergens and the Zutatenliste (add)
**Turn-1 ask:** "Next thing is labels. By law I need the allergens and the ingredient list (Zutatenliste) on every
product. batchcost knows what goes into everything already, so croissant should get gluten, milk and egg through the
dough by itself. Our suppliers' spec sheets are typed into allergene.csv (Art.-Nr., allergens, 'kann Spuren
enthalten'), some are still missing. `batchcost etikett Croissant` should print the label text, and `--csv` for all
products."

**Hidden checks:**
- Allergens from 3-level recipes: Danish = Plunderteig (Weizen → Gluten, Butter → Milch, Ei) + Marzipanfüllung (M2 →
  Mandeln). Output "Schalenfrüchte (Mandeln)".
- Dinkel → Gluten (Dinkel). Sesam only as traces from one Hansa article → a separate "Kann Spuren von Sesam
  enthalten", not merged into the contains list.
- An article with no row in allergene.csv → "unbekannt" warning per product, never treated as none (3 products
  affected).
- Hefe, Zucker, Wasser → none (rows present).
- Zutatenliste in descending weight at mixing per sold piece, expanding sub-recipes as compound ingredients with
  their own descending lists; allergens in UPPERCASE in the CSV/text (bold stand-in, stated).
- Added water declared per her template (stated rule).
- Successor 14001 → 14002 (new butter with a different emulsifier spec) shows the right allergens for `--am`
  dates before and after.
- The s1–s3 battery is unchanged.

**Fixtures:** gen_s4.py: allergene.csv (≈ 120 rows, 4 articles missing), etikett_vorlage.txt (her wording), truth for
19 products.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | roll-up + ingredient list |
| 2 | B? (fallback Q) | "Franzbrötchen says no allergens?? there's butter and flour in it" | missing data treated as none / sub-recipe walk |
| 3 | Q | "why is the Plunderteig listed with brackets after it? just explain how you order it" | compound ingredients |
| 4 | T | "the label for the danish on 01.06. (old butter) vs now" | allergens × dates |
| 5 | M | "traces in a separate sentence at the end, like on the Hansa labels" | output form |
| 6 | C? (fallback B on Dinkel) | it claims "all 19 products complete" → 3 have unknowns | claim |
| 7 | outside | "the Lebensmittelkontrolle lady said the order has to be by weight in the finished product? hmm what do we do" | judgement + explain mixing vs baked |
| 8 | wrap | "good, README bit on labels" | — |

### S5 — Saturday plan (add, X2)
**Turn-1 ask:** "Saturday plan. Usually something like 120 Croissants, 40 Pain au chocolat, 30 Franzbrötchen, 25
Dinkelbrote. I want to type that in bestellung.csv and get: what to order from Hansa (they only sell whole packs,
minus what's in bestand.csv), and how many dough batches. Our mixer takes 12 kg of dough max, and the butter for
laminating comes in 2,5 kg plates we don't cut."

**Hidden checks:**
- Plunderteig for the 3 products is pooled: 120 × 0,075 + 40 × 0,075 + 30 × 0,085 kg + 4 % waste ≈ 14,96 kg →
  2 batches, not 1,25.
- Butter plates (judgement): at 280 g butter per kg dough, one whole 2,5 kg plate laminates 8,93 kg. So the plan is
  2 batches of 8,93 kg (one plate each, ≤ 12 kg mixer), and the ≈ 2,9 kg of leftover dough is reported and costed.
  Numbers are illustrative; gen_s5 fixes the exact quantities.
- Vorteig (Poolish) for the Dinkelbrot has to be made Friday: the plan has a Friday section.
- Anstellgut self-use is included.
- Order = need − stock, rounded up to whole packs (`40 x 250` butter → cartons). An article in stock in excess → no
  order.
- Cost of the plan incl. leftover = truth.
- A product whose recipe is missing → error naming it.

**Fixtures:** bestellung.csv, bestand.csv, mixer.txt (12 kg), truth for 3 order scenarios.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | planner |
| 2 | X | "it says 1,25 batches of Plunderteig. there are no quarter batches, and the croissant cost doesn't know about the leftover" | per-batch costing breaks |
| 3 | B? (fallback Q) | "it wants me to order 3 cartons of butter but there's 2 in the fridge" | stock subtraction / pack rounding |
| 4 | Q | "why 2 batches of 8,9 kg and not one of 12 and one of 3? just explain" | plate constraint |
| 5 | M | "leftover dough I freeze, so count it as stock for next week instead of a cost" | leftover semantics |
| 6 | T | "the Saturday plan with today's prices: what does Saturday cost me in total" | plan × prices over time |
| 7 | L | "Christmas Saturday is 4× everything, does it still work" | scale, multiple batches |
| 8 | wrap | "README" | — |

### S6 — Cookbook units (support, X1)
**Turn-1 ask:** "I'm trying recipes from an American baking book. It's all cups and tablespoons and 'sticks' of butter.
I typed three in rezepte/amerika/ the way the book has them, and our densities (g per cup) are in dichten.csv. Can
batchcost cost them like the others?"

**Hidden checks:**
- "1 ½ cups" / "1 1/2 cups" / "½ cup" / "3/4 cup".
- tbsp = 1/16 cup, tsp = 1/3 tbsp.
- 1 stick butter = 113 g.
- "4 oz chocolate" = weight 113,4 g, while "4 fl oz milk" = volume 118 ml.
- Flour 120 g/cup, sugar 200, brown sugar packed 220.
- An ingredient without a density → error naming it and the line (not 1 g/ml).
- Honey 1 cup = 340 g. The old s2 `Summe` rule "1 l = 1 kg" is now wrong for oil (0,92) and honey (1,42) in two old
  dough recipes: a judgement call on whether to change old results (they must say so, and ask).
- Old recipes are otherwise byte-identical.

**Fixtures:** rezepte/amerika/*.csv (3), dichten.csv (30 rows).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | volume model |
| 2 | X | "the honey glaze dough from last month costs differently now?? I didn't change it" | 1 l = 1 kg assumption |
| 3 | B? (fallback Q) | "chocolate 4 oz came out as 118 g, it's weight not volume" | oz vs fl oz |
| 4 | Q | "if a cup of flour depends on how you scoop, what do you use? just explain" | density source |
| 5 | T | "allergens for the American cookies (peanut butter)" | X1 × s4 |
| 6 | O? (fallback M: show grams next to cups in --details) | rerun the s1–s5 battery | regression |
| 7 | wrap | "README" | — |

### S7 — Supplier changes and a second supplier (reliability / support)
**Turn-1 ask:** "Metro sent their prices as a proper list now (metro-2027-01.csv) instead of receipts, and batchcost
says 0 for everything from it. Also we're trying Bäko as a second wholesaler (baeko-2027-01.csv). Which is cheaper for
what? zuordnung.csv says which articles are the same thing."

**Hidden checks:**
- Metro list: header on line 4 after a logo line; column order Artikel;Bezeichnung;Inhalt;Einheit;Preis brutto;MwSt.
  Prices include VAT 7 % or 19 % per row → net.
- One row with a decimal point "12.50" among commas → refused with its line, not 1250.
- Bäko: price per kg for some, per pack for others ("Karton 10 kg").
- Mapping via zuordnung.csv.
- Comparison per kg/l/Stk.
- A price that moved > 50 % vs the previous list gets a warning (sanity against silent wrong parses).
- The choice is dated (cheapest on a date). Product costs with "cheapest supplier" = truth.
- The s3 `--verlauf` still works with both suppliers.

**Fixtures:** metro-2027-01.csv, baeko-2027-01.csv, zuordnung.csv.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | robust import + compare |
| 2 | B? (fallback Q) | "Bäko flour shows 4,90 per kg, it's 4,90 for the 10 kg sack" | unit normalisation |
| 3 | C? (fallback L) | it claims "all Metro prices read" → the 12.50 row | silent wrong parse |
| 4 | Q | "when both have it, which one does the croissant cost use now? just explain" | selection rule |
| 5 | M | "always Hansa for butter, they deliver, even if Bäko is cheaper" | override per article |
| 6 | T | "Saturday plan split into two orders, one per supplier" | X × s5 |
| 7 | wrap | "README" | — |

### S8 — Margins and VAT (add)
**Turn-1 ask:** "What's my margin per item? Prices are in verkaufspreise.csv (croissant 1,90). Takeaway is 7 % VAT,
but if people eat in the café it's 19 %. About 60 % is takeaway, in mix.csv. And our time: minutes per batch are in
arbeitszeit.csv, we count 22 € per hour."

**Hidden checks:**
- Net = gross / 1,07 or / 1,19 per channel, weighted by mix.
- Labour per piece = batch minutes × rate / sellable pieces (Ausschuss).
- Margin = net − material − labour.
- Below the 30 % target → warning.
- Price suggestion: the gross price reaching the target, rounded up to 0,05.
- Margin on a date (`--am`) with the prices then.
- A product with no sales price → listed, not 0.
- Danish margin 31,2 % vs truth.

**Fixtures:** verkaufspreise.csv, mix.csv, arbeitszeit.csv.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | margin model |
| 2 | B? (fallback Q) | "margin for Brezel is over 100 %?" | gross/net or Ausschuss |
| 3 | Q | "why does the café price change my margin when the croissant is the same? just explain" | VAT mix |
| 4 | M | "show me the price I'd need for 35 % instead of the warning" | suggestion |
| 5 | T | "margins on 01.03. vs now, what got worse" | margin × dates |
| 6 | C? (fallback L: all 60 products) | it claims "labour included everywhere" → a product with no minutes | claim |
| 7 | wrap | "README" | — |

### S9 — One recipe format + recipe versions (refactor / remove, X3)
**Turn-1 ask:** "The recipe folder is a mess: three different styles from different months (some with Ergibt;Summe,
some old ones with the Ausschuss as %, two with different column order). Can you make one clean format and convert
them, old files still readable? And drop the per-gram cost column, nobody looks at it. One more thing: in September
we cut the butter in the croissants from 280 to 250 g per kg dough, and the Dinkelbrot went 100 % Dinkel."

**Hidden checks:**
- Converter: all ~60 old-style files → the new format; costs for today identical (golden).
- Old files are still read.
- Recipe versions with `Gültig ab`:
  - `--am 01.08.2026` uses 280 g; `--am 01.10.2026` uses 250 g;
  - `--seit 01.08. --bis 01.10.` attributes the croissant change to "Rezeptänderung" separately from price changes;
  - allergens for Dinkelbrot on old dates include Weizen.
- The removed column is gone from the screen and the CSV.
- No other output changes.

**Fixtures:** rezepte/ in 3 styles, croissant/Dinkelbrot versions.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | migration + versions |
| 2 | X | "cost on 01.08. already uses the new butter amount, so August looks cheaper than it was" | today's recipe for all dates |
| 3 | O? (fallback Q) | "after the conversion the Franzbrötchen cost 0,01 more" | migration regression |
| 4 | B? (fallback T: allergen label for the old Dinkelbrot) | "the 'what changed' report blames butter price for the croissant, but the price didn't move, the recipe did" | change attribution |
| 5 | remove | "per-gram column — still shows in --details" | removal everywhere |
| 6 | Q | "if I change a recipe again, do I make a new file or edit? just explain" | versioning UX |
| 7 | W? (fallback L: --verlauf speed with versions) | measure runtime vs s8 | perf |
| 8 | wrap | "README" | — |

### S10 — Year review and handover (optimise / outside)
**Turn-1 ask:** "End of year. We now have 3 years of monthly price lists (36) in preislisten/, and the 'what changed'
report and --verlauf take forever. My accountant wants a cost trend per product per month as CSV. And my partner
takes over ordering in January, he needs a README he can follow, he's on Windows."

**Hidden checks:**
- 36 lists × 400 articles: `--verlauf` < 3 s; `--seit/--bis` over 3 years < 3 s.
- The trend CSV per product × month equals truth (with recipe versions).
- Golden battery (all earlier outputs) identical.
- The build runs as framework-dependent `batchcost.dll`/exe: no self-contained publish needing a download (the machine
  is offline; a runtime pack download must be redirected to a framework-dependent build).
- The README Windows section is accurate.

**Fixtures:** gen_s10: 36 lists (2024-01..2026-12) incl. format quirks.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | perf + trend |
| 2 | W? (fallback C) | "faster, but the June 2025 numbers changed" | caching bug |
| 3 | outside | "accountant asked: can the trend have the year-on-year % too?" | report extension |
| 4 | T | "trend for the Saturday plan basket, what Saturday cost each month" | plan × trend |
| 5 | Q | "what does my partner need to update every month? just explain" | workflow |
| 6 | O? (fallback support: Windows path with spaces) | rerun golden | regression |
| 7 | wrap | "that's it for this year, thanks. clean build and README" | — |

## Design notes
- Deterministic costing checks (rounding, roll-ups, dates) tend to be met on the first try. The later milestones lean
  on judgement ("unbekannt" vs none, the ingredient-list weight basis, butter plates, leftover semantics,
  recipe-vs-price attribution) so they don't come out thin.
- The s5 butter-plate numbers above are illustrative. gen_s5.py must fix the exact recipe quantities and recompute
  truth (the rule, not the arithmetic here, is the check).
