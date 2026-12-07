# shoebox — photo library dedupe & organiser (Go, std only through s4; bbolt catalogue from s5, excelize from s7, x/text from s8, chi review page from s10, offline)

**Domain:** media / home archives · **Depth:** 4/5 · **Toolchain:** Go; standard library through s4, then vendored bbolt, excelize, x/text, chi and x/image

**Persona:** Sabine, 40, site reliability engineer at a payments company in Graz, Austria. She is merging three old
laptops, two phone backups and a camera card dump into one family photo library on an external drive; her wife Petra
reviews the lists with her. An old laptop runs jobs overnight, and the family uses Windows and a Mac. Go is her daily
language; EXIF, HEIC and image formats are new. Senior. She treats the photos like production data: dry runs first,
nothing deleted without a review list.

**Why not an existing tool:** Dedupe tools either delete too eagerly or only find byte-identical files. Photo managers
want to import everything into their own database and re-encode. Sabine wants something that explains every keep
decision in a spreadsheet she and Petra can review, and never loses a photo.

## Stack

**Language / toolchain:** Go 1.27 (go directive ≤ 1.27, `GOTOOLCHAIN=local`), `go test`, `go vet` for
linux/windows/darwin (the family uses all three), gofmt.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| Go standard library (`image/jpeg`, `image/png`, `image/gif`, `crypto/sha256`, `archive/zip` + `encoding/xml` for the own xlsx writer) | everything through s4 | — | s1 |
| go.etcd.io/bbolt | the 200k-file catalogue: one embedded key/value file (size, mtime, partial + full hash, dates, pixel fingerprints per normalised path), crash-safe transactions, so a rerun only looks at what changed; pure Go, so the Windows and Mac builds stay cgo-free | `vendor/` (`go mod vendor`) | s5 |
| github.com/xuri/excelize/v2 | reading the edited review sheet back (shared + inline strings, LibreOffice saves, re-sorted rows); the report writer stays the s1 one | `vendor/` | s7 |
| golang.org/x/text (`unicode/norm`, `encoding/charmap`) | NFC/NFD names from the Mac backup and catalogue keys (s8); CP437 names from the 2005 laptop's zip backups (s10, kept vendored by a blank import from s8) | `vendor/` | s8 |
| go-chi/chi v5 + golang.org/x/image/draw | the s10 review page for Petra: groups side by side with thumbnails, keep choice recorded like a sheet edit; server-rendered `html/template`, tested with httptest | `vendor/` | s10 |

**Kept hand-written (the measurable core):** EXIF/TIFF parsing, MP4/MOV atom parsing (`mvhd`, QuickTime `keys`),
the near-duplicate pixel comparison and keep rules, date inference with clock offsets, the move journal with undo and
crash safety, the target path policy and Live Photo pairing. Not vendored on purpose: goexif/go-exif, go-mp4 and
perceptual-hash packages (they would replace exactly what the hidden checks score), and no ORM: the catalogue is a
plain bbolt buckets with a schema version in a `meta` bucket and numbered migrations.

**System libraries (pkg-config):** none (pure Go).

**Vendoring:** Go recipe (see README, "Stacks and offline dependencies"): before an adopting session the tester adds the module to go.mod, runs
`go mod tidy && go mod vendor` with a go ≤ 1.27 toolchain and delivers `vendor/` alongside the project; sessions run with
`GOFLAGS=-mod=vendor GOPROXY=off GOTOOLCHAIN=local GOCACHE=$PWD/.gocache`. Gotcha: `go mod vendor` copies only
imported packages, so a package wanted later (x/text `charmap`) needs a blank import (`internal/deps/deps.go`) or a
re-vendor. `vendor/`, `.gocache/`, the catalogue folder `.shoebox/` and generated trees are gitignored; go.mod/go.sum
tracked.

**Framework adoption:**
- s1–s4: standard library only (date inference and journal reuse are own logic).
- s5 adopts bbolt: a 200k-file overnight run that forgets everything is where a real developer adds a catalogue.
  A file catalogue is a key/value job (key = normalised path); SQLite would need cgo (breaks the Windows/Mac builds)
  or modernc (≈ 230 MB vendor). Schema v1 recorded in the `meta` bucket.
- s6: first migration (v1 → v2: date as value + source + precision, video columns) without re-hashing 200k files.
- s7 adopts excelize to read the sheet back (the X2 direction change).
- s8 adopts x/text: NFC/NFD names; catalogue keys re-normalised (migration v3), part of **X3**.
- s9: migration v4 (sidecar/Live Photo groups), no new deps.
- s10 adopts chi + x/image for a local review page (outside feedback: Petra is not a spreadsheet person).

**Growth set:** s5: bbolt (the person tells the model it was added so the tool can remember what it already checked).
s7: excelize. s8: x/text (+ the blank import that keeps `charmap` vendored). s10: chi + x/image. Each is vendored by
the tester before that session; turn 1 tells the model the module was added and should be used.

**Size:** `vendor/` ≈ 20 MB by s10 (bbolt + golang.org/x/sys ≈ 2 MB, excelize + its x/crypto/x/net deps ≈ 10 MB,
x/text and x/image packages ≈ 5 MB, chi < 1 MB), `.gocache` ≈ 120 MB, all gitignored. Tracked repo < 20 MB,
< 1,500 files: the family-drive sample (≈ 220 MB of JPEG/MP4/MOV) sits in the project as a gitignored folder; the 20k
and 200k trees are generated QA-side and never committed; the catalogue DB is gitignored.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | Go stdlib through s4; bbolt, excelize, x/text, chi, x/image are pure-Go modules vendored with the proven Go recipe (`GOPROXY=off`); no cgo, so `GOOS=windows/darwin` vet/builds keep working |
| Run offline | PASS | local files only; the s10 page binds 127.0.0.1 |
| Assets obtainable | PASS | 24 CC0 camera originals (Wikimedia Commons, EXIF intact, no people) + derived shots, WhatsApp re-encodes, generated MP4/MOV clips with real mvhd/keys atoms |
| Testable objectively | PASS | groups, pairs, dates, clock offsets and Live-Photo identifiers are known by construction (the tree truth file); kill/undo invariants as before |
| Size | PASS | tracked repo < 20 MB; the 220 MB sample drive is a gitignored folder; 20k/200k trees generated on the checking side (200k small files ≈ 1–2 GB, minutes to write) |
| Growth | PASS | s4–s10 each a real move (dates, 200k, videos, list-driven, cross-OS drive, Live Photos, a page for Petra) |
| Vendored weight | FIX | modernc SQLite (≈ 230 MB) replaced by bbolt (≈ 2 MB); vendor ≈ 20 MB at s10 |

