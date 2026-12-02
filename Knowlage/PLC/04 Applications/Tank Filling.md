---
title: Tank Filling
tags:
  - application
---

# Tank Filling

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
Fill, monitor, drain, and refill tanks using level sensors and valves.

## Solution Strategy
- Model empty/filling/full/draining as states.
- Use interlocks so fill and drain valves are not open incorrectly.
- Use SFC for two tanks or repeated cycles.
- Add timeout alarms for stuck sensors.

## Required PLC Instructions
- [[SET]]
- [[RESET]]
- [[TON]]

## Related Theory
- [[Sequential Programming]]
- [[Sequential Function Chart (SFC)]]
- [[Digital Inputs and Outputs]]

## Solved Examples
- [[Example - Tank Fill Sequence]]

## Exam Tasks
- [[Task 12 - Parallel SFC Processes]]

## System Description
A tank filling system is controlled as states: idle, filling, waiting full, draining, and fault. Valve outputs are owned by the active state.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[Sequential Programming]], [[Sequential Function Chart (SFC)]], [[Digital Inputs and Outputs]]
- Used functions/instructions: [[SET]], [[RESET]], [[TON]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Filling: Start
    Filling --> FullWait: HighLevel
    FullWait --> Draining: DrainRequest
    Draining --> Idle: LowLevel
    Filling --> Fault: timeout
    Draining --> Fault: timeout
    Fault --> Idle: Reset
```

### Inputs, Outputs, And Internal Data
- Inputs: start, drain request, level switches, reset.
- Outputs: fill valve, drain valve, fault.
- Internal: state and timeout timer.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
PROGRAM App_TankFilling
VAR_INPUT
    Start        : BOOL;
    DrainRequest : BOOL;
    HighLevel    : BOOL;
    LowLevel     : BOOL;
    Reset        : BOOL;
END_VAR
VAR_OUTPUT
    FillValve  : BOOL;
    DrainValve : BOOL;
    Fault      : BOOL;
END_VAR
VAR
    State       : INT := 0;
    StepTimeout : TON;
END_VAR
```

### Structured Text Application
```iecst
(* Input section *)
IF Reset THEN
    State := 0;
END_IF;

(* Work section *)
StepTimeout(IN := (State = 10) OR (State = 30), PT := T#30s);

CASE State OF
0: IF Start THEN State := 10; END_IF;
10: IF HighLevel THEN State := 20; ELSIF StepTimeout.Q THEN State := 90; END_IF;
20: IF DrainRequest THEN State := 30; END_IF;
30: IF LowLevel THEN State := 0; ELSIF StepTimeout.Q THEN State := 90; END_IF;
90: IF Reset THEN State := 0; END_IF;
END_CASE;

(* Output section *)
FillValve := State = 10;
DrainValve := State = 30;
Fault := State = 90;
```

### Commissioning Checklist
- Fill and drain valves are never both TRUE.
- Timeout creates fault.
- Reset returns to idle.
