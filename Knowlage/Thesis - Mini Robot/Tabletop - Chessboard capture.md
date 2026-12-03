# Chessboard capture

[[Calibration instruction|Procedure]] · [[Calibration - Tabletop|Tabletop tabs]]

| Field or control | What it does and why |
| --- | --- |
| Freeze board frame | Freezes the next undistorted frame while retaining imported points. Replacing the current detection or review requires confirmation. |
| Detect board | Finds the full set of 54 inner corners on that exact frozen frame. It does not infer a translated placement. |
| Anchor corner index | Labels the measured physical corner, from 0 to 53. Blank uses 0. Click a numbered point in the zoom to select it. |
| Measured corner spacing | Enter the measured distance between adjacent corners in the selected units. Spacing sets the metric grid scale. |
| Anchor X / Y or measured offset | Enter the measured world position, or measured deltas from an existing reference when offset mode is enabled. |
| Measured offset from reference / Use selected reference | To use offsets, select an individual point in **Tabletop transform**, return here, and capture that reference. The original reference value is recorded with the placement. |
| +columns angle from +X | Enter the measured orientation in degrees. Blank uses 0. It locates the increasing board-column direction in the world frame. |
| Board row direction | Choose whether +rows lies +90° or −90° from +columns. This must come from the physical placement. |
| Reverse detector columns / rows | Correct the detector’s ordering to match physical labels and the measured axes. Re-review after changes. |
| Measurement / setup note | Record how the anchor, axes or offsets were measured. |
| Corner height above tabletop | Height of the detected corner surface, in the selected units. Blank means unknown. A measured height and its method enable eligible later Camera survey imports. |
| Board thickness / Backing thickness | Optional measured layer thicknesses. Blank means unknown. These describe the setup and do not compensate H. |
| Elevation measurement method | Record the method or evidence for measured surface height. |
| Review geometry | Generates world coordinates and checks existing-point conflicts, bounds, and ordering. The review describes rejected points. |
| Board zoom and navigation | Zoom, fit and pan the crop and pick the anchor. Red arrow shows +columns, yellow +rows, and the anchor is marked. Display zoom keeps native pixel coordinates. |
| Candidate table | Inspect **Index**, **u/v**, **x/y**, **Include**, and **Review status**. Exclude problematic points before importing. |
| I verified the anchor, axes, ordering and included corners | Confirms measured correspondence and the reviewed mask. Updating the review resets the confirmation. |
| Check-only placement | Marks included points as held out. Use an independently measured placement for a valid Check. Unchecked imports Fit points. |
| Import reviewed placement | Adds the included points as one detection group in the transform reference list. Review any confirmation about replacing draft calibration or verification. |

Keep camera and table fixed between placements. Move only the board. See `Mini_Robot/docs/overview/workspace-chessboard.md` for evidence limits and exact-frame provenance.
