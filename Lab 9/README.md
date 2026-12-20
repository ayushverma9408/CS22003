# Lab 9 — 8085 Assembly Language Programming

**CS22003 — Digital Logic and Microprocessor Laboratory | NIT Silchar**

This lab contains the two 8085 programming exercises recorded on the classroom whiteboard.

- **Experiment A:** Count the number of 1s and 0s in an 8-bit number.
- **Experiment B:** Arrange five 8-bit numbers in ascending order.

> **Implementation assumptions:** The board states the tasks but does not specify memory addresses, input count, or array size. The memory map and five-element example below are therefore explicit working assumptions that can be changed to match the instructor's actual setup.

---

# Experiment A — Count the number of 1s and 0s in a given number

## 1. Aim
To write, execute and verify an 8085 assembly-language program to count the number of set bits (1s) and cleared bits (0s) in an 8-bit number.

## 2. Theory
An 8-bit number contains exactly eight binary digits. Each digit is either 1 or 0. The program examines all eight bits and counts the set bits.

The 8085 rotate-right instruction `RRC` rotates the accumulator bits one position to the right. The bit shifted out of bit D0 is copied into the Carry flag and also appears in bit D7. By examining the Carry flag after each rotation, the program can determine whether the bit being examined was 1 or 0.

- Register D keeps the rotating copy of the input.
- Register B is the loop counter, initially 08H.
- Register C counts the number of 1s.
- The number of 0s is calculated as 8 minus the number of 1s.

## 3. Memory organisation

| Address | Purpose |
|---|---|
| 2050H | Input 8-bit number |
| 2051H | Number of 1s (output) |
| 2052H | Number of 0s (output) |
| 2000H onward | Program |

Example input: `ADH = 10101101B`. It contains five 1s and three 0s.

## 4. Algorithm
1. Load the input byte from 2050H.
2. Copy it into register D.
3. Initialise B to 08H and C to 00H.
4. Rotate the value in D right through the accumulator.
5. If the bit shifted into Carry is 1, increment C.
6. Decrement B and repeat until all eight bits have been examined.
7. Store C as the number of 1s.
8. Calculate 08H − C and store the result as the number of 0s.
9. Halt.

## 5. Flowchart

```mermaid
flowchart TD
 A([Start]) --> B[Load input and initialise B=08H, C=00H]
 B --> C[Copy D to A and execute RRC]
 C --> D[Copy rotated A back to D]
 D --> E{Carry = 1?}
 E -- Yes --> F[Increment C]
 E -- No --> G[Decrement B]
 F --> G
 G --> H{B = 0?}
 H -- No --> C
 H -- Yes --> I[Store C as count of 1s]
 I --> J[Calculate 8 minus C]
 J --> K[Store count of 0s]
 K --> L([HLT])
```

## 6. 8085 assembly-language program

**Program starting address: 2000H**

```asm
        LDA 2050H
        MOV D, A
        MVI B, 08H
        MVI C, 00H

LOOP:   MOV A, D
        RRC
        MOV D, A
        JNC ZERO
        INR C

ZERO:   DCR B
        JNZ LOOP

        MOV A, C
        STA 2051H

        MVI A, 08H
        SUB C
        STA 2052H
        HLT
```

## 7. Instruction explanation

| Instruction | Purpose |
|---|---|
| `LDA 2050H` | Loads the input byte into A. |
| `MOV D,A` | Keeps a working copy in D. |
| `MVI B,08H` | Sets the loop count to eight bits. |
| `MVI C,00H` | Initialises the 1s counter. |
| `MOV A,D` | Copies the working value into A before rotation. |
| `RRC` | Rotates A right; the original least-significant bit is placed in Carry. |
| `MOV D,A` | Saves the rotated value for the next iteration. |
| `JNC ZERO` | Skips the increment if the examined bit was zero. |
| `INR C` | Increments the count of 1s. |
| `DCR B` | Reduces the number of bits remaining. |
| `JNZ LOOP` | Repeats until eight bits have been examined. |
| `MOV A,C` | Copies the count of 1s into A. |
| `STA 2051H` | Stores the count of 1s. |
| `MVI A,08H` | Loads the total number of bits. |
| `SUB C` | Calculates 8 minus the number of 1s. |
| `STA 2052H` | Stores the count of 0s. |
| `HLT` | Stops execution. |

## 8. Instruction address, opcode and timing

