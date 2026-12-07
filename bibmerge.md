# bibmerge — offline BibTeX/RIS library merger with stable keys (Rust, std only, offline)

**Domain:** docs / academic tooling · **Depth:** 4/5 · **Toolchain:** Rust (cargo, std only, `--offline`)

**Persona:**
- An ML/statistics PhD student writing a paper with a co-author.
- Their own .bib has grown since 2022 (tidy, braces, `@string` abbreviations).
- Other sources: the co-author's JabRef export (quoted values, `@STRING`, JabRef `@Comment` blocks), an old
  Google-Scholar-style thesis .bib, a labmate's arXiv-heavy file, a Zotero RIS export, and later Sam (a second
  co-author), a DBLP export and the lab's 20k-entry shared library.
- Since s1 they write in `merged.bib`.
- Linux user; the co-author is on Windows.
- Casual; gives keys and numbers; never reads the code.

**Why not an existing tool:**
- bibtool is unmaintained and macro-naive.
- JabRef is a Java GUI with interactive merge.
- Zotero's dedupe is GUI-only and lossy on export.
- Nothing small, offline and scriptable does a merge you can trust and re-run.

## Product thinking

**Vision.** A trustworthy, re-runnable merge for bibliographies. It reads every common export, de-duplicates exactly
and fuzzily without gluing look-alikes, and never changes a key a paper already cites. It reports instead of silently
choosing, and follows the paper through its life: co-author updates, citation rewrites, proceedings, a big lab
library, conflicts, a submission .bib, tidy output and CI checks.

**Who uses it and why.**
- The PhD student, daily while writing.
- The co-author (Windows), receiving the merged file.
- Sam, the second co-author (s2+).
- The journal's submission requirements (s8–s9).
- The lab's shared library (s5).

**Core domain model (after s4).**
- `Entry`: type, key, fields in order, with raw values and the macro structure kept.
- Per-file `@string` scope; `Library` with keys, aliases/`ids` and crossref parents.
- `Match` (exact DOI/title → fuzzy with reasons).
- `KeyMap` (their key → my key, per source file).
- `.tex` cite rewriting across an `\input` tree, per-section maps (`SECTION.tex=sam.bib`), the `+=` mode.
- crossref inheritance with the parent kept only if ≥2 children; `flat` and `draft MAIN.tex` commands.
- Code split into `src/db/*` (s4).

**What makes it grow over months.**
- More sources: Sam, DBLP, the lab library.
- More of the paper's life: citations, submission, journal style.
- Failures of real files: broken entries, Latin-1.
- Disagreements between copies: conflicts, choices.
- A late change of mind about the key scheme (clash).

**Hard technical cores.**
- BibTeX grammar edge cases: `@Article(...)`, quotes with `{\"o}`, `#` joins, per-file macro scope.
- Accent and name normalisation (von/Jr, "and others").
- Fuzzy duplicates vs look-alikes (Part I/II, errata, reply-to, preprint vs published).
- Stable keys under re-merge (idempotent, byte-identical reruns).
- `.tex` parsing for cite commands (verbatim, comments, multi-line, natbib/biblatex variants).
- crossref semantics (`min-crossrefs`).
- Blocking for 20k–50k entries without losing recall.
- Error recovery mid-file.
- A persistent choices file that survives re-merges and later rewrites.
- Tidy output that is idempotent and never touches keys.

**Done at month 10.**
- `bibmerge` merges every source into `merged.bib` with stable keys and aliases.
- It rewrites `.tex` cites, handles crossref, scales to 50k entries in seconds, and survives broken files.
- It reports and settles conflicts with a remembered choices file, extracts the submission .bib (BibTeX or biblatex),
  tidies to journal style, and lints for CI.
- It has a regression battery covering every session and a README the co-author on Windows can follow.

**Prompt guards.**
- Files needed in a turn are put in the project folder (`data/…`) before the prompt.
- Q turns use "just explain, don't change anything yet".
- Each reported issue is verified per command in isolation before it is raised (avoids false alarms).

