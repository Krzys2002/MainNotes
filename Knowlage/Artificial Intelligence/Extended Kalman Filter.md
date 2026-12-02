---
tags:
  - ai
  - estimation
  - controlTheory
---

# Extended Kalman Filter

The EKF applies the [[Kalman Filter]] structure to nonlinear dynamics and measurements. It uses the nonlinear functions to predict state and measurement, and uses first-order Taylor expansions to propagate covariance and compute the gain. The resulting belief is a Gaussian approximation.

With additive, independent noise, let $x_k=f(x_{k-1},u_k)+w_k$ and $z_k=h(x_k)+v_k$, with process covariance $Q_k$ and measurement covariance $R_k$. Define the Jacobians at different operating points:

$$
F_k=\left.\frac{\partial f(x,u_k)}{\partial x}\right|_{\hat x_{k-1}^+},
\qquad
H_k=\left.\frac{\partial h(x)}{\partial x}\right|_{\hat x_k^-}.
$$

## Prediction and update

$$
\hat x_k^-=f(\hat x_{k-1}^+,u_k),\qquad
P_k^-=F_kP_{k-1}^+F_k^\top+Q_k.
$$

$$
\nu_k=z_k-h(\hat x_k^-),\quad
S_k=H_kP_k^-H_k^\top+R_k,\quad
K_k=P_k^-H_k^\top S_k^{-1}.
$$

$$
\hat x_k^+=\hat x_k^-+K_k\nu_k,\qquad
P_k^+=(I-K_kH_k)P_k^-(I-K_kH_k)^\top+K_kR_kK_k^\top.
$$

If noise enters through a nonlinear function, its Jacobian maps noise covariance into the output coordinates. For angular measurements, compute the innovation on the correct wrapped interval. The slides visualize localization uncertainty growing during prediction and tightening after informative observations. A larger measurement covariance reduces their influence.

A nonlinear transformation can turn a Gaussian into a skewed or curved distribution. The local tangent is most informative when the belief is concentrated in a nearly linear region. A range–bearing distribution mapped to Cartesian coordinates via $(r\cos\theta,r\sin\theta)$ illustrates how a broad angle distribution can make the approximation poor. Severe nonlinearities, large initial errors, and multiple plausible hypotheses are important failure modes.

The Taylor expansion and Jacobians reuse the method in [[Control Theory Exam Study Guide#1. Linearization of Nonlinear Systems|nonlinear-system linearization]]. In the EKF the expansion point moves with the estimate. The [[Control_Theory_Study_Guide_By_Topic_FULL_with_Taylor#1. Linearization|Taylor linearization guide]] derives the approximation in detail. [[State-space equations]] supplies the model structure, and [[EKF - Pendulum Angle Example]] works through an example with nonlinear motion and measurement. [[Simultaneous Localization and Mapping]] uses related updates for a joint pose and map.

Sources — [[AI Course Sources#Project and lab|EKF.pdf]], pp. 8–30, and [[AI Course Sources#Project and lab|EKF_example.pdf]], textbook pp. 279–280. [[Artificial Intelligence|AI course home]]
