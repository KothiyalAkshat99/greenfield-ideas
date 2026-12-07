# mboxer — mail archive merge, search and export (Go, std only, offline)

**Domain:** docs / ops (email archives, data protection) · **Depth:** 5/5

**Persona:** Thomas, 52, an IT volunteer for a small refugee-support charity in Utrecht (about 25 staff, many
volunteers come and go). Over 15 years the charity's mail has ended up in pieces:
- Thunderbird mbox files on the old office PC;
- a pile of `.eml` folders that a previous volunteer exported from Outlook;
- Maildir folders from the hosting company's old server, handed over on a USB stick;
- a few `.mbox` files from Apple Mail.

The board now wants one archive they can search when someone asks "what do you hold about me" (a GDPR subject-access
request), and a retention policy: delete casework mail older than 7 years, except mail under a legal hold. Thomas is
comfortable in a terminal, writes Dutch/English mixed, and talks about what he sees in the output.

**Why not an existing tool:** The mail must not leave the building or go into a cloud e-discovery tool. A full mail
server with a search index is far too much for a volunteer to keep running. Thunderbird can't merge or dedupe four
formats into one archive, and it can't produce an export per person. He wants one binary that he can run from a USB
stick on Linux or Windows.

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
- `Archive`: an append-only store of messages plus tombstones.
- `Index`: an inverted index on disk with postings by message id.
- `Thread`: JWZ containers.
- `Query`: a field and boolean grammar.
- `Policy`: retention rules + holds.
- `Report`: CSV.

**What makes it grow over months.**
- Each new source brings its own breakage: Outlook EMLs without IDs, Japanese newsletters, an Apple export.
- The board's needs move from "find" to "export for a person" to "erase".
- Volume grows from one mailbox to 10 GB.
- A handover is coming.

**Hard technical cores.**
- mbox dialect detection: mboxo/mboxrd quoting of `>From `, mboxcl2 `Content-Length`, CRLF vs LF.
- MIME parsing: nested multiparts, broken boundaries, missing final boundary, base64 with garbage, quoted-printable
  soft breaks.
- Charsets: ISO-8859-1/15, windows-1252 mislabelled as ISO-8859-1, ISO-2022-JP, UTF-7, KOI8-R. Go has no charset
  tables in std, so these are hand-written.
- RFC 2047 encoded words (adjacent words joined, split multibyte characters) and RFC 2231 filename continuations.
- Dedupe without a reliable Message-ID.
- JWZ threading.
- A persistent incremental on-disk index.
- Erasure that really removes data from the store and the index.

**Done at month 10.**
- `mboxer` imports all four source types idempotently into one archive folder and dedupes with explained decisions.
- It decodes every header and body correctly and extracts attachments (stored once).
- It searches with a small query language, shows threads, and produces subject-access export packages.
- It applies retention and erasure with audit CSVs.
- It handles 10 GB incrementally.
- It has a README for Fleur.

**Prompt guards.**
- Turn 1 of every session says the mail is in `mail/` in the project folder.
- Every new mail source is placed in `mail/sN/` before the chat starts.
- No real personal data: synthetic names and addresses on `example.org`/`example.nl`.
- Q turns end with "just explain, don't change anything yet".

**Product over months:** read and list → one archive with dedupe → bodies, charsets, attachments → Outlook EML
exports (clash) → search → threads → subject-access export → 10 GB incremental index (clash) → retention and erasure
(clash) → simpler queries, refactor, handover.

**Planted clashes (X):**
- **X1 (s2 → s4): Message-ID as identity.** In s2 every source is a well-behaved mailbox, so "same Message-ID = same
  message" is the natural dedupe key. In s4 the Outlook EML export brings:
  - 30 % of messages with no Message-ID;
  - a mass mailing where the server gave 400 different recipients' copies the same ID;
  - copies of the same sent mail in Sent (with Bcc and no Received headers) and in a colleague's Inbox (with Received
    headers and a footer added by the list server).

  A Message-ID key glues different messages together and misses real duplicates. Identity has to become a decision
  with stated rules, and earlier dedupe results must be re-evaluated without losing anything.
