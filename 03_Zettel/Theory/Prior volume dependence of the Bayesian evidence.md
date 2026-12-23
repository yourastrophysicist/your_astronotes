---
layout: "default"
title: "Prior volume dependence of the Bayesian evidence"
---
the bayesian evidence is not only a measure of fit quality. it is the likelihood **averaged over the prior**, so the size of the prior volume enters directly. two models that fit the data equally well get different evidences if one of them was allowed to roam over a larger parameter range.

## core physical intuition

$$\mathcal{Z} = \int \mathcal{L}(\theta)\, \pi(\theta)\, d\theta$$

take a 1D toy case: a flat prior of width $\Delta$ and a likelihood peak of height $\mathcal{L}_\mathrm{max}$ and width $\delta \ll \Delta$. then

$$\mathcal{Z} \approx \mathcal{L}_\mathrm{max}\, \frac{\delta}{\Delta}$$

the factor $\delta/\Delta$ is the occam penalty: the fraction of the prior that the data did not rule out. doubling $\Delta$ halves $\mathcal{Z}$ without changing the fit at all.

this is a feature when the prior range is a real physical statement about the model. it is a bug when the range is an accident of bookkeeping.

## why this matters for model averaging over grids

in [[Bayesian model averaging]] the weights are ratios of evidences, so anything that shifts $\ln \mathcal{Z}$ shifts the weights. stellar isochrone grids are tabulated over different ranges:

| grid | [Fe/H] | $\log \tau$ | $M_\mathrm{ini}$ ($M_\odot$) |
| :--- | :--- | :--- | :--- |
| MIST | −4.0 to +0.5 | 5.0–10.3 | 0.1–300 |
| PARSEC | −2.0 to +0.5 | 5.0–10.25 | 0.12–350 |
| Dartmouth | −2.0 to +0.5 | 9.0–10.18 | 0.1–2.2 |
| BaSTI | −2.0 to +0.3 | 9.0–10.18 | 0.1–2.4 |
| YaPSI | −0.75 to +0.5 | 8.7–10.18 | 0.6–2.0 |

if each grid's prior were normalised over its *own* coverage, a narrow grid like YaPSI would get an arbitrary boost and a wide grid like MIST an arbitrary penalty, purely because of how far its authors chose to compute tracks. the same happens with how finely the evolutionary index is sampled.

## the fix used in LACHESIS

normalise every grid's prior to a **common scale** before forming weights:

* IMF prior normalised over one reference mass range shared by all grids
* log-age and [Fe/H] priors taken flat over common intervals (the union of the grid coverages)

the evidence then measures the marginal likelihood under a prior that is *identical across grids*, so the weights reflect fit quality and not track extent. this only shifts each grid's $\ln \mathcal{Z}$ by a constant; the per-grid posteriors are untouched.

a related trick in the same code: the [[Equivalent evolutionary phase EEP]] prior depends on the grid interpolation at each proposed point, so it cannot be written as a nested-sampling prior transform. it is added to the log-likelihood instead.

## see also

- [[Thermodynamic integration and simulated annealing for the Bayesian evidence]]
- [[Prior volume shrinkage in nested sampling and the maximum of N uniform variables]]
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Bayesian evidence and model selection]]
- [[Bayesian model averaging]]
- [[Nested sampling algorithm and Bayesian evidence computation]]
- [[Uninformative priors and the principle of indifference]]
- source: 2610.01931-astro.ph
