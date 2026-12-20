# Lab 5 — 8-bit Multiplication Using Shift-and-Add (8085)

**CS22003 — Digital Logic and Microprocessor Laboratory | NIT Silchar**

## Experiment — Multiplication of two 8-bit numbers

### 1. Aim
To write and execute an 8085 assembly-language program to multiply two unsigned 8-bit numbers using the bit-rotation / shift-and-add method and store the 16-bit product in two consecutive memory locations.

### 2. Apparatus / software
8085 trainer kit or simulator, assembler / monitor interface, power supply and connecting accessories when using hardware.

### 3. Theory
The 8085 does not have a dedicated multiplication instruction. Unsigned multiplication can be implemented using the **shift-and-add** method, which examines the multiplier one bit at a time.

- The multiplicand is held as a 16-bit value in DE. Its initial high byte is zero.
- The multiplier is held in C.
- The partial product is accumulated in HL, initially 0000H.
- B is used as an eight-iteration counter.

In each iteration, `RRC` rotates the accumulator right within itself: the old bit 0 is copied to both bit 7 and CY. The previous CY value is not shifted into bit 7. If CY = 1, the current 16-bit multiplicand is added to HL using `DAD D`. If CY = 1, the current 16-bit multiplicand is added to HL using `DAD D`. The multiplicand is then shifted left by one bit, preparing it for the next multiplier bit.

After eight iterations, HL contains the complete 16-bit unsigned product.

**Why 16 bits?** The maximum product is FFH × FFH = FE01H, which requires 16 bits.

### 4. Memory organisation

| Address | Purpose | Example |
|---|---|---:|
| 2050H | Multiplicand (8-bit) | 12H |
| 2051H | Multiplier (8-bit) | 13H |
| 2052H | Product — low byte | 56H |
| 2053H | Product — high byte | 01H |
| 2000H onward | Program storage | — |

The product is stored little-endian: L (low byte) at 2052H and H (high byte) at 2053H.

### 5. Algorithm
1. Load the multiplicand from 2050H into E and clear D, forming the 16-bit value DE.
2. Load the multiplier from 2051H into C.
3. Clear HL to 0000H; this register pair will hold the partial product.
4. Load B with 08H to count eight multiplier bits.
5. Copy C to A and execute `RRC`. The multiplier's least significant bit moves into CY.
6. Copy the rotated value back to C.
7. If CY = 1, add DE to HL using `DAD D`. If CY = 0, skip the addition.
8. Shift the 16-bit multiplicand DE left by one bit. The carry from shifting E is rotated into bit 0 of D.
9. Decrement B. If B is not zero, repeat from step 5.
10. Store HL at 2052H–2053H and stop.

### 6. Program flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Load multiplicand into DE]
    B --> C[Load multiplier into C]
    C --> D[Clear HL and set counter B = 08H]
    D --> E[Rotate multiplier right]
    E --> F{Old multiplier LSB = 1?}
    F -- Yes --> G[Add DE to HL]
    F -- No --> H[Skip addition]
    G --> I[Shift DE left by one]
    H --> I
    I --> J[Decrement B]
    J --> K{B = 0?}
    K -- No --> E
    K -- Yes --> L[Store HL at 2052H–2053H]
    L --> M([Stop])
```

### 7. 8085 assembly-language program

**Program starting address: 2000H**

```asm
        LDA 2050H
        MOV E, A
        MVI D, 00H
        LDA 2051H
        MOV C, A
        LXI H, 0000H
        MVI B, 08H

LOOP:   MOV A, C
        RRC
        MOV C, A
        JNC SKIP
        DAD D

SKIP:   MOV A, E
        ADD A
        MOV E, A
        MOV A, D
        RAL
        MOV D, A
        DCR B
        JNZ LOOP

        SHLD 2052H
        HLT
