# Lab 6 — Finding the Square Root of a Number (8085)

**CS22003 — Digital Logic and Microprocessor Laboratory | NIT Silchar**

## Experiment — Integer square root of an 8-bit number

### 1. Aim
To write, execute and verify an 8085 assembly-language program to find the integer square root of an unsigned 8-bit number using repeated subtraction of consecutive odd numbers.

The program stores the integer square root and the final remainder in memory.

### 2. Apparatus / software
8085 trainer kit or simulator, assembler / monitor interface, power supply and connecting accessories when using hardware.

### 3. Theory
The square root of a number can be found by repeatedly subtracting consecutive odd numbers:

`N - 1 - 3 - 5 - 7 - \cdots`

The sum of the first r odd numbers is:

`1 + 3 + 5 + ... + (2r - 1) = r²`

Therefore, the number of successful subtractions before the remaining value becomes smaller than the next odd number is the **integer square root** (floor of the mathematical square root).

For example, for N = 27:

- 27 − 1 = 26
- 26 − 3 = 23
- 23 − 5 = 18
- 18 − 7 = 11
- 11 − 9 = 2

The next odd number is 11, and 2 is smaller than 11. Five subtractions were completed, so the integer square root is 5 and the remainder is 2.

This experiment uses unsigned 8-bit input values from 00H to FFH. The integer square root ranges from 0 to 15.

### 4. Memory organisation

| Address | Purpose | Example (N = 27) |
|---|---|---:|
| 2050H | Input number | 1BH |
| 2051H | Integer square root | 05H |
| 2052H | Final remainder | 02H |
| 2000H onward | Program storage | — |

The program stores the floor of the square root at 2051H and the remainder after subtracting the first r odd numbers at 2052H.

### 5. Algorithm
1. Load the input number from 2050H.
2. Move the input into D; D holds the current remainder.
3. Initialise B to 01H, the first odd number.
4. Initialise C to 00H; C counts successful subtractions.
5. Copy the current remainder from D to A.
6. Compare A with B using `CMP B`.
7. If A is smaller than B (CY = 1), jump to the result-storage section.
8. Otherwise, subtract B from A and save the new remainder in D.
9. Increment C to count one successful subtraction.
10. Increase B by 2 to obtain the next odd number.
11. Repeat from step 5.
12. Store C as the integer square root and D as the final remainder.

### 6. Program flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Read input N]
    B --> C[Set remainder D = N]
    C --> D[Set odd number B = 1 and count C = 0]
    D --> E[Compare remainder D with odd number B]
    E --> F{D < B?}
    F -- No --> G[Subtract B from D]
    G --> H[Increment count C]
    H --> I[Add 2 to odd number B]
    I --> E
    F -- Yes --> J[Store count as integer square root]
    J --> K[Store final remainder]
    K --> L([Stop])
```

### 7. 8085 assembly-language program

**Program starting address: 2000H**

```asm
        LDA 2050H
        MOV D, A
        MVI B, 01H
        MVI C, 00H

LOOP:   MOV A, D
        CMP B
        JC DONE
        SUB B
        MOV D, A
        INR C
        MOV A, B
        ADI 02H
        MOV B, A
        JMP LOOP

DONE:   MOV A, C
        STA 2051H
        MOV A, D
        STA 2052H
        HLT