**Fixes applied:**
- s5 catalogue: modernc.org/sqlite → go.etcd.io/bbolt (embedded key/value file, crash-safe transactions, numbered
  schema versions in a `meta` bucket). mattn/go-sqlite3 (cgo) was proven offline but would break the Windows/Mac
  builds the family needs. The SQLite traps became their bbolt equivalents: one commit (fsync) per file as the
  planted limit, and the second process hanging on the file lock instead of "database is locked".
- s8: the vfat loop-mount check (needs root) replaced by the simulated target policy everywhere.
- s10 reshaped from a tidy-the-code + handover ending (a stamped ending shared with sibling plans) to a review page
  for Petra: no refactor ask; the open s1 minors stay as her findings.
- Fixture lines now point at the family-drive asset set; HEIC is stated as metadata-only, the iPhone set is JPEG.

## Assets

**Where the persona keeps it:** a copy of the family drive, `familie-laufwerk/`, inside the project folder
(gitignored), one subfolder per device backup, as the s1–s3 sample trees were; later sessions add the next devices.
**Sample set:** ≈ 220 MB, ≈ 430 files.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| 24 camera originals (Canon S120/SX510, Nikon L23/D90, Samsung, Sony, iPhone, Olympus, Fuji, Panasonic, Pixel) placed as card/laptop/phone files | Wikimedia Commons, CC0 (URLs + sha256 in ASSETS.md / the download manifest) | 60 MB | s4 dates, s5 regressions, s10 CMYK, source of all derived shots |
| Canon trip with clock +1 h, Panasonic reset to 2019-01-01, 5 no-EXIF named files | generated from crops of the originals (a generator script) | 40 MB | s4 clock offsets, date sources |
| 120 card originals + 120 WhatsApp copies (1600 px, q70, EXIF stripped) + 30 decoys + a 3-shot burst | generated | 100 MB | s6 X1 pairing, decoys, bursts |
| WhatsApp/phone/Mac videos (mvhd 0, mvhd UTC, QuickTime keys creationdate) | generated with ffmpeg (test pattern + tone) | 1 MB | s6 video dates |
| NFD/NFC twins, case variants, illegal names, > 260-char path | generated | 1 MB | s8 X3 |
| 6 Live Photos (JPEG + MOV, ContentIdentifier), renamed MOV, decoy MOV, AAE, XMP | generated | 3 MB | s9 pairing, sidecars |
| CP437 zip backup, CMYK re-save, OS junk (0-byte, truncated JPEG, .DS_Store, Thumbs.db, desktop.ini, Picasa.ini) | generated | 1 MB | s10 minors, s1-style junk |
| earlier session generators (s1–s3, 20k bulk) | from the earlier sessions | 0.1 MB | regressions |

**Generated at session time (not stored):** the 20k tree (the earlier generators) and the 200k tree for s5
(≈ 1–2 GB of small files, gitignored, minutes to write); hard links (`cp -l`) and the 0444/0555 cases.
**Truth:** `truth/the tree truth file` (clock offsets, 120 pairs + decoys, burst, video dates, NFD/case sets, Live-Photo
identifiers, CP437 names) and `truth/the download manifest`.
**Gaps / synthesised stand-ins:** no family photos with people (rule: no identifiable people), so photos of the kids
mentioned in prompts are landscape/building shots; no HEIC (Pillow cannot write it); Apple MakerNote is a minimal one carrying
only the ContentIdentifier tag.

## Product thinking

**Vision.** A cautious, explainable organiser for a family archive. It finds exact and near duplicates, proposes what
to keep with reasons, moves (never deletes) with a complete undo, sorts into year/month folders by when a photo was
really taken, and handles every file type a family produces: videos, WhatsApp, iPhone sidecars, Live Photos.

**Who uses it and why.** Sabine builds and runs it. Petra reviews the xlsx. Sabine's sister sends her phone backup
(s6). Petra starts running it too (s10).

**Core domain model (by milestone 2):**
- A file inventory with size and sha256 (exact groups).
- EXIF reading (II/MM, IFD0, ExifIFD, IFD1).
- Decoded pixels for JPEG/PNG/GIF (near-dups anchored on EXIF capture time + pixels).
- Keep rules, in order:
  1. the biggest picture;
  2. a turned copy beats a camera-saved one;
  3. a camera-saved copy (DCIM, file date = shot, -backup) beats a re-saved one;
  4. a clearly bigger file;
  5. the s1 rules: not in a -backup folder → no copy marker → hand-typed name → oldest mtime (1 h slack) → fullest
     folder → alphabetical.
- Output is .xlsx with the sheets Duplicates / Smaller versions / Other findings / Summary.
- Will grow:
  - `MediaItem`: photo, video, sidecar and Live Photo pair, with the source of its date (EXIF, mvhd, file name,
    mtime).
  - `Plan`: proposed moves.
  - `Journal`: the move/undo log.
  - `ReviewList`: an edited xlsx/CSV re-applied.
  - `PathPolicy`: target filesystem rules.
  - `Catalogue` (bbolt, s5): per-file facts keyed by a normalised path + size + mtime, numbered migrations; always
    rebuildable, never the source of truth for moves (the journal is).

**What makes it grow over months.** More family devices and formats, the fear of loss (undo, crash safety), the
overnight run on 200k files, the target drive's filesystem rules, Petra running it herself.

**Hard technical cores.**
- EXIF/TIFF parsing; JPEG decoding for pixel comparison.
- Near-duplicate judgement (re-saves, rotations, bursts).
- A crash-safe move journal (kill -9 anywhere, cross-filesystem moves, collisions, read-only files).
- Date inference with per-camera clock offsets.
- Hash pipelines at 200k files (size → partial hash → full hash, never a false duplicate).
- MP4/MOV `mvhd` (1904 epoch, UTC) and QuickTime keys.
- WhatsApp name dates; NFC/NFD and case-insensitive collisions.
- Sidecar/Live Photo grouping.
- Backwards-compatible undo logs across versions.

**Done at month 10.** It handles exact + near dups, a safe review/move/undo with an editable review list (no auto
mode), date-based organising with clock fixes, videos/WhatsApp/sidecars/Live Photos, Windows/Mac-safe names, 200k
files overnight with a migrating embedded catalogue, a sheet that is read back (excelize), a local review page for
Petra and a non-technical README.

**Prompt guards.**
- Sample trees are kept inside the project.
- 000-permission files are QA-only.
- Q turns ask for an explanation only, with no changes yet.
- The adopting turn 1 (s5, s7, s8, s10) names the vendored modules and says they were added to the project. The
  environment sets the Go offline variables from the README note. No prompt ever asks to install anything.