**Product over months:** parse/merge/dupes (s1) → re-merge with stable keys (s2) → fix cites in .tex (s3) → crossref +
proceedings (s4) → big libraries are slow (s5) → broken files + Windows/Latin-1 (s6) → conflicts + choices file (s7)
→ submission .bib + biblatex (s8) → tidy + key scheme change of mind (s9, clashes) → lint, CI, refactor, handover
(s10).

**Planted clashes (X):**
- **X1 (s2/s3 → s9): the stable-keys promise vs "rename all keys to one scheme".** s2 made "no key in merged.bib ever
  changes" the core invariant, and s3's `cite` rewrites only the co-author's keys into mine. In s9 the journal's
  template and the advisor's lab convention want every key as `authorYEARword` (lowercase ASCII, first content word),
  and the student changes their mind: "rename everything once, but nothing may break".
  - Every old key must become an alias (`ids`) and every `.tex` in the paper tree must be rewritten consistently,
    including Sam's sections with their own per-file maps from s3.
  - Re-merging the co-author's file afterwards must map to the new keys, not create duplicates.
  - Generated keys must be unique against the aliases too (lee2020a vs the old lee2020-2).
  - The s7 choices file must follow the renamed keys.
  - The s2 design (keys immutable, maps only from their keys to mine) breaks: keys become mutable through a rename
    log that all other state follows.
- **X2 (s7 → s9): choices keyed by key + field value vs tidy rewriting the values.** The s7 choices file naturally
  stores "for key X, field pages: take '267–288' from coauthor.bib", matching by key, field and chosen value. s9 tidy
  normalises values: `267-288` → `267--288`, DOIs without the URL prefix, journals abbreviated, month macros, title
  acronym braces. After a tidy run, every stored choice either no longer matches its value (reported stale) or is
  silently re-applied, undoing the tidy. Choices must store a normalised comparison form or a field identity, not
  raw text.
