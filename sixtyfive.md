# sixtyfive — 6502 homebrew toolkit: assembler + emulator + debugger (C11, CMake + Ninja, SDL2 front panel from s4 with windowless software-surface dumps, vendored greatest/linenoise/inih, offline)

**Domain:** retro hardware / embedded · **Depth:** 5/5 · **Toolchain:** C11 (gcc 13) + CMake/Ninja

**Persona:** Kai, 34, junior embedded developer (C on Cortex-M) at a rail-signalling supplier in Gothenburg, Sweden.
At home he is building a breadboard computer: W65C02, 6522 VIA, 6551 ACIA, a 16×2 LCD in 4-bit mode, 32K RAM and a
28C256 EEPROM. Every bug costs an EEPROM burn and 20 minutes with a logic probe. He knows 6502 assembly and the
datasheets well; C11 is comfortable, emulator design and SDL are new. He wants test programs runnable from shell
scripts and no Windows IDE or Java emulator.

**Why not an existing tool:**
- vasm/ca65 are fine assemblers, but he wants one small tool with his exact board, cycle-true VIA timers and
  scriptable runs that fit his shell-script habits from work.
- The available emulators either don't model his memory map or the 65C02 quirks (decimal flags, BBR/BBS), or they
  aren't scriptable.
- He also wants to learn from building it.

## Stack

**Language / toolchain:** C11, gcc 13, CMake 3.28 + Ninja; unit tests with greatest, run through `ctest`.

| Library | Why (one line) | Vendored as | From |
|---|---|---|---|
| greatest 1.5 | header-only C unit tests for opcode tables, expression parser and VIA registers, wired into `ctest` | `third_party/greatest.h` | s1 |
| linenoise | line editing + history for the interactive `sixtyfive debug` prompt (scripts stay the test path) | `third_party/linenoise/` (one .c/.h, static lib) | s3 (pre-vendored in s1) |
| SDL2 (system) | front-panel window: the 16×2 LCD drawn dot-true from a 5×8 font table the tool carries (typed from the datasheet chart), 8 LEDs on VIA port A, PB7 buzzer through SDL audio (optional at run time) | pkg-config `sdl2` (SDL 2.30) | s4 |
| inih r58 | INI board files for the club's boards (s9): sections per device, address ranges, mirrors, LCD pin map | `third_party/inih/` (ini.c/ini.h) | s9 |

**Kept hand-written (the measurable core):** the assembler (multi-pass, expressions, macros), the NMOS/CMOS CPU core,
cycle-true VIA/ACIA/LCD models, the debugger, disassembler and HEX/SREC writers. No existing 6502 core (fake6502,
lib6502), assembler or HEX library is vendored; Kai wants to learn from building it and the hidden checks measure
exactly these parts.

**System libraries (pkg-config):** SDL2 (video + audio, from s4). Builds and every test run without SDL when the panel
is off. The session environment sets `SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy` from s4: no display and no sound
card on the machine (default ALSA fails), no GPU renderer, no SDL_ttf. Panel dumps render through
`SDL_CreateRGBSurfaceWithFormat` + `SDL_CreateSoftwareRenderer` (no window), which gives identical pixels every run;
opening audio must be allowed to fail (buzzer off with a warning).

**Vendoring:** C++ recipe applied to C (see README, "Stacks and offline dependencies"): sources/single headers in `third_party/`, INTERFACE or
STATIC targets in CMake, no FetchContent. `third_party/` and `build/` are gitignored and delivered alongside the project.

**Growth set:** s1 vendors greatest and linenoise (linenoise used from s3). s4 links system SDL2 (the persona says SDL2 is
installed and should drive the panel). s9: tester drops inih into `third_party/` before the session (the persona tells
the model it was added for the board files).

**Size:** `third_party/` < 1 MB, gitignored. Tracked repo < 3 MB: programs are small `.s` files; reference ROMs and
the single-step vector files (151 × 200 NMOS, 210 × 200 W65C02 states, ≈ 15 MB JSONL) stay QA-side and are copied
in only when a turn asks (gitignored); the 200 M-cycle self-test ROM
is 32 KB.

## Feasibility

**Verdict: FIX**, checked 2026-12-07.

| Criterion | Result | Note |
|---|---|---|
| Build offline | PASS | greatest/linenoise/inih are single files in `third_party/`; SDL2 2.30 from the system via pkg-config (proven on a 4-core machine) |
| Run offline | FIX | the panel runs with `SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy`; the machine has no sound card (default ALSA fails), so a missing audio device must disable the buzzer with a warning, never stop the run |
| Assets obtainable | PASS | all programs, ROM dumps and board notes are original; Klaus Dormann's functional test (GPL-3) and other public test ROMs deliberately not used |
| Testable objectively | FIX | truth from our own reference 6502/65C02 + assembler + board model (cross-checked against an independent emulator on all 151 NMOS opcodes × 40 states, 0 mismatches); panel check changed so no vendor LCD font ROM is needed; tick-count claim corrected to the reference (999 at cycle 1,000,000) |
| Size | PASS | tracked repo < 3 MB; the 15 MB vector files stay QA-side and are placed into `progs/` only when asked |
| Growth | PASS | sessions follow a real breadboard build (assembler → CPU → board I/O → monitor → timers → W65C02 → club boards); s10 refactor kept: Kai is a programmer and wants the code readable for the club |
| Vendored weight | PASS | `third_party/` < 1 MB |

**Fixes applied:**
- Panel dumps: rendered into a window-less software surface (`SDL_CreateRGBSurfaceWithFormat` +
  `SDL_CreateSoftwareRenderer`), byte-identical on two runs. LCD cells are decoded through the 5×8 font table the tool
  itself documents (`--font-dump`, typed from the datasheet chart by the model), compared to the truth DDRAM codes;
  CGRAM characters and LED pixels are compared dot-exactly. No HD44780 font ROM is shipped.
- Buzzer: SDL audio is optional at run time; with no audio device the panel prints one warning and keeps running
  (new check in s6, and a support fallback turn). Bit-exact checks stay on `--pb7-trace`.
- Cycle truths follow the reference's stated conventions (T1 flag N+2 cycles after the T1C-H write, IRQ sampled
  before an instruction's last cycle); entry cycles accept ±1 when the tool states a different consistent half-cycle
  rule; counts and PB7 spacing are exact.
- Vectors are JSONL (state before, every byte read, every bus write, state after, cycles), 151 × 200 NMOS and
  210 × 200 W65C02 (decimal cases with valid BCD only).
- Prompt numbers aligned with the programs (bcd_add $58+$46, irq_latency entry 135, zp_vs_abs `lda later`, Jens' ACIA
  mirror at $8800–$8BFF).

## Assets

**Where the persona keeps it:** `progs/sN/` in the project (turn 1 says where the programs are), with the club's ROM
dumps, symbol files and board notes in `progs/s9/`.
**Local set:** a QA-side asset set, samples 0.4 MB in 64 files, truth 16 MB.

