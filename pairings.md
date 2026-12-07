# pairings — Swiss-system chess tournament manager (C++17, std only, CMake, offline)

**Domain:** sport / club events · **Depth:** 4/5 · **Toolchain:** C++17, standard library, CMake

**Persona:** volunteer tournament director at a small chess club in Bielefeld. He runs Saturday rapid events (20–40
players) on an old Windows laptop at the club and prepares at home on Linux. The paid tool is annoying and the club
wants something simple. Over the months: real events, mistakes on the day, a big open, the team league, and the
federation's file format. He speaks in club terms ("the bye", "Buchholz", "he came late"), and his prompts paste what
he sees (pairing lines, table rows).

**Why not an existing tool:** The paid Swiss tool is Windows-only, overcomplicated and licensed per seat. The free
ones are abandoned or web-based. The club wants a small, scriptable tool the next volunteer can understand.

## Product thinking

**Vision.** A small, trustworthy Swiss manager. Pairings are always legal and explainable, standings are exactly by
the club's rules, mistakes on the day are fixable without corrupting anything, and it can be handed to the next
volunteer (Petra) with the season's history.

**Who uses it and why.**
- The TD every Saturday.
- The club's web guy, who takes the CSV.
- Players reading the printed table on the wall.
- The federation, which takes TRF results.
- Petra from next season.

**Core domain model (milestones 1–2).**
- `pairings EVENT.txt` is interactive and saved after every change. `--script FILE` prints CSV blocks:
  - `round,board,white_no,white,black_no,black,result`
  - `rank,no,name,rating,points,status`
- Commands: players/rounds/pair/result B 1-0|1/2|0-1|+-|-+|*/withdraw/rejoin/unpair/pairings/standings.
- Results include forfeits `+-`/`-+`. A bye counts 1 point.
- From s2: the tiebreaks Buchholz, Buchholz cut-1 and Sonneborn-Berger (then median Buchholz as a change of mind),
  shared places "3.-5.", prize winners with shared prizes decided by rating, and Excel-safe CSV.
- In the s2 rules, a bye adds nothing to Buchholz/SB. The model is player-centric: a player has a score and an
  opponent list.

**What makes it grow over months.**
- Real Saturdays: late arrivals, wrong results typed, half-point byes.
- The club's own rating list.
- Printing on the club laptop.
- The city open (380 players).
- The winter team league.
- Federation reporting.
- Handover.

**Hard technical cores.**
- Dutch-system pairing with completion lookahead and float minimisation.
- Colour allocation (difference ≤ 2, no three in a row).
- Bye allocation.
- Tiebreaks with unplayed games (rules supplied by the TD).
- Correcting past results with consistent recomputation.
- Crash-safe saving.
- Elo maths with K-factors and a rating period.
- Fixed-width printing with display widths.
- Pairing speed at 400 players.
- Team pairings with board order.
- TRF-16 export column by column.

**Done at month 10.** Individual and team events, corrections and undo, ratings, printouts, a 400-player open in
seconds, TRF export and old-CSV import, a season summary, a refactored codebase that is byte-identical on every old
event, and a README for Petra.

**Prompt guards.**
- Bug prompts paste the round's pairing lines or the standings rows they refer to.
- Q turns: "just explain, don't change anything yet".

**Product over months:** pair rounds → standings → mistakes on the day → messy real events (clash) →
ratings → printouts + club laptop → big open + acceleration → team league (clash) → federation files + remove
acceleration → refactor + season → handover.

**Planted clashes (X):**
- **X1 (s1 → s8): player-centric model vs team league.** s1–s7 are individual events: a player has a score, an
  opponent list and a colour history, and a round is a list of boards. In s8 the winter league pairs *teams* (8 teams
  × 4 boards): round-robin by Berger tables or Swiss on match points. Board order comes from each team's line-up
  list. Colours alternate by board (the home team is white on 1 and 3). Match points 2/1/0 come first, then board
  points. Individual results still feed the rating list. "Pairing" becomes team-level, while results, forfeits and
  player stats stay board-level, which breaks the round = boards-of-players model.
