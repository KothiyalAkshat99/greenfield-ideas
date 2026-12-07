# kwic — corpus concordancer and statistics for a linguistics thesis (Rust, Cargo, vendored clap/csv/regex/unicode-normalization/encoding_rs; memmap2+rayon from s6, local browse page from s9, offline)

**Domain:** linguistics / science · **Depth:** 4/5

**Persona:** Amara, 31, computational linguistics PhD student at the University of Ibadan, Nigeria, comparing Nigerian
Pidgin and Nigerian English in corpora she built (radio phone-ins, forum posts, a tagged subcorpus from a collaborator
in Lagos), growing from 2M to 80M words. AntConc freezes, and ethics approval keeps the data local. She writes Python
(spaCy, pandas) and R and knows log-likelihood, MI and logDice well; Rust is new. Junior. She wants every number
reproducible for her examiners and asks for the formula behind any statistic.

**Why not an existing tool:** AntConc is single-threaded and loads everything into memory. CQPweb/Sketch Engine are
server/web tools her ethics approval doesn't allow. The scripting route (NLTK) is slow and not reproducible enough for
her supervisor. She needs exact, versioned statistics with stated formulas.

## Stack

**Language / toolchain:** Rust 1.100 (edition 2021), Cargo, `cargo test --offline`.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| clap 4.5 (derive) | `build`/`freq`/`conc`/`colloc`/`keyness`/`disp`/`query` subcommands with typed statistic options | `vendor/` via `cargo vendor` | s1 |
| csv 1.3 | every CSV table out, speakers.csv and the variants table in | `vendor/` | s1 |
| serde + serde_json 1 | the index header (format version, corpus fingerprint, tokeniser version) and the s9 reproducibility report | `vendor/` | s1 |
| unicode-normalization 0.1 | NFC so "dé" and "dé" are one form, and the stacked Yoruba marks in s10 | `vendor/` | s1 |
| encoding_rs 0.8 | UTF-16 (BOM) and Latin-1/cp1252 decoding of old files | `vendor/` | s1 |
| regex 1 | attribute values in CQP queries (`[pos="V.*"]`), matched against the vocabulary, not per token | `vendor/` | s5 (pre-vendored in s1) |
| memmap2 0.9 + rayon 1.10 | the 80M-token index read through mmap (token array, suffix array) and a parallel build with deterministic output | `vendor/` | s6 |
| axum 0.8 + tokio + tower + minijinja 2 | `kwic serve`: a local browse page for supervision meetings and the examiners (query → KWIC with provenance), on 127.0.0.1 only (ethics); tested with `tower::ServiceExt::oneshot` | `vendor/` | s9 |

**Kept hand-written (the measurable core):** the tokeniser rules (apostrophes, numbers, URLs, emoji, sentence ends),
every statistic (G², MI/MI3, logDice, keyness, %DIFF, BIC, Juilland's D, Gries' DP) and its window counting, the
CQP-subset parser and token-sequence matcher, suffix-array construction, the index format and variant tables. No NLP
or corpus crate (rust-tokenizers, whatlang, tantivy) and no word segmentation by unicode-segmentation is used; Amara's
s1 intent gives the reason: her supervisor checks counts by hand, so what counts as a word must be explicit.

**System libraries (pkg-config):** none.

**Vendoring:** Rust recipe (see README, "Stacks and offline dependencies"): `cargo generate-lockfile && cargo vendor vendor > .cargo/config.toml`
(no `-q`). `vendor/`, `target/`, `.cargo-home/` and built indexes (`*.kwi`) are gitignored; `Cargo.lock` and
`.cargo/config.toml` are tracked.

**Growth set:** s1 vendors clap, csv, serde/serde_json, unicode-normalization, encoding_rs and regex (queries are on her
list from the start). s6: the tester adds memmap2 and rayon to Cargo.toml, re-vendors and updates Cargo.lock (the s6
message says they were added). s9: the same for axum, tokio, tower and minijinja (the s9 message says they were added
for a page the examiners can click through).

