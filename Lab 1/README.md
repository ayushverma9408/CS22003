# Lab 1 — Introduction to Microprocessors and the 8085 Architecture

<p align="center">
  <strong>CS22003 — Digital Logic and Microprocessor Laboratory</strong><br>
  B.Tech. Computer Science and Engineering · NIT Silchar
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Lab-01-blue?style=for-the-badge" alt="Lab 1">
  <img src="https://img.shields.io/badge/Topic-8085%20Microprocessor-informational?style=for-the-badge" alt="8085 microprocessor">
  <img src="https://img.shields.io/badge/Notes-Concept%20Handbook-success?style=for-the-badge" alt="Concept handbook">
</p>

> **Purpose of this handbook:** Build a strong conceptual foundation before writing 8085 assembly programs or working with a microprocessor trainer kit. It explains what a microprocessor does, the internal organization of the Intel 8085, its buses and control signals, memory and I/O interfacing, and the basic execution cycle.

---

## Contents

1. [Learning objectives](#1-learning-objectives)
2. [What is a microprocessor?](#2-what-is-a-microprocessor)
3. [Microprocessor, microcontroller and microcomputer](#3-microprocessor-microcontroller-and-microcomputer)
4. [Introduction to the Intel 8085](#4-introduction-to-the-intel-8085)
5. [8085 system-level block diagram](#5-8085-system-level-block-diagram)
6. [8085 internal architecture](#6-8085-internal-architecture)
7. [Register organization](#7-register-organization)
8. [Flag register and PSW](#8-flag-register-and-psw)
9. [8085 bus architecture](#9-8085-bus-architecture)
10. [8085 pin groups and important signals](#10-8085-pin-groups-and-important-signals)
11. [Demultiplexing AD0–AD7 using ALE](#11-demultiplexing-ad0ad7-using-ale)
12. [Memory and I/O interfacing](#12-memory-and-io-interfacing)
13. [Instruction format and addressing modes](#13-instruction-format-and-addressing-modes)
14. [Instruction cycle, machine cycle and T-state](#14-instruction-cycle-machine-cycle-and-t-state)
15. [Interrupt system](#15-interrupt-system)
16. [Serial I/O and DMA-related signals](#16-serial-io-and-dma-related-signals)
17. [Reset and clock concepts](#17-reset-and-clock-concepts)
18. [Worked examples](#18-worked-examples)
19. [Common misconceptions](#19-common-misconceptions)
20. [Quick revision sheet](#20-quick-revision-sheet)
21. [Viva questions with answers](#21-viva-questions-with-answers)
22. [Suggested diagrams to practise](#22-suggested-diagrams-to-practise)

---

## 1. Learning objectives

After studying this handbook, you should be able to:

- Define a microprocessor and explain its role in a computer system.
- Identify the major specifications of the 8085.
- Draw and explain the functional block diagram of the 8085.
- Explain the accumulator, general-purpose registers, program counter, stack pointer, ALU and flag register.
- Distinguish the address bus, data bus and control bus.
- Explain why the lower address and data lines of the 8085 are multiplexed.
- Describe the purpose of ALE, IO/M, RD̅, WR̅, READY, HOLD and HLDA.
- Calculate the addressable memory space from the address-bus width.
- Explain opcode fetch, memory read, memory write and I/O cycles at a conceptual level.
- Differentiate an instruction, machine cycle and T-state.
- Identify the 8085 interrupt types and their priority order.

## 2. What is a microprocessor?

A **microprocessor** is a programmable, clock-driven, integrated circuit that contains the central processing functions of a computer. It reads instructions from memory, interprets them, performs arithmetic or logical operations, and communicates with memory and input/output devices.

A microprocessor does not normally work alone. A complete microprocessor-based system also needs:

- **Memory:** Stores program instructions and data.
- **Input devices:** Supply data or commands.
- **Output devices:** Present results or control external equipment.
- **System buses:** Carry addresses, data and control information.
- **Clock and reset circuitry:** Coordinate and initialize operation.

### Basic working sequence

1. The processor places the address of the required instruction on the address bus.
2. It issues the appropriate control signals to request a memory read.
3. Memory places the instruction byte on the data bus.
4. The processor fetches and decodes the instruction.
5. It obtains any required operand(s), performs the operation and stores the result.
6. It proceeds to the next instruction unless a branch, call, return, interrupt or other event changes program flow.

This repeated process is called the **fetch–decode–execute cycle**.

### Why is it called programmable?

The same processor hardware can perform different tasks when its program changes. For example, an 8085 can add numbers, sort an array, compare values or control an interface by executing different instruction sequences.

## 3. Microprocessor, microcontroller and microcomputer

| Term | Meaning | Typical contents |
|---|---|---|
| Microprocessor | CPU implemented on a chip | ALU, registers and control unit |
| Microcontroller | Compact computer on a chip | CPU, RAM, ROM/Flash, I/O ports, timers and peripherals |
| Microcomputer | Complete small computer system | Processor, memory, I/O and supporting circuits |

**Key distinction:** The 8085 is a microprocessor. It requires external memory and interface circuitry to form a usable system.

## 4. Introduction to the Intel 8085

The Intel 8085 is an **8-bit microprocessor** introduced by Intel. It is widely used for teaching processor organization, assembly language, bus operation and basic interfacing.

### Important specifications

| Feature | 8085 description |
|---|---|
| Data width | 8 bits |
| Address width | 16 bits |
| Addressable memory space | (2^{16}=65,536) bytes = 64 KB |
| Data bus | 8-bit, bidirectional |
| Address bus | 16-bit |
| Lower address/data lines | Multiplexed on AD0–AD7 |
| Upper address lines | A8–A15 |
| General-purpose registers | B, C, D, E, H and L |
| Main arithmetic register | Accumulator (A) |
| Program counter | 16-bit |
| Stack pointer | 16-bit |
| Flag register | Five active condition flags |
| Interrupt inputs | TRAP, RST 7.5, RST 6.5, RST 5.5 and INTR |
| Serial I/O | SID and SOD |
| Supply | Single +5 V supply for the standard 8085 |
| Package | Commonly a 40-pin DIP |

### Why is it an 8-bit processor?

The ALU is designed primarily to perform 8-bit arithmetic and logical operations, and the external data bus transfers one byte at a time. The processor can still address a 16-bit memory location because its address bus is 16 bits wide.

**Do not confuse:** 8-bit data width does not mean that the processor can address only 256 memory locations. The 16-bit address bus allows 65,536 distinct byte addresses.

## 5. 8085 system-level block diagram

A microprocessor system connects the processor to memory and I/O devices through address, data and control paths.

```mermaid
flowchart TB
    CPU["8085 Microprocessor"]
    MEM["Memory\nROM / RAM"]
    IO["I/O Interface\nInput and Output Devices"]
    CLK["Clock and Reset"]
    CPU <-->|"Address bus"| MEM
    CPU <-->|"Data bus"| MEM
    CPU -->|"Control signals"| MEM
    CPU <-->|"Data / status"| IO
    CPU -->|"Address and control"| IO
    CLK --> CPU
```

The diagram is a functional overview, not a pin-level circuit. The address bus selects a location or device; the data bus carries the byte; and control signals define the operation.

### Roles of the main system components

- **8085:** Executes instructions and coordinates transfers.
- **ROM:** Commonly stores firmware or programs that must be retained without power.
- **RAM:** Stores temporary data and programs during execution.
- **I/O interface:** Connects the processor bus to devices such as switches, displays, keyboards or peripheral controllers.
- **Clock:** Provides timing reference for processor operations.
- **Reset circuit:** Places the processor into a known initial state.

## 6. 8085 internal architecture

The internal architecture can be understood as a set of cooperating functional blocks.

### 6.1 Arithmetic and Logic Unit (ALU)

The ALU performs arithmetic and logical operations, including:

- Addition and subtraction.
- Increment and decrement operations.
- AND, OR and XOR.
- Complement and compare operations.
- Rotate operations.

The ALU works mainly with 8-bit values. The result is commonly placed in the accumulator or another specified destination. The operation may update the condition flags.

### 6.2 Accumulator

The **accumulator (A)** is an 8-bit register directly associated with the ALU. It stores one operand and frequently receives the result of arithmetic or logical operations.

Example:

```asm
MVI A, 25H    ; Load 25H into accumulator
ADI 15H       ; Add immediate value 15H to A
              ; A becomes 3AH
```

Here, `H` indicates hexadecimal notation. The example uses an immediate operand.

### 6.3 Instruction register and decoder

- The **instruction register** holds the opcode byte fetched from memory.
- The **instruction decoder** interprets the opcode.
- The control logic generates the internal and external control actions needed to execute the instruction.

### 6.4 Timing and control unit

This unit coordinates the processor's operations. It manages machine-cycle sequencing and produces control/status signals such as RD̅, WR̅, ALE and IO/M.

### 6.5 Temporary registers

The processor uses internal temporary storage while performing operations. These internal registers are not all directly accessible to an assembly-language programmer.

### 6.6 Interrupt control

The interrupt-control logic recognizes interrupt requests, applies masking and priority rules, and transfers control to the appropriate service routine when an interrupt is accepted.

### 6.7 Serial I/O control

The SID (Serial Input Data) and SOD (Serial Output Data) pins provide simple serial input and output under program control.

## 7. Register organization

A register is a small, fast storage location inside the processor.

### 7.1 General-purpose registers

The 8085 has six 8-bit general-purpose registers:

| Register | Width | Common role |
|---|---:|---|
| B | 8 bits | General-purpose data |
| C | 8 bits | General-purpose data |
| D | 8 bits | General-purpose data |
| E | 8 bits | General-purpose data |
| H | 8 bits | General-purpose data |
| L | 8 bits | General-purpose data |

They can also be combined into register pairs:

- **BC**
- **DE**
- **HL**

Each pair can hold a 16-bit value. The HL pair is frequently used as a memory pointer. In many instructions, the notation **M** refers to the memory byte at the address held in HL.

For example:

```asm
LXI H, 2050H   ; HL = 2050H
MOV A, M       ; A = contents of memory location 2050H
```

### 7.2 Program Counter (PC)

- The PC is a 16-bit register.
- It contains the address of the next instruction byte to be fetched.
- After normal instruction fetching, it advances as instruction bytes are read.
- Jump, call, return and interrupt operations can change its value.

### 7.3 Stack Pointer (SP)

- The SP is a 16-bit register.
- It points to the top of the stack in memory.
- The stack is used by instructions such as PUSH, POP, CALL and RET.
- In the 8085, the stack grows toward lower memory addresses: a PUSH operation decrements SP as data is placed on the stack.

### 7.4 Instruction register

It temporarily holds the opcode currently being decoded and executed. It is internal and is not directly manipulated using ordinary assembly instructions.

### 7.5 Register-pair summary

| Pair | Composition | Width |
|---|---|---:|
| BC | B (high byte), C (low byte) | 16 bits |
| DE | D (high byte), E (low byte) | 16 bits |
| HL | H (high byte), L (low byte) | 16 bits |

## 8. Flag register and PSW

The 8085 has five condition flags. They record properties of the result produced by certain ALU operations.

| Flag | Bit | Meaning |
|---|---:|---|
| Sign (S) | D7 | Set when the result's most significant bit is 1 |
| Zero (Z) | D6 | Set when the 8-bit result is zero |
| Auxiliary Carry (AC) | D4 | Set when carry occurs from bit 3 to bit 4 |
| Parity (P) | D2 | Set when the result contains an even number of 1 bits |
| Carry (CY) | D0 | Set when an arithmetic operation produces a carry/borrow condition as defined by the operation |

The unused flag-register bit positions are not general-purpose status flags.

### Example: zero flag

Suppose an 8-bit operation produces:

[
00000000_2
]

The Zero flag is set because the result is zero.

### Example: sign flag

If the result is:

[
10000010_2
]

The most significant bit is 1, so the Sign flag is set. In the 8085's signed 8-bit interpretation, this bit is the sign bit.

### Example: parity flag

For:

[
00000101_2
]

There are two 1 bits. Since the count is even, the Parity flag is set.

### Program Status Word (PSW)

The PSW consists of the accumulator and flag register considered together. The pair can be saved on or restored from the stack using the relevant stack instructions.

**Remember:** Flags are not independent general-purpose registers. They are status indicators updated by particular instructions.

## 9. 8085 bus architecture

A **bus** is a group of signal lines that provides a shared path for communication between the processor and other system components.

The 8085 uses three logical bus groups:

1. Address bus
2. Data bus
3. Control bus

### 9.1 Address bus

- Carries the address of the memory location or I/O port being accessed.
- It is 16 bits wide.
- It is unidirectional from the processor to the external system.
- It can identify (2^{16}=65,536) byte locations.

The 16 address bits are represented as A15 through A0. In the 8085 package, A8–A15 are dedicated address pins, while A0–A7 share pins with the data bus as AD0–AD7.

### 9.2 Data bus

- Transfers instructions, operands and results.
- It is 8 bits wide.
- It is bidirectional: data can move into or out of the processor.
- One byte is transferred in a single 8-bit data transfer.

### 9.3 Control bus

The control bus consists of signals that coordinate and identify the type of operation. Important examples include:

- RD̅ — read control.
- WR̅ — write control.
- IO/M — distinguishes I/O and memory operations.
- ALE — address-latch enable.
- READY — allows slower devices to request wait states.
- HOLD and HLDA — support bus handover for DMA.

### Bus comparison

| Property | Address bus | Data bus | Control bus |
|---|---|---|---|
| Main purpose | Selects a location/device | Carries actual data | Coordinates the transfer |
| Width in 8085 | 16 bits | 8 bits | Multiple control/status signals |
| Direction | Processor to system | Bidirectional | Depends on signal |
| Example | A15–A8 and latched A7–A0 | AD7–AD0 | RD̅, WR̅, ALE, IO/M |

### Conceptual bus diagram

```mermaid
flowchart LR
    P["8085"]
    A["Address bus\n16-bit"]
    D["Data bus\n8-bit"]
    C["Control bus\nControl / status"]
    M["Memory and\nI/O devices"]
    P --> A --> M
    P <--> D
    D <--> M
    P <--> C
    C <--> M
```

The arrows are conceptual. Individual control signals have their own directions and active levels.

## 10. 8085 pin groups and important signals

The standard 8085 is commonly shown as a 40-pin IC. It is easier to learn its pins by functional group rather than memorizing them as one long list.

### 10.1 Multiplexed address/data lines: AD0–AD7

- Eight bidirectional lines.
- During the first part of a machine cycle, they carry the lower address A0–A7.
- During the later data-transfer portion, they carry D0–D7.
- Because the same physical pins serve two purposes at different times, they are called multiplexed lines.

### 10.2 Higher-order address lines: A8–A15

These eight lines carry the higher-order address bits. Unlike AD0–AD7, they are not multiplexed with the data bus.

### 10.3 ALE — Address Latch Enable

- ALE is an output signal.
- It indicates when AD0–AD7 contain the lower-order address.
- An external latch uses this pulse to capture A0–A7.
- The latch then keeps the lower address stable while AD0–AD7 are reused for data.

### 10.4 RD̅ — Read control

- Active-low output.
- When asserted, it indicates that the processor is performing a read operation.
- The selected memory or I/O device places data on the data bus.

### 10.5 WR̅ — Write control

- Active-low output.
- When asserted, it indicates that the processor is performing a write operation.
- The selected memory or I/O device accepts the data on the data bus.

### 10.6 IO/M

This status output distinguishes the type of bus operation:

| IO/M | Operation |
|---:|---|
| 0 | Memory operation |
| 1 | I/O operation |

It is used with RD̅ and WR̅ to identify the operation being performed.

### 10.7 READY

- Input to the processor.
- Used to synchronize the 8085 with slower memory or I/O devices.
- If the selected device is not ready, the processor can insert wait states.
- This allows devices with different response speeds to work with the processor.

### 10.8 HOLD and HLDA

- **HOLD:** Input requesting control of the buses, commonly for DMA.
- **HLDA:** Output acknowledging that the processor has released the buses.
- These signals support controlled bus sharing between the processor and another bus master.

### 10.9 RESET IN̅ and RESET OUT

- **RESET IN̅:** Active-low input used to reset the processor.
- **RESET OUT:** Output used to indicate reset status to external system components.
- Reset places the processor into a defined initial condition; the program can then begin from its reset entry point.

### 10.10 Clock pins: X1 and X2

The 8085 uses an external timing source connected through its clock input circuitry. X1 and X2 are associated with the crystal/resonator connection in the standard configuration. The processor's clock output can be used as a timing reference for compatible external devices.

### 10.11 Power pins

- VCC: +5 V supply.
- VSS: Ground reference.

## 11. Demultiplexing AD0–AD7 using ALE

This is one of the most important concepts in 8085 bus architecture.

### Why are the lines multiplexed?

The 8085 is packaged with a limited number of pins. Instead of providing separate pins for all 16 address bits and all 8 data bits, it shares the lower eight address lines with the data lines.

The same AD0–AD7 pins therefore perform two jobs at different times:

- Early in the machine cycle: carry A0–A7.
- Later in the machine cycle: carry D0–D7.

External circuitry must preserve the lower address before the pins begin carrying data.

### How the latch solves the problem

An 8-bit latch, commonly a 74LS373 or 74HC373 in educational circuits (subject to kit compatibility), captures the lower address when ALE is active.

Conceptual connection:

```mermaid
flowchart LR
    CPU["8085 AD0–AD7"] --> L["8-bit latch"]
    CPU -->| "Later data phase" | DB["System data bus D0–D7"]
    ALE["ALE"] -->| "Latch enable" | L
    L -->| "Latched A0–A7" | ADDR["Lower address bus"]
    AHI["8085 A8–A15"] --> ADDR2["Higher address bus"]
```

### Step-by-step operation

1. At the beginning of the bus cycle, the processor places the lower address on AD0–AD7.
2. ALE becomes active to indicate that a valid lower address is present.
3. The external latch captures the address bits.
4. ALE becomes inactive; the latch retains the captured lower address.
5. The processor reuses AD0–AD7 as the 8-bit data bus.
6. The latched lower address and A8–A15 together continue to identify the selected memory location.

**Exam point:** ALE is not the read or write signal. Its purpose is to help separate the address and data phases on the multiplexed AD0–AD7 lines.

## 12. Memory and I/O interfacing

The processor communicates with external devices by selecting an address and issuing the appropriate control signals.

### 12.1 Memory interfacing

Memory is organized as addressable byte locations. Since the 8085 has 16 address bits, it can address 64 KB of byte-oriented memory space.

A memory operation uses:

- Address lines to select a location.
- IO/M = 0 to indicate a memory operation.
- RD̅ for a read or WR̅ for a write.
- Data lines to transfer the byte.

### 12.2 Memory read

Conceptual sequence:

1. The processor places the memory address on the address bus.
2. The lower address is captured using ALE and an external latch.
3. IO/M indicates a memory operation.
4. The processor asserts RD̅.
5. The selected memory device drives the required byte onto the data bus.
6. The processor reads the byte and completes the bus cycle.

### 12.3 Memory write

1. The processor places the destination address on the address bus.
2. The lower address is latched.
3. The processor places the data byte on the data bus.
4. IO/M indicates a memory operation.
5. The processor asserts WR̅.
6. The selected memory device stores the byte.

### 12.4 I/O interfacing

I/O devices are connected through interface circuits. In the 8085's isolated I/O scheme, an I/O port is selected using an 8-bit port address and IO/M = 1. The IN and OUT instructions perform I/O transfers.

### Memory-mapped vs isolated I/O

| Feature | Memory-mapped I/O | Isolated (I/O-mapped) I/O |
|---|---|---|
| Address space | Shares memory address space | Separate I/O address space |
| Instructions | Memory-access instructions can be used | IN and OUT in 8085 |
| Address width in the scheme | Uses memory address width | 8-bit port address in 8085 |
| IO/M | Memory operation indication | I/O operation indication |

## 13. Instruction format and addressing modes

An **instruction** tells the processor what operation to perform. An 8085 instruction can occupy one, two or three bytes.

### 13.1 One-byte instruction

The opcode and operand information, if any, are contained in one byte.

Example:

```asm
MOV A, B
```

### 13.2 Two-byte instruction

The first byte contains the opcode and the second byte contains an 8-bit immediate value or port address, depending on the instruction.

Example:

```asm
MVI A, 32H
```

### 13.3 Three-byte instruction

The first byte contains the opcode, followed by a 16-bit address or data value stored in two bytes.

Example:

```asm
LXI H, 2050H
```

The 16-bit value is stored in low-byte-first order in memory for the 8085 instruction format.

### 13.4 Addressing modes

An addressing mode describes how an instruction identifies its operand.

| Mode | Explanation | Example |
|---|---|---|
| Immediate | Operand is part of the instruction | `MVI A, 25H` |
| Register | Operand is in a register | `MOV A, B` |
| Direct | Instruction contains the memory address | `LDA 2050H` |
| Register indirect | A register pair holds the memory address | `MOV A, M` (HL points to memory) |
| Implied / inherent | Operand is implied by the instruction | `CMA` |

## 14. Instruction cycle, machine cycle and T-state

These three terms are related but not interchangeable.

### 14.1 T-state

A **T-state** is one clock period of the processor's timing system. It is the smallest basic timing unit used when describing 8085 bus operations.

### 14.2 Machine cycle

A **machine cycle** is the sequence of T-states required for one basic bus operation, such as:

- Opcode fetch.
- Memory read.
- Memory write.
- I/O read.
- I/O write.
- Interrupt acknowledge.

The number of T-states depends on the machine cycle.

### 14.3 Instruction cycle

An **instruction cycle** is the complete sequence of machine cycles needed to fetch and execute one instruction.

A simple instruction may need only one machine cycle. An instruction that reads additional bytes or accesses memory may require several machine cycles.

### Relationship

[
	ext{Instruction cycle} = 	ext{one or more machine cycles}
]

[
	ext{Machine cycle} = 	ext{one or more T-states}
]

### Example: conceptual memory read

A memory-read operation involves the processor presenting an address, asserting the read control signal, receiving data and completing the transfer. The exact timing is represented in a timing diagram using T-states.

### Wait states

If a memory or I/O device is slower than the processor, READY can be used to insert wait states. A wait state extends the bus operation so that the external device has sufficient time to respond.

## 15. Interrupt system

An **interrupt** is a request that causes the processor to suspend its current program flow temporarily and execute an interrupt service routine, provided the request is accepted.

The 8085 provides five hardware interrupt inputs.

### 15.1 Interrupt types

| Interrupt | Maskable? | Vectored? | Vector address |
|---|---|---|---|
| TRAP | No | Yes | 0024H |
| RST 7.5 | Yes | Yes | 003CH |
| RST 6.5 | Yes | Yes | 0034H |
| RST 5.5 | Yes | Yes | 002CH |
| INTR | Yes | No | External device supplies instruction |

### 15.2 Priority order

From highest to lowest priority:

[
oxed{	ext{TRAP} > 	ext{RST 7.5} > 	ext{RST 6.5} > 	ext{RST 5.5} > 	ext{INTR}}
]

### 15.3 Important differences

- **TRAP:** Non-maskable and highest priority. It is edge- and level-sensitive.
- **RST 7.5:** Maskable, vectored and edge-triggered.
- **RST 6.5:** Maskable, vectored and level-triggered.
- **RST 5.5:** Maskable, vectored and level-triggered.
- **INTR:** Maskable and non-vectored. The external device provides the instruction that determines the service routine entry.

### 15.4 Interrupt Enable and Disable

The 8085 provides instructions to enable and disable maskable interrupts. Individual RST 7.5, RST 6.5 and RST 5.5 masks can also be controlled through the interrupt-mask mechanism.

**Viva point:** TRAP cannot be disabled by the normal interrupt-disable instruction because it is non-maskable.

## 16. Serial I/O and DMA-related signals

### 16.1 Serial input and output

The 8085 provides two serial data pins:

- **SID:** Serial Input Data.
- **SOD:** Serial Output Data.

The RIM instruction can read the serial input bit along with interrupt-related status. The SIM instruction can control serial output and interrupt masks.

These pins provide simple serial data handling; they are not a complete modern serial communication controller.

### 16.2 Direct Memory Access (DMA)

DMA allows a device or DMA controller to transfer data to or from memory without requiring the processor to execute an instruction for every byte transferred.

In the 8085, the HOLD and HLDA signals support bus handover:

1. An external bus master requests control using HOLD.
2. The processor completes the current bus activity and acknowledges using HLDA.
3. The processor releases the relevant buses.
4. The external bus master can perform the transfer.
5. When the request is removed, the processor resumes bus control.

**Important:** DMA is a system-level transfer technique. HOLD and HLDA are the 8085 signals used to support bus relinquishment.

## 17. Reset and clock concepts

### 17.1 Reset

Reset initializes the processor so that program execution begins from a known state.

For the 8085:

- RESET IN̅ is active low.
- The program counter is reset to 0000H.
- Interrupt enable is disabled.
- The processor enters its reset state and begins normal execution after reset is released and the required conditions are met.

### 17.2 Clock

The clock provides the timing reference that synchronizes internal operations and external bus transfers.

- X1 and X2 are used with the external frequency-determining component in the standard configuration.
- CLK OUT provides a clock reference for compatible external devices.
- Timing diagrams express bus operations in terms of clock periods (T-states).

## 18. Worked examples

### Example 1 — Maximum addressable memory

**Question:** The 8085 has a 16-bit address bus. How many distinct byte locations can it address?

**Solution:**

[
2^{16}=65,536	ext{ locations}
]

Since each location stores one byte:

[
65,536	ext{ bytes}=64	imes 1024=64	ext{ KB}
]

**Answer: 64 KB.**

### Example 2 — Why is the data bus bidirectional?

During a memory read, memory sends a byte to the processor. During a memory write, the processor sends a byte to memory. Therefore, data must travel in both directions, so the data bus is bidirectional.

### Example 3 — Register pair

**Question:** If H = 20H and L = 50H, what 16-bit address is represented by HL?

**Solution:** H is the high-order byte and L is the low-order byte.

[
HL=2050H
]

If the instruction is `MOV A, M`, the accumulator receives the byte stored at memory address 2050H.

### Example 4 — Simple addition and flags

Consider:

```asm
MVI A, 25H
ADI 15H
```

The arithmetic is:

[
25H+15H=3AH
]

The accumulator contains 3AH. The result is non-zero, its most significant bit is 0, and it contains four 1 bits, so Z = 0, S = 0 and P = 1. There is no carry out of bit 7, so CY = 0. There is no carry from bit 3 to bit 4, so AC = 0.

### Example 5 — Identify the bus operation

| Situation | IO/M | Control signal |
|---|---:|---|
| Read a byte from memory | 0 | RD̅ active |
| Write a byte to memory | 0 | WR̅ active |
| Read from an I/O port | 1 | RD̅ active |
| Write to an I/O port | 1 | WR̅ active |

The control signals are active low. The table shows the logical operation, not the complete timing waveform.

## 19. Common misconceptions

| Incorrect idea | Correct understanding |
|---|---|
| 8-bit processor means only 256 memory locations | The 16-bit address bus gives 65,536 byte addresses |
| AD0–AD7 are always data lines | They carry the lower address first and data later |
| ALE performs the read operation | ALE enables the external latch to capture the lower address |
| Address bus is bidirectional | The 8085 address bus is output from the processor |
| Data bus is unidirectional | The data bus is bidirectional |
| PC stores the current data byte | PC stores the address of the next instruction byte to be fetched |
| SP is the same as PC | SP points to the stack; PC tracks instruction flow |
| Every instruction changes all flags | Only specified instructions update particular flags |
| All interrupts are maskable | TRAP is non-maskable |
| Every instruction takes one machine cycle | Instructions can require multiple machine cycles |

## 20. Quick revision sheet

<details>
<summary><strong>8085 specifications</strong></summary>

- 8-bit microprocessor.
- 16-bit address bus.
- 8-bit bidirectional data bus.
- 64 KB addressable memory space.
- 40-pin IC in the standard package.
- Six general-purpose registers: B, C, D, E, H and L.
- 16-bit PC and SP.
- Five condition flags: S, Z, AC, P and CY.
</details>

<details>
<summary><strong>Important bus and control signals</strong></summary>

| Signal | Remember |
|---|---|
| AD0–AD7 | Multiplexed lower address and data |
| A8–A15 | Higher-order address |
| ALE | Latches lower address |
| RD̅ | Active-low read |
| WR̅ | Active-low write |
| IO/M | 0 = memory, 1 = I/O |
| READY | Wait-state coordination |
| HOLD | Bus request |
| HLDA | Bus-hold acknowledgement |
| SID / SOD | Serial input / output |
</details>

<details>
<summary><strong>Interrupt priority and vectors</strong></summary>

| Priority | Interrupt | Vector |
|---:|---|---|
| 1 | TRAP | 0024H |
| 2 | RST 7.5 | 003CH |
| 3 | RST 6.5 | 0034H |
| 4 | RST 5.5 | 002CH |
| 5 | INTR | Non-vectored |
</details>

<details>
<summary><strong>Register and flag reminders</strong></summary>

- BC, DE and HL are register pairs.
- M means the memory location addressed by HL.
- PC stores the next instruction-byte address.
- SP points to the top of the stack.
- PSW combines accumulator and flag register.
- S = sign, Z = zero, AC = auxiliary carry, P = parity, CY = carry.
</details>

## 21. Viva questions with answers

### Fundamentals

**Q1. What is a microprocessor?**  
A programmable integrated circuit that fetches, decodes and executes instructions to process data and control a system.

**Q2. Why is 8085 called an 8-bit microprocessor?**  
Its ALU and data path are primarily organized around 8-bit operations, and its external data bus is 8 bits wide.

**Q3. Why does the 8085 have a 16-bit address bus?**  
To identify (2^{16}), or 65,536, distinct byte locations.

**Q4. What is the maximum memory space addressable by 8085?**  
64 KB.

**Q5. What is the difference between a microprocessor and a microcontroller?**  
A microprocessor mainly provides CPU functionality and typically needs external memory and I/O. A microcontroller integrates a CPU with memory and peripherals on one chip.

### Architecture and registers

**Q6. What are the main blocks of the 8085?**  
ALU, accumulator, general-purpose registers, flag register, instruction register and decoder, timing/control unit, interrupt control and serial I/O control.

**Q7. What is the function of the accumulator?**  
It is the main 8-bit register used to hold an operand and the result of many ALU operations.

**Q8. Name the general-purpose registers.**  
B, C, D, E, H and L.

**Q9. Which register pairs are available?**  
BC, DE and HL.

**Q10. What is the function of the program counter?**  
It holds the address of the next instruction byte to be fetched.

**Q11. What is the function of the stack pointer?**  
It holds the address of the top of the stack.

**Q12. What does M represent in an instruction?**  
The memory location whose address is held in the HL register pair.

### Buses and pins

**Q13. What are the three bus groups?**  
Address bus, data bus and control bus.

**Q14. Why is the address bus unidirectional?**  
The processor outputs the address of the memory location or I/O port it wants to access.

**Q15. Why is the data bus bidirectional?**  
Data can be read into the processor or written from the processor to an external device.

**Q16. Why are AD0–AD7 multiplexed?**  
To share physical pins between the lower address byte and the data byte.

**Q17. What is the function of ALE?**  
It enables an external latch to capture the lower address from AD0–AD7.

**Q18. What is the role of IO/M?**  
It identifies whether the current operation is a memory operation or an I/O operation.

**Q19. What do RD̅ and WR̅ indicate?**  
They are active-low control outputs for read and write operations.

**Q20. What is READY used for?**  
It allows the processor to wait for slower memory or I/O devices by inserting wait states.

**Q21. Differentiate HOLD and HLDA.**  
HOLD is an input requesting the buses; HLDA is the processor's acknowledgement that it has released them.

### Timing and interrupts

**Q22. What is a T-state?**  
One clock period in the processor's timing sequence.

**Q23. What is a machine cycle?**  
A group of T-states required for one basic bus operation.

**Q24. What is an instruction cycle?**  
The complete sequence of machine cycles required to fetch and execute an instruction.

**Q25. Name the five hardware interrupts.**  
TRAP, RST 7.5, RST 6.5, RST 5.5 and INTR.

**Q26. Which interrupt has the highest priority?**  
TRAP.

**Q27. Which interrupt is non-maskable?**  
TRAP.

**Q28. Which interrupt is non-vectored?**  
INTR.

**Q29. What are SID and SOD?**  
Serial Input Data and Serial Output Data pins.

**Q30. What is the purpose of reset?**  
To initialize the processor into a known state before program execution.

## 22. Suggested diagrams to practise

Practise drawing these neatly in your lab notebook and be prepared to explain every labelled block:

1. **8085 functional block diagram** — ALU, accumulator, registers, flags, instruction decoder, timing/control and interrupt/serial blocks.
2. **8085 pin diagram** — Group pins by address/data, control/status, interrupt, serial, clock, reset and power.
3. **8085 bus architecture** — 16-bit address path, 8-bit data path and control signals.
4. **AD0–AD7 demultiplexing** — Show ALE, external latch, latched A0–A7 and the data bus.
5. **Memory read and write flow** — Show address selection, IO/M, RD̅/WR̅ and data direction.
6. **Interrupt priority diagram** — TRAP, RST 7.5, RST 6.5, RST 5.5 and INTR.

---

## Lab 1 — Final checklist

- [ ] I can define a microprocessor and explain the role of the 8085.
- [ ] I can state the 8085's important specifications.
- [ ] I can draw and explain its internal block diagram.
- [ ] I can identify all registers and explain PC, SP and flags.
- [ ] I can distinguish address, data and control buses.
- [ ] I can explain multiplexing and ALE-based demultiplexing.
- [ ] I can explain RD̅, WR̅, IO/M, READY, HOLD and HLDA.
- [ ] I can distinguish instruction cycle, machine cycle and T-state.
- [ ] I can list the interrupts in priority order with their vector addresses.
- [ ] I can answer the viva questions without relying only on memorized definitions.

## References and study note

This is an explanatory study handbook prepared for the introductory 8085 microprocessor laboratory. Use the instructor's lecture notes, the exact trainer-kit manual and the prescribed 8085 reference manual for kit-specific pin connections, timing waveforms and practical procedures. Signal descriptions here are conceptual; exact electrical timing should be studied from the processor datasheet.

---

<p align="center">
  <sub>CS22003 · Lab 1 — Introduction to Microprocessors · NIT Silchar</sub>
</p>
