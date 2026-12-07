# parlour — interactive fiction engine + story language for a school (Python 3.12, pytest, pydantic save files from s5, FastAPI grading page from s9, offline)

**Domain:** games / education / language · **Depth:** 5/5 · **Score:** 23/25

**Persona:** Rosa, 44, computer science teacher at a liceo scientifico (scienze applicate) in Bologna, Italy. With the
English and literature teacher she runs a project where 4th-year students write text adventures from the books they
read, first in English as a language exercise, later in Italian. Inform 7 is too heavy, and the school PCs have Python
but allow no installs. She teaches Python and knows it well, but parsers and language design are new to her.
Mid-career. She tests by playing as a student would and pushes back on anything a 16-year-old can't read.

**Why not an existing tool:** Inform 7/Twine need installs or a browser IDE. Twine is choice-based, not parser-based
(the students should type commands as a language exercise). Neither handles Italian parsing well for beginners.
She wants a small language the students can write in a text editor, clear error messages with line numbers, and a way
to run walkthroughs so 25 student games can be checked quickly.

## Stack

**Language / toolchain:** Python 3.12, a project `.venv`, `pyproject.toml` with a `parlour` console script. Tests
with pytest (`python -m pytest -p no:cacheprovider`). Language files (verbs, synonyms, articles) are TOML read with
the standard `tomllib`.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| pytest 8 | transcript and parser tests, parametrised over the walkthroughs | wheels in `vendor/wheels/` | s1 |
| pydantic 2 | versioned save-file schema (JSON): validation with readable errors, `format_version`, upgrade of old saves | wheels | s5 |
| FastAPI + uvicorn | s9 local grading page for 50 walkthroughs (127.0.0.1), JSON results for Marco's spreadsheet | wheels | s9 |
| Jinja2 | server-rendered grading table and per-game transcript diff | wheels | s9 |
| httpx | Starlette `TestClient` for the grading page and API tests | wheels | s9 |

**Kept hand-written (the measurable core):** the story-language parser with error recovery and "did you mean", the
world model, the command parser (scope, disambiguation, pronouns, all/except), the rulebooks and specificity order,
Italian morphology and agreement, the turn loop, NPC scheduling and the seeded RNG use, save/undo snapshot logic.
No Lark/PLY, no spaCy/NLTK, no existing IF library. Rosa's reason (s1): she wants to be able to explain every part to
her colleagues and the students.

**System libraries (pkg-config):** none.

**Vendoring:** Python recipe (see README, "Stacks and offline dependencies"): `requirements.in` → pinned `requirements.txt` (`uv pip compile
--python-version 3.12`), wheels via `pip download --no-deps --only-binary=:all:` into `vendor/wheels/`; on the
school PC `python3 -m venv .venv && .venv/bin/pip install --no-index --find-links vendor/wheels -r requirements.txt`.
`vendor/`, `.venv/`, `.pytest_cache/`, `dist/` are gitignored; `requirements.in` / `requirements.txt` are tracked.

**Growth set:** s1 vendors pytest only. s5: tester vendors pydantic (+ pydantic-core, annotated-types,
typing-extensions) (Rosa tells the model it was added, for the save files). s9: tester vendors FastAPI, uvicorn,
Jinja2, httpx (she tells the model they were added, for a grades page).

**Size:** `vendor/wheels/` ≈ 1.5 MB in s1, ≈ 4 MB after s5, ≈ 9 MB after s9; `.venv` ≈ 60 MB; gitignored.
Tracked repo < 3 MB: stories and walkthroughs are small text files; the 300-room story and 50 student games of s9
are ≈ 0.7 MB of text (all stories ≈ 0.8 MB). The open-day `.pyz` players are build outputs in `dist/` (gitignored).

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | pytest, pydantic 2 (+ pydantic-core manylinux wheel), FastAPI/Starlette, uvicorn, Jinja2, httpx: all wheels, `pip install --no-index` |
| Run offline | PASS | a CLI engine and a grading page bound to 127.0.0.1; the s10 player is a stdlib-only `.pyz` |
| Assets obtainable | PASS | all stories written for this set (English 4B/4C, Italian 4A) in the students' sketch syntax with typos, tabs, mixed case and a CRLF file; s9 class project and 50 games generated |
| Testable objectively | PASS | semantic truth per command checkpoint (room, inventory, locations, variables, score, rule fired, Italian reply substrings, `check` line/col); exact transcripts frozen in-session after s1 defines the messages; the cat's seeded path frozen after the first accepted run |
| Size | PASS | stories < 1 MB in total, tracked |
| Growth | PASS | 10 sessions: engine → containers/light → rules → parser → saves → Italian → NPCs → rule precedence → class projects + grading page → open-day player |
| Vendored weight | PASS | ≈ 9 MB wheels by s9 |

**Fixes applied:**
- s5: Rosa cannot own saves before the save format exists; her saves are made with the session's build and QA
  derives broken.sav (and the foreign-story / extra-key saves) from them between turns. Turn-1 intent and check updated.
- s9: the grading-page escape check uses isola23 (the game with `<b>`/`&` in its text); the B? turn's game that fails at line 1
  but plays fine is isola29, whose walkthrough has a BOM and CRLF; isola17 stays a real failure.
- Fixtures: the stories are hand-written once in the sketch syntax (not per-session generators); size corrected.
- Session mix kept: s10 carries X4 (single-file player vs pydantic-core), so it is not a stamped refactor session.

## Assets

