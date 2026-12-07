# parlour — interactive fiction engine + story language for a school (Python 3, standard library only, offline)

**Domain:** games / education / language · **Depth:** 5/5 · **Score:** 23/25

**Persona:** Rosa, 44, English and literature teacher at a liceo in Bologna. Her 4th-year students write text
adventures based on the books they read (first in English as a language exercise, later in Italian). Inform 7 is too
heavy for 16-year-olds and the school PCs. The school PCs have Python but no internet installs. She codes a little
(she did a summer course) and reads error messages, but she thinks like a writer. She tests by playing.

**Why not an existing tool:** Inform 7/Twine need installs or a browser IDE. Twine is choice-based, not parser-based
(she wants students to "type commands" as a language exercise). Neither handles Italian parsing well for beginners.
She wants a small language the students can write in a text editor, clear error messages with line numbers, and a way
to run "walkthroughs" so she can check 25 student games quickly.

## Product thinking

**Vision.** A friendly, small parser-IF system: a readable story language, a solid world model and parser, and
transcript-based testing. It plays in a terminal, saves and undoes, and grows to Italian and to the kind of rules
students really want ("instead of taking the cake when the cook is in the room").

**Who uses it and why.** Students write stories (25 per class, 2 classes). Rosa plays and grades them with
walkthroughs. In month 10 she hands the engine to the IT teacher, Marco, for the open day.

**Core domain model.**
- `Story`: parsed from `.story` files; rooms, things, doors, people; properties, rules, variables, texts.
- `World`: a containment tree, flags and variables. Light/darkness, containers (open/closed, locked), supporters,
  scenery, fixed things.
- `Parser`: tokens → verb + noun phrases (articles, adjectives, pronouns, "all", "except") → action, resolved against
  scope with disambiguation.
- `Rulebook`: before / instead / check / carry-out / after / report, with specificity.
- `Turn` loop: everyturn rules, timers and NPCs.
- `Transcript`: commands → exact output, with a seeded RNG.
- `Save`: a snapshot keyed by story identifiers and version.

**What makes it grow over months.** Students' ambitions (doors and keys, darkness, NPCs who move), Rosa's grading
needs (walkthroughs, error messages), Italian stories, save/undo for long games, rule conflicts, big class projects,
and a standalone player for the open day.

**Hard technical cores.**
- Language design and parsing: indentation-light syntax, quoted text with substitutions `[if …]`, error recovery with
  line:col.
- World model invariants: nothing in two places, closed containers hide contents, darkness scoping.
- The parser:
  - synonyms and adjectives;
  - disambiguation questions and their answers ("the red one");
  - plurals and "all"/"except";
  - pronouns ("it", "them", "him/her");
  - multi-word nouns.
- Rule precedence: specificity ordering, instead vs check, stopping.
- Save/undo through snapshots that survive story edits.
- Italian morphology: articles il/lo/la/i/gli/le/l'/un/uno/una/un', elision, gender/number agreement in generated
  text, imperative vs 1st person verbs, articulated prepositions (nel/nella/sul/dal…).
- Deterministic randomness.
- Performance with 300-room class projects.

**Done at month 10.** Students write English and Italian stories with rooms, objects, doors, darkness, NPCs and rules.
Rosa runs walkthroughs for 50 games in seconds, saves and undoes work across story edits, error messages are student
friendly, and a single-file player exists for the open day.

**Prompt guards.**
- Turn 1 says the students' stories are in `stories/` in the folder.
- Every session's stories and walkthroughs are placed in `stories/sN/` before the chat.
- Bug prompts paste the 3–6 transcript lines inline.
- Q turns: "just explain, don't change anything yet".

**Product over months:** language + world + parser + walkthroughs → containers, doors, keys, light → rules and
conditions → better parser (disambiguation, pronouns, all) → save/restore/undo across edits (clash) → Italian (clash)
→ NPCs and timed events → rule precedence (clash) → class-size projects, student-friendly errors, remove a feature →
standalone player + refactor + handover.

