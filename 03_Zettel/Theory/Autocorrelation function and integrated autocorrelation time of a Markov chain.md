---
layout: "default"
title: "Autocorrelation function and integrated autocorrelation time of a Markov chain"
---
# Autocorrelation function and integrated autocorrelation time of a Markov chain

Each point of a chain is one step from the last, so the $1/\sqrt N$ Monte Carlo error applies to the number of **uncorrelated** points, not to the length of the chain. The integrated autocorrelation time $\tau_f$ gives the conversion.

## Autocorrelation at lag $\tau$

For a chain of $n$ points,

$$\gamma(\tau) = \frac{1}{n-\tau}\sum_{i=1}^{n-\tau}(\theta_i - \bar\theta)(\theta_{i+\tau} - \bar\theta), \qquad \rho_\theta(\tau) = \frac{\gamma(\tau)}{\gamma(0)}.$$

So $\rho_\theta(0) = 1$ and $\rho_\theta(-\tau) = \rho_\theta(\tau)$.

Slide 123 prints $\frac{1}{n-\tau}$ in front of a ratio whose two sums have the same limits. That form gives $\rho_\theta(0) = 1/n$, so use the one above. On one AR(1) chain with $\phi = 0.9$, exact $\tau_f = 19$, the slide form gives $\tau_f = 1.0001$ and the form above gives 20.0, within the noise of a finite chain.

## Variance of the chain mean

For a stationary chain with posterior variance $\sigma_\theta^2$,

$$\mathrm{Var}(\bar\theta) = \frac{1}{N^2}\sum_{i=1}^{N}\sum_{k=1}^{N}\mathrm{Cov}(\theta_i, \theta_k) = \frac{\sigma_\theta^2}{N}\sum_{\tau=-(N-1)}^{N-1}\left(1 - \frac{|\tau|}{N}\right)\rho_\theta(\tau).$$

There are $N - \lvert\tau\rvert$ pairs at lag $\tau$. For $N \gg \tau_f$ the weight is close to 1 wherever $\rho_\theta$ is not negligible, and

$$\mathrm{Var}(\bar\theta) \simeq \frac{\tau_f}{N}\sigma_\theta^2, \qquad \tau_f = \sum_{\tau=-\infty}^{+\infty}\rho_\theta(\tau) = 1 + 2\sum_{\tau=1}^{\infty}\rho_\theta(\tau).$$

This is the Monte Carlo error on the mean, not the width of the posterior. The slides write it $\mathrm{Var}(\theta)$ and call it the error on "parameter q", which is $\theta$ in a lost Greek font.

## Effective number of samples

Comparing with $\sigma_\theta^2/N$ for independent draws,

$$N_{\rm eff} = \frac{N}{\tau_f}.$$

His example from 26 October, $10^4$ points with a correlation length of 10 are about $10^3$ independent points. Independent draws give $\rho_\theta(\tau) = 0$ for $\tau \ne 0$, so $\tau_f = 1$.

## Estimating it

In class the sums run from $-N$ to $+N$. At large lag $\gamma(\tau)$ is built from few pairs and is mostly noise, so summing everything is unreliable. Practical codes cut the sum at a window (background, not from the lecture).

## Example

A Gibbs chain on a bivariate Gaussian is AR(1) with coefficient $\rho^2$, so $\rho_\theta(\tau) = \rho^{2\tau}$ and $\tau_f = (1 + \rho^2)/(1 - \rho^2)$, see [[Homework 07 - Bivariate Gaussian, marginal and conditional intervals, Cholesky, Metropolis-Hastings and Gibbs\|homework 7]].

## Figures

![astrostat slide123 autocorrelation](../../assets/images/astrostat_slide123_autocorrelation.png)
*Autocorrelation of a chain at lag $\tau$, error of the mean $\propto 1/\sqrt N$ only for uncorrelated points* (slide 123)

![astrostat slide126 tau f estimate](../../assets/images/astrostat_slide126_tau_f_estimate.png)
*$\mathrm{Var}(\theta) = (\tau_f/N)\,\sigma_\theta^2$ and the estimate $\tau_f = 1 + 2\sum_{\tau=1}^N \rho_\theta(\tau)$* (slide 126)

![Series and its correlogram|500](https://commons.wikimedia.org/wiki/Special:FilePath/Acf_new.svg?width=600)
*Top, 100 random numbers hiding a sine. Bottom, the correlogram, the autocorrelation against lag* ([Commons file page](https://commons.wikimedia.org/wiki/File:Acf_new.svg), Jeremy Manning, derivative by Jrmanning, CC BY-SA 3.0, as used on the Wikipedia article [Autocorrelation](https://en.wikipedia.org/wiki/Autocorrelation))

## Wikipedia definitions

- **Autocorrelation**. The correlation of a process with a delayed copy of itself, as a function of the lag. ([Wikipedia](https://en.wikipedia.org/wiki/Autocorrelation))
- **Markov chain Monte Carlo**. A class of algorithms that sample a probability distribution by building a Markov chain whose equilibrium distribution is the target. ([Wikipedia](https://en.wikipedia.org/wiki/Markov_chain_Monte_Carlo))

> Definitions paraphrased from Wikipedia (CC BY-SA).

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[MCMC convergence diagnostics and Gelman-Rubin statistic]]
- [[Trace plots, burn-in, poor mixing and multiple chains]]
- [[Posterior averages as Monte Carlo sample means]]
- [[MCMC Convergence Diagnostics and Autocorrelation Analysis]]
- Source lecture note 2026-10-28 - Astro-Statistics and Cosmology (section 4)

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, pp. 123, 126
