---
title: PID Control in PLC
tags:
  - application
---

# PID Control in PLC

> [!info] Source spine
- [[Presentations/06_PLC_lecture_2025_PID_1_6pp.pdf|PID 1 - Introduction]]
- [[Presentations/10_PLC_lecture_2025_PID_2.pdf|PID 2 - Tuning and response]]
- [[Presentations/11_PLC_lecture_2025_PID_3.pdf|PID 3 - Saturation and windup]]
- [[Presentations/12_PLC_lecture_2025_PID_in_PLC.pdf|PID in PLC]]
- [[Presentations/Brock_PID_control_4pp.pdf|PID control reference slides]]

## Problem Pattern
Regulate a process using a PLC PID block or custom PI/PID algorithm.

## Solution Strategy
- Scale setpoint and process value into engineering units.
- Call the controller at a stable sample time.
- Set output limits and anti-windup behavior.
- Provide manual mode and status bits for HMI.

## Required PLC Instructions
- [[PID_Compact]]
- [[LIMIT]]
- [[SCALE_X]]

## Related Theory
- [[PID Control]]
- [[Discrete Approximation]]
- [[Analog Scaling]]

## Solved Examples
- [[Example - Digital PI Controller]]

## Exam Tasks
- [[Task 10 - PI Controller With Weighting]]
- [[Task 15 - HMI Drive Control]]

## System Description
A PLC PID application scales process values, calls a controller at a stable sample time, limits the actuator command, and exposes status for operation.

## Application Tags And Reuse
- Type: #application #structured-text #system-description
- Related topics: [[PID Control]], [[Discrete Approximation]], [[Analog Scaling]]
- Used functions/instructions: [[PID_Compact]], [[LIMIT]], [[SCALE_X]]
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
flowchart LR
    SP --> PID["PI/PID algorithm"]
    PV --> PID
    PID --> Limit["Output limits"]
    Limit --> Actuator
```

### Inputs, Outputs, And Internal Data
- Inputs: `SP`, `PV`, tuning constants, limits, reset.
- Output: `U` controller command.
- Internal: integral memory.

### Assumptions
- Symbolic variable names are used; map them to real PLC addresses in the PLC tag table.
- The code is a reusable base, not a final safety design.
- Vendor-specific syntax may need small changes in TIA Portal, CODESYS, or another IEC 61131-3 tool.

### Variable Declaration
```iecst
FUNCTION_BLOCK FB_AppPIController
VAR_INPUT
    SP    : REAL;
    PV    : REAL;
    Kp    : REAL := 1.0;
    Ti_s  : REAL := 10.0;
    Ts_s  : REAL := 0.1;
    U_Min : REAL := 0.0;
    U_Max : REAL := 100.0;
    Reset : BOOL;
END_VAR
VAR_OUTPUT
    U     : REAL;
    Error : REAL;
END_VAR
VAR
    I  : REAL;
    U0 : REAL;
END_VAR
END_FUNCTION_BLOCK
```

### Structured Text Application
```iecst
(* Input section *)
Error := SP - PV;

(* Work section *)
IF Reset THEN
    I := 0.0;
ELSIF Ti_s > 0.0 THEN
    I := I + (Kp * Ts_s / Ti_s) * Error;
END_IF;

U0 := Kp * Error + I;

(* Output section *)
U := LIMIT(MN := U_Min, IN := U0, MX := U_Max);
```

### Commissioning Checklist
- Call at constant Ts_s.
- Set output limits before commissioning.
- Add anti-windup and manual mode in production.
