# Robot geometry

[[Calibration instruction|Procedure]] · [[Calibration - Robot|Robot tabs]] · Next [[Robot calibration - Review]]

Measure from the robot’s **rear-left bottom corner**. +X points forward, +Y to the robot’s right for these mounting measurements, and +Z up. This local measurement convention is distinct from the workspace heading convention.

| Field or control | What it does and why |
| --- | --- |
| Robot selector / Add robot / Remove robot | Select the mount to edit, create another entry, or confirm removing an entry where available. For tomorrow use one mount. |
| Robot ID | The application ID bound to this mount. Verify against discovery and robot provisioning. |
| X length / Y width (mm) | Rear-to-front length and left-to-right width. They define the footprint and default centers. |
| Z AprilTag height above table (mm) | Measure the printed tag plane above the tabletop with the robot in its test condition. This is needed to correct parallax. |
| Tracked X / Tracked Y (mm) | Tracking point measured from the reference corner, usually the axle center. Each blank defaults to half of the corresponding dimension. |
| Tag centre X / Y (mm) | Printed tag center from the same corner. Enter actual off-center placement. A blank axis uses the geometric center. |
| Tag angle from forward (° CCW) | Tag heading relative to robot forward, viewed from above. Blank means forward. Use the printed tag orientation and record it. |
| Mount revision | Identifies this measured mount. Change it after moving the tag or changing measured geometry. |
| Measurement method | Record tool and method or evidence ID so the measurement can be reproduced. |
| Keep the saved tag-to-body offsets | Appears for supported legacy profiles. Keeps previously measured offsets if the physical arrangement is unchanged. Enter new corner measurements for a changed mounting. |
| I measured the robot and tag placement | Confirms the physical measurements. A geometry edit resets this confirmation. |

Select **Estimate calibration** after applying the [[Tabletop - Camera survey]].
