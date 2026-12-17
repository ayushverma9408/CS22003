# Lab 7 — Block Transfer of Data (8085)

**CS22003 — Digital Logic and Microprocessor Laboratory | NIT Silchar**

## Experiment — Move a block of data from one memory location to another

### 1. Aim
To write, execute and verify an 8085 assembly-language program to transfer a block of data from a source memory area to a destination memory area.

### 2. Apparatus / software
8085 trainer kit or simulator, assembler / monitor interface, power supply and connecting accessories when using hardware.

### 3. Theory
A block of data is a sequence of bytes stored in consecutive memory locations. Block transfer copies these bytes from a source memory area to a destination memory area.

The 8085 does not have a single instruction that copies an entire block. The transfer is performed byte by byte using register pairs as memory pointers:

- HL points to the current source location.
- DE points to the current destination location.
- B stores the number of bytes remaining.
- `MOV A,M` reads the byte addressed by HL into the accumulator.
- `STAX D` writes the accumulator contents to the memory location addressed by DE.
- `INX H` and `INX D` advance the source and destination pointers.
- `DCR B` decreases the byte counter.
- `JNZ` repeats the loop until the counter becomes zero.

This experiment copies five bytes. The source and destination areas are chosen not to overlap, so a forward copy is safe.

### 4. Memory organisation

| Address | Purpose | Example value |
|---|---|---:|
| 2050H | Source byte 1 | 12H |
| 2051H | Source byte 2 | 34H |
| 2052H | Source byte 3 | 56H |
| 2053H | Source byte 4 | 78H |
| 2054H | Source byte 5 | 9AH |
| 2060H | Destination byte 1 | 12H after execution |
| 2061H | Destination byte 2 | 34H after execution |
| 2062H | Destination byte 3 | 56H after execution |
| 2063H | Destination byte 4 | 78H after execution |
| 2064H | Destination byte 5 | 9AH after execution |
| 2000H onward | Program storage | — |

**Transfer configuration:** Source start = 2050H, destination start = 2060H, block length = 05H bytes.

### 5. Algorithm
1. Load the source starting address 2050H into HL.
2. Load the destination starting address 2060H into DE.
3. Load the byte count 05H into B.
4. Read the byte at the memory location pointed to by HL into A.
5. Store A at the memory location pointed to by DE.
6. Increment HL and DE to point to the next source and destination bytes.
7. Decrement B.
8. If B is not zero, repeat the transfer loop.
9. Stop after all five bytes have been copied.

### 6. Program flowchart

```mermaid
flowchart TD
    A([Start]) --> B[HL = source address 2050H]
    B --> C[DE = destination address 2060H]
    C --> D[B = block length 05H]
    D --> E[Read byte from memory at HL]
    E --> F[Write byte to memory at DE]
    F --> G[Increment HL and DE]
    G --> H[Decrement B]
    H --> I{B is zero?}
    I -- No --> E
    I -- Yes --> J([Stop])
```

### 7. 8085 assembly-language program

**Program starting address: 2000H**

```asm
        LXI H, 2050H
        LXI D, 2060H
        MVI B, 05H

LOOP:   MOV A, M
        STAX D
        INX H
        INX D
        DCR B
        JNZ LOOP

        HLT
```

### 8. Instruction meaning and usage

| Instruction | Meaning / purpose |
|---|---|
| `LXI H,2050H` | Loads 2050H into HL; HL points to the first source byte. |
| `LXI D,2060H` | Loads 2060H into DE; DE points to the first destination byte. |
| `MVI B,05H` | Loads the number of bytes to transfer into B. |
| `MOV A,M` | Copies the byte at the memory location addressed by HL into A. |
| `STAX D` | Stores A in the memory location addressed by DE. |
| `INX H` | Increments HL to point to the next source byte. |
| `INX D` | Increments DE to point to the next destination byte. |
| `DCR B` | Decrements the remaining-byte counter. |
| `JNZ LOOP` | Jumps back to LOOP if B is not zero. |
| `HLT` | Stops execution after the complete block is copied. |

### 9. Instruction address, opcode, bytes and timing

The following addresses assume the program begins at 2000H. The conditional jump has different timing depending on whether the jump is taken.

| Address | Instruction | Machine code (hex) | Bytes | Machine cycles | T-states |
|---|---|---|---:|---:|---:|
| 2000H | LXI H,2050H | 21 50 20 | 3 | 3 | 10 |
| 2003H | LXI D,2060H | 11 60 20 | 3 | 3 | 10 |
| 2006H | MVI B,05H | 06 05 | 2 | 2 | 7 |
| 2008H | LOOP: MOV A,M | 7E | 1 | 2 | 7 |
| 2009H | STAX D | 12 | 1 | 2 | 7 |
| 200AH | INX H | 23 | 1 | 1 | 6 |
| 200BH | INX D | 13 | 1 | 1 | 6 |
| 200CH | DCR B | 05 | 1 | 1 | 4 |
| 200DH | JNZ LOOP | C2 08 20 | 3 | 3 if taken; 2 if not taken | 10 if taken; 7 if not taken |
| 2010H | HLT | 76 | 1 | 1 | 7 |
| **Total program size** | | | **17 bytes** | | |

