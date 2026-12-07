# csvsql — SQL over messy CSV files (Rust, Cargo, vendored clap/serde/encoding_rs; own CSV, decimal and date code; tempfile+rayon from s7, axum fact-check page from s9, offline)

**Domain:** data journalism / devtools · **Depth:** 5/5

**Persona:** Elif, 34, data journalist on the data desk of a regional daily in Hamburg, Germany. She works with
Destatis and Länder CSVs, federal budget files, police statistics and a 1.5 GB vehicle-registration extract. Her work
laptop is locked down: no installs, no database, and Excel dies above a million rows. She writes R and SQL every day
and some Python; Rust is new, chosen because one copied binary is allowed. She checks totals against the official PDF
tables and won't publish a number she can't reproduce.

**Why not an existing tool:** sqlite3, DuckDB and csvkit can't be installed on the work machine, and R on it chokes
on the 26-million-row extract. The Destatis files use semicolons, decimal commas and Latin-1; police statistics have
footnote rows. Excel truncates silently. She wants one copied binary that handles German number and date formats, tells her when it guessed a type,
and never silently drops a row.

## Stack

**Language / toolchain:** Rust 1.100 (edition 2021), Cargo, `cargo test --offline`; the deliverable is one
`cargo build --release` binary she can copy.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| clap 4.5 (derive) | `query`/`schema`/`run` subcommands, repeated `--table name=FILE`, `--out`, `--locale` | `vendor/` via `cargo vendor` | s1 |
| serde + serde_json 1 | `--out json`, the schema override file, the s9 JSON API | `vendor/` | s1 |
| encoding_rs 0.8 | cp1252/Latin-1 and BOM handling for Destatis files (and UTF-16 detection in s10); decoding only, csvsql decides which encoding | `vendor/` | s2 (pre-vendored in s1) |
| tempfile 3 + ctrlc 3 | spill files for external sort / grace hash join in a project-local directory, cleaned on drop and on Ctrl-C | `vendor/` | s7 |
| rayon 1.10 | parallel scan/partial aggregation on the 1.5 GB file with a deterministic merge | `vendor/` | s7 |
| axum 0.8 + tokio + tower + minijinja 2 | `csvsql serve`: a local fact-check page + JSON API for Jan's saved queries; tested with `tower::ServiceExt::oneshot` | `vendor/` | s9 |

**Kept hand-written (the measurable core):** the CSV record reader and writer (quotes, `""` escapes, embedded
newlines, CRLF, quoted-empty vs missing field), the SQL tokenizer/parser (precedence), planner and every operator
(filter, hash join, aggregation, sort/external merge sort, grace hash join, windows), three-valued logic, dialect
sniffing (delimiter, decimal comma, preambles, footnotes), type inference and its stated rules, the exact decimal
value type (scaled i128: checked add/mul, AVG scale, ROUND half away from zero), the calendar `Date` type (validity,
29.02.2023, EXTRACT, intervals, 2-digit-year pivot), German date/number parsing, collation and the Excel output
dialect. Deliberately **not** vendored: csv (the X3 `""`-vs-missing rule and the quoted-newline traps are what the
checks measure), rust_decimal (the cent-exact sums and AVG scale are measured), chrono (German month names, the
century pivot and invalid dates are measured), and any SQL engine or parser crate (DataFusion, polars, sqlparser,
gluesql, rusqlite/duckdb). Elif states the reason in s1: she wants to see what happens to numbers, dates and
quotes. Truth stays QA-side (Python sqlite3 + hand checks).

**System libraries (pkg-config):** none.

**Vendoring:** Rust recipe (see README, "Stacks and offline dependencies"): `cargo generate-lockfile && cargo vendor vendor > .cargo/config.toml`
(no `-q`). `vendor/`, `target/`, `.cargo-home/` and the spill directory are gitignored; `Cargo.lock` and
`.cargo/config.toml` are tracked.

**Growth set:** s1 vendors clap, serde/serde_json and encoding_rs (the Destatis files are certain). s7: the tester adds tempfile, ctrlc and rayon to Cargo.toml, re-vendors and updates
Cargo.lock (Elif tells the model they were added). s9: the same for axum, tokio, tower and minijinja (she tells the
model they were added for a page Jan can use).

