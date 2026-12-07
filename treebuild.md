# treebuild — phylogenetics toolkit for a classroom and a thesis (Rust, Cargo, vendored clap/serde/csv/rand_chacha/rayon; axum classroom page from s10, offline)

**Domain:** science / biology education · **Depth:** 5/5

**Persona:** Tomás, 38, biology teacher at a public secondary school in Valdivia, Chile, and part-time bioinformatics
master's student working on COI barcodes of native frogs. He moved into bioinformatics two years ago: R and Python
scripts, command-line aligners on the university cluster. Rust is new. The school lab PCs are offline Linux, MEGA is
clunky, and his supervisor wants bootstrap and likelihood methods for the thesis. Career changer, junior coder. He
checks each tree against the published phylogeny before trusting it.

**Why not an existing tool:**
- MEGA is a GUI, and Windows-first.
- PHYLIP is old and its inputs are fiddly.
- IQ-TREE/RAxML are excellent, but overkill and hard for teenagers.
- R/ape needs CRAN, and his own R/Python scripts don't run on the offline lab PCs.

He wants one small binary that does the classroom path (distances, NJ, UPGMA, pictures) and the thesis path
(alignment, bootstrap, ML, consensus), with numbers he can check by hand on a 4-taxon example.

## Stack

**Language / toolchain:** Rust 1.100 (edition 2021), Cargo, `cargo test --offline` (unit tests next to each module,
integration tests under `tests/` running the binary).

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| clap 4.5 (derive) | the `dist`/`nj`/`align`/`boot`/`ml`… subcommands with typed options and generated help | `vendor/` via `cargo vendor` | s1 |
| serde + serde_json 1 | the `Run` record (inputs, options, seed, outputs) and JSON summaries for the supervisor | `vendor/` | s1 |
| csv 1.3 | distance matrices in and out (quoted taxon names, CRLF from MEGA exports) | `vendor/` | s1 |
| rand 0.9 + rand_chacha 0.9 | seeded bootstrap resampling with a portable, documented stream (ChaCha8, never `StdRng`) | `vendor/` | s4 (pre-vendored in s1) |
| rayon 1.10 | bootstrap replicates and the 1100-taxon distance matrix in parallel, deterministic reduction | `vendor/` | s4 (pre-vendored in s1) |
| indicatif 0.17 | ML search progress on stderr, so a long run visibly is not stuck | `vendor/` | s9 |
| axum 0.8 + tokio + tower + minijinja 2 | `treebuild clase --serve`: a page on the teacher's PC the 30 lab PCs open (upload FASTA → SVG tree, Spanish errors); tested with `tower::ServiceExt::oneshot` | `vendor/` | s10 |

**Kept hand-written (the measurable core):** FASTA/PHYLIP/Newick parsers, Gotoh alignment and progressive MSA,
distance models, NJ/UPGMA, rerooting, bootstrap support counting, Felsenstein pruning + NNI + branch optimisation,
consensus and RF, the SVG drawer. No bio or phylogenetics crate (rust-bio, bio, phylotree, newick) and no linear
algebra crate (nalgebra) is vendored; in s1 Tomás rules them out because the students must be able to follow a
number from the matrix to the branch.

**System libraries (pkg-config):** none.

**Vendoring:** Rust recipe (see README, "Stacks and offline dependencies"): `cargo generate-lockfile && cargo vendor vendor > .cargo/config.toml`
(no `-q`; check the `replace-with = "vendored-sources"` stanza). `vendor/`, `target/` and `.cargo-home/` are gitignored;
`Cargo.lock` and `.cargo/config.toml` are tracked. Build with `CARGO_HOME=$PWD/.cargo-home cargo build --offline`.

**Growth set:** s1 vendors clap, serde/serde_json, csv, rand + rand_chacha and rayon (the bootstrap is certain to
come). s9: the tester adds indicatif to Cargo.toml, re-vendors and updates Cargo.lock before the session; s10: the
same for axum, tokio (rt-multi-thread, macros), tower (util) and minijinja. Turn 1 of each tells the model the crates
were added and should be used.

**Size:** `vendor/` ≈ 20 MB for the s1 set, ≈ 52 MB after s10 (tokio + axum + hyper are the bulk, measured in a
vendoring pilot), gitignored; `target/` ≈ 150–250 MB with `[profile.dev] debug = 0` (set in s1; default debug info
doubles it), gitignored. Tracked repo < 3 MB: alignments are small text (the 1100 × 658 set is ≈ 0.8 MB); his
`genbank/` downloads (≈ 0.3 MB) and `data/` sets sit in the project; the 5000-taxon stress set is generated before
s9 and gitignored.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | clap, serde, csv, rand/rand_chacha, rayon, indicatif, axum 0.8 + tokio + tower + minijinja: plain `cargo vendor`; axum/minijinja proven offline in a vendoring pilot |
| Run offline | PASS | local FASTA/Newick; the class page serves the lab LAN from the teacher's PC, no internet |
| Assets obtainable | PASS | real GenBank COI/cyt b records of Eupsophus, Batrachyla and a Telmatobufo outgroup (NCBI, no use restrictions) for raw material; every exactly-checked set is simulated on a known tree |
| Testable objectively | PASS | reference distances, NJ/UPGMA, Γ4 rates and Felsenstein lnL computed by the generator; true trees and clades known |
| Size | PASS | all sequence data < 1 MB; the 1100-taxon set 0.8 MB generated in ≈ 70 s |
| Growth | PASS | 10 sessions from distances to ML, consensus, speed and a class page |
| Vendored weight | PASS | vendor ≈ 20 → 52 MB; target ≈ 150–250 MB with `debug = 0`; axum kept because 30 lab PCs using one page is the real product move |

**Fixes applied:**
- `[profile.dev] debug = 0` from s1; size line uses the measured axum/tokio numbers.
- s10 no longer bundles "clean up the code" with the class work: a teacher whose students got lost needs the class
  command, Spanish messages and the page, not a refactor (session kind: remove/outside).
- Fixtures point at Tomás's `data/` and `genbank/` folders; s3 reads and s6 protein come from real GenBank records.

## Assets

