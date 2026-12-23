---
layout: "default"
title: "DPACP-244 General Variability Detection"
---
# DPACP-244 General Variability Detection

## Metadata
- Authors: P. Gavras, L. Rimoldini, N. Chornay, B. Holl, K. Nienartowicz, G. Jevardat de Fombelle, M. Audard, C. Chaudet, P. Garcia-Lario, N. Mowlawi, P. Huijse, I. Lecoeur-Taibi, D. W. Evans, and L. Eyer.
- Title as printed: "Gaia Data Release 4. General variability detection".
- Journal: A&A, Gaia DR4 special issue, manuscript no. GaiaDR4_GVD.
- Status as printed: A&A proofs, received 24 September 2026, accepted 24 November 2026 (dated 1 December 2026).
- PDF: DR4-DPACP-244-General_Variability_Detection.pdf
- Documentation chapter: [[10_Variability_Processing]]

> **Source check (2026-12-02, pass 2).** Read in full: abstract and Sect. 1 Introduction (p. 1-2), Sect. 2 Data (p. 2-3), Sect. 3 Method including p-values, training sets, features, and classifiers (p. 3-6), Sect. 4 Results including periodic/non-periodic behaviour, detection rates, and validation (p. 6-11), Sect. 5 Conclusions (p. 11-12), Appendix A sample ADQL queries (p. 13-14), and Appendix B metric distribution captions (p. 15-17). All numbers come directly from the paper. The standard formulas for the Abbe value and the empirical complementary CDF in Sect. 3 are added context marked "(my step)".

## Executive Summary
General variability detection (GVD) is the first gate of the Gaia DR4 variability pipeline ([[10_Variability_Processing]], [[Gaia DR4 variability detection with empirical p-values and the phot_variable_flag]]). It decides, for about 2 billion sources with at least 5 clean $G$-band field-of-view (FoV) transits, whether a source is photometrically variable irrespective of type. Rather than cutting on a single scatter statistic, GVD builds empirical p-values for 14 variability metrics in 0.1 mag bins, then feeds them together with 13 additional features into two separate XGBoost classifiers, one for photometric Primary sources and one for photometric Secondary sources. The pipeline outputs `phot_variable_score` and `phot_variable_flag` (`VARIABLE`, `POSSIBLE`, `NON_VARIABLE`, `NOT_AVAILABLE`) in `all_source_flags` and `gaia_source`, plus a new archive table `vari_gvd_classifier_feature` for 403 million sources. Every downstream module that depends on generic variability (supervised classification in [[DPACP-258_Supervised_Classification_of_Variable_Sources]], unsupervised neural embeddings in [[DPACP-298_Neural_Network_Organisation_of_Variables]], and several Specific Object Studies) starts from the 278 million GVD `VARIABLE` sources (`gvd_probability >= 0.5`).

## 1. Introduction and evolution from DR1 to DR4 (Sect. 1)
Photometric variability separates into extrinsic mechanisms (geometry or observer motion: eclipses, rotational modulation, microlensing) and intrinsic mechanisms (physical luminosity changes: pulsations, eruptions, cataclysmic events), as well as combinations such as eclipsing binaries with pulsating components or pulsating R Coronae Borealis stars (p. 1).

Gaia observes each source on up to 9 astrometric CCDs separated by 4.85 s during a single FoV transit, followed by short repeat sequences a few hours later or roughly one month later (p. 2). Over the full mission (25 July 2014 to 15 January 2025, 3827 days), DR4 covers the first 66 months: 25 July 2014 10:30 UTC to 20 January 2020 22:00 UTC. Specialised detectors for solar-like stars ([[DPACP-305_Magnetic_Activity]]), microlensing, and short-timescale variations run independently of GVD as Special Variability Detection (SVD) modules.

GVD evolved across releases as photometric quality improved (p. 2):

| Release | Sky scope | Non-variable training definition | Model design |
|---|---|---|---|
| DR1 | South Ecliptic Pole | Least variable stars in OGLE-IV GSEP maps | Binary ML classifier |
| DR2 | All sky | Literature cross-match constant sources | 3-class (non-variable, low-amplitude, other) multi-stage classifier |
| DR3 | All sky | 75% least variable sources per 0.1 mag bin | Fixed scatter quantile + exception classifier for rare low-amplitude types |
| DR4 | All sky (~2B sources) | Empirical p-values of 14 metrics per 0.1 mag bin, flattened in 6k catalogues | Two XGBoost binary classifiers (Primary vs Secondary) |

## 2. Input data and Primary vs Secondary sources (Sect. 2)
GVD uses per-FoV and per-CCD $G$ epoch photometry together with integrated $G_\mathrm{BP}$ and $G_\mathrm{RP}$ photometry (p. 2). Before computing statistics, CU7 applies transit cleaning operators (Sect. 15.2.3.2 of [[10_Variability_Processing]]), recomputes each FoV $G$ flux after rejecting per-CCD outliers, and applies empirically renormalised photometric uncertainties in $G$ (CCD and FoV), $G_\mathrm{BP}$, and $G_\mathrm{RP}$.

