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

## Desktop workspace update · 19 December 2026

The single-window redesign puts scrollable menus and settings on the left and camera feeds, calibration images and maps on the right. **Back** returns to the previous menu. Stop and E-stop remain available across workspaces. Selecting a camera with a long name keeps the sidebar width stable, and the Camera instructions wrap to their full height. [Mini Robot PR #353](https://github.com/Krzys2002/Mini_Robot/pull/353)

The macOS build and test suite passed, including regression checks for the sidebar and wrapped instructions. The single-window navigation and tabletop tabs were checked in the native macOS app with sample calibration data. Physical camera capture and robot motion remain unverified for this change.

Review follow-up added a draggable sidebar divider, visible connection status, and keyboard isolation for embedded prompts. **Esc** cancels a unit change. A finished path can start when its scope and motion readiness are valid, even while the preview is unavailable. Drawing a path still requires a fresh calibrated preview.

The bottom bar now keeps robot selection, **Scan robots**, **Connect**, **Disconnect**, and connection status available across workspaces. Scan, select the intended robot, and connect from the bar. Hover over the connection status for telemetry. Use the **Manual drive** submenu for direction and speed controls. **Stop** and **E-stop** remain in the bottom bar. The macOS build and test suite passed, including a check that the bar stays visible when switching workspaces. [Bottom-bar commit](https://github.com/Krzys2002/Mini_Robot/commit/ca54e96)

## PR #353 review fixes · 20 December 2026

- **Surveyed references.** When closing an edited marker entry, choose whether to discard the edits or keep working. Importing survey rows over existing markers also asks for confirmation. Both prompts open inside the same window and keep the editor underneath disabled until answered.
- **Calibration shutdown.** Cancelling the session-close prompt keeps the active page and its edits open. Confirming closes the page and discards its unfinished camera capture or survey edits without a second prompt.
- **Obstacle editing.** The Camera and Obstacle map tabs both suspend obstacle editing while drawing a path or running visual control. Finish or cancel the path draft, or pause visual control, to resume editing. [Review fixes](https://github.com/Krzys2002/Mini_Robot/commit/f9a38b6)

The macOS suite passed, including checks that Esc dismisses a confirmation with focus outside the prompt and that the tabletop **Detect** and **Import** actions are reachable at 16 pt. Two opt-in audits were skipped and one test was disabled. The GitHub core and desktop checks both passed. [CI run](https://github.com/Krzys2002/Mini_Robot/actions/runs/50594536831)

## Concepts for the thesis

- **Intrinsics** describe the lens and camera matrix K. They belong to a physical camera, delivered resolution, and optical setup. Undistorting turns raw pixels into native-resolution pixels consistent with K.
- **Tabletop homography H** maps undistorted image pixels to measured X/Y on the tabletop plane at Z = 0. An elevated robot tag can have parallax error if mapped only through H.
- **Camera survey and Robot geometry** estimate camera pose from measured 3D points and use the measured tag height and mount offset to recover the robot tracking point. Mount geometry is separate from tag-to-robot identity.
- **Fit / Check / Monitor** serve different purposes. Fit points estimate a model, independently measured Check points test it, and surveyed Monitor tags track whether physical placement still agrees with it. Record the measurement method and uncertainties.
- **Draft → accept → save** are separate. A draft can be reviewed and replaced. Acceptance installs a result for the session. Saving makes it available later. A low fitting error or a green indicator alone cannot establish physical accuracy or motor safety.

Implementation reference is the local `feat/guided-calibration-ui` worktree inspected on 3 December 2026, including local UI fixes after commit `70abec4`. Relevant repository guides are in `Mini_Robot/docs/overview/`.