**Size:** `vendor/` ≈ 20 MB for the s1 set, ≈ 23 MB after s6, ≈ 52 MB after s9 (axum/tokio measured in a vendoring pilot), gitignored; `target/` ≈ 150–250 MB with `[profile.dev] debug = 0` (set in s1), gitignored. Tracked repo
< 5 MB: the sample corpora (≈ 3 M tokens of Pidgin + Nigerian English + tagged files ≈ 18 MB, and a 16 MB public-domain
English reference) sit in `corpus/` and are gitignored; the s6 archive (80M tokens ≈ 450 MB of text) is generated
into `corpus/archive/` before s6, its index (≈ 0.8–1 GB) lives in the gitignored `index/` folder.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | clap, csv, serde, unicode-normalization, encoding_rs, regex, memmap2, rayon, axum 0.8 + tokio + minijinja: plain `cargo vendor`; axum/minijinja proven offline in a vendoring pilot |
| Run offline | PASS | local corpus files; the browse page binds 127.0.0.1 only (ethics) |
| Assets obtainable | PASS | her real corpus is confidential in the story, so a synthetic Pidgin sample is exactly what the project would hold; reference English = 23 public-domain novels; tagged Lagos files and metadata generated |
| Testable objectively | PASS | generator truth from its own token stream (frequency list, `dey` co-occurrence counts, per-file counts) under stated tokenisation rules; statistics are closed formulas |
| Size | FIX | was 200M words (≈ 1.1 GB text + ≈ 2 GB index); now 80M tokens ≈ 450 MB generated before s6, index ≈ 1 GB, build < 10 min, all gitignored; tracked repo < 5 MB |
| Growth | PASS | counts, collocations, keyness, tagged data, queries, index, variants, metadata, examiner page, a second language |
| Vendored weight | PASS | vendor ≈ 20 → 52 MB; target ≈ 150–250 MB with `debug = 0`; axum kept: the supervision/examiner page with CSV download is a real product move |

**Fixes applied:**
- s6 rescaled from 200M to 80M tokens (index build < 10 min on 4 cores, RSS < 2 GB; conc RSS < 512 MB); persona,
  Done-at-month-10 and X2 updated.
- `[profile.dev] debug = 0` from s1; size estimates use the measured axum/tokio numbers.
- Fixtures point at her `corpus/` folders (pidgin, naija_english, reference_english, lagos_tagged, variants.csv,
  speakers.csv).
- s10 reshaped from "refactor + handover" into support for Chidi's Yoruba corpus (stacked tone marks, NFD from a Mac,
  per-language tokeniser profile) with the README as the handover; no refactor.

## Assets

**Where the persona keeps it:** `corpus/` inside the project (gitignored): `pidgin/`, `naija_english/`,
`reference_english/`, `lagos_tagged/`, `variants.csv`, `speakers.csv`; the s6 archive in `corpus/archive/`.
**Asset set (kept outside the project, not published):** ≈ 33 MB, 91 files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| pidgin/: 40 radio phone-in + forum files, ≈ 2.03M tokens, UTF-16/Latin-1/BOM/CRLF/NFD traps | generated (generator script, seed 23) | 12 MB | s1 tokens/KWIC, s2 collocations, s3 dispersion, s5 patterns, s8 groups |
| naija_english/: 20 files, ≈ 1M tokens | generated | 5.6 MB | s3 keyness |
| reference_english/: 23 novels (Austen, Dickens, Equiano, Conrad, Joyce's Dubliners …), 2.9M words | Project Gutenberg texts via the PGLAF mirror, public domain in the US; PG header/footer and trademark lines removed | 16 MB | s3 keyness vs a general reference, zero-frequency cases |
| lagos_tagged/: vertical `.vrt` with `<doc>/<s>`, `word_TAG` file | generated | 100 KB | s4 X1 token records |
| variants.csv, speakers.csv | generated | 6 KB | s7 X3, s8 metadata |

**Generated at session time (not stored):** s6 archive `generator --bulk corpus/archive --tokens 80000000`
(≈ 450 MB, ≈ 5 min); s10 Chidi's Yoruba sample (short tone-marked word list, made by the session fixture script).
**Truth:** frequency list, `dey` L4–R4 co-occurrence with MI/logDice, per-file token/`sha`/`dey` counts, reference
tokenisation rules (a written rules file).
**Gaps / synthesised stand-ins:** no real Nigerian Pidgin text (NaijaSynCor and similar are CC BY-NC-SA); the
template-generated sample is more repetitive than speech.

## Product thinking

**Vision.** A fast, honest local concordancer. The same input gives the same numbers every time. Every statistic
states its formula and window. It scales to hundreds of millions of tokens on a laptop.

**Who uses it and why.** Amara daily for analysis and thesis tables. Her supervisor checks numbers. In month 8 the
Lagos collaborator sends tagged data, and in month 9 a second student wants to use the tool.

**Core domain model.**
- `Corpus` = documents with metadata (speaker, region, genre, year), parsed from file headers or a CSV.
- `Token` = surface + normalised form + optional lemma/POS + offsets.
- `Index` = a token-id array + vocabulary + suffix array (positions sorted by following context) + document boundary
  table.
- `Query` = a token pattern over attributes.
- `Hit` = position + document.
- `Stats` = frequency/collocation/keyness/dispersion computed from counts with explicit parameters (window, min
  frequency, measure).
- `Normalisation table` = variant → canonical.

**What makes it grow over months.** More data, a reference corpus for keyness, tagged data, an examiner's question
about dispersion, spelling variation, and subcorpora by speaker.

**Hard technical cores.**
- Unicode tokenisation:
  - NFC, so "dé" and "dé" are one form;
  - apostrophes ’ vs ' as word-internal ("don't", "na im");
  - hyphens, numbers with commas, emoji and URLs as single tokens;
  - case folding with Turkish-free rules.
- KWIC with sort by L1/L2/R1/R2.
- Statistics:
  - log-likelihood (G²) with zero-cell handling;
  - MI and MI3, t-score, logDice;
  - collocation span counting that does not cross document or sentence boundaries;
  - keyness with %DIFF and the BIC approximation;
  - Juilland's D over equal parts, and dispersion with unequal document sizes (Gries' DP).