Key dataset properties for the ~2 billion processed sources (requiring $\ge 5$ clean $G$ FoV transits; p. 2):
- Number of FoV $G$ observations per source: 5 to 310, mean 60.52; 90% of sources have $> 11$ $G$ FoV transits.
- Time baseline per source: 0.5 to 2005.5 d, mean 1784.8 d.
- Median $G$-band FoV magnitude: 1.2 to 24.5 mag.
- 5th-to-95th percentile trimmed range in $G$: 0.3 mmag to 11.6 mag.

**Photometric Primary vs Secondary sources:** Photometric Primary sources undergo nominal photometric processing, while Secondary sources require special treatment (for example due to crowding or blending) and therefore have noisier, broader metric distributions. This photometric Primary/Secondary split is distinct from the astrometric Primary/Secondary split in AGIS (p. 2).

**Retention of scan-angle artefacts:** Scan-angle-dependent spurious variability ([[Scan-angle spurious variability in Gaia light curves and the IPD and flux-excess correlations]]) is intentionally left in the GVD output. Its impact differs by class (extended objects, close pairs, crowded fields, LPVs, EBs, SNe, YSOs, magnetic stars), and it actually helps identify galaxies downstream. Users can filter these artefacts using `phot_g_corr_ipd` and `phot_g_corr_exf` in `gaiadr4.spurious_signal` with upper thresholds of 0.5 to 0.8 depending on desired purity (p. 3).

## 3. Method: empirical p-values, training sets, and classifiers (Sect. 3)

### 3.1 Empirical tail-fitting and the 6k catalogues
Theoretical null distributions of variability statistics fail on Gaia data because of unaccounted photometric systematics and strong magnitude dependence (p. 3). GVD instead builds empirical p-values directly from the observed distributions under the assumption that fewer than about 20% of sources are detectably variable, so genuine variables appear as tail excesses (slope breaks or long flat tails).

To remove magnitude dependence without losing sky representativeness, GVD builds two all-sky "6k catalogues" (one Primary, one Secondary) with quasi-uniform median $G$ distributions containing up to 6000 randomly drawn sources per 0.1 mag bin (merging bins at the bright and faint extremes where fewer sources exist; p. 3-4). Single-band metrics are binned in 0.1 mag of $G$ FoV; two-band metrics are binned in $G_\mathrm{BP}$ and $G_\mathrm{RP}$.

> [!math]- Derivation: Empirical tail model and p-value from the complementary CDF
> For each metric $x$ and 0.1 mag bin, the distribution is split at its mode $m = \mathrm{mode}(x)$. The left tail ($x \le m$) and right tail ($x \ge m$) are fitted separately with a stretched-exponential model (p. 3):
> $$f(x) = a\,\exp\left\{-\left[\frac{|x - \mathrm{mode}(x)|}{b}\right]^{c}\right\}, \qquad a, b, c > 0.$$
> (For the Abbe parameter, a linear tail fit was sufficient.) To prevent genuine variables from biasing the non-variable model, the outermost 8% to 16% of data in each tail is excluded before fitting (verified visually; a smaller fraction is excluded if data are sparse).
>
> *(my step)* Let $F_R(x)$ be the cumulative distribution function obtained by integrating the fitted right-tail density $f_R(x)$ normalised over $x \ge m$, and $F_L(x)$ the CDF of the fitted left-tail density $f_L(x)$ normalised over $x \le m$:
> $$p_{\text{right}}(x) = 1 - F_R(x) = \frac{\int_x^{\infty} f_R(u)\,du}{\int_{m}^{\infty} f_R(u)\,du}, \qquad p_{\text{left}}(x) = F_L(x) = \frac{\int_{-\infty}^{x} f_L(u)\,du}{\int_{-\infty}^{m} f_L(u)\,du}.$$
> By construction, a constant star drawn from the bulk distribution has $p \sim \mathcal{U}(0,1)$ (flat distribution), whereas a variable source in the tail excess produces a sharp spike near $p = 0$. For two-tailed metrics (Abbe, skewness, kurtosis), only the side matching the source's position relative to the mode is populated.

![gdr4 p244 abbe distribution](../../../assets/images/gdr4_p244_abbe_distribution.png)
*Fig. 2 of DPACP-244, p. 3. Distribution of `abbe_mag_g_fov` for 1 million randomly selected sources with $16.0 < G < 16.1$ mag and their `VARIABLE` subsample. The bulk peaks near 0.9; `VARIABLE` sources populate the low-Abbe tail picked up by `abbe_mag_g_fov_left_pval`.*

