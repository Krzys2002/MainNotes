---
tags:
  - ai
  - agents
---

# Intelligent Agents and Task Environments

An agent senses an environment and acts on it. The **agent function** maps a percept history to an action. The **agent program** implements that function on a particular architecture. An internal state can summarize relevant history so the program can choose actions without keeping a table of every percept sequence.

```mermaid
flowchart LR
  E[Environment] -->|percepts through sensors| A[Agent]
  A -->|actions through actuators| E
```

A rational agent selects the action expected to perform best given its success measure, prior knowledge, available actions, and percept sequence. Bounded rationality accounts for limited perception, prediction, time, and computing power. Planning evaluates how current actions affect later outcomes. Active perception uses actions to improve later evidence, such as taking another sensor reading from a better viewpoint. See [[State-Space Search]] and [[Decision Networks and Value of Information]].

## PEAS and the vacuum world

PEAS specifies **Performance measure, Environment, Actuators, and Sensors**. For the two-room vacuum, the environment consists of rooms A and B, each clean or dirty. The robot senses its room and local dirt. It can move, clean, or idle. A simple reflex policy cleans a dirty room and otherwise moves to the other room. If the task also charges for movement, a model-based policy can remember already-cleaned rooms and idle when appropriate. Time spent with a clean floor measures the desired outcome more directly than the amount of dirt collected.

## Environment properties

| Axis | Question to ask |
| --- | --- |
| Fully or partially observable | Do the sensors reveal all task-relevant state? |
| Single-agent or multiagent | Do other decision-makers affect outcomes? They may cooperate or compete. |
| Deterministic or stochastic | Do current state and action fix the successor? |
| Episodic or sequential | Does this action affect future decisions? |
| Static, dynamic, or semidynamic | Can the world change during deliberation? In a semidynamic task the world stays fixed while the score changes, as in chess with a clock. |
| Known or unknown | Are the transition and observation rules available to the agent? |
| Discrete or continuous | How are states, time, percepts, and actions represented? |

A driving task is typically partially observable, sequential, dynamic, multiagent, and modeled with continuous pose and controls. A deterministic physical process can appear stochastic to an agent with incomplete observations. A known stochastic model and a fully observed state are independent properties.

## Agent architectures

| Architecture | How it acts |
| --- | --- |
| Simple reflex | Matches the current percept to condition–action rules |
| Model-based reflex | Updates an internal state using the previous state, action, and new percept before applying rules |
| Goal-based | Chooses actions by considering reachable goal states |
| Utility-based | Ranks outcomes using a utility function and handles uncertain outcomes through [[Decision Theory and Expected Utility]] |
| Learning agent | A performance element acts, a critic evaluates behavior, a learning element makes improvements, and a problem generator proposes informative experiences |

An explicit [[State Machine]] is a familiar implementation of state-dependent behavior. The [[Example - Traffic Light State Machine|traffic-light PLC example]] supplies clear transitions and outputs. A partially observable robot can maintain a probability distribution over internal states with a [[Bayes Filter]].

Source — [[AI Course Sources#Lectures|Lecture 2]], slides 4–40. [[Artificial Intelligence|AI course home]]
