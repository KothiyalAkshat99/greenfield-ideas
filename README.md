# Green-field project catalogue — 50 product ideas

Fifty offline, testable software product ideas. Each one is planned as a product that grows over about ten months,
one milestone per month, from an empty folder to a maintained tool with a real user. Every idea comes with:
- a **persona**: a specific (fictional) technical person (engineer, analyst, ops, researcher who codes) with a
  concrete problem and a reason existing tools don't fit;
- **product thinking**: the data model, the hard technical cores, how the product grows and what "done at month 10"
  looks like;
- a **roadmap of about ten milestones** (add, support, optimise, reliability, remove, refactor), each with hidden checks and traps;
- **2–3 planted design clashes** (`X1`–`X3`): a natural early design that a later requirement genuinely breaks;
- **fixtures and truth**: how test inputs and exact expected outputs are generated offline;
- **a menu of 7–10 candidate turns per milestone**: what the person wants at that point (as plain intent, never as
  wording) and what each turn is meant to probe.

How often the person tests, when bug-hunts and a port happen, and the kind of each session are not in these files:
they are drawn per project when it starts (see "Running an idea").

Everything is designed to run offline. Each idea uses a realistic third-party stack (web frameworks, ORMs and
migrations, CLI and test libraries, system libraries such as SDL2 or SQLite) whose packages are vendored into the
project before work starts; the measurable core of each product stays hand-written.

## How an idea file is laid out

Each `<slug>.md` file follows the same order (see [tapedeck.md](tapedeck.md) for a full example):
1. **Header**: name, language, domain, depth, score and toolchain.
2. **Persona** and **why not an existing tool**.
3. **Stack**: language and toolchain, libraries with a one-line reason and the milestone that adopts each, the
   hand-written core that stays, system libraries, vendoring recipe, growth set and size estimate.
4. **Product thinking**: data model, cores, growth over months, done at month 10, prompt guards.
5. **Roadmap**: one table row per milestone — theme, turn-1 intent, hidden checks and traps, fixtures, candidate
   turns and the dependencies added before that milestone.
6. **Session plans**: per milestone, the turn-1 intent, hidden checks, fixtures and a menu of candidate turns using the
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

## Running an idea

The files are a **menu**, not a script. Three rules keep runs from looking alike across projects:

1. **No templated prompts.** Nothing in an idea file is prompt wording. Turn-1 intents and candidate turns are plain
   facts: what the person wants, why, and the few details the message cannot do without (where the data is, a
   hard constraint). Each prompt is written fresh by a writer that gets only a few lines about the person, the intent
   and what really happened in the chat so far. The writer model, effort, number of drafts and how much history it
   sees are drawn at random per turn, and drafts are picked in code, not by taste. No example prompts, opener lists
   or style rules are given to writers: fixed habits repeat in every message and become a pattern.
2. **A random schedule per project**, drawn once at the start and never re-rolled:
   - a **tester type**: never tests (about 1 in 10), rarely, sporadically, in streaks, diligently, less over time,
     or more over time, with jittered parameters;
   - which turns the person actually tries the build, how late they notice a failure, and whether a minor one is let
     slide or comes back in a later session;
   - **0–3 bug-hunts** (a whole session or a burst of turns, from session 2 on) and an optional **port** (from
     session 3 on);
   - the **kind of each session** (add, change of mind, remove/simplify, refactor, optimise, support, reliability,
     outside feedback, messy data) and 7–10 turns each.
   The driver maps the menu's milestones, checks and clashes onto the drawn kinds and order.
3. **Hidden checks run after every turn**, whatever the schedule. The person only mentions a failure when the
   schedule says they would notice it. Builds that fail and crashes on start are always noticed. Bugs are never
   invented: people who rarely test only learn of other failures through outside-feedback sessions built from real,
   logged failures.

Personas are short (up to 10 lines: who they are, their situation, technical background, a couple of traits) and
carry no typing or voice habits; the writer decides the voice each time.

## Stacks and offline dependencies

Toolchains assumed: Python 3.12, Node 24 / npm 11, Go 1.27, Rust (recent stable), .NET 8 with the ASP.NET Core shared
framework, and g++/CMake/Ninja for C and C++, on a 4-core Linux machine with no internet access. System libraries
available through pkg-config: SDL2, GLFW, GTK3, zlib, libpng/libjpeg/libwebp, ALSA/PulseAudio, sqlite3, OpenSSL, ICU.
Not assumed: Java/Kotlin, Zig, clang, Qt, Boost, ffmpeg libraries, libcurl.