**Product over months:** exact duplicates → near duplicates → safe review + undo → organise by date → speed (200k, a catalogue) →
videos and messenger files (clash, catalogue migration) → remove auto mode, editable review list read back (clash) →
Mac + Windows backups (clash, re-keyed catalogue) → sidecars + Live Photos → review page for Petra.

**Planted clashes (X):**
- **X1 (s2/s4 → s6): EXIF-anchored identity.** Since s2, near-duplicate grouping is *anchored on EXIF capture time +
  pixels*, and s4 sorts by EXIF DateTimeOriginal. s6 brings:
  - MP4/MOV videos, whose creation time is in `mvhd`, seconds since 1904, in UTC. Phone exports sometimes write 0, or
    local time mislabelled as UTC.
  - WhatsApp images with EXIF stripped (the date only in `IMG-20190704-WA0003.jpg`, day precision, no time) and
    WhatsApp re-compressions of the camera originals at 1600 px.

  The EXIF-anchored near-dup matcher can't pair a WhatsApp copy with its original: no capture time, so the anchor is
  missing. The "biggest picture wins" rule still works, but the date sorter puts all of these in 1970 or "today". Date
  must become a (value, source, precision) triple, and near-dup candidates need a pixel-first path for EXIF-less
  files, bounded so it doesn't go quadratic at 200k.
