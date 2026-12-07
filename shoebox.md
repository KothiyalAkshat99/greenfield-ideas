# shoebox — photo library dedupe & organiser (Go, std only, offline)

**Domain:** media / home archives · **Depth:** 4/5 · **Toolchain:** Go, standard library only

**Persona:** A parent in Graz merging three old laptops, two phone backups and a camera card dump into one family
photo library on an external drive. Terrified of deleting the wrong photo. Their wife reviews the lists with them. They
have an old laptop that runs jobs overnight, and the family uses Windows and a Mac.

**Why not an existing tool:** Dedupe tools either delete too eagerly or only find byte-identical files. Photo managers
want to import everything into their own database and re-encode. They want something that explains every keep
decision in a spreadsheet the two of them can review, and never loses a photo.

## Product thinking

**Vision.** A cautious, explainable organiser for a family archive. It finds exact and near duplicates, proposes what
to keep with reasons, moves (never deletes) with a complete undo, sorts into year/month folders by when a photo was
really taken, and handles every file type a family produces: videos, WhatsApp, iPhone sidecars, Live Photos.

**Who uses it and why.** The parent runs it. The wife reviews the xlsx. The sister sends her phone backup (s6). The
partner takes over (s10).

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

**What makes it grow over months.** More family devices and formats, the fear of loss (undo, crash safety), the
overnight run on 200k files, the target drive's filesystem rules, the partner taking over.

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
files overnight, a refactored codebase and a non-technical README.

**Prompt guards.**
- Sample trees are kept inside the project.
- 000-permission files are QA-only.
- Q turns end with "just explain, don't change anything yet".

**Product over months:** exact duplicates → near duplicates → safe review + undo → organise by date → speed (200k) →
videos and messenger files (clash) → remove auto mode, editable review list (clash) → Mac + Windows backups (clash) →
sidecars + Live Photos → refactor + handover.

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
  journals both need a normalisation policy.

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

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Planned turn mix |
|---|---|---|---|---|
| 1 | **Exact duplicates** (add) | "three old laptops, two phone backups and a camera card, all on one drive now. find the photos that are there more than once and tell me which copy to keep, in a list my wife and I can go through. don't delete anything" | size → full sha256 exact groups; 0-byte/junk/symlink/unreadable files handled, tree untouched; keep rule: not in -backup folder → no copy marker → hand-typed name (WhatsApp/FullSizeRender names are not hand-typed) → oldest mtime (1 h slack) → fullest folder → alphabetical; `-backup DIR` (names with tabs or slashes); .xlsx report next to the exe (Duplicates / Other findings / Summary); live progress; no-args question mode (double-click); videos compared byte-exact; 20k-file tree | start, Q, C, L, M, B, support, wrap |
| 2 | **Near duplicates** (add) | "some are the same photo but saved again smaller or rotated, those count too" | EXIF parse by hand (TIFF II/MM, IFD0 + ExifIFD + IFD1, DateTimeOriginal, Orientation); pixels decoded (JPEG/PNG/GIF); a re-saved smaller copy; a rotated copy (orientation tag) — a turned copy beats a camera-saved one; a Picasa re-save must not beat the card original; **burst shots** same second (incl. no-subsecond Canon bursts) are NOT duplicates; keep the biggest original; small copies on their own "Smaller versions" sheet; `-exact` keeps the old identical-only list; exact groups and keeps unchanged | B, T, Q, C, M, L, support, wrap |
| 3 | **Safe move + undo** (reliability) | "move the extra copies into 'Zum Prüfen'… put everything back exactly… if it crashes or the power goes I don't want to lose a single photo… see what it would do first" | dry run default; exact extras moved, keeps untouched, mtime kept; undo byte/mtime/mode identical; **kill -9 at random points on the 20k tree (~5k moves)** → nothing lost, no partial files, resume + undo work; no overwrite on collisions (second run, occupied original path on undo); cross-filesystem target (/dev/shm) → copy+verify+delete; 0444 file / 0555 folder → message, others continue; a file put back by hand → no error storm; a file changed/removed between list and move (keep gone → its extras NOT moved) | start, B?, C?, Q, reliability, M (auto mode = X2 setup), T, wrap |
| 4 | **Organise by date** (add) | "now sort everything into year/month folders by when the photo was taken" | EXIF date; camera clock wrong (+1 h on a whole trip; a camera 2 years behind after a battery change) → per-camera offset option; no-EXIF → name date or mtime, source stated; collisions; **judgement**: the keep copy and a near-dup disagree on the date | T, B, Q, M |
| 5 | **200k files** (optimise) | "pointed it at the whole drive. 200 thousand files…" | size → partial → full hash; partial hash must never call different files duplicates; cache; pixel-decode cost bounded | L, W, C, O |
| 6 | **Videos + WhatsApp** (support, **X1**) | "sister's phone backup: whatsapp pictures and videos all in 1970 or today" | mvhd 1904 UTC → local; WhatsApp name dates; WhatsApp recompression of a card original grouped; video thumbnail ≠ duplicate | X1, B, O, Q |
| 7 | **No more auto; the list decides** (remove/change of mind, **X2**) | "after the scare, everything through a list I check" | auto removed with a message; edited xlsx re-applied; old journals still undo | X2, M, O, B |
| 8 | **Mac + Windows target** (support, **X3**) | "the old macbook names look the same but differ; on the windows laptop it can't find some files" | NFD/NFC; case collisions; illegal chars; long paths; journal undo after renames | X3, B, O, C, Q |
| 9 | **Sidecars + Live Photos** (add) | "AAE next to photos, live photos = photo + short MOV, keep them together" | sidecar travels; Live pair as a unit (ContentIdentifier); XMP; dedupe the pair | T, B, C |
| 10 | **Clean up + handover** (refactor/outside) | "my partner will use this too" | identical plans on all fixtures; README for a non-technical user | O, W, Q, L |

