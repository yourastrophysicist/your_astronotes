---
layout: "default"
title: "Bayesian model averaging"
---
**bayesian model averaging (BMA)** is what you do when several models can all explain the data and you do not want to bet everything on one of them. instead of picking the winner (model *selection*), you keep every model and let each one vote on the parameter you care about, with a vote proportional to how well it predicted the data.

## core physical intuition

in a single-model fit the evidence $P(D \mid \mathcal{M})$ is just a normalisation constant that nobody looks at. as soon as there are $K$ candidate models it becomes the thing that ranks them (see [[Bayesian evidence and model selection]]). BMA goes one step further than ranking: if a quantity $\Theta$ means the same thing in all models (e.g. the mass of a star, whichever isochrone grid is used), then the uncertainty about *which model is right* is just one more nuisance to marginalise over.

the result is a posterior that is a **mixture** of the per-model posteriors. if the models agree, the mixture looks like any one of them. if they disagree, the mixture is wider (or even multi-modal), and that extra width *is* the model systematic, now sitting inside the error bar instead of in a separate "± syst" term.

## key equations

posterior probability of model $\mathcal{M}_l$ out of $K$:

$$P(\mathcal{M}_l \mid D) = \frac{P(D \mid \mathcal{M}_l)\, P(\mathcal{M}_l)}{\sum_{m=1}^{K} P(D \mid \mathcal{M}_m)\, P(\mathcal{M}_m)}$$

model-averaged posterior of a shared parameter $\Theta$:

$$P(\Theta \mid D) = \sum_{l=1}^{K} P(\Theta \mid D, \mathcal{M}_l)\, P(\mathcal{M}_l \mid D)$$

with a uniform prior over models the weights reduce to normalised evidences:

$$w_l = \frac{\mathcal{Z}_l}{\sum_m \mathcal{Z}_m}$$

where:
* $\mathcal{Z}_l = P(D \mid \mathcal{M}_l)$: evidence of model $l$, usually from [[Nested sampling algorithm and Bayesian evidence computation]]
* $P(\Theta \mid D, \mathcal{M}_l)$: the ordinary single-model posterior
* in practice: resample each model's posterior chain in proportion to $w_l$ and concatenate

## things that are easy to get wrong

* **the weights are not a physics ranking.** the evidence measures how well a model reproduces the *observables* (photometry), not how accurate its *derived* parameters are. in LACHESIS, BaSTI gives the most accurate masses and radii but only a middling weight.
* **a uniform model prior is a convention, not "uninformative".** it treats near-duplicate models as independent votes, so an ensemble with three cousins of the same code would drag the average that way.
* **evidences must be comparable.** each model's evidence depends on its prior volume, so priors have to be put on a common scale first (see [[Prior volume dependence of the Bayesian evidence]]).
* **BMA only covers the models you included.** it marginalises over the ensemble, not over all possible physics. whether it stays honest outside the ensemble has to be tested (see [[Injection-recovery tests and out-of-ensemble misspecification]]).
* **the payoff is calibration, not a smaller error.** the averaged posterior is *wider* than a single-model one (see [[Law of total variance for mixture posteriors]]), and that is the point (see [[Posterior calibration - coverage, pull and PIT]]).

## astrophysical context

* stellar isochrone fitting across MIST / PARSEC / Dartmouth / BaSTI / YaPSI: LACHESIS (vines & ware 2026), first use of BMA for isochrones
* SED fitting across stellar atmosphere libraries: ARIADNE (vines & jenkins 2022)
* cosmological model comparison (review: parkinson & liddle 2013)
* statistical reference: hoeting et al. 1999

## see also

- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Bayesian evidence and model selection]]
- [[Nested sampling algorithm and Bayesian evidence computation]]
- [[Prior volume dependence of the Bayesian evidence]]
- [[Law of total variance for mixture posteriors]]
- [[Stellar model grid systematics and the inter-grid floor]]
- [[Isochrones and isochrone fitting]]
- source: 2610.01931-astro.ph
