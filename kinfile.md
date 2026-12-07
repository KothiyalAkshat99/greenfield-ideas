# kinfile — GEDCOM merge, check and report tool (Python 3, standard library only, offline)

**Domain:** genealogy / docs · **Depth:** 5/5 · **Shortlist rank:** alternate

**Persona:** Margaret, 71, retired history teacher in Kingston, Ontario. She has 20 years of family research spread
over three programs:
- her own tree in an old PAF file, exported as GEDCOM 5.5 in ANSEL;
- her cousin Doreen's Ancestry export (UTF-8, ~9,000 people, lots of copied junk);
- a recent FamilySearch GEDCOM 7.0 download for the Irish side.

She wants one clean file, a list of mistakes, proper reports for the family reunion, and "how is Doreen's grandson
related to me". She reads old parish registers fluently and knows dating quirks (Old Style/New Style, "abt"). She
doesn't care about code. Linux mini PC her grandson set up.

**Why not an existing tool:**
- Desktop genealogy programs import GEDCOM lossily: ANSEL accents get mangled, custom tags get dropped, and they
  silently "fix" dates.
- Merging means clicking through 9,000 people.
- She wants something that tells her what it did and why, keeps her own file the master, and remembers her merge
  decisions when Doreen sends an updated export next year.

## Product thinking

**Vision.** A careful tool that reads every GEDCOM dialect she owns without losing anything, finds mistakes and likely
duplicates, merges with decisions she controls and that persist, and writes clean GEDCOM 5.5.1/7.0 plus readable
reports.

**Who uses it and why.**
- Margaret: cleanup, merging, reunion booklet.
- Doreen: sends updates.
- The family-history society: wants a privacy-safe export with living people hidden.

**Core domain model.**
- `Record` tree: level/tag/xref/value lines with CONT/CONC joined. Unknown tags are kept verbatim.
- `Person` and `Family` views on top of it: names with surname slashes, events with `GDate` and place, sources and
  citations.
- `GDate` is an interval model: earliest/latest day under a calendar, a qualifier (ABT/CAL/EST/BEF/AFT/BET/FROM-TO),
  dual years and the original text.
- `Place`: a hierarchy plus a normalisation table.
- `Identity`: a cross-file person id, plus a `decisions` file (same / not-same / prefer field).
- `Graph`: parent-child edges with a pedigree type (birth/adopted/foster) and partner edges.

**What makes it grow over months.**
- Each new source file brings a new dialect.
- Checks need the full date grammar.
- Merging needs persistent decisions.
- The reunion needs reports, the society needs privacy, and GEDCOM 7 brings new structures.

**Hard technical cores.**
- GEDCOM line grammar: CONT/CONC edge cases (a CONC leading space), @@ escapes, line length, and the encodings ANSEL,
  UTF-8 with or without BOM, UTF-16 and cp1252 mislabelled as ANSEL.
- ANSEL combining diacritics come *before* the base letter → NFC.
- The date grammar with calendars: Julian (a Julian→Gregorian conversion is needed to compare), dual dating
  "1731/32", French Republican, interpreted dates "INT 1850 (about the time of the famine)", phrases.
- Consistency checks on intervals: "possible" vs "certain" conflicts.
- Fuzzy person matching: Soundex, Daitch–Mokotoff, given-name equivalents, date compatibility, family context.
- Relationship calculation: lowest common ancestors over multiple paths, half relations, cousins removed, double
  cousins.
- NGSQ register numbering.
- GEDCOM 7 mapping (SNOTE, EXID, PHRASE, no CONC, PEDI moved).
- 60k-person performance.

**Done at month 10.** Margaret has:
- one master file merged from three sources, with a decisions file that survives re-imports;
- a checks report she trusts (no false alarms on "abt" dates or Julian dates);
- a relationship calculator;
- a descendant register and a reunion booklet in text/HTML;
- a GEDCOM 7 export;
- a privacy export for the society;
- a README for her grandson.

**Prompt guards.**
- Every GEDCOM a session needs is in trees/sN/ before the chat starts.
- Q turns end with "just explain, don't change anything yet".
- Bug prompts paste the person's name and the date line they see.

