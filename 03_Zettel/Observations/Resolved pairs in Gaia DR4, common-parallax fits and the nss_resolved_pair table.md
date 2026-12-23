---
layout: "default"
title: "Resolved pairs in Gaia DR4, common-parallax fits and the nss_resolved_pair table"
---
# Resolved pairs in Gaia DR4, common-parallax fits and the nss_resolved_pair table

Resolved binaries are a new processing channel in Gaia DR4, stored in `nss_resolved_pair` (and `nss_resolved_pair_supp`). When two stars are close on the sky and resolved as separate sources, their orbital period is typically much longer than the 5.5-year mission, so a full Keplerian fit is not attempted. Instead, both components are fitted jointly with AGIS astrometric equations, enforcing at least a **common parallax** for physical pairs.

The channel tests a hierarchy of models (Table 11.1 counts include `_supp`):
- **`ResolvedPairFixed`** (20 032 214 pairs): common parallax and shared proper motion (fixed separation).
- **`ResolvedPairLinear`** (1 844 267 pairs): common parallax with linear relative motion.
- **`ResolvedPairAcceleration` / `ResolvedPairJerk`**: common parallax plus mutual orbital acceleration or jerk, linked to the centre of mass via the fractional mass $\kappa_2 = M_2 / (M_1 + M_2)$.
- **`DiverseAcceleration`** (471 765) and **`DiverseJerk`** (473 758): component accelerations that cannot be explained by the visible pair alone, indicating a likely hierarchical triple or quadruple system.
- **`OpticalPair`** (9 915 773 pairs): chance alignments with distinct parallaxes, requiring $\lvert\varpi_1 - \varpi_2\rvert / \sqrt{\sigma_1^2 + \sigma_2^2} \ge 3$.

Model selection uses $\mathrm{BIC} = -2\ln L + k\ln n$ with the simplest-model rule: any valid model within $\Delta\mathrm{BIC} \le 10$ of the minimum is treated as equivalent, and the model with the fewest parameters is published ($\Delta\mathrm{BIC} > 5$ is strong, $> 10$ decisive). Pre-filters require acceleration or jerk significance $\ge 3$ and $\varpi/\sigma_\varpi \ge 20$ for accelerated models. In addition, 539 348 accelerating resolved components are fed into the main astrometric binary input list.

Several known issues affect `nss_resolved_pair`:
- `gof_with_astrometric_jitter` is not renormalised and is overestimated by about 3.5 near $G \sim 11.5$.
- No epoch flags are provided for `DiverseAcceleration` and `DiverseJerk` solutions.
- `nss_resolved_pair_supp` is missing the 274 pairs whose primary is brighter than $G = 7$.
- Some columns are null, and neither chromaticity correction nor a scan-angle model is included in the resolved-pair fits.

## Source
- DR4 documentation, chapter 11: Table 11.1 counts p. 586, input to astrometric binaries p. 592, resolved-pair models, $\kappa_2$, BIC selection, and pre-filters pp. 616 to 625, known issues p. 648.

## See Also
- [[07_Non-Single_Stars]]
- [[BIC model selection in Gaia DR4 NSS processing, the Delta BIC of 10 and the simplest-model rule]]
- [[Gaia DR4 non-single star tables and solution types, from nss_two_body_orbit to nss_resolved_pair]]
- [[Gaia DR4 epoch flag bug, missing bright binaries and the supp tables that supersede the main NSS tables]]
- [[Gaia_DR4_MOC]]
