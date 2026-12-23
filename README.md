# ⚡ Nano8 — 8-Instruction RISC Architecture

**Nano8** is a minimalist, 16-bit micro-RISC instruction set architecture (ISA) designed for custom CPU development, FPGA experimentation, and educational processor design.

It uses exactly **8 instructions**, encoded with a **3-bit opcode**, and provides **64 general-purpose registers**, bidirectional I/O, and banked memory.

---

## ✨ Key Features

- **8 Instructions:** Exactly eight primary instructions.
- **3-Bit Opcode:** Supports eight unique instructions.
- **16-Bit Instruction Width:** Fixed instruction word size.
- **64 General-Purpose Registers:** R0–R63.
- **4-Bit Bank Register:** Selects one of 16 memory banks.
- **4096 Memory Locations:** 16 banks of 256 locations each.
- **32 Bidirectional I/O Ports:** P0–P31.
- **RISC Organization:** Instructions grouped by functional purpose.
- **Compact Encoding:** Different instruction formats for different operations.

---

## 🏷️ Instruction Set

| Opcode (Binary) | Opcode (Hex) | Mnemonic | Description |
|:---:|:---:|---|---|
| `000` | `0x0` | **LDR Rd, addr** | Load data from memory into a register (R0–R31). |
| `001` | `0x1` | **STR Rs, addr** | Store register data into memory (R0–R31). |
| `010` | `0x2` | **MOV Rd, Rs** | Copy data between general-purpose registers. |
| `011` | `0x3` | **ADD Rd, Rs** | Add the source register to the destination register. |
| `100` | `0x4` | **INP Rd, P_addr** | Read data from a bidirectional I/O port. |
| `101` | `0x5` | **OUT P_addr, Rs** | Write data to a bidirectional I/O port. |
| `110` | `0x6` | **JZ Rc, Rt** | Jump if the condition register is zero. |
| `111` | `0x7` | **JAL Rd, Rt** | Save the return address and jump to a register-held address. |

---

## 🧠 Instruction Categories

### 1. Data Transfer

| Opcode | Instruction | Function |
|:---:|---|---|
| `000` | LDR | Load from memory |
| `001` | STR | Store to memory |
| `010` | MOV | Transfer between registers |

### 2. Arithmetic

| Opcode | Instruction | Function |
|:---:|---|---|
| `011` | ADD | Register addition and ALU flag updates |

### 3. Input / Output

| Opcode | Instruction | Function |
|:---:|---|---|
| `100` | INP | Read from a bidirectional port |
| `101` | OUT | Write to a bidirectional port |

### 4. Control Flow

| Opcode | Instruction | Function |
|:---:|---|---|
| `110` | JZ | Conditional branching |
| `111` | JAL | Jump and Link |

---

## 📐 Instruction Encoding

### General Configuration

| Property | Specification |
|---|---|
| Instruction width | 16 bits |
| Opcode width | 3 bits |
| Opcode position | Bits 15–13 |
| General-purpose registers | 64 |
| General register ID width | 6 bits |
| Bidirectional I/O ports | 32 |
| Port address width | 5 bits |

### Instruction Bit Allocation

| Instruction | Opcode | Register fields | Address / Port | Remaining |
|---|---:|---:|---:|---:|
| LDR | 3 | 5 | 8 | 0 |
| STR | 3 | 5 | 8 | 0 |
| MOV | 3 | 6 + 6 | — | 1 |
| ADD | 3 | 6 + 6 | — | 1 |
| INP | 3 | 6 | 5 | 2 |
| OUT | 3 | 6 | 5 | 2 |
| JZ | 3 | 6 + 6 | — | 1 |
| JAL | 3 | 6 + 6 | — | 1 |

The remaining bits in applicable formats are available for defined control fields or reserved use.

### Register Organization

Nano8 provides 64 general-purpose registers:

- `R0–R63`: Available to MOV, ADD, JZ and JAL.
- `R0–R31`: Directly accessible by LDR and STR.

The register fields are sized according to the number of registers supported by each instruction.

---

## 💾 Memory Banking

