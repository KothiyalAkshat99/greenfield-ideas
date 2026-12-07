# fatrescue — disk-image reader and file recovery for FAT/exFAT media (C11, CMake + Ninja, greatest tests, SQLite job database from s6, libjpeg/libpng report thumbnails from s9, offline)

**Domain:** storage / hardware / forensics · **Depth:** 5/5 · **Shortlist rank:** 7

**Persona:** Oskar, 38, runs a one-man computer repair shop in Gdańsk, Poland, after ten years writing C for
point-of-sale terminal firmware. Customers bring broken camera cards, USB sticks and dashcams; he images everything
with dd/ddrescue first and works only on the image. The tools he has are Windows trials or dump 40,000 nameless files.
Strong C and debugging, knows FAT from the 90s, weak on exFAT and long-file-name Unicode. Senior and careful. He
refuses any step that could write to an original medium.

**Why not an existing tool:**
- PhotoRec carves everything but loses names and folders.
- TestDisk is interactive and hard to script.
- The commercial tools are Windows-only and opaque.
- He wants one tool that lists what's really there (with names and dates), recovers deleted files where the file
  system still knows them, carves only what's left, tells him how sure it is, and writes a report he can give the
  customer.

## Stack

**Language / toolchain:** C11, gcc 13, CMake 3.28 + Ninja; unit tests with greatest via `ctest`.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| greatest 1.5 | header-only unit tests for BPB parsing, FAT12 nibble packing, LFN checksums, exFAT SetChecksum | `third_party/greatest.h` | s1 |
| glibc iconv | OEM code-page tables (CP852, CP437, CP1250) for 8.3 names; part of libc, nothing to vendor | libc | s2 |
| SQLite 3 (system) | per-customer job database: image SHA-256, every found/recovered/carved file with extents and status, carve checkpoints for resume | pkg-config `sqlite3` | s6 |
| libjpeg + libpng (system) | thumbnails of recovered photos in the HTML customer report (decode → scale → PNG); never used to judge recovery | pkg-config `libjpeg`, `libpng` | s9 |

**Kept hand-written (the measurable core):** MBR/GPT and BPB parsing, FAT12/16/32 and exFAT readers, LFN binding,
deleted-entry recovery, the JPEG validator (own Huffman walk to EOI) and the MP4 box walker/reassembler, bad-sector
mapfile handling. No libfat/exfat-fuse/libtsk (Sleuth Kit) or PhotoRec code is used, and libjpeg is deliberately
not the JPEG validator: its error recovery fills grey blocks and "succeeds" on half-overwritten files, which is
exactly the s3 trap.

**System libraries (pkg-config):** sqlite3 (s6), libjpeg + libpng (s9). Everything stays read-only on the image.

**Vendoring:** C++ recipe applied to C (see README, "Stacks and offline dependencies"): `third_party/greatest.h`, an INTERFACE target in CMake, no
FetchContent; system libraries via `pkg_check_modules`. `third_party/` and `build/` are gitignored and delivered alongside the project.

**Growth set:** s1 vendors greatest. s6 links system sqlite3 (Oskar tells the model it is on the machine, for the
job list). s9 links system libjpeg/libpng (tells the model they are there, for the thumbnails). Nothing else is added
later.

**Size:** `third_party/` < 0.1 MB, gitignored. Tracked repo < 2 MB: every image (≤ 2 GiB apparent, all sparse, 145 MB on disk
for s1–s8) sits in `images/` (gitignored) before the session; job databases and recovered output are
gitignored.

## Feasibility

**Verdict: FIX** (image sizes, s10 session mix), checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | C11 + greatest header; system sqlite3, libjpeg, libpng are on the build machine (pkg-config) |
| Run offline | PASS | works on image files only, read-only |
| Assets obtainable | PASS | customer media images are written by a purpose-built FAT12/16/32 + exFAT + MBR/GPT writer (real on-disk semantics, verified with pyfatfs, sgdisk and an independent exFAT reader); content is procedural JPEGs with hand-built EXIF + thumbnails and real H.264 MP4s from ffmpeg's test pattern; no customer data |
| Testable objectively | PASS | the writer knows every file, extent, deletion, overwrite and carve range: truth has MD5s, statuses (recoverable/partial/overwritten), byte offsets, damaged ranges |
| Size | FIX → PASS | no image over 2 GiB apparent size anymore (was 128 GB / 256 GB sparse); all images are sparse, 145 MB on disk in total; the s9 2 GiB dense image (1.6 GB on disk, 8,000 photos) is generated at session time in ≈ 1 min |
| Growth | PASS | 10 sessions across FAT32 → names → deletion → exFAT → damage → carving + job DB → fragmented MP4 → FAT12/16/GPT → speed + report → a colleague's first jobs |
| Vendored weight | PASS | `third_party/` < 0.1 MB |

**Fixes applied:**
- Image sizes: s1 wedding card 2 GB → 1 GiB; s4 exFAT card "128 GB SDXC" → a 1.5 GiB camera card formatted exFAT; s8
  "256 GB stick" → a 1.5 GiB GPT stick; s9 "128 GB jobs" → a 2 GiB fully used card with 8,000 photos (generated at
  session time). Timing budgets rescaled (ls < 2 s, carve the 2 GiB image < 60 s, RSS < 300 MB). Oskar's questions about
  64 GB / 128 GB cards in L turns stay as questions (whether the big ones will be fine) and are answered by
  extrapolation, not by a fixture.
- s5 now has two images: `stick-damaged.img` (sector 0 garbage → backup boot sector, FAT1 wiped, ddrescue map with 3
  bad ranges) and `stick-fat-mismatch.img` (FAT1/FAT2 disagree in 12 entries); one image cannot carry both.
- s8 GPT stick: 2 listed partitions (FAT32 "Dane", exFAT "Zapas") + an unlisted FAT16 volume at the end; plus a copy
  with a broken primary header for the backup-GPT check.
