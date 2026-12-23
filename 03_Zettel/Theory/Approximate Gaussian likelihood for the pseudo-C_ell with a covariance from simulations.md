---
title: "Approximate Gaussian likelihood for the pseudo-C_ell with a covariance from simulations"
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

# Approximate Gaussian likelihood for the pseudo-C_ell with a covariance from simulations

> *When the exact likelihood of the corrected pseudo-$C_\ell$ cannot be written, use a quadratic form and get its covariance from simulations, once.*

---

## The form (slide 157)

$$\chi^2 = \sum_{\ell\ell'}\big(\hat Z_\ell - Z_\ell(\theta)\big)\,{\rm Cov}^{-1}_{\ell\ell'}\,\big(\hat Z_{\ell'} - Z_{\ell'}(\theta)\big) + \text{const}$$

- $\hat Z$ is a function of the measured (mask corrected) pseudo-$C_\ell$, $Z(\theta)$ the same function of the theory $C_\ell$. The function is chosen by expanding the true likelihood. For Planck, $Z = C_\ell$ itself was enough, a plain Gaussian approximation. A better approximation means a nonlinear $Z$.
- ${\rm Cov}$ is the covariance of $\hat Z$, not of the $a_{\ell m}$.

## Recipe (class, 2026-11-09)
1. Extract the pseudo-$C_\ell$ from the map and correct for the mask with $M^{-1}$ ([[Sky mask breaks isotropy, the coupling kernel that mixes multipoles on the cut sky]]).
2. Simulate the sky tens of thousands of times with everything (noise, mask, beam, foregrounds), at one fiducial cosmology, for example the best fit of the previous experiment.
3. Compute the pseudo-$C_\ell$ of each simulation and average the products to get ${\rm Cov}_{\ell\ell'}$. It is a few thousand by a few thousand, so it can be inverted.
4. Run the chain. Each step calls the $C_\ell$ code at the new $\theta$ (plus noise and foreground terms), evaluates $\chi^2$ with the fixed covariance, and applies the Metropolis-Hastings ratio.

## Why the covariance can stay fixed
Strictly it depends on cosmology. Recomputing it at each step means months of supercomputing per step. The error bars are small enough that the variation over the region the chain explores is negligible, and the quadratic form is already an approximation, so a slightly better covariance does not change the result much.

## What compression bought
The simulations do not remove any complication of the cut sky. What they buy is size. The matrix to invert went from $N_{\rm pix}^2\sim10^{14}$ entries to $\ell_{\max}^2\sim10^7$.

---

## Figures

![astrostat slide157 approximate quadratic likelihood](../../assets/images/astrostat_slide157_approximate_quadratic_likelihood.png)
*The quadratic likelihood and the Planck recipe* (slide 157)

![astrostat slide153 pseudo cl simulations](../../assets/images/astrostat_slide153_pseudo_cl_simulations.png)
*Pseudo-$C_\ell$ of simulated maps (dots) around the input spectrum (yellow). Each chain step draws a new yellow line* (slide 153)

---

## Vault Connections

- **Parent MOC**: [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note**: 2026-11-09 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, pp. 153, 157
- [[Two step CMB inference, power spectrum estimation then cosmological parameters]]
- [[Exact CMB Wishart likelihood and Gaussian high-multipole limit]]
- [[From maximum posterior to chi-square minimisation to least squares fitting]]
- [[Metropolis-Hastings algorithm and detailed balance]]
