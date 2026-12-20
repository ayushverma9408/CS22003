# Lab 14 — Design a 4-bit BCD to Excess-3 Code Converter Using Universal Gates

**Course:** CS22003 — Digital Logic and Microprocessor Laboratory  
**Experiment:** Design and verify a 4-bit BCD-to-Excess-3 code converter using universal gates.

---

## 1. Aim

To design, implement and verify a combinational circuit that converts a valid 4-bit BCD digit into its corresponding 4-bit Excess-3 code using universal gates (NAND and/or NOR).

## 2. Apparatus / components

- Digital logic trainer kit or a logic-circuit simulator.
- Universal-gate ICs as available in the laboratory (for example, NAND or NOR gate ICs).
- Regulated trainer-kit supply and connecting wires.
- Input switches and output indicators / logic probes.

Confirm the actual IC part numbers, pin diagrams, supply requirements and trainer-kit instructions before making connections. This handbook describes the Boolean design; it does not assume a particular IC pinout.

## 3. Theory

### 3.1 BCD code

In 4-bit 8421 BCD, each decimal digit from 0 to 9 is represented by its 4-bit binary equivalent. Only the combinations 0000 through 1001 are valid BCD digits. The combinations 1010 through 1111 are invalid for a single decimal digit.

### 3.2 Excess-3 code

Excess-3 is a non-weighted decimal code. It is obtained by adding binary 0011 (decimal 3) to the 4-bit BCD representation of each decimal digit.

For example:

- Decimal 0: BCD 0000; 0000 + 0011 = Excess-3 0011.
- Decimal 5: BCD 0101; 0101 + 0011 = Excess-3 1000.
- Decimal 9: BCD 1001; 1001 + 0011 = Excess-3 1100.

Let the BCD inputs be **A, B, C, D**, where A is the most significant bit (MSB) and D is the least significant bit (LSB). Let the Excess-3 outputs be **W, X, Y, Z**, where W is the MSB.

## 4. Conversion truth table

| Decimal digit | BCD A B C D | Excess-3 W X Y Z |
|---:|:---:|:---:|
| 0 | 0000 | 0011 |
| 1 | 0001 | 0100 |
| 2 | 0010 | 0101 |
| 3 | 0011 | 0110 |
| 4 | 0100 | 0111 |
| 5 | 0101 | 1000 |
| 6 | 0110 | 1001 |
| 7 | 0111 | 1010 |
| 8 | 1000 | 1011 |
| 9 | 1001 | 1100 |
| Invalid | 1010 | XXXX |
| Invalid | 1011 | XXXX |
| Invalid | 1100 | XXXX |
| Invalid | 1101 | XXXX |
| Invalid | 1110 | XXXX |
| Invalid | 1111 | XXXX |

**Don't-care convention:** The six invalid BCD input combinations are marked X. They are not valid decimal-digit inputs. They may be used as don't-care cells while simplifying the logic, but the resulting circuit is only specified for valid BCD inputs 0000–1001.

## 5. Boolean function minterms

Using the input order A, B, C, D:

- W = Σm(5, 6, 7, 8, 9), d = Σd(10, 11, 12, 13, 14, 15)
- X = Σm(1, 2, 3, 4, 9), d = Σd(10, 11, 12, 13, 14, 15)
- Y = Σm(0, 3, 4, 7, 8), d = Σd(10, 11, 12, 13, 14, 15)
- Z = Σm(0, 2, 4, 6, 8), d = Σd(10, 11, 12, 13, 14, 15)

Here, Σm lists the input combinations for which an output is 1, and Σd lists invalid BCD combinations used as don't-cares.

## 6. K-map simplification

Use a 4-variable K-map. Arrange rows AB and columns CD in Gray-code order:

**00, 01, 11, 10**

The X entries represent don't-care combinations.

### 6.1 K-map for W

| AB \\ CD | 00 | 01 | 11 | 10 |
|---|---:|---:|---:|---:|
| 00 | 0 | 0 | 0 | 0 |
| 01 | 0 | 1 | 1 | 1 |
| 11 | X | X | X | X |
| 10 | 1 | 1 | X | X |

Grouping the 1s with suitable don't-care cells gives:

$$
W = A + BC + BD
$$

Equivalent factored form:

$$
W = A + B(C+D)
$$

### 6.2 K-map for X

