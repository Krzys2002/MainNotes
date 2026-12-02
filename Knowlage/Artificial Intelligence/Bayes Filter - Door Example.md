---
tags:
  - ai
  - estimation
  - example
---

# Bayes Filter - Door Example

The handwritten exercise starts with an equally likely open or closed door, performs the action *push*, and receives the measurement *sense open*. Find $P(x_1=\mathrm{open}\mid u_1=\mathrm{push},z_1=\mathrm{sense\ open})$.

| Previous state | Prior | $P(\mathrm{open}\mid x_0,\mathrm{push})$ | $P(\mathrm{closed}\mid x_0,\mathrm{push})$ |
| --- | ---: | ---: | ---: |
| Open | 0.5 | 1 | 0 |
| Closed | 0.5 | 0.8 | 0.2 |

## Prediction

$$
\bar b_1(\mathrm{open})=1(0.5)+0.8(0.5)=0.9,\qquad
\bar b_1(\mathrm{closed})=0(0.5)+0.2(0.5)=0.1.
$$

## Correction

The sensor reports open with probability 0.6 when the door is open and 0.2 when it is closed.

| Current state | Predicted probability | Sensor likelihood | Unnormalized posterior | Normalized posterior |
| --- | ---: | ---: | ---: | ---: |
| Open | 0.9 | 0.6 | 0.54 | $0.54/0.56=0.9643$ |
| Closed | 0.1 | 0.2 | 0.02 | $0.02/0.56=0.0357$ |

The normalizer is $\eta=1/(0.54+0.02)=1/0.56\approx1.7857$. The push moves the belief from 50% to 90% open, and the reading raises it to about 96.4%. The closed door retains probability because the sensor sometimes reports open when the door is closed.

See [[Bayes Filter]] for the general recursion and [[Probability and Bayesian Inference]] for normalization.

Source — [[AI Course Sources#Project and lab|example1.pdf]], p. 1, handwritten. [[Artificial Intelligence|AI course home]]
