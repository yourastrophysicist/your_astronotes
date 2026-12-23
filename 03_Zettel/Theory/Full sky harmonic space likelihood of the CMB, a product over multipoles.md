---
title: "Full sky harmonic space likelihood of the CMB, a product over multipoles"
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

# Full sky harmonic space likelihood of the CMB, a product over multipoles

> *Change basis and the $N_{\rm pix}\times N_{\rm pix}$ inversion becomes a list of variances.*

---

## Statement (slide 144)
On the full sky,

$$\mathcal L(a_{\ell m}\mid C_\ell) \propto \prod_{\ell m}\frac{1}{\sqrt{2\pi C_\ell}}\exp\left[-\frac12\frac{|a_{\ell m}|^2}{C_\ell}\right].$$

## Why it factorises
1. $a_{\ell m} = \int d\hat\gamma\,\frac{\Delta T}{T}(\hat\gamma)Y^\ast_{\ell m}(\hat\gamma)$ is linear in a Gaussian field, so the $a_{\ell m}$ are jointly Gaussian with zero mean.
2. Their covariance is $\langle a_{\ell m}a^\ast_{\ell'm'}\rangle = C_\ell\delta_{\ell\ell'}\delta_{mm'}$, diagonal.
3. Jointly Gaussian and uncorrelated means independent, so the density is a product ([[Uncorrelated versus independent random variables and the x squared counterexample]]).

Step 2 needs the integral over the **whole** sphere, where the $Y_{\ell m}$ are orthonormal. A mask breaks orthogonality and couples $\ell$ with $\ell'$ (slides 155 and 156).

## Counting real degrees of freedom
The map is real, so $a_{\ell,-m} = (-1)^m a^\ast_{\ell m}$. Per $\ell$ the independent real numbers are $a_{\ell0}$ (variance $C_\ell$) and $\mathrm{Re}\,a_{\ell m}$, $\mathrm{Im}\,a_{\ell m}$ for $m = 1,\dots,\ell$ (variance $C_\ell/2$ each), $2\ell+1$ in total. Then

$$-2\ln\mathcal L_\ell = \ln C_\ell + \frac{a_{\ell0}^2}{C_\ell} + \sum_{m=1}^{\ell}\left[2\ln C_\ell + \frac{2|a_{\ell m}|^2}{C_\ell}\right] + \text{const} = (2\ell+1)\left[\ln C_\ell + \frac{\hat C_\ell}{C_\ell}\right] + \text{const},$$

with $\hat C_\ell = \frac{1}{2\ell+1}\sum_{m=-\ell}^{\ell}\lvert a_{\ell m}\rvert^2$. The slide's product over all $m$ gives the same expression, so it is right up to a constant.

## Maximum
$\partial_{C_\ell}(-2\ln\mathcal L_\ell) = (2\ell+1)\left[\frac{1}{C_\ell} - \frac{\hat C_\ell}{C_\ell^2}\right] = 0$ gives $C_\ell = \hat C_\ell$. The estimator of [[CMB angular power spectrum estimator and cosmic variance]] is the maximum likelihood estimator, and $\hat C_\ell$ is a sufficient statistic, so the $a_{\ell m}$ compress to $\hat C_\ell$ with no loss. As a function of $\hat C_\ell$ this is the $\chi^2_{2\ell+1}$ (Gamma) shape of [[Exact CMB Wishart likelihood and Gaussian high-multipole limit]].

## With noise
For white uniform noise the noise multipoles are also diagonal, with variance $N_\ell$ ([[White uniform noise power spectrum, N_ell equal to the pixel variance times the pixel area]]). The data multipoles then have variance $C_\ell + N_\ell$, and $C_\ell \to C_\ell + N_\ell$ everywhere above (slide 147 adds the beam, $b_\ell^2C_\ell + N_\ell$).

---

## Figures

![astrostat slide144 signal covariance](../../assets/images/astrostat_slide144_signal_covariance.png)
*Diagonal covariance in harmonic space on the full sky, and the factorised likelihood* (slide 144)

## Wikipedia definitions

- **Sufficient statistic**. A function of the data that carries all the information the data hold about a parameter. ([Wikipedia](https://en.wikipedia.org/wiki/Sufficient_statistic))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections

- **Parent MOC**: [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note**: 2026-11-04 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, pp. 144, 155
- [[CMB pixel space likelihood, signal plus noise covariance and the inversion problem]]
- [[CMB signal covariance as the Legendre transform of the angular power spectrum]]
- [[Power spectrum as the diagonal covariance in Fourier space, and the two step inference]]