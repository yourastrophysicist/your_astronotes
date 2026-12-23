---
layout: "default"
title: "Validation of the Gaia DR4 catalogue, statistics, internal consistency, GOG simulations and external comparisons"
---
# Validation of the Gaia DR4 catalogue, statistics, internal consistency, GOG simulations and external comparisons

Gaia DR4 comprises more than 100 tables and several thousand columns. Beyond each Coordination Unit's internal pipeline checks, DPAC runs an independent global catalogue validation (chapter 19, Fabricius 2026) with two goals: verifying that tables were compiled as intended, and checking consistency across different pipelines.

Four complementary pillars form the validation suite:
1. **Per-column catalogue statistics (chapter 22):** null counts, min, max, mean, standard deviation, kurtosis, percentiles, and robust scatter estimates (10th to 90th percentiles) for every field.
2. **Internal consistency:** NaN/null/range checks, logical relations between columns, cross-pipeline agreement, absence of unexpected time gaps in epoch data, absence of excessive negative parallaxes, and spatial checks (e.g. QSO candidates should not cluster toward the Galactic centre or LMC). Validators also refitted the standard astrometric model to `epoch_astrometry` with PySpark for ~2 million sources and recovered `all_source_astrometry` within uncertainties.
3. **Comparison with GOG simulations:** simulated DR4 catalogues (`gaia_source_simulation`, `gum_*`) compared against real data on HEALPix level 6 and as a function of $G$ magnitude.
4. **External benchmarks and statistical diagnostics:** Gaia-ESO open clusters for AP and RV, HST globular cluster proper motions (Libralato et al. 2022) for AGIS, CF, and SEAPipe, plus two-sample Kolmogorov-Smirnov tests, Jensen-Shannon divergence, UMAP, and local Moran's I. Issues are raised only when several independent tests agree.

One key limitation: **Performance Verification tables** (chapter 24, including `gaia_exoplanet_candidates`) went through A&A peer review but did **not** pass through this formal internal DPAC validation route.

## Source
- Gaia DR4 documentation, release 1.0: chapter 19 (doc p. 1375 to doc p. 1388) and chapter 24.1 (doc p. 1633).

## See Also
- [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
- [[14_Gaia_ESA_Archive_and_Performance_Verification]]
- [[Known gaia_source problems in Gaia DR4, NSS sources without parallax and duplicate pairs within 120 mas]]
- [[Gaia DR4 Performance Verification tables, peer-reviewed convenience catalogues including gaia_exoplanet_candidates]]
- [[Gaia_DR4_MOC]]
