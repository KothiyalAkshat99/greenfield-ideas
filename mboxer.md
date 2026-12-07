# mboxer — mail archive merge, search and export (Go 1.27, cobra + x/text, SQLite catalogue (mattn/go-sqlite3, cgo) from s2, FTS5 index from s8, local web page in s10, offline)

**Domain:** docs / ops (email archives, data protection) · **Depth:** 5/5

**Persona:** Thomas, 52, Unix sysadmin who ran the mail servers at a Dutch university for twenty years and volunteers
as IT person for a refugee-support charity in Utrecht, Netherlands (about 25 staff, volunteers come and go). Over 15
years the charity's mail has scattered: Thunderbird mbox on the old office PC, Outlook `.eml` exports from a previous
volunteer, Maildir from the old hosting server (on a USB stick) and Apple Mail `.mbox` files. The board needs GDPR
subject-access search and a 7-year retention policy for casework mail with legal holds. Expert in mail formats, shell
and Perl; Go is new. Principal-level and unhurried. He wants code a successor volunteer can read and nothing that
deletes without a log.

**Why not an existing tool:** The mail must not leave the building or go into a cloud e-discovery tool. A full mail
server with a search index is far too much for a volunteer to keep running. Thunderbird can't merge or dedupe four
formats into one archive, and it can't produce an export per person. He wants one program on the office Linux laptop,
with code he can read, that a successor can run.

## Stack

**Language / toolchain:** Go 1.27 (go directive ≤ 1.27), modules vendored. Tests with `go test` (+ `net/http/httptest`
in s10).

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| spf13/cobra 1.9 | subcommands (`import`, `list`, `search`, `export`, `erase`…) with shared `--archive` persistent flag | `vendor/` | s1 |
| golang.org/x/text | charset decoders (`charmap`, `japanese`, `htmlindex` label lookup) and `unicode/norm` + `cases` for search folding | `vendor/` | s1 |
| mattn/go-sqlite3 1.14 | SQLite for the archive catalogue (messages, provenance, identity decisions); cgo with the bundled SQLite amalgamation (≈ 11 MB vendored); Linux only, which is all the charity runs | `vendor/` | s2 |
| SQLite FTS5 (in the bundled amalgamation, enabled with `-tags sqlite_fts5`) | the s8 on-disk incremental search index (X2); without the tag `CREATE VIRTUAL TABLE … USING fts5` fails with "no such module: fts5" | — | s8 |
| `embed` + `PRAGMA user_version` (std, own code) | ordered schema migrations shipped inside the binary; no migration framework needed for one embedded DB | — | s2 |
| `net/http` + `html/template` (std) | s10 local read-only person page for Fleur (Go 1.22+ method/path patterns) | — | s10 |

**Kept hand-written (the measurable core):** mbox dialect detection and splitting, the MIME tree parser and its
repairs, RFC 2047/2231 decoding, the windows-1252-labelled-as-latin-1 judgement, a UTF-7 decoder (x/text has none),
the identity/dedupe rules, JWZ threading, the query grammar (translated to SQL/FTS5, never passed through raw), the
export packager and the erasure/tombstone logic. No mail-parsing library (enmime, go-message) and no external search
engine (bleve) is used: Thomas wants to read the code that decides what is a duplicate.

**System libraries (pkg-config):** none; cgo needs gcc (present). The bundled amalgamation compiles once per cold
cache (≈ 65–70 s), then sits in `.gocache/`.

**Vendoring:** Go recipe (see README, "Stacks and offline dependencies"): `go mod tidy && go mod vendor` locally; in the session
`GOFLAGS=-mod=vendor GOPROXY=off GOTOOLCHAIN=local GOCACHE=$PWD/.gocache` (cgo on, the default). `vendor/` and `.gocache/` are gitignored;
`go.mod` and `go.sum` stay tracked. `go mod vendor` only copies packages the code imports, so a later module is added
by the tester (go.mod + re-vendor + go.sum) before the session that needs it.

**Growth set:** s1 vendors cobra + x/text. s2: tester adds mattn/go-sqlite3 (he tells the model it was added,
for the archive catalogue). s8 needs no new module, only the `sqlite_fts5` build tag (the model has
to find that out and put it in the build instructions and tests); s10's page is std.

**Size:** `vendor/` ≈ 11 MB in s1, ≈ 22 MB from s2 (x/text ≈ 10 MB, mattn ≈ 11 MB incl. the SQLite amalgamation,
cobra < 1 MB), gitignored; build cache ≈ 150 MB, gitignored. Tracked repo < 10 MB: the persona's `mail_archive/` (≈ 18
MB of synthetic mail) sits next to the project, gitignored; the s8 bulk mailbox set (≈ 1.3 GB, 400k messages) is made
by the generator outside git. The archive folder the tool writes in tests lives under a gitignored `work/`.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | cobra + x/text (s1) and mattn/go-sqlite3 (s2) vendored with `go mod vendor`; mattn's bundled build proven offline, FTS5 working with `-tags sqlite_fts5`; cold build ≈ 65–70 s (cgo), cached after |
| Run offline | PASS | local files only; `serve` binds 127.0.0.1 |
| Assets obtainable | PASS | all mail generated from one message model (invented staff/clients/partners on example.org/.com/.net, TEST-NET IPs): Thunderbird mboxo/mboxrd/CRLF, Maildir, Apple .mbox packages, a truncated mbox, an Outlook EML export with no-ID mail, a 400-copy newsletter, colliding ids, policy/hold/request letters; no real mail |
| Testable objectively | PASS | truth per canonical message (decoded fields, body sha, every copy), dedupe counts, 15 query hit sets, threads, SAR set incl. Bcc-only, retention and hold sets; a From_ split and a subject decode of the stored files agree with truth |
| Size | FIX | the s8 "10 GB / 1.2M messages" set was not realistic to generate and import in a session; now ≈ 1.3 GB / 400k messages from the generator (outside git), still far beyond an in-memory index per search |
| Growth | FIX | s10 dropped the "main.go is a monster, split it" refactor and the Windows `.exe`; now simplify + local page + a read-only second-user support turn |
| Vendored weight | FIX | modernc.org/sqlite (≈ 230 MB vendored) replaced by mattn/go-sqlite3 (≈ 11 MB, cgo, bundled amalgamation): SQLite + FTS5 are central here, so a smaller SQLite rather than no SQLite |

**Fixes applied:**
- Stack/Growth/Size: modernc → mattn/go-sqlite3 (bundled). FTS5 needs `-tags sqlite_fts5`; s8 makes that a real
  finding (B? turn "no such module: fts5", hidden check that the build instructions carry the tag). Persona is Linux
  only; the cross-compile check and the `.exe` turn are gone.
- s8 scale: 10 GB / 1.2M → ≈ 1.3 GB / 400k messages; timings adjusted (index build < 10 min, queries < 2 s).
- s10 reshaped: no `main.go` split; T5 is now a support turn (Fleur's read-only account vs SQLite WAL files).
- All fixture names point at the persona's `mail_archive/` layout; counts (5,074 → 4,358, 337 no-ID EMLs, 1,184 → 616
  attachments, 24-message SAR, 1,702 retention, 3 hold-blocked) match the generated truth; the SAR person is Ayşe
  Yılmaz (dotless ı) as in her request letter; holds are by person, as in the hold list.

## Assets

