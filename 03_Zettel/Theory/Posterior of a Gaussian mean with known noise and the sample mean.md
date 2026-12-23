---
layout: "default"
title: "Posterior of a Gaussian mean with known noise and the sample mean"
---
# Posterior of a Gaussian mean with known noise and the sample mean

The second one parameter example of the course, after the coin toss. $N$ independent measurements scatter around an unknown mean $\mu$ with Gaussian noise of known standard deviation $\sigma$. With a uniform prior the best estimate is the sample mean and its error bar is $\sigma/\sqrt{N}$.

## Model

$$x_i = \mu + n_i, \qquad n_i \sim \mathcal{N}(0, \sigma^2), \qquad i = 1, \dots, N.$$

$\sigma$ is assumed known. Estimating $\mu$ and $\sigma$ together is a two parameter problem, see [[Gaussian mean with unknown noise, marginalising sigma and the Bessel corrected error]].

## Likelihood, prior and posterior

Independent data give a product of Gaussians, see [[Factorised likelihood for independent measurements]]. The prior is uniform between two bounds,

$$p(\mu \mid I) = \text{const} \times \theta[\mu_1, \mu_2],$$

with $\theta$ a top hat function. Inside the bounds

$$p(\mu \mid \{x_i\}, \sigma, I) \propto \prod_{i=1}^{N} \exp\left[-\frac{(x_i - \mu)^2}{2\sigma^2}\right], \qquad L = \ln P = \text{const} - \sum_{i=1}^{N} \frac{(x_i - \mu)^2}{2\sigma^2}.$$

## Best estimate

$$\frac{dL}{d\mu} = \sum_{i=1}^{N} \frac{x_i - \mu}{\sigma^2} = 0 \implies \hat\mu = \frac{1}{N} \sum_{i=1}^{N} x_i.$$

The maximum of the posterior is the sample mean. It does not depend on $\sigma$.

## Error bar

Using the recipe of [[Laplace quadratic approximation of the posterior]],

$$\frac{d^2 L}{d\mu^2} = -\frac{N}{\sigma^2} \implies \sigma_{\hat\mu} = \left(-\frac{d^2 L}{d\mu^2}\right)^{-1/2} = \frac{\sigma}{\sqrt{N}}.$$

The result is reported as $\hat\mu \pm \sigma/\sqrt{N}$ at 68% credibility.

## The approximation is exact here

Completing the square,

$$\sum_{i=1}^{N} (x_i - \mu)^2 = N(\mu - \hat\mu)^2 + \sum_{i=1}^{N} (x_i - \hat\mu)^2,$$

and the second term does not depend on $\mu$. Inside the prior range the posterior is therefore exactly

$$p(\mu \mid \{x_i\}, \sigma, I) \propto \exp\left[-\frac{(\mu - \hat\mu)^2}{2\sigma^2/N}\right],$$

a Gaussian with no higher order terms. The log posterior is a parabola, so the Taylor expansion stops at second order by itself.

## Reading

- $\sigma$ is the scatter of one measurement. $\sigma/\sqrt{N}$ is the uncertainty on the mean, and it shrinks with more data in the same way as the coin toss error, see [[Coin toss binomial posterior and MAP estimate]].
- The numbers equal the frequentist sample mean and standard error, for the reason given in [[Flat priors and the equivalence with maximum likelihood]].
- With a different error on each datum the sample mean becomes a weighted mean, see [[Inverse variance weighted mean for measurements with different errors]].

## Wikipedia definitions

- **Normal distribution**. A continuous probability distribution with density proportional to $\exp[-(x - \mu)^2/2\sigma^2]$, fixed by its mean $\mu$ and variance $\sigma^2$. ([Wikipedia](https://en.wikipedia.org/wiki/Normal_distribution))
- **Sample mean**. The arithmetic average of the values in a sample, used as an estimator of the population mean. ([Wikipedia](https://en.wikipedia.org/wiki/Sample_mean_and_covariance))
- **Standard error**. The standard deviation of the sampling distribution of a statistic. For the mean of $N$ independent values with standard deviation $\sigma$ it is $\sigma/\sqrt{N}$. ([Wikipedia](https://en.wikipedia.org/wiki/Standard_error))
- **Rectangular function**. A function equal to a constant inside an interval and zero outside, also called top hat or boxcar. ([Wikipedia](https://en.wikipedia.org/wiki/Rectangular_function))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Normal probability density for several means and variances|600](https://commons.wikimedia.org/wiki/Special:FilePath/Normal_Distribution_PDF.svg?width=700)
*Normal probability density for several means and variances* ([Commons file page](https://commons.wikimedia.org/wiki/File:Normal_Distribution_PDF.svg))

![Probability content of a Gaussian within one, two and three standard deviations of the mean|600](https://commons.wikimedia.org/wiki/Special:FilePath/Standard_deviation_diagram.svg?width=700)
*Probability content of a Gaussian within one, two and three standard deviations of the mean* ([Commons file page](https://commons.wikimedia.org/wiki/File:Standard_deviation_diagram.svg))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Factorised likelihood for independent measurements]]
- [[Inverse variance weighted mean for measurements with different errors]]
- [[Flat priors and the equivalence with maximum likelihood]]
- [[Laplace quadratic approximation of the posterior]]
- [[Coin toss binomial posterior and MAP estimate]]
- [[Maximum likelihood versus maximum a posteriori estimation]]
- Source lecture note 2026-10-05 - Astro-Statistics and Cosmology
- Source pages handwritten notes pp. 16 to 18
- **Verify**. written from the handwritten notes only. The 2026-10-05 lecture was not attended and has no recording, so the wording used in class is not checked. The homogeneous error bar $\sigma/\sqrt{N}$ and the completed square are added here, the notes only write the error bar for the case of different $\sigma_i$. On p. 18 the posterior is written with $(x_i - \mu_i)^2$, a slip for $(x_i - \mu)^2$.

## Vault Connections

- **Prof source**: astrostat_handwritten_notes_2023.pdf, pp. 16 to 18 and slides_astrostatistics_updated_Oct2023.pdf, slides 33 to 36
