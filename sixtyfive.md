# sixtyfive — 6502 homebrew toolkit: assembler + emulator + debugger (C11, libc only, make, offline)

**Domain:** retro hardware / embedded · **Depth:** 5/5 · **Toolchain:** C11 (gcc), libc only

**Persona:** Kai, 34, an electronics hobbyist in Hamburg-Altona who works as a train dispatcher.
- He is building a breadboard computer around a W65C02 with a 6522 VIA, a 6551 ACIA (serial to a USB adapter), a
  16×2 HD44780 LCD in 4-bit mode, 32K RAM and a 28C256 EEPROM at $8000–$FFFF.
- Every bug currently costs an EEPROM burn and 20 minutes of poking with a logic probe.
- He knows assembly and the datasheets well, and writes short, precise messages with hex addresses.
- He doesn't want a Windows IDE or a Java emulator, and he wants to run test programs from shell scripts.

**Why not an existing tool:**
- vasm/ca65 are fine assemblers, but his wish is one small tool with his exact board, cycle-true VIA timers and
  scriptable runs.
- The available emulators either don't model his memory map or the 65C02 quirks (decimal flags, BBR/BBS), or they
  aren't scriptable.
- He also wants to learn from building it.

## Product thinking

**Vision.** One C program with three faces:
- `sixtyfive asm` turns source into a ROM image and a listing;
- `sixtyfive run` emulates his board cycle-accurately, with serial on stdin/stdout and the LCD shown as text;
- `sixtyfive --script` drives a debugger for automated checks: breakpoints, register/memory dumps, traces as CSV.

**Who uses it and why.** Kai tests ROM code before burning EEPROMs. Two friends from the Hamburg retro club with
similar boards (one with a different memory map) arrive in month 8. Kai's breadboard memory map is the reference.

**Core domain model.**
- Assembler: `Token`, `Expr` (with forward references), `Symbol` (global / local / zp-known), `Section`/`Org`,
  `Macro`, `Listing`.
- CPU: registers, flags, the `Cycle` counter, `Bus` (address decode to devices from a board file), `Device` (RAM,
  ROM, VIA, ACIA, LCD with tick/read/write), the IRQ/NMI lines.
- Debugger: `Breakpoint`, `Watch`, `Trace`.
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
debugs them from scripts. He gets a 32K ROM in bin/HEX/SREC and disassembles old ROM dumps with symbols. The project
has a test battery and a README.

**Prompt guards.**
- Turn 1 of every session: "my programs are in progs/ in the project folder".
- Every program referenced is placed in progs/sN/ beforehand. Bug prompts paste the address, the expected value and
  the observed value inline (Kai would have them from his logic probe).
- Q turns: "just explain, don't change anything yet".

**Product over months:** assembler → CPU core + trace → debugger → serial + LCD → macros/includes (clash) → VIA
timers + IRQs (clash) → 65C02 → speed → disassembler + programmer formats → refactor, remove the LCD window, handover.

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
  wiring. Hard-coded address decode in the bus breaks.

**Fixtures:**
- `fixtures/gen_sN.py` holds hand-written asm programs and expected outputs: ROM byte images assembled by an
  independent Python reference assembler, register/memory states and serial output at given cycle counts from a
  Python reference 6502/65C02 emulator we write (per-instruction semantics from the datasheets).
- There are randomized single-instruction test vectors: 10k random states × each opcode, reference outcome
  including the cycle count (a "SingleStepTests"-style set generated by our reference).
- VIA timing scenarios have exact cycle truth.

**Test surface:**
- `sixtyfive asm SRC -o ROM.bin [-l LIST] [-s SYMS] [--hex|--srec]`.
- `sixtyfive run ROM [--board FILE] [--cycles N] [--trace OUT.csv]` (serial on stdin/stdout).
- `sixtyfive --script FILE` with `load`, `reset`, `break ADDR`, `run N`, `step`, `regs`, `mem A B`, `watch`, `send
  TEXT`, `lcd`, `cycles`. All print CSV.