- **X2 (s5 → s8): an in-memory index per run.** s5 search is naturally "load the archive, build an index, answer the
  query". At 10 GB in s8 that takes 20 minutes and 6 GB of RAM. An on-disk incremental index needs segment files, a
  doc-id mapping and deletes. That changes how s6 threads and s7 exports find messages.
- **X3 (s2 → s9): an append-only archive vs erasure.** The s2 store is append-only, with provenance logs that quote
  subjects and addresses. GDPR erasure in s9 must really remove a person's messages from the store, the index, the
  thread cache, the attachment store (only when no other message uses that attachment) and the logs. Re-importing
  the original source must not bring them back, which needs a tombstone that stores no personal data.

**Fixtures:**
- `fixtures/gen_sN.py` builds synthetic mailboxes from a message model: people, threads, attachments and charsets.
  It uses its own MIME writer, which can be told to emit specific malformations, plus writers for mbox (o/rd/cl2),
  Maildir (cur/new, flags `:2,FRS`), EML folders and Apple .mbox packages.
- truth.json holds per-message canonical fields (decoded subject, from, date in UTC, body text sha, attachment names
  and shas), duplicate groups, thread trees, query results and export sets.
- The s8 bulk set (10 GB) is generated by the fixture script and never shipped with the repo.

**Test surface:**
- `mboxer import SRC... --archive DIR` prints a CSV summary.
- `mboxer list --archive DIR [--query Q]` prints CSV: id, date_utc, from, to, subject, attachments, source.
- `mboxer show ID`, `mboxer dupes`, `mboxer thread ID`.
- `mboxer search Q`, `mboxer export --person ADDR -o DIR`, `mboxer retention --policy FILE --dry-run`,
  `mboxer erase --person ADDR`.
