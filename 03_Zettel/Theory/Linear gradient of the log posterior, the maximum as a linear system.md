---
layout: "default"
title: "Linear gradient of the log posterior, the maximum as a linear system"
---
# Linear gradient of the log posterior, the maximum as a linear system

The best fit is where the gradient of the log posterior vanishes. In general that is a hard nonlinear system. The simplest case, for any number of parameters, is a gradient that is linear in the parameters. Then the maximum is a linear system and the error bars are exact.

## The general problem

With $L(\boldsymbol{x}) = \ln P(\boldsymbol{x} \mid \boldsymbol{d})$ and parameters $\boldsymbol{x} = (x_1, \dots, x_n)$,

$$\nabla L(\boldsymbol{x}_0) = \boldsymbol{0}, \qquad \nabla\nabla L\,\big|_{\boldsymbol{x}_0} \text{ negative definite}.$$

The frequentist solves the same equation with the log likelihood. For a nonlinear model in many parameters, "99.99% of the cases in practice" according to Prof. Liguori, this is very hard, analytically and numerically.

## The linear case

$$\nabla L = A\boldsymbol{x} + \boldsymbol{c}, \qquad A\boldsymbol{x}_0 + \boldsymbol{c} = \boldsymbol{0} \;\Rightarrow\; \boldsymbol{x}_0 = -A^{-1}\boldsymbol{c}.$$

$A$ is a constant $n \times n$ matrix and $\boldsymbol{c}$ a constant vector.

## Error bars are exact

The Hessian is $\nabla\nabla L = A$, constant everywhere. All third and higher derivatives vanish, so the second order Taylor expansion around $\boldsymbol{x}_0$ is exact,

$$L(\boldsymbol{x}) = L(\boldsymbol{x}_0) + \tfrac{1}{2}(\boldsymbol{x} - \boldsymbol{x}_0)^T A\,(\boldsymbol{x} - \boldsymbol{x}_0).$$

The posterior is exactly a multivariate Gaussian with precision $-A$ and covariance

$$\Sigma = -A^{-1}, \qquad \sigma_i = \sqrt{\Sigma_{ii}} \quad \text{(68\%, marginalised over the others)}.$$

Elsewhere the same formula is the Laplace approximation ([[Laplace quadratic approximation of the posterior]]). Here it is not an approximation.

## The cost

Solving a general dense system by Gaussian elimination takes of order $n^3$ operations. For $n$ from thousands to $10^5$ this becomes very slow, even on supercomputers. So even the simplest case can hit a wall when the number of parameters explodes.

How many parameters in practice (lecture example). About 6 for $\Lambda$CDM, about 10 with modified gravity or neutrino masses, and about 100 more for instrument noise and foregrounds. A hundred is quick if the model is linear, which it usually is not.

## When it happens

The gradient is linear exactly in the Gaussian linear model with a flat (or Gaussian) prior: Gaussian likelihood, covariance independent of the parameters, mean linear in them. See [[Gaussian linear model, when a Gaussian likelihood gives a Gaussian posterior]]. Then the Hessian is $A = -A_{\text{d}}^T C^{-1} A_{\text{d}}$ with $A_{\text{d}}$ the design matrix, and $\Sigma = (A_{\text{d}}^T C^{-1} A_{\text{d}})^{-1}$ (my own link between the two notations).

## Wikipedia definition

- **Gaussian elimination**. Solves a linear system by row operations, with of order $n^3$ arithmetic operations for an $n \times n$ matrix. ([Wikipedia](https://en.wikipedia.org/wiki/Gaussian_elimination))

> Definition paraphrased from Wikipedia (CC BY-SA).

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Hessian of the log posterior and the parameter covariance matrix]]
- [[From maximum posterior to chi-square minimisation to least squares fitting]]
- [[Classification of posterior maximisation problems, from linear algebra to Monte Carlo]]
- [[Marginal of a multivariate Gaussian derived from the blocks of the precision matrix]]
- Source lecture note 2026-10-14 - Astro-Statistics and Cosmology, part 2

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 90 to 91 and notes_liguori_astrostatistics.pdf, Chapter 3