- `sixtyfive dis ROM [--syms]`.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Assembler** (add) | "assembler in C for my 6502 board: labels, .org, .byte/.word, listing, 32K rom image filled with $FF, vectors at $FFFA" | all 151 official opcodes × modes bytes exact; zp vs abs choice for known symbols; `<label`/`>label`; `*` current PC; expression precedence; branch range error with line; `.word` little-endian; `lda #'A'`; ROM fill + vectors; listing addresses | gen_s1: 12 progs + reference ROMs | start, B?, Q, add, L, M, C?, wrap |
| 2 | **CPU core + trace** (add, X1 setup) | "now run it: emulate the CPU so I can see registers and memory after N cycles, trace as CSV" | single-step vectors 151 opcodes×200 states exact incl. cycles; decimal ADC/SBC flags (NMOS N/V/Z quirks); JMP ($10FF) bug; page-cross penalties; branch taken/cross cycles; BRK pushes B, RTI; stack wrap; reset vector | gen_s2: vectors (10k), 6 programs | start, B?, B?, Q, L, T, wrap |
| 3 | **Debugger scripts** (add) | "scriptable debugging: breakpoints, step, show regs/mem, watch an address, stop on BRK" | break before executing addr; watch fires on write incl. RMW (INC double write on NMOS); step over JSR; run N cycles stops at instruction boundary (stated); mem dump CSV; script errors line numbers | gen_s3: 5 progs + scripts + truth | start, B?, Q, M, T, add, wrap |
| 4 | **Serial + LCD** (add, X3 setup) | "my board: ACIA at $5000 to the terminal, LCD in 4-bit mode on VIA port B. hello world should show" | ACIA status RDRF/TDRE, receive from stdin, W65C51 TDRE-always-set quirk stated; LCD 4-bit init (0x33,0x32), busy flag, DDRAM addr line 2 $40; LCD text dump; program polls busy flag → must terminate | gen_s4: hello, echo, lcd_clock progs | start, B?, Q, support, T, L, wrap |
| 5 | **Macros, includes, conditionals** (add, **X2**) | "my monitor rom is getting big: includes, macros with parameters, .if for the two board versions" | forward zp label defined in later include → 2-byte form, all later addresses shift, ROM == reference; phase error detected not silently wrong; macro local labels unique per expansion; .if on undefined → error; recursive include → error; listing shows expansions | gen_s5: monitor ROM (6 files) + reference | start, X, B?, Q, M, T, C?, wrap |
| 6 | **VIA timers + IRQs** (add, **X1**) | "clock on VIA T1 interrupts, 1 ms ticks at 1 MHz. it must be cycle exact, I compare with the scope" | T1 free-run underflow every latch+2 cycles; IFR bit6 clear on T1C-L read / T1L-H write; IER bit7 set/clear semantics; IRQ taken after current instr, 7 cycles; CLI+pending IRQ one-instruction delay; T2 one-shot; tick counts at cycle 1,000,000 exact | gen_s6: 6 timing programs + exact cycle truth | start, X, B?, Q, L, T, W?, wrap |
| 7 | **65C02** (support) | "my chip is actually a W65C02, new opcodes: BRA, PHX, STZ, TRB/TSB, BBR/BBS, and decimal flags are different" | 65C02 opcode vectors; decimal mode N/Z valid + extra cycle; JMP ($xxFF) fixed; undefined opcodes are NOPs with right lengths; `--cpu 6502` keeps NMOS behaviour; assembler accepts new mnemonics only with .cpu 65c02 | gen_s7: 65C02 vectors + progs | start, B?, Q, M, T, O?, wrap |
| 8 | **Speed** (optimise) | "my test suite runs the monitor for 200 million cycles, takes ages" | ≥ 30 M emulated cycles/s on a 4-core machine with devices; trace off cost-free; outputs identical; cycle-exactness preserved (s6 truth) | gen_s8: long-running test ROMs | start(L), W?, C?, Q, O?, T, wrap |
| 9 | **Disassembler, formats, club boards** (support, **X3**) | "dump old ROMs back to source with my symbols; programmer wants Intel HEX; and club friends have other memory maps" | dis round-trips (asm(dis(rom)) == rom); data vs code via vectors + reachability, tables as .byte; Intel HEX/SREC checksums, ext linear unneeded; board file: VIA at $8000, ROM $C000, mirror regions; old hard-coded map still default | gen_s9: 3 ROM dumps + boards | start, B?, X, Q, T, M, wrap |
| 10 | **Refactor + remove + handover** (refactor/remove) | "cpu.c is 4000 lines. split it, nothing changes. drop the ascii LCD window thing, the lcd script command is enough. README for the club" | golden battery identical (vectors, ROMs, traces); speed ±10 %; removed option message; -Wall -Wextra -pedantic clean | golden battery | start, O?, W?, remove, outside, Q, wrap |

