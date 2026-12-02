---
title: Temperature Measurement
tags:
  - application
---

# Temperature Measurement

> [!info] Source spine
- [[Presentations/06_PLC_lecture_2025_PID_1_6pp.pdf|PID 1 - Introduction]]
- [[Presentations/10_PLC_lecture_2025_PID_2.pdf|PID 2 - Tuning and response]]
- [[Presentations/11_PLC_lecture_2025_PID_3.pdf|PID 3 - Saturation and windup]]
- [[Presentations/12_PLC_lecture_2025_PID_in_PLC.pdf|PID in PLC]]
- [[Presentations/Brock_PID_control_4pp.pdf|PID control reference slides]]

## Problem Pattern
Measure temperature and optionally regulate it with PID.

## Solution Strategy
- Know sensor type: RTD, thermocouple, thermistor, or digital sensor.
- Use suitable module and cold-junction/linearization where required.
- Scale to degrees before comparison or PID.
- Filter noisy signals carefully.

## Required PLC Instructions
- [[SCALE_X]]
- [[COMPARE]]
- [[PID_Compact]]

## Related Theory
- [[Analog Scaling]]
- [[PID Control]]

## Solved Examples
- [[Example - Temperature Alarm Threshold]]

## Exam Tasks
- [[Task 10 - PI Controller With Weighting]]

## System Description
A temperature measurement application scales a raw analog channel to degrees Celsius and generates alarm/cooling outputs.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[Analog Scaling]], [[PID Control]]
- Used functions/instructions: [[SCALE_X]], [[COMPARE]], [[PID_Compact]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
flowchart LR
    RawTemp --> Norm["NORM_X"]
    Norm --> Scale["SCALE_X"]
    Scale --> Logic["Alarm and fan logic"]
    Logic --> FanCmd
    Logic --> HighAlarm
```

### Inputs, Outputs, And Internal Data
- Input: `RawTemp`.
- Outputs: `TempC`, `FanCmd`, `HighAlarm`.
- Internal: normalized value.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
PROGRAM App_TemperatureMeasurement
VAR_INPUT
    RawTemp : INT;
END_VAR
VAR_OUTPUT
    TempC     : REAL;
    FanCmd    : BOOL;
    HighAlarm : BOOL;
END_VAR
VAR
    Norm : REAL;
END_VAR
```

### Structured Text Application
```iecst
(* Input section *)
Norm := NORM_X(MIN := 0, VALUE := RawTemp, MAX := 27648);
Norm := LIMIT(MN := 0.0, IN := Norm, MX := 1.0);
TempC := SCALE_X(MIN := 0.0, VALUE := Norm, MAX := 150.0);

(* Work section *)
IF TempC > 60.0 THEN
    FanCmd := TRUE;
ELSIF TempC < 50.0 THEN
    FanCmd := FALSE;
END_IF;

(* Output section *)
HighAlarm := TempC > 90.0;
```

### Commissioning Checklist
- Confirm scaling against a known input.
- Fan starts above 60 C and stops below 50 C.
- HighAlarm turns on above 90 C.