- **X2 (s2 → s4): bye = plain point, nothing for tiebreaks vs unplayed-game rules.** s2 adds a bye's point
  to the score and ignores it in Buchholz/SB, and forfeits (`+-`) are scored like wins. In s4 the club adopts the
  FIDE 2023-style rules, which the TD pastes in the prompt:
  - unplayed rounds (bye, forfeit win/loss, requested ½-bye, absence) count for the player's own Buchholz as a game
    against a dummy opponent with the player's own final score;
  - opponents' unplayed rounds count as draws when computing their scores for Buchholz;
  - forfeits don't count as played games for colour history or rematches.

  The s2 opponent-list-based tiebreak code and the "forfeit = win" colour history both break.
- **X3 (s3 → s5): mutable event file vs rating period.** s3's corrections rewrite results in place and
  recompute. In s5 ratings are computed once per event over all games at the pre-event ratings (one rating period),
  and are published to the club list. A correction after publishing must produce a correction of the published
  ratings (delta list), not a silent recomputation. That needs an event status (open / closed / rated) and an
  amendment history.

**Fixtures:**
- `fixtures/gen_sN.py` builds player lists and scripted events (result sequences, late entries, byes, forfeits,
  corrections) as script files.
- `check_sN.py` (constraint checker as in s1) plus an exact standings/tiebreak/rating reference in Python using the
  rules stated in the prompt.
- Pairings are checked by constraints and by float counts against our DFS reference: the s7 quality bar is
  "floats ≤ reference + 2 per round".
- Ratings use exact Decimal arithmetic with the club's rounding rule.

