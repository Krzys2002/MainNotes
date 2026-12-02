---
tags:
  - ai
  - estimation
  - controlTheory
---

# Kalman Filter

The discrete Kalman filter is a [[Bayes Filter]] whose belief stays Gaussian when the initial state is Gaussian and the dynamics and observation are linear with independent, zero-mean Gaussian noise. It tracks a state estimate $\hat x$ and error covariance $P$.

$$
x_k=A_k x_{k-1}+B_k u_k+w_k,\qquad
z_k=H_k x_k+v_k,\qquad
w_k\sim\mathcal N(0,Q_k),\quad v_k\sim\mathcal N(0,R_k).
$$

This note uses $Q$ for process noise and $R$ for measurement noise, matching the pendulum example. The `EKF.pdf` slides use $R_t$ for process noise and $Q_t$ for measurement noise. Its linear measurement matrix $C_t$ serves the same role as $H_k$ here.

## Predict

$$
\hat x_k^-=A_k\hat x_{k-1}^++B_k u_k,\qquad
P_k^-=A_kP_{k-1}^+A_k^\top+Q_k.
$$

## Correct

$$
\nu_k=z_k-H_k\hat x_k^-,\quad
S_k=H_kP_k^-H_k^\top+R_k,\quad
K_k=P_k^-H_k^\top S_k^{-1}.
$$

$$
\hat x_k^+=\hat x_k^-+K_k\nu_k,\qquad
P_k^+=(I-K_kH_k)P_k^-(I-K_kH_k)^\top+K_kR_kK_k^\top.
$$

The innovation $\nu_k$ is the measured output minus the predicted output. $S_k$ is its covariance. The Joseph form above is algebraically equivalent to $(I-K_kH_k)P_k^-$ with the exact Kalman gain and helps preserve covariance symmetry and positive semidefiniteness in finite precision. In numerical code, solve a linear system with $S_k$ to compute $K_k$. The mean and covariance after correction become the inputs for the next prediction.

The [[Kalman Gain]] note works through scalar weighting. A vector measurement can also correct an unmeasured state component if its error is correlated with the measured direction. Noise covariances must be expressed in the model's units. Observability determines which state components can be inferred from outputs over time. The [[Control_Theory_Study_Guide_By_Topic_FULL_with_Taylor#2.4 Observability|control-theory observability guide]] works through the corresponding matrix test.

[[State-space equations]] defines the plant model. [[State-space to diagram]] shows how the model matrices connect in a block representation. [[Control Theory Exam Study Guide#6. Observer Design|Luenberger observer design]] uses a related residual correction with gain chosen through observer pole placement. [[PLC_Lab_Filters_Complete_Guide|The PLC digital-filter lab]] shows fixed-coefficient signal smoothing, which has a similar recursion in the special case of a scalar state with a constant gain. Use the [[Extended Kalman Filter]] for locally linearizable nonlinear models.

Sources — [[AI Course Sources#Project and lab|EKF.pdf]], pp. 1–7, and [[AI Course Sources#Project and lab|Kalman Gain intuition.pdf]], textbook pp. 87–89. [[Artificial Intelligence|AI course home]]