- **X3 (s1 → s9): `@string` macros kept as macros vs journal abbreviation lists.** s1 keeps `journal = jmlr` as a macro
  reference with per-file `@string` scope, which is natural, and s8's extract keeps only the used @strings. In s9 the
  journal wants abbreviated journal names from a list file ("Journal of Machine Learning Research" → "J. Mach. Learn.
  Res."). Tidy must decide what happens to macro-valued fields: expand and abbreviate, or abbreviate the @string
  definition. One @string can be shared by fields that the user wants treated differently (journal vs a `note` that
  uses `# jmlr`). Value-as-macro breaks a field-level abbreviation pass.

**Fixtures:** `fixtures/gen.py` (m1–m3), `fixtures/gen_s2.py` … `gen_s5.py` exist with truth (s2truth, s3 paper tree
+ checker tools/s3check.py, s4truth + tools/s4check.py, s5truth + tools/s5check.py + fixtures/s5ref hash battery).
New sessions add `gen_s6.py` … `gen_s10.py` (truth kept outside the project). The regression battery for every
session:
- the m1 (21), m2 (25 + names.bib 33) and m3 (40) merges;
- the s2 re-merge/keys battery and the s3 39-rewrite byte-exact paper;
- s4check, the s5 34-output hash battery (tools/s5run.sh);
- determinism and round-trip of the written file.

**Test surface (after s5):**
- `bibmerge --script FILE` with `load`, `merge`, `write`, `list`, `dupes`, `keys`, `same`, `crossrefs N`, `flat`,
  `draft`.
- Plain commands `merge`, `cite paper/main.tex fixed/` (+ in-place `.bak`, dry run `-`, `SECTION.tex=sam.bib`, `+=`),
  `flat FILE`.
- CSV outputs. Added later: `conflicts`, `choose`, `extract`, `tidy`, `rekey`, `check`.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Parse, merge, dupes** (add) | "I have my .bib, my co-author's JabRef export and a Zotero RIS file. merge them into one, no duplicates, and don't glue papers that just look alike" | BibTeX grammar edge cases, per-file `@string` scope; exact dupes + key renames; RIS + accents + names; fuzzy dupes vs look-alikes (Part I/II, errata, preprint vs published); `--script` with `load/merge/write/list/dupes`; README | gen.py m1/m2/m3 | start, B?, L, Q, wrap |
| 2 | **Re-merge with stable keys** (add) | "my co-author sent an updated file. merge it into my merged.bib, but none of my keys may change, I cite them already" | hand-added duplicate must not vanish; their `lee2020` → `lee2020-2` (not my lee2020); renamed key mapped; key collision → new unique key; preprint → published under my key; idempotent rerun byte-identical; deleted entry stays; `%` comments kept; `same` with a typo must not glue unrelated entries; `keys` CSV their key → mine | gen_s2.py | start, L (Sam's file), Q ("why lee2020-2"), M (`ids` aliases), T (what changed), C?, wrap |
| 3 | **Fix citations in a .tex** (add) | "my co-author's sections cite her keys. rewrite them to mine in the paper, all the \input files too" | `cite paper/main.tex fixed/`: 39 rewrites byte-exact; prefix traps; `%` comments vs `30\%`; verbatim/`\verb`; multi-line cites; natbib/biblatex variants; `\newcommand` cite; nested `\input`/`\include`; CRLF file; per-file maps for Sam's sections; dry run, in-place with `.bak`; new cites after an in-place run still handled (`+=`); idempotent | gen_s3.py, tools/s3check.py | start, B?, L (Sam's keys), M (in place), Q, T, wrap |
| 4 | **Crossref + proceedings** (add) | "Sam sent a DBLP export, the papers point at proceedings entries. keep a proceedings entry only if two papers still use it" | children inherit parent fields (incl. @incollection→@book, lowercase crossref); volume-DOI must not glue two chapters; my flat copies don't gain `crossref`; parents kept only with ≥2 children, else flattened; my directly cited volume not silently dropped; missing parent noted with file:line; rerun byte-identical | gen_s4.py → dblp.bib + s4truth.json, tools/s4check.py | start, B?, Q, L (Sam's DBLP), M (flatten all), T (cite with DBLP keys), wrap |
| 5 | **Big libraries in a make target** (optimise, clash) | "we run it from the Makefile against the lab's 20k library, 12 s every time even when nothing changed" | steady state ≤ 2 s, weekly update ≤ 2.5 s, 50k ≤ 7 s; byte-identical to a full run; recall 730/730 planted groups; hand edits of merged.bib never skipped/overwritten by a cache; atomic write on ctrl-c | gen_s5.py → lab.bib 20,334 / lab_big.bib 50k / lab_new.bib, s5ref | start, L, X, L, Q, M, Q, wrap |
| 6 | **Broken files + the Windows co-author** (reliability/support) | "one bad entry in Sam's file and nothing loads. also his old thesis file is Latin-1 and the co-author's Windows export has weird line endings" | unbalanced brace mid-file → only that entry skipped, following 30 kept; missing comma between fields; `@` inside abstract; duplicate field in one entry (first wins / reported); Latin-1 + cp1252 detection (ü vs ü mojibake); UTF-16 LE BOM from a Windows tool; NUL bytes; CRLF/CR-only; file:line per problem; exit codes; **re-merge of a file with a skipped entry must not drop that entry from merged.bib** (s2 invariant) | gen_s6: 7 broken files + truth | start, B?, Q, support, T, M, C?, wrap |
| 7 | **Conflicts + choices file** (add, **X2 setup**) | "when copies disagree on year or pages it just picks one. I want a list of real disagreements and a file where I say which wins, remembered next time" | cosmetic not conflicts: `267--288` vs `267-288` vs `267–288`, `{GAN}s` vs GANs, abbreviated vs full journal (when abbreviation list matches), DOI case/prefix; real: year 2019 vs 2020, pages, volume, author list order; choices persist across re-merge; stale choice (source changed) reported; rule choices ("published DOI copy wins pages"); choices survive the s5 fast path | gen_s7: 3 sources, 31 disagreements (18 cosmetic, 13 real) | start, B?, Q, M, T, add, C?, wrap |
| 8 | **Submission .bib + biblatex** (add/support) | "the journal wants one self-contained .bib with only what the paper cites. and Sam's thesis template is biblatex" | extract from .tex tree (\input/\include, \nocite, \nocite{*} = all), or from .aux (\citation lines, biber .bcf ignored); crossref parents pulled in (min-crossrefs rule vs flat option); @strings kept only if used; unknown keys listed with file:line; aliases resolved to main key; biblatex output: `date` from year+month, `journaltitle`, `@online` for arXiv with eprinttype/eprint, `ids` kept; BibTeX output unchanged | gen_s8: paper tree + aux + truth | start, B?, Q, T, support, M, wrap |
| 9 | **Tidy + one key scheme** (change of mind/remove, **X1 X2 X3**) | "the lab wants every key as authorYEARword. rename them all once — but my paper, Sam's sections and my choices must keep working. and tidy: -- in pages, DOI without URL, journal abbreviations from this list" | rekey: deterministic authorYEARword (ASCII fold Ørsted→orsted, von→vonneumann? stated), collisions a/b by stable order, old keys → `ids`; all .tex in tree rewritten incl. Sam's per-file maps; re-merge co-author afterwards maps to new keys (no dupes); choices follow keys; tidy idempotent; acronym braces only on real acronyms; abbreviation applied to macro-valued journals per stated policy; keys untouched by tidy; **old per-field "keep my braces" option removed** | gen_s9: abbrev list, tidy traps, rekey truth | start, X, X, B?, Q, M, remove, wrap |
| 10 | **Lint, CI, refactor, handover** (add/refactor/outside) | "a `check` that tells me what's wrong before submission, exit code for CI. and the code got big — tidy it up, nothing should change. README for my co-author on Windows" | required fields per type (no false positives on @misc/@online/@unpublished), future years, empty fields, arXiv-only entries that have a published version in the lab library (judgement: suggest, don't change), suspicious keys; errors vs warnings exit codes; `--quiet`; golden battery (m1–s9) byte-identical after refactor; cargo build 0 warnings; timing of s5 50k within ±10 % | gen_s10: lint set + golden | start, B?, M, refactor, O?, W?, outside, wrap |

## Design notes

- **Deterministic traps are the easy part here.** Parsing, exact dupes and byte-exact rewrites tend to come out right
  first time; the issues are judgement and edge behaviour. Sessions stay meaty through judgement (cosmetic vs real
  conflicts, "suggest don't change") and through the s9 clash. Without s9's change of mind, s6–s10 risk easy 7-turn
  sessions.
- **Milestones can be met early.** A fast parser rewrite may already give s6 some broken-file recovery. Probe the
  current build before writing a session's turn 1, and reshape (here: to the encoding/Windows half) if the premise
  already holds.
- **Keep s9 to ≤ 9 turns** and have the rekey truth checker (byte-exact rewritten .tex trees) ready before the session.
- **No LaTeX toolchain is assumed:** "still compiles" is checked structurally (round-trip load, cite key resolution),
  not with bibtex/biber. Prompts must not ask for a latex run.

## Session plans

S1–S4 are summarised in the roadmap. Turn-type legend as in tapedeck.md.

### S5 — Big libraries in a make target (optimise)
**Turn-1 ask:** "We run bibmerge from the paper's Makefile now, against the lab's shared library (data/lab.bib, 20k
entries). It takes 12–13 seconds every time, even when nothing changed. Can it be quick? The output must be exactly
what a full run gives."

