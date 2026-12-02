---
tags:
  - ai
  - robotics
---

# Robot Motion Planning

A robot's configuration describes its geometry, such as $(x,y,\theta)$ for a mobile robot or joint angles for an arm. A planning state can also include velocities, time, or other quantities relevant to the dynamics. A **path** gives geometric positions or configurations. A **trajectory** also specifies their timing.

| Approach from Lecture 3 | Representation |
| --- | --- |
| State-space sampling | Samples configurations or states and attempts to connect them with feasible motions |
| Action-space sampling | Tries controls or action sequences and propagates the model |
| Motion primitives | Uses a graph whose edges are short feasible actions, such as a car's turning maneuvers |
| Precomputed paths | Reuses reachable local paths as graph edges |
| Motion optimization | Adjusts a candidate trajectory to reduce cost under constraints |
| Learned planning | Uses learned heuristics, trajectory proposals, or mappings from task descriptions to solutions |

An occupancy grid can support A* on a position graph. A car that cannot move sideways needs heading and feasible turning actions to distinguish positions that look equivalent on the grid. An arm may require collision checks along a whole joint-space segment. Greater model detail can improve feasibility and raise search cost. Time, acceleration, actuator limits, and moving obstacles also affect what counts as a feasible solution.

A navigation stack can use [[Simultaneous Localization and Mapping]] to estimate pose and produce the map, [[State-Space Search]] or optimization to plan, and a feedback controller to track the result. Use [[State-space equations]] for the motion model and [[Closed-Loop Speed Control System – Laboratory Report|the closed-loop speed control lab]] for the tracking side.

Source — [[AI Course Sources#Lectures|Lectures 3 and 3-2]], slides 7–13 and 29–32. [[Artificial Intelligence|AI course home]]
