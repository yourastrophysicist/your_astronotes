---
layout: "default"
title: "Robust scatter NMAD versus RMSE"
---
two ways to say "how scattered are my residuals", which answer different questions. the **NMAD** describes the typical object and ignores outliers. the **RMSE** describes the whole distribution, tails included. quoting both, and comparing them, tells you whether you have a tail problem.

## definitions

for fractional residuals $r_i = \Delta x_i / x_i = (x_\mathrm{fit} - x_\mathrm{ref})/x_\mathrm{ref}$:

$$\mathrm{NMAD} = 1.4826 \times \mathrm{median}\left(\,\left| r_i - \mathrm{median}(r) \right|\,\right)$$

$$\mathrm{RMSE} = \left[ \frac{1}{N} \sum_i r_i^2 \right]^{1/2}$$

where:
* $1.4826 = 1/\Phi^{-1}(0.75)$: the factor that makes the median absolute deviation equal to $\sigma$ for a gaussian
* NMAD is centred on the median, so it measures **precision** only
* RMSE is centred on zero, so it mixes scatter **and** bias

the companion accuracy statistic is the signed median residual (the bias), with a bootstrap 95% confidence interval.

## how to read the pair

* NMAD ≈ RMSE: residuals are close to gaussian and unbiased
* RMSE ≫ NMAD: a heavy tail of outliers, or a bias, or both

LACHESIS (combined-prior, 76 asteroseismic stars):

| | bias | NMAD | RMSE |
| :--- | :--- | :--- | :--- |
| mass | −3.4% | 4.3% | 6.9% |
| radius | +0.7% | 1.6% | 2.7% |
| age | +5.7% | 32% | 48% |


![2610.01931 fig2 recovery mass radius age](../../assets/images/2610.01931_fig2_recovery_mass_radius_age.png)
*vines & ware (2026), fig. 2. most points hug the 1:1 line, a few sit far off: that tail is what the RMSE sees and the NMAD ignores.*

the RMSE is consistently ~1.5× the NMAD, so there is a tail of poorly recovered stars rather than a uniformly worse typical star. the "4% mass, 2% radius, 30% age" in the abstract are the NMAD values.

when reading any paper: check which of the two a quoted "scatter" is. the same idea is standard in photometric redshifts (see [[Photo-z biases and catastrophic outliers]]).

## see also

- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Posterior calibration - coverage, pull and PIT]]
- [[Photo-z biases and catastrophic outliers]]
- source: 2610.01931-astro.ph
