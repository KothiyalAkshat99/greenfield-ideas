# batchcost — recipe costing & production planner (C# / .NET 8, no NuGet through s8; xunit from s9; ASP.NET Core order page + ClosedXML from s10, offline)

**Domain:** small business / food production · **Depth:** 4/5 · **Toolchain:** C# / .NET 8 (no NuGet to milestone 8; xunit, ASP.NET Core, ClosedXML later)

**Persona:** Katrin Vogt, 39, career changer in Hamburg, Germany. She spent ten years as an SAP ABAP and SQL developer
at a logistics firm, then retrained as a baker and now co-owns a two-person bakery (laminated doughs, breads, a few
cakes). Supplier price lists, her recipe notebook and Metro receipts are the data. She wants real costs, Saturday
order quantities, and later margins and allergens for labels; output stays German CSV. Strong on SQL and data models,
new to C# and modern testing. She is patient with slow progress but distrusts any number she can't trace to a source
row.

**Data:** supplier price lists come as CSV exports (Hansa wholesale, cp1252, preamble lines, packs like
`40 x 250`); recipes live in her notebook and a messy folder of CSVs; Metro buys come from receipts with VAT included.
German terms are the domain vocabulary (Art.-Nr., Ausschuss, Ergibt). The tool's output is German: `;` separator,
decimal comma, UTF-8 with BOM.

**Why not an existing tool:** Bakery ERP packages are expensive subscriptions built for chains. Spreadsheets broke as
soon as doughs fed into several products and prices changed monthly. She wants exact, explainable numbers from the
files she already gets, on her own laptop, and knows from ERP work how badly a black-box costing goes wrong.

## Stack

**Language / toolchain:** C# 12 / .NET 8 SDK, `dotnet build` / `dotnet test`, framework-dependent publish to
`./bin/batchcost`. s1–s8 use no NuGet packages; the early tests use the project's own small test runner.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| xunit 2.9 + xunit.runner.visualstudio + Microsoft.NET.Test.Sdk 17.12 | the s9 refactor moves the home-made test runner and the golden battery to a real test framework (`[Theory]` per recipe) | `vendor/nuget/*.nupkg` | s9 |
| ASP.NET Core 8 minimal API (shared framework) | the partner's Saturday order page and plan view, served on localhost from `batchcost web`; server-rendered HTML, no JS build | none (Microsoft.AspNetCore.App is on the machine) | s10 |
| Microsoft.AspNetCore.Mvc.Testing 8.0 | `WebApplicationFactory` tests for the order page and its JSON endpoint, no browser | `vendor/nuget` | s10 |
| ClosedXML 0.104 (+ DocumentFormat.OpenXml) | the accountant's 3-year cost trend as a real .xlsx with numeric cells; the CSV stays | `vendor/nuget` | s10 |

**Kept hand-written (the measurable core):** price-list import with header detection, recursive costing and self-use
fixed points, date-resolved prices and successors, the allergen roll-up and LMIV ingredient list, batch planning under
mixer and butter-plate limits, unit/density conversion, margins with the VAT split and recipe versions. No CsvHelper
(the cp1252/preamble/decimal-comma quirks are the point), no units library, no ORM: her CSV folders stay the source of
truth and there is no database.

**System libraries (pkg-config):** none.

**Vendoring:** .NET recipe (see README, "Stacks and offline dependencies"): flat `vendor/nuget/` feed + `nuget.config` with `<clear/>` and
`globalPackagesFolder=.nuget/packages`; build with `--disable-build-servers -p:UseSharedCompilation=false`. ASP.NET
Core needs no package (`Microsoft.NET.Sdk.Web` against the shared framework). `vendor/`, `.nuget/`, `src/**/bin|obj`
and `tests/**/bin|obj` are gitignored (the root `./bin` publish stays as before); PackageReference versions are
pinned in the csproj files.

