# Fairchild F8 / Mostek MK3870 — Ghidra Processor Module

SLEIGH processor definition for the Fairchild F8 microprocessor family
in [Ghidra](https://ghidra-sre.org/).

## Supported Processors

All F8-family CPUs share the same instruction set (76 instructions).
Differences between variants are in hardware integration only (ROM size,
I/O ports, timer).

| Variant | Ghidra ID | Description |
|---------|-----------|-------------|
| F8 (generic) | F8:BE:16:default | Any F8-family CPU |
| F3850 | F8:BE:16:F3850 | Fairchild F3850 CPU (multi-chip, needs PSU) |
| MK3870 | F8:BE:16:MK3870 | Mostek MK3870 single-chip (CPU + 2K ROM + I/O) |
| F3870 | F8:BE:16:F3870 | Fairchild F3870 single-chip |

Also compatible with: MK3872, MK3873, MK3875, MK3876, F3859, F3871.

## Verification

Every instruction verified against the original Fairchild documentation:

- **F3850 CPU Datasheet** (1982) — Table 3: opcode encoding and status flags
- **F8 Guide to Programming** (1977) — Section 6: per-instruction semantics,
  Appendix D: instruction summary with binary encodings
- **F8 User's Guide** (Nov 1977) — Table 2-7: instruction timing and flags

## Testing

- **SLEIGH compilation:** 0 errors (29 NOP warnings from display subtables and undefined opcodes)
- **Disassembly:** Revox 710 MK3870 firmware (2K ROM) — 760 instructions,
  38 unique mnemonics, verified byte-by-byte against hex dump
- **Pcode emulator:** 249 assertions covering all instruction groups — all passing
- **MAME cross-verification:** all arithmetic/logic operations verified against MAME F8 emulator

## Installation

### Ghidra 12.0 (snap)

```bash
mkdir -p ~/.config/ghidra/ghidra_12.0_PUBLIC/Extensions/F8
cp -r data/ ~/.config/ghidra/ghidra_12.0_PUBLIC/Extensions/F8/
cp extension.properties Module.manifest ~/.config/ghidra/ghidra_12.0_PUBLIC/Extensions/F8/
```

### Ghidra (normal install)

```bash
mkdir -p ~/.ghidra/.ghidra_VERSION/Extensions/F8
cp -r data/ ~/.ghidra/.ghidra_VERSION/Extensions/F8/
cp extension.properties Module.manifest ~/.ghidra/.ghidra_VERSION/Extensions/F8/
```

Replace `VERSION` with your Ghidra version (e.g. `12.0_PUBLIC`).

## Architecture

The F8 is an 8-bit microprocessor designed by Fairchild Semiconductor (1975).

Key characteristics:
- 8-bit data, 16-bit address space (64K)
- 64-byte register file (scratchpad) with indirect addressing via ISAR
- Single-level hardware call stack (PC1)
- No external data bus in single-chip variants (all RAM is on-chip scratchpad)

## Known Limitations

- **PI/JMP accumulator side effect:** On real hardware, the accumulator is
  destroyed during PI and JMP execution (used as temporary for address transfer).
  This is intentionally not modeled to improve decompiler output.
- **Undefined opcodes (r=F):** Opcodes 0x3F, 0x4F, 0x5F, 0xCF, 0xDF, 0xEF, 0xFF
  are treated as NOPs. The Reference Card says "Illegal operation" but
  the Mostek Data Book says "Register Legal OP Code" — sources disagree.
- **INS/OUTS ports 2-3:** Opcodes 0xA2, 0xA3, 0xB2, 0xB3 are accepted but
  ports 2-3 are not 3850 CPU ports (they are PSU-internal). The F3850 Datasheet
  does not list these ports for INS/OUTS.
- **LR W,J masking:** The W register is 5 bits wide but SLEIGH does not support
  5-bit registers. LR W,J does not mask the loaded value to 5 bits. In practice
  this has no effect because R9 is only written via LR J,W which stores W (already 5-bit).

## Credits

**Sami Saari** ([polartape.com](https://polartape.com)) — SLEIGH implementation, verification, testing (2026)

## References

- F8 Guide to Programming (Fairchild, 1977)
- F3850 CPU Datasheet (Fairchild, 1982)
- F8 User's Guide (Fairchild, Nov 1977)
- MK3870 Datasheet: https://datasheets.chipdb.org/Fairchild/F8/MK3870.pdf
- F8 Opcode Table: https://tobiasvl.github.io/optable/f8/
