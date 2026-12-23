---
layout: "default"
title: "Gaia DR4 Performance Verification tables, peer-reviewed convenience catalogues including gaia_exoplanet_candidates"
---
# Gaia DR4 Performance Verification tables, peer-reviewed convenience catalogues including gaia_exoplanet_candidates

Alongside the formal DPAC catalogue tables, Gaia DR4 hosts 19 **Performance Verification (PV) tables** under the `Performance verification` branch of the Gaia ESA Archive, accompanying the 14 Gaia Collaboration PV papers (chapter 24). Every PV table is built strictly from public DR4 (and public external) data and is fully reproducible by external scientists.

One caveat distinguishes PV tables from core DR4 tables: **PV tables passed A&A peer review, but they did not go through the formal internal DPAC catalogue validation route** (section 24.1).

For an exoplanet and astrometry thesis, the key PV tables are:
- **`gaia_exoplanet_candidates` (9 595 rows, 7 columns):** master index of Gaia exoplanet candidates from astrometry ($>8300$, including $>400$ in multiples and $>2500$ high-confidence), RV ($>40$ new), and transits ($>1000$, ~50% new). Carries `source_id`, `gaia_candidate_id` (`Gaia-ASOI-*`, `Gaia-TROI-*`, `Gaia-RVOI-*`), `gaia_confirmed_id`, `known_system`, `origin` (`ExoProba`, `LowmassProba`, `M2Upper`, `PDark`, `KnownOrbit`), `solution_type`, and `comments` (including false-positive flags). Join to `nss_two_body_orbit`, `nss_multiple_orbits`, `nss_masses`, and `vari_planetary_transit` for orbital parameters.
- **`rv_constrained_single_systems`, `rv_constrained_multiple_systems`, `rv_combined_orbital_solutions`:** RV-constrained and joint Gaia+RV solutions for known planetary systems.
- **`nss_orbital_alternative_validation_criteria_k1_a0`, `_k1_a23`, `_k2_a0`:** intermediate-model statistics for advanced filtering of exoplanet-pipeline orbits and mutual inclination posteriors for two-Keplerian systems.
- **`bh_two_body_orbit` (126 rows, 26 high-confidence BHs)** and **`nearest_stars_dynamics` (1 077 rows within 10 pc, incl. Proxima Cen)** and **`resolved_pair_orbit`** (MLR dynamical masses).

## Source
- Gaia DR4 documentation, release 1.0: chapter 24 (doc p. 1633 to doc p. 1643) and datamodel 25.11.5 (doc p. 2309 to doc p. 2310).

## See Also
- [[14_Gaia_ESA_Archive_and_Performance_Verification]]
- [[15_Datamodel_Key_Tables]]
- [[Validation of the Gaia DR4 catalogue, statistics, internal consistency, GOG simulations and external comparisons]]
- [[Gaia DR4 exoplanet pipeline, OrbitalAlternative solutions, BIC model choice and the five filters]]
- [[Gaia_DR4_MOC]]
