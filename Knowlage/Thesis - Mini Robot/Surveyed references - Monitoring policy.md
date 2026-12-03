# Monitoring policy

[[Calibration instruction|Procedure]] · [[Calibration - Surveyed references|Surveyed reference tabs]]

| Field | Default when blank | What it does and why |
| --- | --- | --- |
| Monitoring cadence (ms) | 200 | Time between monitoring updates. Keep the camera stream and throughput suitable. |
| Maximum evidence age (ms) | 750 | Maximum age for recent evidence. Expired evidence withholds the placement assessment. |
| Minimum drift persistence (ms) | 400 | How long suspected widespread disagreement must persist before confirmation. |
| Consecutive drift samples | 3 | Number of qualifying repeats needed along with duration. |
| Maximum residual (px) | 2 | Configured image error limit. |
| Maximum residual on each axis (m) | 0.005 | Configured per-axis metric residual limit. Check against the thesis requirement and uncertainty. |
| Survey uncertainty and shared-error limitations | Required text | Record common errors such as a shared scale, ruler, anchor or substrate. Explicitly document uncertainty and independence limits. |

Review defaults before altering them and log any change. Apply the new policy using **Apply registry draft**, then refit and accept. A loaded matching profile restores its stored policy. See [[Surveyed references - Review]] for states and evidence.