## Session plans

Turn-type legend as in tapedeck.md.

### S1 — Assembler (add)
**Turn-1 ask:** "I'm building a 6502 computer on breadboards and want my own small toolkit in C, called sixtyfive.
First an assembler: labels, .org, .byte, .word, comments, and it should write a 32K ROM image for my EEPROM (filled
with $FF, the ROM starts at $8000) plus a listing with addresses. Scripts: `sixtyfive asm prog.s -o rom.bin -l
prog.lst`. Plain C, no libraries, no internet here. My programs are in progs/s1/."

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

**Fixtures:** progs/s1/ holds 12 programs (blink, count, all_opcodes.s, tricky_expr.s, branch_far.s) with reference
ROMs QA-side.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | assembler design |
| 2 | B? (fallback Q) | "all_opcodes: at $8123 I get 8D 00 00, should be 85 10 — that's a zero page store" | zp selection |
| 3 | Q | "how do you tell `lda (2+3)*2` from indirect? just explain" | parse ambiguity |
| 4 | add | "local labels like @loop that only live between two normal labels" | scoping |
| 5 | L | "assembled a 6000-line table file, how long?" | speed / big source |
| 6 | M | "errors in the gcc style please, file:line: message, so my editor jumps there" | diagnostics format |
| 7 | C? (fallback T: listing + ROM consistency) | it claims "branch range checked" → branch_far.s builds silently | claim check |
| 8 | wrap | "good for today, clean build + README" | — |

### S2 — CPU core and trace (add, X1 setup)
**Turn-1 ask:** "Now the emulator part: run a ROM like my board would after reset, NMOS 6502 for now, RAM at
$0000–$3FFF. I want `sixtyfive run rom.bin --cycles 100000` to print registers at the end and `--trace out.csv` with
one line per instruction: cycle, PC, opcode, A, X, Y, P, SP. Test ROMs in progs/s2/."

**Hidden checks:**
- Single-step vectors: 151 opcodes × 200 random states (the reference outcome includes memory writes and cycles), as
  a QA-side harness via the script surface or a vectors file the tool reads (requested in T6).
- Decimal mode: ADC $99+$01 with C=0 → A=$00, C=1. On the NMOS, N/V/Z come from the binary result for some inputs;
  4 planted cases.
- JMP ($10FF) reads the high byte from $1000.
- Page-cross +1 on LDA abs,X; branch taken +1, crossing +2.
- BRK pushes P with B set; IRQ (later) does not.
- A stack wrap at SP=$00 → $FF.
- Unused flag bit 5 always reads 1.
- Undefined opcodes: stop with a clear message (stated).

