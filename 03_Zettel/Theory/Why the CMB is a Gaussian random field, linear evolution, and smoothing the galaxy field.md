---
title: "Why the CMB is a Gaussian random field, linear evolution, and smoothing the galaxy field"
type: zettel
created: 2026-11-02
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - cosmology
  - CMB
---

# Why the CMB is a Gaussian random field, linear evolution, and smoothing the galaxy field

> *Gaussian start plus linear evolution gives a Gaussian observable, and non-linear fields recover this only after smoothing.*

---

## Definition
A field is Gaussian if, for any number $n$ and any choice of points, the joint distribution of its values is multivariate Gaussian.

## The CMB
- Inflaton fluctuations come from a very weakly interacting field, close to harmonic oscillators in the ground state, so the initial conditions are nearly Gaussian.
- $\delta T/T \sim 10^{-5}$, so the Einstein-Boltzmann system can be linearised.
- A linear transform of a Gaussian is Gaussian.

## Galaxies
Gravity is non-linear, so the galaxy field is strongly non-Gaussian. Structure forms hierarchically, small scales first. Averaged over boxes of about 10 Mpc the overdensity is still much less than 1, so the smoothed field is close to Gaussian, at the cost of losing small scale information.

## Consequence
With zero mean, the covariance holds everything. Odd moments vanish and even ones reduce to the two-point function.

---

## Figures

![astrostat slide132 inflation cmb lss](../../assets/images/astrostat_slide132_inflation_cmb_lss.png)
*From inflation to the CMB and the large-scale structure* (slide 132)

![astrostat slide136 gaussian random field](../../assets/images/astrostat_slide136_gaussian_random_field.png)
*A Gaussian random field is defined entirely by its mean and covariance* (slide 136)

![Planck CMB temperature map|600](https://commons.wikimedia.org/wiki/Special:FilePath/Cosmic_Microwave_Background_(CMB).jpeg?width=700)
*Temperature map of the cosmic microwave background measured by Planck, one realization of a Gaussian random field on the sphere* ([Commons file page](https://commons.wikimedia.org/wiki/File:Cosmic_Microwave_Background_(CMB).jpeg), ESA and the Planck Collaboration, CC BY 4.0, as used on the Wikipedia article [Cosmic microwave background](https://en.wikipedia.org/wiki/Cosmic_microwave_background))

## Wikipedia definitions

- **Gaussian random field**. A random field whose values at any set of points are jointly Gaussian (multivariate normal). In one dimension it is a Gaussian process. ([Wikipedia](https://en.wikipedia.org/wiki/Gaussian_random_field))
- **Cosmic microwave background**. The nearly uniform microwave radiation filling space, released at recombination. Its anisotropies, measured by COBE, WMAP and Planck, are summarized by a power spectrum. ([Wikipedia](https://en.wikipedia.org/wiki/Cosmic_microwave_background))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections

- **Parent MOC**: [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note**: 2026-11-02 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, pp. 132, 136
- [[Stationary and isotropic random fields, statistical homogeneity of cosmological fluctuations]]
- [[Cosmological fluctuations as a Gaussian random field, data as signal plus noise]]
- [[Cosmological inflation]]
