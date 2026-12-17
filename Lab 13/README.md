# Lab 13 — Design and Verification of Half Adder and Full Adder

**Course:** CS22003 — Digital Logic and Microprocessor Laboratory  
**Department:** Computer Science and Engineering, NIT Silchar  
**Experiment:** Design, implement and verify half-adder and full-adder circuits.

---

## 1. Aim

1. To design and verify a half adder using basic logic gates.
2. To design and verify a full adder using basic logic gates.
3. To derive the Sum and Carry Boolean functions using truth tables and Karnaugh maps.
4. To compare theoretical outputs with the outputs obtained from the trainer kit or simulator.

## 2. Apparatus / components

Use the components specified by the instructor or the available laboratory kit. A typical gate-level implementation may use:

| IC | Function | Use |
|---|---|---|
| 7486 | XOR gates | Sum generation |
| 7408 | AND gates | Carry terms |
| 7432 | OR gates | Combining full-adder carry terms |
| Digital IC trainer / regulated logic supply | Input and output testing | Circuit verification |
| Connecting wires | Interconnections | Circuit construction |

**Important:** Confirm the IC family, supply requirements, pin diagram and trainer-kit procedure from the actual components and laboratory instructions before wiring. Do not assume pin numbers from this functional table.

## 3. Theory

An adder is a combinational logic circuit that performs binary addition.

- A **half adder** adds two one-bit inputs, A and B. It has no carry-in input.
- A **full adder** adds three one-bit inputs: A, B and carry-in (Cin).

Both circuits produce two outputs:
- **Sum (S):** least-significant bit of the addition.
- **Carry-out (C or Cout):** carry generated into the next bit position.

## 4. Experiment A — Half Adder

### 4.1 Truth table

| A | B | Sum (S) | Carry (C) |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

### 4.2 Boolean expressions

From the truth table:

- Sum is 1 when the inputs are different.
- Carry is 1 only when both inputs are 1.

Therefore:

\[
S = \overline{A}B + A\overline{B} = A \oplus B
\]

\[
C = AB
\]

### 4.3 K-map derivation

**Sum K-map**

| A \ B | 0 | 1 |
|---|---:|---:|
| 0 | 0 | 1 |
| 1 | 1 | 0 |

The two 1s are isolated; no adjacent pair can be formed. Hence:

\[
S = \overline{A}B + A\overline{B} = A \oplus B
\]

**Carry K-map**

| A \ B | 0 | 1 |
|---|---:|---:|
| 0 | 0 | 0 |
| 1 | 0 | 1 |

The single 1 occurs at A=1, B=1:

\[
C = AB
\]

### 4.4 Logic diagram

![Half-adder logic circuit](images/half-adder.svg)

The half adder uses:
- One XOR gate to generate Sum.
- One AND gate to generate Carry.

### 4.5 Working

1. Apply A and B to both gates.
2. The XOR gate produces 1 when exactly one input is 1.
3. The AND gate produces 1 only when both inputs are 1.
4. Check all four input combinations against the truth table.

## 5. Experiment B — Full Adder

### 5.1 Truth table

| A | B | Cin | Sum (S) | Cout |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

### 5.2 Boolean expressions from the truth table

The Sum output is 1 for minterms 1, 2, 4 and 7:

\[
S = \overline{A}\,\overline{B}Cin
+ \overline{A}B\overline{Cin}
+ A\overline{B}\overline{Cin}
+ ABCin
\]

This is the three-input XOR:

\[
S = A \oplus B \oplus Cin
\]

The Carry output is 1 whenever at least two of the three inputs are 1:

\[
Cout = AB + ACin + BCin
\]

An equivalent factored form is:

\[
Cout = AB + (A \oplus B)Cin
\]

### 5.3 K-map derivation

Use a three-variable K-map with columns in Gray-code order **AB = 00, 01, 11, 10** and rows **Cin = 0, 1**.

**Sum K-map**

| Cin \ AB | 00 | 01 | 11 | 10 |
|---|---:|---:|---:|---:|
| 0 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 1 | 0 |

The four 1s are isolated in this K-map. The resulting minterm expression is:

\[
S = \overline{A}\,\overline{B}Cin
+ \overline{A}B\overline{Cin}
+ A\overline{B}\overline{Cin}
+ ABCin
= A \oplus B \oplus Cin
\]

**Carry K-map**

| Cin \ AB | 00 | 01 | 11 | 10 |
|---|---:|---:|---:|---:|
| 0 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 1 | 1 |

Make three overlapping pairs:
- Pair at columns AB=11 for both Cin rows gives AB.
- Pair on the Cin=1 row at AB=01 and 11 gives BCin.
- Pair on the Cin=1 row at AB=11 and 10 gives ACin.

Therefore:

\[
Cout = AB + BCin + ACin
\]

### 5.4 Logic diagram

![Full-adder logic circuit](images/full-adder.svg)

A full adder can be implemented using:
- Two XOR gates for Sum.
- Two AND gates and one OR gate for Carry-out, using the factored expression.
- Alternatively, three AND gates and one OR gate for the sum-of-products carry expression.

### 5.5 Full adder using two half adders

Let the first half adder add A and B:

\[
S_1 = A \oplus B, \qquad C_1 = AB
\]

Let the second half adder add S1 and Cin:

