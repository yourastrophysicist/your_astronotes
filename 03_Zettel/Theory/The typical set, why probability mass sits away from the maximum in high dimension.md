---
title: "The typical set, why probability mass sits away from the maximum in high dimension"
type: zettel
created: 2026-11-02
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - MCMC
  - statistics
---

# The typical set, why probability mass sits away from the maximum in high dimension

> *What counts in an integral is density times volume, so the samples that matter lie in a thin shell, not at the peak.*

---

## Density against volume
An expectation is $\int f(q)\,\pi(q)\,d^Dq$. The mass element is $\pi\,d^Dq$. Near the maximum $\pi$ is large but the volume is tiny. Further out the density falls while the volume grows. The trade-off gives a narrow region, the **typical set**. For a unimodal posterior it is a thin shell around the maximum.

## Entropy analogy
With two dice, what matters is how many combinations give a total, not only the value of one outcome. Likewise many microstates realise one macrostate, and the typical set has the largest number of configurations.

## Why it matters
- A random walk step tends to leave the shell, so it is rejected.
- Hamiltonian trajectories conserve the posterior and move along it, with rare rejection.
- This is why [[Hamiltonian Monte Carlo, momenta, the joint posterior and conserved energy\|HMC]] is used with up to millions of parameters.

## Comp Astro angle (2026-12-14)
- In Zingales' Nested Sampling lecture (2026-12-14 Comp Astro L13, SL16–SL18, SL28), the posterior integral $\int_0^\infty p(V)\,dV(\lambda)$ highlights the competition between posterior **amplitude** $p(V)$ and differential **volume** $dV \propto r^{D-1}$ away from the MAP.
- Nested sampling quadrature weights $\hat{w}_i$ give posterior importance weights $\hat{p}_i = \hat{w}_i/\hat{\mathcal{Z}}$ that are directly proportional to the typical set.

---

## Wikipedia definitions

- **Typical set**. In information theory, the set of sequences of length $n$ whose probability is close to $2^{-nH(X)}$. By the asymptotic equipartition property it holds almost all the probability. ([Wikipedia](https://en.wikipedia.org/wiki/Typical_set))
- **Concentration of measure**. A function of many independent variables that depends only weakly on each one is nearly constant, concentrated around its median. ([Wikipedia](https://en.wikipedia.org/wiki/Concentration_of_measure))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections

- **Parent MOC**: [[Astro-Statistics_and_Cosmology_MOC]], [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-02 Astro-Statistics and Cosmology, Prof. Liguori, 2026-12-14 Comp Astro L13
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 125 to 126 and notes_liguori_astrostatistics.pdf, Section 4.4.9 (p. 68)
- [[Metropolis-Hastings algorithm and detailed balance]]