```

### 8. Instruction meaning and usage

| Instruction | Meaning / purpose |
|---|---|
| `LDA 2050H` | Loads the input number into A. |
| `MOV D,A` | Stores the current remainder in D. |
| `MVI B,01H` | Initialises B with the first odd number, 1. |
| `MVI C,00H` | Initialises the square-root counter to zero. |
| `MOV A,D` | Copies the current remainder into A. |
| `CMP B` | Compares the remainder with the current odd number by internally performing A − B; A is unchanged. |
| `JC DONE` | Jumps to DONE when A is smaller than B (CY = 1). |
| `SUB B` | Subtracts the current odd number from the remainder. |
| `MOV D,A` | Saves the updated remainder. |
| `INR C` | Increments the count of successful subtractions. |
| `MOV A,B` | Copies the current odd number into A. |
| `ADI 02H` | Adds 2 to obtain the next consecutive odd number. |
| `MOV B,A` | Saves the next odd number in B. |
| `JMP LOOP` | Repeats the comparison and subtraction process. |
| `MOV A,C` | Moves the final count (integer square root) into A. |
| `STA 2051H` | Stores the integer square root. |
| `MOV A,D` | Moves the final remainder into A. |
| `STA 2052H` | Stores the final remainder. |
| `HLT` | Stops execution. |

### 9. Instruction address, opcode, bytes and timing

The addresses and machine codes below assume the program starts at 2000H. Conditional-jump timing depends on whether the jump is taken.

| Address | Instruction | Machine code (hex) | Bytes | Machine cycles | T-states |
|---|---|---|---:|---:|---:|
| 2000H | LDA 2050H | 3A 50 20 | 3 | 4 | 13 |
| 2003H | MOV D,A | 57 | 1 | 1 | 4 |
| 2004H | MVI B,01H | 06 01 | 2 | 2 | 7 |
| 2006H | MVI C,00H | 0E 00 | 2 | 2 | 7 |
| 2008H | LOOP: MOV A,D | 7A | 1 | 1 | 4 |
| 2009H | CMP B | B8 | 1 | 1 | 4 |
| 200AH | JC DONE | DA 17 20 | 3 | 2 or 3 | 7 or 10 |
| 200DH | SUB B | 90 | 1 | 1 | 4 |
| 200EH | MOV D,A | 57 | 1 | 1 | 4 |
| 200FH | INR C | 0C | 1 | 1 | 4 |
| 2010H | MOV A,B | 78 | 1 | 1 | 4 |
| 2011H | ADI 02H | C6 02 | 2 | 2 | 7 |
| 2013H | MOV B,A | 47 | 1 | 1 | 4 |
| 2014H | JMP LOOP | C3 08 20 | 3 | 3 | 10 |
| 2017H | DONE: MOV A,C | 79 | 1 | 1 | 4 |
| 2018H | STA 2051H | 32 51 20 | 3 | 4 | 13 |
| 201BH | MOV A,D | 7A | 1 | 1 | 4 |
| 201CH | STA 2052H | 32 52 20 | 3 | 4 | 13 |
| 201FH | HLT | 76 | 1 | 1 | 7 |
| **Total program size** | | | **32 bytes** | | |

**Timing note:** Let r be the integer square root of the input (the number of successful subtractions). The initialisation takes 31 T-states, each successful loop iteration takes 52 T-states, the final comparison and taken `JC` take 18 T-states, and result storage plus HLT takes 41 T-states.

Thus, total execution time is:

`T = 90 + 52r T-states`

This excludes external wait states. The formula applies to every unsigned 8-bit input, including 00H (where r = 0).

### 10. Instruction-wise execution flow
- `LDA 2050H` reads the input number.
- `MOV D,A` keeps the current remainder in D.
- `MVI B,01H` and `MVI C,00H` initialise the odd number and subtraction count.
- `MOV A,D` copies the remainder to A for comparison.
- `CMP B` sets the flags according to A − B without changing A.
- If A is smaller than B, CY becomes 1 and `JC DONE` exits the loop.
- Otherwise, `SUB B` performs the subtraction and `MOV D,A` saves the new remainder.
- `INR C` counts the completed subtraction.
- `MOV A,B`, `ADI 02H`, and `MOV B,A` generate the next odd number.
- `JMP LOOP` repeats the process.
- At DONE, C is stored as the integer square root and D as the final remainder.

### 11. Worked example and observation

Take input N = 1BH = 27 decimal.

| Iteration | Current remainder before subtraction | Odd number subtracted | Remainder after subtraction | Count |
|---:|---:|---:|---:|---:|
| 1 | 27 | 1 | 26 | 1 |
| 2 | 26 | 3 | 23 | 2 |
| 3 | 23 | 5 | 18 | 3 |
| 4 | 18 | 7 | 11 | 4 |
| 5 | 11 | 9 | 2 | 5 |

The next odd number is 11. Since 2 is smaller than 11, the loop terminates.

`√27 ≈ 5.196`, so the integer square root is 5 and the remainder is 2.

| Memory address | Expected value | Meaning |
|---|---:|---|
| 2050H | 1BH | Input number (27) |
| 2051H | 05H | Integer square root |
| 2052H | 02H | Final remainder |

**Verification cases**

| Input (decimal) | Input (hex) | Integer square root | Remainder |
|---:|---:|---:|---:|
| 0 | 00H | 0 (00H) | 0 (00H) |
| 1 | 01H | 1 (01H) | 0 (00H) |
| 16 | 10H | 4 (04H) | 0 (00H) |
| 27 | 1BH | 5 (05H) | 2 (02H) |
| 49 | 31H | 7 (07H) | 0 (00H) |
| 255 | FFH | 15 (0FH) | 30 (1EH) |

### 12. Execution procedure
1. Open the 8085 simulator or trainer-kit monitor.
2. Enter the program beginning at 2000H.
3. Store the input number at memory location 2050H.
4. Execute the program.
5. Examine 2051H for the integer square root.
6. Examine 2052H for the final remainder.
7. Repeat with perfect squares, non-perfect squares, zero and the maximum input FFH.

### 13. Precautions
- The program accepts unsigned 8-bit inputs only (00H–FFH).
- Enter the input at 2050H before execution.
- Keep the program area separate from the input and output locations.
- Do not alter the comparison flags between `CMP B` and `JC DONE`.
- The output is the integer square root (floor value), not a fractional square root.
- The remainder is stored separately and should be used when verifying non-perfect squares.

### 14. Result
The 8085 program successfully determines the integer square root of an unsigned 8-bit number using repeated subtraction of consecutive odd numbers. It stores the integer square root at 2051H and the final remainder at 2052H.

### 15. Viva questions

1. **Does the 8085 have a direct square-root instruction?**  
   No. The operation must be implemented using an algorithm.

2. **What is the principle used in this program?**  
   Repeated subtraction of consecutive odd numbers.

3. **Why are consecutive odd numbers subtracted?**  
   The sum of the first r odd numbers is r².

4. **What does the subtraction count represent?**  
   It represents the integer square root of the input.

5. **What is the purpose of register B?**  
   It stores the current odd number being subtracted.

6. **What is the purpose of register C?**  
   It counts the successful subtractions.

7. **What is the purpose of register D?**  
   It stores the current remainder.

8. **What does CMP B do?**  
   It compares A with B by setting flags as if A − B were performed, without changing A.

9. **Why is JC used after CMP B?**  
   It exits when the current remainder is smaller than the odd number.

10. **Why is 2 added to B after each successful subtraction?**  
    To generate the next odd number: 1, 3, 5, 7, and so on.

11. **What is the integer square root of 27?**  
    5, with remainder 2.

12. **What is stored at 2052H?**  
    The final remainder after the repeated subtractions.

13. **What is the maximum integer square root of an 8-bit unsigned number?**  
    15, because the maximum input is 255 and 15² = 225.

14. **What is the difference between a perfect square and a non-perfect square in this program?**  
    A perfect square leaves remainder zero; a non-perfect square leaves a positive remainder.

15. **What is the role of HLT?**  
    It halts program execution.

---
**CS22003 · Lab 6 · 8085 Assembly Language Programming**