**Test surface:** `pairings EVENT.txt` (interactive) and `pairings --script FILE` (CSV blocks). Later:
- `standings --tiebreaks …`;
- `rate EVENT LIST.csv`;
- `print pairings|crosstable --width 80 --encoding cp1252|utf8`;
- `trf EVENT > out.trf`, `import old.csv`;
- `league LEAGUE.txt` (team event);
- `season DIR`.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Pair rounds** (add): `pairings EVENT.txt` (interactive, saved after every change) + `--script FILE` (CSV blocks `round,board,white_no,white,black_no,black,result` and `rank,no,name,rating,points,status`); commands players/rounds/pair/result B 1-0\|1/2\|0-1\|+-\|-+\|*/withdraw/rejoin/unpair/pairings/standings; bye = 1 pt | "I run small rapid tournaments at our club. players list in (name, rating), it pairs round 1, I type the results, it pairs the next round. 5 rounds usually" | top-half vs bottom-half round 1; odd count → bye (not to a leader in the last round); no rematch over 5 rounds (a 6-player event dead-ends without completion lookahead driven by `rounds N`); colour rules; equal ratings / unrated ordered by surname (accent-folded); overwriting a result gives a notice; a player who drops out before round 2 | gen_s1, check_s1 (constraint checker), drive_s1 | start, B×2, L (60 players × 9 rounds), Q (why that colour?), C, wrap |
| 2 | **Standings** (add): Buchholz, cut-1, SB, bye = won point adding nothing to BH/SB, shared places "3.-5.", then median Buchholz (M), prizes (T), shared prize decided by rating, Excel-safe CSV | "after the last round I need the final table with tiebreaks, Buchholz then Sonneborn-Berger, and who wins the prizes" | tiebreaks exact on several events; shared places formatting; shared prizes by rating; CSV opens cleanly in Excel. Tiebreak edge cases with unplayed games are kept for s4 | gen_s2 events + reference tiebreaks | start, B, Q, M, T, T, support (Excel), wrap |
| 3 | **Mistakes on the day** (reliability, X3 setup) | "last saturday I typed 1-0 instead of 0-1 in round 3 and only saw it after pairing round 4" | correct old result → standings recomputed, R4 pairings kept by default; re-pair R4 only if no R4 result entered (else refuse + say why); `undo` last pairing restores exact state; actual colours swapped on a board (played reversed) recorded → colour history follows the board as played; kill -9 during 500 saves never corrupts; history log of corrections | gen_s3: 3 scripted events with planted errors, kill harness | start, B?, Q, M, B?, T, C?, wrap |
| 4 | **Messy real events** (add, **X2**) | "people come late, leave early, one asked for a half point bye in round 4. and we switch to the fide 2023 tiebreak rules" (rules pasted) | late entry: 0 for missed rounds or ½-bye on request (max 2, not in last 2 rounds); requested ½-bye not paired; forfeits not counted as played for colours/rematch (same pair can meet again after a forfeit); double forfeit; withdrawal mid-round; **BH/SB with dummy opponent = own score for own unplayed rounds, opponents' unplayed as draws**; cut-1 cuts the lowest *contribution*, a dummy counts as cuttable (rule pasted); shared places after all tiebreaks | gen_s4: 4 events with every unplayed type | start, X, B?, Q, O?, T, M, wrap |
| 5 | **Club ratings** (add, X3) | "club keeps its own rating list. after an event I want the new ratings, like Elo" | expected score from the FIDE table (lookup with 400 cap) vs formula (judgement: club says table); K 40 (<30 games), 20, 10 (≥2400 ever); one rating period per event at pre-event ratings; forfeits/byes not rated; unrated → provisional performance after ≥5 games; rounding to nearest, .5 up; **corrections after rating published → delta list** | gen_s5: rating list CSV + 3 events | start, B?, Q, X, M, C?, wrap |
| 6 | **Printouts + club laptop** (support) | "club laptop is windows, printer takes plain text, Jürgen and Łukasz come out broken" | fixed-width pairing sheet + crosstable (`12w1`, `+`/`-` forfeits, `½`→ ASCII option); display-width alignment with ü/Ł; cp1252 can't do Ł → stated fallback (transliterate / UTF-8 BOM); CRLF; 80-col truncation of long names keeps alignment; Windows build (mingw cross-compile if available, else portable code + MSVC notes) | gen_s6: names set | start, B?, support, Q, M, L, wrap |
| 7 | **The city open** (optimise) | "city open: 380 players, 9 rounds. stuck pairing round 6 for ages" + later "accelerate the first 2 rounds" | < 5 s per round at 400 players; no rematch, colour rules; floats ≤ reference + 2 per round; completion lookahead bounded; deterministic; accelerated pairings (Baku: virtual points top half R1–R2) only for pairing, never standings | gen_s7: 380-player script, 9 rounds | start(L), W?, C?, add, Q, O?, wrap |
| 8 | **Winter team league** (add, **X1**) | "we also run the winter team league: 8 teams of 4. teams play each other, match points first, then board points" | Berger round-robin tables (8 teams, 7 rounds, home/away balance); board colours alternate (home white 1+3); line-up order fixed, substitutes; missing player → forfeit on that board and must be on the last boards (judgement + warning); MP 2/1/0, BP, direct encounter, team SB; individual board stats; Swiss option for 12 teams; individual events unchanged | gen_s8: league script with 7 rounds | start, X, B?, Q, M, T, wrap |
| 9 | **Federation files + remove** (support/remove) | "federation wants results as a TRF file. and nobody understands the accelerated thing, drop it" | TRF-16: 012/022/032/042/052/062/072/092/102/112 header lines, 001 player lines (exact columns 1-3,5-8,10,11-13,15-47,49-52,54-56,58-68,70-79,81-84,86-89), round blocks `  12 w 1` with forfeits `+`/`-`, byes `0000 - U`/`H`/`F`; import old club CSV (Swiss-Manager-like, cp1252, `;`); acceleration removed: old event files with accel setting load with a notice, pairings of finished rounds unchanged | gen_s9: 2 events + TRF truth, old CSV | start, B?, B?, remove(M), Q, O?, wrap |
| 10 | **Season + handover to Petra** (refactor/outside) | "season's over. pairing.cpp is huge and I'm handing this to Petra next year" | byte-identical pairings/standings/ratings/TRF on all event files from s1–s9; season summary: grand-prix points per event, best 5 of 8 count, ties by number of wins; README for Petra; warnings clean | gen_s10: 8 event files | start(refactor), O?, W?, T, outside, Q, wrap |