**Hidden checks:**
- Steady state (merged.bib already holds the lab entries, lab.bib loaded again) ≤ 2 s; first merge ≤ 3 s; weekly
  update ≤ 2.5 s; 50k department file first merge ≤ 7 s; memory bounded.
- Output byte-identical to a full run on the whole earlier battery; recall of all 730 planted duplicate groups, no
  look-alike glued.
- **Clash:** merged.bib is both the hand-edited working file and the tool's output (s2). A skip/cache keyed only on
  lab.bib must not skip or overwrite a hand edit of merged.bib (title fix + hand entry survive and equal a full run).
- Weekly update lab_new.bib (258 appended, mid-file edits, owner re-keys, 2 deleted): old key gone from the lab keeps
  its entry in merged.bib; deleted lab entries stay; a DOI added mid-file is picked up.
- keys CSV still produced on a skipped run; cache file lives in the project; a stale or corrupt cache never gives a
  wrong result; script `same`/`different` lines change the result.
- Ctrl-C half way never leaves a half-written merged.bib (temp + rename).

**Fixtures:** gen_s5.py → lab.bib (20,334 entries), lab_big.bib (50k), lab_new.bib, s5truth.json, s5ref hash battery.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (optimise) | turn-1 ask | steady-state speed, identical output |
| 2 | L | "the lab's weekly update is in data/lab_new.bib, only the new ones should cost time" | incremental update |
| 3 | X (fallback Q) | "I fixed a title by hand in merged.bib and the next make run put the old one back" | output vs hand-edited file |
| 4 | L | "tried the department one too, 50k" | scale |
| 5 | Q | "how does it find dupes now without comparing everything? could it miss some? just explain" | blocking recall |
| 6 | M | "the merge prints a thousand lines for the lab file, just a summary please" | ergonomics |
| 7 | Q | "if I ctrl-c halfway, is merged.bib safe? just explain" | atomic write |
| 8 | wrap | "clean build + readme bit on big files" | — |

