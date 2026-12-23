---
layout: "default"
title: "Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin"
---
# Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin

In earlier Gaia releases, `gaia_source` came from a single homogeneous astrometric pipeline (AGIS). Gaia DR4 changes this paradigm: `gaia_source` (~2.00 billion rows) is a **consolidated** catalogue that picks the best-suited model across DPAC pipelines for each source, while the homogeneous single-pipeline outputs live in `all_source_astrometry`, `all_source_photometry`, and `all_source_rvs` (~2.79 billion rows).

For astrometry, the consolidation decision tree works in order:
1. Start from `all_source_astrometry` (AGIS).
2. If an eligible Non-Single Star (NSS) solution exists in `nss_two_body_orbit`, `nss_acceleration_astro`, `nss_vim_fl`, or `nss_multiple_orbits`, it supersedes AGIS (`nss_resolved_pair` is not used in DR4).
3. Otherwise, the Source Consolidator (SCON) compares AGIS against SEAPipe (`gaia_source_environment`) and crowded-field (`crowded_field_source`) solutions using the combined error metric $\mathrm{QUADSUM} = \sqrt{\sigma^2_{\mu_{\alpha\ast}} + \sigma^2_{\mu_\delta} + (0.445\,\sigma_\varpi)^2}$.
4. Unmatched SEAPipe/CF sources are added, and duplicate and astrometric-quality filters are applied last.

In total, 77 533 931 AGIS solutions were superseded (including ~7 million NSS solutions). Always check the provenance string `astrometry_origin` (and similarly `g_photometry_origin`, `colour_origin`, `radial_velocity_origin`, `ap_origin`, `extinction_origin`) before comparing sources. When SEAPipe or CF wins, `source_id` stays unchanged and the winning pipeline's id is stored in `winning_source_id_astro`. Correlations in `gaia_source` stay limited to the first 5 or 6 parameters; retrieve the full orbital or acceleration model from the table named in `astrometry_origin`.

![gdr4 doc13 astrometry tree](../../assets/images/gdr4_doc13_astrometry_tree.png)
*Fig. 18.4 of the DR4 documentation, p. 1356. Decision tree for consolidating astrometry into `gaia_source`.*

## Source
- Gaia DR4 documentation, release 1.0: section 18.4 (doc p. 1353 to doc p. 1357) and datamodel 25.1.1 (doc p. 1648).

## See Also
- [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
- [[15_Datamodel_Key_Tables]]
- [[Known gaia_source problems in Gaia DR4, NSS sources without parallax and duplicate pairs within 120 mas]]
- [[Gaia DR4 astrometric_params bit code, from 2-parameter to orbital, acceleration and VIM solutions]]
- [[Gaia_DR4_MOC]]
