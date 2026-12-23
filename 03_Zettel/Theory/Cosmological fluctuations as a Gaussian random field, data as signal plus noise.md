---
layout: "default"
title: "Cosmological fluctuations as a Gaussian random field, data as signal plus noise"
---
# Cosmological fluctuations as a Gaussian random field, data as signal plus noise

In most experiments the signal is a fixed number and only the noise is random. In cosmology the signal is itself random. Theory predicts the statistics of the fluctuations, not where an overdensity will be. So the data are the sum of two independent Gaussian random processes, signal and noise, and their covariances add. Prof. Liguori's motivation on 2026-10-14 for the sum of Gaussian vectors.

## The usual case

Measure the length of a desk. The data are $d = s + n$, with $s$ the true length, a number, and $n$ Gaussian noise. The likelihood is the noise distribution evaluated at $d - s$, as in [[Posterior of a Gaussian mean with known noise and the sample mean]].

## The cosmological case

- In the standard picture the universe starts almost perfectly homogeneous, like a perfect fluid, with tiny over- and underdensities seeded by quantum fluctuations in the very early universe ([[Cosmological inflation]]). The initial conditions are a stochastic process.
- So theory cannot say whether there will be a galaxy in a given direction. It gives the probability of an overdensity there.
- Observations map these fluctuations with different tracers. Hotter and colder spots in the CMB, more or fewer galaxies per box in a galaxy survey compared to the mean, brighter or fainter directions in radio intensity mapping.
- Pixelise the sky or divide space into boxes. Each pixel has a mean and a variance, and in many situations the whole set is treated as one large multivariate Gaussian, already before any noise is added. The mean is typically zero. The variance is what cosmology wants to measure, through the power spectrum, the variance of the Fourier modes of the density field ([[CMB power spectrum]], [[Matter power spectrum and BAO]]).

## Signal plus noise

$$\boldsymbol{d} = \boldsymbol{s} + \boldsymbol{n}, \quad \boldsymbol{s} \sim \mathcal{N}(\boldsymbol{0}, S), \quad \boldsymbol{n} \sim \mathcal{N}(\boldsymbol{0}, N) \quad \Rightarrow \quad \boldsymbol{d} \sim \mathcal{N}(\boldsymbol{0}, S + N).$$

The theorist provides $S$, the instrument team provides $N$, and the two are added ([[Sum of independent multivariate Gaussian vectors, convolution and addition of covariances]]). The cosmological parameters enter through $S$, so they sit in the covariance and not in the mean ([[Gaussian linear model, when a Gaussian likelihood gives a Gaussian posterior]]).

## The condition that makes it work

Signal and noise must be statistically independent. Here it is obvious, since what happened at the Big Bang does not depend on the thermal noise of the detector. The same rule adds several independent noise sources, the case met in the laboratory.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Exact CMB Wishart likelihood and Gaussian high-multipole limit]]
- [[CMB angular power spectrum estimator and cosmic variance]]
- [[Galaxy power spectrum and Poisson shot noise]]
- [[Gaussian inpainting of a masked sky map by conditioning]]
- Source lecture note 2026-10-14 - Astro-Statistics and Cosmology - Part 1
- He said this part "will be much more in the middle" of the course later. This note is the first sketch.

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 133 to 143