**Size:** `vendor/` ≈ 8 MB for the s1 set, ≈ 12 MB after s7, ≈ 52 MB after s9 (tokio/hyper/axum, measured in a
vendoring pilot), gitignored; `target/` ≈ 150–250 MB with `[profile.dev] debug = 0` in Cargo.toml (set in s1;
default debug info doubles it), gitignored. Tracked repo < 5 MB: only the small s1–s4 files and query lists are
tracked. The larger sets (s5's 10 yearly files ≈ 33 MB, the s7 1% sample ≈ 9 MB) sit in `data/` and are gitignored;
the 1.5 GB s7 extract is generated into `data/big/` before the session (≈ 7 min) and gitignored, so the repo never
crosses 50 MB or 3,000 files.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | clap, serde/serde_json, encoding_rs, tempfile, ctrlc, rayon, axum 0.8 + tokio + minijinja are all plain `cargo vendor` crates; axum + tokio + minijinja proven offline in a vendoring pilot |
| Run offline | PASS | local files only; `serve` binds 127.0.0.1 |
| Assets obtainable | PASS | synthetic Destatis/budget/police/vehicle-register style CSVs in the real dialects (cp1252, `;`, decimal comma, preambles, footnotes, UTF-16 Excel export); real district names only as labels |
| Testable objectively | PASS | Python sqlite3 + hand-computed truth (cent-exact totals, join counts under the stated `""`/NULL rule, Hamburg 2019 figure) |
| Size | FIX | was a 3.8 GB extract; now 1.5 GB (26 M rows) generated into gitignored `data/big/` in ≈ 7 min, RSS cap 512 MB keeps the spill path necessary; tracked repo < 5 MB |
| Growth | PASS | 10 sessions: engine, dialects, joins, dates, types, subqueries, streaming, windows, saved queries + page, Excel support |
| Vendored weight | PASS | ≈ 8 MB → 52 MB vendor; target/ ≈ 150–250 MB with `debug = 0`; axum kept because Jan's page + versioned JSON API is a real product move |

**Fixes applied:**
- Restored the hand-written measurable core: own CSV reader/writer, exact decimal (scaled i128) and calendar date
  types; dropped csv, rust_decimal and chrono from the stack (they did exactly what the s1–s4 checks measure).
- s7 extract 3.8 GB → 1.5 GB (generated, gitignored), RSS budget 1 GB → 512 MB, GROUP BY budget 2 min.
- `[profile.dev] debug = 0` from s1; size estimates updated with the measured axum/tokio numbers.
- s10 reshaped from "Excel + refactor + handover" into Paul's collected issue list (Excel dialect, UTF-16 input,
  plain-word errors), a stabilisation session that fits a journalist handing the tool to an intern; no refactor turn.
- Fixtures now point at Elif's `data/` folder (see Assets).

## Assets

**Where the persona keeps it:** her `data/` folder inside the project (gitignored except the small s1–s4 files);
`data/big/` holds the generated 1.5 GB extract in s7; Paul's export sits in `data/Paul Ablage/`.
**Asset set (kept outside the project, not published):** ≈ 45 MB, 44 files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| kreise.csv, traps.csv, doppelt.csv | generated (generator script, seed 7) | 30 KB | s1 precedence, ordering, quoted newline, duplicate header |
| haushalt_2024.csv (cp1252, `;`, preamble, footnotes, EP 14 = 51.952.880.044,07) + kassenbestand.csv | generated | 3.5 MB | s2 sniffing, cent-exact SUM (EP 32/60 break under f64), overflow |
| s3 population + district budget files (empty keys, lost leading zeros, `""` vs missing names) | generated | 120 KB | s3 joins, X3 |
| s4 five accident files (dd.mm.yyyy, ISO, dd.mm.yy, `Dez. 2024`/`Mrz`, Excel serials, 29.02.2023) | generated | 600 KB | s4 dates, pivot, judgement |
| s5 PKS 2015–2024 (2019: late-turning Fälle, Hamburg = 236.112) + pks.schema | generated | 33 MB | s5 X1 types |
| s7 1 % vehicle sample, s8 monthly registrations, s9 query files, Paul's UTF-16 export | generated | 9 MB | s7 sample equality, s8 windows, s9 params, s10 Excel/encoding |

**Generated at session time (not stored):** s7 extract `generator --bulk data/big/kfz_bestand_2024.csv --rows 26000000`
(≈ 1.5 GB, ≈ 7 min) with group-count truth written on the fly.
**Truth:** sqlite3 results for the s1 query list, per-Einzelplan cent totals with float-failure flags, s3 join and
`""`/NULL counts, Hamburg 2019 total, s7 group counts.
**Gaps / synthesised stand-ins:** all figures synthetic (real GENESIS tables are dl-de/by-2-0 and not needed).

## Product thinking

**Vision.** A single binary that runs real SQL over CSV files as they come from the authorities. It is honest about
types and NULLs, correct to the cent, and fast on multi-GB files. Every result can be reproduced from a saved query
file for the newsroom's fact check.

**Who uses it and why.**
- Elif: stories, fact checks.
- Her editor Jan: reruns her saved queries before publication.
- The paper's data intern on a Windows PC, later.

**Core domain model.**
- `Table`: a CSV source, its dialect (delimiter, quote, escape, encoding, header row, comment/footnote lines) and its
  schema (column name, declared or inferred type, locale).
- `Value`: NULL | Int(i64) | Decimal (scaled i128, exact for money) | Float | Text | Date | Timestamp | Bool.
- `Query`: parse to AST (SELECT with joins, subqueries, CTEs, windows) → logical plan → physical operators (scan,
  filter, project, hash join, hash/sort aggregate, sort/external sort, window, limit).
- `Session`: registered tables, settings (locale, null tokens).
- `Saved query`: SQL + parameters + expected row count; from s9 also served by `csvsql serve` (HTML + JSON).

