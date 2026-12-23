---
title: "White uniform noise power spectrum, N_ell equal to the pixel variance times the pixel area"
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

# White uniform noise power spectrum, N_ell equal to the pixel variance times the pixel area

> *Uncorrelated noise with the same variance everywhere is flat in $\ell$.*

---

## Assumptions (slide 145, "oversimplifying, but not too unrealistic")
1. The noise is Gaussian.
2. Noise in different pixels is uncorrelated, $\langle n(\hat\gamma_i)n(\hat\gamma_j)\rangle = C_n\delta_{ij}$.
3. The noise variance is the same in every pixel, $C_n$ does not depend on $i$.

## Derivation (class up to the pixelisation step, the rest from slide 146)
Noise multipoles, $n_{\ell m} = \int d\hat\gamma\,n(\hat\gamma)Y^\ast_{\ell m}(\hat\gamma)$. Their covariance,

$$\langle n_{\ell_im_i}n^*_{\ell_jm_j}\rangle = \int d\hat\gamma_i\,d\hat\gamma_j\,\langle n(\hat\gamma_i)n(\hat\gamma_j)\rangle\,Y^*_{\ell_im_i}(\hat\gamma_i)Y_{\ell_jm_j}(\hat\gamma_j).$$

Pixelise with $N$ pixels of area $\Delta\Omega$, $\int d\hat\gamma\,f \simeq \sum_{p=1}^{N}f(\hat\gamma_p)\Delta\Omega$,

$$\langle n_{\ell_im_i}n^*_{\ell_jm_j}\rangle \simeq (\Delta\Omega)^2\sum_{p,q=1}^{N}C_n\delta_{pq}\,Y^*_{\ell_im_i}(\hat\gamma_p)Y_{\ell_jm_j}(\hat\gamma_q) = C_n\Delta\Omega\underbrace{\sum_p\Delta\Omega\,Y^*_{\ell_im_i}(\hat\gamma_p)Y_{\ell_jm_j}(\hat\gamma_p)}_{\simeq\int d\hat\gamma\,Y^*Y\, =\, \delta_{\ell_i\ell_j}\delta_{m_im_j}}.$$

So

$$\boxed{\langle n_{\ell m}n^*_{\ell'm'}\rangle = N_\ell\,\delta_{\ell\ell'}\delta_{mm'}, \qquad N_\ell = C_n\Delta\Omega = \frac{4\pi C_n}{N_{\rm pix}}}$$

Diagonal and constant. The Kronecker delta of assumption 2 kills one pixel sum, the orthonormality of the $Y_{\ell m}$ does the rest.

## Reading it
- $C_n$ is the noise variance per pixel. For a fixed total observing time, smaller pixels get less time each, so $C_n \propto 1/\Delta\Omega$ and $N_\ell = C_n\Delta\Omega$ does not depend on how the map is pixelised. It is a property of the instrument.
- Flat $N_\ell$ against falling $C_\ell$ means noise wins at high $\ell$. Together with the beam (slide 147, $b_\ell^2C_\ell + N_\ell$) this sets $\ell_{\max}$ of COBE, WMAP and Planck (slide 148).
- If assumption 3 fails (uneven sky coverage) the noise is still diagonal in pixel space but not in harmonic space. If assumption 2 fails (stripes from $1/f$ noise) it is diagonal in neither.

---

## Figures

![astrostat slide145 noise covariance](../../assets/images/astrostat_slide145_noise_covariance.png)
*The three noise assumptions and the setup of the noise multipoles* (slide 145)

![astrostat slide146 noise power spectrum](../../assets/images/astrostat_slide146_noise_power_spectrum.png)
*Pixelised sums and the result $C_n\Delta\Omega\,\delta\delta$* (slide 146)

## Wikipedia definitions

- **White noise**. A random signal whose values at different points are uncorrelated with equal variance, so its power spectrum is flat. ([Wikipedia](https://en.wikipedia.org/wiki/White_noise))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections

- **Parent MOC**: [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note**: 2026-11-04 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, pp. 145, 146, 147
- [[CMB pixel space likelihood, signal plus noise covariance and the inversion problem]]
- [[Full sky harmonic space likelihood of the CMB, a product over multipoles]]
- [[CMB angular power spectrum estimator and cosmic variance]]
- [[Galaxy power spectrum and Poisson shot noise]]