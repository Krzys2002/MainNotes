---
tags:
  - ai
  - machine-learning
---

# K-Means Clustering

K-means partitions $n$ numeric observations into $k$ clusters by seeking to minimize the within-cluster sum of squares.

$$
\operatorname{WCSS}=\sum_{j=1}^{k}\sum_{x_i\in C_j}\|x_i-\mu_j\|_2^2.
$$

Lloyd's algorithm initializes $k$ centroids, assigns each observation to its nearest centroid, then recomputes each centroid as the mean of the assigned points. The assignment and update steps do not increase the objective. The procedure stops once assignments or centroids stabilize, or when an iteration limit is reached. Empty clusters need a defined reseeding or stopping rule.

The lecture compares **Forgy initialization**, which chooses $k$ observations as the initial centroids, with **random partition**, which assigns observations to random groups first. Means of random groups can bunch near the data center. Different starting centroids can lead to different solutions, so compare several runs using the same objective and data.

For points $1,2,8,9$ and starting centroids $1$ and $8$, the first assignment separates $\{1,2\}$ from $\{8,9\}$. The means become $1.5$ and $8.5$. The next assignment is unchanged, with WCSS $=4(0.5^2)=1$.

The geometry favors groups describable by Euclidean distance to a mean. Feature scale and outliers can change the result, and assigning more clusters typically lowers WCSS. [[Machine Learning Fundamentals]] treats clustering as unsupervised. [[K-Nearest Neighbors]] uses labeled examples to predict a target.

Source — [[AI Course Sources#Lectures|Lecture 6]], slides 20–23. [[Artificial Intelligence|AI course home]]
