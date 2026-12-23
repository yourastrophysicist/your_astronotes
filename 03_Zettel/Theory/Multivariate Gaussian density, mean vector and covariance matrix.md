---
layout: "default"
title: "Multivariate Gaussian density, mean vector and covariance matrix"
---
# Multivariate Gaussian density, mean vector and covariance matrix

The multivariate Gaussian is the generalisation of the normal distribution to a vector of random variables. The mean becomes a vector and the variance becomes a covariance matrix. Prof. Liguori called it the harmonic oscillator of statistics, since almost every analysis either is Gaussian or is approximated as one.

## Definition

A vector valued random variable $\boldsymbol{x} = (x_1, \dots, x_n)^T$ has a multivariate Gaussian density with mean $\boldsymbol\mu$ and covariance $\Sigma$ if

$$p(\boldsymbol{x} \mid \boldsymbol\mu, \Sigma) = \frac{1}{(2\pi)^{n/2}\, |\Sigma|^{1/2}} \exp\left[-\frac{1}{2}(\boldsymbol{x} - \boldsymbol\mu)^T\, \Sigma^{-1}\, (\boldsymbol{x} - \boldsymbol\mu)\right],$$

with $\Sigma$ an $n \times n$ symmetric positive definite matrix and $\lvert\Sigma\rvert = \det \Sigma$. The prefactor ensures $\int_{\mathbb{R}^n} p\, dx_1 \cdots dx_n = 1$.

## Moments

$$\langle x_i \rangle = \mu_i, \qquad \langle (x_i - \mu_i)(x_j - \mu_j) \rangle = \Sigma_{ij}.$$

The diagonal of $\Sigma$ holds the variances and the off-diagonal entries hold the covariances. The explicit integration that proves these identities was announced for a later lecture. Prof. Liguori described it as a calculation to do once in a lifetime, long and boring, done once to be convinced and then used as a known result.

## Bivariate case

$$\Sigma = \begin{pmatrix} \sigma_x^2 & \sigma_{xy} \\ \sigma_{xy} & \sigma_y^2 \end{pmatrix} = \begin{pmatrix} \sigma_x^2 & \rho\,\sigma_x\sigma_y \\ \rho\,\sigma_x\sigma_y & \sigma_y^2 \end{pmatrix}.$$

The density is a bell shaped surface over the plane and its contours of constant height are ellipses ([[Error ellipse from the eigenvectors of the precision matrix]]). If $\sigma_{xy} = 0$ the density factorises into the product of two one dimensional Gaussians. For a jointly Gaussian pair, uncorrelated therefore implies independent, which is not true for general distributions.

## Link with posterior approximation

The second order expansion of any log posterior around its maximum is a multivariate Gaussian with mean at the MAP point and $\Sigma = -H^{-1}$ ([[Hessian of the log posterior and the parameter covariance matrix]]). For $M$ parameters

$$p(\boldsymbol{x} \mid \text{data}, I) \propto \exp\left[-\frac{1}{2}(\boldsymbol{x} - \boldsymbol{x}_0)^T\, \Sigma^{-1}\, (\boldsymbol{x} - \boldsymbol{x}_0)\right].$$

## Why it is everywhere

- Many likelihoods are Gaussian in the data, for example a CMB map, whose pixels are well described as a Gaussian random field.
- When the true distribution is not known or not tractable, a Gaussian is the first approximation and corrections are treated as perturbations around it, in the same spirit as the harmonic oscillator in physics.
- Marginals and conditionals of a multivariate Gaussian are again Gaussian and are obtained by matrix algebra ([[Multivariate Gaussian conditioning and marginalization]]).

## Cost

Evaluating the density needs $\Sigma^{-1}$ and $\det \Sigma$. For a CMB map with about 15 million pixels the covariance matrix has 15 million rows and columns, and direct inversion is out of reach. The size of the data, not the form of the distribution, is what makes brute force impossible.

## Wikipedia definitions

- **Multivariate normal distribution**. The generalisation of the one dimensional normal distribution to higher dimensions, in which every linear combination of the components is normally distributed. ([Wikipedia](https://en.wikipedia.org/wiki/Multivariate_normal_distribution))
- **Covariance matrix**. The square matrix giving the covariance between each pair of elements of a random vector. ([Wikipedia](https://en.wikipedia.org/wiki/Covariance_matrix))
- **Precision matrix**. The matrix inverse of the covariance matrix. ([Wikipedia](https://en.wikipedia.org/wiki/Precision_(statistics)))
- **Pearson correlation coefficient**. The ratio between the covariance of two variables and the product of their standard deviations. ([Wikipedia](https://en.wikipedia.org/wiki/Pearson_correlation_coefficient))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Samples from a bivariate normal distribution with the 3 sigma ellipse and the two marginal distributions|600](https://commons.wikimedia.org/wiki/Special:FilePath/MultivariateNormal.png?width=700)
*Samples from a bivariate normal distribution with the 3 sigma ellipse and the two marginal distributions* ([Commons file page](https://commons.wikimedia.org/wiki/File:MultivariateNormal.png))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Multivariate Gaussian conditioning and marginalization]]
- [[Hessian of the log posterior and the parameter covariance matrix]]
- [[Error ellipse from the eigenvectors of the precision matrix]]
- [[Normalisation of the multivariate Gaussian by rotation to the eigenbasis of the precision matrix]] (proof of the prefactor, lecture of 2026-10-12)
- [[Covariance of a multivariate Gaussian from the derivative of the log determinant]] (the proof of the moments announced on 2026-10-07)
- [[Uncorrelated versus independent random variables and the x squared counterexample]]
- [[Gaussian linear model, when a Gaussian likelihood gives a Gaussian posterior]]
- [[Sum of independent multivariate Gaussian vectors, convolution and addition of covariances]]
- [[Generalized least squares and correlated measurement errors]]
- [[Exact CMB Wishart likelihood and Gaussian high-multipole limit]]
- [[Box-Muller transform for Gaussian random numbers]]
- Source lecture note 2026-10-07 - Astro-Statistics and Cosmology
- Source pages handwritten notes pp. 27 to 28
- **Verify**. the handwritten notes write the exponent as $+\tfrac{1}{2}(\dots)$ and $\mathrm{cov} = H^{-1}$ in the general case. With $H$ the Hessian of $\ln p$ the correct forms carry the minus signs, as above.

## Vault Connections

- **Prof source**: astrostat_handwritten_notes_2023.pdf, p. 27
