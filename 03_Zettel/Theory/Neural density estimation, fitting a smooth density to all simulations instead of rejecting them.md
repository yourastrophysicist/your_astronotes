---
title: "Neural density estimation, fitting a smooth density to all simulations instead of rejecting them"
type: zettel
created: 2026-12-16
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Neural density estimation, fitting a smooth density to all simulations instead of rejecting them

> *Rejection based ABC keeps only simulations close to the data and wastes the rest. If the likelihood is assumed smooth, every simulation carries information about it, and a density fitted to all of them gives the posterior without rejection.*

---

## The waste

ABC builds an empirical histogram of simulations and keeps only the column next to the data. Columns of a histogram are independent of each other, so the far simulations say nothing.

## The assumption

If the histogram samples a smooth underlying likelihood, neighbouring columns are tied together. A simulation far from the data then says the posterior is low there, a near one says it is high, and all of them constrain one smooth fit at once (Liguori, 16 Dec preview).

## The fit

Fit a continuous density to the simulations by minimising a distance between the empirical distribution and the model, the Kullback-Leibler divergence. Many methods, some with neural networks ("neural") and some without, go under the name neural density estimation. Finding the best network is the state of the art. Details in the last lecture, Monday 21 Dec.

## Context I added (not said in class, to check against Monday)

Minimising $D_{\rm KL}$ from the empirical distribution to $q_\phi$ equals maximising $\sum_i \ln q_\phi$ over the simulated pairs $(\theta_i, s_i)$. One can learn $q_\phi(s \mid \theta)$, a neural likelihood, then sample it with MCMC, or $q_\phi(\theta \mid s)$, a neural posterior, then evaluate at $s = d$ (Papamakarios and Murray 2016, Alsing et al. 2019 for cosmology).

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note** 2026-12-16 Astro-Statistics and Cosmology, Prof. Liguori (section 19)
- [[ABC population Monte Carlo, moving a cloud of particles through a shrinking epsilon schedule]]
- [[Summary statistics and optimal data compression for likelihood-free inference]]
- [[Principle of maximum entropy in prior assignment]]
