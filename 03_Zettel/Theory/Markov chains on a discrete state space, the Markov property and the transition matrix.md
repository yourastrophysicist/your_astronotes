---
layout: "default"
title: "Markov chains on a discrete state space, the Markov property and the transition matrix"
---
# Markov chains on a discrete state space, the Markov property and the transition matrix

The object behind MCMC, as defined in the 2026-10-21 lecture. The parameter space is discretised on a grid, and the continuum is reached by refining it (the physicist's shortcut, the rigorous continuous theory is much harder).

## Stochastic process on a discrete state space

A stochastic process sends a discrete time $t = 1, 2, 3, \dots$ to a random variable $X_t$. With a **discrete state space** $\Omega = \\{s_1, \dots, s_N\\}$, each $X_t$ takes one of the states. For inference a state is one parameter vector, a node of the grid.

## The Markov property

The process is a **Markov chain** if the next state depends on the past only through the present,

$$\text{prob}(X_t = s_t \mid X_{t-1} = s_{t-1}, X_{t-2} = s_{t-2}, \dots, X_1 = s_1) = \text{prob}(X_t = s_t \mid X_{t-1} = s_{t-1}) .$$

prob(future | present, past) = prob(future | present). Liguori's examples are choosing today's lunch from yesterday's only, and the frog in a pond of four rocks, whose next jump depends only on the rock it sits on (it may also stay).

## Stationary (homogeneous) chains

In general the jump probabilities may depend on $t$. The chain is **stationary**, also invariant or homogeneous, if they do not,

$$\text{prob}(X_{t+1} = y \mid X_t = x) = T(y \mid x) \quad \text{for every } t .$$

MCMC needs a stationary chain, one fixed jumping rule.

## The transition matrix

For $N$ states the transition probabilities form an $N \times N$ matrix, one entry for each pair (current, next), the diagonal for staying. Each set of probabilities out of a state sums to one, $\sum_y T(y \mid x) = 1$. Writing the distribution over states as a vector $p_t$, one step is a marginalisation over the current state,

$$p_{t+1}(y) = \sum_{x \in \Omega} T(y \mid x)\, p_t(x), \qquad p_{t+1} = T\, p_t ,$$

with $T_{yx} = T(y \mid x)$, so here the columns sum to one (my convention, the board wrote entry $(i, j)$ as the jump from $i$ to $j$, the transpose).

## What it buys

A Markov chain keeps memory of exactly one step. That is enough to stay near good points, which independent rejection sampling cannot do ([[From independent draws to a Markov chain, the idea behind MCMC]]), and little enough that the theory of [[Irreducible, aperiodic and positive recurrent Markov chains, and the limiting distribution\|limiting distributions]] applies.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Irreducible, aperiodic and positive recurrent Markov chains, and the limiting distribution]]
- [[Detailed balance as a sufficient condition for stationarity, and the burn-in phase]]
- [[Metropolis-Hastings algorithm and detailed balance]]
- Source lecture note 2026-10-21 - Astro-Statistics and Cosmology (part 1, 06:00 to 23:00)

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 100 to 101 and notes_liguori_astrostatistics.pdf, Chapter 4
