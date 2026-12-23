---
layout: "default"
title: "Law of total variance for mixture posteriors"
---
when a posterior is a weighted mixture of several component posteriors (as in [[Bayesian model averaging]]), its variance splits cleanly into two pieces: the average spread *inside* each component, and the spread *between* the component means. this is the law of total variance, and it is the tool for asking "how much of my error bar is data noise and how much is model disagreement?".

## key equation

for weights $w_k$ ($\sum_k w_k = 1$), per-model means $\mu_k$ and the mixture mean $\mu = \sum_k w_k \mu_k$:

$$\mathrm{Var}(\theta \mid D) = \underbrace{\sum_k w_k\, \mathrm{Var}(\theta \mid D, \mathcal{M}_k)}_{\text{within-model (data) term}} + \underbrace{\sum_k w_k\, (\mu_k - \mu)^2}_{\text{between-model (systematic) term}}$$

where:
* within term: what a single-model fit would report, set by measurement noise and parameter degeneracies
* between term: zero if all models agree, grows with the scatter of their best values. a single-model fit sets this to zero by construction

## core intuition

a single-grid fit is not *wrong* about its own error, it is just silent about the second term. averaging does not shrink anything; it adds a non-negative term. so a model-averaged posterior is always at least as wide as the weighted average of its components.

## worked numbers from LACHESIS

for stellar age on the 76 asteroseismic benchmark stars:

* between-grid term $\approx 11\%$ of the total age **variance** (median fraction 0.09)
* this corresponds to the $\sim 9\%$ inter-grid age scatter sitting underneath a $\sim 22$–$28\%$ per-star age uncertainty
* check: variances add, not standard deviations. $9^2 / 28^2 \approx 0.10$, consistent with the 11%

so the model term is **real but subdominant**: the age error is dominated by the weak leverage of photometry on the stellar interior (see [[Photometric age degeneracy on the main sequence]]), not by the choice of grid. for mass and radius the between-grid term is even smaller ($\sim 1.7\%$ and $\sim 0.3\%$).

## see also

- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Bayesian model averaging]]
- [[Stellar model grid systematics and the inter-grid floor]]
- [[Posterior calibration - coverage, pull and PIT]]
- source: 2610.01931-astro.ph
