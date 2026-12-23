---
title: "ABC population Monte Carlo, moving a cloud of particles through a shrinking epsilon schedule"
type: zettel
created: 2026-12-16
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# ABC population Monte Carlo, moving a cloud of particles through a shrinking epsilon schedule

> *Instead of one ABC chain, move a whole population of parameter points from the prior to the ABC posterior through a decreasing sequence of tolerances. At each step every point is pushed by a kernel and the set is resampled with importance weights, prior over the average kernel.*

---

## Targets

$\pi_0 = \pi$ and $\pi_t(\theta) \propto \pi(\theta)\,\mathbb 1[\rho(T(d), T(s)) < \epsilon_t]$ with $\epsilon_1 > \epsilon_2 > \dots > \epsilon_T$. The last one is the ABC posterior that [[ABC-MCMC, Metropolis-Hastings with a forward simulation in place of the likelihood\|ABC-MCMC]] would give. None of the $\pi_t$ can be sampled directly.

## Auxiliary distribution

Given $N$ points $\theta_t^{(i)} \sim \pi_t$ and a move kernel $K_{t+1}$ (for example Gaussian),

$$\eta_{t+1}(\theta) = \mathbb 1[\pi(\theta) > 0]\,\mathbb 1[\rho < \epsilon_{t+1}]\int d\theta'\,\pi_t(\theta')\,K_{t+1}(\theta \mid \theta'), \qquad \int d\theta'\,\pi_t\,K_{t+1} \simeq \frac1N\sum_{i=1}^N K_{t+1}\big(\theta \mid \theta_t^{(i)}\big).$$

The first factor keeps points inside the prior support, the second blocks simulations farther than the next tolerance, the third is the previous population moved by the kernel.

## Weights

With $f = \pi_{t+1}$ and $g = \eta_{t+1}$ in [[Sampling importance resampling, turning a sample from g into a sample from f\|importance resampling]], the indicators cancel and

$$w_{t+1}(\theta) \propto \frac{\pi(\theta)}{\frac1N\sum_{i=1}^N K_{t+1}\big(\theta \mid \theta_t^{(i)}\big)}.$$

Resample with replacement with these weights, and the new set is distributed as $\pi_{t+1}$. Repeat to $\epsilon_T$.

## Why it is faster, and why it is not enough

All points move at once, and the large early $\epsilon$ gives a forgiving acceptance that is tightened slowly, a "collective simulated annealing" (Liguori). Also called particle filtering, sequential Monte Carlo, population Monte Carlo. But each step still requires new simulations within $\epsilon_{t+1}$, so the rejection problem is reduced, not removed.

## Context I added (not said in class)

In practice (Beaumont et al. 2009, Toni et al. 2009) one draws a parent from the previous population, perturbs it, simulates, keeps it if $\rho < \epsilon_{t+1}$, repeats until $N$ are kept, then weights. With weighted previous particles the denominator is $\sum_i w_t^{(i)}K(\theta \mid \theta_t^{(i)})$, and Beaumont et al. take the kernel variance as twice the population variance. The ladder of distributions is the same idea as [[Thermodynamic integration and simulated annealing for the Bayesian evidence]].

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note** 2026-12-16 Astro-Statistics and Cosmology, Prof. Liguori (sections 10, 11, and 15 to 18)
- [[Approximate Bayesian computation, the epsilon kernel posterior when the likelihood cannot be written]]
- [[ABC-MCMC, Metropolis-Hastings with a forward simulation in place of the likelihood]]
- [[Sampling importance resampling, turning a sample from g into a sample from f]]
- [[Neural density estimation, fitting a smooth density to all simulations instead of rejecting them]]
- [[Importance sampling]]
- [[Metropolis-Hastings proposal scale, pilot chains and the fixed step rule]]
- [[Thermodynamic integration and simulated annealing for the Bayesian evidence]]
