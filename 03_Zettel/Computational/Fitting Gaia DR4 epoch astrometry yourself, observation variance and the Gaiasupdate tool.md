---
layout: "default"
title: "Fitting Gaia DR4 epoch astrometry yourself, observation variance and the Gaiasupdate tool"
---
# Fitting Gaia DR4 epoch astrometry yourself, observation variance and the Gaiasupdate tool

Gaia DR4 publishes individual epoch measurements for the first time in `epoch_astrometry` (along with `bright_source_epoch_astrometry` and `crowded_field_epoch_astrometry`). Because these rows are already projected to local plane coordinate directions with attitude, geometric calibration, aberration, and solar-system light bending removed, you cannot use them to recalibrate Gaia or fit planetary masses. You can use them directly to fit parallaxes, proper motions, accelerations, Keplerian orbits (alone or jointly with external RVs), VIMs, or astrometric microlensing.

To match the exact weighting used by AGIS for a single-star fit, the observation variance per along-scan CCD measurement is (Eq. 4.25):

$$\sigma^2_{\mathrm{eff},l} = (\texttt{centroid\_pos\_error\_al})^2 + (\texttt{agis\_source\_excess\_noise})^2.$$

If you are fitting an orbital or acceleration model, drop the `agis_source_excess_noise` term from the fixed variance. That term was computed by AGIS to absorb the unmodelled binary wobble into the single-star residuals; keeping it fixed would down-weight the data and mask the real signal. Instead, fit a free astrometric jitter parameter in quadrature if needed (as the NSS pipelines do).

Several practical rules apply when building your own fit:
- **Avoid SM observations**: Sky Mapper centroid uncertainties are underestimated. Exclude SM transits where possible, or estimate your own uncertainty inflation factor.
- **Ignore across-scan coordinates**: AC observations are not used in the AGIS source update or NSS fits; fit only the along-scan coordinate $w$ using the scan angle $\theta$ and parallax factor $f_w$.
- **Include chromaticity if needed**: the epoch table provides `colour_factor_al` ($C_w$) so you can include a pseudocolour shift $(\hat\nu_\mathrm{eff} - \nu_\mathrm{eff})C_w$ as in the AGIS 6-parameter model.
- **Remember 2p sources**: two-parameter catalogue positions cannot simply be combined with external positions; always work from the epoch astrometry instead.

DPAC provides the Python package **Gaiasupdate**, which reproduces the AGIS source solution directly from `epoch_astrometry` and serves as a tested starting point for custom models. The NSS team also provides a Python library implementing their epoch-astrometry cleaning filters (flag cuts, 3$\sigma$ MAD clipping within transits, and transit binning).

## Source
- DR4 documentation, chapter 4: observation variance Eq. 4.25 p. 322, 2p caveat p. 362, what epoch astrometry can be fitted for, SM caveat, and Gaiasupdate pp. 375 to 380.
- DR4 documentation, chapter 11: NSS pre-processing Python library pp. 587 to 588.

## See Also
- [[03_Astrometric_Processing_AGIS]]
- [[Gaia DR4 epoch astrometry, local plane coordinates w and z and the scan angle theta]]
- [[Astrometric excess noise in Gaia DR4, a rescaled additive misfit in mas]]
- [[TUWE, the transit unit-weight error that inflates binned along-scan uncertainties in Gaia DR4 NSS processing]]
- [[Gaia_DR4_MOC]]