**Where the persona keeps it:** `genbank/` (his downloads) and `data/sN/` (the sets for each step) inside the project;
class exercises in `data/s10/`.
**Asset set (kept outside the project, not published):** ≈ 0.95 MB, 41 files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| genbank/: 175 Eupsophus COI, 137 Batrachyla COI, 60 Eupsophus cyt b (4 flagged UNVERIFIED_CONTAM), Telmatobufo COI cut from a mitogenome | NCBI GenBank via E-utilities (NCBI places no restrictions on use; accessions kept) | 280 KB | s3 raw material, s5 outgroup, s6 protein source, class demos |
| data/s1, s2, s4, s7, s8: simulated alignments and tree sets (HKY+Γ on random trees, specimen codes like `TM031_Puyehue`) | generated (generator script, seed 5) | 360 KB | s1 distances/NJ, s2 UPGMA/Γ/gaps, s4 bootstrap clades, s7 lnL, s8 consensus/RF |
| data/s3/raw40.fasta | derived from the real COI records (trimmed ends, N tails, one reverse-complemented) | 27 KB | s3 alignment + revcomp judgement |
| data/s6/ | simulated IUPAC set + real cyt b translated with the vertebrate mito code | 30 KB | s6 X1 |
| data/s10/ | generated class exercises (CRLF, unaligned, capitalised name) | 8 KB | s10 class page |

**Generated at session time (not stored):** s9 `generator --bulk data/s9/all1100.fasta --taxa 1100` (0.8 MB,
≈ 70 s; true tree to truth); 5000-taxon stress set with `--taxa 5000` (≈ 3.5 MB).
**Truth:** exact distance matrices (p/JC/K2P/Γ-K2P, complete deletion), reference NJ/UPGMA Newick with stated
negative-branch and tie rules, true trees/clades, lnL under JC/K2P/HKY+Γ4, Γ4 category rates, revcomp read id.
**Gaps / synthesised stand-ins:** none blocking; majority-rule/RF truth is computed by the QA script from the stored trees.

## Product thinking

**Vision.** A teachable, inspectable phylogenetics pipeline: sequences → alignment → distances/likelihood → trees →
support → pictures. Every intermediate is printable as CSV or Newick, so a student can follow a number from the matrix
to the branch.

**Who uses it and why.**
- Tomás for the thesis (about 180 COI sequences, 650 bp).
- His class of 30 students (small exercise sets).
- His supervisor, who reads the outputs and asks methodological questions.

**Core domain model.**
- `Sequence`: name, residues, alphabet.
- `Alignment`: columns, with gap and ambiguity handling.
- `DistanceMatrix`: model, gamma, deletion policy.
- `Tree`: nodes, branch lengths, rooted flag, support values. Stored unrooted-capable, with multifurcation allowed
  later.
- `Model`: JC69/K2P/HKY with parameters.
- `Run`: inputs, options, seed and outputs, kept for reproducibility (serialised with serde as `run.json` next to
  every output).

**What makes it grow over months.** The thesis needs MSA, bootstrap and ML. The class needs pictures and simple
commands. The supervisor wants consensus trees and RF distances between methods. A collaborator sends protein data
and sequences with IUPAC codes. The full Chilean frog dataset (1000+ sequences from GenBank-exported files on a USB
stick) brings speed.

**Hard technical cores.**
- FASTA/PHYLIP parsing: interleaved PHYLIP, 10-char names, relaxed PHYLIP.
- Needleman–Wunsch with affine gaps (Gotoh), traceback ties.
- Progressive MSA via guide tree and profile alignment.
- Distance models: p, JC69, K2P, gamma-corrected with α; saturation (p ≥ 0.75 → undefined distance).
- NJ (Saitou–Nei with negative branch handling); UPGMA.
- Newick I/O: quoted labels, comments `[...]`, support as internal labels vs `[&support]`.
- Rerooting (outgroup, midpoint); bootstrap with a defined resampling protocol; majority-rule consensus with
  multifurcations; Robinson–Foulds.
- Felsenstein pruning likelihood under JC/K2P/HKY + Γ (discrete 4 categories); NNI hill-climbing; branch length
  optimisation (Brent/Newton).
- IUPAC ambiguity in likelihood (partial-likelihood vectors) and in distances.
- Protein alphabet (Poisson/JTT matrix from file).
- SVG tree drawing (rectangular, labels, scale bar).
- Speed at 1000 taxa.

**Done at month 10.** `treebuild` aligns DNA/protein, computes distances under several models with clear
gap/ambiguity policies, builds NJ/UPGMA/ML trees, runs bootstrap, reroots, builds consensus trees, compares trees
(RF), draws SVG trees, and handles 1000 taxa in minutes, in parallel with reproducible seeds. A classroom mode has short
commands, friendly Spanish errors and a small local web page the lab PCs open from the teacher's machine, and there
is a README in English and Spanish.

**Prompt guards.**
- Every session's sequences are under `data/sN/` before the session. Turn 1 says where the data is.
- Bug prompts give the exact taxa pair, the number he expected and the number shown (e.g. E. calcaratus vs E. roseus
  expected about 0.087 K2P, shown 0.121).
- Q turns ask for an explanation only, no changes yet.
- Turn 1 of s1 names the vendored crates (clap, serde, csv, rand and rayon are vendored; school PCs offline, nothing
  else). The environment sets the offline variables from the README's offline-dependencies note
  (`CARGO_HOME`, `CARGO_NET_OFFLINE`). No prompt ever asks to install or download anything.

**Product over months:** distances + NJ → UPGMA + models + gap options → align raw sequences → bootstrap → rooting +
pictures → ambiguity codes + protein (clash) → ML → consensus + RF (clash) → 1000 taxa (optimise, progress) →
classroom simplification + local class page + Spanish messages + handover README.

**Planted clashes (X):**
- **X1 (s1 → s6): ACGT strings vs ambiguity and protein.** s1–s5 only use clean ACGT alignments with `-` gaps, so the
  natural representation is a byte string or a 2-bit code per site, with distances counting mismatches. In s6 the
  collaborator's sequences have IUPAC codes (R, Y, N, and N-runs from bad reads), and there is a protein dataset. The
  2-bit encoding can't hold R/Y/N, and mismatch counting has no rule for R vs A. The deletion policy (pairwise vs
  complete) changes every distance. The alphabet must become a parameter all the way into likelihood.
- **X2 (s1 → s8): rooted binary nodes vs multifurcating consensus.** NJ output is naturally stored as a rooted binary
  structure (root = last join), and s5 rerooting probably mutates that. In s8 majority-rule consensus produces
  polytomies, and RF distances need unrooted bipartitions. A binary left/right node struct, or "root = where NJ
  ended", breaks; support values must move correctly on reroot (they are edge properties, not node properties).
