# Marker geometry

[[Calibration instruction|Procedure]] · [[Calibration - Surveyed references|Surveyed reference tabs]]

| Field or control | What it does and why |
| --- | --- |
| Registry table and counts | Shows role, tag ID, measured surface height and black edge for each marker, plus role totals. Check the registry before applying it. |
| Add marker… / Edit selected… / Remove selected | Opens one marker entry, revises the selected entry or confirms removing the selected tag. Changes stay in the editor until the registry is applied. |
| Marker role | **Fit** estimates pose; **Check** verifies it with independent data; **Monitor** tracks later placement changes. |
| Tag36h11 ID | Printed marker identity. Use unique IDs outside the robot allocation. |
| Surface height above tabletop (m) | Height of the actual tag plane including its substrate or support. The reference surface must be parallel to the tabletop. |
| Black edge length (m) | Measured side of the tag’s black border. Excludes quiet margin. |
| Standard uncertainty (m) | Positive measured survey uncertainty for this marker. Record the measurement method and correlated errors. |
| Installation revision / Survey revision | Identify the physical marker placement and its survey. Update both when placement changes and the survey revision when survey evidence changes. |
| Survey method or evidence ID | Record the instrument, measurement method, or traceable evidence ID. |
| I surveyed this marker independently | Required for Check. Declare it only when the evidence is independent of the Fit measurements. |
| TL / TR / BR / BL X and Y (m) | Absolute measured world corner pairs in decoded tag order, clockwise viewed from world +Z. Use tag orientation rather than screen order. |
| Add marker / Update marker / Cancel | Commit valid values or leave the entry, with a discard warning for unsaved edits. |
| Import survey rows… / Import rows | Paste one complete marker per line using decimal points. Successful import replaces the editor list after confirmation when entries exist. Cancel retains the existing registry. |

Import column order, with spaces as separators and quoted text fields.

```text
role id height_m black_edge_m standard_uncertainty_m independent_0_or_1 "installation_revision" "survey_revision" "method_or_evidence" TL_X TL_Y TR_X TR_Y BR_X BR_Y BL_X BL_Y
```

Role is Fit, Check, or Monitor. Every coordinate and height/size/uncertainty uses metres. See `Mini_Robot/docs/overview/reference-markers.md` for the geometry and spatial support checks.
