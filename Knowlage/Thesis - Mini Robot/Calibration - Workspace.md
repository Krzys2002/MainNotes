# Workspace

[[Calibration instruction|Procedure]] · Previous [[Calibration - Camera]] · Next [[Calibration - Tabletop]]

| Field or control | What it does and why |
| --- | --- |
| Workspace identity | Names this measured table and selects its library profile. Use a distinct stable ID for the bench setup. |
| Length unit (whole window) | Chooses m or cm for workspace lengths. In the conversion dialog choose **Yes** to preserve physical lengths, **No** to reinterpret numbers, or **Cancel**. Reinterpreting geometry can clear draft calibration. |
| Edge length along +X / +Y | Measured physical lengths from C1 along its two adjacent sides. The lengths establish metric scale. |
| Origin offsets from C1 along +X / +Y | Measured displacement of world (0,0) from C1. Both blank means C1. An interior origin permits signed coordinates. |
| Origin dropdown | Select measured offsets or C1, C2, C3, C4. A corner choice fills the corresponding axis offsets. |
| Pick origin after Calculate, where available | Maps an image click through the existing transform and sets a new origin. Confirm before replacing dependent draft geometry. |
| Freeze workspace image | Captures matching undistorted pixels for picking. A replacement can clear corners and references after confirmation. |
| Image and C1–C4 rows | Click base C1, +X neighbor C2, opposite C3, then +Y neighbor C4. Inspect or correct native **u / v** in the labeled corner rows. Check the physical axes rather than the displayed left/right orientation. |
| Zoom / Fit image / Pan / flips / Full screen | Inspect point placement. These change display only. Exit fullscreen with **Esc**. Middle-drag pans; return to picking after Pan image. |
| Undo last corner / Reselect all corners / Reselect selected corner | Remove the last corner, start over, or choose a replacement for the selected row. Geometry changes invalidate dependent drafts. |
| Accept and next | Validates and confirms the boundary or accepts compatible loaded geometry, then opens Tabletop. A boundary is a prerequisite for acquisition. |
| Load from app library / Load profile from file… | Load by workspace ID or choose a compatible `.workspace` file. Keep its linked original `.acquisition` file beside it. |
| Close / status | Close the stage or read validation and worker messages. Preserve or explicitly discard work when prompted. |

The combined dialog can expose **Confirm boundary / axes** explicitly. In debug preview, **Clear sample points** only clears temporary sample points.

Source in the repository is `Mini_Robot/src/ui/WorkspaceCalibrationDialog.cpp` and `Mini_Robot/docs/overview/tabletop-homography.md`.