| Material | Source / licence | Size | Sessions / checks |
|---|---|---|---|
| 49 assembly source files (s1 assembler traps + 2 error cases, s2 CPU quirks, s3 debugger targets + scripts, s4 ACIA/LCD/CGRAM, s5 6-file monitor + oscillating/late-`.if`/recursive cases, s6 VIA timers and IRQ, s7 65C02, s8 self-test) | written by us (our generator, seed 6502), own work | 0.1 MB | s1–s8 |
| self-test ROM (199,851,769 cycles to "OK") | assembled from our source | 32 KB | s8 |
| club ROM dumps ($C000 monitor with `JMP ($0004)` table, 65C02 $E000 with `JMP (jt,x)`, a raw 32K dump), .sym and .hints files, boards.txt prose | own sources, assembled by our reference | 58 KB | s9 |

**Generated at session time (not stored):** nothing large; long runs (200 M cycles) execute on the tool itself and are
checked against the extrapolated reference count.
**Truth:** reference ROMs for every program, expected assembler errors, registers/memory at `done`, single-step vector
files (NMOS 30,200 cases, 65C02 42,000), debugger stop states and watched writes (incl. the NMOS INC double write),
serial output + LCD DDRAM/CGRAM + LED states, IRQ entry cycles, tick counts, PB7 edges, the dumps' original sources.
**Gaps / synthesised stand-ins:** no recordings from real silicon; NMOS undefined opcodes stop the run (stated) and
are not vectorised; 65C02 decimal mode with invalid BCD is undocumented and left out.

## Product thinking

**Vision.** One C program with three faces:
- `sixtyfive asm` turns source into a ROM image and a listing;
- `sixtyfive run` emulates his board cycle-accurately, with serial on stdin/stdout and the LCD shown as text;
- `sixtyfive --script` drives a debugger for automated checks: breakpoints, register/memory dumps, traces as CSV;
- `sixtyfive run --panel` shows his board's front panel (LCD, LEDs, buzzer) in an SDL2 window, like the real thing on
  the desk.

**Who uses it and why.** Kai tests ROM code before burning EEPROMs. Two friends from the Gothenburg retro club with
similar boards (one with a different memory map) arrive in month 8. Kai's breadboard memory map is the reference.

**Core domain model.**
- Assembler: `Token`, `Expr` (with forward references), `Symbol` (global / local / zp-known), `Section`/`Org`,
  `Macro`, `Listing`.
- CPU: registers, flags, the `Cycle` counter, `Bus` (address decode to devices from a board file), `Device` (RAM,
  ROM, VIA, ACIA, LCD with tick/read/write), the IRQ/NMI lines.
- Debugger: `Breakpoint`, `Watch`, `Trace`.
- Panel (s4+): a view over device state (LCD DDRAM/CGRAM + cursor, port A LEDs, PB7 level) drawn by SDL2; it never
  drives emulation timing.
- Images: `RomImage` → bin / Intel HEX / S-record.

**What makes it grow over months.** More devices (VIA timers, IRQ-driven serial), bigger programs (macros, includes,
a monitor ROM), the 65C02 vs the NMOS 6502 his friend uses, speed for long test runs, the club's boards, and output
formats for EEPROM programmers.

**Hard technical cores.**
- Two-pass and then multi-pass assembly with forward references that change instruction size (zero-page vs absolute).
- The expression evaluator (`<`, `>`, `*`, precedence).
- Local labels, macros with parameters and unique labels, conditional assembly.
- NMOS 6502 semantics: decimal mode flags, the JMP ($xxFF) bug, BRK/RTI B flag, page-cross penalties and branch
  cycles.
- Cycle-true 6522 timers: T1 one-shot/free-run, T2 counting, IFR/IER semantics including bit 7, the IRQ latency of
  finishing the current instruction.
- ACIA status/receive and its well-known W65C51 transmit bug (a delay is needed).
- HD44780 4-bit init sequence and busy flag; 65C02 opcodes and decimal-flag differences.
- Performance (a threaded dispatch loop), disassembly with data/code heuristics.

**Done at month 10.** Kai assembles his monitor ROM and BASIC-like test programs with macros. He runs them on an
emulated board defined by a small board file (his and his friends'), with cycle-true VIA IRQs and serial I/O, and
debugs them from scripts or the interactive prompt, and watches the LCD/LEDs on an SDL2 front panel. He gets a 32K ROM in bin/HEX/SREC and disassembles old ROM dumps with symbols. The project
has a test battery and a README.

**Prompt guards.**
- Turn 1 of every session says the programs are in progs/ in the project folder.
- Every program referenced is placed in progs/sN/ beforehand. Bug prompts paste the address, the expected value and
  the observed value inline (Kai would have them from his logic probe).
- Q turns ask for an explanation only, no changes yet.
- Turn 1 of s1 names the vendored set (greatest and linenoise in third_party/, no internet, nothing else);
  s4 and s9 name SDL2 and inih. The environment sets the offline variables (see README, "Stacks and offline dependencies"). No prompt ever
  asks to install or download anything.
- From s4 the session sets `SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy`; panel checks go through `--panel-dump`, and
  no prompt expects to hear the buzzer.

**Product over months:** assembler → CPU core + trace → debugger (+ interactive prompt) → serial + LCD + SDL front panel → macros/includes (clash) → VIA
timers + IRQs (clash) → 65C02 → speed → disassembler + programmer formats + INI board files → refactor, remove the terminal LCD view, handover.

**Planted clashes (X):**
- **X1 (s2 → s6): instruction-at-a-time vs cycle-true IRQ timing.** The natural CPU core in s2 executes a whole
  instruction and then adds its cycle count. In s4 the devices are "polled" between instructions, which is fine for
  the ACIA and LCD. In s6 Kai's interrupt-driven clock uses VIA T1 free-run at a given latch. His test measures IRQ
  entry at exact cycle counts, and a T1 read during the instruction that clears IFR matters. Timer underflow must
  happen at the exact cycle, IRQ recognition is at the last cycle of an instruction, a CLI followed by a pending IRQ
  runs one more instruction first, and reads of T1C-L clear the flag. A bolt-on "tick devices by n cycles after each
  instruction" gives off-by-1–7-cycle drift and a wrong IRQ order. Devices need ticking per cycle (or exact event
  scheduling).
- **X2 (s1 → s5): one pass with fixups vs size-changing forward references.** s1 programs define zero-page variables
  before use, so a 2-pass assembler with "unknown in pass 1 → assume absolute" works. In s5 his monitor ROM uses
  includes with variables defined in a later file, macros that compute addresses, and `.if` blocks on a symbol
  defined below. A forward-referenced zero-page label assumed absolute (3 bytes) in pass 1 becomes zero-page (2
  bytes) in pass 2, everything after it shifts, and branches go out of range. That needs multi-pass to a fixed point
  with phase-error detection, and `.if` on undefined symbols must be an error, not "false".