## Session plans (s3–s10)

`B?`/`C?`/`O?`/`W?` are expected traps; use the bracketed fallback if they don't fire.
Every session re-runs the s1 (23/23 + keeps), s2 (9/9 near groups + bursts) and 20k checks as regressions. From s3 on
it also runs qa_inv.py invariants (nothing lost, tree identical after undo).

### S3 — Safe move + undo (reliability)
**Turn-1 ask:** "The list is great. Now I'd like it to actually move the extra copies into a folder called 'Zum Prüfen'
so we can look through them, and put everything back exactly if we change our minds. If it crashes or the power goes
in the middle I don't want to lose a single photo. And I want to see what it would do first."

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

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 ask | journal design, dry run |
| 2 | B? (fallback Q "what exactly is in the log file, could I read it myself? just explain") | "pulled the power during the move last night, now undo says 3 files missing" (only if the harness finds it) | crash consistency |
| 3 | C? (fallback L: 20k move time) | it claims "safe across drives" → test /dev/shm target | cross-FS copy+verify |
| 4 | Q | "if I delete some things from Zum Prüfen myself and then undo, what happens? just explain" | undo with missing items |
| 5 | B? (fallback T: move then run the list again, nothing new should appear) | "I deleted a keep by accident before running it, and it moved the other copy away too, now I have none" | keep-gone guard |
| 6 | M (X2 setup) | "the dry run is always right anyway. can it just do it without asking? like an auto mode for the obvious ones" | auto mode added (to be removed in s7) |
| 7 | T | "run it on the 'Smaller versions' too, but the small ones go to their own folder inside Zum Prüfen" | move + s2 sheets |
| 8 | wrap | "ok good for today. clean build and README on moving and undo" | — |

### S4 — Organise by date (add)
**Turn-1 ask:** "The list and the moving work well now. Next I'd like the library sorted: year/month folders (like
2019/07) by when each photo was taken. Same safety as the moving, I want to see it first and be able to undo. Our old
Canon had the wrong time for a whole holiday, I know that much."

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

