---
tags:
  - ai
  - decision-theory
---

# Decision Theory and Expected Utility

A one-shot decision combines beliefs about outcomes with preferences over those outcomes. Let $s$ be an outcome, $a$ an action, $e$ current evidence, and $U(s)$ the outcome's utility. The maximum expected utility rule selects

$$
a^*=\arg\max_a\sum_s P(s\mid \operatorname{do}(a),e)U(s).
$$

The probabilities describe what can happen when the agent takes the action. Utilities score the resulting outcomes. A deterministic action is a special case with probability one on its result. See [[Intelligent Agents and Task Environments]] for the agent's performance measure and [[Probability and Bayesian Inference]] for beliefs.

## Tickets example

A separate ticket costs 20 USD and attending is worth 20 USD. The combined ticket costs 30 USD. If each show can be attended with probability $p$, its expected net value is $2(20)p-30=40p-30$. The separate-ticket strategy buys only for shows that can be attended and has zero net value.

| Attendance probability per show | Expected net value of combined ticket | Choice |
| --- | ---: | --- |
| 0.4 | −14 USD | Separate tickets |
| 0.9 | 6 USD | Combined ticket |

The break-even probability is $0.75$. Independence gives the four joint probabilities used on the slide, and the simpler expectation above follows by linearity.

## Lotteries, utility, and risk

A lottery lists outcomes $s_i$ and probabilities $p_i$ that sum to one. The lecture presents orderability, transitivity, continuity, substitutability of equally preferred outcomes, monotonicity in the probability of a preferred outcome, and reduction of compound lotteries. Under expected-utility assumptions, the lottery's score is $\sum_i p_iU(s_i)$. A positive affine transformation of $U$ preserves rankings.

- **Risk-neutral.** Linear utility in money ranks options by expected monetary value.
- **Risk-averse.** Concave utility can favor a sure outcome over a gamble with the same expected value.
- **Risk-seeking.** Convex utility can favor the gamble over that sure outcome.
- **Certainty equivalent.** The sure amount $c$ with $U(c)=\mathbb E[U(S)]$. The risk premium for a monetary lottery is $\mathbb E[S]-c$.

In the slide's example, the choice is a guaranteed 1 million USD or a 50–50 gamble paying zero or 3 million USD. The gamble has an expected monetary value of 1.5 million USD. The action depends on how the decision-maker values the three outcomes.

[[Decision Networks and Value of Information]] incorporates forecasts and tests. [[Sequential Decisions and MDPs]] handles repeated actions whose effects influence later choices.

Source — [[AI Course Sources#Project and lab|ch16-making-simple-decisions.pdf]], slides 1–11 and PDF pp. 1–18. [[Artificial Intelligence|AI course home]]
