---
title: Debouncing Inputs
tags:
  - application
---

# Debouncing Inputs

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
Prevent mechanical bounce or noisy inputs from generating multiple events.

## Solution Strategy
- Filter in hardware/module settings when possible.
- Use TON to require stable TRUE before accepting a press.
- Use edge detection after debounce, not before.
- Choose debounce time short enough for usability.

## Required PLC Instructions
- [[TON]]
- [[R_TRIG]]
- [[F_TRIG]]

## Related Theory
- [[Edge Detection]]
- [[PLC Scan Cycle]]
- [[Timers]]

## Solved Examples
- [[Example - Debounced Start Button]]

## Exam Tasks
- [[Task 11 - One Bit Shift Register]]

## System Description
A debounce application filters a noisy digital input and then produces a clean one-scan pulse for commands such as start, count, or shift.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[Edge Detection]], [[PLC Scan Cycle]], [[Timers]]
- Used functions/instructions: [[TON]], [[R_TRIG]], [[F_TRIG]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
flowchart LR
    Raw --> TON["stable 30 ms"]
    TON --> Edge["R_TRIG"]
    Edge --> Pulse
```

### Inputs, Outputs, And Internal Data
- Input: `RawInput`.
- Outputs: `StableInput`, `RisingPulse`.
- Internal: TON and R_TRIG instances.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
PROGRAM App_DebouncingInputs
VAR_INPUT
    RawInput : BOOL;
END_VAR
VAR_OUTPUT
    StableInput : BOOL;
    RisingPulse : BOOL;
END_VAR
VAR
    Debounce : TON;
    Edge     : R_TRIG;
END_VAR
```

### Structured Text Application
```iecst
(* Input section *)
Debounce(IN := RawInput, PT := T#30ms);
StableInput := Debounce.Q;

(* Work section *)
Edge(CLK := StableInput);

(* Output section *)
RisingPulse := Edge.Q;
```

### Commissioning Checklist
- Raw pulses shorter than 30 ms are ignored.
- Holding RawInput TRUE gives one RisingPulse.
- StableInput follows only stable TRUE input.
