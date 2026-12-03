# Surveyed references review

[[Calibration instruction|Procedure]] · [[Calibration - Surveyed references|Surveyed reference tabs]]

| Field or control | What it does and why |
| --- | --- |
| I measured these markers and surveyed the Check markers independently | Confirms the physical survey before applying. Registry or policy edits reset confirmation. |
| Apply registry draft | Validates geometry and policy, creates a new revision, and replaces prior draft fit evidence after confirmation when applicable. It does not activate anything. |
| Fit latest references | Uses the newest matching bounded frame when evidence and a clean draft exist. A replacement fit can replace the existing acquisition after confirmation. |
| Review and status | Shows commissioning/validation state, pending input issues, and camera/worker feedback. Dirty edits need a new application and fit. |
| Evidence view | Shows either the latest matching frame or saved acquisition, with frame number, detected corners and reasons such as missing/occluded, duplicate, invalid or unsupported. Inspect raw and undistorted evidence. |
| Accept and finish | Installs a validated fit for the current workspace and completes the guided flow. |
| Save to library / Save as… | Saves a validated profile with its fitted evidence. Preserve linked acquisition files. |
| Close | Closes the dialog, with a warning for unapplied editing. |

Record **Consistent**, **Individual outlier**, **Suspected drift**, **Confirmed drift**, **Unvalidated** or **Insufficient evidence** where applicable. Insufficient support or stale evidence withholds assessment. Widespread drift requires fresh explicit validation before relying on reference-based pose again.
