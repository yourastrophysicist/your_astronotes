---
layout: "default"
title: "Flat priors and the equivalence with maximum likelihood"
---
# Flat priors and the equivalence with maximum likelihood

The coin toss, the Gaussian mean and the weighted mean all give numbers that are well known from frequentist statistics. The reason is that with a uniform prior whose boundaries lie in the tails of the likelihood, maximising the posterior is technically the same operation as maximising the likelihood. The interpretation of the result is still different.

## The argument

With a prior that is constant inside $[\theta_1, \theta_2]$ and zero outside,

$$p(\theta \mid D, I) \propto \mathcal{L}(D \mid \theta)\, p(\theta \mid I) \propto \mathcal{L}(D \mid \theta) \quad \text{for } \theta_1 \leq \theta \leq \theta_2.$$

If the bounds are far out in the tails of the likelihood, the cut removes a negligible amount of probability. The posterior then has the same shape as the likelihood, with the same maximum and the same curvature at the maximum. Best fit and error bar coincide with the maximum likelihood estimate and its standard error.

## Examples from the course

| Problem | Posterior maximum | Error bar |
| :--- | :--- | :--- |
| Coin toss | $h_0 = r/n$ | $\sqrt{h_0(1 - h_0)/n}$ |
| Gaussian mean, equal errors | $\hat\mu = \frac{1}{N}\sum_i x_i$ | $\sigma/\sqrt{N}$ |
| Gaussian mean, different errors | $\hat\mu = \sum_i (x_i/\sigma_i^2) / \sum_i (1/\sigma_i^2)$ | $\left(\sum_i 1/\sigma_i^2\right)^{-1/2}$ |

See [[Coin toss binomial posterior and MAP estimate]], [[Posterior of a Gaussian mean with known noise and the sample mean]] and [[Inverse variance weighted mean for measurements with different errors]].

## What stays different

- The Bayesian result is a probability distribution for the parameter given the data, so $\hat\mu \pm \sigma_{\hat\mu}$ is a 68% degree of belief that $\mu$ lies in the interval.
- The frequentist result is a statement about the data given a fixed parameter, and the interval has a coverage over repeated experiments, see [[Frequentist confidence intervals versus Bayesian credible regions]].
- The agreement of the numbers is a property of these simple cases, not a general rule.

## When the equivalence fails

- The likelihood peak is near or beyond a prior bound, for example a physical bound such as an amplitude that cannot be negative. The posterior is truncated, see [[Improper flat priors with positivity bounds]].
- The prior is informative, or is flat in a different variable. A prior uniform in $\ln \theta$ is not uniform in $\theta$ and moves the MAP, see [[Uninformative priors and the principle of indifference]].
- Few data, so the prior still matters, see [[Prior wash-out and data domination]].
- Parameters are marginalized. Integrating over nuisance parameters has no direct likelihood counterpart, the frequentist profiles them instead, see [[Marginalization and nuisance parameters]].
- Model selection, where the prior volume enters the evidence and cannot be dropped, see [[Bayesian evidence and model selection]].

## Wikipedia definitions

- **Maximum likelihood estimation**. A method of estimating the parameters of an assumed probability distribution by maximising the likelihood function, so that the observed data are most probable under the model. ([Wikipedia](https://en.wikipedia.org/wiki/Maximum_likelihood_estimation))
- **Maximum a posteriori estimation**. An estimate of an unknown quantity equal to the mode of the posterior distribution. It reduces to maximum likelihood for a uniform prior. ([Wikipedia](https://en.wikipedia.org/wiki/Maximum_a_posteriori_estimation))
- **Prior probability**. The probability distribution assigned to an uncertain quantity before the data are taken into account. ([Wikipedia](https://en.wikipedia.org/wiki/Prior_probability))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Maximum likelihood versus maximum a posteriori estimation]]
- [[Frequentist confidence intervals versus Bayesian credible regions]]
- [[Improper flat priors with positivity bounds]]
- [[Uninformative priors and the principle of indifference]]
- [[Prior wash-out and data domination]]
- [[Bernstein-von Mises theorem and Bayesian asymptotics]]
- Source lecture note 2026-10-05 - Astro-Statistics and Cosmology
- Source pages handwritten notes p. 19
- **Verify**. written from the handwritten notes only. The 2026-10-05 lecture was not attended and has no recording, so the wording used in class is not checked. The list of failure cases is assembled from the other lectures and is not on p. 19.

## Vault Connections

- **Prof source**: astrostat_handwritten_notes_2023.pdf, p. 19 and slides_astrostatistics_updated_Oct2023.pdf, slides 26 to 28
