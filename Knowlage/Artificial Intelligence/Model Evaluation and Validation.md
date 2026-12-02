---
tags:
  - ai
  - machine-learning
---

# Model Evaluation and Validation

Choose metrics from the decision the model supports and estimate performance using data held out from fitting. A training loss can be convenient for optimization while a different metric captures what matters at deployment.

## Regression metrics

For residuals $e_i=y_i-\hat y_i$, the Manhattan, Euclidean, and maximum norms are $\sum_i|e_i|$, $\sqrt{\sum_i e_i^2}$, and $\max_i|e_i|$. Per-example summaries include MAE $=\frac1n\sum_i|e_i|$, RMSE $=\sqrt{\frac1n\sum_i e_i^2}$, and median absolute error. MAE and RMSE have the target's units. RMSE emphasizes large errors. The median describes a typical error and can hide a costly tail, which can be reported with a percentile or maximum. These choices apply to regression and to state estimates such as [[EKF - Pendulum Angle Example]].

## Classification metrics

| Actual class | Predicted positive | Predicted negative |
| --- | --- | --- |
| Positive | True positive (TP) | False negative (FN) |
| Negative | False positive (FP) | True negative (TN) |

- Accuracy is $(TP+TN)/(TP+TN+FP+FN)$.
- Precision is $TP/(TP+FP)$. It answers how often a positive prediction is correct.
- Recall is $TP/(TP+FN)$. It answers how many actual positives were found.
- $F_1$ is the harmonic mean of precision and recall, equal to $2TP/(2TP+FP+FN)$ when defined. For multiclass models, state how scores are averaged.
- Cross-entropy evaluates predicted probabilities. See the loss in [[Logistic Regression]].

Predicting “negative” for all 1,000 cases when only 10 are positive yields 99% accuracy and 0% recall. For a metric with a zero denominator, state the reporting convention. For a decision where misses and false alarms have different costs, use the [[Decision Theory and Expected Utility|expected utility]] of each decision rule.

## Bias, variance, and validation

Bias describes systematic error. Variance describes how much fitted predictions change across training samples. Under the usual squared-error decomposition, expected prediction error includes squared bias, variance, and irreducible noise. High-capacity models can fit training noise and lose accuracy on new data. [[K-Nearest Neighbors]], [[Decision Trees]], and [[Linear and Ridge Regression]] show how choices such as $k$, depth, and regularization change that trade-off.

1. Fit model parameters and preprocessing on training data.
2. Select hyperparameters, features, and decision thresholds with validation data. Example train/validation/test proportions are 80/10/10 and 70/20/10.
3. Evaluate the selected model on the held-out test set after model selection.
4. For $k$-fold cross-validation, fit $k$ times, using a different validation fold each time. Leave-one-out uses one example per validation fold. Report the aggregate and, where useful, variability across folds.

Stratify an independent classification split when rare classes need representation. Keep observations from the same person, device, or run together when deployment requires generalization to new groups. For forecasting, train on earlier periods and validate on later periods. When using cross-validation, fit scaling and other preprocessing independently inside each training fold.

Source — [[AI Course Sources#Lectures|Lecture 6]], slides 3–14, and [[AI Course Sources#Lectures|Lecture 7]], slides 8–16. [[Artificial Intelligence|AI course home]]
