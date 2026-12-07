# tapedeck — lightweight local music player engine + library (C++17, std only, CMake, offline)

**Domain:** media / audio · **Depth:** 5/5 · **Shortlist rank:** 1

**Persona:** Rui, 64, retired radio sound engineer in Lisbon. He has about 40k tracks on a NAS: his own CD rips as FLAC,
older MP3s from the 2000s, a few hi-res downloads later, single-file albums with CUE sheets from his radio days, and
Winamp playlists from an old Windows PC. He uses an old ThinkPad with Linux. Every player he has tried is either
bloated (a web view, a cloud account, a "smart" library that re-tags his files) or gets the details wrong: gaps
between live tracks, wrong lengths, ReplayGain ignored. He knows audio very well and doesn't care about code. He talks
about what he hears and what the screen says.

**Why not an existing tool:** He wants something small that he understands. It must be gapless and sample-exact, must
never touch his files unless he asks, must have no database server, and must be scriptable from his shell so he can
check renders against his old broadcast tools. The big players (Rhythmbox, Strawberry) are too much, and the CLI ones
(mpv, cmus) don't handle his library, CUE sheets and gain rules the way he wants.

## Product thinking

**Vision.** A small, honest player engine with a library around it. It decodes his formats bit-exactly, plays albums
without gaps, knows his tags and playlists, applies loudness the way a broadcaster would, and can render exactly what
it would play to a WAV file. So every claim it makes can be checked offline.

**Who uses it and why.** Rui listens at home every day, renders exact program segments for a community-radio friend,
and hands the tool to his nephew Tiago (on a MacBook) in month 10.

**Core domain model.**
- `Source`: a decoder for one file: FLAC, WAV, later MP3.
- `Track`: a file, or a CUE virtual track (file + sample range), with tags.
- `Library`: an index of tracks with a stable identity.
- `Playlist` / `Queue`: an ordered list of track refs.
- `Renderer`: a pipeline of decode → gain → resample → crossfade → sink. The sink is a WAV file, or a pipe to `aplay`
  when present (never required).
- `Session state`: the resume position.
- Sample positions are always integers in the source's own rate. Times are derived from them, never stored.

