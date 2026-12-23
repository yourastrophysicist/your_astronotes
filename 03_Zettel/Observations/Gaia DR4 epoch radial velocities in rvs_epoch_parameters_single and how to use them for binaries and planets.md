---
layout: "default"
title: "Gaia DR4 epoch radial velocities in rvs_epoch_parameters_single and how to use them for binaries and planets"
---
# Gaia DR4 epoch radial velocities in rvs_epoch_parameters_single and how to use them for binaries and planets

For the first time in a full Gaia release, DR4 publishes per-transit radial velocities (RVs) over 66 months. They are delivered via DataLink (not TAP) in `rvs_epoch_parameters_single` for stars with `external_apparent_grvs` $\le 14$, alongside double-lined epochs in `rvs_epoch_parameters_double` (`radial_velocity_primary`, `radial_velocity_secondary`, `covariance_v1_v2`), epoch spectra in `rvs_epoch_spectrum`, and per-CCD status in `rvs_transit_description`.

Across the release, DR4 contains 1 349 351 185 single-star epoch RVs, of which 695 483 605 are valid, and 787 312 double-lined epochs, of which 777 354 are valid. Fainter stars (`external_apparent_grvs` $> 14$) do not receive epoch RVs because a single transit at $G_\mathrm{RVS} \sim 13.5$ already has $\mathrm{SNR} \sim 1$; they receive only epoch spectra and epoch $G_\mathrm{RVS}$.

Key columns in `rvs_epoch_parameters_single` include the barycentric `radial_velocity` at time `obs_time_rv`, its calibrated uncertainty, `raw_radial_velocity_error`, `radial_velocity_mc_error`, `rad_vel_bary_corr` (accurate to about $1\ \mathrm{cm\ s^{-1}}$), `rv_systematic_corr`, `rv_outlier_probability`, `grvs_flux`, `grvs_mag`, and epoch `vbroad` (for $G_\mathrm{RVS} \le 12$).

Two empirical corrections are already built into the published epoch values:

1. **Systematic offset**: a time- and magnitude-dependent offset (7-degree polynomial in magnitude) was removed by shifting the CCD spectra; the applied shift is recorded in `rv_systematic_corr` and should not be subtracted a second time.
2. **Error inflation**: raw single-transit errors underestimate the scatter and were inflated according to Eq. 6.7:

$$\mathrm{RVError_{corr}} = \sqrt{A + B(G_\mathrm{RVS}) \cdot \mathrm{RVError}^2}$$

with $A = 0.02$ and $B(G_\mathrm{RVS})$ a 5-degree polynomial over $G_\mathrm{RVS} \in [3, 14]$ tuned so the median z-score equals 1.0.

For binary and exoplanet studies, epoch RVs let you test whether an astrometric orbit candidate shows matching Doppler motion, constrain the systemic velocity and inclination ambiguity, and flag blended transits (deblended epoch RVs keep their accuracy but lose 20 to 30% in precision). Check `rv_outlier_probability` (from a balanced random forest on CCF shape) and keep in mind that for bright astrometric binary candidates, epoch RVs were already corrected for the small wavelength shift caused by orbital motion on the sky.

## Source
- doc p. 472 to p. 476 (epoch RVS tables and SNR limit)
- doc p. 512 to p. 516 (systematic correction, error inflation Eq. 6.7 and barycentric correction)
- doc p. 526, p. 530 (deblended precision and epoch validity counts)

## See Also
- [[05_Spectroscopic_Processing_RVS]]
- [[Gaia DR4 RVS radial velocity tables, gaia_source, all_source_rvs and the invalid majority]]
- [[Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude]]
- [[Line Integral Analysis, systemic velocity and semi-amplitude from Gaia RVS CCFs with a known astrometric orbit]]
- [[Keplerian radial velocity and Doppler semi-amplitude]]
- [[Barycentric velocity correction and flux-weighted exposure time in radial velocity surveys]]
- [[Gaia_DR4_MOC]]