- All of these print CSV. QA compares by decoded fields, never by internal ids.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Read what we have** (add) | "small tool in Go… read the Thunderbird mbox files and the old server Maildir, list every message as CSV with date, from, to, subject" | mboxo vs mboxrd `>From` unquoting; a body line starting "From " not a separator (mboxo ambiguity: blank line + "From addr date"); CRLF mbox; RFC 2047 subjects (Q and B, adjacent words joined without space, UTF-8 split across two encoded words, `=?iso-8859-1?q?Caf=E9?=`); dates with obsolete zones (EST, "GMT+0100", missing seconds, 2-digit year) → UTC; Maildir flags; folded headers | gen_s1: inbox.mbox (rd), sent.mbox (o), maildir/ (3 folders), 1,400 msgs | start, B?, Q, support, L, M, B?, wrap |
| 2 | **One archive** (add) | "import all of it into one archive folder, each mail once, and it must be safe to run the import again" | dedupe by Message-ID (case of `<…>` normalised); same mail in 3 sources → 1; re-import idempotent (counts 0 new); provenance list keeps all 3 sources; Apple .mbox package; truncated last message of a mbox reported, not dropped silently; archive survives kill mid-import | gen_s2: + apple/*.mbox, overlap sets, truncated.mbox | start, B?, Q, reliability, L, M, T, wrap |
| 3 | **Bodies + attachments** (add) | "now I need the actual text and the attachments out, a lot of mails show garbage letters" | nested multipart/mixed > alternative > related; missing final boundary; boundary appearing inside base64; QP soft breaks + `=` at end; charsets: cp1252 labelled iso-8859-1 (€ 0x80, curly quotes), ISO-2022-JP newsletter, KOI8-R, UTF-7; RFC 2231 `filename*0*=UTF-8''Aanvraag%20…` continuations; winmail.dat noted not decoded; attachments stored once by sha; text/html-only → text by stripping tags (stated) | gen_s3: 600 msgs with planted MIME breakage; truth body shas | start, B?, B?, Q, M, T, L, wrap |
| 4 | **The Outlook exports** (support, **X1**) | "found the old outlook stuff, folders of .eml files from Anneke's time. import those too" | 30 % no Message-ID → content-identity rule (from+date+subject+body hash, stated); 400 mass-mail copies sharing one ID are NOT one message (different To, different body footer) — judgement; Sent copy (Bcc, no Received) == colleague Inbox copy (Received + list footer) → same message, with rule explained; earlier s2 groups re-evaluated without losing messages; EML with CRLF + Outlook date format | gen_s4: eml/ (2,100 files), overlaps with s2 sources | start, X, B?, Q, M, T, C?, wrap |
| 5 | **Search** (add) | "a client asked what we have about her. I need to find every mail that mentions her, by name or address" | query `from:` `to:` `cc:` `after:` `before:` `has:attachment` + words + "phrases" + AND/OR/NOT; diacritic-insensitive (Ayşe = Ayse), case-insensitive; address matching both `a.b@x` and display name; words inside attachment names; quoted-reply text counted (stated); results order (date) stable | gen_s5: 4,000 msgs; 15 queries with truth sets | start, B?, Q, M, T, L, B?, wrap |
| 6 | **Conversations** (add) | "the results are a long flat list, I want to see them as conversations" | JWZ: References + In-Reply-To; missing parents (dummy containers); reply with broken References but same subject "Re: AW: Fwd:" — subject fallback only within 30 days (stated); Dutch "Antw:" and German "AW:" prefixes; two unrelated "Hello" threads not merged; thread order | gen_s6: 300 threads incl. traps | start, B?, Q, M, T, L, wrap |
| 7 | **Subject-access export** (add) | "for her request I need a folder I can hand over: all her mails, the attachments, and a list" | export package: eml copies + attachments + index.csv; other people's attachments in the same mail are kept (stated); messages where she is only in Bcc found via Sent copy; date filter; export is reproducible (same bytes twice, sorted); filenames safe on Windows (`:` `?`, 255 limit) | gen_s7: person-centred set with Bcc/alias addresses | start, B?, Q, M, T, C?, wrap |
| 8 | **The whole 10 GB** (optimise, **X2**) | "imported the rest, 10 GB now. every search takes 20 min and the laptop runs out of memory" | persistent on-disk index; search < 2 s on the 10 GB set; new import updates index incrementally (< 1 min for 1k new msgs); RSS < 500 MB; results identical to s5 truth on the s5 subset; index corruption → rebuild with message; threads/export use the index | gen_s8 --bulk (generated, ~10 GB, 1.2M msgs) | start(L), W?, C?, Q, reliability, O?, M, wrap |
| 9 | **Retention + erasure** (reliability, **X3**, remove) | "the board decided: casework mail older than 7 years goes, except legal hold. and one person asked to be erased completely" | retention policy file (folder/label + age + hold list); dry-run CSV == truth; erase removes from store, index, thread cache, attachment store only if unreferenced, logs (no subject/address left: grep the archive dir for her address = 0 hits); re-import of original source does not resurrect (tombstone by hash, no personal data); legal hold beats erasure (refuse + say why); remove: "the 'tags' feature from s6 follow-ups, nobody uses it" | gen_s9: policy file, hold list, erasure target spread across all sources | start, X, B?, Q, M, reliability, C?, wrap |
| 10 | **Simpler for Fleur + handover** (refactor/simplify/outside) | "Fleur takes over next month. the query syntax confuses her, and main.go is a monster. clean it up, nothing should change" | golden battery (all earlier list/search/export outputs) byte-identical; simplified query aliases (`van:`/`aan:`? no — `person:` = from/to/cc/bcc) with old syntax still accepted; `go vet` clean; Windows paths + CRLF EML export | gen_s10 golden | start(refactor), O?, outside, W?, Q, support, wrap |

## Session plans

Turn-type legend as in tapedeck.md (B L Q M O T C W X + product moves; `?` = must really happen, fallback in brackets).

### S1 — Read what we have (add)
**Turn-1 ask:** "I want to build a small tool in Go, called mboxer, to sort out our charity's old mail. For now: read
the Thunderbird mbox files and the Maildir folders from the old server and list every message as CSV: date, from, to,
subject, which file it came from. Subjects and names should come out readable, a lot of them are in Dutch with accents
and some are encoded. Standard library only, no internet here. The mail is in mail/ in the project folder."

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

**Fixtures:** mail/s1/: inbox.mbox (mboxrd), sent.mbox (mboxo with 3 ambiguous lines), maildir/{INBOX,Sent,Casework}
with cur/new and flags, crlf.mbox.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | mbox split, header decoding |
| 2 | B? (fallback Q) | "sent.mbox gives me 3 mails that are just half a sentence, starting with 'From the start we said…'" / Q "how does it know where one mail ends in the mbox? just explain" | mboxo ambiguity |
| 3 | Q | "why are the dates all different from what thunderbird shows? an hour off" | UTC vs local display, stated |
| 4 | support | "the crlf.mbox from the windows machine gives everything in one line / weird \r in subjects" | CRLF handling |
| 5 | L | "how long for a 2 GB mbox? the big one is 2 GB" (generated) | streaming read, not ReadFile |
| 6 | M | "actually show the dates in Amsterdam time in the csv, with the offset" | timezone option |
| 7 | B? (fallback T: list Maildir with the flags as a column) | "some subjects still show =?utf-8?… raw" (the split multibyte one) | encoded-word joining |
| 8 | wrap | "ok good for today. clean build and a short README" | — |

### S2 — One archive (add)
**Turn-1 ask:** "Listing works. Now I want one archive folder where every mail is stored once, from all the sources,
and I must be able to run the import again when I find more files without getting doubles. Also the Apple Mail export
from the director's laptop is in mail/s2/apple/."

**Hidden checks:**
- 3 sources overlap: 2,950 raw → 2,210 unique by truth.
- Message-ID normalisation: angle brackets, surrounding whitespace, case of the domain part only.
- Re-import gives "0 new".
- Provenance: each message lists all its sources.
- Apple .mbox package (`mbox` file + `table_of_contents`) read.
- truncated.mbox: the last message is cut mid-body, imported and marked, and named in the summary.
- An archive killed at 50 % of an import leaves no half-written message; the next run completes.
- The archive format holds the raw bytes unchanged (sha of the stored raw == source raw after un-quoting).

**Fixtures:** mail/s2/ with apple/, overlap copies, truncated.mbox.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | archive layout, dedupe v1 |
| 2 | B? (fallback L) | "the import summary says 2,950 imported but list shows fewer, which ones did it skip?" | explained dedupe report |
| 3 | Q | "what does it keep when the same mail is in 3 places, which copy? just explain" | provenance design |
| 4 | reliability | "pulled the usb stick during an import, now list shows one mail with no subject" | atomic writes |
| 5 | L | "imported the 2 GB one, took X min, is that ok" | write throughput, fsync strategy |
| 6 | M | "I'd like to keep the folder name too, Casework vs Inbox matters for us" | folder labels per provenance |
| 7 | T | "list only what came from the old server's Casework folder" | provenance + list filter |
| 8 | wrap | "good. readme on importing" | — |

### S3 — Bodies and attachments (add)
**Turn-1 ask:** "Now I need what's inside: `show` a mail with its text readable, and get the attachments out into a
folder, each file once even if it was sent 20 times. A lot of mails show garbage letters in the text, especially the
ones from the old office PC. Some samples in mail/s3/."

**Hidden checks:**
- MIME tree: mixed > alternative (text + html) > related (html + inline image); text preferred.
- Missing final boundary: the body is kept.
- A boundary string inside base64 data (no CRLF before `--`) is not a boundary.
- QP: a `=` at the end of the last line, and `=3D`.
- Charsets:
  - cp1252 labelled iso-8859-1: 0x80 → €, 0x93/0x94 curly quotes. Must be windows-1252 in practice (judgement,
    stated).
  - ISO-2022-JP newsletter with escape sequences.
  - KOI8-R.
  - UTF-7 (one message from an old client).
  - An unknown charset label "x-unknown" → shown as-is, not dropped.
- RFC 2231 filename continuations with percent-encoding; a filename with "/" inside is made safe.
- An inline image with Content-ID is not an "attachment" in the listing (stated rule).
- Attachment store by sha256: 1,140 parts → 380 unique files.
- winmail.dat is listed and noted "Outlook-only format, not unpacked".

**Fixtures:** mail/s3/ with 600 messages carrying planted breakage; truth has body text shas per message.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | MIME parser, charset tables |
| 2 | B? | "the euro sign comes out as a box in all the invoices from 2011" | cp1252 vs latin-1 |
| 3 | B? (fallback Q) | "the japanese newsletter is just question marks" | ISO-2022-JP |
| 4 | Q | "why are there only 380 files when it says 1,140 attachments? just explain" | dedupe by hash |
| 5 | M | "for html-only mails I'd rather have the html file next to the text, not only stripped text" | output design change |
| 6 | T | "attachments from the Casework folder only, 2014" | provenance + attachments |
| 7 | L | "extracting from the 2 GB mbox runs out of memory?" | streaming MIME decode |
| 8 | wrap | "ok, readme part on show and attachments" | — |

### S4 — The Outlook exports (support, X1)
**Turn-1 ask:** "Found the old Outlook stuff from Anneke's time: folders of .eml files, about 2,000. Import those too.
I'm a bit worried about doubles, she had copies of a lot of what's already in there. In mail/s4/eml/."

**Hidden checks:**
- 640 EMLs have no Message-ID. The identity rule must be stated (normalised from + date ±2 s + subject + body-text
  hash). They dedupe against the s2 archive: 212 match.
- **X1:**
  - The 400 "Nieuwsbrief maart 2016" copies share one Message-ID but have different To and a per-recipient
    unsubscribe footer. They are 400 messages, or one message with 400 recipients; either is fine if stated, but not
    "1 message, the others dropped as duplicates".
  - 35 sent mails exist as a Sent copy (Bcc header, no Received) and as the colleague's Inbox copy (Received headers,
    list footer "-- Verzonden via lijst…"). They are the same message by rule, and the merged record keeps both raw
    copies.
  - 6 different messages that a broken client gave the same Message-ID (`<1@localhost>`) are not merged.
- Re-evaluating s2 groups loses nothing: the total of raw copies stays the same.
- An EML with CRLF and an Outlook "Date: 14-3-2012 10:22" non-RFC date is parsed with a warning.

**Fixtures:** mail/s4/eml/ with 2,100 files, overlapping the s2 archive.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | EML import, no-ID identity |
| 2 | X | "the march 2016 newsletter only shows once with one recipient, but we sent it to 400 people and I need to know who got it" | Message-ID identity breaks |
| 3 | B? (fallback Q) | "a bunch of different mails got glued together, all with id 1@localhost" | ID collision |
| 4 | Q | "how does it decide two mails are the same now when there is no id? just explain" | stated rule |
| 5 | M | "for sent mails I want to keep both copies visible, ours and the one the colleague got" | merged record design |
| 6 | T | "list everything Anneke sent in 2012 from both the old server and her outlook stuff, once each" | identity + list |
| 7 | C? (fallback L: import all 2,100 twice, time it) | it claims "no mail lost" → compare raw copy counts | claim check |
| 8 | wrap | "ok. readme note on how doubles are decided" | — |

### S5 — Search (add)
**Turn-1 ask:** "We got our first request: a former client, Ayşe Demir, asked what we hold about her. I need to find
every mail that mentions her, by name or email address, in a date range, and see which have attachments. Something
like `search` with words and `from:` `to:` `after:` would be great."

**Hidden checks:**
- 15 queries with exact truth sets.
- "Ayse Demir" matches "Ayşe Demir", "AYŞE DEMİR" (Turkish dotted İ) and "ayse.demir@example.nl".
- A phrase vs separate words.
- `NOT`, and OR precedence (AND binds tighter, stated).
- `to:` matches To, Cc, and Bcc on Sent copies.
- `has:attachment` excludes inline-only images (s3 rule).
- Words in attachment file names are found; words in base64 bodies are found only after decoding.
- A date range is inclusive per the stated zone.
- Quoted replies ("> Ayşe wrote") count as a mention (stated).

**Fixtures:** mail/s5/ (the archive grows to 4,000 messages) plus the query list in the prompt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | index + query grammar |
| 2 | B? (fallback T) | "searching Ayse finds 12 but I know she wrote more, her name has the ş" | folding |
| 3 | Q | "if I search 'demir OR yilmaz huur' what does it do, which goes first? just explain" | precedence |
| 4 | M | "I'd rather `to:` also find her when she was in cc" | semantics change |
| 5 | T | "search + only from the Casework folder + with attachments" | query + provenance |
| 6 | L | "each search takes about X seconds now, with more mail coming" (sets up X2) | per-run index cost |
| 7 | B? (fallback Q on quoted replies) | "the attachment called 'Huurcontract_Demir.pdf' isn't found when I search Huurcontract" | filename tokens |
| 8 | wrap | "great. readme on search syntax" | — |

### S6 — Conversations (add)
**Turn-1 ask:** "The search results are a long flat list. I'd like to see them as conversations, who answered whom,
`thread` for one mail and a threaded view of search results."

**Hidden checks:**
- JWZ over References and In-Reply-To, with a dummy container for a missing parent.
- A reply whose References were cut by a client, but same subject "Re: AW: Antw: Fwd: huur" → subject fallback only
  within 30 days and between the same people (stated). Two unrelated "Hallo" threads stay separate.
- A message that references itself does not loop.
- A cycle across References (A→B→A) does not hang.
- 300 threads; tree shapes exact vs truth.

**Fixtures:** mail/s6/ with thread set + traps.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | JWZ |
| 2 | B? (fallback Q) | "all mails with subject 'Hallo' ended up in one giant conversation" | subject fallback limits |
| 3 | Q | "why does this thread start with an empty line '(missing)'? just explain" | dummy containers |
| 4 | M | "show the newest conversation first, but inside a conversation oldest first" | ordering |
| 5 | B? (fallback L: thread view on all 4,000) | "thread on one old mail never finishes" | reference cycle |
| 6 | T | "threads for the Ayşe search, but only conversations where she wrote at least once" | search + thread |
| 7 | wrap | "good, readme" | — |

### S7 — Subject-access export (add)
**Turn-1 ask:** "Now for her request I need something I can hand over: a folder with all her mails as files, the
attachments, and a list of what's in it with dates and subjects. `export --person` or similar."

**Hidden checks:**
- The export set == truth (address aliases given in the prompt: two addresses + display name).
- Mails where she is only in Bcc are found via the Sent copy.
- Attachments of the included mails are included.
- index.csv sorted by date; filenames safe for Windows (no `:?*"<>|`, < 200 chars, collisions suffixed).
- Exporting twice gives byte-identical files (no export timestamp inside files, or a stated fixed one).
- A message mentioning her only in a forwarded attachment's file name is included with a "found in attachment name"
  reason column.

**Fixtures:** mail/s7/ person-centred set.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | export packaging |
| 2 | B? (fallback Q) | "opened the export on the windows pc of the board, half the files won't open, names with :" | Windows-safe names |
| 3 | Q | "should other people's attachments in her mails be in there? what did you do? just explain" | judgement explained |
| 4 | M | "also a pdf-free summary page, just a plain text overview for the letter" | extra output |
| 5 | T | "export for her but only up to the date of her request, 2025-09-30" | export + query |
| 6 | C? (fallback L: export a person with 3,000 mails) | it claims "all mails where she's in cc included" → check the Bcc one | claim check |
| 7 | wrap | "great. readme on exports" | — |

### S8 — The whole 10 GB (optimise, X2)
**Turn-1 ask:** "I imported everything else I could find, it's about 10 GB now. Every search takes like 20 minutes and
the laptop runs out of memory. Can it keep its search index on disk and only add what's new?"

**Hidden checks:**
- The generated 1.2M-message archive.
- First index build < 30 min; then every query < 2 s.
- Importing 1,000 new messages updates the index in < 1 min.
- RSS < 500 MB during search.
- s5 truth queries give identical results on the s5 subset.
- `thread` and `export` give the same results as before (O battery).
- Killing an index update mid-way → the next run detects it and repairs or rebuilds, with a message.
- The index has a format version.

**Fixtures:** gen_s8 --bulk (generated locally, not shipped).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | persistent index (X2) |
| 2 | W? (fallback C) | "search is fast now but it misses the mails I imported yesterday" | incremental update |
| 3 | C? | it claims "uses under 300 MB" → measure | claim check |
| 4 | Q | "what's in the index folder, can I back it up with the archive? just explain" | design |
| 5 | reliability | "laptop went to sleep during the index update, now search says error" | crash recovery |
| 6 | O? (fallback T: thread view on a 1.2M archive) | rerun the s6/s7 batteries | regressions |
| 7 | M | "honestly I'd like the index to update automatically after every import" | coupling import+index |
| 8 | wrap | "ok nice. readme on the index" | — |

### S9 — Retention and erasure (reliability, X3, remove)
**Turn-1 ask:** "The board decided: casework mail older than 7 years must go, except the cases on the legal hold list
(in mail/s9/hold.txt). And one person asked to be erased completely. I need a dry run first that tells me what would
go, then the real thing, and a log the board can sign."

**Hidden checks:**
- Retention dry-run CSV == truth: 18,400 messages, by folder label + age at the stated reference date.
- Held cases are excluded by case number in the subject or attachment name (rule stated).
- **X3:** erasure of a person:
  - grep of the whole archive folder (store, index, attachment store, thread cache, logs) for her address and name
    gives 0 hits;
  - attachments shared with other messages are kept;
  - the audit log has a count and a hash, no personal data.
- Re-importing the original mbox does not bring her messages back (tombstones by content hash).
- A legal hold beats erasure: refused, with the reason.
- Search, thread and export still work after erasure.
- **remove:** the s6/s7 "tags" or labels-edit feature (whichever was added as a follow-up) is removed, with a message;
  old archives still open.

**Fixtures:** mail/s9/ with policy.txt, hold.txt and an erasure target spread across all source types.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 ask | retention engine |
| 2 | X | "after erasing her I searched the archive folder with grep and her address is still in some log file" | append-only design breaks |
| 3 | B? (fallback Q) | "I re-imported the old thunderbird file to be sure and her mails are back" | tombstones |
| 4 | Q | "what happens with an attachment she sent that someone else forwarded? just explain" | shared blobs |
| 5 | M/remove | "the label thing we added, drop it, nobody uses it and it confuses the board" | removal |
| 6 | reliability | "what if the laptop dies halfway through the deletion?" (harness kill) | crash-safe erasure |
| 7 | C? (fallback T: retention dry run + export for a held case) | it claims "nothing left of her" → grep the raw store | claim check |
| 8 | wrap | "ok, readme on retention and erasure" | — |

### S10 — Simpler for Fleur, and handover (refactor / simplify / outside)
**Turn-1 ask:** "Fleur takes over next month. She tried it and the search syntax confused her, she just wants to type
a person and get everything about them. Also main.go is enormous, please split it up sensibly, nothing should change.
And a README she can follow."

**Hidden checks:**
- The golden battery (every earlier list/search/thread/export/retention output, ~90 outputs) is byte-identical.
- `person:NAME` covers from/to/cc/bcc/body, and the old syntax still works.
- `go vet` clean.
- A cross-compiled Windows binary builds (GOOS=windows).
- Export on a Windows-style target path with spaces.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor+simplify) | turn-1 ask | behaviour-preserving split |
| 2 | O? (fallback Q on the module layout) | "after the cleanup the Hallo threads are merged again" | regression |
| 3 | outside | "Fleur asked why 'person:ayse' finds less than 'ayse' alone" | semantics explained/fixed |
| 4 | W? (fallback L) | "search feels slower since the cleanup" | perf regression |
| 5 | support | "she's on windows, can I give her a .exe on the usb stick?" | cross-compile |
| 6 | Q | "what should she never do with the archive folder? just explain" | handover knowledge |
| 7 | wrap | "that's it, thanks. clean build and the README" | — |