- CQP-like query parsing (`[pos="V.*"] [word="dey"]`).
- Suffix-array construction for 80M tokens (u32 ids, SA-IS or prefix-doubling), plus a versioned disk format read
  through memmap2 from s6.

**Done at month 10.** `kwic build` → an index, then `kwic freq|ngrams|conc|colloc|keyness|disp|query` over subcorpora.
It handles plain text, tagged and vertical input, has normalisation tables, makes a reproducibility report (corpus
hash, tool version, parameters), and handles 80M tokens with queries in seconds. A local browse page (127.0.0.1)
shows the same KWIC and statistics with their provenance for supervision meetings. There is a README for the second
student.

**Prompt guards.**
- Her sample corpus sits in `corpus/` before each session (synthetic, with planted collocations; see Assets).
- Turn 1 says the real corpus can't leave her machine (ethics) and a sample is in `corpus/pidgin`.
- Bug prompts give the word and the number she sees vs what her supervisor computed by hand.
- Q turns ask for an explanation only, with no changes yet.
- Turn 1 of s1 names the vendored crates (clap, csv, serde, unicode-normalization, encoding_rs and regex, no internet,
  nothing else). The environment sets the offline variables from the README's offline-dependencies note (`CARGO_HOME`,
  `CARGO_NET_OFFLINE`). No prompt ever asks to install or download anything.

**Product over months:** frequency + KWIC → collocations → keyness + dispersion → tagged input (clash) → query
language → 80M index (clash) → spelling variants (clash) → subcorpora by speaker/region → reproducibility report +
local browse page + remove a statistic → Chidi's Yoruba corpus.

**Planted clashes (X):**
- **X1 (s1 → s4): token = string vs multi-attribute tokens.** s1–s3 work on plain text, so a token is a normalised
  string and every count is a `HashMap<String, u64>`. In s4 the Lagos data is in vertical format (word, lemma, POS
  per line, `<s>`/`<doc>` structure) and "word_TAG" format. Now she wants collocations by lemma, KWIC filtered by POS,
  and frequency of "dey" as verb vs as copula. A string-keyed design has to become token records with attribute
  columns, and sentence boundaries come from markup instead of punctuation.
- **X2 (s1 → s6): scan per query vs persistent index.** Up to s5 every command re-reads and re-tokenises the folder:
  fine at 2M words. At 80M (s6), every query costs minutes and RAM explodes from storing strings. She needs a built
  index (vocabulary ids, token array, suffix array or postings) that is built once, versioned and reloaded, and every
  statistic must give the same numbers from the index as from the scan path.
- **X3 (s1 → s7): case-folded identity vs variant tables.** Identity is lowercased NFC text. In s7 she needs Pidgin
  spelling variants grouped ("dey/de/dé", "wetin/wettin"; multi-word variants are out of scope and refused). There is a
  diacritic-insensitive option, but the KWIC must still show the original spellings, and frequency tables show
  both canonical and variant counts. Normalising at tokenisation time loses the originals. Normalising at query time
  breaks the index from s6. It needs a two-layer identity.

