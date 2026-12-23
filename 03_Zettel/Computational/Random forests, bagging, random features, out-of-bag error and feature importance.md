---
title: "Random forests, bagging, random features, out-of-bag error and feature importance"
type: zettel
created: 2026-10-20
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - machine-learning
  - classification
  - random-forest
---

# Random forests, bagging, random features, out-of-bag error and feature importance

> *"Decision trees alone are weak, together they are very strong." A random forest trains many trees, each on a random resample of the data and with a random subset of features at each split, and takes the majority vote. The rows left out give a free validation, and the forest ranks the features.*

## The recipe
1. Draw a **bootstrap sample**, $N$ rows taken with replacement from the $N$ training rows.
2. Grow a tree on it. At each split search only a **random subset of the features** (`mtry`, `max_features`). This decorrelates the trees.
3. Repeat, for example up to 1,000 trees.
4. **Predict** by majority vote (classification) or by the mean (regression). If two trees out of three say planet, the forest says planet.

- The name says it, a forest is made of trees. Bagging is bootstrap aggregating.
- Trees were not much developed in the 1980s. Random forests brought them back.

## Out-of-bag error
- A bootstrap sample holds on average a fraction $1 - (1 - 1/N)^N \to 1 - 1/e \approx 63.2\%$ of the distinct rows. The other 36.8% are **out of bag** for that tree.
- Each row is predicted only by the trees that did not see it. The resulting **out-of-bag error** falls and levels off as trees are added, and is used to choose the hyperparameters (number of trees, depth, leaves per node).
- It is a diagnostic, not a replacement for a test set (slide 66).

## Feature importance
- Example features for a transit candidate. Transit depth, centroid shift, period, TESS magnitude, and a fifth one not audible.
- Since every tree sees random features, the forest can measure which features carry the prediction. Important features appear earlier (higher) in the trees.
- For transits he expects **depth and period** to come first. A repeating event of fixed depth defines a period, and that already makes a planet candidate.
- A lighter model can then use only the most important features.
- **Caution (slides).** Permutation importance shuffles one feature in held-out data. Correlated features share the signal, and importance is not causality.

## In practice
- Scikit-learn `RandomForestClassifier`, with `GridSearchCV` over `n_estimators` and `max_leaf_nodes` in the course notebook (on the course Google Drive).
- The spread of the tree votes is not a calibrated uncertainty (slide 64).
- **Boosting** (XGBoost) is the other way to combine trees, one after another, each correcting the previous (slides only).

---

## Wikipedia definitions

- **Random forest**. An ensemble of decision trees trained on bootstrap samples with random feature selection, predicting by vote or average. ([Wikipedia](https://en.wikipedia.org/wiki/Random_forest))
- **Bootstrap aggregating (bagging)**. Training copies of a model on bootstrap resamples of the data and combining them to reduce variance. ([Wikipedia](https://en.wikipedia.org/wiki/Bootstrap_aggregating))
- **Out-of-bag error**. The prediction error of a bagged model measured on the samples each member did not see in training. ([Wikipedia](https://en.wikipedia.org/wiki/Out-of-bag_error))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-20 Computational Astrophysics, Lecture 06
- **Prof source**: POD_CA26_Lecture2_Machine_Learning.pdf, slides 60 to 70
- [[Decision trees for transit vetting, Gini impurity, greedy splits and overfitting]]
- [[Gradient descent, stochastic gradient descent and the learning rate as a hyperparameter]] (parameters against hyperparameters, the number of trees is one)
- For the course project, a forest on TESS or Kepler features with a linear model as the baseline ([[Least squares for classification, one linear model per class and its sensitivity to outliers]])
