---
title: Motor Start-Stop
tags:
  - application
---

# Motor Start-Stop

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
Run a motor after Start is pressed, stop it with Stop, and make simultaneous Start+Stop safe.

## Solution Strategy
- Use a latch bit or seal-in branch.
- Make Stop dominant.
- Use NC stop wiring but name the PLC tag by logical meaning, for example StopPressed or StopOK.
- Drive a contactor/relay coil, not the motor directly.

## Required PLC Instructions
- [[SET]]
- [[RESET]]
- [[R_TRIG]]

## Related Theory
- [[Digital Inputs and Outputs]]
- [[PLC Wiring]]
- [[Start-Stop Latch]]
- [[Emergency Stop]]

## Solved Examples
- [[Example - Stop Priority Motor Latch]]

## Exam Tasks
- [[Task 1 - PLC Wiring Diagram]]
- [[Task 2 - Start Stop Motor]]

## System Description
A basic motor starter is controlled by a Start pushbutton, a normally closed Stop chain represented as `StopOK`, and a motor contactor output. Stop and fault conditions dominate Start.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[Start-Stop Latch]], [[Digital Inputs and Outputs]], [[PLC Wiring]]
- Used functions/instructions: [[SET]], [[RESET]], [[R_TRIG]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
flowchart LR
    Start --> Logic["Stop-priority latch"]
    StopOK --> Logic
    FaultOK --> Logic
    Logic --> MotorCmd
```

### Inputs, Outputs, And Internal Data
- Inputs: `Start`, `StopOK`, `FaultOK`.
- Output: `MotorCmd`.
- Internal: `RunLatch` stores the run request.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
PROGRAM App_MotorStartStop
VAR_INPUT
    Start   : BOOL;
    StopOK  : BOOL;
    FaultOK : BOOL;
END_VAR
VAR_OUTPUT
    MotorCmd : BOOL;
END_VAR
VAR
    RunLatch : BOOL;
END_VAR
```

### Structured Text Application
```iecst
(* Input section *)
(* Start is TRUE while pressed. StopOK is TRUE when the stop chain is healthy. *)

(* Work section *)
RunLatch := StopOK AND FaultOK AND (Start OR RunLatch);

(* Output section *)
MotorCmd := RunLatch;
```

### Commissioning Checklist
- Press Start with StopOK and FaultOK TRUE: MotorCmd turns on.
- Press Stop or remove FaultOK: MotorCmd turns off.
- Press Start and Stop together: MotorCmd remains off.