**Fixtures:**
- Amara's `corpus/` sample (see Assets) is generated from hand-written Pidgin sentence templates with planted collocations
  of known strength.
- Unicode traps: decomposed diacritics, curly apostrophes, NBSP, zero-width joiner, mixed CRLF, a UTF-16 file, a
  Latin-1 file.
- Metadata headers.
- Truth by a pure-Python reference that implements every statistic with the formulas stated in truth.json:
  - G² with natural log, 0·log0 = 0;
  - MI log2;
  - logDice 14 + log2(2f/(f1+f2)).
- The 80M archive is generated into `corpus/archive/` (gitignored) before s6.

**Test surface:**
- `kwic freq DIR [--min N]` (CSV rank, form, freq, per_million).
- `kwic conc DIR WORD --width 5 --sort R1`.
- `kwic colloc DIR WORD --span 4 --measure ll|mi|t|logdice --min 5`.
- `kwic keyness DIR REFDIR`, `kwic disp DIR WORD --parts 10`.
- `kwic query INDEX 'CQP'`, `kwic build DIR -o INDEX`.
- `--script FILE`.
- From s9: `kwic serve INDEX` → `GET /`, `GET /conc?q=…&offset=&limit=`, `GET /conc.csv?…`; checked through its own
  `oneshot` router tests and by QA over plain HTTP on 127.0.0.1 (no browser).
- `cargo test --offline` must pass.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Word lists and concordance** (add) | own Rust concordancer: word frequency list and KWIC lines for a word, as CSV | NFC (dé = de+◌́); ’ vs ' inside words; "na'im"; numbers "1,000" one token; URL/emoji single tokens; CRLF + BOM + UTF-16 file + Latin-1 file (stated detection); KWIC context doesn't cross files; sort R1 then R2 stable | corpus/pidgin/: 2M-token sample, 40 files, encoding traps (UTF-16, Latin-1, BOM, CRLF, NFD) | start, B?, Q, M, L, T, wrap | clap, csv, serde/serde_json, unicode-normalization, encoding_rs, regex in `vendor/` (cargo vendor); `[profile.dev] debug = 0` |
| 2 | **Collocations** (add) | which words go with 'dey': log-likelihood, MI, logDice, span 4 | contingency cells exact vs reference; span L4–R4 not crossing doc/sentence; node excluded; min freq filter applied before ranking; zero cells; MI on f=1 noise (judgement: min freq); ties ordered | corpus/pidgin/ (planted dey + verb collocates; truth counts) | start, B?, Q, M, T, L, wrap | none new |
| 3 | **Keyness and dispersion** (add) | key words of the Pidgin corpus vs the English one; whether 'sha' is spread out or one speaker | G² keyness exact, %DIFF, sign (positive/negative keywords), BIC; Juilland's D with 10 equal parts; Gries DP with unequal docs; word absent in reference (zero) | corpus/naija_english/ + corpus/reference_english/ (23 PD novels, 2.9M words); 'sha' clustered in 2 files | start, B?, Q, M, C?, T, wrap | none new |
| 4 | **Tagged data from Lagos** (support, **X1**) | collaborator sent tagged files (vertical and word_TAG); lemma and POS needed | vertical with `<doc>` `<s>`; word_TAG with tags containing `_`(rightmost split); lemma collocations; POS filter in conc; sentence boundaries from markup; mixed plain+tagged corpus | corpus/lagos_tagged/ (vertical .vrt + word_TAG) + plain files | start, X, B?, Q, M, O?, wrap | none new |
| 5 | **Queries** (add) | patterns: 'dey' followed by a verb, or 'go' + anything + 'come' | CQP subset: `[attr="regex"]`, `[]`, `[]{0,2}`, `&`, `\|`, `!=`, within s; anchored regex (full match); case flag %c; diacritic flag %d; error messages with column | corpus/pidgin/ (planted `dey` + verb, `go … come`) | start, B?, Q, M, T, L, wrap | none new (regex pre-vendored in s1) |
| 6 | **80 million words** (optimise, **X2**) | the full radio archive is added (80M words); every query takes minutes | build index < 10 min on 4 cores, RSS < 2 GB (or disk-backed stated); freq/conc/colloc/keyness from index == scan path on 2M; conc for common word < 2 s; index versioned, stale index detected (corpus changed); mmap RSS < 1 GB per query; atomic rename (no in-place truncate); 1 vs 4 threads identical | corpus/archive/ 80M tokens (generated before the session, ≈ 450 MB) | start(L), X, W?, C?, Q, reliability, B?, wrap | tester adds memmap2 and rayon to Cargo.toml and re-vendors (the turn-1 message mentions them) |
| 7 | **Spelling variants** (add, **X3**) | Pidgin has no fixed spelling (dey/de/dé are one word): group them but show what was written | normalisation table (CSV) incl. diacritic-insensitive mode; KWIC shows original; freq shows canonical + variant breakdown; collocation counts on canonical; index unchanged or rebuilt (stated); table edit → no full rebuild if design allows | corpus/variants.csv + pidgin/ (dey/de/dé, wetin/wettin) | start, X, B?, Q, M, T, wrap | none new |
| 8 | **Speakers and regions** (add) | per speaker group: Lagos vs Port Harcourt, callers vs presenters | metadata from headers + CSV; subcorpus freq per million; keyness subcorpus vs rest; dispersion across speakers; missing metadata → "unknown" group counted; regex on metadata values | corpus/speakers.csv (some regions blank) | start, B?, T, Q, M, L, wrap | none new |
| 9 | **For the examiners** (outside/remove) | examiners want every table reproducible; a page for supervision meetings; drop t-score (supervisor says it confuses) | report file: corpus hash, tokeniser version, parameters, per-command; rerun identical bytes; t-score removed with message, old scripts fail clearly; thread count doesn't change output; `serve` via oneshot/HTTP: paging, escaping, CSV download == CLI bytes, 127.0.0.1 only | all of corpus/ | start, outside, remove(M), C?, Q, O?, M, B?, L, wrap | tester adds axum, tokio, tower, minijinja and re-vendors (the turn-1 message mentions them) |
| 10 | **Chidi's Yoruba corpus** (support/outside) | Chidi will use it for Yoruba (tone marks, underdots, files from a Mac); her numbers must not change; README | stacked combining marks never split; NFD = NFC counts; per-language profile; Pidgin golden outputs byte-identical; `%d` search | Chidi's tone-marked sample (generated at session time) | start, B?, M, O?, outside, Q, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

