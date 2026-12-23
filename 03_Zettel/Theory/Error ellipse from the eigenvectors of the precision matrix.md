---
layout: "default"
title: "Error ellipse from the eigenvectors of the precision matrix"
---
# Error ellipse from the eigenvectors of the precision matrix

In the Gaussian approximation the contours of constant posterior are ellipses centred on the best fit. The eigenvectors of the precision matrix give the directions of the principal axes and the eigenvalues give their lengths.

## Quadratic form

With $\boldsymbol\delta = (x - x_0, y - y_0)^T$ the approximate posterior is $\propto e^{-Q/2}$ with

$$Q = \boldsymbol\delta^T\, (-H)\, \boldsymbol\delta = \boldsymbol\delta^T\, \Sigma^{-1}\, \boldsymbol\delta.$$

A contour of constant posterior is $Q = k$. Since $-H$ is symmetric and positive definite, both its eigenvalues are positive and the curve is an ellipse (a quadratic form with eigenvalues of opposite sign would give a hyperbola).

## Eigenvalue problem

$$(-H)\, \boldsymbol{e}_i = \lambda_i\, \boldsymbol{e}_i, \qquad i = 1, 2, \qquad \lambda_i > 0.$$

The minus sign matters. The eigenvalues of $H$ itself are negative, those of the precision matrix $-H$ are positive. The eigenvectors $\boldsymbol{e}_1 = (x_1, y_1)$ and $\boldsymbol{e}_2 = (x_2, y_2)$ are orthogonal because the matrix is symmetric.

## Geometry of the contour

In the rotated coordinates $u_i = \boldsymbol{e}_i \cdot \boldsymbol\delta$ (unit eigenvectors) the quadratic form is diagonal,

$$Q = \lambda_1 u_1^2 + \lambda_2 u_2^2 = k.$$

- **Centre.** The best fit point $(x_0, y_0)$.
- **Directions of the principal axes.** The eigenvectors $\boldsymbol{e}_1$ and $\boldsymbol{e}_2$.
- **Lengths of the semi-axes.** $a_i = \sqrt{k/\lambda_i}$. A large eigenvalue of the precision matrix is a direction of strong curvature and gives a short axis, a small eigenvalue gives a long axis.
- In terms of the covariance matrix, $\Sigma$ has the same eigenvectors with eigenvalues $1/\lambda_i$, so $a_i = \sqrt{k\,\lambda_i^{\Sigma}}$.

The contour level $k$ sets the probability content, see [[Joint credible regions and posterior contours in two parameters]]. With the eigenvalues and eigenvectors in hand the ellipse can be drawn by a short program without any integration.

## Uncorrelated case

If $H_{12} = 0$ the matrix is already diagonal. The axes of the ellipse are aligned with the parameter axes, the eigenvalues are $-H_{11}$ and $-H_{22}$, and the posterior factorises,

$$p(x, y) = \mathcal{N}(x \mid x_0, \sigma_x^2)\, \mathcal{N}(y \mid y_0, \sigma_y^2), \qquad \sigma_x^2 = -\frac{1}{H_{11}}, \qquad \sigma_y^2 = -\frac{1}{H_{22}}.$$

The two parameters are uncorrelated and, being jointly Gaussian, statistically independent.

## Correlated case

For $H_{12} \neq 0$ the ellipse is tilted. The sign of the covariance $\sigma_{xy} = H_{12}/\det H$ gives the sense of the tilt, with a positive covariance giving an ellipse that rises to the right and a negative covariance giving one that falls. As $\lvert H_{12}\rvert$ grows towards $\sqrt{H_{11}H_{22}}$ the ellipse narrows along one eigenvector and stretches along the other, see [[Parameter degeneracy and well-measured linear combinations]].

## Reading a contour plot

- The size of the ellipse along each parameter axis gives the marginalised error bar.
- The orientation gives the sign and strength of the correlation.
- The narrow direction shows which linear combination of the parameters the data measure well.

## Wikipedia definitions

- **Eigenvalues and eigenvectors**. An eigenvector of a linear transformation keeps its direction and is scaled by the corresponding eigenvalue. ([Wikipedia](https://en.wikipedia.org/wiki/Eigenvalues_and_eigenvectors))
- **Quadratic form**. A polynomial whose terms are all of degree two. ([Wikipedia](https://en.wikipedia.org/wiki/Quadratic_form))
- **Principal axis theorem**. The principal axes of an ellipsoid or hyperboloid are perpendicular and are found from the eigenvectors of the associated symmetric matrix. ([Wikipedia](https://en.wikipedia.org/wiki/Principal_axis_theorem))
- **Ellipse**. A plane curve around two focal points for which the sum of the distances to the foci is constant. ([Wikipedia](https://en.wikipedia.org/wiki/Ellipse))
- **Precision matrix**. The matrix inverse of the covariance matrix. ([Wikipedia](https://en.wikipedia.org/wiki/Precision_(statistics)))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![2026-10-07 astrostat hn p26 ellipse](../../assets/images/2026-10-07_astrostat_hn_p26_ellipse.png)
*The contour $Q = k$ with its principal axes, semi-axes written $k/\lambda_i$ on the page (exact length $\sqrt{k/\lambda_i}$)* (Liguori, handwritten notes p. 26)

![2026-10-07 astrostat hn p27 correlation](../../assets/images/2026-10-07_astrostat_hn_p27_correlation.png)
*Uncorrelated against large correlation, and the tilt for negative and positive covariance* (Liguori, handwritten notes p. 27)

![Scatter of a bivariate Gaussian with the eigenvectors of its covariance matrix, scaled by the square roots of the eigenvalues|600](https://commons.wikimedia.org/wiki/Special:FilePath/GaussianScatterPCA.svg?width=700)
*Scatter of a bivariate Gaussian with the eigenvectors of its covariance matrix, scaled by the square roots of the eigenvalues* ([Commons file page](https://commons.wikimedia.org/wiki/File:GaussianScatterPCA.svg))

![Sample from a bivariate normal distribution with its error ellipses|600](https://commons.wikimedia.org/wiki/Special:FilePath/Multivariate_normal_sample.svg?width=700)
*Sample from a bivariate normal distribution with its error ellipses* ([Commons file page](https://commons.wikimedia.org/wiki/File:Multivariate_normal_sample.svg))

> Figures are from Prof. Liguori's handwritten notes and from Wikimedia Commons. Authors and licences are on each Commons file page.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Hessian of the log posterior and the parameter covariance matrix]]
- [[Joint credible regions and posterior contours in two parameters]]
- [[Parameter correlation and the degradation of marginalized error bars]]
- [[Parameter degeneracy and well-measured linear combinations]]
- [[QR algorithm for eigenvalues]]
- Source lecture note 2026-10-07 - Astro-Statistics and Cosmology
- Source pages handwritten notes pp. 25 to 27
- **Verify**. the board, the photo of the notes and the handwritten notes give the semi-axis lengths as $k/\lambda_i$. For the contour $Q = k$ the length is $\sqrt{k/\lambda_i}$, which is the form used above. Worth asking Prof. Liguori which convention he wants at the exam.

## Vault Connections

- **Prof source**: astrostat_handwritten_notes_2023.pdf, pp. 25, 26, 27
