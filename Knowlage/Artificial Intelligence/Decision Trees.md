---
tags:
  - ai
  - machine-learning
---

# Decision Trees

A decision tree predicts by applying a feature test at each internal node and returning a class or numerical estimate at a leaf. It is a piecewise constant model. Prediction work grows with the depth of the route taken through the tree. A balanced tree can provide logarithmic depth in the number of leaves.

## Entropy and information gain

Given class fractions $p_c$, classification entropy in bits is $H(S)=-\sum_c p_c\log_2 p_c$, with $0\log 0=0$. A balanced binary set has entropy 1 and a pure subset has entropy 0. Information gain from attribute $A$ is the parent entropy minus the weighted average of child entropies.

$$
\operatorname{IG}(S,A)=H(S)-\sum_v\frac{|S_v|}{|S|}H(S_v).
$$

ID3 greedily chooses the categorical attribute with largest information gain and recurses on the resulting subsets using the remaining attributes. A pure subset becomes a leaf. If no useful split remains, a classification leaf can predict the majority label. Continuous features can be split by thresholds in tree methods that support them. Regression trees use a numerical loss such as squared error reduction.

## Worked lecture examples

- **Color labels.** Begin with five of each color, so $H=1$. A split leaves six examples with proportions $5/6$ and $1/6$ and four pure examples. Its weighted entropy is $0.6(0.650)+0.4(0)=0.390$, for information gain $0.610$ bits. A split into two equally sized groups that each have proportions $2/5$ and $3/5$ gains approximately $0.029$ bits.
- **Profit classification.** The slide tree splits first on product age. New products predict up, old products predict down, and midlife products split on competition. For the midlife branch, competition present predicts down and competition absent predicts up.

Trees can be interpretable when small, can handle mixed feature types with appropriate handling, and can overfit by splitting into tiny groups. Validate depth, minimum leaf size, or pruning with [[Model Evaluation and Validation]]. A learned split can resemble the explicit rules in [[Analog Threshold Classification]]. The decision trees here predict targets, while [[Decision Networks and Value of Information]] evaluates choices using probabilities and utilities.

Source — [[AI Course Sources#Lectures|Lecture 6]], slides 24–34. [[Artificial Intelligence|AI course home]]