| Address | Instruction | Machine code | Bytes | Machine cycles | T-states |
|---|---|---|---:|---:|---:|
| 2000H | LDA 2050H | 3A 50 20 | 3 | 4 | 13 |
| 2003H | MOV D,A | 57 | 1 | 1 | 4 |
| 2004H | MVI B,08H | 06 08 | 2 | 2 | 7 |
| 2006H | MVI C,00H | 0E 00 | 2 | 2 | 7 |
| 2008H | MOV A,D | 7A | 1 | 1 | 4 |
| 2009H | RRC | 0F | 1 | 1 | 4 |
| 200AH | MOV D,A | 57 | 1 | 1 | 4 |
| 200BH | JNC ZERO | D2 0F 20 | 3 | 3 taken / 2 not taken | 10 / 7 |
| 200EH | INR C | 0C | 1 | 1 | 4 |
| 200FH | DCR B | 05 | 1 | 1 | 4 |
| 2010H | JNZ LOOP | C2 08 20 | 3 | 3 taken / 2 not taken | 10 / 7 |
| 2013H | MOV A,C | 79 | 1 | 1 | 4 |
| 2014H | STA 2051H | 32 51 20 | 3 | 4 | 13 |
| 2017H | MVI A,08H | 3E 08 | 2 | 2 | 7 |
| 2019H | SUB C | 91 | 1 | 1 | 4 |
| 201AH | STA 2052H | 32 52 20 | 3 | 4 | 13 |
| 201DH | HLT | 76 | 1 | 1 | 7 |

**Program size:** 30 bytes.

Timing varies with the input bits because the conditional jump and increment are data-dependent. INR C and DCR B each take **4 T-states** on the 8085.

For each of the first seven iterations:
- Bit 0: MOV A,D (4) + RRC (4) + MOV D,A (4) + JNC taken (10) + DCR B (4) + JNZ taken (10) = **36 T-states**.
- Bit 1: the JNC is not taken (7) and INR C executes (4), giving **37 T-states**.

For the eighth iteration, JNZ is not taken, so the corresponding totals are **33 T-states** for bit 0 and **34 T-states** for bit 1. Initialisation takes 31 T-states and the output/store/halt section takes 48 T-states.

The all-zero baseline is 31 + 7 × 36 + 33 + 48 = 364 T-states. Each set bit adds one T-state, so for an input containing k set bits:

**Total = 364 + k T-states.**

For ADH, k = 5, giving **369 T-states**, excluding external wait states.

## 9. Worked example and verification

Input: `ADH`

`ADH = 1010 1101B`

| Bit examined | Bit value | Carry after RRC | 1s count |
|---:|---:|---:|---:|
| 1 | 1 | 1 | 1 |
| 2 | 0 | 0 | 1 |
| 3 | 1 | 1 | 2 |
| 4 | 0 | 0 | 2 |
| 5 | 1 | 1 | 3 |
| 6 | 1 | 1 | 4 |
| 7 | 0 | 0 | 4 |
| 8 | 1 | 1 | 5 |

Expected memory output:

| Address | Expected value | Meaning |
|---|---:|---|
| 2051H | 05H | Five 1s |
| 2052H | 03H | Three 0s |

Check: 05H + 03H = 08H, the total number of bits.

## 10. Execution procedure
1. Enter the program at 2000H.
2. Store the input byte at 2050H.
3. Execute the program.
4. Examine 2051H for the count of 1s.
5. Examine 2052H for the count of 0s.
6. Verify that both counts add up to eight.

## 11. Precautions
- The program is for an 8-bit input.
- The loop must execute exactly eight times.
- `RRC` examines the least-significant bit through the Carry flag.
- Do not insert a flag-modifying instruction between `RRC` and `JNC`.
- Enter and verify the input in hexadecimal.

## 12. Result
The program counts the set and cleared bits in the given 8-bit input and stores the two counts at 2051H and 2052H respectively.

## 13. Viva questions
1. **How many bits are present in an 8-bit number?** Eight.
2. **What does RRC do?** It rotates the accumulator right by one bit; bit D0 is copied to Carry and D7.
3. **Which flag is checked to identify the rotated-out bit?** Carry flag.
4. **What is the role of register C?** It counts the number of 1s.
5. **Why is the loop executed eight times?** Because the input contains eight bits.
6. **How is the number of 0s calculated?** By subtracting the number of 1s from eight.
7. **Does INR C affect the Carry flag?** No. INR affects S, Z and P, but not CY.
8. **What is the output for FFH?** Eight 1s and zero 0s.
9. **What is the output for 00H?** Zero 1s and eight 0s.
10. **Why is a copy of the input kept in D?** So the original input can be rotated repeatedly without reloading memory.