For Secondary sources, smaller sample sizes per bin produce noisier, broader distributions (sometimes with secondary peaks, as shown for flux skewness in Fig. 5, p. 5). Consequently, left-tailed kurtosis (`kurtosis_mag_g_fov_left_pval`) and the $G_\mathrm{BP}-G_\mathrm{RP}$ outlier median (`outlier_median_bp_rp_pval`) were dropped from the Secondary classifier due to poor overall fit quality (p. 4).

![gdr4 p244 abbe skewness by type](../../../assets/images/gdr4_p244_abbe_skewness_by_type.png)
*Fig. 6 of DPACP-244, p. 5. Density distributions of Abbe (a) and magnitude skewness (b) for cross-matched LPV, AGN, RRab, RRc, and EW variables. Slow variables (LPV, AGN) sit at small Abbe; eclipsing binaries extend to large positive magnitude skewness while brightening events sit at negative skewness, motivating independent left- and right-tail p-values.*

### 3.2 Published p-values and classifier features (Sect. 3.1, 3.2.1)
All 14 empirical p-values and 13 additional features (the union of the 23 Primary features and 19 Secondary features; exact split in Table 15.2 of [[10_Variability_Processing]]) are published in `vari_gvd_classifier_feature` (p. 4-6):

| Feature / column in `vari_gvd_classifier_feature` | Tail / type | Physical sensitivity |
|---|---|---|
| `reduced_chi_squared_mag_g_fov_pval` | Right p-val | Amplitude scatter around unweighted mean $G$ (unweighted avoids error-weighting bias on variables) |
| `stetson_mag_g_fov_pval` | Right p-val | Single-band Stetson index in $G$, pairing transits within 0.1 d |
| `stetson_mag_bp_rp_pval` | Right p-val | Two-band Stetson index pairing $G_\mathrm{BP}$ and $G_\mathrm{RP}$ within 0.01 d (same FoV transit) |
| `outlier_median_g_fov_pval` | Right p-val | Max $\lvert m_i - \mathrm{med}(m)\rvert / \sigma_i$ in $G$ FoV; detects flares, eclipses, microlensing |
| `outlier_median_bp_rp_pval` | Right p-val | Same outlier-median ratio on same-transit $G_\mathrm{BP}-G_\mathrm{RP}$ colour (dropped for Secondary) |
| `outlier_median_g_rp_pval` | Right p-val | Same outlier-median ratio on same-transit $G-G_\mathrm{RP}$ colour |
| `iqr_mag_g_fov_pval` | Right p-val | Interquartile range in $G$; outlier-resistant, sensitive to light-curve shape for symmetric signals |
| `spearman_bp_rp_pval` | Right p-val | Spearman rank correlation between $G_\mathrm{BP}$ and $G_\mathrm{RP}$ magnitudes |
| `abbe_mag_g_fov_left_pval`, `..._right_pval` | Left / Right p-val | Abbe smoothness parameter in $G$; left tail selects slow/correlated variations (LPV, AGN, transients) |
| `skewness_mag_g_fov_left_pval`, `..._right_pval` | Left / Right p-val | Sample-size unbiased unweighted magnitude skewness; right tail selects fadings (eclipses/transits), left selects brightenings |
| `skewness_flux_g_fov_left_pval` | Left p-val | Unbiased unweighted flux skewness; boosts positive flux skewness (brightenings) relative to magnitude skewness (Fig. 7, p. 6) |
| `kurtosis_mag_g_fov_left_pval`, `..._right_pval` | Left / Right p-val | Sample-size unbiased unweighted kurtosis cumulant in $G$ (left dropped for Secondary) |
| `median_mag_g_fov`, `median_mag_rp`, `median_mag_bp_minus_rp` | Raw | Unweighted median $G$, $G_\mathrm{RP}$, and possibly reddened $G_\mathrm{BP}-G_\mathrm{RP}$ colour |
| `std_dev_mag_bp_over_rp`, `pearson_bp_rp` | Raw | Ratio of $G_\mathrm{BP}$ to $G_\mathrm{RP}$ scatter and Pearson correlation between bands |
| `log_range_mag_g_fov`, `log_std_dev_mag_g_fov`, `log_std_dev_mag_g_ccd` | Raw | $\log_{10}$ of $G$ FoV range, $G$ FoV std dev, and per-CCD $G$ std dev |
| `log_qso_var`, `non_qso_prob` | Raw | Butler & Bloom (2011) DRW quasar variance $\log_{10}(\chi^2_\nu)$ and non-quasar metric adapted to DR4 |
| `spearman_ipd_g` | Raw | Spearman correlation between $G$ photometry and IPD model (used in Secondary classifier) |
| `abbe_folded_mag_g_fov` | Raw | Abbe value of $G$ folded at best period in $0.0004$-$25\ \mathrm{d}^{-1}$ |

