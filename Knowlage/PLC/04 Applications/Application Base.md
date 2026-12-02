---
title: Application Base
tags:
  - application
---

# Application Base

## System Description
Describe the machine or process in physical terms: devices, sensors, actuators, operator actions, and safe state.

## Application Tags And Reuse
- Type: #application #structured-text
- Related topics:
- Used functions/instructions:
- Main language: [[Structured Text (ST)]]

## ST Application Base

### Mermaid System Diagram
```mermaid
flowchart LR
    Inputs --> Logic["PLC logic"]
    Logic --> Outputs
```

### Inputs, Outputs, And Internal Data
- Inputs:
- Outputs:
- Internal memory:

### Variable Declaration
```iecst
PROGRAM App_Name
VAR_INPUT
END_VAR
VAR_OUTPUT
END_VAR
VAR
END_VAR
```

### Structured Text Application
```iecst
(* Input section *)

(* Work section *)

(* Output section *)
```

### Commissioning Checklist
- Check input polarity.
- Check output safe state.
- Check all timing assumptions.