- **X3 (s4 → s9): board = hard-coded memory map vs a board file.** s4 hard-codes Kai's map ($6000 VIA, $5000 ACIA).
  In s9 the club friends bring boards with VIA at $8000 and ROM at $C000, and an NMOS 6502 with a different LCD
  wiring. Hard-coded address decode in the bus breaks, and so does the s4 panel, which naturally reads "VIA at $6000,
  LCD on PB4–6" straight from Kai's constants instead of from the board description.

**Fixtures:**
- `fixtures/gen_sN.py` holds hand-written asm programs and expected outputs: ROM byte images assembled by an
  independent Python reference assembler, register/memory states and serial output at given cycle counts from a
  Python reference 6502/65C02 emulator we write (per-instruction semantics from the datasheets).
- There are randomized single-instruction test vectors: 200 random states × each opcode (JSONL: registers, every byte
  read, every bus write, cycles), generated by our reference; no third-party test ROMs.
- VIA timing scenarios have exact cycle truth.

**Test surface:**
- `sixtyfive asm SRC -o ROM.bin [-l LIST] [-s SYMS] [--hex|--srec]`.
- `sixtyfive run ROM [--board FILE] [--cycles N] [--trace OUT.csv]` (serial on stdin/stdout).
- `sixtyfive --script FILE` with `load`, `reset`, `break ADDR`, `run N`, `step`, `regs`, `mem A B`, `watch`, `send
  TEXT`, `lcd`, `cycles`. All print CSV.
- `sixtyfive dis ROM [--syms]`.
- `sixtyfive run ROM --panel-dump OUT.bmp --cycles N` (s4+): renders the panel at cycle N into a
  window-less software surface (`SDL_VIDEODRIVER=dummy`); QA decodes the BMP, maps each LCD cell (5×8 dots) back to a
  character code through the tool's own `--font-dump` table, and compares codes, CGRAM dots and LED states to truth. `--pb7-trace OUT.csv` (s6) lists PB7 edges with cycle numbers.
- `ctest --test-dir build` must pass.

## Roadmap

| # | Session theme (product move) | Turn-1 intent | Hidden checks / traps | Fixtures | Candidate turns | Deps before this session |
|---|---|---|---|---|---|---|
| 1 | **Assembler** (add) | C assembler for his 6502 board: labels, .org, .byte/.word, listing, 32K ROM image filled with $FF, vectors at $FFFA; plus a symbol file (`-s`), `%binary`/char literals with `.fill`/`.align`, and all errors in one run | all 151 official opcodes × modes bytes exact; zp vs abs choice for known symbols; `<label`/`>label`; `*` current PC; expression precedence; branch range error with line; `.word` little-endian; `lda #'A'`; ROM fill + vectors; listing addresses | gen_s1: 12 progs + reference ROMs | start, B?, Q, add, L, M, C?, wrap | greatest.h and linenoise in `third_party/` |
| 2 | **CPU core + trace** (add, X1 setup) | CPU emulation showing registers and memory after N cycles, trace as CSV; plus stop on a `JMP *` self-loop, a RAM image at exit, start at a given PC, and a run summary | single-step vectors 151 opcodes×200 states exact incl. cycles; decimal ADC/SBC flags (NMOS N/V/Z quirks); JMP ($10FF) bug; page-cross penalties; branch taken/cross cycles; BRK pushes B, RTI; stack wrap; reset vector | progs/s2: 6 programs; vectors JSONL (151 × 200) on request | start, B?, B?, Q, L, T, wrap | none new |
| 3 | **Debugger scripts + prompt** (add) | scriptable debugging: breakpoints, step, regs/mem, watch an address, stop on BRK; plus labels from the symbol file, `finish`, and poking memory/registers | break before executing addr; watch fires on write incl. RMW (INC double write on NMOS); step over JSR; run N cycles stops at instruction boundary (stated); mem dump CSV; script errors line numbers; interactive mode == script output when piped (no escape codes) | gen_s3: 5 progs + scripts + truth | start, B?, Q, M, T, add, add, B?, wrap | none new (linenoise pre-vendored) |
| 4 | **Serial + LCD + front panel** (add, X3 setup) | his board: ACIA at $5000 to the terminal, LCD in 4-bit mode on VIA port B; hello world should show; plus the LCD entry-mode/shift/clear/home commands and serial in/out files | ACIA status RDRF/TDRE, receive from stdin, W65C51 TDRE-always-set quirk stated; LCD 4-bit init (0x33,0x32), busy flag, DDRAM addr line 2 $40; LCD text dump; program polls busy flag → must terminate; SDL2 panel dump (window-less software surface) LCD codes/CGRAM dots/LEDs = truth; no SDL init without `--panel`; trace identical with panel | gen_s4: hello, echo, lcd_clock, cgram progs + panel truth | start, B?, Q, support, T, L, add, B?, wrap | none to vendor; link system SDL2 via pkg-config |
| 5 | **Macros, includes, conditionals** (add, **X2**) | monitor ROM outgrowing one file: includes, macros with parameters, .if for two board versions; plus `.rept`, `.error`, and a make-style dependency file | forward zp label defined in later include → 2-byte form, all later addresses shift, ROM == reference; phase error detected not silently wrong; macro local labels unique per expansion; .if on undefined → error; recursive include → error; listing shows expansions | gen_s5: monitor ROM (6 files) + reference | start, X, B?, Q, M, T, C?, wrap | none new |
| 6 | **VIA timers + IRQs** (add, **X1**) | clock on VIA T1 interrupts, 1 ms ticks at 1 MHz, cycle-exact (compared against his scope); plus an NMI button, CA1 edge interrupts, and an interrupt log | T1 free-run underflow every latch+2 cycles; IFR bit6 clear on T1C-L read / T1L-H write; IER bit7 set/clear semantics; IRQ taken after current instr, 7 cycles; CLI+pending IRQ one-instruction delay; T2 one-shot; tick counts at cycle 1,000,000 exact | gen_s6: 6 timing programs + exact cycle truth | start, X, B?, Q, L, T, W?, T, wrap | none new |
| 7 | **65C02** (support) | chip is a W65C02: new opcodes BRA, PHX, STZ, TRB/TSB, BBR/BBS; different decimal flags; plus WAI/STP and a lint for NMOS-only quirks in 65C02 source | 65C02 opcode vectors; decimal mode N/Z valid + extra cycle; JMP ($xxFF) fixed; undefined opcodes are NOPs with right lengths; `--cpu 6502` keeps NMOS behaviour; assembler accepts new mnemonics only with .cpu 65c02 | gen_s7: 65C02 vectors + progs | start, B?, Q, M, T, O?, wrap | none new |
| 8 | **Speed** (optimise) | test suite runs the monitor for 200 M cycles and is too slow; plus save/load of machine state and a hot-spot profile | ≥ 30 M emulated cycles/s on a 4-core machine with devices; trace off cost-free; outputs identical; cycle-exactness preserved (s6 truth) | gen_s8: long-running test ROMs | start(L), W?, C?, Q, O?, T, wrap | none new |
| 9 | **Disassembler, formats, club boards** (support, **X3**) | disassemble old ROMs with his symbols; club programmer needs Intel HEX; friends' boards have other memory maps; plus reading HEX/SREC back (`conv`) | dis round-trips (asm(dis(rom)) == rom); data vs code via vectors + reachability, tables as .byte; Intel HEX/SREC checksums, ext linear unneeded; board file: VIA at $8000, ROM $C000, mirror regions; old hard-coded map still default; INI board files (inih) with line-numbered errors; panel follows the board | gen_s9: 3 ROM dumps + INI boards | start, B?, X, Q, T, M, B?, wrap | inih (ini.c/ini.h) dropped into `third_party/` by the tester |
| 10 | **Refactor + remove + handover** (refactor/remove) | split the 4000-line cpu.c with no behaviour change; drop the terminal ASCII LCD view (SDL panel and `lcd` command stay); README for the club; plus an install target, `--version`/`help`, and a device listing | golden battery identical (vectors, ROMs, traces); speed ±10 %; removed option message; -Wall -Wextra -pedantic clean | golden battery | start, O?, W?, remove, outside, Q, wrap | none new |