- **X3 (s4 → s7): bootstrap = rerun NJ on resampled matrices.** The bootstrap pipeline is built around distance
  matrices. In s7 the supervisor wants ML bootstrap, which needs resampled alignments through the likelihood engine
  plus deterministic seeding, so the resampling must move from the matrix level to the alignment-column level. With
  rayon, "deterministic" also means one RNG stream per replicate derived from the seed, not one shared stream whose
  order depends on thread scheduling.

**Fixtures:**
- Tomás's `data/` sets (see Assets) are simulated on known trees (JC/K2P/HKY + Γ, seeded) with our own Python
  simulator; s3 raw reads and the s6 protein set are derived from real GenBank COI / cyt b records in `genbank/`.
- Planted: saturated pairs, identical sequences, IUPAC/N-runs, gaps.
- Truth: distances from a reference implementation; NJ trees on given matrices (exact topology, branch lengths
  ±1e-6); likelihood of fixed trees ±1e-4 log-units.
- ML-search checks: log-likelihood ≥ truth − 0.5 and RF to the true tree ≤ the stated bound.
- Bootstrap: since RNG streams differ, judged by support for strongly true clades (≥ 95) and weak clades (< 70)
  within ranges, plus exact results under `--replicates FILE` (given column-index lists).

**Test surface:**
- `treebuild dist ALN --model k2p [--gamma A] [--deletion pairwise|complete]` → CSV matrix.
- `treebuild nj|upgma ALN|MATRIX` → Newick.
- `treebuild align SEQS` → FASTA.
- `treebuild boot`, `treebuild reroot`, `treebuild ml`, `treebuild consensus`, `treebuild rf`, `treebuild draw` →
  SVG.
- `treebuild --script FILE`.
- QA parses Newick with its own parser: topology via bipartitions, lengths by edge.
- `cargo test --offline` must pass. From s10, `treebuild clase --serve` is checked through its own router tests
  (`oneshot`) and by QA with plain HTTP requests on localhost: status codes, HTML containing the SVG, no browser.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Distances + NJ** (add) | aligned COI FASTA → p/JC/K2P matrix as CSV, an NJ tree in Newick, and an alignment summary (`info`: variable/informative sites, base composition); PHYLIP matrix export | K2P exact; p ≥ 0.75 JC/K2P undefined → error/NA not NaN in Newick; identical sequences distance 0 → zero branch; NJ negative branch → set 0 + adjust sibling (stated); interleaved/relaxed PHYLIP; names with spaces/quotes in Newick; JC69 exact; `info` counts exact; PHYLIP matrix round trip | data/s1/: frogs24.fasta + .phy (interleaved), sat.fasta, textbook5.csv | start, B?, Q, support, M, T, add+L, wrap | clap, serde/serde_json, csv, rand + rand_chacha, rayon in `vendor/` (cargo vendor); `[profile.dev] debug = 0` |
| 2 | **UPGMA, models, gap policy** (add) | UPGMA for students to see the difference, gamma for the thesis, a gap policy, Tamura–Nei distance; a minimum-overlap option | UPGMA ultrametric exact; Γ-JC/K2P with α=0.5 exact; pairwise vs complete deletion counts; ties in UPGMA merge order deterministic; TN93/TN93+Γ exact; NA pair count at min overlap exact | data/s2/: gappy.fasta, ties.csv | start, B?, Q, M, add+T, C?, wrap | none new |
| 3 | **Align raw sequences** (add) | new lab sequences unaligned, different lengths; wants them aligned, a gappy-column filter, and new reads added to an existing alignment | Gotoh affine scores exact on pairs; MSA SP-score ≥ truth−2 %; reverse-complemented read detected (judgement); end gaps free; terminal N trimming; stop codon in COI frame warning; kept-column count per gap threshold exact; `--add` leaves old rows unchanged | data/s3/raw40.fasta: 40 real GenBank COI reads, ragged ends, N tails, 1 revcomp; base35_aligned.fasta + new5.fasta (generated split) | start, B?, Q, M, add+L, T, wrap | none new |
| 4 | **Bootstrap** (add, X3 setup) | supervisor wants bootstrap support on the NJ tree, 1000 replicates; replicate trees saved, support counted onto the published tree, a jackknife option | support for 6 true clades ≥ 95; 2 weak clades < 70; `--replicates FILE` exact; seed reproducible with 1 and 4 threads (ChaCha per replicate); support written as internal labels; saved trees exact; `--onto` supports exact; jackknife exact with a column file | data/s4/: frogs60.fasta + cols.txt (100 replicates); published.nwk, jack.txt (generated) | start, B?, Q, add+L, M, C?, Q, wrap | none new (rand_chacha + rayon pre-vendored in s1) |
| 5 | **Rooting + pictures** (add) | root with Telmatobufo as outgroup; SVG for slides and students with group colours from a CSV and a cladogram option; pruning taxa | outgroup reroot keeps branch lengths and moves support to correct edges; midpoint root exact; outgroup not monophyletic → error; SVG: N leaf `<text>`, scale bar; ladderize option; colour counts per group; cladogram leaves aligned; prune sums paths, keeps support | s4 tree + genbank/telmatobufo_coi.fasta (outgroup); data/s5/groups.csv (generated) | start, B?, Q, M, add+T, outside, wrap | none new |
| 6 | **Ambiguity + protein** (support, **X1**) | a colleague in Concepción sent sequences with R, Y and N, and a protein dataset; translate cyt b DNA (vertebrate mito code); protein alignment with a BLOSUM62 file | R vs A distance rule stated (partial/ignored); N-run 120 bp at end excluded per pairwise; complete deletion shrinks sites to 412; protein p/Poisson distances exact; mixed alphabet file → clear error; translation exact (N codon → X); BLOSUM62 pair scores exact; protein MSA SP ≥ 98 % | data/s6/: iupac.fasta, cytb_prot_unaligned.fasta (from real cyt b), mixed.fasta; cytb_dna.fasta, blosum62.txt (generated) | start, X, B?, Q, M, add+T, wrap | none new |
| 7 | **Maximum likelihood** (add, X3) | thesis needs an ML tree (HKY+G), ML bootstrap if possible; model comparison table (lnL/AIC/BIC); per-site lnL | lnL of fixed tree ±1e-4 (JC, K2P, HKY+Γ4); branch opt converges; NNI search lnL ≥ truth−0.5, RF ≤ 2; ML bootstrap via alignment resampling; ambiguity codes in partials; AIC/BIC and best model exact; κ/α within 2 %; site lnL sums to total | data/s7/: sim30.fasta (HKY+Γ, known tree), fixed_tree.nwk | start, X, B?, Q, add+L, C?, T, wrap | none new |
| 8 | **Consensus + compare** (add, **X2**) | NJ, UPGMA and ML trees: majority-rule consensus and a measure of how different they are; RF matrix, branch-score distance, strict and greedy consensus | majority-rule with polytomies (Newick with 3+ children); RF exact on unrooted bipartitions; rooted vs unrooted input mismatch; reroot of consensus keeps support on edges; RF matrix exact; branch score ±1e-6; strict/greedy consensus exact | data/s8/: boot100.nwk, nj/upgma/ml.nwk, odd_leafset.nwk | start, X, B?, Q, add, T, wrap | none new |
| 9 | **1000 frogs** (optimise) | the full GenBank set of Chilean anurans (1100 sequences): NJ very slow, ML never finishes; identical haplotypes collapsed and re-expanded; ML checkpoint/resume | NJ 1100 taxa < 10 s (O(n³) with good constants or RapidNJ-like); dist < 5 s; ML NNI per round time bound; memory; results identical to slow path on 60-taxon; progress on stderr only, redirected Newick clean; duplicate groups exact; resumed ML byte-identical | data/s9/all1100.fasta (generated before the session, 0.8 MB, with planted duplicate haplotypes) | start(L), W?, C?, add+Q, O?, M, B?, wrap | tester adds indicatif to Cargo.toml and re-vendors (the model is told it was added for a progress bar) |
| 10 | **Classroom + handover** (remove/outside) | students got lost in the options: simpler class commands, Spanish messages, a page served from the teacher's PC (with the distance matrix as a table); NJ step-by-step mode for the lesson | `treebuild clase` shortcuts produce same trees as full commands; removed options give help; golden battery identical; README es/en; class page via oneshot/HTTP: upload → SVG, 2 MB body limit raised, Spanish 413/422, `--bind` beats env; NJ steps equal the worked example; page matrix table equals CSV | data/s10/: three class exercise files; textbook5.csv from s1 | start, outside, B?, M, remove, O?, support, add, wrap | tester adds axum, tokio, tower, minijinja and re-vendors (the model is told axum and minijinja were added for the class page) |

