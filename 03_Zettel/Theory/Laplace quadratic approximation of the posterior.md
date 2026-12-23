---
layout: "default"
title: "Laplace quadratic approximation of the posterior"
---
# Laplace quadratic approximation of the posterior

Near its maximum a smooth, narrow posterior is well described by a Gaussian. This turns the costly task of integrating the posterior to find credible intervals into two derivatives evaluated at the MAP point.

## One parameter

Let $L(x) = \ln p(x \mid D, I)$ with maximum at $x_0$ (the MAP estimate). Taylor expand to second order,

$$L(x) \simeq L(x_0) + \underbrace{L'(x_0)}_{=\,0}(x - x_0) + \frac{1}{2} L''(x_0)(x - x_0)^2.$$

The linear term vanishes because $x_0$ is a maximum. Exponentiating,

$$p(x \mid D, I) \simeq p(x_0 \mid D, I)\, \exp\left[-\frac{(x - x_0)^2}{2\sigma^2}\right], \qquad \boxed{\sigma^2 = -\frac{1}{L''(x_0)}}$$

The curvature reads correctly. A large $\lvert L''\rvert$ means a sharp peak and a small error bar, a small $\lvert L''\rvert$ means a flat posterior and a large error bar.

## Credible intervals from the approximation

Within the Gaussian approximation the 68% credible interval is $x_0 \pm \sigma$ and the 95% credible interval is $x_0 \pm 1.96\,\sigma \approx x_0 \pm 2\sigma$. No numerical integration is required, which is decisive when the number of parameters is large.

## Multivariate case

For $\boldsymbol{\theta} \in \mathbb{R}^M$ the second derivative becomes the Hessian matrix,

$$H_{jk} = \left.\frac{\partial^2 \ln p}{\partial \theta_j \partial \theta_k}\right|_{\hat{\boldsymbol\theta}}, \qquad \boxed{\boldsymbol{C} = (-\mathbf{H})^{-1}}$$

The diagonal of $\boldsymbol{C}$ gives the parameter variances, the off diagonal terms give the correlations, and the contours of constant posterior are ellipses, the quadratic form being $(\boldsymbol\theta - \hat{\boldsymbol\theta})^T \boldsymbol{C}^{-1} (\boldsymbol\theta - \hat{\boldsymbol\theta})$. Taking the expectation of $-\mathbf{H}$ over data leads to the Fisher matrix ([[Fisher information matrix and Cramer-Rao bound]]).

## When it works

- The posterior is single peaked and reasonably symmetric near the peak.
- The signal to noise ratio is good, so the credible interval lies close to the maximum where the expansion is valid. The tails of the Gaussian differ from the true posterior, but they do not enter the 68% or 95% intervals.
- With more data the posterior narrows, which is the informal content of [[Bernstein-von Mises theorem and Bayesian asymptotics]].

## When it fails

- Very flat peaks, where $L''$ is small and the interval extends into the tails.
- Skewed or multimodal posteriors, and posteriors truncated by physical boundaries (for example a mass that must be positive).
- In these cases compute the full credible interval by numerical integration or from MCMC samples.

## Connection to model selection

The same second order expansion, applied to the integrand of the evidence, gives the Laplace approximation of the marginal likelihood and the Occam factor ([[Bayesian evidence and model selection]]).

## Example

For the coin toss, $\sigma_h = \sqrt{h_0(1-h_0)/n}$ ([[Coin toss binomial posterior and MAP estimate]]).

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Maximum likelihood versus maximum a posteriori estimation]]
- [[Frequentist confidence intervals versus Bayesian credible regions]]
- 2026-09-30 - Astro-Statistics and Cosmology
- [[Hessian of the log posterior and the parameter covariance matrix]]
- [[Error ellipse from the eigenvectors of the precision matrix]]
- [[Parameter degeneracy and well-measured linear combinations]]

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 221 to 227 and model_selection_notes.pdf