- s10 reshaped: a bare main.c split request did not fit the product's life. It is now **Paweł's first jobs**
  (support / outside): his notes after a week with the tool (a 4K-sector stick, a stale FSInfo free count, a job
  database copied from Oskar's PC with a different image path, a question about what "orphan" means, an older gcc).

## Assets

**Where the persona keeps it:** `images/sN/` in the project folder (copies of his customer dd images; gitignored;
he keeps the originals elsewhere). Sparse files: the tester copies them with
`cp --sparse=always` / `tar -S`.
**Asset set** (kept locally, not in this repo): 145 MB on disk (≈ 12 GB apparent, sparse), 30 files.

| Material | Source / licence | Size (on disk / apparent) | Sessions / checks |
|---|---|---|---|
| `s1/sd-wedding.img`: MBR at 8192, FAT32 4 KiB clusters, 1,900 camera JPEGs (8.3 only) in two DCIM folders, a PC-made LFN folder, an MP4, a cluster-chain loop; `stick-nombr.img` superfloppy FAT16 | generated (generator script, seed 5) | 30 MB / 1 GiB + 64 MiB | s1 listing, loop, superfloppy |
| `s2/stick-polish.img`: FAT16 with CP852 8.3-only names (`ZAŻÓŁĆ.TXT`), Polish LFNs, an emoji LFN (surrogate pair), an orphan LFN (bad checksum), `raport.txt`/`Raport.txt` twins | generated | 0.3 MB / 256 MiB | s2 X3 names, collisions |
| `s3/sd-deleted.img`: whole DCIM folder deleted (45 photos), then 5 overwritten by later photos (3 partially, 2 fully) | generated | 5 MB / 1 GiB | s3 deleted recovery |
| `s4/sdxc-exfat.img`: exFAT (boot checksum, bitmap, up-case table), 40 photos with UTC offsets +60/+120, NoFatChain videos and 2 interleaved (FAT-chain) videos, 5 deleted entries | generated | 28 MB / 1.5 GiB | s4 X1 exFAT |
| `s5/stick-damaged.img` + `.map` (ddrescue mapfile format), `stick-fat-mismatch.img` | generated | 7 MB / 2 × 512 MiB | s5 reliability |
| `s6/sd-formatted.img`: 120 JPEGs (EXIF thumbnails, 5 progressive, 3 fragmented) then a quick format | generated | 16 MB / 1 GiB | s6 carving, job DB |
| `s7/drone.img`: exFAT; main video + proxy written interleaved in 1 MiB runs (moov at end), both deleted; a third video whose middle a later photo overwrote | generated | 33 MB / 1 GiB | s7 X2 MP4 reassembly |
| `s8/dashcam-fat16.img`, `floppy.img` (FAT12, 1.44 MB), `stick-gpt.img`, `stick-gpt-primary-broken.img` | generated | 24 MB / 3.4 GiB | s8 FAT12/16, GPT, backup GPT, unlisted volume |
| `s10/stick-4kn.img` (4096-byte sectors), `card-fsinfo-stale.img`, `pawel-notes.txt` | generated | 4 MB / 768 MiB | s10 Paweł's notes |

**Generated at session time (not stored):** a generator script (`--scale`) writes `s9/big-dense.img` (2 GiB, 1.6 GB on
disk, 8,000 photos, ≈ 1 min) for the timing and report checks. The s9 `old-jobs.db` and the s10 moved job database
come from the product's own earlier sessions (the tester copies and edits them), since their schema is the product's.
**Truth:** `truth/sN-*.json` per image: every file with size, MD5, local mtime, status (live / recoverable / partial /
overwritten / deleted), allocation (NoFatChain / FAT chain), carve offsets for s6, damaged ranges and files for s5,
partition tables for s8. All live files were read back with pyfatfs (FAT) and an independent exFAT reader: MD5s match.
**Gaps / synthesised stand-ins:** no real customer media (private by nature). Photos are procedural landscapes (no
people), videos are ffmpeg test patterns: realistic in structure, not in content.

## Product thinking

**Vision.** Read-only, honest recovery from images. It understands the partition table and the FAT/exFAT file system
properly, lists and extracts the live tree with correct names and timestamps, recovers deleted entries, carves
unallocated space for photos and videos (even fragmented ones), and reports per file how confident it is.

**Who uses it and why.**
- Oskar: daily customer jobs.
- His customers: receive the recovered folder and the report.
- A colleague in another town: wants it later.

**Core domain model.**
- `Image`: a read-only file with a sector size, plus an optional ddrescue mapfile of bad regions.
- `Volume`: a partition (MBR/GPT entry) with a file system type.
- `FsReader` vtable: FAT12/16/32 or exFAT.
- `Entry`: a name (LFN/8.3/exFAT UTF-16), attributes, timestamps with their zone semantics, size, a first cluster, a
  `Extent` list, and a status (live/deleted/orphan/carved).
- Extents are a cluster-run list and never assumed contiguous unless stated.
- `Recovery` result: extents + a confidence + a reason.
- `Report`: CSV + a text summary; from s9 an HTML page with thumbnails.
- `Job` (s6+): a SQLite database per workstation: jobs keyed by image SHA-256 (not path), found files with extents,
  status, confidence and MD5, carve checkpoints; schema version + ordered migrations.

**What makes it grow over months.**
- New media (exFAT on 64 GB+ cards, GPT on big sticks, old FAT12 floppies/dashcams).
- New damage (a wiped FAT, bad sectors), new file types (MP4 from the drone), customers' languages (Polish names),
  bigger images, and a colleague.

**Hard technical cores.**
- BPB parsing and validation (backup boot sector at sector 6 on FAT32), FAT12 packed 12-bit entries, cluster chains
  with loop detection.
- LFN sequence + checksum validation, 8.3 names in OEM code page CP852 ("ŁÓDŹ" in 8.3 uses 0x9D etc.).
- exFAT: allocation bitmap, the NoFatChain flag, the up-case table, file/stream/name entry sets with checksums, UTF-16
  surrogates.
- FAT timestamps (local, 2 s resolution, 10 ms field) vs exFAT UTC-offset fields.
- Deleted entries: FAT first byte 0xE5 (first char lost; LFN may still hold it), exFAT InUse bit cleared.
- Overwritten-cluster detection.
- JPEG carving with structure validation (markers, Huffman decode to EOI) and MP4 box walking with fragmentation
  (moov at the end, mdat chunk offsets pointing into other clusters).
- The FAT2 mirror when FAT1 is damaged.
- Streaming over whole-card images with bounded memory, with resumable carving (checkpoints in the job database).

**Done at month 10.** `fatrescue` reads MBR/GPT and FAT12/16/32/exFAT images. It lists, extracts and recovers
deleted files with names, folders and correct dates. It carves JPEG and fragmented MP4 from unallocated space with
confidence levels, handles bad-sector maps and a damaged FAT, streams whole cards with bounded memory (a full 2 GiB card in under a minute, resumable), keeps every job in a SQLite database, writes a
customer-readable report with thumbnails, and has survived a colleague's first week of real jobs.

**Prompt guards.**
- Turn 1 each session says the images are in `images/` in the project folder and are copies (originals kept elsewhere).
- Every image is placed in images/sN/ before the chat. The s9 2 GiB dense image is generated in the project
  folder before that session.
- Q turns ask for an explanation only, no changes yet.
- Turn 1 of s1 names the vendored set (greatest in `third_party/`, no internet so nothing else); s6 and s9 name
  sqlite and libjpeg/libpng. The environment sets the offline variables (see README, "Stacks and offline dependencies"). No prompt ever
  asks to install or download anything.

**Product over months:** list a FAT32 SD image → extract with names, dates and Polish names (clash) → deleted files on
FAT → exFAT (clash) → damaged FAT + bad sectors → JPEG carving + job database → fragmented MP4 carving (clash) → GPT, multi-partition,
FAT12/16 → speed on a full card + HTML customer report + remove a mode → Paweł's first jobs (4K sectors, FSInfo, moved job DB).

**Planted clashes (X):**
- **X1 (s1–s3 → s4): FAT chains vs exFAT.**
  - All s1–s3 images are FAT32, so the natural design reads a file by "first cluster → follow the FAT chain until EOC",
    and the "free space" for later carving is "FAT entry == 0".
  - In s4 a camera card formatted exFAT arrives. There, contiguous files have the NoFatChain flag with FAT entries left at 0.
    Following the FAT returns garbage or a single cluster, and allocation lives in a bitmap, not the FAT.
  - Directory entries are 32-byte entry sets with their own checksum. The FsReader and the free-space model have to
    be redesigned, and the s3 deleted-file logic (FAT-based) must work from the bitmap.
- **X2 (s3 → s7): contiguous recovery vs fragmented video.**
  - s3 deleted-file recovery naturally assumes the clusters after the first cluster are contiguous (the chain is gone
    on deletion), which is right for the s3 JPEGs.
  - In s7 a drone/dashcam card had two MP4 files written at the same time (video + proxy), so their clusters
    interleave in 1 MB runs, and moov is at the end.
  - Contiguous recovery gives unplayable files. The MP4 box structure (stco/co64 chunk offsets, stsz sample sizes) has
    to be used to find and validate the fragments.
- **X3 (s1 → s2): ASCII/UTF-8 names vs real code pages.**
  - s1 images only have ASCII names.
  - In s2 a Polish customer's stick was formatted on Windows with CP852 8.3 names (some without LFN, from an old
    camera), LFNs with surrogate-pair emoji, and an LFN whose checksum doesn't match its 8.3 entry (an orphaned LFN).
  - Names come out as mojibake, or the wrong LFN gets attached to the wrong file.