**Product over months:** read my PAF file → Ancestry quirks + ANSEL → consistency checks → full date grammar (clash)
→ relationship calculator → merge three files with persistent decisions (clash) → reports → GEDCOM 7, partners and
adoptions (clash) → privacy export + speed, drop a check → refactor + handover.

**Planted clashes (X):**
- **X1 (s1–s3 → s4): one date value vs intervals.**
  - s1–s3 only show "1 JAN 1850"-style dates plus a few "ABT 1850", so the natural design parses a date into a single
    `datetime.date` or a year, and the s3 checks compare those.
  - In s4 Margaret's PAF file brings "BET 1849 AND 1851", "BEF 1760", "FROM 1914 TO 1918", Julian "@#DJULIAN@ 11 FEB
    1731/32", "INT ... (...)" and French Republican dates.
  - Comparisons have to become interval logic with certain/possible outcomes: "born BEF 1760, mother died 1758" is only
    *possible*, not certain. Julian dates must be converted before comparing, and sorting must stay stable.
  - The s3 check results change, and must change correctly.
- **X2 (s1–s5 → s6): xref identity vs cross-file persons.**
  - Up to s5 a person is `@I123@` in one file.
  - In s6 three files with overlapping xref spaces (`@I1@` in all three) are merged. Margaret wants her decisions
    ("these two are the same", "these are NOT the same, two Patrick Byrnes") to persist when Doreen sends a new export
    with renumbered xrefs.
  - Identity has to move from xref to a content- and decision-based key with stable mapping.
- **X3 (s5 → s8): biological husband/wife graph vs partners and pedigrees.**
  - The s5 relationship calculator walks HUSB/WIFE/CHIL edges as biological.
  - In s8 GEDCOM 7 and Doreen's file bring same-sex partners (PARTNER role / two HUSB), adopted and foster children
    (PEDI), and step-relations.
  - The calculator must label "adoptive first cousin", must not call a step-parent a "parent" by blood, and must keep
    blood relationships for the medical-history question.

**Fixtures:**
- `fixtures/gen_sN.py` builds synthetic families from a seeded population model: 5 generations, realistic Irish/Scottish
  and Québec names, migrations, remarriages, infant deaths.
- Writers for each dialect:
  - PAF 5.5 ANSEL with combining diacritics and CONC splits mid-word;
  - Ancestry 5.5.1 UTF-8 with `_APID`, `_MILT`, junk "Living" people and duplicated sources;
  - FamilySearch 7.0 with SNOTE, EXID and PHRASE.
- truth.json holds the people table (normalised names, interval dates), the planted check findings, the duplicate
  pairs, the relationships of 40 pairs, and the expected NGSQ numbers.
- A Python reference for Julian→Gregorian conversion and the relationship paths.

