# 6502Quad

*A tiny MOS6502 assembly program that moves a colored square around the screen.*

![Assembly](https://img.shields.io/badge/Assembly-MOS6502-orange)
![License](https://img.shields.io/badge/license-MIT-blue)

## 🔎 overview/

6502Quad moves a single colored square around a fixed on-screen grid, written entirely in raw 6502 assembly. There is no OS and no runtime: only registers, zero page and memory-mapped I/O. I built it as a two-day academic exercise to get hands-on with a real, if minimal, instruction set.

- **What it does:** Reads directional input from a memory-mapped joypad register and moves a colored pixel up, down, left or right. At the screen edges the movement is clamped, so the square never wraps around.
- **Why:** It was a coursework assignment on low-level programming fundamentals.
- **What I learned:** How to reason in registers and flags where I would normally use named variables, how to lay out and document a zero-page ABI by hand, and how cheap bit tricks (masking, XOR, stack manipulation) can replace several of the conditional branches a higher-level language would need.
- **Status:** Complete, in a single file, with no known open issues for its intended scope.

## 🕹️ functional/

### Quick start

**Requirements**

- The `necro6502` assembler
- A 6502 emulator or environment that exposes screen memory at `$0200` and joypad input at `$4000`

**Setup**

```bash
git clone https://github.com/Manu2402/6502Quad
cd 6502Quad
necro6502 quad.asm quad.bin
```

Load the resulting `quad.bin` into your 6502 emulator of choice. There is no hosted playable build, so an emulator is the way to run it.

### Usage

The arrow keys (Up, Down, Left, Right) move the square one cell in that direction, clamped at the screen edges.

### Configuration

- The square's color is set by the `COLOR` constant (`#$02`) at the top of `quad.asm`.
- The loop runs at roughly 1000 Hz.
- The screen and joypad base addresses (`$0200`, `$4000`) are hardcoded. If your memory map differs, change them at the top of the source.

### Tech stack

- 6502 assembly (MOS6502 instruction set, no illegal opcodes)
- [`necro6502`](https://github.com/Manu2402/6502Quad) as toolchain and assembler
- Any 6502 emulator with memory-mapped screen output and a joypad-style input register (Easy6502-style memory map)

## ⚙️ technical/

### Architecture

The whole program lives in one file ([`quad.asm`](quad.asm), `.ORG $8000`) and is built around a tight zero-page ABI:

| Address | Purpose |
|---|---|
| `$00` | temp scratch for the current position during boundary checks |
| `$fb` | color value mirrored into RAM |
| `$fc`/`$fd` | current position pointer (16-bit, little-endian) |
| `$fe`/`$ff` | previous position, used to restore state on an invalid move |

Screen memory is treated as a flat 256-byte buffer at `$0200`, addressed with a single 8-bit index held in `X`, which makes it a 16×16 grid in practice. The main input loop polls a memory-mapped joypad register at `$4000` every frame and masks out each direction bit individually (`UP_MASK`, `DOWN_MASK`, `LEFT_MASK`, `RIGHT_MASK`). The program ends with a standard 6502 vector table (`NMI` / `RESET` / `IRQ`) that points at stub handlers, since no interrupts are used at runtime.

### Key algorithms & data structures

- **Position as a single byte:** The square's position is one index into the 256-byte screen buffer, with no separate row and column. Moving up or down is `±$10` (one full row of 16), and moving left or right is `±1`.
- **Boundary detection via nibble masking:** Vertical movement is validated by masking the new position with `MSN` (`#$f0`) and comparing the result to the same mask. If the top nibble hits `$F0`, the move has run off the top or bottom edge.
- **Boundary detection via XOR:** Horizontal movement reuses the same high-nibble mask, but compares the old and new positions with `EOR`. If the row (high nibble) changed, the move wrapped onto the next or previous line and should have been blocked at the screen edge.
- **Cancelling an invalid move via the stack:** `border_check` and `confirm_movement_left_right` can trigger `input_pop`, which pops two bytes off the stack to discard the `JSR` return address and drops straight back into the main input loop. It's a classic 6502 space-saving trick for leaving a call chain early without branching around the write.

### Design decisions

**Shared boundary checks**

- **Choice:** I collapsed four separate edge checks (top, bottom, left, right) into two shared routines built on the same nibble-masking idea.
- **Cost:** The code takes fewer bytes and fewer branches, but it is harder to read. The vertical check (`AND`/`CMP` against the mask) and the horizontal one (`EOR`/`AND`) solve the same problem from two angles and look almost nothing alike, so the code is hard to follow without the comments.

## License & credits

Released under the [MIT License](LICENSE).