---

# Experiment B — Arrange numbers in ascending order

## 1. Aim
To write, execute and verify an 8085 assembly-language program to arrange a set of numbers in ascending order.

## 2. Theory
Ascending order means arranging values from the smallest to the largest. This experiment uses the bubble-sort technique. Each pass compares adjacent elements and swaps them if the first element is greater than the second.

The 8085 instruction `CMP M` compares the accumulator with the memory byte addressed by HL. For unsigned values:
- Carry = 1 when A is smaller than the compared memory value.
- Zero = 1 when both values are equal.
- If neither Carry nor Zero is set, A is greater and the pair must be swapped.

This worked program sorts **five unsigned 8-bit numbers in place**. Four passes are performed, with four adjacent comparisons per pass. The fixed comparison count keeps the program straightforward for an introductory lab exercise.

## 3. Memory organisation

| Address | Purpose | Example before sorting |
|---|---|---:|
| 2050H | Element 1 | 35H |
| 2051H | Element 2 | 12H |
| 2052H | Element 3 |  A0H |
| 2053H | Element 4 | 08H |
| 2054H | Element 5 | 5CH |
| 2000H onward | Program | — |

The sorted result is stored in the same locations, from 2050H to 2054H.

## 4. Algorithm
1. Load B with 04H to represent four passes.
2. At the beginning of each pass, point HL to 2050H.
3. Load C with 04H for four adjacent comparisons.
4. Read the first element into A and preserve it in D.
5. Move HL to the next element and compare it with A.
6. If A is smaller than or equal to the next element, do not swap.
7. If A is greater, exchange the two adjacent memory values.
8. Advance HL to the next pair and decrement C.
9. Repeat until four comparisons are complete.
10. Decrement B and repeat the pass until four passes are complete.
11. Halt.

## 5. Flowchart

```mermaid
flowchart TD
 A([Start]) --> B[Set pass counter B = 04H]
 B --> C[Set HL to first array element]
 C --> D[Set comparison counter C = 04H]
 D --> E[Read current element and preserve it]
 E --> F[Compare with next element]
 F --> G{Current element greater?}
 G -- Yes --> H[Swap adjacent elements]
 G -- No --> I[Keep pair unchanged]
 H --> J[Advance pointer and decrement C]
 I --> J
 J --> K{C = 0?}
 K -- No --> E
 K -- Yes --> L[Decrement B]
 L --> M{B = 0?}
 M -- No --> C
 M -- Yes --> N([HLT])
```

## 6. 8085 assembly-language program

**Program starting address: 2000H**

```asm
        MVI B, 04H

OUTER:  LXI H, 2050H
        MVI C, 04H

INNER:  MOV A, M
        MOV D, A
        INX H
        CMP M
        JC NOSWAP
        JZ NOSWAP

        MOV A, M
        DCX H
        MOV M, A
        INX H
        MOV A, D
        MOV M, A

NOSWAP: INX H
        DCR C
        JNZ INNER

        DCR B
        JNZ OUTER
        HLT
```

## 7. Instruction explanation

| Instruction | Purpose |
|---|---|
| `MVI B,04H` | Sets four outer passes. |
| `LXI H,2050H` | Points HL to the first array element. |
| `MVI C,04H` | Sets four comparisons in each pass. |
| `MOV A,M` | Reads the current element. |
| `MOV D,A` | Preserves the current element for a possible swap. |
| `INX H` | Points to the next element. |
| `CMP M` | Compares the current element in A with the next element in memory. |
| `JC NOSWAP` | Skips swapping if the current element is smaller. |
| `JZ NOSWAP` | Skips swapping if the two elements are equal. |
| `MOV A,M` | Reads the second element before swapping. |
| `DCX H` | Returns to the first element's address. |
| `MOV M,A` | Places the second element in the first position. |
| `INX H` | Moves to the second element's address. |
| `MOV A,D` | Retrieves the preserved first element. |
| `MOV M,A` | Places the first element in the second position. |
| `INX H` | Advances to the next adjacent pair. |
| `DCR C` / `JNZ INNER` | Controls the comparisons in one pass. |
| `DCR B` / `JNZ OUTER` | Controls the four passes. |
| `HLT` | Stops execution. |

