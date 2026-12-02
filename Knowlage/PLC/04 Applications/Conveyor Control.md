---
title: Conveyor Control
tags:
  - application
---

# Conveyor Control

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
Move items between stations with sensors, motor outputs, and jam detection.

## Solution Strategy
- Start downstream conveyors first and stop upstream first.
- Use photoeye sensors and timers for jam detection.
- Count parts with CTU if needed.
- Use state machine for multi-station systems.

## Required PLC Instructions
- [[TON]]
- [[CTU]]
- [[R_TRIG]]
- [[SET]]
- [[RESET]]

## Related Theory
- [[Sequential Programming]]
- [[Digital Inputs and Outputs]]
- [[Counters]]

## Solved Examples
- [[Example - Conveyor Jam Timer]]

## Exam Tasks
- No direct task yet.

## System Description
A conveyor application starts and stops a conveyor, monitors a photoeye, and raises a jam alarm if the sensor remains blocked too long while running.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[Sequential Programming]], [[Digital Inputs and Outputs]], [[Counters]]
- Used functions/instructions: [[TON]], [[CTU]], [[R_TRIG]], [[SET]], [[RESET]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
flowchart LR
    StartStop["Run command"] --> ConveyorCmd
    ConveyorCmd --> JamLogic
    PhotoeyeBlocked --> JamLogic
    JamLogic --> JamTimer
    JamTimer --> JamAlarm
```

### Inputs, Outputs, And Internal Data
- Inputs: start, stop, stop chain, photoeye, acknowledgement.
- Outputs: conveyor command and jam alarm.
- Internal: run latch and jam timer.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
PROGRAM App_ConveyorControl
VAR_INPUT
    Start           : BOOL;
    StopOK          : BOOL;
    PhotoeyeBlocked : BOOL;
    Ack             : BOOL;
END_VAR
VAR_OUTPUT
    ConveyorCmd : BOOL;
    JamAlarm    : BOOL;
END_VAR
VAR
    RunLatch : BOOL;
    JamTimer : TON;
END_VAR
```

### Structured Text Application
```iecst
(* Input section *)
RunLatch := StopOK AND (Start OR RunLatch);

(* Work section *)
JamTimer(IN := RunLatch AND PhotoeyeBlocked, PT := T#5s);
IF JamTimer.Q THEN
    JamAlarm := TRUE;
ELSIF Ack AND (NOT PhotoeyeBlocked) THEN
    JamAlarm := FALSE;
END_IF;

(* Output section *)
ConveyorCmd := RunLatch AND (NOT JamAlarm);
```

### Commissioning Checklist
- Conveyor starts with Start and StopOK.
- Blocked photoeye for 5 s latches JamAlarm.
- JamAlarm stops conveyor command until acknowledged after clear.