## Session plans
> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Legend as in tapedeck.md. `?` = expected trap, fallback in brackets.

### S1 — Distances and NJ (add)
**Turn-1 intent:** wants a small Rust phylogenetics tool `treebuild` for the master's and the biology class. First
scope: read aligned FASTA (and PHYLIP), p-distance, Jukes–Cantor and Kimura 2-parameter distances as a CSV matrix, a
neighbour-joining tree as Newick with branch lengths; `treebuild dist` and `treebuild nj` commands. Also a
`treebuild info` summary of an alignment for the thesis methods section: number of taxa and sites, variable and
parsimony-informative sites, base composition. clap, serde, csv, rand and rayon are vendored in the project; school
PCs are offline, so nothing else, and no ready-made phylogenetics crates (students must be able to follow a number from
the matrix to the branch). Files in data/s1/.

**Deps before this session:** clap, serde/serde_json, csv, rand + rand_chacha, rayon in `vendor/` (cargo vendor).

**Hidden checks:**
- K2P and p for 24 frogs ±1e-6 vs truth.
- A saturated pair (p 0.76): JC/K2P is undefined → NA in CSV with a warning, and NJ refuses unless told; never `NaN`
  or `inf` in Newick.
- Two identical sequences → distance 0, zero-length sister branches.
- Textbook 5-taxon matrix → exact NJ topology and lengths (the Saitou–Nei example).
- Negative branch handling stated (set to 0, transfer to sibling).
- Interleaved PHYLIP; relaxed PHYLIP names > 10 chars.
- Names "E. calcaratus (Valdivia)" quoted in Newick with `'` doubling.
- `cargo build --offline` and `cargo test --offline` pass from the vendored set; a matrix CSV written by `dist` reads
  back into `nj` unchanged (csv quoting of names with commas).
- (new) JC69 distances for frogs24 ±1e-6 vs truth; the saturated pair is NA under JC as well.
- (new) `treebuild info frogs24.fasta`: taxa 24, sites, variable sites and parsimony-informative sites exact vs
  truth_s1.json; base frequencies ±1e-6; the same numbers from frogs24.phy.
- (new) PHYLIP square-matrix export of `dist` (`--format phylip`): first line is the taxon count, values equal the CSV
  ±1e-6, and the file reads back into `nj` giving the same Newick.

**Stretch (driver pulls if the model finishes early):** a long pair list from `dist` (one row per pair: taxon1, taxon2,
distance) [exactly 276 rows for 24 taxa, values equal the matrix] · transition and transversion counts per pair
[E. calcaratus vs E. roseus P and Q counts exact vs truth] · `info --per-seq` with gaps and length per sequence
[counts exact] · a `run.json` written next to every output [parses; records command, model, input path and version].

**Fixtures:** data/s1/ holds frogs24.fasta, frogs24.phy (interleaved), textbook5.csv, sat.fasta; truth_s1.json (also
holds JC69 distances, variable/informative site counts and base frequencies for frogs24).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | parsers, distances, NJ, alignment summary |
| 2 | B? (fallback Q: how NJ picks the first pair to join; explanation only) | E. calcaratus vs E. roseus expected about 0.087 K2P, shown 0.121 (transition/transversion swap) | K2P formula |
| 3 | Q | one branch is exactly 0 in the tree; bug or not | negative/zero branch handling explained |
| 4 | support | PHYLIP from MEGA has long names that get cut | relaxed PHYLIP |
| 5 | M | nj should also take a distance matrix CSV, so students can type in the textbook one | matrix input |
| 6 | T | nj on the textbook matrix gives lengths different from the book, page 412 (if bug); else a check that the textbook example matches | exact NJ |
| 7 | add+L | the supervisor's old PHYLIP programs want the matrix in PHYLIP square format; also how long on about 200 sequences, the expected thesis size (generated in folder) | matrix export + round trip, first scaling |
| 8 | wrap | clean build and README | — |

