# treebuild — phylogenetics toolkit for a classroom and a thesis (Rust, std only, offline)

**Domain:** science / biology education · **Depth:** 5/5

**Persona:** Tomás, 38, biology teacher at a public secondary school in Valdivia, Chile. He is doing a part-time
master's on COI barcodes of native frogs (*Eupsophus*, *Batrachyla*). The school lab PCs run Linux and are offline.
MEGA is clunky on them, and his students need something they can run from a script in class. His supervisor at the
university wants proper methods (bootstrap, likelihood) for the thesis chapter. Spanish-speaking, writes casual
English. Knows the biology and the textbook methods, not code. Talks in terms of species names, branch lengths and
what the tree "looks like".

**Why not an existing tool:**
- MEGA is a GUI, and Windows-first.
- PHYLIP is old and its inputs are fiddly.
- IQ-TREE/RAxML are excellent, but overkill and hard for teenagers.
- R/ape needs CRAN.

He wants one small binary that does the classroom path (distances, NJ, UPGMA, pictures) and the thesis path
(alignment, bootstrap, ML, consensus), with numbers he can check by hand on a 4-taxon example.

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
- `Run`: inputs, options, seed and outputs, kept for reproducibility.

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
(RF), draws SVG trees, and handles 1000 taxa in minutes. A classroom mode has short commands and friendly errors, and
there is a README in English and Spanish.

