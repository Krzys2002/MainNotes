---
title: Pump Control
tags:
  - application
---

# Pump Control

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
Start and stop a pump from level/pressure demand while protecting the equipment.

## Solution Strategy
- Use start/stop thresholds with hysteresis.
- Add minimum run/off timers.
- Interlock with overload, dry-run, and manual mode.
- Expose state and alarms to HMI.

## Required PLC Instructions
- [[TON]]
- [[TOF]]
- [[SET]]
- [[RESET]]
- [[COMPARE]]

## Related Theory
- [[Analog Scaling]]
- [[Timers]]
- [[HMI and Manual Control]]

## Solved Examples
- [[Example - Pump With Hysteresis]]

## Exam Tasks
- No direct task yet.

## System Description
A pump starts below a low threshold and stops above a high threshold. The gap between thresholds is hysteresis, preventing chatter.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[Analog Scaling]], [[Timers]], [[HMI and Manual Control]]
- Used functions/instructions: [[TON]], [[TOF]], [[SET]], [[RESET]], [[COMPARE]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
flowchart TD
    Level --> Low["Level < low"]
    Level --> High["Level > high"]
    Low --> SetPump
    High --> ResetPump
    SetPump --> PumpCmd
    ResetPump --> PumpCmd
```

### Inputs, Outputs, And Internal Data
- Inputs: `LevelPercent`, `AutoMode`, `FaultOK`.
- Output: `PumpCmd`.
- Internal: pump latch.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
PROGRAM App_PumpControl
VAR_INPUT
    LevelPercent : REAL;
    AutoMode     : BOOL;
    FaultOK      : BOOL;
END_VAR
VAR_OUTPUT
    PumpCmd : BOOL;
END_VAR
VAR
    PumpLatch : BOOL;
END_VAR
```

### Structured Text Application
```iecst
(* Input section *)
(* LevelPercent is scaled 0.0 to 100.0. *)

(* Work section *)
IF (NOT AutoMode) OR (NOT FaultOK) THEN
    PumpLatch := FALSE;
ELSIF LevelPercent < 30.0 THEN
    PumpLatch := TRUE;
ELSIF LevelPercent > 80.0 THEN
    PumpLatch := FALSE;
END_IF;

(* Output section *)
PumpCmd := PumpLatch AND AutoMode AND FaultOK;
```

### Commissioning Checklist
- Pump starts below 30 percent.
- Pump stops above 80 percent.
- Pump holds state between thresholds.
