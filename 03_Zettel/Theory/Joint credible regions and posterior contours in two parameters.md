---
layout: "default"
title: "Joint credible regions and posterior contours in two parameters"
---
# Joint credible regions and posterior contours in two parameters

With two parameters the credible interval becomes a region of the parameter plane. It is bounded by a contour of constant posterior density and contains a chosen fraction of the total probability.

## Definition

The 95% credible region is the domain $\mathcal{D}$ of smallest area that contains the maximum and satisfies

$$\int_{\mathcal{D}} p(A, B \mid \text{data}, I)\, dA\, dB = 0.95.$$

The same construction with 0.68 gives the 68% region. Smallest area at fixed probability content means that the boundary is a contour of constant posterior density, the two dimensional version of the highest posterior density interval.

## Construction by horizontal cuts

Picture the posterior as a surface over the $(A, B)$ plane with its height on the third axis.

1. Cut the surface with a plane of constant height $p = c$. The intersection is a closed contour in the parameter plane.
2. Integrate the posterior inside the contour to find its probability content.
3. Move the level $c$ up or down until the content equals 0.68 or 0.95.

For a general posterior the integration is numerical. It is feasible on a grid with two parameters and becomes very expensive in many dimensions.

## Gaussian shortcut

If the posterior is approximated by a bivariate Gaussian ([[Hessian of the log posterior and the parameter covariance matrix]]) the contours are ellipses $Q = k$ with $Q = \boldsymbol\delta^T \Sigma^{-1} \boldsymbol\delta$ and $\boldsymbol\delta = (x - x_0, y - y_0)^T$. Since $Q$ follows a $\chi^2$ distribution with two degrees of freedom, the content inside the contour is

$$P(Q \leq k) = 1 - e^{-k/2},$$

which gives $k = 2.30$ for 68.3%, $k = 5.99$ for 95% and $k = 6.18$ for 95.4%. These standard levels were mentioned in class without the numbers, the values here are the standard ones. The geometry of the ellipse is in [[Error ellipse from the eigenvectors of the precision matrix]].

## Joint region versus one parameter intervals

The projection of the 68% joint ellipse on one axis is wider than the 68% interval of that parameter alone. The one parameter interval $x_0 \pm \sigma_x$ comes from the marginal posterior and corresponds to $k = 1$, not $k = 2.30$.

## When the ellipse is not enough

If the 95% region reaches far from the maximum, the second order expansion is no longer valid there and the true contour is not an ellipse. Curved, banana shaped contours are typical of strongly degenerate parameters ([[Parameter degeneracy and well-measured linear combinations]]), and the region must then be computed from the full posterior.

## Wikipedia definitions

- **Credible interval**. In Bayesian statistics, an interval within which an unobserved parameter falls with a given probability. ([Wikipedia](https://en.wikipedia.org/wiki/Credible_interval))
- **Confidence region**. The multivariate generalisation of a confidence interval, an ellipse (the error ellipse) for a bivariate normal distribution. ([Wikipedia](https://en.wikipedia.org/wiki/Confidence_region))
- **Marginal distribution**. The distribution of a subset of random variables without reference to the values of the others. ([Wikipedia](https://en.wikipedia.org/wiki/Marginal_distribution))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Two dimensional Gaussian drawn as a surface|600](https://commons.wikimedia.org/wiki/Special:FilePath/Gaussian_2d_surface.png?width=700)
*A two dimensional Gaussian as a surface over the parameter plane, the bell that is cut at constant height* (Kopak999, CC BY-SA 4.0, Wikipedia "Gaussian function", [Commons file page](https://commons.wikimedia.org/wiki/File:Gaussian_2d_surface.png))

![2026-10-07 astrostat hn p22 contours](../../assets/images/2026-10-07_astrostat_hn_p22_contours.png)
*68% and 95% credible regions in the $(A, B)$ plane, with "simulate Poisson counts, compute the posterior, draw contours"* (Liguori, handwritten notes p. 22)

![Samples from a bivariate normal distribution with the 3 sigma ellipse and the two marginal distributions|600](https://commons.wikimedia.org/wiki/Special:FilePath/MultivariateNormal.png?width=700)
*Samples from a bivariate normal distribution with the 3 sigma ellipse and the two marginal distributions* ([Commons file page](https://commons.wikimedia.org/wiki/File:MultivariateNormal.png))

> Figures are from Prof. Liguori's handwritten notes and from Wikimedia Commons. Authors and licences are on each Commons file page.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Frequentist confidence intervals versus Bayesian credible regions]]
- [[Laplace quadratic approximation of the posterior]]
- [[Error ellipse from the eigenvectors of the precision matrix]]
- [[Hessian of the log posterior and the parameter covariance matrix]]
- [[Poisson likelihood for a Gaussian peak on a flat background]]
- Source lecture note 2026-10-07 - Astro-Statistics and Cosmology
- Source pages handwritten notes p. 22

## Vault Connections

- **Prof source**: astrostat_handwritten_notes_2023.pdf, p. 22
