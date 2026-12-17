# Lab 3 — 16-bit Addition and 8-bit Subtraction (8085)

**CS22003 — Digital Logic and Microprocessor Laboratory | NIT Silchar**

This document contains two experiments:
- **Experiment A:** Addition of two 16-bit unsigned numbers.
- **Experiment B:** Subtraction of two 8-bit unsigned numbers with borrow detection.

# Experiment A — Addition of Two 16-bit Numbers

## A1. Aim
To write and execute an 8085 assembly-language program to add two 16-bit unsigned hexadecimal numbers, store the 16-bit result in memory, and store the final carry separately.

## A2. Apparatus / software
8085 trainer kit or simulator, monitor / assembler interface, power supply and connecting accessories if using hardware.

## A3. Theory
Although the 8085 has an 8-bit ALU, it can perform 16-bit addition using register pairs. BC, DE and HL are 16-bit pairs. The DAD instruction adds a register pair to HL.

For two 16-bit unsigned numbers, the sum can require 17 bits. The lower 16 bits are stored in memory and the extra bit is indicated by CY.

- 16-bit range: 0000H to FFFFH.
- Stored result = (N1 + N2) modulo 65536.
- Carry = 1 if N1 + N2 exceeds FFFFH.

The LHLD instruction loads L from the specified memory address and H from the next address. SHLD stores L at the specified address and H at the next address.

## A4. Memory organisation

| Address | Purpose | Example |
|---|---|---:|
| 2050H | First number, low byte | 75H |
| 2051H | First number, high byte | 9AH |
| 2052H | Second number, low byte | 92H |
| 2053H | Second number, high byte | 8BH |
| 2054H | Sum, low byte | 07H |
| 2055H | Sum, high byte | 26H |
| 2056H | Carry byte | 01H |
| 2000H–2011H | Program storage | Program bytes |

**Byte order:** Low byte is stored at the lower memory address and high byte at the next address. Thus 9A75H is stored as 75H at 2050H and 9AH at 2051H.

Example: 9A75H + 8B92H = 12607H. Stored 16-bit result = 2607H; carry = 01H.

## A5. Algorithm
1. Load the first 16-bit number from 2050H–2051H into HL.
2. Exchange HL and DE to preserve the first number in DE.
3. Load the second 16-bit number from 2052H–2053H into HL.
4. Execute DAD D to add DE to HL.
5. Store HL at 2054H–2055H.
6. Load 00H into A without modifying CY.
7. Execute ACI 00H to convert CY into 00H or 01H.
8. Store the carry at 2056H.

## A6. Program flowchart

~~~mermaid
flowchart TD
 S([Start]) --> A[LHLD 2050H: load first number]
 A --> B[XCHG: preserve first number in DE]
 B --> C[LHLD 2052H: load second number]
 C --> D[DAD D: add DE to HL]
 D --> E[SHLD 2054H: store 16-bit result]
 E --> F[MVI A,00H]
 F --> G[ACI 00H: convert CY into byte]
 G --> H[STA 2056H: store carry]
 H --> T([Stop])
~~~

## A7. 8085 assembly program

**Starting address: 2000H**

~~~asm
        LHLD 2050H     ; HL = first 16-bit number
        XCHG           ; DE = first number
        LHLD 2052H     ; HL = second 16-bit number
        DAD D          ; HL = HL + DE; CY indicates overflow
        SHLD 2054H     ; Store L at 2054H and H at 2055H
        MVI A, 00H     ; Clear A without affecting CY
        ACI 00H        ; A = 00H + 00H + CY
        STA 2056H      ; Store final carry
~~~

## A8. Instruction meaning and usage

| Instruction | Meaning | Usage |
|---|---|---|
| LHLD address | L ← memory[address], H ← memory[address+1] | Load a 16-bit number into HL |
| XCHG | Exchange HL and DE | Preserve first operand in DE |
| DAD D | HL ← HL + DE | Add the two 16-bit operands |
| SHLD address | Store L at address and H at address+1 | Save 16-bit result |
| MVI A,00H | A ← 00H; flags unchanged | Prepare to extract CY |
| ACI 00H | A ← A + 00H + CY | Convert carry to 00H / 01H |
| STA address | memory[address] ← A | Store carry byte |

