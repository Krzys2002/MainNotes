---
title: Motor Run Time Limit
tags:
  - application
---

# Motor Run Time Limit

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
Allow the motor to run for at most 5 minutes after Start.

## Solution Strategy
- Latch the run request on Start.
- Run a TON while Motor is TRUE.
- Reset the latch when Stop is pressed or the timer Q becomes TRUE.
- Document whether pressing Start after timeout is allowed immediately.

## Required PLC Instructions
- [[TON]]
- [[RESET]]

## Related Theory
- [[Timers]]
- [[Start-Stop Latch]]
- [[PLC Scan Cycle]]

## Solved Examples
- [[Example - Five Minute Motor Limit]]

## Exam Tasks
- [[Task 3 - Motor Run Time Limit]]

## System Description
A motor can run only for a maximum allowed time. The operator can stop it earlier; timeout also resets the run request.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[Timers]], [[Start-Stop Latch]], [[PLC Scan Cycle]]
- Used functions/instructions: [[TON]], [[RESET]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
flowchart TD
    Start --> Latch
    Latch --> Timer["TON max runtime"]
    Stop --> Reset
    Timer --> Reset
    Reset --> Latch
    Latch --> MotorCmd
```

### Inputs, Outputs, And Internal Data
- Inputs: `Start`, `StopOK`, `InterlockOK`.
- Outputs: `MotorCmd`, `TimedOut`, `Remaining_s`.
- Internal: run latch and TON instance.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
PROGRAM App_MotorRunTimeLimit
VAR_INPUT
    Start       : BOOL;
    StopOK      : BOOL;
    InterlockOK : BOOL;
END_VAR
VAR_OUTPUT
    MotorCmd    : BOOL;
    TimedOut    : BOOL;
    Remaining_s : REAL;
END_VAR
VAR
    RunLatch : BOOL;
    T_Run    : TON;
END_VAR
```

### Structured Text Application
```iecst
(* Input section *)
(* InterlockOK may include overload, guard, and permissive conditions. *)

(* Work section *)
T_Run(IN := RunLatch, PT := T#5m);
TimedOut := T_Run.Q;

IF (NOT StopOK) OR (NOT InterlockOK) OR TimedOut THEN
    RunLatch := FALSE;
ELSIF Start AND StopOK AND InterlockOK THEN
    RunLatch := TRUE;
END_IF;

Remaining_s := 300.0 - TIME_TO_REAL(T_Run.ET) / 1000.0;
IF Remaining_s < 0.0 THEN
    Remaining_s := 0.0;
END_IF;

(* Output section *)
MotorCmd := RunLatch AND StopOK AND InterlockOK;
```

### Commissioning Checklist
- Verify manual stop before timeout.
- Verify automatic stop at 5 minutes.
- Verify restart requires a fresh Start after timeout.