**Growth set:** nothing before s9. s9: tester vendors xunit + runner + Microsoft.NET.Test.Sdk (the persona tells the
model xunit was added and asks for the tests to move over). s10: tester vendors Microsoft.AspNetCore.Mvc.Testing and
ClosedXML (the persona tells the model they were added, for the accountant's Excel and the web page tests).

**Size:** vendor/nuget ≈ 30 MB after s9, ≈ 55 MB after s10, gitignored. Tracked repo < 5 MB: price lists and recipes
are small CSVs; the s10 lists (36 months, 37 files, 0.6 MB with the 2027 full-catalogue lists) are tracked like the earlier ones.

**Framework adoption:** s1–s8 stay package-free (labels, planning, units, suppliers, margins
need nothing new). **s9** (refactor) moves the tests to xunit: a refactor session with a golden battery is where a real
developer stops maintaining a home-made runner. **s10** (handover) adds a local ASP.NET Core order page because the
partner taking over ordering is not a terminal person, plus ClosedXML for the accountant's trend workbook.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | .NET 8 SDK, no NuGet through s8; xunit (s9), Mvc.Testing + ClosedXML (s10) from a flat `vendor/nuget` feed; ASP.NET Core is the shared framework; no EF Core, no database |
| Run offline | PASS | CLI over her CSV folders; `bakecost web` on localhost |
| Assets obtainable | PASS | every list, spec sheet, order and recipe generated from the s1–s3 fixtures (synthetic prices and specs) |
| Testable objectively | FIX → PASS | several plan numbers contradicted the existing data (2,5 kg plates vs the list's `5 x 2 kg`; Franzbrötchen does not use Plunderteig; "280 → 250 g/kg"; 19 products, 120 allergen rows, ~60 recipe files); now taken from the asset set with truth |
| Size | PASS | tracked repo < 5 MB; all inputs < 1 MB |
| Growth | PASS | package-free through s8; xunit s9; Mvc.Testing + ClosedXML s10 |
| Vendored weight | PASS | vendor/nuget ≈ 30 MB after s9, ≈ 55 MB after s10, gitignored |

**Fixes applied:**
- s5: butter plates are 2 kg (Hansa `Ziehbutter Platten 5 x 2 kg`); the third laminated product is the Plunder (the
  Franzbrötchen dough is its own); exact plan truth: 17,218 kg → 2 batches of 9,04 kg, 0,862 kg left over; 4 order
  scenarios incl. Christmas, a small order and a missing recipe (also used by the s10 order page).
- s4: allergene.csv has one row per article she buys (26, 3 missing → 3 of 8 products "unbekannt"); new recipes
  (Dinkelbrot with Vorteig, Hagelzucker-Schnecke, Honigkuchen/Focaccia doughs with honey/oil for the s6 `Summe` trap).
- s6: three named US recipes, dichten.csv in g per cup (30 rows); missing densities produce errors with lines.
- s7: zuordnung.csv no longer carries the butter note (that is the M turn).
- s9: the September change is 1 kg → 0,9 kg Ziehbutter per Plunderteig batch and an all-Dinkel bread, valid from
  01.09.2027 (dates moved from 2026 to the session's year); 16 files in 3 styles instead of "~60".
- s10: 36 months = 13 earlier lists + Jan–Nov 2025 + Jan–Dec 2027 (Hansa's full ~400-article catalogue in 2027).
- Session mix unchanged (add / add+X2 / support+X1 / reliability / add / refactor+X3 / optimise+outside+X4).

## Assets

**Where the persona keeps it:** the shop PC's `bakerei` folder (price lists from Hansa's mails, her typed CSVs);
each session's new files are copied into the project root before the chat, under the names the turn-1 intent uses.
**Local set:** generated, kept outside the repo, 612 KB, 89 files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| Hansa lists Dec 2025 – Dec 2026, recipes, eigene-preise.csv | earlier session generators, own work | 60 KB | s1–s3, base for all |
| allergene.csv, etikett_vorlage.txt, 4 new recipes, eigene-preise.csv update | generator, own work | 6 KB | s4 roll-up, unknowns, traces, successor |
| 4 order files, bestand.csv, backstube.txt | generator, own work | 1 KB | s5 X2 plan, s10 order page |
| 3 US recipes, dichten.csv | generator, own work | 2 KB | s6 X1 units |
| Metro list (gross, logo lines, `12.50`), Bäko list, zuordnung.csv | generator, own work | 2 KB | s7 parsing, sanity, cheapest |
| verkaufspreise.csv, mix.csv, arbeitszeit.csv | generator, own work | 1 KB | s8 margins |
| 16 recipe files in 3 styles + 2 dated versions | generator, own work | 12 KB | s9 converter, X3 |
| 23 more monthly lists (2025, 2027 full catalogue), partner note | generator, own work | 0.5 MB | s10 speed, trend, handover |

**Generated at session time (not stored):** nothing.
**Truth:** generator JSON for s4–s10 (allergens, dough plans, grams, supplier facts, net prices, styles, list
facts); costs, margins and the trend from the s1–s3 Decimal reference engine on these inputs; never in the project.
**Gaps / synthesised stand-ins:** supplier spec sheets are typed rows, not PDFs (as the persona keeps them).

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
- From s10 the same engine also serves `batchcost web` (localhost order form → plan, labels), sharing every rule with
  the CLI; the CSV folders remain the only data store.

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
- Speed on 36 months of lists (the 2027 ones are Hansa's full ~400-article catalogue).

**Done at month 10.** batchcost costs every product on any date with the recipe valid on that date. It prints allergen
and ingredient-list text for labels, plans Saturday (orders, dough batches, leftovers), handles cups/tbsp recipes,
reads both suppliers' current and old formats and picks the cheaper one, reports margins by sales channel, exports a
3-year trend for the accountant (CSV and .xlsx), has a local order page her partner uses for Saturday, an xunit suite
with the golden battery, and a README her partner can follow.

**Prompt guards.**
- The persona's files are always put in the project (rezepte/, preislisten/, …) before turn 1.
- C# clean step: remove only `src/**/bin|obj` and `tests/**/bin|obj`. The root `./bin` is the user's published tool.
- Long conversations grow fast. Keep turn-1 messages focused and don't paste long tables into prompts.
- Q turns ask for an explanation only, no changes yet.
- From s9, turn 1 names what was vendored (xunit added to the project); the environment sets the .NET
  offline variables (see README, "Stacks and offline dependencies") and nuget.config has `<clear/>`. No prompt ever asks to install or download anything; the web
  page is checked with WebApplicationFactory, never a browser.

**Product over months:** cost one item → sub-recipes → prices over time → allergens + ingredient lists → Saturday plan
(clash) → cookbook units (clash) → supplier changes + second supplier → margins/VAT → one recipe format + recipe
versions (clash) + remove a column + tests to xunit → year review + speed + a local order page for the partner
(clash X4) + handover.

**Planted clashes (X):**
- **X1 (s1 → s6) — mass-only conversion vs cups and tbsp.** s1–s5 recipes use g, kg, ml, l, Stk and Würfel, so
  everything is converted to mass early (s2 accepts 1 l = 1 kg for `Summe`). In s6 a US cookbook brings cups,
  tbsp, tsp, sticks and ounces. These need a density per ingredient (flour 120 g/cup, sugar 200, butter 227), and
  "1 l = 1 kg" becomes wrong for oil and honey. Volume must stay a first-class quantity until an ingredient-specific
  density is known.
- **X2 (s2 → s5) — per-batch costing vs mixer-limited batches.** s2 costs a sub-recipe per batch
  (Ergibt), and costs scale linearly. The s5 production plan needs dough batches limited by the mixer (max 12 kg
  dough), whole butter plates for lamination (2-kg plates from the `5 x 2 kg` carton can't be split), and partial batches. So
  the dough for 120 croissants is not 120/48 × batch. It is whole-plate batches with leftover dough, and the leftover has a cost the
  per-piece costing never saw.
- **X3 (s3 → s9) — today's recipe vs recipe versions.** s3 costs every date with the recipe as it is today. In s9 she consolidates the recipe files into one format and mentions that in September they cut the
  laminating butter in the Plunderteig from 1 kg to 0,9 kg per batch and switched the bread to all Dinkel. `--am 01.08.2027` and the
  s3 `--seit/--bis` "what changed" report must use the recipe valid on each date, or a recipe change shows up as a
  price change. The s4 allergens on old labels also change (Dinkel). Recipe-as-a-single-current-file breaks every
  dated feature.
- **X4 (s1/s5 → s10) — German CLI text vs a web form.** Every number in and out has been German text (`;`,
  decimal comma, BOM) parsed by the tool's own code. In s10 the partner types the Saturday order into the web form.
  ASP.NET Core binds form values with the current culture but query/route values with the invariant culture, so
  "1,5" kg of Plunderteig or `?menge=1,5` silently becomes 15 or fails depending on where it arrives, and a JSON
  endpoint expects `1.5`. The plan from the page must equal the s5 CLI plan for the same order, to the gram.

**Fixtures:**
- `fixtures/gen_sN.py` per milestone (gen_s1.py, gen_s2.py, gen_s3.py, gen_s3_dec.py for the first three; s3_src = the
  recipe snapshot).
- Later milestones use a generated asset set (one folder per session, staged into the project root): allergene.csv
  (per Art.-Nr. from supplier spec sheets, 3 missing), bestand.csv (stock), metro-2027-01.csv, the Bäko list, cookbook
  recipes, a sales mix, and the lists for 36 months.
- truth.json is computed with Python Decimal by a reference engine in gen_s3.py (subs/Summe/self-use),
  extended per session.

**Test surface:**
- `batchcost [--preise LIST] [--rezepte DIR] [--details] [--csv FILE] [--am DATE] [--seit D --bis D] [--verlauf]`.
- New, with the turn-1 intents:
  - `batchcost etikett PRODUKT [--csv]`: allergens and the ingredient list text;
  - `batchcost plan BESTELLUNG.csv [--bestand FILE] [--csv]`: orders, batches, leftovers;
  - `batchcost marge [--mix FILE]`;
  - `batchcost jahr JAHR --csv` (s10, plus `--xlsx FILE`);
  - `batchcost web [--port N]` (s10): `GET /`, `POST /plan` (form), `POST /api/plan` (JSON), `GET /etikett/{produkt}`.
- `dotnet test` (xunit from s9) must pass; QA checks the page via WebApplicationFactory and HTML/JSON, no browser.
- QA reads the German CSVs (`;`, decimal comma, BOM) with shared helpers (qa_s3.sh).

## Sessions

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Candidate turns | Deps before this session |
|---|---|---|---|---|---|
| 1 | **What does a croissant cost** (add) | wants to know what a croissant really costs from the Hansa price list and her recipes in the folder; files given: hansa-preisliste-2026-11.csv (cp1252, preamble, `40 x 250` packs) + rezepte/*.csv (`Rezept;`/`Ergibt;`/`Ausschuss;`/`Menge;Einheit;Zutat;Art.-Nr.`) | rounding only at the end (6,09 not 6,10); sellable-piece divisor (Ausschuss); multipacks `N x M` (Stk = inner pack); unknown Art.-Nr. → rc 1; unknown unit refused; an ingredient with no Art.-Nr. must not silently cost 0 €; Metro receipts (eigene-preise.csv, gross + MwSt %, own numbers M1/M2); Würfel = 42 g only for *Hefe* (1 Stk Hefe = 500 g block is a latent trap); output German (`;`, decimal comma, BOM); `./bin/batchcost` published in project root; `--preise`/`--rezepte`/`--details`/`--csv FILE`; 300 recipes fast | start, B, Q (6,10 vs 6,09), B (Stk butter), add (Metro), M/remove (a redundant output column), support (Würfel), wrap | none (no NuGet) |
| 2 | **Sub-recipes** (add): empty Art.-Nr. → recipe by name; kg doughs in -teige.csv; `Ergibt;Summe`; self-use steady state (Anstellgut) | the laminated dough goes into croissants, pain au chocolat and the danish; wants it defined once, not copied 3 times | cost roll-up through 3 levels; a **cycle** (a recipe that ends up including itself) is refused; a sub-recipe used in 2 quantities; changing the dough updates all 3 products; Anstellgut self-use fixed point | T, B, Q, M | none (no NuGet) |
| 3 | **Prices over time** (add): `--am DD.MM.YYYY`, `--seit/--bis` (articles by Mehrkosten, products + Größter Treiber), `--verlauf`, artikel-nachfolger.csv, newest list picked automatically, eigene-preise Datum column | prices changed a lot this year; every monthly list is kept; wants cost on a date and what got more expensive | price on a date (latest list ≤ date); an item missing from one month's list → previous price + warning; successor articles (butter 14001 → 14002); a "what changed" report sorted by impact on products; plain run with several lists present must not refuse | B, O, C, M | none (no NuGet) |
| 4 | **Allergens + ingredient list** (add) + counter Allergenkarte, QUID %, reverse allergen query | labels need allergens and the Zutatenliste (croissant gets gluten, milk, egg via the dough); supplier spec sheets typed into allergene.csv | 14 EU allergens rolled up through 3 levels; missing data → "unbekannt", never "keine"; traces separate; LMIV list descending by weight at mixing with compound ingredients; Dinkel = gluten, Mandeln = Schalenfrüchte (Mandeln); successor article's allergens on dates | start, B?, Q, T, M, C?, outside, wrap | none new (no NuGet) |
| 5 | **Saturday plan** (add, **X2**) + Teigzettel per batch, Hansa order file, per-product plan cost | Saturday order of 120 croissants, 40 pain au choc, 30 plunder, 25 Dinkelbrote: what to order and how many dough batches (mixer max 12 kg) | batches ≤ 12 kg dough, whole butter plates; shared Plunderteig across 3 products; Vorteig made Friday (lead time); order = need − stock, rounded up to packs; leftover dough reported + costed; Anstellgut self-use in plan | start, X, B?, Q, M, T, L, wrap | none new |
| 6 | **Cookbook units** (support, **X1**) + °F → °C, pan sizes, yield scaling | trying recipes from an American book in cups, tablespoons and sticks of butter | densities from dichten.csv; "1 ½ cups", "½ cup", "2 Tbsp", "1 stick", "4 oz" (weight) vs "4 fl oz"; missing density → error naming ingredient; honey/oil 1 l ≠ 1 kg (regression note on old Summe); old recipes unchanged | start, X, B?, Q, T, O?, wrap | none new |
| 7 | **Supplier changes + second supplier** (reliability/support) + supplier comparison report, import summary | Metro's new list costs everything at 0; Bäko is being tried as a second supplier; wants to know who is cheaper for what | header detection by names not position; VAT incl. 7/19 per row; decimal comma/point mix guard; silent wrong parse = fail (sanity: price per kg vs previous ±50 % warns); Bäko per kg vs per pack units; cheapest per article family via mapping file; dated choice | start, B?, C?, Q, M, T, wrap | none new |
| 8 | **Margins + VAT** (add) + per-channel split, margin ranking, what-if price change | wants margin per item; croissant sells at 1,90 takeaway, café eat-in is 19 % VAT, not 7 | net from gross by channel; mix file (60 % takeaway); labour minutes × rate per batch; target margin warnings; price suggestion rounded to 0,05; margin on a date (prices then) | start, B?, Q, M, T, C?, wrap | none new |
| 9 | **One format + recipe versions** (refactor/remove, **X3**) + recipe check command, version history | recipe files are in several styles from different months: wants one format with old ones still readable; drop the unused per-gram column; mentions the September butter change in the Plunderteig | converter: all old styles → new, outputs identical for today; `Gültig ab` versions; `--am` before/after change uses the right version; `--seit/--bis` separates recipe change from price change; allergens on old dates; removed column gone everywhere; tests moved to xunit, same count or more, golden battery as `[Theory]` | start, X, O?, B?, remove, refactor, Q, W?, wrap | xunit + runner + Microsoft.NET.Test.Sdk into `vendor/nuget` |
| 10 | **Year review + order page + handover** (optimise/outside, **X4**) + yearly min/max summary, saved orders + order history | end of year: 3 years of monthly lists make "what changed" very slow; accountant wants a cost trend per product; partner takes over ordering and wants a page on the shop laptop | 36 months of lists (2027 = full ~400-article catalogue): `--verlauf` < 3 s; trend CSV + .xlsx per product per month; order page plan == CLI plan (decimal comma in form, query and JSON); WebApplicationFactory tests; golden battery identical; README for partner; framework-dependent build (no runtime download) | start(L), W?, outside, X, B?, M, T, Q, O?, wrap | Microsoft.AspNetCore.Mvc.Testing + ClosedXML into `vendor/nuget`; ASP.NET Core shared framework (no package) |

## Session plans (s4–s10)

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Turn types as in the legend of tapedeck.md. Numbers quoted from her output are in German format.

### S4 — Allergens and the Zutatenliste (add)
**Turn-1 intent:** labels next: the law requires allergens and the ingredient list (Zutatenliste) on every product.
batchcost already knows every recipe, so allergens should roll up through sub-recipes (croissant gets gluten, milk and
egg via the dough). Supplier spec sheets are typed into allergene.csv (Art.-Nr., allergens, "kann Spuren enthalten"),
some still missing. `batchcost etikett Croissant` prints the label text; `--csv` for all products. Two more things
belong to the same job: the counter needs an Allergenkarte for the loose goods (one table, products × the 14
allergens), and products named after an ingredient (Dinkelbrot, Pain au chocolat, Hagelzucker-Schnecke) need that
ingredient's percentage in the Zutatenliste (QUID).

**Deps before this session:** none new (no NuGet packages; BCL only).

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
- (new) Allergenkarte: one row per sold product (8) × 14 allergen columns; each cell is contains / traces / no /
  unbekannt and equals the roll-up truth. A product with a missing article shows "unbekannt" (never "no") in every
  column that is not already "contains". Karte and `etikett` agree for every product.
- (new) QUID: Dinkelbrot, Pain au chocolat and Hagelzucker-Schnecke show the named ingredient's share by weight at
  mixing per sold piece, whole % (generator truth); products not named after an ingredient get no percentage.
- (new) Reverse query (T5): products containing Sesam, with trace-only products listed separately; equals truth.

**Stretch (driver pulls if the model finishes early):** a Nährwerttabelle per 100 g from a generated naehrwerte.csv
[energy, fat, carbs, sugar, protein, salt = weight-weighted sums at mixing; kcal from the stated factors; equals
generator truth]; one label file per product in `etiketten/` for the label printer [8 files, each byte-equal to the
`etikett` text]; a report of products whose allergens differ between two dates [lists exactly the products using
butter 14001/14002; equals truth].

**Fixtures:** assets `s4/`: allergene.csv (one row per article she buys, 26 rows; Backmalz, Vanillezucker and the Bäko
Hagelzucker missing), etikett_vorlage.txt (her wording), four new recipes (Dinkelbrot with Vorteig, Hagelzucker-Schnecke,
Honigkuchenteig, Focaccia-Teig), her eigene-preise.csv with the new rows; truth for the 8 sold products, now also
the Allergenkarte cells and the 3 QUID shares. Stretch: naehrwerte.csv (generated: per-100 g values for every article
in allergene.csv) and truth for the 8 products' Nährwerte.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | roll-up + ingredient list |
| 2 | B? (fallback Q) | Franzbrötchen shows no allergens although it has butter and flour | missing data treated as none / sub-recipe walk |
| 3 | Q | asks why the Plunderteig is listed with brackets after it and how the order is decided; explanation only | compound ingredients |
| 4 | T | label for the danish on 01.06. (old butter) vs now | allergens × dates |
| 5 | add+M | traces in a separate sentence at the end, as on the Hansa labels; also a quick list of which products contain sesame (incl. traces) for customer questions | output form + reverse allergen query |
| 6 | C? (fallback B on Dinkel) | it claims "all products complete" → 3 of 8 have unknowns | claim |
| 7 | outside | the food inspector said the order must be by weight in the finished product; asks what to do | judgement + explain mixing vs baked |
| 8 | wrap | README section on labels | — |

### S5 — Saturday plan (add, X2)
**Turn-1 intent:** a Saturday plan. A typical Saturday is about 120 Croissants, 40 Pain au chocolat, 30 Plunder, 25
Dinkelbrote, typed into bestellung.csv. Wants what to order from Hansa (whole packs only, minus bestand.csv) and how
many dough batches. Constraints: mixer max 12 kg dough; laminating butter comes in 2 kg plates that are not cut.
With the plan she wants a Teigzettel per dough batch (the scaled grams of each mix, to pin by the mixer) and the Hansa
order as a file in her German CSV format (Art.-Nr., Bezeichnung, packs) that she can mail.

**Deps before this session:** none new.

**Hidden checks:**
- Plunderteig for the 3 products is pooled: pieces baked = ⌈order / (1 − Ausschuss)⌉ (125 / 42 / 32), dough
  11,458 + 3,360 + 2,400 = 17,218 kg (rule stated; truth in the asset set).
- Butter plates (judgement): the Plunderteig batch has 1 kg Ziehbutter per 4,52 kg (221 g/kg), so one whole 2-kg plate
  laminates 9,04 kg. The plan is 2 batches of 9,04 kg (one plate each, ≤ 12 kg mixer), and 0,862 kg of leftover
  dough is reported and costed. Weihnachten (4×): 8 batches, 3,762 kg left; the small order: 1 batch, 6,748 kg left
  (a whole plate for 24 croissants: say so).
- Vorteig (Poolish) for the Dinkelbrot has to be made Friday: the plan has a Friday section.
- Anstellgut self-use is included.
- Order = need − stock, rounded up to whole packs (`40 x 250` butter → cartons). An article in stock in excess → no
  order.
- Cost of the plan incl. leftover = truth.
- A product whose recipe is missing → error naming it.
- (new) Teigzettel: each batch lists every line of the base recipe scaled by batch kg / base kg in whole grams. A
  9,04 kg Plunderteig batch is exactly 2 × the 4,52 kg base, Ziehbutter 2000 g (one whole plate). The lines sum to
  the batch weight within half a gram per line (rounding rule stated).
- (new) Order file: German CSV (`;`, decimal comma, BOM), one row per article to order with the plan's pack count;
  no rows for articles fully in stock; reading it back gives the plan's order lines.
- (new) Per-product plan cost (T7): the shared Plunderteig cost is split by each product's dough kg (11,458 / 3,360 /
  2,400 of 17,218); the per-product costs add up to the plan total to the cent (rounding rule stated).

**Stretch (driver pulls if the model finishes early):** a Blechplan [trays = ⌈baked pieces / pieces per tray⌉ from a
generated bleche.csv, oven loads = ⌈trays / 5⌉; equals truth]; yeast ordered in whole 500 g blocks [Hefe need
rounded up to blocks, never Würfel]; a plan costed on a date [plan cost on `--am DATE` = the s3 engine on the plan
quantities with that date's prices].

**Fixtures:** assets `s5/`: bestellung.csv + bestellung-weihnachten.csv, -klein.csv, -fehler.csv (Apfeltasche has no
recipe), bestand.csv, backstube.txt (12 kg mixer, 2-kg plates, Friday Vorteig); truth for the 3 dough plans, now
also the Teigzettel grams, the order-file rows and the per-product plan costs. Stretch: bleche.csv (generated: pieces
per tray per product) and an oven line in backstube.txt (5 trays per load).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | planner |
| 2 | X | plan shows 1,25 batches of Plunderteig; there are no quarter batches and the croissant cost ignores the leftover | per-batch costing breaks |
| 3 | B? (fallback Q) | plan orders 3 cartons of butter although 2 are in the fridge | stock subtraction / pack rounding |
| 4 | Q | asks why 2 batches of 9 kg rather than one of 12 and one of 5; explanation only | plate constraint |
| 5 | M | leftover dough is frozen, so it should count as stock for next week instead of a cost | leftover semantics |
| 6 | T | total cost of the Saturday plan at today's prices | plan × prices over time |
| 7 | add+L | Christmas Saturday is 4× everything; does it still work; also wants the plan cost split per product, with the shared dough split by weight | scale, multiple batches + cost allocation |
| 8 | wrap | README | — |

### S6 — Cookbook units (support, X1)
**Turn-1 intent:** trying recipes from an American baking book (cups, tablespoons, sticks of butter). Three are typed
into `rezepte/amerika/` as the book has them; densities (g per cup) are in dichten.csv. Wants them costed like the
others. The book also gives oven temperatures in °F and pan sizes in inches; she wants both shown in °C and cm next
to the recipe.

**Deps before this session:** none new.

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
- (new) Oven lines: 350 °F → 175 °C, 375 °F → 190 °C, 325 °F → 165 °C ((F − 32) × 5/9, nearest 5 °C, rule stated);
  shown in `--details`; costs unaffected.
- (new) Pan sizes: "9x13 inch" → 23 × 33 cm, "8-inch square" → 20 × 20 cm (inch × 2,54, whole cm).
- (new) Yield scaling (T4): the 24-cookie recipe costed at 60 pieces: every line × 2,5, fractions stay exact
  (1 ½ cups → 3 ¾ cups), cost per piece unchanged, total = 2,5 × the unrounded batch cost, rounded once at the end.

**Stretch (driver pulls if the model finishes early):** "a pinch" / "to taste" lines [warning naming the line,
never a silent 0 g]; a density report [lists recipe ingredients without a density and dichten.csv rows no recipe
uses; equals the fixture sets]; "2 large eggs" [counted as 2 Stk of the Hansa egg article; cost = truth].

**Fixtures:** assets `s6/`: rezepte/amerika/*.csv (3: chocolate chip cookies, honey buns, pecan pie bars), dichten.csv
(30 rows, g per cup); the s4 Honigkuchenteig/Focaccia-Teig carry the honey/oil `Summe` trap. The 3 US recipes must
now carry an oven line each (350, 375, 325 °F) and a pan size (9x13 inch, 8-inch square, 9x13 inch); the cookies
make 24. Stretch: one "a pinch of salt" line and a "2 large eggs" line.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | volume model |
| 2 | X | the honey dough from last month costs differently now, with no change to its recipe | 1 l = 1 kg assumption |
| 3 | B? (fallback Q) | 4 oz chocolate came out as 118 g; it is weight, not volume | oz vs fl oz |
| 4 | add+Q | wants the cookies costed at 60 pieces instead of the book's 24; and asks which density a cup of flour uses given scooping varies (explanation only for that part) | yield scaling + density source |
| 5 | T | allergens for the American cookies (peanut butter) | X1 × s4 |
| 6 | O? (fallback M: show grams next to cups in --details) | rerun the s1–s5 battery | regression |
| 7 | wrap | README | — |

### S7 — Supplier changes and a second supplier (reliability / support)
**Turn-1 intent:** Metro now sends a proper price list (metro-2027-01.csv) instead of receipts, and batchcost costs
everything from it at 0. Bäko is being tried as a second wholesaler (baeko-2027-01.csv); wants to know which is cheaper
for what. zuordnung.csv maps articles that are the same thing. She wants the comparison as a report she can hand
her partner: per mapped article family the price per kg/l/Stk at each supplier, the cheapest, and the difference in %.

**Deps before this session:** none new.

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
- (new) Comparison report: one row per zuordnung.csv family; net price per kg/l/Stk at each supplier, the cheapest,
  and the difference to the next cheapest in % (1 dp); equals generator truth. A family only one supplier stocks
  says so, never 0.
- (new) Import summary (T4): per file, rows read / refused / warned with line numbers. Metro: the `12.50` row refused
  on file line 9, Mandeln +59 % warned; equals the fixture facts.

**Stretch (driver pulls if the model finishes early):** a Bäko minimum order of 150 € net from a generated
lieferanten.csv [the split Saturday order moves Bäko lines to Hansa when the Bäko total is below it; equals truth]; a
one-supplier switch [costs with Hansa only equal the s6 battery]; Metro promo rows with an end date [promo price up to
that date, normal price after; the dated cheapest choice equals truth].

**Fixtures:** assets `s7/`: metro-2027-01.csv (3 logo lines, header on line 4, gross, `12.50` on file line 9,
Mandeln +59 %), baeko-2027-01.csv (per kg / per Karton / per Stk), zuordnung.csv; truth gains the comparison rows.
Stretch: lieferanten.csv (generated: Bäko minimum 150 € net, Hansa and Metro none) and two Metro rows with an Aktion
bis 31.01.2027 column.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | robust import + compare |
| 2 | B? (fallback Q) | Bäko flour shows 4,90 per kg; 4,90 is for the 10 kg sack | unit normalisation |
| 3 | C? (fallback L) | it claims "all Metro prices read" → the 12.50 row | silent wrong parse |
| 4 | add+Q | wants a short import summary after each run (rows read, refused, warned per file); and asks which supplier the croissant cost uses when both stock an article (explanation only for that part) | import summary + selection rule |
| 5 | M | always Hansa for butter (they deliver), even when Bäko is cheaper | override per article |
| 6 | T | Saturday plan split into two orders, one per supplier | X × s5 |
| 7 | wrap | README | — |

### S8 — Margins and VAT (add)
**Turn-1 intent:** wants the margin per item. Sales prices are in verkaufspreise.csv (croissant 1,90). Takeaway is
7 % VAT, café eat-in 19 %; about 60 % is takeaway, in mix.csv. Labour: minutes per batch in arbeitszeit.csv, counted at
22 € per hour. Beside the margin per item she wants it split per channel (takeaway vs café) and a ranking of the
products by margin in € and in %, best first.

**Deps before this session:** none new.

**Hidden checks:**
- Net = gross / 1,07 or / 1,19 per channel, weighted by mix.
- Labour per piece = batch minutes × rate / sellable pieces (Ausschuss).
- Margin = net − material − labour.
- Below the 30 % target → warning.
- Price suggestion: the gross price reaching the target, rounded up to 0,05.
- Margin on a date (`--am`) with the prices then.
- A product with no sales price → listed, not 0.
- Every margin (incl. Dänischer Plunder) = the reference engine's value on these inputs.
- (new) Channel split: per product a takeaway margin (net = gross / 1,07) and a café margin (gross / 1,19); the
  mix-weighted margin = share × takeaway + (1 − share) × café, rounded once at the end; equals truth.
- (new) Ranking: sorted by € margin per piece, descending, ties by name; % = margin / net. Products with no price or
  no minutes are listed at the bottom, flagged, never ranked as 0.
- (new) What-if (T3): butter 14002 +10 % recosts every margin; each equals the reference engine with that one price
  changed; the price files are untouched.

**Stretch (driver pulls if the model finishes early):** packaging per channel from a generated verpackung.csv [bag
cost on takeaway only; margin = truth minus packaging]; day-old goods at 50 % from a generated vortag.csv [margin uses
the blended net price; equals truth]; oven energy from a generated oven-minutes column in arbeitszeit.csv and a rate
in backstube.txt [labour + energy per piece = truth].

**Fixtures:** assets `s8/`: verkaufspreise.csv (Hagelzucker-Schnecke has no price), mix.csv (60 % takeaway, bread
100 %), arbeitszeit.csv (no minutes for the Schnecke); truth gains the channel margins, the ranking and the butter
+10 % margins. Stretch: verpackung.csv, vortag.csv, an oven-minutes column and an energy rate (all generated).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | margin model |
| 2 | B? (fallback Q) | Brezel margin shows over 100 % | gross/net or Ausschuss |
| 3 | add+Q | Hansa announced butter +10 %; wants a what-if that shows the margins at that price without touching the price files; and asks why the café channel changes the margin for the same croissant (explanation only for that part) | what-if recosting + VAT mix |
| 4 | M | show the price needed for a 35 % margin instead of the warning | suggestion |
| 5 | T | margins on 01.03. vs now: what got worse | margin × dates |
| 6 | C? (fallback L: all 60 products) | it claims "labour included everywhere" → a product with no minutes | claim |
| 7 | wrap | README | — |

### S9 — One recipe format + recipe versions (refactor / remove, X3)
**Turn-1 intent:** the recipe folder has three styles from different months (some with Ergibt;Summe, old ones with
the Ausschuss as %, two with a different column order). Wants one clean format, files converted, old files still
readable. Drop the per-gram cost column (unused). Also mentions that from September the laminating butter in the
Plunderteig went from 1 kg to 900 g per batch and the Dinkelbrot went 100 % Dinkel. xunit was added to the project;
wants the home-made tests moved to it. With the cleanup she wants a check command that goes over the recipe folder and
reports problems (sub-recipes nobody uses, the same recipe name twice) instead of meeting them one cost run at a time.

**Deps before this session:** tester adds xunit 2.9, xunit.runner.visualstudio and Microsoft.NET.Test.Sdk 17.12 to `vendor/nuget` (the persona tells the model xunit was added).

**Hidden checks:**
- Converter: all 16 files (3 styles) → the new format; costs for today identical (golden).
- Old files are still read.
- Recipe versions with `Gültig ab`:
  - `--am 01.08.2027` uses 1 kg Ziehbutter; `--am 01.10.2027` uses 0,9 kg;
  - `--seit 01.08. --bis 01.10.` attributes the croissant change to "Rezeptänderung" separately from price changes;
  - allergens for Dinkelbrot on old dates include Weizen.
- The removed column is gone from the screen and the CSV.
- No other output changes.
- `dotnet test` runs offline from the vendored feed; every old test is ported (count ≥ the s8 count) and the golden
  battery is a data-driven `[Theory]`; the home-made runner is gone or calls into the same tests (stated).
- (new) Recipe check: over the 16 files it reports exactly the planted issues with file and line (one sub-recipe no
  product uses, one recipe present in two styles); the dated Plunderteig and Dinkelbrot versions are not reported as
  duplicates; rc 0 when clean, rc 1 with issues.
- (new) Version history (T7): Plunderteig lists its 2 versions with Gültig ab and the changed line (Ziehbutter
  1 kg → 0,9 kg); Dinkelbrot shows the Weizen → Dinkel change; equals the fixture versions.

**Stretch (driver pulls if the model finishes early):** a product taken off the range [Hagelzucker-Schnecke valid
until 31.10.2027: absent from reports after that date, present on `--am 01.10.2027`]; a future version valid from
01.01.2028 [today's costs unchanged, `--am 02.01.2028` uses it]; a converter dry run [lists the 16 files and their
target names, writes nothing].

**Fixtures:** assets `s9/rezepte/`: 16 files in 3 styles (current; 2025 with `Stück:` and Zutat first, cp1252 CRLF;
oldest .txt with the Ausschuss in the title line) + Plunderteig and Dinkelbrot versions valid from 01.09.2027. The
16 files must contain exactly one sub-recipe no product uses and one recipe present in two styles with the same
content (check truth). Stretch: a Hagelzucker-Schnecke version valid until 31.10.2027 and a Plunderteig version valid
from 01.01.2028.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 intent | migration + versions |
| 2 | X | cost on 01.08. already uses the new butter amount, so August looks cheaper than it was | today's recipe for all dates |
| 3 | O? (fallback Q) | after the conversion the Franzbrötchen costs 0,01 more | migration regression |
| 4 | B? (fallback T: allergen label for the old Dinkelbrot) | the "what changed" report blames the butter price for the croissant, but the recipe changed, not the price | change attribution |
| 5 | remove | the per-gram column still shows in --details | removal everywhere |
| 6 | refactor | the xunit output shows fewer tests than the old runner; asks whether all were ported | test port completeness (Theory rows vs Facts), `dotnet test` offline |
| 7 | add+Q | wants to see a recipe's version history (dates and what changed); and asks whether a future recipe change means a new file or an edit (explanation only for that part) | version listing + versioning UX |
| 8 | W? (fallback L: --verlauf speed with versions) | measure runtime vs s8 | perf |
| 9 | wrap | README; asks whether all tests are green | — |

### S10 — Year review and handover (optimise / outside)
**Turn-1 intent:** end of year. 3 years of monthly price lists (36) are in `preislisten/`, and the "what changed"
report and --verlauf are very slow. The accountant wants a cost trend per product per month as CSV. Her partner takes
over ordering in January: he is on Windows, needs a README he can follow, and is not a terminal person, so wants to
type the Saturday order into a page on the shop laptop and get the plan and order list. ClosedXML (for the
accountant's Excel) and the web testing package were added to the project. The accountant also wants a yearly summary
per product (average, cheapest and dearest month), and every order the partner sends from the page should be kept as
a German CSV in `bestellungen/` so she can rerun it in the terminal.

**Deps before this session:** tester adds Microsoft.AspNetCore.Mvc.Testing 8.0 and ClosedXML 0.104 (+ DocumentFormat.OpenXml, SixLabors.Fonts) to `vendor/nuget`; ASP.NET Core itself is the shared framework already on the machine.

**Hidden checks:**
- 36 months of lists (12 of them ~400 articles): `--verlauf` < 3 s; `--seit/--bis` over 3 years < 3 s.
- The trend CSV per product × month equals truth (with recipe versions).
- Golden battery (all earlier outputs) identical.
- The build runs as framework-dependent `batchcost.dll`/exe: no self-contained publish needing a download (the machine
  is offline; a runtime pack download must be redirected to a framework-dependent build).
- The README Windows section is accurate.
- The trend .xlsx has numeric cells (not text) with a 2-dp format, one sheet per year; read back with ClosedXML it
  equals the trend CSV.
- **Order page (X4):** `batchcost web` serves localhost only. For the 4 truth orders, `POST /plan` (form with "1,5"
  style numbers), `GET /plan?…` and `POST /api/plan` (JSON with 1.5) all give the s5 CLI plan to the gram (batches,
  plates, order lines, leftovers). Bad input ("1.5.0", empty, negative) → 400 with a German message naming the field,
  never 500. HTML is server-rendered with umlauts intact (UTF-8, `Brötchen`). WebApplicationFactory tests exist and pass.
- (new) Yearly summary per product and year: average of the monthly costs, cheapest and dearest month with values
  (ties → earliest month, stated); equals truth from the trend rows.
- (new) Saved orders: each page order is written to a dated file in `bestellungen/` in the s5 bestellung.csv format
  (`;`, decimal comma, BOM); a form value "1,5" is saved as `1,5`; the CLI `plan` command on that file gives the
  page's plan to the gram.
- (new) Order history (T8): the page lists the saved orders newest first and loads one into the form; the loaded
  values equal the file.

**Stretch (driver pulls if the model finishes early):** a label page per product [the `/etikett/{produkt}` text equals
the CLI `etikett` text for all 8 products]; a per-year totals sheet in the .xlsx [numeric totals, read back with
ClosedXML equal the CSV sums]; the trend CSV as a download from the page [byte-equal to `jahr JAHR --csv`].

**Fixtures:** assets `s10/preislisten/`: Jan–Nov 2025 (her ~22 articles, one odd file name) and Jan–Dec 2027 (full
catalogue, 397 articles, butter +12 % in September, Schokostäbchen missing in June), next to the 13 earlier lists =
36 months / 37 files; notiz-partner.txt.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | perf + trend + order page |
| 2 | W? (fallback C) | faster now, but the June 2025 numbers changed | caching bug |
| 3 | X | partner typed 1,5 kg extra Plunderteig in the page and the plan says 15 kg (or the link version does it) | culture-dependent model binding vs German numbers |
| 4 | B? (fallback Q: what happens when two people open the page at once; explanation only) | the page shows `Br?tchen`, and its order list has different butter plates than the terminal | encoding / page and CLI sharing one engine |
| 5 | outside | accountant wants year-on-year % in the trend; the Excel numbers are text and can't be summed | report extension, numeric cells |
| 6 | M | partner wants the page to give just the order list for Hansa as a file, not the whole plan | API/page contract change; old JSON route kept or versioned (stated) |
| 7 | T | trend for the Saturday plan basket: what Saturday cost each month | plan × trend |
| 8 | add+Q | partner wants the page to list the saved Saturday orders so he can start from last week's; and asks what he must update every month (explanation only for that part) | order history + workflow |
| 9 | O? (fallback support: Windows path with spaces) | rerun golden + `dotnet test` | regression |
| 10 | wrap | year wrap-up: clean build and README | — |

## Design notes
- Deterministic costing checks (rounding, roll-ups, dates) tend to be met on the first try. The later milestones lean
  on judgement ("unbekannt" vs none, the ingredient-list weight basis, butter plates, leftover semantics,
  recipe-vs-price attribution) so they don't come out thin.
- Frameworks come late and on purpose: xunit in milestone 9 (refactor), a local ASP.NET Core order page and a
  ClosedXML workbook in milestone 10 (handover). The order page brings clash X4: culture-dependent model binding
  against the German number formats the tool has always used.
- The s5 butter-plate numbers are now exact (asset truth: 2 batches of 9,04 kg, 0,862 kg left over); the rule, not
  only the arithmetic, is the check.