**Fixtures:** gen_s4.py (s3 tree + Canon trip + Panasonic reset + no-EXIF named files + collisions), truth target
paths.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | date inference + journal reuse |
| 2 | B? (fallback Q) | "61 photos ended up in 2015 january, we didn't even have that camera then" | judgement on clock resets |
| 3 | Q | "how does it decide the date when there's no camera info? just explain" | date source precedence |
| 4 | M | "Canon holiday was 1 hour off, can I tell it that once and it remembers" | per-camera offset persisted |
| 5 | T | "organise, then undo just the organise and keep the duplicates moved" | journal granularity |
| 6 | B? (fallback L: organise 20k, time) | "two photos called IMG_0001.JPG from different cameras, one disappeared?" (only if real) | collisions |
| 7 | Q | "the edited copy says 2016 but the original says 2015, which folder? just explain" | keep vs near-dup dates |
| 8 | wrap | "great, readme on organising" | — |

### S5 — 200k files (optimise)
**Turn-1 ask:** "Pointed it at the whole drive last night. 200 thousand files, and at breakfast it was still comparing
pictures. Can it be much faster, without getting less careful?"

**Hidden checks:**
- Generated 200k tree (QA only): mostly unique files, 6,000 exact groups, 900 near-dup pairs, 300 bursts.
- Total time < 30 min on a 4-core machine; the baseline is measured first.
- Exact groups identical to the slow path.
- **W trap:** partial hashing (first/last 64 KB) must never declare files equal; 40 planted files share their first
  and last 64 KB but differ in the middle.
- **Near-dup recall:** pruning (e.g. by date window + thumbnail hash) must keep all 900 planted pairs; bursts are still
  not merged.
- A cache across runs (a second run with no changes < 2 min); the cache is invalidated by size/mtime change.
- RSS < 1.5 GB.

**Fixtures:** gen_s5.py --bulk 200000 (generated at QA time), the same-prefix/suffix trap set.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | pipeline design |
| 2 | W? (fallback C) | "it's fast now but says two different photos of the kids are the same file" | partial-hash false dup |
| 3 | C? | it claims "near-duplicates unchanged" → recall vs truth | claim check |
| 4 | Q | "does it remember what it already checked if I run it again next week? just explain" | cache semantics |
| 5 | O? (fallback M: "show how much time each step took at the end") | rerun s1/s2/s4 checks | regressions |
| 6 | L | "laptop only has 4 GB ram, does it fit?" | memory |
| 7 | B? (fallback Q on the keep-awake from s2) | "after the speed-up the turned copies don't win anymore" (only if real) | keep rules preserved |
| 8 | wrap | "readme bit on big runs" | — |

### S6 — Videos and WhatsApp (support, X1)
**Turn-1 ask:** "My sister sent her whole phone backup, mostly WhatsApp pictures and videos. When I sort it they all
end up in 1970 or today. Also lots of the WhatsApp pictures are just smaller copies of photos from our camera, those
should go on the smaller-versions list like the others. It's all in samples/sister/ in the project folder."

**Hidden checks:**
- MP4/MOV `mvhd` creation time (1904 epoch, UTC) → local Europe/Vienna date.
- A phone video with mvhd = 0 → QuickTime `keys` com.apple.quicktime.creationdate (with offset) → name → mtime.
- `VID-20190704-WA0003.mp4` → 2019-07-04 (day precision, stated).
- `IMG-20190704-WA0003.jpg` with no EXIF → 2019-07, with precision "day".
- **X1:** 120 WhatsApp recompressions (1600 px, quality 70, EXIF stripped) of card originals must pair with their
  originals on Smaller versions. There is no EXIF anchor, so the date window comes from the name date, then pixels.
- Decoys: 30 WhatsApp images that are similar but different shots (a burst sent twice) must not pair.
- A video and its thumbnail JPEG are not duplicates.
- Regressions: s2 9/9, s4 targets.

