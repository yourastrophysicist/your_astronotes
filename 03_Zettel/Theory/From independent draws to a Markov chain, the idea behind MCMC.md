---
layout: "default"
title: "From independent draws to a Markov chain, the idea behind MCMC"
---
# From independent draws to a Markov chain, the idea behind MCMC

The motivation for Markov chain Monte Carlo, as given at the end of the 2026-10-19 lecture, before any algorithm.

## The problem

We want samples from the posterior so that averages replace integrals ([[Posterior averages as Monte Carlo sample means]]). Rejection sampling draws every trial independently from a box, so in many dimensions almost every trial lands where the posterior is negligible and is rejected ([[Rejection sampling efficiency and the curse of dimensionality]]).

## The idea

Independence is the waste. Suppose a trial point is accepted, and evaluating the posterior there shows it is high. A point close to it in parameter space is likely to be high too. So instead of many statistically independent trials, build a **chain** of correlated points, where each new point remembers the previous one. If the last point was good, do not move too far, which raises the chance that the next point is good as well.

What must still be defined is the random process linking one point to the next. It will be a Markov process, where the next point depends only on the current one, built so that the chain visits regions in proportion to the posterior. That is Markov chain Monte Carlo, the subject of the next lecture.

## What it costs

The samples are no longer independent. The $1/\sqrt N$ error then counts effective, not raw, samples ([[MCMC convergence diagnostics and Gelman-Rubin statistic]]), and the chain must forget its starting point. Both points come later in the course. This is my own preview, not said today.

## What came next (2026-10-21)

The chain was made precise in the next lecture. [[Markov chains on a discrete state space, the Markov property and the transition matrix\|Markov property and transition matrix]], the properties that make it converge ([[Irreducible, aperiodic and positive recurrent Markov chains, and the limiting distribution]]), [[Detailed balance as a sufficient condition for stationarity, and the burn-in phase\|detailed balance and burn-in]], then the Metropolis-Hastings rule. The burn-in confirms the "must forget its starting point" above.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Metropolis-Hastings algorithm and detailed balance]]
- [[Gibbs sampling and conditional state transitions]]
- [[Rejection sampling efficiency and the curse of dimensionality]]
- [[Posterior averages as Monte Carlo sample means]]
- Source lecture note 2026-10-19 - Astro-Statistics and Cosmology (part 2, 25:30 to 28:00)

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 99 to 100 and notes_liguori_astrostatistics.pdf, Chapter 4