Nano8 uses an 8-bit local memory address in LDR and STR.

An 8-bit address can identify 256 locations. Memory banking expands this capacity by selecting different memory banks.

### Bank Register (BR)

Nano8 uses a dedicated **4-bit Bank Register (BR)** to select the active memory bank.

BR has the same width as specified for the bank selector, with 16 possible bank selections.

| BR value | Selected bank | Address range |
|:---:|---|---|
| `0000` | Bank 0 | 0–255 |
| `0001` | Bank 1 | 256–511 |
| `0010` | Bank 2 | 512–767 |
| `0011` | Bank 3 | 768–1023 |
| `0100` | Bank 4 | 1024–1279 |
| `0101` | Bank 5 | 1280–1535 |
| `0110` | Bank 6 | 1536–1791 |
| `0111` | Bank 7 | 1792–2047 |
| `1000` | Bank 8 | 2048–2303 |
| `1001` | Bank 9 | 2304–2559 |
| `1010` | Bank 10 | 2560–2815 |
| `1011` | Bank 11 | 2816–3071 |
| `1100` | Bank 12 | 3072–3327 |
| `1101` | Bank 13 | 3328–3583 |
| `1110` | Bank 14 | 3584–3839 |
| `1111` | Bank 15 | 3840–4095 |

### Memory Capacity

| Property | Value |
|---|---:|
| Number of banks | 16 |
| Locations per bank | 256 |
| Bank selector width | 4 bits |
| Local address width | 8 bits |
| Combined physical address width | 12 bits |
| Total memory locations | **4096** |

### Physical Address Calculation

The hardware combines BR and the local address:

\[
\text{Physical Address} = BR \times 256 + \text{Address}
\]

For example:

- BR = `0010` (Bank 2)
- Local address = `50`
- Physical address = `562`

LDR and STR continue using their 8-bit local address field. The memory hardware uses BR to select the corresponding bank.

### Bank Selection

Bank selection is handled through hardware rather than an additional primary opcode.

A reserved control I/O port is proposed for accessing BR:

- `OUT` to the bank-control port updates BR using the lower four bits of the source register.
- `INP` from the bank-control port reads the current BR value.

The bank-control port must be reserved and its behaviour formally defined.

---

## 🔌 Bidirectional I/O

Nano8 provides 32 bidirectional I/O ports.

| Property | Specification |
|---|---|
| Port count | 32 |
| Port range | P0–P31 |
| Port address width | 5 bits |
| Input instruction | INP |
| Output instruction | OUT |

Each port supports both reading and writing, depending on its peripheral interface and direction configuration.

---

## 🎯 Design Goals

1. **Minimalism:** Maintain exactly eight primary instructions.
2. **Compact Encoding:** Keep every instruction within 16 bits.
3. **Hardware Simplicity:** Use straightforward instruction decoding.
4. **Register Flexibility:** Provide 64 general-purpose registers.
5. **Expandable Memory:** Use banking without widening LDR and STR.
6. **Peripheral Communication:** Support bidirectional I/O.
7. **RISC Organization:** Group instructions by functional purpose.

---

## 💻 Potential Applications

- Educational CPU architecture projects.
- FPGA-based processor implementations.
- Digital logic experiments.
- Custom CPU emulators and assemblers.
- Minimalist embedded control systems.
- Brainfuck compiler targets and execution experiments.

---

## 📌 Architectural Notes

The following details still need formal specification:

- Exact bit positions and behaviour of reserved fields.
- Register reset and initialization behaviour.
- ALU flag definitions.
- Branch condition and target semantics.
- Memory slot width.
- Bank register reset and update behaviour.
- Reserved bank-control port behaviour.
- Peripheral I/O data widths and direction configuration.
- Arithmetic overflow and wrapping behaviour.
- Jump-and-link return conventions.
- Program-counter update rules.

---

## 🚀 Project Philosophy

Nano8 explores how much computing functionality can be achieved with a deliberately small instruction set.

It emphasizes fundamental operations, compact encoding, and software-driven computation.

**Eight instructions. Sixteen bits. One minimalist architecture.**
