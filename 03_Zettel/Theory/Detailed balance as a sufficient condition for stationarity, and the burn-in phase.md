---
layout: "default"
title: "Detailed balance as a sufficient condition for stationarity, and the burn-in phase"
---
# Detailed balance as a sufficient condition for stationarity, and the burn-in phase

The constructive criterion that turns the existence theorem of [[Irreducible, aperiodic and positive recurrent Markov chains, and the limiting distribution]] into a recipe, as given in the 2026-10-21 lecture. Notation $T(y \mid x)$ for the transition and $p$ for the distribution (in class the letters $p$ and $\pi$ swapped roles between the two halves).

## Definition

A Markov chain is **reversible** if there is a distribution $p$ on $\Omega$ such that

$$T(x \mid y)\, p(y) = T(y \mid x)\, p(x) \qquad \forall\, x, y \in \Omega .$$

This is **detailed balance**. The probability flow from $x$ to $y$ equals the flow back. Liguori's analogy is a chemical reaction where the rate of $A \to B$ equals the rate of $B \to A$, which fixes an equilibrium mixture.

## Proof that it gives stationarity

Sum the left hand side over $y$, use detailed balance, take $p(x)$ out, and use $\sum_y T(y \mid x) = 1$,

$$\sum_{y} T(x \mid y)\, p(y) = \sum_{y} T(y \mid x)\, p(x) = p(x) \sum_{y} T(y \mid x) = p(x) .$$

The first and last terms are the definition of a stationary distribution. So detailed balance is a **sufficient** condition. It shows that a stationary distribution exists and also tells us which one it is.

It is not necessary (chains can be stationary without being reversible), and it does not give convergence by itself. Irreducibility must still be checked, since a rule can satisfy detailed balance on two islands that never connect.

## The recipe

1. Choose a jumping rule that is easy to implement.
2. Check detailed balance with $p$ equal to the posterior.
3. Check that the chain can reach everywhere (irreducible).
4. Start anywhere and jump.

## Burn-in

The chain starts from an arbitrary point, not from the posterior. After a transient, the **burn-in phase**, each new jump is a draw from the posterior. Only from that point are the samples collected, histogrammed and used in Monte Carlo averages ([[Posterior averages as Monte Carlo sample means]]). How to tell when burn-in is over comes with the convergence diagnostics ([[MCMC convergence diagnostics and Gelman-Rubin statistic]]).

## Many rules, one condition

Any rule satisfying these conditions is a valid sampler, and they differ in how fast and how stably they converge. The course covers Metropolis-Hastings ([[Metropolis-Hastings algorithm and detailed balance]]), Gibbs sampling ([[Gibbs sampling and conditional state transitions]]) and Hamiltonian sampling, the last efficient up to millions of parameters.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Markov chains on a discrete state space, the Markov property and the transition matrix]]
- [[Irreducible, aperiodic and positive recurrent Markov chains, and the limiting distribution]]
- [[Metropolis-Hastings algorithm and detailed balance]]
- Source lecture note 2026-10-21 - Astro-Statistics and Cosmology (handwritten page and part 2, 00:00 to 08:00)

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 103 to 105 and notes_liguori_astrostatistics.pdf, Chapter 4