**Where the persona keeps it:** `stories/sN/` in the project folder (`.story` + `.commands` per student game), tracked.
**Asset set:** kept privately (not in this repo), ≈ 0.9 MB, 140 sample files + 9 truth files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| castello, isola, biblioteca (+ walkthroughs): undefined-room exit at line 21 col 5, duplicate room, duplicate names, two-word nouns | original, hand-written | 6 KB | s1 |
| cantina (dark cellar, locked door, wrong key, box with the lamp), museo (transparent case, torch, drawer) | original, hand-written | 5 KB | s2 |
| stazione (blocked exit, rule opens an exit, score, first-time text, endings, `[if]`, unknown object in a rule), faro, mercato (unwinnable) | original, hand-written | 6 KB | s3 |
| chiavi, libri (lookalike keys and books, scenery) | original, hand-written | 3 KB | s4 |
| scuola v1/v2/v3 (typo fix; lantern → lamp same id; chalk removed; room added) | original, hand-written | 3 KB | s5 |
| casa_nonna, mistero_villa (Italian: elision, articulated prepositions, agreement, verb forms, accents) | original, hand-written | 5 KB | s6 |
| gatto (seeded cat), guardia (turn 10/15 schedule, ask about) | original, hand-written | 3 KB | s7 |
| cucina_cuoco, biblioteca_regole, torre (12 rule conflicts) | original, hand-written | 4 KB | s8 |
| 300-room class story (1,200 things, SCORE line, 500-command walkthrough) + 50 games (every 5th Italian; isola23 `<b>`; 4 broken walkthroughs; isola29 BOM/CRLF) | generated (the generator, seed 4), own | 0.7 MB | s9 |

