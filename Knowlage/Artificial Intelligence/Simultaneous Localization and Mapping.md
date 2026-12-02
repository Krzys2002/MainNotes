---
tags:
  - ai
  - robotics
  - estimation
---

# Simultaneous Localization and Mapping

Simultaneous localization and mapping (SLAM) estimates a robot's pose and its environment map from time-ordered observations and controls. A map gives context for localization, and a pose estimate lets observations be placed in the map. Estimating both jointly preserves correlations that matter when the robot revisits a place.

## Probabilistic models

Let $x_t$ be pose, $m$ the map, $u_t$ the applied control, and $z_t$ a sensor observation. The motion model is $p(x_t\mid x_{t-1},u_t)$. The observation model in SLAM is $p(z_t\mid x_t,m)$. Motion can come from odometry or a dynamic model. Observations can be image features, ranges, or point-cloud matches. Representations include landmarks, occupancy grids, and point clouds.

| Problem | Quantity to estimate |
| --- | --- |
| Localization with a known map | Pose conditioned on the known map and available data |
| Mapping with known poses | Map conditioned on poses and observations |
| Full SLAM | Joint posterior $p(x_{0:T},m\mid z_{1:T},u_{1:T})$ over the whole trajectory and map |
| Online SLAM | Posterior $p(x_t,m\mid z_{1:t},u_{1:t})$ over current pose and map |

The online target integrates out past poses from the full posterior at time $t$. A recursive estimator can carry forward the information from previous measurements through the current belief. [[Bayes Filter]] explains this prediction and correction structure.

The model connects each pose to its predecessor and control. Each sensor reading depends on the pose and the same underlying map.

```mermaid
flowchart LR
  A[Previous pose] --> B[Current pose] --> C[Next pose]
  U[Current control] --> B
  V[Next control] --> C
  B --> Z[Current observation]
  C --> W[Next observation]
  M[Map] --> Z
  M --> W
```

## Data association and solution families

Data association determines whether a measurement came from a previously mapped landmark. An incorrect match can distort the map and trajectory. A loop closure adds evidence that two observations correspond to the same place and can reduce accumulated drift. Pose and landmark uncertainty are coupled because a pose error can shift several observed landmarks together.

- **EKF SLAM** maintains a Gaussian over pose and landmarks, including cross-covariances. It uses the Jacobians described in [[Extended Kalman Filter]].
- **Particle-filter approaches** represent several possible trajectories or poses and can maintain map estimates conditioned on those hypotheses.
- **Graph-based least squares** represents measurements and odometry as constraints and optimizes the trajectory and map. Bundle adjustment minimizes camera reprojection error over camera poses and 3D points. SLAM can additionally use motion constraints and sensors such as LiDAR, sonar, or RGB-D cameras.

The lecture traces geometric uncertainty work in the 1980s, early Kalman approaches in the 1990s, and subsequent widespread use. Its examples include robotic vacuums, road vehicles, mine mapping, and underwater and aerial surveying.

For navigation, hand the estimated pose and map to [[Robot Motion Planning]]. Use [[State-space equations]] to specify vehicle motion and measurements. [[Position Tracking]] describes the related PLC case of estimating position from encoder or pulse counts in a known coordinate system. [[Probability and Bayesian Inference]] provides the marginalization and conditional independence used in the model.

Source — [[AI Course Sources#Project and lab|Short Introduction to SLAM by Cyrill Stachniss]], pp. 3–33. [[Artificial Intelligence|AI course home]]
