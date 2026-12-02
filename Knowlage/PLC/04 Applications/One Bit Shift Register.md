---
title: One Bit Shift Register
tags:
  - application
---

# One Bit Shift Register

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
Turn on exactly one bit in QB0 and shift it left on each rising edge, wrapping from the leftmost bit to the rightmost bit.

## Solution Strategy
- Initialize the byte to 2#00000001.
- Use R_TRIG on the input.
- If the current value is 2#10000000, wrap to 2#00000001.
- Otherwise shift left by one.

## Required PLC Instructions
- [[R_TRIG]]
- [[SHL]]
- [[MOVE]]

## Related Theory
- [[Edge Detection]]
- [[PLC Memory]]

## Solved Examples
- [[Example - Running Light Byte]]

## Exam Tasks
- [[Task 11 - One Bit Shift Register]]

## System Description
A byte output works as a running light. Exactly one bit is active and a rising edge shifts it left, wrapping from the leftmost to the rightmost bit.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[Edge Detection]], [[PLC Memory]], [[Shift Register]]
- Used functions/instructions: [[R_TRIG]], [[SHL]], [[MOVE]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
flowchart LR
    In1 --> Edge["R_TRIG"]
    Edge --> Shift["SHL or wrap"]
    Shift --> QB0
```

### Inputs, Outputs, And Internal Data
- Inputs: `In1`, `Reset`.
- Output: `QB0` byte.
- Internal: edge detector.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
PROGRAM App_OneBitShiftRegister
VAR_INPUT
    In1   : BOOL;
    Reset : BOOL;
END_VAR
VAR_OUTPUT
    QB0 : BYTE := 2#00000001;
END_VAR
VAR
    Edge : R_TRIG;
END_VAR
```

### Structured Text Application
```iecst
(* Input section *)
Edge(CLK := In1);

(* Work section *)
IF Reset OR (QB0 = 0) THEN
    QB0 := 2#00000001;
ELSIF Edge.Q THEN
    IF QB0 = 2#10000000 THEN
        QB0 := 2#00000001;
    ELSE
        QB0 := SHL(IN := QB0, N := 1);
    END_IF;
END_IF;

(* Output section *)
(* QB0 is mapped to the physical output byte. *)
```

### Commissioning Checklist
- Only one bit is TRUE.
- One edge equals one shift.
- Leftmost bit wraps to rightmost bit.