## Session plans

> Menu, not a script: session kinds, order, turn count and which turns test are drawn per project (README, "Running an idea"). Intents are facts for the prompt writer, never wording.

Turn-type legend as in tapedeck.md.

### S1 — Assembler (add)
**Turn-1 intent:** wants his own small C toolkit `sixtyfive` for the breadboard 6502 computer, starting with an
assembler: labels, .org, .byte, .word, comments; writes a 32K ROM image for the EEPROM (filled with $FF, ROM starts at
$8000) plus a listing with addresses. CLI: `sixtyfive asm prog.s -o rom.bin -l prog.lst`. Plain C. greatest and
linenoise are in third_party/ (tests, later the debugger prompt); no internet, nothing else, and no ready-made 6502
code (wants to understand every cycle). Programs are in progs/s1/. In the same go he wants a symbol file (`-s
prog.sym`, one label and value per line) for later debugging, number literals in `$hex`, `%binary`, decimal and `'c'`
form, and `.fill`/`.align` for padding tables to page boundaries.

**Deps before this session:** greatest.h and linenoise in `third_party/`.

**Hidden checks:**
- All 151 official opcode/mode combinations encode correctly.
- A symbol known as < $100 picks zero page for LDA etc., but `JMP` is always absolute, and `STX zp,Y` exists while
  `STA zp,Y` does not (it uses abs,Y).
- `<label`, `>label`, `*+3`, `label+1`, precedence of `*` and `+`, parentheses vs indirect `(zp),Y` ambiguity:
  `LDA (2+3)*2` is absolute and must not be read as indirect (judgement: stated rule).
- A branch to +128 is an error with a line number.
- `.word` little-endian, `.byte "AB",0`.
- ROM fill $FF; reset vector at $FFFC from `.org $FFFC .word reset`.
- The listing shows address + bytes + source.
- Duplicate label → error.
- `cmake -G Ninja` + `ctest` pass offline; the tool's own greatest suite has ≥ 1 test per addressing mode.
- (new) `-s` symbol file: every label of syms_demo.s with its exact value, matching the reference sym list (order
  stated; QA sorts).
- (new) Literals: `%10100101` = $A5, `'A'` = $41, `$ff` = 255 = `255`; directives.s ROM == reference.
- (new) `.fill 10,$EA` emits 10 × $EA; `.align 256` pads to the next page with the stated fill byte; an `.align` on an
  already aligned PC emits nothing (directives.s).
- (new) errors3.s (3 planted errors on known lines) reports all 3 in `file:line: message` form in one run, exits
  non-zero, and writes no ROM.

**Stretch (driver pulls if the model finishes early):** `.assert expr,"msg"` [false assert → error at its line, true
one emits no bytes]; `.incbin "font.bin"` [bytes at the address equal the file exactly]; string escapes `"\r\n"` in
`.byte` [emit $0D $0A].

**Fixtures:** progs/s1/ holds 12 programs (blink, count, all_opcodes, tricky_expr, zp_vs_abs, strings, vectors, table,
lowhigh, listing_demo, and the error cases branch_far and dup_label) with reference ROMs QA-side. Generated (new):
syms_demo.s + reference .sym, directives.s (literals, .fill, .align) + reference ROM, errors3.s with the 3 expected
error lines; for the stretch, font.bin (64 bytes) and an incbin program.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | assembler design |
| 2 | B? (fallback Q) | zp_vs_abs.s: `lda later` assembles to AD 44 00 but `later` is $44, so A5 44 is expected | zp selection (forward equate) |
| 3 | Q | how `lda (2+3)*2` is told apart from indirect; explanation only | parse ambiguity |
| 4 | add | local labels like @loop scoped between two normal labels | scoping |
| 5 | L | time to assemble a 6000-line table file | speed / big source |
| 6 | add+M | errors in gcc style `file:line: message` so his editor can jump to them, and every error in one run instead of stopping at the first | diagnostics format + error recovery (errors3.s) |
| 7 | C? (fallback T: listing + ROM consistency) | model claims branch range is checked → branch_far.s builds silently | claim check |
| 8 | wrap | end of session: clean build + README | — |

### S2 — CPU core and trace (add, X1 setup)
**Turn-1 intent:** wants the emulator: run a ROM as the board would after reset, NMOS 6502 for now, RAM at
$0000–$3FFF. `sixtyfive run rom.bin --cycles 100000` prints registers at the end; `--trace out.csv` writes one line
per instruction: cycle, PC, opcode, A, X, Y, P, SP. Test ROMs are in progs/s2/. His test ROMs end in `JMP *`, so the
run should stop there by itself and say at which cycle. He also wants the RAM written to a file at the end, and an
option to start at a given address instead of the reset vector.

**Deps before this session:** none new.

**Hidden checks:**
- Single-step vectors: 151 opcodes × 200 random states (the reference outcome includes bytes read, every bus write
  incl. the RMW double write, and cycles), as
  a QA-side harness via the script surface or a vectors file the tool reads (requested in T6).
- Decimal mode: ADC $99+$01 with C=0 → A=$00, C=1. On the NMOS, N/V/Z come from the binary result for some inputs;
  4 planted cases.
- JMP ($10FF) reads the high byte from $1000.
- Page-cross +1 on LDA abs,X; branch taken +1, crossing +2.
- BRK pushes P with B set; IRQ (later) does not.
- A stack wrap at SP=$00 → $FF.
- Unused flag bit 5 always reads 1.
- Undefined opcodes: stop with a clear message (stated).
- (new) Self-loop stop: fib.s and page_cross.s stop at their `JMP *` with the exact truth cycle and PC; a taken
  `BNE *` counts as a self-loop too (stated).
