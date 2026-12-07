# Green-field project catalogue — 50 product ideas

Fifty offline, testable software product ideas. Each one is planned as a product that grows over about ten months,
one milestone per month, from an empty folder to a maintained tool with a real user. Every idea comes with:
- a **persona**: a specific (fictional) person with a concrete problem and a reason existing tools don't fit;
- **product thinking**: the data model, the hard technical cores, how the product grows and what "done at month 10"
  looks like;
- a **roadmap of about ten milestones** (add, support, optimise, reliability, remove, refactor), each with hidden checks and traps;
- **2–3 planted design clashes** (`X1`–`X3`): a natural early design that a later requirement genuinely breaks;
- **fixtures and truth**: how test inputs and exact expected outputs are generated offline;
- **7–10 planned conversational turns per milestone**: what the user says, in their own voice, and what each turn
  is meant to probe.

Everything is designed to run offline with the language's standard library only.

## How an idea file is laid out

Each `<slug>.md` file follows the same order (see [tapedeck.md](tapedeck.md) for a full example):
1. **Header**: name, language, domain, depth, score and toolchain.
2. **Persona** and **why not an existing tool**.
3. **Product thinking**: data model, cores, growth over months, done at month 10, prompt guards.
4. **Roadmap**: one table row per milestone — theme, turn-1 sketch, hidden checks and traps, fixtures, turn mix.
5. **Session plans**: per milestone, the turn-1 ask, hidden checks, fixtures and a turn-by-turn plan using the
   turn-type legend (B bug · L limit · Q design question · M change of mind · O old thing broke · T two features
   together · C claim wrong · W fix made worse · X clash). Turns marked `B?`/`C?`/`O?`/`W?` are expected traps with a
   fallback, so a bug is never invented.

## Design principles

Deterministic hidden checks (parse this, compute that) are the easy part: a capable builder usually gets them right
first time. What actually goes wrong is *judgement*: decoy pairings, transfers that haven't arrived yet, tunnel
dropouts treated as pauses. Milestones can also turn out to be met before they are asked for. So every idea is built
around:
- **Several hard cores per product.** A codec, a solver, a parser with a real spec, or an optimiser, so each milestone
  is hours of work across several files.
- **Messy real-world inputs** that need judgement (which copy wins, what is a duplicate, what a broken file means).
- **Scale steps** with timing and memory budgets.
- **2–3 strong planted clashes**, where the natural early design really breaks (a type, an identity, a resolution, a
  storage model). These are not just "add a column".
- **Turn plans that mark expected traps** as `B?/C?/O?/W?` with a fallback, so no bug is ever invented.

**Toolchains.** Most ideas use Go, Rust, C# (.NET 8), C/C++ or Python 3, standard library only and offline. A few need:
- Java 17 (4 ideas): invoicer, redline, gtfskit, timetabler.
- Kotlin (1 idea): vestlog.
- TypeScript (3 ideas): logbook, glucoscope, stitchery. These need Node ≥ 22.6, which runs .ts files without npm.
- Zig (1 idea): fwpack. Pin the version, because the std API drifts between releases.

## All 50

Depth = can it fill 10 meaty sessions (1–5). Score = depth + testability + offline + persona realism + right-sized
(each 1–5, max 25). Clashes: X = planted early design → later requirement that breaks it (details in each file).

