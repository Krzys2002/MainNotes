# Tabletop diagnostics

[[Calibration instruction|Procedure]] · [[Calibration - Tabletop|Tabletop tabs]]

## Measure distance…

| Field or control | What it does and why |
| --- | --- |
| View mode | **Frozen undistorted camera** for pixel picking or **World Model View (+Y up)** for metric picking against the active tabletop. |
| Pick / replace A or B | Chooses which endpoint to set with the next click. |
| Freeze measurement frame | Freezes a matching frame for this measurement without collecting new calibration references. |
| Endpoint X/Y in mm / Apply coordinates | Sets a nominal endpoint directly in workspace coordinates. The native readout records how a picked endpoint is represented. |
| Selection disk bound known | Declares measured maximum selection error, rather than a guessed click precision. |
| Native undistorted pixels / World millimetres, radius and justification | Select units for the maximum disk and document its basis. Zero needs exact-endpoint evidence. Missing evidence leaves the uncertainty unavailable. |
| Clear / Clear both | Clears the chosen endpoint or both endpoints from the measurement. |
| Distance, uncertainty, status, Export result… / Close | Read the nominal tabletop distance and any justified interval, export the result as JSON or close. |

## Scale / error maps…

| Field or control | What it does and why |
| --- | --- |
| Map mode | Switches local X/Y scale in px/cm, interpolated surveyed error in mm or percent of diagonal, and conditional pointwise 95% prediction radius. Scale and interpolated error serve different purposes from uncertainty. |
| Survey reference table and map | Select and inspect Check evidence and its support region. Grey cells indicate missing support or extrapolation. |
| Confirm independent survey | Attests that selected stored Check coordinates were independently measured. |
| Confirm conditional Gaussian affine residual-model assumptions | Enables a model-based diagnostic only when those assumptions are justified. |
| Additional per-axis standard uncertainty (mm) / Survey method | Records a positive uncertainty floor and the method, uncertainty budget and model rationale. |
| Apply survey evidence / recompute | Recomputes using the selected evidence. Conditional predictions need at least six well-spread independently surveyed Checks and a positive floor. |
| Export samples and evidence… / Close | Keeps samples and evidence for offline analysis or closes the dialog. |

Both tools describe tabletop Z = 0. Neither validates elevated robot axle/body error.
