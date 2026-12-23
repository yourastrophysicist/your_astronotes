---
title: "Power spectrum as the diagonal covariance in Fourier space, and the two step inference"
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

# Power spectrum as the diagonal covariance in Fourier space, and the two step inference

> *Stationarity turns an impossible covariance matrix into a list of variances.*

---

## Definitions
Let $\delta(\vec x) = (\rho-\bar\rho)/\bar\rho$, with $\xi(\vec x_2-\vec x_1) = \langle\delta(\vec x_1)\delta(\vec x_2)\rangle$ and

$$\delta(\vec x) = \int\frac{d^3k}{(2\pi)^3}\,\delta(\vec k)\,e^{i\vec k\cdot\vec x}, \qquad P(\vec k) = \int d^3x\,\xi(\vec x)\,e^{-i\vec k\cdot\vec x}.$$

## Derivation

$$\langle\delta(\vec k_1)\delta(\vec k_2)\rangle = \int d^3x_1\,d^3x_2\;\xi(\vec x_2-\vec x_1)\,e^{-i\vec k_1\cdot\vec x_1 - i\vec k_2\cdot\vec x_2}.$$

Put $\vec x_2 = \vec x_1+\vec r$. The $\vec r$ integral gives $P(\vec k_2)$. The $\vec x_1$ integral gives $(2\pi)^3\delta_D(\vec k_1+\vec k_2)$. So

$$\langle\delta(\vec k_1)\delta(\vec k_2)\rangle = (2\pi)^3\,\delta_D(\vec k_1+\vec k_2)\,P(k_1).$$

Different modes do not correlate. For a real field $\delta(-\vec k) = \delta^\ast(\vec k)$, so this is the variance of each mode.

## Why use it
With $10^7$ pixels the covariance has $10^7\times10^7$ entries. In Fourier space only the diagonal survives. Fourier coefficients of a Gaussian field are Gaussian, because the transform is linear.

## Two steps
1. Data to spectrum, the posterior of $P(k)$ given the field.
2. Spectrum to parameters, the posterior of $\theta$ given $P(k)$.

On the sphere plane waves become spherical harmonics, with $\langle a_{\ell m}a^\ast_{\ell'm'}\rangle = \delta_{\ell\ell'}\delta_{mm'}C_\ell$.

---

## Figures

![astrostat slide137 power spectrum](../../assets/images/astrostat_slide137_power_spectrum.png)
*Fourier pair of a stationary isotropic field, $\langle F(\vec k_1)F^\ast(\vec k_2)\rangle = (2\pi)^3 P(k)\,\delta^3(\vec k_1-\vec k_2)$, and Wiener-Khinchine (the slide's $F(\vec x)$ in the inverse transform should read $F(\vec k)$)* (slide 137)

![CMB temperature power spectrum|600](https://commons.wikimedia.org/wiki/Special:FilePath/PowerSpectrumExt.svg?width=700)
*The power spectrum of the CMB temperature anisotropy against angular scale, WMAP data with a theoretical model* ([Commons file page](https://commons.wikimedia.org/wiki/File:PowerSpectrumExt.svg), NASA/WMAP Science Team, public domain, as used on the Wikipedia article [Spectral density](https://en.wikipedia.org/wiki/Spectral_density))

## Wikipedia definitions

- **Spectral density**. How the power (variance) of a stationary signal is distributed over frequency, or over wavenumber for a field. ([Wikipedia](https://en.wikipedia.org/wiki/Spectral_density))
- **Gaussian random field**. A random field whose values at any set of points are jointly Gaussian (multivariate normal). In one dimension it is a Gaussian process. ([Wikipedia](https://en.wikipedia.org/wiki/Gaussian_random_field))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections

- **Parent MOC**: [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note**: 2026-11-02 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, p. 137
- [[Stationary and isotropic random fields, statistical homogeneity of cosmological fluctuations]]
- [[Why the CMB is a Gaussian random field, linear evolution, and smoothing the galaxy field]]
- [[CMB angular power spectrum estimator and cosmic variance]]
- [[Power spectrum estimation]]
