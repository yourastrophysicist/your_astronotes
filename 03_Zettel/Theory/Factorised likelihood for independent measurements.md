---
layout: "default"
title: "Factorised likelihood for independent measurements"
---
# Factorised likelihood for independent measurements

When the measurements in a dataset are statistically independent, the probability of the whole dataset given the parameters is the product of the probabilities of the single data. This is the step that turns a likelihood into a product and a log likelihood into a sum, and it is used in almost every example of the course.

## Derivation from the product rule

For two data the product rule gives

$$p(x_i, x_j \mid I) = p(x_i \mid x_j, I)\, p(x_j \mid I).$$

Independence means that knowing $x_j$ tells nothing more about $x_i$, so $p(x_i \mid x_j, I) = p(x_i \mid I)$ and

$$p(x_i, x_j \mid I) = p(x_i \mid I)\, p(x_j \mid I).$$

Repeating the step for all the data,

$$\mathcal{L}(\{x_1, \dots, x_N\} \mid \boldsymbol{\theta}) = \prod_{i=1}^{N} \mathcal{L}(x_i \mid \boldsymbol{\theta}), \qquad \ln \mathcal{L} = \sum_{i=1}^{N} \ln \mathcal{L}(x_i \mid \boldsymbol{\theta}).$$

## Gaussian noise

For $x_i = \mu + n_i$ with $n_i \sim \mathcal{N}(0, \sigma^2)$ and the same variance for every datum (homogeneous noise),

$$\mathcal{L}(\{x_i\} \mid \mu, \sigma) = \prod_{i=1}^{N} \frac{1}{\sigma\sqrt{2\pi}} \exp\left[-\frac{(x_i - \mu)^2}{2\sigma^2}\right].$$

This is the starting point of [[Posterior of a Gaussian mean with known noise and the sample mean]].

## Poisson counts

The same rule gives the log likelihood of the photon counting example, $\ln \mathcal{L} = \text{const} + \sum_k [N_k \ln D_k - D_k]$, see [[Poisson likelihood for a Gaussian peak on a flat background]].

## What independence means here

The condition is on the noise, $\langle n_i n_j \rangle = 0$ for $i \neq j$. For Gaussian noise, uncorrelated and independent are the same thing. For other distributions uncorrelated is weaker than independent. When the noise is correlated the product is replaced by a single multivariate Gaussian with a full covariance matrix, see [[Multivariate Gaussian density, mean vector and covariance matrix]] and [[Generalized least squares and correlated measurement errors]].

## Wikipedia definitions

- **Independence**. Two events or random variables are independent when the occurrence of one does not change the probability distribution of the other, so their joint probability is the product of the single probabilities. ([Wikipedia](https://en.wikipedia.org/wiki/Independence_(probability_theory)))
- **Likelihood function**. The joint probability of the observed data read as a function of the parameters of the statistical model. ([Wikipedia](https://en.wikipedia.org/wiki/Likelihood_function))
- **Independent and identically distributed random variables**. A collection of random variables that are mutually independent and all follow the same probability distribution. ([Wikipedia](https://en.wikipedia.org/wiki/Independent_and_identically_distributed_random_variables))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Posterior of a Gaussian mean with known noise and the sample mean]]
- [[Inverse variance weighted mean for measurements with different errors]]
- [[Poisson likelihood for a Gaussian peak on a flat background]]
- [[Multivariate Gaussian density, mean vector and covariance matrix]]
- [[Generalized least squares and correlated measurement errors]]
- [[Bayes theorem and recursive belief updating]]
- Source lecture note 2026-10-05 - Astro-Statistics and Cosmology
- Source pages handwritten notes p. 17
- **Verify**. written from the handwritten notes only. The 2026-10-05 lecture was not attended and has no recording, so the wording used in class is not checked. The notes write the independence condition as $\langle x_i x_j \rangle = 0$. Since the data have mean $\mu$, it is read here as a condition on the noise terms.

## Vault Connections

- **Prof source**: astrostat_handwritten_notes_2023.pdf, pp. 16 to 17 and slides_astrostatistics_updated_Oct2023.pdf, slides 33 to 36