## A9. Instruction address, opcode and timing table

| Instruction address | Instruction | Opcode bytes (hex) | Bytes | Machine cycles | T-states |
|---:|---|---|---:|---:|---:|
| 2000H | LHLD 2050H | 2A 50 20 | 3 | 5 | 16 |
| 2003H | XCHG | EB | 1 | 1 | 4 |
| 2004H | LHLD 2052H | 2A 52 20 | 3 | 5 | 16 |
| 2007H | DAD D | 19 | 1 | 1 | 10 |
| 2008H | SHLD 2054H | 22 54 20 | 3 | 5 | 16 |
| 200BH | MVI A,00H | 3E 00 | 2 | 2 | 7 |
| 200DH | ACI 00H | CE 00 | 2 | 2 | 7 |
| 200FH | STA 2056H | 32 56 20 | 3 | 4 | 13 |
| **Total** | | | **18** | **25** | **89** |

## A10. Instruction-wise execution flow

| Step | Instruction | Processor action | Result |
|---:|---|---|---|
| 1 | LHLD 2050H | Read two consecutive bytes | HL = first number |
| 2 | XCHG | Exchange HL and DE | DE = first number |
| 3 | LHLD 2052H | Read second number | HL = second number |
| 4 | DAD D | Add DE to HL | HL = lower 16-bit sum; CY = overflow |
| 5 | SHLD 2054H | Store L and H | 2054H–2055H = sum |
| 6 | MVI A,00H | Load zero, flags unchanged | A = 00H; CY retained |
| 7 | ACI 00H | Add CY to zero | A = 00H or 01H |
| 8 | STA 2056H | Store A | 2056H = carry |

## A11. Machine-cycle breakdown

| Instruction | Machine-cycle sequence | Machine cycles | T-states |
|---|---|---:|---:|
| LHLD address | Opcode fetch + two address-byte reads + two memory-data reads | 5 | 16 |
| XCHG | Opcode fetch | 1 | 4 |
| DAD D | Opcode fetch and internal 16-bit addition timing | 1 | 10 |
| SHLD address | Opcode fetch + two address-byte reads + two memory writes | 5 | 16 |
| MVI A,data | Opcode fetch + immediate-data read | 2 | 7 |
| ACI data | Opcode fetch + immediate-data read | 2 | 7 |
| STA address | Opcode fetch + two address-byte reads + memory write | 4 | 13 |

## A12. Execution procedure
1. Reset the trainer / simulator.
2. Enter program bytes from 2000H.
3. Enter the first number at 2050H–2051H, low byte first.
4. Enter the second number at 2052H–2053H, low byte first.
5. Verify the program and input bytes.
6. Set PC to 2000H and execute using the trainer's monitor procedure.
7. Examine 2054H, 2055H and 2056H.
8. Reconstruct the result with high byte followed by low byte.
9. Repeat with a carry-generating input.

## A13. Observation and verification

| Test | First number | Second number | Mathematical sum | 2055H:2054H | 2056H carry |
|---:|---:|---:|---:|---:|---:|
| 1 | 1234H | 1111H | 2345H | 2345H | 00H |
| 2 | 9A75H | 8B92H | 12607H | 2607H | 01H |
| 3 | FFFFH | 0001H | 10000H | 0000H | 01H |
| 4 | 0000H | 0000H | 00000H | 0000H | 00H |

Verification: combine 2055H as the high byte and 2054H as the low byte. Check the extra carry at 2056H.

## A14. Precautions
- Store each input low byte first, then high byte.
- Check both LHLD addresses and the SHLD output address.
- Do not modify flags between DAD D and ACI 00H.
- Remember that SHLD stores L first and H at the next address.
- Verify all three output locations.

## A15. Result / conclusion
The 8085 program for addition of two 16-bit unsigned numbers was written and executed. The lower 16-bit sum was stored at 2054H–2055H and the final carry at 2056H.

