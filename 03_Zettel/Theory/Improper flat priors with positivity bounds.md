---
layout: "default"
title: "Improper flat priors with positivity bounds"
---
# Improper flat priors with positivity bounds

For amplitudes that cannot be negative the simplest uninformative choice is a constant prior on the positive quadrant. The prior cannot be normalised, yet for parameter estimation the result is unaffected.

## The prior

For the signal amplitude $A$ and background amplitude $B$ of [[Poisson likelihood for a Gaussian peak on a flat background]],

$$p(A, B \mid I) = \begin{cases} \text{const} & A \geq 0,\ B \geq 0 \\ 0 & \text{otherwise.} \end{cases}$$

Two ingredients enter. The uniform density expresses that nothing is known about the values, and the support encodes the physical constraint that an amplitude is not negative.

## Why it is improper

The integral of a constant over the infinite quadrant diverges, so the prior is not a normalised probability density. Formally one should set upper limits $A_{\max}$ and $B_{\max}$ and use the constant $1/(A_{\max} B_{\max})$.

## Why it does not matter for estimation

- The likelihood falls to zero long before $A_{\max}$ and $B_{\max}$ if these are placed far in its tail. The product of prior and likelihood is then integrable, and the posterior is regular.
- The value of the constant cancels in the normalisation of the posterior, so the location of the maximum, the error bars and the credible regions do not depend on it.
- In practice $p(A, B \mid D, I) \propto \mathcal{L}(D \mid A, B)$ on the allowed quadrant and zero outside.

## Where it does matter

- **Model selection.** The evidence $\int \mathcal{L}\, p(\theta \mid I)\, d\theta$ scales as $1/(A_{\max} B_{\max})$, so an improper prior gives an undefined evidence. The handwritten notes state that the argument holds for parameter estimation and not for model selection. See [[Prior volume dependence of the Bayesian evidence]] and [[Bayesian evidence and model selection]].
- **Boundaries near the peak.** If the maximum lies close to $A = 0$ or $B = 0$ the posterior is truncated and a Gaussian approximation around the peak is poor.
- **Parametrisation.** Flat in $A$ is not flat in $\ln A$. See [[Uninformative priors and the principle of indifference]].

## Wikipedia definitions

- **Prior probability**. The probability distribution assigned to an uncertain quantity before the data are taken into account. ([Wikipedia](https://en.wikipedia.org/wiki/Prior_probability))
- **Posterior probability**. The conditional probability obtained by updating the prior with the likelihood through Bayes' rule. ([Wikipedia](https://en.wikipedia.org/wiki/Posterior_probability))
- **Maximum a posteriori estimation**. The point estimate given by the mode of the posterior density. ([Wikipedia](https://en.wikipedia.org/wiki/Maximum_a_posteriori_estimation))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Poisson likelihood for a Gaussian peak on a flat background]]
- [[Uninformative priors and the principle of indifference]]
- [[Transformation group invariance and Jeffreys prior]]
- [[Prior wash-out and data domination]]
- [[Prior volume dependence of the Bayesian evidence]]
- Source lecture note 2026-10-07 - Astro-Statistics and Cosmology
- Source pages handwritten notes p. 21

## Vault Connections

- **Prof source**: astrostat_handwritten_notes_2023.pdf, p. 21