### S1 — Word lists and concordance (add)
**Turn-1 intent:** wants her own Rust concordancer `kwic` for her PhD corpora (Nigerian Pidgin and English). First
scope: a word frequency list for a folder of text files, and KWIC lines for a word with 5 words of context each side,
sortable by the following word; both as CSV. clap, csv, serde, unicode-normalization, encoding_rs and regex are in the
project, no internet, only those. Word rules written out in the code, since her supervisor checks counts by hand. The
real corpus can't leave her laptop (ethics); a sample is in `corpus/pidgin/`.

**Deps before this session:** clap, csv, serde/serde_json, unicode-normalization, encoding_rs, regex in `vendor/` (cargo vendor).

**Hidden checks:**
- Token counts equal the reference.
- "dé" in NFC and NFD is one form.
- "don’t" with a curly apostrophe is one token, equal to "don't" (or kept separate and stated).
- "1,000" is one token; emoji 😂 and URLs are each one token.
- UTF-16LE file with BOM decoded; Latin-1 file detected or reported (not silently mojibake).
- CRLF doesn't create empty tokens.
- KWIC context stops at the file edge. Sort R1 is stable, then by file and position.
- Per-million figures are rounded to 2 decimals, stated.
- UTF-16 is found by its BOM; a Latin-1 file (invalid UTF-8) is decoded as windows-1252 by a stated rule and named
  on stderr, not decoded lossily with U+FFFD.
- `cargo build --offline` and `cargo test --offline` pass from the vendored set.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | tokenizer + counts |
| 2 | B? (fallback Q: how a word is decided, explain only) | 'dé' appears twice in the list with different counts | NFC |
| 3 | Q | whether don’t with the curly apostrophe is the same word as don't | apostrophe policy |
| 4 | M | numbers shouldn't be in the word list at all | filter option |
| 5 | L | sample copied 20 times (40M words): how long does freq take | scaling baseline |
| 6 | T | KWIC for the 10 most frequent words in one go | freq + conc |
| 7 | B? (fallback ergonomics: context width 10) | one file shows ??? everywhere; it comes from an old Windows laptop | Latin-1 |
| 8 | wrap | README, clean build | — |

### S2 — Collocations (add)
**Turn-1 intent:** collocations next. For a node word like 'dey': which words occur near it more than chance, with
log-likelihood, MI and logDice, span 4 left and right, minimum frequency 5. Her supervisor will hand-check a few, so
the counting must be stated exactly.

