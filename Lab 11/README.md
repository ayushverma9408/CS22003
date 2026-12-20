# Lab 11 — Arrange Numbers in Descending Order

**CS22003 — Digital Logic and Microprocessor Laboratory | NIT Silchar**

## 1. Aim
To write, execute and verify an 8085 assembly-language program to arrange a set of numbers in descending order.

## 2. Theory
Descending order means arranging values from largest to smallest. This experiment uses the bubble-sort technique. Adjacent values are compared and swapped whenever the left value is smaller than the right value.

The 8085 instruction `CMP M` compares the accumulator with the memory byte addressed by HL without changing either operand. For unsigned values:
- Carry = 1 when A is smaller than the memory operand.
- Carry = 0 when A is greater than or equal to the memory operand.

Therefore, the program swaps the adjacent values when Carry is set.

> **Implementation assumption:** The whiteboard does not specify the number of elements. This handbook sorts five unsigned 8-bit numbers stored consecutively at 2050H–2054H. The program performs four passes, with four adjacent comparisons per pass.

## 3. Memory organisation

| Address | Purpose | Example before sorting |
|---|---|---:|
| 2050H | Element 1 | 35H |
| 2051H | Element 2 | 12H |
| 2052H | Element 3 | A0H |
| 2053H | Element 4 | 08H |
| 2054H | Element 5 | 5CH |
| 2000H onward | Program | — |

The sorted result overwrites the original array.

## 4. Algorithm
1. Initialise B to 04H for four passes.
2. Set HL to the first array element at 2050H.
3. Initialise C to 04H for four adjacent comparisons in the pass.
4. Read the current element into A and preserve it in D.
5. Advance HL to the next element and compare it with A.
6. If A is greater than or equal to the next element, do not swap.
7. If A is smaller, exchange the two adjacent elements.
8. Advance HL to the next pair and decrement C.
9. Repeat until four comparisons are complete.
10. Decrement B and repeat until four passes are complete.
11. Halt.

## 5. Flowchart

