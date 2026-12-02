---
tags:
  - ai
  - estimation
  - controlTheory
---

# Kalman Gain

In the scalar case with direct measurement, $H=1$, the gain is $K=P^-/(P^-+R)$. The [[Kalman Filter|Kalman update]] is a weighted average of the prior estimate and measurement:

$$
\hat x^+=\hat x^-+K(z-\hat x^-)=(1-K)\hat x^-+Kz,\qquad
P^+=(1-K)P^-.
$$

Here $P^-$ is the predicted estimation variance and $R$ is the measurement variance, in the same squared units. In this case $K$ lies between zero and one when the denominator is positive.

| $P^-$ | $R$ | $K$ | Corrected estimate for $\hat x^-=10$, $z=14$ |
| ---: | ---: | ---: | ---: |
| 1 | 9 | 0.1 | 10.4 |
| 4 | 4 | 0.5 | 12.0 |
| 9 | 1 | 0.9 | 13.6 |

A smaller sensor variance relative to the prior variance increases the influence of the reading. A noisier sensor leaves the estimate closer to the prediction. The source illustrates both cases with aircraft tracking.

In a scalar constant-state model with zero process noise, repeated independent observations shrink the posterior variance and reduce subsequent gains. Process noise can replenish predicted uncertainty, permitting the filter to keep tracking change. With an approximately constant scalar gain and a direct measurement, the update has the same algebraic form as exponential smoothing in [[PLC_Lab_Filters_Complete_Guide|the PLC digital-filter lab]].

A matrix gain maps a measurement-space residual into a state-space change. Its entries can be negative, exceed one, or carry units. See the angle and angular-velocity corrections in [[EKF - Pendulum Angle Example]].

Source — [[AI Course Sources#Project and lab|Kalman Gain intuition.pdf]], §4.1.6, textbook pp. 87–89. [[Artificial Intelligence|AI course home]]