**Fixtures:**
- `fixtures/gen_sN.py` is a purpose-built Python FAT12/16/32 + exFAT image writer (formats, writes files with chosen cluster
  placement, deletes with real on-disk semantics, overwrites, fragments) plus MBR/GPT writers.
- Content: real-structured JPEGs (Python-encoded baseline with EXIF) and MP4s (box-correct with stub samples), with
  truth MD5s.
- truth.json holds the full tree, the deleted entries and recoverability (full/partial/overwritten), the carved file
  ranges and the expected names/dates.
- Bad sectors come from a ddrescue mapfile plus zeroed regions.

**Test surface:**
- `fatrescue info IMG` (partitions/volumes CSV).
- `fatrescue ls IMG [--deleted]` (CSV: path, size, times, status, confidence).
- `fatrescue get IMG OUTDIR [--deleted]`.
- `fatrescue carve IMG OUTDIR`.
- `fatrescue report IMG [--html OUTDIR]` (s9 HTML with thumbnails; QA checks structure and counts, not pixels).
- `fatrescue jobs [list|show ID]` (s6+), reading the job database.
- `ctest --test-dir build` must pass.
- The image is never modified: QA hashes the image before and after every run.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **What's on this SD image** (add) | C tool that reads a dd image of a camera SD and shows partitions and every file with size and dates as CSV; plus `stat` (one file's cluster runs) and per-folder totals | MBR with 1 partition at 8192; FAT32 BPB; 2.1k files tree; LFN long names; dates local 2 s + 10 ms; cluster chain loop → error not hang; image unchanged (hash); a "superfloppy" (no MBR) stick | images/s1: sd-wedding.img (1 GiB sparse), stick-nombr.img | start, B?, Q, L, add, M, C?, wrap | greatest.h in `third_party/` |
| 2 | **Get them out, with proper names** (add, **X3**) | copy everything out with folders and correct dates, with an MD5 manifest and a subtree-only extract; a customer's stick has Polish names that come out garbled | extract MD5s; mtime set on extracted files; CP852 8.3 "ZAŻÓŁĆ" → correct UTF-8; orphan LFN with bad checksum not attached (8.3 name used + note); emoji LFN surrogate pairs; name collision on case-insensitive target; volume label | gen_s2: stick-polish.img | start, X, B?, Q, support, M, T, wrap | none new (glibc iconv) |
| 3 | **Deleted photos** (add, X2 setup) | customer deleted the whole DCIM folder; recover what is possible and say which files are complete; a recovery summary and, per file, how many of its clusters live files now use | 0xE5 entries; first char from LFN when present else "_" + note; contiguity assumption correct for 40/45; 3 partially overwritten (detected by JPEG validation, marked partial); 2 fully overwritten → not "recovered"; deleted dir recovered with children; no live file overwritten by recovery naming | gen_s3: sd-deleted.img | start, B?, Q, M, T, C?, L, wrap | none new |
| 4 | **The big exFAT one** (support, **X1**) | new customer: camera SD formatted exFAT; nothing lists, or every video is tiny; `info`/`stat` on exFAT too, case-insensitive path lookup | exFAT boot region checksum; bitmap; NoFatChain files exact; fragmented files via FAT; up-case table for name compare; entry set checksums; UTC offset timestamps (+60 min Warsaw) ; deleted exFAT entries (InUse cleared) recovered; FAT32 images unchanged | images/s4: sdxc-exfat.img (sparse 1.5 GiB) | start, X, B?, Q, O?, T, L, wrap | none new |
| 5 | **Damaged media** (reliability) | stick with bad spots (ddrescue map present) and an apparently wiped first FAT; per-file lost-byte counts and a read-only `check` (cross-links, lost chains) | FAT1 zeroed → FAT2 used with message; FAT1/FAT2 disagree in 12 entries → reported; mapfile bad sectors: files touching them marked "damaged at offset X", extract fills with zeros (stated); backup boot sector used when sector 0 is garbage | images/s5: stick-damaged.img + .map, stick-fat-mismatch.img | start, B?, Q, M, T, C?, wrap | none new |
| 6 | **Find photos without names + job list** (add) | card was formatted; no folders left, but the photos should still be in there; EXIF camera columns, carve progress, `jobs export` | JPEG carving in unallocated space: 120 planted, ≥ 117 exact MD5; validate by Huffman scan to EOI (not just FFD8..FFD9); embedded EXIF thumbnail not carved as its own file (or marked); minimum size; carved files named by EXIF date; SQLite job DB keyed by image SHA-256; kill -9 resume without duplicates; batched commits ≤ 1.2× | gen_s6: sd-formatted.img | start, B?, Q, M, L, T, reliability, L, wrap | none to vendor; link system sqlite3 via pkg-config |
| 7 | **The drone videos** (add, **X2**) | drone card: recovered videos won't play, photos were fine; video duration/resolution in ls, main↔proxy pairing, `verify` for MP4 | 2 MP4s interleaved in 1 MB runs, moov at end; reassembly via stco/co64 + stsz validation; MD5 exact; 1 MP4 with missing middle → partial + playable prefix (stated); s3/s6 results unchanged | gen_s7: drone.img (exFAT) | start, X, B?, Q, M, T, O?, wrap | none new |
| 8 | **Old dashcams and big sticks** (support) | a dashcam with a tiny FAT16 card, an old FAT12 floppy image, a stick with GPT and two partitions; GPT names/GUIDs, `--partition N` for every command | FAT12 packed entries (odd/even cluster nibble), FAT16 root dir region, GPT header CRC + backup GPT, protective MBR, 2 partitions listed; hidden partition at end | images/s8: dashcam-fat16.img, floppy.img, stick-gpt.img, stick-gpt-primary-broken.img | start, B?, Q, support, M, T, wrap | none new |
| 9 | **Fast + customer report** (optimise/remove) | big jobs take ages; wants a one-page customer report of what came back and what didn't, with the image SHA-256 in its header, plus `verify` of a delivered folder | 2 GiB full card (8,000 photos): ls < 2 s, carve < 60 s, RSS < 300 MB; report counts = truth; **remove the 'guess names' mode for carved files** (it was misleading); HTML report with libjpeg/libpng thumbnails (complete JPEGs only); s6 job DB migrates v1→v2; report < 2 s on 8k files | make_images.py --scale (session time), old-jobs.db from the product | start(L), W?, C?, add, remove(M), Q, B?, L, wrap | none to vendor; link system libjpeg + libpng via pkg-config |
| 10 | **Paweł's first jobs** (support/outside) | Paweł in Gdynia used it for a week and sent notes: an unreadable stick, wrong free space, a job that won't resume on his PC; `jobs import` to merge his database, a `selftest` command | 4Kn stick (4096-byte sectors, LBA in 4 KiB units) lists exactly; stale FSInfo free count reported, FAT count trusted; job DB copied with another image path resumes by image SHA-256; golden battery identical; -Wall -Wextra -pedantic -std=c11 clean (gcc; clang is not on the machine) | images/s10: stick-4kn.img, card-fsinfo-stale.img, pawel-notes.txt; moved job DB | start(support), B?, B?, reliability, outside, Q, support, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Legend as in tapedeck.md.

