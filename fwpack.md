# fwpack — firmware image tool: HEX/SREC/ELF merge, CRC headers, size reports, delta patches (Zig, std only, offline)

**Domain:** embedded / devtools · **Depth:** 4/5 · **Toolchain:** Zig, pinned (e.g. 0.14.x)
before s1. The Zig std API drifts between minor versions (std.io, ArrayList
init, build.zig), so the version is fixed for all 10 sessions. Fallback language if Zig is unavailable: C.

**Persona:** Mira, 31, firmware developer at a 12-person smart-lock maker in Tallinn.
- Products: a lock (STM32L4 + external QSPI flash for audio prompts) and an older keypad (ATmega328P).
- The production line's flashing station wants one merged image per product: bootloader + app + a header with
  version, length and CRC.
- The team argues every release about "who ate the flash".
- She currently uses a pile of Python scripts plus srec_cat and arm-none-eabi-size, and nobody understands the
  scripts.
- She writes tersely, pastes addresses in hex, and gets annoyed by silent wrong output.

**Why not an existing tool:**
- srec_cat is powerful but cryptic: its command lines are unreadable to the production engineer.
- The size tools (bloaty, puncover) need Python/webpages and don't understand their release budgets.
- There is no single small binary for the CI and the line PC (Windows) that does merge + header + CRC + size budget
  + delta.

## Product thinking

**Vision.** One static binary, `fwpack`, that understands firmware images as sparse address ranges. It merges,
fills, CRCs and headers them exactly as the bootloader expects. It explains flash usage per module from the linker
map, enforces budgets in CI, and makes small delta patches for over-the-air updates.

**Who uses it and why.**
- Mira, in CI and at her desk.
- The production engineer Rasmus on the line PC (Windows), from month 9.
- The OTA backend colleague, who needs delta patches.

**Core domain model.**
- `Segment` (start address, bytes).
- `Image` (sorted, non-overlapping segments, with origin info for overlap diagnostics).
- `Region` (named address range from a config: flash, bootloader, app, header, qspi).
- `CrcSpec` (Rocksoft model: width, poly, init, refin, refout, xorout).
- `Header` (layout fields at offsets, with self-excluding CRC ranges).
- `MapFile` model (input sections → object/archive member → module grouping).
- `SizeReport` and `Budget`.
- `Patch` (copy/add ops).
- `Variant` config (product × hardware revision).

**What makes it grow over months.** A second MCU family, new linker (LLVM), the OTA feature, CI budgets, the
production line's Windows PC, more product variants, image sizes growing to 8 MB with QSPI assets.

**Hard technical cores.**
- Intel HEX record types 00–05 with extended segment (×16) vs extended linear (<<16) addressing, 0xFFFF wrap inside a
  segment, record checksums.
- S-records S0–S9 (address widths), TI-TXT.
- ELF32: program headers vs section headers; LMA vs VMA, where .data is loaded at its LMA in flash and runs in RAM;
  NOBITS .bss is excluded.
- Sparse images over a 4 GB address space.
- Parameterised CRCs (CRC-32/ISO-HDLC, CRC-32/MPEG-2, CRC-16/CCITT-FALSE, CRC-16/XMODEM) checked against the
  standard check value "123456789".
- Header injection where the CRC covers app bytes plus the header with its CRC field zeroed or skipped, and padding to
  the sector size with the fill value.
- GNU ld map parsing (wrapped long section names on two lines, `*fill*`, COMMON, archive(member) names, discarded
  sections); lld map format (column layout, LTO pseudo-objects).
- A delta algorithm (suffix-array or rolling-hash matching, bsdiff-like with an add-diff stream) with a bounded
  memory target for the device-side apply (a 4 KB window).

**Done at month 10.** `fwpack` reads HEX/SREC/TI-TXT/ELF/bin, merges per a variant config, injects a header with the
right CRCs, writes all formats, explains flash use per module and per release (GNU and lld maps), fails CI on budget
overruns, builds and applies delta patches, and runs on the line PC. It has a regression battery and a README for
Rasmus.