**Test surface:**
- `kinfile people FILE` (CSV).
- `kinfile check FILE` (CSV: person, rule, certainty, detail).
- `kinfile dupes A B...` (CSV pairs with a score).
- `kinfile merge A B C -d decisions.txt -o OUT.ged`.
- `kinfile rel FILE PERSON PERSON`.
- `kinfile report register|ancestors FILE ROOT`.
- `kinfile export --gedcom7|--private`.
- QA reparses every output with a reference parser and checks round-trip invariants (re-reading an output gives the
  same people table).

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Read my PAF tree** (add) | "small tool in python… read my gedcom, list everyone with birth/death and parents as CSV, write it back out without losing anything" | CONT/CONC joins (CONC mid-word, leading space kept), @@ escapes, unknown `_UID`/`_FREL` kept on write; NAME "John /Mac Donald/ Jr." parts; 1,400 people exact; write → reread identical people table; line ≤255 | gen_s1: margaret-paf.ged (ANSEL, ASCII-only first) | start, B?, Q, L, add, M, C?, wrap |
| 2 | **Accents + Doreen's Ancestry file** (support) | "accents come out wrong (Desrosiers, Côté), and Doreen's Ancestry file has weird tags and a hundred 'Living' people" | ANSEL combining-before-base → NFC (é, ç, ł, ō); CHAR ANSEL but bytes cp1252 (judgement: detect, say); UTF-8 BOM; UTF-16 file; `_APID`/`_MILT` kept; "Living" placeholders listed not dropped; 2 xrefs reused across lines → error with line no. | gen_s2: paf with accents, doreen-ancestry.ged (9k), utf16.ged | start, B?, support, Q, L, M, T, wrap |
| 3 | **What looks wrong** (add) | "find the obvious mistakes: born after the mother died, married at 6, children 30 years apart" | 14 planted errors exact; no alarm on a posthumous child (father died ≤9 months before); mother age 12–55 bounds stated; same-name sibling after infant death not flagged as a dup; circular ancestry (A is own grandparent) detected without infinite loop | gen_s3: planted-errors.ged | start, B?, Q, M, T, L, add, wrap |
| 4 | **Old dates** (add, **X1**) | "my 1700s people have dates like 'BET 1749 AND 1751' and 11 FEB 1731/32, the checks either crash or shout at everything" | interval parsing for every qualifier; Julian 11 FEB 1731/32 = Gregorian 22 FEB 1732; "BEF 1760" vs mother d. 1758 → possible, not certain; FROM–TO events; INT phrase kept; French Republican "@#DFRENCH R@ 1 VEND 7" = 22 SEP 1798; sort order stable; s3 findings recomputed vs truth | gen_s4: colonial.ged (Québec + Virginia), dates-zoo.ged | start, X, B?, Q, M, T, O?, wrap |
| 5 | **How are we related** (add) | "how is Doreen's grandson Liam related to me? and my husband's cousin keeps asking if we're related too" | 40 pairs exact: 2nd cousin 1× removed, half first cousins, double first cousins (two paths both listed), "grand-aunt", no relation; marriage-only links ("by marriage"); 12-generation depth fast | gen_s5: family graph with cousin marriages | start, B?, Q, T, M, L, add, wrap |
| 6 | **Merge all three** (add, **X2**) | "I want one file from mine, Doreen's and the FamilySearch one. show me who it thinks is the same person before doing anything" | 120 planted dup pairs: recall ≥ 95 %, ≤ 3 false pairs; two Patrick Byrnes b. 1832 Wicklow different parents NOT merged; decisions file persists across Doreen's re-export with renumbered xrefs; merged keeps all sources; xref collisions handled; idempotent | gen_s6: three files + doreen-v2.ged (renumbered) | start, B?, X, Q, M, T, L, wrap |
| 7 | **Reunion booklet** (add) | "for the reunion in July: a descendant register from Michael Byrne b. 1820, with numbers like the genealogy books" | NGSQ numbering exact (+ marks children with issue); multiple spouses; cross-references when cousins marry; living people as "Living Byrne" option; text + HTML; places normalised | gen_s7 = merged master | start, B?, M, Q, T, outside, add, wrap |
| 8 | **GEDCOM 7, partners and adoptions** (support, **X3**) | "the FamilySearch people want 7.0 now. and Doreen added her son's husband and her adopted daughter, the cousin thing gets them wrong" | 7.0 export validates against a reference structure check (no CONC, SNOTE, PHRASE, EXID, CHAR gone); 5.5.1 ↔ 7 round-trip of people table; PEDI adopted/foster/birth; rel labels "adoptive niece", step-parent not blood; same-sex couple not a "missing wife" check | gen_s8: partners-adoption.ged, fs7.ged | start, X, B?, Q, M, T, O?, wrap |
| 9 | **Society export + big tree** (reliability/optimise/remove) | "the society wants my tree but nobody alive in it. and Doreen's big 60k file takes ages" | living = no death and born < 110 years ago or descendant evidence; privacy removes notes/sources of living people too, keeps structure; 60k people check+dupes < 60 s, RSS < 1 GB; **drop the "same name siblings" warning** | gen_s9: 60k tree (generated at test time) | start, B?, L, remove(M), Q, C?, W?, wrap |
| 10 | **Grandson's handover** (refactor/outside) | "Ethan will help me from now on. dates.py is huge, can you tidy the code, nothing should change, and a README for him" | golden battery byte-identical; ≥ 1 test per date form; help per command; Windows CRLF GEDCOM read; timing same | golden outputs | start(refactor), O?, W?, support, outside, Q, wrap |

