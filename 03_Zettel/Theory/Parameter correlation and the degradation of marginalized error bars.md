---
layout: "default"
title: "Parameter correlation and the degradation of marginalized error bars"
---
# Parameter correlation and the degradation of marginalized error bars

When two parameters are correlated, the error bar on each after marginalising the other is larger than it would be if the other were known. The off-diagonal element of the Hessian controls the effect through the determinant.

## Statistical correlation

Two parameters are correlated when the value of one fluctuates in a way that depends on the value of the other. Examples from class were the month of the year and the probability of rain, and the age and the state of health of a person. The off-diagonal element of the covariance matrix quantifies it,

$$\sigma_{xy} = \langle (x - x_0)(y - y_0) \rangle, \qquad \rho = \frac{\sigma_{xy}}{\sigma_x \sigma_y}, \qquad -1 \leq \rho \leq 1,$$

where $\rho$ is the Pearson correlation coefficient.

## Marginalised error bar

From $\Sigma = -H^{-1}$ ([[Hessian of the log posterior and the parameter covariance matrix]]),

$$\sigma_x = \left(\frac{-H_{22}}{H_{11}H_{22} - H_{12}^2}\right)^{1/2}, \qquad \sigma_y = \left(\frac{-H_{11}}{H_{11}H_{22} - H_{12}^2}\right)^{1/2}, \qquad \sigma_{xy} = \frac{H_{12}}{H_{11}H_{22} - H_{12}^2}.$$

These are the errors on $x$ after marginalising $y$ and on $y$ after marginalising $x$.

## Check with no correlation

For $H_{12} = 0$ the factor $H_{22}$ cancels and $\sigma_x^2 = -1/H_{11}$, the one parameter result. This is a useful validation of the formula.

## Degradation factor

In terms of the Hessian, $\rho = H_{12}/\sqrt{H_{11}H_{22}}$ and

$$\sigma_x^2 = \frac{-1}{H_{11}} \cdot \frac{1}{1 - \rho^2}.$$

The first factor is the **conditional** variance, the error on $x$ if $y$ were fixed at $y_0$. Marginalisation inflates it by $1/(1 - \rho^2)$, which equals 1 for uncorrelated parameters and diverges for $\lvert\rho\rvert \to 1$. This rewriting is not on the board, it follows from the formulas above.

## Positive definiteness

$-H$ is positive definite, so $\det H = H_{11}H_{22} - H_{12}^2 > 0$, that is $H_{12}^2 < H_{11}H_{22}$. The determinant can approach zero from above, and in that limit both $\sigma_x$ and $\sigma_y$ grow without bound.

## Why correlation costs information

If the two parameters move together when the data fluctuate, the data carry little information on each of them separately. It is the same effect as the covariance term in the propagation of errors for correlated variables. The limit of complete correlation is treated in [[Parameter degeneracy and well-measured linear combinations]], and the forecasting version with the Fisher matrix is in [[Marginalized versus conditional parameter errors in Fisher forecasting]].

## Wikipedia definitions

- **Correlation**. A statistical relationship between two random variables, usually the degree to which they are linearly related. ([Wikipedia](https://en.wikipedia.org/wiki/Correlation))
- **Pearson correlation coefficient**. The ratio between the covariance of two variables and the product of their standard deviations, between $-1$ and $1$. ([Wikipedia](https://en.wikipedia.org/wiki/Pearson_correlation_coefficient))
- **Determinant**. A scalar function of the entries of a square matrix that characterises, among other things, whether it is invertible. ([Wikipedia](https://en.wikipedia.org/wiki/Determinant))
- **Marginal distribution**. The distribution of a subset of random variables without reference to the values of the others. ([Wikipedia](https://en.wikipedia.org/wiki/Marginal_distribution))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![2026-10-07 astrostat hn p27 correlation](../../assets/images/2026-10-07_astrostat_hn_p27_correlation.png)
*Uncorrelated ($H_{12} = 0$) against large correlation, where the marginalised error bars blow up* (Liguori, handwritten notes p. 27)

![Samples from a bivariate normal distribution with the 3 sigma ellipse and the two marginal distributions|600](https://commons.wikimedia.org/wiki/Special:FilePath/MultivariateNormal.png?width=700)
*Bivariate Gaussian with its two marginal distributions on the sides* (Bscan, CC0, Wikipedia "Multivariate normal distribution", [Commons file page](https://commons.wikimedia.org/wiki/File:MultivariateNormal.png))

![Sets of points with their Pearson correlation coefficients|600](https://commons.wikimedia.org/wiki/Special:FilePath/Correlation_examples2.svg?width=700)
*Sets of points with their Pearson correlation coefficients* ([Commons file page](https://commons.wikimedia.org/wiki/File:Correlation_examples2.svg))

> Figures are from Prof. Liguori's handwritten notes and from Wikimedia Commons. Authors and licences are on each Commons file page.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Hessian of the log posterior and the parameter covariance matrix]]
- [[Error ellipse from the eigenvectors of the precision matrix]]
- [[Parameter degeneracy and well-measured linear combinations]]
- [[Marginalized versus conditional parameter errors in Fisher forecasting]]
- [[Multivariate Gaussian conditioning and marginalization]]
- [[Marginalization and nuisance parameters]]
- Source lecture note 2026-10-07 - Astro-Statistics and Cosmology
- Source pages handwritten notes pp. 26 to 27
- **Verify**. the handwritten notes write the positivity condition as $H_{22}^2 < H_{11}H_{12}$ and the degenerate limit as $H_{12} \to H_{11}H_{22}$. Both are slips for $H_{12}^2 < H_{11}H_{22}$ and $H_{12}^2 \to H_{11}H_{22}$.

## Vault Connections

- **Prof source**: astrostat_handwritten_notes_2023.pdf, pp. 26, 27