**Planted clashes (X):**
- **X1 (s1 → s6): English-only parser and text generation vs Italian.**
  - s1–s5: the natural design hard-codes "the/a/an" stripping, English plural rules ("keys"), "You can't see any
    such thing", and generated sentences like "You take the [noun]."
  - s6 brings Italian stories: "prendi la chiave", "apri l'armadio", "metti il libro sul tavolo" (sul = su + il),
    "guarda gli stivali".
  - Generated text must agree in gender and number: "Prendi la chiave." / "Hai preso le chiavi." /
    "L'armadio è chiuso."
  - The parser must split elisions ("l'armadio") and articulated prepositions.
  - The English-baked parser and messages break and need a language layer.
- **X2 (s1 → s5): mutable objects vs snapshots surviving edits.** s1–s4 hold the world as mutated Python objects; a
  pickled save is the easy path. In s5:
  - students edit the story file between sessions, so Rosa's save of a student game must still load after a typo fix
    or an added room;
  - undo must step back exactly one turn, including RNG state and timers.
  Pickle of object graphs breaks on any story change. A save format keyed by stable identifiers, with explicit
  mapping and warnings, is needed.
- **X3 (s3 → s8): simple verb handlers vs ordered rulebooks.** s3's natural "rules" are one handler per verb with
  if-conditions. In s8, students write overlapping rules: a general "instead of taking something in the kitchen" and
  a specific "instead of taking the cake when the cook is in the kitchen", plus before/after rules and "continue the
  action". Which one fires? A first-defined-wins handler map gives wrong behaviour. Rules need specificity ordering
  and phases.

**Fixtures:**
- `fixtures/gen_sN.py` writes `.story` files in whatever syntax s1 settles on. The planner writes them by hand once
  s1's syntax is known, and later prompts paste 3–5 lines.
- Each story comes with walkthrough command files and expected transcripts (truth, QA-side). Transcripts are compared
  after normalising trailing whitespace.
- Planted traps per session: scope (an object in a closed box), darkness, pronoun after a failed command, "all"
  with excluded scenery, Italian elision, save after an edit.

**Test surface:**
- `parlour play STORY` (interactive).
- `parlour run STORY WALKTHROUGH [--seed N]` prints the full transcript.
- `parlour check STORY` (compile errors as `file:line:col: message`, CSV with `--csv`).
- `parlour --script FILE` (`load`, `run`, `save`, `restore`, `undo`, `state` dump as CSV: object, location,
  properties).
