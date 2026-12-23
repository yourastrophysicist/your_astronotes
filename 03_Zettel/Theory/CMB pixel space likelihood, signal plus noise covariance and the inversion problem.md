---
title: "CMB pixel space likelihood, signal plus noise covariance and the inversion problem"
type: zettel
created: 2026-11-04
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - cosmology
  - statistics
---

# CMB pixel space likelihood, signal plus noise covariance and the inversion problem

> *The likelihood of a CMB map is one Gaussian. Writing it down is easy, evaluating it is not.*

---

## Setting
Pixelise the sky into $N$ directions $\hat\gamma_i$ and collect the measured map in $\Delta = (\frac{\Delta T}{T}(\hat\gamma_1),\dots,\frac{\Delta T}{T}(\hat\gamma_N))$. Each pixel is signal plus noise, $\Delta_i = s_i + n_i$.

## Assumptions (slide 143)
1. $\boldsymbol s \sim \mathcal N(\boldsymbol 0, C_S)$, the CMB fluctuations, Gaussian with zero mean ([[Why the CMB is a Gaussian random field, linear evolution, and smoothing the galaxy field]]).
2. $\boldsymbol n \sim \mathcal N(\boldsymbol 0, C_N)$, the instrumental noise.
3. $\boldsymbol s$ and $\boldsymbol n$ are statistically independent, hence uncorrelated, $\langle s_in_j\rangle = \langle s_i\rangle\langle n_j\rangle = 0$.

## Derivation
The sum of independent Gaussian vectors is Gaussian ([[Sum of independent multivariate Gaussian vectors, convolution and addition of covariances]]). Its mean is $\boldsymbol 0 + \boldsymbol 0$. Its covariance is

$$\langle\Delta_i\Delta_j\rangle = \langle s_is_j\rangle + \langle s_in_j\rangle + \langle n_is_j\rangle + \langle n_in_j\rangle = C_S^{ij} + C_N^{ij},$$

since the two cross terms vanish by assumption 3. So, with $C = C_S + C_N$,

$$\boxed{\mathcal L(\Delta\mid C) = \frac{1}{(2\pi)^{N/2}\sqrt{\det C}}\exp\left[-\tfrac12\Delta^TC^{-1}\Delta\right]}$$

## Where the parameters are
The cosmological parameters $\theta$ enter only through $C_S(\theta)$, via $C_\ell(\theta)$ ([[CMB signal covariance as the Legendre transform of the angular power spectrum]]). They sit in the covariance, not in the mean, so this is not a Gaussian linear model and the posterior in $\theta$ is not Gaussian ([[Gaussian linear model, when a Gaussian likelihood gives a Gaussian posterior]]).

## The inversion problem
- $C_S$ is dense, because nearby pixels are correlated. $C_N$ is diagonal only for white noise.
- Each likelihood call needs $C^{-1}$ and $\det C$, an $\mathcal O(N^3)$ operation.
- Planck has $N_{\rm pix}\sim 5\times10^7$ (slide 148). Then $N^2\sim 2.5\times10^{15}$ entries, about $2\times10^{4}$ TB in double precision, and $N^3\sim10^{23}$ operations per call, inside an MCMC that needs many calls.
- The way out is a basis where $C$ is diagonal, [[Full sky harmonic space likelihood of the CMB, a product over multipoles]].

---

## Figures

![astrostat slide143 cmb likelihood](../../assets/images/astrostat_slide143_cmb_likelihood.png)
*Signal and noise as independent zero mean Gaussians, and the pixel space likelihood* (slide 143)

![astrostat slide141 cmb analysis nutshell](../../assets/images/astrostat_slide141_cmb_analysis_nutshell.png)
*From time ordered data to a map, to the power spectrum, to the parameters* (slide 141)

## Wikipedia definitions

- **Multivariate normal distribution**. The joint distribution of a random vector every linear combination of which is normally distributed, fixed by its mean vector and covariance matrix. ([Wikipedia](https://en.wikipedia.org/wiki/Multivariate_normal_distribution))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections

- **Parent MOC**: [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note**: 2026-11-04 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, pp. 141, 143, 148
- [[Cosmological fluctuations as a Gaussian random field, data as signal plus noise]]
- [[White uniform noise power spectrum, N_ell equal to the pixel variance times the pixel area]]
- [[Power spectrum as the diagonal covariance in Fourier space, and the two step inference]]