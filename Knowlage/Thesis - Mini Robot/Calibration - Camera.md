# Camera

[[Calibration instruction|Procedure]] · Next [[Calibration - Workspace]]

The live or reviewed camera image appears on the right. Scroll the left sidebar for capture settings and guidance. The chessboard instructions at the top wrap within the sidebar, and **Back** returns to the calibration chooser.

| Field or control | What it does and why |
| --- | --- |
| Target / instructions | Shows board inner corners, squares and nominal spacing. Use the specified measured target so the solver uses correct geometry. |
| Board placement and capture help | Shows coverage advice, board axes, tilt, lighting and rejection remedies. |
| Live preview selector | **Hold until next detection** keeps the last corners, which can lag. **Track between detections** updates a visual overlay when reliable. **Matched image and corners (up to 5 Hz)** shows a matched frame and overlay. Capture checks its own selected frame in every mode. |
| Undistorted preview | Shows a compatible corrected image when a model is available. Preview black borders can occur. Capture still uses original pixels. |
| Zoom in / Zoom out / Fit image / Pan image / flip controls | Inspect corners and reset the display. Wheel zooms around the cursor, middle drag pans, and the optional horizontal/vertical flips affect presentation only. |
| Message / capture feedback / guidance | Reports acceptance, blur, clipping, duplicate pose, missing data and next useful board positions. Follow it before retrying. |
| Progress and quality | Compare accepted views, occupied image cells, scale/angle spread, aggregate RMS and per-view RMS. Default gates include 10 views, 3 cells, 0.08 scale spread and 0.20 rad in-plane angle spread. The 1 px RMS warning is advisory. |
| Accepted view selector / Live view | Inspect a frozen accepted view by frame number and sharpness, then return to live. |
| Remove / recapture selected | Confirms removing one view. It clears the calculated review and, if installed, the current camera calibration and dependent calibrations. Capture a replacement and estimate again. |
| Start / restart capture / Capture view | Start a collection or confirm replacing an existing one. Capture sends a fresh full-board view through validation. |
| Calculate intrinsics | Estimates K and lens distortion when coverage gates pass. Review the result and rejection messages. |
| Accept and next / Cancel or close | Accept installs the reviewed camera model and advances. Closing prompts before discarding unfinished capture work. |
| Save to app library / Save profile as… | Save the accepted model to the camera-specific library or to a named `.intrinsics` file. |
| Load from app library / Load profile from file… | Restore a compatible model. Matching physical identity and delivered resolution are required. A changed optical model invalidates dependent geometry. |

Source in the repository is `Mini_Robot/src/ui/CalibrationWizard.cpp`, shared image tools in `CalibrationImageView.cpp`, and `Mini_Robot/docs/overview/calibration-profiles.md`.
