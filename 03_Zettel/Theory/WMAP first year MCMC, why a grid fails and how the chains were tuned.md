---
title: "WMAP first year MCMC, why a grid fails and how the chains were tuned"
type: zettel
created: 2026-11-11
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - cosmology
  - statistics
  - mcmc
---

# WMAP first year MCMC, why a grid fails and how the chains were tuned

> *The paper that brought Markov chain Monte Carlo into cosmology explained every step, which is why it is still the best place to see the method whole.*

---

## The paper
Verde et al. 2003, "First Year Wilkinson Microwave Anisotropy Probe (WMAP) Observations, Parameter Estimation Methodology", ApJS 148, 195 (arXiv:astro-ph/0302218). Led by Licia Verde. Liguori calls it the first systematic use of MCMC on one cosmological data set.

## Why not a grid
Six parameters, about 20 points per parameter, $20^6 = 6.4\times10^7$ theory spectra. With a Boltzmann code taking seconds per model this is years of CPU (the class quoted about 1200 days). The cost of a grid grows as $n^d$, a chain does not. See [[Monte Carlo integration and cursed dimensions]].

## The steps, as read in class (2026-11-11)
1. **Posterior** $\propto$ prior $\times\ \mathcal L(\hat C_\ell\mid\vec\theta)$, with the pseudo-$C_\ell$ as data, see [[Two step CMB inference, power spectrum estimation then cosmological parameters]].
2. **Likelihood**. Full sky Gaussian form written in the pseudo-$C_\ell$, keeping the normalisation because the parameters sit in the variance. On the real sky an approximate quadratic form with a Monte Carlo covariance and non Gaussian corrections, see [[Approximate Gaussian likelihood for the pseudo-C_ell with a covariance from simulations]].
3. **Reparametrise** to remove degeneracies. Curvature and $H_0$ both move the first peak, so the chain samples the angle of the sound horizon $\theta_A$, and $H_0$ from elsewhere enters as a prior. See [[Parameter degeneracy and well-measured linear combinations]].
4. **Step size** from short preliminary chains with a guessed covariance, then fixed. Too large, few acceptances. Too small, slow mixing.
5. **Several chains** (four), uniform priors over physically interesting ranges, convergence checked with Gelman-Rubin, see [[MCMC convergence diagnostics and Gelman-Rubin statistic]]. Class figure, about 30,000 steps per chain for six parameters.
6. **Diagnostics figure**. Trace plot with a burn-in of a few hundred steps. Two chains in the amplitude and spectral index plane, each on one side of the ellipse, the picture of poor mixing that more steps cure.

## Why the contours look Gaussian
Not because the model is linear, but because the error bars are small enough for the quadratic expansion of the log posterior, see [[Laplace quadratic approximation of the posterior]].

---

## Vault Connections

- **Parent MOC**: [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note**: 2026-11-11 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 111 to 122
- [[Metropolis-Hastings algorithm and detailed balance]]
- [[COBE, WMAP and Planck, resolution, ell_max and why precision made the analysis harder]]