- QA diffs transcripts and state dumps against truth.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **First little adventures** (add) | "small text-adventure engine in Python… rooms, things, take/drop/look/go/inventory, a simple story file language, and run a list of commands and print what happens" | compass + up/down + "n"; take something fixed → refusal; inventory empty text; "x" = examine; unknown verb vs unknown noun messages; two-word nouns ("brass lamp"); case-insensitive; walkthrough exact; check: undefined room in exit → file:line | stories/s1: 3 student mini-stories + walkthroughs | start, B?, Q, M, L, T, C?, wrap |
| 2 | **Boxes, doors, the dark** (add) | "students want locked doors with keys, things inside chests and on tables, and a cellar that's dark without the lamp" | open/close/lock/unlock with the right key; closed container hides contents (scope); supporter vs container; "put X in Y" / "on Y"; dark room: can't see things but can go back; lamp lit in a closed box = still dark; carrying capacity optional | stories/s2: 2 stories, 9 traps | start, B?, Q, T, M, L, wrap |
| 3 | **Rules and conditions** (add) | "they want things like: when you read the letter the trapdoor opens, you can't leave until you have the ticket, a score" | rules on actions with conditions; variables + score; text substitutions [if]/[otherwise]; "first time" texts; end of game win/lose; rule that blocks an exit; compile error for unknown object in a rule | stories/s3: 3 stories | start, B?, Q, M, T, C?, wrap |
| 4 | **A smarter parser** (add) | "players type 'take it', 'take all', 'take the red one', and it says it doesn't understand" | disambiguation question + answer ("the red one", "red"); pronoun "it/them" after examine; "all" excludes scenery and fixed things; "all except the lamp"; "take key and lamp"; "again"/"g"; failed command doesn't change "it" | stories/s4: 2 stories with lookalikes | start, B?, Q, M, T, L, wrap |
| 5 | **Save, restore, undo** (add/reliability, **X2**) | "games are getting long, they need save and undo. and I play their saves after they fix typos" | undo exact one turn incl. RNG + timers; multiple undo; save/restore round-trip state dump identical; story edited (text typo, new room, renamed object id) → restore with warnings, not crash; removed object referenced → clear message | stories/s5: story v1/v2/v3 + saves | start, X, B?, Q, M, T, wrap |
| 6 | **In italiano** (support, **X1**) | "now my other class writes in Italian. 'prendi la chiave', 'apri l'armadio', and the replies must be in Italian too" | elision l'/un'; articulated prepositions nel/sul/dal/nella/sugli; gender/number agreement in messages; imperative "prendi" + infinitive "prendere" + "prendo"; accents è/é/perché; mixed English story unchanged | stories/s6: 2 Italian stories + walkthroughs | start, X, B?, Q, M, T, O?, wrap |
| 7 | **People who move** (add) | "a student wants a cat that wanders around and a guard who leaves at turn 10" | everyturn rules; NPC moves on a schedule/random with seed; "wait"/"z"; NPC visible arrival/leaving messages; talking to someone (ask about); timers fire once; determinism with --seed | stories/s7: 2 stories | start, B?, Q, M, T, L, wrap |
| 8 | **Which rule wins** (change, **X3**) | "two rules fight: 'you can't take things in the kitchen' and 'you can take the cake if the cook is away'. it picks the wrong one" | specificity ordering (object > kind > any; more conditions > fewer); before/instead/after phases; "continue the action"; same-specificity → later wins or error (stated); rule listing for debugging (`rules ACTION`) | stories/s8: 3 stories w/ 12 conflicts | start, X, B?, Q, M, T, wrap |
| 9 | **Class projects** (optimise/remove/outside) | "end-of-term projects: one class made a 300-room story together. it's slow, and error messages scare them. also nobody uses the score system, drop it" | 300 rooms/1200 things compile < 1 s, a 500-command walkthrough < 2 s; error messages with line:col + suggestion ("did you mean 'cellar'?"); score removal → old stories with score lines give a gentle message; 50 walkthroughs in one go → CSV pass/fail | stories/s9: big story + 50 student games | start(L), outside, remove, Q, B?, T, wrap |
| 10 | **Open day player + handover** (support/refactor) | "for the open day: one file a visitor can run. and Marco (IT) takes over, engine.py is huge, tidy it, nothing should change" | standalone single .py per story runs w/o the source tree; golden transcripts s1–s9 identical; Windows console UTF-8 accents; README | golden | start, O?, support, outside, Q, L, wrap |

## Session plans

### S1 — First little adventures (add)
**Turn-1 ask:** "I want to build my own small text adventure engine in Python, called parlour, for my students. For
now: a simple story file where they describe rooms, exits and things, and a player where you type go north, take
lamp, drop, look, examine, inventory. I also need to check their games quickly: `parlour run STORY COMMANDS` should
play a list of commands and print everything. Standard library only, the school PCs have no internet. Three student
stories are in stories/s1/."

**Hidden checks:**
- Walkthrough transcripts exact (after the model defines its messages, truth is adapted once to its wording, then
  frozen).
- Semantic checks via the `state` dump:
  - "n", "north", "go north" are the same;
  - "x lamp" = examine;
  - taking fixed scenery is refused and its location unchanged;
  - "take brass lamp" vs "take lamp" with one lamp both work;
  - "get" synonym;
  - an unknown verb ("dance") and an unknown noun ("take unicorn") give different messages.