## A16. Viva questions
1. **Why use register pairs for 16-bit data?** Each general-purpose register is 8 bits wide.
2. **What does LHLD do?** Loads L and H from two consecutive memory locations.
3. **What does SHLD do?** Stores L and H in two consecutive memory locations.
4. **What does XCHG do?** Exchanges HL and DE.
5. **What does DAD D do?** Adds DE to HL.
6. **Where is overflow from DAD recorded?** In CY.
7. **Why can 16-bit addition need 17 bits?** FFFFH + FFFFH exceeds the 16-bit range.
8. **Why store carry separately?** HL can hold only 16 bits.
9. **What is the byte order in this program?** Low byte at lower address, high byte at next address.
10. **Does MVI affect CY?** No.

---

# Experiment B — Subtraction of Two 8-bit Numbers

## B1. Aim
To write and execute an 8085 assembly-language program to subtract an 8-bit unsigned subtrahend from an 8-bit unsigned minuend, store the difference, and record the borrow separately.

## B2. Theory
The SUB instruction performs A ← A − source. The minuend must be in A and the subtrahend must be in the specified source register.

For unsigned subtraction:
- If minuend ≥ subtrahend, no borrow occurs and CY = 0.
- If minuend < subtrahend, a borrow occurs and CY = 1.
- The 8-bit result is represented modulo 256.

**Example:** 25H − 3AH = −15H. The 8-bit stored representation is EBH, and CY=1 indicates borrow.

**Important:** After 8085 SUB, CY=1 indicates borrow. Do not interpret the subtraction carry flag in the same way as the addition carry-out.

## B3. Memory organisation

| Address | Purpose | Example content |
|---|---|---:|
| 2050H | Minuend | 25H |
| 2051H | Subtrahend | 3AH |
| 2052H | 8-bit difference | EBH |
| 2053H | Borrow byte | 01H |
| 2000H–2011H | Program storage | Program bytes |

## B4. Algorithm
1. Load the subtrahend from 2051H into A.
2. Copy it into B.
3. Load the minuend from 2050H into A.
4. Execute SUB B; A becomes minuend minus subtrahend.
5. Store the difference at 2052H.
6. Load 00H into A without modifying CY.
7. Execute ACI 00H to convert CY into 00H or 01H.
8. Store the borrow byte at 2053H.

## B5. Program flowchart

~~~mermaid
flowchart TD
 S([Start]) --> A[Load subtrahend from 2051H]
 A --> B[Copy A into B]
 B --> C[Load minuend from 2050H]
 C --> D[SUB B]
 D --> E[Store difference at 2052H]
 E --> F[MVI A,00H]
 F --> G[ACI 00H: convert borrow flag to byte]
 G --> H[Store borrow at 2053H]
 H --> T([Stop])
~~~

## B6. 8085 assembly program

**Starting address: 2000H**

~~~asm
        LDA 2051H      ; Load subtrahend into A
        MOV B, A       ; Preserve subtrahend in B
        LDA 2050H      ; Load minuend into A
        SUB B          ; A = minuend - subtrahend; CY indicates borrow
        STA 2052H      ; Store 8-bit difference
        MVI A, 00H     ; Clear A without changing CY
        ACI 00H        ; A = 00H + 00H + CY
        STA 2053H      ; Store borrow as 00H or 01H
~~~

**Why this load order?** SUB B always calculates A − B. Therefore B must contain the subtrahend and A must contain the minuend immediately before SUB B. Reversing the operands calculates the opposite subtraction.

## B7. Instruction meaning and usage

| Instruction | Meaning | Usage |
|---|---|---|
| LDA address | A ← memory[address] | Read minuend / subtrahend |
| MOV B,A | B ← A | Preserve subtrahend |
| SUB B | A ← A − B | Calculate difference |
| STA address | memory[address] ← A | Store difference / borrow |
| MVI A,00H | A ← 00H; flags unchanged | Prepare to extract CY |
| ACI 00H | A ← A + 00H + CY | Convert borrow flag into byte |

## B8. Instruction address, opcode and timing table

| Instruction address | Instruction | Opcode bytes (hex) | Bytes | Machine cycles | T-states |
|---:|---|---|---:|---:|---:|
| 2000H | LDA 2051H | 3A 51 20 | 3 | 4 | 13 |
| 2003H | MOV B,A | 47 | 1 | 1 | 4 |
| 2004H | LDA 2050H | 3A 50 20 | 3 | 4 | 13 |
| 2007H | SUB B | 90 | 1 | 1 | 4 |
| 2008H | STA 2052H | 32 52 20 | 3 | 4 | 13 |
| 200BH | MVI A,00H | 3E 00 | 2 | 2 | 7 |
| 200DH | ACI 00H | CE 00 | 2 | 2 | 7 |
| 200FH | STA 2053H | 32 53 20 | 3 | 4 | 13 |
| **Total** | | | **18** | **22** | **74** |

