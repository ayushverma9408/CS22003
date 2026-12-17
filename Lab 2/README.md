# Lab 2 — Addition of Two 8-bit Numbers (8085)

**CS22003 — Digital Logic and Microprocessor Laboratory | NIT Silchar**

## 1. Aim
To write and execute an 8085 assembly-language program to add two 8-bit unsigned hexadecimal numbers stored in memory, save the lower 8-bit sum, and store the carry separately.

## 2. Apparatus / software
- 8085 microprocessor trainer kit or 8085 simulator.
- Monitor / assembler interface provided with the kit.
- Power supply and connecting accessories, if using hardware.

## 3. Theory
The 8085 is an 8-bit microprocessor. Arithmetic instructions commonly use the accumulator (A) as an implicit operand and destination. The ADD instruction adds its source operand to A.

For two unsigned 8-bit values, A and B:

- Maximum input value = FFH (255).
- Maximum sum = 1FEH (510), which may require 9 bits.
- The lower 8 bits are stored in A.
- The ninth bit is indicated by the Carry flag (CY).

Sum byte = (A + B) modulo 256. Carry = 1 when A + B exceeds FFH.

**Example:** 7AH + 8CH = 106H. The result byte is 06H and carry is 01H.

## 4. Memory organisation

| Address | Purpose | Example content |
|---|---|---:|
| 2050H | First 8-bit number | 7AH |
| 2051H | Second 8-bit number | 8CH |
| 2052H | Sum (lower 8 bits) | 06H |
| 2053H | Carry stored as a byte | 01H |
| 2000H–2011H | Program storage | Program bytes |

Each memory address stores one byte. Program and data locations are kept separate.

## 5. Algorithm
1. Load the first number from 2050H into A.
2. Copy A into register B.
3. Load the second number from 2051H into A.
4. Add B to A.
5. Store the lower 8-bit sum at 2052H.
6. Load 00H into A without disturbing CY.
7. Use ACI 00H to convert CY into 00H or 01H.
8. Store the carry byte at 2053H.

## 6. Program flowchart

~~~mermaid
flowchart TD
 S([Start]) --> A[Load first number from 2050H]
 A --> B[Copy A into B]
 B --> C[Load second number from 2051H]
 C --> D[ADD B]
 D --> E[Store sum at 2052H]
 E --> F[Load 00H into A]
 F --> G[ACI 00H: transfer CY into A]
 G --> H[Store carry at 2053H]
 H --> T([Stop])
~~~

## 7. 8085 assembly program

**Starting address: 2000H**

~~~asm
        LDA 2050H      ; Load first number into A
        MOV B, A       ; Preserve first number in B
        LDA 2051H      ; Load second number into A
        ADD B          ; A = A + B; CY may be set
        STA 2052H      ; Store lower 8-bit sum
        MVI A, 00H     ; A = 00H; MVI does not affect flags
        ACI 00H        ; A = 00H + 00H + CY, so A becomes 00H or 01H
        STA 2053H      ; Store carry byte
~~~

### Why MVI followed by ACI?
After ADD, CY contains the carry-out. MVI A,00H clears A but does not modify the flags. ACI 00H then adds the existing CY to zero, producing 00H or 01H. Do not place a flag-changing instruction between ADD B and ACI 00H.

## 8. Instruction meaning and usage

| Instruction | Meaning | Usage in this program |
|---|---|---|
| LDA address | A ← memory[address] | Read an input number |
| MOV B,A | B ← A | Preserve first operand |
| ADD B | A ← A + B | Add the two numbers |
| STA address | memory[address] ← A | Store sum or carry byte |
| MVI A,00H | A ← 00H | Prepare to extract CY; flags unchanged |
| ACI 00H | A ← A + 00H + CY | Convert CY into 00H or 01H |

## 9. Instruction address, opcode and timing table

The program begins at 2000H. A 16-bit address is encoded low byte first; therefore 2050H appears as 50 20 in the instruction bytes.

