---
layout: "default"
title: "Prior wash-out and data domination"
---
# Prior wash-out and data domination

Bayesian inference recovers objectivity through data. Observers who start from different priors but update on the same data end up with the same posterior, provided the data are informative enough and no prior rules out the truth.

## Mechanism

For $N$ independent observations the log-posterior is

$$\ln p(\theta \mid D) = \sum_{i=1}^{N} \ln p(d_i \mid \theta) + \ln p(\theta) + \text{const}.$$

The likelihood term grows as $\mathcal{O}(N)$ and the prior term stays $\mathcal{O}(1)$, so for large $N$ the likelihood dominates. The posterior then tends to a Gaussian centred on the maximum likelihood value, with width shrinking as $1/\sqrt{N}$. The formal statement is [[Bernstein-von Mises theorem and Bayesian asymptotics]].

## Coin toss picture

Three observers hold a prior peaked at fair, a prior biased toward tails and a prior biased toward heads. After each toss they multiply their current posterior by the likelihood of the new outcome. The peaks migrate toward the true $h$ and merge. The observer whose prior was closest to the truth converges first, the others need more tosses ([[Coin toss binomial posterior and MAP estimate]]).

## Scientific reading

Scientists start from different opinions but agree to be governed by accumulating data. Someone who keeps the same belief after overwhelming evidence (the lecture example was rejecting vaccines after millions of doses) is not failing because of Bayesian statistics, they are failing to update.

## Limits of the argument

- **Finite data.** With a small dataset the posterior may still be controlled by the prior. Always check whether the prior or the likelihood dominates. If the prior dominates, do not trust the estimate and collect more data.
- **Dogmatic priors.** A prior that assigns zero probability to the true value can never be corrected, since zero prior implies zero posterior.
- **Frequentist parallel.** Small datasets also give large errors in the frequentist approach, so this is not a weakness specific to Bayesian inference.

## Homework link

The course problem set asks for a simulation of coin tosses with different priors, plotting the posterior as it narrows and checking the $1/\sqrt{n}$ scaling of the width.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Uninformative priors and the principle of indifference]]
- [[Bayes theorem and recursive belief updating]]
- [[Maximum likelihood versus maximum a posteriori estimation]]
- 2026-09-30 - Astro-Statistics and Cosmology

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slide 25 and notes_liguori_astrostatistics.pdf, pp. 18 to 20
