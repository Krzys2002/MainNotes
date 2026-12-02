---
title: Traffic Lights
tags:
  - application
---

# Traffic Lights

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
Cycle outputs through timed states.

## Solution Strategy
- Represent each phase as a state.
- Use timers for minimum phase times.
- Use fault/default state to avoid illegal lamp combinations.

## Required PLC Instructions
- [[TON]]
- [[SET]]
- [[RESET]]

## Related Theory
- [[Sequential Programming]]
- [[Timers]]

## Solved Examples
- [[Example - Traffic Light State Machine]]

## Exam Tasks
- No direct task yet.

## System Description
A traffic light application cycles through timed phases. A state variable owns which lamp is active.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[Sequential Programming]], [[Timers]]
- Used functions/instructions: [[TON]], [[SET]], [[RESET]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
stateDiagram-v2
    [*] --> Green
    Green --> Yellow: timer done
    Yellow --> Red: timer done
    Red --> Green: timer done
```

### Inputs, Outputs, And Internal Data
- Inputs: `Enable`, `Reset`.
- Outputs: `Green`, `Yellow`, `Red`.
- Internal: phase and timer.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
PROGRAM App_TrafficLights
VAR_INPUT
    Enable : BOOL;
    Reset  : BOOL;
END_VAR
VAR_OUTPUT
    Green  : BOOL;
    Yellow : BOOL;
    Red    : BOOL;
END_VAR
VAR
    Phase      : INT := 0;
    PhaseTimer : TON;
    PhasePT    : TIME;
END_VAR
```

### Structured Text Application
```iecst
(* Input section *)
IF Reset OR (NOT Enable) THEN
    Phase := 0;
END_IF;

(* Work section *)
CASE Phase OF
0: PhasePT := T#10s;
1: PhasePT := T#2s;
2: PhasePT := T#10s;
END_CASE;

PhaseTimer(IN := Enable AND (NOT PhaseTimer.Q), PT := PhasePT);
IF Enable AND PhaseTimer.Q THEN
    Phase := Phase + 1;
    IF Phase > 2 THEN
        Phase := 0;
    END_IF;
END_IF;

(* Output section *)
Green := Enable AND (Phase = 0);
Yellow := Enable AND (Phase = 1);
Red := Enable AND (Phase = 2);
```

### Commissioning Checklist
- Only one lamp is TRUE.
- Reset returns to green phase.
- Phase times can be adjusted in one CASE block.
