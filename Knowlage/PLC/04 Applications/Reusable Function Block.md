---
title: Reusable Function Block
tags:
  - application
---

# Reusable Function Block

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
Create reusable logic with state, inputs, outputs, and clear reset behavior.

## Solution Strategy
- Choose FUNCTION when no memory is required.
- Choose FUNCTION_BLOCK when internal state or instances are required.
- Declare typed VAR_INPUT and VAR_OUTPUT.
- Document edge cases such as n=0 or reset.

## Required PLC Instructions
- [[MOVE]]
- [[LIMIT]]

## Related Theory
- [[Function Blocks]]
- [[IEC 61131-3]]

## Solved Examples
- [[Example - Arithmetic Sequence Function]]

## Exam Tasks
- [[Task 8 - Arithmetic Sequence Block]]

## System Description
A reusable function block or function encapsulates one calculation or machine behavior with a clear interface. Use a FUNCTION for stateless calculations and FUNCTION_BLOCK for stateful behavior.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[Function Blocks]], [[IEC 61131-3]], [[Structured Text (ST)]]
- Used functions/instructions: [[MOVE]], [[LIMIT]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
flowchart LR
    Inputs --> Interface["Typed interface"]
    Interface --> Logic["Reusable logic"]
    Logic --> Outputs
```

### Inputs, Outputs, And Internal Data
- Inputs: typed `VAR_INPUT` values.
- Outputs: typed `VAR_OUTPUT` values.
- Internal state only when a FUNCTION_BLOCK is needed.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
FUNCTION_BLOCK FB_AppReusableBlock
VAR_INPUT
    Enable : BOOL;
    InValue : REAL;
    Reset  : BOOL;
END_VAR
VAR_OUTPUT
    OutValue : REAL;
    Valid    : BOOL;
END_VAR
VAR
    MemoryValue : REAL;
END_VAR
END_FUNCTION_BLOCK
```

### Structured Text Application
```iecst
(* Input section *)
IF Reset THEN
    MemoryValue := 0.0;
END_IF;

(* Work section *)
IF Enable THEN
    MemoryValue := LIMIT(MN := 0.0, IN := InValue, MX := 100.0);
    Valid := TRUE;
ELSE
    Valid := FALSE;
END_IF;

(* Output section *)
OutValue := MemoryValue;
```

### Commissioning Checklist
- Confirm reset clears memory.
- Confirm disabled block does not claim valid output.
- Reuse one instance per controlled object.
