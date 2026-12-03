# Camera survey

[[Calibration instruction|Procedure]] · [[Calibration - Tabletop|Tabletop tabs]] · Next [[Calibration - Robot]]

Use a calculated tabletop transform before editing. The applied survey is used when Robot estimates elevated geometry.

| Field or control | What it does and why |
| --- | --- |
| Import tabletop points… | Offers measured candidates from the matching acquisition. It keeps recorded heights, asks about independent Check anchors and skips duplicates. Use manual points for remaining coverage. |
| Point type | **Fit** estimates camera pose; **Check** is independently surveyed and held out. Collect at least four of each, spread across both axes. |
| U / V (px) | Native undistorted pixel coordinates from the matching image. Scaling or mirroring the display does not change them. |
| X / Y (m) | Measured signed coordinates in the accepted workspace frame. |
| Z (m), optional | Measured corner surface height for this point. Blank uses the reference surface height. |
| Add point / Update point / Clear entry | Commit a complete point, update the selected one, or clear unsubmitted entry values after a warning when needed. |
| Survey list / counts / Edit selected / Remove selected | Inspect Fit/Check and all coordinates, load one point for editing, or remove multiple selected points after confirming the count. |
| Reference surface height above table (m) | Height used for rows without explicit Z. Include layers or stand-off as measured. A verified bare table is 0 m. |
| Board thickness / Backing thickness (m) | Measured component thicknesses that document the surface. Enter zero for absent layers on a verified bare table. |
| Survey method or evidence ID | Record how the surface and independent Check coordinates were measured. |
| Maximum reprojection error (px) | Rejects an estimate that exceeds the image residual limit. Blank uses 2 px. |
| Maximum Check error per axis (m) | Rejects an estimate that exceeds the held-out axis limit. Blank uses 0.005 m. These limits are operator criteria, not measured accuracy. |
| I verified the surface and independent Check points | Confirms measured reference height and independent Check measurements. Editing resets the confirmation. |
| Apply camera survey | Validates and stages the survey for Robot. Replacing an applied survey prompts and can clear dependent drafts. |
| Status / import message / validated result | Shows prerequisites, import outcome and errors. After Robot estimation it displays the last validated survey, counts, limits and camera position in workspace metres. Loading a saved Robot profile restores the points and result. |

The debug preview lets you inspect the layout. Use live Tabletop to edit and apply data.