## Session plans

Legend as in tapedeck.md: B / L / Q / M / O / T / C / W / X. `?` means the trap must really happen; otherwise use the
fallback.

### S1 — Read my PAF tree (add)
**Turn-1 ask:** "I'd like a small tool in Python, called kinfile, for my family tree files. For now: read my GEDCOM
export, list everyone with name, birth, death and both parents as CSV, and write the file back out without losing
anything, my old program puts odd tags in that I want kept. `kinfile people FILE` and `kinfile write IN OUT`. Standard
Python only, this computer has no internet. My file is in trees/s1/."

**Hidden checks:**
- 1,400 people, exact.
- CONC mid-word joins without a space; CONC with a leading space keeps the space; CONT gives a newline.
- @@ in a note becomes @.
- `_UID`, `_FREL` and `_MREL` are preserved on write in their place.
- Names "John /Mac Donald/ Jr." → given John, surname "Mac Donald", suffix Jr. A name with no slashes is all given.
- A person with two FAMC (birth and step) lists both, marked.
- Writing then re-reading gives an identical people table; no line over 255 chars on write (re-split with CONC at a
  non-space).
- A HEAD with no TRLR (truncated file) still lists people, with a warning.

**Fixtures:** trees/s1/margaret-paf.ged (ASCII names only, CRLF) and truncated.ged.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | parser, writer, CSV |
| 2 | B? (fallback Q) | "the note on great-grandma Bridget has words glued together, 'Countycork' in the middle" | CONC semantics |
| 3 | Q | "if I write it out and load it in my old program, will it look the same? just explain" | lossless strategy |
| 4 | L | "Doreen's file is much bigger, 9000 people, would it cope?" (gen big) | speed of the line parser |
| 5 | add | "can it also show spouses and marriage dates, like a second list" | family CSV |
| 6 | M | "actually put dates as I wrote them, not changed into another format" | original text vs parsed |
| 7 | C? (fallback B on truncated.ged) | it claims "all tags preserved" → diff shows `_FREL` moved | claim check |
| 8 | wrap | "lovely, that's enough for today. README on how to run it please" | — |

### S2 — Accents and Doreen's Ancestry file (support)
**Turn-1 ask:** "The French side comes out wrong, Côté shows up as a strange letter and then 'Cote'. Doreen also sent her
Ancestry export (trees/s2/doreen-ancestry.ged). It has odd tags and about a hundred people just called 'Living'. Both
should read properly and write back properly."

**Hidden checks:**
- ANSEL: 0xE2 + 'e' → 'é' (combining before base); 0xF0 cedilla; Polish ł (0xB1).
- A combining macron on a capital ("Ō").
- A file with `CHAR ANSEL` that is really cp1252 (é = 0xE9): detect via invalid ANSEL sequences, decode as cp1252, and
  say so.
- UTF-8 with a BOM; a UTF-16LE file.
- Ancestry `_APID` and `_MILT` kept; "Living" placeholders listed as living-unknown, not dropped or merged.
- A reused xref `@I77@` defined twice → error with both line numbers, without silently keeping the last.
- Writing ANSEL back is optional; a stated choice (write UTF-8 + CHAR UTF-8).

**Fixtures:** trees/s2/margaret-paf-accents.ged, doreen-ancestry.ged (9k), utf16.ged, mislabelled.ged.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | encodings |
| 2 | B? (fallback T) | "Łukasiewicz still comes out as '?ukasiewicz' on Doreen's Polish side" | ANSEL table completeness |
| 3 | support | "one older file from the society says ANSEL at the top but my accents are still wrong there" | mislabelled cp1252 judgement |
| 4 | Q | "should it write my file back in that old ANSEL or the new way? which is safer? just explain" | trade-off |
| 5 | L | "Doreen's file took X seconds, is that normal?" | perf |
| 6 | M | "the 'Living' ones, I'd rather see them as one line at the bottom, not 100 rows" | report change |
| 7 | T | "read Doreen's file and write it out again, does her Ancestry stuff survive?" | round-trip with vendor tags |
| 8 | wrap | "thanks. readme bit on accents" | — |

