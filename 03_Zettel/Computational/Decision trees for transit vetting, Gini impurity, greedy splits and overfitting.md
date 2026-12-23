---
title: "Decision trees for transit vetting, Gini impurity, greedy splits and overfitting"
type: zettel
created: 2026-10-20
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - machine-learning
  - classification
  - decision-trees
---

# Decision trees for transit vetting, Gini impurity, greedy splits and overfitting

> *A decision tree is a nested if-then-else program learned from data. Each node asks one question about one feature, the leaves give the prediction. Splits are chosen to lower the Gini impurity, and depth must be limited or the tree memorises the training set.*

## Structure
- **Root node**, the first question. **Nodes**, further questions. **Branches**, the answers. **Leaves**, the terminal nodes that give the prediction.
- His opening example, "should you use emoji?". Root "are you under 20?", then "are you over 9?", and so on down to a leaf.
- As code it is a nested if-then-else.

## The vetting example (slides 51 to 55)
- Root, "centroid shift below 1.5 arcsec?". If no, false positive. If yes, "transit depth below 15 ppt?". If yes, candidate, if no, false positive.
- **ppt is parts per thousand**, so 15 ppt is a 1.5% depth (heard as "parts per trillion" in class). The slides say these thresholds are synthetic, not real vetting rules.
- From a table of features (shift, depth) and labels (candidate, false positive) the tree splits the parameter space into boxes, one class per box.

## Choosing a split, Gini impurity

$$G = 1 - \sum_{k} p_k^2$$

with $p_k$ the fraction of points of class $k$ in the node. Zero for a pure node, 0.5 at most for two classes.
- **His board case.** 75% in $C_1$, 25% in $C_2$, $G = 1 - 0.75^2 - 0.25^2 = 0.375$.
- **Slide case.** 5 candidates and 5 false positives, $G = 0.5$. A split into 5/1 ($G = 1 - (5/6)^2 - (1/6)^2 = 0.278$) and 0/4 ($G = 0$) gives the weighted impurity $\frac{6}{10}(0.278) + \frac{4}{10}(0) = 0.167$, a gain of 0.333.
- **Training.** Put all training objects at the root, try candidate thresholds for each feature, keep the split with the largest drop of impurity, repeat in each child. The search is **greedy**, each split is the best locally, which does not guarantee the best tree.

## Regression trees
- The same boxes can fit a curve. Each leaf predicts the mean of its points and the split lowers the mean squared error. The fit is a staircase, "boxy", finer with finer thresholds. A tree learns steps, not a law.

## Overfitting
- A tree deep enough gives each training point its own leaf. The goal is to generalise, so the depth is limited.
- Scikit-learn hyperparameters. `max_depth`, `min_samples_leaf`, `min_samples_split`, and `ccp_alpha` for cost-complexity pruning of branches. Chosen on a validation set or by cross-validation.
- A single tree is **unstable**. A small change in the data can give a very different tree, which is what random forests fix ([[Random forests, bagging, random features, out-of-bag error and feature importance]]).

## Trap
- In class the Gini impurity was called "the loss" to be minimised "with stochastic gradient descent". It cannot be. The impurity changes in jumps as a threshold crosses a data point, so it has no useful gradient. Trees are grown by the greedy search over thresholds described above (CART).

---

## Wikipedia definitions

- **Decision tree learning**. Building a tree of feature tests from data to predict a class or a value. ([Wikipedia](https://en.wikipedia.org/wiki/Decision_tree_learning))
- **Gini impurity**. The probability that a randomly chosen element of a node would be mislabelled if labelled at random by the class fractions of the node. ([Wikipedia](https://en.wikipedia.org/wiki/Decision_tree_learning#Gini_impurity))
- **Pruning**. Removing parts of a tree that add little predictive power, to reduce overfitting. ([Wikipedia](https://en.wikipedia.org/wiki/Decision_tree_pruning))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-20 Computational Astrophysics, Lecture 06
- **Prof source**: POD_CA26_Lecture2_Machine_Learning.pdf, slides 51 to 59
- [[Decision tree classifier]] (the Year 1 numerical methods version, with entropy and the iris tree)
- [[Transit false positive vetting and blending validation]] (what centroid shift and depth really test)
