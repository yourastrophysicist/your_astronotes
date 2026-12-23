---
layout: "default"
title: "Coin toss binomial posterior and MAP estimate"
---
# Coin toss binomial posterior and MAP estimate

The coin toss is the simplest example containing every ingredient of Bayesian parameter estimation, namely prior, likelihood, posterior, point estimate and error bar. Here the question "is the coin fair" is treated as estimating a parameter, not as testing a hypothesis.

## Setup

- Data $D$ is a vector of $n$ outcomes, each equal to head or tail, with $r$ heads in total.
- The parameter $h \in [0, 1]$ is the probability of heads. The value $h = 0.5$ is a fair coin, $h = 0$ two tails, and $h = 1$ two heads.

## Likelihood

The number of heads is binomially distributed, and for the purpose of finding a maximum the normalisation can be dropped,

$$p(D \mid h, I) \propto h^{r}(1 - h)^{n - r}.$$

## Prior

An uninformative prior, uniform over the allowed domain,

$$p(h \mid I) = \begin{cases} 1 & 0 \le h \le 1 \\ 0 & \text{otherwise} \end{cases}$$

which is already normalised. See [[Uninformative priors and the principle of indifference]] for why uniform needs justification (Jeffreys gives $h^{-1/2}(1-h)^{-1/2}$ for this problem).

## Posterior

$$p(h \mid D, I) \propto h^{r}(1 - h)^{n - r}$$

which is a Beta distribution $\mathrm{Beta}(r + 1,\, n - r + 1)$ once normalised.

## MAP estimate

Maximise the logarithm, which has the same maximiser,

$$\ln p(h \mid D) = r \ln h + (n - r)\ln(1 - h) + \text{const}$$

$$\frac{d \ln p}{dh} = \frac{r}{h} - \frac{n - r}{1 - h} = 0 \implies \boxed{h_0 = \frac{r}{n}}$$

The second derivative is negative,

$$\frac{d^2 \ln p}{dh^2} = -\frac{r}{h^2} - \frac{n - r}{(1-h)^2} < 0,$$

so this is a maximum. The estimate equals the observed frequency of heads. Because the prior is flat, the MAP coincides with the maximum likelihood estimate (see [[Maximum likelihood versus maximum a posteriori estimation]]), and $h_0 \to h_{\rm true}$ as $n \to \infty$.

## Error bar

Evaluating the curvature at $h_0 = r/n$,

$$\left.\frac{d^2 \ln p}{dh^2}\right|_{h_0} = -\frac{n}{h_0(1 - h_0)}$$

so the Gaussian approximation ([[Laplace quadratic approximation of the posterior]]) gives

$$\boxed{\sigma_h = \sqrt{\frac{h_0(1 - h_0)}{n}}}$$

which scales as $1/\sqrt{n}$ and reproduces the standard error of a binomial proportion. The 68% credible interval is $h_0 \pm \sigma_h$ and the 95% interval is about $h_0 \pm 2\sigma_h$.

## Deciding whether the coin is fair

Naive criterion used in class. Accept the coin as fair if $0.5$ lies within the error bar of $h_0$. With 300 heads in 1000 tosses, $h_0 = 0.3$ and $\sigma_h = \sqrt{0.3 \times 0.7 / 1000} \approx 0.0145$, so $0.5$ is more than $13\sigma$ away and the coin is clearly unfair.

## Sequential updating and prior wash-out

The posterior after each toss becomes the prior for the next one ([[Bayes theorem and recursive belief updating]]). Different starting priors converge to the same narrow peak around $h_{\rm true}$, slowly if the prior was far from the truth. See [[Prior wash-out and data domination]]. This is the content of homework problem 1 in the course.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Marginalization and nuisance parameters]]
- [[Frequentist confidence intervals versus Bayesian credible regions]]
- [[Bernstein-von Mises theorem and Bayesian asymptotics]]
- 2026-09-30 - Astro-Statistics and Cosmology

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 21 to 28 and notes_liguori_astrostatistics.pdf, p. 18
