---
layout: "default"
title: "Covariance of a multivariate Gaussian from the derivative of the log determinant"
---
# Covariance of a multivariate Gaussian from the derivative of the log determinant

The matrix $C$ in the exponent of a multivariate Gaussian is the matrix of the second central moments, $\langle (x_i - \mu_i)(x_j - \mu_j)\rangle = C_{ij}$. This was taken on trust on 2026-10-07. The proof in the slides avoids doing the integral directly. It differentiates the normalisation integral with respect to an entry of the precision matrix.

## Statement

$$\sigma_{ij}^2 = \langle (x_i - \mu_i)(x_j - \mu_j)\rangle = \int d^n x\, (x_i - \mu_i)(x_j - \mu_j)\, \mathcal{N}(\boldsymbol{x} \mid \boldsymbol\mu, C) = C_{ij}.$$

On the diagonal this is the marginalised variance. Off the diagonal one could marginalise over everything except $x_i$ and $x_j$ and integrate the bivariate Gaussian explicitly. The slides follow another route.

## Proof

1. Shift the variable, $\boldsymbol{y} = \boldsymbol{x} - \boldsymbol\mu$, and use the precision matrix $V = C^{-1}$,

   $$\langle y_i y_j \rangle = \frac{1}{N}\int d^n y\, y_i y_j \exp\left[-\frac{1}{2}\boldsymbol{y}^T V \boldsymbol{y}\right], \qquad N = \int d^n y\, \exp\left[-\frac{1}{2}\boldsymbol{y}^T V \boldsymbol{y}\right] = \frac{(2\pi)^{n/2}}{\sqrt{\det V}}.$$

2. The trick. Since $\boldsymbol{y}^T V \boldsymbol{y} = \sum_{kl} V_{kl}\, y_k y_l$, a derivative with respect to $V_{ij}$ pulls down $-\tfrac{1}{2} y_i y_j$. Hence

   $$\langle y_i y_j \rangle = -2\frac{\partial}{\partial V_{ij}} \ln\left[\int d^n y\, \exp\left(-\frac{1}{2}\boldsymbol{y}^T V \boldsymbol{y}\right)\right].$$

3. Insert the known value of the integral ([[Normalisation of the multivariate Gaussian by rotation to the eigenbasis of the precision matrix]]),

   $$\langle y_i y_j \rangle = -2\frac{\partial}{\partial V_{ij}} \ln\left[\frac{(2\pi)^{n/2}}{\sqrt{\det V}}\right] = \frac{\partial}{\partial V_{ij}} \ln \det V = \frac{1}{\det V}\frac{\partial \det V}{\partial V_{ij}}.$$

4. Laplace expansion of the determinant along row $i$, with $K_{ip}$ the cofactor of $V_{ip}$,

   $$\det V = \sum_{p=1}^n V_{ip} K_{ip}.$$

   The cofactors $K_{ip}$ do not contain any element of row $i$, so $\partial \det V/\partial V_{ij} = K_{ij}$.
5. Inverse through the cofactor matrix. $V$ is symmetric, so $K^T = K$ and

   $$V^{-1} = \frac{1}{\det V}K^T = \frac{1}{\det V}K.$$

6. Putting everything together,

   $$\langle y_i y_j \rangle = \frac{K_{ij}}{\det V} = \left(V^{-1}\right)_{ij} = C_{ij}.$$

## Compact form

The whole proof is the identity

$$\frac{\partial \ln \det V}{\partial V_{ij}} = \left(V^{-1}\right)_{ji}.$$

## Why the trick works

$\ln N$ as a function of the precision matrix is a generating function for the second moments, in the same way as the logarithm of a partition function generates mean values in statistical mechanics ([[Statistical mechanics analogy for Bayesian inference, evidence as partition function]]). Differentiating under the integral sign replaces an $n$ dimensional integral with the derivative of a determinant.

## Subtle point

The derivative treats $V_{ij}$ and $V_{ji}$ as independent variables, although $V$ is symmetric. This is what gives the factor $-\tfrac{1}{2}$ in step 2 for $i \neq j$ as well. If the symmetry is imposed before differentiating, the off-diagonal derivative picks up a factor 2 on both sides and the result is unchanged.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Multivariate Gaussian density, mean vector and covariance matrix]]
- [[Marginal of a multivariate Gaussian derived from the blocks of the precision matrix]]
- [[Hessian of the log posterior and the parameter covariance matrix]]
- [[Fisher information matrix and Cramer-Rao bound]]
- Source lecture note 2026-10-12 - Astro-Statistics and Cosmology
- Source slides slides, October 2023, slides 52 to 54
- **Status**. Written ahead from the slides on 2026-10-12. On 2026-10-14 he closed the multivariate Gaussian after the sum, saying he skipped "a few other things" as not essential, so this proof was most likely not done in class. Check the second half of the recording.
- **Verify**. Slide 52 writes the change of variables as $\boldsymbol{y} = \boldsymbol{x} - \boldsymbol{m}$, with $\boldsymbol{m}$ the mean vector $\boldsymbol\mu$, and the integrand as $\mathcal{N}(0 \mid \boldsymbol\mu, C)$, to be read as the zero mean Gaussian in $\boldsymbol{y}$.

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, p. 52
