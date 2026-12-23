---
title: "Gradient descent, stochastic gradient descent and the learning rate as a hyperparameter"
type: zettel
created: 2026-10-13
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - machine-learning
  - optimisation
  - gradient-descent
---

# Gradient descent, stochastic gradient descent and the learning rate as a hyperparameter

> *When the minimum of the loss has no closed form, the weights are moved step by step against the gradient. The size of the step is the learning rate, fixed before training.*

## Why iterate

- For least squares with a linear model the derivative can be set to zero analytically ([[Maximum likelihood with Gaussian noise gives least squares and the Moore-Penrose pseudo-inverse]]).
- In general the loss is a surface in a space of many dimensions with many **local minima**. The target is the **global minimum**, which gives the optimal weights.
- "If we always had the analytical derivative, industry would not waste so much energy and water."

## The update rule

Start from random weights $\mathbf{w}^{(0)}$. At iteration $\tau$,

$$\mathbf{w}^{(\tau+1)} = \mathbf{w}^{(\tau)} - \eta\, \nabla E\!\left(\mathbf{w}^{(\tau)}\right)$$

- $\nabla E$ points uphill, so the minus sign moves the weights downhill.
- $\eta$ is the **learning rate**.
- The loss is recorded at each iteration. It should decrease, and training stops when its value is satisfactory or after a fixed number of iterations.

## Two versions

| | gradient descent | stochastic gradient descent |
| :--- | :--- | :--- |
| data per step | the whole data set | one point or a random subset |
| cost per step | high | low |
| path | smooth | noisy |
| suited to | small data sets, convex losses | large data sets, non-convex losses, online learning |

For the sum of squares the gradient of one term is analytical, so one stochastic step is

$$\mathbf{w}^{(\tau+1)} = \mathbf{w}^{(\tau)} + \eta \left(t_n - \mathbf{w}^{(\tau)T} \boldsymbol{\phi}_n\right)\boldsymbol{\phi}_n$$

## Learning rate

- **Too large.** The weights reach the neighbourhood of the solution and oscillate around it, or diverge.
- **Too small.** Convergence is slow and the weights can stay in a poor local minimum (my addition).
- **Dynamic.** Large at the start, where the loss is steep, and smaller near the solution to follow its finer details. Libraries provide schedulers for this.

## Parameters and hyperparameters

| | parameters | hyperparameters |
| :--- | :--- | :--- |
| what | the weights $\mathbf{w}$ | settings of the model and of the training |
| set by | the optimiser, during training | the user, before training |
| examples | $w_0, \dots, w_{M-1}$ | learning rate, number of layers, number of trees of a random forest, choice of the loss function |

## What to keep

- Gradient methods guarantee only a local minimum. For least squares the loss is convex, so there is a single minimum.
- The noise of the stochastic version helps to leave shallow local minima (my addition).
- **Adam** is a widely used optimiser that adapts the step for each weight from running averages of the gradient and of its square. The rule above is plain gradient descent, the base on which Adam is built.
- In neural networks the gradient is computed by backpropagation ([[Deep neural networks and backpropagation for astronomical spectra]]).

---

## Wikipedia definitions

- **Gradient descent**. A first-order iterative method that minimises a differentiable function by stepping against its gradient. ([Wikipedia](https://en.wikipedia.org/wiki/Gradient_descent))
- **Stochastic gradient descent**. Gradient descent in which the gradient is estimated from a random subset of the data at each step. ([Wikipedia](https://en.wikipedia.org/wiki/Stochastic_gradient_descent))
- **Learning rate**. The tuning parameter that sets the step size at each iteration of an optimisation. ([Wikipedia](https://en.wikipedia.org/wiki/Learning_rate))
- **Hyperparameter**. A parameter whose value controls the learning process and is set before training. ([Wikipedia](https://en.wikipedia.org/wiki/Hyperparameter_(machine_learning)))
- **Loss function**. A function that maps the outcome of a model to a number representing its cost, to be minimised. ([Wikipedia](https://en.wikipedia.org/wiki/Loss_function))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-13 Computational Astrophysics, Lecture 04
- **Prof source**: POD_CA26_Lecture2_Machine_Learning.pdf, slides 31 to 37
- [[Linear regression in PyTorch, module, loss, optimiser and training loop]]
- [[Supervised regression basis models and regularization]]
- [[Laplace quadratic approximation of the posterior]]
- **Verify**. In class the update rule was introduced under the name of the Adam optimiser. Check the slide, and the plot that shows the effect of the learning rate.
