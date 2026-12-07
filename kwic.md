# kwic — corpus concordancer and statistics for a linguistics thesis (Rust, std only, offline)

**Domain:** linguistics / science · **Depth:** 4/5

**Persona:** Amara, 31, linguistics PhD student in Leeds. She compares Nigerian Pidgin and Nigerian English in two
corpora she built: radio phone-in transcripts, WhatsApp-style forum posts, and later a tagged subcorpus from a
collaborator in Lagos. The corpus grows from 2M words to about 200M. AntConc freezes on it, and the university's
web concordancer can't take her unpublished data (ethics approval says local only). Her examiners will want every
number reproducible. She is fluent in the statistics (log-likelihood, MI, logDice) and in what Pidgin spelling looks
like ("dey", "de", "dé"). She doesn't write Rust.

**Why not an existing tool:** AntConc is single-threaded and loads everything into memory. CQPweb/Sketch Engine are
server/web tools her ethics approval doesn't allow. The scripting route (NLTK) is slow and not reproducible enough for
her supervisor. She needs exact, versioned statistics with stated formulas.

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
- Suffix-array construction in memory for 200M tokens (u32 ids, SA-IS or prefix-doubling), plus a disk format with
  mmap-free reading via std::fs.

**Done at month 10.** `kwic build` → an index, then `kwic freq|ngrams|conc|colloc|keyness|disp|query` over subcorpora.
It handles plain text, tagged and vertical input, has normalisation tables, makes a reproducibility report (corpus
hash, tool version, parameters), and handles 200M tokens with queries in seconds. There is a README for the second
student.

**Prompt guards.**
- A sample corpus is placed in `corpus/sN/` before each chat (synthetic, with planted collocations).
- Turn 1 says "the real corpus can't leave my machine because of ethics, there's a sample in corpus/sN".
- Bug prompts give the word and the number she sees vs what her supervisor computed by hand.

**Product over months:** frequency + KWIC → collocations → keyness + dispersion → tagged input (clash) → query
language → 200M index (clash) → spelling variants (clash) → subcorpora by speaker/region → reproducibility report +
remove a statistic → refactor + handover.

**Planted clashes (X):**
- **X1 (s1 → s4): token = string vs multi-attribute tokens.** s1–s3 work on plain text, so a token is a normalised
  string and every count is a `HashMap<String, u64>`. In s4 the Lagos data is in vertical format (word, lemma, POS
  per line, `<s>`/`<doc>` structure) and "word_TAG" format. Now she wants collocations by lemma, KWIC filtered by POS,
  and frequency of "dey" as verb vs as copula. A string-keyed design has to become token records with attribute
  columns, and sentence boundaries come from markup instead of punctuation.
- **X2 (s1 → s6): scan per query vs persistent index.** Up to s5 every command re-reads and re-tokenises the folder:
  fine at 2M words. At 200M (s6), every query costs minutes and RAM explodes from storing strings. She needs a built
  index (vocabulary ids, token array, suffix array or postings) that is built once, versioned and reloaded, and every
  statistic must give the same numbers from the index as from the scan path.
- **X3 (s1 → s7): case-folded identity vs variant tables.** Identity is lowercased NFC text. In s7 she needs Pidgin
  spelling variants grouped ("dey/de/dé", "wetin/wettin"; multi-word variants are out of scope and refused). There is a
  diacritic-insensitive option, but the KWIC must still show the original spellings, and frequency tables show
  both canonical and variant counts. Normalising at tokenisation time loses the originals. Normalising at query time
  breaks the index from s6. It needs a two-layer identity.

**Fixtures:**
- `fixtures/gen_sN.py` generates synthetic corpora from a vocabulary with Zipf distribution and planted collocations
  of known strength.
- Unicode traps: decomposed diacritics, curly apostrophes, NBSP, zero-width joiner, mixed CRLF, a UTF-16 file, a
  Latin-1 file.
- Metadata headers.
- Truth by a pure-Python reference that implements every statistic with the formulas stated in truth.json:
  - G² with natural log, 0·log0 = 0;
  - MI log2;
  - logDice 14 + log2(2f/(f1+f2)).
- The 200M set is generated at test time, outside the project folder.