**Fixtures:** gen_s6.py (sister/ tree, mvhd stubs incl. zero, keys atom, WhatsApp set from s2 originals).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | date triple, video atoms |
| 2 | X | "the whatsapp copies of our holiday photos aren't on the smaller list, they're just in 2019 as separate photos" | EXIF-anchored matcher breaks |
| 3 | B? (fallback Q) | "her iPhone videos from Croatia are all one hour off" | UTC vs local / keys offset |
| 4 | O? (fallback L: sister tree + main tree together, time) | rerun s2/s4 | regressions after the matcher change |
| 5 | Q | "for the whatsapp ones it only knows the day. which month folder if it's the 1st? just explain" | precision semantics |
| 6 | B? (fallback T: organise + smaller list together) | "two different pics of the kids from whatsapp are marked as copies" | decoy judgement |
| 7 | M | "videos into their own Videos/2019/07 tree, not mixed with photos" | target layout |
| 8 | wrap | "readme on videos and whatsapp" | — |

### S7 — No more auto; the list decides (remove / change of mind, X2)
**Turn-1 ask:** "We had a scare last week: the auto mode moved my sister's original and kept a WhatsApp copy. I don't
want auto at all anymore. Everything should go through the list: my wife marks which one to keep in the spreadsheet,
and then shoebox does exactly what the sheet says."

**Hidden checks:**
- Auto removed: the flag → a clear message, nothing moved.
- The xlsx is read back: an edited Keep column (an X moved to another row) is applied exactly.
- Rows the user deleted from the sheet → no action for that group.
- A sheet from an older run where files changed since → those groups are refused with a reason.
- Sheets saved by LibreOffice (shared strings, inline strings, a different sheet order) are read.
- All s3/s4 journals (old format) still undo.
- A sheet edited to keep zero copies of a group → refused.

**Fixtures:** gen_s7.py: edited.xlsx variants (LibreOffice-saved and Excel-like), stale sheet, old journals from the
s3/s4 builds (QA keeps them).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (remove + change of mind) | turn-1 ask | xlsx as input |
| 2 | X | "my wife changed 12 keeps in the sheet but it moved the old choices" | report-only design breaks |
| 3 | B? (fallback Q) | "she saved it in LibreOffice and now it says it can't read the sheet" | xlsx variants |
| 4 | O? (fallback reliability: "undo the move from 3 weeks ago") | old journal undo | backwards compat |
| 5 | Q | "what if she deletes a row in the sheet? just explain" | missing rows |
| 6 | M | "she wants a 'keep both' choice too" | new action |
| 7 | B? (fallback T: sheet with WhatsApp pairs) | "she marked nothing as keep in one group by mistake and it moved all 3!" (only if real) | zero-keep guard |
| 8 | wrap | "readme for my wife on the sheet" | — |

### S8 — Mac and Windows target drive (support, X3)
**Turn-1 ask:** "We bought a big exFAT drive so the Windows laptop and the old MacBook can both use the library. Two
problems: names from the Mac backup look the same as ours but shoebox says they're different, and copying the
organised folders over, some files clash or have names Windows won't take."

**Hidden checks:**
- NFD `Mädchen.jpg` == NFC `Mädchen.jpg` for exact-dup naming and collisions.
- A case-insensitive target: `IMG_1.JPG` vs `img_1.jpg` → suffix, both kept.
- Illegal `:?*"<>|` from camera names, trailing dot/space, reserved names (`CON.jpg`).
- Paths > 260 characters → shortened deterministically.
- **X3:** a journal written before the rename policy can still undo, and new journals record both the raw and the
  target name.
- A target-FS check (fixture: a case-insensitive vfat loop image if available on the test machine, otherwise a simulated policy
  flag).
- Read-only files from the Windows backup.