```

### 8. Instruction meaning and usage

| Instruction | Meaning / purpose |
|---|---|
| `LDA 2050H` | Loads the multiplicand into A. |
| `MOV E,A` | Places the low byte of the multiplicand in E. |
| `MVI D,00H` | Clears D, making DE a 16-bit multiplicand. |
| `LDA 2051H` | Loads the multiplier into A. |
| `MOV C,A` | Stores the multiplier in C. |
| `LXI H,0000H` | Clears the 16-bit partial product in HL. |
| `MVI B,08H` | Sets the loop counter to eight bits. |
| `MOV A,C` | Copies the current multiplier to A. |
| `RRC` | Rotates A right circularly; the old bit 0 is copied to bit 7 and CY. |
| `MOV C,A` | Saves the shifted multiplier. |
| `JNC SKIP` | Skips the addition when the extracted multiplier bit is zero. |
| `DAD D` | Adds DE to HL when the extracted bit is one. |
| `MOV A,E` / `ADD A` | Doubles E and places its outgoing bit in CY. |
| `MOV E,A` | Saves the shifted low byte. |
| `MOV A,D` / `RAL` | Shifts D left and brings the carry from E into bit 0. |
| `MOV D,A` | Saves the shifted high byte. |
| `DCR B` | Decrements the iteration counter. |
| `JNZ LOOP` | Repeats until all eight multiplier bits have been processed. |
| `SHLD 2052H` | Stores L at 2052H and H at 2053H. |
| `HLT` | Stops execution. |

### 9. Instruction address, opcode, bytes and timing

The fixed setup and final instructions have fixed timing. The loop executes exactly eight times, but its timing depends on the multiplier bits because `DAD D` executes only when the extracted bit is 1, and `JNZ` has different timing on the final iteration.

| Address | Instruction | Machine code (hex) | Bytes |
|---|---|---|---:|
| 2000H | LDA 2050H | 3A 50 20 | 3 |
| 2003H | MOV E,A | 5F | 1 |
| 2004H | MVI D,00H | 16 00 | 2 |
| 2006H | LDA 2051H | 3A 51 20 | 3 |
| 2009H | MOV C,A | 4F | 1 |
| 200AH | LXI H,0000H | 21 00 00 | 3 |
| 200DH | MVI B,08H | 06 08 | 2 |
| 200FH | LOOP: MOV A,C | 79 | 1 |
| 2010H | RRC | 0F | 1 |
| 2011H | MOV C,A | 4F | 1 |
| 2012H | JNC SKIP | D2 16 20 | 3 |
| 2015H | DAD D | 19 | 1 |
| 2016H | SKIP: MOV A,E | 7B | 1 |
| 2017H | ADD A | 87 | 1 |
| 2018H | MOV E,A | 5F | 1 |
| 2019H | MOV A,D | 7A | 1 |
| 201AH | RAL | 17 | 1 |
| 201BH | MOV D,A | 57 | 1 |
| 201CH | DCR B | 05 | 1 |
| 201DH | JNZ LOOP | C2 0F 20 | 3 |
| 2020H | SHLD 2052H | 22 52 20 | 3 |
| 2023H | HLT | 76 | 1 |
| **Total program size** | | | **36 bytes** |

**Timing reference for the loop:**

| Instruction | Machine cycles | T-states |
|---|---:|---:|
| MOV A,C | 1 | 4 |
| RRC | 1 | 4 |
| MOV C,A | 1 | 4 |
| JNC taken (CY = 0) | 3 | 10 |
| JNC not taken (CY = 1) | 2 | 7 |
| DAD D (only when CY = 1) | 1 | 10 |
| MOV A,E | 1 | 4 |
| ADD A | 1 | 4 |
| MOV E,A | 1 | 4 |
| MOV A,D | 1 | 4 |
| RAL | 1 | 4 |
| MOV D,A | 1 | 4 |
| DCR B | 1 | 4 |
| JNZ taken | 3 | 10 |
| JNZ not taken (last iteration) | 2 | 7 |

The fixed setup takes 58 T-states and the final SHLD + HLT take 23 T-states. Each of the first seven iterations takes 60 T-states when the tested bit is zero, or 67 when it is one. The eighth iteration takes 57 T-states for a zero bit or 64 for a one bit. If the multiplier contains k set bits, total execution time is **558 + 7k T-states** (excluding external wait states).

The `JNC SKIP` instruction is at 2012H and the `SKIP` label is at 2016H, so its machine code is `D2 16 20` (the target address is stored low byte first). The RAL instruction is at 201AH.

### 10. Instruction-wise execution flow
For each of the eight iterations:

1. `MOV A,C` copies the current multiplier into A.
2. `RRC` rotates the multiplier right within A. The bit leaving bit 0 is copied to CY and is the multiplier bit being tested.
3. `MOV C,A` saves the shifted multiplier.
4. `JNC SKIP` checks the extracted bit. If it is zero, the addition is skipped.
5. If the extracted bit is one, `DAD D` adds the current shifted multiplicand to the partial product HL.
6. `MOV A,E`; `ADD A`; `MOV E,A` shifts the low byte of DE left by one.
7. `MOV A,D`; `RAL`; `MOV D,A` shifts the high byte left and carries the low-byte overflow into its least significant bit.
8. `DCR B` reduces the count. `JNZ LOOP` repeats until eight bits have been examined.

At the end, `SHLD 2052H` stores the product low byte first and high byte second.

### 11. Worked example and observation

Take:

- Multiplicand = 12H = 18 decimal
- Multiplier = 13H = 19 decimal

```text
             12H
          x  13H
          ------
             36H
          + 120H
          ------
            156H
