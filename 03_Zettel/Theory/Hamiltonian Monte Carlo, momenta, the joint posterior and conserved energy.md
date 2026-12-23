---
layout: "default"
title: "Hamiltonian Monte Carlo, momenta, the joint posterior and conserved energy"
---
# Hamiltonian Monte Carlo, momenta, the joint posterior and conserved energy

In many dimensions the posterior mass sits in a thin shell, the typical set. A Metropolis-Hastings step large enough to be useful leaves the shell and is rejected, and Gibbs moves in a staircase along degenerate contours. Hamiltonian Monte Carlo makes long curved moves that stay on a contour, by treating the chain as a particle moving under a conservative force. Introduced on 2026-10-28, source Liguori's notes, Section 4.4.9.

## The joint posterior

Call the parameters a position, $\vec q \equiv (\theta_1, \dots, \theta_N)$, with posterior $\pi(\vec q)$. Add auxiliary momenta $\vec p = (p_1, \dots, p_N)$ and define

$$\pi(\vec p, \vec q) = \pi(\vec p \mid \vec q)\,\pi(\vec q).$$

$\pi(\vec q)$ is given by the problem. $\pi(\vec p \mid \vec q)$ is ours to choose, and the usual choice is $\mathcal N(0, M)$ with covariance $M$, which plays the part of a mass. The simplest is $M = 1$. A better one is $M$ proportional to a guess of the parameter covariance from a short chain or a Fisher matrix.

The original posterior comes back by marginalising, $\pi(\vec q) = \int d\vec p\;\pi(\vec p, \vec q)$. In a sample this means dropping the $\vec p$ values.

## The Hamiltonian

$$V(\vec q) = -\log\pi(\vec q), \qquad K(\vec p) = -\log\pi(\vec p \mid \vec q) = \frac12\vec p^{\,T}M^{-1}\vec p + \frac12\log|M| + \text{const}$$

With $M = 1$, $K = \frac12\sum_i p_i^2$. Liguori's Eq. 4.66 has $\log\lvert M\rvert$ without the $\frac12$, and it is a constant for fixed $M$, so nothing depends on it. Then

$$H(\vec q, \vec p) = K + V = -\log\pi(\vec p, \vec q) \quad\Rightarrow\quad \pi(\vec p, \vec q) = e^{-H(\vec q, \vec p)}.$$

## The motion

$$\frac{d\vec q}{d\tau} = \frac{\partial H}{\partial\vec p}, \qquad \frac{d\vec p}{d\tau} = -\frac{\partial H}{\partial\vec q}.$$

Since $V$ has no $\vec p$ and $K$ has no $\vec q$ for fixed $M$,

$$\frac{d\vec q}{d\tau} = M^{-1}\vec p, \qquad \frac{d\vec p}{d\tau} = -\frac{\partial V}{\partial\vec q} = \nabla_q\log\pi(\vec q).$$

Along the path

$$\frac{dH}{d\tau} = \frac{\partial H}{\partial\vec q}\cdot\frac{d\vec q}{d\tau} + \frac{\partial H}{\partial\vec p}\cdot\frac{d\vec p}{d\tau} = 0,$$

so the joint posterior $e^{-H}$ is conserved. The hard part of the algorithm is the gradient of the log posterior.

## The algorithm

1. Start at $\vec q^{(0)}$.
2. Draw $\vec p^{(0)} \sim \mathcal N(0, M)$.
3. Integrate Hamilton's equations to a time $\tau$. This is a deterministic move along a contour of $H$, and it stays in the typical set if it started there.
4. Draw new momenta, the random kick. This changes $H$ and moves between contours. Repeat from step 3.

In class this was written as two steps, evolve, then sample a new momentum.

Exact integration would conserve $H$ and always be accepted. Numerical errors do not, so a Metropolis-Hastings accept or reject step remains, with a very small rejection rate (notes, p. 77). The usual integrator is the [[Leapfrog integrator]] (background, the course notes do not name one). It is symplectic, so the energy error stays bounded and the acceptance stays high. It is also reversible and volume preserving, so the proposal is symmetric and the acceptance probability reduces to $\min(1, e^{-\Delta H})$ (background, the notes give this step only in words). The direction of integration does not matter, because running backwards from $\vec p$ is running forwards from $-\vec p$, and the Gaussian gives both the same probability. The course closed Monte Carlo on 2026-11-02 without covering either point in class.

## Reach

According to the notes, Metropolis-Hastings handles up to about hundreds of parameters, Gibbs about a thousand in the right conditions, and Hamiltonian sampling millions in suitable cases.

## Why the momentum is drawn at all

Without step 4 the particle stays on a single contour of $H$ forever and $\pi(\vec q)$ is never sampled. With it, the two steps alternate a long deterministic move and a short random one.

## Figures

![Hamiltonian Monte Carlo in two dimensions|500](https://commons.wikimedia.org/wiki/Special:FilePath/Hamiltonian_Monte_Carlo.gif?width=600)
*Hamiltonian Monte Carlo sampling a two-dimensional distribution, long trajectories between accepted points* ([Commons file page](https://commons.wikimedia.org/wiki/File:Hamiltonian_Monte_Carlo.gif), Justinkunimune, CC0, as used on the Wikipedia article [Hamiltonian Monte Carlo](https://en.wikipedia.org/wiki/Hamiltonian_Monte_Carlo))

## Wikipedia definitions

- **Hamiltonian Monte Carlo**. A Markov chain Monte Carlo method that simulates Hamiltonian dynamics with a time-reversible, volume-preserving integrator, usually leapfrog, to propose distant moves, then accepts or rejects them with a Metropolis-Hastings step. ([Wikipedia](https://en.wikipedia.org/wiki/Hamiltonian_Monte_Carlo))
- **Leapfrog integration**. A second-order, time-reversible, symplectic method for $\ddot x = A(x)$ that updates position and velocity at staggered times. Stable for oscillations when $\Delta t < 2/\omega$. ([Wikipedia](https://en.wikipedia.org/wiki/Leapfrog_integration))

> Definitions paraphrased from Wikipedia (CC BY-SA).

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Metropolis-Hastings algorithm and detailed balance]]
- [[Gibbs sampling and conditional state transitions]]
- [[Rejection sampling efficiency and the curse of dimensionality]]
- [[Parameter degeneracy and well-measured linear combinations]]
- [[Leapfrog integrator]]
- Source lecture note 2026-10-28 - Astro-Statistics and Cosmology (section 5)

## Vault Connections

- **Prof source**: notes_liguori_astrostatistics.pdf, pp. 68, 71
