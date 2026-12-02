---
tags:
  - ai
  - machine-learning
---

# Machine Learning Fundamentals

A system learns when experience changes its model or behavior in a way that improves expected performance on a defined task. Improvements should generalize to relevant future examples. Learning can help when examples are easier to provide than rules, when large datasets contain implicit patterns, or when operating conditions change. A learning component can improve recognition, prediction, planning, or control within an [[Intelligent Agents and Task Environments|agent]].

## What is learned?

| Task | Output | Course example |
| --- | --- | --- |
| Classification | Class or class probabilities | Spam detection, terrain type, semantic segmentation |
| Regression | Numerical target | Friction, age, or house price |
| Dimensionality reduction | Lower-dimensional representation | Compression and visualization of similarities |
| Clustering | Groups defined by structure or similarity | [[K-Means Clustering]] |
| Generative modeling | New data sampled or produced from a learned model | Text or image generation from context |

The hand-written rules in [[Analog Threshold Classification]] produce categories based on engineered thresholds. A classifier trained on labeled sensor readings can instead learn where those boundaries should lie.

## Where does the training signal come from?

| Setting | Training signal or objective |
| --- | --- |
| Supervised | Labeled input–target pairs, with generalization assessed on unseen examples |
| Unsupervised | Structure within unlabeled data, such as clusters or representations |
| Semi-supervised | A smaller labeled set combined with a larger unlabeled set |
| Self-supervised | Targets constructed from the data itself, such as a masked word or clean input before artificial corruption |
| Reinforcement learning | Rewards from interactions with an environment, often delayed across actions |
| Transfer learning | Information from a source task or dataset reused on a related target |
| Continual learning | Adaptation across incoming tasks or conditions while retaining useful prior capabilities |

Transfer and continual learning describe how training is organized and can overlap with supervised, self-supervised, or reinforcement learning. A [[Sequential Decisions and MDPs|Markov decision process]] supplies a model for sequential rewards when the current state is sufficient.

## Parametric and nonparametric methods

A parametric model has a fixed parameterization after its architecture or feature set is chosen. It fits parameters by optimizing a loss. [[Linear and Ridge Regression]] and [[Logistic Regression]] are examples. A nonparametric method can have model complexity or stored information that grows with data. [[K-Nearest Neighbors]] retains examples, and [[Decision Trees]] can grow to represent more partitions. Both families rely on assumptions, such as feature geometry, model structure, or the choice of split criteria.

Check predictions with [[Model Evaluation and Validation]]. Use the task type, inputs, targets, and test procedure to make an [[AI Course Project|AI project]] specific enough to evaluate.

Source — [[AI Course Sources#Lectures|Lecture 5]], slides 5–38. [[Artificial Intelligence|AI course home]]