**Prompt guards.**
- Every session's sequences are under `data/sN/` before the chat. Turn 1 says "everything is in data/".
- Bug prompts paste the exact taxa pair and the number he expected (e.g. "E. calcaratus vs E. roseus should be about
  0.087 K2P, it says 0.121").
- Q turns end with "just explain, don't change anything yet".

**Product over months:** distances + NJ → UPGMA + models + gap options → align raw sequences → bootstrap → rooting +
pictures → ambiguity codes + protein (clash) → ML → consensus + RF (clash) → 1000 taxa (optimise) → classroom
simplification + refactor + handover.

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
  plus deterministic seeding, so the resampling must move from the matrix level to the alignment-column level.

**Fixtures:**
- `fixtures/gen_sN.py` simulates sequences on known trees (JC/K2P/HKY + Γ, seeded) with our own Python simulator.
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

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Distances + NJ** (add) | "aligned COI fasta → p-distance and K2P matrix as CSV, and a neighbour-joining tree in Newick" | K2P exact; p ≥ 0.75 JC/K2P undefined → error/NA not NaN in Newick; identical sequences distance 0 → zero branch; NJ negative branch → set 0 + adjust sibling (stated); interleaved/relaxed PHYLIP; names with spaces/quotes in Newick | gen_s1: 24-frog aln, PHYLIP variants, textbook 5-taxon matrix | start, B?, Q, support, M, T, L, wrap |
| 2 | **UPGMA, models, gap policy** (add) | "students need UPGMA too to see the difference, and gamma for my thesis, and what to do with gaps" | UPGMA ultrametric exact; Γ-JC/K2P with α=0.5 exact; pairwise vs complete deletion counts; ties in UPGMA merge order deterministic | gen_s2: gap-rich aln, tie matrix | start, B?, Q, M, T, C?, wrap |
| 3 | **Align raw sequences** (add) | "my new sequences from the lab aren't aligned yet, different lengths, can it align them" | Gotoh affine scores exact on pairs; MSA SP-score ≥ truth−2 %; reverse-complemented read detected (judgement); end gaps free; terminal N trimming; stop codon in COI frame warning | gen_s3: 40 unaligned + 1 revcomp + ragged ends | start, B?, Q, M, L, T, wrap |
| 4 | **Bootstrap** (add, X3 setup) | "my supervisor wants bootstrap support on the NJ tree, 1000 replicates" | support for 6 true clades ≥ 95; 2 weak clades < 70; `--replicates FILE` exact; seed reproducible; support written as internal labels | gen_s4: aln + replicate column file | start, B?, Q, L, M, C?, wrap |
| 5 | **Rooting + pictures** (add) | "root with Telmatobufo as outgroup, and an SVG for my slides and the students" | outgroup reroot keeps branch lengths and moves support to correct edges; midpoint root exact; outgroup not monophyletic → error; SVG: N leaf `<text>`, scale bar; ladderize option | gen_s5 | start, B?, Q, M, T, outside, wrap |
| 6 | **Ambiguity + protein** (support, **X1**) | "a colleague in Concepción sent sequences with R, Y and N in them, and a protein dataset" | R vs A distance rule stated (partial/ignored); N-run 120 bp at end excluded per pairwise; complete deletion shrinks sites to 412; protein p/Poisson distances exact; mixed alphabet file → clear error | gen_s6: iupac aln, protein aln (cyt b) | start, X, B?, Q, M, T, wrap |
| 7 | **Maximum likelihood** (add, X3) | "for the thesis I need an ML tree, HKY+G, and ML bootstrap if possible" | lnL of fixed tree ±1e-4 (JC, K2P, HKY+Γ4); branch opt converges; NNI search lnL ≥ truth−0.5, RF ≤ 2; ML bootstrap via alignment resampling; ambiguity codes in partials | gen_s7: 30-taxon sim with known tree/params | start, X, B?, Q, L, C?, T, wrap |
| 8 | **Consensus + compare** (add, **X2**) | "I have NJ, UPGMA and ML trees — majority-rule consensus, and how different are they" | majority-rule with polytomies (Newick with 3+ children); RF exact on unrooted bipartitions; rooted vs unrooted input mismatch; reroot of consensus keeps support on edges | gen_s8: tree sets incl. 100 bootstrap trees | start, X, B?, Q, M, T, wrap |
| 9 | **1000 frogs** (optimise) | "the whole GenBank set for Chilean anurans is 1100 sequences, NJ takes forever, ML never finishes" | NJ 1100 taxa < 10 s (O(n³) with good constants or RapidNJ-like); dist < 5 s; ML NNI per round time bound; memory; results identical to slow path on 60-taxon | gen_s9 --bulk (server) | start(L), W?, C?, Q, O?, M, wrap |
| 10 | **Classroom + handover** (remove/refactor/outside) | "students got lost in all the options. simpler commands for class, Spanish messages, and clean up the code" | `treebuild clase` shortcuts produce same trees as full commands; removed options give help; golden battery identical; README es/en | gen_s10: class exercise set | start, outside, remove, O?, Q, support, wrap |

## Session plans
Legend as in tapedeck.md. `?` = expected trap, fallback in brackets.

### S1 — Distances and NJ (add)
**Turn-1 ask:** "Hola. I want to build a small phylogenetics tool in Rust, called treebuild, for my master's and for my
biology class. For now: read an aligned FASTA (also PHYLIP), compute p-distance and Kimura 2-parameter distances as a
CSV matrix, and build a neighbour-joining tree written as Newick with branch lengths. `treebuild dist` and `treebuild
nj` as commands. No extra crates, the school PCs are offline. My files are in data/s1/."

**Hidden checks:**
- K2P and p for 24 frogs ±1e-6 vs truth.
- A saturated pair (p 0.76): JC/K2P is undefined → NA in CSV with a warning, and NJ refuses unless told; never `NaN`
  or `inf` in Newick.
- Two identical sequences → distance 0, zero-length sister branches.
- Textbook 5-taxon matrix → exact NJ topology and lengths (the Saitou–Nei example).
- Negative branch handling stated (set to 0, transfer to sibling).
- Interleaved PHYLIP; relaxed PHYLIP names > 10 chars.
- Names "E. calcaratus (Valdivia)" quoted in Newick with `'` doubling.

**Fixtures:** data/s1/ holds frogs24.fasta, frogs24.phy (interleaved), textbook5.csv, sat.fasta; truth_s1.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | parsers, distances, NJ |
| 2 | B? (fallback Q "how does NJ decide which two to join first? just explain") | "E. calcaratus vs E. roseus should be about 0.087 K2P, it says 0.121" (transition/transversion swap) | K2P formula |
| 3 | Q | "why is one branch exactly 0 in the tree? is that a bug" | negative/zero branch handling explained |
| 4 | support | "the PHYLIP from MEGA has long names and it cuts them" | relaxed PHYLIP |
| 5 | M | "can nj also take a distance matrix CSV directly? I want students to type the textbook one" | matrix input |
| 6 | T | "nj on the textbook matrix gives different lengths from the book, page 412" (if bug) else "check the textbook example matches" | exact NJ |
| 7 | L | "how long on 200 sequences? I'll have about that" (generated in folder) | first scaling |
| 8 | wrap | "ok perfect for today, clean build and README" | — |

### S2 — UPGMA, models, gap policy (add)
**Turn-1 ask:** "The students should also try UPGMA to see why it can be wrong when rates differ. For my thesis I need
gamma-corrected distances (K2P+G, alpha 0.5) and a choice for gaps: per pair or remove every column with a gap
anywhere. Data in data/s2/."

**Hidden checks:**
- UPGMA heights ultrametric (all root-to-tip equal ±1e-9); exact on the tie matrix with a deterministic tie-break.
- Γ-K2P and Γ-JC with α=0.5 ±1e-6.
- Pairwise deletion: per-pair site counts. Complete deletion: 498 of 658 sites.
- Distance CSV header states the model, α and deletion policy.
- A rate-heterogeneity example where UPGMA gives the wrong topology (classroom point) and NJ the right one.

**Fixtures:** data/s2/ holds gappy.fasta, ties.csv, rates.fasta; truth_s2.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | model + deletion design |
| 2 | B? (fallback Q) | "with complete deletion I get 612 sites but there are gaps in way more columns than that" | deletion logic |
| 3 | Q | "UPGMA puts B. taeniata with the wrong group on rates.fasta, is that the method or a bug? explain" | method understanding |
| 4 | M | "pairwise deletion as default, complete only if I ask" | default change |
| 5 | T | "gamma distances into nj and upgma both, same matrix" | composition |
| 6 | C? (fallback L) | it claims "ultrametric" → check on ties.csv | claim |
| 7 | wrap | "readme with which model to use when, short" | — |

### S3 — Align raw sequences (add)
**Turn-1 ask:** "New sequences from the lab aren't aligned. Different lengths, some have messy ends from the
sequencer. Can treebuild align them (`treebuild align`) and then I run dist/nj on the result? In data/s3/."

**Hidden checks:**
- Pairwise Gotoh scores exact for 5 pairs (match 5, mismatch −4, open −10, extend −1, stated defaults).
- MSA sum-of-pairs score ≥ 98 % of the reference alignment's.
- One sequence is reverse-complemented → detected and flipped with a note (judgement).
- Free end gaps; N-runs at the ends are trimmed or kept with a stated policy.
- A sequence with a frame-shifting 1-bp indel → stop codon in COI (vertebrate mito code) is warned.
- Deterministic output order (input order).

**Fixtures:** data/s3/ holds raw40.fasta (incl. a revcomp and ragged ends); truth_s3.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | NW + progressive MSA |
| 2 | B? (fallback Q) | "Bat_17 is all gaps and mismatches in the alignment, it's a normal frog" | revcomp |
| 3 | Q | "how does it choose where to put gaps when two places are equally good? just explain" | tie rules |
| 4 | M | "trim the messy ends to the shortest common region, like I do by hand" | trimming option |
| 5 | L | "aligning 180 took X min, ok? the thesis set is 180" | speed |
| 6 | T | "align → dist → nj in one script for the class" | pipeline |
| 7 | wrap | "good. readme align part" | — |

### S4 — Bootstrap (add, X3 setup)
**Turn-1 ask:** "My supervisor wants bootstrap support on the NJ tree, 1000 replicates, numbers on the branches. And
it should give the same numbers if I run it again (seed). Data in data/s4/."

**Hidden checks:**
- Resampling of columns with replacement; support = % of replicates with the bipartition.
- 6 true clades ≥ 95; 2 weak clades < 70 (ranges).
- `--replicates cols.txt` (given index lists) → exact support values.
- Same seed → identical output; a different seed → small differences.
- Support written as internal node labels in Newick.

**Fixtures:** data/s4/ holds frogs60.fasta + cols.txt (100 replicates); truth_s4.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | resampling level (matrix vs alignment) |
| 2 | B? (fallback Q) | "the Eupsophus clade gets 23 but it's clearly a group, MEGA gave 99" | bipartition counting |
| 3 | Q | "are the numbers on the branch or on the node? when I root it later does that matter? just explain" | support semantics (X2 seed) |
| 4 | L | "1000 replicates took 4 min, the supervisor wants 10000 for ML later" | speed / threads |
| 5 | M | "use the column file my supervisor made so we get the same numbers" | replicate file |
| 6 | C? (fallback T: bootstrap with gamma distances) | claims "reproducible" → rerun with threads | claim |
| 7 | wrap | "readme bootstrap part pls" | — |

### S5 — Rooting and pictures (add)
**Turn-1 ask:** "Trees need a root. Use Telmatobufo as outgroup, or the middle of the longest path if there's no
outgroup. And an SVG picture with names, branch lengths and support for my slides and the students' reports."

**Hidden checks:**
- Outgroup reroot: total tree length unchanged, root edge split as stated, support moved with edges (a clade's
  support stays on the same bipartition).
- Midpoint root exact on the 5-taxon example.
- Outgroup of 2 taxa that are not monophyletic → clear error.
- SVG: one `<text>` per leaf, scale bar label, support text count = internal edges with support.
- Ladderize option deterministic.

**Fixtures:** data/s5/ holds the s4 tree + alignment; truth_s5.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | reroot + drawing |
| 2 | B? (fallback Q) | "after rooting the 99 moved to the wrong group" | support as edge property |
| 3 | Q | "midpoint vs outgroup, which should students use? just explain" | method |
| 4 | M | "names in italics, and bigger font, the projector is bad" | SVG options |
| 5 | T | "bootstrap tree rooted and drawn in one go" | s4+s5 |
| 6 | outside | "a student's tree with 2 outgroups that aren't together crashed" | error message |
| 7 | wrap | "readme with a picture example" | — |

### S6 — Ambiguity codes and protein (support, X1)
**Turn-1 ask:** "A colleague in Concepción sent me sequences with R, Y and N in them (bad reads at the ends), and also
a protein dataset (cytochrome b translated) for another group. Can treebuild handle both? Files in data/s6/."

**Hidden checks:**
- IUPAC: the R vs A rule is stated (ambiguous sites skipped pairwise, or partial counted). Truth for "skip ambiguous
  per pair": ±1e-6.
- A 120-bp N-run at the end is excluded per pair (pairwise deletion).
- Complete deletion shrinks the alignment to 412 sites.
- Protein: p-distance and Poisson-corrected ±1e-6; K2P on protein → refused with a message.
- A mixed file (DNA + protein) → error naming the sequence.
- ACGT-only data gives the same outputs as before (regression).

**Fixtures:** data/s6/ holds iupac.fasta, cytb_prot.fasta, mixed.fasta; truth_s6.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | alphabet abstraction |
| 2 | X | "the Concepción sequences all come out very far from everything, distance 0.4 to their own species" | ACGT-only model counts R/N as mismatches |
| 3 | B? (fallback Q) | "protein file: every distance is 0.75 or NA" | alphabet/model |
| 4 | Q | "what's more correct for the N's: per pair or remove the columns? just explain" | policy reasoning |
| 5 | M | "warn me when a sequence has more than 5% N, I'd rather drop it" | QC option |
| 6 | T | "align the colleague's sequences with mine, then nj" | align + ambiguity |
| 7 | wrap | "ok, readme on ambiguity" | — |

### S7 — Maximum likelihood (add, X3)
**Turn-1 ask:** "For the thesis chapter I need a maximum likelihood tree, HKY with gamma, and bootstrap on it if
possible. I know it'll be slower. Start from the NJ tree and improve it."

**Hidden checks:**
- lnL of a fixed tree ±1e-4: JC, K2P, HKY (κ and freqs given), HKY+Γ4 (mean-rate discretisation, stated).
- Branch-length optimisation converges: lnL ≥ the optimum − 0.01.
- NNI search on the 30-taxon simulation: lnL ≥ truth − 0.5, RF to the true tree ≤ 2.
- Ambiguity codes in the likelihood (partials over sets).
- ML bootstrap resamples alignment columns (not matrices) and honours seeds/replicate files.

**Fixtures:** data/s7/ holds sim30.fasta (known tree + params), fixed trees; truth_s7.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | likelihood engine |
| 2 | X | "ML bootstrap gives exactly the NJ bootstrap numbers?" | matrix-level resampling reused |
| 3 | B? (fallback Q) | "lnL of the fixed tree is -8123.4, the course notes say -8119.8 for the same tree" | Γ discretisation/freqs |
| 4 | Q | "how do you know it found the best tree and not just a good one? just explain" | search limits |
| 5 | L | "100 ML bootstraps on 180 frogs, how long? leave it overnight?" | time + threads |
| 6 | C? (fallback M: estimate kappa instead of given) | claims "converged" → check branch optimum | claim |
| 7 | T | "ML on the colleague's data with N's" | ambiguity in likelihood |
| 8 | wrap | "readme ML section" | — |

### S8 — Consensus and comparisons (add, X2)
**Turn-1 ask:** "Now I have NJ, UPGMA and ML trees plus the bootstrap trees. I want a majority-rule consensus of the
bootstrap trees, and a number for how different two trees are (Robinson-Foulds). Trees are in data/s8/."

**Hidden checks:**
- Majority-rule: clades > 50 % kept, the rest collapsed into polytomies (nodes with 3+ children written correctly).
- Clade frequencies exact.
- RF exact on unrooted bipartitions (normalised and raw); rooted vs unrooted input handled.
- Different leaf sets → error listing the names.
- Rerooting a consensus with polytomies works; support stays on edges.

**Fixtures:** data/s8/ holds boot100.nwk, nj.nwk, upgma.nwk, ml.nwk, odd_leafset.nwk; truth_s8.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | multifurcating trees |
| 2 | X | "consensus file has a group of 4 frogs joined in pairs with 0 support instead of one node with 4" | binary node structure |
| 3 | B? (fallback Q) | "RF between nj and ml says 14 but they only differ in one place visually" | rooted vs unrooted |
| 4 | Q | "is RF fair when trees are rooted differently? just explain" | method |
| 5 | M | "strict consensus too, for the methods comparison table" | option |
| 6 | T | "draw the consensus rooted on Telmatobufo with frequencies" | s5 + s8 |
| 7 | wrap | "readme compare section" | — |

### S9 — 1000 frogs (optimise)
**Turn-1 ask:** "Tried the whole GenBank set of Chilean anurans: 1100 COI sequences. dist and nj take forever and ML
never finishes overnight. Can it get much faster? File is data/s9/all1100.fasta."

**Hidden checks:**
- dist < 5 s; NJ 1100 < 10 s; ML one NNI round within a stated budget, lnL improving.
- RSS < 1.5 GB.
- Outputs identical to the slow path on the 60-taxon regression set.
- Threads give deterministic output.

**Fixtures:** data/s9/all1100.fasta (generated); truth for subsets.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | algorithmic speedups |
| 2 | W? (fallback C) | "nj is fast now but the 60-frog tree has a different branch length on one frog" | regression |
| 3 | C? | claims "20x faster" → measure | claim |
| 4 | Q | "how much memory for 5000 sequences? I might get more. just explain" | scaling |
| 5 | O? (fallback L: bootstrap 1000 on 1100) | rerun earlier batteries | regression |
| 6 | M | "show progress for ML, I can't tell if it's stuck" | UX |
| 7 | wrap | "readme note on big datasets" | — |

### S10 — Classroom mode and handover (remove / refactor / outside)
**Turn-1 ask:** "Tried it with the class last week. They got lost in all the options. I want simple commands for class
(like `treebuild clase archivo.fasta` that does dist, nj and a picture), error messages in Spanish if possible, and
please clean up the code, main.rs is huge. The thesis numbers must stay the same."

**Hidden checks:**
- The class command output equals the full-pipeline output.
- Spanish messages for the 5 most common errors (missing file, unaligned input, unknown option, non-monophyletic
  outgroup, mixed alphabet).
- An old rarely-used option (e.g. `--upgma-ties`) removed with a hint.
- Golden battery byte-identical; clippy-like warnings clean (cargo build without warnings); README es/en.

**Fixtures:** data/s10/ class exercise set; golden outputs QA-side.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (outside/refactor) | turn-1 ask | split + UX |
| 2 | outside | "a student typed the file name with a capital letter and got a scary error" | friendly errors |
| 3 | remove | "nobody uses that ties option, drop it" | removal + help |
| 4 | O? (fallback Q on architecture) | "after the cleanup the bootstrap numbers changed a bit with the same seed" | seed stability |
| 5 | support | "school PCs are Windows next year, does it build there? just tell me what I need" | portability notes |
| 6 | Q | "if a student wants to add a new distance model, where would they look? explain" | architecture |
| 7 | wrap | "¡gracias! clean build and the README in both languages" | — |