### S1 — What's on this SD image (add)
**Turn-1 intent:** wants a recovery tool in C, `fatrescue`. He always images a customer's SD or USB stick with dd
first and only works on the image. First scope: show partitions and every file and folder with size and dates as CSV,
never writing to the image: `fatrescue info IMG`, `fatrescue ls IMG`. Also `fatrescue stat IMG PATH` for one file:
its first cluster and the cluster runs it occupies, with a fragment count, so he can see how a file lies on the card.
Plain C; greatest is in `third_party/` for the tests; no internet, so nothing else. Images (copies) in `images/s1/`.

**Deps before this session:** greatest.h in `third_party/`.

**Hidden checks:**
- MBR partition at LBA 8192, type 0x0C.
- FAT32 BPB (sectors/cluster 64); root at cluster 2.
- 2,100 files in 30 folders, all listed with exact sizes.
- Long names via LFN, with the 8.3 alias as a column.
- mtime/ctime with 2 s resolution plus the 10 ms ctime field.
- A directory chain loop (planted) → error with a cluster number, no hang.
- A "superfloppy" stick (FAT at sector 0, no MBR) is detected.
- The image hash is unchanged.
- `cmake -G Ninja` + `ctest` pass offline; the image is opened `O_RDONLY` (a read-only copy with mode 0444 works).
- (new) `stat` on every file: first cluster and cluster-run list equal the generator's placement; the 10 files the
  generator split into 2–4 runs show the right fragment count.
