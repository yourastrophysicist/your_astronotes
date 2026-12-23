---
title: "CMB signal covariance as the Legendre transform of the angular power spectrum"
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

# CMB signal covariance as the Legendre transform of the angular power spectrum

> *Isotropy means the correlation of two pixels knows only the angle between them.*

---

## Statement (slide 144, with the $1/4\pi$ restored)

$$\boxed{C_S^{ij} \equiv \left\langle\frac{\Delta T}{T}(\hat\gamma_i)\frac{\Delta T}{T}(\hat\gamma_j)\right\rangle = \sum_{\ell}\frac{2\ell+1}{4\pi}\,C_\ell\,P_\ell(\cos\theta_{ij})}$$

with $\cos\theta_{ij} = \hat\gamma_i\cdot\hat\gamma_j$. The slide and the class page write $\sum_\ell(2\ell+1)C_\ell P_\ell$, without $1/4\pi$.

## Derivation
Insert the expansion $\frac{\Delta T}{T}(\hat\gamma) = \sum_{\ell m}a_{\ell m}Y_{\ell m}(\hat\gamma)$. The map is real, so use the conjugate for the second factor,

$$C_S^{ij} = \sum_{\ell m}\sum_{\ell'm'}\langle a_{\ell m}a^*_{\ell'm'}\rangle\,Y_{\ell m}(\hat\gamma_i)Y^*_{\ell'm'}(\hat\gamma_j).$$

Statistical isotropy gives $\langle a_{\ell m}a^\ast_{\ell'm'}\rangle = C_\ell\delta_{\ell\ell'}\delta_{mm'}$, so

$$C_S^{ij} = \sum_\ell C_\ell\sum_{m=-\ell}^{\ell}Y_{\ell m}(\hat\gamma_i)Y^*_{\ell m}(\hat\gamma_j).$$

The addition theorem, $\sum_m Y_{\ell m}(\hat\gamma_i)Y^\ast_{\ell m}(\hat\gamma_j) = \frac{2\ell+1}{4\pi}P_\ell(\cos\theta_{ij})$, closes it.

## Inverse
Orthogonality, $\int_{-1}^{1}P_\ell(\mu)P_{\ell'}(\mu)\,d\mu = \frac{2}{2\ell+1}\delta_{\ell\ell'}$, inverts the sum,

$$C_\ell = 2\pi\int_{-1}^{1}\xi(\mu)\,P_\ell(\mu)\,d\mu, \qquad \xi(\cos\theta_{ij}) = C_S^{ij}.$$

So $\xi(\theta)$ and $C_\ell$ are a transform pair, the sphere's version of Wiener-Khinchin ([[Power spectrum as the diagonal covariance in Fourier space, and the two step inference]]).

## Checks
- One pixel, $\theta = 0$, $P_\ell(1) = 1$, so the map variance is $\langle(\Delta T/T)^2\rangle = \sum_\ell\frac{2\ell+1}{4\pi}C_\ell$. This is why $\ell(\ell+1)C_\ell/2\pi$ is plotted, it is roughly the variance per $\ln\ell$.
- $C_S^{ij}$ depends on $i, j$ only through $\theta_{ij}$, that is isotropy.

## Consequence
$P_\ell(\cos\theta_{ij}) \neq 0$ for $i \neq j$, so different pixels are correlated and $C_S$ is a dense $N_{\rm pix}\times N_{\rm pix}$ matrix ([[CMB pixel space likelihood, signal plus noise covariance and the inversion problem]]).

---

## Figures

![astrostat slide144 signal covariance](../../assets/images/astrostat_slide144_signal_covariance.png)
*Signal covariance as a Legendre series, dense in pixel space, diagonal in harmonic space on the full sky. The sum should carry $(2\ell+1)/4\pi$* (slide 144)

![Legendre polynomials|550](https://commons.wikimedia.org/wiki/Special:FilePath/Legendrepolynomials6.svg?width=650)
*The first six Legendre polynomials on $[-1, 1]$* ([Commons file page](https://commons.wikimedia.org/wiki/File:Legendrepolynomials6.svg), Geek3, CC BY-SA 3.0, as used on the Wikipedia article [Legendre polynomials](https://en.wikipedia.org/wiki/Legendre_polynomials))

## Wikipedia definitions

- **Legendre polynomials**. Orthogonal polynomials $P_\ell$ on $[-1,1]$ with $\int P_\ell P_{\ell'} = \frac{2}{2\ell+1}\delta_{\ell\ell'}$ and $P_\ell(1) = 1$. ([Wikipedia](https://en.wikipedia.org/wiki/Legendre_polynomials))
- **Spherical harmonics, addition theorem**. $P_\ell(\hat x\cdot\hat y) = \frac{4\pi}{2\ell+1}\sum_m Y_{\ell m}(\hat x)Y^\ast_{\ell m}(\hat y)$. ([Wikipedia](https://en.wikipedia.org/wiki/Spherical_harmonics#Addition_theorem))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections

- **Parent MOC**: [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note**: 2026-11-04 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, p. 144
- [[CMB angular power spectrum estimator and cosmic variance]]
- [[Stationary and isotropic random fields, statistical homogeneity of cosmological fluctuations]]
- [[Full sky harmonic space likelihood of the CMB, a product over multipoles]]