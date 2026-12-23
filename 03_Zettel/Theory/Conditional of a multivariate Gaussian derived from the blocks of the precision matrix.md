---
layout: "default"
title: "Conditional of a multivariate Gaussian derived from the blocks of the precision matrix"
---
# Conditional of a multivariate Gaussian derived from the blocks of the precision matrix

Fixing some variables of a multivariate Gaussian to given values leaves a multivariate Gaussian in the remaining ones. Its covariance is obtained by deleting the rows and columns of the fixed variables from the **precision** matrix and inverting the block that is left. This is the mirror image of marginalisation, where rows and columns are deleted from the covariance matrix.

## Setup

An $N$ dimensional multivariate Gaussian. The last $M < N$ variables are fixed. In the slides the notation changes with respect to the marginalisation. Here $\boldsymbol{x}_a$ is the vector of the $M$ fixed variables and $\boldsymbol{x}_b$ the vector of the remaining ones. The goal is $\mathrm{prob}(\boldsymbol{x}_b \mid \boldsymbol{x}_a)$.

## Derivation

The square completion done for the marginal ([[Marginal of a multivariate Gaussian derived from the blocks of the precision matrix]]) already splits the joint density into two factors,

$$\mathcal{N}(\boldsymbol{x} \mid \boldsymbol\mu, C) \propto \exp\left\{-\frac{1}{2}\left[\boldsymbol\delta_b + V_{bb}^{-1}V_{ba}\boldsymbol\delta_a\right]^T V_{bb}\left[\boldsymbol\delta_b + V_{bb}^{-1}V_{ba}\boldsymbol\delta_a\right]\right\} \times \exp\left\{-\frac{1}{2}\boldsymbol\delta_a^T\left[V_{aa} - V_{ab}V_{bb}^{-1}V_{ba}\right]\boldsymbol\delta_a\right\},$$

with $\boldsymbol\delta_a = \boldsymbol{x}_a - \boldsymbol\mu_a$ and $\boldsymbol\delta_b = \boldsymbol{x}_b - \boldsymbol\mu_b$.

If $\boldsymbol{x}_a$ is known and fixed, the second factor is a constant and is absorbed in the normalisation. What is left is

$$\mathrm{prob}(\boldsymbol{x}_b \mid \boldsymbol{x}_a, \boldsymbol\mu, C) \propto \exp\left\{-\frac{1}{2}\left[\boldsymbol{x}_b - \boldsymbol\mu_{b|a}\right]^T V_{bb}\left[\boldsymbol{x}_b - \boldsymbol\mu_{b|a}\right]\right\}.$$

## Result

$$\boxed{\,\boldsymbol\mu_{b|a} = \boldsymbol\mu_b - V_{bb}^{-1}V_{ba}(\boldsymbol{x}_a - \boldsymbol\mu_a), \qquad C_{b|a} = V_{bb}^{-1}\,}$$

- The conditional mean is shifted from $\boldsymbol\mu_b$ by an amount linear in the distance of the fixed variables from their own mean. If $V_{ba} = 0$ there is no shift.
- The conditional covariance does not depend on the values at which the variables are fixed.

## Same result in covariance blocks

From the block inverse ([[Block matrix inversion and the Schur complement]]), $-V_{bb}^{-1}V_{ba} = C_{ba}C_{aa}^{-1}$ and $V_{bb}^{-1} = C_{bb} - C_{ba}C_{aa}^{-1}C_{ab}$, so

$$\boldsymbol\mu_{b|a} = \boldsymbol\mu_b + C_{ba}C_{aa}^{-1}(\boldsymbol{x}_a - \boldsymbol\mu_a), \qquad C_{b|a} = C_{bb} - C_{ba}C_{aa}^{-1}C_{ab}.$$

This is the form used in [[Multivariate Gaussian conditioning and marginalization]].

## Application to error bars

Take the posterior for $N$ parameters in the Gaussian approximation around the peak, with precision matrix $-H$ ($H$ is the Hessian of the log posterior). Fix $N - 1$ parameters. The remaining block of the precision matrix is the single entry $-H_{mm}$, so

$$\sigma_m^{\text{cond}} = \sqrt{\left(-H_{mm}\right)^{-1}}.$$

## Marginalised against conditional error

| Operation | Recipe | Error on parameter $m$ |
|---|---|---|
| Marginalise over the others | invert the full Hessian, then take the $mm$ element | $\sqrt{(-H^{-1})_{mm}}$ |
| Fix the others (condition) | take the $mm$ element of the Hessian, then invert it | $\sqrt{(-H_{mm})^{-1}}$ |

The conditional error is always smaller than or equal to the marginalised one. With the other parameters fixed there is no propagation of their uncertainty onto parameter $m$. The gap grows with the correlation between the parameters and vanishes when they are uncorrelated. For two parameters the ratio is $1/\sqrt{1 - \rho^2}$ ([[Parameter correlation and the degradation of marginalized error bars]]).

## In class on 2026-10-14

- He did not redo the algebra. The square completion of the marginalisation already separated a factor that depends only on $\boldsymbol{x}_a$. Last time that factor was kept and the other integrated. Now $\boldsymbol{x}_a$ is fixed, the factor becomes a number absorbed in the normalisation, and the other factor is read directly as an unnormalised Gaussian in $\boldsymbol{x}_b$ with precision $V_{bb}$.
- His one-line rule. Marginalising, throw away rows and columns of the covariance. Conditioning, throw away rows and columns of the precision. Starting from the precision (the Hessian), marginalising means invert then throw away, conditioning means throw away then invert. "The two of them are swapped."
- The mean shift, with the city temperature example, is in [[Conditioning shifts the mean, marginalising does not]].
- Applications he gave are [[Gaussian inpainting of a masked sky map by conditioning]] and [[Gaussian process regression as conditioning of a multivariate Gaussian]].

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Square completion formula for a quadratic form with a linear term]]
- [[Marginalized versus conditional parameter errors in Fisher forecasting]]
- [[Hessian of the log posterior and the parameter covariance matrix]]
- [[Gibbs sampling and conditional state transitions]]
- [[Gaussian Process Regression in Light Curve Detrending]]
- Source lecture note 2026-10-12 - Astro-Statistics and Cosmology
- Source slides slides, October 2023, slides 45 to 48
- Source lecture note 2026-10-14 - Astro-Statistics and Cosmology - Part 1
- [[Conditioning shifts the mean, marginalising does not]]
- **Status**. Written ahead from the slides on 2026-10-12, taught on 2026-10-14 (first half of the lecture).
- **Verify**. The roles of the labels $a$ and $b$ are swapped between the marginalisation slides ($b$ is integrated out) and the conditioning slides ($a$ is fixed). In both cases the square is completed in $\boldsymbol{x}_b$.

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, p. 45
