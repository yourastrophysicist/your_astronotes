---
layout: "default"
title: "Epoch astrometry in Gaia DR4, per-transit local plane coordinates that let you refit the astrometry yourself"
---
# Epoch astrometry in Gaia DR4, per-transit local plane coordinates that let you refit the astrometry yourself

For the first time in a Gaia release, DR4 publishes the individual focal-plane astrometric measurements behind every source in the DataLink product `epoch_astrometry` (129 625 750 708 rows, ~62 to 75 TB; companion products exist for bright stars and crowded fields). It is not served via TAP; select sources with `all_source_flags.has_epoch_astrometry = 'true'` and fetch `EPOCH_ASTROMETRY` via DataLink.

Each row corresponds to one unique `(source_id, transit_id)` pair. Three source-level fields (`ra0`, `dec0`, `agis_source_excess_noise`) are repeated on every row for convenience. Per-CCD fields are 10-element arrays ordered `[SM, AF1, AF2, ..., AF9]`; transits on CCD row 4 have a null 10th element because WFS2 replaces AF9 there.

Measurements are given in **local plane coordinates (LPC)** around the reference point `(ra0, dec0)`:
- Along-scan position `centroid_pos_al` ($w$, mas) and uncertainty `centroid_pos_error_al`,
- Across-scan position `centroid_pos_ac` ($z$, mas, 2D windows only) and `centroid_pos_error_ac`,
- Geometry and timing needed to build a custom model: `obs_time_tcb` (ns), `obs_time_bary_corr`, `scan_pos_angle` (deg), `parallax_factor_al`, `parallax_factor_ac`, `colour_factor_al`, `used_by_agis_al`, plus `multipeak`, `blended`, `gates`, and `ccd_proc_flags`.

Because all calibration factors and uncertainties are included, users can refit standard 5/6-parameter astrometry (as verified by DPAC validators with PySpark) or fit custom Keplerian exoplanet orbits, joint Gaia + RV + Hipparcos models, or astrometric microlensing directly to the transits.

## Source
- Gaia DR4 documentation, release 1.0: section 19.5 (doc p. 1383 to doc p. 1384) and datamodel 25.3.1 (doc p. 1783 to doc p. 1799).

## See Also
- [[01_Introduction_to_Gaia_DR4]]
- [[15_Datamodel_Key_Tables]]
- [[Gaia DR4 epoch astrometry, local plane coordinates w and z and the scan angle theta]]
- [[Fitting Gaia DR4 epoch astrometry yourself, observation variance and the Gaiasupdate tool]]
- [[Astrometric exoplanet detection and Gaia astrometry]]
- [[Gaia_DR4_MOC]]