| AB \\ CD | 00 | 01 | 11 | 10 |
|---|---:|---:|---:|---:|
| 00 | 0 | 1 | 1 | 1 |
| 01 | 1 | 0 | 0 | 0 |
| 11 | X | X | X | X |
| 10 | 0 | 1 | X | X |

Grouping the 1s with suitable don't-care cells gives:

$$
X = \overline{B}C + \overline{B}D + B\overline{C}\,\overline{D}
$$

Equivalent factored form:

$$
X = \overline{B}(C+D) + B\overline{(C+D)}
$$

### 6.3 K-map for Y

| AB \\ CD | 00 | 01 | 11 | 10 |
|---|---:|---:|---:|---:|
| 00 | 1 | 0 | 1 | 0 |
| 01 | 1 | 0 | 1 | 0 |
| 11 | X | X | X | X |
| 10 | 1 | 0 | X | X |

Grouping the 1s with suitable don't-care cells gives:

$$
Y = CD + \overline{C}\,\overline{D}
$$

This is the XNOR function of C and D:

$$
Y = C \odot D
$$

### 6.4 K-map for Z

| AB \\ CD | 00 | 01 | 11 | 10 |
|---|---:|---:|---:|---:|
| 00 | 1 | 0 | 0 | 1 |
| 01 | 1 | 0 | 0 | 1 |
| 11 | X | X | X | X |
| 10 | 1 | 0 | X | X |

Grouping the 1s with suitable don't-care cells gives:

$$
Z = \overline{D}
$$

## 7. Final simplified Boolean expressions

| Output | Simplified expression |
|---|---|
| W | W = A + BC + BD |
| X | X = B'C + B'D + BC'D' |
| Y | Y = CD + C'D' |
| Z | Z = D' |

The expressions are valid for the specified BCD inputs 0000–1001. The don't-care choices may cause the circuit to produce defined outputs for invalid input combinations; those outputs are not part of the required conversion specification.

## 8. Implementation using universal gates

A universal gate can be used to implement any Boolean function. NAND and NOR are universal gates.

### 8.1 NAND-only realization

Use the NAND gate as an inverter by joining its inputs together:

$$
A' = NAND(A,A),\quad B' = NAND(B,B),\quad C' = NAND(C,C),\quad D' = NAND(D,D)
$$

A two-level NAND realization can be formed from the SOP expressions:

$$
W = A + BC + BD
$$

$$
X = B'C + B'D + BC'D'
$$

$$
Y = CD + C'D',\qquad Z = D'
$$

For an SOP expression, first form the complemented product terms with NAND gates, then combine them with a final NAND gate. Generate complemented literals using tied-input NAND gates wherever required. The diagram gives the output equations and the NAND-only implementation structure.

![NAND-only implementation structure](images/bcd-excess3-nand.svg)

### 8.2 NOR-only realization

A convenient product-of-sums form is:

$$
W = (A+B)(A+C+D)
$$

$$
X = (B+C+D)(B'+C')(B'+D')
$$

$$
Y = (C+D')(D+C')
$$

$$
Z = D'
$$

Generate complemented literals using tied-input NOR gates:

$$
A' = NOR(A,A),\quad B' = NOR(B,B),\quad C' = NOR(C,C),\quad D' = NOR(D,D)
$$

For a POS expression, use NOR gates to form the complemented sum terms, followed by a final NOR gate to combine them. The diagram gives the output equations and the NOR-only implementation structure.

![NOR-only implementation structure](images/bcd-excess3-nor.svg)

**Implementation note:** The equations show the required logic. The exact number of physical gates and the wiring arrangement depend on the available IC package, fan-out, and whether intermediate terms are shared. Check the actual IC datasheets before wiring.