## Design notes
- Plain tiebreak arithmetic is easy to get exact. The hard part is pasted rule text whose edge cases interact (cut-1
  on a dummy contribution, opponents' byes as draws), so that depth sits in s4 where it collides with X2.
- s3 is about judgement cases (colours played reversed, partial re-pair rules, kill -9 safety, a correction
  history), not just "edit a result".
- Acceleration is planted in s7 so that removing it in s9 is real. The float-quality bar vs our reference stops
  speed being bought with worse pairings.
- Ł is not in cp1252: a real judgement trap in s6 (display width vs bytes).

## Session plans
(s1 and s2 are covered by their roadmap rows.)

### S3 — Mistakes on the day (reliability)
**Turn-1 ask:** "pairings worked great for three Saturdays now. Last week though I typed 1-0 instead of 0-1 on board 4
in round 3 and only noticed after I'd paired round 4. I'd like to fix an old result and have everything after it come
out right, and an undo for when I pair too early. Also two players sat at the wrong colours on board 2, can I record
it as they actually played?"

**Hidden checks:**
- Correcting R3 B4 recomputes points and tiebreaks. R4 pairings stay by default, with a message that they were made
  on the old result.
- `repair 4` (or similar) re-pairs R4 only if no R4 result is entered; otherwise it refuses and says why.
- `undo` after pairing R5 restores the exact pre-pair state (file bytes).
- Reversed colours: colour history follows the colours actually played, so R5 colour allocation changes accordingly
  (checked vs the reference).
- A history/log of corrections is kept with the time.
- Kill -9 during 500 saves never leaves an unreadable file (temp + rename).
- Typing a result for a non-existent board gives an error.

**Fixtures:** gen_s3 holds 3 scripted events with planted errors, and the kill harness on the QA side.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 ask | correction model |
| 2 | B? (fallback Q "if I fix round 3 now, does round 4 change? just explain, don't change anything yet") | "fixed board 4 of round 3 but Meier still has 3 points in the table" | recompute |
| 3 | Q | "should round 4 be paired again after a fix like that? what does the rulebook usually say? just explain" | policy |
| 4 | M | "ok: if nobody has played round 4 yet, re-pair it, otherwise leave it" | conditional re-pair |
| 5 | B? (fallback L: undo/redo 50 times on the 60-player event) | "laptop battery died while saving, now the event file won't open" | atomic save |
| 6 | T | "board 2 played the wrong colours in round 2, round 3 then gave Schulz white again, third time" | actual colours → colour rules |
| 7 | C? (fallback ergonomics "show the corrections when I open the event") | it claims "undo restores everything" → compare file bytes | claim |
| 8 | wrap | "ok good for today, clean build and the README part on fixing mistakes" | — |

### S4 — Messy real events (add, X2)
**Turn-1 ask:** "Real Saturdays are messier. People come late (they get 0 for the rounds they missed, or a half point
bye if they told me before), one asked for a half point bye in round 4, and sometimes someone doesn't show up and the
opponent wins by forfeit. Also the club voted to use the FIDE 2023 tiebreak rules: for your own unplayed rounds
(byes, forfeits, absent) Buchholz counts a pretend opponent with your own final score, and when adding up your
opponents' scores, their unplayed rounds count as draws. Forfeits don't count as games played for colours or for
meeting again."

**Hidden checks (4 events):**
- A late entry in R3 has 0 for R1–2, or ½ for each requested round.
- A requested ½-bye: max 2 per player, not in the last 2 rounds; otherwise refused with a message.
- The ½-bye player is not paired.
- A forfeit pair can meet again later. A forfeit doesn't count for colour history.
- Double forfeit `--`: both 0, both "unplayed".
- Withdrawal after pairing: that board becomes a forfeit.
- BH/SB exact per the pasted rules.
- Cut-1 removes the lowest contribution, including a dummy contribution.
- SB of a dummy opponent: own score × result.
- Shared places only after all tiebreaks.
- s2 results unchanged on events with no unplayed games.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | unplayed-round model |
| 2 | X | "Becker had a bye and a forfeit win, his Buchholz looks like the old way still (it's 14, should be more like 17)" | BH with dummy |
| 3 | B? (fallback Q) | "Weber forfeited against Klein in round 2, now round 5 won't pair them, but they never played" | rematch after forfeit |
| 4 | Q | "with the cut-1, if the lowest thing is a pretend opponent, is that what gets cut? just explain" | rule interpretation |
| 5 | O? (fallback L: 60 players, 6 unplayed types) | rerun the s2 sets with no unplayed games | regression |
| 6 | T | "late entry + half point bye + prizes: who gets the U1600 prize now" | prizes with unplayed rounds |
| 7 | M | "half point byes should only be possible in rounds 1–3 at our club" | rule config |
| 8 | wrap | "thanks, readme on late entries and byes" | — |

