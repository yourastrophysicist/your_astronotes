---
title: "Why the Bayesian evidence is harder than parameter estimation, the tails and the prior normalisation"
type: zettel
created: 2026-11-30
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Why the Bayesian evidence is harder than parameter estimation, the tails and the prior normalisation

> *Parameter estimation lives at the peak and can ignore the normalisation. Model selection is the normalisation. So the whole parameter space counts, tails included, and every prior must be proper with ranges you commit to.*

---

## What changes

$$\mathcal Z = P(D \mid M) = \int d\theta\,\mathcal L(\theta)\,\pi(\theta)$$

| | parameter estimation | model selection |
| :--- | :--- | :--- |
| what is needed | the posterior up to a constant | the constant itself, $\mathcal Z$ |
| where | near the maximum | the whole prior volume |
| tails | irrelevant | contribute, since the other model's tails are small too and only the ratio counts |
| flat prior | any wide truncation, an irrelevant constant | must be normalised, and its range enters $\mathcal Z$ as $1/\Delta$ |
| MCMC | samples the peak well, $\mathcal Z$ cancels in the acceptance ratio | plain MCMC does not give $\mathcal Z$ and samples the tails poorly |

## Two complications

- **Technical.** A high-dimensional integral over the entire domain, including regions a chain barely visits. Hence dedicated methods (simulated annealing and thermodynamic integration, nested sampling, VEGAS) or analytic shortcuts (Laplace, Savage-Dickey).
- **Conceptual.** The ranges of the priors are partly arbitrary, yet $\mathcal Z \propto 1/\Delta$ per flat parameter. A different choice of range can change the Bayes factor by a large factor, so prior beliefs about the parameters can decide which model wins. You have to choose the prior and commit to it.

## Consequences

- Improper priors ($\Delta \to \infty$) make the evidence of the bigger model vanish, the [[Lindley paradox in statistical hypothesis testing]].
- Always report the priors used and check how $B$ moves when the ranges change ([[Jeffreys prior in several parameters, marginalisation and the prior sensitivity check]]).

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture notes** 2026-11-30 Astro-Statistics and Cosmology, Prof. Liguori (section 4, [16:59] to [21:21])
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slide 225
- [[Bayesian evidence and model selection]]
- [[Prior volume dependence of the Bayesian evidence]]
- [[Improper flat priors with positivity bounds]]
- [[Thermodynamic integration and simulated annealing for the Bayesian evidence]]
- [[Nested sampling algorithm and Bayesian evidence computation]]
- [[Bayes factor with uniform priors, average likelihood ratio times the ratio of prior volumes]]
