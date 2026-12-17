# CS22003 — Digital Logic and Microprocessor Laboratory

<p align="center">
  <strong>National Institute of Technology Silchar</strong><br>
  B.Tech. Computer Science and Engineering
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Course-CS22003-blue?style=for-the-badge" alt="Course code">
  <img src="https://img.shields.io/badge/Repository-Digital%20Logic%20Lab-informational?style=for-the-badge" alt="Laboratory repository">
  <img src="https://img.shields.io/badge/Status-In%20Progress-orange?style=for-the-badge" alt="In progress">
</p>

## About

This repository is intended to organize practical experiments, circuit designs, truth tables, Boolean derivations, observations, and viva preparation for **Digital Logic and Microprocessor Laboratory (CS22003)**.

**Repository focus:** Digital logic design, 8085/8086 microprocessor architecture and assembly programming, peripheral interfacing, and application-based hardware/software experiments.

**Tools and implementation:** Digital logic design and circuit simulation / hardware implementation as specified by each practical

> The experiment index below reflects the practical topics currently identified for this repository. Exact experiment numbering, hardware details, and evaluation requirements will follow the original laboratory sheets.

## Official syllabus (NIT Silchar)

**L–T–P–C:** `0-0-3-1.5`  
**Prerequisite:** Not specified in the published syllabus excerpt

### 1. Digital Logic Design — Foundation Experiments

- Realization of logic gates using universal NAND/NOR gates (Digital IC Trainer Kit).
- Design of a 4-bit magnitude comparator (74xx series ICs).
- Implementation of an 8:1 multiplexer using IC 74151 (Digital IC Trainer Kit).
- Design of a 3-bit asynchronous ripple counter (flip-flop ICs, 7476).

### 2. 8085/8086 Assembly Language Programming

- Addition and subtraction of two 8-bit hexadecimal numbers, including carry/borrow.
- Sorting N numbers in a data array.
- BCD-to-hexadecimal conversion.

### 3. Interfacing and Peripheral Programming

- Interfacing a stepper motor to 8085/8086 using 8255.
- Square-wave generation using 8255.

### 4. Application-Based Experiments and Mini Project

- Digital clock implementation.
- Mini project: digital clock or traffic-light controller (integrated hardware/software).

## Practical documentation

Labs 1–11 document the 8085 assembly-language practicals currently collected. **Lab 12 begins the Digital Logic practicals.** Digital Logic handbooks include truth tables, Boolean derivations, K-maps, gate-level diagrams, verification procedures and observation tables as appropriate. The official syllabus experiment sequence is documented separately below. Lab handouts and instructor-specific instructions take precedence for exact practical procedures and trainer-kit details.

## Repository structure

```text
CS22003/
├── README.md
├── Lab 1/
│   └── README.md       # 8085 microprocessor introductory handbook
├── Lab 2/
│   └── README.md       # 8-bit addition
├── Lab 3/
│   └── README.md       # 16-bit addition and 8-bit subtraction
├── Lab 4/
│   └── README.md       # 16-bit subtraction
├── Lab 5/
│   └── README.md       # 8-bit shift-and-add multiplication
├── Lab 6/
│   └── README.md       # Integer square root using odd-number subtraction
├── Lab 7/
│   └── README.md       # Block data transfer
└── ...
```

## Lab and experiment index

