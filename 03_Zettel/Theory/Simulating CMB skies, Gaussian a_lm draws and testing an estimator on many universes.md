---
title: "Simulating CMB skies, Gaussian a_lm draws and testing an estimator on many universes"
type: zettel
created: 2026-11-11
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - cosmology
  - statistics
---

# Simulating CMB skies, Gaussian a_lm draws and testing an estimator on many universes

> *The universe gives one sky. A simulation gives a thousand, and that is how "unbiased" and "cosmic variance" become things you can check.*

---

## The recipe (class, 2026-11-11)
1. Choose cosmological parameters $\vec\theta$.
2. Run a Boltzmann code (CAMB, CLASS, historically CMBFAST) to get $C_\ell^{\rm th}(\vec\theta)$.
3. For every $\ell$ and $m$ draw $a_{\ell m}$ from a zero mean Gaussian with variance $C_\ell^{\rm th}$, keeping $a_{\ell,-m} = (-1)^ma^\ast_{\ell m}$ so the map is real.
4. Build the map $\Delta T/T(\hat\gamma) = \sum_{\ell m}a_{\ell m}Y_{\ell m}(\hat\gamma)$, in practice with HEALPix (`healpy.synfast` does steps 3 and 4 in one call).
5. Repeat $N$ times. Each map is a different universe with the same statistics.

## What it checks
- On each map compute $\hat C_\ell^{(i)} = \frac{1}{2\ell+1}\sum_m\lvert a^{(i)}_{\ell m}\rvert^2$.
- **Unbiasedness**, $\frac1N\sum_i\hat C_\ell^{(i)}\to C_\ell^{\rm th}$ as $N\to\infty$.
- **Cosmic variance**, the scatter of $\hat C_\ell^{(i)}$ around $C_\ell^{\rm th}$, which stays with zero noise and full sky. Its relative variance is $2/(2\ell+1)$, see [[CMB angular power spectrum estimator and cosmic variance]].
- The same machinery, with mask, noise and beam added to each map, gives the covariance of the pseudo-$C_\ell$ used in [[Approximate Gaussian likelihood for the pseudo-C_ell with a covariance from simulations]].

## Why it matters
"Unbiased" is a statement about an average over many data sets that nature never gives us. Simulations stand in for that ensemble. Liguori said this picture is also the starting point of the Fisher matrix chapter, where the curvature of the likelihood is averaged over all possible data, see [[Fisher information matrix and Cramer-Rao bound]].

---

## Vault Connections

- **Parent MOC**: [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note**: 2026-11-11 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 153 to 154
- [[Statistical estimators, unbiasedness and the search for the best unbiased estimator]]
- [[Why the CMB is a Gaussian random field, linear evolution, and smoothing the galaxy field]]