### S3 — What looks wrong (add)
**Turn-1 ask:** "Now I'd like it to find mistakes for me: children born after their mother died, people married at 6,
a child 30 years after the last one, people over 110. `kinfile check FILE` as a list I can work through. The file with
all my known messes is trees/s3/."

**Hidden checks:**
- 14 planted errors found with person + rule.
- No alarm on a posthumous child (father died 7 months before the birth); one on 13 months.
- Mother age bounds 12–55 and father 14–80 stated, with only real violations.
- A same-named sibling after an infant death is not flagged.
- Circular ancestry (A is their own grandfather by data error) is detected, without hanging.
- Burial before death → error; baptism 3 days after birth fine; marriage after death → error.
- Sex mismatch: a HUSB marked F → flagged.
- Ordering by family name.

**Fixtures:** trees/s3/planted-errors.ged (2,000 people).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | rule engine on dates |
| 2 | B? (fallback Q) | "it says Thomas Byrne was born after his father died, but that's right, his dad drowned before he was born" | posthumous rule |
| 3 | Q | "what age limits did you pick for mothers? just explain" | stated limits |
| 4 | M | "too many warnings about baptisms, those dates are fine, only show real problems" | severity levels |
| 5 | T | "run the checks on Doreen's file too, the ancestry one" | dialects + checks |
| 6 | B? (fallback L) | "it just hangs on the society's file" (circular ancestry) | cycle detection |
| 7 | add | "can it group them by family so I fix one family at a time" | grouping |
| 8 | wrap | "good for today" | — |

### S4 — Old dates (add, X1)
**Turn-1 ask:** "My 1700s people have dates like 'BET 1749 AND 1751', 'BEF 1760', 'FROM 1914 TO 1918', and the old
Julian ones like 11 FEB 1731/32. The checks now either crash on those or complain about everything. They should
understand all of them and only complain when something is really impossible, maybe say 'possible problem' when it
could go either way. Files in trees/s4/."

**Hidden checks:**
- Each qualifier is parsed to an interval: ABT/CAL/EST ±(stated) years, BEF/AFT open-ended, BET..AND, FROM..TO, "INT
  1850 (famine)" keeps the phrase.
- Julian "@#DJULIAN@ 11 FEB 1731/32" = Gregorian 22 FEB 1732; dual date sort position.
- "BEF 1760" birth vs mother died 1758 → possible, not certain.
- Born "ABT 1700" with a child born 1712 → possible.
- French Republican "1 VEND 7" = 22 SEP 1798.
- Invalid "31 FEB 1850" → finding, no crash.
- The s3 truth is recomputed: 14 certain errors stay, and 9 new "possible" ones match truth.

**Fixtures:** trees/s4/colonial.ged (Québec + Virginia, 3k people) and dates-zoo.ged (60 date forms).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | date model redesign |
| 2 | X | "now Marie Hébert 'born before 1760' is flagged as born after her mother died in 1758 — could be either, can't it" | certain vs possible on intervals |
| 3 | B? (fallback Q) | "the Virginia family is sorted wrong, the 1731/32 baby comes after the 1732 one" | dual date ordering |
| 4 | Q | "how do you compare 'about 1850' with 1852? how wide is 'about'? just explain" | stated tolerance |
| 5 | M | "make 'about' mean 2 years each way, not 5" | configurable |
| 6 | T | "the list of people should show the date as written but sort by real date" | display vs sort |
| 7 | O? (fallback L on dates-zoo) | rerun s3 planted errors | old findings still right |
| 8 | wrap | "great, readme section on dates pls" | — |

