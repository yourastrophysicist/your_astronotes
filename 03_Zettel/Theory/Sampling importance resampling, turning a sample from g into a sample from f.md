---
title: "Sampling importance resampling, turning a sample from g into a sample from f"
type: zettel
created: 2026-12-16
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Sampling importance resampling, turning a sample from g into a sample from f

> *Importance sampling gives averages under $f$ from draws of an easy $g$. Resampling those draws with replacement, with probabilities proportional to the weights $f/g$, gives a set of points that is itself a sample from $f$.*

---

## From importance sampling to resampling

To compute $\langle h\rangle_f = \int h\,f\,dx$ when $f$ cannot be sampled, pick an auxiliary $g$ that can ("Gaussian or whatever", Liguori) and write

$$\langle h\rangle_f = \int h\,\frac{f}{g}\,g\,dx \simeq \frac1N\sum_{i=1}^N w(x_i)\,h(x_i), \qquad w = \frac fg, \quad x_i \sim g \text{ independent}.$$

This gives mean values only. Resampling asks for points distributed as $f$.

## Recipe

1. Draw $x_1, \dots, x_N$ from $g$.
2. Compute $w_i = f(x_i)/g(x_i)$.
3. Normalise, $p_k = w_k/\sum_j w_j$.
4. Draw $x_1^\ast, \dots, x_N^\ast$ from $\\{x_k\\}$ with replacement, $P(x_i^\ast = x_k) = p_k$. Liguori's fisherman throws every fish back into the lake, so the same point can be caught many times.

## Why it works

For large $N$, $\frac1N\sum_j w_j \simeq \langle w\rangle_g = \int f\,dx$, a constant, so $P(x^\ast = x_k) \propto w_k$. The two draws use independent random numbers, so the density of a resampled point factorises, $p^\ast(x) \propto g(x)\,w(x) = f(x)$. Asymptotic in $N$.

## Context I added (not said in class)

$f$ is needed only up to a constant, which cancels in $p_k$, so unnormalised posteriors are fine. Resampling creates no information, the number of distinct points is at most $N$ and near the effective sample size $(\sum w)^2/\sum w^2$ when a few weights dominate. Name in the literature, sampling importance resampling (SIR), Rubin 1987.

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note** 2026-12-16 Astro-Statistics and Cosmology, Prof. Liguori (sections 12 to 14)
- [[Importance sampling]]
- [[Posterior averages as Monte Carlo sample means]]
- [[Rejection sampling efficiency and the curse of dimensionality]]
- [[ABC population Monte Carlo, moving a cloud of particles through a shrinking epsilon schedule]]
