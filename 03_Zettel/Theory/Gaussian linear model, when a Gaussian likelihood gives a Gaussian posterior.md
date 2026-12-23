---
layout: "default"
title: "Gaussian linear model, when a Gaussian likelihood gives a Gaussian posterior"
---
# Gaussian linear model, when a Gaussian likelihood gives a Gaussian posterior

Gaussian noise makes the likelihood a multivariate normal in the **data**. It does not make the posterior a multivariate normal in the **parameters**. That happens exactly in one special case, which Prof. Liguori calls the Gaussian linear model (GLM), and it is also the only case in which chi-square minimisation is the maximum likelihood estimate.

## Two places where the parameters can sit

$$\mathcal{L}(\boldsymbol{d} \mid \boldsymbol\theta) = \frac{1}{(2\pi)^{n/2}\sqrt{\det C(\boldsymbol\theta)}}\exp\left[-\frac{1}{2}\left(\boldsymbol{d} - \boldsymbol\mu(\boldsymbol\theta)\right)^T C^{-1}(\boldsymbol\theta)\left(\boldsymbol{d} - \boldsymbol\mu(\boldsymbol\theta)\right)\right].$$

The model can predict the mean $\boldsymbol\mu(\boldsymbol\theta)$, the covariance $C(\boldsymbol\theta)$, or both. The dimension of the Gaussian is the length of the data vector, 15 million for the CMB map of the lecture.

## Example of a non-Gaussian posterior

One datum $x$, known $\sigma$, and a mean that is nonlinear in the parameter, $\mu = \theta^2$.

$$p(\theta \mid x) \propto \exp\left[-\frac{(x - \theta^2)^2}{2\sigma^2}\right] = \exp\left[-\frac{\theta^4 - 2x\theta^2 + x^2}{2\sigma^2}\right].$$

As a function of $x$ this is a Gaussian. As a function of $\theta$ it is quartic in the exponent, with two symmetric maxima at $\theta = \pm\sqrt{x}$ for $x > 0$. It is not a Gaussian.

## The four conditions

1. **Gaussian noise**. The likelihood is multivariate normal in the data.
2. **Covariance independent of the parameters**. $C$ enters through $C^{-1}$ and $\det C$, so any dependence on $\boldsymbol\theta$ there is nonlinear. $C$ is only the noise covariance.
3. **Mean linear in the parameters**. $\boldsymbol\mu(\boldsymbol\theta) = A\boldsymbol\theta + \boldsymbol{b}$, with $A$ a fixed matrix (the design matrix) and $\boldsymbol{b}$ a fixed vector.
4. **Uniform prior**. A non-uniform prior can be non-Gaussian by itself. A Gaussian prior also keeps the posterior Gaussian, a point not made in class.

Under these conditions the exponent is quadratic in $\boldsymbol\theta$ and the posterior is a multivariate normal in the parameters.

## Posterior

Completing the square in $\boldsymbol\theta$ ([[Square completion formula for a quadratic form with a linear term]]),

$$p(\boldsymbol\theta \mid \boldsymbol{d}) = \mathcal{N}\left(\boldsymbol\theta \mid \hat{\boldsymbol\theta}, \Sigma_\theta\right), \qquad \hat{\boldsymbol\theta} = \left(A^T C^{-1} A\right)^{-1}A^T C^{-1}(\boldsymbol{d} - \boldsymbol{b}), \qquad \Sigma_\theta = \left(A^T C^{-1} A\right)^{-1}.$$

The Hessian of the log posterior is $-A^T C^{-1} A$ everywhere, not only at the maximum, so the Laplace approximation is exact ([[Laplace quadratic approximation of the posterior]]).

## Link with chi-square

$$-2\ln p(\boldsymbol\theta \mid \boldsymbol{d}) = \chi^2(\boldsymbol\theta) + \text{const}, \qquad \chi^2 = (\boldsymbol{d} - A\boldsymbol\theta - \boldsymbol{b})^T C^{-1}(\boldsymbol{d} - A\boldsymbol\theta - \boldsymbol{b}).$$

Maximising the posterior is minimising the chi-square. Statement from the lecture. Chi-square minimisation is the maximum likelihood or maximum posterior estimate only in the Gaussian linear model. In other cases one can still minimise a chi-square, but the result is not the maximum likelihood estimator.

My own breakdown of the cases, to check against the next lectures.

- If the noise is Gaussian and the mean is nonlinear, with $C$ fixed, minimising the chi-square is still maximum likelihood, but the posterior is not Gaussian and the error bars from the curvature are approximate.
- If $C$ depends on the parameters, the term $\ln\det C(\boldsymbol\theta)$ enters the log likelihood and the chi-square alone is no longer what is maximised.
- If the noise is not Gaussian, for example Poisson counts ([[Poisson likelihood for a Gaussian peak on a flat background]]), the chi-square is only an approximation valid for large counts.

## Taught again on 2026-10-14

Prof. Liguori came back to the model from the side of the maximisation. The two mandatory conditions are a multivariate Gaussian likelihood (deterministic signal plus Gaussian noise, or Gaussian signal plus Gaussian noise) and parameters only in the mean, linearly. With a flat prior the maximum posterior is then a linear system. He confirmed the first case of my breakdown above. Gaussian noise with $C$ fixed and a nonlinear mean is still chi-square minimisation, but a nonlinear one. See [[From maximum posterior to chi-square minimisation to least squares fitting]] and [[Linear gradient of the log posterior, the maximum as a linear system]].

## Outside the model

Expand the log posterior to second order around its maximum and use the Gaussian that results. This is justified at high signal to noise, where the posterior is narrow. It is an approximation and has to be treated as one, for example it fails along degenerate directions ([[Parameter degeneracy and well-measured linear combinations]]).

## Examples

| Problem | Linear in the parameters | Gaussian posterior |
|---|---|---|
| Straight line or polynomial fit with known errors | yes | yes |
| Amplitudes of known templates (component separation) | yes | yes |
| Position or width of a line profile | no | no |
| CMB power spectrum parameters from a map, $C(\theta)$ | no (parameters in $C$) | no |
| Cosmological parameters from distance moduli | no | approximately, at high signal to noise |

## A note on names

Wikipedia's **general linear model** is the model above, data linear in the parameters with normal errors. The **generalized linear model**, also abbreviated GLM, is a wider family in which a link function relates the mean to the linear predictor and the errors can be Poisson, binomial and so on. The lecture's GLM is the first one.

## Wikipedia definitions

- **General linear model**. A compact way of writing several multiple linear regression models at once, with normally distributed errors. ([Wikipedia](https://en.wikipedia.org/wiki/General_linear_model))
- **Generalized linear model**. A flexible generalisation of ordinary linear regression in which the linear model is related to the response variable through a link function. ([Wikipedia](https://en.wikipedia.org/wiki/Generalized_linear_model))
- **Design matrix**. The matrix of the values of the explanatory variables, with one row per observation and one column per parameter. ([Wikipedia](https://en.wikipedia.org/wiki/Design_matrix))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[General linear least squares]]
- [[Generalized least squares and correlated measurement errors]]
- [[Weighted least squares]]
- [[Goodness of fit and chi-squared]]
- [[Flat priors and the equivalence with maximum likelihood]]
- [[Multivariate Gaussian density, mean vector and covariance matrix]]
- [[Exact CMB Wishart likelihood and Gaussian high-multipole limit]]
- Source lecture note 2026-10-12 - Astro-Statistics and Cosmology
- Taught again 2026-10-14 - Astro-Statistics and Cosmology, part 2
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slide 44 and notes_liguori_astrostatistics.pdf, Chapter 3
