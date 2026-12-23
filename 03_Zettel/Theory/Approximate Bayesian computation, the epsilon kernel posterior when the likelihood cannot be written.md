---
title: "Approximate Bayesian computation, the epsilon kernel posterior when the likelihood cannot be written"
type: zettel
created: 2026-12-16
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Approximate Bayesian computation, the epsilon kernel posterior when the likelihood cannot be written

> *When no analytical likelihood exists but the data can be simulated, replace the likelihood by the question "does a simulation at these parameters look like the data, within a tolerance $\epsilon$". The result is an approximate posterior that becomes exact as $\epsilon \to 0$, at the price of an acceptance rate that goes to zero.*

---

## The problem

In many cosmological analyses (non-Gaussian fields, galaxy distributions with complicated selection and nonlinear evolution) the likelihood $\pi(d \mid \theta)$ cannot be written down. What can be done is to sample from it, by running a forward simulation of the data set at parameters $\theta$. Approximate Bayesian computation, also called likelihood-free inference, builds the posterior from simulations alone.

## The ABC posterior

Treat the simulated data set $s$ as an extra variable,

$$\pi_\epsilon(\theta, s \mid d) \propto \rho_\epsilon(d, s)\,\pi(s \mid \theta)\,\pi(\theta), \qquad \rho_\epsilon(d, s) = \mathbb 1\big[\Delta(d, s) \le \epsilon\big],$$

with $\Delta$ a distance, for example Euclidean. Marginalising the simulations,

$$\pi_\epsilon(\theta \mid d) = \int ds\,\pi_\epsilon(\theta, s \mid d) \propto \pi(\theta)\,P\big(\Delta(d, s) \le \epsilon \mid \theta\big).$$

## The two limits

As $\epsilon \to 0$ the normalised kernel $\rho_\epsilon/V_\epsilon$ tends to $\delta(d - s)$, the integral returns $\pi(d \mid \theta)$, and the posterior is exact. But with continuous data no simulation reproduces the data exactly, so at $\epsilon = 0$ "the rate of rejection becomes infinite" (Liguori). Small $\epsilon$ is accurate and expensive, large $\epsilon$ is cheap and broadened.

## Why it works

Prior times simulator samples the joint $\pi(\theta, s)$. Keeping $s \approx d$ by rejection is conditioning on the data, Bayes' theorem by counting, with the same efficiency collapse as [[Rejection sampling efficiency and the curse of dimensionality\|rejection sampling]] in large data spaces. In practice the data are compressed first ([[Summary statistics and optimal data compression for likelihood-free inference]]) and sampled with a chain ([[ABC-MCMC, Metropolis-Hastings with a forward simulation in place of the likelihood]]).

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note** 2026-12-16 Astro-Statistics and Cosmology, Prof. Liguori (section 2)
- [[Summary statistics and optimal data compression for likelihood-free inference]]
- [[ABC-MCMC, Metropolis-Hastings with a forward simulation in place of the likelihood]]
- [[ABC population Monte Carlo, moving a cloud of particles through a shrinking epsilon schedule]]
- [[Bayes theorem and recursive belief updating]]
- [[Marginalization and nuisance parameters]]
- [[Rejection sampling efficiency and the curse of dimensionality]]
- [[Approximate Gaussian likelihood for the pseudo-C_ell with a covariance from simulations]]
