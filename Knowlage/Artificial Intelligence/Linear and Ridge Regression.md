---
tags:
  - ai
  - machine-learning
---

# Linear and Ridge Regression

Linear regression predicts a numerical target with $\hat y_i=b+x_i^\top w$. With a design matrix $X$ that includes an intercept column, ordinary least squares minimizes $\|y-X\beta\|_2^2$ and satisfies $X^\top X\hat\beta=X^\top y$. When $X$ has full column rank the solution is unique. QR or SVD can solve the problem without explicitly inverting $X^\top X$.

## Ridge regression

Ridge adds an $L_2$ penalty to the fitted weights.

$$
\min_{b,w}\ \sum_i (y_i-b-x_i^\top w)^2+\lambda\|w\|_2^2.
$$

The intercept is usually left unpenalized. For centered predictors and targets, the slope equation is $(X^\top X+\lambda I)\hat w=X^\top y$. Larger $\lambda$ shrinks coefficients, which can stabilize fits with correlated features or high variance. Scale predictors as part of the training pipeline so a common penalty has comparable meaning across features. Select $\lambda$ using [[Model Evaluation and Validation]].

For centered observations $(x,y)=(-1,-2),(0,0),(1,2)$, one slope has $X^\top X=2$ and $X^\top y=4$. Ordinary least squares gives $w=2$. With $\lambda=2$ and the objective above, ridge gives $w=1$.

## Robust loss and feature choice

Squared loss gives large residuals rapidly increasing influence. Least absolute deviations uses $|e|$. Huber loss is quadratic for small residuals and grows linearly beyond a threshold. Ridge penalizes coefficients, while robust losses reduce sensitivity to unusually large residuals.

A model may be linear in its coefficients with nonlinear features such as $x^2$, $\sin x$, or feature interactions. For example, $b+w_1x+w_2x^2$ is linear in fitted coefficients and describes a curved relation in the original input. The same idea extends the input-space boundary of [[Logistic Regression]].

A two-point fit resembles the affine conversion in [[Analog Scaling]]. In a regression task, coefficients are estimated from data and checked against independent examples. Compare task families in [[Machine Learning Fundamentals]].

Source — [[AI Course Sources#Lectures|Lecture 7]], slides 2–9 and 25–28. The slides designate portions as board work. The equations and worked example reconstruct the listed topics.

[[Artificial Intelligence|AI course home]]
