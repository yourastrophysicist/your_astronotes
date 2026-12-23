---
title: "Least squares for classification, one linear model per class and its sensitivity to outliers"
type: zettel
created: 2026-10-20
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - machine-learning
  - classification
  - linear-models
---

# Least squares for classification, one linear model per class and its sensitivity to outliers

> *The linear model of regression can classify. One linear function per class, targets coded as 1 for the true class and 0 elsewhere, weights from the same pseudo-inverse. It is analytic and controllable, but a few outliers can move the boundary badly.*

## The model
- Two classes $C_1$, $C_2$ in a plane $(x_1, x_2)$. The task is the hyperplane (a line in 2D) that separates them. Above a threshold a point belongs to $C_1$, otherwise to $C_2$.
- For $K$ classes, one linear model per class,

  $$y_k(\mathbf{x}) = \mathbf{w}_k^T \mathbf{x} + w_{k0}, \qquad k = 1, \dots, K$$

  grouped as $\mathbf{y}(\mathbf{x}) = \tilde{\mathbf{W}}^T \tilde{\mathbf{x}}$, with $\tilde{\mathbf{x}} = (1, \mathbf{x}^T)^T$ absorbing the bias. $\tilde{\mathbf{W}}$ is $(D+1) \times K$.
- A point goes to the class with the largest $y_k(\mathbf{x})$.

## The weights
- Targets $\mathbf{t}_n$ in "one hot" coding, collected in the $N \times K$ matrix $\mathbf{T}$, inputs in the $N \times (D+1)$ matrix $\tilde{\mathbf{X}}$. The sum of squares

  $$E_D(\tilde{\mathbf{W}}) = \tfrac12\, \mathrm{Tr}\!\left\{(\tilde{\mathbf{X}}\tilde{\mathbf{W}} - \mathbf{T})^T(\tilde{\mathbf{X}}\tilde{\mathbf{W}} - \mathbf{T})\right\}$$

  is minimised by setting the derivative to zero, exactly as for regression,

  $$\tilde{\mathbf{W}} = (\tilde{\mathbf{X}}^T\tilde{\mathbf{X}})^{-1}\tilde{\mathbf{X}}^T \mathbf{T} = \tilde{\mathbf{X}}^\dagger \mathbf{T}$$

  with $\tilde{\mathbf{X}}^\dagger$ the Moore-Penrose pseudo-inverse, the inverse for a square matrix and its generalisation for a rectangular one ([[Maximum likelihood with Gaussian noise gives least squares and the Moore-Penrose pseudo-inverse]]).
- **A linear constraint survives.** If every target obeys $\mathbf{a}^T\mathbf{t}_n + b = 0$ for some $\mathbf{a}$ and $b$, every prediction obeys $\mathbf{a}^T\mathbf{y}(\mathbf{x}) + b = 0$ too. With one hot targets the outputs sum to 1, but they are not probabilities, since they can leave the interval $[0, 1]$ (Bishop, section 4.1.3).

## Why it is worth knowing
- Zingales: "If you handle linear models very well, you have the basics to apply even more complex models." Linear models are controllable and their solution is known exactly.
- **Ariel Data Challenge.** Teams from industry and academia had to separate stellar activity from photometric light curves. A company came second using only linear models.
- "Astrophysics data sets are never that complex. They look complex, but the sophisticated part is the model and the ideas." A linear model is the baseline any later model has to beat, also for the Kepler planet search of Module 2.
- With a smart change of coordinates, even problems that look non-linear can be solved by a linear model ([[Linear basis function models, linear in the weights and not in the input]]).

## The weakness
- The squared error punishes points that lie far on the correct side as much as wrong ones, so a group of **outliers** drags the boundary and can misclassify points that were easy (slide 43).
- **Logistic regression** is more robust (not explained in class). **Fisher's discriminant** is the remedy shown next ([[Fisher linear discriminant, between-class separation over within-class scatter]]).

---

## Wikipedia definitions

- **Linear classifier**. A classifier that decides from the value of a linear combination of the features. ([Wikipedia](https://en.wikipedia.org/wiki/Linear_classifier))
- **One-hot**. A coding of a category as a vector with a single 1 and all other entries 0. ([Wikipedia](https://en.wikipedia.org/wiki/One-hot))
- **Logistic regression**. A model of the probability of a class as the logistic function of a linear combination of the features. ([Wikipedia](https://en.wikipedia.org/wiki/Logistic_regression))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-20 Computational Astrophysics, Lecture 06
- **Prof source**: POD_CA26_Lecture2_Machine_Learning.pdf, slides 39 to 43
- [[Supervised, unsupervised, self-supervised and reinforcement learning, and anomaly detection]]
- [[Decision trees for transit vetting, Gini impurity, greedy splits and overfitting]]
