---
layout: "default"
title: "Marginalization and nuisance parameters"
---
# Marginalization and nuisance parameters

Marginalization is the operation that removes variables of no interest from a joint probability while keeping their uncertainty in the result. It follows directly from the product and sum rules and is the standard way a Bayesian deals with nuisance parameters.

## Discrete case

Let $x$ be a proposition and $\\{y_k\\}_{k=1}^{n}$ a set of propositions that are **mutually exclusive** and **exhaustive**, so that

$$\sum_{k=1}^{n} p(y_k \mid I) = 1.$$

Start from the product rule in both orders,

$$p(x, y_k \mid I) = p(y_k \mid x, I)\, p(x \mid I).$$

Summing over $k$, the factor $p(x \mid I)$ does not depend on $k$ and leaves the sum,

$$\sum_{k} p(x, y_k \mid I) = p(x \mid I) \sum_{k} p(y_k \mid x, I) = p(x \mid I),$$

because the $y_k$ remain exclusive and exhaustive after conditioning on $x$. Hence

$$\boxed{p(x \mid I) = \sum_{k=1}^{n} p(x, y_k \mid I)}$$

Both conditions matter. If the events overlap the sum double counts, and if they are not exhaustive the sum of conditional probabilities is smaller than one.

A weather example. The probability of rain today irrespective of the month is the sum over January to December of $p(\text{rain}, \text{month}_k)$.

## Continuous case

For a vector $\boldsymbol{y}$ with probability density defined on a domain $\mathcal{D}$,

$$p(x \mid I) = \int_{\mathcal{D}} p(x, \boldsymbol{y} \mid I)\, d\boldsymbol{y}.$$

## Nuisance parameters

A measurement of a temperature with a bolometer depends on the temperature of interest and on instrumental random variables (thermal noise, gain drifts). The latter are nuisance parameters. They cannot be ignored because they propagate error into the quantity of interest, and they are not measured for their own sake. The Bayesian answer is to integrate them out,

$$p(\theta \mid D, I) = \int p(\theta, \boldsymbol{\eta} \mid D, I)\, d\boldsymbol{\eta},$$

where $\boldsymbol{\eta}$ are the nuisance parameters.

## Marginalized posteriors

With a posterior over 10 parameters, the one dimensional plots quoted in papers are obtained by integrating out the other nine, one plot per parameter. These are called marginalized posteriors.

## Frequentist contrast

A frequentist does not treat model parameters as random variables, so integrating over them has no meaning. The substitute is **profiling**, which maximises the likelihood over the nuisance parameters at each value of the parameter of interest. It is a different operation and can give different intervals.

## Practical cost

The recipe is conceptually trivial, but with thousands of parameters it becomes an integral over thousands of dimensions. This is the reason MCMC methods are used, since samples from the joint posterior give the marginals for free by simply ignoring the other coordinates.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Bayes theorem and recursive belief updating]]
- [[Cox theorem and probability as extended logic]]
- [[Multivariate Gaussian conditioning and marginalization]]
- [[Marginalized versus conditional parameter errors in Fisher forecasting]]
- [[Coin toss binomial posterior and MAP estimate]]
- 2026-09-30 - Astro-Statistics and Cosmology
- [[Poisson likelihood for a Gaussian peak on a flat background]]
- [[Parameter correlation and the degradation of marginalized error bars]]

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slide 109 and notes_liguori_astrostatistics.pdf, pp. 3 to 4