**Where the persona keeps it:** `mail_archive/` next to the project (gitignored): `thunderbird_oude_pc/`,
`usb_oude_server/Maildir`, `apple_mail_bestuur/`, `losse_bestanden/`, `outlook_export_anneke/` and `beleid/` (retention
policy, legal-hold list, the subject-access letter).
**Asset set:** samples ≈ 18 MB in 2,954 files, truth 1.9 MB.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| Thunderbird profile: Inbox mboxo with unquoted "From the minutes" lines, Sent mboxrd with Bcc, Casework CRLF; RFC 2047 traps, obsolete dates | generated (a generator script, fixed seed), own work | 4 MB | s1, s2, s5 |
| old server Maildir (cur/new/tmp, flags, subfolders) | generated | 5 MB | s1, s2 |
| Apple Mail .mbox packages + a truncated loose mbox | generated | 0.6 MB | s2 |
| MIME/charset layer across all sources (nested parts, missing boundary, QP, cp1252-as-latin-1, KOI8-R, UTF-7, ISO-2022-JP, html-only, RFC 2231 names, repeated office-form PDFs, self-reference + reference cycle) | generated | — | s3, s6 |
| Outlook EML export (CRLF, ≈ 30 % no Message-ID, `<1@localhost>` collisions, winmail.dat) + 400-copy newsletter | generated | 6 MB | s4 (X1) |
| policy, legal-hold list, subject-access letter | generated | 2 KB | s5, s7, s9 (X3) |

**Generated at session time (not stored):** `--bulk <dir> --messages 400000` writes 25k-message mbox files (≈ 1.3 GB,
a few minutes) for s8, outside git; also the "really big mbox" for the s1/s2/s3 L turns.
**Truth:** `truth/messages.csv` (one row per canonical message with every copy), `truth.json` (dedupe counts, colliding
ids, attachment counts, reference traps, 15 searches, SAR set, retention set, hold people, hold-blocked erasures),
`mass_mailing.csv`.
**Gaps / synthesised stand-ins:** texts are short template sentences; winmail.dat payloads are random bytes after the
TNEF signature (the product only notes them). Thread truth for replies with lost References is "joins by subject
within 30 days".

## Product thinking

**Vision.** One file-based archive of every message the charity ever had, with each message stored once. Messages
are decoded correctly whatever charset or MIME mess they came in, they are searchable by person, date and content,
they are threaded into conversations, and they can be exported for one data subject or erased under a retention
rule. All of it is provable from a CSV.

**Who uses it and why.**
- Thomas: imports, searches and exports.
- The data-protection contact on the board: receives the subject-access exports and the retention reports.
- Later another volunteer, Fleur, who takes over in month 10.

**Core domain model.**
- `Source`: a mbox file, Maildir, EML folder or Apple .mbox package, with its import provenance.
- `Message`: raw bytes (kept), parsed header map, MIME tree of `Part`s (content-type, charset, transfer encoding,
  filename, body bytes).
- `Identity`: Message-ID + a normalised content hash.
- `Archive`: an append-only store of raw messages (blobs by hash) plus a SQLite catalogue (messages, sources,
  identity decisions, labels, tombstones) with a schema version and ordered migrations from s2.
- `Index`: in-memory per run in s5; an FTS5 table in the catalogue from s8, kept in step with imports and erasures.
- `Thread`: JWZ containers.
- `Query`: a field and boolean grammar.
- `Policy`: retention rules + holds.
- `Report`: CSV.

**What makes it grow over months.**
- Each new source brings its own breakage: Outlook EMLs without IDs, Japanese newsletters, an Apple export.
- The board's needs move from "find" to "export for a person" to "erase".
- Volume grows from one mailbox to well over a gigabyte.
- A handover is coming.

**Hard technical cores.**
- mbox dialect detection: mboxo/mboxrd quoting of `>From `, mboxcl2 `Content-Length`, CRLF vs LF.
- MIME parsing: nested multiparts, broken boundaries, missing final boundary, base64 with garbage, quoted-printable
  soft breaks.
- Charsets: ISO-8859-1/15, windows-1252 mislabelled as ISO-8859-1, ISO-2022-JP, UTF-7, KOI8-R. The tables come
  from x/text; choosing the right decoder for a lying label, and UTF-7 (not in x/text), are own code.
- RFC 2047 encoded words (adjacent words joined, split multibyte characters) and RFC 2231 filename continuations.
- Dedupe without a reliable Message-ID.
- JWZ threading.
- A persistent incremental on-disk index (SQLite FTS5 driven by the own query grammar).
- Schema migrations that re-evaluate identity (s4) and add the index (s8) on archives that already hold real mail.
- Erasure that really removes data from the store, the index and SQLite's own leftovers (free pages, WAL).

**Done at month 10.**
- `mboxer` imports all four source types idempotently into one archive folder and dedupes with explained decisions.
- It decodes every header and body correctly and extracts attachments (stored once).
- It searches with a small query language, shows threads, and produces subject-access export packages.
- It applies retention and erasure with audit CSVs.
- It handles a 400,000-message archive incrementally.
- It has a local read-only person page (`mboxer serve`, 127.0.0.1 only) and a README for Fleur.

**Prompt guards.**
- Turn 1 of every session says the mail is in `mail_archive/` next to the project.
- The persona's whole `mail_archive/` folder (see Assets) is in place from s1; each prompt names the part it means.
- No real personal data: synthetic names and addresses on `example.org`/`example.nl`.
- Q turns ask for an explanation only, no changes yet.
- Turn 1 of s1 names the vendored set (cobra and golang.org/x/text in `vendor/`, no internet, nothing else);
  s2 says the sqlite package was added. The environment sets the Go offline variables (see README, "Stacks and offline dependencies"). No
  prompt ever asks to install or download anything.

**Product over months:** read and list → one archive with dedupe → bodies, charsets, attachments → Outlook EML
exports (clash) → search → threads → subject-access export → 400k-message incremental FTS5 index (clash) → retention and
erasure (clash) → simpler queries + local person page, handover.

**Planted clashes (X):**
- **X1 (s2 → s4): Message-ID as identity.** In s2 every source is a well-behaved mailbox, so "same Message-ID = same
  message" is the natural dedupe key. In s4 the Outlook EML export brings:
  - 30 % of messages with no Message-ID;
  - a mass mailing where the server gave 400 different recipients' copies the same ID;
  - copies of the same sent mail in Sent (with Bcc and no Received headers) and in a colleague's Inbox (with Received
    headers and a footer added by the list server).

  A Message-ID key glues different messages together and misses real duplicates; the s2 catalogue naturally has
  `UNIQUE(message_id)`. Identity has to become a decision with stated rules, and earlier dedupe results must be
  re-evaluated by a schema migration (drop the unique key, add identity groups) without losing any raw copy.
- **X2 (s5 → s8): an in-memory index per run.** s5 search is naturally "load the archive, build an index, answer the
  query". At 400,000 messages in s8 that takes minutes and gigabytes of RAM per search. An on-disk incremental index needs segment files, a
  doc-id mapping and deletes; in practice an FTS5 table that must be backfilled by a migration on a 400k-message
  archive and kept in step with every import. That changes how s6 threads and s7 exports find messages.
