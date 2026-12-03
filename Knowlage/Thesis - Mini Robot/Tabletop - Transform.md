# Tabletop transform

[[Calibration instruction|Procedure]] · [[Calibration - Tabletop|Tabletop tabs]]

| Field or control | What it does and why |
| --- | --- |
| Frozen image / image details | Shows native undistorted pixels, labeled workspace axes, measured lengths, origin and additional points. Zoom, Fit image, Pan, flips and Full screen aid picking without changing coordinates. |
| Freeze reference image | Freezes another image for reference acquisition when a confirmed guided boundary is available. The retained boundary and points let you work across placements. Review any replacement warning. |
| Reference points columns | **u/v** are native pixel centers; **x/y** are surveyed world coordinates in the selected length unit. **Check only** holds a point out of estimation. **Provenance** identifies a protected boundary, manual entry or board placement and corner. Hover to inspect original detection evidence for a board point. |
| Add reference / image click | Adds a manual row, with the clicked u/v when available. Enter its physically measured x/y. Independent Check coordinates are measured separately from Fit. |
| Board groups | Each imported board detection appears in one expandable group with frame and point count. Expand for individual points; select the parent to select the entire group for removal. |
| Remove selected points (count) | Removes all selected removable points after confirmation. A child selected along with its group counts once. C1–C4 are protected. Removal changes inclusion masks while preserving recorded board evidence. |
| Calculate | Fits H and reports fit/support plus held-out residuals. Four corner pairs establish the minimum; verify with independent points before relying on accuracy. |
| Verify checks | Evaluates held-out points against the draft H without refitting it. Review RMS, maximum error and coverage. |
| Activate transform / Accept and next | Installs the reviewed geometry; the guided stage advances to Robot. A replacement can invalidate dependent calibration and tracking. |
| Measure distance… / Scale / error maps… | Opens [[Tabletop - Diagnostics]]. Both interpret the tabletop plane. |
| Save to app library / Save profile as… / Close | See [[Calibration - Tabletop]] for saving and closing. |

In pixel coordinates, u increases right and v down. In world coordinates, +X and +Y follow the measured physical edges. The chosen display orientation does not change their assignment.
