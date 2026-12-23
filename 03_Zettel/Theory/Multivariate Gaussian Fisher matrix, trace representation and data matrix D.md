---
title: "Multivariate Gaussian Fisher matrix, trace representation and data matrix D"
type: zettel
created: 2026-11-16
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Multivariate Gaussian Fisher matrix, trace representation and data matrix D

> *Writing the Gaussian log-likelihood as a single matrix trace isolates the parameter dependence in the mean and covariance before differentiating.*

---

## Setup for a parameter-dependent Gaussian likelihood

For an $N$-dimensional data vector $\vec x$ drawn from a multivariate normal distribution whose mean $\vec\mu(\vec\theta)$ and covariance $C(\vec\theta)$ both depend on parameters $\vec\theta$,

$$\mathcal L(\vec x\mid\vec\theta) = \frac{1}{(2\pi)^{N/2}(\det C)^{1/2}}\exp\left[-\frac{1}{2}(\vec x - \vec\mu)^T C^{-1}(\vec x - \vec\mu)\right].$$

Taking $-2\ln\mathcal L$ drops the square root and half factors,

$$-2\ln\mathcal L = N\ln(2\pi) + \ln\det C + (\vec x - \vec\mu)^T C^{-1}(\vec x - \vec\mu).$$

## Trace and data matrix rewrite (slide 193)

Two algebraic identities put both parameter-dependent terms under one trace.

1. Because $C$ is symmetric and positive definite, diagonalising $C = O\Lambda O^T$ turns $\ln\det C = \sum_i \ln\lambda_i$ into

   $$\ln\det C = \operatorname{Tr}[\ln C].$$

2. Defining the symmetric **data matrix** $D(\vec x, \vec\theta)$ with entries

   $$D_{ij} \equiv (x_i - \mu_i)(x_j - \mu_j),$$

   the quadratic form becomes

   $$(\vec x - \vec\mu)^T C^{-1}(\vec x - \vec\mu) = \sum_{i,j} (C^{-1})_{ij}(x_i - \mu_i)(x_j - \mu_j) = \operatorname{Tr}[C^{-1}D].$$

Combining both pieces yields the compact starting point for the Tegmark et al. (1997) Fisher derivation,

$$-2\ln\mathcal L = \mathrm{const} + \operatorname{Tr}\left[\ln C + C^{-1}D\right].$$

Differentiating twice with respect to $\theta_\alpha$ and $\theta_\beta$ and taking the ensemble average using $\langle D\rangle = C$, $\langle D_{,\alpha}\rangle = 0$ and $\langle D_{,\alpha\beta}\rangle = \vec\mu_{,\alpha}\vec\mu_{,\beta}^T + \vec\mu_{,\beta}\vec\mu_{,\alpha}^T$ leads directly to the two-term Gaussian Fisher matrix in [[Fisher information matrix and Cramer-Rao bound]].

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note** 2026-11-16 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slide 193
- [[Fisher information matrix and Cramer-Rao bound]]
- [[Covariance of a multivariate Gaussian from the derivative of the log determinant]]
- [[Multivariate Gaussian density, mean vector and covariance matrix]]
