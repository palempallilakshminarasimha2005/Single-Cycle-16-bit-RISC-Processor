# 16-bit RISC Processor (Verilog)

A behavioural Verilog implementation of a **16-bit RISC processor** based on the **Harvard architecture** (separate instruction and data memories). The design uses a minimal set of functional units, a 24-bit instruction word, 16 general-purpose registers, and an 11-operation ALU with Carry / Zero / Parity flags.

Design entry and synthesis: **Xilinx ISE 10.1** | Simulation: **ModelSim 10.2**

> Based on the architecture described in *"Design of 16-bit RISC Processor"*, Supraj Gaonkar and Anitha M., IJERT Vol. 2 Issue 7, July 2013 (ISSN 2278-0181).

---

## Table of Contents

1. [Key Features](#1-key-features)
2. [Architecture Overview](#2-architecture-overview)
3. [Functional Units](#3-functional-units)
4. [Instruction Set Architecture](#4-instruction-set-architecture)
5. [Instruction Format and Encoding](#5-instruction-format-and-encoding)
6. [Addressing Modes](#6-addressing-modes)
7. [Control Unit and FSM](#7-control-unit-and-fsm)
8. [Flag Register](#8-flag-register)
9. [Example Program](#9-example-program)
10. [Simulation Results](#10-simulation-results)
11. [Synthesis Results](#11-synthesis-results)
12. [Repository Structure](#12-repository-structure)
13. [How to Run](#13-how-to-run)
14. [Future Work](#14-future-work)
15. [References](#15-references)

---

## 1. Key Features

| Feature | Specification |
|---|---|
| Architecture | Harvard (separate instruction and data memory) |
| Data width | 16-bit |
| Instruction width | 24-bit |
| Instruction count | 16 |
| Addressing modes | 3 (immediate, register, direct/memory) |
| General-purpose registers | 16 x 16-bit (R0 to R15) |
| Register file ports | 2 read, 1 write |
| ALU | 16-bit, 11 arithmetic and logical operations |
| Program counter | 16-bit |
| Flags | 3-bit: Carry (C), Zero (Z), Parity (P) |
| Control | FSM-based, multi-cycle (13 states, S0 to S12) |
| HDL | Verilog |
| Max. clock (synthesis report) | min. period 14.95 ns (about 66.9 MHz) |

---

## 2. Architecture Overview


### Block diagram

```
                        +-------------------+
        Jmp, PC_en ---->|  Program Counter  |
                        |      (16-bit)     |
                        +---------+---------+
                                  | Addr
                                  v
                        +-------------------+
                        | Instruction Memory|
                        +---------+---------+
                                  | 24-bit instruction
                                  v
                        +-------------------+        +----------------+
                        | Instruction Reg.  |------->|  Control Unit  |
                        | (decode fields)   | Opcode |   (FSM)        |
                        +--+---+---+---+----+        +-------+--------+
        Rx, Ry, Rz --------+   |   |   |                     |  pc_en, jmp, reg_wr,
                               |   |   +-- Address           |  mem_rd, mem_wr, sel
                  Immediate ---+   |                         |
                                   v                         v
   +-----------------+     +-------------+   Rx_value  +-----------+
   |   Data Memory   |<--->|  MUX (sel)  |<----------->|    ALU    |--> C, Z, P
   |   (16-bit)      |     +------+------+   Ry_value  +-----------+
   +-----------------+            |                          ^
                                  v                          |
                        +-------------------+----------------+
                        |  Register File    |
                        |  R0..R15 (16-bit) |
                        +-------------------+
```

### Data flow in brief

1. The **Program Counter** supplies an address to the **Instruction Memory**.
2. The 24-bit instruction is latched into the **Instruction Register** and split into opcode, destination register, and operand fields.
3. The **Control Unit** reads the opcode and drives the control signals state by state.
4. Operands come from the **Register File** (and the immediate/address fields); the **ALU** computes the result.
5. A **multiplexer** selects what is written back to the destination register: the ALU result, the immediate value, or data read from Data Memory.
6. The PC is advanced (or loaded with a target for `JUMP`) and the cycle repeats.

---

## 3. Functional Units

### 3.1 Fetch Unit
Made of the **16-bit Program Counter** and the **Instruction Memory**. It fetches the instruction at the address held by the PC and increments the PC for the next instruction (unless a `JUMP` is executed). On reset the PC points to address `0000H`.

### 3.2 Decode Unit
Made of the **Instruction Register**, **Control Unit** and **Register File**. The 24-bit instruction is split into fields. Depending on the opcode, the destination register, source registers, memory address or immediate value are assigned, and the register file is indexed to obtain operand values.

### 3.3 Execution Unit
The **ALU** performs the operation specified by the opcode. Some operations use two operands (`Rx`, `Ry`), others only one (`Rx`). All ALU operands come from registers, and the result is written back to the destination register through the multiplexer.

### 3.4 Register File
- 16 registers, **R0 to R15**, each 16 bits wide
- **Two read ports, one write port**
- When `reg_wr` is high, data is written to the register selected by the write address; otherwise the two registers selected by the read addresses are read

### 3.5 Data Memory
Separate from instruction memory (Harvard). Read is enabled by `mem_rd`, write by `mem_wr`. It is accessed by `LOAD` and `STORE` using a direct address.

### 3.6 Control Unit
An FSM that generates `pc_en`, `jmp`, `reg_wr`, `mem_rd`, `mem_wr` and the write-back mux select (`sel`) for every instruction. See [Section 7](#7-control-unit-and-fsm).

---

## 4. Instruction Set Architecture

The processor supports **16 instructions** with a 4-bit opcode.

| # | Mnemonic | Opcode (bin) | Hex | Operation | Category |
|---|---|---|---|---|---|
| 0 | `HLT` | 0000 | 0 | Stop execution | Control |
| 1 | `ADD` | 0001 | 1 | `Rz = Rx + Ry` | Arithmetic |
| 2 | `SUB` | 0010 | 2 | `Rz = Rx - Ry` | Arithmetic |
| 3 | `MUL` | 0011 | 3 | `Rz = Rx * Ry` | Arithmetic |
| 4 | `AND` | 0100 | 4 | `Rz = Rx & Ry` | Logical |
| 5 | `OR`  | 0101 | 5 | `Rz = Rx \| Ry` | Logical |
| 6 | `XOR` | 0110 | 6 | `Rz = Rx ^ Ry` | Logical |
| 7 | `NOT` | 0111 | 7 | `Rz = ~Rx` | Logical |
| 8 | `SHL` | 1000 | 8 | Shift left `Rx` | Logical |
| 9 | `SHR` | 1001 | 9 | Shift right `Rx` | Logical |
| 10 | `INC` | 1010 | A | Increment `Rx` | Arithmetic |
| 11 | `DEC` | 1011 | B | Decrement `Rx` | Arithmetic |
| 12 | `MVI` | 1100 | C | Move immediate into register | Data transfer |
| 13 | `LOAD` | 1101 | D | Read from data memory into register | Data transfer |
| 14 | `STORE` | 1110 | E | Write register to data memory | Data transfer |
| 15 | `JUMP` | 1111 | F | Jump to target address | Branch |

### Instruction categories

- **Data transfer:** `MVI`, `LOAD`, `STORE`. Copies data from a source to a destination without modifying the source.
- **Arithmetic:** `ADD`, `SUB`, `MUL`, `INC`, `DEC`
- **Logical:** `AND`, `OR`, `XOR`, `NOT`, `SHL`, `SHR`
- **Branching:** `JUMP` alters the sequence of program execution
- **Control:** `HLT` produces no result but stops program execution

### ALU operations (11)

`ADD`, `SUB`, `MUL`, `AND`, `OR`, `XOR`, `NOT`, `SHL`, `SHR`, `INC`, `DEC`

Two-operand: `ADD`, `SUB`, `MUL`, `AND`, `OR`, `XOR`
Single-operand: `NOT`, `SHL`, `SHR`, `INC`, `DEC`

---

## 5. Instruction Format and Encoding

Instruction word: **24 bits**

```
 23      20 19      16 15                              0
+----------+----------+--------------------------------+
|  OPCODE  |   Rz     |  Immediate / Address / Rx,Ry   |
|  (4 bit) | (4 bit)  |           (16 bit)             |
+----------+----------+--------------------------------+
```

| Bits | Field | Description |
|---|---|---|
| `[23:20]` | Opcode | Selects the operation |
| `[19:16]` | Rz | Destination register (R0 to R15) |
| `[15:0]` | Operand field | Immediate value, memory address, or source registers Rx / Ry, depending on the instruction type |

### Operand field layouts

| Instruction type | `[15:12]` | `[11:8]` | `[7:0]` |
|---|---|---|---|
| ALU, register-register (`ADD`, `SUB`, ...) | Rx | Ry | unused |
| ALU, single operand (`NOT`, `INC`, ...) | Rx | unused | unused |
| `MVI Rz, imm` | `imm[15:0]` (full field) | | |
| `LOAD Rz, addr` | `addr[15:0]` (full field) | | |
| `STORE` | see source register / address in the RTL | | |
| `JUMP` | target address / offset | | |

> The Rx / Ry placement above is inferred from the simulation waveforms (for example `ADD R3,R1,R2` encodes as `24'h131200`). Verify it against your RTL.

### Encoding examples

| Assembly | Encoding (hex) | Breakdown |
|---|---|---|
| `MVI R1, 0005h` | `C10005` | opcode `C`, Rz = 1, imm = `0005` |
| `LOAD R2, 0004h` | `D20004` | opcode `D`, Rz = 2, addr = `0004` |
| `ADD R3, R1, R2` | `131200` | opcode `1`, Rz = 3, Rx = 1, Ry = 2 |
| `SUB R4, R1, R2` | `241200` | opcode `2`, Rz = 4, Rx = 1, Ry = 2 |
| `MUL R5, R1, R2` | `351200` | opcode `3`, Rz = 5, Rx = 1, Ry = 2 |

---

## 6. Addressing Modes

| Mode | Used by | Description |
|---|---|---|
| **Immediate** | `MVI` | The operand is a constant held in the instruction (`MVI R1, 0005h`) |
| **Register** | `ADD`, `SUB`, `MUL`, `AND`, `OR`, `XOR`, `NOT`, `SHL`, `SHR`, `INC`, `DEC` | Operands are held in registers named in the instruction |
| **Direct (memory)** | `LOAD`, `STORE` | The instruction contains the data memory address (`LOAD R2, 0004h`) |

---

## 7. Control Unit and FSM

The control unit is a finite state machine with states **S0 to S12**. Conceptually the processor works through four phases: **idle, fetch, decode, execute**.

### State diagram

```mermaid
stateDiagram-v2
    [*] --> S0
    S0 --> S1: reset = 0 (fetch from 0000H)
    S1 --> S2: MVI
    S1 --> S3: LOAD
    S1 --> S5: ALU instructions
    S1 --> S7: STORE
    S1 --> S9: HLT
    S1 --> S12: JUMP
    S2 --> S10
    S3 --> S4
    S4 --> S10
    S5 --> S6
    S6 --> S10
    S7 --> S8
    S8 --> S10
    S10 --> S11
    S11 --> S0
    S12 --> S0
    S9 --> S9: halted
```

> Check the S11 and S12 return transitions against your FSM and adjust the diagram if your RTL differs.

### State descriptions

| State | Purpose | Control signals asserted |
|---|---|---|
| **S0** | Idle / reset. PC = `0000H` | `pc_en=0, jmp=0, reg_wr=0, mem_rd=0, mem_wr=0` |
| **S1** | Decode | none |
| **S2** | MVI execute: write immediate into register | `reg_wr=1` |
| **S3** | LOAD phase 1: read data memory | `mem_rd=1` |
| **S4** | LOAD phase 2: write memory data into register | `reg_wr=1` |
| **S5** | ALU phase 1: read operand registers | `reg_wr=0` |
| **S6** | ALU phase 2: write result to register | `reg_wr=1` |
| **S7** | STORE phase 1: read register | `reg_wr=0` |
| **S8** | STORE phase 2: write register data to memory | `mem_wr=1` |
| **S9** | HLT: stays here forever | none |
| **S10** | One-cycle delay for synchronisation | none |
| **S11** | Advance PC to next sequential address | `pc_en=1` |
| **S12** | JUMP: load PC with target address | `jmp=1` |

### Instruction timing (states visited)

| Instruction | Path | States |
|---|---|---|
| `MVI` | S1, S2, S10, S11 | 4 |
| `LOAD` | S1, S3, S4, S10, S11 | 5 |
| ALU ops | S1, S5, S6, S10, S11 | 5 |
| `STORE` | S1, S7, S8, S10, S11 | 5 |
| `JUMP` | S1, S12 | 2 |
| `HLT` | S1, S9 (stays) | n/a |

### Control signals

| Signal | Function |
|---|---|
| `pc_en` | Enables the PC to move to the next sequential address |
| `jmp` | Stops sequential increment and loads the PC with the jump target |
| `reg_wr` | Register file write enable (low = read two registers) |
| `mem_rd` | Data memory read enable |
| `mem_wr` | Data memory write enable |
| `sel` | Selects the write-back source (ALU result / immediate / memory data) |

---

## 8. Flag Register

A **3-bit flag register** reflects the status of the last ALU result:

| Flag | Name | Meaning |
|---|---|---|
| **C** | Carry | Carry out of the ALU operation |
| **Z** | Zero | Result is zero |
| **P** | Parity | Set when the number of `1`s in the result is **even** |

Example: `MUL` giving `000Fh` (four 1s, even count) sets the parity flag.

---

## 9. Example Program

```
Addr   Instruction          Machine code   Effect
0000   MVI   R1, 0005h      C10005         R1 = 0005h
0001   LOAD  R2, 0004h      D20004         R2 = DataMem[0004h] = 0003h
0002   ADD   R3, R1, R2     131200         R3 = 0008h
0003   SUB   R4, R1, R2     241200         R4 = 0002h
0004   MUL   R5, R1, R2     351200         R5 = 000Fh
```

Expected results are taken from the simulation in the paper (data memory location `0004h` preloaded with `0003h`).

---

## 10. Simulation Results

All modules were tested individually and then integrated into a top-level module.

| Test | Instruction | Observed result |
|---|---|---|
| MVI | `MVI R1, 0005` at `0000h` | `reg_wr` goes high, `0005` written into R1 |
| LOAD | `LOAD R2, 0004` at `0001h` | `mem_rd` goes high, data `0003` read from `0004h`, then `reg_wr` writes `0003` into R2 |
| ADD | `ADD R3, R1, R2` | R3 = `0008` |
| SUB | `SUB R4, R1, R2` | R4 = `0002` |
| MUL | `MUL R5, R1, R2` | R5 = `000F`, parity flag = 1 |

*(Add your own waveform screenshots here, for example `docs/images/mvi.png`.)*

```
![MVI waveform](docs/images/mvi.png)
![LOAD waveform](docs/images/load.png)
![ADD/SUB/MUL waveform](docs/images/alu.png)
![Control signals](docs/images/control.png)
```

---

## 11. Synthesis Results

| Parameter | Value |
|---|---|
| Tool | Xilinx ISE 10.1 |
| Minimum clock period | **14.95 ns** |
| Max. frequency | about **66.9 MHz** |

---

## 12. Repository Structure

> Edit this to match your actual file names.

```
.
├── src/
│   ├── program_counter.v      # 16-bit PC with pc_en / jmp
│   ├── instruction_memory.v   # Instruction ROM
│   ├── instruction_register.v # Decodes 24-bit instruction into fields
│   ├── register_file.v        # 16 x 16-bit, 2 read / 1 write
│   ├── alu.v                  # 11 operations + C/Z/P flags
│   ├── data_memory.v          # Data RAM
│   ├── control_unit.v         # FSM (S0..S12)
│   └── risc_top.v             # Top-level integration
├── tb/
│   └── risc_tb.v              # Testbench
├── docs/
│   └── images/                # Waveforms, diagrams
└── README.md
```

---

## 13. How to Run

### Simulation (ModelSim)

```bash
vlib work
vlog src/*.v tb/risc_tb.v
vsim -novopt work.risc_tb
add wave -r /*
run -all
```

### Simulation (Icarus Verilog + GTKWave)

```bash
iverilog -o risc_sim src/*.v tb/risc_tb.v
vvp risc_sim
gtkwave dump.vcd
```

### Loading a program

Place your machine code in the instruction memory (via `initial` block or a `$readmemh` file), and preload any needed data memory locations. Program execution starts at address `0000H` once `reset` is deasserted, and ends when `HLT` is reached.

### Synthesis

Create a new Xilinx ISE project, add all files in `src/`, set `risc_top` as the top module, and run **Synthesize - XST**.

---

## 14. Future Work

- Add **pipelining** (fetch / decode / execute / write-back) to improve throughput and approach one instruction per cycle
- Expand the instruction set and add more addressing modes
- Add conditional branches that use the C / Z / P flags
- Add a stack and subroutine call/return support
- Add interrupt handling
- Implement on FPGA hardware with I/O

---

## 15. References

1. S. Gaonkar and A. M., *Design of 16-bit RISC Processor*, IJERT, Vol. 2 Issue 7, July 2013.
2. D. Patterson and J. Hennessy, *Computer Organization and Design*, Morgan Kaufmann.
3. P. J. Ashenden, *Digital Design: An Embedded Systems Approach Using Verilog*, Morgan Kaufmann, 2010.

---

## Author

**Palempalli Lakshmi Narasimha** | [GitHub]([https://github.com/your-username](https://github.com/palempallilakshminarasimha2005)) | palempallilakshminarasimha@gmail.com

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
