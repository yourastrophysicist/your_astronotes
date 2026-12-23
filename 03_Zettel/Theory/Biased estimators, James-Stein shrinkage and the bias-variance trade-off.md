---
title: "Biased estimators, James-Stein shrinkage and the bias-variance trade-off"
type: zettel
created: 2026-11-16
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Biased estimators, James-Stein shrinkage and the bias-variance trade-off

> *Accepting a controlled bias can push the variance below the unbiased Cramér-Rao floor, which helps prediction tasks but breaks model comparison in physics.*

---

## Generalised Cramér-Rao bound for a biased estimator

Suppose an estimator $\hat\theta(\vec x)$ has a parameter-dependent bias $b(\theta)$, defined by

$$\langle\hat\theta\rangle = \theta + b(\theta).$$

In the proof of the one-parameter Cramér-Rao bound, the score function $u(\vec x) = \partial_\theta\ln\mathcal L(\vec x\mid\theta)$ satisfies $(u, \hat\theta - \langle\hat\theta\rangle) = \frac{\partial}{\partial\theta}\langle\hat\theta\rangle = 1 + b'(\theta)$. Substituting this into the Schwarz inequality gives the bound

$$\operatorname{var}(\hat\theta) \ge \frac{\left(1 + b'(\theta)\right)^2}{F_{\theta\theta}}, \qquad F_{\theta\theta} = \left\langle\left(\frac{\partial\ln\mathcal L}{\partial\theta}\right)^2\right\rangle.$$

- Because $b(\theta)$ can be negative or have a negative slope $b'(\theta) < 0$, the numerator $(1 + b'(\theta))^2$ can drop below $1$.
- A biased estimator can therefore achieve a smaller variance than any unbiased estimator.
- **James-Stein shrinkage** and regularised estimators exploit this effect by pulling estimates toward zero or toward a fiducial point.

## Physics parameter estimation against prediction

| Use case | Goal | Bias tolerance |
| :--- | :--- | :--- |
| Cosmological parameter estimation | Compare measured $\Omega_m$ or $\sigma_8$ with a physical theory, or combine independent experiments | Unbiased estimators preferred, because any bias acts as an uncontrolled systematic error |
| Machine learning and prediction | Shoot close to the target on a single held-out input (image classification, medical risk, regression forecasting) | Small shrinkage bias accepted when it cuts variance and improves out-of-sample accuracy |

- Subtracting a measured bias after the fact is rarely safe in precision cosmology because imperfect knowledge of the experiment and systematics propagates into the bias correction itself.

## Shrinkage as a Bayesian prior

In least-squares or linear regression, regularisation modifies the objective by adding a penalty term on the weights $w_j$, which is equivalent to maximum a posteriori estimation under a non-flat prior (see [[Homework 10 - LASSO and ridge regression as MAP estimates]] and [[Supervised regression basis models and regularization]]).

- **Ridge regression ($L_2$)** rescales weights smoothly toward zero and corresponds to a Gaussian prior on the parameters.
- **LASSO regression ($L_1$)** sets small weights strictly to zero and corresponds to a Laplace prior on the parameters.

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note** 2026-11-16 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 187 to 190
- [[Fisher information matrix and Cramer-Rao bound]]
- [[Statistical estimators, unbiasedness and the search for the best unbiased estimator]]
- [[Homework 10 - LASSO and ridge regression as MAP estimates]]
- [[Supervised regression basis models and regularization]]