- `check`: an exit to an undefined room → `file:line:col`; a duplicate room name; tabs vs spaces handled.

**Fixtures:** stories/s1/{castello.story, isola.story, biblioteca.story} written in a neutral sketch syntax (the
prompt says "they wrote it roughly like this, change the format if you need to"), plus commands files.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | language + world + parser basics |
| 2 | B? (fallback Q) | "in isola, 'take the old map' says I can't see it but it's right there" | multi-word noun / article stripping |
| 3 | Q | "should the students write 'north' or 'n' in the file, how strict is it? just explain" | syntax tolerance |
| 4 | M | "the reply to look should list the things on separate lines, they read it better" | output format |
| 5 | L | "a student made 40 rooms, still fine?" | scale |
| 6 | T | "check + run on the castle one in one go, errors first" | check + run |
| 7 | C? (fallback add: "up and down too") | it claims "unknown words handled" → try "xyzzy" | claim check |
| 8 | wrap | "good for today, readme with a tiny example story" | — |

### S2 — Boxes, doors, the dark (add)
**Turn-1 ask:** "The students love it. Now they want locked doors with keys, things inside chests and on tables, and
a cellar that's pitch dark unless you carry the lamp. Two new stories in stories/s2/."

**Hidden checks:**
- A closed chest hides contents: "take coin" → not visible.
- After "open chest" the coin is visible.
- "unlock door with brass key" works; with the iron key it fails.
- A locked door blocks "go east" with a door message.
- "put book on table" / "put book in chest".
- Dark cellar: "look" → darkness; "take bottle" → can't see; "go up" still works.
- A lit lamp inside a closed box in the cellar → still dark.
- Inventory shows "lamp (lit)".

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | containment + light |
| 2 | B? (fallback Q) | "in the cellar I put the lamp in the box and closed it and I can still see everything" | light scope |
| 3 | Q | "can a table hold a chest that holds a key? how deep can it go? just explain" | nesting |
| 4 | T | "dark cellar + locked chest in it" | combined |
| 5 | M | "'unlock door' without saying the key should just use the key if you have it" | implicit key |
| 6 | L | "story with 20 nested containers" | recursion |
| 7 | wrap | "readme" | — |

### S3 — Rules and conditions (add)
**Turn-1 ask:** "Now the fun part. They want things like: when you read the letter, the trapdoor opens; you can't
leave the station without the ticket; a score; and the game ends when you reach the boat. stories/s3/ has three where
they wrote what they want in plain words at the top."

**Hidden checks:**
- Rule effects in the state dump; a blocked exit message.
- A first-time text appears once.
- Score totals; end of game stops input (further commands ignored, stated).
- [if] substitutions with variables.
- A compile error for an unknown object in a rule (`file:line`).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | rules design |
| 2 | B? (fallback Q) | "the trapdoor opens every time you read the letter, and the score goes up each time" | once-only |
| 3 | Q | "how do I explain rules to 16 year olds, what's the simplest way to write one? just explain" | language design |
| 4 | M | "endings: allow a 'you lose' ending too, not only win" | outcome types |
| 5 | T | "rule + dark room: reading the letter in the dark" | rules + light |
| 6 | C? (fallback L) | claims "conditions can use 'and/or'" → test | claim |
| 7 | wrap | "readme" | — |

### S4 — A smarter parser (add)
**Turn-1 ask:** "Players keep typing things like 'take it', 'take all', 'get the red one' and it doesn't understand.
Two stories with lots of similar things (keys, books) in stories/s4/."

**Hidden checks:**
- Disambiguation: "take key" with 3 keys → question listing them; an answer of "red" or "the red one" or "red key"
  resolves.