**Deps before this session:** none new.

**Hidden checks:**
- Window counts match the reference: the node is not counted as its own collocate; two node occurrences within one
  window are counted once per node occurrence (standard).
- Windows don't cross file or sentence boundaries (`.?!` + newline rule stated).
- G² exact to 1e-6 with zero-cell handling; MI log2; logDice.
- The min-frequency filter is applied to the co-occurrence frequency (stated).
- Ranking ties are broken by frequency then form.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | contingency computation |
| 2 | B? (fallback Q) | for 'dey', 'go' has LL 412, her supervisor gets 398 by hand | window/boundary counting |
| 3 | Q | why MI puts all the rare words on top (explain only) | MI bias, min freq |
| 4 | M | span 3 left / 1 right for this question, keep 4/4 as default | asymmetric span |
| 5 | T | collocates plus KWIC of the top collocate in one go | combine |
| 6 | L | 40M copy: colloc for the very frequent 'na' took X min | performance |
| 7 | wrap | README with the formulas | — |

### S3 — Keyness and dispersion (add)
**Turn-1 intent:** two things for chapter 4: key words of the Pidgin corpus against the English one (log-likelihood
and %DIFF), and how evenly a word is spread; she suspects 'sha' is mostly one chatty caller. Reference sample in
`corpus/naija_english/`, a big general English reference in `corpus/reference_english/`.

**Deps before this session:** none new.

**Hidden checks:**
- Keyness G² exact; positive and negative keywords separated; %DIFF with a zero reference count reported as Inf (not
  a crash); BIC.
- Juilland's D with 10 equal-size parts (by tokens, not files).
- Gries' DP on documents of unequal size.
- 'sha' clustered in 2 documents: D ≈ truth ±1e-6.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | stats |
| 2 | B? (fallback Q) | %DIFF for 'wahala' says NaN | zero reference |
| 3 | Q | D for 'sha' is 0.31 but DP is 0.62; which to trust (explain only) | measures |
| 4 | M | parts per speaker file, not equal slices | dispersion units |
| 5 | C? (fallback L) | it claims "keyness uses Rayson's formula" → check expected values | claim |
| 6 | T | keywords with a dispersion column next to each | combine |
| 7 | wrap | README | — |

### S4 — Tagged data from Lagos (support, X1)
**Turn-1 intent:** the Lagos collaborator sent tagged data: some files one token per line with word, lemma and POS
plus doc and sentence markers, others like 'dey_VB'. Wants collocations by lemma and KWIC only where 'dey' is a verb;
the old plain files must still work. Samples in `corpus/lagos_tagged/`.

**Deps before this session:** none new.

**Hidden checks:**
- Vertical format with `<doc id=…>`, `<s>`, tab-separated, blank lines.
- word_TAG with the tag split at the rightmost `_` ("e_mail_NN").
- Lemma-level collocations exact.
- A POS filter in conc.
- Sentence boundaries from `<s>` instead of punctuation for tagged files.
- A mixed folder works: plain files have no lemma, and that is reported for lemma queries.
- s1–s3 numbers on plain data are unchanged.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | token record model |
| 2 | X | lemma collocations look exactly like word ones, and dey-as-verb finds every dey | attributes actually used |
| 3 | B? (fallback Q) | 'e_mail_NN' comes out as word 'e', tag 'mail_NN' | rightmost split |
| 4 | Q | where a sentence ends in tagged files now (explain only) | boundaries |
| 5 | M | freq list by lemma+POS, e.g. dey/VB and dey/COP separately | attribute combination |
| 6 | O? (fallback L) | rerun s1–s3 battery | regressions |
| 7 | wrap | README on formats | — |

### S5 — Queries (add)
**Turn-1 intent:** pattern search, not just words: 'dey' followed by a verb; 'go', then up to two words, then 'come';
words starting with 'wah'. CQP-like syntax (as in her old course) is fine: `kwic query`.

**Deps before this session:** none new (regex pre-vendored in s1).

**Hidden checks:**
- `[word="dey"] [pos="V.*"]`, `[lemma="go"] []{0,2} [lemma="come"]`, `[word="wah.*"%c]`, `&`, `|`, `!=`,
  `within s`.
- Regex anchored as a full match.
- Hit counts equal the reference; overlapping hits: leftmost-longest, non-overlapping (stated).
- Syntax error → message with column.
- Diacritic-insensitive `%d`.
- Attribute regexes are compiled once and matched against the vocabulary (ids), not re-run per token: the gap query on
  the 40M copy finishes < 5 s.