```mermaid
flowchart TD
 A([Start]) --> B[Set pass counter B = 04H]
 B --> C[HL = 2050H]
 C --> D[Set comparison counter C = 04H]
 D --> E[Read current element into A and D]
 E --> F[Compare A with next array element]
 F --> G{A smaller than next element?}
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
        JNC NOSWAP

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
| `MVI B,04H` | Sets the number of passes to four. |
| `LXI H,2050H` | Points HL to the first array element. |
| `MVI C,04H` | Sets four comparisons per pass. |
| `MOV A,M` | Reads the current array element. |
| `MOV D,A` | Preserves the current value during a possible swap. |
| `INX H` | Points to the next element. |
| `CMP M` | Compares the current value with the next value. |
| `JNC NOSWAP` | Skips the swap when A is greater than or equal to the next value. |
| `MOV A,M` | Reads the next value for swapping. |
| `DCX H` | Returns to the first element's address. |
| `MOV M,A` | Places the second value in the first position. |
| `INX H` | Moves to the second element's address. |
| `MOV A,D` | Retrieves the preserved first value. |
| `MOV M,A` | Places the first value in the second position. |
| `INX H` | Advances to the next adjacent pair. |
| `DCR C`, `JNZ INNER` | Controls the comparisons in each pass. |
| `DCR B`, `JNZ OUTER` | Controls the four passes. |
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
| 200BH | JNC NOSWAP | D2 14 20 | 3 |
| 200EH | MOV A,M | 7E | 1 |
| 200FH | DCX H | 2B | 1 |
| 2010H | MOV M,A | 77 | 1 |
| 2011H | INX H | 23 | 1 |
| 2012H | MOV A,D | 7A | 1 |
| 2013H | MOV M,A | 77 | 1 |
| 2014H | NOSWAP: INX H | 23 | 1 |
| 2015H | DCR C | 0D | 1 |
| 2016H | JNZ INNER | C2 07 20 | 3 |
| 2019H | DCR B | 05 | 1 |
| 201AH | JNZ OUTER | C2 02 20 | 3 |
| 201DH | HLT | 76 | 1 |

**Program size:** 30 bytes.

### Timing notes

Timing depends on the data because the conditional jump and swap path vary.

**Instruction timing used:**
- Common comparison: MOV A,M (7) + MOV D,A (4) + INX H (6) + CMP M (7) = **24 T-states**.
- JNC: 10 T-states when taken (no swap), 7 when not taken (swap).
- Swap instructions: MOV A,M (7) + DCX H (6) + MOV M,A (7) + INX H (6) + MOV A,D (4) + MOV M,A (7) = **37 T-states**.
- Pointer/counter control: INX H (6) + DCR C (4) + JNZ INNER (10 taken, 7 not taken) = **20 T-states** for the first three comparisons of each pass and **17 T-states** for the final comparison.

Therefore:
- Non-final comparison, no swap: 24 + 10 + 20 = **54 T-states**.
- Non-final comparison, swap: 24 + 7 + 37 + 20 = **88 T-states**.
- Final comparison of a pass, no swap: 24 + 10 + 17 = **51 T-states**.
- Final comparison of a pass, swap: 24 + 7 + 37 + 17 = **85 T-states**.

The fixed overhead is 7 T-states for MVI B, 4 × (10 + 7) = 68 for the four pass initialisations, 3 × (4 + 10) + (4 + 7) = 53 for outer-loop control, and 7 for the final HLT. With no swaps, the 16 comparisons take 4 × (3 × 54 + 51) = 852 T-states. Thus, if S is the total number of swaps:

**Total = 987 + 34S T-states.**

For the worked input [35H, 12H, A0H, 08H, 5CH], the algorithm performs 5 swaps, so the total is **1157 T-states**. External wait states are excluded.

## 9. Worked example and verification

**Before execution**

| Address | Data |
|---|---:|
| 2050H | 35H |
| 2051H | 12H |
| 2052H | A0H |
| 2053H | 08H |
| 2054H | 5CH |

**After execution — descending order**

| Address | Sorted data |
|---|---:|
| 2050H | A0H |
| 2051H | 5CH |
| 2052H | 35H |
| 2053H | 12H |
| 2054H | 08H |

Decimal values: 160, 92, 53, 18, 8. Each value is greater than or equal to the next value.

## 10. Execution procedure
1. Enter the program at 2000H.
2. Enter five test values at 2050H–2054H.
3. Execute the program.
4. Examine the five memory locations.
5. Verify that each value is greater than or equal to the next value.
6. Test already-descending, ascending and duplicate-containing inputs.

## 11. Precautions
- This program sorts exactly five unsigned 8-bit values.
- The array is stored at 2050H–2054H and is modified in place.
- The comparison is unsigned; signed sorting requires a different comparison method.
- Keep the array separate from the program's memory.
- The counters are fixed for five elements; update them if the array length changes.

## 12. Result
The 8085 program arranges five unsigned 8-bit numbers in descending order using bubble sort and stores the sorted sequence in the original array locations.

## 13. Viva questions
1. **What is descending order?** Arranging values from largest to smallest.
2. **Which sorting technique is used?** Bubble sort.
3. **When does CMP set Carry?** When the unsigned accumulator value is smaller than the compared operand.
4. **Why is JNC NOSWAP used?** No swap is needed when the current value is greater than or equal to the next value.
5. **When are adjacent elements swapped?** When the current value is smaller than the next value.
6. **What is the role of register D?** It temporarily stores the first value during swapping.
7. **Why are two counters used?** One controls passes and the other controls comparisons per pass.
8. **How many passes are needed for five elements?** At most four.
9. **Where is the sorted array stored?** At 2050H–2054H.
10. **What is the worst-case time complexity of bubble sort?** O(n²).
11. **Does this version stop early if the array is already sorted?** No; it performs the fixed number of passes.
12. **Does this program sort signed numbers?** No; it sorts unsigned 8-bit values.

---
**CS22003 · Lab 11 · Descending-order sorting**