- **Vendoring per ecosystem.**
  - Python: lock with `uv pip compile` to a fully pinned `requirements.txt`, download wheels into `vendor/wheels`,
    install with `pip install --no-index --find-links vendor/wheels`.
  - Node/TypeScript: fill `vendor/npm-cache` with `npm install --cache ./vendor/npm-cache` using the same Node major
    (native addons such as better-sqlite3 are ABI-specific), then `npm ci --offline`.
  - Go: `go mod vendor`; build with `GOFLAGS=-mod=vendor GOPROXY=off GOTOOLCHAIN=local` and a project-local GOCACHE.
  - Rust: `cargo vendor vendor > .cargo/config.toml`, build with `--offline` and a project-local CARGO_HOME.
  - .NET: a flat local feed in `vendor/nuget`, a `nuget.config` that clears other sources, and a project-local
    `globalPackagesFolder`.
  - C/C++: release sources or single headers in `third_party/` (plain `add_subdirectory`, no FetchContent), plus
    system libraries via pkg-config.
- **Fixed per milestone.** Nothing can be installed mid-session, so each milestone's dependency set is fixed before
  it starts. A later milestone may add packages; they are vendored first and the user simply says "I added X to the
  project, use that". Where growth is likely, the first milestone vendors a slightly wider set.
- **Size.** Keep vendored deps out of git; keep the repo under ~50 MB (and a few thousand files). Every vendored or
  build folder is gitignored, lockfiles stay tracked, and large test sets are generated rather than committed.
- **No runtime network.** No cloud SDKs, hosted services or API keys. Local web UIs and APIs bind 127.0.0.1 and are
  checked with test clients and server-rendered HTML, never a real browser.
- **Objective checks.** Frameworks add realism and growth (SQLite stores with migrations, review pages, API
  changes, performance limits, configuration); the hidden checks still measure the hand-written core.

- **Vendored weight.** The lighter stack wins where a heavy one adds little: Go plans use mattn/go-sqlite3 (cgo,
  ≈ 11 MB), bbolt or a standard-library store instead of a pure-Go SQLite port (≈ 230 MB); .NET plans use
  Microsoft.Data.Sqlite + Dapper with hand-written `PRAGMA user_version` migrations, keeping EF Core + `dotnet-ef`
  only where LINQ and EF's own behaviour are part of the product (invoicer); Rust plans set `[profile.dev] debug = 0`;
  TypeScript plans test with Node's built-in `node:test`; Python plans draw figures as hand-written SVG instead of
  pulling in matplotlib.