## 9. Design flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Assign BCD inputs A B C D]
    B --> C[Write valid BCD to Excess-3 truth table]
    C --> D[Mark invalid BCD inputs as don't-care]
    D --> E[Draw four 4-variable K-maps]
    E --> F[Minimize each output function]
    F --> G[Obtain W X Y Z Boolean expressions]
    G --> H[Implement using NAND or NOR gates]
    H --> I[Check connections and power]
    I --> J[Apply valid BCD input combinations]
    J --> K[Record four output bits]
    K --> L{Matches Excess-3 truth table?}
    L -- No --> M[Inspect logic and connections]
    M --> J
    L -- Yes --> N[Record verification]
    N --> O([Stop])
```

## 10. Experimental procedure

1. Study the BCD-to-Excess-3 conversion table.
2. Identify the four BCD inputs and four Excess-3 outputs.
3. Write the truth table for decimal digits 0 through 9.
4. Mark input combinations 1010 through 1111 as don't-care conditions.
5. Draw one 4-variable K-map for each output bit W, X, Y and Z.
6. Simplify all four Boolean functions.
7. Select the universal-gate implementation required by the lab instruction (NAND-only, NOR-only, or both).
8. Draw the gate-level circuit and identify the required ICs.
9. With the trainer supply OFF, connect the circuit according to the verified IC pin diagrams.
10. Check power, ground, input and output wiring before switching ON.
11. Apply all ten valid BCD input combinations, from 0000 through 1001.
12. Record W, X, Y and Z for each input.
13. Compare the observed outputs with the theoretical Excess-3 truth table.
14. Switch OFF the supply before changing any connection.

## 11. Observation and verification table

| Decimal | BCD input | Expected Excess-3 | Observed Excess-3 |
|---:|:---:|:---:|:---:|
| 0 | 0000 | 0011 | — |
| 1 | 0001 | 0100 | — |
| 2 | 0010 | 0101 | — |
| 3 | 0011 | 0110 | — |
| 4 | 0100 | 0111 | — |
| 5 | 0101 | 1000 | — |
| 6 | 0110 | 1001 | — |
| 7 | 0111 | 1010 | — |
| 8 | 1000 | 1011 | — |
| 9 | 1001 | 1100 | — |

Enter observed values only after hardware or simulator testing.

## 12. Precautions

- Use only valid BCD input combinations for functional verification.
- Treat 1010–1111 as don't-care inputs during minimization, not as valid decimal digits.
- Verify the IC number and pin diagram before making connections.
- Keep the supply OFF while wiring or modifying the circuit.
- Do not leave logic inputs floating.
- Ensure a common ground and correct supply connections.
- Check that each output is connected to the correct indicator or logic probe.
- Record actual observations separately from theoretical outputs.

## 13. Result

The 4-bit BCD-to-Excess-3 converter is designed using the minimized Boolean functions. The circuit is to be implemented with universal gates and verified for all ten valid BCD input combinations.

## 14. Viva questions and answers

**Q1. What is BCD?**  
Binary Coded Decimal represents each decimal digit separately using four bits.

**Q2. What is Excess-3 code?**  
It is a non-weighted decimal code obtained by adding 3 to each decimal digit's 4-bit BCD representation.

**Q3. Why is it called Excess-3?**  
Every decimal digit is represented by a binary code whose numerical value is three greater than the digit.

**Q4. Convert decimal 5 into Excess-3.**  
BCD 0101 + 0011 = 1000.

**Q5. How many input and output bits are used?**  
Four BCD input bits and four Excess-3 output bits.

**Q6. Which BCD combinations are invalid?**  
1010 through 1111 are invalid for a single 8421 BCD digit.

**Q7. Why are invalid combinations treated as don't-cares?**  
They are outside the valid input domain and can be used to simplify Boolean expressions.

**Q8. What is a universal gate?**  
A gate that can be used alone, with suitable connections, to implement any Boolean function.

**Q9. Which gates are universal?**  
NAND and NOR.

**Q10. How can NAND act as an inverter?**  
Connect both NAND inputs to the same signal: NAND(A,A) = A'.

**Q11. How can NOR act as an inverter?**  
Connect both NOR inputs to the same signal: NOR(A,A) = A'.

**Q12. What is the output Z of this converter?**  
Z = D', for valid BCD inputs.

**Q13. What is the simplified expression for Y?**  
Y = CD + C'D', which is the XNOR of C and D.

**Q14. What is the purpose of a K-map?**  
It simplifies Boolean functions by grouping adjacent 1s, optionally using don't-care cells.

**Q15. Is Excess-3 a weighted code?**  
No. Excess-3 is a non-weighted code.

**Q16. Is Excess-3 self-complementing?**  
Yes. The bitwise complement of the Excess-3 code for a decimal digit represents the Excess-3 code for its 9's complement.

**Q17. What is the Excess-3 code for decimal 9?**  
1100.

**Q18. Why must the observed output be checked for all ten valid inputs?**  
To verify the converter's operation over the complete valid BCD input range.

---

**Submission note:** The circuit diagrams are functional logic-design references. Confirm IC pin assignments, supply requirements and actual trainer-kit wiring against the component datasheets and laboratory instructions before implementation.