> [!math]- Derivation: Abbe value (von Neumann ratio) and flux vs magnitude skewness
> *(my step)* For a time-ordered sequence of $N$ magnitudes $\{m_i\}_{i=1}^N$ with mean $\bar{m}$, the Abbe value (von Neumann ratio) compares half the mean squared successive difference to the sample variance:
> $$\mathcal{A} = \frac{N}{2(N-1)}\,\frac{\sum_{i=1}^{N-1}(m_{i+1}-m_i)^2}{\sum_{i=1}^{N}(m_i-\bar{m})^2}.$$
> For independent identically distributed white noise, $\mathbb{E}[(m_{i+1}-m_i)^2] = 2\,\mathrm{Var}(m)$, so $\mathcal{A} \approx 1$. When the signal varies smoothly on timescales longer than the cadence (LPVs, AGNs, or a correctly phase-folded periodic light curve), consecutive differences $m_{i+1}-m_i$ are much smaller than $m_i-\bar{m}$, driving $\mathcal{A} \to 0$.
>
> *(my step)* Because $m = -2.5\log_{10} F + \text{const}$ is a strictly decreasing concave transformation, a brief brightening event (flare, microlensing, nova) produces a large positive excursion in flux $F$ but a compressed negative excursion in magnitude $m$. Computing skewness in flux (`skewness_flux_g_fov_left_pval`) therefore makes brightening tails more discriminative than magnitude skewness, whereas dimming events (eclipses, transits) are more discriminative in magnitude (`skewness_mag_g_fov_right_pval`), as confirmed in Fig. 7 (p. 6).

### 3.3 Training sets and XGBoost classifiers (Sect. 3.2, 3.3)
- **Variable training sources:** Drawn from the supervised classification training set ([[DPACP-258_Supervised_Classification_of_Variable_Sources]]), including galaxies. Classes with $> 1000$ sources were damped by a power law with exponent ~0.8 (Primary) and ~0.9 (Secondary), yielding ~120 000 variable sources per source type (p. 5-6).
- **Non-variable training sources:** Drawn from the 6k catalogues after removing known variables. To prevent the classifier from exploiting uneven p-value coverage or brightness biases, p-value histograms were iteratively flattened across all p-value metrics (randomly pruning bins above the median count), and the $G$-band magnitude distribution was matched to the variable set. Total training sizes: **~244 000** (Primary) and **~253 000** (Secondary) (p. 6).
- **Models:** Two XGBoost classifiers trained on H2O with hyperparameters tuned via Cartesian grid search and features pruned via automated backward selection plus manual curation (23 features Primary, 19 Secondary). Training contamination is **0.60%** (Primary) and **3.05%** (Secondary), with $F_1 = 0.994$ (Primary) and $F_1 = 0.968$ (Secondary) (p. 6).

## 4. Results (Sect. 4)

### 4.1 Archive tables and source counts
GVD outputs populate `all_source_flags`, `gaia_source` (a subset of `all_source_flags`), and the new `vari_gvd_classifier_feature` table (which adds `is_primary` and repeats `gvd_probability` to avoid joining two huge tables; p. 6-7):

| `phot_variable_flag` | Definition | `all_source_flags` | `gaia_source` | Notes |
|---|---|---|---|---|
| `VARIABLE` | `score >= 0.5` or SVD-promoted | 291M | 281M | Includes 12.96M (12.91M) SVD promotions with score < 0.5; ~15% of GVD-processed sources |
| `POSSIBLE` | `0.045 <= score < 0.5` | 112M | 111M | Lower-amplitude variable candidates |
| `NON_VARIABLE` | `score < 0.045` | 1549M | 1542M | Constant within Gaia precision |
| `NOT_AVAILABLE` | $< 5$ clean $G$ FoV transits | 841M | 67M | Not processed by GVD |
| **Scored total** | `phot_variable_score` filled | **1952M** | **1933M** | 278M with `gvd_probability >= 0.5`; 114M with $0.045 \le p < 0.5$ (p. 12) |

`vari_gvd_classifier_feature` contains **403 million** rows (392M with `gvd_probability >= 0.045` plus 11M SVD-flagged variables; p. 7, p. 12). Across these 403M sources, the average is 53.4 FoV observations (5-310) over 1749.1 d (0.5-2005.4 d), median $G$ 1.2-24.4 mag, trimmed range 1 mmag to 11.6 mag; for `VARIABLE` alone, the averages are 55.2 observations and 1754.5 d (p. 7).

![gdr4 p244 variable score](../../../assets/images/gdr4_p244_variable_score.png)
*Fig. 8 of DPACP-244, p. 7. Distribution of `phot_variable_score` for ~2 billion sources in 0.01 bins. The vertical line at 0.5 marks the automatic `VARIABLE` threshold.*