- **Known to work offline** (checked in a vendoring pilot): fastify 5, commander 14, csv-parse 6, fast-xml-parser 5;
  mattn/go-sqlite3 bundled and system-linked with FTS5; axum and tiny_http; SDL2 with the dummy video driver and a
  window-less software surface (deterministic pixels) and the dummy/disk audio drivers (no sound card, so exact audio
  checks use the program's own render-to-WAV path); PDFsharp-MigraDoc 6.2 with a font shipped in the project and
  its own font resolver (PDF bytes are not deterministic, so checks compare structure); EF Core 8 with `dotnet-ef` as
  a local tool; Microsoft.Data.Sqlite + Dapper with WebApplicationFactory tests.

## Feasibility rules

Every idea file has a **Feasibility** section (a verdict plus one row per criterion and the fixes applied) and an
**Assets** section. An idea passes only if all seven hold; a FIX edits the plan until they do.
1. **Build offline:** every dependency vendored for the available toolchains (no Java/Kotlin, Zig, clang, Qt, Boost,
   ffmpeg libraries, libcurl).
2. **Run offline:** no network, cloud APIs, map tiles, live feeds or logins at runtime.
3. **Assets obtainable:** realistic material generated for the project or taken from public-domain/CC0 sources
   (exact URL and licence recorded), in the real file format; proprietary or personal data is synthesised from
   public layout descriptions.
4. **Testable objectively:** hidden checks against an oracle, a specification or generator truth, never taste.
5. **Size:** tracked repo plus in-project samples comfortably under 50 MB and a few thousand files at every
   milestone; big inputs are generated outside git; no fixture over about 2 GB; scale tests finish in minutes on a
   4-core machine.
6. **Growth:** ten milestones of real product life, shaped by who builds what: no stamped-out "refactor and hand
   over" finale. Bug-hunts and a possible port are drawn per project (see "Running an idea"), not fixed here.
7. **Vendored weight:** see above.

Each idea has a private asset set (the persona's own material — "my photos", "the music folder", "the supplier
price lists" — plus generator scripts and known answers). The asset sets themselves are not part of this
repository; each idea's Assets section describes what they hold. Result of the pass: 7 PASS, 43 FIX, none replaced.

## All 50

Depth = can it fill 10 meaty sessions (1–5). Score = depth + testability + offline + persona realism + right-sized
(each 1–5, max 25). Clashes: X = planted early design → later requirement that breaks it (details in each file).

| # | Name | One-line pitch | Lang | Stack (adopting milestone) | Domain | Persona | Depth | Score | Clashes (short) | Feasibility | Assets (size; sources) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | [icsdiff](icsdiff.md) | list/diff/clash/free/merge recurring meetings across Google/Outlook/Apple .ics | Go | gob parse cache (s8, std), cobra + chi free/busy page (s10); s1–s7 std | calendars / productivity | Maren, engineering manager (ex-Java), Germany | 4 | 22 | X1 newest-copy-wins-whole merge (s4) vs per-field merge (s7); X2 UID = one meeting vs a Lotus Notes export reusing UIDs (s8); X3 embedded VTIMEZONE always wins vs stale Mexico City DST rules (s9) | FIX | 2.8 MB; generated .ics (Google/Outlook/Apple/Notes) |
| 2 | [subshift](subshift.md) | re-time foreign subtitle tracks against a reference track | Go | x/text (s5), uniseg (s8), cobra + chi drop page (s10); s1–s4 std | media / film | Diego Ramírez, PostgreSQL DBA, Mexico | 3→4 | 21 | X1 in-place time patching vs split/merge/renumber (s8); X2 pure time mapping vs cue pairing for dual-language (s9); X3 ms storage vs frame-exact MicroDVD (s5) | PASS | 10 MB; generated SRT/ASS/MicroDVD, mixed encodings |
| 3 | [bibmerge](bibmerge.md) | merge/dedupe BibTeX+RIS libraries with stable keys, fix \cite in .tex | Rust | encoding_rs (s6), serde + toml_edit (s7), unicode-normalization (s9), clap + insta (s10); s1–s5 std | research docs | Tunde Adeyemi, ML PhD student, Switzerland | 4 | 22 | X1 stable keys vs rename-all-keys request (.tex, Sam's sections, choices must keep working); X2 choices store raw values vs tidy; X3 @string journals vs abbreviation list | PASS | 0.6 MB; generated .bib/.ris |
| 4 | [drillcheck](drillcheck.md) | PCB drill/outline/copper rule checker + panelisation | C++ | doctest (s7), libpng (s9), zlib test oracle (s10), toml++ (s11); s1–s6 std | hardware / PCB | Chen Yi-ting, hardware engineer (C/Python), Taiwan | 4 | 22 | X1 tool size = hole size vs fab list + plating allowance, decided per file (s7); X2 single-board diff vs drillcheck's own transformed panels (s9); X3 hole-point spatial index vs copper areas (s8) | PASS | 0.4 MB; generated Excellon/Gerber, fictional fabs |
| 5 | [recon](recon.md) | reconcile bank/card exports across banks and currencies | C# | Microsoft.Data.Sqlite + Dapper + xunit (s9), ClosedXML (s10); s1–s8 BCL | personal finance | Sana Qureshi, freelance backend developer, Germany (Pakistani) | 4 | 23 | X1 removals/hand categories keyed to rows vs Sparkasse format switch with 3 overlapping months (s8); X2 one category per transaction vs 60/40 business split (s10); X3 daily FX vs official monthly rates (s10) | FIX | 3.9 MB; synthetic bank exports in real layouts (CSV-CAMT, camt.053), documented example IBAN |
| 6 | [shoebox](shoebox.md) | family photo library dedupe + organiser | Go | bbolt catalogue (s5), excelize (s7), x/text (s8), chi + x/image review page (s10); s1–s4 std | media / home | Sabine, SRE, Austria | 4 | 22 | X1 EXIF time + pixels vs EXIF-stripped WhatsApp copies and zero-time videos (s6); X2 auto mode vs review-only xlsx the wife edits, old undo logs work (s7); X3 Linux-style targets vs shared exFAT drive (s8) | FIX | 223 MB; 24 Wikimedia Commons CC0 photos + derived copies, generated clips |
| 7 | [batchcost](batchcost.md) | recipe costing + production planning for a bakery | C# | xunit (s9), ASP.NET Core order page + Mvc.Testing + ClosedXML (s10); s1–s8 BCL | small business / food | Katrin Vogt, ex-SAP/SQL developer, baker, Germany | 4 | 23 | X1 mass-only units vs cups/densities (s6); X2 per-batch costing vs mixer-limited batches (s5); X3 today's recipe for every date vs recipe versions (s9) | FIX | 0.7 MB; generated supplier lists + recipes |
| 8 | [trailstat](trailstat.md) | GPS activity analyser for 8 years of exports | Python | numpy + pytest (s5), FastAPI/Jinja2 dashboard (s6), SQLAlchemy + Alembic (s7); s1–s4 std | sport / geo | Miriam Gruber, data scientist, Austria | 4 | 22 | X1 machine-zone weeks (TZ hint) vs local race days, checked under two process zones (s8); X2 file-name identity vs cache + renamed/moved archive (s7) | PASS | 56 MB; own FIT/TCX/GPX writers; 1 GB archive at session time |
| 9 | [pairings](pairings.md) | Swiss-system chess tournament manager | C++ | doctest (s3), SQLite amalgamation (s5), cpp-httplib + json results page (s7); s1–s2 std | games / clubs | Arjun Mehta, junior C++ developer, Germany (Indian) | 4 | 22 | X1 player model vs team league (s8); X2 forfeit/bye-as-win vs FIDE 2023 unplayed-game rules (s4); X3 silent rating recompute vs correction list after a fixed result (s5) | PASS | 0.4 MB; generated club lists, TRF-16 truth |
| 10 | [canlog](canlog.md) | CAN bus log decoder with DBC | Rust | rusqlite + rayon (s5), clap + serde/toml (s6), axum + minijinja viewer (s8); s1–s4 std | hardware / automotive | Paulina Wójcik, embedded test engineer, Germany (Polish) | 3→4 | 21 | X1 one frame = one message vs ISO-TP multi-frame diagnostic transfers incl. CAN FD >4095 B (s7); X2 sample-and-hold vs only-on-change (s6); X3 windowed index start vs held values (s5) | FIX | 44 MB; generated logs + DBC; 1.3 GB week at session time |
| 11 | [tapedeck](tapedeck.md) | lightweight local music player engine: bit-exact FLAC/MP3, gapless, CUE, ReplayGain, crossfade | C++ | fmt, CLI11, doctest, json; SDL2 audio; SQLite (s7) | media / audio | Rui, retired broadcast systems engineer, Portugal | 5 | 23 | int16 pipeline vs 24-bit + gain with bit-exact path; one decoder vs crossfade; path identity vs renames | FIX | 216 MB samples (+149 MB sources); Internet Archive PD-mark/CC0 recordings re-encoded + generated tones |
| 12 | [pixmill](pixmill.md) | image derivative maker with hand-written PNG/TIFF/JPEG codecs, colour management, zoom tiles | C# | Spectre.Console, xunit, Microsoft.Data.Sqlite (s7), ASP.NET Core tile server (s8), YamlDotNet (s10) | media / archives | Ines, instrument-software C# engineer, Portugal | 5 | 23 | 8-bit RGB vs 16-bit + ICC; whole image in memory vs 600 MP scans; orientation at decode vs tiles | FIX | 178 MB; Wikimedia Commons PD scans, Kodak set, generated 16-bit/ICC files |
| 13 | [edlkit](edlkit.md) | EDL/XML conform: archive pull lists, change lists, cue sheets, write-back | Python | click, pytest, openpyxl, lxml (s4), SQLAlchemy + Alembic (s8), FastAPI + Jinja2 (s9) | media / post-production | Callum, assistant editor / pipeline scripter, UK | 4 | 23 | one frame rate vs mixed-rate sources; event list vs multi-track timeline | FIX | 2.2 MB; generated EDL/FCP7 XML |
| 14 | [vestlog](vestlog.md) | RSU/ESPP tax-lot tracker with wash sales and Irish CGT | C# | Spectre.Console, CsvHelper, xunit, Microsoft.Data.Sqlite (s7), ASP.NET Core (s8) | personal finance | Priya, backend engineer (Java/Kotlin), Ireland | 4 | 23 | immutable FIFO lots vs wash-sale adjustments; one matching regime vs US + Irish at once; per-broker lots vs transfers | FIX | 0.4 MB; synthetic broker exports + FX tables |
| 15 | [invoicer](invoicer.md) | invoices with own PDF writer, progress invoices, XRechnung/ZUGFeRD, dunning | C# | Spectre.Console, CsvHelper, xunit, ASP.NET Core (s7), EF Core Sqlite + dotnet-ef local tool (s9) | small business | Anja, architect, ex-Revit C# developer, Germany | 5 | 24 | per-line VAT rounding vs XRechnung document VAT; editable invoices vs immutable + Storno | FIX | 1.8 MB; generated + DejaVu font |
| 16 | [qpcr](qpcr.md) | qPCR analysis: Cq, efficiencies, ΔΔCq/Pfaffl, melt curves, multi-plate | Python | numpy, click, pytest, openpyxl (s8), hand-written SVG figures (s9), Jinja2 (s10) | science / biology | Dr. Hana Kowalski, postdoc who codes Python, Netherlands | 4 | 22 | per-plate threshold vs cross-plate calibration; 100 % efficiency vs Pfaffl + several references | FIX | 2.6 MB; synthetic CFX/QuantStudio/LC480 exports |
| 17 | [treebuild](treebuild.md) | phylogenetics: alignment, distances, NJ/UPGMA, bootstrap, ML, consensus | Rust | clap, serde, csv, rand_chacha, rayon, indicatif (s9), axum + minijinja (s10) | science / education | Tomás, bioinformatics student / teacher, Chile | 5 | 23 | ACGT strings vs IUPAC/protein; rooted binary tree vs unrooted multifurcating consensus | FIX | 0.9 MB; GenBank records + simulated sets |
| 18 | [vinemet](vinemet.md) | vineyard weather station QC, ET0, GDD, disease-risk models | Python | numpy, click, pytest, pydantic, tzdata, SQLAlchemy + Alembic (s6), FastAPI (s9) | agriculture / science | Marco, IoT developer (for his sister), Italy | 4 | 22 | naive local times vs UTC station + DST; daily summaries vs hourly wet periods | FIX | 18 MB; generated station exports |
| 19 | [spicelet](spicelet.md) | small SPICE: DC/AC/transient, diodes/BJTs, subcircuits | C++ | fmt, CLI11, doctest, Eigen (test oracle), json; SDL2 viewer (s4) | hardware / electronics | Ravi, embedded DSP engineer, India | 5 | 23 | linear solve vs Newton; fixed step vs adaptive + breakpoints; real vs complex MNA | FIX | 0.6 MB; original netlists, own-solver truth |
| 20 | [framecalc](framecalc.md) | 2D frame analysis + Eurocode 5 timber checks | C# | Spectre.Console, xunit, ASP.NET Core Razor Pages (s7), Markdig (s9) | structural engineering | Lena, timber structural engineer (MATLAB/VBA), Germany | 5 | 24 | 1-D beam vs 2-D frame with axial; superposition vs tension-only nonlinearity | FIX | 1.9 MB; generated jobs, reference-solver truth |
| 21 | [sixtyfive](sixtyfive.md) | 6502 homebrew toolkit: assembler, emulator, devices, debugger | C | greatest, linenoise, SDL2 front panel (s4), inih (s9) | retro hardware | Kai, embedded developer, Sweden | 5 | 24 | instruction stepping vs cycle-exact IRQ timing; one-pass fixups vs size-changing forward refs | FIX | 17 MB; own programs, ROMs, test vectors |
| 22 | [fwpack](fwpack.md) | firmware image tool: HEX/SREC/ELF merge, CRC headers, size reports, delta patches | Rust | clap, thiserror/anyhow, serde/csv, object (s3), rusqlite + quick-xml (s5), toml (s9) | embedded | Mira, firmware developer, Estonia | 4 | 23 | flat image from 0 vs sparse address spaces; GNU map attribution vs lld/LTO | FIX | 26 MB; generated HEX/SREC/ELF/map files |
| 23 | [redline](redline.md) | .docx compare → tracked-changes redline with clause summary | Python | lxml, Typer, pytest, hypothesis; win_amd64 wheel set (s10) | docs / legal | Sofia, legal-tech developer (ex-paralegal), Spain | 5 | 23 | flattened-text diff vs run-preserving redline; literal clause numbers vs numbering.xml | FIX | 0.9 MB; generated .docx with tracked changes |
| 24 | [mboxer](mboxer.md) | mail archive merge, dedupe, threading, search, subject-access export, erasure | Go | cobra, x/text, mattn/go-sqlite3 bundled + `sqlite_fts5` tag (s2/s8), net/http page (s10) | docs / ops | Thomas, Unix sysadmin / postmaster, Netherlands | 5 | 23 | Message-ID identity vs Outlook EMLs; in-memory index vs persistent; append-only vs erasure | FIX | 20 MB; generated mbox/EML archives (example.org) |
| 25 | [slugline](slugline.md) | screenplay formatter (Fountain → PDF) with locked pages + production reports | Rust | clap, serde, csv, similar, insta, quick-xml (s7), minijinja (s8) | docs / film | Noor, ex-Rust backend dev, writer-producer, UK | 5 | 24 | renumber each render vs locked A-pages; single column vs dual dialogue; Letter vs A4 while locked | FIX | 1.3 MB; original screenplay + FDX |
| 26 | [csvsql](csvsql.md) | SQL engine over messy CSV files (joins, windows, 4 GB) | Rust | clap, encoding_rs (CSV reader, decimal, dates hand-written), tempfile + rayon (s7), axum (s9) | data / devtools | Elif, data journalist (R/SQL), Germany | 5 | 23 | early type inference vs late-messy columns; in-memory vs spilling; "" = NULL vs real NULLs | FIX | 45 MB; generated CSVs; 1.5 GB extract at session time |
| 27 | [zonecheck](zonecheck.md) | DNS zone file linter, diff, canonicaliser, reverse-zone generator | Go | cobra, BurntSushi/toml, x/net/idna (s5), errgroup (s9) | ops | Bogdan, sysadmin, Romania | 4 | 23 | names as strings vs case/escapes/IDN; one file one zone vs includes + views | FIX | 4.4 MB; generated zones (.test, RFC 5737/3849) |
| 28 | [gtfskit](gtfskit.md) | GTFS timetables, validation, printed tables, RAPTOR journeys, feed diff | Go | cobra, x/text, chi (s5), hash-named zip archive + manifest.json (s9, std) | transport / geo | Gwen, GIS / data analyst, UK (Wales) | 5 | 23 | clock times vs >24:00 service days; weekly calendars vs exception-only; one stop order vs branches | FIX | 0.9 MB; generated GTFS feeds |
| 29 | [traverse](traverse.md) | land-survey computations: traverses, levelling, least squares, grid, volumes | Python | click, pytest, SQLAlchemy + Alembic (s5), numpy (s6), reportlab (s9) | geo / surveying | Declan, surveyor who codes Python, Ireland | 4 | 22 | per-traverse Bowditch vs network least squares; ground plane vs national grid | FIX | 0.3 MB; generated field books + instrument files |
| 30 | [logbook](logbook.md) | pilot logbook: roster import, night time, recency, EASA totals | TypeScript | typescript, commander, zod, node:test, fastify (s5), better-sqlite3 (s6) | aviation / sport | Chloé, pilot, ex-Android/TS developer, France | 4 | 23 | local wall-clock vs UTC; one function per flight vs overlapping roles; endpoint night vs along route | FIX | 13 MB; generated rosters + OurAirports (PD) |
| 31 | [glucoscope](glucoscope.md) | CGM + pump data reports (TIR, AGP, IOB, patterns), reporting only | TypeScript | typescript, commander, zod, csv-parse, node:test, better-sqlite3 (s4), fastify (s9) | health | Daniel, frontend developer, Belgium | 4 | 22 | local wall-clock keys vs DST/travel; one sensor stream vs overlapping sensors | FIX | 6.5 MB; synthetic CGM/pump exports |
| 32 | [chiptime](chiptime.md) | race timing from RFID mat reads: results, splits, teams, relays, series | C# | Spectre.Console, CsvHelper, xunit, Microsoft.Data.Sqlite + Dapper (s6), ASP.NET Core + BackgroundService (s9) | sport / events | Yusuf, .NET developer / contractor, UK | 4 | 24 | one reader clock vs offset+drift; one person one time vs relays/laps; fixed bib=chip vs reassignment | FIX | 12 MB; simulated reader logs; city half at session time |
| 33 | [timetabler](timetabler.md) | school timetable generator with local search, cover, option blocks | Rust | clap, serde/csv, encoding_rs, rand_chacha, rayon, rusqlite (s4), axum + minijinja (s9) | education | Pieter de Vries, deputy head, ex-OR analyst, Netherlands | 5 | 21 | class-as-unit vs cross-class electives; from-scratch vs minimal change; one week vs A/B | PASS | 0.4 MB; generated school export |
| 34 | [markscan](markscan.md) | OMR exam marking from scans: registration, bubbles, versions, item analysis | Python | Pillow (sheet drawing only; own PNG/TIFF G4 reader), numpy, click, pytest, SQLAlchemy + Alembic + FastAPI review page (s7) | education | Dr. Ana Ruiz, statistics lecturer (R), Spain | 5 | 23 | fixed coordinates vs registration; one key vs versions; binary items vs partial credit | FIX | 65 MB; generated scans; 1,200-sheet batch at session time |
| 35 | [labelforge](labelforge.md) | barcode + label generator: EAN, GS1-128, QR, DataMatrix, ZPL/PDF sheets | Go | cobra, x/text, yaml.v3, bbolt counters (s7), chi (s10) | small manufacturing | Marta Etxeberria, automation / PLC engineer, Spain | 4 | 23 | 1-D bars vs 2-D matrix; set-B Code 128 vs optimal C + FNC1 in fixed width; mm vector vs printer dots | FIX | 0.5 MB; generated (GS1 example prefix 952) |
| 36 | [nebenkosten](nebenkosten.md) | landlord utility-cost statements (BetrKV, HeizkostenV) | C# | Spectre.Console, CsvHelper, xunit, PDFsharp 6.2 + own font resolver, Microsoft.Data.Sqlite + Dapper (s7) | property / small business | Wolfgang Becker, retired EE, Delphi/C# test software, Germany | 4 | 24 | annual keys vs time-weighted tenancies; one building vs shared plant; calendar year vs Jun–May | FIX | 1.8 MB; generated bills/readings + DejaVu font |
| 37 | [shelfmark](shelfmark.md) | village-library catalogue (MARC/UNIMARC) + circulation | Go | cobra, x/text, net/http desk page (s4), fpdf (s6), mattn/go-sqlite3 on the system sqlite3 (s7) | libraries / community | Brigitte Muller, retired systems librarian, France | 4 | 22 | flat MARC21 map vs canonical UNIMARC/MARC-8; one item per record vs copies; calendar days vs open days | FIX | 2.0 MB; generated MARC21/UNIMARC |
| 38 | [glyphpack](glyphpack.md) | font atlas generator: TTF/OTF parse, rasteriser, packing, BMFont, SDF | C++ | fmt, CLI11, doctest, stb_image_write, SDL2 preview (s8), toml++ (s9) | games / fonts | Lucía Ferreira, indie game developer, Uruguay | 5 | 22 | quadratic glyf vs cubic CFF; one page vs CJK multi-page; AA coverage vs pixel fonts | FIX | 6.7 MB; DejaVu, Noto Sans JP (OFL) + own fontTools test fonts |
| 39 | [stitchery](stitchery.md) | cross-stitch pattern maker: DMC matching, CIEDE2000, charts, PDF | TypeScript | typescript, commander, zod, node:test, fastify (s4), fast-xml-parser + better-sqlite3 (s8) | crafts | Ewan Gallacher, UI developer (for his gran), UK | 4 | 22 | one colour per cell vs fractional + backstitch; single threads vs blends | FIX | 14 MB; Wikimedia Commons PD/CC0 images + generated |
| 40 | [kinfile](kinfile.md) | GEDCOM merge/check/report with date grammar + relationship calculator | Python | Typer, pytest, hypothesis, FastAPI + Jinja2 (s6), SQLAlchemy + Alembic (s9), win_amd64 wheel set (s10) | genealogy | Margaret, retired Oracle DBA, Canada | 5 | 23 | single date vs ranges/calendars; per-file xrefs vs cross-file merge; husband/wife vs partners/adoption | FIX | 11 MB; generated GEDCOM from 5 programs |
| 41 | [sunsim](sunsim.md) | home PV + battery + dynamic tariff simulator | Go | cobra, time/tzdata, shopspring/decimal, chi + /api/v1 (s9) | energy | Kasper, BI analyst, Denmark | 4 | 23 | hourly vs 15-min; greedy vs look-ahead dispatch; naive days vs DST days | FIX | 15 MB; generated meter + price data |
| 42 | [fatrescue](fatrescue.md) | FAT/exFAT image reader + deleted-file recovery + carving | C | greatest, iconv, sqlite3 (s6), libjpeg + libpng (s9) | storage / repair | Oskar, ex-POS firmware C dev, repair shop, Poland | 5 | 24 | FAT chains vs exFAT NoFatChain; contiguous recovery vs fragmented carving; ASCII names vs code pages | FIX | 146 MB on disk (sparse, ≈ 12 GB apparent); own FAT/exFAT writer |
| 43 | [abcbook](abcbook.md) | ABC tunebook: parse, MIDI, transpose, engrave SVG, find duplicate tunes | Go | cobra, x/text, versioned JSON library file (s7, std), chi (s8) | music | Siobhán, QA automation engineer, Ireland | 5 | 23 | single voice vs multi-voice; written order vs unrolled performance | FIX | 14 MB; generated CC0 tunes |
| 44 | [pdfdesk](pdfdesk.md) | PDF toolkit: merge/split/Bates stamp/forms/extract, own inflate | C | greatest, zlib (test oracle only), SQLite amalgamation + FTS5 (s6), utf8proc | docs / office | Ilse, IT manager, ex-imaging C dev, Belgium | 5 | 22 | classic xref vs object streams; unrotated stamping vs /Rotate+CropBox; naive copy vs form-field clashes | FIX | 3.3 MB; own PDF writer + IRS W-9/W-4 (US PD) |
| 45 | [routercam](routercam.md) | 2.5D CAM: DXF → profiles/pockets/tabs/nesting → G-code | C++ | fmt, CLI11, doctest, Clipper2, sqlite3 (s6), SDL2 viewer (s8) | maker / CNC | Ben, ex-CAM/controls engineer, shop owner, USA | 5 | 22 | flattened arcs vs true arcs; one part vs nesting; one tool vs rest machining | FIX | 0.2 MB; generated DXF + G-code |
| 46 | [kwic](kwic.md) | corpus concordancer: KWIC, collocations, keyness, indexed 200M words | Rust | clap, csv, serde, unicode-normalization, encoding_rs, regex, memmap2 + rayon (s6), axum (s9) | linguistics | Amara, computational linguistics PhD, Nigeria | 4 | 22 | token string vs multi-attribute; scan vs index; case-fold vs variant tables | FIX | 33 MB; 23 Gutenberg PD novels + generated corpus |
| 47 | [decoplan](decoplan.md) | Bühlmann ZHL-16C deco planner + dive-log analysis (training tool) | Rust | clap, serde, csv, comfy-table, quick-xml (s5), rusqlite + axum (s8), toml (s9) | sport / diving | Kemal, ex-Java backend, dive instructor, Turkey | 4 | 22 | fixed gas fractions vs CCR setpoint; square segments vs sampled profiles | FIX | 1.7 MB; generated UDDF/Subsurface, own ZHL-16C truth |
| 48 | [sitecpm](sitecpm.md) | CPM scheduler with calendars, progress, levelling, MSPDI | C# | Spectre.Console, xunit, Microsoft.Data.Sqlite + Dapper + Razor Pages (s6) | construction | Ivana, in-house .NET developer (for site manager), Croatia | 4 | 24 | one calendar vs per-activity + calendar-day lags; planned recompute vs out-of-sequence progress; unlimited vs levelled resources | FIX | 1.3 MB; generated jobs + MSPDI |
| 49 | [stackr](stackr.md) | deep-sky stacker: calibration, star registration, κσ stacking, Bayer | Rust | clap, rayon, csv/serde, image (png), rusqlite (s4), memmap2 + indicatif (s6), minijinja (s9) | science / astro | Jonas, backend Python developer, Germany | 5 | 23 | translation vs similarity transforms; all-in-memory vs tiles; mono vs CFA-aware | FIX | 182 MB; synthetic FITS nights |
| 50 | [parlour](parlour.md) | interactive-fiction engine + story language for a school class | Python | pytest, pydantic (s5), FastAPI + Jinja2 grading page (s9) | games / education | Rosa, CS teacher (Python), Italy | 5 | 23 | English-only parser vs Italian; mutable state vs snapshots across edits; verb handlers vs rule precedence | FIX | 0.9 MB; original stories + walkthroughs |

**Language spread (ideas 11–50):**
- Python 8, Rust 8, Go 7, C# 7, C++ 4, C 3, TypeScript 3.
- All 50: Go 10, Rust 10, Python 9, C# 9, C++ 6, C 3, TypeScript 3.

**Domain spread:** media 4, finance/business 6, science 6, engineering 4, hardware/embedded 5, docs/text 6, games/sims
3, ops/devtools 3, geo/transport 3, health/sport 5, education 3, crafts/community 3. Several ideas sit in two domains.

## Ranked shortlist — top 15 of ideas 11–50

The ranking weighs: (a) truth that can be computed exactly or with a stated tolerance offline; (b) judgement traps,
since that is where builds actually go wrong; (c) clashes that really break the natural design; (d) a persona whose
follow-ups write themselves; (e) how naturally the stack grows (a store with migrations, a local page, an API); and
(f) asset realism and the weight of the vendored dependencies and fixtures.

1. **tapedeck** (C++; fmt/CLI11/doctest/json, SDL2, SQLite from milestone 7). Public-domain and CC0 recordings
   (Internet Archive) as Rui's music folder; FLAC's STREAMINFO MD5 checks every decode; ≈ 4 MB of dependencies.
2. **csvsql** (Rust; clap/encoding_rs, axum later). The CSV reader, decimals and dates stay hand-written; Python's
   `sqlite3` is a ready oracle; the large extract is 1.5 GB.
3. **nebenkosten** (C#; PDFsharp with its own font resolver, SQLite + Dapper). Every figure is an exact decimal.
4. **invoicer** (C#; ASP.NET Core, EF Core Sqlite). Exact money, own PDF/XRechnung writer; the last milestone reads
   incoming e-invoices from subcontractors.
5. **sixtyfive** (C; greatest, linenoise, SDL2 front panel). Exact truth from a reference CPU; under 1 MB of
   dependencies.
6. **slugline** (Rust). An original screenplay as material; locked pages and A4-while-locked clashes; shooting sides.
7. **fatrescue** (C; system libraries only). Truth from our own FAT/exFAT/GPT image writer, cross-read independently.
8. **sitecpm** (C#; SQLite + Dapper, Razor Pages). Reference CPM truth; the office page adds API and conflict turns.
9. **spicelet** (C++; SDL2 viewer). Analytic truth plus a reference solver.
10. **labelforge** (Go; bbolt counters, ≈ 9 MB of dependencies). Exact standards; the retailer-spec clash uses
    numbers that genuinely fit only with the optimal encoding.
11. **pdfdesk** (C; SQLite amalgamation + FTS5). Messy PDFs incl. public-domain US government forms; own inflate.
12. **mboxer** (Go; mattn/go-sqlite3 + FTS5). The messiest input in the catalogue; erasure must also clear SQLite
    free pages, WAL and FTS shadow tables.
13. **framecalc** (C#; Razor Pages). Tension-only bracing breaks superposition; snow-load duration by site altitude.
14. **gtfskit** (Go; chi, standard-library archive). RAPTOR truth is exact; the journey API gives a contract-change
    turn.
15. **stackr** (Rust). Synthetic FITS nights; the largest stacking set is now 1.55 GB.

**Next in line:** qpcr, markscan, kinfile, sunsim, zonecheck, logbook, edlkit, decoplan, pixmill, glyphpack,
chiptime, kwic, redline, timetabler.

## Candidate pool and scoring (ideation pass)

160 candidates in total: the first 10 projects, 40 kept and 110 rejected. Scores are 1–5:
- D = depth over 10 meaty sessions
- T = testability by a hidden checker
- O = offline feasibility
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
