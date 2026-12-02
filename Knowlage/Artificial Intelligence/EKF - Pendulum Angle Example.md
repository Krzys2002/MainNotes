---
tags:
  - ai
  - estimation
  - example
  - controlTheory
---

# EKF - Pendulum Angle Example

Estimate the angle $\theta$ and angular velocity $\omega$ of an ideal pendulum from the measured horizontal displacement $z$. The measurement model is $h(\theta,\omega)=L\sin\theta$. The dynamics obey $\dot\theta=\omega$ and $\dot\omega=-(g/L)\sin\theta$. Angles are in radians.

## Model and Jacobians

With forward Euler and $T=0.05$ s,

$$
f(\theta,\omega)=\begin{bmatrix}\theta+T\omega\\ \omega-T(g/L)\sin\theta\end{bmatrix},\quad
F=\begin{bmatrix}1&T\\-T(g/L)\cos\theta&1\end{bmatrix},\quad
H=\begin{bmatrix}L\cos\theta&0\end{bmatrix}.
$$

Evaluate $F$ at the previous corrected estimate and $H$ at the current predicted estimate. The example uses $L=0.5$ m, $g=9.8$ m/s², $\sigma_z=0.01$ m, $\sigma_a=1$ rad/s², $R=10^{-4}$ m², and

$$
Q=\sigma_a^2
\begin{bmatrix}
T^4/4&T^3/2\\ T^3/2&T^2
\end{bmatrix},\qquad
\hat x_0^+=\begin{bmatrix}0.0873\\0\end{bmatrix},\quad P_0^+=5I.
$$

## First reading

Predict $\hat x_1^-\approx(0.0873,-0.08545)$ and $\hat z_1^-=0.04359$ m. With $z_1=0.119$ m, the innovation is $0.07541$ m. The gain is approximately $(2.00748,-1.85481)^\top$. Applying the [[Extended Kalman Filter|EKF update]] gives $\hat x_1^+\approx(0.23868,-0.22531)$ and

$$
P_1^+\approx
\begin{bmatrix}
0.0004030 & -0.0003724\\
-0.0003724 & 5.489293
\end{bmatrix}.
$$

Although the sensor measures horizontal position only, the predicted cross-covariance lets the filter also correct velocity. The gain maps a residual in meters to corrections in angle and angular velocity, as explained in [[Kalman Gain]].

## Reproduce the sequence

The first ten readings in meters are $0.119,0.113,0.120,0.101,0.099,0.063,0.008,-0.017,-0.037,-0.050$. With the printed inputs and full-precision arithmetic:

| Reading | Predicted displacement (m) | Corrected angle (rad) | Corrected angular velocity (rad/s) |
| --- | ---: | ---: | ---: |
| 1 | 0.04359 | 0.23868 | -0.22531 |
| 2 | 0.11273 | 0.22795 | -0.44644 |
| 10 | -0.07525 | -0.13166 | -1.18509 |

These recalculated values differ slightly from the PDF, especially early velocity estimates. The tenth-step posterior covariance diagonal recalculates to approximately $(1.55\times10^{-4},9.59\times10^{-3})$. The PDF prints $10^3$ as the covariance multiplier. Its listed matrix entries agree with the recalculation when multiplied by $10^{-3}$. The covariance update uses $P_{10,9}$ as its input prior.

The source compares true, measured, and estimated angles over 50 samples. On the local branch where $\arcsin(z/L)$ is appropriate, it provides a measurement-only comparator. A pointwise Gaussian interval for the filter angle is approximately $\hat\theta\pm1.96\sqrt{P_{\theta\theta}}$. Near $|\theta|=\pi/2$, the horizontal measurement loses first-order sensitivity, so the estimate relies more on the model.

Compare [[State-space mechanical position example]] for constructing a two-state mechanical model and [[Discrete Approximation]] for turning continuous-time equations into a discrete update. [[Knowlage/PLC/01 Theory/Cyclic Interrupt|Cyclic Interrupt]] describes how a PLC can schedule measurement and estimation at a fixed sample period. [[Model Evaluation and Validation]] gives error summaries for evaluating the result against reference trajectories.

Source — [[AI Course Sources#Project and lab|EKF_example.pdf]], §13.8, textbook pp. 268–279. [[Artificial Intelligence|AI course home]]
