---
layout: "default"
title: "RUWE in Gaia DR4, renormalised for six parameters, null for NSS solutions, with astrometric_gof_al as the better fit statistic"
---
# RUWE in Gaia DR4, renormalised for six parameters, null for NSS solutions, with astrometric_gof_al as the better fit statistic

In Gaia DR4, `ruwe` (Renormalised Unit Weight Error) rescales the along-scan Unit Weight Error,

$$\mathrm{UWE} = \sqrt{\frac{\text{astrometric\_chi2\_al}}{\nu}}, \qquad \nu = \text{astrometric\_n\_good\_obs\_al} - N,$$

with $N = 6$ parameters solved in the AGIS 6-parameter update. Rescaling forces a well-behaved single star to follow $\mathrm{ruwe} \simeq 1.0$, while values significantly above 1 indicate a poor single-star fit (binaries, extended objects, or crowding). Across `gaia_source`, `ruwe` spans 0.205 to 844 (mean 1.13, 240 924 025 nulls).

Two major DR4 changes affect how you use `ruwe`:
1. **`ruwe` is null for non-AGIS and almost all NSS solutions:** it is set to null for 2-parameter solutions ($N=2$), SEAPipe (`gaia_source_environment`), crowded-field (`crowded_field_source`), `nss_two_body_orbit`, `nss_vim_fl`, `nss_multiple_orbits`, and non-Jerk `nss_acceleration_astro` solutions. If you filter `WHERE ruwe < 1.4` on `gaia_source`, you silently drop all NSS exoplanet and binary hosts!
2. **`astrometric_gof_al` is preferred in DR4:** the documentation explicitly notes that starting with DR4, the Gaussianised statistic `astrometric_gof_al` is more useful than `ruwe` as a general goodness-of-fit measure, because it accounts for the degrees of freedom $\nu$ and has a direct statistical interpretation. `ruwe` is retained mainly for continuity with DR2/DR3.

![gdr4 doc13 ruwe hist](../../assets/images/gdr4_doc13_ruwe_hist.png)
*Fig. 22.39 of the DR4 documentation, p. 1598. Distribution of $\log_{10}(\mathrm{ruwe})$ for 6-parameter solutions in `gaia_source`: sharp peak near 1 with a tail to high values.*

## Source
- Gaia DR4 documentation, release 1.0: datamodel 25.1.1 (doc p. 1660), Table 22.1 (doc p. 1431), and Fig. 22.39 (doc p. 1598).

## See Also
- [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
- [[15_Datamodel_Key_Tables]]
- [[Gaia DR4 ruwe is a rescaled unit weight error, and why it differs from DR3 ruwe]]
- [[Unresolved binary flux contamination and Gaia RUWE]]
- [[Gaia_DR4_MOC]]
