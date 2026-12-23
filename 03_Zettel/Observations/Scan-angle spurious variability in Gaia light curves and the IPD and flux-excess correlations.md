---
layout: "default"
title: "Scan-angle spurious variability in Gaia light curves and the IPD and flux-excess correlations"
---
# Scan-angle spurious variability in Gaia light curves and the IPD and flux-excess correlations

Because Gaia measures brightness in rectangular along-scan windows as the spacecraft rotates and precesses, any source with non-point-like spatial structure (an extended galaxy, a close unresolved binary, or a star polluted by a bright neighbour) produces an apparent flux that varies systematically with the scan angle $\theta_{\mathrm{scan}}$. Combined with Gaia's 6-hour spin period (4 $\mathrm{d}^{-1}$ and its harmonics) and precession law, this creates spurious periodic or quasi-periodic photometric signals that mimic genuine variable stars.

In Gaia DR4, the General Variability Detection (GVD) module intentionally keeps these sources inside the `VARIABLE` sample because scan-angle modulation can also flag genuine unresolved binaries. Among the ~291 million `VARIABLE` sources, about 37 million (13%) have $\lvert\text{spearman\_g\_ipd}\rvert \ge 0.8$, and about 34 million of those receive no best class in supervised classification and are likely spurious. In the unsupervised sample (`vari_unsupervised`), a scan-angle filter flags 18.2% of bright ($G \le 15$) and 45.0% of faint ($G > 15$) variable primary sources.

Two diagnostic correlations published in the `spurious_signal` table quantify this effect:
- `phot_g_corr_ipd`: Spearman correlation between epoch G-band magnitudes and the Image Parameter Determination (IPD) goodness-of-fit cosine model as a function of scan angle.
- `phot_g_corr_exf`: Spearman correlation between epoch G-band magnitudes and the corrected BP+RP flux excess factor (which compares G flux to the sum of BP and RP fluxes, sensitive to background and neighbour contamination).

Downstream DR4 modules handle scan-angle artefacts in three complementary ways:
1. Direct cuts on `spurious_signal`: DPACP-244 suggests thresholds of 0.5 to 0.8 on `phot_g_corr_ipd` and `phot_g_corr_exf`; the YSO SOS applies `|phot_g_corr_ipd| < 0.41` and `|phot_g_corr_exf| < 0.8` (removing ~40% of inputs); SOS-AGN applies `phot_g_corr_ipd > -0.7` together with `ruwe < 1.3`.
2. Semi-supervised `OTHER` class: in `vari_classifier_result`, cutting on `prob_other` suppresses both the `r_ipd`-`r_exf` spurious locus and the 4 $\mathrm{d}^{-1}$ spin-harmonic frequency spikes.
3. Explicit frequency pre-whitening or masking around 4 $\mathrm{d}^{-1}$ and its harmonics (used in `PMSOscillator` and `vari_unsupervised` pulsator selections).

![gdr4 doc10 scanangle comb](../../assets/images/gdr4_doc10_scanangle_comb.png)
*Fig. from Gaia DR4 documentation Chapter 10 (variability processing). Scan-angle-induced frequency comb and spurious signal structure in Gaia epoch photometry.*

## Source
- DPACP-244, p. 3, 11
- DPACP-258, p. 10-11
- DPACP-250, p. 5-6
- DPACP-267, p. 6

## See Also
- [[Unresolved binary flux contamination and Gaia RUWE]]
- [[Gaia DR4 variability detection with empirical p-values and the phot_variable_flag]]
- [[Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class]]
- [[DPACP-244_General_Variability_Detection]]
- [[DPACP-258_Supervised_Classification_of_Variable_Sources]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