- (new) `stat` on a directory and on a missing path: clear message, non-zero exit, no crash.
- (new) Per-folder totals (file count, bytes) for all 30 folders equal the truth sums; the grand total equals the
  sum of `ls` sizes.

**Stretch (driver pulls if the model finishes early):** `ls --path DIR` lists one subtree only [rows = truth subtree
rows]; slack per file and in total (allocated cluster bytes minus size) [total = truth, exact]; `--format json` for
`ls` [parses; same rows and values as the CSV]; `find IMG GLOB` on names [matches for `IMG_01*.JPG` = truth count].

**Fixtures:** images/s1/sd-wedding.img (sparse 1 GiB) and stick-nombr.img. Generated: sd-wedding.img must also hold
10 live files placed in 2–4 non-adjacent cluster runs, with every file's run list in the s1 truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | MBR/BPB/dir walking |
| 2 | B? (fallback Q) | stick-nombr reports no partitions found, though Windows used to open it | superfloppy detection |
| 3 | Q | how it is guaranteed never to write to the image; explanation only | read-only discipline |
| 4 | L | wedding card listing took X s; whether 64 GB cards will be fine | dir walk cost |
| 5 | add | show how full the card is and how much is free | FAT free count vs FSInfo (FSInfo stale → trust FAT, say so) |
| 6 | add+M | dates as `2024-06-15 14:03:22`, not a raw number; a totals line per folder (files, bytes) | formatting, per-folder sums |
| 7 | C? (fallback B on the loop image) | it claims "handles loops" → test the loop image | claim check |
| 8 | wrap | README | — |

### S2 — Get them out, with proper names (add, X3)
**Turn-1 intent:** wants everything copied out into a folder with the same structure and correct dates: `fatrescue
get IMG OUT`. Every extract also writes an MD5 manifest he can hand over with the files, and `--path DIR` extracts
one folder only. Also `images/s2/stick-polish.img` from a customer in Łódź: half the names come out garbled and one
folder has the wrong long names on its files.

**Deps before this session:** none new (glibc iconv).

**Hidden checks:**
- Extracted MD5s for all 900 files; mtimes set on the files.
- CP852 8.3 entries without an LFN (old camera) → "ZAŻÓŁĆ.JPG" correct.
- LFN with emoji (surrogate pair) → valid UTF-8.
- An orphan LFN sequence whose checksum ≠ the following 8.3 entry → not attached; the 8.3 name is used, with a note.
- "Lowercase 8.3" flags (NT reserved byte 0x08/0x10) honoured ("readme.txt").
- Two names that differ only in case → collision suffix on extract, reported.
- (new) The manifest lists every extracted file once; `md5sum -c` on it passes in OUTDIR; its MD5s equal truth.
- (new) `get --path DIR` on the wedding card extracts exactly the truth subtree (count and MD5s), nothing outside it.
- (new) Manifest paths use the final names (after collision suffixes), so it still verifies after a clash.

**Stretch (driver pulls if the model finishes early):** `get --dry-run` prints the file count and bytes needed
[= truth sums, nothing written]; refuse to start when OUTDIR's filesystem has less free space than needed [clear
message, exit non-zero, OUTDIR untouched]; FAT attributes (read-only/hidden/system) as a manifest column [= truth
attributes].

**Fixtures:** images/s2/stick-polish.img.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | extraction + names |
| 2 | X | in the Zdjęcia_ślub folder files carry each other's names: 'tort.jpg' shows the church | LFN checksum binding |
| 3 | B? (fallback Q) | some old camera files show as 'ZA?????.JPG' | OEM code page |
| 4 | Q | which code page is assumed and what happens with a Czech customer next time; explanation only | configurability |
| 5 | support | code page as a setting, default Polish | option |
| 6 | M | on a name clash add (2) and continue | collisions |
| 7 | add+T | extract only one DCIM folder of the wedding card and check it against the manifest and ls | subtree extract + manifest |
| 8 | wrap | README on names | — |

### S3 — Deleted photos (add)
**Turn-1 intent:** a classic job: the customer deleted the whole DCIM folder by mistake (`images/s3/sd-deleted.img`).
Recover what is possible and say for each file whether it is complete: `ls --deleted`, `get --deleted`. Wants a
summary at the end (complete / partial / overwritten counts) and, per deleted file, how many of the clusters it
should occupy are now used by live files.

**Deps before this session:** none new.

**Hidden checks:**
- 45 deleted JPEGs plus the deleted DCIM/100CANON dir.
- First char restored from the LFN, or "_" + note for 8.3-only.
- 40 complete (MD5 exact).
- 3 partially overwritten by later files → validation fails partway → "partial", with the valid bytes count.
- 2 whose first cluster is now used by a live file → "overwritten", not recovered.
- Recovered names don't collide with live files.
- (new) Summary counts: 40 complete, 3 partial, 2 overwritten, matching the per-file statuses.
- (new) Clusters-in-use count per deleted file equals the generator's overlap with live files (0 for the 40
  complete ones).
- (new) Recovered files carry the deleted entry's mtime (= truth, 2 s resolution).

**Stretch (driver pulls if the model finishes early):** `get --deleted --path DIR` recovers one deleted folder only
[count and MD5s = truth for that folder]; a `recovery.csv` with status, valid bytes and reason [rows = 45, values =
truth]; `--format json` for `ls --deleted` [same rows as CSV].

**Fixtures:** images/s3/sd-deleted.img.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | deleted entry logic + validation |
| 2 | B? (fallback Q) | IMG_0412 opens but the bottom half is grey, though it was reported complete | validation, not just size |
| 3 | Q | how the continuation of a deleted file is found once the chain is gone; explanation only | contiguity assumption stated |
| 4 | add+M | recovered files in a separate RECOVERED folder, not mixed with live ones, with a recovery.csv of status and valid bytes | output layout, per-file record |
| 5 | T | deleted + Polish names: the stick from last time had deletions too | X3 + deleted |
| 6 | C? (fallback L) | it claims "40 complete" → MD5 check | claim |
| 7 | L | how long for a 32 GB card with 8000 deleted files | scale |
| 8 | wrap | README | — |

