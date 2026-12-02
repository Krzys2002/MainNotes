---
tags:
  - ai
  - decision-theory
---

# Sequential Decisions and MDPs

In a sequential decision, today's action changes the situation in which the agent will decide tomorrow. A policy maps states to choices. The state should include enough information to determine the conditional distribution of future states and rewards given an action.

## Finding Juliet

Romeo starts in Charles's office. Juliet is equally likely to be in her office or in the conference room. The first trip takes 5 minutes to her office or 10 minutes to the conference room. The trip between the two rooms takes 10 minutes. After a miss, Romeo goes to the other location. Successful delivery ends the task.

| First stop | Time if Juliet is there | Time if she is absent | Expected total |
| --- | ---: | ---: | ---: |
| Juliet's office | 5 min | 15 min | 10 min |
| Conference room | 10 min | 20 min | 15 min |

The example's state includes the robot's location and whether it found Juliet there. At the start the transition to “found” or “absent” is stochastic. The motion after a miss is deterministic under the example assumptions.

## Markov decision process

A fully observed MDP specifies states $s$, actions $a$, transition probabilities $T(s'\mid s,a)$, and rewards $r(s,a,s')$. For an infinite-horizon discounted problem it also specifies a discount $0\le\gamma<1$. A policy $\pi$ is evaluated by the return it generates, and the optimal value satisfies the Bellman equation.

$$
V^*(s)=\max_a\sum_{s'}T(s'\mid s,a)\big[r(s,a,s')+\gamma V^*(s')\big].
$$

Value iteration repeatedly updates state values using this right-hand side, then chooses a maximizing action for each state. In the finite, discounted setting, these updates converge to the optimal value. In a finite-horizon problem, compute backwards from terminal values. A goal with deterministic transitions and fixed step costs connects to [[State-Space Search]]. Learning from experienced rewards connects to [[Machine Learning Fundamentals|reinforcement learning]].

If the physical state is hidden, the agent can use a probability distribution over it as an information state under the appropriate observation model. [[Bayes Filter]] explains how to update such a belief. [[Decision Theory and Expected Utility]] gives the corresponding one-step choice, and [[Decision Networks and Value of Information]] describes the value of acquiring evidence. An existing [[State Machine]] offers a familiar model of explicit states and transitions.

Source — [[AI Course Sources#Project and lab|ch16-making-simple-decisions.pdf]], slides 24–27 and PDF pp. 19–23. The handout introduces policies and value iteration by name. The Bellman equation above expands that outline. [[Artificial Intelligence|AI course home]]