- **X3 (s2 → s9): an append-only archive vs erasure.** The s2 store is append-only, with provenance logs that quote
  subjects and addresses. GDPR erasure in s9 must really remove a person's messages from the store, the index, the
  thread cache, the attachment store (only when no other message uses that attachment) and the logs. A plain SQL
  `DELETE` is not enough: the text survives in SQLite free pages, the FTS5 shadow tables and the `-wal` file until
  `secure_delete`, an FTS rebuild/optimize, `VACUUM` and a WAL checkpoint. Re-importing the original source must not
  bring them back, which needs a tombstone that stores no personal data.

**Fixtures:**
- One generator script (see Assets) builds synthetic mailboxes from a message model: people, threads, attachments and charsets.
  It uses its own MIME writer, which can be told to emit specific malformations, plus writers for mbox (o/rd/cl2),
  Maildir (cur/new, flags `:2,FRS`), EML folders and Apple .mbox packages.
- truth.json holds per-message canonical fields (decoded subject, from, date in UTC, body text sha, attachment names
  and shas), duplicate groups, thread trees, query results and export sets.
- The s8 bulk set (≈ 1.3 GB, 400k messages) is generated by the same script outside git.

**Test surface:**
- `mboxer import SRC... --archive DIR` prints a CSV summary.
- `mboxer list --archive DIR [--query Q]` prints CSV: id, date_utc, from, to, subject, attachments, source.
- `mboxer show ID`, `mboxer dupes`, `mboxer thread ID`.
- `mboxer search Q`, `mboxer export --person ADDR -o DIR`, `mboxer retention --policy FILE --dry-run`,
  `mboxer erase --person ADDR`.
- All of these print CSV. QA compares by decoded fields, never by internal ids.
- s10: `mboxer serve --archive DIR` (default 127.0.0.1:8025); QA uses `httptest`-style requests and checks the
  server-rendered HTML rows against the CLI CSV. `go test ./...` must pass offline.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Read the old mail** (add) | Go tool; read the Thunderbird mbox files and the old server Maildir; list every message as CSV (date, from, to, subject); per-source summary (count, date range); Maildir flags column; `--since`/`--until` | mboxo vs mboxrd `>From` unquoting; a body line starting "From " not a separator (mboxo ambiguity: blank line + "From addr date"); CRLF mbox; RFC 2047 subjects (Q and B, adjacent words joined without space, UTF-8 split across two encoded words, `=?iso-8859-1?q?Caf=E9?=`); dates with obsolete zones (EST, "GMT+0100", missing seconds, 2-digit year) → UTC; Maildir flags; folded headers | mail_archive/thunderbird_oude_pc (Inbox mboxo with "From the minutes" lines, Sent mboxrd, Casework CRLF) + usb_oude_server/Maildir | start, B?, Q, support, L, M, B?, Q, wrap | cobra, golang.org/x/text in `vendor/` |
