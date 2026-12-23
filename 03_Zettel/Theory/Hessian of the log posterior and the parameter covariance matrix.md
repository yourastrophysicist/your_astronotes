---
layout: "default"
title: "Hessian of the log posterior and the parameter covariance matrix"
---
# Hessian of the log posterior and the parameter covariance matrix

The second order Taylor expansion of the log posterior around its maximum turns any narrow posterior into a Gaussian. With two parameters the single second derivative of the one dimensional case becomes the Hessian matrix, and the variance becomes the covariance matrix $\Sigma = -H^{-1}$.

## Setup

Let $L(x, y) = \ln p(x, y \mid \text{data}, I)$ for two generic parameters. The maximum a posteriori point $(x_0, y_0)$ solves

$$\left.\frac{\partial L}{\partial x}\right|_{x_0, y_0} = 0, \qquad \left.\frac{\partial L}{\partial y}\right|_{x_0, y_0} = 0,$$

and it is a maximum if the Hessian there is negative definite ($H_{11} < 0$ and $\det H > 0$).

## Expansion to second order

The first order term vanishes at the maximum, so

$$L(x, y) \simeq L(x_0, y_0) + \frac{1}{2}\left[H_{11}(x - x_0)^2 + 2H_{12}(x - x_0)(y - y_0) + H_{22}(y - y_0)^2\right],$$

$$H_{11} = \left.\frac{\partial^2 L}{\partial x^2}\right|_{x_0, y_0}, \qquad H_{12} = H_{21} = \left.\frac{\partial^2 L}{\partial x\, \partial y}\right|_{x_0, y_0}, \qquad H_{22} = \left.\frac{\partial^2 L}{\partial y^2}\right|_{x_0, y_0}.$$

With $\boldsymbol\delta = (x - x_0, y - y_0)^T$ this is $L \simeq L_0 + \tfrac{1}{2}\boldsymbol\delta^T H \boldsymbol\delta$, where $H$ is the Hessian, the curvature matrix of the log posterior at its maximum.

## Bivariate Gaussian

Exponentiating,

$$p(x, y \mid \text{data}, I) \simeq \text{const} \times \exp\left[-\frac{1}{2}\boldsymbol\delta^T \Sigma^{-1} \boldsymbol\delta\right], \qquad \boxed{\Sigma = -H^{-1}}$$

The correspondence with one dimension is exact. There $L''(x_0) = -1/\sigma^2$, here $H = -\Sigma^{-1}$. The matrix $-H = \Sigma^{-1}$ is the **precision matrix**. It is symmetric and positive definite.

## Meaning of the entries of the covariance matrix

$$\Sigma = \begin{pmatrix} \sigma_x^2 & \sigma_{xy} \\ \sigma_{xy} & \sigma_y^2 \end{pmatrix}$$

The variance of $x$ is by definition $\langle (x - x_0)^2 \rangle$ taken over the distribution of $x$ alone. Only the joint distribution is available, so $y$ is first marginalised and the variance is then computed,

$$\sigma_x^2 = \int dx\, (x - x_0)^2 \int dy\, p(x, y) = \iint (x - x_0)^2\, p(x, y)\, dx\, dy = \Sigma_{11} = -\left(H^{-1}\right)_{11},$$

$$\sigma_y^2 = \iint (y - y_0)^2\, p(x, y)\, dx\, dy = -\left(H^{-1}\right)_{22}, \qquad \sigma_{xy} = \iint (x - x_0)(y - y_0)\, p(x, y)\, dx\, dy = -\left(H^{-1}\right)_{12}.$$

Here $p(x, y)$ is the normalised Gaussian approximation. The diagonal entries are therefore **marginalised** variances. The proof by explicit integration was postponed to the lecture on multivariate Gaussians ([[Multivariate Gaussian density, mean vector and covariance matrix]]).

## Explicit inverse for two parameters

$$\Sigma = -\frac{1}{\det H}\begin{pmatrix} H_{22} & -H_{12} \\ -H_{12} & H_{11} \end{pmatrix}, \qquad \det H = H_{11}H_{22} - H_{12}^2 > 0,$$

$$\sigma_x^2 = \frac{-H_{22}}{H_{11}H_{22} - H_{12}^2}, \qquad \sigma_y^2 = \frac{-H_{11}}{H_{11}H_{22} - H_{12}^2}, \qquad \sigma_{xy} = \frac{H_{12}}{H_{11}H_{22} - H_{12}^2}.$$

## More than two parameters

For $M$ parameters, $\partial L/\partial x_i = 0$ at $\boldsymbol{x}_0$ and

$$L \simeq L(\boldsymbol{x}_0) + \frac{1}{2}\sum_{i,j} H_{ij}\,(x_i - x_{0i})(x_j - x_{0j}), \qquad H_{ij} = \left.\frac{\partial^2 L}{\partial x_i\, \partial x_j}\right|_{\boldsymbol{x}_0}, \qquad \Sigma = -H^{-1}.$$

The structure is the same for 20,000 parameters. The practical obstacle is the size of the matrix to invert. The example given in class was a CMB map with about 15 million pixels, whose Gaussian likelihood needs a covariance matrix with 15 million rows and columns.

## Sign and factor conventions

- $H$ is the Hessian of $\ln p$ and is negative definite at the maximum. Some texts define the Hessian of $-\ln p$, which is $\Sigma^{-1}$ directly.
- The factor $1/2$ and the minus sign must both be present for $\Sigma$ to be the covariance. Parts of the handwritten notes drop them for brevity.
- Averaging $-H$ over data realisations gives the Fisher matrix ([[Fisher information matrix and Cramer-Rao bound]]).

## Wikipedia definitions

- **Hessian matrix**. The square matrix of second order partial derivatives of a scalar function, describing its local curvature. ([Wikipedia](https://en.wikipedia.org/wiki/Hessian_matrix))
- **Covariance matrix**. The square matrix giving the covariance between each pair of elements of a random vector. ([Wikipedia](https://en.wikipedia.org/wiki/Covariance_matrix))
- **Precision matrix**. The matrix inverse of the covariance matrix. ([Wikipedia](https://en.wikipedia.org/wiki/Precision_(statistics)))
- **Laplace's approximation**. A Gaussian approximation of a posterior, centred on the MAP with precision given by the observed Fisher information. ([Wikipedia](https://en.wikipedia.org/wiki/Laplace's_approximation))
- **Taylor series**. The expansion of a function as a sum of terms built from its derivatives at a single point. ([Wikipedia](https://en.wikipedia.org/wiki/Taylor_series))
- **Definite matrix**. A symmetric real matrix $M$ is positive definite when $z^T M z > 0$ for every nonzero vector $z$. ([Wikipedia](https://en.wikipedia.org/wiki/Definite_matrix))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Laplace quadratic approximation of the posterior]]
- [[Multivariate Gaussian density, mean vector and covariance matrix]]
- [[Error ellipse from the eigenvectors of the precision matrix]]
- [[Parameter correlation and the degradation of marginalized error bars]]
- [[Fisher information matrix and Cramer-Rao bound]]
- [[Maximum likelihood versus maximum a posteriori estimation]]
- [[Linear gradient of the log posterior, the maximum as a linear system]] - the case where the Hessian is constant and $\Sigma = -H^{-1}$ is exact (2026-10-14)
- Source lecture note 2026-10-07 - Astro-Statistics and Cosmology
- Source pages handwritten notes pp. 23 to 25

## Vault Connections

- **Prof source**: astrostat_handwritten_notes_2023.pdf, p. 23
