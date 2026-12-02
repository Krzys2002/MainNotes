---
title: Formula Calculation and Clamping
tags:
  - application
---

# Formula Calculation and Clamping

> [!info] Source spine
- [[Presentations/02_PLC_lecture_2025_4pp-2.pdf|Lecture 02 - Counters and literals]]
- [[Presentations/03_PLC_lecture_2023.pdf|Lecture 03 - Structuring tasks and interrupts]]
- [[Presentations/04_PLC_lecture_2025.pdf|Lecture 04 - LD programming issues]]
- [[Presentations/05_PLC_lecture_2025_ST_6pp.pdf|Lecture 05 - Structured Text]]
- [[Presentations/07_PLC_lecture_2025_hardware_6pp.pdf|Lecture 07 - Hardware]]
- [[Presentations/08_PLC_lecture_2025_SFC_6pp.pdf|Lecture 08 - SFC]]
- [[Presentations/09_PLC_lecture_2025_discret_6pp.pdf|Lecture 09 - Discrete control]]
- [[Presentations/PLC_lecture_2025_communication_ASi_IOLink.pdf|Communication - S7-1200, AS-i, IO-Link]]

## Problem Pattern
Calculate a numerical expression and limit the result to a required range.

## Solution Strategy
- Use REAL variables.
- Calculate the raw formula first.
- Use LIMIT to clamp the final value.
- Keep expression precedence readable with parentheses.

## Required PLC Instructions
- [[LIMIT]]
- [[COMPARE]]

## Related Theory
- [[Structured Text (ST)]]
- [[Analog Scaling]]

## Solved Examples
- [[Example - Polynomial Clamp]]

## Exam Tasks
- [[Task 7 - Formula With Limits]]

## System Description
A numerical application calculates a formula using REAL arithmetic and clamps the final result to a safe or required range.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[Structured Text (ST)]], [[Analog Scaling]]
- Used functions/instructions: [[LIMIT]], [[COMPARE]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
flowchart LR
    X --> Formula["x*x + 5*x - 10"]
    Formula --> Clamp["LIMIT"]
    Clamp --> Y
```

### Inputs, Outputs, And Internal Data
- Input: `X`.
- Outputs: `Y_Raw`, `Y`.
- No persistent internal state.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
PROGRAM App_FormulaCalculationAndClamping
VAR_INPUT
    X : REAL;
END_VAR
VAR_OUTPUT
    Y_Raw : REAL;
    Y     : REAL;
END_VAR
```

### Structured Text Application
```iecst
(* Input section *)
(* X is already a valid REAL value. *)

(* Work section *)
Y_Raw := X * X + 5.0 * X - 10.0;

(* Output section *)
Y := LIMIT(MN := -10.0, IN := Y_Raw, MX := 40.0);
```

### Commissioning Checklist
- Check X=0 gives -10.
- Check large X clamps at 40.
- Use REAL constants to avoid integer behavior.
