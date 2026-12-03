---
tags: [thesis, mini-robot, calibration]
---
# Mini Robot thesis — calibration knowledge

Start with [[Calibration instruction|the step-by-step calibration instruction]] or [[2026-12-04 - One-robot bench test|the one-robot test plan for Friday, 4 December 2026]].

| Stage | Screen notes |
| --- | --- |
| Camera | [[Calibration - Camera]] |
| Workspace | [[Calibration - Workspace]] |
| Tabletop | [[Calibration - Tabletop]] · [[Tabletop - Transform]] · [[Tabletop - Chessboard capture]] · [[Tabletop - Camera survey]] · [[Tabletop - Diagnostics]] |
| Robot | [[Calibration - Robot]] · [[Robot calibration - Geometry]] · [[Robot calibration - Review]] |
| Surveyed references | [[Calibration - Surveyed references]] · [[Surveyed references - Marker geometry]] · [[Surveyed references - Monitoring policy]] · [[Surveyed references - Review]] |

## Concepts for the thesis

- **Intrinsics** describe the lens and camera matrix K. They belong to a physical camera, delivered resolution, and optical setup. Undistorting turns raw pixels into native-resolution pixels consistent with K.
- **Tabletop homography H** maps undistorted image pixels to measured X/Y on the tabletop plane at Z = 0. An elevated robot tag can have parallax error if mapped only through H.
- **Camera survey and Robot geometry** estimate camera pose from measured 3D points and use the measured tag height and mount offset to recover the robot tracking point. Mount geometry is separate from tag-to-robot identity.
- **Fit / Check / Monitor** serve different purposes. Fit points estimate a model, independently measured Check points test it, and surveyed Monitor tags track whether physical placement still agrees with it. Record the measurement method and uncertainties.
- **Draft → accept → save** are separate. A draft can be reviewed and replaced. Acceptance installs a result for the session. Saving makes it available later. A low fitting error or a green indicator alone cannot establish physical accuracy or motor safety.

Implementation reference is the local `feat/guided-calibration-ui` worktree inspected on 3 December 2026, including local UI fixes after commit `70abec4`. Relevant repository guides are in `Mini_Robot/docs/overview/`.