![gdr4 p244 pval fractions](../../../assets/images/gdr4_p244_pval_fractions.png)
*Fig. 9 of DPACP-244, p. 8. Fraction of `POSSIBLE`, `VARIABLE`, and combined sources having $p < 0.01$ for each empirical p-value metric. Scatter-based metrics (`reduced_chi_squared_mag_g_fov_pval`, `iqr_mag_g_fov_pval`, `stetson_mag_g_fov_pval`) dominate `VARIABLE`, while shape and colour-outlier metrics add complementary sensitivity to `POSSIBLE` and low-amplitude classes.*

### 4.2 Periodic and non-periodic variables (Sect. 4.1, 4.2)
- **Periodic variables:** `abbe_folded_mag_g_fov` drops below 0.1 for well-phased periodic types such as RR Lyrae and W UMa (EW) contact binaries (Fig. 10, p. 8). Algol-type (EA) eclipsing binaries span low to high values because smoothness depends on how many transits fall inside the narrow eclipse.
- **Non-periodic variables and galaxy scan-angle signature:** Eruptive types (SDOR, FUOR, SN, GCAS, I) behave like constant stars in `abbe_folded_mag_g_fov` because they lack true periodicity. Galaxies peak near 0.4 due to scan-angle-induced spurious periodicity: among 3756 supervised-classified galaxies with `abbe_folded_mag_g_fov < 0.1`, 3069 (~82%) have $\lvert\text{spearman\_g\_ipd}\rvert \ge 0.8$ (Fig. 11, p. 8; a 5 arcsec Simbad cross-match confirms 1482 known objects with only 4 stars and 57 QSOs).
- **Slow/stochastic sensitivity of `abbe_mag_g_fov_left_pval`:** Table 1 (p. 10) ranks `classifier_best_class_name` by the fraction of sources with `abbe_mag_g_fov_left_pval < 0.01`:

| Class | Total sources | Sources with $p_{\text{Abbe,L}} < 0.01$ | Fraction |
|---|---|---|---|
| `BLAZAR` | 7 859 | 7 853 | 0.999 |
| `SN` | 3 159 | 3 064 | 0.970 |
| `AGN` | 2 296 618 | 2 226 614 | 0.970 |
| `N` (novae) | 29 | 27 | 0.931 |
| `RCB` | 478 | 437 | 0.914 |
| `MICROLENSING` | 3 837 | 3 353 | 0.874 |
| `SDOR` | 41 | 33 | 0.805 |
| `SYST` | 821 | 518 | 0.631 |
| `RS` | 22 465 | 13 410 | 0.597 |
| `SOLARLIKE` | 6 758 593 | 3 837 198 | 0.568 |

### 4.3 Detection rate across magnitude, sky density, and CaMD (Sect. 4.3)
The detection rate $r = N(\text{gvd\_probability} \ge 0.5) / n$ (with binomial uncertainty $\sigma_r = \sqrt{r(1-r)/n}$) decreases toward fainter magnitudes, and Secondary sources consistently have higher detection rates than Primary sources (p. 9).

![gdr4 p244 detection rate mag](../../../assets/images/gdr4_p244_detection_rate_mag.png)
*Fig. 12 of DPACP-244, p. 9. Variability detection rate per 0.5 mag bin in $G$ for Primary, Secondary, and all sources. Secondary sources stay elevated across most of the magnitude range.*

Evaluated across 49 152 order-6 HEALPix pixels (~0.9 deg$^2$ each), the highest detection rates occur in crowded fields (Galactic Centre, Magellanic Clouds) where Secondary sources dominate over Primary sources. In the peak pixel near the Galactic Centre (1.26M sources, only ~62k Primary), reduced $\chi^2$ is systematically shifted upward relative to the 6k catalogues (Fig. 13, p. 9), yielding ~82% Primary and ~54% Secondary detection rates due to crowding-induced photometric degradation (Fig. 14, p. 10).

In the colour-absolute-magnitude diagram (CaMD, built from 15M random quality-cut sources on a $250 \times 250$ grid, requiring $\ge 5$ sources/pixel), elevated detection rates trace real astrophysical instability and binary loci: LPVs on the upper RGB/AGB (~4.4M in DR4), the MS-WD binary/CV strip (~2.4M EBs in DR4), the extreme horizontal branch (subdwarfs), the RR Lyrae region, and the red lower main sequence (UV Ceti flare stars, T Tauri / YSOs) (p. 9-10).

![gdr4 p244 camd detection rate](../../../assets/images/gdr4_p244_camd_detection_rate.png)
*Fig. 16 of DPACP-244, p. 10. Colour-absolute-magnitude diagram colour-coded by GVD detection rate (`gvd_probability >= 0.5`, excluding SVD promotions). Dark purple regions trace LPVs, MS-WD/CV binaries, subdwarfs, RR Lyrae, and red-dwarf flare/YSO stars.*