**What makes it grow over months.** New formats (MP3, hi-res), new sources (Winamp playlists, CUE sheets, the
nephew's Mac), loudness rules, a new 48 kHz DAC, a 40k-track scan, safe tag editing, and handing it over.

**Hard technical cores.**
- FLAC decoding: LPC up to order 32, Rice partitions with escapes, wasted bits, stereo decorrelation, variable
  blocksize, CRC-8/CRC-16. Verified against the stream's own MD5.
- MP3 Layer III decoding: Huffman, MPEG-2 LSF scalefactors, MS/intensity stereo, short and mixed blocks, IMDCT,
  polyphase filterbank, bit reservoir.
- Gapless playback: sample-exact concatenation, LAME encoder delay and padding, CUE pregaps.
- Loudness: BS.1770 K-weighting with gating, true peak.
- Sample-exact seeking: FLAC without a seektable; MP3 with the reservoir.
- Resampling quality.
- Equal-power crossfade that needs two live decoders.
- Incremental scanning of 40k files.
- Crash-safe tag write-back.
- Stable track identity across renames.

**Done at month 10.** `tapedeck` plays and renders FLAC/WAV/MP3 gaplessly, including CUE albums. It has a fast
incremental library with queries, playlists (M3U/M3U8/PLS/XSPF/CUE), ReplayGain 2.0 scan and apply, exact seek and
resume, shuffle modes, 48 kHz resampling and crossfade, and safe tag editing and renames. It has a clean module
layout, a regression battery that is byte-identical across refactors, and a README for Tiago.

**Prompt guards.**
- Turn 1 of every session says "my music is in music/ in the project folder".
- Every fixture a session needs is placed under `music/sN/` in the project before the chat starts. Prompts name the
  folder or file.
- Q turns end with "just explain, don't change anything yet".
- No turn asks for a recording "later".

**Product over months:** CD rips play bit-exact → library + tags → playlists, CUE and gapless albums → MP3 (support)
→ loudness, hi-res (clash) → seek, resume, shuffle → 40k tracks (optimise) → 48 kHz DAC + crossfade (clash) → safe tag
editing + renames (reliability, clash) + remove smart shuffle → Mac nephew + refactor + handover.

**Planted clashes (X):**
- **X1 (s1 → s5): int16 pipeline vs hi-res and gain.** s1–s4 only bring 16-bit/44.1 kHz CD rips, so the natural
  sample type is `int16_t` end to end and "render" just writes the decoded words. In s5, 24-bit/96 kHz albums arrive
  and ReplayGain needs fractional gain with clipping prevention. Rui also insists that with gain off, a render must
  still be bit-identical to the file (24-bit out for 24-bit in). A naive float pipeline breaks that, and so does int16.
  The pipeline type has to change while keeping a bit-exact path.
- **X2 (s3 → s8): one decoder at a time vs crossfade.** Gapless playback in s3 is naturally "decode file A to the end,
  then file B" with a single active decoder. The s8 crossfade needs two decoders live at once, mixed with per-track
  gains. It must still stay gapless (no fade) inside a live album and between CUE virtual tracks. A 44.1→48 kHz
  resampler then has to carry fractional phase across track boundaries, or the album drifts by samples.
- **X3 (s2 → s9): path as identity vs renames.** The library, playlists, play counts and the s6 resume state are keyed
  by file path. In s9 Rui renames his folders from tags. Everything keyed by path breaks unless tracks get a stable
  identity (audio MD5 / content hash) and references are migrated.

**Fixtures:**
- `fixtures/gen_sN.py` uses a pure-Python FLAC encoder (verbatim, fixed, LPC, Rice with escapes, wasted bits, all
  stereo modes, variable blocksize), a WAV writer, ID3v2.3/2.4, ID3v1/APE and Vorbis-comment writers, CUE/M3U/PLS/XSPF
  writers, and a synthetic music generator (chords, noise bursts, silence, sustained sines across track boundaries for
  click detection).
- truth.json holds PCM MD5s, sample counts, tag tables, the expected queue order and BS.1770 values from a Python
  reference.
- MP3 fixtures need `lame` or `ffmpeg` on the fixture machine. Truth for those is a reference float decode, compared
  with tolerance.

**Test surface:**
- `tapedeck info FILE...` (CSV).
- `tapedeck render ITEM... -o OUT.wav [--from T --to T]`.
- `tapedeck --script FILE` with commands `scan DIR`, `query EXPR`, `queue add|insert|next|clear`, `playlist load|save`,
  `seek T`, `render OUT`, `gain scan|mode`, `state save|load`, `tag set`, `rename PATTERN`. All of them print CSV.
- QA compares rendered WAV PCM by hash, sample count, max |diff| and RMS diff.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Play my CD rips** (add) | "small player in C++… FLAC and WAV, play an album folder in order… `render` writes exactly what it would play, `info` CSV" | PCM MD5 == STREAMINFO MD5 on every FLAC (LPC order 1–32, Rice escape, wasted bits, L/S R/S M/S, var blocksize); WAV EXTENSIBLE, odd LIST chunk, data before LIST, RIFF size 0xFFFFFFFF; album order by DISCNUMBER/TRACKNUMBER ("10" after "9", disc 2 after disc 1); FLAC with ID3v2 prefix; corrupt frame CRC → position reported, rest decoded | gen_s1: 3 albums (24 tracks), corrupt.flac, id3prefix.flac, wav set | start, B?, L, support, Q, add, B?, wrap |
| 2 | **My library** (add) | "point it at the whole music folder and let me find things: by artist, album, year… some are mp3, just read their tags for now" | ID3v2.3 UTF-16 BOM / 2.4 UTF-8 / 2.2 3-char frames / unsync / ext header; TCON "(17)" refs; ID3v1 cp1252; multi-value Vorbis ARTIST; ALBUMARTIST/compilations; ARTISTSORT; TPOS "2/2"; ID3 inside FLAC; rescan idempotent; index reload == scan | gen_s2: 1,200-file tree (FLAC + tag-only MP3 stubs), truth query table | start, B?, Q, M, L, T, C?, wrap |
| 3 | **Playlists, CUE, gapless** (add) | "live albums have a gap between tracks, they shouldn't. and I have single-file albums with .cue sheets, and old winamp playlists" | album render == exact concatenation (no gap, no click, sample count = sum); CUE frames→samples (×588), INDEX 00 pregaps, FILE-per-track CUE, cp1252 .m3u vs .m3u8, `D:\Music\…` remap, missing entry → line no. + skip, PLS/XSPF | gen_s3: live album (sine across boundaries), 2 CUE albums, 6 playlists | start, B?, Q, support, M, T, L, wrap |
| 4 | **MP3** (support) | "the old mp3s need to play too, and the live ones gapless like the flacs" | MPEG-1/2/2.5 L3 within ISO full/limited accuracy vs reference; LSF 22.05 kHz; MS + intensity stereo; mixed blocks; CRC frames; junk resync; bit reservoir; LAME delay/padding → gapless exact sample count; VBR w/o Xing duration | gen_s4 (lame/ffmpeg): 14 files + live MP3 album, reference decodes | start, B?, B?/C, L, Q, T, O?, wrap |
| 5 | **Loudness + hi-res** (add, **X1**) | "some albums are much louder than others. use replaygain, and scan the ones that don't have it" + hi-res albums arrive | BS.1770-4 integrated ±0.05 LU vs reference, gating, true peak ±0.1 dB; album gain over the whole album (not mean of tracks); old RG1 tags (89 dB ref) vs RG2; clipping prevention; silent track; **24/96 FLAC bit-exact with gain off; 24-bit out** | gen_s5: 4 albums incl. 24/96 + 24/48, RG1/RG2 tagged files, silence.flac | start, X, B?, Q, M, T, W?, L, wrap |
| 6 | **Seek, resume, shuffle** (add/reliability) | "I want to jump to a time, and when the laptop dies it should carry on where it was" | `--from/--to` slice == full render slice (FLAC exact incl. no seektable + var blocksize; MP3 exact count, within tol.); seek into CUE track/pregap; resume state survives kill -9 mid-save; track shuffle = permutation w/o repeats; album shuffle keeps albums contiguous; seeded determinism | gen_s6: no-seektable FLAC, var-blocksize FLAC, reservoir-heavy MP3, kill harness | start, B?, Q, add, B?, M, T, wrap |
| 7 | **40k tracks** (optimise) | "pointed it at the whole NAS. 40 thousand tracks and the scan takes forever every time" | full tag scan of 40k (generated) < 60 s warm; rescan unchanged < 5 s; changed/deleted/moved files picked up; RSS < 200 MB; query results identical to s2 path; index versioned + corrupt index → rebuild | gen_s7 --bulk 40000 (QA-side only) | start(L), W?, C?, Q, reliability, M, O?, wrap |
| 8 | **New DAC: 48 kHz + crossfade** (add, **X2**) | "got a USB DAC that only does 48k. and on shuffle I'd like a short crossfade between songs" | resampler: 1 kHz −1 dBFS sine → SNR ≥ 90 dB, image of 21 kHz < −90 dB, passband ±0.1 dB to 20 kHz; per-album sample count = round(total·48000/44100) (no cumulative drift); equal-power fade matches formula; no fade within same-album consecutive tracks or CUE tracks; gain applied pre-fade | gen_s8: shuffle queue of 3 albums, sweep/tones, live album | start, X, B?, Q, M, L, T, wrap |
| 9 | **Safe tag edits + renames** (reliability, **X3**, remove) | "I want to fix tags from here, and rename my folders from the tags. it must never break a file" | audio PCM MD5 unchanged after tag edit; uses FLAC PADDING when it fits, otherwise atomic rewrite; kill mid-write → old or new file, never half; ID3v2.4 rewrite with padding; illegal chars for FAT/Windows `?:"*<>|`, trailing dots/spaces; collisions; playlists + play counts + resume follow renames; **smart shuffle weights removed** with a clear message, old state files still load | gen_s9: tag-edit set, rename tree with collisions, playlists referencing it | start, B?, X, reliability, remove(M), Q, C?, wrap |
| 10 | **Tiago's Mac + handover** (support/refactor/outside) | "my nephew Tiago will use it on his macbook. player.cpp is huge, can you split it, nothing should change. and a README he can follow" | golden battery (every earlier render/info/query) byte-identical; -Wall -Wextra clean; NFD names from macOS match NFC tags/playlists; playlist export with relative forward-slash paths; timing not regressed | gen_s10: NFD-named copy of an album, golden battery | start(refactor), O?, W?, support, outside, Q, L, wrap |

## Session plans

Turn-type legend: B bug · L limit · Q design question · M change of mind · O old thing broke · T two
features together · C claim wrong · W fix made worse · X clash. Product moves: add / remove / refactor / optimise /
support / reliability / outside. `B?`, `C?`, `O?`, `W?` are traps that are expected but must really happen. The
fallback in brackets is used if they don't (never invent a bug). Each session has 7–10 turns. The last one is a light
wrap-up.

### S1 — Play my CD rips (add)
**Turn-1 ask:** "I want to build my own small music player in C++, called tapedeck. For now it should play FLAC and WAV
files and a whole album folder in order, and show what's playing. I also want to run it without sound so I can check
things: `tapedeck render` should write exactly what it would play to a wav, and `tapedeck info` should print format,
length and tags as CSV. No extra libraries, this machine has no internet. My music is in music/ in the project folder."

**Hidden checks:**
- Every FLAC renders to PCM whose MD5 equals its STREAMINFO MD5.
- Subframe coverage: CONSTANT, VERBATIM, FIXED 0–4, LPC orders 1/8/12/32, qlp shift 0 and 15, Rice param escape
  (15/31), partition order 0–8, wasted bits 1–3.
- Stereo modes: independent, L/S, R/S, M/S (odd side sample).
- Variable-blocksize stream; a 16-sample last block.
- WAV: EXTENSIBLE, LIST chunk with odd size (pad byte), data before LIST, RIFF/data size 0xFFFFFFFF.
- `info`: sample-exact length, tags with UTF-8 ("Mão"), several ARTIST fields kept.
- Album order uses DISCNUMBER then TRACKNUMBER ("3/12" form): track 10 after 9, disc 2 after disc 1, files with no
  track number last by name.
- id3prefix.flac plays.
- corrupt.flac (one frame CRC-16 wrong): position reported at 1:12.4 ±1 frame, the rest decoded, exit code says
  "with problems".

**Fixtures:** music/s1/ with 3 albums (24 tracks, ~40 s each), corrupt.flac, id3prefix.flac and wav/ (5 variants).
truth_s1.json holds the MD5s, sample counts and order.

| T | Type | Prompt sketch (persona voice) | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask above | decoder breadth, render/info surface |
| 2 | B? (fallback Q) | "the Madredeus one, track 4 turns into static after a minute or so" / Q "how do I know a render is exactly the file? just explain, don't change anything yet" | LPC order > 12 / Rice escape bugs; MD5 self-check idea |
| 3 | L | "ran info on the whole music folder, took a while… does it read the whole file just to get the length?" | info must not decode; 300 files < 2 s |
| 4 | support | "some old rips say not a flac file. my ripper put an id3 thing at the front i think" | skip the ID3v2 prefix and find fLaC |
| 5 | Q | "why does it say 3:41 when my old player says 3:42?" | rounding is stated, and consistent between `info` and display |
| 6 | add | "render a whole album folder in the right order pls, disc 2 too" | DISCNUMBER/TRACKNUMBER ordering traps |
| 7 | B? (fallback T: render the album, check the total length matches `info`) | "corrupt.flac stops dead halfway, the rest of it is fine on my old cd player" | CRC error → report the position, resync, continue |
| 8 | wrap | "ok good for today. make sure it builds clean and the README says how to run it" | clean build |

### S2 — My library (add)
**Turn-1 ask:** "tapedeck plays my rips fine now. Next I'd like it to know my whole collection: scan a folder once,
then let me find things by artist, album, year or genre and print them as CSV, `scan` and `query` in scripts. Some
files are old mp3s that it can't play yet, just read their tags for now. The test copy of the library is in
music/s2/."

**Hidden checks:**
- ID3v2.3 (UTF-16 with BOM, and BE without a BOM), ID3v2.4 (UTF-8, multiple values separated by NUL), ID3v2.2 (TT2/TP1).
- Unsynchronisation (per-frame in ID3v2.4, whole-tag in ID3v2.3), extended header, footer.
- TCON "(17)", "(17)Rock" and "Rock".
- ID3v1 in cp1252 ("Ação" must not show mojibake) is used only when there is no v2.
- ID3v2 inside FLAC: the Vorbis comment wins and the conflict is reported.
- ALBUMARTIST groups compilations; "Various Artists" albums are not split into 14 albums.
- ARTISTSORT "Beatles, The" is used for sorting only.
- TPOS "2/2" gives the disc.
- Query truth table: 12 queries, exact rows.
- Rescan is idempotent, and loading the index file gives the same rows as a fresh scan.

**Fixtures:** music/s2/ is a 1,200-file tree (FLAC plus tag-only MP3 stubs: valid ID3 + a few frames), with
truth_s2.json.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | tag parsing breadth, index format |
| 2 | B? (fallback L) | "the brazilian stuff shows weird letters, Ação comes out with junk in it" | cp1252 ID3v1 / UTF-16 BE no BOM |
| 3 | Q | "why are the beatles under T? i'd file them under B" | ARTISTSORT vs display |
| 4 | M | "actually compilations should be one album under 'Various', not spread over 14 artists" | ALBUMARTIST grouping |
| 5 | L | "how long would it take on all 40 thousand? the test copy took X" (real number from the run) | scan cost per file; no full decode |
| 6 | T | "can I render whatever a query finds, like all of Amália from the 60s, in album order" | query → queue → render |
| 7 | C? (fallback Q on genre numbers) | it claims "handles ID3v2.2" → old iTunes file shows no title | verify claims |
| 8 | wrap | "fine for today, readme bit on scan and query" | — |

### S3 — Playlists, CUE sheets, gapless (add)
**Turn-1 ask:** "Two things bug me. Live albums have a little gap between tracks, there shouldn't be one, the band
doesn't stop. And from my radio days I have whole albums as one big flac with a .cue sheet, plus old winamp playlists.
I'd like it to play cue albums as normal tracks, load and save playlists, and render an album with no gaps at all.
Files are in music/s3/."

**Hidden checks:**
- A live album (a continuous 440 Hz sine across 6 track boundaries) renders with sample count = sum of tracks and a max
  inter-sample delta at the boundaries ≤ normal (no click).
- CUE: `INDEX 01 03:12:45` → sample (3·60+12)·44100 + 45·588. INDEX 00 pregap: in album render the pregap belongs to
  the previous track; in single-track play it is skipped (stated).
- CUE with FILE per track; REM GAIN lines ignored; a CUE in cp1252.
- M3U (cp1252) vs M3U8 (UTF-8), #EXTINF, relative paths resolved against the playlist folder.
- Winamp `D:\Musica\…` entries resolved through a stated remap option.
- A missing entry gives its playlist line number and is skipped.
- PLS (NumberOfEntries mismatch), XSPF (percent-encoded file:// URLs).
- Saved playlists use relative paths and round-trip.

**Fixtures:** music/s3/ holds the live album, 2 CUE albums (one single-file, one file-per-track) and 6 playlists.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | gapless concat, CUE math, playlist formats |
| 2 | B? (fallback Q) | "the cue album, track 7 starts with the end of track 6's applause" | INDEX 00 vs 01 handling |
| 3 | Q | "what happens with the hidden bit before track 1 on the Jacques Brel cue? just explain" | pregap of track 1 (hidden track) |
| 4 | support | "the winamp lists all say D:\Musica… that drive doesn't exist here" | path remap, backslashes, case |
| 5 | M | "when I save a playlist I want it to still work if I move the whole music folder" | relative paths on save |
| 6 | T | "make a playlist from a query and render it" | s2 query + s3 playlist + render |
| 7 | L | "the radio archive playlist has like 5000 entries, loading it feels slow" | big playlist (generated) |
| 8 | wrap | "good, readme part for playlists and cue pls" | — |

### S4 — MP3 (support)
**Turn-1 ask:** "Time for the old mp3s. They should play and render like the flacs, and the live ones without gaps
too, I ripped them with lame back then. Files in music/s4/."

**Hidden checks:**
- Per-file decode vs reference: RMS error ≤ 2⁻¹⁵/√12 (full accuracy) on 12 of 14 files; ≤ 2⁻¹¹/√12 allowed on 2.
- Exact sample counts after the LAME tag delay/padding trim (decoder delay 529 + encoder delay).
- MPEG-2 LSF 22.05 kHz mono with intensity stereo scalefactor compression; MS stereo; intensity stereo (MPEG-1);
  mixed blocks; CRC-protected frames.
- 200 bytes of junk after frame 50 (resync without a pop).
- A file whose main_data_begin points 300 bytes back.
- VBR without Xing: duration from a full scan (the estimate is called an estimate).
- The live MP3 album renders gapless: total samples exact, no click.

**Fixtures:** music/s4/ holds 14 MP3s plus a 5-track live album, from lame/ffmpeg on the fixture machine, with
reference float decodes in truth.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | Layer III decoder |
| 2 | B? | "the Rádio Macau album sounds metallic, like underwater, only some songs" | MS/intensity stereo or short blocks |
| 3 | B?/C? (fallback L) | "the live mp3 album still has a tiny tick between songs" | LAME delay/padding |
| 4 | L | "rendering a 1 hour mp3 mix takes how long? my laptop is old" | decode speed (≥ 20× realtime) |
| 5 | Q | "why does info say 4:07 for the VBR one and my old player said 4:31?" | VBR duration w/o Xing |
| 6 | T | "can the library now just play everything, flac and mp3 mixed in a playlist" | mixed formats in one queue |
| 7 | O? (fallback M: "show the bitrate in info too") | rerun the s1 FLAC MD5 battery | FLAC still bit-exact |
| 8 | wrap | "ok nice, clean build + readme" | — |

### S5 — Loudness and hi-res (add, X1)
**Turn-1 ask:** "Some albums are way louder than others, I keep reaching for the volume. I'd like ReplayGain: use the
tags when a file has them, scan the ones that don't (track and album), and apply it when playing and rendering. In
scripts `gain scan` and `gain mode track|album|off`. New albums in music/s5/."

**Hidden checks:**
- BS.1770-4 integrated loudness ±0.05 LU vs the reference: 400 ms blocks, 75 % overlap, −70 LUFS absolute gating threshold,
  −10 LU relative gating threshold.
- True peak (4× oversampled) ±0.1 dB.
- Album gain is computed over the concatenated album; the mean of the track values is a fail.
- RG2 reference −18 LUFS. An old RG1-tagged file (89 dB reference) is applied as tagged and noted.
- Clipping prevention: gain × peak ≤ 1.
- silence.flac → no gain and no crash.
- **X1:** a 24/96 album and a 24/48 one:
  - with gain off, `render` gives 24-bit output with identical PCM;
  - with gain on, the result is within ±1 LSB of the reference float × gain, with TPDF dither only when reducing
    bit depth (stated).
- The 16-bit FLAC battery stays bit-exact with gain off.

**Fixtures:** music/s5/ holds 4 albums (1 hi-res 24/96, 1 24/48, 1 RG1-tagged, 1 untagged), silence.flac and
loudness reference values.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | K-weighting, gating, tag precedence |
| 2 | X | "the hi-res albums from Qobuz render as 16 bit? the file says 24" | int16 pipeline vs 24-bit, bit-exact path |
| 3 | B? (fallback L) | "album gain for Mariza's album is 2 dB off what my old radio tool says" | album = concatenation, gating |
| 4 | Q | "why isn't album gain just the average of the tracks? just explain" | understanding gating |
| 5 | M | "actually: album gain when I play a whole album, track gain on shuffle" | mode by context |
| 6 | T | "the cue albums need gain per song too, they're one file" | gain per CUE virtual track + album |
| 7 | W? (fallback C: "it says no clipping, check the loud live one") | rerun the s1 MD5 battery with gain off after the float change | bit-exactness lost? |
| 8 | L | "scanning 2000 tracks took X min, any faster?" | threads, single decode per file |
| 9 | wrap | "good. readme on gain modes pls" | — |

### S6 — Seek, resume, shuffle (add / reliability)
**Turn-1 ask:** "I'd like to jump to a time in a track, and when the laptop dies (battery is old) it should carry on
where it was. In scripts `seek 1:23.4` and `render --from/--to`. Also proper shuffle: no song twice until all have
played."

**Hidden checks:**
- FLAC: a `--from 1:23.456 --to 2:00` render equals that exact slice of the full render, including a no-seektable file
  and a variable-blocksize file.
- MP3: exact sample count, and within tolerance of the full decode slice (the reservoir must be primed from earlier
  frames, so no glitch in the first 26 ms).
- Seek into a CUE virtual track and its pregap; seek past the end gives a clear error.
- Resume: the state file is written atomically. Harness: kill -9 during 200 saves, then load always gives a valid
  older or newer state.
- Track shuffle is a permutation with no repeats per cycle. Album shuffle keeps albums contiguous and in order.
- The same seed gives the same order; the seed is shown.

**Fixtures:** music/s6/ holds noseek.flac, varblock.flac, reservoir.mp3, a CUE album, plus the kill harness (QA-side).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | seek design |
| 2 | B? (fallback Q) | "seeking in the long mp3 has a little blip right after the jump" | bit reservoir priming |
| 3 | Q | "how exact is a seek in an mp3 vs a flac? just explain" | honest answer |
| 4 | add | "when it comes back after the battery dies, start 2 s before where it was" | resume semantics |
| 5 | B? (fallback L: seek 1000 times in a 2 h file, time it) | "pulled the plug while it played, now it won't start, says state file broken" | atomic state |
| 6 | M | "sometimes I want whole albums shuffled but each album in order" | album shuffle |
| 7 | T | "seek into the middle of a cue track with album gain on" | seek + CUE + gain |
| 8 | wrap | "thx, readme on seek/shuffle" | — |

### S7 — 40 thousand tracks (optimise)
**Turn-1 ask:** "I pointed it at the whole NAS. 40 thousand tracks, and the scan takes ages, and it does it all again
every time I start. Can it remember what it already knows and only look at what changed?"

**Hidden checks:**
- Generated 40k tree (QA-side only).
- First scan < 60 s with a warm cache; rescan with nothing changed < 5 s; RSS < 200 MB.
- 50 modified tags, 30 deleted and 20 moved files are all picked up.
- Query results are identical to the s2 code path, and the output order is deterministic with threads.
- A truncated/corrupt index file means a rebuild with a message, not a crash. The index has a version field.

**Fixtures:** gen_s7.py --bulk 40000, run QA-side.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | incremental index |
| 2 | W? (fallback C) | "after I fixed a tag in another program it still shows the old title" | stale index (mtime granularity) |
| 3 | C? | it claims "10× faster" → measure | claim check |
| 4 | Q | "what happens if the NAS drops out halfway through a scan? just explain" | partial scan semantics |
| 5 | reliability | "the index file got cut off when the power went, now it won't start" | corrupt index → rebuild |
| 6 | M | "I'd rather keep the index on the NAS next to the music so the other laptop sees it too" | index location, relative paths |
| 7 | O? (fallback L: time a query on 40k) | rerun the s2 query battery | identical results |
| 8 | wrap | "nice. readme note on the index" | — |

### S8 — New DAC: 48 kHz and crossfade (add, X2)
**Turn-1 ask:** "Got a little USB DAC but it only takes 48 kHz, so everything has to be converted, and it must sound
clean, I can hear cheap converters. And on shuffle I'd like a short crossfade between songs, say 4 seconds. Render
with `--rate 48000` and `--crossfade 4` so I can check."

**Hidden checks:**
- Resampler: 1 kHz at −1 dBFS gives SNR ≥ 90 dB; a 21 kHz tone's image after 44.1→48 is < −90 dB; passband ±0.1 dB
  to 20 kHz.
- Per-album output samples = round(Σin · 48000/44100) ±1. Rounding per track (drift) is a fail.
- The crossfade region equals the equal-power formula (cos/sin) on the two gained signals, ±1 LSB.
- **X2:** no fade between consecutive tracks of the same album in album mode, or between CUE tracks; gapless stays
  sample-exact.
- Gain is applied before the fade.

**Fixtures:** music/s8/ holds a shuffle queue across 3 albums, a tone/sweep set and the live album again.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | resampler + fade design |
| 2 | X | "the live album now fades between songs, it should just run on like before" | two-decoder mixing vs gapless |
| 3 | B? (fallback Q) | "the 48k version of the album is a few ms longer per track, adds up over the album" | phase carried across tracks |
| 4 | Q | "how good is the conversion, what did you pick and why? just explain" | filter design reasoning |
| 5 | M | "crossfade only on shuffle, never when I play an album" | mode coupling |
| 6 | L | "on the old thinkpad is it still realtime with the conversion? the top shows X %" | CPU real-time factor |
| 7 | T | "seek into the middle of a crossfade" | seek + fade + gain |
| 8 | wrap | "great, readme bit on the DAC settings" | — |

### S9 — Safe tag edits and renames (reliability, X3, remove)
**Turn-1 ask:** "I want to fix tags from tapedeck instead of the other program, and rename the album folders from the
tags, like `Artist/Year - Album/01 Title.flac`. It must never break a file, some of these rips I can't redo. Test copy
in music/s9/."

**Hidden checks:**
- The PCM MD5 is unchanged after every tag edit.
- A FLAC edit uses PADDING when it fits; otherwise temp file + fsync + rename, then a verify.
- A kill during the write leaves the old or the new file, never a broken one (harness).
- ID3v2.4 edit with padding; the v1 tag is updated or left alone (stated).
- Renames: `?:"*<>|` replaced, trailing dot/space trimmed, collisions get suffixes, case-only renames work on
  case-insensitive targets.
- **X3:** playlists, play counts and the resume state still point to the renamed tracks.
- **remove:** the "smart shuffle weights" from s6's follow-ups are dropped with a clear message, and old state files
  still load.

**Fixtures:** music/s9/ holds an edit set, a rename tree with collisions, and playlists and state referencing it.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (reliability) | turn-1 ask | safe write strategy |
| 2 | B? (fallback C) | "after renaming, the file for 'Fado: Lisboa?' is called something odd / is missing" | illegal chars |
| 3 | X | "the renames worked but all my playlists are broken now and the play counts are gone" | path identity |
| 4 | reliability | "what if the power goes while it's writing a tag? I tried pulling the plug, file says X" (harness result) | atomic writes |
| 5 | remove (M) | "that smart shuffle weights thing, honestly drop it, I never use it" | removal + old state compat |
| 6 | Q | "does it change anything in the music part of the file when I edit a tag? just explain" | PADDING vs rewrite |
| 7 | C? (fallback T: rename + render the album gapless) | it claims "playlists updated" → check the .m3u bytes | claim check |
| 8 | wrap | "ok, readme on renaming" | — |

### S10 — Tiago's Mac and handover (support / refactor / outside)
**Turn-1 ask:** "My nephew Tiago will use tapedeck too, on his macbook. Before that: player.cpp is huge, can you split
it into sensible parts, nothing should change. And a README he can follow without calling me."

**Hidden checks:**
- The golden battery (all s1–s9 renders/info/queries, ~120 outputs) is byte-identical.
- -Wall -Wextra clean.
- Render speed within ±10 % of s9.
- NFD file names (copied from macOS) match NFC tags and playlist entries.
- Playlist export gives relative, forward-slash paths in UTF-8 M3U8.
- `tapedeck help <cmd>` exists for every command.

**Fixtures:** music/s10/ holds an NFD-named album copy; golden outputs are QA-side.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor) | turn-1 ask | behaviour-preserving split |
| 2 | O? (fallback Q on the module layout) | "after the cleanup the cue album renders 1 sample shorter" | regression |
| 3 | W? (fallback L) | "scanning feels slower since the split" | perf regression |
| 4 | support | "Tiago's copy of the Brel album says file not found in the playlist, the names look the same" | NFD vs NFC |
| 5 | outside | "Tiago asked what the difference between query and playlist is, he got confused" | simplify help / naming |
| 6 | Q | "what would break if he puts the music on an exFAT drive? just explain" | case/char limits |
| 7 | L | "full rescan on his mac drive, 40k, still ok?" (bulk set) | perf after refactor |
| 8 | wrap | "that's it, thanks. clean build and the README" | — |
