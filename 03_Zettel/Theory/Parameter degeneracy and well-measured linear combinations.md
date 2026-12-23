---
layout: "default"
title: "Parameter degeneracy and well-measured linear combinations"
---
# Parameter degeneracy and well-measured linear combinations

Two parameters are degenerate when they act on the data in the same way. The determinant of the Hessian goes to zero, the individual error bars diverge, and yet one linear combination of the parameters remains well measured.

## The limit of the determinant going to zero

From [[Parameter correlation and the degradation of marginalized error bars]], $\sigma_x^2 = -H_{22}/\det H$ and $\sigma_y^2 = -H_{11}/\det H$. As $H_{12}^2 \to H_{11}H_{22}$ the determinant goes to zero and both error bars go to infinity. Perfect degeneracy is $\det H = 0$. The closer the determinant is to zero, the stronger the degeneracy and the correlation.

## Geometric picture

Starting from $H_{12} = 0$ and increasing $\lvert H_{12}\rvert$, the ellipse rotates (clockwise or anticlockwise, depending on the sign), narrows along its minor axis and stretches along its major axis. For comparable $H_{11}$ and $H_{22}$ the major axis approaches an inclination of 45 degrees. In the limit one axis is infinite and the other stays finite.

## Example from the signal and background problem

Take the model of [[Poisson likelihood for a Gaussian peak on a flat background]] and let the width $w$ of the peak become much larger than the region covered by the detectors. The Gaussian is then flat over the data and

$$D_k \to n_0\,(A + B).$$

The data measure only the sum $A + B$. A given level can be produced by a larger signal or by a larger background, including the extremes $A = 0$ or $B = 0$, so neither amplitude can be determined. With $g_k \to 1$ the Hessian of that example becomes

$$-H \to S\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}, \qquad S = n_0^2\sum_k \frac{N_k}{D_k^2}, \qquad \det H = 0.$$

The eigenvector $(1, 1)/\sqrt{2}$ has eigenvalue $2S$, so the combination $A + B$ is well measured. The eigenvector $(1, -1)/\sqrt{2}$ has eigenvalue zero, so $A - B$ is unconstrained and the ellipse is infinite along that direction, at 45 degrees. The matrix form is worked out here, the verbal argument is from the lecture.

## Linear combinations

Rotating the axes of the parameter space onto the eigenvectors of the ellipse is a change of basis to linear combinations of the original parameters. One of them, along the narrow axis, has a small error bar. A degenerate problem therefore always measures something well. Whether that combination is useful depends on the physics.
- In the example the well measured combination mixes signal and noise, which is of little interest.
- If both parameters are physical, the combination is still a real constraint on the model, although it does not separate them.

## Failure of the Gaussian approximation

A very elongated ellipse means that the 95% contour lies far from the maximum, where the second order expansion is not reliable. The true contours are then usually curved, the so-called banana shape. The Gaussian analysis remains valuable as a diagnostic that reveals the degeneracy. Once it is found, the credible regions must be computed from the full posterior numerically.

## Cosmological examples mentioned in class

- **Amplitude of primordial fluctuations and optical depth to reionisation.** Scattering of CMB photons after reionisation lowers the temperature power spectrum by nearly the same factor at all but the largest angular scales. Raising the primordial amplitude $A_s$ raises it. The CMB temperature spectrum therefore measures the combination $A_s e^{-2\tau}$ far better than $A_s$ or $\tau$ alone.
- **Geometry and expansion history.** Changing the spatial curvature shifts the acoustic peaks left or right, and so does a change in the expansion rate, so curvature and expansion parameters are fairly, though not perfectly, degenerate (the geometric degeneracy).

## Breaking a degeneracy

Add data that respond differently to the two parameters, so that the new ellipse is tilted differently and the intersection is small. For $A_s$ and $\tau$ the standard choice is the large scale CMB polarisation, which is sensitive to $\tau$ alone. The recording is unclear on which probe was named in class. Experiment design starts from identifying the degeneracies of the parameter of interest.

## Wikipedia definitions

- **Correlation**. A statistical relationship between two random variables, usually the degree to which they are linearly related. ([Wikipedia](https://en.wikipedia.org/wiki/Correlation))
- **Cosmic microwave background**. Microwave radiation that fills all space in the observable universe, the relic radiation of the hot early universe. ([Wikipedia](https://en.wikipedia.org/wiki/Cosmic_microwave_background))
- **Reionization**. The process by which the neutral gas of the early universe was ionised again by the first stars and galaxies. ([Wikipedia](https://en.wikipedia.org/wiki/Reionization))
- **Eigenvalues and eigenvectors**. An eigenvector of a linear transformation keeps its direction and is scaled by the corresponding eigenvalue. ([Wikipedia](https://en.wikipedia.org/wiki/Eigenvalues_and_eigenvectors))
- **Determinant**. A scalar function of the entries of a square matrix. A matrix with zero determinant cannot be inverted. ([Wikipedia](https://en.wikipedia.org/wiki/Determinant))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![2026-10-07 astrostat hn p27 correlation](../../assets/images/2026-10-07_astrostat_hn_p27_correlation.png)
*Large correlation (case B), the ellipse stretched along one eigenvector and squeezed along the other* (Liguori, handwritten notes p. 27)

![astrostat phd p94 parameter sensitivity](../../assets/images/astrostat_phd_p94_parameter_sensitivity.png)
*Response of the CMB temperature spectrum to five parameters; curvature shifts the peaks sideways, the geometry degeneracy. The $\tau$ and amplitude case is not on this slide* (Liguori, "The Physics of the CMB", PhD lectures p. 94)

![All-sky CMB temperature map from nine years of WMAP data|600](https://commons.wikimedia.org/wiki/Special:FilePath/Ilc_9yr_moll4096.png?width=700)
*All-sky CMB temperature map from nine years of WMAP data* ([Commons file page](https://commons.wikimedia.org/wiki/File:Ilc_9yr_moll4096.png))

> Figures are from Prof. Liguori's handwritten notes and CMB lectures and from Wikimedia Commons. Authors and licences are on each Commons file page.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Parameter correlation and the degradation of marginalized error bars]]
- [[Error ellipse from the eigenvectors of the precision matrix]]
- [[Poisson likelihood for a Gaussian peak on a flat background]]
- [[Marginalized versus conditional parameter errors in Fisher forecasting]]
- [[CMB angular power spectrum estimator and cosmic variance]]
- [[Age-metallicity degeneracy]]
- Source lecture note 2026-10-07 - Astro-Statistics and Cosmology
- Source pages handwritten notes pp. 26 to 27
- **Verify**. the CMB part of the recording is noisy. The relation $A_s e^{-2\tau}$ and the name geometric degeneracy are the standard statements and were completed from the literature.

## Vault Connections

- **Prof source**: astrostat_handwritten_notes_2023.pdf, pp. 26, 27 and PhD_lectures.pdf, p. 94