- An invalid regex (`[word="(dey"]`) → message with the column from the regex error, not a panic.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | parser + matcher |
| 2 | B? (fallback Q) | `[word="wah.*"]` also finds 'awahala' | anchoring (regex crate `is_match` is unanchored; needs `^(?:…)$`) |
| 3 | Q | whether 'go go come come' counts once or twice for go [] [] come (explain only) | overlap policy |
| 4 | M | case-insensitive by default, she always forgets %c | default change |
| 5 | T | collocations of whatever a query finds | query → stats |
| 6 | L | the gap query on the 40M copy takes X | matcher efficiency (regex per token vs per vocabulary entry) |
| 7 | wrap | README with examples | — |

### S6 — 80 million words (optimise, X2)
**Turn-1 intent:** the full radio archive is added, about 80 million words (`corpus/archive/`). Every command takes
minutes and the laptop fan screams. Wants something built once that then answers fast, with numbers exactly as
before. She added memmap2 and rayon to the project in case they help.

**Deps before this session:** tester adds memmap2 and rayon to Cargo.toml and re-vendors (the turn-1 message mentions them).

**Hidden checks:**
- Generated 80M-token archive: build < 10 min on 4 cores, RSS < 2 GB.
- conc on a 1M-hit word, first page < 2 s; colloc for a mid-frequency word < 10 s.
- Every statistic from the index equals the scan path on the 2M sample (byte-identical CSV).
- The index stores a corpus fingerprint; a changed file → "index is stale" error.
- Interrupted build leaves no half-index that loads (written to a temp name in the same directory, then renamed).
- Querying reads the index through mmap: RSS for a conc on the 80M index < 512 MB; the build with rayon gives a
  byte-identical index for 1 and 4 threads.
- Rebuilding while a `kwic` process has the old index mapped does not crash that process (new file + rename, never
  truncate in place).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | index design |
| 2 | X | query/colloc still re-read all the text files; only conc is fast | all commands on index |
| 3 | W? (fallback C) | freq from the index gives 3 fewer 'dé' than before | NFC/normalisation drift |
| 4 | C? | it claims "build takes 5 min" → measure | claim |
| 5 | Q | whether adding one file redoes everything (explain only) | incremental policy |
| 6 | reliability | the laptop slept during the build; now it says index broken | atomic build |
| 7 | B? (fallback L: build with 1 vs 4 threads, compare files) | rebuilt the index while a colloc ran in another window, and that one died with 'bus error' | truncating a mapped file in place |
| 8 | wrap | README on build | — |

### S7 — Spelling variants (add, X3)
**Turn-1 intent:** Pidgin has no fixed spelling: dey, de and dé are one word; wetin is sometimes wettin. Wants a
variants file she maintains that groups them for counts and stats, while the concordance still shows what people
actually wrote. Plus an option to ignore accents altogether.

**Deps before this session:** none new.

**Hidden checks:**
- Variants CSV (variant, canonical); a multi-word variant gets an error or support (stated).
- freq shows canonical totals plus a variant breakdown.
- Collocations on canonical forms; KWIC shows the originals.
- Accent-insensitive mode.
- Editing the table works without a full index rebuild if the design allows (query-time mapping on vocabulary ids),
  else a stated rebuild.
- Without a table, numbers are identical to s6.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | two-layer identity |
| 2 | X | KWIC now shows 'dey' everywhere, even where people wrote 'dé' | originals lost |
| 3 | B? (fallback Q) | after adding 'de' to dey, the French 'de' in the English corpus got merged too | per-corpus tables judgement |
| 4 | Q | whether changing the variants file needs a rebuild (explain only) | design |
| 5 | M | variants apply only to her Pidgin corpus, never the reference | scoping |
| 6 | T | keyness with variants grouped | combine |
| 7 | wrap | README | — |

### S8 — Speakers and regions (add)
**Turn-1 intent:** everything per speaker group: Lagos vs Port Harcourt callers, presenters vs callers. The radio files
have a header with speaker id and region; `speakers.csv` covers the rest.

**Deps before this session:** none new.