| # | Name | One-line pitch | Lang | Domain | Persona | Depth | Score | Clashes (short) |
|---|---|---|---|---|---|---|---|---|
| 1 | [icsdiff](icsdiff.md) | list/diff/clash/free/merge recurring meetings across Google/Outlook/Apple .ics | Go | calendars / productivity | Maren, Berlin team lead with half the team in New York | 4 | 22 | X1 newest-copy-wins-whole merge (s4) vs per-field merge (s7); X2 UID = one meeting vs a Lotus Notes export reusing UIDs (s8); X3 embedded VTIMEZONE always wins vs stale Mexico City DST rules (s9) |
| 2 | [subshift](subshift.md) | re-time foreign subtitle tracks against a reference track | Go | media / film | film collector with foreign DVD/TV rips | 3→4 | 21 | X1 in-place time patching vs split/merge/renumber (s8); X2 pure time mapping vs cue pairing for dual-language (s9); X3 ms storage vs frame-exact MicroDVD (s5) |
| 3 | [bibmerge](bibmerge.md) | merge/dedupe BibTeX+RIS libraries with stable keys, fix \cite in .tex | Rust | research docs | ML/stats PhD student with a co-author | 4 | 22 | X1 stable keys vs rename-all-keys request (.tex, Sam's sections, choices must keep working); X2 choices store raw values vs tidy; X3 @string journals vs abbreviation list |
| 4 | [drillcheck](drillcheck.md) | PCB drill/outline/copper rule checker + panelisation | C++ | hardware / PCB | hardware engineer at a 10-person IoT board company | 4 | 22 | X1 tool size = hole size vs fab list + plating allowance, decided per file (s7); X2 single-board diff vs drillcheck's own transformed panels (s9); X3 hole-point spatial index vs copper areas (s8) |
| 5 | [recon](recon.md) | reconcile bank/card exports across banks and currencies | C# | personal finance | Berlin freelancer with Sparkasse/Amex/Revolut/Chase | 4 | 23 | X1 removals/hand categories keyed to rows vs Sparkasse format switch with 3 overlapping months (s8); X2 one category per transaction vs 60/40 business split (s10); X3 daily FX vs official monthly rates (s10) |
| 6 | [shoebox](shoebox.md) | family photo library dedupe + organiser | Go | media / home | parent in Graz merging laptops + phones | 4 | 22 | X1 EXIF time + pixels vs EXIF-stripped WhatsApp copies and zero-time videos (s6); X2 auto mode vs review-only xlsx the wife edits, old undo logs work (s7); X3 Linux-style targets vs shared exFAT drive (s8) |
| 7 | [batchcost](batchcost.md) | recipe costing + production planning for a bakery | C# | small business / food | co-owner of a two-person bakery in Hamburg | 4 | 23 | X1 mass-only units vs cups/densities (s6); X2 per-batch costing vs mixer-limited batches (s5); X3 today's recipe for every date vs recipe versions (s9) |
| 8 | [trailstat](trailstat.md) | GPS activity analyser for 8 years of exports | Python | sport / geo | trail runner in Innsbruck | 4 | 22 | X1 machine-zone weeks (TZ hint) vs local race days, checked under two process zones (s8); X2 file-name identity vs cache + renamed/moved archive (s7) |
| 9 | [pairings](pairings.md) | Swiss-system chess tournament manager | C++ | games / clubs | volunteer tournament director in Bielefeld | 4 | 22 | X1 player model vs team league (s8); X2 forfeit/bye-as-win vs FIDE 2023 unplayed-game rules (s4); X3 silent rating recompute vs correction list after a fixed result (s5) |
| 10 | [canlog](canlog.md) | CAN bus log decoder with DBC | Rust | hardware / automotive | test engineer at an e-bike startup in Leipzig | 3→4 | 21 | X1 one frame = one message vs ISO-TP multi-frame diagnostic transfers incl. CAN FD >4095 B (s7); X2 sample-and-hold vs only-on-change (s6); X3 windowed index start vs held values (s5) |
| 11 | [tapedeck](tapedeck.md) | lightweight local music player engine: bit-exact FLAC/MP3, gapless, CUE, ReplayGain, crossfade | C++ | media / audio | Rui, retired radio sound engineer in Lisbon, 40k tracks | 5 | 23 | int16 pipeline vs 24-bit + gain with bit-exact path; one decoder vs crossfade; path identity vs renames |
| 12 | [pixmill](pixmill.md) | image derivative maker with hand-written PNG/TIFF/JPEG codecs, colour management, zoom tiles | C# | media / archives | Ines, local-history society volunteer in Porto | 5 | 23 | 8-bit RGB vs 16-bit + ICC; whole image in memory vs 600 MP scans; orientation at decode vs tiles |
| 13 | [edlkit](edlkit.md) | EDL/XML conform: archive pull lists, change lists, cue sheets, write-back | Python | media / post-production | Callum, assistant editor at a Glasgow doc house | 4 | 23 | one frame rate vs mixed-rate sources; event list vs multi-track timeline |
| 14 | [vestlog](vestlog.md) | RSU/ESPP tax-lot tracker with wash sales and Irish CGT | Kotlin | personal finance | Priya, engineer moved Seattle → Dublin | 4 | 23 | immutable FIFO lots vs wash-sale adjustments; one matching regime vs US + Irish at once; per-broker lots vs transfers |
| 15 | [invoicer](invoicer.md) | invoices with own PDF writer, progress invoices, XRechnung/ZUGFeRD, dunning | Java | small business | Anja, freelance architect in Cologne | 5 | 24 | per-line VAT rounding vs XRechnung document VAT; editable invoices vs immutable + Storno |
| 16 | [qpcr](qpcr.md) | qPCR analysis: Cq, efficiencies, ΔΔCq/Pfaffl, melt curves, multi-plate | Python | science / biology | Hana, plant-biology postdoc in Wageningen | 4 | 22 | per-plate threshold vs cross-plate calibration; 100 % efficiency vs Pfaffl + several references |
| 17 | [treebuild](treebuild.md) | phylogenetics: alignment, distances, NJ/UPGMA, bootstrap, ML, consensus | Rust | science / education | Tomás, biology teacher + master's student in Valdivia | 5 | 23 | ACGT strings vs IUPAC/protein; rooted binary tree vs unrooted multifurcating consensus |
| 18 | [vinemet](vinemet.md) | vineyard weather station QC, ET0, GDD, disease-risk models | Python | agriculture / science | Giulia, family vineyard in Trentino | 4 | 22 | naive local times vs UTC station + DST; daily summaries vs hourly wet periods |
| 19 | [spicelet](spicelet.md) | small SPICE: DC/AC/transient, diodes/BJTs, subcircuits | C++ | hardware / electronics | Ravi, makerspace electronics teacher in Pune | 5 | 23 | linear solve vs Newton; fixed step vs adaptive + breakpoints; real vs complex MNA |
| 20 | [framecalc](framecalc.md) | 2D frame analysis + Eurocode 5 timber checks | C# | structural engineering | Lena, master carpenter in the Allgäu | 5 | 24 | 1-D beam vs 2-D frame with axial; superposition vs tension-only nonlinearity |
| 21 | [sixtyfive](sixtyfive.md) | 6502 homebrew toolkit: assembler, emulator, devices, debugger | C | retro hardware | Kai, breadboard 6502 builder in Hamburg | 5 | 24 | instruction stepping vs cycle-exact IRQ timing; one-pass fixups vs size-changing forward refs |
| 22 | [fwpack](fwpack.md) | firmware image tool: HEX/SREC/ELF merge, CRC headers, size reports, delta patches | Zig | embedded | Mira, smart-lock firmware dev in Tallinn | 4 | 23 | flat image from 0 vs sparse address spaces; GNU map attribution vs lld/LTO |
| 23 | [redline](redline.md) | .docx compare → tracked-changes redline with clause summary | Java | docs / legal | Sofia, paralegal at a Madrid firm | 5 | 23 | flattened-text diff vs run-preserving redline; literal clause numbers vs numbering.xml |
| 24 | [mboxer](mboxer.md) | mail archive merge, dedupe, threading, search, subject-access export, erasure | Go | docs / ops | Thomas, charity IT volunteer in Utrecht | 5 | 23 | Message-ID identity vs Outlook EMLs; in-memory index vs persistent; append-only vs erasure |
| 25 | [slugline](slugline.md) | screenplay formatter (Fountain → PDF) with locked pages + production reports | Rust | docs / film | Noor, micro-budget producer in Bristol | 5 | 24 | renumber each render vs locked A-pages; single column vs dual dialogue; Letter vs A4 while locked |
| 26 | [csvsql](csvsql.md) | SQL engine over messy CSV files (joins, windows, 4 GB) | Rust | data / devtools | Elif, data journalist in Hamburg | 5 | 23 | early type inference vs late-messy columns; in-memory vs spilling; "" = NULL vs real NULLs |
| 27 | [zonecheck](zonecheck.md) | DNS zone file linter, diff, canonicaliser, reverse-zone generator | Go | ops | Bogdan, sysadmin at a small ISP in Cluj | 4 | 23 | names as strings vs case/escapes/IDN; one file one zone vs includes + views |
| 28 | [gtfskit](gtfskit.md) | GTFS timetables, validation, printed tables, RAPTOR journeys, feed diff | Java | transport / geo | Gwen, rural bus planner in north Wales | 5 | 23 | clock times vs >24:00 service days; weekly calendars vs exception-only; one stop order vs branches |
| 29 | [traverse](traverse.md) | land-survey computations: traverses, levelling, least squares, grid, volumes | Python | geo / surveying | Declan, surveyor in County Clare | 4 | 22 | per-traverse Bowditch vs network least squares; ground plane vs national grid |
| 30 | [logbook](logbook.md) | pilot logbook: roster import, night time, recency, EASA totals | TypeScript | aviation / sport | Chloé, airline FO + weekend instructor in Toulouse | 4 | 23 | local wall-clock vs UTC; one function per flight vs overlapping roles; endpoint night vs along route |
| 31 | [glucoscope](glucoscope.md) | CGM + pump data reports (TIR, AGP, IOB, patterns), reporting only | TypeScript | health | Daniel, parent of a T1D child in Ghent | 4 | 22 | local wall-clock keys vs DST/travel; one sensor stream vs overlapping sensors |
| 32 | [chiptime](chiptime.md) | race timing from RFID mat reads: results, splits, teams, relays, series | C# | sport / events | Yusuf, 2-person timing business in Leeds | 4 | 24 | one reader clock vs offset+drift; one person one time vs relays/laps; fixed bib=chip vs reassignment |
| 33 | [timetabler](timetabler.md) | school timetable generator with local search, cover, option blocks | Java | education | Mr. de Vries, timetabler at a Utrecht secondary | 5 | 21 | class-as-unit vs cross-class electives; from-scratch vs minimal change; one week vs A/B |
| 34 | [markscan](markscan.md) | OMR exam marking from scans: registration, bubbles, versions, item analysis | Python | education | Ana, statistics lecturer in Valencia | 5 | 23 | fixed coordinates vs registration; one key vs versions; binary items vs partial credit |
| 35 | [labelforge](labelforge.md) | barcode + label generator: EAN, GS1-128, QR, DataMatrix, ZPL/PDF sheets | Go | small manufacturing | Marta, cheese dairy production lead, Basque Country | 4 | 23 | 1-D bars vs 2-D matrix; set-B Code 128 vs optimal C + FNC1 in fixed width; mm vector vs printer dots |
| 36 | [nebenkosten](nebenkosten.md) | landlord utility-cost statements (BetrKV, HeizkostenV) | C# | property / small business | Herr Becker, two buildings in Leipzig | 4 | 24 | annual keys vs time-weighted tenancies; one building vs shared plant; calendar year vs Jun–May |
| 37 | [shelfmark](shelfmark.md) | village-library catalogue (MARC/UNIMARC) + circulation | Go | libraries / community | Brigitte, volunteer librarian in Alsace | 4 | 22 | flat MARC21 map vs canonical UNIMARC/MARC-8; one item per record vs copies; calendar days vs open days |
| 38 | [glyphpack](glyphpack.md) | font atlas generator: TTF/OTF parse, rasteriser, packing, BMFont, SDF | C++ | games / fonts | Lucía, indie dev in Montevideo | 5 | 22 | quadratic glyf vs cubic CFF; one page vs CJK multi-page; AA coverage vs pixel fonts |
| 39 | [stitchery](stitchery.md) | cross-stitch pattern maker: DMC matching, CIEDE2000, charts, PDF | TypeScript | crafts | Maureen, pattern seller in Dundee | 4 | 22 | one colour per cell vs fractional + backstitch; single threads vs blends |
| 40 | [kinfile](kinfile.md) | GEDCOM merge/check/report with date grammar + relationship calculator | Python | genealogy | Margaret, retired history teacher in Ontario | 5 | 23 | single date vs ranges/calendars; per-file xrefs vs cross-file merge; husband/wife vs partners/adoption |
| 41 | [sunsim](sunsim.md) | home PV + battery + dynamic tariff simulator | Go | energy | Kasper, homeowner near Aarhus | 4 | 23 | hourly vs 15-min; greedy vs look-ahead dispatch; naive days vs DST days |
| 42 | [fatrescue](fatrescue.md) | FAT/exFAT image reader + deleted-file recovery + carving | C | storage / repair | Oskar, repair shop in Gdańsk | 5 | 24 | FAT chains vs exFAT NoFatChain; contiguous recovery vs fragmented carving; ASCII names vs code pages |
| 43 | [abcbook](abcbook.md) | ABC tunebook: parse, MIDI, transpose, engrave SVG, find duplicate tunes | Go | music | Siobhán, trad session host in Galway | 5 | 23 | single voice vs multi-voice; written order vs unrolled performance |
| 44 | [pdfdesk](pdfdesk.md) | PDF toolkit: merge/split/Bates stamp/forms/extract, own inflate | C | docs / office | Ilse, notary office manager in Antwerp | 5 | 22 | classic xref vs object streams; unrotated stamping vs /Rotate+CropBox; naive copy vs form-field clashes |
| 45 | [routercam](routercam.md) | 2.5D CAM: DXF → profiles/pockets/tabs/nesting → G-code | C++ | maker / CNC | Ben, sign + cabinet shop in Vermont | 5 | 22 | flattened arcs vs true arcs; one part vs nesting; one tool vs rest machining |
| 46 | [kwic](kwic.md) | corpus concordancer: KWIC, collocations, keyness, indexed 200M words | Rust | linguistics | Amara, PhD student in Leeds | 4 | 22 | token string vs multi-attribute; scan vs index; case-fold vs variant tables |
| 47 | [decoplan](decoplan.md) | Bühlmann ZHL-16C deco planner + dive-log analysis (training tool) | Rust | sport / diving | Kemal, tech-diving instructor in Kaş | 4 | 22 | fixed gas fractions vs CCR setpoint; square segments vs sampled profiles |
| 48 | [sitecpm](sitecpm.md) | CPM scheduler with calendars, progress, levelling, MSPDI | C# | construction | Dragan, renovation site manager in Zagreb | 4 | 24 | one calendar vs per-activity + calendar-day lags; planned recompute vs out-of-sequence progress; unlimited vs levelled resources |
| 49 | [stackr](stackr.md) | deep-sky stacker: calibration, star registration, κσ stacking, Bayer | Rust | science / astro | Jonas, amateur astrophotographer in Brandenburg | 5 | 23 | translation vs similarity transforms; all-in-memory vs tiles; mono vs CFA-aware |
| 50 | [parlour](parlour.md) | interactive-fiction engine + story language for a school class | Python | games / education | Rosa, English teacher in Bologna | 5 | 23 | English-only parser vs Italian; mutable state vs snapshots across edits; verb handlers vs rule precedence |

**Language spread (ideas 11–50):**
- Python 7, Go 6, Rust 6, C# 5, C++ 4, Java 4, C 3, TypeScript 3, Kotlin 1, Zig 1.
- All 50: Go 9, Rust 8, Python 8, C# 7, C++ 6, Java 4, C 3, TypeScript 3, Kotlin 1, Zig 1.

**Domain spread:** media 4, finance/business 6, science 6, engineering 4, hardware/embedded 5, docs/text 6, games/sims
3, ops/devtools 3, geo/transport 3, health/sport 5, education 3, crafts/community 3. Several ideas sit in two domains.

## Ranked shortlist — top 15 of ideas 11–50

All use common toolchains. The ranking weighs: (a) truth that can be computed exactly or with a stated tolerance
offline; (b) judgement traps, since that is where builds actually go wrong; (c) clashes that really break the natural
design; (d) a persona whose follow-ups write themselves.

1. **tapedeck** (C++). The reference example of the format.
   - Bit-exact truth for free: FLAC's STREAMINFO MD5 checks every decode.
   - Three strong clashes: int16 → 24-bit, one decoder → crossfade, path → stable identity.
   - Every session has an audible symptom a person would report.
2. **csvsql** (Rust). Python's `sqlite3` is a ready oracle for every query.
   - Unlimited depth: joins, NULL logic, windows, spilling.
   - Messy government CSVs give real judgement (types, locales).
3. **sixtyfive** (C). Exact truth from a Python reference CPU.
   - The assembler's phase errors and cycle-exact IRQs are classic designs that break.
   - A hobbyist persona with concrete symptoms ("LCD shows garbage after the timer fires").
4. **nebenkosten** (C#). Every figure is an exact Decimal.
   - Legal rules with real judgement: vacancy, estimates, meter exchange.
   - Three clashes on time and allocation structure.
   - A persona who argues with tenants generates natural why-questions.
5. **slugline** (Rust). Pagination rules are a judgement-heavy layout engine.
   - Locked pages and A4-while-locked are excellent clashes.
   - Checks are exact: page breaks, scene numbers, eighths.
6. **fatrescue** (C). Truth comes from our own image writer.
   - Carving fragmented MP4s is real judgement.
   - exFAT's NoFatChain breaks the FAT-chain design.
   - The repair-shop persona brings a new "customer card" every session.
7. **sitecpm** (C#). CPM dates are exact.
   - Calendar-day lags, out-of-sequence progress and levelling are the classic places where scheduling software
     disagrees, which makes them good why-turns.
8. **spicelet** (C++). Analytic truth plus a Python reference.
   - Convergence is a real judgement core (gmin/source stepping, the "1m vs 1meg" trap).
   - Clean clashes: linear → Newton, fixed → adaptive step.
9. **pdfdesk** (C). Real-world PDFs are messy: xref streams, incremental updates, broken offsets.
   - Rotation-aware stamping clash.
   - The persona needs it to be correct because these are legal bundles.
10. **labelforge** (Go). Exact standards (GS1 AIs, QR masks and penalties, Code 128 optimisation).
    - The printer-dot clash is physical and checkable.
    - Strong small-business persona.
11. **mboxer** (Go). 15 years of real mail are the messiest input in the catalogue: charsets, missing IDs, duplicate
    copies.
    - Erasure versus an append-only archive is a strong late clash.
12. **stackr** (Rust). Synthetic star fields give exact transforms.
    - Memory/tiles and CFA-before-debayer are strong design breaks.
    - Measurable quality: registration error and SNR gain.
13. **framecalc** (C#). Analytic beam formulas plus a reference stiffness solver.
    - Tension-only bracing breaks superposition. That is a true nonlinear clash, rare elsewhere.
14. **markscan** (Python). Image judgement (light marks, erasures) with a review queue.
    - Psychometrics are exact.
    - The versioned-exam clash hits item analysis.
15. **qpcr** (Python). Science persona with real judgement (baselines, outliers, NTCs).
    - Cross-plate calibration and Pfaffl clashes.
    - Formulas are exact.

**Next in line:** kinfile, sunsim, zonecheck, edlkit, decoplan, pixmill, glyphpack, chiptime, kwic. Then the ideas
on less common toolchains: invoicer, redline, gtfskit, logbook.

## Candidate pool and scoring (ideation pass)

160 candidates in total: the first 10 projects, 40 kept and 110 rejected. Scores are 1–5:
- D = depth over 10 meaty sessions
- T = testability by a hidden checker
- O = offline and std-only feasibility
- P = persona realism
- S = sizing, where 5 means neither too narrow nor too broad

### Kept (40)
| Candidate | D | T | O | P | S | Σ |
|---|---|---|---|---|---|---|
| tapedeck | 5 | 5 | 5 | 4 | 4 | 23 |
| pixmill | 5 | 5 | 5 | 4 | 4 | 23 |
| edlkit | 4 | 5 | 5 | 5 | 4 | 23 |
| vestlog | 4 | 5 | 5 | 5 | 4 | 23 |
| invoicer | 5 | 5 | 5 | 5 | 4 | 24 |
| qpcr | 4 | 4 | 5 | 5 | 4 | 22 |
| treebuild | 5 | 5 | 5 | 4 | 4 | 23 |
| vinemet | 4 | 4 | 5 | 5 | 4 | 22 |
| spicelet | 5 | 5 | 5 | 4 | 4 | 23 |
| framecalc | 5 | 5 | 5 | 5 | 4 | 24 |
| sixtyfive | 5 | 5 | 5 | 5 | 4 | 24 |
| fwpack | 4 | 5 | 5 | 5 | 4 | 23 |
| redline | 5 | 4 | 5 | 5 | 4 | 23 |
| mboxer | 5 | 4 | 5 | 5 | 4 | 23 |
| slugline | 5 | 5 | 5 | 5 | 4 | 24 |
| csvsql | 5 | 5 | 5 | 4 | 4 | 23 |
| zonecheck | 4 | 5 | 5 | 5 | 4 | 23 |
| gtfskit | 5 | 5 | 5 | 4 | 4 | 23 |
| traverse | 4 | 5 | 5 | 4 | 4 | 22 |
| logbook | 4 | 5 | 5 | 5 | 4 | 23 |
| glucoscope | 4 | 4 | 5 | 5 | 4 | 22 |
| chiptime | 4 | 5 | 5 | 5 | 5 | 24 |
| timetabler | 5 | 4 | 5 | 4 | 3 | 21 |
| markscan | 5 | 4 | 5 | 5 | 4 | 23 |
| labelforge | 4 | 5 | 5 | 5 | 4 | 23 |
| nebenkosten | 4 | 5 | 5 | 5 | 5 | 24 |
| shelfmark | 4 | 4 | 5 | 5 | 4 | 22 |
| glyphpack | 5 | 4 | 5 | 4 | 4 | 22 |
| stitchery | 4 | 4 | 5 | 5 | 4 | 22 |
| kinfile | 5 | 4 | 5 | 5 | 4 | 23 |
| sunsim | 4 | 5 | 5 | 5 | 4 | 23 |
| fatrescue | 5 | 5 | 5 | 5 | 4 | 24 |
| abcbook | 5 | 4 | 5 | 5 | 4 | 23 |
| pdfdesk | 5 | 4 | 5 | 5 | 3 | 22 |
| routercam | 5 | 4 | 5 | 5 | 3 | 22 |
| kwic | 4 | 5 | 5 | 4 | 4 | 22 |
| decoplan | 4 | 5 | 5 | 4 | 4 | 22 |
| sitecpm | 4 | 5 | 5 | 5 | 5 | 24 |
| stackr | 5 | 4 | 5 | 5 | 4 | 23 |
| parlour | 5 | 5 | 5 | 4 | 4 | 23 |

### Rejected (110) — one-line reasons
Scores are D/T/O/P/S.

| # | Candidate | Scores | Why rejected |
|---|---|---|---|
| 1 | Video thumbnailer / MP4 frame extractor | 3/3/2/3/1 | H.264 decoding by hand is far too broad |
| 2 | EBU R128 podcast loudness normaliser | 2/5/5/4/2 | one core; folded into tapedeck s5 |
| 3 | Sample-library manager with BPM/key detection | 3/2/5/4/3 | detection truth is soft; overlaps tapedeck library |
| 4 | Podcast feed archiver | 3/3/1/4/3 | needs the network |
| 5 | MIDI toolkit (quantise/transpose/render) | 3/4/5/3/3 | near-dup of abcbook's MIDI core, weaker persona |
| 6 | ChordPro songbook builder | 3/4/5/4/3 | narrower than abcbook; PDF typesetting overlaps slugline |
| 7 | CBZ comic reader/library | 2/2/5/3/3 | mostly GUI, little measurable core |
| 8 | SDR / radio scanner logger | 3/2/1/3/3 | needs hardware |
| 9 | LRC karaoke lyric syncer | 2/4/5/3/2 | near-dup of subshift |
| 10 | M4B audiobook builder | 4/3/2/4/2 | needs AAC encode/decode by hand (codec wall) |
| 11 | Plain-text double-entry ledger | 4/5/5/3/4 | overlaps recon; ledger/beancount exist |
| 12 | Bond/swap calculator (day counts, curves) | 3/5/5/2/3 | library more than product; persona weak |
| 13 | Payroll calculator | 4/3/4/4/3 | truth tied to changing legal tables; fairness risk |
| 14 | Mortgage amortisation planner | 2/5/5/4/2 | ~4 sessions of depth |
| 15 | Group expense splitter | 2/5/5/4/2 | narrow; recon overlap |
| 16 | Receipt OCR | 4/2/4/4/1 | OCR from scratch too broad, soft truth |
| 17 | Envelope budget app | 2/4/5/4/3 | recon overlap |
| 18 | Crypto portfolio tracker | 3/3/1/3/3 | live prices need the network |
| 19 | Shop inventory with FIFO costing | 3/4/5/3/3 | overlaps batchcost + vestlog lots |
| 20 | Mass-spec peak picker | 3/3/5/2/3 | specialist truth, narrow persona |
| 21 | FASTQ QC / trimmer | 3/4/5/3/3 | bio covered by treebuild + qpcr |
| 22 | Seismic STA/LTA event detector | 2/3/5/3/2 | narrow |
| 23 | Amateur sky planner (rise/set/visibility) | 4/4/5/4/4 | astro slot taken by stackr; backup |
| 24 | FFT vibration analyser | 3/4/5/3/3 | overlaps an existing hardware-bench example |
| 25 | Stoichiometry / equation balancer | 2/5/5/3/2 | ~4 sessions |
| 26 | Lab freezer/sample inventory | 2/3/5/4/3 | CRUD |
| 27 | Agent-based epidemic simulator | 3/2/5/3/3 | truth tied to RNG implementation; invariants weak |
| 28 | Lens ray tracer | 3/4/5/2/3 | niche persona |
| 29 | Thermodynamic property calculator | 2/5/5/2/2 | narrow |
| 30 | Logic-analyser protocol decoder | 4/5/5/4/4 | near-dup of an existing I²C-inspector example |
| 31 | Modbus register logger | 2/3/2/3/2 | needs devices; narrow |
| 32 | Serial terminal with scripting | 2/2/2/3/3 | needs hardware |
| 33 | Oscilloscope waveform analyser | 3/4/5/4/3 | overlaps an existing hardware-bench example |
| 34 | KiCad BOM consolidator | 3/4/5/4/3 | PCB domain already twice (drillcheck, a PCB-viewer example) |
| 35 | RISC-V emulator + assembler | 5/5/5/3/4 | near-dup of sixtyfive |
| 36 | 3D-printer G-code time estimator | 4/5/5/4/4 | G-code core near routercam; backup |
| 37 | Markdown static docs generator | 3/4/5/2/3 | Hugo/mdBook exist; weak persona reason |
| 38 | EPUB builder for indie authors | 4/4/5/4/4 | typesetting overlaps slugline/pdfdesk; backup |
| 39 | Offline spell checker | 2/3/4/3/2 | needs dictionaries; narrow |
| 40 | Personal notes full-text search | 3/4/5/3/3 | near mboxer's index core |
| 41 | Changelog / semver release helper | 2/4/5/3/2 | narrow |
| 42 | CSV → LaTeX table generator | 1/5/5/3/1 | narrow |
| 43 | 2D platformer physics + replays | 4/2/5/3/3 | "feel" truth is soft; only determinism checkable |
| 44 | Chess engine | 4/4/5/3/3 | chess taken by pairings |
| 45 | Go (baduk) SGF tool | 4/4/5/3/4 | club persona again; overlaps pairings |
| 46 | Bridge club scorer + double dummy | 5/5/5/4/4 | club-tournament persona already covered by pairings |
| 47 | Roguelike engine | 3/2/5/3/3 | RNG-bound truth |
| 48 | Sudoku / puzzle book generator | 3/5/5/3/3 | ~6 sessions; backup |
| 49 | Swim meet manager | 4/5/5/4/4 | club-volunteer persona again (pairings, chiptime) |
| 50 | Amateur football league scheduler | 4/4/5/4/4 | CSP core near timetabler |
| 51 | Elevator / traffic simulator | 3/2/5/2/3 | niche, soft truth |
| 52 | Tabletop RPG encounter calculator | 2/4/5/3/2 | narrow |
| 53 | Web server log analyser | 3/4/5/3/3 | GoAccess exists; generic persona |
| 54 | Dedup backup tool (restic-like) | 5/4/5/3/3 | restic/borg exist; persona reason weak; backup |
| 55 | Mini job scheduler / DAG runner | 3/3/5/2/3 | generic devtool |
| 56 | Game asset build pipeline | 3/3/5/3/3 | truth mostly "which steps re-ran"; thin |
| 57 | Embedded KV store / SQL engine | 5/4/5/2/2 | too broad as a product; csvsql takes the SQL core |
| 58 | Git-like VCS for design files | 5/3/5/2/1 | too broad |
| 59 | Config drift checker | 2/4/5/3/2 | narrow |
| 60 | Dependency licence auditor | 2/4/4/3/2 | narrow |
| 61 | Terminal multiplexer | 4/1/5/3/2 | hard to test, broad |
| 62 | Regex / grep engine | 3/5/5/2/2 | a library, not a product |
| 63 | Firewall rule shadowing analyser | 3/4/5/3/2 | narrow |
| 64 | Process-monitor TUI | 2/1/5/3/3 | not testable |
| 65 | pcap analyser | 5/4/5/3/3 | Wireshark exists; schema-decode shape near canlog |
| 66 | Shell script linter | 4/4/5/3/3 | ShellCheck exists; backup |
| 67 | Protobuf wire decoder | 3/5/5/3/3 | near-dup of canlog (schema + binary decode) |
| 68 | OSM road route planner | 5/4/5/3/4 | routing core overlaps gtfskit; backup |
| 69 | Field-boundary shapefile/GIS tool | 4/4/5/4/4 | geo already has gtfskit + traverse; backup |
| 70 | Tide predictor + passage planner | 3/5/5/4/3 | harmonic core is one formula; backup |
| 71 | Gym periodisation log | 2/3/5/4/2 | narrow |
| 72 | Meal / nutrition planner | 3/4/5/4/3 | overlaps batchcost |
| 73 | Sleep tracker | 2/2/5/3/2 | narrow |
| 74 | Cycling power-meter analysis | 3/4/5/4/3 | overlaps trailstat |
| 75 | Heat-loss calculator (EN 12831) | 4/5/5/5/4 | strong backup; building-engineering slot taken by framecalc |
| 76 | Shift rostering with labour law | 4/4/5/4/4 | CSP near-dup of timetabler |
| 77 | Spaced-repetition flashcards | 2/4/5/4/3 | scheduler core narrow |
| 78 | Gradebook | 2/4/5/4/3 | CRUD-ish |
| 79 | Logo / turtle interpreter for kids | 4/5/5/4/4 | interpreter slot taken by parlour |
| 80 | Salon booking | 2/3/4/4/3 | CRUD |
| 81 | Multi-channel shop stock sync | 2/3/1/4/3 | network + CRUD |
| 82 | Dog-breeder pedigree / COI | 4/5/5/4/4 | graph core near kinfile; backup |
| 83 | Delivery route planner (VRP) | 4/3/5/4/3 | heuristic truth soft; overlaps routing backup |
| 84 | Box packing + shipping rates | 3/3/5/4/3 | heuristic quality truth weak |
| 85 | Event seating planner | 2/3/5/4/2 | narrow |
| 86 | Club membership dues | 2/4/5/4/2 | CRUD |
| 87 | EU VAT return for sole traders | 3/5/5/4/3 | overlaps invoicer / recon s10 |
| 88 | Vehicle mileage log (Fahrtenbuch) | 2/4/5/4/2 | narrow |
| 89 | Password vault | 4/4/5/4/3 | storing real credentials is out of scope for a public sample |
| 90 | Email client | 4/2/1/3/2 | network |
| 91 | Chat / IRC client | 3/2/1/3/3 | network |
| 92 | Personal wiki | 3/2/5/3/3 | weak testability |
| 93 | Code churn statistics | 2/4/5/3/2 | narrow |
| 94 | DOT graph layout engine | 4/2/5/3/3 | Graphviz exists; layout quality truth soft |
| 95 | Air-quality sensor calibration | 2/3/5/3/2 | narrow |
| 96 | Bicycle spoke-length calculator | 1/5/5/3/1 | narrow |
| 97 | Home-insurance inventory | 1/2/5/3/2 | CRUD |
| 98 | OBD car log analyser | 3/4/5/4/3 | near canlog |
| 99 | Print-and-play card sheet maker | 2/3/5/4/2 | PDF overlap, ~5 sessions |
| 100 | Electrical cable sizing | 2/5/5/4/2 | narrow |
| 101 | ROM patcher (IPS/BPS/UPS) | 1/5/5/3/1 | narrow |
| 102 | Camera RAW (DNG) developer | 5/3/5/4/2 | broad; colour truth soft; stackr covers the image pipeline |
| 103 | SVG rasteriser | 4/3/5/2/3 | overlaps glyphpack's rasteriser |
| 104 | Field-linguistics dictionary (MDF/Toolbox) | 4/4/5/3/4 | linguistics slot taken by kwic; backup |
| 105 | STV / ranked-choice election counter | 3/5/5/4/3 | exact truth but ~7 sessions of depth; backup |
| 106 | DNSSEC zone signer | 3/4/5/4/3 | key-material handling out of scope; dropped from zonecheck |
| 107 | Finnish morphology engine | 4/3/5/2/2 | too specialist |
| 108 | Wine cellar manager | 1/2/5/3/2 | CRUD |
| 109 | Restaurant reservations | 2/2/4/4/3 | CRUD |
| 110 | Medication dose calculator | 2/4/5/3/2 | safety risk, narrow |