## B9. Instruction-wise execution flow

| Step | Instruction | Processor action | Result |
|---:|---|---|---|
| 1 | LDA 2051H | Read subtrahend | A = subtrahend |
| 2 | MOV B,A | Copy A into B | B = subtrahend |
| 3 | LDA 2050H | Read minuend | A = minuend |
| 4 | SUB B | Subtract B from A | A = difference; CY = borrow |
| 5 | STA 2052H | Store A | 2052H = difference |
| 6 | MVI A,00H | Load zero, flags unchanged | A = 00H; CY retained |
| 7 | ACI 00H | Add zero plus CY | A = 00H or 01H |
| 8 | STA 2053H | Store A | 2053H = borrow |

## B10. Machine-cycle breakdown

| Instruction | Machine-cycle sequence | Machine cycles | T-states |
|---|---|---:|---:|
| LDA address | Opcode fetch + two address-byte reads + memory read | 4 | 13 |
| MOV B,A | Opcode fetch | 1 | 4 |
| SUB B | Opcode fetch | 1 | 4 |
| STA address | Opcode fetch + two address-byte reads + memory write | 4 | 13 |
| MVI A,data | Opcode fetch + immediate-data read | 2 | 7 |
| ACI data | Opcode fetch + immediate-data read | 2 | 7 |

## B11. Execution procedure
1. Reset the trainer / simulator.
2. Enter program bytes beginning at 2000H.
3. Store the minuend at 2050H and subtrahend at 2051H.
4. Verify all bytes.
5. Set PC to 2000H and execute using the trainer's monitor procedure.
6. Examine 2052H and 2053H.
7. Test both a no-borrow and a borrow case.
8. Record the actual observed output.

## B12. Observation and verification

| Test | Minuend (2050H) | Subtrahend (2051H) | Mathematical difference | Expected 2052H | Expected borrow 2053H |
|---:|---:|---:|---:|---:|---:|
| 1 | 35H | 12H | 23H | 23H | 00H |
| 2 | 25H | 3AH | −15H | EBH | 01H |
| 3 | 80H | 01H | 7FH | 7FH | 00H |
| 4 | 00H | 01H | −01H | FFH | 01H |

Verification: when minuend is smaller than subtrahend, the 8-bit result is modulo 256 and the borrow byte should be 01H.

## B13. Precautions
- Identify minuend and subtrahend correctly.
- Load the subtrahend into B and minuend into A before SUB B.
- Do not reverse the operand order.
- Do not modify flags between SUB B and ACI 00H.
- Remember CY=1 after SUB indicates borrow.
- Verify difference and borrow locations separately.

## B14. Result / conclusion
The 8085 program for subtraction of two 8-bit unsigned numbers was written and executed. The difference was stored at 2052H and the borrow status at 2053H.

## B15. Viva questions
1. **What is a minuend?** The number from which another number is subtracted.
2. **What is a subtrahend?** The number being subtracted.
3. **What does SUB B do?** It subtracts B from A.
4. **What does CY=1 mean after SUB?** An unsigned borrow occurred.
5. **Why is 00H − 01H stored as FFH?** The 8-bit result is modulo 256.
6. **Is FFH always negative?** No; it is 255 unsigned or −1 in 8-bit two's-complement interpretation.
7. **Why does operand order matter?** SUB always calculates A minus the source operand.
8. **Does STA modify flags?** No.
9. **Why use ACI after SUB?** To convert CY / borrow into a byte for storage.
10. **How is borrow different from addition carry?** Borrow indicates that the unsigned minuend was smaller than the subtrahend.

---

## Combined Lab 3 precautions
- Enter each program at its specified start address.
- Keep program, input and output memory areas separate.
- Check opcode bytes and address-byte order.
- Test both carry/no-carry and borrow/no-borrow cases.
- Compare observed memory values with an independent manual calculation.
- Record actual observations rather than assuming the expected values were obtained.

**End of Lab 3**
