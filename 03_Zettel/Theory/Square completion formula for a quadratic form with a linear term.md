---
layout: "default"
title: "Square completion formula for a quadratic form with a linear term"
---
# Square completion formula for a quadratic form with a linear term

Completing the square in matrix form turns a quadratic expression with a linear term into a pure quadratic form in a shifted variable plus a constant. It is the single algebraic step behind the marginalisation and the conditioning of a multivariate Gaussian.

## Formula

For a symmetric invertible matrix $A$, a vector $\boldsymbol{b}$ and a scalar $c$,

$$\frac{1}{2}\boldsymbol{z}^T A \boldsymbol{z} + \boldsymbol{b}^T \boldsymbol{z} + c = \frac{1}{2}\left(\boldsymbol{z} + A^{-1}\boldsymbol{b}\right)^T A \left(\boldsymbol{z} + A^{-1}\boldsymbol{b}\right) - \frac{1}{2}\boldsymbol{b}^T A^{-1} \boldsymbol{b} + c.$$

## Proof

Expand the right hand side,

$$\frac{1}{2}\left(\boldsymbol{z} + A^{-1}\boldsymbol{b}\right)^T A \left(\boldsymbol{z} + A^{-1}\boldsymbol{b}\right) = \frac{1}{2}\boldsymbol{z}^T A \boldsymbol{z} + \frac{1}{2}\boldsymbol{z}^T \boldsymbol{b} + \frac{1}{2}\boldsymbol{b}^T A^{-T} A \boldsymbol{z} + \frac{1}{2}\boldsymbol{b}^T A^{-T} \boldsymbol{b}.$$

With $A$ symmetric, $A^{-T} = A^{-1}$. The two middle terms are equal scalars and add to $\boldsymbol{b}^T\boldsymbol{z}$. The last term is $\tfrac{1}{2}\boldsymbol{b}^T A^{-1}\boldsymbol{b}$ and is cancelled by the term subtracted in the formula.

## One dimensional check

$$\frac{1}{2}a z^2 + b z + c = \frac{1}{2}a\left(z + \frac{b}{a}\right)^2 - \frac{b^2}{2a} + c.$$

## Use in the Gaussian integral

$$\int d^m z\, \exp\left[-\frac{1}{2}\boldsymbol{z}^T A \boldsymbol{z} - \boldsymbol{b}^T \boldsymbol{z}\right] = \frac{(2\pi)^{m/2}}{\sqrt{\det A}}\, \exp\left[\frac{1}{2}\boldsymbol{b}^T A^{-1} \boldsymbol{b}\right].$$

The shifted variable is integrated over all space and gives the usual normalisation ([[Normalisation of the multivariate Gaussian by rotation to the eigenbasis of the precision matrix]]). What survives is the constant term, which carries all the dependence on $\boldsymbol{b}$.

## Replacements for the marginalisation of a partitioned Gaussian

With the precision matrix in blocks and $\boldsymbol{x}_b$ the variables to integrate,

| Formula | Partitioned Gaussian |
|---|---|
| $A$ | $V_{bb}$ |
| $\boldsymbol{z}$ | $\boldsymbol{x}_b - \boldsymbol\mu_b$ |
| $\boldsymbol{b}$ | $V_{ba}(\boldsymbol{x}_a - \boldsymbol\mu_a)$ |
| $c$ | $\tfrac{1}{2}(\boldsymbol{x}_a - \boldsymbol\mu_a)^T V_{aa}(\boldsymbol{x}_a - \boldsymbol\mu_a)$ |

The shift is $A^{-1}\boldsymbol{b} = V_{bb}^{-1}V_{ba}(\boldsymbol{x}_a - \boldsymbol\mu_a)$ and the constant is

$$-\frac{1}{2}\boldsymbol{b}^T A^{-1}\boldsymbol{b} + c = \frac{1}{2}(\boldsymbol{x}_a - \boldsymbol\mu_a)^T\left[V_{aa} - V_{ab}V_{bb}^{-1}V_{ba}\right](\boldsymbol{x}_a - \boldsymbol\mu_a).$$

The matrix in square brackets is the Schur complement of $V_{bb}$ ([[Block matrix inversion and the Schur complement]]).

## Where else it appears

- Posterior of a Gaussian mean, where the sum of squares in the data is rewritten as a square in the parameter ([[Posterior of a Gaussian mean with known noise and the sample mean]]).
- Analytic marginalisation of linear nuisance parameters and generalised least squares ([[Generalized least squares and correlated measurement errors]]).
- Characteristic function of a Gaussian, where the linear term is imaginary.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Marginal of a multivariate Gaussian derived from the blocks of the precision matrix]]
- [[Conditional of a multivariate Gaussian derived from the blocks of the precision matrix]]
- [[Multivariate Gaussian conditioning and marginalization]]
- Source lecture note 2026-10-12 - Astro-Statistics and Cosmology
- Source slides slides, October 2023, slide 40

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, p. 40
