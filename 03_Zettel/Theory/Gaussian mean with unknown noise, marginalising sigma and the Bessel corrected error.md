---
layout: "default"
title: "Gaussian mean with unknown noise, marginalising sigma and the Bessel corrected error"
---
# Gaussian mean with unknown noise, marginalising sigma and the Bessel corrected error

The same problem as [[Posterior of a Gaussian mean with known noise and the sample mean]], but now the noise level $\sigma$ is also unknown. $\sigma$ becomes a nuisance parameter, and integrating it out of the joint posterior gives a posterior for $\mu$ alone whose error bar carries the $N-1$ of Bessel's correction.

## Model and prior

$N$ independent data $d_i = \mu + n_i$ with $n_i \sim \mathcal{N}(0, \sigma^2)$, both $\mu$ and $\sigma$ unknown. The likelihood factorises ([[Factorised likelihood for independent measurements]]),

$$\mathcal{L}(\{d_i\} \mid \mu, \sigma) = \prod_{i=1}^{N}\mathcal{L}(d_i \mid \mu, \sigma) = \frac{1}{(2\pi)^{N/2}\sigma^N}\exp\left[-\frac{\sum_i (d_i - \mu)^2}{2\sigma^2}\right].$$

On the page the $\sigma$ in the exponent is circled with the remark that it stays, since it is now a parameter and the factor $\sigma^{-N}$ in front can no longer be dropped as a constant.

Prior, flat in both,

$$\text{prob}(\mu, \sigma) = \text{const} \quad (\sigma > 0), \qquad \text{prob}(\mu, \sigma) = 0 \quad \text{otherwise}.$$

> [!warning] A flat prior on $\sigma$ is not really uninformative
> Prof. Liguori's warning in class. $\mu$ is a **location parameter**, it only translates the Gaussian, so knowing nothing about it means a uniform prior. $\sigma$ is a **scale parameter**, it sets the scale of the error (is my ruler good to millimetres, centimetres, metres or kilometres?). Scales are naturally measured logarithmically, so being agnostic means $\ln\sigma$ uniform, $\text{prob}(\sigma) \propto 1/\sigma$. This is made formal later with information theory ([[Transformation group invariance and Jeffreys prior]]). In practice it changes some prefactors after marginalising but not the substance, so for now he kept everything uniform.

Even this simple problem is already nonlinear in the parameters, with $\sigma$ in the prefactor, in a denominator and squared, so it is no longer a linear least squares problem. Unlike a frequentist, the Bayesian can marginalise $\sigma$ and maximise for $\mu$ alone.

## Marginalising $\sigma$

Write $V(\mu) = \sum_{i=1}^{N}(d_i - \mu)^2$. With the flat prior the posterior is proportional to the likelihood, and

$$P(\mu \mid \boldsymbol{d}) = \int_0^\infty d\sigma\, P(\mu, \sigma \mid \boldsymbol{d}) \propto \int_0^\infty \frac{d\sigma}{\sigma^N}\exp\left[-\frac{V(\mu)}{2\sigma^2}\right].$$

Change variable to $t = 1/\sigma$, so $d\sigma = -dt/t^2$ and the limits swap,

$$\int_0^\infty t^{N-2}\exp\left[-\frac{V t^2}{2}\right]dt.$$

Then $u = t\sqrt{V}$ takes all the $\mu$ dependence out of the integral,

$$\int_0^\infty t^{N-2}e^{-Vt^2/2}\,dt = V^{-(N-1)/2}\int_0^\infty u^{N-2}e^{-u^2/2}\,du,$$

and the last integral is a finite number for $N \geq 2$. So

$$\boxed{P(\mu \mid \boldsymbol{d}) \propto \left[\sum_{i=1}^{N}(d_i - \mu)^2\right]^{-(N-1)/2}}$$

the same expression as slide 63 (uniform priors on both parameters).

## Best estimate

Take $L = \ln P = -\frac{N-1}{2}\ln V(\mu) + \text{const}$. Since $V' = -2\sum_i (d_i - \mu)$,

$$\frac{dL}{d\mu} = (N-1)\frac{\sum_i (d_i - \mu)}{V(\mu)} = 0 \implies \hat\mu = \frac{1}{N}\sum_{i=1}^{N} d_i.$$

Still the sample mean.

## Error bar

Differentiate again. The term proportional to $\sum_i (d_i - \mu)$ vanishes at $\hat\mu$, which leaves

$$\left.\frac{d^2 L}{d\mu^2}\right|_{\hat\mu} = -\frac{N(N-1)}{\sum_i (d_i - \hat\mu)^2}.$$

