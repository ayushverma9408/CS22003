# Lab 10 — Conversion of a Two-Digit BCD Number to Binary

**CS22003 — Digital Logic and Microprocessor Laboratory | NIT Silchar**

## 1. Aim
To write, execute and verify an 8085 assembly-language program to convert a two-digit BCD number into its equivalent binary (hexadecimal) number.

## 2. Theory
In packed BCD (Binary-Coded Decimal), two decimal digits are stored in one byte. The upper nibble represents the tens digit and the lower nibble represents the units digit.

For example:
- Decimal number: 47
- Packed BCD representation: 47H
- Binary/hexadecimal representation of decimal 47: 2FH

The conversion is:

\[
\text{Binary value} = (\text{tens digit} \times 10) + \text{units digit}
\]

The program extracts the two BCD digits, multiplies the tens digit by repeated addition, and adds the units digit.

> **Representation assumption:** Since the whiteboard only says “a 2-digit BCD number”, this handbook uses packed BCD: one byte at 2050H, with tens in the upper nibble and units in the lower nibble. The output is one 8-bit binary value at 2051H. The input must be valid packed BCD (each nibble from 0 to 9).

## 3. Memory organisation

| Address | Purpose | Example |
|---|---|---:|
| 2050H | Packed BCD input | 47H |
| 2051H | Binary output | 2FH |
| 2000H onward | Program | — |

## 4. Algorithm
1. Read the packed BCD byte from 2050H.
2. Preserve the original byte temporarily.
3. Mask the lower nibble to extract the units digit and store it in C.
4. Mask the upper nibble and rotate it right four times to obtain the tens digit.
5. Initialise A to zero and D to ten.
6. Add the tens digit to A ten times using a loop.
7. Add the units digit to the accumulated result.
8. Store the binary result at 2051H and halt.

## 5. Flowchart