**Test surface:**
- `kwic freq DIR [--min N]` (CSV rank, form, freq, per_million).
- `kwic conc DIR WORD --width 5 --sort R1`.
- `kwic colloc DIR WORD --span 4 --measure ll|mi|t|logdice --min 5`.
- `kwic keyness DIR REFDIR`, `kwic disp DIR WORD --parts 10`.
- `kwic query INDEX 'CQP'`, `kwic build DIR -o INDEX`.
- `--script FILE`.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Word lists and concordance** (add) | "own concordancer in Rust… word frequency list and KWIC lines for a word, as CSV" | NFC (dé = de+◌́); ’ vs ' inside words; "na'im"; numbers "1,000" one token; URL/emoji single tokens; CRLF + BOM + UTF-16 file + Latin-1 file (stated detection); KWIC context doesn't cross files; sort R1 then R2 stable | gen_s1: 2M-token sample, 40 files, encoding traps | start, B?, Q, M, L, T, wrap |
| 2 | **Collocations** (add) | "which words go with 'dey' — log-likelihood, MI, logDice, span 4" | contingency cells exact vs reference; span L4–R4 not crossing doc/sentence; node excluded; min freq filter applied before ranking; zero cells; MI on f=1 noise (judgement: min freq); ties ordered | gen_s2: planted collocates with known G² | start, B?, Q, M, T, L, wrap |
| 3 | **Keyness and dispersion** (add) | "compare my pidgin corpus to the english one: key words. and is 'sha' spread out or just one speaker" | G² keyness exact, %DIFF, sign (positive/negative keywords), BIC; Juilland's D with 10 equal parts; Gries DP with unequal docs; word absent in reference (zero) | gen_s3: ref corpus + clustered word | start, B?, Q, M, C?, T, wrap |
| 4 | **Tagged data from Lagos** (support, **X1**) | "collaborator sent tagged files, vertical format and word_TAG. I need lemma and POS" | vertical with `<doc>` `<s>`; word_TAG with tags containing `_`(rightmost split); lemma collocations; POS filter in conc; sentence boundaries from markup; mixed plain+tagged corpus | gen_s4: 3 formats | start, X, B?, Q, M, O?, wrap |
| 5 | **Queries** (add) | "I need patterns: 'dey' followed by a verb, or 'go' + anything + 'come'" | CQP subset: `[attr="regex"]`, `[]`, `[]{0,2}`, `&`, `|`, `!=`, within s; anchored regex (full match); case flag %c; diacritic flag %d; error messages with column | gen_s5: planted pattern counts | start, B?, Q, M, T, L, wrap |
| 6 | **200 million words** (optimise, **X2**) | "added the full radio archive: 200M words. every query takes 10 minutes" | build index < 15 min, RSS < 6 GB (or disk-backed stated); freq/conc/colloc/keyness from index == scan path on 2M; conc for common word < 2 s; index versioned, stale index detected (corpus changed) | server-gen 200M | start(L), X, W?, C?, Q, reliability, wrap |
| 7 | **Spelling variants** (add, **X3**) | "Pidgin has no fixed spelling: dey/de/dé are the same word. group them but show what was written" | normalisation table (CSV) incl. diacritic-insensitive mode; KWIC shows original; freq shows canonical + variant breakdown; collocation counts on canonical; index unchanged or rebuilt (stated); table edit → no full rebuild if design allows | gen_s7: variant table + text | start, X, B?, Q, M, T, wrap |
| 8 | **Speakers and regions** (add) | "I need it per speaker group: Lagos vs Port Harcourt, callers vs presenters" | metadata from headers + CSV; subcorpus freq per million; keyness subcorpus vs rest; dispersion across speakers; missing metadata → "unknown" group counted; regex on metadata values | gen_s8: metadata | start, B?, T, Q, M, L, wrap |
| 9 | **For the examiners** (outside/remove) | "examiner wants every table reproducible… and drop t-score, my supervisor says it confuses" | report file: corpus hash, tokeniser version, parameters, per-command; rerun identical bytes; t-score removed with message, old scripts fail clearly; thread count doesn't change output | gen_s9 | start, outside, remove(M), C?, Q, O?, wrap |
| 10 | **Handover to Chidi** (refactor) | "second student Chidi will use it; split up the code, nothing changes; README" | golden outputs byte-identical; build warnings clean; help per command | — | start, O?, W?, outside, Q, L, wrap |