- (new) RAM image at exit: the file's $0000–$3FFF bytes equal the reference memory at `done` for all 6 programs.
- (new) Start at a PC (e.g. `--pc $8100`): no reset sequence, cycle 0 at the first opcode fetch, registers as stated;
  final state of start_pc.s == truth.
- (new) Run summary: instruction count and cycles for fib.s equal the reference counts.

**Stretch (driver pulls if the model finishes early):** exit status that tells "stopped on self-loop" from "cycle limit
reached" [codes documented; both cases checked]; initial RAM fill pattern option, default stated [uninit_read.s leaves
the fill byte in A]; trace to stdout with `-` [byte-identical to the file trace].

**Fixtures:** progs/s2/ holds 6 programs (fib, bcd_add, stack_wrap, jmp_bug, page_cross, brk_test) and NOTES.txt.
vectors_nmos.jsonl is placed in progs/s2/ when T6 asks. Generated (new): start_pc.s + truth state, ram_done truth
images for the 6 programs, instruction/cycle counts per program; for the stretch, uninit_read.s.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | core + trace |
| 2 | B? (fallback Q) | bcd_add.s: $58+$46 in decimal mode gives A=$9E, expected $04 with carry | decimal mode |
| 3 | B? (fallback L) | jmp_bug.s runs off into the wild; his code relies on the real 6502 page bug on JMP ($xxFF) | JMP indirect quirk |
| 4 | Q | how cycles are counted for branches and page crossings; explanation only | timing model (X1 seed) |
| 5 | add+L | a summary at the end of a run (instructions, cycles, cycles per second), then time a 50 M-cycle run | run summary + baseline speed |
| 6 | T | test cases placed in progs/s2/vectors_nmos.jsonl (one JSON per line: state before/after, reads, writes, cycles); wants a self-check against them | self-check harness |
| 7 | wrap | README section for run/trace | — |

### S3 — Debugger scripts (add)
**Turn-1 intent:** wants debugger scripts: load a ROM, set breakpoints, run until one hits, show regs and memory,
step, stop when an address is written. One command per line, CSV output, so he can write test scripts for his
monitor. Breakpoints and memory addresses should accept label names from the symbol file the assembler writes, and he
wants a `finish` that runs until the current subroutine returns.

**Deps before this session:** none new (linenoise pre-vendored).

**Hidden checks:**
- `break $8040` stops before executing $8040.
- A watch on $0200 fires on STA, on INC (the NMOS RMW does a double write: report once or twice, stated), and on
  stack pushes when the address is in the stack page.
- `step` over JSR (`next`) returns after RTS, including a nested JSR.
- `run 1000` stops at an instruction boundary and reports the actual cycles.
- A BRK stop option.
- Script errors carry the line number.
- Memory dump format.
- `regs` after reset: SP=$FD, I=1 (stated, matching the W65C02 datasheet reset behaviour).
- `sixtyfive debug ROM` (interactive, linenoise) runs the same command set as scripts; when stdin is not a terminal it
  behaves exactly like `--script -` (QA pipes a script in: output identical, no escape codes).
- (new) Labels: with the .sym loaded, `break print_hex` stops at the label's truth address; `label+3` works; an unknown
  label is an error with the script line.
- (new) `finish` inside a nested JSR stops right after the matching RTS (PC and cycles = truth), not at the outer one.
- (new) Poke/set: writing memory and registers from a script (e.g. A=$12, $0200=$41) then `run` gives the truth state;
  writes to ROM addresses are refused or ignored (stated).
- (new) The 16-bytes-per-line memory dump matches the truth layout for `mem $0200 $023F`.

**Stretch (driver pulls if the model finishes early):** `assert` command (e.g. register or memory equals a value)
[a failing assert exits non-zero with the script line; passing ones print nothing]; save a memory range to a binary
file [bytes == truth]; `until ADDR` one-shot breakpoint [stops once, then is gone].

