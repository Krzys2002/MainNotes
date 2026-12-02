---
tags:
  - ai
---

# AI Foundations and Robotics History

AI studies how to build systems that perceive, reason, learn, or act to achieve goals. The introductory lecture considers two independent questions. Are we evaluating thinking or acting? Is the benchmark human behavior or rational behavior?

| Approach | What it evaluates | Example |
| --- | --- | --- |
| Acting humanly | Whether behavior resembles a person's | Turing's imitation game uses written conversation and a human judge |
| Thinking humanly | Whether the process matches human cognition | A model that reproduces human problem-solving behavior and intermediate steps |
| Thinking rationally | Whether reasoning follows sound formal rules | Logical inference and theorem proving |
| Acting rationally | Whether available actions serve an explicit objective given available evidence | A robot chooses a plan that maximizes expected performance |

Formal logic supports precise inference, and [[Probability and Bayesian Inference]] supplies tools for incomplete or noisy evidence. [[Intelligent Agents and Task Environments]] develops the rational-action view and explains the role of limited time and computation.

The lecture asks how much breadth an intelligent system should have. A narrow system can perform well at one task, such as a board game, while general intelligence concerns competence across tasks. In robotics, the lecture uses *athletic intelligence* to discuss physical agility and adaptation. Evaluation can emphasize resemblance to humans, task utility, or the ability to compress and exploit structure in data. An evaluation needs a specified task and criterion, as illustrated in [[Model Evaluation and Validation]].

## Milestones discussed in the lecture

- **1950s–1960s.** Turing's imitation game, the Dartmouth workshop, Logic Theorist, the perceptron, and resolution in first-order logic.
- **1970s–1990s.** Expert systems, periods of reduced funding and interest, renewed work on neural networks, and growth in vision and robotics. Deep Blue defeated Garry Kasparov in a match in 1997.
- **2000s–2010s.** The 2005 DARPA Grand Challenge demonstrated autonomous driving on a desert course. AlexNet's 2012 ImageNet result marked a shift toward deep learning in vision.

## Robotics examples

- **Elmer** used light and contact cues to produce reactive movements. Compare the simple reflex architecture in [[Intelligent Agents and Task Environments]].
- **Shakey** integrated perception, symbolic action planning through STRIPS, and route search associated with A*. See [[State-Space Search]] and [[Robot Motion Planning]].
- **Navlab and autonomous vehicles** illustrate the integration of perception, localization, planning, and control. [[Simultaneous Localization and Mapping]] covers the estimation part.
- **Manipulation and locomotion** connect physical dynamics to [[Machine Learning Fundamentals]], including learned grasping, bin picking, and agile control.

Lecture 1 names Russell and Norvig's *Artificial Intelligence: A Modern Approach* as the course text. Its outline also mentions adversarial search, logic, particle filters, reinforcement learning, and optimization. The source index identifies the material included in this set.

Source — [[AI Course Sources#Lectures|Lecture 1]], slides 7–39. [[Artificial Intelligence|AI course home]]
