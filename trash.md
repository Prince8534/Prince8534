# 8-Bit CPU

A single-cycle 8-bit CPU implemented in Verilog with a 16-bit fixed-width ISA, a two-pass Python assembler, and self-checking Icarus Verilog testbenches.

## Architecture

- **Data width:** 8-bit ALU, registers, and data memory (`256 x 8` bytes).
- **Instruction width:** 16-bit fixed-width instructions (`256 x 16` words).
- **Registers:** 8 general-purpose 8-bit registers `R0`–`R7` (`R0` is hardwired to `0`; writes to `R0` are ignored).
- **Flags:** 3-bit status register `{Negative, Carry, Zero}`, latched on `CMP`:
  - `Zero` (`flags[0]`): `1` when `Result == 0`.
  - `Carry` (`flags[1]`): carry-out on `ADD`; borrow (`A < B` unsigned) on `SUB`/`CMP`.
  - `Negative` (`flags[2]`): `Result[7]`.

## Instruction Formats

| Format | Bits `[15:12]` | Bits `[11:9]` | Bits `[8:6]` | Bits `[5:3]` | Bits `[2:0]` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R-Type** (`ADD`, `SUB`, `AND`, `OR`, `XOR`) | `opcode` | `Rd` | `Rs1` | `Rs2` | `000` |
| **Unary** (`NOT`, `SHL`, `SHR`) | `opcode` | `Rd` | `Rs1` | `000` | `000` |
| **Immediate** (`LI`) | `opcode` | `Rd` | `0` | `Immediate[7:0]` (bits `[7:0]`) | |
| **Load** (`LD`) | `opcode` | `Rd` | `Rs1` (addr) | `000` | `000` |
| **Store** (`ST`) | `opcode` | `000` | `Rs1` (addr) | `Rs2` (data) | `000` |
| **Compare** (`CMP`) | `opcode` | `000` | `Rs1` | `Rs2` | `000` |
| **Branch** (`BEQ`, `BNE`) | `opcode` | `BranchOffset[7:0]` (signed, bits `[11:4]`) | | | `0000` |
| **Jump** (`JMP`) | `opcode` | `0000` | `Target[7:0]` (bits `[7:0]`) | | |

## Opcode Table

| Opcode | Mnemonic | Syntax | Description |
| :--- | :--- | :--- | :--- |
| `0000` | `ADD` | `ADD Rd, Rs1, Rs2` | `Rd = Rs1 + Rs2` |
| `0001` | `SUB` | `SUB Rd, Rs1, Rs2` | `Rd = Rs1 - Rs2` |
| `0010` | `AND` | `AND Rd, Rs1, Rs2` | `Rd = Rs1 & Rs2` |
| `0011` | `OR` | `OR Rd, Rs1, Rs2` | `Rd = Rs1 \| Rs2` |
| `0100` | `XOR` | `XOR Rd, Rs1, Rs2` | `Rd = Rs1 ^ Rs2` |
| `0101` | `NOT` | `NOT Rd, Rs1` | `Rd = ~Rs1` |
| `0110` | `LI` | `LI Rd, imm` | `Rd = imm` (`0..255`, supports `0x` / `0b`) |
| `0111` | `LD` | `LD Rd, [Rs1]` | `Rd = DMEM[Rs1]` |
| `1000` | `ST` | `ST [Rs1], Rs2` | `DMEM[Rs1] = Rs2` |
| `1001` | `BEQ` | `BEQ label\|offset` | If `Zero == 1`, `PC = PC + offset` |
| `1010` | `BNE` | `BNE label\|offset` | If `Zero == 0`, `PC = PC + offset` |
| `1011` | `JMP` | `JMP label\|addr` | `PC = addr` |
| `1100` | `CMP` | `CMP Rs1, Rs2` | Compute `Rs1 - Rs2` and latch `{N, C, Z}` |
| `1101` | `SHL` | `SHL Rd, Rs1` | `Rd = Rs1 << 1` |
| `1110` | `SHR` | `SHR Rd, Rs1` | `Rd = Rs1 >> 1` |
| `1111` | `NOP` | `NOP` | No operation |

## Usage & Testing

Run the full automated test suite (assembler checks + all Verilog unit & CPU integration tests):

```sh
python run_tests.py
```

Assemble a program manually:

```sh
python assembler.py program.asm
```

Run `cpu_tb` with cycle-by-cycle trace output:

```sh
iverilog -Wall -o cpu_sim alu.v register_file.v program_counter.v instruction_decoder.v instruction_memory.v data_memory.v control_unit.v datapath.v cpu.v cpu_tb.v
vvp cpu_sim +VERBOSE
```