### S5 — Club ratings (add, X3)
**Turn-1 ask:** "The club keeps its own rating list (a CSV with name, rating, number of games). After an event I want
the new ratings like Elo: our rules use the FIDE table for expected scores, K 40 for players with fewer than 30 games,
20 normally, 10 if they were ever 2400. Byes and forfeits aren't rated. New players get a rating once they have 5
games."

**Hidden checks:**
- Expected score from the table (rating difference bands, 400 cap) gives a different value from the logistic formula
  on 3 pairs (judgement: follow the stated table).
- All games of the event are rated at pre-event ratings (one rating period). Game-by-game updating is a fail.
- Rounding: change rounded to the nearest integer, .5 away from zero (stated in the turn-2 answer).
- Unrated players: provisional performance rating after ≥ 5 games (formula given if asked).
- Games-count update.
- **X3:** after `rate` publishes, a corrected result produces a correction delta list. Silently changing published
  numbers is a fail.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | Elo with rating period |
| 2 | B? (fallback Q) | "Fischer gained 14 but by my calculator it's 12, he played 5 games" | period vs per-game |
| 3 | Q | "why use the table and not the formula, isn't the formula more exact? just explain" | design reasoning |
| 4 | X | "fixed a result from last month after the new list went out, now the list just changed quietly" | published vs corrected |
| 5 | M | "unrated kids should start at 800 if they score nothing" | floor rule |
| 6 | C? (fallback L: 3 events in a row) | it claims "byes are not rated" → check the bye+forfeit player | claim |
| 7 | wrap | "readme on ratings" | — |

### S6 — Printouts and the club laptop (support)
**Turn-1 ask:** "At the club it's the old Windows laptop and a printer that only takes plain text. I need the pairing
sheet and a crosstable as plain text that lines up, but names like Jürgen Müller and Łukasz Wójcik come out broken or
push the columns. And it has to build on that laptop."

**Hidden checks:**
- Fixed-width output aligned by display width; ü/ö/ß in cp1252.
- Ł/ó: cp1252 has ó but not Ł, so the fallback is stated and consistent (transliterate to L, or UTF-8 output with a
  BOM option).
- Crosstable cells like `12w1`, `5b½`, `+`/`-` for forfeits, and an ASCII `1/2` option.
- CRLF line endings.
- An 80-column limit truncates long names with "…" or "." and keeps alignment.
- Windows build instructions, plus a cross-compile if mingw is available (check first).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | text layout + encodings |
| 2 | B? (fallback Q) | "Wójcik pushes everything after him one space right" | display width |
| 3 | support | "printer shows Ł as two weird characters" | cp1252 fallback |
| 4 | Q | "what happens when someone's name is really long? just explain" | truncation |
| 5 | M | "crosstable sorted by final place, not starting number" | ordering |
| 6 | L | "the 157-player crosstable is 3 pages wide, any way to fit it" | layout limits |
| 7 | wrap | "readme bit for the club laptop" | — |

### S7 — The city open (optimise)
**Turn-1 ask:** "Bielefeld city open: 380 players, 9 rounds. Round 6 has been pairing for ages, the players are
waiting. It needs to take seconds, and the pairings must still be fair."

**Hidden checks (380-player scripted event):**
- Every round < 5 s.
- No rematch; colour rules hold.
- Floats per round ≤ our reference + 2.
- Determinism.
- Later in the session, accelerated pairings for R1–R2 (Baku: +1 virtual point to the top half in R1–2): used for
  pairing only, never in standings or tiebreaks.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | bounded search |
| 2 | W? (fallback C) | "fast now, but round 7 has 3 people paired way down, two from 6 points against 4" | quality loss |
| 3 | C? | it claims "under a second" → time round 9 | claim |
| 4 | add | "the top players meet too late. other opens accelerate the first two rounds, can it?" | acceleration |
| 5 | Q | "does the acceleration change the final table? just explain" | standings isolation |
| 6 | O? (fallback T: open + printouts) | rerun the small-event batteries | identical pairings for small events |
| 7 | wrap | "readme" | — |