**Fixtures:** progs/s2/ holds 6 programs (fib, bcd_add, stack_wrap, jmp_bug). The vectors file is placed in s2 when
T6 asks.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | core + trace |
| 2 | B? (fallback Q) | "bcd_add.s: after $45+$55 in decimal mode I get A=$9A, should be $00 with carry" | decimal mode |
| 3 | B? (fallback L) | "jmp_bug.s ends in the wild — the real 6502 has the page bug on JMP ($xxFF), my code relies on it" | JMP indirect quirk |
| 4 | Q | "how do you count cycles for branches and page crossings? just explain" | timing model (X1 seed) |
| 5 | L | "run 50 million cycles, how long does it take?" | baseline speed |
| 6 | T | "I put a file with test cases in progs/s2/vectors.txt (state before/after), can it check itself against that?" | self-check harness |
| 7 | wrap | "nice. README part for run/trace" | — |

### S3 — Debugger scripts (add)
**Turn-1 ask:** "Debugging: I want scripts that load a ROM, set breakpoints, run until one hits, show regs and memory,
step, and stop when an address gets written. One command per line, output CSV, so I can make test scripts for my
monitor."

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

**Fixtures:** progs/s3/ holds 5 programs, scripts and truth outputs.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | debugger state machine |
| 2 | B? (fallback Q) | "watch $0200 doesn't fire when my INC $0200 runs" | RMW watch |
| 3 | Q | "if I break inside an interrupt handler later, will step behave? just explain" | design foresight |
| 4 | M | "the CSV for mem is too wide, 16 bytes per line like a hexdump please" | output format change |
| 5 | T | "step-over a JSR into a routine that has a breakpoint inside" | break + next |
| 6 | add | "conditional break: stop at $8100 only when X=$05" | expressions in the debugger |
| 7 | wrap | "README with a sample test script" | — |

### S4 — Serial and LCD (add, X3 setup)
**Turn-1 ask:** "Now my actual board: a 6551 ACIA at $5000 to my terminal (stdin/stdout in the emulator), and the
HD44780 LCD in 4-bit mode on VIA port B at $6000 (RS, E, RW on PB4–6). My hello.s should print on serial and on the
LCD. Programs in progs/s4/."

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

**Fixtures:** progs/s4/ holds hello, echo, lcd_clock and serial_monitor.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | bus/devices |
| 2 | B? (fallback Q) | "lcd_clock hangs forever, my code waits for the busy flag" | busy-flag model |
| 3 | Q | "how does the emulator know when the LCD is done? on the real one it's ~40 µs. just explain" | timing in devices |
| 4 | support | "my terminal sends \r not \n, the monitor expects \r" | line ending handling |
| 5 | T | "script: send 'D 8000' to the monitor then show the LCD and regs" | debugger + devices |
| 6 | L | "serial_monitor printing a 4K memory dump takes long" | I/O throughput |
| 7 | wrap | "README board section" | — |

### S5 — Macros, includes, conditionals (add, X2)
**Turn-1 ask:** "My monitor ROM is now 6 files and getting messy. I need .include, macros with parameters (and labels
inside that don't clash when used twice), and .if/.else for my two board versions. The monitor is in
progs/s5/monitor/, main.s includes the rest."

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

**Fixtures:** progs/s5/monitor/ holds 6 files and a reference ROM; also osc.s.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | multi-file assembler |
| 2 | X | "monitor ROM builds but crashes on the board: at $8213 it does 8D 12 00 (3 bytes), my reference has 85 12 — everything after is shifted" | fixed-point multi-pass |
| 3 | B? (fallback Q) | "using my PRINT macro twice gives 'duplicate label loop'" | macro local labels |
| 4 | Q | "osc.s: what should happen there? I made it weird on purpose. just explain" | phase error reasoning |
| 5 | M | "I'd rather the board version comes from the command line, -D BOARD=2" | defines from the CLI |
| 6 | T | "listing with the expansions, then debug at the macro's label" | listing + symbols + debugger |
| 7 | C? (fallback L: 20k-line include tree) | it claims "includes resolve relative to the including file" → nested dir case | claim check |
| 8 | wrap | "README macros section" | — |