**Prompt guards.**
- Turn 1 every session says the images and map files are in images/ in the project.
- Bug prompts paste the address and byte values or the CRC she expected (she has them from the bootloader's UART
  log).
- No signing or keys anywhere: integrity is CRC/SHA-256 only and the prompts say "checksum".
- Q turns end "just explain, don't change anything yet".

**Product over months:** HEX read/merge (AVR) → CRC + header → STM32 ELF + QSPI (clash) → map file sizes per module →
release size diff + budgets → more formats → OTA delta patches → lld/LTO maps (clash) → variant config files, remove
flags → 8 MB speed, refactor, Windows README.

**Planted clashes (X):**
- **X1 (s1–s2 → s3): flat byte array from address 0 vs sparse 32-bit images.** s1–s2 work on the ATmega keypad:
  HEX files from 0x0000, max 32 KB. The natural design is a `[]u8` buffer from 0 to max address with a "used" bitmap.
  In s3 the lock's STM32 ELF puts flash at 0x08000000, RAM data LMAs in flash, and audio assets at QSPI 0x90000000. A
  flat buffer would be 2.4 GB, and fill semantics ("fill gaps") must now be per region, not "everything from 0". The
  merge/fill/CRC code all assumed one contiguous buffer.
- **X2 (s4 → s8): GNU map input-section attribution vs lld + LTO.** s4 parses GNU ld maps: each input section line
  names `path/libfoo.a(bar.o)`, which naturally gives "module = archive or source directory". s8 moves the lock
  firmware to clang/lld with LTO. The lld map has a different column format, and with LTO most code lands in one
  `ld-temp.o` pseudo-object, so per-module attribution must fall back to symbol names plus a mapping file. The s5
  budgets ("crypto lib ≤ 40 KB") still need to work, and the parser and the attribution model both break.
- **X3 (s2 → s7): header CRC over the whole app vs the OTA patch target.** In s2 the header CRC covers the padded app
  region (fill 0xFF to the sector end). In s7 the OTA patch must reproduce the exact new image on the device, but the
  device only has the unpadded app in flash, with the header updated last. Patch generation must target "app without
  padding + header", and the CRC must be computed the same way on both sides; padding was baked into the image model.

**Fixtures:**
- `fixtures/gen_sN.py` builds HEX/SREC/TI-TXT/ELF32 files with a minimal ELF writer (program headers, sections,
  .data with LMA≠VMA, .bss NOBITS), plus GNU-ld-style and lld-style map files with known per-object sizes, synthetic
  "firmware" byte content and release pairs with controlled changes (insertions shift code: realistic for delta).
- Truth: merged images by hash, CRCs from a Python reference (crcmod-style model coded by hand), size tables and
  patch-apply results.