**Execution timing for a five-byte block:**

- Initialisation: 10 + 10 + 7 = 27 T-states.
- Each of the first four iterations: 7 + 7 + 6 + 6 + 4 + 10 = 40 T-states.
- Final iteration: 7 + 7 + 6 + 6 + 4 + 7 = 37 T-states.
- HLT: 7 T-states.

Total = 27 + (4 × 40) + 37 + 7 = **231 T-states**, excluding external wait states.

For a block of n bytes (n ≥ 1), this program takes **44 + 40n T-states**, excluding external wait states.

### 10. Instruction-wise execution flow
1. `LXI H,2050H` sets the source pointer to 2050H.
2. `LXI D,2060H` sets the destination pointer to 2060H.
3. `MVI B,05H` sets the transfer count to five.
4. `MOV A,M` reads the source byte addressed by HL.
5. `STAX D` writes that byte to the destination address held in DE.
6. `INX H` and `INX D` advance both pointers.
7. `DCR B` reduces the remaining count by one.
8. `JNZ LOOP` repeats the loop while B is non-zero.
9. When B reaches zero, execution continues to `HLT`.

### 11. Worked example and observation

**Before execution**

| Source address | Data |
|---|---:|
| 2050H | 12H |
| 2051H | 34H |
| 2052H | 56H |
| 2053H | 78H |
| 2054H | 9AH |

**After execution**

| Source address | Source data | Destination address | Copied data |
|---|---:|---|---:|
| 2050H | 12H | 2060H | 12H |
| 2051H | 34H | 2061H | 34H |
| 2052H | 56H | 2062H | 56H |
| 2053H | 78H | 2063H | 78H |
| 2054H | 9AH | 2064H | 9AH |

**Expected final register state:**

- HL = 2055H (next source location)
- DE = 2065H (next destination location)
- B = 00H (all five bytes transferred)

The accumulator contains the last byte copied (9AH).

### 12. Execution procedure
1. Open the 8085 simulator or trainer-kit monitor.
2. Enter the program starting at 2000H.
3. Enter the five source bytes at memory locations 2050H through 2054H.
4. Execute the program.
5. Examine destination locations 2060H through 2064H.
6. Compare each destination byte with its corresponding source byte.
7. Verify that B becomes 00H and that the pointers advance to 2055H and 2065H.

### 13. Precautions
- Enter the source data before running the program.
- Ensure the source and destination memory areas are valid and do not overlap for this forward-copy example.
- Set the byte count correctly in register B.
- The program assumes a non-zero block length; a count of 00H would cause the 8-bit counter to wrap around rather than terminate immediately.
- Do not modify B inside the loop except through the intended decrement.
- Verify all destination bytes rather than checking only the first copied byte.

### 14. Result
The 8085 assembly-language program successfully transfers a block of five bytes from source memory locations 2050H–2054H to destination memory locations 2060H–2064H. The copied data is verified by comparing the source and destination memory contents.

### 15. Viva questions

1. **What is block data transfer?**  
   Copying a sequence of bytes from one memory area to another.

2. **Does the 8085 have a single instruction to transfer an entire block?**  
   No. A loop of byte-transfer instructions is used.

3. **What is the function of HL in this program?**  
   HL holds the source memory address.

4. **What is the function of DE?**  
   DE holds the destination memory address.

5. **What is the role of register B?**  
   It stores the number of bytes remaining to be copied.

6. **What does MOV A,M do?**  
   It loads into A the byte stored at the memory location addressed by HL.

7. **What does STAX D do?**  
   It stores A at the memory location addressed by DE.

8. **Why is the accumulator used?**  
   MOV A,M reads the source byte into A, and STAX D writes A to the destination.

9. **Why are INX H and INX D used?**  
   They advance the source and destination pointers to their next locations.

10. **What does DCR B do?**  
    It decreases the remaining-byte count by one.

11. **Why is JNZ used?**  
    It repeats the loop until the counter becomes zero.

12. **Why does the program use separate source and destination areas?**  
    It avoids overwriting source bytes while copying forward.

13. **What happens if the count is initially zero?**  
    DCR B wraps the counter to FFH, so this program is not designed for a zero-length block.

14. **What is the final value of HL after five bytes are copied?**  
    2055H.

15. **What is the final value of DE after five bytes are copied?**  
    2065H.

---
**CS22003 · Lab 7 · 8085 Assembly Language Programming**