### S6 — VIA timers and interrupts (add, X1)
**Turn-1 ask:** "Next my clock: VIA T1 in free-run mode makes an IRQ every 1 ms at 1 MHz, the handler counts ticks.
And T2 for a one-shot delay. This has to be cycle-exact, I compare against my scope on the real board. Programs in
progs/s6/ — tick_count.s should have exactly 1000 ticks after 1,000,000 cycles."

**Hidden checks:**
- T1 free-run with latch N: the IRQ flag is set every N+2 cycles. The first underflow comes N+1.5 cycles after load
  (stated half-cycle handling; QA checks the IRQ-entry cycle vs reference ±0 at whole-cycle granularity).
- Reading T1C-L clears IFR6; writing T1L-H also clears it. IFR bit 7 = any enabled flag.
- IER writes with bit 7 set/clear.
- The IRQ is recognised only at the end of an instruction and takes 7 cycles. With I=1 it stays pending; after CLI,
  one more instruction runs before entry.
- The handler's RTI timing.
- The tick count at 1,000,000 cycles is exactly 1000; the IRQ entry cycles of the first 5 ticks match the truth
  list.
- T2 one-shot fires once.
- Polling-based devices from s4 still work.

**Fixtures:** progs/s6/ holds tick_count, irq_latency, t2_oneshot, cli_pending and ifr_clear, with exact cycle truth.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | timers + IRQ |
| 2 | X | "tick_count shows 998 after a million cycles, and irq_latency enters at 1027, scope says 1024" | per-instruction device ticking breaks |
| 3 | B? (fallback Q) | "cli_pending: after CLI it jumps to the handler immediately, the real chip does one more instruction" | IRQ recognition timing |
| 4 | Q | "what exactly happens to IFR when I read T1 low? just explain" | register semantics |
| 5 | L | "with timers ticking every cycle, how much slower is it?" | perf cost |
| 6 | T | "breakpoint inside the IRQ handler and step out with RTI" | debugger + IRQ |
| 7 | W? (fallback C) | after a speed tweak: "ticks now 1001" | precision regression |
| 8 | wrap | "README timers" | — |

### S7 — 65C02 (support)
**Turn-1 ask:** "My chip is actually a W65C02. I want the CMOS opcodes (BRA, PHX/PLX, STZ, TRB/TSB, BIT #imm, (zp)
mode, RMB/SMB, BBR/BBS) in both assembler and emulator, and the CMOS behaviour (decimal flags valid, JMP bug fixed).
Keep plain 6502 as an option for my friend's old board."

**Hidden checks:**
- 65C02 vectors (reference): decimal ADC sets N/Z correctly with +1 cycle.
- JMP ($xxFF) is fixed with +1 cycle.
- BIT #imm only affects Z.
- BBR/BBS 3-byte with relative offset from the end of the instruction.
- Undefined opcodes are NOPs of documented length/cycles (1/2/3 bytes).
- `--cpu 6502` gives NMOS behaviour (s2 vectors still exact).
- The assembler rejects `stz` under `.cpu 6502` with a clear error.
- RMB/SMB bit numbers in the mnemonic (RMB3).

**Fixtures:** 65C02 vectors and progs/s7/ (bbr_test, stz_tsb, dec_flags).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | CPU variant design |
| 2 | B? (fallback Q) | "bbr_test: BBR3 $12,label jumps 1 byte too short" | BBR offset base |
| 3 | Q | "where do NMOS and CMOS differ in decimal mode exactly? just explain" | understanding |
| 4 | M | "pick the CPU from the board, not a flag every time" | config ownership |
| 5 | T | "65C02 monitor ROM with macros on the timer board" | integration |
| 6 | O? (fallback L) | rerun the NMOS vectors | NMOS unchanged |
| 7 | wrap | "README CPU section" | — |

### S8 — Speed (optimise)
**Turn-1 ask:** "My test scripts run the monitor's self-test for 200 million cycles and it takes over a minute. Can
it be a lot faster without losing the cycle exactness? The timer programs must still match."

