---
layout: "default"
title: "Gaia DR4 variability detection with empirical p-values and the phot_variable_flag"
---
# Gaia DR4 variability detection with empirical p-values and the phot_variable_flag

In Gaia DR4, General Variability Detection (GVD) is the first gate of the variability pipeline, applied to roughly 2 billion sources that have at least five clean G-band field-of-view transits over the 66-month baseline. Rather than placing a fixed cut on a single scatter metric (which fails across magnitudes because Gaia's noise properties vary strongly with brightness and processing mode), GVD converts 14 variability statistics into empirical p-values inside 0.1 mag bins.

Photometric Primary and Secondary sources are handled separately because Secondary sources (crowded or blended objects requiring special photometric processing) have higher noise and more frequent artefacts. Within each 0.1 mag bin of representative all-sky "6k catalogues" (up to 6,000 sources per bin), the left and right tails of each metric are fitted independently using a generalised exponential model:
$$f(x) = a\,\exp\left\{-\left[\frac{|x - \mathrm{mode}(x)|}{b}\right]^{c}\right\}$$
excluding 8 to 16% of each tail so genuine variables do not bias the fit. Assuming fewer than about 20% of stars are detectably variable, variables stand out as tail excess, and the complementary CDF gives each source's empirical p-value. Two-tailed metrics such as the Abbe value (von Neumann ratio) and skewness receive separate left- and right-tailed p-values because slow variables (LPVs, AGNs) populate low Abbe while eclipsing binaries reach large positive magnitude skewness.

Two XGBoost classifiers (23 features for Primary, 19 for Secondary, combining the 14 p-values with amplitudes, colours, `log_qso_var`, `non_qso_prob`, `spearman_ipd_g`, and `abbe_folded_mag_g_fov`) output an uncalibrated score `phot_variable_score` (stored for 1,952 million sources in `all_source_flags` and 1,933 million in `gaia_source`) and `phot_variable_flag`:
- `VARIABLE`: 291 million (281 million in `gaia_source`, ~15% of processed sources; threshold score >= 0.5, plus 12.96 million from special variability detection modules). The 278 million GVD `VARIABLE` sources feed supervised classification.
- `POSSIBLE`: 112 million (111 million in `gaia_source`, $0.045 \le \text{score} < 0.5$), dominated by low-amplitude variables (median `trimmed_range_mag_g_fov` = 0.05 mag vs 0.20 mag for `VARIABLE`).
- `NON_VARIABLE`: 1,549 million (1,542 million in `gaia_source`).
- `NOT_AVAILABLE`: 841 million (67 million in `gaia_source`).

All 14 p-values and features are published in `vari_gvd_classifier_feature` for 403 million sources. Spurious scan-angle signals are intentionally retained in `VARIABLE` and must be filtered downstream.

![gdr4 p244 variable score](../../assets/images/gdr4_p244_variable_score.png)
*Fig. 8 of DPACP-244, p. 7. Distribution of `phot_variable_score` for ~2 billion sources; the vertical line at 0.5 marks the `VARIABLE` threshold.*

## Source
- DPACP-244, p. 2-7, 11-12

## See Also
- [[DPACP-244_General_Variability_Detection]]
- [[Scan-angle spurious variability in Gaia light curves and the IPD and flux-excess correlations]]
- [[Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