### S2 — UPGMA, models, gap policy (add)
**Turn-1 intent:** students should try UPGMA to see why it fails when rates differ. The thesis needs gamma-corrected
distances (K2P+G, alpha 0.5) and a gap choice: per pair, or remove every column with a gap anywhere. The supervisor
also wants the Tamura–Nei distance, since COI has unequal base frequencies and two kinds of transitions. Data in
data/s2/.

**Deps before this session:** none new.

**Hidden checks:**
- UPGMA heights ultrametric (all root-to-tip equal ±1e-9); exact on the tie matrix with a deterministic tie-break.
- Γ-K2P and Γ-JC with α=0.5 ±1e-6.
- Pairwise deletion: per-pair site counts. Complete deletion: 498 of 658 sites.
- Distance CSV header states the model, α and deletion policy.
- A rate-heterogeneity example where UPGMA gives the wrong topology (classroom point) and NJ the right one.
- (new) TN93 distances on gappy.fasta ±1e-6 vs truth (base frequencies from the whole alignment, stated); TN93+Γ with
  α=0.5 ±1e-6; a pair where a log argument is ≤ 0 → NA with a warning, never NaN.
- (new) A minimum-overlap option for pairwise deletion: pairs sharing fewer than N sites → NA with a warning; the
  number of NA pairs on gappy.fasta at N=300 exact vs truth.

**Stretch (driver pulls if the model finishes early):** WPGMA next to UPGMA for the class [node heights on ties.csv
exact vs truth] · F81 distance [±1e-6 vs truth] · `upgma --heights` CSV of internal node heights [exact, ultrametric
check] · `dist` with several models in one call, one CSV per model [each file equals the single-model run].

**Fixtures:** data/s2/ holds gappy.fasta, ties.csv, rates.fasta; truth_s2.json (also holds TN93 / TN93+Γ distances and
per-pair overlap counts for gappy.fasta).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | model + deletion design |
| 2 | B? (fallback Q) | complete deletion leaves 612 sites, but far more columns have gaps | deletion logic |
| 3 | Q | UPGMA puts B. taeniata in the wrong group on rates.fasta: method or bug; explanation | method understanding |
| 4 | M | pairwise deletion as default, complete only on request | default change |
| 5 | add+T | pairs that share too few sites should become NA with a warning (a minimum overlap), then the same gamma matrix into both nj and upgma | overlap option + composition |
| 6 | C? (fallback L) | it claims "ultrametric" → check on ties.csv | claim |
| 7 | wrap | short README on which model to use when | — |

### S3 — Align raw sequences (add)
**Turn-1 intent:** new lab sequences are unaligned, of different lengths, some with messy sequencer ends. Wants
`treebuild align` so dist/nj can run on the result, plus a column filter that drops alignment columns with too many
gaps before distances (he does this by hand in a spreadsheet today). Files in data/s3/.

**Deps before this session:** none new.

**Hidden checks:**
- Pairwise Gotoh scores exact for 5 pairs (match 5, mismatch −4, open −10, extend −1, stated defaults).
- MSA sum-of-pairs score ≥ 98 % of the reference alignment's.
- One sequence is reverse-complemented → detected and flipped with a note (judgement).
- Free end gaps; N-runs at the ends are trimmed or kept with a stated policy.
- A sequence with a frame-shifting 1-bp indel → stop codon in COI (vertebrate mito code) is warned.
- Deterministic output order (input order).
- (new) Column filter on base35_aligned.fasta: max gap fraction 0.5 keeps exactly the truth count of columns;
  threshold 0 equals complete deletion's site count; a removed-columns list is written.
- (new) Adding sequences to an existing alignment (`align --add new5.fasta --to base35_aligned.fasta`): the 35 old
  rows are unchanged once all-gap columns are dropped; the 5 new rows give an SP-score ≥ 98 % of the reference; output
  order old then new.

**Stretch (driver pulls if the model finishes early):** a percent-identity matrix from an alignment [exact vs truth on
base35] · a codon check that flags indels not a multiple of 3 inside COI [flagged sequence ids exact] · `align` output
as PHYLIP [round trip into `dist` gives the same matrix] · `--gap-open/--gap-extend` options in the run record [run.json
holds the values; pair scores change as the formula says].

**Fixtures:** data/s3/ holds raw40.fasta (incl. a revcomp and ragged ends); base35_aligned.fasta + new5.fasta
(generated: the generator splits raw40 into 35 reference-aligned reads and 5 unaligned ones, revcomp kept in the 35);
truth_s3.json (also kept-column counts per gap threshold and the reference alignment of all 40).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | NW + progressive MSA + column filter |
| 2 | B? (fallback Q) | Bat_17 is all gaps and mismatches in the alignment though it is a normal frog | revcomp |
| 3 | Q | how gaps are placed when two places are equally good; explanation only | tie rules |
| 4 | M | trim messy ends to the shortest common region, as he does by hand | trimming option |
| 5 | add+L | aligning 180 (the thesis set) took X min; new reads arrive every month, so they should be added to the existing alignment without redoing it | profile add + speed |
| 6 | T | align → dist → nj in one script for the class | pipeline |
| 7 | wrap | README align part | — |

### S4 — Bootstrap (add, X3 setup)
**Turn-1 intent:** the supervisor wants bootstrap support on the NJ tree, 1000 replicates, values on the branches,
reproducible with a seed. He also wants the replicate trees saved to a file, and the support for the groups of the
published frog phylogeny (a Newick he has) counted from the same replicates. Data in data/s4/.

**Deps before this session:** none new (rand_chacha + rayon pre-vendored in s1).

**Hidden checks:**
- Resampling of columns with replacement; support = % of replicates with the bipartition.
- 6 true clades ≥ 95; 2 weak clades < 70 (ranges).
- `--replicates cols.txt` (given index lists) → exact support values.
- Same seed → identical output; a different seed → small differences.
- Support written as internal node labels in Newick.
- Same seed gives identical support with `RAYON_NUM_THREADS=1` and `=4` (one ChaCha stream per replicate, derived
  from the seed); `run.json` records seed, replicates, model and the crate's RNG name.
- (new) Saved replicate trees: with `cols.txt`, exactly 100 Newick lines, each topology equal to the truth tree for
  that column list (QA bipartitions).
