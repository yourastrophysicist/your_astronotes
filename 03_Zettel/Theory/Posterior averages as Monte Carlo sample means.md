---
layout: "default"
title: "Posterior averages as Monte Carlo sample means"
---
# Posterior averages as Monte Carlo sample means

Almost everything we want from a posterior is an integral, a marginal or an average. When the posterior is messy and has many dimensions those integrals cannot be done. The Monte Carlo idea is to give up computing them and instead draw parameter vectors distributed as the posterior, then replace every integral by an average over the sample.

## The integrals

Bayes theorem with the evidence written as a normalisation,

$$p(\boldsymbol\theta \mid \boldsymbol{d}) = \frac{\mathcal{L}(\boldsymbol{d} \mid \boldsymbol\theta)\,\pi(\boldsymbol\theta)}{\int \mathcal{L}(\boldsymbol{d} \mid \boldsymbol\theta)\,\pi(\boldsymbol\theta)\,d\boldsymbol\theta} = \frac{\tilde p}{Z_p}, \qquad \tilde p = \mathcal{L}\pi .$$

$Z_p$ is the evidence, written $Z$ like a partition function ([[Statistical mechanics analogy for Bayesian inference, evidence as partition function]]). For maximising, $\tilde p$ is enough. For everything else we need integrals.

- **Marginal** of one parameter, an $(n-1)$ dimensional integral, 999 dimensions for 1,000 parameters,

  $$p(\theta_i) = \int p(\boldsymbol\theta \mid \boldsymbol{d})\, d\theta_1 \cdots d\theta_{i-1}\, d\theta_{i+1} \cdots d\theta_n .$$

- **Mean and variance**,

  $$\langle \theta_i \rangle = \int \theta_i\, p(\boldsymbol\theta)\, d\boldsymbol\theta, \qquad \langle \theta_i^2 \rangle = \int \theta_i^2\, p(\boldsymbol\theta)\, d\boldsymbol\theta, \qquad \sigma_i^2 = \langle \theta_i^2 \rangle - \langle \theta_i \rangle^2 .$$

- All of them are the **average of some function** $g$ of the parameters,

  $$\langle g(\boldsymbol\theta) \rangle = \int g(\boldsymbol\theta)\, p(\boldsymbol\theta)\, d\boldsymbol\theta, \qquad p = \frac{\tilde p}{Z}.$$

## The Monte Carlo replacement

Suppose we can draw a sample $\boldsymbol\theta_k \sim p(\boldsymbol\theta)$, $k = 1, \dots, N$, of parameter vectors distributed as the normalised posterior. Then by the law of large numbers

$$\langle g(\boldsymbol\theta) \rangle \equiv E[g(\boldsymbol\theta)] \simeq \hat E[g] = \frac{1}{N}\sum_{k=1}^{N} g(\boldsymbol\theta_k), \qquad \hat E \xrightarrow{N \to \infty} E .$$

The error shrinks with the sample size,

$$\frac{\sigma_{\hat E}}{\hat E} \sim \frac{1}{\sqrt N},$$

the Monte Carlo error. It does not depend on the number of parameters ([[Monte Carlo integration and cursed dimensions]]). With $N = 10^4$ points, $1/\sqrt{N} = 0.01$, a relative error of order 1%.

What the sample gives directly.
- **Mean**, $g = \theta_i$, so $\hat E = \frac1N\sum_k \theta_{i,k}$.
- **Variance**, $g = \theta_i^2$ minus the mean squared.
- **Marginal**, a histogram of the $i$-th component alone, ignoring the others. Marginalisation is free.
- **Maximum**, the histogram bin with the most counts.

## Using an MCMC sample, as taught on 2026-10-26

After the burn-in is cut, the chain is a list of parameter vectors drawn from the posterior.
- **Averages.** $\langle\theta_i\rangle \simeq \frac1N\sum_k \theta_i^{(k)}$, variance from the average of the squares minus the square of the average, and the same for any function of the parameters (law of large numbers).
- **Monte Carlo error against statistical error.** The Monte Carlo error must be much smaller than the error bar being quoted. His example, $\Omega_m = 0.3 \pm 0.03$. The error is 10% of the value, so the Monte Carlo average should be good to about 1%, which needs of order $10^4$ independent points.
- **Marginals.** Bin the axis of the parameter of interest and count the points in each bin, whatever the values of all the other parameters. Normalised, this is a density estimate of the marginal posterior. "This is where you see the power of the method". A frequentist cannot marginalise this way.
- **Estimates and intervals.** Maximum of the 1D marginal histogram, and the 95% interval as the smallest region containing 95% of the points. In 2D the same gives the marginalised contours.
- In practice a library does all of it from the chain (he named one, heard as "GetDist").
- $N$ in the $1/\sqrt N$ error is the number of **independent** points. Chain points are correlated, see [[MCMC convergence diagnostics and Gelman-Rubin statistic]].

## What remains

All of this assumes we know how to draw from the posterior. That is the actual problem, and the subject of the next lectures. Direct methods exist for simple shapes (Box-Muller for a Gaussian), but if the posterior were Gaussian we would not need any of this. The generic method, rejection sampling, fails in many dimensions ([[Rejection sampling efficiency and the curse of dimensionality]]). This leads to Markov chains ([[From independent draws to a Markov chain, the idea behind MCMC]]).

## Wikipedia definitions

- **Law of large numbers**. The average of the results from a large number of independent trials converges to the expected value. ([Wikipedia](https://en.wikipedia.org/wiki/Law_of_large_numbers))
- **Monte Carlo method**. Algorithms that use repeated random sampling to obtain numerical results, such as integrals and expectations. ([Wikipedia](https://en.wikipedia.org/wiki/Monte_Carlo_method))

> Definitions are paraphrased from Wikipedia (CC BY-SA).

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Marginalization and nuisance parameters]]
- [[Monte Carlo integration and cursed dimensions]]
- [[Monte Carlo integration mean value method]]
- [[Classification of posterior maximisation problems, from linear algebra to Monte Carlo]]
- [[Newton-Raphson maximisation of the log posterior]]
- Source lecture note 2026-10-19 - Astro-Statistics and Cosmology (part 2, 00:00 to 15:00), handwritten page 2026-10-19_astrostat_class_notes.jpg
- **Verify**. The integrals, $\hat E$ and $1/\sqrt N$ are on the board and on Jessica's page. The recording seems to say "a quarter of a percent" for 10,000 points. $1/\sqrt{10^4}$ is 1%, so this is probably a transcription error. The 1% figure is computed, not heard.

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 92 to 93 and notes_liguori_astrostatistics.pdf, Chapter 4 (p. 45)