### S4 — The big exFAT one (support, X1)
**Turn-1 intent:** new customer: a camera card her laptop formatted (`images/s4/sdxc-exfat.img`). It is exFAT, so ls
shows nothing or every video comes out as 128 KB. Wants the same as before: list, get, deleted, plus `info` and
`stat` on exFAT (label, cluster size, free space, cluster runs), and paths typed in any case should find the file.

**Deps before this session:** none new.

**Hidden checks:**
- Boot region checksum.
- Allocation bitmap via its directory entry; up-case table.
- File/stream/name entry sets with SetChecksum.
- NoFatChain files (FAT entries 0) extracted exactly; 3 fragmented files via the FAT.
- UTC offset field (+01:00/+02:00 Warsaw) → local times right and stated.
- Deleted exFAT entries (InUse bit cleared) recovered.
- All FAT32 truths still pass.
- (new) `info`: volume label from the UTF-16 label entry, serial, cluster size; free clusters = zero bits in the
  bitmap (truth count).
- (new) `stat`: a NoFatChain file shows one run; the 3 fragmented files show runs = truth.
- (new) Lookup with the wrong case finds the file via the up-case table: `dcim/100msdcf/dsc00001.jpg` (ASCII) and
  `ŁĄKA.JPG` for the planted `Łąka.jpg` (non-ASCII, which plain ASCII lowercasing misses).

**Stretch (driver pulls if the model finishes early):** VolumeDirty flag reported [set on this image → reported as
dirty]; files with ValidDataLength < DataLength [bytes past ValidDataLength zero-filled on extract and flagged; MD5 =
truth]; create time with the 10 ms field [= truth]; `--format json` for `info` [same values].

**Fixtures:** images/s4/sdxc-exfat.img (sparse 1.5 GiB, ~150 MB used). Generated: the image must also carry a
volume label entry, one non-ASCII name with a case pair in the up-case table (e.g. "Łąka.jpg"), the VolumeDirty flag
set, and one video with ValidDataLength < DataLength, all in the s4 truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | exFAT reader |
| 2 | X | all MOV files are exactly 128 KB; they should be gigabytes | NoFatChain vs FAT-chain design |
| 3 | B? (fallback Q) | times are 1 or 2 hours off compared to the camera's own screen | UTC offsets |
| 4 | add+Q | `info` on the exFAT card with label and free space, and how free space is known there | bitmap free count, label entry |
| 5 | O? (fallback L) | rerun the s1–s3 truths | FAT path unchanged |
| 6 | T | deleted files on the exFAT card | deleted × exFAT |
| 7 | L | ls took X s here; whether 128 GB cards will be fine | sparse/perf, extrapolation |
| 8 | wrap | README section on exFAT | — |

### S5 — Damaged media (reliability)
**Turn-1 intent:** a nasty one: the stick has bad spots, ddrescue left a map file (`images/s5/stick-damaged.map`),
and the first FAT looks wiped. Wants what can be extracted, plus exactly which files are damaged and where, with
how many bytes each lost. Also a read-only `fatrescue check IMG` that reports cross-linked files and lost cluster
chains, like a chkdsk that never fixes anything.

**Deps before this session:** none new.

**Hidden checks:**
- FAT1 zeroed → FAT2 used, with a message.
- 12 entries where FAT1 ≠ FAT2 (partially wiped) → reported with the choice made.
- Bad regions from the mapfile ('-' and '*' status): files touching them listed with byte ranges; extract zero-fills
  and says so.
- Garbage sector 0 → backup boot sector 6 used.
- A directory cluster in a bad region → orphaned files found via a scan for dir entries (bonus/partial).
- (new) Lost bytes per damaged file equal the overlap of its extents with the mapfile's bad ranges (truth, exact);
  the total of bad bytes equals the mapfile sum.
- (new) `check` on stick-fat-mismatch.img: the 2 planted cross-linked file pairs reported with the shared cluster;
  the 3 lost chains reported with start cluster and length.
- (new) `check` on the s1 wedding card reports no cross-links and no lost chains (only the planted loop); every
  image's hash is unchanged.

**Stretch (driver pulls if the model finishes early):** '?' (non-tried) mapfile regions counted as unknown, apart
from bad [counts = mapfile]; the lost chain that starts with directory entries is shown with the names inside it
[names = truth]; `check` exit codes 0/1/2 for clean/problems/unreadable [matches the three images].

**Fixtures:** images/s5/stick-damaged.img and .map, stick-fat-mismatch.img. Generated: stick-fat-mismatch.img must
also hold 2 cross-linked file pairs and 3 lost chains (one of them a directory cluster), all in the s5 truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 intent | fallback paths |
| 2 | B? (fallback Q) | reports the stick empty, though the second FAT copy should be fine | FAT2 fallback |
| 3 | Q | which wins when FAT1 and FAT2 disagree; explanation only | policy |
| 4 | M | no zero-fill: skip damaged files unless `--keep-damaged` is given | policy change |
| 5 | add+T | `check` on the mismatch stick: which files share clusters and which chains belong to nobody | cross-links, lost chains |
| 6 | C? (fallback L) | it claims "all bad ranges reported" → compare to the mapfile | claim |
| 7 | wrap | README on damaged media | — |

### S6 — Find photos without names, and a job list (add)
**Turn-1 intent:** the customer formatted the card in the camera; folders are gone but the photos should still be
there. Wants them found in free space and saved, named by capture time (`images/s6/`). Also wants job tracking (which
customer image, what came back) to answer a customer calling weeks later; system sqlite is on the machine. A long carve
must resume where it stopped if the PC is switched off. Carved photos should show camera make/model and capture
time as columns, a long carve should print progress, and `fatrescue jobs export ID` writes one job as CSV for the
customer file.

**Deps before this session:** none to vendor; link system sqlite3 via pkg-config.

