---
tags:
  - ai
  - machine-learning
---

# Logistic Regression

Binary logistic regression models the probability of class 1. It makes the **log-odds** linear in chosen features.

$$
s(x)=b+w^\top x,\qquad
\log\frac{p(x)}{1-p(x)}=s(x),\qquad
p(x)=\frac{1}{1+e^{-s(x)}}.
$$

A raw linear probability can leave $[0,1]$. Exponentiation of a linear score ensures positivity and can exceed 1. The sigmoid maps real scores into $(0,1)$. With a $0.5$ threshold and equal misclassification costs, predict 1 when $s(x)\ge0$. At a different threshold $\tau$, the score boundary is $\log(\tau/(1-\tau))$. In the lecture's exam example, the feature is hours studied and the output is a probability of passing.

## Fitting by likelihood

For independent labeled examples $(x_i,y_i)$ with $y_i\in\{0,1\}$, the conditional likelihood is $\prod_i p_i^{y_i}(1-p_i)^{1-y_i}$. Maximizing it is equivalent to minimizing the binary cross-entropy, up to aggregation by sum or mean.

$$
-\sum_i \left[y_i\log p_i+(1-y_i)\log(1-p_i)\right].
$$

For an example with $y=1$ and $p=0.8$, the loss is $-\log(0.8)\approx0.223$. For $y=0$ at the same prediction it is $-\log(0.2)\approx1.609$. The likelihood equations generally require numerical optimization such as gradient descent or Newton–Raphson. Regularization can control large fitted coefficients. Nonlinear features can yield a curved boundary in the original input coordinates.

Select a decision threshold with [[Model Evaluation and Validation]] and consider the consequences of false positives and negatives with [[Decision Theory and Expected Utility]]. Compare [[Linear and Ridge Regression]], which predicts a numerical value directly and is normally fitted with a regression loss.

Source — [[AI Course Sources#Lectures|Lecture 7]], slides 17–28. [[Artificial Intelligence|AI course home]]
