---
title: Analog Threshold Classification
tags:
  - application
---

# Analog Threshold Classification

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
Turn on one of three outputs based on analog voltage ranges.

## Solution Strategy
- Scale raw input to volts.
- Use non-overlapping comparisons.
- Add hysteresis if the physical signal is noisy.
- Make exactly one output TRUE at a time.

## Required PLC Instructions
- [[NORM_X]]
- [[SCALE_X]]
- [[COMPARE]]
- [[LIMIT]]

## Related Theory
- [[Analog Scaling]]
- [[Digital Inputs and Outputs]]

## Solved Examples
- [[Example - Three Range Analog Output]]

## Exam Tasks
- [[Task 13 - Analog Threshold Outputs]]
- [[Task 14 - Variable Output Pulse Mode]]

## System Description
An analog voltage is scaled to engineering units and classified into mutually exclusive output ranges.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[Analog Scaling]], [[Digital Inputs and Outputs]]
- Used functions/instructions: [[NORM_X]], [[SCALE_X]], [[COMPARE]], [[LIMIT]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
flowchart LR
    RawAI --> Norm["NORM_X"]
    Norm --> Scale["SCALE_X"]
    Scale --> Ranges
    Ranges --> OutA
    Ranges --> OutB
    Ranges --> OutC
```

### Inputs, Outputs, And Internal Data
- Input: `RawAI`.
- Outputs: `Voltage`, `OutA`, `OutB`, `OutC`.
- Internal: normalized value.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
PROGRAM App_AnalogThresholdClassification
VAR_INPUT
    RawAI : INT;
END_VAR
VAR_OUTPUT
    Voltage : REAL;
    OutA    : BOOL;
    OutB    : BOOL;
    OutC    : BOOL;
END_VAR
VAR
    Norm : REAL;
END_VAR
```

### Structured Text Application
```iecst
(* Input section *)
Norm := NORM_X(MIN := 0, VALUE := RawAI, MAX := 27648);
Norm := LIMIT(MN := 0.0, IN := Norm, MX := 1.0);
Voltage := SCALE_X(MIN := 0.0, VALUE := Norm, MAX := 10.0);

(* Work section *)
OutA := Voltage < 2.0;
OutB := (Voltage >= 2.0) AND (Voltage <= 8.0);
OutC := Voltage > 8.0;

(* Output section *)
(* Outputs are directly assigned above. *)
```

### Commissioning Checklist
- Check low, middle, and high ranges.
- Confirm no overlapping outputs.
- Add hysteresis for noisy signals.