```

Therefore, the expected 16-bit product is 0156H.

| Memory address | Expected value | Meaning |
|---|---:|---|
| 2050H | 12H | Multiplicand |
| 2051H | 13H | Multiplier |
| 2052H | 56H | Product low byte |
| 2053H | 01H | Product high byte |

### 12. Execution procedure
1. Open the 8085 simulator or trainer-kit monitor.
2. Enter the program beginning at 2000H. Verify the branch address for `JNC SKIP` is 2016H.
3. Enter the multiplicand at 2050H and multiplier at 2051H.
4. Execute the program.
5. Examine 2052H and 2053H. Combine them as high byte : low byte to read the 16-bit product.
6. Repeat with different values, including 00H, 01H, and FFH, to verify the implementation.

### 13. Precautions
- This program treats both inputs as **unsigned** 8-bit numbers.
- The product occupies two consecutive memory locations.
- Store and read the low byte before the high byte.
- The carry generated while doubling E must be passed into D using `RAL`.
- Do not insert flag-modifying instructions between `ADD A` and `RAL`; the carry from the low-byte shift is needed by the high-byte shift.
- Verify the conditional jump destination after assembling the program.
- Ensure the program and data addresses do not overlap.

### 14. Result
The 8085 program multiplies two unsigned 8-bit numbers using an eight-iteration shift-and-add method and stores the 16-bit product at 2052H (low byte) and 2053H (high byte).

### 15. Viva questions

1. **Does the 8085 have a multiplication instruction?**  
   No. Multiplication can be implemented using repeated addition or shift-and-add algorithms.

2. **Why is the product stored in 16 bits?**  
   The product of two 8-bit unsigned values can require up to 16 bits.

3. **What is the maximum product of two 8-bit unsigned numbers?**  
   FFH × FFH = FE01H.

4. **What is the basic idea of shift-and-add multiplication?**  
   Examine each multiplier bit; add the corresponding shifted multiplicand when that bit is 1.

5. **What does RRC do?**  
   It rotates the accumulator right circularly, copying the old bit 0 into bit 7 and CY.

6. **How is the multiplier bit tested?**  
   The old least significant bit is copied into CY and bit 7 by RRC.

7. **What does JNC do?**  
   It jumps when CY = 0, allowing the addition to be skipped for a zero multiplier bit.

8. **What is the role of DAD D?**  
   It adds the 16-bit DE pair to HL.

9. **Why is the multiplicand held in DE as a 16-bit value?**  
   It must be shifted left repeatedly without losing the upper bits.

10. **Why is ADD A used?**  
    It doubles A, shifting its bits left and producing a carry from bit 7.

11. **Why is RAL used after shifting E?**  
    It shifts D left and brings the carry from the E shift into D bit 0.

12. **Why are eight iterations required?**  
    The multiplier contains eight bits, and each iteration processes one bit.

13. **What does SHLD 2052H do?**  
    It stores L at 2052H and H at 2053H.

14. **What is the difference between RRC and RAL?**  
    RRC rotates A right circularly and copies bit 0 to CY; RAL rotates A left through the previous CY.

15. **What is the role of B in this program?**  
    B counts the eight iterations.

---
**CS22003 · Lab 5 · 8085 Assembly Language Programming**