| Instruction address | Instruction | Opcode bytes (hex) | Bytes | Machine cycles | T-states |
|---:|---|---|---:|---:|---:|
| 2000H | LDA 2050H | 3A 50 20 | 3 | 4 | 13 |
| 2003H | MOV B,A | 47 | 1 | 1 | 4 |
| 2004H | LDA 2051H | 3A 51 20 | 3 | 4 | 13 |
| 2007H | ADD B | 80 | 1 | 1 | 4 |
| 2008H | STA 2052H | 32 52 20 | 3 | 4 | 13 |
| 200BH | MVI A,00H | 3E 00 | 2 | 2 | 7 |
| 200DH | ACI 00H | CE 00 | 2 | 2 | 7 |
| 200FH | STA 2053H | 32 53 20 | 3 | 4 | 13 |
| **Total** | | | **18** | **22** | **74** |

**Terms:** An opcode identifies the operation. Instruction bytes include the opcode and any operand/address bytes. A machine cycle is a bus-level operation such as opcode fetch, memory read or memory write. A T-state is one processor clock period. External wait states, if introduced, can increase execution time.

## 10. Instruction-wise execution flow

| Step | Instruction | Processor action | Result |
|---:|---|---|---|
| 1 | LDA 2050H | Read first operand | A = first number |
| 2 | MOV B,A | Copy A into B | B = first number |
| 3 | LDA 2051H | Read second operand | A = second number |
| 4 | ADD B | Add B to A | A = sum byte; CY = carry |
| 5 | STA 2052H | Store A | 2052H = sum byte |
| 6 | MVI A,00H | Load zero without changing flags | A = 00H; CY retained |
| 7 | ACI 00H | Add zero plus CY | A = 00H or 01H |
| 8 | STA 2053H | Store A | 2053H = carry byte |

## 11. Machine-cycle breakdown

| Instruction | Machine-cycle sequence | Machine cycles | T-states |
|---|---|---:|---:|
| LDA address | Opcode fetch + two address-byte reads + memory read | 4 | 13 |
| MOV B,A | Opcode fetch | 1 | 4 |
| ADD B | Opcode fetch | 1 | 4 |
| STA address | Opcode fetch + two address-byte reads + memory write | 4 | 13 |
| MVI A,data | Opcode fetch + immediate-data read | 2 | 7 |
| ACI data | Opcode fetch + immediate-data read | 2 | 7 |

## 12. Execution procedure
1. Reset the trainer kit / simulator.
2. Enter the program bytes sequentially from 2000H.
3. Enter the operands at 2050H and 2051H.
4. Verify the program bytes and data.
5. Set the program counter to 2000H and execute using the trainer's monitor procedure.
6. Examine memory locations 2052H and 2053H.
7. Repeat with a case that produces a carry.
8. Record actual observations.

## 13. Observation and verification

| Test | 2050H | 2051H | Mathematical sum | Expected 2052H | Expected 2053H |
|---:|---:|---:|---:|---:|---:|
| 1 | 12H | 23H | 35H | 35H | 00H |
| 2 | 7AH | 8CH | 106H | 06H | 01H |
| 3 | FFH | 01H | 100H | 00H | 01H |
| 4 | 00H | 00H | 000H | 00H | 00H |

Verification: 2052H must contain the lower eight bits of the sum. 2053H must contain 00H if no carry occurred, or 01H if carry occurred.

## 14. Precautions
- Enter hexadecimal values and opcode bytes carefully.
- Keep program and data memory areas separate.
- Do not modify flags between ADD B and ACI 00H.
- Remember that MVI does not affect the flags.
- Verify both output locations.
- Follow the trainer kit's prescribed reset and execution procedure.

## 15. Result / conclusion
The 8085 program for addition of two 8-bit unsigned numbers was written and executed. The lower 8-bit sum was stored at 2052H and the carry was stored separately at 2053H.

## 16. Viva questions
1. **Why can two 8-bit numbers produce a 9-bit sum?** Because FFH + FFH = 1FEH.
2. **Which register is the implicit destination of ADD?** Accumulator A.
3. **What does CY indicate after ADD?** Carry out of the most significant bit.
4. **Why is carry stored separately?** The accumulator can store only eight bits.
5. **Does MVI change the flags?** No.
6. **What does ACI do?** Adds immediate data and the current carry to A.
7. **What is the difference between opcode and operand?** Opcode specifies the operation; operand supplies data or an address.
8. **Why is 2050H encoded as 50 20?** The low-order address byte comes first.
9. **What is a machine cycle?** A bus operation such as opcode fetch or memory read.
10. **What is a T-state?** One processor clock period.

---
**End of Lab 2**
