---
layout: "default"
title: "Trace plots, burn-in, poor mixing and multiple chains"
---
# Trace plots, burn-in, poor mixing and multiple chains

The first practical checks on a Markov chain, as given in the 2026-10-26 lecture (part 2). The theory only promises convergence "eventually", it says nothing about how long the burn-in is.

## Trace plot as a running mean

For a parameter $\theta_i$ compute the running average over the first $n$ points,

$$\bar\theta_i(n) = \frac1n\sum_{k=1}^{n}\theta_i^{(k)},$$

and plot it against $n$. Two averages over $m < n$ points that are both drawn from the posterior estimate the same number, with smaller fluctuations for the larger one. So
- during burn-in the running mean drifts, because the points come from a distribution that is still changing,
- after convergence it stops drifting and oscillates around a constant, the true mean plus an offset left over from the burn-in points.

Do it for every parameter. Cut where it settles, cut **a bit more** for safety, then recompute everything with the points after the cut only. (Plotting the raw values $\theta_i^{(k)}$ against $k$ is the other common trace plot, used in [[Homework 07 - Bivariate Gaussian, marginal and conditional intervals, Cholesky, Metropolis-Hastings and Gibbs\|homework 7]] together with the running mean.)

A pathological sampler (curse of dimensionality, wrong proposal size, strong degeneracies) shows a burn-in that never ends in a reasonable time. Real chains take hundreds of thousands of points, sometimes days on a supercomputer, not millions of years. If it does not work, change the step, the sampler, or the variables.

## Poor mixing

A trace plot can look converged when it is not. With a step much smaller than the major axis of the 95% contour, a chain of 100 000 points can stay in one part of the posterior and diffuse very slowly. Its trace is flat, but its mean is biased (the estimator does not converge to the true mean in practice) and its error bar is underestimated.

## Several chains

So never run just one chain. Run several, typically four, from **widely separated** starting points.
- **Poor mixing.** Each chain looks converged, but the chain means disagree beyond their errors, each chain explores a different sub-region.
- **Good mixing.** The chains overlap, their means and variances agree.

Turning this into a number means comparing the variance within each chain to the variance between chains, the Gelman-Rubin test ([[MCMC convergence diagnostics and Gelman-Rubin statistic]]), taught on 2026-10-28.

![2026-10-28 astrostat mixing sketch](../../assets/images/2026-10-28_astrostat_mixing_sketch.jpg)

## Correlation inside a chain

Each point is one step from the previous, so the chain has a memory. The Monte Carlo error goes as $1/\sqrt{N_{\rm eff}}$ with $N_{\rm eff}$ the number of independent points, not $N$. $10^4$ points with a correlation length of 10 are about $10^3$ independent points. See [[Autocorrelation function and integrated autocorrelation time of a Markov chain]].

## Figures

![astrostat slide122 mixing W](../../assets/images/astrostat_slide122_mixing_W.png)
*Two chains that have not mixed against chains that explore the whole posterior* (slide 122)

## Wikipedia definitions

- **Markov chain Monte Carlo**. A class of algorithms that sample a probability distribution by building a Markov chain whose equilibrium distribution is the target. ([Wikipedia](https://en.wikipedia.org/wiki/Markov_chain_Monte_Carlo))

> Definitions paraphrased from Wikipedia (CC BY-SA).

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Detailed balance as a sufficient condition for stationarity, and the burn-in phase]]
- [[MCMC convergence diagnostics and Gelman-Rubin statistic]]
- [[Metropolis-Hastings proposal scale, pilot chains and the fixed step rule]]
- [[Posterior averages as Monte Carlo sample means]]
- Source lecture note 2026-10-26 - Astro-Statistics and Cosmology (part 2, 12:15 to 29:00)

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, p. 122