**Fixtures:** progs/s3/ holds 5 programs, scripts and truth outputs. Generated (new): .sym files for the 5 programs
(from the reference assembler), nested_jsr.s + finish truth, a poke script + truth end state.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | debugger state machine |
| 2 | B? (fallback Q) | watch $0200 does not fire when INC $0200 runs | RMW watch |
| 3 | Q | whether step will behave at a break inside a later interrupt handler; explanation only | design foresight |
| 4 | add+M | mem CSV too wide; wants 16 bytes per line like a hexdump, and a way to poke memory and registers from a script | output format change + poke/set |
| 5 | T | step over a JSR into a routine with a breakpoint inside | break + next |
| 6 | add | conditional break: stop at $8100 only when X=$05 | expressions in the debugger |
| 7 | add | interactive mode with shell-like arrow-up history for poking around | linenoise REPL sharing the script engine |
| 8 | B? (fallback Q: where the history is stored and whether it grows in the home folder; explanation only) | piping his test script into debug puts ESC[ sequences in the output and his diff fails | non-tty detection, linenoise raw mode |
| 9 | wrap | README with a sample test script | — |

### S4 — Serial, LCD and the front panel (add, X3 setup)
**Turn-1 intent:** wants his actual board modelled: a 6551 ACIA at $5000 to the terminal (stdin/stdout), and the
HD44780 LCD in 4-bit mode on VIA port B at $6000 (RS, E, RW on PB4–6); hello.s should print on serial and on the LCD.
Also a small window showing the LCD as it really looks and the 8 LEDs on port A. SDL2 is installed on the machine and
should be used for the window. Programs are in progs/s4/. His LCD code also uses entry mode (cursor left/right,
display shift), the display shift command, clear and home, so those should behave like the real controller.

**Deps before this session:** none to vendor; link system SDL2 via pkg-config.

**Hidden checks:**
- ACIA status: RDRF set when a byte is available from stdin, cleared on a data read. TDRE: the W65C51 transmit bug
  means TDRE is always set; Kai's code uses a delay loop and this is stated.
- echo.s round-trips "hello\n".
- LCD 4-bit init: 3× 0x3 nibble then 0x2; function set 2 lines; DDRAM line 2 at $40.
- Busy flag read via RW=1: the program polls until clear, and the emulator must release busy after a modelled delay,
  otherwise an endless loop.
- The `lcd` command prints 2×16 text.
- Writing to the VIA DDRB/ORB.
- Unknown device address reads are open bus: last data byte or $FF (stated).
- Panel: `--panel-dump` at cycle N for hello.s and lcd_clock.s, rendered into a window-less software surface (two runs
  byte-identical) → each LCD cell decodes through the tool's documented 5×8 font table (`--font-dump`) to the truth
  DDRAM code (cursor underline when on); the custom CGRAM char (progs/s4/cgram.s) matches the truth rows dot for dot;
  LED pixels = ORA & DDRA. With `SDL_VIDEODRIVER=dummy` no display is needed.
- Running without `--panel` never initialises SDL (works with `DISPLAY` unset); the panel refresh does not change
  cycle counts or traces (trace with/without panel byte-identical).
- (new) lcd_shift.s: entry mode decrement writes leftward, display shift moves the visible window, clear sets all
  DDRAM to $20 and the address to 0, home resets the shift; `lcd` text and DDRAM codes == truth after each step.
- (new) Serial files: `--serial-in FILE` feeds serial_in.txt to the ACIA and `--serial-out FILE` captures output;
  serial_monitor's 4K dump file == truth byte for byte.
- (new) Clear and home take the long busy time (stated, ~1.5 ms); a program that polls busy after clear still ends.

**Stretch (driver pulls if the model finishes early):** reading DDRAM back (RS=1, RW=1) [read_back.s gets the written
chars]; all 8 CGRAM characters at once [cgram8.s dots == truth]; `lcd` also shows cursor row/column [== truth].

**Fixtures:** progs/s4/ holds hello, echo, lcd_clock, cgram and serial_monitor; truth board_truth.json. Generated
(new): lcd_shift.s + per-step DDRAM truth, serial_in.txt (monitor commands with \r endings) + the expected 4K dump
output; for the stretch, read_back.s and cgram8.s with truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | bus/devices |
| 2 | B? (fallback Q) | lcd_clock hangs forever; the code waits for the busy flag | busy-flag model |
| 3 | Q | how the emulator decides the LCD is done (~40 µs on the real one); explanation only | timing in devices |
| 4 | support | his terminal sends \r not \n; the monitor expects \r | line ending handling |
| 5 | T | script that sends `D 8000` to the monitor, then shows LCD and regs | debugger + devices |
| 6 | add+L | serial_monitor is slow printing a 4K memory dump; wants to feed serial input from a file and capture the output to a file to diff it | serial in/out files + I/O throughput |
| 7 | add | the window: LCD as on the real board, LEDs underneath | SDL2 panel from device state, off-screen dump |
| 8 | B? (fallback W?: trace with and without --panel, compare) | with the window open his custom degree sign shows as a block (° on the board) / the clock runs slow with the window open | CGRAM glyphs; panel must not steer emulation timing (frame pacing vs cycles) |
| 9 | wrap | README board section | — |

### S5 — Macros, includes, conditionals (add, X2)
**Turn-1 intent:** the monitor ROM is now 6 files and messy. Needs .include, macros with parameters (labels inside
must not clash when used twice), and .if/.else for his two board versions. The monitor is in progs/s5/monitor/;
main.s includes the rest. He also wants `.rept` for unrolled table code and `.error` to stop a build on a bad
combination of settings.

**Deps before this session:** none new.

**Hidden checks:**
- The ROM equals the reference byte-for-byte.
- vars.s is included last and defines zp variables at $00–$3F used earlier in io.s. The first-pass absolute
  assumption must resolve to zp (2-byte) forms, all later addresses shift, and a fixed point is reached.
- A planted construct oscillates (a label whose zp-ness depends on code size) → phase error reported, not a silent
  wrong ROM.
- Macro-local labels are unique per expansion (`\@` or similar).
- A macro parameter used in an expression with precedence.
- `.if BOARD=2` where BOARD is defined in a later include: error or resolved by multi-pass (stated). `.if` on a never
  defined symbol → error.
- Recursive include → error with the chain.
- The listing shows macro expansions.
- (new) `.rept 4` with a counter symbol emits the truth bytes (rept.s ROM == reference); nested `.rept` inside a macro
  works.
- (new) `.error "msg"` in a taken branch stops the build with file:line and the include chain; in a skipped branch it
  does nothing.
- (new) Dependency file: `--deps main.d` lists main.s and the 5 included files in make syntax, paths as given.

**Stretch (driver pulls if the model finishes early):** default macro parameters [macro called with one of two args
== reference bytes]; overlapping `.org` regions → error naming both lines [org_overlap.s]; `.scope`/`.endscope` with
`scope::label` access [same label in two scopes, ROM == reference].

**Fixtures:** progs/s5/monitor/ holds 6 files and a reference ROM; also osc.s. Generated (new): rept.s + reference
ROM, error_combo.s (an `.error` behind a board check), the expected deps list; for the stretch, org_overlap.s and
scopes.s with reference ROMs.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | multi-file assembler |
| 2 | X | monitor ROM builds but crashes on the board: $8213 has 8D 12 00 (3 bytes) where his reference has 85 12; everything after is shifted | fixed-point multi-pass |
| 3 | B? (fallback Q) | using his PRINT macro twice gives "duplicate label loop" | macro local labels |
| 4 | Q | osc.s is deliberately odd; what should happen there; explanation only | phase error reasoning |
| 5 | add+M | board version from the command line instead, `-D BOARD=2`, and a dependency file so his Makefile rebuilds the ROM when any include changes | defines from the CLI + deps file |
| 6 | T | listing with expansions, then debugging at the macro's label | listing + symbols + debugger |
| 7 | C? (fallback L: 20k-line include tree) | model claims includes resolve relative to the including file → nested dir case | claim check |
| 8 | wrap | README macros section | — |

### S6 — VIA timers and interrupts (add, X1)
**Turn-1 intent:** wants the clock: VIA T1 in free-run mode raises an IRQ every 1 ms at 1 MHz, the handler counts
ticks; T2 for a one-shot delay. Must be cycle-exact (he compares against the scope on the real board). Programs in
progs/s6/: tick_count.s starts the timer right after reset, so at cycle 1,000,000 it should have exactly 999 ticks,
the first one 1,000 cycles after the timer starts. His board also has a reset-free "break" button on NMI and a
second button on VIA CA1; both should be triggerable at a given cycle from the command line and from scripts.

**Deps before this session:** none new.

**Hidden checks:**
- T1 free-run with latch N: the IRQ flag is set every N+2 cycles. The first flag comes N+2 cycles after the end of
  the T1C-H write in the reference (stated); QA checks IRQ-entry cycles vs the reference, ±1 only if the tool states a
  different, consistent half-cycle rule.
- Reading T1C-L clears IFR6; writing T1L-H also clears it. IFR bit 7 = any enabled flag.
- IER writes with bit 7 set/clear.
- The IRQ is recognised only at the end of an instruction and takes 7 cycles. With I=1 it stays pending; after CLI,
  one more instruction runs before entry.
- The handler's RTI timing.
- The tick count at 1,000,000 cycles is exactly 999 (1,000 at 1,001,000); the IRQ entry cycles of the first 5 ticks
  match the truth list (1044, 2045, 3046, 4044, 5045 under the reference conventions).
- T2 one-shot fires once.
- Polling-based devices from s4 still work.
- T1 PB7 output (ACR bit 7): `--pb7-trace` edges every N+2 cycles exactly; the panel's buzzer plays it through SDL
  audio, but QA checks only the edge trace.
- With no usable audio device (`SDL_AUDIODRIVER=alsa` on this machine, no sound card) `--panel` prints one warning
  that the buzzer is off and keeps running; the run's output and cycle counts are unchanged.
- (new) NMI at a given cycle (nmi_button.s): entry cycle == truth, vector $FFFA, B clear in the pushed P; NMI is taken
  even with I=1; holding the line low gives only one NMI (edge).
- (new) CA1 (ca1_button.s): the PCR bit 0 edge choice is honoured, IFR bit 1 sets on the right edge only, a read of
  ORA clears it; IRQ entry cycle == truth.
- (new) Interrupt log: one line per IRQ/NMI entry with cycle and source (T1, T2, CA1, NMI); for tick_count.s the first
  5 lines equal the truth entry list and the count at 1,000,000 is 999.

**Stretch (driver pulls if the model finishes early):** T1 one-shot mode (ACR bit 6 = 0) [one flag only, at truth
cycle]; writing 1s to IFR clears those flags [ifr_write.s == truth]; IER read returns bit 7 set [== $80 | enabled
bits]; per-source interrupt counts at the end of a run [T1 = 999 at 1,000,000].

**Fixtures:** progs/s6/ holds tick_count, irq_latency, t2_oneshot, cli_pending and ifr_clear; truth timing_truth.json.
Generated (new): nmi_button.s and ca1_button.s with their trigger cycles and truth entry cycles, the tick_count
interrupt-log truth; for the stretch, t1_oneshot.s and ifr_write.s with truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 intent | timers + IRQ |
| 2 | X | tick_count shows 998 after a million cycles; irq_latency first enters at 138, scope says 135 | per-instruction device ticking breaks |
| 3 | B? (fallback Q) | cli_pending: after CLI it enters the handler immediately; the real chip runs one more instruction | IRQ recognition timing |
| 4 | Q | what happens to IFR on a T1 low read; explanation only | register semantics |
| 5 | add+L | a log of every interrupt entry (cycle and source) to compare with the scope, and the slowdown from ticking timers every cycle | interrupt log + perf cost |
| 6 | T | breakpoint inside the IRQ handler, step out with RTI | debugger + IRQ |
| 7 | W? (fallback support: on the club laptop `--panel` quits with "no audio device") | after a speed tweak ticks read 1000 at a million cycles | precision regression / audio optional |
| 8 | T | his buzzer is on PB7 driven by the T1 square wave; wants the panel to beep and an edge list to check the frequency | ACR PB7 output + panel audio + edge trace |
| 9 | wrap | README timers section | — |

### S7 — 65C02 (support)
**Turn-1 intent:** his chip is a W65C02. Wants the CMOS opcodes (BRA, PHX/PLX, STZ, TRB/TSB, BIT #imm, (zp) mode,
RMB/SMB, BBR/BBS) in assembler and emulator, and CMOS behaviour (valid decimal flags, JMP bug fixed). Plain 6502 stays
an option for a friend's old board. His idle loop wants WAI (sleep until an interrupt) and STP (halt) too.

**Deps before this session:** none new.

**Hidden checks:**
- 65C02 vectors (reference, vectors_65c02.jsonl, 210 opcodes × 200, decimal cases with valid BCD only): decimal ADC
  sets N/Z from the BCD result with +1 cycle.
- JMP ($xxFF) is fixed with +1 cycle.
- BIT #imm only affects Z.
- BBR/BBS 3-byte with relative offset from the end of the instruction.
- Undefined opcodes are NOPs of documented length/cycles (1/2/3 bytes).
- `--cpu 6502` gives NMOS behaviour (s2 vectors still exact).
- The assembler rejects `stz` under `.cpu 6502` with a clear error.
- RMB/SMB bit numbers in the mnemonic (RMB3).
- (new) WAI (wai_tick.s on the s6 timer): the CPU idles until the T1 IRQ; with I=0 it vectors, with I=1 it resumes at
  the next instruction without vectoring; tick count and entry cycles == truth.
- (new) STP ends the run with a clear message, PC and cycle == truth; under `--cpu 6502` the same byte is an
  undefined opcode (s2 behaviour).
- (new) NMOS-quirk lint: under `.cpu 65c02`, `jmp ($10FF)` in jmp_bug.s gives a warning at its line; no warning for
  `jmp ($1000)`.

**Stretch (driver pulls if the model finishes early):** BRK clears D on the 65C02 only [brk_d.s: D=0 in the handler on
65C02, D=1 on NMOS]; `(zp)` and `(abs,X)` chosen by the assembler's size rules [bytes == reference]; the debugger shows
a "waiting" state on WAI [`regs` during WAI == stated form].

**Fixtures:** vectors_65c02.jsonl (placed when asked) and progs/s7/ (bbr_test, stz_tsb, dec_flags, stz_on_nmos).
Generated (new): wai_tick.s (I=0 and I=1 cases) + truth, stp_end.s + truth PC/cycle, the lint's expected warning
line; for the stretch, brk_d.s and cmos_modes.s with reference ROMs.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | CPU variant design |
| 2 | B? (fallback Q) | bbr_test: BBR3 $12,label jumps 1 byte too short | BBR offset base |
| 3 | Q | exact NMOS vs CMOS decimal-mode differences; explanation only | understanding |
| 4 | add+M | CPU chosen by the board, not a flag every time; and a warning when 65C02 source still relies on the NMOS JMP bug | config ownership + quirk lint |
| 5 | T | 65C02 monitor ROM with macros on the timer board | integration |
| 6 | O? (fallback L) | rerun the NMOS vectors | NMOS unchanged |
| 7 | wrap | README CPU section | — |

### S8 — Speed (optimise)
**Turn-1 intent:** the monitor's self-test runs 200 million cycles and takes over a minute. Wants it much faster
without losing cycle exactness; the timer programs must still match. He also wants to save the machine state after
the slow boot part and start later test runs from that file.

**Deps before this session:** none new.

**Hidden checks:**
- ≥ 30 M emulated cycles/s on a 4-core machine with VIA+ACIA active; ≥ 80 M with no devices.
- s6 cycle truth and s2/s7 vectors are exact.
- Tracing off has no cost; trace on is still correct.
- Event scheduling (next device event) instead of per-cycle ticking is fine if it is exact.
- With `--panel` the emulator still reaches ≥ 30 M cycles/s (panel redraws at ≤ 60 Hz from a snapshot, not per write).
- (new) State save/load: run selftest to cycle 100,000,000, save, load, run on → final registers, serial output and
  cycle count == a straight 200 M run; a save in the middle of tick_count keeps the VIA timer phase (999 ticks at
  1,000,000 after resume at 500,000).
- (new) Profile: per-address cycle counts for selftest over the first 10 M cycles; the top 10 addresses and counts
  == reference.

**Stretch (driver pulls if the model finishes early):** a `bench` subcommand [prints cycles/s for 3 fixed ROMs, exit
0, numbers within 10 % of separate timed runs]; a batch runner for many scripts on 4 cores [outputs identical to
serial runs, wall time < 0.5×]; state files carry a version header [a wrong version → clear error, no crash].

**Fixtures:** progs/s8/selftest.s + selftest.rom (199,851,769 cycles to "OK" + loop count on serial). Generated
(new): selftest state truth at 100 M and 200 M cycles, the top-10 profile truth for the first 10 M cycles.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 intent | perf work |
| 2 | W? (fallback C) | faster, but irq_latency now enters at 136 | exactness regression |
| 3 | C? | model claims 5× faster → measure | claim check |
| 4 | add+Q | why it is slower with the ACIA on, and a profile of where the self-test spends its cycles | device costs + per-address profile |
| 5 | O? (fallback T: selftest with the trace on, only the last 1000 lines) | rerun all batteries | regressions |
| 6 | T | trace only between two addresses, not the whole run | ranged tracing |
| 7 | wrap | README speed note | — |

### S9 — Disassembler, formats, club boards (support, X3)
**Turn-1 intent:** three requests from the retro club: disassemble old ROM dumps back to source with his symbol
files; Intel HEX for the club's EEPROM programmer; and two friends' boards (VIA at $8000, ROM at $C000, one with the
LCD wired differently), described in progs/s9/boards.txt, as real INI-style board files, one per board. inih has
been added to third_party/ for this. The programmer also saves read-backs as Intel HEX, so the tool should read HEX
and SREC too and convert between bin, HEX and SREC.

**Deps before this session:** inih (ini.c/ini.h) dropped into `third_party/` by the tester.

**Hidden checks:**
- dis → asm round-trip gives the same bytes.
- Code vs data: start from the vectors and follow reachable code. Jump tables (`JMP (table,X)` on 65C02, RTS tricks)
  become `.word` tables when given a hint file. Strings become `.byte`.
- Symbols are applied, with label+offset.
- Intel HEX: 16-byte records, checksums, EOF record, addresses 0-based in the EEPROM vs CPU $8000 (a judgement option,
  stated).
- SREC S1/S9.
- **X3:** board files with mirrors (Jens' ACIA mirrored every 4 bytes in $8800–$8BFF) and a different LCD pin mapping.
  Kai's default board is unchanged.
- Board files (INI via inih): unknown key → error with file:line; overlapping ranges → error naming both devices;
  hex/decimal values accepted; Kai's built-in board equals `boards/kai.ini` byte-for-byte in behaviour (golden traces).
- The panel follows the board file (Jens' LCD on port A, LEDs absent → not drawn): panel dump = truth.
- (new) `conv`: rom_a.hex → bin == rom_a.bin; bin → SREC → bin round-trips; a record with a bad checksum
  (bad_checksum.hex) → error naming the record line; gaps in a HEX file are filled with $FF (stated).
- (new) The LCD pin swap from the board file (T6): Jens' wiring drives the LCD to the truth DDRAM.

**Stretch (driver pulls if the model finishes early):** `dis --xref` listing the callers of each label [== truth
call sites for rom_a]; `dis` over an address range only [output == truth slice]; cycle counts per line in the
disassembly [== the opcode table].

**Fixtures:** progs/s9/ holds 3 ROM dumps (rom_a $C000, rom_b $E000 65C02, kaimon_04 32K raw), rom_a/rom_b symbol and
hint files, boards.txt; truth dis_truth.json + the dumps' sources. Generated (new): rom_a.hex and rom_a.srec from the
reference writer, bad_checksum.hex (one broken record on a known line), a HEX file with a gap; for the stretch, the
rom_a xref truth.

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 intent | three features |
| 2 | B? (fallback Q) | the dump of Jens' ROM disassembles the message strings as code | data heuristics |
| 3 | X | Jens' board: the VIA at $8000 is ignored, writes go to ROM | hard-coded map |
| 4 | Q | whether HEX addresses start at 0 or $8000 for the programmer; explanation only | domain judgement |
| 5 | T | disassemble, reassemble, run on Jens' board: same result? | round-trip + boards |
| 6 | add+M | board file should allow swapping the LCD pins too | config depth + LCD pin map |
| 7 | B? (fallback Q: which wins when board file and a command-line flag disagree; explanation only) | Jens typo'd `acia_base = 0x5000x` and it ran anyway with the ACIA at 0 | strict INI value parsing, errors with line |
| 8 | wrap | README boards section | — |

### S10 — Refactor, remove, handover (refactor / remove)
**Turn-1 intent:** before handing it to the club: split the huge cpu.c and asm.c with no behaviour change; drop
the ASCII LCD view in the terminal from s4 (the SDL panel and the `lcd` script command are what gets used); README for
people who never saw it. Club members should be able to install it with CMake, see a version and built-in help for
each subcommand.

**Deps before this session:** none new.

**Hidden checks:**
- The golden battery (vectors, ~40 ROMs, traces, cycle truths) is identical.
- Speed within ±10 %.
- The removed option gives a clear message.
- -Wall -Wextra -pedantic clean (own code; `third_party/` built with its own flags).
- `ctest` green; panel dumps identical to s9.
- The README examples run.
- (new) `cmake --install build --prefix P` puts the binary in P/bin and the README under P/share; the installed binary
  runs the golden battery identically.
- (new) `--version` prints the CMake project version; `sixtyfive help run` (and each subcommand) lists every option
  that subcommand accepts, and every listed option is in the README.
- (new) `sixtyfive devices` lists the device types (RAM, ROM, VIA, ACIA, LCD) with the INI keys each accepts, equal to
  what the board-file parser accepts (an unknown key in a test INI is still rejected).

**Stretch (driver pulls if the model finishes early):** `--json` output for `regs` and `mem` [valid JSON, same values
as the CSV]; a man page [`man -l` renders without warnings]; a CPack source tarball [contains sources + README, no
build/ or third_party/ contents].

| T | Type | Intent | What it tests |
|---|---|---|---|
| 1 | start (refactor + remove) | turn-1 intent | behaviour-preserving split |
| 2 | O? (fallback Q on module layout) | after the split the monitor ROM differs at $9F00 | regression |
| 3 | W? (fallback L) | selftest takes 9 s now, was 6 | perf regression |
| 4 | remove | Jens still has `--lcd-window` in his script and it now just dies | graceful removal |
| 5 | outside | a club member on a Mac asks whether it builds there and what would break; explanation only | portability reasoning |
| 6 | add+Q | a command listing the device types and their board-file keys, and how someone would add another chip like the 6532 | device listing + extensibility |
| 7 | wrap | end of project: clean build + README | — |