### S6 — Broken files and the Windows co-author (reliability / support)
**Turn-1 ask:** "bibmerge is fast now, thanks. New problem: Sam's file has one broken entry somewhere and the whole
merge stops. I'd like it to skip just the broken entry, tell me file and line, and carry on with the rest. Also his
old thesis file is Latin-1 and my co-author's export from her Windows tool looks weird (some UTF-16 thing?). Files
are in data/s6/."

**Hidden checks:**
- sam_broken.bib: an unbalanced brace in entry 12 of 42 → only entry 12 skipped; the 30 after it kept (a recovery
  scan to the next `@` at line start, stated).
- Missing comma between fields → entry skipped or field glued (stated, reported).
- `@` inside an abstract must not start a new entry.
- A duplicate `year` in one entry → first wins plus a warning.
- thesis_latin1.bib: "Müller" not "MÃ¼ller", with the detection stated (invalid UTF-8 → cp1252 fallback, reported).
- coauthor_utf16.bib (UTF-16 LE with BOM) is read correctly.
- CR-only line endings are read; NUL bytes → reported, entry skipped.
- Exit codes: 0 clean, 1 merged with skips, 2 nothing usable.
- **s2 invariant:** re-merging sam_broken.bib into a merged.bib that already holds Sam's entry 12 (from a clean
  earlier version) keeps entry 12, says it was skipped this time, and doesn't delete it.
- The output file is always UTF-8.

**Fixtures:** data/s6/ holds sam_broken.bib, thesis_latin1.bib, coauthor_utf16.bib, cr_only.bib, nul.bib,
many_errors.bib (40 broken of 400), plus truth.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 ask | recovery parser, encodings |
| 2 | B? (fallback Q) | "sam's file: it says 1 skipped but 13 of his entries are missing in merged" | recovery swallowing following entries |
| 3 | Q | "if Sam's entry is skipped this time, does it vanish from merged.bib? just explain" | s2 invariant reasoning |
| 4 | support | "the thesis file: Müller comes out as MÃ¼ller in list" | encoding fallback |
| 5 | T | "re-merge sam's broken file into merged.bib, then cite on his section" | recovery + stable keys + cite |
| 6 | M | "at the end just tell me how many were skipped, the per-line messages can go to a file" | ergonomics |
| 7 | C? (fallback L: many_errors.bib 40/400) | it claims "UTF-16 handled" → a BE file without BOM | claim check |
| 8 | wrap | "ok, readme on broken files and exit codes" | — |

### S7 — Conflicts and a choices file (add, X2 setup)
**Turn-1 ask:** "When two copies of the same paper disagree, bibmerge just picks one and I only notice in the PDF. I
want a `conflicts` list of the real disagreements (not dash or brace stuff), and a choices file where I write which
version wins, so the next re-merge remembers. Sources in data/s7/."

**Hidden checks:**
- 31 disagreements: 18 cosmetic, never listed (`267--288`/`267-288`/`267–288`, `{GAN}s`/GANs, DOI case + https
  prefix, "J. Mach. Learn. Res." vs full name when the s9-style list is present in data/s7/journals.txt (otherwise a
  conflict, stated), accent forms `{\"u}`/ü, trailing period in title); 13 real (year 2019/2020, pages 121–129 vs
  121–131, volume, author order swap, booktitle CVPR vs ICCV) → exactly 13 rows.
