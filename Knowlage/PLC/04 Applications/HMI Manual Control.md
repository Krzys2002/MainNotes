---
title: HMI Manual Control
tags:
  - application
---

# HMI Manual Control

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
Allow HMI control of a drive and display drive status.

## Solution Strategy
- Create Auto/Manual mode.
- Use command arbitration so local stop and faults dominate.
- Display command, running feedback, fault, interlock, and mode.
- Require a fresh start command after mode changes or faults.

## Required PLC Instructions
- [[SET]]
- [[RESET]]
- [[COMPARE]]

## Related Theory
- [[HMI and Manual Control]]
- [[PLC Memory]]
- [[Emergency Stop]]

## Solved Examples
- [[Example - HMI Drive Command Arbitration]]

## Exam Tasks
- [[Task 15 - HMI Drive Control]]

## System Description
An HMI manual control application selects between local and HMI commands while keeping shared stop/fault interlocks dominant.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[HMI and Manual Control]], [[PLC Memory]], [[Emergency Stop]]
- Used functions/instructions: [[SET]], [[RESET]], [[COMPARE]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
flowchart TD
    Local --> Select["Mode select"]
    HMI --> Select
    Select --> Latch
    Interlocks --> Latch
    Latch --> DriveCmd
    DriveFeedback --> HMIStatus
```

### Inputs, Outputs, And Internal Data
- Inputs: local buttons, HMI buttons, mode, stop/fault status, feedback.
- Outputs: drive command and HMI status bits.
- Internal: run request latch.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
PROGRAM App_HMIManualControl
VAR_INPUT
    HMIMode       : BOOL;
    LocalStart    : BOOL;
    LocalStop     : BOOL;
    HMIStart      : BOOL;
    HMIStop       : BOOL;
    StopOK        : BOOL;
    FaultOK       : BOOL;
    DriveFeedback : BOOL;
END_VAR
VAR_OUTPUT
    DriveCmd        : BOOL;
    HMI_Commanded   : BOOL;
    HMI_Running     : BOOL;
    HMI_FaultActive : BOOL;
END_VAR
VAR
    StartCmd   : BOOL;
    StopCmd    : BOOL;
    RunRequest : BOOL;
END_VAR
```

### Structured Text Application
```iecst
(* Input section *)
IF HMIMode THEN
    StartCmd := HMIStart;
    StopCmd := HMIStop;
ELSE
    StartCmd := LocalStart;
    StopCmd := LocalStop;
END_IF;

(* Work section *)
IF StopCmd OR (NOT StopOK) OR (NOT FaultOK) THEN
    RunRequest := FALSE;
ELSIF StartCmd THEN
    RunRequest := TRUE;
END_IF;

(* Output section *)
DriveCmd := RunRequest AND StopOK AND FaultOK;
HMI_Commanded := DriveCmd;
HMI_Running := DriveFeedback;
HMI_FaultActive := NOT FaultOK;
```

### Commissioning Checklist
- Verify local mode ignores HMI start.
- Verify HMI mode ignores local start except shared stop/fault.
- Confirm HMI displays feedback separately from command.
