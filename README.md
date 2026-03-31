# Fairchild F8 / Mostek MK3870 - Ghidra Processor Module

SLEIGH processor definition for the Fairchild F8 microprocessor family
in [Ghidra](https://ghidra-sre.org/). Includes full decompiler support.

## Supported Variants

All F8-family CPUs share the same 76-instruction set. Variants differ
in hardware integration (ROM size, I/O, timer, serial port).

### Single-chip 3870 family (Mostek)

All single-chip variants have 12-bit address registers (4K address space)
and 64-byte scratchpad RAM. They share the same instruction set and
interrupt mechanism. Differences are ROM size, I/O pin count, and
optional features (serial port, standby power, executable RAM).

| Ghidra Variant | Ghidra ID | pspec | Devices |
|----------------|-----------|-------|---------|
| MK3870 | F8:BE:16:MK3870 | MK3870.pspec | MK3870/10-42, MK3872 (=MK3870/42), MK3875/22-42, MK3876 (=MK3870/22), MK38C70/10-20, MK38P70/02, MK38CP70/02 |
| F3870 | F8:BE:16:F3870 | MK3870.pspec | Fairchild F3870 (identical to MK3870) |
| MK3873 | F8:BE:16:MK3873 | MK3873.pspec | MK3873/10-22, MK38P73/02 (serial port variants) |

### Multi-chip F8 system (Fairchild)

The F3850 CPU has 16-bit address registers (64K address space) and requires
external PSU/SMI/DMI chips for program memory and I/O. Interrupt vectors
are programmable via PSU registers, not hardware-fixed.

| Ghidra Variant | Ghidra ID | pspec | Description |
|----------------|-----------|-------|-------------|
| F3850 | F8:BE:16:F3850 | F3850.pspec | F3850 CPU + F3851/F3853/F3852 support chips |
| F8 (generic) | F8:BE:16:default | F8.pspec | Unknown variant (RESET only) |

### Interrupt Vectors

| Address | Name | MK3870/F3870 | MK3873 | F3850 |
|---------|------|:---:|:---:|:---:|
| $000 | RESET | Fixed | Fixed | Fixed |
| $020 | Timer ISR | Fixed | Fixed | Programmable |
| $060 | Serial RX ISR | - | Fixed | - |
| $0A0 | External ISR | Fixed | Fixed | Programmable |
| $0E0 | Serial TX ISR | - | Fixed | - |

Priority: MK3870 - Timer > External. MK3873 - Serial > Timer > External.

Sources: Mostek 1981 Data Book p.III-30 (Section 5.7), Figure 5-2 (III-28),
MK3873 p.III-109.

## Verification

Every instruction verified against original Fairchild documentation:

- **F3850 CPU Datasheet** (1982) - Table 3: opcode encoding and status flags
- **F8 Guide to Programming** (1977) - Section 6: per-instruction semantics,
  Appendix D: instruction summary with binary encodings
- **F8 User's Guide** (Nov 1977) - Table 2-7: instruction timing and flags
- **MAME F8 emulator** - all 76 instructions cross-verified for semantic correctness

## Testing

- **SLEIGH compilation:** 0 errors (41 NOP warnings - 20 display subtables,
  12 direct scratchpad names, 1 NOP instruction, 8 undefined r=F opcodes)
- **Disassembly:** Revox 710 MK3870 firmware (2K ROM) - 1407 addresses,
  byte-identical output verified across all SLEIGH versions
- **Pcode emulator:** 249 assertions covering all instruction groups - all passing
- **Decompiler:** C pseudocode output for all 8 functions in test firmware

## Decompiler Support

Scratchpad registers (R0-R63) are in a dedicated `scratchpad` RAM address space.
This allows the decompiler to:

- Produce named variables (`DAT_scratchpad_0a`) instead of pointer arithmetic
- Track data flow through both direct and ISAR indirect access correctly
- Generate significantly more complete C output (+53% overall vs register-space approach)

## Installation

### Ghidra 12.x

```bash
mkdir -p ~/.ghidra/.ghidra_VERSION/Extensions/F8
cp -r data/ ~/.ghidra/.ghidra_VERSION/Extensions/F8/
cp extension.properties Module.manifest ~/.ghidra/.ghidra_VERSION/Extensions/F8/
```

Replace `VERSION` with your Ghidra version (e.g. `12.0.1_PUBLIC`).

For snap installations, use `~/.config/ghidra/ghidra_VERSION/Extensions/F8`.

## Architecture

The F8 is an 8-bit microprocessor designed by Fairchild Semiconductor (1975).

- 8-bit accumulator (A), 5-bit status register (W: S, C, Z, O, ICB)
- 64-byte scratchpad RAM with 6-bit ISAR indirect addressing
- Single-level hardware call stack (PC1)
- No external data bus in single-chip variants

### Address Spaces

| Space | Type | Size | Contents |
|-------|------|------|----------|
| `ram` | ram_space | 16-bit | Program ROM (default) |
| `scratchpad` | ram_space | 8-bit | Scratchpad R0-R63 (64 bytes) |
| `io` | ram_space | 8-bit | I/O ports 0-255 |
| `register` | register_space | - | CPU registers: A, W, IS, PC0, PC1, DC0, DC1 |

### Scratchpad Aliases (F8 Guide Table 6-7, F3850 Datasheet)

| Alias | Address | Link | Direction |
|-------|---------|------|-----------|
| J | 9 | W (Status) | Bidirectional |
| HU:HL | 10:11 | DC0 (Data Counter) | Bidirectional |
| KU:KL | 12:13 | PC1 (Stack Register) | Bidirectional |
| QU:QL | 14:15 | PC0 / DC0 | Q<-DC, DC<-Q, P0<-Q |

### I/O Ports (MK3870 single-chip)

| Port | Address | Function |
|------|---------|----------|
| Port 0 | $00 | 8-bit bidirectional (INS/OUTS) |
| Port 1 | $01 | 8-bit bidirectional (INS/OUTS) |
| Port 4 | $04 | 8-bit bidirectional with STROBE (IN/OUT) |
| Port 5 | $05 | 8-bit bidirectional (IN/OUT) |
| Port 6 | $06 | Interrupt Control Port (ICP) |
| Port 7 | $07 | Binary Timer time constant |

MK3873 adds: Port C ($0C) baud rate, Port D ($0D) serial control,
Port E ($0E) shift register high, Port F ($0F) shift register low.

### Privileged Instructions

These instructions prevent interrupt acknowledgment during execution
(F8 Guide Appendix D): PK, PI, JMP, LR W,J, EI, OUT, OUTS.

### Hardware Notes

- Single-chip (3870 family): 12-bit address registers in hardware,
  modeled as 16-bit in SLEIGH (upper bits always zero, matches MAME)
- Multi-chip (F3850): true 16-bit address registers
- Original MK3870 had 11-bit address registers;
  all /xx variants use 12-bit (Mostek III-80)

## Known Limitations

- **PI/JMP accumulator side effect:** On real hardware, the accumulator is
  destroyed during PI and JMP execution (used as temporary for address
  transfer). Intentionally not modeled to improve decompiler output.
- **Undefined opcodes (r=F):** 0x3F, 0x4F, 0x5F, 0xCF, 0xDF, 0xEF, 0xFF
  treated as NOPs. Reference Card says "Illegal operation", Mostek Data Book
  says "Register Legal OP Code" - sources disagree.
- **INS/OUTS ports 2-3:** Opcodes 0xA2, 0xA3, 0xB2, 0xB3 accepted but
  ports 2-3 are PSU-internal in multi-chip systems.

## Roadmap

- **MK38C70 HET/HAL instructions:** Two CMOS sleep mode instructions.
  Opcodes unknown - not documented in any available source (Mostek III-152
  is "Advance Information" only). Cannot implement without opcodes.
- **Variant-specific memory blocks:** Executable RAM at $FC0-$FFF for
  /x2 variants (MK3870/22, /32, /42).

## Credits

**Sami Saari** ([polartape.com](https://polartape.com)) - SLEIGH implementation,
verification, testing (2026)

## References

- F8 Guide to Programming (Fairchild, 1977)
- F3850 CPU Datasheet (Fairchild, 1982)
- F8 User's Guide (Fairchild, Nov 1977)
- Mostek 1981 3870/F8 Microcomputer Data Book
- MAME F8 Emulator: https://github.com/mamedev/mame/blob/master/src/devices/cpu/f8/f8.cpp
- MK3870 Datasheet: https://datasheets.chipdb.org/Fairchild/F8/MK3870.pdf
- F8 Opcode Table: https://tobiasvl.github.io/optable/f8/
