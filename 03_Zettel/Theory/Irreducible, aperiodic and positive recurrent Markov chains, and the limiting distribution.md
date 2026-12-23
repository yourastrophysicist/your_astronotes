---
layout: "default"
title: "Irreducible, aperiodic and positive recurrent Markov chains, and the limiting distribution"
---
# Irreducible, aperiodic and positive recurrent Markov chains, and the limiting distribution

Which [[Markov chains on a discrete state space, the Markov property and the transition matrix\|Markov chains]] can sample a posterior, as given in the 2026-10-21 lecture. Each property has a reason in terms of the final histogram.

## Three properties

- **Irreducible.** From any state every other state can be reached, maybe in several jumps. Otherwise the chain can be stuck in one region of parameter space and never histogram the rest. A chain split into two disconnected pieces is reducible.
- **Aperiodic.** A state has period $k$ if returns to it are possible only after multiples of $k$ steps. Aperiodic means $k = 1$. For an irreducible chain, one aperiodic state makes all states aperiodic.
- **Positive recurrent.** The mean recurrence time, the average number of steps to leave a state and come back, is finite for every state. If the walk diffuses away, or returns only after an infinite mean time, a chain of finite length puts almost nothing in each histogram bin.

## Stationary distribution

A distribution $p$ on $\Omega$ is **stationary** for the chain if one step leaves it unchanged,

$$p(y) = \sum_{x \in \Omega} T(y \mid x)\, p(x) .$$

The right hand side marginalises the joint $T(y \mid x)p(x)$ over the previous state. In matrix form $p = T p$, so $p$ is an eigenvector of $T$ with eigenvalue 1. Liguori's example, a frog with stationary 0.2, 0.1, 0.3, 0.4 on four rocks. Come back after three days and the probabilities of finding it on each rock are the same.

The point for inference. Once the chain is in its stationary distribution, **every jump is a draw from it**. If the stationary distribution is the posterior, histogramming the positions of the frog samples the posterior.

## The convergence theorem (stated in class without proof)

From an initial distribution $p_0$,

$$p_1 = T p_0, \qquad p_2 = T^2 p_0, \qquad p_n = T^n p_0 .$$

- A **finite, irreducible** chain admits a stationary distribution.
- If it is also **aperiodic and positive recurrent**, the limit

  $$\lim_{n\to\infty} \text{prob}(X_n = s \mid p_0) = p(s)$$

  exists, is unique, does not depend on $p_0$, and is the stationary distribution. The chain forgets its initial conditions.

## The practical gap

The theorem is about infinitely many steps, and the three properties are cumbersome to check for a given rule. What is needed is a constructive criterion that fixes the stationary distribution to be the posterior and is easy to verify. That is [[Detailed balance as a sufficient condition for stationarity, and the burn-in phase\|detailed balance]].

## A quick check of my own

A two state chain with $T(2 \mid 1) = a$ and $T(1 \mid 2) = b$ has $p = Tp$ solved by $p(1) = b/(a+b)$, $p(2) = a/(a+b)$. If $a = b = 1$ the chain alternates with period 2, $T^n p_0$ oscillates for $p_0 = (1, 0)$ and has no limit, although the stationary $(1/2, 1/2)$ exists. This is why aperiodicity is needed for convergence and not for existence (my own example, not from class).

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Markov chains on a discrete state space, the Markov property and the transition matrix]]
- [[Detailed balance as a sufficient condition for stationarity, and the burn-in phase]]
- [[MCMC convergence diagnostics and Gelman-Rubin statistic]]
- Source lecture note 2026-10-21 - Astro-Statistics and Cosmology (part 1, 23:00 to 57:00)

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 102 to 103 and notes_liguori_astrostatistics.pdf, Chapter 4