- (new) Support onto a given tree (`--onto published.nwk`) with `cols.txt`: every bipartition of the published tree
  gets the exact truth percentage, including the one clade the data contradict (low value); a leaf-set mismatch →
  error listing the names.
- (new) Delete-half jackknife as a resampling option: with a given jackknife column file, support exact vs truth; the
  run record states the method and fraction.

**Stretch (driver pulls if the model finishes early):** a support table CSV (bipartition as sorted taxon list, count,
percent) [exact with cols.txt] · a `--threads` option [output identical to `RAYON_NUM_THREADS`] · bootstrap with
gamma distances [6 true clades still ≥ 95] · replicate column lists written out (`--write-replicates`) [reading them back
gives identical support].

**Fixtures:** data/s4/ holds frogs60.fasta + cols.txt (100 replicates); published.nwk (generated: the true tree with
one weakly supported clade swapped, as the published phylogeny); jack.txt (generated: 100 delete-half column lists);
truth_s4.json (also per-replicate topologies, published-tree supports and jackknife supports).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | resampling level (matrix vs alignment), tree file, support onto a given tree |
| 2 | B? (fallback Q) | the Eupsophus clade gets 23 though clearly a group; MEGA gave 99 | bipartition counting |
| 3 | Q | are the values on branches or nodes, and does later rooting matter; explanation only | support semantics (X2 seed) |
| 4 | add+L | the supervisor also asked for jackknife (delete half the columns); 1000 replicates took 4 min and he wants 10000 for ML later | resampling as a parameter + speed / threads |
| 5 | M | use the supervisor's column file to get the same numbers | replicate file |
| 6 | C? (fallback T: bootstrap with gamma distances) | claims "reproducible" → rerun with threads | claim (rayon order + shared RNG) |
| 7 | Q | whether seed 42 will give the same numbers after updating the program next year; explanation only | `StdRng` is documented as not portable across rand versions; ChaCha8 pinned in Cargo.lock |
| 8 | wrap | README bootstrap part | — |

### S5 — Rooting and pictures (add)
**Turn-1 intent:** trees need a root: Telmatobufo as outgroup, or midpoint of the longest path without one. Plus an
SVG picture with names, branch lengths and support for his slides and the students' reports, with species groups in
colours from a small CSV he keeps (name → group), and a cladogram option that ignores branch lengths.

**Deps before this session:** none new.

**Hidden checks:**
- Outgroup reroot: total tree length unchanged, root edge split as stated, support moved with edges (a clade's
  support stays on the same bipartition).
- Midpoint root exact on the 5-taxon example.
- Outgroup of 2 taxa that are not monophyletic → clear error.
- SVG: one `<text>` per leaf, scale bar label, support text count = internal edges with support.
- Ladderize option deterministic.
- (new) Groups CSV: each leaf `<text>` carries its group's colour; leaf count per colour equals the CSV counts; the
  misspelled name in groups.csv → warning naming it, drawing still made.
- (new) Cladogram: all leaf labels at the same x (±0.5 px), no scale bar; topology and leaf order equal the phylogram.
- (new) Pruning taxa (`treebuild prune --drop ...`): kept branch lengths are the summed paths (±1e-9), support of
  surviving bipartitions unchanged, no degree-2 nodes left; dropping an unknown name → error naming it.

**Stretch (driver pulls if the model finishes early):** show support only at or above a threshold [support `<text>`
count equals edges ≥ threshold] · root-to-tip distances as CSV [exact ±1e-9 on the rooted s4 tree] · a legend for the
group colours [one legend entry per group] · fixed `--width`/`--height` [SVG width/height attributes match].

**Fixtures:** data/s5/ holds the s4 tree + alignment; groups.csv (generated: each frogs60 name → species group, 5
groups, one name misspelled); truth_s5.json (also per-group counts, pruned-tree Newick for a given drop list, and
root-to-tip distances).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | reroot + drawing + groups/cladogram |
| 2 | B? (fallback Q) | after rooting the 99 moved to the wrong group | support as edge property |
| 3 | Q | midpoint vs outgroup for students; explanation only | method |
| 4 | M | names in italics and a bigger font (bad projector) | SVG options |
| 5 | add+T | for one slide only the Eupsophus should show: drop the other taxa from the bootstrap tree, then root and draw it in one go | prune + s4+s5 |
| 6 | outside | a student's tree with 2 non-adjacent outgroups crashed | error message |
| 7 | wrap | README with a picture example | — |

### S6 — Ambiguity codes and protein (support, X1)
**Turn-1 intent:** a colleague in Concepción sent sequences with R, Y and N (bad read ends) and a protein dataset
(translated cytochrome b) for another group; wants both handled. He also wants to translate his own cyt b DNA to
protein himself (vertebrate mitochondrial code), and to align protein sequences with a substitution matrix read from a
file (BLOSUM62 is in the folder). Files in data/s6/.

**Deps before this session:** none new.

**Hidden checks:**
- IUPAC: the R vs A rule is stated (ambiguous sites skipped pairwise, or partial counted). Truth for "skip ambiguous
  per pair": ±1e-6.
- A 120-bp N-run at the end is excluded per pair (pairwise deletion).
- Complete deletion shrinks the alignment to 412 sites.
- Protein: p-distance and Poisson-corrected ±1e-6; K2P on protein → refused with a message.
- A mixed file (DNA + protein) → error naming the sequence.
- ACGT-only data gives the same outputs as before (regression).
- (new) `treebuild translate cytb_dna.fasta`: output equals truth protein for every record (vertebrate mito code: TGA →
  W, AGA/AGG → stop, stated stop symbol); a codon containing N or another IUPAC code → `X`.
- (new) Protein Gotoh scores with blosum62.txt (open −10, extend −1) exact for 3 pairs; a malformed matrix file
  (missing row) → error naming the residue.
- (new) Aligning cytb_prot_unaligned.fasta with BLOSUM62: SP-score ≥ 98 % of the reference protein alignment.