| Lab / Area | Topic | Documentation |
|---|---|---|
| Lab 1 — Introductory theory | Introduction to microprocessors; 8085 specifications, internal architecture, registers, bus architecture, pin signals, ALE and demultiplexing, memory/I/O, instruction cycles, interrupts and viva | [Open the detailed Lab 1 handbook](Lab%201/README.md) |
| Lab 2 | Addition of two 8-bit numbers; sum and carry storage, opcode/timing tables, flowchart and verification | [Open Lab 2](Lab%202/README.md) |
| Lab 3 — Experiment A | Addition of two 16-bit numbers; register-pair operations, carry storage and verification | [Open Lab 3](Lab%203/README.md) |
| Lab 3 — Experiment B | Subtraction of two 8-bit numbers; difference and borrow storage, opcode/timing tables and verification | [Open Lab 3](Lab%203/README.md) |
| Lab 4 | Subtraction of two 16-bit numbers; low-byte borrow propagation, final borrow storage, opcode/timing tables and verification | [Open Lab 4](Lab%204/README.md) |
| Lab 5 | Multiplication of two 8-bit numbers using bit rotation / shift-and-add; 16-bit product storage, flowchart and timing analysis | [Open Lab 5](Lab%205/README.md) |
| Lab 6 | Integer square root of an 8-bit number using repeated subtraction of consecutive odd numbers; result and remainder storage | [Open Lab 6](Lab%206/README.md) |
| Lab 7 | Block transfer of data using HL/DE pointers, accumulator, counter and loop; memory verification and timing analysis | [Open Lab 7](Lab%207/README.md) |
| Lab 9 | (A) Count 1s and 0s in an 8-bit number; (B) arrange five 8-bit numbers in ascending order using bubble sort | [Open Lab 9](Lab%209/README.md) |
| Lab 10 | Convert a two-digit packed BCD number to its equivalent 8-bit binary value | [Open Lab 10](Lab%2010/README.md) |
| Lab 11 | Arrange five unsigned 8-bit numbers in descending order using bubble sort | [Open Lab 11](Lab%2011/README.md) |
| Lab 12 | Design and verify half subtractor and full subtractor: truth tables, Boolean expressions, K-maps and gate-level circuits | [Open Lab 12](Lab%2012/README.md) |
| Lab 13 | Design and verify half adder and full adder: truth tables, Boolean expressions, K-map derivations, gate-level diagrams and full adder using two half adders | [Open Lab 13](Lab%2013/README.md) |
| Lab 14 | Design a 4-bit BCD-to-Excess-3 code converter using universal NAND/NOR gates; truth table, four K-maps, minimized expressions and verification | [Open Lab 14](Lab%2014/README.md) |

### Official syllabus experiments

| Area | Official experiment / task | Documentation |
|---|---|---|
| Digital logic | Universal NAND/NOR gate realization | To be added from lab sheet |
| Digital logic | 4-bit magnitude comparator | To be added from lab sheet |
| Digital logic | 8:1 multiplexer using 74151 | To be added from lab sheet |
| Digital logic | 3-bit asynchronous ripple counter using 7476 | To be added from lab sheet |
| 8085/8086 | 8-bit hexadecimal addition/subtraction | To be added from lab sheet |
| 8085/8086 | Sorting N numbers in an array | To be added from lab sheet |
| 8085/8086 | BCD-to-hexadecimal conversion | To be added from lab sheet |
| Interfacing | Stepper motor using 8255 | To be added from lab sheet |
| Interfacing | Square-wave generation using 8255 | To be added from lab sheet |
| Mini project | Digital clock or traffic-light controller | To be added from lab sheet |

## What each experiment folder will contain

Where relevant, each experiment will include:

- Original problem statement and experiment numbering.
- Truth tables and input/output combinations.
- Boolean expressions and step-by-step simplification.
- Karnaugh maps and logic circuit diagrams.
- Gate-level implementation and IC details when specified.
- Procedure, observation tables, and verified results.
- Explanation of circuit operation and viva questions.

## Setup and verification

The exact simulator, trainer kit, ICs, or hardware setup will be documented according to the instructions for each experiment.

## Repository conventions

- Preserve the original experiment order and question wording.
- Include diagrams alongside the derivations and circuit descriptions.
- Clearly distinguish theoretical results from measured or simulated observations.
- Record assumptions and pin/IC details only when confirmed by the lab sheet or hardware setup.
- Do not mark an experiment complete until its design and verification are documented.

## Author

**Ayush Verma**  
B.Tech. Computer Science and Engineering · NIT Silchar

---

<p align="center">
  <sub>CS22003 · Digital Logic Laboratory · NIT Silchar</sub>
</p>
