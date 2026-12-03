---
tags: [thesis, mini-robot, bench-test]
date: 2026-12-04
status: planned
---
# One-robot bench test — Friday, 4 December 2026

[[Mini Robot Thesis - Calibration Knowledge|Thesis index]] · [[Calibration instruction|Calibration steps]]

## Setup to record before testing

| Setting                                                                            | Record actual value                                                                   |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Date/time, operator, bench evidence folder                                         | 4 December 2026, Europe/Warsaw · ___                                                  |
| App version, Git commit and dirty status, macOS and Qt                             | ___                                                                                   |
| CLion run configuration and actual arguments                                       | **Micro Robot Desktop (BLE)** · `--ble` · used config path ___                        |
| CodeCell C6 firmware version/commit and robot power setup                          | ___                                                                                   |
| Provisioned Robot ID and advertised name                                           | ___ · expected `MR-<id>`; check actual ID rather than assuming Robot 1                |
| Robot tag family, printed ID, size, mount revision and measured height             | ___                                                                                   |
| Camera ID, delivered resolution/FPS, focus/zoom and pose                           | ___ · start from a fixed setup; use a compatible profile for the delivered resolution |
| Workspace ID, X/Y dimensions, origin and position of physical axis labels          | ___                                                                                   |
| Board spacing along both axes and measurement tools                                | ___                                                                                   |
| Translation/heading tolerance chosen before measurement and instrument uncertainty | ___                                                                                   |
| Profile paths, linked acquisition path, log and screenshots                        | ___                                                                                   |

For a repeatable camera starting point, the repository’s physical commissioning proposal uses 1080p at 30 FPS, or separately calibrated 720p. Select what the camera actually delivers and keep it fixed. Measure the actual camera height and offset rather than assuming the proposed geometry. On macOS, the default app log is `~/Library/Application Support/Micro Robot/logs/micro_robot.log` when file logging is enabled.

The local CLion BLE profile was configured to compile Qt Bluetooth and launch with `--ble`. Use the real C6 application firmware for a physical robot assessment. A connection-only firmware fixture can show BLE lifecycle behavior but cannot demonstrate robot motion. Keep a copy of the experiment settings; do not silently use the optional bench INI. Its higher angular ceiling is specific to the documented bench configuration.

## Critical tests in order

- [ ] **Launch and discovery.** Run the BLE configuration, grant macOS Bluetooth access if prompted, power on the intended robot and select **Scan robots**. Require a real advertised entry with the matching identity. A configured placeholder alone is not evidence of discovery.
- [ ] **Connection and idle telemetry.** Select the discovered robot and **Connect**. Require the UI and log to show **Connected** for the same ID after setup. Record phase timestamps, observed telemetry/status and any unavailable fields. Never infer measured wheel velocity or physical stopping from telemetry alone.
- [ ] **Reconnect and failures at idle.** Repeat disconnect/connect up to three times. If feasible, power-cycle at idle and observe link-loss reporting and explicit reconnection. Record each attempt and any timeout. Send no drive input during these checks.
- [ ] **Camera, Workspace and Tabletop.** Follow [[Calibration instruction]], freeze signed C1–C4 axes and check a known independent X/Y point. For a board import verify one group per detection. On a disposable draft, select a group plus a contained child, confirm the displayed count is unique, cancel and confirm the draft is intact. Check narrow-window fit, tab navigation and fullscreen return.
- [ ] **Camera survey and Robot geometry.** Capture or load the measured points, check Fit/Check independence, enter the measured mount, estimate and verify the Tabletop camera result. Save a named profile with its linked acquisition, reopen and check that survey points, workspace identity and result match.
- [ ] **Static robot localization.** With the robot stationary and drive untouched, place the tracking point at independently measured near, central and far positions, and try known headings. Compare World View pose and heading with the physical measurements. Record tracking loss or stale display on a brief stationary occlusion. Inspect Top View orientation separately.
- [ ] **Surveyed-reference review, if equipped.** Run only if distinct, independently surveyed fixed tags are available. Record matching evidence and monitoring results. Otherwise write **SKIP — insufficient surveyed tag infrastructure**.
- [ ] **Control preview and freehand path.** On valid calibrated video, resize the Control preview, enter/exit fullscreen, draw a short path, and confirm smoothed waypoints plus Finish, Cancel, and Clear. Keep the robot stationary. The path editor only edits geometry and BLE visual control is gated.
- [ ] **Optional authorized manual bench check.** Only if the firmware, power and physical test arrangement are already approved for powered checks, use a secured wheels-off-ground setup and a documented bench limit. Observe the actual response to release and explicit **Stop** before any further check. If checking E-stop and Clear E-stop is part of the approved procedure, record the physical response independently of the UI latch. Skip floor driving and unattended powered tests for this session.
- [ ] **Close and preserve evidence.** Disconnect at idle, close the app and record shutdown. Keep logs, named profiles, sidecars and screenshots together.

## Results

| Test ID / attempt | Pass, fail or skip | Measurement or observation | Evidence / timestamp |
| --- | --- | --- | --- |
| BLE discovery and connection | ___ | ___ | ___ |
| BLE reconnect / loss | ___ | ___ | ___ |
| Camera / workspace / transform | ___ | ___ | ___ |
| Survey / robot / reload | ___ | ___ | ___ |
| Static positions / heading | ___ | ___ | ___ |
| Surveyed references | ___ | ___ | ___ |
| Control preview / path | ___ | ___ | ___ |
| Optional manual bench check | ___ | ___ | ___ |

| Static placement | Measured X/Y/heading | App X/Y/heading | Signed ΔX / ΔY / wrapped Δheading | Tracking status / evidence |
| --- | --- | --- | --- | --- |
| Near | ___ | ___ | ___ | ___ |
| Center | ___ | ___ | ___ | ___ |
| Far | ___ | ___ | ___ | ___ |

Previous evidence for comparison: on 3 December the offscreen macOS suite passed 1,205 tests with two opt-in audits skipped. The inspected CLion log showed a Robot 1 scan timeout; a later connection was reported in the UI and was not corroborated in those logs. Treat tomorrow’s physical cases as unrun until the run evidence is recorded.

Repository sources are `Mini_Robot/docs/overview/ble-connection.md`, `manual-robot-control.md`, `live-visual-control.md`, and the hardware acceptance records in `Mini_Robot/docs/testing/`.
