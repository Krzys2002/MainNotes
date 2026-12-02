---
tags:
  - ai
  - machine-learning
---

# K-Nearest Neighbors

K-nearest neighbors (k-NN) is a supervised method that predicts from the $k$ labeled training examples closest to a query. It stores the training data or builds a neighbor index, and much of its computation occurs at prediction time.

1. Choose a distance measure and scale features where units or ranges would distort distances.
2. Find the $k$ nearest labeled training points.
3. For classification, take a plurality vote. For regression, use a mean or median of their target values. Optionally weight closer neighbors more heavily and specify how ties and exact matches are handled.

For a classification query with neighbor labels A, A, B, unweighted 3-NN predicts A. For a regression query with targets 10, 12, 14, the unweighted mean is 12. A new sensor variable measured in millivolts can dominate Euclidean distance unless feature scale reflects its intended contribution. [[Analog Scaling]] provides a related example of converting raw values to engineering units before interpretation.

Small $k$ can preserve local structure and is sensitive to individual noisy points. Larger $k$ usually smooths decision boundaries, decreasing variance and increasing bias. Tune $k$, scaling, distance, and weighting using [[Model Evaluation and Validation]]. A brute-force query compares the query with all stored examples, and distances can become less informative in high-dimensional spaces.

Compare [[K-Means Clustering]], which also uses distance but estimates unlabeled cluster centroids. [[Machine Learning Fundamentals]] places k-NN among nonparametric supervised methods.

Source — [[AI Course Sources#Lectures|Lecture 6]], slides 15–19. [[Artificial Intelligence|AI course home]]
