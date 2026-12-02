---
title: Sequential Machine
tags:
  - application
---

# Sequential Machine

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
Control multi-step or concurrent processes with clear start, finish, and restart conditions.

## Solution Strategy
- Define initial, running, waiting, finished, and reset states.
- Use SFC for parallel branches when two processes run concurrently.
- Set TotalFinish only after both branches finish.
- Restart both processes from a single TotalStart command.

## Required PLC Instructions
- [[SET]]
- [[RESET]]
- [[R_TRIG]]

## Related Theory
- [[Sequential Programming]]
- [[Sequential Function Chart (SFC)]]
- [[Function Blocks]]

## Solved Examples
- [[Example - Parallel SFC Processes]]

## Exam Tasks
- [[Task 12 - Parallel SFC Processes]]

## System Description
A sequential machine is modeled with explicit states. Outputs are assigned from the active state, and transitions move the machine through its process.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[Sequential Programming]], [[State Machine]], [[Sequential Function Chart (SFC)]]
- Used functions/instructions: [[SET]], [[RESET]], [[R_TRIG]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Step1: Start
    Step1 --> Step2: Sensor1
    Step2 --> Done: Sensor2
    Done --> Idle: Reset
```

### Inputs, Outputs, And Internal Data
- Inputs: `Start`, `Sensor1`, `Sensor2`, `Reset`.
- Outputs: `Actuator1`, `Actuator2`, `Done`.
- Internal: integer state.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
PROGRAM App_SequentialMachine
VAR_INPUT
    Start   : BOOL;
    Sensor1 : BOOL;
    Sensor2 : BOOL;
    Reset   : BOOL;
END_VAR
VAR_OUTPUT
    Actuator1 : BOOL;
    Actuator2 : BOOL;
    Done      : BOOL;
END_VAR
VAR
    State : INT := 0;
END_VAR
```

### Structured Text Application
```iecst
(* Input section *)
IF Reset THEN
    State := 0;
END_IF;

(* Work section *)
CASE State OF
0: IF Start THEN State := 10; END_IF;
10: IF Sensor1 THEN State := 20; END_IF;
20: IF Sensor2 THEN State := 30; END_IF;
30: IF Reset THEN State := 0; END_IF;
END_CASE;

(* Output section *)
Actuator1 := State = 10;
Actuator2 := State = 20;
Done := State = 30;
```

### Commissioning Checklist
- Verify only the state's outputs are active.
- Verify reset returns to Idle.
- Add timeouts for real machines.