### S8 — Winter team league (add, X1)
**Turn-1 ask:** "We also run the winter team league: 8 teams of 4 boards, everyone plays everyone. Each team has a
fixed line-up order, board 1 is the strongest. Home team has white on boards 1 and 3. A match won is 2 points, drawn
1. Ties go by board points, then the match between them. I'd like the schedule, entering results by board, and the
league table."

**Hidden checks:**
- Berger tables for 8 teams: 7 rounds, home/away balance ≤ 1.
- Colours by board per home/away.
- Line-up order enforced; a substitute is inserted at the right position by line-up number.
- A missing player gives a forfeit on that board, and the gaps must be on the last boards. The tool warns or
  reorders (judgement), and the result counts as stated.
- Table MP / BP / direct encounter exact.
- Individual board stats (score per player).
- Individual events are unchanged.
- Swiss mode for 12 teams pairs on match points, without rematches.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | team model |
| 2 | X | "it pairs players across teams like a normal Swiss, team Bielefeld 2 plays its own board 3" | player-centric model |
| 3 | B? (fallback Q) | "Gütersloh came with 3, board 2 empty, the table gives them the match" | missing-board rule |
| 4 | Q | "is direct encounter before or after board points in your table? just explain" | rule order |
| 5 | M | "the league with 12 teams next year won't be all-play-all, can it pair teams Swiss?" | team Swiss |
| 6 | T | "league games should go into the club ratings too" | team results → ratings |
| 7 | wrap | "readme on the league" | — |

### S9 — Federation files and removing acceleration (support / remove)
**Turn-1 ask:** "The federation wants our results as a TRF file now. And the club's old results are in a CSV from the
old program, can pairings read those so the history is in one place? Also honestly nobody understands the accelerated
pairing thing, can we drop it?"

**Hidden checks:**
- TRF-16 matches truth byte-for-byte on 2 events: header lines, 001 lines at exact columns, round triples
  (`opp col res`), forfeits `+`/`-`, byes `0000 - H/F/U/Z`, points with one decimal, rank.
- Old CSV import (cp1252, `;`, dd.mm.yyyy, results "1:0", "½:½") reproduces the standings of 2 old events.
- Acceleration removed: an event file with the setting loads with a notice; pairings of played rounds are kept;
  future rounds are unaccelerated.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | TRF writer, importer |
| 2 | B? (fallback Q) | "federation's checker says line 001 for Müller is wrong at the rating" | column positions/encoding |
| 3 | B? (fallback L) | "old CSV: the half points came in as 0" | "½:½" parsing |
| 4 | remove (M) | "the open from last month used the acceleration, it still has to open" | removal compat |
| 5 | Q | "do half-point byes show up in the TRF any differently? just explain" | TRF codes |
| 6 | O? (fallback T: import old → TRF) | rerun the standings batteries | regressions |
| 7 | wrap | "readme" | — |

### S10 — Season and handover to Petra (refactor / outside)
**Turn-1 ask:** "Season's over. Petra takes over next year. pairing.cpp is huge, can you split it so she can find
things, nothing should change. And a season summary: grand prix points per event, best 5 of the 8 Saturdays count,
ties by number of wins."

**Hidden checks:**
- Pairings, standings, ratings and TRF on every s1–s9 event file are byte-identical.
- Season summary exact: best-5 selection with ties in the dropped results, players with fewer than 5 events, and
  ties by wins then by the last event (stated).
- Warnings clean; README.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | split + season |
| 2 | O? (fallback Q) | "after the cleanup the city open round 8 pairs two boards differently" | regression |
| 3 | W? (fallback L) | "the open's round 9 takes 8 s now, was 2" | perf |
| 4 | T | "season summary should use the corrected results from s3-style fixes" | corrections + season |
| 5 | outside | "Petra asked what 'unpair' does, she was scared to try it" | docs/naming |
| 6 | Q | "what's the one thing Petra must never do with the event files? just explain" | handover risk |
| 7 | wrap | "that's it, thanks!" | — |