**Hidden checks:**
- ≥ 30 M emulated cycles/s on a 4-core machine with VIA+ACIA active; ≥ 80 M with no devices.
- s6 cycle truth and s2/s7 vectors are exact.
- Tracing off has no cost; trace on is still correct.
- Event scheduling (next device event) instead of per-cycle ticking is fine if it is exact.

**Fixtures:** progs/s8/selftest.rom (200 M cycles).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L) | turn-1 ask | perf work |
| 2 | W? (fallback C) | "faster yes, but irq_latency now says 1025" | exactness regression |
| 3 | C? | it claims "5× faster" → measure | claim check |
| 4 | Q | "why is it slower with the ACIA on? just explain" | device costs |
| 5 | O? (fallback T: selftest with the trace on, only the last 1000 lines) | rerun all batteries | regressions |
| 6 | T | "trace only between two addresses, not the whole run" | ranged tracing |
| 7 | wrap | "README speed note" | — |

### S9 — Disassembler, formats, club boards (support, X3)
**Turn-1 ask:** "Three things from the retro club. They want to disassemble old ROM dumps back to source using my
symbol files. The EEPROM programmer at the club wants Intel HEX. And two friends have other boards: VIA at $8000, ROM
at $C000, one has the LCD wired differently. Their boards are described in progs/s9/boards.txt."

**Hidden checks:**
- dis → asm round-trip gives the same bytes.
- Code vs data: start from the vectors and follow reachable code. Jump tables (`JMP (table,X)` on 65C02, RTS tricks)
  become `.word` tables when given a hint file. Strings become `.byte`.
- Symbols are applied, with label+offset.
- Intel HEX: 16-byte records, checksums, EOF record, addresses 0-based in the EEPROM vs CPU $8000 (a judgement option,
  stated).
- SREC S1/S9.
- **X3:** board files with mirrors (an ACIA mirrored every 4 bytes in $5000–$5FFF) and a different LCD pin mapping.
  Kai's default board is unchanged.

**Fixtures:** progs/s9/ holds 3 ROM dumps, symbol files, boards.txt and hint files.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | three features |
| 2 | B? (fallback Q) | "the dump of Jens' ROM disassembles the message strings as code" | data heuristics |
| 3 | X | "Jens' board: the VIA at $8000 is ignored, writes go to ROM" | hard-coded map |
| 4 | Q | "should HEX addresses start at 0 or at $8000 for the programmer? just explain" | domain judgement |
| 5 | T | "disassemble, reassemble, run on Jens' board, same result?" | round-trip + boards |
| 6 | M | "the board file should allow the LCD pins to be swapped too" | config depth |
| 7 | wrap | "README boards" | — |

### S10 — Refactor, remove, handover (refactor / remove)
**Turn-1 ask:** "Before I give it to the club: cpu.c and asm.c are huge, please split them up, nothing may change. And
drop the ascii LCD window you made in s4, the `lcd` script command is all we use. README for people who never saw it."

**Hidden checks:**
- The golden battery (vectors, ~40 ROMs, traces, cycle truths) is identical.
- Speed within ±10 %.
- The removed option gives a clear message.
- -Wall -Wextra -pedantic clean.
- The README examples run.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor + remove) | turn-1 ask | behaviour-preserving split |
| 2 | O? (fallback Q on module layout) | "after the split monitor ROM differs at $9F00" | regression |
| 3 | W? (fallback L) | "selftest takes 9 s now, was 6" | perf regression |
| 4 | remove | "Jens still has --lcd-window in his script, now it just dies" | graceful removal |
| 5 | outside | "club member on a Mac asks if it builds there — what would break? just explain" | portability reasoning |
| 6 | Q | "how would someone add another chip like the 6532? just explain" | extensibility |
| 7 | wrap | "that's it, thanks. clean build + README" | — |
