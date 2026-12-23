---
layout: "default"
title: "Metropolis-Hastings proposal scale, pilot chains and the fixed step rule"
---
# Metropolis-Hastings proposal scale, pilot chains and the fixed step rule

How to choose the Gaussian proposal $Q(\boldsymbol y \mid \boldsymbol x) = \mathcal N(\boldsymbol x, \Sigma_Q)$ of [[Metropolis-Hastings algorithm and detailed balance\|Metropolis-Hastings]], as given in the 2026-10-26 lecture.

## The two failure modes

- **Step much smaller than the posterior.** Almost every move is accepted, but the chain crawls, like taking tiny steps across a long distance. Burn-in and exploration take forever.
- **Step much larger than the posterior.** Almost every move lands in the tails and is rejected, the chain sits on the same point.

Both give a long correlation length and few independent samples. A high acceptance rate is not the goal in itself.

## The rule

1. Use a Gaussian, it is simple and fast to sample.
2. The proposal need not be a product of unit Gaussians. A multivariate Gaussian with a full covariance can have different widths per direction and off-diagonal terms, so the moves are oriented like the posterior ellipse (roughly diagonal for correlated parameters).
3. At least, set the step in each direction to the order of the expected size of the credible interval. If the final error on a parameter is about 0.1, propose steps of order 0.1 or 0.05, not 1.

## The circularity and two ways out

The size of the credible region is what we are trying to measure. Either
- **forecast it**, with a quick estimate of the final error bars (the Fisher matrix, later in the course), or
- **run a pilot chain**. Start with any proposal, run a short chain without waiting for convergence, read the rough size of the noisy contours, then **throw that chain away entirely** and start a new chain with the step fixed from that estimate. The pilot points are never reused.

## Why the step must stay fixed

The detailed balance proof assumed one fixed $Q(\boldsymbol y \mid \boldsymbol x)$ for the whole chain. Changing the step during a chain ($Q_1$ then $Q_2$) breaks detailed balance and can break convergence. Tuning happens between chains, never inside one. (Adaptive samplers that tune during the run exist, but they need extra conditions, and they were not part of the lecture.)

## Worked numbers

For a bivariate Gaussian with $\sigma_1 = 1.2$, $\sigma_2 = 0.9$, $\rho = -0.65$, isotropic steps of size $s$ gave acceptance 0.94 and $\tau_{\rm int} \approx 600$ at $s = 0.1$, acceptance 0.36 and $\tau_{\rm int} \approx 15$ at $s = 1.4$, acceptance 0.03 and $\tau_{\rm int} \approx 70$ at $s = 8$ ([[Homework 07 - Bivariate Gaussian, marginal and conditional intervals, Cholesky, Metropolis-Hastings and Gibbs\|homework 7]]). The best step is of the order of the posterior width.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Metropolis-Hastings algorithm and detailed balance]]
- [[Trace plots, burn-in, poor mixing and multiple chains]]
- [[MCMC convergence diagnostics and Gelman-Rubin statistic]]
- [[Fisher information matrix and Cramer-Rao bound]]
- Source lecture note 2026-10-26 - Astro-Statistics and Cosmology (part 1, 37:30 to 44:10)

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 104 to 111
