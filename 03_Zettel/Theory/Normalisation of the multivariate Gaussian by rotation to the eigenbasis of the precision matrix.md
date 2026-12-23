---
layout: "default"
title: "Normalisation of the multivariate Gaussian by rotation to the eigenbasis of the precision matrix"
---
# Normalisation of the multivariate Gaussian by rotation to the eigenbasis of the precision matrix

The prefactor $1/[(2\pi)^{n/2}\sqrt{\det C}]$ of the multivariate Gaussian is derived by rotating the variables onto the eigenvectors of the precision matrix. In the rotated variables the $n$ dimensional integral becomes a product of $n$ one dimensional Gaussian integrals.

## Statement

For a symmetric positive definite precision matrix $V = C^{-1}$,

$$\int d^n x\, \exp\left[-\frac{1}{2}(\boldsymbol{x} - \boldsymbol\mu)^T V (\boldsymbol{x} - \boldsymbol\mu)\right] = \frac{(2\pi)^{n/2}}{\sqrt{\det V}} = (2\pi)^{n/2}\sqrt{\det C}.$$

## Derivation

1. Shift the origin, $\boldsymbol{x} - \boldsymbol\mu \to \boldsymbol{x}$. The integral runs over all of $\mathbb{R}^n$, so the shift changes nothing.
2. $V$ is real and symmetric, so an orthogonal matrix $O$ diagonalises it,

   $$O^T V O = \Lambda, \qquad \Lambda = \mathrm{diag}(\lambda_1, \dots, \lambda_n), \qquad \lambda_k > 0.$$

3. Change variables with the rotation $\boldsymbol{x} = O\boldsymbol{y}$. The Jacobian is $\lvert\det O\rvert = 1$, so $d^n x = d^n y$, and

   $$\boldsymbol{x}^T V \boldsymbol{x} = \boldsymbol{y}^T O^T V O\, \boldsymbol{y} = \boldsymbol{y}^T \Lambda \boldsymbol{y} = \sum_{k=1}^n \lambda_k y_k^2.$$

4. The exponential factorises,

   $$\int d^n y\, \exp\left(-\frac{1}{2}\sum_k \lambda_k y_k^2\right) = \prod_{k=1}^n \int dy_k\, e^{-\frac{1}{2}\lambda_k y_k^2} = \prod_{k=1}^n \sqrt{\frac{2\pi}{\lambda_k}} = \frac{(2\pi)^{n/2}}{\sqrt{\det \Lambda}}.$$

5. The determinant is invariant under the rotation, $\det \Lambda = \det(O^T V O) = \det V$, and $\det V = 1/\det C$. Hence the result.

## Properties of rotations used

$$O O^T = \mathbb{1}, \qquad |\det O| = 1, \qquad O^T V O = \Lambda.$$

## Why it is worth remembering

- The slides flag the rotation trick as useful for the exercises. Any Gaussian integral with a quadratic form in the exponent can be attacked the same way.
- Each $1/\lambda_k$ is the variance along one principal axis. The normalisation is the product of the widths along the axes of the error ellipsoid, which is its volume up to a constant ([[Error ellipse from the eigenvectors of the precision matrix]]).
- The same integral, read as a function of $V$, is the starting point of the proof that $C_{ij}$ is the covariance ([[Covariance of a multivariate Gaussian from the derivative of the log determinant]]).
- A degenerate direction has $\lambda_k \to 0$. The integral diverges along it and the density cannot be normalised, which is the multivariate version of an improper distribution.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Multivariate Gaussian density, mean vector and covariance matrix]]
- [[Square completion formula for a quadratic form with a linear term]]
- [[Marginal of a multivariate Gaussian derived from the blocks of the precision matrix]]
- [[Singular value decomposition SVD]]
- Source lecture note 2026-10-12 - Astro-Statistics and Cosmology
- Source slides slides, October 2023, slide 38
- **Verify**. The slide writes $\det O = 1$. An orthogonal matrix can also have $\det O = -1$ (a reflection). Only the absolute value enters the Jacobian, so the result is the same.

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, p. 38