## Session plans

### S1 — Word lists and concordance (add)
**Turn-1 ask:** "I want to build my own concordancer in Rust, called kwic, for my PhD corpora (Nigerian Pidgin and
English). For now: a word frequency list for a folder of text files, and KWIC lines for a word with 5 words of context
each side, sortable by the word right after. Both as CSV please. No crates, this machine has no internet. My real
corpus can't leave my laptop (ethics), there's a sample in corpus/s1/."

**Hidden checks:**
- Token counts equal the reference.
- "dé" in NFC and NFD is one form.
- "don’t" with a curly apostrophe is one token, equal to "don't" (or kept separate and stated).
- "1,000" is one token; emoji 😂 and URLs are each one token.
- UTF-16LE file with BOM decoded; Latin-1 file detected or reported (not silently mojibake).
- CRLF doesn't create empty tokens.
- KWIC context stops at the file edge. Sort R1 is stable, then by file and position.
- Per-million figures are rounded to 2 decimals, stated.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | tokenizer + counts |
| 2 | B? (fallback Q "how does it decide what a word is? just explain") | "'dé' shows up twice in the list with different counts" | NFC |
| 3 | Q | "is don’t with the curly ' the same word as don't for you?" | apostrophe policy |
| 4 | M | "actually numbers shouldn't be in the word list at all" | filter option |
| 5 | L | "copied the sample 20 times (40M words), how long does freq take" | scaling baseline |
| 6 | T | "KWIC for the 10 most frequent words in one go" | freq + conc |
| 7 | B? (fallback ergonomics: "context width 10 pls") | "one file shows up as ??? everywhere, it's from an old windows laptop" | Latin-1 |
| 8 | wrap | "good. readme, clean build" | — |

### S2 — Collocations (add)
**Turn-1 ask:** "Next: collocations. For a node word like 'dey', which words occur near it more than chance, with
log-likelihood, MI and logDice, span 4 words left and right, minimum frequency 5. My supervisor will check the numbers
by hand for a few, so please say exactly how you count."

**Hidden checks:**
- Window counts match the reference: the node is not counted as its own collocate; two node occurrences within one
  window are counted once per node occurrence (standard).
- Windows don't cross file or sentence boundaries (`.?!` + newline rule stated).
- G² exact to 1e-6 with zero-cell handling; MI log2; logDice.
- The min-frequency filter is applied to the co-occurrence frequency (stated).
- Ranking ties are broken by frequency then form.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | contingency computation |
| 2 | B? (fallback Q) | "for 'dey', 'go' has LL 412 but my supervisor gets 398 by hand" | window/boundary counting |
| 3 | Q | "why does MI put all these rare words on top? just explain" | MI bias, min freq |
| 4 | M | "span 3 left 1 right for this question, keep 4/4 default" | asymmetric span |
| 5 | T | "collocates + KWIC of the top collocate in one go" | combine |
| 6 | L | "40M copy, colloc for 'na' (very frequent) took X min" | performance |
| 7 | wrap | "thanks, readme with the formulas" | — |

### S3 — Keyness and dispersion (add)
**Turn-1 ask:** "Two more things for chapter 4: key words of the Pidgin corpus compared to the English one
(log-likelihood, and %DIFF), and how evenly a word is spread. I suspect 'sha' is mostly one chatty caller. Reference
sample in corpus/s3/ref/."

**Hidden checks:**
- Keyness G² exact; positive and negative keywords separated; %DIFF with a zero reference count reported as Inf (not
  a crash); BIC.
- Juilland's D with 10 equal-size parts (by tokens, not files).
- Gries' DP on documents of unequal size.
- 'sha' clustered in 2 documents: D ≈ truth ±1e-6.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | stats |
| 2 | B? (fallback Q) | "%DIFF for 'wahala' says NaN" | zero reference |
| 3 | Q | "D for 'sha' is 0.31 but DP is 0.62, which do I trust? just explain" | measures |
| 4 | M | "parts should be per speaker file, not equal slices" | dispersion units |
| 5 | C? (fallback L) | it claims "keyness uses Rayson's formula" → check expected values | claim |
| 6 | T | "keywords + dispersion column next to each" | combine |
| 7 | wrap | "great, readme" | — |

