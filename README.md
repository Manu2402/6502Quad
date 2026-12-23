# 6502Quad

*A tiny MOS6502 assembly program that moves a colored square around the screen*

![Assembly](https://img.shields.io/badge/Assembly-MOS6502-orange)
![License](https://img.shields.io/badge/license-MIT-blue)

## 🔎 overview/

6502Quad moves a single colored square around a fixed on-screen grid using nothing but raw 6502 assembly — no OS, no runtime, just registers, zero page, and memory-mapped I/O. It was a two-day academic exercise built to get hands-on with a real (if minimal) instruction set instead of just reading about one.

- **What it does:** reads directional input from a memory-mapped joypad register and moves a colored pixel up/down/left/right within screen bounds, clamping movement at the edges instead of wrapping.
- **Why:** a coursework assignment focused on low-level programming fundamentals.
- **What I learned:** how to reason in terms of registers and flags instead of named variables, how to lay out and document a zero-page ABI by hand, and how cheap bit tricks (masking, XOR, stack manipulation) can replace what would normally be several conditional branches in a higher-level language.
- **Status:** complete, single-file, no known open issues for its intended scope.

## 🕹️ functional/

### Quick start

**Requirements**

- `necro6502` assembler
- A 6502 emulator/environment exposing screen memory at `$0200` and joypad input at `$4000`

**Setup**

```bash
git clone https://github.com/Manu2402/6502Quad
cd 6502Quad
necro6502 quad.asm quad.bin
```
Load the resulting `quad.bin` into your 6502 emulator of choice.

No hosted playable build; run locally via an emulator as described above.

### Usage

- Arrow keys: Up / Down / Left / Right — moves the square one cell in the corresponding direction, clamped at the screen edges.

### Configuration

- Square color is set via the `COLOR` constant (`#$02`) at the top of `quad.asm`.
- Loop runs at roughly 1000 Hz.
- Screen/joypad base addresses (`$0200`, `$4000`) are hardcoded and can be changed at the top of the source if your target memory map differs.

### Tech stack

- 6502 assembly (MOS6502 instruction set, no illegal opcodes used)
- [`necro6502`](https://github.com/Manu2402/6502Quad) toolchain/assembler used for compilation
- Runs on any 6502 emulator that supports memory-mapped screen output and a joypad-style input register (Easy6502-style memory map)

## ⚙️ technical/

### Architecture

Single-file program ([`quad.asm`](quad.asm), `.ORG $8000`) built around a tight zero-page ABI:

| Address | Purpose |
|---|---|
| `$00` | temp scratch for the current position during boundary checks |
| `$fb` | color value mirrored into RAM |
| `$fc`/`$fd` | current position pointer (16-bit, little-endian) |
| `$fe`/`$ff` | previous position, used to restore state on an invalid move |

Screen memory is treated as a flat 256-byte buffer at `$0200`, addressed with a single 8-bit index held in `X` — effectively a 16×16 grid. A memory-mapped joypad register at `$4000` is polled every frame inside the main input loop, with each direction bit masked out individually (`UP_MASK`, `DOWN_MASK`, `LEFT_MASK`, `RIGHT_MASK`). Program flow ends with a standard 6502 vector table (`NMI` / `RESET` / `IRQ`) pointing at stub handlers, since no interrupts are actually used at runtime.

### Key algorithms & data structures

- **Position as a single byte:** rather than tracking row/column separately, the square's position is one index into the 256-byte screen buffer. Moving up/down is `±$10` (one full row of 16), moving left/right is `±1`.
- **Boundary detection via nibble masking:** vertical movement is validated by masking the new position against `MSN` (`#$f0`) and comparing it to the same mask — if the top nibble hits `$F0`, the move has run off the top or bottom edge.
- **Boundary detection via XOR:** horizontal movement reuses the same high-nibble mask but compares old vs. new position with `EOR` — if the row (high nibble) changed, the move wrapped into the next/previous line, meaning it should have been blocked at the screen edge instead.
- **Cancelling an invalid move via the stack:** instead of branching around the write, `border_check`/`confirm_movement_left_right` can trigger `input_pop`, which pops two bytes off the stack to discard the `JSR` return address and drop straight back into the main input loop — a classic 6502 space-saving trick for aborting a call chain early.

### Design decisions

**Shared boundary checks**

- **Choice:** Collapsing four separate edge checks (top, bottom, left, right) into two shared routines built on the same nibble-masking idea.
- **Cost:** It meant fewer bytes and fewer branches, but at the cost of readability — the vertical check (`AND`/`CMP` against the mask) and the horizontal check (`EOR`/`AND`) look almost nothing alike even though they're solving the same problem from two different angles, which makes the code harder to follow without the comments.

## License & credits

Released under the [MIT License](LICENSE).
