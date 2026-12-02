---
title: Emergency Stop
tags:
  - application
---

# Emergency Stop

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
Stop hazardous motion safely.

## Solution Strategy
- Use certified safety hardware for real emergency stop circuits.
- Use PLC logic only for indication, reset requests, and non-safety interlocks unless a safety PLC is used.
- Design stop-dominant software behavior.

## Required PLC Instructions
- [[RESET]]

## Related Theory
- [[Digital Inputs and Outputs]]
- [[PLC Wiring]]
- [[HMI and Manual Control]]

## Solved Examples
- [[Example - Stop Priority Motor Latch]]

## Exam Tasks
- [[Task 1 - PLC Wiring Diagram]]
- [[Task 2 - Start Stop Motor]]

## System Description
Emergency stop handling in this educational software base shows how PLC logic should react to a safety chain status. Real emergency stop removal of power must be safety-rated hardware or a safety PLC.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[Digital Inputs and Outputs]], [[PLC Wiring]], [[HMI and Manual Control]]
- Used functions/instructions: [[RESET]], [[SET]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
flowchart LR
    EStopOK --> Logic["Permit logic"]
    Reset --> Logic
    Logic --> MachineEnable
    Logic --> Status
```

### Inputs, Outputs, And Internal Data
- Inputs: `EStopOK`, `Reset`, `StartRequest`.
- Outputs: `MachineEnable`, `EStopAlarm`.
- Internal: alarm latch.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
PROGRAM App_EmergencyStopReaction
VAR_INPUT
    EStopOK      : BOOL;
    Reset        : BOOL;
    StartRequest : BOOL;
END_VAR
VAR_OUTPUT
    MachineEnable : BOOL;
    EStopAlarm    : BOOL;
END_VAR
VAR
    EnableLatch : BOOL;
END_VAR
```

### Structured Text Application
```iecst
(* Input section *)
IF NOT EStopOK THEN
    EStopAlarm := TRUE;
    EnableLatch := FALSE;
ELSIF Reset THEN
    EStopAlarm := FALSE;
END_IF;

(* Work section *)
IF StartRequest AND EStopOK AND (NOT EStopAlarm) THEN
    EnableLatch := TRUE;
END_IF;

(* Output section *)
MachineEnable := EnableLatch AND EStopOK AND (NOT EStopAlarm);
```

### Commissioning Checklist
- Opening EStopOK disables MachineEnable.
- Reset clears alarm only after EStopOK is restored.
- StartRequest is required after reset.