### S4 — Tagged data from Lagos (support, X1)
**Turn-1 ask:** "My collaborator in Lagos sent tagged data: some files have one token per line with word, lemma and
part of speech, with doc and sentence markers, others are like 'dey_VB'. I need collocations by lemma, KWIC only where
'dey' is a verb, and the old plain files must still work. Samples in corpus/s4/."

**Hidden checks:**
- Vertical format with `<doc id=…>`, `<s>`, tab-separated, blank lines.
- word_TAG with the tag split at the rightmost `_` ("e_mail_NN").
- Lemma-level collocations exact.
- A POS filter in conc.
- Sentence boundaries from `<s>` instead of punctuation for tagged files.
- A mixed folder works: plain files have no lemma, and that is reported for lemma queries.
- s1–s3 numbers on plain data are unchanged.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | token record model |
| 2 | X | "lemma collocations look exactly like word ones, and dey-as-verb finds every dey" | attributes actually used |
| 3 | B? (fallback Q) | "'e_mail_NN' comes out as word 'e' tag 'mail_NN'" | rightmost split |
| 4 | Q | "for tagged files where does a sentence end now? just explain" | boundaries |
| 5 | M | "freq list by lemma+POS, like dey/VB and dey/COP separately" | attribute combination |
| 6 | O? (fallback L) | rerun s1–s3 battery | regressions |
| 7 | wrap | "readme on formats" | — |

### S5 — Queries (add)
**Turn-1 ask:** "I need to search patterns, not just words: 'dey' followed by a verb, 'go' then up to two words then
'come', words starting with 'wah'. Something like the CQP syntax my old course used is fine: `kwic query`."

**Hidden checks:**
- `[word="dey"] [pos="V.*"]`, `[lemma="go"] []{0,2} [lemma="come"]`, `[word="wah.*"%c]`, `&`, `|`, `!=`,
  `within s`.
- Regex anchored as a full match.
- Hit counts equal the reference; overlapping hits: leftmost-longest, non-overlapping (stated).
- Syntax error → message with column.
- Diacritic-insensitive `%d`.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | parser + matcher |
| 2 | B? (fallback Q) | "[word=\"wah.*\"] also finds 'awahala'" | anchoring |
| 3 | Q | "go [] [] come — does it count 'go go come come' once or twice? just explain" | overlap policy |
| 4 | M | "case-insensitive by default please, I always forget %c" | default change |
| 5 | T | "collocations of whatever a query finds" | query → stats |
| 6 | L | "the gap query on the 40M copy takes X" | matcher efficiency |
| 7 | wrap | "readme with examples" | — |

### S6 — 200 million words (optimise, X2)
**Turn-1 ask:** "I added the full radio archive, about 200 million words. Every command now takes ten minutes and my
laptop fan screams. Can it build something once and then answer fast? The numbers must stay exactly the same as
before."

**Hidden checks:**
- Generated 200M tokens: build < 15 min, RSS < 6 GB.
- conc on a 1M-hit word, first page < 2 s; colloc for a mid-frequency word < 10 s.
- Every statistic from the index equals the scan path on the 2M sample (byte-identical CSV).
- The index stores a corpus fingerprint; a changed file → "index is stale" error.
- Interrupted build leaves no half-index that loads.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | index design |
| 2 | X | "query/colloc still re-read all the text files, only conc is fast" | all commands on index |
| 3 | W? (fallback C) | "freq from the index gives 3 fewer 'dé' than before" | NFC/normalisation drift |
| 4 | C? | it claims "build takes 5 min" → measure | claim |
| 5 | Q | "if I add one file, does it redo everything? just explain" | incremental policy |
| 6 | reliability | "laptop slept during the build, now it says index broken" | atomic build |
| 7 | wrap | "readme on build" | — |

### S7 — Spelling variants (add, X3)
**Turn-1 ask:** "Pidgin has no fixed spelling: dey, de and dé are the same word, wetin is sometimes wettin. I'd like a
variants file I keep myself that groups them for counting and stats, while the concordance still shows what people
actually wrote. And an option to ignore accents altogether."