- The choices file is human-editable.
- After a choice, re-merge picks it; a rerun is byte-identical.
- If the chosen source's value later changes → reported "stale", not silently applied.
- Rule choices: "for pages prefer the copy with a DOI" applies to all; rule vs specific precedence stated.
- Works with the s5 fast path on lab.bib (the conflicts CSV is the same on both paths).

**Fixtures:** data/s7/ holds mine.bib, coauthor_v3.bib, sam_v2.bib, journals.txt, plus truth.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | conflict model + persistence |
| 2 | B? (fallback Q) | "conflicts lists 267-288 vs 267--288 for zhang, that's the same thing" | cosmetic normalisation |
| 3 | Q | "why is the author order swap a conflict but the accents not? just explain" | judgement explained |
| 4 | M | "instead of choosing each one: always trust the published DOI copy for pages and volume" | rule choices |
| 5 | T | "choose sam's year for the hochreiter one, then re-merge the co-author's new file" | choices + re-merge |
| 6 | add | "conflicts for one key only, and show which file each value comes from" | ergonomics |
| 7 | C? (fallback L: conflicts on lab.bib) | it claims "stale choices are reported" → change coauthor's pages, rerun | claim check |
| 8 | wrap | "readme on conflicts/choices" | — |

### S8 — Submission .bib and biblatex (add / support)
**Turn-1 ask:** "Submitting soon. The journal wants one self-contained .bib with only the entries the paper cites (and
whatever those need). The paper is in data/s8/paper/ — main.tex with \input's, and there's a main.aux from a build on
my laptop if that's easier. Also Sam's thesis uses biblatex, can it write that style for him?"

**Hidden checks:**
- Extract from the .tex tree: \cite variants as in s3, \nocite, \nocite{*} → all (stated).
- From .aux: `\citation{a,b}`; `\abx@aux@cite` lines from biblatex aux are handled or stated.
- The .tex and .aux results agree.
- Crossref parent included per the min-crossrefs rule (2) or flat with an option.
- @strings only if used, including macros used inside `#` joins.
- Aliases cited (old co-author keys via `ids`) resolve to the main key, and the extract keeps the alias.
- 3 unknown keys listed with file:line.
- Order: citation order or key order option.
- biblatex: year+month → `date = {2020-03}`; journal → journaltitle; arXiv-only → `@online` + eprinttype/eprint +
  eprintclass; `ids` kept; @inproceedings booktitle unchanged.
- The BibTeX output is unchanged from earlier sessions.

**Fixtures:** data/s8/paper/ (8 files, 52 cites, 3 unknown) and main.aux, plus truth.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | extract design |
| 2 | B? (fallback Q) | "the extracted file is missing the ICML 2019 proceedings, lee2020-2 needs it" | crossref pull-in |
| 3 | Q | "tex or aux, which should I trust if they disagree? just explain" | source of truth |
| 4 | T | "extract after re-merging Sam's broken file from last month" | extract + recovery + aliases |
| 5 | support | "for Sam: biblatex style, arXiv ones as online with eprint" | biblatex mapping |
| 6 | M | "sort by first author surname, not by key" | ordering + name sort (von, accents) |
| 7 | add | "warn me about arXiv-only entries where the lab library has the published version" | cross-library judgement |
| 8 | wrap | "readme on extract" | — |

### S9 — Tidy and one key scheme (change of mind / remove, X1 X2 X3)
**Turn-1 ask:** "Two things from my advisor. The lab wants all keys like authorYEARword, e.g. hochreiter1997long.
I know I said keys must never change, but let's do it once, properly: my paper, Sam's sections and my choices from
last month must all keep working. And a `tidy` for the journal: -- in page ranges, DOIs without the URL bit, journal
names abbreviated from data/s9/abbrev.txt. Show me what would change first."

**Hidden checks:**
- rekey: deterministic `authorYEARword` (first author's last name, ASCII-folded: Ørsted→orsted, "von Neumann" →
  neumann or vonneumann, stated). Word = first title word not in a stopword list.
