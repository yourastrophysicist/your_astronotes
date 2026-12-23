---
layout: "default"
title: "Gaussian process regression as conditioning of a multivariate Gaussian"
---
# Gaussian process regression as conditioning of a multivariate Gaussian

A Gaussian process treats the values of a function at any set of points as jointly Gaussian. Predicting the function at new points from data at known points is then nothing but the conditional of a multivariate Gaussian. Prof. Liguori mentioned it on 2026-10-14 as a method that "uses all the time this kind of formula", without going into detail.

## The idea in class

The data points along a line are assumed to move up and down around a central curve with correlated Gaussian fluctuations. The next point is extrapolated by conditioning on the points already measured. He added that it comes up a lot in machine learning.

## The formulas

Training inputs $X$ with observed values $\boldsymbol{y}$, test inputs $X_\ast$. A kernel $k(x, x')$ gives the covariances $K = k(X, X)$, $K_\ast = k(X, X_\ast)$, $K_{\ast\ast} = k(X_\ast, X_\ast)$. With independent Gaussian noise of variance $\sigma_n^2$ on the data and zero mean,

$$\begin{pmatrix}\boldsymbol{y} \\ \boldsymbol{f}_*\end{pmatrix} \sim \mathcal{N}\left(\boldsymbol{0}, \begin{pmatrix} K + \sigma_n^2 \mathbb{1} & K_* \\ K_*^T & K_{**}\end{pmatrix}\right).$$

Conditioning on $\boldsymbol{y}$,

$$\boldsymbol{f}_* \mid \boldsymbol{y} \sim \mathcal{N}\left(K_*^T(K + \sigma_n^2\mathbb{1})^{-1}\boldsymbol{y},\ K_{**} - K_*^T(K + \sigma_n^2\mathbb{1})^{-1}K_*\right).$$

## Two closure properties at once

- The block $K + \sigma_n^2\mathbb{1}$ is the sum of a signal covariance and an independent noise covariance ([[Sum of independent multivariate Gaussian vectors, convolution and addition of covariances]]).
- The prediction is the conditional mean and its error bar comes from the conditional covariance ([[Conditional of a multivariate Gaussian derived from the blocks of the precision matrix]]), the same formula as [[Gaussian inpainting of a masked sky map by conditioning]].

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Gaussian Process Regression in Light Curve Detrending]]
- [[Stellar activity signals and radial velocity jitter mitigation]]
- [[Multivariate Gaussian conditioning and marginalization]]
- Source lecture note 2026-10-14 - Astro-Statistics and Cosmology - Part 1
- **Verify**. The formulas are the standard ones (Rasmussen and Williams, *Gaussian Processes for Machine Learning*, 2006, chapter 2), added here. In class there were no formulas for this part.

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 45 to 48