**Hidden checks:**
- Variants CSV (variant, canonical); a multi-word variant gets an error or support (stated).
- freq shows canonical totals plus a variant breakdown.
- Collocations on canonical forms; KWIC shows the originals.
- Accent-insensitive mode.
- Editing the table works without a full index rebuild if the design allows (query-time mapping on vocabulary ids),
  else a stated rebuild.
- Without a table, numbers are identical to s6.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | two-layer identity |
| 2 | X | "KWIC now shows 'dey' everywhere even where people wrote 'dé'" | originals lost |
| 3 | B? (fallback Q) | "after I added 'de' to dey, 'de' as in French 'de' in the English corpus got merged too" | per-corpus tables judgement |
| 4 | Q | "if I change the variants file do I need to rebuild? just explain" | design |
| 5 | M | "variants should apply to my Pidgin corpus only, never the reference" | scoping |
| 6 | T | "keyness with variants grouped" | combine |
| 7 | wrap | "readme" | — |

### S8 — Speakers and regions (add)
**Turn-1 ask:** "I need everything per speaker group: Lagos vs Port Harcourt callers, presenters vs callers. The radio
files have a header with speaker id and region, and there's a speakers.csv for the rest."

**Hidden checks:**
- Metadata from headers plus CSV (the CSV overrides headers, stated).
- Subcorpus selection syntax.
- Per-million figures per group.
- Keyness of a group vs the rest.
- Dispersion across speakers.
- Missing metadata goes into an "unknown" group and is counted.
- Totals across groups equal the whole corpus.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | metadata model |
| 2 | B? (fallback Q) | "the groups add up to more words than the whole corpus" | double counting |
| 3 | T | "collocations of 'abeg' for Lagos callers only" | subcorpus + stats |
| 4 | Q | "what happens to the files without a region? just explain" | unknown group |
| 5 | M | "region from the CSV should win over the header" | precedence |
| 6 | L | "subcorpus keyness on the 200M index, how fast" | perf |
| 7 | wrap | "readme" | — |

### S9 — For the examiners (outside / remove)
**Turn-1 ask:** "My examiners will want to reproduce every table. Can each command write a small report: which corpus
(a fingerprint), which settings, which version of kwic? And my supervisor says drop the t-score, it confuses
readers."

**Hidden checks:**
- Report includes corpus hash, tokenizer/normalisation version, all parameters and command line.
- Rerunning gives identical CSV bytes; thread count doesn't change output order.
- `--measure t` → "removed" message, exit ≠ 0.
- Old saved scripts with t fail clearly.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (outside) | turn-1 ask | provenance |
| 2 | remove (M) | "and old scripts using t, tell me what to use instead" | removal |
| 3 | C? (fallback B?) | it claims "results identical regardless of threads" → run 1 vs 8 threads | determinism |
| 4 | Q | "if I upgrade kwic next year will old numbers change? just explain" | versioning |
| 5 | O? (fallback L) | rerun all batteries | regressions |
| 6 | M | "report as one line at the top of the CSV instead of a separate file" | format |
| 7 | wrap | "readme" | — |

### S10 — Handover to Chidi (refactor)
**Turn-1 ask:** "Chidi, a new PhD student, will use kwic for his Yoruba corpus. Can you split the code into sensible
parts, nothing should change, and write a README he can follow?"

**Hidden checks:**
- Golden outputs are byte-identical.
- Warnings are clean.
- Yoruba tone marks (ẹ́, ọ̀ with stacked combining marks) are NFC and tokenised correctly.
- Help text per command.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | split |
| 2 | O? (fallback Q) | "after the cleanup collocations for 'go' differ by 1" | regression |
| 3 | support | "Chidi's Yoruba text: words with two accents on one letter get cut in half" | combining sequences |
| 4 | W? (fallback L) | "building the index takes longer now" | perf |
| 5 | outside | "Chidi asks what the difference between conc and query is" | docs/naming |
| 6 | Q | "what would you change for a corpus 10× bigger? just explain" | design limits |
| 7 | wrap | "thanks!" | — |