\[
S = S_1 \oplus Cin, \qquad C_2 = S_1Cin
\]

Combine the two carry outputs:

\[
Cout = C_1 + C_2 = AB + (A \oplus B)Cin
\]

![Full adder using two half adders](images/full-adder-two-half-adders.svg)

## 6. Comparison

| Feature | Half Adder | Full Adder |
|---|---|---|
| Number of inputs | 2 | 3 |
| Carry-in | Not present | Present |
| Outputs | Sum, Carry | Sum, Carry-out |
| Sum function | A XOR B | A XOR B XOR Cin |
| Carry function | AB | AB + ACin + BCin |
| Typical use | First stage of simple addition | Multi-bit binary addition |

## 7. Design / verification flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Identify inputs and outputs]
    B --> C[Prepare truth table]
    C --> D[Derive Boolean expressions]
    D --> E[Minimize using K-maps]
    E --> F[Draw gate-level circuit]
    F --> G[Connect circuit as per verified IC pinouts]
    G --> H[Apply every input combination]
    H --> I[Record Sum and Carry outputs]
    I --> J{Do outputs match truth table?}
    J -- No --> K[Check wiring, IC power and connections]
    K --> H
    J -- Yes --> L[Record verification]
    L --> M([Stop])
```

## 8. Experimental procedure

1. Identify the required logic gates and verify the IC markings.
2. Keep the trainer kit supply OFF while making connections.
3. Construct the half-adder circuit according to the circuit diagram and the actual IC pin diagrams.
4. Check power, ground and all interconnections before switching ON.
5. Apply all four combinations of A and B.
6. Record Sum and Carry outputs.
7. Switch OFF the supply before modifying the circuit.
8. Construct the full-adder circuit.
9. Apply all eight combinations of A, B and Cin.
10. Record Sum and Cout outputs and compare them with the theoretical truth table.
11. Correct any discrepancy only after checking the circuit connections and IC pinouts.

## 9. Observation tables

### 9.1 Half adder

| A | B | Theoretical S | Observed S | Theoretical C | Observed C |
|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | — | 0 | — |
| 0 | 1 | 1 | — | 0 | — |
| 1 | 0 | 1 | — | 0 | — |
| 1 | 1 | 0 | — | 1 | — |

### 9.2 Full adder

| A | B | Cin | Theoretical S | Observed S | Theoretical Cout | Observed Cout |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | — | 0 | — |
| 0 | 0 | 1 | 1 | — | 0 | — |
| 0 | 1 | 0 | 1 | — | 0 | — |
| 0 | 1 | 1 | 0 | — | 1 | — |
| 1 | 0 | 0 | 1 | — | 0 | — |
| 1 | 0 | 1 | 0 | — | 1 | — |
| 1 | 1 | 0 | 0 | — | 1 | — |
| 1 | 1 | 1 | 1 | — | 1 | — |

*Enter observed values only after performing the hardware or simulator verification.*

## 10. Precautions

- Verify the IC pin diagram and supply connections before powering the circuit.
- Do not change connections while the trainer-kit supply is ON.
- Ensure that all inputs are at defined logic levels; do not leave inputs floating.
- Check common ground and output connections.
- Follow the trainer kit's specified supply voltage and current limits.
- Compare every input combination, not just one or two test cases.
- Keep theoretical values separate from actual observations.

## 11. Result

The half-adder and full-adder circuits are designed using the derived Boolean functions. Their outputs are to be verified for all possible input combinations and compared with the corresponding truth tables.

## 12. Viva questions and answers

**Q1. What is a half adder?**  
A combinational circuit that adds two one-bit inputs and generates Sum and Carry.

**Q2. Why is it called a half adder?**  
It has no carry-in input, so it cannot directly add the carry from a previous stage.

**Q3. Which gates are required for a half adder?**  
One XOR gate for Sum and one AND gate for Carry.

**Q4. What is the Sum expression of a half adder?**  
S = A XOR B.

**Q5. What is the Carry expression of a half adder?**  
C = AB.

**Q6. What is a full adder?**  
A combinational circuit that adds A, B and an incoming carry bit.

**Q7. Why does a full adder have eight truth-table rows?**  
It has three binary inputs, so there are 2^3 = 8 possible combinations.

**Q8. What is the Sum expression of a full adder?**  
S = A XOR B XOR Cin.

**Q9. What is the Carry expression of a full adder?**  
Cout = AB + ACin + BCin.

**Q10. How can a full adder be constructed from half adders?**  
Use two half adders and one OR gate to combine their carry outputs.

**Q11. What is the difference between XOR and OR?**  
XOR is 1 when the inputs differ; OR is 1 when at least one input is 1.

**Q12. What is a K-map used for?**  
It simplifies Boolean expressions by grouping adjacent 1s or 0s.

**Q13. Why are K-map columns arranged in Gray-code order?**  
Adjacent columns must differ in only one variable.

**Q14. Can a half adder be used as the only circuit in a multi-bit adder?**  
No. Higher bit positions must account for carry-in, which requires full-adder functionality.

**Q15. What is a combinational circuit?**  
A logic circuit whose outputs depend only on its present inputs, not on stored past states.

---

**Submission note:** The circuit diagrams are functional logic diagrams. Confirm the actual IC pin connections against the IC datasheets and your laboratory kit before wiring.