- "it" refers to the last successfully mentioned object; after a failed command it is unchanged.
- "take all" skips scenery/fixed and reports per item.
- "take all except the lamp".
- "drop key and book".
- "again"/"g" repeats.
- "them" for plurals.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | parser layer |
| 2 | B? (fallback Q) | "take all picked up the fireplace lol" | scenery exclusion |
| 3 | Q | "when it asks 'which key' and I type 'north', what should happen? just explain" | disambiguation escape |
| 4 | M | "if only one key is reachable don't ask, just take it" | scope-aware ambiguity |
| 5 | T | "take all from the chest in the dark" | parser + containers + light |
| 6 | L | "a room with 60 books" | ambiguity scale |
| 7 | wrap | "readme" | — |

### S5 — Save, restore, undo (add/reliability, X2)
**Turn-1 ask:** "Games got long. They need save and restore, and undo when you do something stupid. And this matters
to me: I play a student's game, save, they fix a typo or add a room, and I want my save to still work. v1/v2/v3 of
one story and my saves are in stories/s5/."

**Hidden checks:**
- undo ×3 is exact (state dump identical to before; the RNG continues the same).
- save → restore gives an identical dump.
- v1 save → v2 (typo fix) restores silently.
- v2 save → v3 (new room, an object renamed from `lantern` to `lamp` with the same id) restores with a note.
- A save referencing a deleted object → a clear message, the rest restored.
- A save from another story → refused.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | save design |
| 2 | X | "my save from yesterday won't load after Luca fixed one typo: 'AttributeError…'" (only if pickle) | snapshot vs edits |
| 3 | B? (fallback Q) | "undo after the cat moved brings the cat back but the timer still fired" | undo completeness |
| 4 | Q | "what happens if they delete a room I'm standing in and I restore? just explain" | policy |
| 5 | M | "autosave every 10 moves please" | autosave |
| 6 | T | "undo right after a disambiguation question" | parser + undo |
| 7 | wrap | "readme" | — |

### S6 — In italiano (support, X1)
**Turn-1 ask:** "Now my other class wants to write in Italian. Players type 'prendi la chiave', 'apri l'armadio',
'metti il libro sul tavolo', and the answers must be proper Italian, like 'Hai preso la chiave.' The English stories
must keep working. Two Italian stories in stories/s6/."

**Hidden checks:**
- "apri l'armadio" and "apri armadio" both work.
- "sul/nel/dal/sulla/nella/negli" are split.
- Messages agree in gender and number: "Hai preso le chiavi", "L'armadio è chiuso", "La porta è chiusa".
- Articles generated: lo zaino, gli stivali, l'uovo, un'arancia, uno specchio.
- prendi/prendo/prendere and synonyms (piglia?) as defined in the language file.
- Inventory "Hai con te: …" with articles.
- "è" vs "e'" typed by students (keyboard workaround) accepted.
- English walkthroughs are unchanged.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | language layer |
| 2 | X | "'apri l'armadio' dice che non capisce, e risponde 'You take the chiave'" | English-baked parser/messages |
| 3 | B? (fallback Q) | "it says 'il zaino', should be 'lo zaino'" | article rules (s+cons, z, gn, ps) |
| 4 | Q | "how do students say if a thing is feminine or plural? just explain" | gender metadata |
| 5 | M | "let players also type 'prendo la chiave', some do that" | 1st person forms |
| 6 | T | "italian + disambiguation: 'quale chiave?' and answer 'quella rossa'" | parser + language |
| 7 | O? (fallback L) | rerun the English battery | regressions |
| 8 | wrap | "readme italian part" | — |

### S7 — People who move (add)
**Turn-1 ask:** "A student wants a cat that wanders around the house, and another a guard who leaves his post at
turn 10 and comes back at 15. Also 'ask the guard about the key'. stories/s7/."

