---
title: "ABC-MCMC, Metropolis-Hastings with a forward simulation in place of the likelihood"
type: zettel
created: 2026-12-16
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# ABC-MCMC, Metropolis-Hastings with a forward simulation in place of the likelihood

> *Walk through parameter space as in Metropolis-Hastings, but at each proposed point run a full simulation instead of evaluating a likelihood. Accept only if the simulated summaries land within $\epsilon$ of the observed ones. The histogram of the accepted parameters is the ABC posterior.*

---

## Algorithm

Initialise $\theta_0$ (for example from the prior). At each $t$, propose $\theta' \sim q(\theta' \mid \theta_t)$, simulate $s' \sim \pi(s \mid \theta')$, compute $T(s')$, and accept with

$$\alpha = \min\left\{1,\; \frac{\rho_\epsilon\big(T(d), T(s')\big)\,\pi(\theta')\,q(\theta_t \mid \theta')}{\rho_\epsilon\big(T(d), T(s_t)\big)\,\pi(\theta_t)\,q(\theta' \mid \theta_t)}\right\},$$

otherwise stay and count the current point again.

## Why it collapses to "accept if close"

The current point was accepted before, so the denominator kernel is 1. The numerator kernel is 1 or 0. For a symmetric $q$ and flat prior, accept if $\Delta(T(d), T(s')) \le \epsilon$, reject otherwise. In general the points that pass are still accepted with the ratio of prior times proposal (Marjoram et al. 2003).

## Why it converges

Same detailed balance proof as [[Metropolis-Hastings algorithm and detailed balance\|Metropolis-Hastings]], with $\pi_\epsilon$ as target. The proposal on the pair is $q(\theta' \mid \theta)\,\pi(s' \mid \theta')$, and the simulator density also appears in the target, so it cancels and no likelihood is ever evaluated.

## The cost

One full simulation per proposal (hours on a supercomputer for a cosmological box), many rejections at small $\epsilon$, thousands of accepted points needed. Simulating the summaries directly (a power spectrum in seconds) helps. Liguori noted it is fine when the problem is not too complex in simulation cost and dimensionality, "but that's definitely not our case", hence faster methods ([[ABC population Monte Carlo, moving a cloud of particles through a shrinking epsilon schedule]]).

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note** 2026-12-16 Astro-Statistics and Cosmology, Prof. Liguori (sections 4 to 8)
- [[Approximate Bayesian computation, the epsilon kernel posterior when the likelihood cannot be written]]
- [[Summary statistics and optimal data compression for likelihood-free inference]]
- [[ABC population Monte Carlo, moving a cloud of particles through a shrinking epsilon schedule]]
- [[Metropolis-Hastings algorithm and detailed balance]]
- [[Detailed balance as a sufficient condition for stationarity, and the burn-in phase]]
- [[Metropolis-Hastings proposal scale, pilot chains and the fixed step rule]]
- [[Rejection sampling efficiency and the curse of dimensionality]]
- [[Posterior averages as Monte Carlo sample means]]
