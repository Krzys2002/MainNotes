---
title: Cyclic Interrupt Pulse Generator
tags:
  - application
---

# Cyclic Interrupt Pulse Generator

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
Generate the same pattern as timer logic using a fixed cyclic interrupt.

## Solution Strategy
- Configure a known interrupt period, for example 100 ms.
- Increment an elapsed tick counter only while enabled.
- Use modulo arithmetic to decide output windows.
- Reset counters and outputs when disabled.

## Required PLC Instructions
- [[COMPARE]]
- [[MOVE]]

## Related Theory
- [[Cyclic Interrupt]]
- [[Discrete Approximation]]
- [[PLC Scan Cycle]]

## Solved Examples
- [[Example - Cyclic Interrupt Pulse Pattern]]

## Exam Tasks
- [[Task 6 - Cyclic Interrupt Timing]]

## System Description
A cyclic interrupt pulse generator uses a known interrupt period instead of IEC timers. It is useful when exam tasks require timing without timer blocks.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[Cyclic Interrupt]], [[Discrete Approximation]], [[Periodic Signal Generation]]
- Used functions/instructions: [[COMPARE]], [[MOVE]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
flowchart TD
    OB["Cyclic OB"] --> Tick
    Tick --> Compare["Compare tick windows"]
    Compare --> Outputs
```

### Inputs, Outputs, And Internal Data
- Input: `Enable`.
- Outputs: `OutA`, `OutB`, `CycleSecond`.
- Internal: tick counter.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
PROGRAM App_CyclicInterruptPulseGenerator
VAR_INPUT
    Enable : BOOL;
END_VAR
VAR_OUTPUT
    OutA        : BOOL;
    OutB        : BOOL;
    CycleSecond : REAL;
END_VAR
VAR
    Tick : INT;
END_VAR
```

### Structured Text Application
```iecst
(* Input section *)
(* Assumed call period: 100 ms. *)

(* Work section *)
IF Enable THEN
    Tick := Tick + 1;
    IF Tick >= 160 THEN
        Tick := 0;
    END_IF;
ELSE
    Tick := 0;
END_IF;

CycleSecond := INT_TO_REAL(Tick) * 0.1;

(* Output section *)
OutA := Enable AND (CycleSecond < 10.0);
OutB := Enable AND (CycleSecond >= 2.0) AND (CycleSecond < 4.0);
```

### Commissioning Checklist
- Confirm the OB period really is 100 ms.
- Change tick limits if the OB period changes.
- Monitor CycleSecond during commissioning.
