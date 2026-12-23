---
title: "Why a parameter estimation MCMC chain cannot give the evidence, importance sampling toward the peak"
type: zettel
created: 2026-12-02
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Why a parameter estimation MCMC chain cannot give the evidence, importance sampling toward the peak

> *A chain samples the posterior already normalised, so the evidence has been divided out. Using its points as quadrature nodes puts almost all of them at the peak and almost none in the tails, where the evidence still needs them.*

---

## Two tempting ideas and why they fail

The target is $\mathcal Z = \int d\theta\,\mathcal L(\theta)\,\pi(\theta)$, and a converged chain gives $\\{\theta_i\\}_{i=1}^N$ distributed as $p(\theta \mid D) = \mathcal L\pi/\mathcal Z$.

1. **Integrate the chain's posterior.** The histogram of the chain is the normalised posterior, so its integral is one by construction. $\mathcal Z$ cancelled in the Metropolis acceptance ratio and never entered the chain. That was the point of MCMC, and it is now the problem.
2. **Use the points as quadrature nodes**, Riemann style,

   $$\mathcal Z \approx \sum_{i=1}^N \mathcal L(\theta_i)\,\pi(\theta_i)\,\Delta\theta_i .$$

   $\mathcal L$ and $\pi$ can be evaluated anywhere, but the nodes are not a grid. Their density is proportional to the posterior, very dense at the peak and very sparse in the tails. Monte Carlo accuracy goes as $1/\sqrt{N_{\rm local}}$, so the bulk is accurate and the tails are poorly known.

## Importance sampling in reverse

Liguori's phrase. Importance sampling puts points where the integrand matters. The chain puts them where the likelihood peaks, which is right for the maximum posterior and the credible regions, and wrong for an integral whose value depends on the whole prior volume. To get a few thousand points in the tails one would need chains of millions of points.

## What follows

The evidence needs methods built for the normalisation.
- [[Thermodynamic integration and simulated annealing for the Bayesian evidence]], a sequence of chains from the prior ($\lambda = 0$) to the posterior ($\lambda = 1$).
- [[Nested sampling algorithm and Bayesian evidence computation]], shells of increasing likelihood through the prior volume.
- Special cases that do reuse the chain exactly, the [[Savage-Dickey density ratio for nested model comparison]], where only a one dimensional marginal at a single point is needed.

## Context I added (not said in class)

The harmonic mean estimator $1/\mathcal Z = \langle 1/\mathcal L\rangle_{\rm post}$ is the formal way of recycling a posterior chain. It is unbiased for $1/\mathcal Z$ but usually has infinite variance, because $1/\mathcal L$ is largest in the tails the chain does not visit. Same failure, same reason.

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture notes** 2026-12-02 Astro-Statistics and Cosmology, Prof. Liguori (section 4, [12:50] to [18:35])
- [[Why the Bayesian evidence is harder than parameter estimation, the tails and the prior normalisation]]
- [[Posterior averages as Monte Carlo sample means]]
- [[Monte Carlo integration and cursed dimensions]]
- [[Metropolis-Hastings algorithm and detailed balance]]
- [[Bayesian evidence and model selection]]
