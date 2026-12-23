---
layout: "default"
title: "Inverse variance weighted mean for measurements with different errors"
---
# Inverse variance weighted mean for measurements with different errors

When independent Gaussian measurements of the same quantity have different known errors $\sigma_i$, the maximum of the posterior with a uniform prior is the average of the data weighted by $1/\sigma_i^2$. Its variance is the inverse of the sum of the weights.

## Model and posterior

$$x_i = \mu + n_i, \qquad \langle n_i^2 \rangle = \sigma_i^2.$$

With independent data and a uniform prior,

$$p(\mu \mid \{x_i\}, \{\sigma_i\}, I) \propto \prod_{i=1}^{N} \exp\left[-\frac{(x_i - \mu)^2}{2\sigma_i^2}\right], \qquad \ln P = \text{const} - \frac{1}{2}\sum_{i=1}^{N} \frac{(x_i - \mu)^2}{\sigma_i^2}.$$

The sum is the $\chi^2$ of the data for a constant model, so maximising the posterior is minimising $\chi^2$, see [[Weighted least squares]].

## Best estimate

$$\frac{d \ln P}{d\mu} = \sum_{i=1}^{N} \frac{x_i - \mu}{\sigma_i^2} = 0 \implies \sum_{i=1}^{N} \frac{x_i}{\sigma_i^2} = \mu \sum_{i=1}^{N} \frac{1}{\sigma_i^2}$$

$$\hat\mu = \frac{\sum_{i=1}^{N} x_i/\sigma_i^2}{\sum_{i=1}^{N} 1/\sigma_i^2}.$$

With weights $w_i = 1/\sigma_i^2$ this is $\hat\mu = \sum_i w_i x_i / \sum_i w_i$.

## Error bar

$$\frac{\partial^2 \ln P}{\partial \mu^2} = -\sum_{i=1}^{N} \frac{1}{\sigma_i^2} \implies \sigma_{\hat\mu} = \left(\sum_{i=1}^{N} \frac{1}{\sigma_i^2}\right)^{-1/2}.$$

As in the homogeneous case the log posterior is a parabola in $\mu$, so the posterior is exactly Gaussian with this width.

## Limits and reading

- Equal errors, $\sigma_i = \sigma$. The weights cancel and $\hat\mu$ is the sample mean with $\sigma_{\hat\mu} = \sigma/\sqrt{N}$, see [[Posterior of a Gaussian mean with known noise and the sample mean]].
- One very precise datum, $\sigma_1 \ll \sigma_{i \neq 1}$. Then $\hat\mu \to x_1$ and $\sigma_{\hat\mu} \to \sigma_1$. The noisy points add almost nothing.
- Precisions add. $1/\sigma_{\hat\mu}^2 = \sum_i 1/\sigma_i^2$, so every new datum can only reduce the error, even a poor one.
- The same formula combines independent experiments that measure the same parameter, and it is what sequential Bayesian updating with Gaussian posteriors gives, see [[Bayes theorem and recursive belief updating]].

## Wikipedia definitions

- **Inverse-variance weighting**. A method of combining random variables in which each is weighted by the inverse of its variance. It gives the weighted average with the smallest variance. ([Wikipedia](https://en.wikipedia.org/wiki/Inverse-variance_weighting))
- **Weighted arithmetic mean**. An average in which each data point contributes in proportion to an assigned weight, $\bar{x} = \sum_i w_i x_i / \sum_i w_i$. ([Wikipedia](https://en.wikipedia.org/wiki/Weighted_arithmetic_mean))
- **Homoscedasticity and heteroscedasticity**. A set of random variables is homoscedastic if all have the same finite variance and heteroscedastic if the variances differ. ([Wikipedia](https://en.wikipedia.org/wiki/Homoscedasticity_and_heteroscedasticity))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Posterior of a Gaussian mean with known noise and the sample mean]]
- [[Factorised likelihood for independent measurements]]
- [[Weighted least squares]]
- [[Goodness of fit and chi-squared]]
- [[Generalized least squares and correlated measurement errors]]
- [[Flat priors and the equivalence with maximum likelihood]]
- Source lecture note 2026-10-05 - Astro-Statistics and Cosmology
- Source pages handwritten notes pp. 18 to 19
- **Verify**. written from the handwritten notes only. The 2026-10-05 lecture was not attended and has no recording, so the wording used in class is not checked. Three slips on the pages. The model is written $x_i = S + n_i$ with $\langle \lvert n_i\rvert^2 \rangle = \sigma_i$, which should read $\sigma_i^2$. The step before the boxed result has $N\mu \sum_i 1/\sigma_i$ in place of $\mu \sum_i 1/\sigma_i^2$. The remark that the error reduces to just $\sigma$ for equal errors should read $\sigma/\sqrt{N}$.

## Vault Connections

- **Prof source**: astrostat_handwritten_notes_2023.pdf, pp. 18 to 19 and notes_liguori_astrostatistics.pdf, Chapter 2
