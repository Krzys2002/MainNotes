---
title: Digital Approximation in PLC
tags:
  - application
---

# Digital Approximation in PLC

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
Implement a continuous transfer function digitally in PLC code.

## Solution Strategy
- Pick sample time Ts.
- Derive a difference equation.
- Store previous input/output values.
- Run the code in a cyclic interrupt or fixed-period task.

## Required PLC Instructions
- [[MOVE]]
- [[LIMIT]]

## Related Theory
- [[Discrete Approximation]]
- [[Cyclic Interrupt]]
- [[PID Control]]

## Solved Examples
- [[Example - Discrete Integrator]]

## Exam Tasks
- [[Task 9 - Digital Approximation]]

## System Description
A continuous dynamic block is implemented as a discrete equation called at a fixed sample period. The application stores previous state and updates it once per sample.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[Discrete Approximation]], [[Cyclic Interrupt]], [[PID Control]]
- Used functions/instructions: [[MOVE]], [[LIMIT]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
flowchart LR
    U --> Eq["Difference equation"]
    State["Previous Y"] --> Eq
    Eq --> Y
    Y --> State
```

### Inputs, Outputs, And Internal Data
- Inputs: `U`, `Ts_s`, `Reset`.
- Output: `Y`.
- Internal: stored integrator state.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
FUNCTION_BLOCK FB_AppDiscreteIntegrator
VAR_INPUT
    U     : REAL;
    Ts_s  : REAL := 0.1;
    Reset : BOOL;
END_VAR
VAR_OUTPUT
    Y : REAL;
END_VAR
VAR
    K : REAL := 2.5;
    T : REAL := 3.0;
END_VAR
END_FUNCTION_BLOCK
```

### Structured Text Application
```iecst
(* Input section *)
(* U is sampled once per fixed-period call. *)

(* Work section *)
IF Reset THEN
    Y := 0.0;
ELSE
    Y := Y + Ts_s * (K / T) * U;
END_IF;

(* Output section *)
(* Y is retained in the FB instance. *)
```

### Commissioning Checklist
- Call from a fixed-period task.
- Verify Ts_s uses seconds.
- Reset before a new test run.