\`\`\`mermaid
flowchart TD
 A([Start]) --> B[Read packed BCD from 2050H]
 B --> C[Extract units nibble into C]
 C --> D[Extract tens nibble into B]
 D --> E[Initialise A=00H and D=0AH]
 E --> F[Add tens digit to A]
 F --> G[Decrement D]
 G --> H{D = 0?}
 H -- No --> F
 H -- Yes --> I[Add units digit C]
 I --> J[Store result at 2051H]
 J --> K([HLT])
\`\`\`

## 6. 8085 assembly-language program

**Program starting address: 2000H**

\`\`\`asm
        LDA 2050H
        MOV B, A

        ANI 0FH
        MOV C, A

        MOV A, B
        ANI F0H
        RRC
        RRC
        RRC
        RRC
        MOV B, A

        MVI A, 00H
        MVI D, 0AH

LOOP:   ADD B
        DCR D
        JNZ LOOP

        ADD C
        STA 2051H
        HLT
\`\`\`

## 7. Instruction explanation

| Instruction | Purpose |
|---|---|
| `LDA 2050H` | Loads the packed BCD byte into A. |
| `MOV B,A` | Preserves the packed BCD byte. |
| `ANI 0FH` | Keeps the lower nibble (units digit). |
| `MOV C,A` | Stores the units digit in C. |
| `MOV A,B` | Restores the original packed BCD byte. |
| `ANI F0H` | Keeps the upper nibble (tens digit) and clears the lower nibble. |
| Four `RRC` instructions | Move the upper nibble into the lower nibble position. |
| `MOV B,A` | Stores the tens digit in B. |
| `MVI A,00H` | Clears the accumulator for the running total. |
| `MVI D,0AH` | Sets the repeated-addition counter to ten. |
| `ADD B` | Adds the tens digit to the running total. |
| `DCR D` | Decrements the multiplication counter. |
| `JNZ LOOP` | Repeats until ten additions are completed. |
| `ADD C` | Adds the units digit. |
| `STA 2051H` | Stores the final binary value. |
| `HLT` | Stops execution. |

## 8. Instruction address, opcode and timing

| Address | Instruction | Machine code | Bytes | Machine cycles | T-states |
|---|---|---|---:|---:|---:|
| 2000H | LDA 2050H | 3A 50 20 | 3 | 4 | 13 |
| 2003H | MOV B,A | 47 | 1 | 1 | 4 |
| 2004H | ANI 0FH | E6 0F | 2 | 2 | 7 |
| 2006H | MOV C,A | 4F | 1 | 1 | 4 |
| 2007H | MOV A,B | 78 | 1 | 1 | 4 |
| 2008H | ANI F0H | E6 F0 | 2 | 2 | 7 |
| 200AH | RRC | 0F | 1 | 1 | 4 |
| 200BH | RRC | 0F | 1 | 1 | 4 |
| 200CH | RRC | 0F | 1 | 1 | 4 |
| 200DH | RRC | 0F | 1 | 1 | 4 |
| 200EH | MOV B,A | 47 | 1 | 1 | 4 |
| 200FH | MVI A,00H | 3E 00 | 2 | 2 | 7 |
| 2011H | MVI D,0AH | 16 0A | 2 | 2 | 7 |
| 2013H | LOOP: ADD B | 80 | 1 | 1 | 4 |
| 2014H | DCR D | 15 | 1 | 1 | 5 |
| 2015H | JNZ LOOP | C2 13 20 | 3 | 3 taken / 2 not taken | 10 / 7 |
| 2018H | ADD C | 81 | 1 | 1 | 4 |
| 2019H | STA 2051H | 32 51 20 | 3 | 4 | 13 |
| 201CH | HLT | 76 | 1 | 1 | 7 |

**Program size:** 29 bytes.

**Execution timing:** Initialisation and digit extraction take 73 T-states. The repeated-addition loop takes 9 × (4 + 5 + 10) + (4 + 5 + 7) = 187 T-states. Adding the units, storing the result and halting takes 24 T-states. Total = **284 T-states**, excluding external wait states.

## 9. Worked example and verification

Input packed BCD = 47H.

- Upper nibble = 4 (tens digit).
- Lower nibble = 7 (units digit).
- Decimal value = (4 × 10) + 7 = 47.
- 47 in hexadecimal/binary-byte form = 2FH.

| Address | Expected value | Meaning |
|---|---:|---|
| 2050H | 47H | Packed BCD input |
| 2051H | 2FH | Binary result (decimal 47) |

Additional checks:

| Packed BCD input | Decimal value | Expected output |
|---|---:|---:|
| 00H | 0 | 00H |
| 09H | 9 | 09H |
| 25H | 25 | 19H |
| 59H | 59 | 3BH |
| 99H | 99 | 63H |

## 10. Execution procedure
1. Enter the program starting at 2000H.
2. Store a valid packed BCD byte at 2050H.
3. Execute the program.
4. Examine memory location 2051H.
5. Convert the output byte to decimal to verify that it matches the original BCD value.

## 11. Precautions
- This program assumes packed BCD, not two separate unpacked BCD bytes.
- Each nibble of the input must be between 0 and 9; values such as A5H are not valid packed BCD.
- The output is an 8-bit binary value, not an ASCII character.
- The largest valid input, 99 decimal, fits in one byte (63H).
- The repeated-addition loop must execute exactly ten times.

## 12. Result
The 8085 program converts a valid two-digit packed BCD input into its equivalent 8-bit binary value and stores the result at 2051H.

## 13. Viva questions
1. **What is BCD?** A representation in which each decimal digit is encoded using four bits.
2. **What is packed BCD?** Two decimal digits stored in one byte, one digit per nibble.
3. **What does 47H represent in packed BCD?** Decimal 47.
4. **What is the binary-byte equivalent of decimal 47?** 2FH.
5. **Why is ANI 0FH used?** To isolate the units digit.
6. **Why is ANI F0H used?** To isolate the tens digit.
7. **Why are four RRC instructions used?** To shift the upper nibble into the lower nibble position.
8. **How is multiplication by ten implemented?** By adding the tens digit ten times.
9. **What is the largest two-digit BCD value?** 99 decimal.
10. **Where is the converted result stored?** At memory location 2051H.

---
**CS22003 · Lab 10 · BCD-to-binary conversion**
