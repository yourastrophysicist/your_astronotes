---
title: "Summary statistics and optimal data compression for likelihood-free inference"
type: zettel
created: 2026-12-16
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Summary statistics and optimal data compression for likelihood-free inference

> *Comparing a full data set with a full simulation is hopeless, so both are compressed to a few summary statistics $T$. For a Gaussian field the power spectrum is a lossless summary. For a non-Gaussian field the best summary is an open problem, solved case by case.*

---

## Why compress

The data and the simulations are huge, so $\Delta(d, s)$ almost never falls below a useful $\epsilon$. Use a statistic $T$, any function of the data,

$$\pi_\epsilon(\theta, s \mid d) \propto \mathbb 1\big[\Delta(T(d), T(s)) \le \epsilon\big]\,\pi(s \mid \theta)\,\pi(\theta).$$

## Optimal compression

Keep as much information about the parameters as possible. For a zero mean Gaussian field all the information is in the variance, so the power spectrum is sufficient, which is why the CMB map could be compressed to the $C_\ell$ ([[Two step CMB inference, power spectrum estimation then cosmological parameters]]), and why a Gaussian field does not need ABC. For non-Gaussian fields one must go beyond, using the physics of the problem or a more specific statistical characterisation of the data. Liguori called this an open problem.

## Context I added (not said in class)

With summaries, $\epsilon \to 0$ gives $\pi(\theta \mid T(d))$, equal to $\pi(\theta \mid d)$ only if $T$ is sufficient. A lossy $T$ broadens the posterior. Modern practice (score compression, MOPED, neural summaries trained to output $T \approx \hat\theta$) aims at near-sufficient summaries with one number per parameter.

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note** 2026-12-16 Astro-Statistics and Cosmology, Prof. Liguori (section 3)
- [[Approximate Bayesian computation, the epsilon kernel posterior when the likelihood cannot be written]]
- [[Neural density estimation, fitting a smooth density to all simulations instead of rejecting them]]
- [[Two step CMB inference, power spectrum estimation then cosmological parameters]]
- [[Power spectrum as the diagonal covariance in Fourier space, and the two step inference]]
- [[Why the CMB is a Gaussian random field, linear evolution, and smoothing the galaxy field]]
- [[Fisher information matrix and Cramer-Rao bound]]