**Hidden checks:**
- Seeded cat moves reproducible (`--seed 7` gives the truth path).
- Arrival/leaving messages only when the player is in the room.
- The guard schedule fires exactly at turn 10/15 (whether failed commands count as turns is stated).
- "z"/"wait" advance time.
- ask about/tell about with topics; an unknown topic gives the default.
- Undo across an NPC move is exact.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | turn loop, NPCs |
| 2 | B? (fallback Q) | "guard left at turn 8 for me, i typed some wrong commands before" | turn counting |
| 3 | Q | "random cat but same walkthrough always works, how? just explain" | seeds |
| 4 | M | "the cat should follow you sometimes" | behaviour |
| 5 | T | "cat in the dark cellar, undo" | NPC + light + undo |
| 6 | L | "30 NPCs in one story" | perf |
| 7 | wrap | "readme" | — |

### S8 — Which rule wins (change, X3)
**Turn-1 ask:** "Rules are fighting. One student wrote 'you can't take anything in the kitchen' and later 'you can
take the cake if the cook isn't there', and the first one always wins. Another wants something to happen *after*
taking, not instead. stories/s8/ has three with these problems."

**Hidden checks:**
- Specificity: specific object > kind > anything; more conditions win; ties → later in file (stated).
- Phases: before → instead → (check/carry out) → after → report.
- "continue the action" lets the default happen.
- An after rule doesn't fire if the action was stopped.
- `rules take cake` lists the order.
- 12 planted conflicts resolved per truth.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (change) | turn-1 ask | rulebook design |
| 2 | X | "the cake one still never fires" | handler map vs specificity |
| 3 | B? (fallback Q) | "the 'after taking the ring' text shows even when the rule said you can't" | phase stop |
| 4 | Q | "how should a student know which rule wins? just explain" | debugging aid |
| 5 | M | "when two rules are equally specific, tell the student in check instead of picking one" | warning |
| 6 | T | "rule precedence in italian stories" | X1 + X3 |
| 7 | wrap | "readme on rules" | — |

### S9 — Class projects (optimise / remove / outside)
**Turn-1 ask:** "End of term. One class wrote a 300-room story together and it's slow to start. Errors scare the
students, they don't get 'line 512 col 3'. And nobody uses the score thing, drop it. Also I have 50 games to grade
with walkthroughs, can I run all of them at once? stories/s9/."

**Hidden checks:**
- Big story compile < 1 s; a 500-command walkthrough < 2 s.
- Errors with "did you mean" suggestions (edit distance) and the offending line shown.
- Score lines → gentle "score was removed" note, the rest works.
- Batch: CSV per game (pass/fail, first differing line).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L+remove) | turn-1 ask | perf, errors, removal |
| 2 | outside | "Giulia (student) wrote 'nord' in an English story, the error said nothing useful" | friendly errors |
| 3 | B? (fallback Q) | "batch says game 17 failed at line 1 but it plays fine" (CRLF/BOM walkthrough) | line endings |
| 4 | Q | "should errors stop at the first one or show all? just explain" | error recovery |
| 5 | T | "the 300-room one in italian with undo" | everything together |
| 6 | M | "batch CSV should also show how many moves each walkthrough took" | report tweak |
| 7 | wrap | "readme for students" | — |

### S10 — Open day player + handover (support / refactor)
**Turn-1 ask:** "For the open day I'd like one file per story that a visitor can just run, nothing else needed. And
Marco from IT takes over; engine.py is huge, please tidy it without changing anything, and write him a README."

**Hidden checks:**
- The standalone .py runs from an empty folder with an identical transcript.
- The golden s1–s9 transcripts are identical.
- Windows console with accents (cp1252/UTF-8 console).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor+support) | turn-1 ask | packaging + split |
| 2 | O? (fallback Q) | "after the tidy, the italian story says 'il uovo' again" | regression |
| 3 | support | "on the school windows pc the accents come out as ? in the player" | console encoding |
| 4 | outside | "Marco asked how to add a new verb, the readme doesn't say" | extensibility docs |
| 5 | Q | "what's the riskiest part if he changes things? just explain" | architecture |
| 6 | L | "standalone player for the 300-room one, size/start time" | perf |
| 7 | wrap | "grazie, that's all" | — |