With the Laplace recipe ([[Laplace quadratic approximation of the posterior]])

$$\sigma_{\hat\mu} = \left(-\left.\frac{d^2L}{d\mu^2}\right|_{\hat\mu}\right)^{-1/2} = \frac{1}{\sqrt{N}}\left[\frac{\sum_i (d_i - \hat\mu)^2}{N-1}\right]^{1/2} = \frac{S}{\sqrt N}, \qquad S^2 = \frac{\sum_{i=1}^{N}(d_i - \hat\mu)^2}{N-1}.$$

The result is

$$\mu = \frac{\sum_i d_i}{N} \pm \frac{S}{\sqrt N}.$$

The known $\sigma$ of the previous example is simply replaced by its estimate $S$ from the scatter of the data.

## Estimators and Bessel's correction

- An **estimator** is a function of the data, so it is itself a random variable. $\hat\mu$ and $S$ are both estimators.
- $S^2$ divides by $N-1$, not $N$. The version with $1/N$ is a **biased** estimator of $\sigma^2$, because $\hat\mu$ was fitted to the same data and sits closer to them than the true $\mu$, $\left\langle \sum_i (d_i - \hat\mu)^2 \right\rangle = (N-1)\sigma^2$. Dividing by $N-1$ removes the bias. This is Bessel's correction, and here it comes out of the Bayesian marginalisation by itself.
- **Unbiased** means that as the number of data grows the estimator converges to the true value. Without the $-1$ the estimator of the variance converges to something slightly offset.
- The frequentist check by hand, as suggested in class. Write $d_i - \hat\mu = (d_i - \mu) - (\hat\mu - \mu)$, square, sum and average. Using $\sum_i (d_i - \mu) = N(\hat\mu - \mu)$ and $\langle(\hat\mu - \mu)^2\rangle = \sigma^2/N$,

  $$\left\langle \sum_i (d_i - \hat\mu)^2 \right\rangle = N\sigma^2 - 2N\frac{\sigma^2}{N} + N\frac{\sigma^2}{N} = (N-1)\sigma^2 .$$

- The correction matters for small samples (5 or 10 data) and becomes negligible for large $N$.

## Student's t

Completing the square, $V(\mu) = N(\mu - \hat\mu)^2 + V_0$ with $V_0 = \sum_i (d_i - \hat\mu)^2$, so

$$P(\mu \mid \boldsymbol{d}) \propto \left[1 + \frac{N(\mu - \hat\mu)^2}{V_0}\right]^{-(N-1)/2},$$

the shape of a Student's t distribution. It has heavier tails than a Gaussian, because $\sigma$ itself is uncertain, and it tends to the Gaussian for large $N$. The frequentist uses the same distribution for $(\hat\mu - \mu)/(S/\sqrt N)$ with $N-1$ degrees of freedom (slide 61).

## Wikipedia definitions

- **Bessel's correction**. Using $N-1$ instead of $N$ in the sample variance, which makes it an unbiased estimator of the population variance. ([Wikipedia](https://en.wikipedia.org/wiki/Bessel%27s_correction))
- **Bias of an estimator**. The difference between the expected value of the estimator and the true value of the parameter. ([Wikipedia](https://en.wikipedia.org/wiki/Bias_of_an_estimator))
- **Student's t distribution**. The distribution of the standardised sample mean when the variance is estimated from the sample. Its tails are heavier than the normal and it approaches the normal as the degrees of freedom grow. ([Wikipedia](https://en.wikipedia.org/wiki/Student%27s_t-distribution))

> Definitions are paraphrased from Wikipedia (CC BY-SA).

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Posterior of a Gaussian mean with known noise and the sample mean]]
- [[Marginalization and nuisance parameters]]
- [[Flat priors and the equivalence with maximum likelihood]]
- [[Frequentist confidence intervals versus Bayesian credible regions]]
- [[Transformation group invariance and Jeffreys prior]]
- Source lecture note 2026-10-19 - Astro-Statistics and Cosmology, handwritten page 2026-10-19_astrostat_class_notes.jpg
- **Verify**. The marginal, the curvature and $S/\sqrt N$ are on Jessica's handwritten page and in the recording (part 1, 00:55 to 24:30). He skipped the integral and the derivatives in class ("trust me", "check my notes"). The substitution $u = t\sqrt V$, the completed square and the three-line bias calculation are my own steps. With this flat prior on $\sigma$ the exponent $-(N-1)/2$ is a t distribution with $N-2$ degrees of freedom by my count. A $1/\sigma$ (Jeffreys) prior gives $-N/2$ and $N-1$ degrees of freedom, matching the frequentist. Not said in class.

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, pp. 61, 63
