# Robot review

[[Calibration instruction|Procedure]] · [[Calibration - Robot|Robot tabs]]

| Field or control | What it does and why |
| --- | --- |
| Estimate calibration | Uses accepted tabletop geometry, the applied camera survey, and the measured mounts. Runs off the GUI thread and checks references and pose consistency. |
| Review | Shows validation summary, Fit and independent Check support, and per-robot tag height, dimensions and tracking point or legacy offsets. Compare with the ruler record and the correct ID. |
| Status / input errors | Reports missing prerequisites, work in progress, rejected input or validated draft. Edit in the source stage and estimate again if measurements change. |
| Accept and next | Installs reviewed Robot geometry. Replacement can clear or invalidate dependent evidence. Advances to Surveyed references in the guided flow. |
| Save to library / Save as… | Stores validated workspace plus elevated geometry, its survey and compatible linked acquisition. Use a named file for experiment evidence. |
| Close | Leaves the stage. Discarding unapplied mount edits requires confirmation. |

A successful estimate is software validation of the measured inputs. For physical accuracy, measure the tracked point at independent positions and log actual signed errors. The last camera result also appears in [[Tabletop - Camera survey]].
