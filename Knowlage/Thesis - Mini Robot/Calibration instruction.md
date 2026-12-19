---
tags: [thesis, calibration, procedure]
---
# Calibration instruction

[[Mini Robot Thesis - Calibration Knowledge|Knowledge index]] · [[2026-12-04 - One-robot bench test|Tomorrow’s test and settings]]

## Before starting

1. Fix the camera and table. Record the camera identity, delivered resolution, focus and zoom settings, lighting, workspace ID, and measuring tools. Changes to the optics or camera position can invalidate downstream geometry.
2. Use a rigid, flat chessboard with **9 × 6 inner corners**, nominally **25 mm** square spacing. Measure the spacing in both directions. Camera intrinsics use the configured target spacing, so use a board that matches that target.
3. In the left menu, choose the camera and select **Start camera**, then **Calibration**. Stage settings scroll on the left, while frames and overlays appear on the right. Use **Back** at the top left to return to the stage chooser. **Preview calibration screens** uses temporary sample data. Open **Calibration** for measurements. [Single-window UI redesign](https://github.com/Krzys2002/Mini_Robot/pull/353)

Drag the divider to adjust the left sidebar. For **Change length unit**, **Yes** converts the numbers, **No** interprets the original numbers in the new unit, and **Cancel** or **Esc** keeps the original units and values.

## Run the five stages

1. **Camera.** Load a compatible intrinsic profile or start capture. Collect accepted views while varying board position, size, in-plane angle and physical tilt. Calculate intrinsics, inspect overall and per-view RMS, then **Accept and next**. Save the accepted profile as appropriate. [[Calibration - Camera]]
2. **Workspace.** Enter the workspace ID and measured X/Y edge lengths. Choose a corner origin or enter measured offsets from C1. Freeze a frame, then select **C1 base → C2 +X → C3 opposite → C4 +Y**. Review the boundary and accept. A compatible saved workspace profile may be loaded here. [[Calibration - Workspace]]
3. **Tabletop.** Review the frozen image, enter extra measured Fit and independent Check points, or acquire a board placement in **Chessboard capture**. Select **Calculate**, compare the fit and Check errors with the experiment requirement, and use **Verify checks** when available. For elevated robot localization, open **Camera survey**, import eligible detections or enter points manually, verify the measurements, and apply the survey. **Accept and next** installs the tabletop transform. [[Calibration - Tabletop]] · [[Tabletop - Transform]] · [[Tabletop - Chessboard capture]] · [[Tabletop - Camera survey]] · [[Tabletop - Diagnostics]]
4. **Robot.** Select the application Robot ID and enter dimensions, tracking-point offsets, tag position, tag height and angle, plus mount revision and measurement method. Confirm the measurements, estimate, and review. **Accept and next** installs the validated Robot calibration. Save the workspace profile to retain it and its camera survey. [[Calibration - Robot]] · [[Robot calibration - Geometry]] · [[Robot calibration - Review]]
5. **Surveyed references.** If surveyed fixed tags are available, enter them and the monitoring policy, apply the registry, acquire a matching frame, then fit and review before **Accept and finish**. A run without surveyed tag infrastructure can stop after Robot and record this stage as skipped. [[Calibration - Surveyed references]] · [[Surveyed references - Marker geometry]] · [[Surveyed references - Monitoring policy]] · [[Surveyed references - Review]]

## Check the result

- Use **Top view** for rectified live tabletop pixels and **World model** for metric poses and headings. Confirm axes with an independent known point and keep the camera fixed.
- Reopen Tabletop Camera survey after Robot estimation to see the last validated camera position and its source points. Reload a saved profile to check that the points, result, workspace identity and bound acquisition are restored.
- Keep a named workspace profile and its linked `.acquisition` file together, with the original sidecar name. A survey applied in Tabletop alone stays in the session until included in a validated, saved Robot profile.
- Record held-out errors, planar versus elevated localization mode, and any missing, stale or rejected evidence. Use the [[2026-12-04 - One-robot bench test]] for hardware pass/fail criteria.

Repository procedure sources are `calibration-profiles.md`, `tabletop-homography.md`, `workspace-chessboard.md`, `elevated-localization.md`, and `reference-markers.md` under `Mini_Robot/docs/overview/`.