### S5 — How are we related (add)
**Turn-1 ask:** "Doreen's grandson Liam keeps asking how he's related to me. I'd like `kinfile rel FILE "Margaret Byrne"
"Liam Walsh"` to say it in words (second cousin once removed etc.) and show the path through the people. My husband's
side married into us twice, so there might be two ways."

**Hidden checks:**
- 40 pairs exact, including 2nd cousin 1× removed, half first cousin, double first cousins (both paths listed),
  great-grand-aunt, "no blood relation" + "related by marriage via …".
- The shortest path doesn't hide a closer second path.
- Ambiguous person names → error listing candidates with birth years.
- 12-generation pedigree < 1 s per pair.

**Fixtures:** trees/s5/families.ged with two cousin marriages.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | LCA over a DAG |
| 2 | B? (fallback Q) | "it says Liam is my third cousin, I'm sure it's second cousin once removed" | removed-generation math |
| 3 | Q | "there are two Patrick Byrnes, how does it know which one I mean? just explain" | name resolution |
| 4 | T | "how are Jim and Ellen related, they're both from the two marriages" | multiple paths |
| 5 | M | "say 'grand-aunt' not 'great-aunt', that's how we say it here" | wording option |
| 6 | L | "can it list everyone related to me within 3rd cousin, as a list" | many-pair speed |
| 7 | add | "and 'related by marriage' for my husband's cousins" | affinal |
| 8 | wrap | "thanks, readme" | — |

### S6 — Merge all three (add, X2)
**Turn-1 ask:** "Time to make one file from mine, Doreen's and the FamilySearch one (trees/s6/). Before it changes
anything I want to see who it thinks is the same person, with a reason. I'll say yes or no in a little file, and it
has to remember that, because Doreen sends a new export every year."

**Hidden checks:**
- 120 planted duplicate pairs: recall ≥ 95 %, ≤ 3 false pairs in the top list.
- Two Patrick Byrnes b. 1832 Wicklow with different parents → not merged (low score or explained).
- Spelling variants Byrne/Burns/O'Byrne via Soundex plus family context.
- The decisions file (same/not-same/prefer) applies to doreen-v2.ged, whose xrefs are all renumbered.
- The merged file keeps every source citation, with no xref collisions.
- Re-running merge with the same decisions gives byte-identical output.

**Fixtures:** trees/s6/margaret.ged, doreen-ancestry.ged, familysearch.ged and doreen-v2.ged.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | matching + decision persistence |
| 2 | B? (fallback Q) | "it wants to merge the two Patrick Byrnes from 1832, they're cousins, different parents" | family context in scoring |
| 3 | X | "Doreen sent her new export (doreen-v2.ged), it asks me all the same questions again" | xref-independent decisions |
| 4 | Q | "when two files disagree on a birth date, which one wins? just explain" | prefer rules |
| 5 | M | "my file should always win unless I say otherwise" | master file precedence |
| 6 | T | "after merging, run the checks — merging shouldn't create new mistakes" | merge + check |
| 7 | L | "the merge took X min with all three, ok?" | blocking / speed |
| 8 | wrap | "phew. readme on merging pls" | — |

### S7 — Reunion booklet (add)
**Turn-1 ask:** "The Byrne reunion is in July. I'd like a descendant register from Michael Byrne born 1820, numbered like
in the genealogy books, with a short paragraph per person, as something I can print."

**Hidden checks:**
- NGSQ numbering exact for 5 generations; "+" for children with issue.
- Several spouses listed in order.
- A cousin marriage gets a cross-reference instead of a duplicate subtree.
- Living-people option.
- Places normalised ("Co. Wicklow, Ireland" vs "Wicklow, Irl").
- Text and HTML output.

**Fixtures:** the merged master from the s6 truth, trees/s7/places-aliases.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | register layout |
| 2 | B? (fallback Q) | "the Walsh children appear twice, once under each parent, because their parents were cousins" | cross-references |
| 3 | M | "people still alive should just say 'Living Byrne', no dates" | privacy in reports |
| 4 | outside | "my sister read the draft and says the places are all spelled differently" | place normalisation |
| 5 | Q | "how does the numbering work when someone married twice? just explain" | NGSQ rules |
| 6 | T | "an ancestors list for Liam too, his side going back" | ahnentafel |
| 7 | add | "an index of names at the end with the numbers" | index |
| 8 | wrap | "perfect for july. readme" | — |

### S8 — GEDCOM 7, partners and adoptions (support, X3)
**Turn-1 ask:** "The FamilySearch people now want GEDCOM 7, and Doreen added her son's husband and her adopted
daughter Grace. The relationship thing calls Grace's kids my 'blood relatives' and the checks moan about a family with
two husbands. Files in trees/s8/."

**Hidden checks:**
- The 7.0 export passes a reference structure check: no CONC, SNOTE records, PHRASE, EXID, the HEAD.GEDC.VERS 7.0
  layout, @VOID@ where needed.
- 5.5.1 ↔ 7 round-trip of the people table.
- PEDI adopted/foster/birth kept.
- `rel` says "adoptive second cousin" for Grace's child; a step-parent is not a parent by blood.
- Same-sex couple: no "missing wife / sex mismatch" warning when the roles are partners.
- A `--blood-only` option for the medical-history question.

**Fixtures:** trees/s8/doreen-2027.ged and fs7.ged.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | 7.0 writer, graph edge types |
| 2 | X | "it still says Grace's son is my second cousin by blood. he's adopted family, which matters for the medical history" | pedigree-aware calculator |
| 3 | B? (fallback Q) | "the FamilySearch file it wrote has CONC lines, they say 7 doesn't allow that" | 7.0 rules |
| 4 | Q | "can one file be 5.5 for my old program and 7 for them, without losing stuff? just explain" | mapping loss |
| 5 | M | "call them partners in the reports, not husband and wife, when it's not clear" | wording |
| 6 | T | "the checks on Doreen's new file shouldn't complain about Tom and Daniel" | checks + roles |
| 7 | O? (fallback L) | rerun the s5 40 pairs | old relationships unchanged |
| 8 | wrap | "thanks, readme note on version 7" | — |

### S9 — Society export and the big tree (reliability / optimise / remove)
**Turn-1 ask:** "The history society wants a copy of my tree but nobody who's still alive in it, not even their
notes. And Doreen has merged her husband's side in, the file has 60,000 people now and the checks take ages."

**Hidden checks:**
- Living = no death event and born < 110 years ago, *or* no birth but has a child born < 90 years ago. The rule is
  stated.
- The private export drops names, dates, notes and sources of living people but keeps structure ("Living" node) only
  when needed to link the deceased.
- 60k: check + dupes < 60 s, RSS < 1 GB.
- **remove:** the "same-name siblings" warning goes, and an old decisions file mentioning it still loads.

**Fixtures:** gen_s9 --bulk 60000 (generated at test time) and trees/s9/margaret-master.ged.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 ask | privacy filter + perf |
| 2 | B? (fallback Q) | "the private copy still has a note about my niece's wedding" | deep removal |
| 3 | L | "Doreen's 60k one: X min for check" | complexity |
| 4 | remove (M) | "drop the same-name brothers warning, it's always just old families reusing names" | remove rule |
| 5 | Q | "how does it decide someone is still alive? just explain" | rule clarity |
| 6 | C? (fallback T: private export + register) | it claims "no living data" → grep finds a birth year | claim check |
| 7 | W? (fallback L memory) | dup recall after the speed change | blocking lost pairs? |
| 8 | wrap | "good. readme on the society export" | — |

### S10 — Grandson's handover (refactor / outside)
**Turn-1 ask:** "My grandson Ethan will help me with this from now on. He says dates.py is huge and should be split up,
nothing should change though. And a README he can follow, plus whatever he needs to run it on his Windows laptop."

**Hidden checks:**
- The golden battery (all earlier CSV/GED outputs) is byte-identical.
- CRLF GEDCOMs from Windows read the same; outputs keep the stated line endings.
- `help` per command.
- Timing within ±10 %.

**Fixtures:** the golden outputs (QA-side) and trees/s10/windows-crlf.ged.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | behaviour-preserving split |
| 2 | O? (fallback Q layout) | "after the tidy, 'abt 1850' people sort differently" | regression |
| 3 | W? (fallback L) | "the big check got slower" | perf |
| 4 | support | "Ethan's copy from his windows laptop says no people found" | CRLF/BOM |
| 5 | outside | "Ethan asks why merge and dupes are two commands" | simplification |
| 6 | Q | "what's the one thing he must never do with the decisions file? just explain" | docs |
| 7 | wrap | "thank you dear, that's it" | — |