### 4.4 Validation against the literature cross-match (Sect. 4.4)
Validation uses the DR4 update of the Gavras et al. (2023) literature cross-match (~14.55M sources, excluding 10 719 `NOT_AVAILABLE`; p. 9-11):

| Metric / breakdown | Top categories and counts |
|---|---|
| Cross-match flags (Table 2, p. 11) | `VARIABLE`: 12 298 683 (0.85); `NON_VARIABLE`: 1 843 920 (0.13); `POSSIBLE`: 400 447 (0.03); `NOT_AVAILABLE`: 10 719 (0.00) |
| Top-5 `NON_VARIABLE` (Table 3, p. 11) | `CST` 776 523 (0.42), `DSCT\|GDOR\|SXPHE` 203 481 (0.11), `ROT` 186 247 (0.10), `OMIT` 160 639 (0.09), `ECL` 83 509 (0.05; only 0.44% of all cross-matched EBs) |
| Top-5 `POSSIBLE` (Table 4, p. 11) | `LPV` 70 022 (0.17), `ROT` 49 184 (0.12), `L` 46 507 (0.12), `DSCT` 45 692 (0.11), `ECL` 37 883 (0.09) |
| Top-5 `VARIABLE` with `\|phot_g_corr_ipd\| > 0.8` and best class (Table 5, p. 11) | `SOLARLIKE` 1 187 787 (0.38), `S` 940 503 (0.30), `GALAXY` 742 197 (0.24), `L` 153 643 (0.05), `LPV` 42 977 (0.01) |

Key validation findings:
- **Literature constants (`CST`):** Out of ~875k `CST` sources, ~777k are `NON_VARIABLE`, while ~100k are flagged `POSSIBLE` (29%) or `VARIABLE` (71%). Of those `VARIABLE` `CST` sources, ~30% were promoted by SVD (`SOLARLIKE` and `S`), ~12% have $\lvert\text{spearman\_g\_ipd}\rvert > 0.8$, and ~37k have no supervised best class (p. 10).
- **Amplitude difference:** `POSSIBLE` sources are predominantly smaller-amplitude variables, with median `trimmed_range_mag_g_fov` = **0.05 mag**, compared to **0.20 mag** for `VARIABLE` (Fig. 18, p. 11).
- **Spurious-signal budget:** Counting $\lvert\text{spearman\_g\_ipd}\rvert \ge 0.8$ across the full DR4 catalogue gives **~37 million** `VARIABLE` (13%) and **~2 million** `POSSIBLE` (~2%). Only ~3 million of those 37 million have a `phot_variable_best_class`; the remaining **~34 million** without a best class are likely spurious and should be filtered (p. 11).

![gdr4 p244 trimmed range](../../../assets/images/gdr4_p244_trimmed_range.png)
*Fig. 18 of DPACP-244, p. 11. Area-normalised distribution of `trimmed_range_mag_g_fov` for cross-matched `POSSIBLE` (median 0.05 mag) and `VARIABLE` (median 0.20 mag) sources.*

## 5. Comparison with Gaia DR3
- **Baseline and volume:** 66 months vs 34 months; ~2 billion processed sources; 291M `VARIABLE` (281M in `gaia_source`) vs ~14.2M published variables in DR3.
- **Method:** DR3 defined non-variables as the 75% least variable sources per 0.1 mag bin; DR4 replaces that fixed quantile with 14 empirical tail-fitted p-values and two dedicated Primary/Secondary XGBoost classifiers.
- **New archive table:** `vari_gvd_classifier_feature` (403M rows) is published for the first time in DR4, alongside the continuous `phot_variable_score` for ~2 billion sources and the new `POSSIBLE` flag value (p. 7, p. 12).

## 6. Using it
Representative ADQL queries adapted from Appendix A (p. 13-14; labelled untested):

```sql
-- Untested (adapted from DPACP-244 Appendix A, Listings 1 & 2)
-- Select clean GVD variables, removing strong scan-angle IPD and flux-excess artefacts
SELECT gvd.source_id, gvd.gvd_probability, gvd.is_primary,
       gvd.reduced_chi_squared_mag_g_fov_pval,
       gvd.skewness_mag_g_fov_right_pval,
       ss.phot_g_corr_ipd, ss.phot_g_corr_exf
FROM gaiadr4.vari_gvd_classifier_feature AS gvd
JOIN gaiadr4.spurious_signal AS ss ON gvd.source_id = ss.source_id
WHERE gvd.gvd_probability >= 0.5
  AND gvd.is_primary = 'true'
  AND ABS(ss.phot_g_corr_ipd) < 0.5
  AND ss.phot_g_corr_exf < 0.5
```

