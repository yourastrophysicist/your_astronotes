---
layout: "default"
title: "Marginal of a multivariate Gaussian derived from the blocks of the precision matrix"
---
# Marginal of a multivariate Gaussian derived from the blocks of the precision matrix

Integrating a multivariate Gaussian over some of its variables gives another multivariate Gaussian. Its mean and covariance are obtained by deleting the entries of the integrated variables from the mean vector and the corresponding rows and columns from the covariance matrix. This note holds the full derivation, done with the precision matrix, a square completion and a block inversion.

## Setup

$n$ jointly Gaussian variables, of which $M$ are integrated out.

$$\boldsymbol{x}_a = \{x_1, \dots, x_{n-M}\} \ \text{(relevant)}, \qquad \boldsymbol{x}_b = \{x_{n-M+1}, \dots, x_n\} \ \text{(nuisance)}.$$

The integral to perform is

$$p(\boldsymbol{x}_a) = \int d\boldsymbol{x}_b\, \frac{1}{(2\pi)^{n/2}\sqrt{\det C}}\exp\left[-\frac{1}{2}(\boldsymbol{x} - \boldsymbol\mu)^T V (\boldsymbol{x} - \boldsymbol\mu)\right], \qquad V = C^{-1} = \begin{pmatrix} V_{aa} & V_{ab} \\ V_{ba} & V_{bb} \end{pmatrix},$$

with $V_{ba} = V_{ab}^T$. Warning from the slides, $V_{aa} \neq C_{aa}^{-1}$.

## Step 1. Expand the exponent in blocks

With $\boldsymbol\delta_a = \boldsymbol{x}_a - \boldsymbol\mu_a$ and $\boldsymbol\delta_b = \boldsymbol{x}_b - \boldsymbol\mu_b$,

$$-\frac{1}{2}\left[\boldsymbol\delta_a^T V_{aa}\boldsymbol\delta_a + \boldsymbol\delta_b^T V_{bb}\boldsymbol\delta_b + 2\,\boldsymbol\delta_b^T V_{ba}\boldsymbol\delta_a\right].$$

The two cross terms are equal scalars because $V$ is symmetric.

## Step 2. Complete the square in $\boldsymbol\delta_b$

Apply the [[Square completion formula for a quadratic form with a linear term]] with $A = V_{bb}$, $\boldsymbol{z} = \boldsymbol\delta_b$, $\boldsymbol{b} = V_{ba}\boldsymbol\delta_a$ and $c = \tfrac{1}{2}\boldsymbol\delta_a^T V_{aa}\boldsymbol\delta_a$. The exponent becomes

$$-\frac{1}{2}\left(\boldsymbol{x}_b - \boldsymbol{u}_b\right)^T V_{bb}\left(\boldsymbol{x}_b - \boldsymbol{u}_b\right) - \frac{1}{2}\boldsymbol\delta_a^T\left[V_{aa} - V_{ab}V_{bb}^{-1}V_{ba}\right]\boldsymbol\delta_a,$$

with the shifted centre

$$\boldsymbol{u}_b = \boldsymbol\mu_b - V_{bb}^{-1}V_{ba}(\boldsymbol{x}_a - \boldsymbol\mu_a).$$

## Step 3. Integrate over $\boldsymbol{x}_b$

The first term is a Gaussian in $\boldsymbol{x}_b$ centred on $\boldsymbol{u}_b$ with precision $V_{bb}$. Its integral over all space does not depend on $\boldsymbol{u}_b$,

$$\int d\boldsymbol{x}_b\, \exp\left[-\frac{1}{2}(\boldsymbol{x}_b - \boldsymbol{u}_b)^T V_{bb}(\boldsymbol{x}_b - \boldsymbol{u}_b)\right] = \frac{(2\pi)^{M/2}}{\sqrt{\det V_{bb}}} \equiv k.$$

What is left is

$$p(\boldsymbol{x}_a) = \frac{k}{N}\exp\left[-\frac{1}{2}\boldsymbol\delta_a^T\left(V_{aa} - V_{ab}V_{bb}^{-1}V_{ba}\right)\boldsymbol\delta_a\right] = \mathcal{N}\left(\boldsymbol{x}_a \mid \boldsymbol\mu_a,\ \left(V_{aa} - V_{ab}V_{bb}^{-1}V_{ba}\right)^{-1}\right).$$

## Step 4. Simplify with the block inverse

By [[Block matrix inversion and the Schur complement]],

$$\left(V_{aa} - V_{ab}V_{bb}^{-1}V_{ba}\right)^{-1} = \left(V^{-1}\right)_{aa} = C_{aa}.$$

Therefore

$$\boxed{\,p(\boldsymbol{x}_a) = \mathcal{N}(\boldsymbol{x}_a \mid \boldsymbol\mu_a, C_{aa})\,}$$

## Check of the normalisation

$k/N = (2\pi)^{-(n-M)/2}\sqrt{\det V/\det V_{bb}}$, and $\det V = \det V_{bb}\,\det(V_{aa} - V_{ab}V_{bb}^{-1}V_{ba}) = \det V_{bb}/\det C_{aa}$. The prefactor is $1/[(2\pi)^{(n-M)/2}\sqrt{\det C_{aa}}]$, the correct one for $n - M$ variables.

## Rule to remember

Marginal pdf of a multivariate Gaussian. Remove the marginalised parameters from the mean vector, and remove their rows and columns from the **covariance** matrix. Nothing else changes.

## Application to error bars

The posterior near its maximum is approximated by a multivariate Gaussian with $C = -H^{-1}$, $H$ the Hessian of the log posterior ([[Hessian of the log posterior and the parameter covariance matrix]]). Marginalising over all parameters except the $m$-th leaves a one dimensional Gaussian with variance $C_{mm}$,

$$\sigma_m = \sqrt{\left(-H^{-1}\right)_{mm}}.$$

First compute and invert the full Hessian, then take the $mm$ element of the inverse. Taking the inverse of the $mm$ entry of the Hessian is wrong for a marginalised error. That quantity is the conditional error ([[Conditional of a multivariate Gaussian derived from the blocks of the precision matrix]]).

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Multivariate Gaussian conditioning and marginalization]]
- [[Multivariate Gaussian density, mean vector and covariance matrix]]
- [[Marginalization and nuisance parameters]]
- [[Parameter correlation and the degradation of marginalized error bars]]
- [[Marginalized versus conditional parameter errors in Fisher forecasting]]
- Source lecture note 2026-10-12 - Astro-Statistics and Cosmology
- Source slides slides, October 2023, slides 39 to 44
- **Verify**. Slide 41 defines $\boldsymbol{u}_b = \boldsymbol\mu_b + V_{bb}^{-1}V_{ba}(\boldsymbol{x}_a - \boldsymbol\mu_a)$ with a plus sign. The square completion gives a minus sign, which also agrees with the conditional mean on slide 46. The sign does not affect the marginal, since $\boldsymbol{u}_b$ is integrated away. The slides also write the lower left block as $V_{ab}$, to be read as $V_{ba} = V_{ab}^T$.

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, p. 39
