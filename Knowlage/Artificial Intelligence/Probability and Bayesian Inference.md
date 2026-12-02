---
tags:
  - ai
  - probability
---

# Probability and Bayesian Inference

Probability lets an [[Intelligent Agents and Task Environments|agent]] reason about hidden quantities from partial evidence. A sample space contains mutually exclusive, exhaustive outcomes. An event is a set of outcomes. A discrete distribution assigns nonnegative masses summing to one. For a continuous model, probability is the integral of a density over a region.

## Joint distributions and inference

A joint distribution gives a probability for each complete assignment. A full table for $n$ variables with $d$ values each needs $d^n$ entries. Marginalization sums out an unwanted variable, as in $P(T=t)=\sum_w P(T=t,W=w)$. Conditioning retains assignments compatible with evidence and renormalizes them.

| Temperature | Weather | Joint probability |
| --- | --- | ---: |
| Hot | Sun | 0.4 |
| Hot | Rain | 0.1 |
| Cold | Sun | 0.2 |
| Cold | Rain | 0.3 |

Here $P(\mathrm{Hot})=0.5$, $P(\mathrm{Sun})=0.6$, and $P(\mathrm{Sun}\mid\mathrm{Hot})=0.4/0.5=0.8$. $P(\mathrm{Hot}\cup\mathrm{Sun})=0.4+0.1+0.2=0.7$. Enumeration fixes evidence $E=e$, sums over hidden variables $H$, and normalizes over query values $q$.

$$
P(Q=q\mid E=e)=\frac{\sum_h P(q,e,h)}{\sum_{q',h}P(q',e,h)}.
$$

The product rule is $P(A,B)=P(A\mid B)P(B)$. Its repeated use gives the chain rule $P(x_{1:n})=\prod_{i=1}^{n}P(x_i\mid x_{1:i-1})$. Independence gives $P(A,B)=P(A)P(B)$. Conditional independence given $C$ gives $P(A,B\mid C)=P(A\mid C)P(B\mid C)$. A Bayesian network uses a directed acyclic graph to factor the joint distribution as a product of each node's conditional distribution given its parents. A naive Bayes classifier assumes that features are mutually independent given the class.

## Bayes' rule and base rates

$$
P(H\mid E)=\frac{P(E\mid H)P(H)}{P(E)},\qquad
P(E)=\sum_h P(E\mid H=h)P(H=h).
$$

The likelihood $P(E\mid H)$ describes evidence under a hypothesis. The prior $P(H)$ gives its baseline probability. The posterior combines both and divides by the probability of the evidence. A frequency interpretation uses repeated-event behavior, while a Bayesian interpretation uses probabilities to express and update beliefs.

| Exercise from the PDF | Calculation |
| --- | --- |
| Blue cab reported. 15% of cabs are blue. The witness is right 80% of the time for either color. | $P(\mathrm{blue}\mid\mathrm{reported\ blue})=0.15(0.8)/(0.15(0.8)+0.85(0.2))\approx41.4\%$. |
| Hypothetical test with 1% prevalence, 99% sensitivity, and 99% specificity. | $P(\mathrm{condition}\mid +)=0.01(0.99)/(0.01(0.99)+0.99(0.01))=50\%$. |
| Hypothetical stiff-neck example. Likelihood 0.70, prior $1/50{,}000$, evidence probability 0.01. | Posterior $0.70/(50{,}000\cdot0.01)=0.0014=0.14\%$. |

[[Bayes Filter]] applies prediction and Bayes' rule repeatedly to estimate a changing state. [[Decision Networks and Value of Information]] uses the resulting beliefs to compare actions and decide whether to gather more evidence.

Sources — [[AI Course Sources#Project and lab|Uncertainty (1).pdf]], pp. 1–24, and [[AI Course Sources#Project and lab|Bayes.pdf]], pp. 10–16. [[Artificial Intelligence|AI course home]]
