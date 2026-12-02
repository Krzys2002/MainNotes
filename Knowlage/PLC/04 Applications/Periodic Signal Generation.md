---
title: Periodic Signal Generation
tags:
  - application
---

# Periodic Signal Generation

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
Generate repeated output pulses or blinking signals.

## Solution Strategy
- For simple blinking, use a timer-driven state bit.
- For precise timing, use a cyclic interrupt and an elapsed counter.
- For fixed pulse width, use TP.
- Reset timers and counters when enable input is FALSE.

## Required PLC Instructions
- [[TON]]
- [[TP]]
- [[R_TRIG]]

## Related Theory
- [[Timers]]
- [[Cyclic Interrupt]]
- [[PLC Scan Cycle]]

## Solved Examples
- [[Example - 2 Second Blinker]]
- [[Example - Two Output Timing Pattern]]

## Exam Tasks
- [[Task 4 - Motor Light Flashing]]
- [[Task 5 - Timed Output Pattern]]
- [[Task 6 - Cyclic Interrupt Timing]]

## System Description
A periodic signal generator creates repeatable output windows from a fixed cyclic time base. This base is suitable for blinkers, pulses, and exam timing diagrams.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[Timers]], [[Cyclic Interrupt]], [[PLC Scan Cycle]]
- Used functions/instructions: [[TON]], [[TP]], [[R_TRIG]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
flowchart LR
    Enable --> Tick["Cycle tick"]
    Tick --> Phase["Phase windows"]
    Phase --> OutA
    Phase --> OutB
```

### Inputs, Outputs, And Internal Data
- Input: `Enable`.
- Outputs: `OutA`, `OutB`.
- Internal: `Tick` counts cyclic calls.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
PROGRAM App_PeriodicSignalGeneration
VAR_INPUT
    Enable : BOOL;
END_VAR
VAR_OUTPUT
    OutA : BOOL;
    OutB : BOOL;
END_VAR
VAR
    Tick : INT;
END_VAR
```

### Structured Text Application
```iecst
(* Input section *)
(* Call this program from a 100 ms cyclic interrupt. *)

(* Work section *)
IF Enable THEN
    Tick := Tick + 1;
    IF Tick >= 160 THEN
        Tick := 0;
    END_IF;
ELSE
    Tick := 0;
END_IF;

(* Output section *)
OutA := Enable AND (Tick < 100);
OutB := Enable AND (Tick >= 20) AND (Tick < 40);
```

### Commissioning Checklist
- Enable FALSE resets outputs.
- OutA stays TRUE for 10 s in a 16 s cycle.
- OutB pulses for 2 s in the configured window.
