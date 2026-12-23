---
title: "Stationary and isotropic random fields, statistical homogeneity of cosmological fluctuations"
type: zettel
created: 2026-11-02
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - cosmology
  - statistics
---

# Stationary and isotropic random fields, statistical homogeneity of cosmological fluctuations

> *The map is not homogeneous, its statistics are.*

---

## Definitions
A random field assigns a random variable to each position. A stochastic process does so for time, a random process for space.

For two points, the covariance is generally $C(\vec x_1,\vec x_2)$.
- **Stationary:** $C$ depends only on $\vec x_2-\vec x_1$. Rigid translations change nothing.
- **Isotropic:** $C$ depends only on $\lvert\vec x_2-\vec x_1\rvert$. Rotations change nothing as well.

## In cosmology
Theory predicts distributions and correlations, not where a hot spot lies. The sky is one realisation. The Copernican principle is stated for the correlators: temperature depends on direction, but its two-point function depends only on separation.

---

## Figures

![astrostat slide134 random fields](../../assets/images/astrostat_slide134_random_fields.png)
*A random field as random variables indexed by position, the sea-surface example and the primordial density fluctuation* (slide 134)

## Wikipedia definitions

- **Random field**. A random function over a domain, usually a multidimensional space, so a random value at every point, or equivalently a family of random variables indexed by the points. ([Wikipedia](https://en.wikipedia.org/wiki/Random_field))
- **Gaussian random field**. A random field whose values at any set of points are jointly Gaussian (multivariate normal). In one dimension it is a Gaussian process. ([Wikipedia](https://en.wikipedia.org/wiki/Gaussian_random_field))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections

- **Parent MOC**: [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note**: 2026-11-02 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, p. 134
- [[Cosmological fluctuations as a Gaussian random field, data as signal plus noise]]
- [[Why the CMB is a Gaussian random field, linear evolution, and smoothing the galaxy field]]
- [[Power spectrum as the diagonal covariance in Fourier space, and the two step inference]]