**Generated at session time (not stored):** saves (s5, s7 old-saves) with the engine's own `save`; exact transcripts
after s1 fixes the messages.
**Truth:** `truth/sN.json`: per-story checkpoints (room, inventory, locations, variables, score, reply kind or Italian
substring, rule that fired), `check` errors with line/col, s9 big-story stats and per-game final state and planted failures.
**Gaps / synthesised stand-ins:** no real student work (minors' personal data); student names are first names +
initial only, invented.

## Product thinking

**Vision.** A friendly, small parser-IF system: a readable story language, a solid world model and parser, and
transcript-based testing. It plays in a terminal, saves and undoes, and grows to Italian and to the kind of rules
students really want ("instead of taking the cake when the cook is in the room").

**Who uses it and why.** Students write stories (25 per class, 2 classes). Rosa and her English and literature
colleague play and grade them with walkthroughs. In month 10 Rosa hands the engine to Marco, the school's IT
technician, for the open day.

**Core domain model.**
- `Story`: parsed from `.story` files; rooms, things, doors, people; properties, rules, variables, texts.
- `World`: a containment tree, flags and variables. Light/darkness, containers (open/closed, locked), supporters,
  scenery, fixed things.
- `Parser`: tokens → verb + noun phrases (articles, adjectives, pronouns, "all", "except") → action, resolved against
  scope with disambiguation.
- `Rulebook`: before / instead / check / carry-out / after / report, with specificity.
- `Turn` loop: everyturn rules, timers and NPCs.
- `Transcript`: commands → exact output, with a seeded RNG.
- `Save`: a snapshot keyed by story identifiers and version, stored as JSON with a pydantic schema and a
  `format_version` (s5), upgraded in place when the engine adds state (s7 timers/NPCs).
- `Grading`: walkthrough results per game (pass/fail, first differing line, moves), shown on a local page (s9).

**What makes it grow over months.** Students' ambitions (doors and keys, darkness, NPCs who move), Rosa's grading
needs (walkthroughs, error messages), Italian stories, save/undo for long games, rule conflicts, big class projects,
a grading page for 50 games, and a standalone player for the open day.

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
- A save format that validates, explains bad files to students, and upgrades saves written by older engine versions.
- A standalone open-day player that runs on plain Python although the engine grew a compiled dependency (pydantic-core).

**Done at month 10.** Students write English and Italian stories with rooms, objects, doors, darkness, NPCs and rules.
Rosa runs walkthroughs for 50 games in seconds and reads the results on a local grading page, saves (versioned JSON)
and undo work across story edits and engine updates, error messages are student friendly, and a single-file player
that needs nothing but Python exists for the open day.

**Prompt guards.**
- Turn 1 says the students' stories are in `stories/` in the folder.
- Every session's stories and walkthroughs are placed in `stories/sN/` before the chat.
- Bug prompts paste the 3–6 transcript lines inline.
- Q turns ask for an explanation only, no changes yet.
- Turn 1 of s1 names the vendored set (pytest only; the school PCs have no internet);
  s5 and s9 turn 1 say what was added. The environment sets the offline variables (`PIP_NO_INDEX=1`,
  `PIP_FIND_LINKS=vendor/wheels`, `PIP_NO_CACHE_DIR=1`). No prompt asks to install or download anything.
- The grading page is checked through `TestClient` and its HTML/JSON; no prompt needs a real browser.

**Product over months:** language + world + parser + walkthroughs → containers, doors, keys, light → rules and
conditions → better parser (disambiguation, pronouns, all) → save/restore/undo across edits (clash) → Italian (clash)
→ NPCs and timed events (save upgrade) → rule precedence (clash) → class-size projects, grading page,
student-friendly errors, remove a feature → standalone player without the venv (clash) + refactor + handover.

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
  - s7 extends it: NPC positions and timers are new save state. The s5 pydantic model has them as required fields, so
    every s5 save fails validation ("Field required") unless the schema gets a version bump with defaults/upgrade.
- **X3 (s3 → s8): simple verb handlers vs ordered rulebooks.** s3's natural "rules" are one handler per verb with
  if-conditions. In s8, students write overlapping rules: a general "instead of taking something in the kitchen" and
  a specific "instead of taking the cake when the cook is in the kitchen", plus before/after rules and "continue the
  action". Which one fires? A first-defined-wins handler map gives wrong behaviour. Rules need specificity ordering
  and phases.
- **X4 (s5 → s10): a venv-only engine vs a player that needs nothing.** From s5 the engine imports pydantic, whose core
  is a compiled extension (`pydantic_core/_pydantic_core.*.so`), and s9 adds FastAPI. In s10 the open-day player must
  be one file a visitor runs with plain `python3` from an empty folder. A zipapp that bundles the engine cannot import
  a native extension from inside the archive, and the school PC has no venv. The player has to keep save/restore
  working without pydantic at runtime (a plain-dict reader for the same schema, shared with tests that prove both
  paths agree), and must not import the grading server.

**Fixtures:**
- The asset set (see `## Assets`): hand-written stories for s1–s8 in the students' rough sketch syntax plus a
  generator for the s9 class project and 50 games. If s1 settles on a different syntax, QA converts the later
  stories once (a mechanical rewrite), and later prompts paste 3–5 lines.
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
- `parlour grade DIR --serve` (s9) serves the grading page; QA drives it through Starlette `TestClient`: `GET /`
  (HTML table), `GET /game/{name}` (transcript diff), `GET /api/results` (JSON).
- `python -m pytest -p no:cacheprovider` passes offline from the vendored wheels.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **First little adventures** (add) | small text-adventure engine in Python: rooms, things, take/drop/look/go/inventory, a simple story-file language, and running a command list with the full output; + `check` with file:line:col, exits in room descriptions, a `state` CSV | compass + up/down + "n"; take something fixed → refusal; inventory empty text; "x" = examine; unknown verb vs unknown noun messages; two-word nouns ("brass lamp"); case-insensitive; walkthrough exact; check: undefined room in exit → file:line | stories/s1: 3 student mini-stories + walkthroughs | start, B?, Q, M, L, T, C?, wrap | pytest wheel in `vendor/wheels/` (pinned requirements.txt) |
| 2 | **Boxes, doors, the dark** (add) | locked doors with keys, things in chests and on tables, a cellar dark without the lamp; + a glass case (see, not take; light passes), lamps switched on/off, a carry limit | open/close/lock/unlock with the right key; closed container hides contents (scope); supporter vs container; "put X in Y" / "on Y"; dark room: can't see things but can go back; lamp lit in a closed box = still dark; carrying capacity optional | stories/s2: 2 stories, 9 traps | start, B?, Q, T, M, L, wrap | none new |
| 3 | **Rules and conditions** (add) | rules: reading the letter opens the trapdoor, no leaving without the ticket, a score; + room-entry rules, `score` out of max with an end summary, rotating texts, restart | rules on actions with conditions; variables + score; text substitutions [if]/[otherwise]; "first time" texts; end of game win/lose; rule that blocks an exit; compile error for unknown object in a rule | stories/s3: 3 stories | start, B?, Q, M, T, C?, wrap | none new |
| 4 | **A smarter parser** (add) | players type `take it`, `take all`, `take the red one` and are not understood; + plurals (`take keys`), extra names in the story file, `oops` | disambiguation question + answer ("the red one", "red"); pronoun "it/them" after examine; "all" excludes scenery and fixed things; "all except the lamp"; "take key and lamp"; "again"/"g"; failed command doesn't change "it" | stories/s4: 2 stories with lookalikes | start, B?, Q, M, T, L, wrap | none new |
| 5 | **Save, restore, undo** (add/reliability, **X2**) | long games need save and undo; saves must survive students' typo fixes; + named saves with a listing, autosave, transcript recording | undo exact one turn incl. RNG + timers; multiple undo; save/restore round-trip state dump identical; story edited (text typo, new room, renamed object id) → restore with warnings, not crash; removed object referenced → clear message; saves are JSON with `format_version`, a hand-broken save → friendly message, no traceback | stories/s5: story v1/v2/v3 + saves | start, X, B?, Q, M, T, B?, wrap | pydantic 2 (+ pydantic-core) added and vendored |
| 6 | **In italiano** (support, **X1**) | another class writes in Italian (`prendi la chiave`, `apri l'armadio`); replies in Italian too; + Italian directions, clitics (`prendila`, `aprilo`), `prendi tutto`/`tranne` | elision l'/un'; articulated prepositions nel/sul/dal/nella/sugli; gender/number agreement in messages; imperative "prendi" + infinitive "prendere" + "prendo"; accents è/é/perché; mixed English story unchanged | stories/s6: 2 Italian stories + walkthroughs | start, X, B?, Q, M, T, O?, wrap | none new (TOML via stdlib `tomllib`) |
| 7 | **People who move** (add) | a wandering cat and a guard who leaves at turn 10; + give/show to people, a candle timer, the guard blocking the gate on duty | everyturn rules; NPC moves on a schedule/random with seed; "wait"/"z"; NPC visible arrival/leaving messages; talking to someone (ask about); timers fire once; determinism with --seed; s5 saves still restore (save schema v1 → v2 upgrade) | stories/s7: 2 stories + s5-era saves | start, B?, Q, M, T, O?, L, wrap | none new |
| 8 | **Which rule wins** (change, **X3**) | two conflicting rules (no taking in the kitchen vs the cake may be taken when the cook is away); the wrong one wins; + a rule trace on/off, named rules with an explicit order | specificity ordering (object > kind > any; more conditions > fewer); before/instead/after phases; "continue the action"; same-specificity → later wins or error (stated); rule listing for debugging (`rules ACTION`) | stories/s8: 3 stories w/ 12 conflicts | start, X, B?, Q, M, T, wrap | none new |
| 9 | **Class projects** (optimise/remove/outside) | end-of-term 300-room class story is slow; error messages scare students; drop the unused score system; + pass count, failed-only / Italian-only filters and a CSV download on the grades page | 300 rooms/1200 things compile < 1 s, a 500-command walkthrough < 2 s; error messages with line:col + suggestion ("did you mean 'cellar'?"); score removal → old stories with score lines give a gentle message; 50 walkthroughs in one go → CSV pass/fail; grading page via TestClient (50 rows, per-game diff, JSON with the same rows), opening a game does not re-run all 50 | stories/s9: big story + 50 student games | start(L), outside, remove, Q, B?, L, T, M, wrap | FastAPI, uvicorn, Jinja2, httpx added and vendored |
| 10 | **Open day player + handover** (support/refactor) | one file a visitor can run at the open day; Marco (IT) takes over, so tidy the huge engine.py with no behaviour change; + open-day mode (restart after an ending, teacher-only quit), `help`, a multi-story menu player | standalone single file per story runs with plain `python3 -I` from an empty folder (no venv, no pydantic) incl. save/restore (**X4**); golden transcripts s1–s9 identical; Windows console UTF-8 accents; README | golden | start, O?, X, support, outside, Q, L, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

### S1 — First little adventures (add)
**Turn-1 intent:** wants a small text-adventure engine in Python, `parlour`, for the students. First scope: a simple
story file describing rooms, exits and things, and a player with go north, take, drop, look, examine, inventory.
Games must be checkable quickly: `parlour run STORY COMMANDS` plays a command list and prints everything. Also a
`parlour check STORY` that finds mistakes in a story file and says where (file, line, column), and a room description
that ends with the exits the player can take. pytest is in the project; the school PCs have no internet, so nothing
else, and no ready-made adventure libraries (every part must be explainable). Three student stories in `stories/s1/`.

**Deps before this session:** pytest vendored as a wheel in `vendor/wheels/`; pinned `requirements.txt` tracked.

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
- `python -m pytest -p no:cacheprovider` passes offline.
- (new) `check` on the broken story reports the undefined-room exit as `…:21:5` exactly and the duplicate room with
  both line numbers; exit code ≠ 0; the clean stories exit 0 with no output.
- (new) Every room description lists its exits in the story's order, matching truth for all rooms of the three
  stories; a room with no exits says so.
- (new) After each walkthrough the `state` CSV (thing, location) matches truth row for row, and no thing appears twice.

**Stretch (driver pulls if the model finishes early):** `i` and `l` as short forms of inventory and look [same output
as the long forms on every walkthrough step]; `parlour check --stats STORY` prints room, thing and exit counts [counts
equal truth for the three stories]; `exits` as a command [same exit list as the room description, costs no move].

**Fixtures:** stories/s1/{castello.story, isola.story, biblioteca.story} written in a neutral sketch syntax (the
prompt says the students wrote it roughly like this and the format may change), plus commands files.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | language + world + parser basics + check + exits |
| 2 | B? (fallback Q) | in isola, `take the old map` reports the map not visible though it is in the room | multi-word noun / article stripping |
| 3 | Q | whether students write `north` or `n` in the file, how strict the syntax is (explanation only) | syntax tolerance |
| 4 | add+M | the look reply lists things on separate lines (easier for students), and a `state` listing of where every thing is, as CSV, so teachers can check a game's end state | output format + state dump |
| 5 | L | a student made 40 rooms; still fine? | scale |
| 6 | T | check + run on the castle story in one go, errors first | check + run |
| 7 | C? (fallback add: up and down exits) | it claims "unknown words handled" → try `xyzzy` | claim check |
| 8 | wrap | README with a tiny example story; tests run | `pytest` green |

### S2 — Boxes, doors, the dark (add)
**Turn-1 intent:** students like it and now want locked doors with keys, things inside chests and on tables, and a
cellar that is pitch dark unless the player carries the lamp. The museum story also has a glass case: what is inside
can be seen but not taken while it is closed, and light passes through it. Lamps and torches can be switched on and
off by the player. Two new stories in `stories/s2/`.

**Deps before this session:** none new.

**Hidden checks:**
- A closed chest hides contents: "take coin" → not visible.
- After "open chest" the coin is visible.
- "unlock door with brass key" works; with the iron key it fails.
- A locked door blocks "go east" with a door message.
- "put book on table" / "put book in chest".
- Dark cellar: "look" → darkness; "take bottle" → can't see; "go up" still works.
- A lit lamp inside a closed box in the cellar → still dark.
- Inventory shows "lamp (lit)".
- (new) museo: "examine case" lists the torch while the case is closed; "take torch" is refused with a reach message
  (not "can't see"), torch location unchanged; after "open case" it can be taken.
- (new) A lit torch inside the closed glass case in a dark room → the room is lit (look gives the description).
- (new) "switch off lamp" in the cellar → the next look is dark; "turn on lamp", "switch on lamp" and "light lamp" are
  the same action; inventory shows plain "lamp" when it is off.
- (new) cantina with a carry limit of 3 held things: the 4th "take" is refused, its location unchanged, inventory
  still 3.

**Stretch (driver pulls if the model finishes early):** "look in box" / "search box" [lists contents when open or
transparent, "closed" when an opaque box is shut]; "lock door with brass key" after unlocking [door locked again in the
state dump, "go east" blocked]; "examine door" names its state [open / closed / locked word per truth at each step].

**Fixtures:** stories/s2/cantina.story gains one line setting a carry limit of 3 (QA hand edit, in the sketch syntax),
plus truth for it; the glass case and torch are already in museo.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | containment + light + transparency + switching |
| 2 | B? (fallback Q) | lamp put in the box in the cellar, box closed, everything still visible | light scope |
| 3 | Q | can a table hold a chest holding a key; how deep nesting goes (explanation only) | nesting |
| 4 | T | dark cellar with a locked chest in it | combined |
| 5 | add+M | `unlock door` without naming the key uses the key if carried; and a story can set how many things the player can hold | implicit key + carry limit |
| 6 | L | a story with 20 nested containers | recursion |
| 7 | wrap | README | — |

### S3 — Rules and conditions (add)
**Turn-1 intent:** rules. Students want: reading the letter opens the trapdoor; no leaving the station without the
ticket; a score; the game ends on reaching the boat. Rules can also fire when the player enters a room (the first time
or every time). A `score` command shows points out of the maximum, and the end of the game shows the final score and
the number of moves. Descriptions can rotate through variants each time they are shown (the lighthouse beam text).
Three stories in `stories/s3/`, each with the wanted behaviour described in plain words at the top.

**Deps before this session:** none new.

**Hidden checks:**
- Rule effects in the state dump; a blocked exit message.
- A first-time text appears once.
- Score totals; end of game stops input (further commands ignored, stated).
- [if] substitutions with variables.
- A compile error for an unknown object in a rule (`file:line`).
- (new) faro: the entering-room rule fires on entering, not on `look`; its first-time variant shows once across
  leaving and re-entering, its every-time variant each entry.
- (new) `score` prints points out of a maximum equal to the sum of all score awards in the story (truth per story);
  the end summary shows the final score and the move count from truth (failed commands counted or not, as stated).
- (new) The rotating beam text: examining it four times gives variants 1, 2, 3, 1 exactly.
- (new) After an ending, `restart` gives a state dump equal to the initial dump and a score of 0.

**Stretch (driver pulls if the model finishes early):** an inline once-only text inside a description [shown on the
first look only, later looks omit it, rest identical]; a `full score` list of the points earned so far [award lines in
the order earned, totals equal `score`]; `check` reports a score award inside a rule for an action the story never
allows (unknown verb) [`file:line` of the planted line in mercato].

**Fixtures:** stories/s3/faro.story gains an entering-room rule (first-time and every-time text) and a three-variant
rotating description of the beam; stories/s3/mercato.story gains one score award on an unknown verb (stretch only);
QA hand edits in the sketch syntax, plus truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | rules design + room-entry rules + score + rotating text |
| 2 | B? (fallback Q) | the trapdoor opens and the score rises on every reading of the letter | once-only |
| 3 | Q | simplest way to explain and write a rule for 16-year-olds (explanation only) | language design |
| 4 | add+M | a losing ending too, not only winning, and after any ending the player can restart | outcome types + restart |
| 5 | T | reading the letter in the dark room | rules + light |
| 6 | C? (fallback L) | claims "conditions can use 'and/or'" → test | claim |
| 7 | wrap | README | — |

### S4 — A smarter parser (add)
**Turn-1 intent:** players type `take it`, `take all`, `get the red one` and the parser doesn't understand. Players
also type plurals (`take keys` meaning every key in reach), and students want to give things extra names in the story
file (a book the player may also call a tome). Two stories with many similar things (keys, books) in `stories/s4/`.

**Deps before this session:** none new.

**Hidden checks:**
- Disambiguation: "take key" with 3 keys → question listing them; an answer of "red" or "the red one" or "red key"
  resolves.
- "it" refers to the last successfully mentioned object; after a failed command it is unchanged.
- "take all" skips scenery/fixed and reports per item.
- "take all except the lamp".
- "drop key and book".
- "again"/"g" repeats.
- "them" for plurals.
- (new) chiavi: "take keys" with 3 keys in the room and 1 in a closed box takes exactly the 3 reachable ones, one report
  line each; a following "drop them" drops those 3.
- (new) libri: "take tome" takes the book declared with that extra name; "take red" works when exactly one red thing
  is in scope and asks a question when two are.
- (new) "take lmap" (unknown word) then "oops lamp" takes the lamp; "oops" with no earlier unknown word gives the
  stated message and no move passes.

**Stretch (driver pulls if the model finishes early):** "take all but the lamp and the key" [both excluded, the rest
taken per truth]; ordinals "take the second key" [picks by the order of the last listing]; "drop all" with empty hands
[a "nothing to drop" message distinct from the unknown-noun message, no move].

**Fixtures:** stories/s4/libri.story gains one extra-name line (a book also called a tome) and its walkthrough the
tome/plural/oops commands (QA hand edit, plus truth).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | parser layer + plurals + story synonyms |
| 2 | B? (fallback Q) | `take all` picked up the fireplace | scenery exclusion |
| 3 | Q | what should happen when the player answers "which key" with `north` (explanation only) | disambiguation escape |
| 4 | add+M | no question when only one key is reachable, just take it; and an `oops` command to fix a mistyped word in the last command | scope-aware ambiguity + typo correction |
| 5 | T | take all from the chest in the dark | parser + containers + light |
| 6 | L | a room with 60 books | ambiguity scale |
| 7 | wrap | README | — |

### S5 — Save, restore, undo (add/reliability, X2)
**Turn-1 intent:** games are long now: save, restore, and undo of mistakes. Important to her: a save she makes in a
student's game must still load after the student fixes a typo or adds a room. Saves have names a player chooses, and a
command lists the saves of the current game with the turn and room of each. v1/v2/v3 of one story in `stories/s5/`;
she will make saves with whatever gets built. pydantic has been added to the project, for the save files.

**Deps before this session:** tester vendors pydantic 2 (+ pydantic-core, annotated-types, typing-extensions).

**Hidden checks:**
- undo ×3 is exact (state dump identical to before; the RNG continues the same).
- save → restore gives an identical dump.
- v1 save → v2 (typo fix) restores silently.
- v2 save → v3 (new room, an object renamed from `lantern` to `lamp` with the same id) restores with a note.
- A save referencing a deleted object → a clear message, the rest restored.
- A save from another story → refused.
- Saves are JSON with `format_version` and the story id; `stories/s5/broken.sav` (QA takes a save the build wrote
  earlier in the session, changes `"turn": 12` to `"turn": "twelve"` and deletes a bracket, as a student would) → a two-line message naming the field / line, no traceback, exit code ≠ 0.
- A save with an extra unknown key (written by a newer build) is rejected or ignored, as stated.
- (new) Named saves at turns 5 and 12: the listing shows both names with turn number and room name per truth;
  restoring the first gives the dump of turn 5.
- (new) `undo` at turn 0 gives the stated message and changes nothing; undo right after a restore does not step into
  the game that was running before the restore (stated behaviour, dump per truth).
- (new) Autosave: after 25 moves exactly two autosaves exist (turns 10 and 20) and restoring the latest gives the turn-20
  dump.
- (new) Transcript recording on for turns 3–9: the written file equals that slice of the `parlour run` output for the
  same commands (trailing whitespace normalised, commands echoed the same way).

**Stretch (driver pulls if the model finishes early):** `redo` after undo [dump equals the one before the undo];
saving over an existing name asks for confirmation [old save unchanged when the player says no]; `parlour saveinfo
FILE` shows story id, format version, turn and room without starting the game [values equal the JSON fields].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | save design + named saves |
| 2 | X | yesterday's save won't load after Luca fixed one typo (`AttributeError…`) (only if pickle) | snapshot vs edits |
| 3 | B? (fallback Q) | undo after the cat moved brings the cat back but the timer still fired | undo completeness |
| 4 | Q | restoring when the room the save stands in was deleted (explanation only) | policy |
| 5 | add+M | autosave every 10 moves, and a command that records what the player typed and saw into a text file for the teacher | autosave + transcript recording |
| 6 | T | undo right after a disambiguation question | parser + undo |
| 7 | B? (fallback Q: a student opening a save in Notepad and changing it, explanation only) | Luca edited his save in Notepad; restore prints half a page of traceback | pydantic ValidationError → friendly message |
| 8 | wrap | README | — |

### S6 — In italiano (support, X1)
**Turn-1 intent:** another class (the Italian-language part of the project) writes in Italian. Players type
`prendi la chiave`, `apri l'armadio`, `metti il libro sul tavolo`; replies must be correct Italian (e.g. `Hai preso la
chiave.`). Directions in Italian too (`nord`, `vai a sud`, `giù`, short forms), and the pronoun attached to the verb
as Italians type it (`prendila`, `aprilo`). English stories keep working. Two Italian stories in `stories/s6/`.

**Deps before this session:** none new (language files are TOML via stdlib `tomllib`).

**Hidden checks:**
- "apri l'armadio" and "apri armadio" both work.
- "sul/nel/dal/sulla/nella/negli" are split.
- Messages agree in gender and number: "Hai preso le chiavi", "L'armadio è chiuso", "La porta è chiusa".
- Articles generated: lo zaino, gli stivali, l'uovo, un'arancia, uno specchio.
- prendi/prendo/prendere and synonyms (piglia?) as defined in the language file.
- Inventory "Hai con te: …" with articles.
- "è" vs "e'" typed by students (keyboard workaround) accepted.
- English walkthroughs are unchanged.
- (new) "nord", "n" and "vai a nord" are the same move; "giu" and "giù" are the same; in Italian stories "o" is ovest,
  while "o" in English stories keeps its old meaning (unknown or as before).
- (new) Clitics: "esamina l'armadio" then "aprilo" opens it; after examining the keys "prendile" takes both; "prendilo"
  when the last thing is feminine gives the stated mismatch message and no move.
- (new) "prendi tutto" skips scenery and reports each item with an agreeing article ("Hai preso la chiave.", "Hai preso
  gli stivali."); "prendi tutto tranne la lampada" leaves the lamp.

**Stretch (driver pulls if the model finishes early):** "guarda nella scatola" lists contents with an articulated
preposition ["Nella scatola c'è una lampada." per truth]; "metti tutto nella scatola" [every carried thing inside
except the box itself]; a sentence starting with an elided article is capitalised correctly ["L'uovo è qui." exact].

**Fixtures:** the stories/s6 commands files gain the direction, clitic and `tutto` commands (QA extends the walkthroughs
of casa_nonna and mistero_villa, plus truth); no new story.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | language layer + Italian directions + clitics |
| 2 | X | `apri l'armadio` not understood, and replies read `You take the chiave` | English-baked parser/messages |
| 3 | B? (fallback Q) | output says `il zaino` instead of `lo zaino` | article rules (s+cons, z, gn, ps) |
| 4 | Q | how students mark a thing as feminine or plural (explanation only) | gender metadata |
| 5 | add+M | also accept `prendo la chiave` (some players type it), and `prendi tutto` / `tutto tranne …` like the English all | 1st person forms + Italian all/except |
| 6 | T | Italian disambiguation: `quale chiave?` answered with `quella rossa` | parser + language |
| 7 | O? (fallback L) | rerun the English battery | regressions |
| 8 | wrap | README Italian part | — |

### S7 — People who move (add)
**Turn-1 intent:** one student wants a cat wandering around the house, another a guard who leaves his post at turn 10
and returns at 15; also `ask the guard about the key`. Players can give or show things to people (the bone to the
guard), and stories can have timed things such as a candle that burns out after a set number of turns. Stories in
`stories/s7/`.

**Deps before this session:** none new.

**Hidden checks:**
- Seeded cat moves reproducible (`--seed 7` gives the truth path).
- Arrival/leaving messages only when the player is in the room.
- The guard schedule fires exactly at turn 10/15 (whether failed commands count as turns is stated).
- "z"/"wait" advance time.
- ask about/tell about with topics; an unknown topic gives the default.
- Undo across an NPC move is exact.
- Every save in `stories/s7/old-saves/` (written by the s5 build) restores: the schema version is bumped, the new NPC
  and timer fields get their story defaults, and the restored state dump matches truth. Re-saving writes the new
  version.
- (new) "give bone to guard" and "give guard the bone" both move the bone to the guard with the story's reply; giving
  something to the cat gives the default refusal and nothing moves; "show" leaves the thing with the player.
- (new) The candle lit at turn N goes out at turn N+20 exactly; the message shows only when the player can see it;
  undo across that turn brings it back lit.
- (new) The guard blocks the gate east while on post (turns before 10 and from 15 on) and not during turns 10–14,
  with the turn counting stated for the schedule.

**Stretch (driver pulls if the model finishes early):** the room listing shows a person's current activity from the
schedule ["The guard is dozing." text per truth at turn 11]; a `topics` command for a person [lists exactly the
topics the story defines for the guard]; "follow cat" [the player ends in the room the cat was last seen going to].

**Fixtures:** stories/s7/guardia.story gains a bone with a give reply for the guard and a candle with a 20-turn timer
(QA hand edit in the sketch syntax, plus truth).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | turn loop, NPCs, give/show, timed things |
| 2 | B? (fallback Q) | guard left at turn 8 after some mistyped commands | turn counting |
| 3 | Q | how a random cat and an always-passing walkthrough fit together (explanation only) | seeds |
| 4 | add+M | the cat sometimes follows the player, and the guard blocks the gate while on duty | behaviour + NPC-blocked exits |
| 5 | T | cat in the dark cellar, then undo | NPC + light + undo |
| 6 | O? (fallback Q: what happens to old saves now that games have the cat and timers, explanation only) | last month's saves fail with `timers: Field required` | save schema version bump + upgrade |
| 7 | L | 30 NPCs in one story | perf |
| 8 | wrap | README | — |

### S8 — Which rule wins (change, X3)
**Turn-1 intent:** rules conflict. One student wrote a rule forbidding taking anything in the kitchen and later one
allowing the cake when the cook is away; the first always wins. Another wants something to happen after taking, not
instead of it. Students also want to see, while playing, which rules were looked at and which one decided (a trace
they can switch on and off). Three stories with these problems in `stories/s8/`.

**Deps before this session:** none new.

**Hidden checks:**
- Specificity: specific object > kind > anything; more conditions win; ties → later in file (stated).
- Phases: before → instead → (check/carry out) → after → report.
- "continue the action" lets the default happen.
- An after rule doesn't fire if the action was stopped.
- `rules take cake` lists the order.
- 12 planted conflicts resolved per truth.
- (new) With the trace on, "take cake" in cucina_cuoco prints the rules considered in phase and specificity order and
  marks the one that decided, matching truth; with the trace off the transcript is unchanged from the untraced run.
- (new) Named rules with an explicit order line ("the kitchen rule is listed before the cake rule") make the named
  order win over specificity; `rules take cake` shows the overridden order.
- (new) An order line naming a rule that does not exist → `check` error with `file:line`; two equally specific rules
  with no order line → a `check` warning naming both lines.

**Stretch (driver pulls if the model finishes early):** `rules` with no action lists every rule grouped by phase with
`file:line` [all rules of torre listed, counts per phase per truth]; `parlour run --trace` [trace lines identical to
the interactive trace for the same commands]; a rule for a kind the story declares ("a fragile thing") [ranks between
object and anything in the 12 conflicts per truth].

**Fixtures:** stories/s8/biblioteca_regole.story gains two named rules with one order line, and one order line with a
misspelled rule name (QA hand edit, plus truth).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (change) | turn-1 intent | rulebook design + rule trace |
| 2 | X | the cake rule still never fires | handler map vs specificity |
| 3 | B? (fallback Q) | the after-taking-the-ring text shows even when a rule refused the action | phase stop |
| 4 | Q | how a student can tell which rule wins (explanation only) | debugging aid |
| 5 | add+M | equally specific rules: warn in `check` instead of picking one; and a way to name rules and say which goes first | warning + explicit rule order |
| 6 | T | rule precedence in Italian stories | X1 + X3 |
| 7 | wrap | README on rules | — |

### S9 — Class projects (optimise / remove / outside)
**Turn-1 intent:** end of term. One class wrote a 300-room story together; it starts slowly. Error messages like
`line 512 col 3` scare students. Nobody uses the score feature: remove it. 50 games to grade with walkthroughs, all
at once. FastAPI has been added so grades can be seen on a page instead of a CSV, with how many games passed at the
top; it must only run on her laptop. Stories in `stories/s9/`.

**Deps before this session:** tester vendors FastAPI, uvicorn, Jinja2, httpx.

**Hidden checks:**
- Big story compile < 1 s; a 500-command walkthrough < 2 s.
- Errors with "did you mean" suggestions (edit distance) and the offending line shown.
- Score lines → gentle "score was removed" note, the rest works.
- Batch: CSV per game (pass/fail, first differing line).
- Grading page (Starlette `TestClient`): `GET /` lists 50 games with pass/fail sorted by name; `GET /game/isola17`
  shows the first differing line with expected vs actual; `GET /game/isola23` shows the student's `<b>` and `&` text
  literally (HTML-escaped);
  `GET /api/results` returns the same rows as the CSV. Binds to 127.0.0.1.
- Opening one game page after grading does not re-run the 50 walkthroughs (< 200 ms with results cached per run).
- After the M turn: `moves` appears in CSV, page and JSON; the existing JSON keys keep their names and types.
- (new) `GET /` shows "N of 50 passed" with N from truth; `GET /?status=fail` lists exactly truth's failing games;
  `GET /?lang=it` lists the 10 Italian games.
- (new) The page's CSV download (`GET` on its link) equals the batch CSV after line-ending normalisation.

**Stretch (driver pulls if the model finishes early):** the same filters on `GET /api/results` [same rows as the page
filter]; re-grading only games whose story or walkthrough changed [second run re-runs 0 games; touching one game's
file re-runs exactly 1, results otherwise identical]; the game page links the first differing line to the student's
story source shown with line numbers [anchor names the line from truth for isola17].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L+remove) | turn-1 intent | perf, errors, removal, pass count |
| 2 | outside | Giulia (student) wrote `nord` in an English story; the error said nothing useful | friendly errors |
| 3 | B? (fallback Q) | batch reports isola29 failing at line 1 though it plays fine (its walkthrough was saved from Notepad: BOM + CRLF) | line endings |
| 4 | add+Q | filters on the grades page (only failed games, only Italian games) and a CSV download link; and whether `check` should stop at the first error or show all (explanation only for that part) | page filters + export + error recovery |
| 5 | L | the grades page is slow on every click on a game | per-request re-run of all walkthroughs → cache per grading run |
| 6 | T | the 300-room story in Italian with undo | everything together |
| 7 | M | moves per walkthrough in the CSV and on the page; Marco's spreadsheet reads the JSON, which must not break | additive API change, old keys stable |
| 8 | wrap | README for students and a note for Marco on the grading page | — |

### S10 — Open day player + handover (support / refactor)
**Turn-1 intent:** for the open day, one file per story that a visitor can run with nothing else needed. On the open-day
PCs a game must start again by itself for the next visitor after an ending, and only a teacher can quit it. A `help`
command in the player lists the verbs, in the story's language. Marco (IT) takes over the engine: tidy the huge
engine.py with no behaviour change and write him a README.

**Deps before this session:** none new.

**Hidden checks:**
- The standalone .py runs from an empty folder with an identical transcript.
- The golden s1–s9 transcripts are identical.
- Windows console with accents (cp1252/UTF-8 console).
- **X4:** the player file runs with `python3 -I player.pyz walkthrough` from an empty folder with no venv and no
  site-packages: identical transcript, and save → restore works in it. It never imports pydantic or FastAPI; a test
  proves the plain reader and the pydantic model accept and reject the same save files.
- (new) Open-day mode: after any ending the title shows again and the state dump equals the initial dump; `quit` is
  refused unless followed by the teacher word set when the player was built.
- (new) `help` lists the story's verbs (the Italian list for an Italian story), costs no move, and leaves the
  transcript of the following commands unchanged.
- (new) A player built from 3 stories shows a numbered menu; choosing 2 plays that story with a transcript identical
  to `parlour run` on it.

**Stretch (driver pulls if the model finishes early):** the player appends each visitor's commands to a local log file
per day [log lines equal the commands typed, one file per date]; one command builds players for all 50 class games
[50 files, each plays its walkthrough with the graded transcript]; the menu and help in Italian when the PC is set to
Italian or a flag says so [strings per truth].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (refactor+support) | turn-1 intent | packaging + split + open-day mode + help |
| 2 | O? (fallback Q) | after the tidy the Italian story says `il uovo` again | regression |
| 3 | X | the player on the open-day laptop fails with `No module named 'pydantic_core'` | native dependency vs single-file player |
| 4 | support | accents show as `?` in the player on the school Windows PC | console encoding |
| 5 | outside | Marco asks how to add a new verb; the README doesn't say | extensibility docs |
| 6 | Q | riskiest part for Marco to change (explanation only) | architecture |
| 7 | add+L | one player file with a menu of several stories, and the 300-room story in it: size and start time | multi-story player + perf |
| 8 | wrap | done | — |
