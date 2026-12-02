---
tags:
  - ai
  - decision-theory
  - probability
---

# Decision Networks and Value of Information

A decision network, also called an influence diagram, extends a Bayesian network with explicit choices and utilities. **Chance nodes** describe random variables and conditional probabilities. **Decision nodes** represent actions. **Utility nodes** score outcomes, potentially combining several attributes. Links into a decision node can specify which observations are available before the choice.

For current evidence $e$, consider each action, use probabilistic inference to find the distribution of the utility node's parents under that action, and calculate [[Decision Theory and Expected Utility|expected utility]]. Pick the highest-scoring action. The lecture's airport example combines construction effects, noise, cost, and other outcomes. Its Pennzoil example represents the choice to accept a settlement or counteroffer and considers subsequent court and opponent outcomes.

## Umbrella forecast worked example

The probability of rain is 0.4. The forecast reports rain with probability 0.7 on rainy days and 0.2 on dry days. The outcomes have these utilities.

| Action | Rain | Dry |
| --- | ---: | ---: |
| Take umbrella | 25 | −20 |
| Leave umbrella | −100 | 100 |

Without a forecast, take gives $-2$ and leave gives $20$. The probability of a rainy forecast is $0.4(0.7)+0.6(0.2)=0.4$. By [[Probability and Bayesian Inference|Bayes' rule]], rain has posterior probability $0.7$ after a rainy forecast and $0.2$ after a sunny forecast. The best conditional actions are take after a rainy forecast (utility $11.5$) and leave after a sunny forecast (utility $60$). The expected utility with the forecast is $0.4(11.5)+0.6(60)=40.6$, or $20.6$ utility units more than the best choice without it.

## Value of information

For a prospective observation $Z$ acquired before choosing, its expected value under current evidence $e$ is

$$
\operatorname{VOI}(Z\mid e)=
\sum_z P(z\mid e)\max_a EU(a\mid e,z)-\max_a EU(a\mid e).
$$

The maximizing action is chosen separately for each possible observation. A perfect test reveals the quantity under study without error. A noisy observation, such as the forecast, can still have positive value. With costless information that the agent can ignore, this difference is nonnegative. Subtract the cost of obtaining the information in the same utility units.

In the drilling example, one of $n>1$ indistinguishable blocks contains oil worth $C$ and each block costs $C/n$. With no survey the expected net value of a purchase is zero. A perfect survey of one block finds oil with probability $1/n$, in which case buying it returns $C-C/n$. Otherwise, buying one of the remaining blocks yields expected profit $C/(n-1)-C/n$. The weighted total is $C/n$, the survey's value under the example assumptions.

For choosing sequences of actions or observations, see [[Sequential Decisions and MDPs]]. The agent's ability to seek evidence is described in [[Intelligent Agents and Task Environments]].

Source — [[AI Course Sources#Project and lab|ch16-making-simple-decisions.pdf]], slides 12–23 and PDF pp. 10–23. The umbrella arithmetic is worked out from the source table. [[Artificial Intelligence|AI course home]]
