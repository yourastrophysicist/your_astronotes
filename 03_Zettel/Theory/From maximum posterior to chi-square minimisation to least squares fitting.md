---
layout: "default"
title: "From maximum posterior to chi-square minimisation to least squares fitting"
---
# From maximum posterior to chi-square minimisation to least squares fitting

Least squares is the last step of a ladder. Each step needs one more assumption, and it is worth knowing which assumption buys which step.

## The ladder

| Step | Assumptions | What you do |
|---|---|---|
| Maximum posterior (MAP) | any likelihood and prior | solve $\nabla \ln P = \boldsymbol{0}$ |
| Chi-square minimisation | Gaussian noise, $C$ independent of the parameters, flat prior | minimise $\chi^2(\boldsymbol\theta)$ |
| Least squares fitting | all the above, and $\boldsymbol\mu(\boldsymbol\theta) = A\boldsymbol\theta + \boldsymbol{b}$ | solve a linear system |

## Step 1 to step 2

With a flat prior the posterior has the algebraic form of the likelihood,

$$P(\boldsymbol\theta \mid \boldsymbol{d}) \propto \exp\left[-\tfrac{1}{2}\left(\boldsymbol{d} - \boldsymbol\mu(\boldsymbol\theta)\right)^T C^{-1}\left(\boldsymbol{d} - \boldsymbol\mu(\boldsymbol\theta)\right)\right].$$

If $C$ does not depend on $\boldsymbol\theta$, the normalisation $\det C$ is a constant, and maximising the posterior is minimising

$$\chi^2(\boldsymbol\theta) = \left(\boldsymbol{d} - \boldsymbol\mu(\boldsymbol\theta)\right)^T C^{-1}\left(\boldsymbol{d} - \boldsymbol\mu(\boldsymbol\theta)\right), \qquad -2\ln P = \chi^2 + \text{const}.$$

This does not need the mean to be linear. The contours of $\chi^2$ are the error ellipsoids.

## Independent data, the beginner chi-square

If the measurements are statistically independent, $C$ is diagonal and the likelihood factorises ([[Factorised likelihood for independent measurements]]),

$$\mathcal{L}_i(d_i \mid \boldsymbol\theta) = \frac{1}{\sigma_i\sqrt{2\pi}}\exp\left[-\frac{(d_i - \mu_i(\boldsymbol\theta))^2}{2\sigma_i^2}\right], \qquad \chi^2 = \sum_{i=1}^{n}\frac{(d_i - \mu_i(\boldsymbol\theta))^2}{\sigma_i^2}.$$

Prof. Liguori called it "a very, very common formula which people typically start using before knowing what it means". The $\sigma_i$ must not depend on the parameters. For a constant model $\mu_i = \mu$ it gives the inverse variance weighted mean ([[Inverse variance weighted mean for measurements with different errors]]).

## Step 2 to step 3

If $\boldsymbol\mu = A\boldsymbol\theta + \boldsymbol{b}$, the chi-square is quadratic in $\boldsymbol\theta$ and its gradient is linear,

$$\nabla_\theta \chi^2 = -2A^T C^{-1}(\boldsymbol{d} - \boldsymbol{b} - A\boldsymbol\theta) = \boldsymbol{0} \;\Rightarrow\; \hat{\boldsymbol\theta} = (A^T C^{-1} A)^{-1} A^T C^{-1}(\boldsymbol{d} - \boldsymbol{b}).$$

This is linear least squares, "the one you use to fit the line to the points", and also polynomial fits, since they are linear in the coefficients. The posterior is exactly Gaussian with $\Sigma_\theta = (A^T C^{-1} A)^{-1}$ ([[Linear gradient of the log posterior, the maximum as a linear system]]). The gradient and the solution are my own steps, not written in class.

## Why squares

Minimising the squared distance from the line is not a choice of taste. It is the log of a Gaussian likelihood. With Poisson counts or outliers the sum of squares is the wrong objective ([[Poisson likelihood for a Gaussian peak on a flat background]]).

## In practice

The covariance is often independent of the parameters. A mean linear in the parameters almost never happens in cosmology, where the predictions come from gravitational collapse in general relativity and radiative processes. Then step 2 is a nonlinear minimisation, see [[Classification of posterior maximisation problems, from linear algebra to Monte Carlo]].

## Wikipedia definition

- **Least squares**. Fitting by minimising the sum of the squared residuals. With normally distributed errors the least squares estimate is the maximum likelihood estimate. ([Wikipedia](https://en.wikipedia.org/wiki/Least_squares))

> Definition paraphrased from Wikipedia (CC BY-SA).

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Gaussian linear model, when a Gaussian likelihood gives a Gaussian posterior]]
- [[Flat priors and the equivalence with maximum likelihood]]
- [[Maximum likelihood versus maximum a posteriori estimation]]
- [[Generalized least squares and correlated measurement errors]]
- [[Weighted least squares]]
- [[Linear least squares]]
- [[Goodness of fit and chi-squared]]
- [[Maximum likelihood with Gaussian noise gives least squares and the Moore-Penrose pseudo-inverse]]
- Source lecture note 2026-10-14 - Astro-Statistics and Cosmology, part 2

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 90 to 91 and notes_liguori_astrostatistics.pdf, Chapter 3