```sql
-- Untested (adapted from DPACP-244 Appendix A, Listing 4)
-- Rank supervised best classes by fraction with significant left-tailed Abbe p-value
WITH k AS (
  SELECT classifier_best_class_name, COUNT(*) AS n_sources_all
  FROM gaiadr4.vari_classifier_result
  WHERE classifier_name = 'Ovr' AND classifier_best_class_name IS NOT NULL
  GROUP BY classifier_best_class_name
),
j AS (
  SELECT cr.classifier_best_class_name, COUNT(*) AS n_sources
  FROM gaiadr4.vari_classifier_result AS cr
  JOIN gaiadr4.vari_gvd_classifier_feature AS gf ON cr.source_id = gf.source_id
  WHERE cr.classifier_name = 'Ovr'
    AND gf.gvd_probability > 0.5
    AND gf.abbe_mag_g_fov_left_pval > -1
    AND gf.abbe_mag_g_fov_left_pval < 0.01
    AND cr.classifier_best_class_name IS NOT NULL
  GROUP BY cr.classifier_best_class_name
)
SELECT k.classifier_best_class_name, k.n_sources_all, j.n_sources,
       (1.0 * j.n_sources / k.n_sources_all) AS rate
FROM k JOIN j ON k.classifier_best_class_name = j.classifier_best_class_name
ORDER BY rate DESC
```

## 7. Caveats and Known Limitations
- **Uncalibrated score:** `phot_variable_score` (`gvd_probability`) is an uncalibrated XGBoost posterior, not a true probability (p. 7).
- **Spurious scan-angle contamination:** ~37M `VARIABLE` sources (13%, including ~34M without a best class) have $\lvert\text{spearman\_g\_ipd}\rvert \ge 0.8$. Always join `gaiadr4.spurious_signal` and cut on $\lvert\text{phot\_g\_corr\_ipd}\rvert$ and `phot_g_corr_exf` (0.5-0.8) unless studying galaxies (p. 3, p. 11).
- **Crowded-field inflation:** In dense regions (Galactic Centre, Magellanic Clouds) where Secondary sources outnumber Primary sources, degraded photometry inflates the detection rate to > 50% (p. 9-10).
- **Magnitude-extreme fits and p = 1 spikes:** At very bright or very faint magnitudes, sparse 6k samples produced noisier fits (forcing two p-values to be dropped for Secondary sources). Small spikes near $p = 1$ occur for extreme low values outside the 6k range or sources with very few transits (p. 4, p. 7).
- **`spearman_ipd_g` availability:** Used as a feature only in the Secondary classifier; for Primary sources read `phot_g_corr_ipd` from `gaiadr4.spurious_signal` (p. 8).

## 8. Relevance for a thesis
For an exoplanet or astrometry thesis, GVD serves two direct purposes:
1. **Host and reference star vetting:** Require `phot_variable_flag = 'NON_VARIABLE'` (and `is_primary = 'true'` if checking `vari_gvd_classifier_feature`) for astrometric reference stars or quiet planet hosts. Conversely, a candidate astrometric binary with `phot_variable_flag = 'VARIABLE'` and $\lvert\text{phot\_g\_corr\_ipd}\rvert \ge 0.5$ warns of a barely resolved companion or background blend.
2. **Low-amplitude dimming search:** Because `vari_gvd_classifier_feature` publishes shape-sensitive p-values for 403 million sources, you can query `skewness_mag_g_fov_right_pval < 0.01` together with `outlier_median_g_fov_pval` and low `phot_g_corr_ipd` to flag shallow, transit-like or grazing-eclipse dimming events among astrometric exoplanet hosts even when `phot_variable_flag = 'POSSIBLE'`.

## Points to remember
- GVD processes ~2 billion sources ($\ge 5$ clean $G$ FoV transits; mean 60.52 transits over 1784.8 d) using empirical tail-fitted p-values in 0.1 mag bins.
- Empirical tails are fitted with $a\exp\{-[\lvert x-\mathrm{mode}(x)\rvert/b]^c\}$ after excluding 8-16% of each tail so genuine variables do not bias the constant-star model.
- Two separate XGBoost classifiers handle photometric Primary (23 features, 244k training, 0.60% contamination, $F_1 = 0.994$) and Secondary (19 features, 253k training, 3.05% contamination, $F_1 = 0.968$) sources.
- `all_source_flags` (`gaia_source`) contains 291M (281M) `VARIABLE`, 112M (111M) `POSSIBLE` ($0.045 \le p < 0.5$), 1549M (1542M) `NON_VARIABLE`, and 841M (67M) `NOT_AVAILABLE`.
- `VARIABLE` includes 12.96M (12.91M) sources promoted by SVD modules despite `gvd_probability < 0.5`.
- `vari_gvd_classifier_feature` publishes all 27 union features plus `is_primary` and `gvd_probability` for 403 million sources.
- Two-tailed metrics (Abbe, skewness, kurtosis) are split at the mode into separate left and right p-values; flux skewness boosts brightenings while magnitude skewness boosts dimmings.
- `POSSIBLE` variables have median `trimmed_range_mag_g_fov` = 0.05 mag vs 0.20 mag for `VARIABLE`.
- ~37M `VARIABLE` sources (13%) have $\lvert\text{spearman\_g\_ipd}\rvert \ge 0.8$; ~34M of these have no best class and are likely scan-angle spurious signals.
- Crowded fields (low Primary-to-Secondary ratio) show strongly elevated detection rates due to photometric degradation.