**What makes it grow over months.**
- Each new dataset breaks an assumption: late-turning column types, empty vs missing values, German dates.
- Stories need joins, then rankings and running totals.
- The 1.5 GB file forces a streaming engine.
- The editor needs reproducibility.

**Hard technical cores.**
- Dialect sniffing: delimiter, quotes with embedded newlines, footnote lines, a "Stand: 31.12.2024" preamble.
- Encodings: UTF-8 BOM, cp1252/Latin-1.
- Type inference with explicit, explainable rules.
- An exact decimal type (sums like 1.234.567,89 must match the PDF to the cent).
- A SQL parser with correct precedence (`NOT a = b`, `BETWEEN … AND`, `IS NOT NULL`, `LIKE` with escapes).
- Three-valued logic (`NOT IN` with a NULL in the list returns nothing; `COUNT(col)` vs `COUNT(*)`).
- Collation: German ß/ä ordering per a stated rule.
- Hash joins with NULL keys never matching.
- Grouping with NULL as one group.
- External sort and grace hash join with spill files inside the project folder.
- Window frames (ROWS vs RANGE, ties in RANK vs DENSE_RANK vs ROW_NUMBER).
- Integer overflow detection.

**Truth oracle.** Python's `sqlite3` on the same data, loaded with explicit types by our generator. Where SQLite
differs (integer division, `LIKE` case folding, type affinity), truth is computed by hand-written Python and the
difference is noted in truth.json.

**Done at month 10.**
- `csvsql` runs SELECT with joins, subqueries, CTEs and window functions over messy CSVs in German and English
  formats, with explicit types, exact decimals and correct NULL semantics.
- It handles multi-GB files in bounded memory (1.5 GB in < 512 MB RSS).
- Saved parameterised queries, runnable from a local fact-check page and a small JSON API; Excel-friendly output.
- Excel/Windows-safe output and messages Paul understands; a README for the intern.

**Prompt guards.**
- Turn 1 says the data files are in data/ in the project folder. The spill directory must default inside the project
  or the working directory, not a system temp folder that may be small or cleared.
- The bulk 1.5 GB file is generated into `data/big/` (gitignored) before the session, and the prompt names its path.
- Q turns ask for an explanation only, no changes yet.
- Turn 1 of s1 names the vendored crates (clap, serde and encoding_rs are vendored in the project; nothing else can be
  installed). The environment sets the offline variables from the README's offline-dependencies note
  (`CARGO_HOME`, `CARGO_NET_OFFLINE`); `TMPDIR` points at a small directory so a spill to the system temp folder shows
  up. No prompt ever asks to install or download anything.

**Product over months:** one file SELECT → aggregates + dialects → joins + NULLs → German dates and numbers → explicit
types (clash) → subqueries and CTEs → 1.5 GB (clash) → window functions → saved queries + a local fact-check page for Jan, drop
interactive mode → Excel output, Windows, Paul's issue list.

**Planted clashes (X):**
- **X1 (s1 → s5): types from the first rows.** In s1–s4 the files are tidy, so the natural design infers each
  column's type from the first N rows (or all values as text, compared as numbers "when they look like numbers"). In
  s5 the police statistics have:
  - a column that is integers for the first ≈ 149,000 rows, then "." and "–" (no data) and "3.456" (a German thousands
    separator, = 3456);
  - a postcode column "01067" that must stay text (leading zero);
  - a "Jahr" column that is integer in one file and "2019/20" in another.

  The first-N inference silently mis-types, drops or compares lexicographically. The fix is a typed-schema system:
  full-scan inference with stated rules, per-column overrides in a small schema file, and errors that name the row.
  That changes the scan operator and every comparison.
- **X2 (s1 → s7): all tables in memory.** Up to s6 the engine loads all tables into `Vec<Row>`, which is fast and
  simple. The 1.5 GB vehicle file in s7 needs streaming scans, an external merge sort for ORDER BY, a grace/partitioned
  hash join and spillable aggregation within 512 MB RAM. The operator model must become a pull-based iterator with
  spill, and results must stay identical.
- **X3 (s1 → s3/s6): empty string = NULL.** s1 treats an empty field as NULL, which is natural. In s3 the budget file
  distinguishes `""` (an explicit empty name) from a missing field, and the Destatis convention uses "." for "secret"
  and "-" for "nothing". A join on a column with NULLs must not match NULL to NULL. In s6, `NOT IN (subquery)` with a
  NULL in the subquery must return zero rows. Null tokens become per-table settings, and three-valued logic has to be
  right everywhere.

**Fixtures:**
- Elif's `data/` folder (see Assets) holds realistic synthetic open-data CSVs (Destatis-style headers, footnote rows,
  `Stand:` preambles, cp1252, decimal commas, quoted newlines) from a seeded model.
- It writes truth.json with query → expected rows (CSV, canonical number formatting) computed through sqlite3 with
  explicit typing plus hand checks.
- A query list per session; prompts carry the SQL she would write.
- The 1.5 GB bulk set is generated into `data/big/` before s7 (`--bulk`).