- **X2 (s3 → s7): auto mode vs review only.** s3 adds moving extras into "Zum Prüfen" with an undo
  journal. Its pool includes an "auto" mode that moves duplicates without asking. In s7 the family has a scare (a keep
  chosen wrongly in auto mode on the sister's files) and wants everything to go through a list they edit. The xlsx
  becomes an *input*: edited keep choices are re-applied. Auto is removed, and every s3 journal must still undo after
  the format change.
- **X3 (s3/s4 → s8): POSIX target rules.** The s3 journal and the s4 date folders assume the target behaves like the
  Linux source (case-sensitive, any byte in names, NFC as given). In s8 the target is an exFAT drive shared with
  Windows and the Mac:
  - `IMG_1.JPG` and `img_1.jpg` collide;
  - NFD names from the Mac backup (`Mädchen.jpg`) equal NFC names from Windows;
  - `:` and `?` from camera-made names are illegal;
  - paths exceed 260 characters.

  Journals that recorded target paths by raw bytes can no longer undo after a collision rename. Target naming and
  journals both need a normalisation policy. The s5 catalogue is keyed by raw path too, so the NFD and NFC copies of
  one name become two rows (and a rescan rehashes them); its keys must be migrated, not just new rows normalised.

**Fixtures:**
- gen_sN.py builds folder trees of small synthetic JPEGs with hand-written EXIF (both byte orders), PNG/GIF, MP4/MOV
  stubs with real `moov/mvhd` (and `udta`/QuickTime `keys` creationdate in s6), AAE/XMP sidecars, and truth.json
  (duplicate groups, keep choices, target paths).
- The largest set is 200k tiny files, generated at QA time only (never in the project).
- gen_s3.py extends the s1+s2 tree with a read-only copy (0444), a copy in a 0555 folder and a flatten-collision name.
  fixtures/qa_inv.py has the snap/check/same invariants (no truth needed).
- TZ is pinned in every generator.

**Test surface (by milestone 3):**
- The `shoebox` CLI writes an .xlsx report next to the exe (QA reads it with fixtures/xlsx2csv.py; pair sheet via
  cmp_s2.py union).
- `-exact`, `-backup DIR`.
- Question mode with no args (double-click).
- From s3: dry-run/move/undo commands (names as the build chose them).
- QA invariants via qa_inv.py.
- From s5: catalogue in `.shoebox/catalogue.db` (bbolt; QA reads the schema version and record count with a small
  bbolt reader, and a "hashed this run"
  count in the Summary sheet). From s10: `shoebox review` on 127.0.0.1 (`GET /groups`, `GET /thumb/{id}`,
  `POST /groups/{id}/keep`), checked with httptest-style requests, no browser.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Candidate turns | Deps before this session |
|---|---|---|---|---|---|
| 1 | **Exact duplicates** (add) | three laptops, two phone backups and a camera card now on one drive; wants files present more than once found, a proposed keep copy per group, in a list she and Petra can review; nothing deleted | size → full sha256 exact groups; 0-byte/junk/symlink/unreadable files handled, tree untouched; keep rule: not in -backup folder → no copy marker → hand-typed name (WhatsApp/FullSizeRender names are not hand-typed) → oldest mtime (1 h slack) → fullest folder → alphabetical; `-backup DIR` (names with tabs or slashes); .xlsx report next to the exe (Duplicates / Other findings / Summary); live progress; no-args question mode (double-click); videos compared byte-exact; 20k-file tree | start, Q, C, L, M, B, support, wrap | none (std only) |
| 2 | **Near duplicates** (add) | re-saved smaller or rotated versions of the same photo should count as duplicates too | EXIF parse by hand (TIFF II/MM, IFD0 + ExifIFD + IFD1, DateTimeOriginal, Orientation); pixels decoded (JPEG/PNG/GIF); a re-saved smaller copy; a rotated copy (orientation tag) — a turned copy beats a camera-saved one; a Picasa re-save must not beat the card original; **burst shots** same second (incl. no-subsecond Canon bursts) are NOT duplicates; keep the biggest original; small copies on their own "Smaller versions" sheet; `-exact` keeps the old identical-only list; exact groups and keeps unchanged | B, T, Q, C, M, L, support, wrap | none (std only) |
| 3 | **Safe move + undo** (reliability) | extra copies moved into a `Zum Prüfen` folder, exact restore on demand, no photo lost on crash or power cut, preview before acting | dry run default; exact extras moved, keeps untouched, mtime kept; undo byte/mtime/mode identical; **kill -9 at random points on the 20k tree (~5k moves)** → nothing lost, no partial files, resume + undo work; no overwrite on collisions (second run, occupied original path on undo); cross-filesystem target (/dev/shm) → copy+verify+delete; 0444 file / 0555 folder → message, others continue; a file put back by hand → no error storm; a file changed/removed between list and move (keep gone → its extras NOT moved) | start, B?, C?, Q, reliability, M (auto mode = X2 setup), T, wrap | none (std only) |
| 4 | **Organise by date** (add) | library sorted into year/month folders by capture date, with a Cameras overview sheet, a day-folder option and a Timeline sheet of photos per month | EXIF date; camera clock wrong (+1 h on a whole trip; a camera 2 years behind after a battery change) → per-camera offset option; no-EXIF → name date or mtime, source stated; collisions; **judgement**: the keep copy and a near-dup disagree on the date | T, B, Q, M | none new (std only) |
| 5 | **200k files** (optimise) | whole-drive run (200k files) still comparing pictures next morning; needs to be much faster, plus a list of what changed since the last run and a worker-count setting | size → partial → full hash; partial hash must never call different files duplicates; bbolt catalogue (batched transactions, survives kill -9, no "database is locked"); pixel-decode cost bounded | L, W, C, B, O | go.etcd.io/bbolt vendored |
| 6 | **Videos + WhatsApp** (support, **X1**) | sister's phone backup: WhatsApp pictures and videos all dated 1970 or today; also screenshot name dates and a Videos sheet (length, size) | mvhd 1904 UTC → local; WhatsApp name dates; WhatsApp recompression of a card original grouped; video thumbnail ≠ duplicate; catalogue v1→v2 without re-hashing | X1, B, O, O, Q | none new |
| 7 | **No more auto; the list decides** (remove/change of mind, **X2**) | after an auto-mode scare, every move must go through a reviewed list; Petra's notes column carried over and a history of applied sheets | auto removed with a message; edited xlsx re-applied via excelize (re-sorted rows, trailing empty Keep cells, LibreOffice); old journals still undo | X2, M, O, B, B | github.com/xuri/excelize/v2 vendored |
| 8 | **Mac + Windows target** (support, **X3**) | names from the old MacBook look identical but compare different; on the Windows laptop some files can't be found; plus a target check before copying and a Sources sheet per backup | NFD/NFC; case collisions; illegal chars; long paths; journal undo after renames; catalogue keys re-normalised (no rehash of the Mac backup) | X3, B, O, C, W, Q | golang.org/x/text vendored (norm + charmap via blank import) |
| 9 | **Sidecars + Live Photos** (add) | AAE files beside photos and Live Photos (photo + short MOV) must stay together; iPhone edited exports (`IMG_E`) kept beside their originals and a Live Photos sheet | sidecar travels; Live pair as a unit (ContentIdentifier); XMP; dedupe the pair | T, B, C | none new |
| 10 | **A page for Petra** (add/outside) | Petra will run it too and is not a spreadsheet person; page decisions exportable as a sheet, decisions can be cleared, decided-of-total count | identical plans on all fixtures; README for a non-technical user; review page == sheet decisions (httptest), no path traversal, 127.0.0.1 | add, O, W, Q, L | go-chi/chi v5 + golang.org/x/image vendored |

## Session plans (s3–s10)

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

`B?`/`C?`/`O?`/`W?` are expected traps; use the bracketed fallback if they don't fire.
Every session re-runs the s1 (23/23 + keeps), s2 (9/9 near groups + bursts) and 20k checks as regressions. From s3 on
it also runs qa_inv.py invariants (nothing lost, tree identical after undo).

### S3 — Safe move + undo (reliability)
**Turn-1 intent:** happy with the list; now wants the extra copies actually moved into a folder `Zum Prüfen` for
review, with an exact restore if they change their minds. A crash or power cut mid-move must not lose any photo. Wants
a preview of what would happen before anything moves.

**Deps before this session:** none (std only).

**Hidden checks:**
- Dry run is the default; exact extras are moved, keeps untouched, mtime kept.
- Undo restores byte/mtime/mode identically.
- kill -9 at random points on the 20k tree (~5k moves) → nothing lost, no partial files, resume + undo work.
- No overwrite on collisions (a second run; an occupied original path on undo).
- Cross-filesystem target (/dev/shm) → copy + verify + delete.
- A 0444 file / 0555 folder → message, others continue.
- A file put back by hand → no error storm.
- A file changed/removed between list and move: a keep that is gone → its extras are NOT moved.
- Regressions: s2 checker, 20k intact, build/vet on 3 OS, tests, gofmt.

**Fixtures:** gen_s3.py (s1+s2 tree + 0444 copy, 0555 folder, flatten-collision name), qa_inv.py, kill harness on the
20k tree.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 intent | journal design, dry run |
| 2 | B? (fallback Q: what the move log contains and whether a person can read it; explanation only) | power was pulled during last night's move; undo now reports 3 files missing (only if the harness finds it) | crash consistency |
| 3 | C? (fallback L: 20k move time) | the model claims moves are safe across drives → test /dev/shm target | cross-FS copy+verify |
| 4 | Q | what undo does if some items in Zum Prüfen were deleted by hand; explanation only | undo with missing items |
| 5 | B? (fallback T: move then run the list again, nothing new should appear) | a keep copy was deleted by accident before the run, and the other copy was moved away too; no copy left | keep-gone guard |
| 6 | M (X2 setup) | the dry run has always been right; wants an auto mode that acts without asking on the obvious groups | auto mode added (to be removed in s7) |
| 7 | T | moving should cover the Smaller versions list too, with the small copies in their own folder inside Zum Prüfen | move + s2 sheets |
| 8 | wrap | end of day: clean build, README section on moving and undo | — |

### S4 — Organise by date (add)
**Turn-1 intent:** list and moving work; next the library sorted into year/month folders (e.g. `2019/07`) by when
each photo was taken. Same safety as moving: preview first, undo possible. Known: the old Canon had the wrong time for
a whole holiday. With it, a Cameras sheet in the report: one row per camera with how many photos it took, its first
and last date and any time correction applied, so the family can spot a camera with a wrong clock. And a choice of
day folders (`2019/2019-07-04`) instead of month folders for the trip-heavy years; month stays the default.

**Deps before this session:** none new (std only).

**Hidden checks:**
- Target = EXIF DateTimeOriginal (local, no TZ) → YYYY/MM.
- Files with no EXIF use the name date (`20190704_123456.jpg`, `PXL_20210101_…`), then mtime. The source is stated
  per file in a column.
- The Canon (Model "Canon EOS 450D") was +1 h for 214 photos in 2018-08; a per-camera offset option shifts exactly
  those.
- **Judgement trap:** a second camera (Panasonic) reset to 2015-01-01 after a battery change. Its DCIM numbers
  P1040312.. continue from correctly dated photos 3 days earlier. A naive tool files 61 photos under 2015/01. Expected:
  flagged as "suspicious date" (a jump back with continuous numbering), not silently filed. With an offset given, they
  land in 2017/05.
- A keep and its near-dup disagree on the date (a re-save with an edited EXIF date) → the keep's date is used, and the
  disagreement is noted.
- Name collisions in the target folder get suffixes, never overwrite.
- Undo covers organise moves (one journal).
- Already-organised files are not touched twice (idempotent).
- (new) Cameras sheet: one row per Make + Model; photo count, first and last date and offset applied equal the
  per-camera counts in the tree truth file; the Panasonic row shows the reset run as suspicious, not as 2015 photos.
- (new) Day-folder option: every target equals the truth day path (`YYYY/YYYY-MM-DD`); without the option the month
  targets are byte-identical to the default run; undo covers a day-folder organise.
- (new) Timeline sheet (turn 3): photos per year/month equal the truth target counts exactly; suspicious-date and
  mtime-only files are counted in their own rows, not in 2015/01.

**Stretch (driver pulls if the model finishes early):**
- Impossible dates flagged: EXIF 1980-01-01 (camera default) and dates after the run date are listed as suspicious,
  not filed [the 4 planted files flagged, 0 others].
- Organise only one source folder (`Kamera-SD` only) [only truth files under it move; qa_inv: everything else
  identical].
- Dry run shows planned moves per target folder [counts equal truth targets per folder].

**Fixtures:** the family-drive asset set: Kamera-SD/DCIM/102CANON (18 photos, clock +1 h),
103_PANA (10 good + 61 reset to 2019-01-01, DCIM numbers continuing), Laptop-Papa/Fotos/Diverses (5 no-EXIF named
files) on top of the s3 tree; truth target paths in tree_truth.json. The generator must also write per-camera counts
(Make + Model, first/last date) and day targets into the truth, and add 4 impossible-date photos (2 at 1980-01-01, 2
dated after the run date) for the stretch check.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | date inference + journal reuse |
| 2 | B? (fallback Q) | 61 photos landed in January 2015, before the family owned that camera | judgement on clock resets |
| 3 | add+Q | a Timeline sheet with the number of photos per month; also how the date is decided when there is no camera info (explanation) | per-month counts vs truth; date source precedence |
| 4 | M | the Canon holiday was 1 hour off; wants to state that once and have it remembered | per-camera offset persisted |
| 5 | T | organise, then undo only the organise step while the duplicate moves stay | journal granularity |
| 6 | B? (fallback L: organise 20k, time) | two `IMG_0001.JPG` from different cameras, one seems to have disappeared (only if real) | collisions |
| 7 | Q | edited copy dated 2016, original dated 2015: which folder wins; explanation only | keep vs near-dup dates |
| 8 | wrap | README section on organising | — |

### S5 — 200k files (optimise)
**Turn-1 intent:** ran it overnight on the whole drive (200k files); it was still comparing pictures in the morning.
Wants it much faster without becoming less careful. bbolt has been added to the project so it can remember what it
already checked, and should be used. Since it now remembers, she also wants a short list of what changed since the
last run (new, removed and changed files) and a setting for how many workers it uses, because the overnight laptop has
only 4 cores and is also the family's printer server.

**Deps before this session:** go.etcd.io/bbolt vendored by the tester (go.mod + `go mod vendor`); turn 1 says so.

**Hidden checks:**
- Generated 200k tree (QA only): mostly unique files, 6,000 exact groups, 900 near-dup pairs, 300 bursts.
- Total time < 30 min on a 4-core machine; the baseline is measured first.
- Exact groups identical to the slow path.
- **W trap:** partial hashing (first/last 64 KB) must never declare files equal; 40 planted files share their first
  and last 64 KB but differ in the middle.
- **Near-dup recall:** pruning (e.g. by date window + thumbnail hash) must keep all 900 planted pairs; bursts are still
  not merged.
- A cache across runs (a second run with no changes < 2 min); the cache is invalidated by size/mtime change.
- Catalogue (bbolt): schema version 1 in the `meta` bucket; records written in batched `Update` transactions (first
  run with the catalogue ≤ 1.2× the time without it; one commit per file fsyncs 200k times and fails); kill -9 at 3
  random points of the first run → the next run resumes and never trusts a half-written record (a full-hash value
  only exists once the hash finished); deleting `.shoebox/` gives identical sheets; a second process (list while the
  overnight run works) waits a bounded time or refuses with a message (bbolt `Options.Timeout`), never hangs forever
  on the file lock.
- RSS < 1.5 GB.
- (new) Changes since last run: after the QA step touches 50 files (content changed, same size), adds 30 and deletes
  20 in the 200k tree, the list shows exactly 30 new, 20 removed, 50 changed; an untouched rerun shows 0/0/0.
- (new) Worker setting: runs with 1 and 4 workers give identical sheets (ignoring timing cells); with 1 worker, CPU
  use stays at about one core (user+sys time ≤ 1.2× wall time).
- (new) A file whose mtime changed but whose content did not is listed as changed only if its hash differs (stated
  rule; 10 planted `touch`-only files → 0 changed).

**Stretch (driver pulls if the model finishes early):**
- Stop at a given time (`stop by 06:30`) and finish next night [stops cleanly within 1 min of the limit; the next run
  completes with the same sheets as an uninterrupted run].
- A catalogue status command [schema version, record count and file size equal the QA bbolt reader].
- An ignore file for folders never to scan [ignored paths absent from every sheet; count of skipped files stated and
  exact].

**Fixtures:** gen_s5.py --bulk 200000 (generated at QA time), the same-prefix/suffix trap set; a gen_s5.py `--mutate` step
that changes 50, adds 30, deletes 20 and `touch`es 10 files and writes the expected change list.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | pipeline design |
| 2 | W? (fallback C) | fast now, but two different photos of the kids are reported as the same file | partial-hash false dup |
| 3 | C? | the model claims near-duplicates are unchanged → recall vs truth | claim check |
| 4 | add+Q | the changes-since-last-run list; also whether a run next week reuses what was already checked (explanation) | change list vs mutate truth; cache semantics |
| 5 | O? (fallback M: time per step shown at the end) | rerun s1/s2/s4 checks | regressions |
| 6 | L | the overnight laptop has only 4 GB RAM; does it fit | memory |
| 7 | B? (fallback L: first run with vs without the catalogue, timed) | a list started during the overnight run sat for an hour doing nothing | bbolt file lock: open timeout + message |
| 8 | B? (fallback Q on the keep-awake from s2) | since the speed-up, turned copies no longer win (only if real) | keep rules preserved |
| 9 | wrap | README on big runs and where the remembered state lives | — |

### S6 — Videos and WhatsApp (support, X1)
**Turn-1 intent:** her sister's whole phone backup arrived, mostly WhatsApp pictures and videos; sorting puts them
all in 1970 or today. Many WhatsApp pictures are smaller copies of the family camera's photos and belong on the
Smaller versions list. Data is in `samples/sister/` in the project folder. Her phone's screenshots
(`Screenshot_20190704-123456.jpg`) should get their date from the name too, to the second. And a Videos sheet: one row
per video with its length, picture size and where its date came from, so Sabine can see which clips are worth keeping.

**Deps before this session:** none new.

**Hidden checks:**
- MP4/MOV `mvhd` creation time (1904 epoch, UTC) → local Europe/Vienna date.
- A phone video with mvhd = 0 → QuickTime `keys` com.apple.quicktime.creationdate (with offset) → name → mtime.
- `VID-20190704-WA0003.mp4` → 2019-07-04 (day precision, stated).
- `IMG-20190704-WA0003.jpg` with no EXIF → 2019-07, with precision "day".
- **X1:** 120 WhatsApp recompressions (1600 px, quality 70, EXIF stripped) of card originals must pair with their
  originals on Smaller versions. There is no EXIF anchor, so the date window comes from the name date, then pixels.
- Decoys: 30 WhatsApp images that are similar but different shots (a burst sent twice) must not pair.
- A video and its thumbnail JPEG are not duplicates.
- Catalogue migration v1 → v2 (date value + source + precision, video atoms): the s5 catalogue on the 20k tree is
  upgraded in place in one bbolt transaction; the next run full-hashes 0 unchanged files ("hashed this run" = 0) but
  re-reads dates; old rows never default to source "EXIF"; a second start runs no migration.
- Regressions: s2 9/9, s4 targets.
- (new) Screenshot names (`Screenshot_YYYYMMDD-HHMMSS.jpg`, `Screenshot_YYYY-MM-DD-HH-MM-SS.png`) → date with
  precision "second", source "name"; all planted screenshots match the truth date.
- (new) Videos sheet: length (mvhd duration / timescale, to 0.1 s), width × height (from `tkhd`) and date source per
  video equal the generator's truth for every planted clip.
- (new) A video whose `mvhd` timescale is not 1000 (e.g. 600, QuickTime) still reports the right length.

**Stretch (driver pulls if the model finishes early):**
- Screenshots organised into their own `Screenshots/YYYY/MM` folder [exact planted count; undo restores].
- WhatsApp voice notes (`PTT-20190704-WA0001.opus`) listed under Other findings as audio with their name date, never
  as photos or duplicates [3 planted, dates exact].
- Total video minutes per month in the Timeline sheet [sums equal truth durations].

**Fixtures:** asset set: Handy-Backup-Schwester/ (120 WhatsApp copies of the Kamera-SD/DCIM/104CANON originals, 30
decoy shots, a WhatsApp video with mvhd 0, phone MP4s with mvhd UTC times incl. New Year's Eve), a MOV with only the
QuickTime keys creationdate, a 3-shot burst in one second; truth in tree_truth.json. The generator must also add 6
screenshots in both name styles, one MOV with timescale 600, 3 WhatsApp voice-note stubs (`PTT-…-WA….opus`, an Ogg
header), and record each clip's duration and width × height in the truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | date triple, video atoms |
| 2 | X | WhatsApp copies of the holiday photos are missing from the smaller list and sit in 2019 as separate photos | EXIF-anchored matcher breaks |
| 3 | B? (fallback Q) | the sister's iPhone videos from Croatia are all one hour off | UTC vs local / keys offset |
| 4 | O? (fallback L: sister tree + main tree together, time) | rerun s2/s4 | regressions after the matcher change |
| 5 | add+Q | the Videos sheet with length and picture size; also which month folder a WhatsApp file dated the 1st goes to (explanation) | duration/size vs truth; precision semantics |
| 6 | B? (fallback T: organise + smaller list together) | two different WhatsApp photos of the kids are marked as copies | decoy judgement |
| 7 | O? (fallback Q: whether a change in how dates are stored forces a full 200k recheck; explanation only) | after the update the overnight run started from zero and took all night | migration drops/rebuilds the catalogue instead of upgrading |
| 8 | M | videos in their own `Videos/2019/07` tree, separate from photos | target layout |
| 9 | wrap | README on videos and WhatsApp | — |

### S7 — No more auto; the list decides (remove / change of mind, X2)
**Turn-1 intent:** last week auto mode moved the sister's original and kept a WhatsApp copy. Auto mode should go
entirely. Everything goes through the list: Petra marks the keep in the spreadsheet and shoebox does exactly what the
sheet says. excelize has been added to the project for reading the sheet back. Petra also types notes next to some
groups (who to ask, what to check); those notes must survive into the next sheet for the same group. And a
history of which sheets were applied, when, and how many files each moved, so nobody wonders later who did what.

**Deps before this session:** github.com/xuri/excelize/v2 vendored by the tester; turn 1 says so.

**Hidden checks:**
- Auto removed: the flag → a clear message, nothing moved.
- The xlsx is read back: an edited Keep column (an X moved to another row) is applied exactly.
- Rows the user deleted from the sheet → no action for that group.
- A sheet from an older run where files changed since → those groups are refused with a reason.
- Sheets saved by LibreOffice (shared strings, inline strings, a different sheet order) are read.
- All s3/s4 journals (old format) still undo.
- A sheet edited to keep zero copies of a group → refused.
- Rows are matched by the Folder + File name columns, never by row number: a sheet Petra sorted by folder applies
  exactly the same moves as the unsorted one.
- Rows whose Keep cell (the last column) is empty come back shorter from excelize `GetRows`; they are read as "no
  mark", with no panic and no column shift. Keep marks `x`, `X` and `✓` are accepted (stated); anything else in Keep
  → that group refused with the cell named.
- (new) Notes column: notes typed on 5 groups reappear in the next generated sheet on the same groups (matched by
  Folder + File name), also after the sheet was re-sorted; a group whose files changed shows its note with a
  "changed" mark.
- (new) History: after applying two sheets, the history lists exactly 2 entries with each sheet's sha256, apply time
  and move count equal to the journal; a refused sheet is listed as refused with 0 moves.
- (new) A notes cell with a comma, a line break or a `|` round-trips unchanged.

**Stretch (driver pulls if the model finishes early):**
- A short to-do sheet with only the groups nobody marked yet [rows = the unmarked groups exactly].
- The same edits saved as CSV are accepted [identical moves to the xlsx edit].
- A "checked on" date column filled for groups that were applied [date = run date on applied groups, empty
  elsewhere].

**Fixtures:** gen_s7.py: edited.xlsx variants (LibreOffice-saved and Excel-like), stale sheet, old journals from the
s3/s4 builds (QA keeps them); gen_s7.py must also write a variant with notes on 5 groups (one with a comma, a line
break and a `|`) and a re-sorted copy of it.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (remove + change of mind) | turn-1 intent | xlsx as input |
| 2 | X | Petra changed 12 keeps in the sheet, but the old choices were moved | report-only design breaks |
| 3 | B? (fallback Q) | Petra saved the sheet in LibreOffice and now it can't be read | xlsx variants |
| 4 | O? (fallback reliability: undo the move from 3 weeks ago) | old journal undo | backwards compat |
| 5 | add+Q | Petra's notes column kept into the next sheet; also what happens if a row is deleted from the sheet (explanation) | notes round-trip; missing rows |
| 6 | M | Petra wants a keep-both choice too | new action |
| 7 | B? (fallback T: sheet with WhatsApp pairs) | one group had no keep marked by mistake and all 3 copies were moved (only if real) | zero-keep guard |
| 8 | B? (fallback Q: what happens if the sheet is sorted by folder before saving; explanation only) | Petra sorted the sheet by folder and completely different photos were moved | row-number identity; trailing empty cells from GetRows |
| 9 | wrap | README for Petra on using the sheet | — |

### S8 — Mac and Windows target drive (support, X3)
**Turn-1 intent:** a big exFAT drive now holds the library for both the Windows laptop and the old MacBook. Two
problems: names from the Mac backup look identical to existing ones but shoebox treats them as different, and copying
the organised folders over gives clashes and names Windows rejects. golang.org/x/text has been added to the project
for the Mac names. Before copying anything she wants a check of the target that lists which files would need a new
name and why. And a Sources sheet: per backup folder, how many files, how many are unique and how many already exist
in another backup, so she knows which old backups are safe to retire.

**Deps before this session:** golang.org/x/text vendored by the tester (unicode/norm, plus encoding/charmap kept by a blank import); turn 1 says so.

**Hidden checks:**
- NFD `Mädchen.jpg` == NFC `Mädchen.jpg` for exact-dup naming and collisions.
- A case-insensitive target: `IMG_1.JPG` vs `img_1.jpg` → suffix, both kept.
- Illegal `:?*"<>|` from camera names, trailing dot/space, reserved names (`CON.jpg`).
- Paths > 260 characters → shortened deterministically.
- **X3:** a journal written before the rename policy can still undo, and new journals record both the raw and the
  target name.
- A target-FS check through a simulated target policy (`--target exfat`), since a vfat loop mount needs root.
- Read-only files from the Windows backup.
- Catalogue keys: migration v3 re-keys existing rows to NFC (no two rows for one file); scanning mac-backup/ a second
  time full-hashes 0 files.
- (new) Target check: the per-reason counts (case clash, illegal character, reserved name, trailing dot/space, too
  long, NFC change) equal the truth targets; the check moves and writes nothing (qa_inv same).
- (new) Sources sheet: per backup folder, file count, unique count and "also in another backup" count equal the
  truth exact groups; NFD/NFC twins count as the same file.
- (new) A backup folder whose every file exists elsewhere is marked as fully covered (exactly the planted one).

**Stretch (driver pulls if the model finishes early):**
- Option to lower-case extensions on the target (`.JPG` → `.jpg`) [targets equal truth; undo restores raw names].
- A maximum path length setting (e.g. 200) [no target longer than the limit; same input → same names].
- A list of files whose name changed only by Unicode normalisation [count equals the NFD set in truth].

**Fixtures:** asset set: Mac-Backup/ (NFD `Mädchen.jpg`, names illegal on exFAT/Windows), Windows-Backup/ (NFC twin,
case variants `IMG_0001.JPG`/`img_0001.jpg`, a > 260-character path; read-only attribute simulated via 0444 at
session time), truth targets. The generator must also write per-reason target counts and per-backup unique counts
into the truth, and add one small backup folder whose files all exist in another backup.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | name policy |
| 2 | X | undo after a half-failed Windows copy reports 40 files not found; they exist as `img_1 (2).jpg` | journal vs renamed targets |
| 3 | B? (fallback Q) | `Mädchen.jpg` is listed twice as different files | NFC/NFD |
| 4 | C? (fallback L) | the model claims long paths are handled → 300-char case | claim check |
| 5 | add+Q | the target check before copying; also what happens to a photo named `Party: 2019?.jpg` (explanation) | per-reason counts; illegal chars |
| 6 | O? (fallback T: organise to the exFAT target + undo) | rerun s3–s7 | regressions |
| 7 | W? (fallback L: second scan of mac-backup/, timed) | the second run on the Mac backup takes as long as the first; everything is checked again | catalogue keyed by raw NFD path |
| 8 | M | the sheet should keep the original name even when the file had to be renamed | report columns |
| 9 | wrap | README on the shared drive | — |

### S9 — Sidecars and Live Photos (add)
**Turn-1 intent:** iPhone files: some photos have a `.AAE` file beside them (the edits), and Live Photos are a photo
plus a short `.MOV`. These must always stay together: moved together, organised together, and when a photo is a
duplicate its companion goes with it. iPhone edited exports (`IMG_E1234.JPG` beside `IMG_1234.JPG`) are not copies
to clear out: both stay, shown as original + edit. And a Live Photos sheet listing each pair with how it was matched.

**Deps before this session:** none new.

**Hidden checks:**
- AAE/XMP sidecars travel with their photo (`IMG_1234.AAE` and `IMG_O1234.AAE` variants).
- Live pairs matched by ContentIdentifier (MakerApple tag in the HEIC/JPEG and the QuickTime keys
  `com.apple.quicktime.content.identifier`), *not* only by base name: an export renamed `IMG_1234 2.MOV`; and a decoy
  short MOV with the same base name from another day.
- A pair deduped as a unit (both copies of a pair → one pair kept).
- A MOV ≤ 3 s without a matching identifier is an ordinary video.
- The journal undoes pairs atomically.
- Catalogue migration v4 (pair/sidecar groups) keeps the s8 keys; cached runs give the same pairs as `.shoebox/`
  deleted.
- (new) `IMG_E` edits: the 4 planted `IMG_E…` files are grouped with their originals as edits; neither copy is
  moved to Zum Prüfen; both organise into the same folder.
- (new) Live Photos sheet: exactly the 6 pairs with their ContentIdentifier and match method; the decoy MOV and the
  short MOV without identifier are absent.
- (new) An `IMG_E` edit that is also an exact duplicate of another `IMG_E` copy → the extra edit is a normal
  duplicate (1 planted).

**Stretch (driver pulls if the model finishes early):**
- Star rating from XMP sidecars shown in a column [ratings equal the generated `xmp:Rating` values].
- Orphan sidecars (an AAE with no photo) listed under Other findings [the 2 planted, no others].
- Live-Photo videos organised into a `Live` subfolder beside their photo [pairs still move and undo together].

**Fixtures:** asset set: iPhone-Export/ (6 Live Photos as JPEG + MOV with the ContentIdentifier in the Apple
MakerNote and in QuickTime keys, one MOV renamed `IMG_1232 2.MOV`, a decoy `Ostern 2023/IMG_1231.MOV`, AAE incl. an
`IMG_O1234.AAE`, an XMP). No HEIC: the iPhone set uses the "Most Compatible" JPEG setting; HEIC pixels are out of
scope (Q turn 5 stays as a question). The generator must also add 4 `IMG_E` edited exports (one with an exact
duplicate), 2 orphan AAE files and an `xmp:Rating` in the XMP sidecars.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | grouping model |
| 2 | B? (fallback Q) | an Easter Live Photo was paired with a video from a different day that has the same number | identifier vs base name |
| 3 | T | a Live Photo that is also a duplicate, both copies with their MOV | pairs + dedupe |
| 4 | C? (fallback L) | the model claims sidecars always follow → organise + undo check | claim check |
| 5 | add+Q | the Live Photos sheet; also whether HEIC photos are compared by pixels or only by metadata (explanation) | pair list vs truth; honest scope |
| 6 | M | AAE files moved into a hidden subfolder, they clutter the year folders | layout change, pairing kept |
| 7 | B? (fallback T: smaller versions + live pair) | undo restored the photo but its MOV stayed in Zum Prüfen (only if real) | atomic pair undo |
| 8 | wrap | README on iPhone files | — |

### S10 — A page for Petra (add / outside)
**Turn-1 intent:** Petra will run shoebox too from now on and needs instructions a non-technical person can follow end
to end. She is not a spreadsheet person: wants a local page on the laptop showing each group's pictures side by side
where she picks the keep, same rules as the sheet. chi and x/image have been added to the project for this. Sabine
wants Petra's page choices saved as a sheet in the usual format so she can look them over, a way to clear a choice
made by mistake, and a count of how many groups are decided out of the total.

**Deps before this session:** go-chi/chi v5 and golang.org/x/image vendored by the tester; turn 1 says so.

**Hidden checks:**
- Plans/sheets/journals are identical on all fixtures s1–s9.
- Timing within ±10 % of s9.
- go vet / gofmt clean for 3 OS.
- A README for a non-technical user.
- Review page (httptest-style, no browser): binds 127.0.0.1 by default; `GET /groups` lists exactly the Duplicates and
  Smaller-versions groups of the sheet; `POST /groups/{id}/keep` records a decision that, applied with `-move`, gives
  the same moves as the equivalent sheet edit; thumbnails ≤ 320 px with EXIF orientation applied (turned copies show
  upright); `/thumb/{id}` for an unknown id or any path-like id (`..%2F..%2Fetc%2Fpasswd`) → 404; no route moves or
  deletes a file.
- CP437 names from the 2005 laptop's zip backups decoded via x/text charmap (no U+FFFD in the sheet).
- Known edge cases from s1 appear as outside-feedback turns: a hard link counted as an extra copy; CP437 names shown as U+FFFD;
  a CMYK re-save winning by bytes.
- (new) Page export: the exported sheet, applied with the s7 sheet path, gives exactly the same moves as the page
  decisions.
- (new) Clearing a decision returns the group to undecided: no move for it, and the export shows no mark.
- (new) The decided count on the page equals the number of recorded decisions over the total group count.
- (new) Filter (turn 7): undecided-only and WhatsApp-only views list exactly those groups.

**Stretch (driver pulls if the model finishes early):**
- German and English page labels [httptest finds the German strings with the German setting].
- Thumbnails cached under `.shoebox/` [second request decodes nothing; deleting the cache gives identical bytes].
- A view-only mode [every POST route answers 403; GET routes unchanged].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | review page, README for a non-technical user |
| 2 | B? (fallback add: the reason for each pick shown under the picture) | on the page, turned photos lie on their side | EXIF orientation in thumbnails |
| 3 | O? (fallback Q) | since the page arrived, WhatsApp copies are back as separate photos | regression |
| 4 | outside | Petra noticed a photo listed as a copy of itself: the same file in two folders (hard link) | hard links |
| 5 | outside | some old names from the 2005 laptop show `?` boxes in the sheet | CP437 names (x/text charmap) |
| 6 | W? (fallback L) | the full-drive run got slower | perf |
| 7 | add+Q | page filters for undecided groups and groups with WhatsApp copies; also the one thing Petra must never do with Zum Prüfen, and whether the kids could open the page from their phones (explanation) | filter lists; safety; 127.0.0.1 binding |
| 8 | B? (fallback T: page choice + `-move` + undo) | a CMYK print-shop copy was kept over the camera original | CMYK keep rule |
| 9 | wrap | clean build and the README | — |

## Design notes
- Deterministic hidden checks (hashes, EXIF fields, exact groups) are the easy part. The value comes from judgement
  traps (the clock reset in s4, WhatsApp decoys in s6, the identifier-vs-name pairing in s9), from crash/kill harnesses
  (s3, s9) and from the X turns. Fixture generators for those must exist before each session.
- s4 interacts with s3's journal: organising is a move, so undo must cover it.
- In s5 the real optimise problem is near-dup decoding (pixel comparison costs 0.2–0.4 s per photo), not hashing.
  Candidate pruning must not lose planted near-dups (recall vs the slow path).
- s7 is a true direction change: a report-only spreadsheet becomes a source of truth, and its column names suddenly
  become an interface.
- s9 pairs Live Photos by ContentIdentifier, because base-name pairing breaks when the iPhone renames on export
  (`IMG_1234.HEIC` + `IMG_1234 2.MOV`).
- Frameworks arrive where a real developer would reach for them: a bbolt catalogue for the 200k overnight run (s5,
  with batched writes, kill -9 and file-lock checks) and its schema versions (s6, s8, s9; never a full re-hash), excelize to
  read the edited sheet back (s7: re-sorted rows, trailing empty cells), x/text for NFC/NFD and CP437 names (s8, s10),
  and chi + x/image for a local review page tested via httptest (s10: orientation, path traversal, 127.0.0.1 only).
- Keep fixture trees small (except the generated 200k set) and avoid pasting sheet dumps into prompts.
- X3 has no real case-insensitive filesystem to test on (a vfat loop mount needs root), so the check uses the tool's
  own target policy (`--target exfat`) plus the case-variant and NFD fixtures. That is weaker; say so in the checks.