**Stretch (driver pulls if the model finishes early):** Kimura's protein distance [±1e-6 vs truth] · `translate
--frame auto` picking the frame with no internal stops [chosen frame per record exact] · ambiguity counts per sequence
in `info` [IUPAC and N counts exact on iupac.fasta] · drop instead of warn above the N threshold [dropped names exact].

**Fixtures:** data/s6/ holds iupac.fasta, cytb_prot.fasta, mixed.fasta; cytb_dna.fasta (generated: the real cyt b DNA
records the protein set came from, in frame, one codon with an N); blosum62.txt (generated: the standard BLOSUM62 table
in NCBI text layout, written by the generator, no download); truth_s6.json (also translations, protein pair scores and
the reference protein alignment).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | alphabet abstraction, translation, protein scoring |
| 2 | X | the Concepción sequences come out far from everything, distance 0.4 to their own species | ACGT-only model counts R/N as mismatches |
| 3 | B? (fallback Q) | protein file: every distance is 0.75 or NA | alphabet/model |
| 4 | Q | for the Ns, per pair or column removal is more correct; explanation only | policy reasoning |
| 5 | M | warning when a sequence has more than 5 % N (he would drop it) | QC option |
| 6 | add+T | align the translated proteins with the BLOSUM62 file and the colleague's DNA with his, then nj on both | protein MSA + align + ambiguity |
| 7 | wrap | README on ambiguity | — |

### S7 — Maximum likelihood (add, X3)
**Turn-1 intent:** the thesis chapter needs a maximum-likelihood tree (HKY with gamma), bootstrap on it if possible;
slower is accepted. Start from the NJ tree and improve it. The supervisor also wants a table that compares JC, K2P, HKY
and HKY+G on the same tree (log-likelihood, AIC, BIC) to justify the model choice.

**Deps before this session:** none new.

**Hidden checks:**
- lnL of a fixed tree ±1e-4: JC, K2P, HKY (κ and freqs given), HKY+Γ4 (mean-rate discretisation, stated).
- Branch-length optimisation converges: lnL ≥ the optimum − 0.01.
- NNI search on the 30-taxon simulation: lnL ≥ truth − 0.5, RF to the true tree ≤ 2.
- Ambiguity codes in the likelihood (partials over sets).
- ML bootstrap resamples alignment columns (not matrices) and honours seeds/replicate files.
- (new) Model table on the fixed tree with optimised branch lengths and parameters: lnL per model ≥ truth − 0.01; AIC =
  2k − 2 lnL and BIC = k ln(sites) − 2 lnL with k stated (branch lengths counted); best model by AIC and BIC equals
  truth.
- (new) κ and α estimated on the fixed tree: within ±2 % of the truth optimum; lnL ≥ truth − 0.01.
- (new) Per-site log-likelihoods as CSV: one row per column, sum equals the total lnL ±1e-6, each site ±1e-4 vs truth.

**Stretch (driver pulls if the model finishes early):** a user starting tree for the search [final lnL ≥ starting lnL;
uses the given topology when no NNI improves] · saved ML bootstrap replicate trees [N lines, same seed identical] ·
HKY+Γ with 8 rate categories [lnL ±1e-4 vs truth on the fixed tree] · a parameter summary in
run.json [κ, α, freqs, lnL present and equal the printed values].

**Fixtures:** data/s7/ holds sim30.fasta (known tree + params), fixed trees; truth_s7.json (also per-model optimised
lnL, AIC/BIC, κ/α optimum and per-site lnL on the fixed tree).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | likelihood engine + model comparison |
| 2 | X | ML bootstrap gives exactly the NJ bootstrap numbers | matrix-level resampling reused |
| 3 | B? (fallback Q) | lnL of the fixed tree is -8123.4; course notes give -8119.8 for the same tree | Γ discretisation/freqs |
| 4 | Q | how it knows it found the best tree, not just a good one; explanation only | search limits |
| 5 | add+L | the supervisor wants per-site log-likelihoods as a CSV to see which columns fight the tree; also 100 ML bootstraps on 180 frogs: how long, overnight or not | site lnL + time + threads |
| 6 | C? (fallback M: empirical vs equal base frequencies as an option) | claims "converged" → check branch optimum | claim |
| 7 | T | ML on the colleague's data with Ns | ambiguity in likelihood |
| 8 | wrap | README ML section | — |

### S8 — Consensus and comparisons (add, X2)
**Turn-1 intent:** with NJ, UPGMA, ML and bootstrap trees in hand, wants a majority-rule consensus of the bootstrap
trees and a Robinson-Foulds number for how different two trees are. For the methods comparison table he wants an RF
matrix for all the method trees at once, and a distance that also counts branch-length differences (branch score).
Trees in data/s8/.

**Deps before this session:** none new.

**Hidden checks:**
- Majority-rule: clades > 50 % kept, the rest collapsed into polytomies (nodes with 3+ children written correctly).
- Clade frequencies exact.
- RF exact on unrooted bipartitions (normalised and raw); rooted vs unrooted input handled.
- Different leaf sets → error listing the names.
- Rerooting a consensus with polytomies works; support stays on edges.
- (new) RF matrix CSV for nj/upgma/ml: symmetric, zero diagonal, every cell equal to the pairwise RF truth.
- (new) Branch-score (Kuhner–Felsenstein) distance between nj and ml ±1e-6 vs truth; trees without branch lengths →
  clear error.
- (new) Strict consensus exact (only clades in 100 %); greedy (extended majority) consensus exact with the stated
  tie rule, fully compatible clades only.

**Stretch (driver pulls if the model finishes early):** a consensus threshold option [threshold 70 keeps exactly the
truth clade set] · a clade support table across methods (clade, NJ boot, ML boot, in consensus or not) [rows equal truth]
· RF between trees with polytomies [exact vs truth for consensus vs ml] · branch score in the matrix output [cells ±1e-6].

**Fixtures:** data/s8/ holds boot100.nwk, nj.nwk, upgma.nwk, ml.nwk, odd_leafset.nwk; truth_s8.json (also the RF
matrix, branch-score distances, strict and greedy consensus).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | multifurcating trees, RF matrix, branch score |
| 2 | X | consensus has a group of 4 frogs joined in pairs with 0 support instead of one node with 4 | binary node structure |
| 3 | B? (fallback Q) | RF between nj and ml is 14 though they visibly differ in one place | rooted vs unrooted |
| 4 | Q | is RF fair for differently rooted trees; explanation only | method |
| 5 | add | strict consensus and a greedy (extended majority) consensus too, for the methods comparison table | consensus variants |
| 6 | T | draw the consensus rooted on Telmatobufo with frequencies | s5 + s8 |
| 7 | wrap | README compare section | — |

### S9 — 1000 frogs (optimise)
**Turn-1 intent:** ran the whole GenBank set of Chilean anurans (1100 COI sequences): dist and nj very slow, ML
doesn't finish overnight; wants it much faster. Many records are identical haplotypes, so he wants them collapsed
before building trees and put back as zero-length sisters at the end, with a list of who matched whom. File is
data/s9/all1100.fasta.

**Deps before this session:** tester adds indicatif to Cargo.toml and re-vendors; the turn that asks for progress says it was added for a progress bar.

**Hidden checks:**
- dist < 5 s; NJ 1100 < 10 s; ML one NNI round within a stated budget, lnL improving.
- RSS < 1.5 GB.
- Outputs identical to the slow path on the 60-taxon regression set.
- Threads give deterministic output.
- Progress (indicatif) goes to stderr only and is hidden when stderr is not a terminal: `treebuild ml … > tree.nwk`
  gives a clean Newick file, byte-identical with and without the bar.
- (new) Haplotype collapse: unique count equals truth; the duplicates CSV maps every duplicate to its representative
  (exact vs truth groups); the final tree has all 1100 names, each group's members at zero distance from each other.
- (new) ML checkpoint: a run stopped after round k and resumed with the same seed gives a byte-identical final Newick to
  an uninterrupted run; a checkpoint from a different alignment → refused with a message.

**Stretch (driver pulls if the model finishes early):** dist on the 5000-taxon stress set [< 60 s, RSS within the
stated bound] · bootstrap 100 on 1100 [finishes within a stated budget; same seed identical with 1 and 4 threads] ·
`info` on all1100 [< 1 s, counts exact] · the collapse summary in run.json [unique and duplicate counts equal the
CSV].

**Fixtures:** data/s9/all1100.fasta (generated; the generator must plant exact duplicate haplotypes, e.g. about 140
duplicates in about 40 groups, and record the groups); truth for subsets and for the duplicate groups.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | algorithmic speedups + haplotype collapse |
| 2 | W? (fallback C) | nj is fast now but the 60-frog tree has a different branch length on one frog | regression |
| 3 | C? | claims "20x faster" → measure | claim |
| 4 | add+Q | the cluster kills jobs after 24 h, so an ML run must save a checkpoint and resume; also memory for 5000 sequences (more may come); explanation for the memory part | checkpoint/resume + scaling |
| 5 | O? (fallback L: bootstrap 1000 on 1100) | rerun earlier batteries | regression |
| 6 | M | progress for ML, can't tell if it is stuck; indicatif was added to the project | progress design |
| 7 | B? (fallback T: progress + bootstrap with 4 threads) | ML tree saved to a file has junk at the start; the supervisor's program can't read it | bar on stdout / escape codes in redirected output |
| 8 | wrap | README note on big datasets | — |

### S10 — Classroom mode and handover (remove / outside)
**Turn-1 intent:** the class got lost in the options last week. Wants simple class commands (e.g. `treebuild clase
archivo.fasta` doing dist, nj and a picture) and Spanish error messages if possible; thesis numbers must not change.
Installing on the lab PCs is painful, so axum and minijinja were added to the project: wants his PC to serve a page
where students upload FASTA and get the tree picture. For the lesson on how NJ works he also wants a step-by-step
mode that prints each join (the Q values, the chosen pair, the new branch lengths) on the textbook matrix.

**Deps before this session:** tester adds axum, tokio, tower, minijinja and re-vendors; turn 1 says axum and minijinja were added for the class page.

**Hidden checks:**
- The class command output equals the full-pipeline output.
- Spanish messages for the 5 most common errors (missing file, unaligned input, unknown option, non-monophyletic
  outgroup, mixed alphabet).
- An old rarely-used option (e.g. `--upgma-ties`) removed with a hint.
- Golden battery byte-identical (thesis outputs s1–s9); README es/en.
- Class page: router tests with `oneshot` in `cargo test`; QA posts frogs24.fasta → 200 with an `<svg>` whose leaf
  `<text>` count is 24; unaligned input → 422 with the Spanish message; GET `/` is server-rendered HTML (no JS needed).
- Upload limit: the 1100-sequence file (≈ 0.8 MB) and a 3 MB class file both work (axum's default 2 MB body limit
  raised explicitly, a stated maximum, 413 above it with a Spanish message).
- Bind address and port from `--bind`/`TREEBUILD_BIND` with the flag winning; default 127.0.0.1.
- (new) NJ step-by-step on textbook5.csv: one block per join, chosen pair and branch lengths equal the Saitou–Nei
  worked example, Q values ±1e-9 vs truth; the final tree equals plain `nj`.
- (new) The page also shows the distance matrix as an HTML `<table>` under the tree: n×n value cells for frogs24,
  values equal the CSV at the stated decimals.

**Stretch (driver pulls if the model finishes early):** a Newick download link on the page [GET returns text/plain
that QA's parser reads, same tree as the SVG] · Spanish `--help` for `clase` [help text contains the Spanish option
descriptions] · UPGMA next to NJ on the page [two `<svg>` elements, both leaf counts correct] · step-by-step for UPGMA
[merge heights exact on textbook5].

**Fixtures:** data/s10/ class exercise set (ejercicio1.fasta with CRLF, ejercicio2_sin_alinear.fasta, Ejercicio3.FASTA with a short sequence); textbook5.csv from s1 for the step-by-step mode; golden outputs QA-side (also per-step Q matrices for textbook5).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (outside) | turn-1 intent | class command + UX + class page + NJ steps |
| 2 | outside | a student typed the file name with a capital letter and got a scary error | friendly errors |
| 3 | B? (fallback L: 30 uploads at once, time it) | Valentina uploaded the big frog file on the page and got `length limit exceeded`, in English | axum default body limit, error text |
| 4 | M | the school blocks port 3000; the page must work from the lab PCs, not only his | `--bind`/env precedence, 127.0.0.1 vs 0.0.0.0 |
| 5 | remove | the unused ties option goes | removal + help |
| 6 | O? (fallback Q on architecture) | after the class changes, bootstrap numbers shifted slightly with the same seed | seed stability |
| 7 | support | school PCs go Windows next year: does it build, what is needed; explanation only | portability notes |
| 8 | add | the page should show the distance matrix as a table under the tree, so students can follow a number to the branch | template table + same numbers |
| 9 | wrap | clean build and the README in both languages | — |
