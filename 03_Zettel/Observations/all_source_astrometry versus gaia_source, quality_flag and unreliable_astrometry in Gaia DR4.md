---
layout: "default"
title: "all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4"
---
# all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4

Gaia DR4 separates the raw output of core astrometric processing from the consolidated main catalogue across two tables:

- **`all_source_astrometry`** holds about 2.8 billion entries: every source treated by the core processing regardless of solution quality. Its `source_id` links directly to `epoch_astrometry`, and it includes `astro_pipeline` (value 3 for core AGIS) and `spurious_class` for classifying spurious cross-match candidates.
- **`gaia_source`** is the consolidated catalogue of almost exactly 2 billion sources with the "optimal" astrometry alongside photometry, RVS, and astrophysical parameters. Here, `astrometry_origin` records whether a source keeps its AGIS solution or was replaced by a better solution from NSS, source-environment, bright-star, or crowded-field processing.

Two flags control sample cleanliness:

1. **`quality_flag`** (bitwise, 0 means high confidence): only AGIS solutions with `quality_flag = 0` can enter `gaia_source`. Core astrometry (`astro_pipeline = 3` and `quality_flag = 0`) totals 1 982 430 065 sources: 1 835 244 762 six-parameter solutions and 147 185 303 two-parameter solutions. For 2p solutions to enter `gaia_source`, they also need $N_\mathrm{tr,astr} \ge 5$ and $\sigma_\mathrm{pos,max} < 100$ mas.
2. **`unreliable_astrometry`**: a new DR4 boolean flag targeting spurious 6-parameter solutions caused by inconsistent cross-matches. Overall, 439 906 205 (23.97%) of high-confidence 6p solutions are flagged, mostly at faint magnitudes (median $G = 20.7$, rising to 97.5% at $G = 21$). Among bright stars it is rare: 0.4% at $G = 9$ to 12, 0.6% at $G < 16$, and 1.7% at $G < 18$. The documentation notes that `unreliable_astrometry` can advantageously replace a conventional cut on `ruwe` or `astrometric_gof_al`.

A third useful indicator is `blended_flag` (0 = non-blended transits only, 1 = blended only, 2 = mixed); the 14.1 million sources with `blended_flag = 2` are expected to be mostly poor. Example filtering from the documentation: `quality_flag = 0` with `astrometric_gof_al < 8` and `astrometric_sigma5d_max < 5` mas, optionally adding `astrometric_params = 95` and `blended = 0` (leaving over 1.6 billion sources). Keep in mind that any quality cut biases against binaries and crowded fields.

## Source
- DR4 documentation, chapter 3: `spurious_class` p. 253.
- DR4 documentation, chapter 4: table definitions p. 300, `blended_flag`, `quality_flag`, and `unreliable_astrometry` pp. 361 to 364, core counts and Table 4.7 pp. 385 to 386, filtering examples p. 394.

## See Also
- [[03_Astrometric_Processing_AGIS]]
- [[Gaia cross-match, linking detections to sources and why wrong matches give spurious astrometry]]
- [[Gaia DR4 ruwe is a rescaled unit weight error, and why it differs from DR3 ruwe]]
- [[Six-parameter and two-parameter solutions in Gaia DR4, pseudocolour prior and Galactic prior fallback]]
- [[Gaia_DR4_MOC]]