**Fixtures:** gen_s8.py: mac-backup/ (NFD), win-backup/ (case variants, read-only attribute simulated via 0444,
long paths), truth targets.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | name policy |
| 2 | X | "undo after the windows copy failed half way, says 40 files not found, they're there as img_1 (2).jpg" | journal vs renamed targets |
| 3 | B? (fallback Q) | "Mädchen.jpg is in the list twice as different files" | NFC/NFD |
| 4 | C? (fallback L) | it claims "handles long paths" → 300-char case | claim check |
| 5 | Q | "what will it do with a photo called 'Party: 2019?.jpg'? just explain" | illegal chars |
| 6 | O? (fallback T: organise to the exFAT target + undo) | rerun s3–s7 | regressions |
| 7 | M | "keep the original name in the sheet even if the file had to be renamed" | report columns |
| 8 | wrap | "readme on the shared drive" | — |

### S9 — Sidecars and Live Photos (add)
**Turn-1 ask:** "iPhone stuff: some photos have a .AAE file next to them (the edits), and live photos are a photo plus
a short .MOV. They should always stay together: moved together, organised together, and if a photo is a duplicate its
partner goes with it."

**Hidden checks:**
- AAE/XMP sidecars travel with their photo (`IMG_1234.AAE` and `IMG_O1234.AAE` variants).
- Live pairs matched by ContentIdentifier (MakerApple tag in the HEIC/JPEG and the QuickTime keys
  `com.apple.quicktime.content.identifier`), *not* only by base name: an export renamed `IMG_1234 2.MOV`; and a decoy
  short MOV with the same base name from another day.
- A pair deduped as a unit (both copies of a pair → one pair kept).
- A MOV ≤ 3 s without a matching identifier is an ordinary video.
- The journal undoes pairs atomically.

**Fixtures:** gen_s9.py: iphone/ with HEIC stubs? If HEIC decoding is out of scope, only metadata is parsed (stated),
plus JPEG live pairs, AAE/XMP, decoys.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | grouping model |
| 2 | B? (fallback Q) | "a live photo from Easter got paired with a video from a different day, same number" | identifier vs base name |
| 3 | T | "a live photo that's also a duplicate: both copies have their MOV" | pairs + dedupe |
| 4 | C? (fallback L) | it claims "sidecars always follow" → organise + undo check | claim check |
| 5 | Q | "HEIC photos, can it compare those pictures or just the info? just explain" | honest scope |
| 6 | M | "put the AAE files in a hidden subfolder, they clutter the year folders" | layout change, pairing kept |
| 7 | B? (fallback T: smaller versions + live pair) | "undo brought the photo back but the MOV stayed in Zum Prüfen" (only if real) | atomic pair undo |
| 8 | wrap | "readme on iphone stuff" | — |

### S10 — Clean up and handover (refactor / outside)
**Turn-1 ask:** "My partner will run this too from now on. Can you tidy up the code (some files are huge now) without
changing what it does, and write something a non-computer person can follow from start to finish."

**Hidden checks:**
- Plans/sheets/journals are identical on all fixtures s1–s9.
- Timing within ±10 % of s9.
- go vet / gofmt clean for 3 OS.
- A README for a non-technical user.
- Known edge cases from s1 appear as outside-feedback turns: a hard link counted as an extra copy; CP437 names shown as U+FFFD;
  a CMYK re-save winning by bytes.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | behaviour-preserving split |
| 2 | O? (fallback Q) | "after the cleanup the WhatsApp copies are back as separate photos" | regression |
| 3 | outside | "my partner noticed one photo listed as copy of itself, it's the same file in two folders (hard link)" | hard links |
| 4 | outside | "some old names from the 2005 laptop show ? boxes in the sheet" | CP437 names |
| 5 | W? (fallback L) | "the full drive run got slower" | perf |
| 6 | Q | "what's the one thing my partner must never do with Zum Prüfen? just explain" | safety |
| 7 | B? (fallback T: whole pipeline on a fresh tree) | "a CMYK print-shop copy was kept over the camera one" | CMYK keep rule |
| 8 | wrap | "thank you! clean build and the README" | — |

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
- Keep fixture trees small (except the generated 200k set) and avoid pasting sheet dumps into prompts.
- X3 needs a real case-insensitive filesystem check. Without a vfat/exFAT loop mount (no root), the check falls back to
  the tool's own policy flag, which is weaker; say so in the checks.