## 8. Instruction address and machine code

| Address | Instruction | Machine code | Bytes |
|---|---|---|---:|
| 2000H | MVI B,04H | 06 04 | 2 |
| 2002H | OUTER: LXI H,2050H | 21 50 20 | 3 |
| 2005H | MVI C,04H | 0E 04 | 2 |
| 2007H | INNER: MOV A,M | 7E | 1 |
| 2008H | MOV D,A | 57 | 1 |
| 2009H | INX H | 23 | 1 |
| 200AH | CMP M | BE | 1 |
| 200BH | JC NOSWAP | DA 17 20 | 3 |
| 200EH | JZ NOSWAP | CA 17 20 | 3 |
| 2011H | MOV A,M | 7E | 1 |
| 2012H | DCX H | 2B | 1 |
| 2013H | MOV M,A | 77 | 1 |
| 2014H | INX H | 23 | 1 |
| 2015H | MOV A,D | 7A | 1 |
| 2016H | MOV M,A | 77 | 1 |
| 2017H | NOSWAP: INX H | 23 | 1 |
| 2018H | DCR C | 0D | 1 |
| 2019H | JNZ INNER | C2 07 20 | 3 |
| 201CH | DCR B | 05 | 1 |
| 201DH | JNZ OUTER | C2 02 20 | 3 |
| 2020H | HLT | 76 | 1 |

**Program size:** 33 bytes.

### Timing notes
The execution time depends on the data because the conditional branches and swap block depend on the comparison result. For reference, 8085 instruction timings used here are: register-to-register MOV = 4 T-states; memory MOV = 7; INX/DCX = 6; CMP M = 7; DCR = 4; conditional jump = 10 when taken and 7 when not taken; unconditional HLT = 7. The swap path adds the timings of its six instructions. The complete run executes four passes of four comparisons each. External wait states are not included.

## 9. Worked example and verification

**Before execution**

| Address | Data |
|---|---:|
| 2050H | 35H |
| 2051H | 12H |
| 2052H | A0H |
| 2053H | 08H |
| 2054H | 5CH |

The values in decimal are 53, 18, 160, 8 and 92.

**After execution — ascending order**

| Address | Sorted data |
|---|---:|
| 2050H | 08H |
| 2051H | 12H |
| 2052H | 35H |
| 2053H | 5CH |
| 2054H | A0H |

The final sequence is 8, 18, 53, 92, 160, which is in ascending order.

## 10. Execution procedure
1. Enter the program at 2000H.
2. Enter five test values at 2050H through 2054H.
3. Execute the program.
4. Examine the same five memory locations.
5. Confirm that each value is less than or equal to the next value.
6. Test a different input order, including already sorted and reverse-sorted data.

## 11. Precautions
- This implementation sorts exactly five unsigned 8-bit values.
- The input array occupies 2050H–2054H.
- The sort is performed in place; the original array is overwritten.
- The comparison is unsigned. Signed two's-complement sorting requires a different comparison method.
- Keep the array and program in separate memory regions.
- The counters are fixed for five elements; change both pass and comparison counts appropriately if the array size changes.

## 12. Result
The program arranges five unsigned 8-bit numbers in ascending order using adjacent comparisons and swaps, and stores the sorted sequence in the original memory locations.

## 13. Viva questions
1. **What is ascending order?** Arranging values from smallest to largest.
2. **Which sorting technique is used?** Bubble sort.
3. **Why is it called bubble sort?** Larger values move towards the end through repeated adjacent swaps.
4. **What does CMP M do?** Compares A with the memory byte addressed by HL without changing either operand.
5. **When does Carry become 1 after CMP?** When the unsigned value in A is smaller than the compared operand.
6. **Why are both JC and JZ used?** To skip swapping when the pair is already in non-decreasing order.
7. **What is the role of D?** It temporarily preserves the first value during a swap.
8. **Why are two counters used?** B controls passes and C controls comparisons within a pass.
9. **Where is the sorted array stored?** In the original locations 2050H–2054H.
10. **How many passes are required for five elements in bubble sort?** At most four passes.
11. **What is the best-case time complexity of optimised bubble sort?** O(n) with early-exit detection; this fixed-pass implementation does not use early exit.
12. **What is the worst-case time complexity?** O(n²).

---

**CS22003 · Lab 9 · Experiments A and B · 8085 Assembly Language Programming**
