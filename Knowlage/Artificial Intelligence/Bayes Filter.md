---
tags:
  - ai
  - estimation
  - probability
---

# Bayes Filter

A Bayes filter recursively estimates a hidden state $x_t$ from controls $u_{1:t}$ and measurements $z_{1:t}$. Filtering estimates the current state given the data so far. Smoothing estimates past states using later information. Prediction estimates a future state.

The Markov transition model $p(x_t\mid x_{t-1},u_t)$ assumes the previous state and current known control capture what is needed to predict the next state. The observation model $p(z_t\mid x_t)$ assumes the current state captures what is needed to predict the current measurement. The state can include changing environmental quantities if they affect these dependencies.

## Predict, then correct

Start with $b_0(x_0)=p(x_0)$ and let $b_t(x_t)=p(x_t\mid z_{1:t},u_{1:t})$.

1. **Predict.** Propagate the previous posterior through the motion model and marginalize the old state.

$$
\bar b_t(x_t)=\int p(x_t\mid x_{t-1},u_t)b_{t-1}(x_{t-1})\,dx_{t-1}.
$$

2. **Correct.** Multiply by the likelihood of the observed measurement and normalize over the current state.

$$
b_t(x_t)=\eta\,p(z_t\mid x_t)\bar b_t(x_t),\qquad
\eta^{-1}=\int p(z_t\mid x_t)\bar b_t(x_t)\,dx_t.
$$

Use sums for a discrete state. The denominator is the probability or density of the observed evidence under the predicted belief. A zero denominator indicates the model assigned zero support to the observation. The [[Bayes Filter - Door Example]] computes both steps by hand.

```mermaid
flowchart LR
  A[Previous posterior] --> B[Predict with control and motion model]
  B --> C[Predicted prior]
  C --> D[Weight by sensor likelihood and normalize]
  Z[Current sensor reading] --> D
  D --> E[Current posterior]
```

A hallway with repeated doors illustrates why beliefs can be multimodal. A door reading raises the belief at several candidate locations. Motion shifts and spreads those candidates. A subsequent reading reweights them based on the layout. Noise, incomplete state descriptions, mismatched models, and approximate inference can all affect the result.

The [[Kalman Filter]] represents a linear-Gaussian belief using mean and covariance. The [[Extended Kalman Filter]] locally linearizes nonlinear models. Discrete histogram filters store grid masses, and particle filters approximate the belief with weighted samples. [[Simultaneous Localization and Mapping]] applies related ideas when the map is also unknown.

The transition and observation models are probabilistic counterparts of the two equations in [[State-space equations]]. For the conditional-probability derivation, see [[Probability and Bayesian Inference]].

Source — [[AI Course Sources#Project and lab|Bayes.pdf]], pp. 2–9 and 17–26. [[Artificial Intelligence|AI course home]]