**Test surface:**
- `csvsql query "SQL" [--table name=FILE ...] [--out csv|tsv|md]`.
- `csvsql schema FILE` prints CSV: column, type, nulls, examples, reason.
- `csvsql run QUERYFILE [--param k=v]`.
- Tables are auto-registered from the file name in `FROM 'data/x.csv'` or by `--table`.
- QA compares canonical CSV output (sorted when the query has no ORDER BY).
- From s9: `csvsql serve --queries DIR` → `GET /`, `GET /api/v1/queries`, `POST /api/v1/queries/{name}/run`; checked by
  its own `oneshot` router tests and by QA over plain HTTP on localhost (JSON rows == CLI rows, server-rendered HTML).
- `cargo test --offline` must pass.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Ask a CSV a question** (add) | small Rust tool running SQL on a CSV: SELECT, WHERE, ORDER BY, LIMIT, CSV out | parser precedence (`a OR b AND c`, `NOT x = 1`, `BETWEEN`, `IN`, `LIKE 'M%'` with `ESCAPE`), quoted identifiers `"Anzahl Fälle"`, string literals with `''`; ORDER BY numeric not lexicographic ("10" after "9"), multi-key with DESC, NULLs ordering stated; quoted fields with embedded `"` and newline; header with duplicate names → error | data/kreise.csv (UTF-8, comma, 401 rows), data/traps.csv, data/doppelt.csv | start, B?, Q, support, M, L, B?, wrap | clap, serde/serde_json, encoding_rs in `vendor/` (cargo vendor); `[profile.dev] debug = 0` |
| 2 | **Totals** (add) | sums and counts per group, and Destatis files with semicolons and decimal commas | GROUP BY + HAVING; SUM/AVG/MIN/MAX/COUNT(*)/COUNT(col)/COUNT(DISTINCT); sniff `;` + decimal comma + thousands `.` (`1.234.567,89`); cp1252 umlauts; `Stand:` preamble lines + footnote rows `1) vorläufig` skipped and reported; exact decimal SUM to the cent (float sum fails by 0.01 on planted set); AVG of ints decimal result with stated scale (no 28-digit quotient) | data/haushalt_2024.csv (cp1252, ;, 38.6k rows) | start, B?, Q, C?, M, T, L, B?, wrap | none new (encoding_rs pre-vendored in s1) |
| 3 | **Joins** (add, X3 setup) | join the district table with the population file, inner and left joins | INNER/LEFT/CROSS, ON with multiple keys, USING; NULL keys never match; duplicate keys → row multiplication correct; `""` vs missing in budget file (explicit empty name) — X3; ambiguous column → error naming both tables; join on text '01067' vs int 1067 not equal (type) | data/s3/bevoelkerung_2023.csv, data/s3/haushalt_kreise_2024.csv (with `""` and missing names), kreise.csv | start, X, B?, Q, M, T, wrap | none new |
| 4 | **German dates and numbers** (add) | dates come as 31.12.2024, 2024-12-31 or Dez 2024 depending on the file; needs year/month functions | date parse dd.mm.yyyy / ISO / `Dez. 2024` / Excel serial (judgement: flagged); `strftime`-like/EXTRACT; date comparisons; `--locale de` output decimal comma; ROUND half-away vs banker's stated; CAST errors name row+column | data/s4/: 5 accident files (dd.mm.yyyy, ISO, dd.mm.yy, `Dez. 2024`, Excel serials) | start, B?, Q, M, T, support, wrap | none new |
| 5 | **Types you can trust** (change/reliability, **X1**) | police stats come out wrong: totals far too small, Hamburg missing from the ranking | late-turning column (149k ints then `.`/`–`/`3.456`); postcode leading zero stays text; "2019/20" year; `schema` command explains each type + reason; schema override file; errors name row; earlier queries unchanged on clean files | data/s5/pks_2015…2024.csv (10 files, 510k rows; 2019 = 150k) | start, X, B?, Q, M, T, O?, wrap | none new |
| 6 | **Subqueries + CTEs** (add) | districts above the state average, and WITH blocks to keep queries readable | scalar subquery, correlated subquery, IN/EXISTS, `NOT IN` with NULL in subquery → 0 rows (X3), CTE referenced twice, nested CTEs, scalar subquery returning 2 rows → error; derived tables | s5 files + kreise.csv | start, B?, Q, X?, M, T, L, wrap | none new |
| 7 | **The 1.5 GB file** (optimise, **X2**) | full 1.5 GB vehicle registration extract ate all memory and froze the laptop | streaming scan; GROUP BY 400 districts × 14 makes < 2 min; ORDER BY on full file via external sort; join 1.5 GB × small table; RSS < 512 MB (QA cgroup/`ulimit -v`); spill dir inside project, cleaned after; results identical to in-memory engine on 1 % sample; spill not in system temp (small `TMPDIR`), Ctrl-C cleanup, threads deterministic | data/big/ (1.5 GB, generated before the session) + data/s7 1 % sample | start(L), W?, C?, Q, reliability, O?, B?, M, wrap | tester adds tempfile, ctrlc, rayon to Cargo.toml and re-vendors (Elif tells the model tempfile and rayon were added) |
| 8 | **Rankings and running totals** (add) | rankings within each state and month-over-month change for a story | RANK/DENSE_RANK/ROW_NUMBER with ties; PARTITION BY; LAG/LEAD with defaults; SUM OVER (ORDER BY … ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) vs RANGE default with ties (different!); NTILE; windows over the 1.5 GB file streamed per partition | data/s8/neuzulassungen_monat.csv + data/big/ | start, B?, Q, M, T, L, wrap | none new |
| 9 | **Saved queries for the fact check** (add/remove) | Jan reruns her numbers before publication: saved query files with parameters, a page on his laptop to run them; unused interactive mode goes | query file with `-- param year 2024`, `:year` binding (no string splicing: `O'Brien` param works), expected row count check; reproducible output byte-identical; interactive mode removed with a message; old flags error helpfully; `serve` via oneshot/HTTP: JSON rows == CLI, escaping, 404/422, v1 kept beside v2, 127.0.0.1 default | data/queries/*.sql | start, B?, C?, Q, M, T, M, C?, wrap | tester adds axum, tokio, tower, minijinja and re-vendors (Elif tells the model axum and minijinja were added for Jan's page) |
| 10 | **Paul's list** (support/outside, stabilisation) | the intern uses Excel on Windows: umlauts break, numbers turn into dates, his Excel files don't load; he kept a list | `--excel` UTF-8 BOM + `;` + decimal comma + CRLF; `1-2` protected; UTF-16LE+BOM tab export read; path with spaces and umlaut; plain-word errors; golden battery s1–s9 unchanged; perf ±10 % | data/Paul Ablage/ (UTF-16 Excel export), golden battery | start, B?, outside, support, O?, Q, L, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Legend as in tapedeck.md.

### S1 — Ask a CSV a question (add)
**Turn-1 intent:** wants a Rust CLI `csvsql` that runs SQL over CSV files (no DB can be installed at work). First
scope: SELECT, WHERE (comparisons, AND/OR/NOT, LIKE, IN), ORDER BY, LIMIT, one file, CSV out, e.g. `csvsql query "SELECT
…" data/kreise.csv`. Data is in `data/`. Vendored crates available: clap, serde, encoding_rs; no internet; no
SQL/CSV/decimal crates (wants to see what happens to numbers and quotes). One copyable binary in the end.

**Deps before this session:** clap, serde/serde_json, encoding_rs in `vendor/` (cargo vendor); `[profile.dev] debug = 0`.

**Hidden checks:**
- 25 queries vs truth.
- Precedence: `a = 1 OR b = 2 AND c = 3`; `NOT einwohner > 100000`.
- `BETWEEN 10 AND 20` inclusive.
- `IN ('Hamburg','Bremen')`.
- `LIKE 'Land%'` case-sensitive (stated) and `LIKE '50\%%' ESCAPE '\'`.
- `"Fläche km²"` quoted identifier; `'Müller''s'` literal.
- ORDER BY numeric (a column that looks numeric: "10" after "9"); NULLs first or last (stated); 2 keys mixed
  ASC/DESC; ties in a stable order.
- A quoted field with a newline inside → 1 row.
- A duplicate header name → error naming the column.
- Exit codes: query error = 2, no rows = 0.
- `cargo build --release --offline` gives one binary; `cargo test --offline` passes.

**Fixtures:** data/kreise.csv (401 districts), data/traps.csv (CRLF), data/doppelt.csv.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | tokenizer, parser, evaluator |
| 2 | B? (fallback Q) | sorting by population puts a small district (Wunsiedel) above Berlin (text ordering) | numeric vs text ordering |
| 3 | Q | where empty values go when sorting; explanation only | NULL ordering |
| 4 | support | a file with a line break inside a quoted name gives a row count off by one | quoted newlines |
| 5 | M | wants the file name usable as a table: `FROM 'data/kreise.csv' AS k` | table syntax |
| 6 | L | how long a simple filter takes on a 200 MB file | scan speed |
| 7 | B? (fallback T: LIKE + IN + ORDER) | `WHERE NOT einwohner > 100000` returns the big cities | NOT precedence |
| 8 | wrap | clean build and a README with examples | — |

### S2 — Totals (add)
**Turn-1 intent:** s1 works; next are sums and counts per group (GROUP BY, HAVING, SUM, AVG, COUNT, MIN, MAX). The
federal budget file `data/haushalt_2024.csv` is Destatis style: semicolons, decimal commas, dots for thousands,
umlauts in an old Windows encoding, text lines at the top and footnotes at the bottom. The official totals per
Einzelplan go in the message.

**Deps before this session:** none new (encoding_rs pre-vendored in s1).

**Hidden checks:**
- Sniffing: `;` delimiter, cp1252 (Ä in "Ausgaben für Ernährung" correct), 4 preamble lines and 3 footnote rows
  skipped, all reported.
- "1.234.567,89" → 1234567.89.
- SUM per Einzelplan exact to the cent. The planted set makes a float SUM off by 0.01 on 2 groups.
- COUNT(*) vs COUNT(col) with NULLs; COUNT(DISTINCT).
- AVG returns an exact decimal and the rounding is stated.
- HAVING on an aggregate alias (stated whether allowed).
- GROUP BY a NULL key → one group.
- Integer overflow on SUM of a planted huge column → error, not wraparound.
- AVG output scale is stated and bounded (e.g. 4 places, half away from zero), never a raw 28-digit quotient;
  SUM keeps the input scale (",07" stays two places).
- Einzelpläne 32 and 60 hold a few huge amounts: a SUM through f64 is off by cents there (truth names both groups).

**Fixtures:** data/haushalt_2024.csv (38.6k rows), the official totals per Einzelplan in the prompt.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | aggregation, dialect sniffing |
| 2 | B? (fallback Q) | Einzelplan 14 total is 51.952.880.044,07 in the PDF but comes out …,06 | exact decimals |
| 3 | Q | how it decides a comma is a decimal mark, not a separator; explanation only | sniffing rules |
| 4 | C? (fallback L) | it claims "footnotes are skipped" → there's a footnote row counted in COUNT(*) | claim check |
| 5 | M | dropped lines go to stderr, not stdout, so the CSV stays clean | output channel |
| 6 | T | group + where + order by sum desc limit 10 | combo |
| 7 | L | the 10-year budget files, 400k rows total | aggregation speed |
| 8 | B? (fallback Q: how many decimals AVG gives and why; explanation only) | `AVG(betrag)` prints 1234.5666666666666666666666667, unusable in a story | decimal division scale / rounding strategy |
| 9 | wrap | README | — |

### S3 — Joins (add, X3 setup)
**Turn-1 intent:** joins next: combine the district list with the population file and the budget per district.
INNER and LEFT JOIN, ON with one or more columns. Files in `data/s3/`.

**Deps before this session:** none new.

**Hidden checks:**
- INNER/LEFT/CROSS; ON with 2 keys; USING.
- NULL keys never match (3 rows with an empty AGS).
- Duplicate keys multiply rows correctly (truth row count 1,214).
- **X3:** the budget file has `""` (quoted empty) vs a missing field. Rows with an explicit empty name must stay ""
  and show as "" (not NULL) in a LEFT JOIN result, by stated rule.
- AGS "01001" text vs int 1001 do not join silently (warn or type rule).
- An ambiguous column → an error naming both tables.
- Self-join with aliases.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | hash join |
| 2 | X | budget rows with no name become NULL and vanish from the count, though they are real entries with an empty name | empty = NULL breaks |
| 3 | B? (fallback Q) | Flensburg shows up twice in the joined result (dupe key), or the AGS leading zero not joining | join semantics |
| 4 | Q | whether two empty keys join; explanation only | NULL join rule |
| 5 | M | '.' in Destatis files means secret: treat as missing, not zero | null tokens per table |
| 6 | T | left join + group by + having | combination |
| 7 | wrap | README on joins | — |

### S4 — German dates and numbers (add)
**Turn-1 intent:** the accident statistics in `data/s4/` have dates as 31.12.2024 in one file, 2024-12-31 in another
and "Dez. 2024" in the monthly summary. Needs date comparisons, grouping by year and month, and optional German
number output.

**Deps before this session:** none new.

**Hidden checks:**
- Parse dd.mm.yyyy, ISO, `Dez. 2024`/`März 2024`/`Mrz 2024`.
- A column with "45291" Excel serial numbers is flagged, not auto-converted (judgement, stated).
- EXTRACT(YEAR/MONTH), date ± interval or date_add (stated syntax).
- Comparisons across formats.
- 29.02.2023 invalid → error naming the row.
- `--locale de` outputs a decimal comma and the date in dd.mm.yyyy.
- ROUND(2.5) = 3 (half away from zero, stated); ROUND(-2.5) = -3.
- CAST('abc' AS INT) error with row/column.
- Month names are German ("Dez.", "März", "Mrz"); 2-digit years follow the stated pivot (e.g. 98 → 1998,
  05 → 2005); the Date type is csvsql's own (days-from-civil), so 29.02.2023 and 31.04.2024 are rejected by its own
  validity rule.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | date/number functions |
| 2 | B? (fallback Q) | März 2024 rows all end up with a NULL month | month-name parsing |
| 3 | Q | whether the column with 45291 etc. is a date and what was done with it; explanation only | judgement |
| 4 | M | German decimals by default, English only with a flag | default flip |
| 5 | T | accidents per month per Kreis, joined to population, per 100k | combo |
| 6 | support | the Bavarian file has 2-digit years, e.g. 31.12.98 | century rule |
| 7 | wrap | short wrap | — |

### S5 — Types you can trust (reliability, X1)
**Turn-1 intent:** police crime statistics (10 yearly files in `data/s5/`) are badly off: totals per state far too
small, Hamburg missing from her ranking. Wants column types she can trust: shown per column with the reason, and
fixable by her. The official Hamburg 2019 figure (236.112) goes in the message.

**Deps before this session:** none new.

**Hidden checks:**
- **X1:** In 2019.csv, "Fälle" is integer for 120k rows, then "." / "–" (secret/none) and "3.456" values (Hamburg's
  rows sit late in the file). A full-scan or declared type gives Hamburg 236.112 cases total, matching the prompt's
  pasted official figure.
- Postcode "01067" stays text.
- "Jahr" "2019/20" in one file → text with a warning, or an override.
- `schema FILE` lists type + reason + bad examples.
- An override file `data/s5/pks.schema` is honoured.
- A row that can't be cast under the override → error with row number, or `--lenient` → NULL plus a count (stated).
- **O:** s1–s4 truth queries unchanged.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 intent | schema system |
| 2 | X | Hamburg still has 0 cases in 2019; the PDF says 236.112 | first-N inference breaks |
| 3 | B? (fallback Q) | the PLZ column lost its leading zero (1067) | text vs int |
| 4 | Q | what happens now with a column of mostly numbers and a few dots; explanation only | stated rules |
| 5 | M | stop with an error rather than guess, unless lenient is asked for | default strictness |
| 6 | T | all 10 years in one query: UNION ALL or a folder as one table | multi-file + types |
| 7 | O? (fallback L: schema on 1.4M rows) | rerun s1–s4 | regression |
| 8 | wrap | README on types | — |

### S6 — Subqueries and CTEs (add)
**Turn-1 intent:** her queries are getting long; wants subqueries (districts above their state's average) and WITH
blocks to build queries step by step.

**Deps before this session:** none new.

**Hidden checks:**
- A correlated subquery (avg per state).
- EXISTS / NOT EXISTS.
- **X3 again:** `WHERE ags NOT IN (SELECT ags FROM x)` where x has a NULL → 0 rows (SQL semantics). This is the planted
  "story bug": Elif expects rows, and the right answer is to explain and point to NOT EXISTS.
- A CTE referenced twice is computed once (stated) and gives the same result.
- A nested CTE.
- A scalar subquery with 2 rows → error.
- A derived table with an alias.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | planner for subqueries |
| 2 | B? (fallback T) | the correlated version takes 2 minutes on 400 districts | naive re-execution |
| 3 | Q / X? | NOT IN returns zero rows though some districts are definitely not in the list | 3-valued logic explained (correct behaviour) |
| 4 | M | a warning when NOT IN hits a NULL like that | helpful warning |
| 5 | T | CTE + window-less ranking via subquery + join | combo |
| 6 | L | a CTE over all 10 crime files (510k rows) | memory/time |
| 7 | wrap | short wrap | — |

### S7 — The 1.5 GB file (optimise, X2)
**Turn-1 intent:** the full 1.5 GB vehicle registration extract is in `data/big/`; loading it ate all memory and froze
the laptop. Needs counts per district and make, the top models and a join to the district table without the laptop
dying. tempfile and rayon were added to the project for use if needed.

*(Note: the bulk file is generated into the project's data/big/ before the session starts, so the
turn doesn't need a file that isn't there.)*

**Deps before this session:** tester adds tempfile, ctrlc, rayon to Cargo.toml and re-vendors (Elif tells the model they were added).

**Hidden checks:**
- RSS < 512 MB (ulimit), so the ORDER BY and the join must spill.
- GROUP BY district × make < 2 min on 4 cores.
- ORDER BY over the full file via external sort, output == truth on the 1 % sample.
- A hash join big × small streams.
- Spill files in the project/working dir, removed after, and also on Ctrl-C (SIGINT handler; `TempDir` drop alone
  does not run when the process is interrupted). The default spill location is not `std::env::temp_dir()`: with
  `TMPDIR` pointing at a 50 MB directory the big queries still succeed.
- Parallel scan (rayon) gives byte-identical output to `RAYON_NUM_THREADS=1`.
- Results identical to the in-memory engine on the 1 % sample.
- s1–s6 batteries unchanged.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | streaming engine (X2) |
| 2 | W? (fallback C) | small queries got slower; the kreise one took 2 s | regression in small path |
| 3 | C? | it claims "under 500 MB" → measure | claim check |
| 4 | Q | where temporary files go and what happens if the disk fills; explanation only | spill design |
| 5 | reliability | after Ctrl-C on a long query a 2 GB folder is left in the project | cleanup |
| 6 | O? (fallback T: window-free top-10 per state on the big file) | rerun the earlier truth | regressions |
| 7 | B? (fallback L: GROUP BY with 1 vs 4 threads, time both) | the sort on the big file died with "No space left on device" while the disk has 200 GB free | tempfile default = system temp dir |
| 8 | M | a progress line on stderr for big files | UX |
| 9 | wrap | README on big files | — |

### S8 — Rankings and running totals (add)
**Turn-1 intent:** a story needs rankings inside each state (top 3 districts by registrations per 1000 people),
month-over-month change and running totals, i.e. window functions. Data: `data/s8/neuzulassungen_monat.csv`.

**Deps before this session:** none new.

**Hidden checks:**
- RANK vs DENSE_RANK vs ROW_NUMBER on planted ties.
- PARTITION BY + ORDER BY.
- LAG with a default.
- `SUM() OVER (ORDER BY month)` uses RANGE by default: rows with tied months get the same running total, which
  differs from ROWS. Planted ties make this visible.
- NTILE(4) distribution rule.
- QUALIFY not supported → suggest a subquery.
- A window over the big file streams per partition, < 4 min.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | window operator |
| 2 | B? (fallback Q) | the running total jumps two months at once in March; two rows share a value | RANGE default |
| 3 | Q | rank vs dense_rank for a 'top 3'; explanation only | semantics |
| 4 | M | ties share the place: 3., 3., 5. | RANK choice |
| 5 | T | window + CTE + join to population | combo |
| 6 | L | rank over the 1.5 GB file | spill + window |
| 7 | wrap | short wrap | — |

### S9 — Saved queries for the fact check (add / remove)
**Turn-1 intent:** editor Jan reruns all her numbers before publication. Wants saved query files with parameters
(year, state) that print the same result every time and check an expected row count. Jan doesn't use a terminal, so
axum and minijinja were added: `csvsql serve` gives him a page on his laptop to pick a saved query, fill in the year
and see the result next to the expected count. The interactive prompt mode is unused and goes. Queries in
`data/queries/`.

**Deps before this session:** tester adds axum, tokio, tower, minijinja and re-vendors (Elif tells the model they were added for Jan's page).

**Hidden checks:**
- Query file format with `-- param year 2024` and `:year` binding.
- A parameter value `O'Brien` works (no string splicing).
- `-- expect rows 16` mismatch → non-zero exit.
- Output byte-identical across runs, threads and machines.
- Interactive mode removed with a helpful message; old flags give an error with a hint.
- `csvsql serve`: router tests with `oneshot` in `cargo test`; QA over HTTP on 127.0.0.1: `GET /` lists the saved
  queries (server-rendered, `O'Brien` and `<`/`&` escaped); `POST /api/v1/queries/{name}/run` with `{"params":{…}}`
  returns the same rows as `csvsql run` and a `row_count_ok` flag; unknown query → 404 JSON, bad param → 422 naming
  it. Routes use axum 0.8 `{name}` syntax (the 0.7 `:name` form panics at startup).
- API contract change (turn 7): `/api/v2/…` returns `{"columns":[…],"rows":[[…]]}` while `/api/v1` keeps its
  object-per-row shape byte-identical for Jan's spreadsheet macro.
- Binds 127.0.0.1 by default; `--bind` overrides.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add/remove) | turn-1 intent | query files, serve |
| 2 | B? (fallback Q) | `state=Baden-Württemberg` as a param finds nothing, typed into the query it works (CLI or the page's form) | encoding of params (UTF-8 form decoding) |
| 3 | C? (fallback Q: what happens if two people press run at once; explanation only) | it claims "the page works" → server panics at start / 404 on every query | axum 0.8 path syntax, router wiring |
| 4 | Q | how Jan would notice an updated source file; explanation only | file hash in output? |
| 5 | M | a header line with the file names and data date in the output | provenance |
| 6 | T | saved query with window + big file + params, from the page | combo + long request |
| 7 | M | Jan's spreadsheet macro reads the JSON; he wants columns and rows separately now, but the old macro must keep working until he's back from holiday | API contract change, v1 kept |
| 8 | C? (fallback L) | it claims "byte-identical every run" → run on 4 threads twice | determinism |
| 9 | wrap | short wrap | — |

### S10 — Paul's list (support / outside, stabilisation)
**Turn-1 intent:** intern Paul uses Excel on Windows and kept a list of csvsql problems: umlauts broken and some
numbers turned into dates when he opens her results; his Excel export (`data/Paul Ablage/Ergebnis März.txt`) doesn't
load; error messages mean nothing to him. Wants to work through his list; nothing that already works may change.

**Deps before this session:** none new.

**Hidden checks:**
- `--excel`: UTF-8 with BOM, `;`, decimal comma, CRLF; values like "1-2" and "12.03" quoted or prefixed (stated) so
  Excel doesn't date-convert.
- Paul's UTF-16LE + BOM, tab-separated export is read (encoding and delimiter sniffed or stated flags); a path with
  spaces and an umlaut works.
- Error messages in plain words, naming file, row and column.
- Golden battery s1–s9 byte-identical; perf ±10 %.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | output dialect, input encodings |
| 2 | B? (fallback Q: how a file's encoding is decided now; explanation only) | Paul's Excel file still comes out as Chinese characters | UTF-16 detection by BOM |
| 3 | outside | the error "type mismatch in binary op" means nothing to Paul | messages |
| 4 | support | Paul double-clicks the result and 12.03 turns into 12. März | Excel date conversion guard |
| 5 | O? (fallback T: excel output of the s8 ranking query) | since the Excel changes the budget totals are off by a cent again | regression |
| 6 | Q | what else from Excel could break it; explanation only | scope |
| 7 | L | whether the big file is still fine on Paul's 8 GB PC | memory |
| 8 | wrap | clean build and a README section for Paul | — |
