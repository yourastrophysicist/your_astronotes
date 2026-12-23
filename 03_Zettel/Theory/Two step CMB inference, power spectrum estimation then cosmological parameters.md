---
title: "Two step CMB inference, power spectrum estimation then cosmological parameters"
type: zettel
created: 2026-11-09
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - cosmology
  - statistics
---

# Two step CMB inference, power spectrum estimation then cosmological parameters

> *Ten million pixels carry the same information about the parameters as a few thousand $C_\ell$, so estimate the $C_\ell$ first and fit the parameters to them.*

---

## The brute force route and why it fails
Pixel likelihood with the parameters in the covariance, $\mathcal L(\Delta\mid\theta)\propto(\det C(\theta))^{-1/2}e^{-\frac12\Delta^TC(\theta)^{-1}\Delta}$. A Metropolis-Hastings chain on $\theta$ needs $C^{-1}$ at every step, with $N_{\rm pix}\sim10^7$. COBE papers did simple chi-square minimisation, later 90s papers [[Newton-Raphson maximisation of the log posterior\|Newton-Raphson]], and both need the inversion.

On the full sky with white uniform noise the harmonic covariance is diagonal,

$$\ln\mathcal L(\theta) = -\sum_{\ell m}\left[\frac{|a_{\ell m}|^2}{C_\ell(\theta)+N_\ell} + \ln\big(C_\ell(\theta)+N_\ell\big)\right] + \text{const},$$

and a chain is easy (this is the exercise Liguori offered on 2026-11-09, with $\Omega_m$ and $\sigma_8$ injected in a simulated map). Real data (mask, uneven noise, beam) make it dense again, see [[Sky mask breaks isotropy, the coupling kernel that mixes multipoles on the cut sky]].

## The split (class, 2026-11-09)
All the $\theta$ dependence sits in the diagonal of the covariance, the $C_\ell$. A zero mean Gaussian is fixed by its covariance, so the $C_\ell$ are a sufficient statistic, "a zip file" of the map.
1. **Power spectrum estimation.** Treat the $C_\ell$ as the parameters and produce an estimate $\hat C_\ell$ from the $a_{\ell m}$. It is a function of the data, so a random variable.
2. **Parameter estimation.** Write a new likelihood $\mathcal L(\hat C\mid\theta)$ and sample $P(\theta\mid\hat C)\propto\mathcal L(\hat C\mid\theta)\pi(\theta)$. The data vector is now a few thousand long.

Nothing is lost on $\theta$, because nothing about $\theta$ was outside the $C_\ell$. The same split is used for galaxy surveys as long as the field is Gaussian.

## The catch
- Brute force step 1 is the same problem again (maximise the pixel likelihood in the $C_\ell$, still $C^{-1}$). The way out is the cheap pseudo-$C_\ell$, $\hat C_\ell = \frac{1}{2\ell+1}\sum_m\lvert a_{\ell m}\rvert^2$, see [[CMB angular power spectrum estimator and cosmic variance]].
- $\hat C_\ell$ is not Gaussian (gamma distributed), Gaussian only above $\ell\approx30$. So low $\ell$ keep a full pixel likelihood (low resolution makes it affordable) and high $\ell$ use the pseudo-$C_\ell$. See [[Exact CMB Wishart likelihood and Gaussian high-multipole limit]].
- On the cut sky the pseudo-$C_\ell$ needs the mask correction and an approximate likelihood, see [[Approximate Gaussian likelihood for the pseudo-C_ell with a covariance from simulations]].

---

## Figures

![astrostat slide149 power spectrum estimation](../../assets/images/astrostat_slide149_power_spectrum_estimation.png)
*Why the pixel likelihood cannot be maximised directly* (slide 149)

![astrostat slide151 two step compression](../../assets/images/astrostat_slide151_two_step_compression.png)
*Lossless compression from millions of pixels to thousands of $C_\ell$* (slide 151)

## Wikipedia definitions

- **Sufficient statistic**. A function of the data that contains all the information the data carry about a parameter. ([Wikipedia](https://en.wikipedia.org/wiki/Sufficient_statistic))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections

- **Parent MOC**: [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note**: 2026-11-09 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, pp. 149, 151
- [[Power spectrum as the diagonal covariance in Fourier space, and the two step inference]]
- [[CMB pixel space likelihood, signal plus noise covariance and the inversion problem]]
- [[Full sky harmonic space likelihood of the CMB, a product over multipoles]]
- [[Metropolis-Hastings algorithm and detailed balance]]