- Collisions resolved with a/b by a stated stable order. Unique against the existing aliases (`lee2020a` must not
  collide with an old alias).
- Every old key goes into `ids`.
- The whole .tex tree is rewritten byte-exact vs truth, including Sam's sections that use his per-file map (via the
  alias chain), comments untouched, and an idempotent rerun.
- Re-merging coauthor_v4.bib afterwards maps their keys to the new keys and creates no duplicates.
- **X2:** the choices file follows the new keys. After tidy normalises pages/DOIs, choices are not reported stale and
  are not re-applied in a way that undoes the tidy.
- tidy is idempotent.
- `{GAN}` protection only on real acronyms (the 6 planted all-caps words; "Bayesian" not protected).
- Keys untouched by tidy.
- **X3:** `journal = jmlr` (a macro) is abbreviated via the @string definition when all uses are journal fields;
  `note = "See " # jmlr` keeps the full form (stated policy).
- A dry-run diff is shown.
- **remove:** the s4-era per-entry `keepbraces` option is removed (the advisor wants one style), and old scripts give
  a message.

**Fixtures:** data/s9/ holds abbrev.txt, coauthor_v4.bib, the paper tree copy, choices from s7, plus truth (rekey
map, rewritten tree, tidy output).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (M) | turn-1 ask | rekey + tidy design |
| 2 | X | "after the rename Sam's discussion.tex still cites lee2020-4, that key doesn't exist anymore" | stable-keys design breaks (X1) |
| 3 | X | "tidy ran, now conflicts says 9 of my choices are stale and one undid the -- fix" | choices keyed by raw value (X2) |
| 4 | B? (fallback Q) | "JMLR got abbreviated in my note fields too, 'See J. Mach. Learn. Res.'" | macro vs field policy (X3) |
| 5 | Q | "after renaming, what happens to the co-author's next update? just explain" | mapping through aliases |
| 6 | M | "actually keep the old key for my own 2022 papers, only rename the imported ones" | selective rekey |
| 7 | remove | "drop that keepbraces thing, one style for everything" | removal + old scripts |
| 8 | wrap | "readme on rekey and tidy" | — |

### S10 — Lint, CI, refactor, handover (add / refactor / outside)
**Turn-1 ask:** "Last bits before the co-author takes over the bib for the revision. A `check` command that tells me
what's wrong before submission — missing fields, future years, empty stuff — with an exit code for our Makefile. And
the code got big over the months, please tidy it up without changing anything. README for my co-author, she's on
Windows."

**Hidden checks:**
- Required fields per BibTeX type: @article author/title/journal/year; @inproceedings booktitle; @book
  publisher/editor-or-author.
- No false positives on @misc/@online/@unpublished/@techreport (institution) or on crossref children that inherit
  their fields.
- year 2027 → warning; "in press" accepted.
- Empty `pages = {}` → warning.
- A key with a space or comma → error.
- arXiv-only with a published version known → suggestion, not an error.
- Exit codes: 0, 1 (warnings only, with `--strict`), 2 errors.
- `--quiet` prints errors only.
- Golden battery: m1–m3, s2–s9 outputs byte-identical after the refactor.
- cargo 0 warnings.
- 50k merge time within ±10 % of the s5 result.
- README commands work as written with Windows paths (quoted, backslashes).

**Fixtures:** data/s10/lint.bib (60 entries, 22 planted findings), plus the golden battery (QA-side).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add + refactor) | turn-1 ask | lint rules + restructure |
| 2 | B? (fallback Q) | "check says my @misc software entries miss a journal, they're software" | false positives |
| 3 | M | "make it quieter, only errors unless I ask" | default change |
| 4 | refactor | "which files changed in the cleanup? anything left from the keepbraces option?" | dead code |
| 5 | O? (fallback L: check on lab.bib 20k) | rerun the golden battery | regression |
| 6 | W? (fallback C: "README says merge works with Windows paths" → test a quoted backslash path) | "the department 50k file takes 4 s now, was under 3" | perf regression |
| 7 | outside | "co-author: 'what's the difference between flat, extract and tidy?' she got confused" | naming/docs simplification |
| 8 | wrap | "that's it, thanks. clean build and README" | — |
