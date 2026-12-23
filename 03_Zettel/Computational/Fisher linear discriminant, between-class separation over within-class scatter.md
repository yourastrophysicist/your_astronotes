---
title: "Fisher linear discriminant, between-class separation over within-class scatter"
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

# Fisher linear discriminant, between-class separation over within-class scatter

> *Project the data onto one direction $\mathbf{w}$ and choose it so that the projected class means are far apart while each class stays narrow. The answer is analytic, $\mathbf{w} \propto \mathbf{S}_W^{-1}(\mathbf{m}_2 - \mathbf{m}_1)$.*

## Setup
- Two classes, $N_1$ points in $C_1$ and $N_2$ in $C_2$, projected to one dimension, $y = \mathbf{w}^T\mathbf{x}$. A point with $y \geq -w_0$ goes to $C_1$, otherwise to $C_2$. It generalises to $K$ classes.
- Class means, $\mathbf{m}_k = \frac{1}{N_k}\sum_{n \in C_k} \mathbf{x}_n$, projected to $m_k = \mathbf{w}^T\mathbf{m}_k$.

## First try, separate the means only
- Maximise $m_2 - m_1 = \mathbf{w}^T(\mathbf{m}_2 - \mathbf{m}_1)$.
- The trivial answer is $\lvert\mathbf{w}\rvert \to \infty$, so $\mathbf{w}$ is fixed to unit length. Then $\mathbf{w} \propto \mathbf{m}_2 - \mathbf{m}_1$.
- This still fails when the classes are elongated (non-diagonal covariance), because the projections of the two classes overlap a lot (slide figure). Changing the projection plane can separate them much better.

## Fisher's criterion
- Within-class scatter of the projected class $k$, $s_k^2 = \sum_{n \in C_k}(y_n - m_k)^2$, the square of about one standard deviation of the projected distribution. Total within-class scatter $s_1^2 + s_2^2$.
- Maximise the separation of the means and minimise the scatter at the same time,

  $$J(\mathbf{w}) = \frac{(m_2 - m_1)^2}{s_1^2 + s_2^2} = \frac{\mathbf{w}^T\mathbf{S}_B\mathbf{w}}{\mathbf{w}^T\mathbf{S}_W\mathbf{w}}$$

  with the between-class matrix $\mathbf{S}_B = (\mathbf{m}_2 - \mathbf{m}_1)(\mathbf{m}_2 - \mathbf{m}_1)^T$ and the within-class matrix $\mathbf{S}_W = \sum_k \sum_{n \in C_k}(\mathbf{x}_n - \mathbf{m}_k)(\mathbf{x}_n - \mathbf{m}_k)^T$.
- No assumption on the geometry or distribution of the data.

## The solution (the step he skipped, my derivation)
Setting $\partial J/\partial \mathbf{w} = 0$ gives

$$(\mathbf{w}^T\mathbf{S}_B\mathbf{w})\,\mathbf{S}_W\mathbf{w} = (\mathbf{w}^T\mathbf{S}_W\mathbf{w})\,\mathbf{S}_B\mathbf{w}$$

The brackets are scalars, and $\mathbf{S}_B\mathbf{w} = (\mathbf{m}_2 - \mathbf{m}_1)\,[(\mathbf{m}_2 - \mathbf{m}_1)^T\mathbf{w}]$ always points along $\mathbf{m}_2 - \mathbf{m}_1$. Only the direction matters, so

$$\mathbf{w} \propto \mathbf{S}_W^{-1}(\mathbf{m}_2 - \mathbf{m}_1)$$

- $J$ does not change if $\mathbf{w}$ is multiplied by a constant, so the length is fixed by normalisation, for example $\lvert\mathbf{w}\rvert = 1$. "Just a mathematical trick, you just want the vector that defines the direction."
- If $\mathbf{S}_W$ is proportional to the identity, Fisher reduces to the first try, $\mathbf{w} \propto \mathbf{m}_2 - \mathbf{m}_1$.

## What to keep
- Strictly a **projection direction**, not yet a classifier. The threshold $w_0$ on $y$ still has to be chosen (slide 49).
- Fisher introduced the iris data set in the same 1936 paper ([[Iris dataset and the ML hello world]]), the flowers of the class demo.
- A linear model in PyTorch with cross entropy finds the same kind of boundaries numerically (see the lecture note).

---

## Wikipedia definitions

- **Linear discriminant analysis**. A method that finds the linear combination of features that best separates two or more classes, generalising Fisher's discriminant. ([Wikipedia](https://en.wikipedia.org/wiki/Linear_discriminant_analysis))
- **Scatter matrix**. A matrix that sums the outer products of the deviations of the points from their mean, proportional to the sample covariance. ([Wikipedia](https://en.wikipedia.org/wiki/Scatter_matrix))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-20 Computational Astrophysics, Lecture 06
- **Prof source**: POD_CA26_Lecture2_Machine_Learning.pdf, slides 44 to 49
- [[Least squares for classification, one linear model per class and its sensitivity to outliers]]
- [[Principal component analysis PCA]] (also a projection, but chosen for variance and blind to the labels)