## Questions to check yourself
1. Why does GVD use empirical p-values per 0.1 mag bin instead of a fixed theoretical reduced $\chi^2$ threshold?
2. What is the difference between photometric Primary and Secondary sources, and why are two separate XGBoost classifiers trained?
3. Why are 8% to 16% of each tail excluded when fitting $a\exp\{-[\lvert x-\mathrm{mode}(x)\rvert/b]^c\}$ to the 6k catalogues?
4. Which metrics are two-tailed, and why does GVD include both `skewness_mag_g_fov_left_pval` and `skewness_flux_g_fov_left_pval`?
5. What separates `POSSIBLE` from `VARIABLE` in threshold, amplitude, and dominant literature classes?
6. How do `abbe_mag_g_fov_left_pval` and `abbe_folded_mag_g_fov` differ in what variable classes they select?
7. Why were sources with scan-angle spurious signals kept in `VARIABLE`, and how many `VARIABLE` sources have $\lvert\text{spearman\_g\_ipd}\rvert \ge 0.8$?
8. Why does the GVD detection rate spike in the Galactic Centre and Magellanic Clouds?
9. Which DR4 tables carry GVD outputs, and why is `gvd_probability` duplicated in `vari_gvd_classifier_feature`?

> [!example]- Answers
> 1. Unaccounted photometric systematics and strong magnitude dependence invalidate theoretical null distributions; empirical 0.1 mag fits turn constant stars into flat $p \sim \mathcal{U}(0,1)$ distributions across all magnitudes (p. 3).
> 2. Primary sources use nominal photometry while Secondary sources need special processing (crowding/blending) and have broader, noisier metric distributions. Separate classifiers avoid over-flagging Secondary sources and losing true Primary variables (p. 2, p. 5).
> 3. So that the tail excess produced by genuine variables (assumed $< 20\%$ of sources) does not pull the fitted constant-star model upward (p. 3).
> 4. Abbe, magnitude skewness, and kurtosis are two-tailed and split at the mode. Flux skewness boosts positive flux excursions (brightenings like flares/microlensing) because magnitude is logarithmic and compresses brightenings (p. 4-6).
> 5. `POSSIBLE` has $0.045 \le p < 0.5$ vs `VARIABLE` $p \ge 0.5$ (or SVD promotion); median `trimmed_range_mag_g_fov` is 0.05 mag for `POSSIBLE` vs 0.20 mag for `VARIABLE`; top cross-match `POSSIBLE` classes are LPV (17%), ROT (12%), L (12%), DSCT (11%), ECL (9%) (p. 7, p. 11).
> 6. Unfolded `abbe_mag_g_fov_left_pval` selects slow/stochastic variables (BLAZAR 99.9%, SN 97%, AGN 97%, RCB, microlensing), whereas `abbe_folded_mag_g_fov` drops below 0.1 for well-phased periodic variables (RR Lyrae, EW) (p. 7-10).
> 7. Spurious scan-angle variability helps identify galaxies and can coexist with genuine variability; ~37M `VARIABLE` sources (13%) have $\lvert\text{spearman\_g\_ipd}\rvert \ge 0.8$, of which ~34M have no best class (p. 3, p. 11).
> 8. Crowding degrades photometric quality and shifts reduced $\chi^2$ upward, so pixels with low Primary-to-Secondary ratios show inflated detection rates (> 50% in the peak Galactic Centre pixel) (p. 9-10).
> 9. `all_source_flags` and `gaia_source` carry `phot_variable_score` and `phot_variable_flag`; `vari_gvd_classifier_feature` carries the 27 features plus `is_primary` and a copy of `gvd_probability` to avoid joining two massive tables (p. 6-7).

## Linked References
- [[Gaia DR4 variability detection with empirical p-values and the phot_variable_flag]]
- [[Scan-angle spurious variability in Gaia light curves and the IPD and flux-excess correlations]]
- [[Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class]]
- [[DPACP-258_Supervised_Classification_of_Variable_Sources]]
- [[DPACP-298_Neural_Network_Organisation_of_Variables]]
- [[DPACP-305_Magnetic_Activity]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