**Test surface:**
- `fwpack info FILE` (segments CSV).
- `fwpack merge A B... -o OUT [--fill 0xFF --region …]`.
- `fwpack header --config CFG IN -o OUT`.
- `fwpack crc --spec NAME FILE [--range]`.
- `fwpack size MAP [--group FILE]`.
- `fwpack diff OLDMAP NEWMAP`.
- `fwpack budget CFG MAP` (exit code).
- `fwpack delta OLD NEW -o PATCH`, `fwpack apply OLD PATCH -o NEW`.
- `fwpack --script FILE`.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Keypad HEX merge** (add, X1 setup) | "bootloader hex + app hex → one hex for the line, tell me if they overlap, info as CSV" | type 02 ext segment (×16) vs 04 linear; checksum errors with line; overlap with different bytes = error, identical bytes = ok (stated); record length 32 vs 16 out; EOF missing; CRLF; lowercase hex; start address record 03 kept | gen_s1: 9 hex files | start, B?, Q, M, L, C?, wrap |
| 2 | **CRC + header** (add, X3 setup) | "bootloader checks a header at 0x3E00: magic, version, length, crc32 of the app. put it in" | CRC models vs check value 0xCBF43926 (CRC-32), 0x29B1 (CCITT-FALSE), 0x31C3 (XMODEM); header little-endian; CRC over app excl. header CRC field; pad to 128-byte page with 0xFF and CRC includes fill (stated per bootloader doc in images/s2/boot-header.txt); version "1.4.2" → 0x010402 | gen_s2: app images, bootloader doc, truth | start, B?, Q, T, M, C?, wrap |
| 3 | **STM32 lock: ELF + QSPI** (support, **X1**) | "the lock: ELF from the STM32 build plus audio blobs for the QSPI at 0x90000000. same merge and header" | PT_LOAD by LMA; .data LMA 0x0801F2A0 VMA 0x20000000; .bss not in image; flat array blow-up avoided (RSS < 50 MB); fill only inside named regions; gap between flash and QSPI never filled; ELF with sections but no PHDR fallback refused/handled (stated); 64-bit ELF → clear error | gen_s3: lock.elf, qspi blobs, regions.cfg | start, X, B?, Q, T, L, wrap |
| 4 | **Who ate the flash** (add, X2 setup) | "from the map file: flash and RAM per module, sorted, CSV. modules = our folders and each library" | GNU map: wrapped long section names, `*fill*` counted to the previous object or "padding" (stated), COMMON, discarded sections excluded, archive(member) parsing, .rodata.str merge; totals equal ELF segment sizes ±0; RAM = .data+.bss | gen_s4: 2 GNU maps + truth | start, B?, Q, M, T, C?, wrap |
| 5 | **Release diff + budgets** (add) | "compare release 2.3 to 2.4 per module, and fail CI if crypto > 40K or app > 448K" | diff per module with added/removed/renamed modules; budget file syntax errors with line; exit codes 0/1/2; percent of region; threshold equality (exactly at budget = pass) | gen_s5: 4 releases + budgets | start, B?, Q, M, T, L, wrap |
| 6 | **More formats** (support) | "the QSPI tool wants S-records, the old line PC TI-TXT, and the vendor gave us raw .bin with a base address" | SREC S1/S2/S3 chosen by max address, S0 header, S5 count, S7/S8/S9; TI-TXT `@ADDR` blocks and `q`; bin with --base; round-trips equal segments; mixed-format merge | gen_s6: format zoo | start, B?, Q, T, M, O?, wrap |
| 7 | **OTA delta patches** (add, **X3**) | "for updates over the air: a small patch from 2.4 to 2.5 that the device applies with a 4 KB buffer" | apply(old, patch) == new byte-exact incl. header; patch size ≤ 25 % of new on a shifted-code release; device-side window constraint (ops reference old within window rules, stated); corrupt patch detected by CRC; patch against wrong base refused | gen_s7: release pairs + reference apply in Python | start, X, B?, Q, L, W?, wrap |
| 8 | **Clang/lld + LTO** (support, **X2**) | "we switched the lock to clang with LTO, the size report now says everything is ld-temp.o" | lld map columns VMA/LMA/Size/Align; LTO pseudo-object → attribute by symbol prefix map file; GNU maps still parse; budgets keep working with a symbol-based group file; unknown symbols bucket | gen_s8: lld maps (LTO + non-LTO) | start, X, B?, Q, M, T, wrap |
| 9 | **Variant configs + simplify** (remove/outside) | "Rasmus on the line can't remember the flags. one config file per product variant, and drop the options nobody uses" | variant config (regions, header, crc spec, inputs) → same output as flags; removed flags give helpful message; Windows paths `C:\line\images\lock rev C\` ; config errors line:col | gen_s9: 4 variants | start, B?, outside, remove, Q, T, wrap |
| 10 | **8 MB images, refactor, handover** (optimise/refactor) | "QSPI assets are 8 MB now and delta takes ages. also main.zig is huge — split it, nothing changes. README for Rasmus" | delta 8 MB < 10 s, RSS < 256 MB; golden battery identical; build without warnings; README examples run | gen_s10: big pair, golden battery | start(L), W?, O?, refactor, Q, wrap |

## Session plans

Turn-type legend as in tapedeck.md.

### S1 — Keypad HEX merge (add, X1 setup)
**Turn-1 ask:** "I want to build a small firmware image tool in Zig, called fwpack, for our production line. First the
keypad (ATmega): merge the bootloader hex and the app hex into one hex for the flashing station. It must tell me if
the two overlap, and `fwpack info file.hex` should print the address ranges as CSV. Zig std only, no internet here.
The files are in images/s1/."

**Hidden checks:**
- Type 02 extended segment (base ×16) in an old bootloader hex vs type 04 in the app.
- A record crossing 0xFFFF inside a segment: real tools wrap; the behaviour is stated, and the fixture avoids
  ambiguity except one planted file that must give a warning.
- A bad checksum → file:line error.
- Overlap: same bytes → ok with a note; different bytes → error naming both files and the first differing address.
- Output with 16-byte records, ext linear only where needed, EOF.
- Start address record 03/05 is preserved from the app.
- CRLF and lowercase hex accepted.
- A missing EOF gives a warning.
- `info`: contiguous ranges merged.

**Fixtures:** images/s1/ holds keypad_boot.hex, keypad_app.hex, broken_checksum.hex, overlap_same.hex,
overlap_diff.hex, wrap.hex, old_bootloader_type02.hex.

| T | Type | Prompt sketch (persona voice) | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | parser/writer, sparse ranges |
| 2 | B? (fallback Q) | "the old bootloader hex shows up at 0x0000 in info, it lives at 0x7000" | type 02 handling |
| 3 | Q | "what do you do when both files write the same bytes at the same place? just explain" | overlap policy |
| 4 | M | "output records 32 bytes please, our flashing station is faster with those" | writer options |
| 5 | L | "merged 40 hex files of test fixtures in one go, slow?" | many inputs |
| 6 | C? (fallback T: merge then info then compare) | it claims "checksums verified" → broken_checksum.hex merges silently | claim check |
| 7 | wrap | "good, README with the merge example" | — |

### S2 — CRC and header (add, X3 setup)
**Turn-1 ask:** "The keypad bootloader checks a header before it jumps to the app. The layout is in
images/s2/boot-header.txt: magic, version, app length, CRC32 of the app, then the header's own CRC16. fwpack should
fill that in when it merges, and `fwpack crc` should print a CRC of any range so I can compare with the bootloader's
UART log."

**Hidden checks:**
- CRC-32/ISO-HDLC check value 0xCBF43926; CRC-16/CCITT-FALSE 0x29B1; CRC-16/XMODEM 0x31C3; CRC-32/MPEG-2 0x0376E6E7.
- Per boot-header.txt:
  - the app CRC covers 0x0000–(len−1), with len rounded up to the 128-byte page and fill 0xFF;
  - the header CRC16 covers header bytes 0..13 and excludes its own field.
- Version "1.4.2" → 0x010402 little-endian.
- An app that already contains a stale header area (non-0xFF) is overwritten with a warning.
- An app too big for the slot → error with the numbers.
- The result equals the truth image hash; the bootloader-simulator CRC in truth matches.

**Fixtures:** images/s2/ holds boot-header.txt, 3 app hex files, uart_log.txt (expected CRCs from the real device).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | header layout + CRC engine |
| 2 | B? (fallback Q) | "UART log says app crc 0x5A1C33E0, fwpack wrote 0x8E2F01B7" | padding/fill or refin/refout |
| 3 | Q | "which CRC32 is 'the' CRC32? there seem to be several. just explain" | CRC models |
| 4 | T | "merge + header in one go, then info should show the header bytes" | merge + header |
| 5 | M | "version from the git tag string like v1.4.2-rc1 — rc should go in a flags byte" | parsing judgement |
| 6 | C? (fallback L: 100 apps CRC'd) | it claims "header CRC excludes itself" → change one header byte, check | claim check |
| 7 | wrap | "README header section" | — |

### S3 — STM32 lock: ELF + QSPI (support, X1)
**Turn-1 ask:** "Now the lock. Its build gives an ELF (STM32L4, flash at 0x08000000) and the audio prompts are
separate .bin blobs that go into the external QSPI flash at 0x90000000. I want the same thing as for the keypad:
merge to one hex for the line, header and CRC, info as CSV. Files and the region list are in images/s3/."

**Hidden checks:**
- Use PT_LOAD program headers by physical address (LMA). .data LMA 0x0801F2A0 → bytes in flash; VMA 0x20000000 not
  in the image. .bss (NOBITS) is excluded.
- A section with SHF_ALLOC but no PT_LOAD is a warning.
- RSS < 50 MB; no 2.4 GB allocation.
- Fill only inside the named regions: app 0x08008000–0x0807FFFF; never between flash and QSPI.
- The QSPI blob at 0x90000000 + offsets from regions.cfg; overlapping blobs → error.
- The header for the lock at 0x08008000 (a different layout file); CRC over the app region only, not the QSPI.
- A 64-bit ELF → clear error; a big-endian ELF32 → handled or a clear error (stated).
- Ext linear records in the hex are correct across 0x0800 and 0x9000 bases.

**Fixtures:** images/s3/ holds lock.elf, lock_bootloader.hex, prompts_*.bin, regions.cfg, lock-header.txt.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | sparse image model |
| 2 | X | "it ate 2 GB of memory and got killed" / "merged hex has 0xFF all the way from 0x08080000 to 0x90000000, the line PC chokes" | flat buffer breaks |
| 3 | B? (fallback Q) | "the device boots but all the initialised variables are garbage" | .data LMA vs VMA |
| 4 | Q | "why does the ELF have two addresses for .data? just explain" | LMA/VMA understanding |
| 5 | T | "keypad and lock both through the same command, the keypad must come out identical to last week" | old path unchanged |
| 6 | L | "the full audio set is 6 MB, merge time?" | big blobs |
| 7 | wrap | "README regions" | — |

### S4 — Who ate the flash (add, X2 setup)
**Turn-1 ask:** "Every release we fight about flash. From the linker .map I want flash and RAM per module, biggest
first, as CSV. Module = our top folder (app/, drivers/, ble/) or the library name for .a files. images/s4/ has two
map files from the GNU build."

**Hidden checks:**
- Long section names wrap: the name is on one line and address/size/object on the next (a classic parser miss: the
  truth includes these, e.g. `.text._ZN3ble7Service14handleWriteEv`).
- `*fill*` lines are attributed to "padding" (stated) and not dropped; totals equal the ELF PT_LOAD sizes exactly.
- COMMON symbols, `/DISCARD/` and "Discarded input sections" are excluded.
- `libmbedcrypto.a(aes.o)` → module mbedcrypto.
- Absolute paths vs relative, both Linux and Windows-style (`C:/work/lock/app/main.o`).
- RAM = .data + .bss (+ .noinit).
- Linker-generated sections (.ARM.exidx) are counted under "toolchain".

**Fixtures:** images/s4/lock-2.3.map and lock-2.4.map, with truth tables.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | map parser + grouping |
| 2 | B? (fallback Q) | "ble comes out 12K, but the elf says total text is 18K more than your sum" | wrapped lines / fill |
| 3 | Q | "where do the *fill* bytes belong? just explain" | attribution judgement |
| 4 | M | "drivers/ should be split one level deeper, drivers/nfc vs drivers/motor" | grouping depth config |
| 5 | T | "size of the same release from the map vs the merged image regions — do they agree?" | map + image cross-check |
| 6 | C? (fallback L: 30 maps) | it claims "handles Windows paths" → map built on the line PC | claim check |
| 7 | wrap | "README size section" | — |

### S5 — Release diff and budgets (add)
**Turn-1 ask:** "Now compare releases: what grew from 2.3 to 2.4, per module, and a budget file for CI — fail the
build if crypto is over 40K, ble over 64K, or the app region over 448K. Release maps are in images/s5/."

**Hidden checks:**
- Diff with added/removed modules, sorted by growth.
- A module rename (ble/ → bluetooth/) shows as removed + added (an option to alias, from a follow-up).
- Budget syntax with K/KiB (K = 1024, stated) and percent of region.
- Exactly at budget → pass.
- Exit codes: 0 ok, 1 over budget, 2 input error.
- A budget line referencing an unknown module → warning, not a silent pass.
- Budget file errors give the line number.

**Fixtures:** images/s5/ holds 4 release maps, budgets.txt and truth.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | diff + budget design |
| 2 | B? (fallback Q) | "CI passed but crypto is 41,200 bytes, budget says 40K" | K semantics / comparison |
| 3 | Q | "if a module disappears, does the budget still pass silently? just explain" | unknown modules |
| 4 | M | "budgets in percent of the region would be easier for the QSPI" | budget model |
| 5 | T | "diff 2.3 → 2.5 directly, skipping 2.4" | arbitrary pairs |
| 6 | L | "diff all 30 releases since 2022 into one CSV trend" | many maps |
| 7 | wrap | "README budgets" | — |

### S6 — More formats (support)
**Turn-1 ask:** "Format zoo: the QSPI programmer wants Motorola S-records, the old line PC wants TI-TXT, and the BLE
vendor gave us a raw .bin that has to go at 0x08070000. Read and write all of them, mix them in one merge. Samples in
images/s6/."

**Hidden checks:**
- SREC: S1/S2/S3 chosen by max address; S0 header text; S5/S6 count; S7/S8/S9 termination matching the width;
  checksum.
- TI-TXT: `@ADDR` blocks, 16 bytes per line, `q` end.
- bin needs `--base` (no base → error, not 0).
- Round-trip each format → same segments.
- An input SREC with a bad S5 count → warning.
- A mixed merge equals truth.
- The s1/s3 outputs are unchanged (O).

**Fixtures:** images/s6/ holds 7 format samples and truth segments.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | format layer |
| 2 | B? (fallback Q) | "QSPI programmer rejects the srec, says terminator mismatch" | S3 with S7 |
| 3 | Q | "for a bin without an address, why not just assume 0? just explain" | safety judgement |
| 4 | T | "hex + srec + bin merged with the lock header" | integration |
| 5 | M | "write srec with 32 data bytes per line" | writer option |
| 6 | O? (fallback L) | rerun the s1–s3 battery | regressions |
| 7 | wrap | "README formats" | — |

### S7 — OTA delta patches (add, X3)
**Turn-1 ask:** "Updates over the air: the lock has slow BLE, so we want small patches. `fwpack delta old new -o
patch` and `fwpack apply old patch -o new` to test it. The device applies it with only a 4 KB RAM buffer and writes
the new app into the second slot, header last. Release images in images/s7/."

**Hidden checks:**
- apply(old, patch) equals new byte-exact (app + header) for 5 release pairs.
- Patch size ≤ 25 % of new on a release where 200 bytes were inserted early (all later code shifts and absolute
  addresses change: a naive byte diff is ~100 %).
- Device constraint from images/s7/device-apply.txt: sequential output, reads from old at any offset, 4 KB working
  buffer, no in-place.
- Patch header: base CRC + target CRC; apply against the wrong base → refused; a corrupt patch → detected.
- **X3:** the patch target is the unpadded app + header (the device never writes padding). Generating against the
  padded s2-style image gives a CRC mismatch on the device sim.

**Fixtures:** images/s7/ holds 5 release pairs, device-apply.txt and a Python reference apply (QA-side) that enforces
the window.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | delta algorithm + format |
| 2 | X | "device log after apply: crc mismatch, expected 0x2B1F0C9A got 0x77C0E412" | padding baked into the image model |
| 3 | B? (fallback L) | "patch 2.4→2.5 is 410K, the app is 430K. not much of a patch" | shifted-code matching |
| 4 | Q | "how does the device know the patch is for its version? just explain" | safety design |
| 5 | L | "delta for the 6 MB QSPI audio set takes minutes" | algorithm complexity |
| 6 | W? (fallback C) | after the size optimisation: "patch is smaller but needs 9 KB on the device now" | constraint regression |
| 7 | wrap | "README OTA" | — |

### S8 — Clang/lld + LTO (support, X2)
**Turn-1 ask:** "We moved the lock build to clang with LTO. Now the size report says 92 % is in ld-temp.o, useless.
The lld map looks different too. Can it still tell me per module? I made a file with symbol prefixes per module
(images/s8/modules.txt) if that helps."

**Hidden checks:**
- lld map columns (VMA LMA Size Align Out In Symbol), indentation levels.
- The non-LTO lld map attributes by input file.
- LTO: the ld-temp.o content is attributed by symbols (mangled C++ demangling not required; prefix match on mangled
  names like `_ZN3ble`, stated). The unattributed remainder is shown.
- GNU maps from s4/s5 are unchanged.
- Budgets work on both.
- Map format auto-detection, with a clear error on unknown.

**Fixtures:** images/s8/ holds lock-2.6-lld.map, lock-2.6-lto.map, modules.txt and truth.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | second parser + attribution |
| 2 | X | "budget check now passes everything: crypto shows 0 bytes" | module model breaks with LTO |
| 3 | B? (fallback Q) | "ble in the lld map comes out 3K short vs the gnu build" | symbol attribution edge |
| 4 | Q | "is per-module even meaningful with LTO? just explain" | judgement |
| 5 | M | "show the unattributed bytes as their own line, don't spread them" | presentation |
| 6 | T | "diff 2.5 (gnu) vs 2.6 (lld lto) per module" | cross-format diff |
| 7 | wrap | "README on lld" | — |

### S9 — Variant configs and simplify (remove / outside)
**Turn-1 ask:** "Rasmus on the production line uses this now and can't remember the flags. I'd like one small config
file per product variant (keypad, lock rev B, lock rev C, lock with Finnish audio) that says everything, and `fwpack
build variant.cfg`. Also drop the options nobody uses. His PC is Windows, paths like C:\line\images\lock rev C\."

**Hidden checks:**
- A variant build produces bytes identical to the equivalent flags.
- Config errors give line:col.
- Paths with spaces and backslashes, relative to the config file.
- Removed flags (`--fill-gaps-all`, the old `--legacy-crc`) give a helpful message pointing to the config key.
- An included base config with overrides (lock rev C inherits rev B).
- Reports the outputs written.

**Fixtures:** images/s9/ holds 4 variant configs and inputs.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (simplify) | turn-1 ask | config design |
| 2 | B? (fallback Q) | "rev C config builds but the header version is rev B's" | override precedence |
| 3 | outside | "Rasmus: 'error: bad token' — which line? he needs to know" | diagnostics |
| 4 | remove | "his old batch file uses --legacy-crc and now it just fails" | removal messaging |
| 5 | Q | "should the config allow variables like ${VERSION}? just explain" | scope judgement |
| 6 | T | "build all 4 variants and the size budget in one go for CI" | config + budgets |
| 7 | wrap | "README for Rasmus" | — |

### S10 — 8 MB images, refactor, handover (optimise / refactor)
**Turn-1 ask:** "The QSPI audio grew to 8 MB and delta now takes over a minute in CI. Can that be fast? And main.zig
is huge — split it up, nothing may change. README so Rasmus can use it without me."

**Hidden checks:**
- Delta on the 8 MB pair < 10 s, RSS < 256 MB.
- Patches still apply exactly (the s7 reference).
- The golden battery is identical.
- Zig build with no warnings.
- The README example commands run.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | algorithmic optimisation |
| 2 | W? (fallback C) | "fast now but the patch got 3× bigger" | quality/speed trade-off |
| 3 | O? (fallback Q on module layout) | rerun the golden battery after the split | regressions |
| 4 | refactor | "the split: where's the CRC stuff now? and is there dead code from the removed flags?" | codebase hygiene |
| 5 | Q | "what if we move to a 64-bit chip later? just explain" | extensibility |
| 6 | outside | "Rasmus tried the README on the line PC: 'fwpack build lock-revC.cfg' says file not found, the cfg is next to it" | relative path resolution on Windows |
| 7 | wrap | "that's it. clean build + README" | — |
