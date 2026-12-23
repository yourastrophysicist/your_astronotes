---
layout: "default"
title: "BIC model selection in Gaia DR4 NSS processing, the Delta BIC of 10 and the simplest-model rule"
---
# BIC model selection in Gaia DR4 NSS processing, the Delta BIC of 10 and the simplest-model rule

A major change from Gaia DR3 to DR4 in the Non-Single Star (NSS) pipelines is how competing models are ranked for the same source. DR3 used a cascade that stopped at the least complex acceptable model. DR4 instead fits multiple candidate models independently and selects among valid models using the Bayesian Information Criterion (BIC):

$$\mathrm{BIC} = k\ln n - 2\ln L,$$

where $k$ is the number of free parameters, $n$ is the number of observations, and $\ln L$ is the maximised log-likelihood.

In the NSS channels that compare nested or competing physical models, especially resolved pairs (`nss_resolved_pair`) and eclipsing binaries, the BIC difference $\Delta\mathrm{BIC}$ between two models is interpreted with standard thresholds: $\Delta\mathrm{BIC} > 5$ is considered "strong" evidence and $\Delta\mathrm{BIC} > 10$ is considered "decisive" evidence.

To prevent overfitting noisy data with unnecessarily complex models (for example, adding jerk terms or extra eclipse geometry parameters that only marginally improve the likelihood), DR4 applies the **simplest-model rule**:
1. Find the minimum BIC among all valid candidate models for the source.
2. Treat every valid model within $\Delta\mathrm{BIC} \le 10$ of that minimum as statistically equivalent.
3. Publish the equivalent model with the fewest free parameters.

Across the other NSS pipelines, BIC plays closely related roles:
- **Main astrometric pipeline**: all candidate models (acceleration, orbital, VIM) are fitted independently, filtered for validity, and sorted by BIC; the lowest-BIC solution is forwarded to the combiner.
- **Exoplanet pipeline (`OrbitalAlternative`)**: evaluates up to 21 models (single Keplerian, Keplerian plus acceleration or jerk, and two Keplerians), selects the best model by BIC with an extra penalty against two-Keplerian models, and requires $\Delta\mathrm{BIC} > 0$ over the single-star model as one of its five publication filters.

This uniform BIC framework favours purity over completeness and ensures that extra parameters are only published when the data decisively require them.

## Source
- DR4 documentation, chapter 11: DR4 shift to BIC selection pp. 591 to 593, exoplanet pipeline BIC and two-Keplerian penalty pp. 614 to 615, resolved pairs $\Delta\mathrm{BIC} > 5$ / $> 10$ and simplest-model rule pp. 623 to 625, eclipsing binary BIC selection within 10 p. 716.

## See Also
- [[07_Non-Single_Stars]]
- [[Gaia DR4 exoplanet pipeline, OrbitalAlternative solutions, BIC model choice and the five filters]]
- [[Resolved pairs in Gaia DR4, common-parallax fits and the nss_resolved_pair table]]
- [[Eclipsing binary model in Gaia DR4 NSS, Roche geometry, fill factors and g_rank]]
- [[Gaia_DR4_MOC]]
