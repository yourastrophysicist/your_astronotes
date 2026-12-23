---
layout: "default"
title: "Sum of independent multivariate Gaussian vectors, convolution and addition of covariances"
---
# Sum of independent multivariate Gaussian vectors, convolution and addition of covariances

The sum of two independent multivariate Gaussian random vectors is again multivariate Gaussian. The means add and the covariance matrices add. This is the third closure property of the multivariate Gaussian, after marginalisation and conditioning.

## Statement

$$\mathrm{prob}(\boldsymbol{x}) = \mathcal{N}(\boldsymbol{x} \mid \boldsymbol\mu_x, C_x), \qquad \mathrm{prob}(\boldsymbol{y}) = \mathcal{N}(\boldsymbol{y} \mid \boldsymbol\mu_y, C_y), \qquad \boldsymbol{x},\ \boldsymbol{y} \ \text{independent}.$$

Then $\boldsymbol{z} = \boldsymbol{x} + \boldsymbol{y}$ has

$$\mathrm{prob}(\boldsymbol{z}) = \mathcal{N}(\boldsymbol{z} \mid \boldsymbol\mu_x + \boldsymbol\mu_y,\ C_x + C_y).$$

## Why the sum is Gaussian

The pdf of the sum of two independent random vectors is the convolution of the two pdfs. With $\mathrm{prob}(\boldsymbol{x}, \boldsymbol{y}) = \mathrm{prob}_x(\boldsymbol{x})\,\mathrm{prob}_y(\boldsymbol{y})$,

$$\mathrm{prob}(\boldsymbol{z} = \boldsymbol{x} + \boldsymbol{y}) = \int d\boldsymbol{x}\ \mathrm{prob}_x(\boldsymbol{x})\, \mathrm{prob}_y(\boldsymbol{z} - \boldsymbol{x}).$$

The convolution of two Gaussians is a Gaussian. It is one more Gaussian integral, done with a square completion in $\boldsymbol{x}$ ([[Square completion formula for a quadratic form with a linear term]]). So the sum is multivariate Gaussian and only its mean and covariance remain to be found.

## Mean

By linearity of the expectation value,

$$\langle \boldsymbol{x} + \boldsymbol{y} \rangle = \langle \boldsymbol{x} \rangle + \langle \boldsymbol{y} \rangle = \boldsymbol\mu_x + \boldsymbol\mu_y.$$

## Covariance

From the definition,

$$C^{ij}_{z} = \langle (x_i + y_i)(x_j + y_j) \rangle - \langle x_i + y_i \rangle \langle x_j + y_j \rangle.$$

Expanding,

$$C^{ij}_{z} = \langle x_i x_j \rangle + \langle x_i y_j \rangle + \langle y_i x_j \rangle + \langle y_i y_j \rangle - \langle x_i \rangle\langle x_j \rangle - \langle x_i \rangle\langle y_j \rangle - \langle y_i \rangle\langle x_j \rangle - \langle y_i \rangle\langle y_j \rangle.$$

Independent random variables are always uncorrelated, so $\langle x_i y_j \rangle = \langle x_i \rangle \langle y_j \rangle$ and the four mixed terms cancel in pairs. What is left is

$$C^{ij}_{z} = \left[\langle x_i x_j \rangle - \langle x_i \rangle\langle x_j \rangle\right] + \left[\langle y_i y_j \rangle - \langle y_i \rangle\langle y_j \rangle\right] = C^{ij}_x + C^{ij}_y.$$

## Remarks

- The mean and covariance results hold for any pair of independent (even only uncorrelated) random vectors with finite second moments. The Gaussian assumption is needed only to conclude that the sum has a Gaussian shape.
- Independent implies uncorrelated. The opposite is not true in general. Counterexample from the lecture of 2026-10-12, $x$ Gaussian with zero mean and $y = x^2$. Then $\langle xy \rangle - \langle x \rangle \langle y \rangle = \langle x^3 \rangle = 0$, but $y$ is completely determined by $x$.
- If $\boldsymbol{x}$ and $\boldsymbol{y}$ are correlated the cross terms survive and $C_z = C_x + C_y + C_{xy} + C_{xy}^T$.
- One dimensional case. Variances add in quadrature, $\sigma_z^2 = \sigma_x^2 + \sigma_y^2$.

## Where it is used

- **Signal plus noise**. Data $\boldsymbol{d} = \boldsymbol{s} + \boldsymbol{n}$ with independent Gaussian signal and noise have covariance $S + N$. This is the covariance in the CMB likelihood ([[Exact CMB Wishart likelihood and Gaussian high-multipole limit]]).
- **Several independent noise sources**. Their covariance matrices add, which is the matrix form of the error budget.
- **Random walks and averages**. The sum of $N$ independent identical Gaussians has variance $N\sigma^2$, and the mean has $\sigma^2/N$ ([[Posterior of a Gaussian mean with known noise and the sample mean]]).

## In class on 2026-10-14

- Motivation. In cosmology the signal is itself a Gaussian random process, so the data are the sum of two of them. See [[Cosmological fluctuations as a Gaussian random field, data as signal plus noise]].
- He stressed the condition. The two vectors must be statistically independent, "otherwise it wouldn't work".
- The pdf of a sum of independent variables is the convolution of the pdfs. He stated it without proof, holding for any distribution and not only Gaussians. The proof goes through the characteristic function, the Fourier transform of the pdf, which is in the homework and is also how the central limit theorem is proved. The Fourier transform of a product is a convolution.
- The Gaussian shape then follows because Gaussians are closed under convolution. He checked the mean (linearity) and the covariance (expand the product, independent implies uncorrelated, the cross terms cancel) on the board, entry by entry, as written above.
- Uncorrelated is the weaker statement. It is only about the mean of the product, while independence is about the whole joint distribution.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Multivariate Gaussian density, mean vector and covariance matrix]]
- [[Multivariate Gaussian conditioning and marginalization]]
- [[Factorised likelihood for independent measurements]]
- [[Generalized least squares and correlated measurement errors]]
- Source lecture note 2026-10-12 - Astro-Statistics and Cosmology
- Source slides slides, October 2023, slides 49 to 51
- [[Uncorrelated versus independent random variables and the x squared counterexample]]
- Source lecture note 2026-10-14 - Astro-Statistics and Cosmology - Part 1
- **Status**. Written ahead from the slides on 2026-10-12, taught on 2026-10-14 (first half of the lecture).

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, p. 49