**Hidden checks:**
- Metadata from headers plus CSV (the CSV overrides headers, stated).
- Subcorpus selection syntax.
- Per-million figures per group.
- Keyness of a group vs the rest.
- Dispersion across speakers.
- Missing metadata goes into an "unknown" group and is counted.
- Totals across groups equal the whole corpus.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | metadata model |
| 2 | B? (fallback Q) | the groups add up to more words than the whole corpus | double counting |
| 3 | T | collocations of 'abeg' for Lagos callers only | subcorpus + stats |
| 4 | Q | what happens to files without a region (explain only) | unknown group |
| 5 | M | region from the CSV wins over the header | precedence |
| 6 | L | subcorpus keyness on the 80M index: how fast | perf |
| 7 | wrap | README | — |

### S9 — For the examiners (outside / remove)
**Turn-1 intent:** her examiners will want to reproduce every table: each command writes a small report (corpus
fingerprint, settings, kwic version). For supervision meetings, a page on her laptop where the supervisor types a query
and clicks through the concordance with the same report underneath; she added axum and minijinja for that. It must stay
on her laptop only (ethics). Her supervisor wants t-score dropped because it confuses readers.

**Deps before this session:** tester adds axum, tokio, tower, minijinja and re-vendors (the turn-1 message mentions them).

**Hidden checks:**
- Report includes corpus hash, tokenizer/normalisation version, all parameters and command line.
- Rerunning gives identical CSV bytes; thread count doesn't change output order.
- `--measure t` → "removed" message, exit ≠ 0.
- Old saved scripts with t fail clearly.
- `kwic serve`: router tests with `oneshot` in `cargo test`; QA over HTTP on 127.0.0.1: `GET /conc?q=dey&offset=0&limit=50`
  gives 50 rows whose text equals the CLI's first 50; `offset` past the end → empty page, not 500; forum text with
  `<3`, `<b>` and `&` is escaped in the HTML; `GET /conc.csv` is byte-identical to `kwic conc` with the same options;
  every page shows the report (fingerprint, version, parameters).
- Binds 127.0.0.1 only; a `--bind 0.0.0.0` request is refused or needs an explicit `--allow-remote` (stated, ethics).
- A 1M-hit query streams pages; the server never builds all hits as HTML (one request < 2 s on the 80M index).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (outside) | turn-1 ask | provenance |
| 2 | remove (M) | old scripts using t should say what to use instead | removal |
| 3 | C? (fallback B?) | it claims "results identical regardless of threads" → run 1 vs 8 threads | determinism |
| 4 | Q | whether old numbers change after a kwic upgrade next year (explain only) | versioning |
| 5 | O? (fallback L) | rerun all batteries | regressions |
| 6 | M | report as one line at the top of the CSV instead of a separate file | format (and the page's CSV download follows) |
| 7 | B? (fallback T: page query with variants + subcorpus) | on the page, a forum post with a heart <3 makes the rest of the line vanish | template escaping |
| 8 | L | on the page 'na' (1.4M hits) spins forever | paging, no full materialisation |
| 9 | wrap | README | — |

### S10 — Chidi's Yoruba corpus (support / outside)
**Turn-1 intent:** Chidi, a new PhD student in the group, wants kwic for his Yoruba corpus: tone marks and underdots,
sometimes two marks on one letter, files from a Mac. Must work for his language without changing anything in her
Pidgin numbers. Plus a README he can follow; he has never used a terminal tool like this.

**Deps before this session:** none new.

**Hidden checks:**
- Yoruba tone marks with stacked combining marks (ẹ́, ọ̀, ṣ) are NFC-merged and never split inside a word; NFD
  input from a Mac gives the same counts as NFC input.
- A per-corpus language profile (stated: config file or flag) holds the tokeniser rules (elision `n'ílé` one token
  or two, stated); the Pidgin profile reproduces every earlier output byte-identically.
- A diacritic-insensitive search (`%d`) finds `ile`, `ilé`, `ílé`.
- Help text per command; README walk-through runs as written.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | language profiles, combining sequences |
| 2 | B? (fallback Q: how a Yoruba word boundary is decided, explain only) | words with two accents on one letter get cut in half in the KWIC | grapheme vs code point |
| 3 | M | Chidi wants n'ílé as one word; her na'im rule must not change | per-profile rules |
| 4 | O? (fallback L: index build for Chidi's 5M sample) | after the Yoruba change her 'dey' collocations differ by 1 | regression |
| 5 | outside | Chidi asks what the difference between conc and query is | docs/naming |
| 6 | Q | what would change for a corpus 10× bigger (explain only) | design limits |
| 7 | wrap | README for Chidi | — |