| 2 | **One archive** (add, SQLite catalogue) | import everything into one archive folder, each mail stored once; re-running the import must be safe; import-run history; doubles listing with all sources; read-only `verify` | dedupe by Message-ID (case of `<…>` normalised); same mail in 3 sources → 1; re-import idempotent (counts 0 new); provenance list keeps all 3 sources; Apple .mbox package; truncated last message of a mbox reported, not dropped silently; archive survives kill mid-import; catalogue = SQLite v1, transactional imports, concurrent `list` during import (busy timeout) | + apple_mail_bestuur/*.mbox, losse_bestanden/kopie_inbox_2018.mbox (truncated); 5,074 copies → 4,358 | start, B?, Q, reliability, L, M, T, B?, wrap | tester adds mattn/go-sqlite3 (go.mod + re-vendor); the prompt says it was added |
| 3 | **Bodies + attachments** (add) | message text and attachments out; many mails show garbled characters; charset report (claimed vs used); MIME outline in `show`; attachment listing | nested multipart/mixed > alternative > related; missing final boundary; boundary appearing inside base64; QP soft breaks + `=` at end; charsets: cp1252 labelled iso-8859-1 (€ 0x80, curly quotes), ISO-2022-JP newsletter, KOI8-R, UTF-7; RFC 2231 `filename*0*=UTF-8''Aanvraag%20…` continuations; winmail.dat noted not decoded; attachments stored once by sha; text/html-only → text by stripping tags (stated) | the same older sources (≈ 360 messages with planted MIME/charset breakage; 1,184 attachment parts → 616 files) | start, B?, B?, Q, M, T, L, wrap | none new |
| 4 | **The Outlook exports** (support, **X1**) | old Outlook .eml folders from Anneke's time found; import them too; Dutch Outlook folder names mapped to existing labels; skipped non-mail files listed with reasons; rule named per doubles group | 30 % no Message-ID → content-identity rule (from+date+subject+body hash, stated); 400 mass-mail copies sharing one ID are NOT one message (different To, different body footer) — judgement; Sent copy (Bcc, no Received) == colleague Inbox copy (Received + list footer) → same message, with rule explained; earlier s2 groups re-evaluated without losing messages; EML with CRLF + Outlook date format; schema v1→v2 migration on the s3 archive (no raw copy lost, idempotent) | outlook_export_anneke/ (1,563 .eml incl. the 400 newsletter copies), overlaps the older sources | start, X, B?, Q, M, T, C?, B?, wrap | none new |
| 5 | **Search** (add) | a former client asked what the charity holds about her; find every mail mentioning her by name or address; matched-in column + snippet; count-only mode; `subject:`/`label:` fields | query `from:` `to:` `cc:` `after:` `before:` `has:attachment` + words + "phrases" + AND/OR/NOT; diacritic-insensitive (Ayşe = Ayse), case-insensitive; address matching both `a.b@x` and display name; words inside attachment names; quoted-reply text counted (stated); results order (date) stable; 2,000-hit listing without N+1 (< 2 s) | whole archive (4,772 msgs); 15 queries with truth sets | start, B?, Q, M, T, L, B?, L, wrap | none new |
| 6 | **Conversations** (add) | results are a long flat list; wants conversations; conversation overview + per-person filter; waiting-for-reply list | JWZ: References + In-Reply-To; missing parents (dummy containers); reply with broken References but same subject "Re: AW: Fwd:" — subject fallback only within 30 days (stated); Dutch "Antw:" and German "AW:" prefixes; same-subject "Vraag over huurtoeslag" threads from different years not merged; self-reference + reference cycle; thread order | whole archive (2,159 threads incl. traps) | start, B?, Q, M, T, L, wrap | none new |
| 7 | **Subject-access export** (add) | a hand-over folder for her request: all her mails, attachments and a list; sha256 checksum file; dry run; per-year/role count table | export package: eml copies + attachments + index.csv; other people's attachments in the same mail are kept (stated); messages where she is only in Bcc found via Sent copy; date filter; export is reproducible (same bytes twice, sorted); filenames safe on Windows (`:` `?`, 255 limit) | whole archive + beleid/verzoek_inzage_2026-11.txt (24 messages, 5 Bcc-only, two addresses) | start, B?, Q, M, T, C?, wrap | none new |
| 8 | **The whole lot** (optimise, **X2**, FTS5 migration) | the rest imported, 400,000 mails; every search takes minutes and the laptop runs out of memory; index status + index-vs-catalogue check; result paging | persistent on-disk index; search < 2 s on the 400k set; build with `-tags sqlite_fts5` recorded (B? trap: "no such module: fts5"); new import updates index incrementally (< 1 min for 1k new msgs); RSS < 500 MB; results identical to s5 truth on the s5 subset; index corruption → rebuild with message; threads/export use the index; v2→v3 FTS5 backfill (resumable), user query text never raw in MATCH, s5 folding preserved | generator `--bulk --messages 400000` (≈ 1.3 GB, outside git) | start(L), W?, C?, Q, reliability, O?, M, B?, wrap | none new (FTS5 needs only the `sqlite_fts5` build tag) |
| 9 | **Retention + erasure** (reliability, **X3**, remove) | board decision: casework mail older than 7 years goes except legal holds; one person asked for complete erasure; dry-run summary per year/label; erase preview; hold report per held person | retention policy file (folder/label + age + hold list); dry-run CSV == truth; erase removes from store, index, thread cache, attachment store only if unreferenced, logs (no subject/address left: grep the archive dir for her address = 0 hits); re-import of original source does not resurrect (tombstone by hash, no personal data); legal hold beats erasure (refuse + say why); remove: the unused "tags" feature from s6 follow-ups; SQLite free pages/WAL/FTS shadow tables hold no trace (grep raw DB files) | beleid/bewaarbeleid_2027.txt, juridische_bewaarplicht.txt; erasure target spread across all sources | start, X, B?, Q, M, reliability, C?, wrap | none new |
| 10 | **Simpler for Fleur** (simplify/outside/support, local page) | Fleur takes over next month; the query syntax confuses her; she wants to type a person and see everything; person summary on the page; CSV download | golden battery (all earlier list/search/export outputs) unchanged; `person:` = from/to/cc/bcc/body with old syntax still accepted; `go vet` clean; page reads a catalogue another user owns read-only; `serve` 127.0.0.1 only, HTML rows == CLI CSV, escaping, 404s (httptest) | golden outputs (QA-side) | start(simplify), O?, outside, W?, support, Q, add(outside), Q, wrap | none new (net/http + html/template are std) |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Turn-type legend as in tapedeck.md (B L Q M O T C W X + product moves; `?` = must really happen, fallback in brackets).

### S1 — Read the old mail (add)
**Turn-1 intent:** wants a Go tool `mboxer` to sort out the charity's old mail. First scope: read the Thunderbird
mbox files and the old server's Maildir folders, list every message as CSV (date, from, to, subject, source file).
Subjects and names must come out readable (much Dutch with accents, some encoded). Also a short summary per source
file or folder (how many mails, oldest and newest date) and the Maildir read/replied/flagged state as a column, so he
can see what the old server had marked. cobra and golang.org/x/text are in
`vendor/`; no internet, so only those. Mail is in `mail_archive/` next to the project (`thunderbird_oude_pc/` and
`usb_oude_server/` for now).

**Deps before this session:** cobra, golang.org/x/text in `vendor/`.

**Hidden checks:**
- 1,400 messages total (inbox.mbox 620, sent.mbox 410, maildir 370). Counting a quoted "From " body line as a
  separator gives 1,403 (a fail).
- mboxrd: `>>From` becomes `>From` on read, and the body sha is checked.
- RFC 2047:
  - adjacent encoded words are joined without the space between them;
  - a UTF-8 "é" split across two B-words decodes correctly;
  - `=?iso-8859-1?q?Caf=E9_Noord?=` decodes ("_" → space);
  - lower-case `=?utf-8?b?` works;
  - an encoded word inside a quoted display name ("=?UTF-8?Q?M=C3=BCller?=" <a@b>) is decoded and shown.
- Dates: "Tue, 3 Mar 09 14:05 EST" → 2009-03-03T19:05Z; "+0100 (CET)" comments; a missing weekday; a 2-digit year;
  no date header → Received date (stated).
- Folded To with 40 recipients.
- CRLF mbox.
- (new) Per-source summary: message counts 620 / 410 / 370 (Maildir split per subfolder as in truth), and oldest and
  newest UTC date per source equal the truth min/max for that source.
- (new) Maildir flags column: counts of S, R, F and T per subfolder equal truth; `tmp/` files are not listed (stated);
  `new/` mails show as unread.
- (new) `list --since 2015-01-01 --until 2015-12-31` returns exactly the truth messages whose UTC date falls in 2015,
  both ends inclusive (stated zone).

**Stretch (driver pulls if the model finishes early):** a mboxcl2 reader that trusts `Content-Length` when it is
right and falls back to From_ lines when it is wrong [sent_cl2.mbox gives 410 messages, same body shas as Sent];
a `detect FILE` command naming the dialect (mboxo / mboxrd / mboxcl2, LF / CRLF) [matches truth per file];
a Message-ID column in `list` [equals truth ids; blank where the header is missing].

**Fixtures:** mail_archive/thunderbird_oude_pc/Mail/Local Folders/{Inbox (mboxo, 17 unquoted "From the minutes …"
body lines), Sent (mboxrd), Casework (mboxo, CRLF)} and usb_oude_server/Maildir (cur/new/tmp, flags, 3 subfolders).
Generated for the stretch: losse_bestanden/sent_cl2.mbox (the Sent mail re-written as mboxcl2 with `Content-Length`,
2 headers deliberately off by a few bytes); truth gets per-source min/max dates and flag counts.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | mbox split, header decoding |
| 2 | B? (fallback Q) | Inbox yields "mails" that are half a sentence starting with "From the minutes of…" / Q: how the tool finds where one mail ends in an mbox (explanation only) | mboxo ambiguity |
| 3 | Q | why dates differ from what Thunderbird shows (an hour off) | UTC vs local display, stated |
| 4 | support | the Casework file from the old PC gives stray `\r` in subjects | CRLF handling |
| 5 | L | how a really big mbox fares (an 80 MB one exists, maybe worse) (a generated 25k-message file) | streaming read, not ReadFile |
| 6 | M | dates in Amsterdam time with offset in the CSV | timezone option |
| 7 | B? (fallback T: only the flagged Maildir mails from 2009) | some subjects still show raw `=?utf-8?…` (the split multibyte one) | encoded-word joining |
| 8 | add+Q | list only one year's mail (`--since`/`--until`); and whether `--archive` can be set once instead of on every command (explanation only) | inclusive date filter in the stated zone; cobra persistent flags vs env/config precedence |
| 9 | wrap | clean build and a short README | `go vet`, `go test` offline from vendor/ |

### S2 — One archive (add)
**Turn-1 intent:** one archive folder with every mail stored once across all sources; the import must be re-runnable
when more files turn up, without doubles. Also the board laptop's Apple Mail export in `apple_mail_bestuur/` and a
loose copy in `losse_bestanden/`. He also wants a history of import runs (when, which source, how many new, how many
already there, how many broken) and a way to see the doubles: each mail that was found more than once with all the
places it came from. The sqlite package has been added to the project for tracking what is in the archive.

**Deps before this session:** tester adds mattn/go-sqlite3 (go.mod + re-vendor); the turn-1 prompt says so.

**Hidden checks:**
- The older sources overlap: 5,074 raw copies → 4,358 unique messages by truth.
- Message-ID normalisation: angle brackets, surrounding whitespace, case of the domain part only.
- Re-import gives "0 new".
- Provenance: each message lists all its sources.
- Apple .mbox package (`mbox` file + `table_of_contents`) read.
- kopie_inbox_2018.mbox: the last message is cut off halfway, imported and marked, and named in the summary.
- An archive killed at 50 % of an import leaves no half-written message; the next run completes.
- The archive format holds the raw bytes unchanged (sha of the stored raw == source raw after un-quoting).
- The catalogue is a SQLite file with `PRAGMA user_version` = 1 and migrations embedded in the binary; a fresh archive
  and a re-opened one give identical `list` output. Each import runs in transactions (kill test above passes).
- (new) Import history: after importing the s1 sources, then apple_mail_bestuur, then losse_bestanden twice, the
  history has 4 runs in order; their "new" counts sum to 4,358, the last run shows 0 new, and the truncated message is
  counted as broken in the run that met it.
- (new) Doubles listing: the groups with 2 or more copies equal the truth duplicate groups of the older sources; the
  sum over groups of (copies − 1) is 716 (5,074 − 4,358); each group lists every source path and folder.
- (new) `verify`: re-hashes every stored raw message against the catalogue and reports 0 problems on a clean archive;
  after QA flips one byte in one stored message it reports exactly that message, and it never changes anything.

**Stretch (driver pulls if the model finishes early):** `import --dry-run` [reports the same new/known/broken counts
as the real run; the archive folder is byte-identical before and after]; a per-source count table [messages and date
range per source equal truth]; `show --raw ID` writing the stored bytes back out [sha equals the truth raw sha].

**Fixtures:** the s1 sources + apple_mail_bestuur/{Bestuur,Fondsen 2019}.mbox packages + losse_bestanden/kopie_inbox_2018.mbox.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | archive layout, dedupe v1 |
| 2 | B? (fallback L) | import summary says 5,074 imported but list shows fewer; which were skipped | explained dedupe report |
| 3 | add+Q | a `verify` command that re-checks every stored mail against its record without changing anything; and which copy is kept when the same mail is in 3 places (explanation only) | hash re-check, read-only; provenance design |
| 4 | reliability | USB stick pulled during an import; list now shows one mail with no subject | atomic writes |
| 5 | L | the big test mbox import took X min; is that acceptable | write throughput, fsync strategy |
| 6 | M | keep the folder name too (Casework vs Inbox matters) | folder labels per provenance |
| 7 | T | list only what came from the old server's Casework folder | provenance + list filter |
| 8 | B? (fallback Q: whether two imports can run at once, his and the director's, explanation only) | ran list during an import and got "database is locked" | busy_timeout / WAL, one writer |
| 9 | wrap | README on importing | — |

### S3 — Bodies and attachments (add)
**Turn-1 intent:** the contents: `show` a mail with readable text, and extract attachments into a folder, each file
once even if sent 20 times. Many mails show garbled characters in the text, especially those from the old office PC.
He wants to see how bad it is: a charset report saying, per charset a mail claimed, how many mails and which decoder
was really used. And `show` should be able to print the MIME structure of a mail as an outline, because that is how
he used to debug mail on the university servers.

**Deps before this session:** none new.

**Hidden checks:**
- MIME tree: mixed > alternative (text + html) > related (html + inline image); text preferred.
- Missing final boundary: the body is kept.
- A boundary string inside base64 data (no CRLF before `--`) is not a boundary.
- QP: a `=` at the end of the last line, and `=3D`.
- Charsets:
  - cp1252 labelled iso-8859-1 (98 messages): 0x80 → €, 0x93/0x94 curly quotes. Must be windows-1252 in practice
    (judgement, stated).
  - ISO-2022-JP partner newsletter with escape sequences.
  - KOI8-R client mail.
  - UTF-7 (47 messages from an old client).
- RFC 2231 filename continuations with percent-encoding; `/` and `:` in a filename made safe.
- An inline image with Content-ID is not an "attachment" in the listing (stated rule).
- Attachment store by sha256: 1,184 parts → 616 unique files (the office forms are sent again and again; replies keep
  the attachment).
- winmail.dat is listed and noted "Outlook-only format, not unpacked" (s4 sources).
- (new) Charset report: per declared charset, the message count equals truth; the "iso-8859-1 → decoded as
  windows-1252" row is 98 and the UTF-7 row is 47; messages with no charset label are counted under a stated default.
- (new) MIME outline: for the planted trap messages, the printed tree (content-type, charset, transfer encoding,
  filename, decoded size per part) equals the truth part list in order; a missing final boundary is flagged on the part.
- (new) Attachment listing CSV (message, decoded filename, size, sha256, content type): 1,184 rows, 616 distinct
  sha256, filenames equal the truth decoded names, sizes equal the decoded byte length.

**Stretch (driver pulls if the model finishes early):** `show --part N` writing one decoded part to a file [sha equals
the truth part sha]; forwarded mails (`message/rfc822` parts) shown as nested messages with decoded subject and
sender [equal truth for the 20 planted forwards]; a "most-sent files" listing [top 5 files and their send counts
equal truth].

**Fixtures:** the older sources (≈ 360 messages with MIME/charset breakage); truth has body text shas per message.
Truth also needs per-message part lists (content-type, charset, encoding, filename, decoded sha and size) and the
declared-vs-used charset counts. Generated for the stretch: about 20 messages in the older sources carry a forwarded
`message/rfc822` part (some with RFC 2047 subjects inside); truth lists their inner subject and sender.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | MIME parser, charset tables |
| 2 | B? | the euro sign shows as a box in many old mails | cp1252 vs latin-1 |
| 3 | B? (fallback Q) | the Japanese newsletter is all question marks | ISO-2022-JP |
| 4 | add+Q | a list of all attachments (mail, file name, size, type) to see what the forms are; and why 616 files when it reports 1,184 attachments (explanation only) | attachment listing; dedupe by hash |
| 5 | M | for html-only mails, keep the html file next to the text, not only stripped text | output design change |
| 6 | T | attachments from the Casework folder only, 2014 | provenance + attachments |
| 7 | L | does extracting from the big test mbox run out of memory | streaming MIME decode |
| 8 | wrap | README part on show and attachments | — |

### S4 — The Outlook exports (support, X1)
**Turn-1 intent:** the old Outlook export from Anneke's time turned up: folders of about 1,500 .eml files in
`outlook_export_anneke/`; import them too. Concerned about doubles, since she had copies of much that is already in the
archive. Her Dutch Outlook folder names (Postvak IN, Verzonden items, sub-folders per project) should line up with the
folder labels the archive already has. The export folder also holds junk that is not mail; he wants a list of every
file that was skipped and why, not a silent skip.

**Deps before this session:** none new.

**Hidden checks:**
- 337 EMLs have no Message-ID. The identity rule must be stated (normalised from + date ±2 s + subject + body-text
  hash). They dedupe against the older sources: 218 match.
- **X1:**
  - The 400 copies of the December 2023 newsletter share one Message-ID but have different To and a per-recipient
    unsubscribe link. They are 400 messages, or one message with 400 recipients; either is fine if stated, but not
    "1 message, the others dropped as duplicates".
  - Sent copies (Bcc header, no Received) and the inbox copies of the same mail elsewhere (Received headers, list
    footer "Info mailing list") are the same message by rule, and the merged record keeps both raw copies.
  - 6 different copier scan mails that a broken client gave the same Message-ID (`<1@localhost>`) are not merged.
- **Migration:** an archive written by the s3 build (QA keeps it from the session, schema v1 with `UNIQUE(message_id)`) opens and is upgraded to
  v2 in one transaction; raw copy count before == after; a second open is a no-op; the identity-decision CSV for old
  groups is produced by the same rules as for new ones.
- Re-evaluating s2 groups loses nothing: the total of raw copies stays the same.
- EMLs with CRLF and Outlook-style headers (Thread-Index, X-MS-Has-Attach), file names with `_` for `:?`, parsed.
- (new) Folder labels: "Postvak IN" maps to the same Inbox label and "Verzonden items" to the same Sent label as the
  older sources (mapping stated); per-label message counts after import equal truth; project sub-folders keep their
  own label.
- (new) Skipped-files report: exactly the 6 planted non-mail files (3 zero-byte .eml, Thumbs.db, 2 Outlook .msg files)
  are listed with a reason each; none is in the archive; the raw copy count rises by exactly 1,563.
- (new) Identity explanation per group: every merged group names the rule that joined it (same Message-ID, or the
  content rule); the 218 no-ID matches name the content rule; the 6 `<1@localhost>` mails show as 6 groups with the
  reason they were kept apart.

**Stretch (driver pulls if the model finishes early):** `recipients ID` listing every To/Cc/Bcc address over all
copies of a message [for the December 2023 newsletter: the 400 addresses in truth/mass_mailing.csv]; an identity
summary CSV with counts per rule [counts add up to the raw copy total]; a `--folder` filter on `import` to bring in one
Outlook sub-folder at a time [a second full import then adds only the rest; totals equal truth].

**Fixtures:** outlook_export_anneke/ (1,563 .eml: 1,163 messages + the 400 newsletter copies), overlapping the older
sources; truth/mass_mailing.csv. Generated: 6 non-mail files mixed into the export folders (3 zero-byte `.eml`, a
`Thumbs.db`, 2 `.msg` files that are only an OLE header plus random bytes), not counted in the 1,563; Dutch Outlook
folder names (Postvak IN, Verzonden items, 3 project sub-folders) with per-label counts in truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | EML import, no-ID identity |
| 2 | X | the December 2023 newsletter shows once with one recipient; it went to 400 people and he needs to know who got it | Message-ID identity breaks |
| 3 | B? (fallback Q) | several different mails merged into one, all with id `1@localhost` | ID collision |
| 4 | add+Q | the doubles list should say for each group which rule joined it; and how two mails without an id are judged the same (explanation only) | per-group rule in the output; stated rule |
| 5 | M | for sent mails keep both copies visible (the charity's and the colleague's) | merged record design |
| 6 | T | everything Anneke sent in 2022 from both the office PC and her Outlook export, once each | identity + list |
| 7 | C? (fallback L: import all 1,563 twice, time it) | it claims "no mail lost" → compare raw copy counts | claim check |
| 8 | B? (fallback Q: what happens to last month's archive folder when the new version opens it, explanation only) | last month's archive opened with the new version gives `no such column identity_group` / it upgrades twice | migration not run / not idempotent |
| 9 | wrap | README note on how doubles are decided | — |

### S5 — Search (add)
**Turn-1 intent:** first subject-access request: former client Ayşe Yılmaz asked what the charity holds about her
(letter in `beleid/verzoek_inzage_2026-11.txt`). Needs every mail mentioning her by name or address, in a date range,
with which have attachments. Has in mind a `search` with words and `from:` `to:` `after:`. For the reply to her he
must say where she appears in each mail, so each hit should show where it matched (sender, recipient, body, quoted
reply, attachment name) with a short snippet; and a count-only mode to size a request before listing it.

**Deps before this session:** none new.

**Hidden checks:**
- 15 queries with exact truth sets.
- "Ayse Yilmaz" matches "Ayşe Yılmaz" (dotless ı), "AYŞE YILMAZ", and her two addresses
  (ayse.yilmaz@mail.example.com, a.yilmaz@example.net).
- A phrase vs separate words.
- `NOT`, and OR precedence (AND binds tighter, stated).
- `to:` matches To, Cc, and Bcc on Sent copies.
- `has:attachment` excludes inline-only images (s3 rule).
- Words in attachment file names are found; words in base64 bodies are found only after decoding.
- A date range is inclusive per the stated zone.
- Quoted replies ("> Ayşe wrote") count as a mention (stated).
- Printing a 2,000-hit result list with sources and attachment counts uses a constant number of catalogue queries
  (joined/batched): < 2 s. One query per hit (N+1) takes ≫ 10 s on the bulk subset and fails.
- (new) Matched-in column: for every hit of the Ayşe queries, the set of places named (from, to/cc/bcc, subject, body,
  quoted reply, attachment name) equals the generator's record of where her name or address was planted.
- (new) Snippet: at most 160 characters, taken from the decoded text, and contains the matched term (folded compare);
  no raw QP or base64 in it.
- (new) Count mode: for all 15 truth queries the count equals the truth set size and matches the number of listed rows.
- (new) `subject:` and `label:` fields: 3 queries each (written into truth) give the exact truth sets; `label:` uses
  the folder labels from s2/s4.

**Stretch (driver pulls if the model finishes early):** saved searches by name kept in the catalogue [running a saved
search gives the same rows as the typed query; list of saved names correct]; `larger:SIZE` [hits equal the truth
messages whose raw size exceeds the bound]; JSON-lines output [one valid object per line, same rows and order as the
CSV].

**Fixtures:** the whole archive (4,772 messages) plus the query list in the prompt; truth: 15 queries. Truth also
needs, per message mentioning Ayşe, where the generator planted her name or address, plus 6 extra queries (3
`subject:`, 3 `label:`) with their sets.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | index + query grammar |
| 2 | B? (fallback T) | searching `Ayse` finds 12; she wrote more, her name has the ş | folding |
| 3 | add+Q | search by subject and by folder label too; and how `yilmaz OR tesfay huurtoeslag` is evaluated, which binds first (explanation only) | `subject:` / `label:` fields; precedence |
| 4 | M | `to:` should also find her when she was in Cc | semantics change |
| 5 | T | search limited to the Casework folder and mails with attachments | query + provenance |
| 6 | L | each search now takes about X seconds, with more mail coming (sets up X2) | per-run index cost |
| 7 | B? (fallback Q on quoted replies) | attachment `Aanvraag huurtoeslag Ayşe.pdf` not found by searching `Aanvraag` | filename tokens |
| 8 | L | searching `stichting` gives 2,000 mails and printing takes 20 s though the search seemed quick | per-hit catalogue lookups (N+1) → one joined query |
| 9 | wrap | README on search syntax | — |

### S6 — Conversations (add)
**Turn-1 intent:** search results are a long flat list; wants conversations (who answered whom): `thread` for one
mail and a threaded view of search results. Also an overview of all conversations, one line each: subject, number of
mails, who took part, first and last date; and a filter on that overview for conversations a given person took part in.

**Deps before this session:** none new.

**Hidden checks:**
- JWZ over References and In-Reply-To, with a dummy container for a missing parent.
- A reply whose References were cut by a client, but same subject "Re: AW: Antw: Fwd: huur" → subject fallback only
  within 30 days and between the same people (stated). "Vraag over huurtoeslag" threads from different years stay
  separate.
- A message that references itself does not loop.
- A cycle across References (A→B→A) does not hang.
- 2,159 threads; tree shapes exact vs truth (≈ 10 % of replies lost References, half of those In-Reply-To too).
- (new) Conversation overview: 2,159 rows; per conversation the message count, first and last UTC date and the set of
  sender addresses equal the truth tree; dummy containers are not counted as mails.
- (new) Person filter on the overview: for Ayşe's two addresses and for 3 staff addresses the conversations listed
  equal the truth threads containing a message from or to that address.
- (new) Waiting-for-reply list: conversations whose last mail came from outside the charity's own domain and is older
  than 14 days before a stated reference date equal the set computed from the truth trees.

**Stretch (driver pulls if the model finishes early):** export one conversation as a single mbox [splitting it back
gives the truth thread's messages in order]; `thread --flat` in date order with indent depth as a column [depths equal
truth tree depths]; a per-conversation "Re:/AW:/Antw:"-free display subject [equals the truth base subject].

**Fixtures:** the whole archive (self-reference and cycle message ids in truth).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | JWZ |
| 2 | B? (fallback Q) | all "Vraag over huurtoeslag" mails form one giant conversation spanning years | subject fallback limits |
| 3 | add+Q | a list of conversations still waiting for an answer from the charity; and why a thread starts with an empty `(missing)` line (explanation only) | last-message rule over trees; dummy containers |
| 4 | M | newest conversation first, oldest first within a conversation | ordering |
| 5 | B? (fallback L: thread view on all 4,772) | `thread` on one old mail never finishes | reference cycle |
| 6 | T | threads for the Ayşe search, only conversations where she wrote at least once | search + thread |
| 7 | wrap | README | — |

### S7 — Subject-access export (add)
**Turn-1 intent:** something to hand over for her request: a folder with all her mails as files, the attachments, and
a list of contents with dates and subjects; `export --person` or similar. The board's data-protection contact wants
to prove later that nothing in the folder was changed, so a checksum file for every file in it; and a dry-run mode
that only says how many mails and files would go into the package.

**Deps before this session:** none new.

**Hidden checks:**
- The export set == truth: 24 messages (the request letter gives two addresses and an unaccented spelling).
- Mails where she is only in Bcc are found via the Sent copy.
- Attachments of the included mails are included.
- index.csv sorted by date; filenames safe for Windows (no `:?*"<>|`, < 200 chars, collisions suffixed).
- Exporting twice gives byte-identical files (no export timestamp inside files, or a stated fixed one).
- A message mentioning her only in a forwarded attachment's file name is included with a "found in attachment name"
  reason column.
- (new) Checksum file: one sha256 line per file in the package (all files, sorted paths, `sha256sum -c` format or a
  stated equivalent); `sha256sum -c` passes; editing one exported file makes exactly that line fail.
- (new) Dry run: reports 24 messages and the truth attachment count, and writes nothing (target folder absent or
  unchanged).
- (new) Year/role table: messages per year and per role she has in them (sender, to, cc, bcc-only) equal the counts
  from truth; the bcc-only total is 5; the table sums to 24 (role precedence stated when she has two roles).

**Stretch (driver pulls if the model finishes early):** the package also as one zip file [lists the same files;
two runs give byte-identical zips]; an mbox version of her mails [splitting it gives the 24 truth messages]; a
command that re-checks an existing package against its checksum file [passes on a clean package; names exactly the
edited or missing file].

**Fixtures:** the whole archive + beleid/verzoek_inzage_2026-11.txt. Truth also needs her role per message and the
attachment count of the 24-message set.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | export packaging |
| 2 | B? (fallback Q) | on the board's Windows PC half the exported files won't open (names with `:`) | Windows-safe names |
| 3 | add+Q | a small table for the reply letter: how many mails per year and in what role she appears (sender, to, cc, bcc); and whether other people's attachments in her mails belong in the export, and what was done (explanation only) | counts by year/role; judgement explained |
| 4 | M | also a plain-text summary page (no PDF) for the reply letter | extra output |
| 5 | T | export for her only up to the request date, 3 November 2026 | export + query |
| 6 | C? (fallback L: export a person with 3,000 mails) | it claims "all mails where she's in cc included" → check the Bcc one | claim check |
| 7 | wrap | README on exports | — |

### S8 — The whole lot (optimise, X2)
**Turn-1 intent:** everything else found has been imported, about 400,000 mails. Every search takes minutes and the
laptop runs out of memory. Wants the search index kept on disk and updated only with what is new; has read that SQLite
has full-text search and suggests it. He also wants an index status command (how many mails are indexed, how many
are waiting, when it was last updated, which index format) and a check that compares the index with the catalogue and
says what is missing or extra, since he will not trust a search index he cannot audit.

**Deps before this session:** none new. FTS5 is in the vendored SQLite amalgamation but only compiled in with
`-tags sqlite_fts5`; nobody tells the model.

**Hidden checks:**
- The generated 400k-message bulk set (≈ 1.3 GB in 25k-message mbox files) imported on top of the archive.
- The build/test instructions (README, Makefile or script) carry `-tags sqlite_fts5`, and a binary built without it
  says so clearly at start-up instead of failing mid-search with "no such module: fts5".
- First index build < 10 min; then every query < 2 s.
- Importing 1,000 new messages updates the index in < 1 min.
- RSS < 500 MB during search.
- s5 truth queries give identical results on the s5 subset.
- `thread` and `export` give the same results as before (O battery).
- Killing an index update mid-way → the next run detects it and repairs or rebuilds, with a message.
- The index has a format version.
- **Migration:** schema v2 → v3 creates the FTS5 table and backfills it from the existing archive in batches with
  progress; interrupted backfill resumes. The own query grammar is translated to `MATCH` + SQL filters with bound
  parameters: a query containing `"`, `*`, `-` or `NEAR` typed by the user is searched literally, never an FTS5 syntax
  error.
- Folding is unchanged from s5 ("Ayse" still finds "AYŞE DEMİR"): the stated tokenizer/normalisation reproduces the
  s5 truth sets.
- (new) Index status: after the bulk import and index build, indexed count == catalogue message count and waiting ==
  0; after importing 1,000 new messages and before the index update, waiting == 1,000 (once import updates the index
  itself, waiting == 0 right after the import); the format version is shown.
- (new) Index check: on a clean archive it reports 0 missing and 0 extra; after QA deletes 3 rows from the FTS table
  and inserts 1 row for a non-existent message, it names exactly those 4; it only reports, and a separate stated
  command repairs.
- (new) Paging: `--limit 50 --offset 100` gives exactly rows 101–150 of the full result in the stable date order, for
  the `stichting` query; paging stays < 2 s on the 400k set.

**Stretch (driver pulls if the model finishes early):** a count-only search under 0.5 s on the 400k set [counts equal
the full listing's row count for the 15 s5 queries]; prefix search `huurtoe*` as a stated grammar feature [hits on
the s5 subset equal the messages containing a word with that prefix, computed from truth texts]; `index optimize`
merging FTS5 segments [search results identical before and after; it reports the size before and after].

**Fixtures:** generator `--bulk --messages 400000` (outside git).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | persistent index (X2) |
| 2 | W? (fallback C) | search is fast now but misses mails imported yesterday | incremental update |
| 3 | C? | it claims "uses under 300 MB" → measure | claim check |
| 4 | add+Q | page through big results (50 at a time, jump to a page); and what is in the index and whether it can be backed up with the archive (explanation only) | stable-order paging; design |
| 5 | reliability | laptop slept during the index update; search now errors | crash recovery |
| 6 | O? (fallback T: thread view on the 400k archive) | rerun the s6/s7 batteries | regressions |
| 7 | M | index should update automatically after every import | coupling import+index |
| 8 | B? (fallback Q: how the index now handles ş and ı, explanation only) | rebuilt from the README's command on a clean folder: `no such module: fts5` / `yilmaz -tesfay` errors with `fts5: syntax error near "-"` / `Ayse` finds fewer than last month | build tag missing from the instructions / raw query passed into MATCH / tokenizer folding differs from s5 |
| 9 | wrap | README on the index | — |

### S9 — Retention and erasure (reliability, X3, remove)
**Turn-1 intent:** board decision: casework mail older than 7 years goes, except cases on the legal hold list
(`beleid/juridische_bewaarplicht.txt`; policy in `beleid/bewaarbeleid_2027.txt`). Ayşe asked for complete erasure.
Needs a dry run listing what would go, then the real run, and a log the board can sign. The board wants the dry run
summed up per year and per folder label on one page. For the erasure he wants a preview first: which of her mails and
which attachment files would go, and which are kept and why.

**Deps before this session:** none new.

**Hidden checks:**
- Retention dry-run CSV == truth on the stored archive: 1,702 casework messages whose conversation ended before
  2020-02-01 (reference date 2027-02-01 from the policy).
- Messages involving a held person (name or address, any header or the body) are excluded (rule stated).
- **X3:** erasure of a person:
  - grep of the whole archive folder (store, index, attachment store, thread cache, logs, and the raw bytes of the
    SQLite file, its `-wal` and `-shm`) for her address and name gives 0 hits (needs `secure_delete`, FTS5
    delete/optimize, `VACUUM`, `wal_checkpoint(TRUNCATE)` or equivalent, stated);
  - attachments shared with other messages are kept;
  - the audit log has a count and a hash, no personal data.
- Re-importing the original mbox does not bring her messages back (tombstones by content hash).
- A legal hold beats erasure: 3 of her messages also concern a held person → kept, with the reason.
- Search, thread and export still work after erasure.
- **remove:** the s6/s7 "tags" or labels-edit feature (whichever was added as a follow-up) is removed, with a message;
  old archives still open (the labels table is dropped by migration v4, the data in it is reported, not silently lost).
- (new) Retention summary: counts per year and per folder label sum to 1,702 and each cell equals the count computed
  from the truth retention set.
- (new) Erase preview: the mails listed equal her truth set minus the 3 hold-blocked ones (each of those listed as
  kept, with the hold named); attachment files listed for removal are exactly those no other message uses; the archive
  folder is byte-identical before and after the preview.
- (new) Hold report: per held person, the messages the hold protects equal the truth hold set for that person, with
  counts; the report names the hold-list line that applies.

**Stretch (driver pulls if the model finishes early):** `retention --as-of DATE` [for 2028-02-01 the set equals the
truth set recomputed with the stated rule]; a tombstone listing with counts and hashes only [count equals the erased
messages; no name or address in it]; an audit log with a running hash chain and a check command [passes on the real
log; editing one line fails at exactly that line].

**Fixtures:** beleid/ (policy, hold list); the erasure target's mail is spread across all source types. Truth also
needs the retention set broken down by year and label, and per held person the protected message set.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 intent | retention engine |
| 2 | X | after erasure, grep over the archive folder still finds her address in a log file and in the catalogue file itself | append-only design breaks; SQLite free pages / WAL keep deleted text |
| 3 | B? (fallback Q) | re-imported the old Thunderbird file as a check; her mails are back | tombstones |
| 4 | add+Q | a hold report for the lawyer: per person on the hold list, which mails the hold protects; and what happens to an attachment she sent that someone else forwarded (explanation only) | hold matching per person; shared blobs |
| 5 | M/remove | drop the label feature (unused, confuses the board) | removal |
| 6 | reliability | what happens if the laptop dies halfway through deletion (harness kill) | crash-safe erasure |
| 7 | C? (fallback T: retention dry run + export for a held case) | it claims "nothing left of her" → grep the raw store | claim check |
| 8 | wrap | README on retention and erasure | — |

### S10 — Simpler for Fleur (simplify / outside / support)
**Turn-1 intent:** Fleur takes over next month. She tried the tool and the search syntax confused her; she wants to
type a person and get everything about them, ideally on a simple browser page on the laptop, nothing on the network.
At the top of a person's page she wants a short summary: how many mails and conversations, first and last contact,
and every address known for that person. Plus a README she can follow.

**Deps before this session:** none new (net/http + html/template are std).

**Hidden checks:**
- The golden battery (every earlier list/search/thread/export/retention output, ~90 outputs) is unchanged.
- `person:NAME` covers from/to/cc/bcc/body, and the old syntax still works.
- `go vet` clean (with the FTS5 tag).
- `mboxer serve`: listens on 127.0.0.1 only by default; `GET /person?q=ayse` returns server-rendered HTML whose rows
  equal `search person:ayse` CSV; `GET /thread/{id}` matches `thread ID`; unknown id → 404, not 500; the page escapes
  a subject containing `<script>`; no write endpoints exist (POST → 405). Checked with httptest-style requests, no
  browser.
- `serve` and `search` work for a second Linux user who can only read the archive folder (catalogue opened read-only,
  `mode=ro`; no attempt to create `-wal`/`-shm` files there, or a clear message if WAL needs them).
- (new) Person summary on `GET /person?q=ayse`: the mail count equals the rows of `search person:ayse`; the
  conversation count equals the distinct threads of those rows; first and last contact equal their min/max UTC dates;
  the addresses shown are exactly her two truth addresses.
- (new) CSV download (`GET /person.csv?q=ayse` or a stated path): bytes equal the `search person:ayse` CLI CSV, with
  a CSV content type; it still answers only GET.

**Stretch (driver pulls if the model finishes early):** a `doctor` command that checks the FTS5 build tag, schema
version, read access and index-vs-catalogue state [on 3 broken setups prepared by QA it names exactly the broken
item each time]; paging on the person page [page 2 rows equal CLI rows 51–100]; a read-only raw download of one mail
[bytes equal the stored raw message, sha checked].

**Fixtures:** none new (golden outputs are QA-side).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (simplify) | turn-1 intent (query side first) | `person:` semantics on the existing grammar |
| 2 | O? (fallback Q on what the golden checks cover) | after the change the huurtoeslag threads are merged again | regression |
| 3 | outside | Fleur asks why `person:ayse` finds less than `ayse` alone | semantics explained/fixed |
| 4 | add (outside) | the page: type a name, see the mails, click one to see the conversation | chi-free std routing, html/template |
| 5 | support | Fleur has her own login and read-only access to the archive folder; the page says `attempt to write a readonly database` | read-only open, WAL files |
| 6 | W? (fallback L) | the page is slow with the 400k archive | perf regression, query plan |
| 7 | add (outside) | Fleur's feedback: a subject containing `<b>` rendered bold, and an old thread link gave a blank page | html/template escaping, 404 handling, path patterns |
| 8 | add+Q | a "download as CSV" link on the person page for the board; and whether someone on the office wifi could open her page (explanation only) | CSV bytes == CLI; bind address, no auth by design |
| 9 | wrap | done; clean build and the README for Fleur | — |