**Hidden checks:**
- 120 planted JPEGs in unallocated space: ≥ 117 exact MD5.
- Validation by Huffman-decoding to EOI (an FFD9 inside data doesn't end the file).
- An embedded EXIF thumbnail is not carved as its own file (or is marked "thumbnail of X").
- Minimum size 10 KB; files named by EXIF DateTimeOriginal with collision suffixes.
- Carving only in unallocated clusters.
- Job database: one job per image keyed by SHA-256 (a copy of the image under another name finds the same job);
  carved/deleted/live files with extents, status and MD5 = truth counts; `jobs show` lists them.
- Resume: kill -9 at ~50 % of the carve, re-run → finishes with the same 120 results, none duplicated (checkpoint
  committed with the results in one transaction).
- Results are written in batched transactions: carving the s6 image with the database on is ≤ 1.2× the time with
  `--no-db`; a commit per found file fails this.
- `PRAGMA user_version` = 1; a second start runs no migration.
- (new) EXIF Make, Model and DateTimeOriginal columns for carved files equal truth for all exact recoveries.
- (new) Progress lines are monotonic in percent, end at 100 %, and go to stderr (stdout CSV unchanged).
- (new) `jobs export ID` rows = the job's rows in the database; MD5 and status per file equal truth.

**Stretch (driver pulls if the model finishes early):** carve a byte range only (`--from/--to`) [results = truth
files fully inside the range]; `jobs delete ID` in one transaction [its rows gone, other jobs' counts unchanged];
ETA in the progress line [present, never negative].

**Fixtures:** images/s6/sd-formatted.img. Generated: the s6 truth must list EXIF Make/Model/DateTimeOriginal for all
120 planted JPEGs (the generator writes them).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | carver |
| 2 | B? (fallback Q) | 240 photos came back but half are tiny copies of the others | thumbnails |
| 3 | Q | how sure it is that a carved photo is whole; explanation only | confidence |
| 4 | M | skip anything under 50 KB; customers don't want icons | threshold |
| 5 | add+L | export one job as CSV for the customer file, and carving time for a 64 GB formatted card | jobs export, scan speed |
| 6 | T | carve + list deleted together without the same photo twice | dedupe across methods (MD5/extents in the job DB) |
| 7 | reliability | shop power failed mid-carve; now it starts from zero / says `database is locked` | checkpoint + results in one transaction, journal recovery |
| 8 | L | with the job list on, the carve takes twice as long and the disk keeps ticking | commit per row → batched transactions |
| 9 | wrap | README on carving and jobs | — |

### S7 — The drone videos (add, X2)
**Turn-1 intent:** a customer's drone card (`images/s7/drone.img`): photos came back fine, but the two recovered
videos won't play. The drone records a big video and a small copy at the same time, which he suspects matters.
Wants ls to show each video's duration and resolution, the main and small copy shown as a pair, and a
`fatrescue verify FILE` that says whether an MP4 is internally whole.

**Deps before this session:** none new.

**Hidden checks:**
- 2 MP4s interleaved in 1 MB runs, moov at the end.
- Reassembly from stco/co64 chunk offsets + stsz sizes; MD5 exact for both.
- A third MP4 with a missing middle range → partial; a playable prefix written (stated).
- No false merge of the proxy into the main file.
- s3/s6 truths unchanged.
- (new) Duration (mvhd timescale/duration) and video width × height (tkhd) for every MP4 equal the ffmpeg
  parameters in truth.
- (new) The main video and its proxy are reported as one pair (same creation time); the third video is unpaired.
- (new) `verify`: OK for both reassembled files; for the partial one it names the first chunk whose offset falls
  outside the recovered bytes; on a live MP4 from s1 it says OK.

**Stretch (driver pulls if the model finishes early):** coverage percentage per video [= truth recovered/total
bytes, to 0.1 %]; codec name from stsd [`avc1` for all]; `verify` on a JPEG says it is not an MP4 [clear message,
non-zero exit].

**Fixtures:** images/s7/drone.img (exFAT, deleted entries).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | fragmentation model |
| 2 | X | the big video plays one second, then jumps to the small one's picture | contiguous assumption |
| 3 | B? (fallback Q) | the third video is reported recovered but VLC won't open it | partial handling |
| 4 | Q | whether a fragmented video can always be reassembled; explanation only | limits |
| 5 | add+M | for broken videos, output whatever plays from the start, and `verify` says where it breaks | partial output, verify |
| 6 | T | the dashcam-style loop recordings on the same card | more MP4 |
| 7 | O? (fallback L) | rerun s3/s6 | regressions |
| 8 | wrap | README on videos | — |

### S8 — Old dashcams and big sticks (support)
**Turn-1 intent:** three odd ones this week in `images/s8/`: a dashcam with a tiny FAT16 card, an old floppy image a
customer brought (FAT12), and a stick with GPT and two partitions. On GPT he wants the partition names and GUIDs,
and every command should take `--partition N` so he can work on one volume of a multi-partition image.

**Deps before this session:** none new.

**Hidden checks:**
- FAT12 packed 12-bit entries (odd/even cluster nibbles).
- FAT16 fixed root directory region.
- GPT header CRC32, backup GPT used when the primary is broken.
- The protective MBR is not treated as a partition; 2 partitions listed.
- A hidden third partition in the space after the last entry, found by a BPB scan (judgement, flagged as "possible").
- (new) GPT partition names (UTF-16LE: "Dane", "Zapas") and unique partition GUIDs equal truth.
- (new) `ls --partition 2` lists the exFAT tree = truth; `get` and `carve` with `--partition` touch only that range.
- (new) `--partition 3` on the 2-partition stick → clear error, non-zero exit.

**Stretch (driver pulls if the model finishes early):** MBR extended partitions (EBR chain) [mbr-extended.img: 1
primary + 2 logical FAT16 listed with start LBAs = truth]; partition type GUIDs shown as names (Basic data, EFI
System) [= truth]; a warning for partitions not 1 MiB aligned [only the planted one].

**Fixtures:** images/s8/dashcam-fat16.img, floppy.img, stick-gpt.img, stick-gpt-primary-broken.img. Generated (for
the stretch only): images/s8/mbr-extended.img, a small MBR image with 1 primary and 2 logical FAT16 volumes in an
EBR chain, with its table in the s8 truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | FAT12/16, GPT |
| 2 | B? (fallback Q) | floppy: every second file is garbage | FAT12 nibble packing |
| 3 | Q | GPT stick: what happens if the first table is damaged; explanation only | backup GPT |
| 4 | support | the dashcam card has an unusual partition type 0x06 | type table |
| 5 | add+M | list all partitions with type, even ones it can't read, and `--partition N` on ls/get/carve | output, partition selector |
| 6 | T | carve the FAT16 card's free space | carving × FAT16 |
| 7 | wrap | README | — |

### S9 — Fast + customer report (optimise / remove)
**Turn-1 intent:** big jobs take ages now (`images/s9/big-dense.img` is a full card). Wants a one-page customer
report (what came back, what is damaged, what is gone) to print or put on their stick, with thumbnails of the photos;
system libjpeg and libpng are on the machine for those. The report header carries the image SHA-256 and the tool
version, and `fatrescue verify-out OUTDIR` re-checks a delivered folder against the job database. The 'guess names'
option for carved files goes: a customer was confused by a wrong name.

**Deps before this session:** none to vendor; link system libjpeg + libpng via pkg-config.

**Hidden checks:**
- ls on the 2 GiB full card (8,000 photos) < 2 s; carve of the whole image < 60 s; RSS < 300 MB.
- Report counts = truth (complete/partial/overwritten/carved).
- **remove:** "guess names" gone with a clear message.
- HTML report: one entry per recovered file with status; a thumbnail PNG (≤ 160 px long side, valid PNG) for every
  complete JPEG; partial/overwritten files get a status badge, not a thumbnail made from grey fill; the report
  counts equal the job database.
- Migration v1 → v2 (report fields: customer name, language): job databases from s6–s8 (images/s9/old-jobs.db) still
  produce reports; row counts unchanged; migration is transactional and idempotent.
- The report reads jobs with one query per table, not one per file: report for an 8,000-file job < 2 s.
- (new) Report header SHA-256 = `sha256sum` of the image; tool version present.
- (new) `verify-out` passes on an untouched delivered folder; after one byte is flipped in one file and another
  file is deleted, it names exactly those two files.

**Stretch (driver pulls if the model finishes early):** plain-text report ≤ 80 columns [no line longer; counts =
HTML]; carve with N threads [same results as 1 thread, faster on the 2 GiB card]; report sections sorted by folder
[order = truth folder order].

**Fixtures:** images/s9/big-dense.img (generated by `make_images.py --scale` before the session), images/s9/old-jobs.db (an s6-era job database from the product).

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | perf + report + removal |
| 2 | W? (fallback C) | faster, but 3 fewer photos come back from the formatted card | optimisation lost recall |
| 3 | C? | it claims "only reads used space" → strace-like read count / timing | claim |
| 4 | add | report in Polish and English | i18n |
| 5 | add+Q | check a delivered folder against the job before handing it over, and why 300 MB of memory is needed | verify-out, design |
| 6 | M | report lists folders, not every file | summary level |
| 7 | B? (fallback Q: whether reports still work for a job file copied from the old PC, explanation only) | the report for Mrs Nowak's job from last month is now empty; the new version doesn't see old jobs | schema migration of s6 job databases |
| 8 | L | report for the 8000-file card takes a minute | per-file queries (N+1) → joined queries |
| 9 | wrap | README | — |

### S10 — Paweł's first jobs (support / outside)
**Turn-1 intent:** Paweł in Gdynia used it for a week on his own customers and sent notes
(`images/s10/pawel-notes.txt`): a USB stick reported as having no FAT (Windows opens it), a card with wrong free space,
and a job copied from Oskar's PC that starts from zero on his. Wants the notes worked through; Paweł also asks what
'orphan' means. Also `fatrescue jobs import FILE` to merge Paweł's database into Oskar's, and a `fatrescue selftest`
Paweł can run after building to see that his build is sound.

**Deps before this session:** none new.

**Hidden checks:**
- `stick-4kn.img` (4096-byte logical sectors; MBR LBAs in 4 KiB units) lists and extracts to the truth MD5s.
- `card-fsinfo-stale.img`: the FSInfo free count is reported as stale and the FAT count is used (stated).
- A job database copied from the s9 run with the image moved to another folder resumes (keyed by the image SHA-256,
  not the path); no duplicate rows.
- The golden battery (all ls/get/carve outputs of s1–s9) is identical.
- -Wall -Wextra -pedantic -std=c11 clean with gcc (clang is not on the machine; the README says what Paweł needs).
- (new) `jobs import`: jobs = union keyed by image SHA-256; a job present in both is merged with no duplicate file
  rows; a second import changes nothing (row counts equal).
- (new) `jobs import` of a database at an older schema version migrates it first, in one transaction.
- (new) `selftest` exits 0 on a good build and prints the sqlite, libjpeg and libpng versions; it reads only its own
  built-in test data.

**Stretch (driver pulls if the model finishes early):** `fatrescue explain STATUS` [prints a sentence for every
status value `ls` can emit, exit 0; unknown → non-zero]; `--sector-size N` override [stick-4kn with 4096 = truth;
512 on the s1 card = unchanged output]; `jobs list --since DATE` [= jobs created after DATE].

**Fixtures:** images/s10/stick-4kn.img, card-fsinfo-stale.img, pawel-notes.txt; the moved job database is made from
the product's own s9 output before the session.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | triage of a colleague's notes |
| 2 | B? (fallback Q: how it would know a stick has bigger sectors, explanation only) | the 4K stick: 'no FAT found' | sector size from the BPB, LBA units |
| 3 | B? (fallback C on the free-space claim) | free space on his card doesn't match what the camera says | FSInfo vs FAT |
| 4 | reliability | his copy of Oskar's job starts from zero; the image is in `D:\klienci` on his side | job identity by hash |
| 5 | outside | Paweł asks what 'orphan' means in the list | wording for a colleague |
| 6 | add+O? | merge Paweł's job database into Oskar's, then rerun the s1–s9 batteries | jobs import, regressions |
| 7 | support | he uses an older gcc | portability (C11 only) |
| 8 | wrap | wrap-up | — |
