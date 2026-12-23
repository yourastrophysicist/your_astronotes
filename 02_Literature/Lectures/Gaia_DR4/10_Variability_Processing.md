---
layout: "default"
title: "10_Variability_Processing"
---
# 10_Variability_Processing

Gaia DR4 documentation, release 1.0 (ESA/DPAC, 2026), Part III, chapter 15 (Variability), printed pp. 897-1049.
Reference index [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read the whole chapter: 15.1 Introduction and 15.2 Global processing (doc p. 905 to p. 919), 15.3 GVD and 15.4 General classification (pp. 919-933, including Tables 15.1 to 15.6), 15.5 Unsupervised learning (pp. 933-936), 15.6 AGN to 15.10 LPV (pp. 936-960), 15.11 Microlensing (pp. 960-1016: all text, Table 15.7 header and first rows, figure captions; the per-candidate figure pages 985-1012 only skimmed), 15.12 Planetary transits (pp. 1017-1019), 15.13 PMS oscillators to 15.18 YSO (pp. 1019-1050), 15.19 Spurious signal (pp. 1050-1060, Tables 15.11 and 15.12). The `vari_planetary_transit` datamodel columns were read in pass 1 on p. 2653 to p. 2654, and its row count in Table 18.19, p. 1373. Page links are PDF pages (printed page + 8). All numbers are taken from the PDF.

## Why this matters
Variability processing (CU7, Geneva) turns 66 months of sparse, irregular Gaia photometry, plus radial velocities, RP spectra, per-CCD photometry and, new in DR4, epoch astrometry, into variability flags for about 2 billion sources and into 17 specialised tables. For an exoplanet and astrometry thesis it matters in four ways:
1. the transit search (`vari_planetary_transit`, section 5 below);
2. stellar activity of planet hosts (`vari_rotation_modulation`, `vari_flaring_star`, section 4.12-4.13);
3. the scan-angle spurious signals that mimic periodic photometric variability and astrometric wobble (`spurious_signal`, section 6), whose astrometric periodograms were built inside the exoplanet pipeline;
4. astrometric microlensing, the first use of `epoch_astrometry` inside CU7 to measure $\theta_E$ and lens masses (section 4.7).

Related notes: [[DPACP-244_General_Variability_Detection]], [[DPACP-258_Supervised_Classification_of_Variable_Sources]], [[DPACP-298_Neural_Network_Organisation_of_Variables]], [[DPACP-304_MACCHININOS]], [[DPACP-305_Magnetic_Activity]], [[DPACP-291_Symbiotic_Star_Candidates]], and the umbrella zettel [[Gaia DR4 variability pipeline, general detection, supervised classification and specific object studies]].

## 1. Introduction and data products (15.1)

### 1.1 Overview (15.1.1)
CU7 and its Data Processing Centre (DPCG) count about 80 people in 23 institutes (p. 906). The approach is iterative: each release adds variability types at lower signal to noise.

| Release | Variable content | Page |
|---|---|---|
| DR1 | 3194 Cepheid and RR Lyrae candidates | 906 |
| DR2 | more than 550 thousand stars, 6 types | 906 |
| DR3 | over 14.2 million sources, about 30 types, incl. about 1.3 million GAPS sources and 2.5 million galaxies | 906 |
| DR4 | about 281.1 million `VARIABLE`, plus 110.8 million `POSSIBLE`; 46.5 million with a best class | 906 |

### 1.2 Data products (15.1.2)
- **`gaia_source` (copied to `all_source_flags`):** `phot_variable_flag` is `VARIABLE` if the source appears in any `vari_*` table, `POSSIBLE` if GVD marks it as possible, `NON_VARIABLE` if deemed non-variable, empty if not processed. `phot_variable_score` holds the GVD score. `phot_variable_best_class` merges the supervised best class with SOS membership; it is not directly related to the score and is filled only for a subset of `vari_summary` sources (p. 906). See [[Gaia DR4 variability detection with empirical p-values and the phot_variable_flag]].
- **`vari_summary`:** statistics in $G$, $G_\mathrm{BP}$, $G_\mathrm{RP}$, $G_\mathrm{CCD}$, $G_\mathrm{RVS}$, plus boolean flags `in_vari_agn`, `in_vari_cepheid`, `in_vari_classifier_feature`, `in_vari_classifier_result`, `in_vari_compact_companion`, `in_vari_eclipsing_binary`, `in_vari_flaring_star`, `in_vari_gvd_classifier_feature`, `in_vari_long_period_variable`, `in_vari_microlensing`, `in_vari_planetary_transit`, `in_vari_pms_oscillator`, `in_vari_rotation_modulation`, `in_vari_rrlyrae`, `in_vari_short_timescale`, `in_vari_unsupervised`, `in_vari_yso` (pp. 906-907).
- **`vari_classifier_result`:** `classifier_name`, `classifier_best_class_prob`, `classifier_best_class_name`, `used_in_training`, plus one `prob_*` column per class (p. 907).
- **`vari_unsupervised`:** neural-network embeddings for more than 100 million primary sources (p. 907).
- **SOS tables:** `vari_agn`, `vari_cepheid`, `vari_compact_companion`, `vari_eclipsing_binary`, `vari_long_period_variable`, `vari_microlensing`, `vari_planetary_transit`, `vari_pms_oscillator`, `vari_rrlyrae`, `vari_short_timescale`, `vari_rotation_modulation`, `vari_flaring_star`, `vari_yso` (p. 907).
- **`spurious_signal`:** photometric and astrometric statistics for nearly all sources (p. 907).
- **`vari_epoch_flags`:** per-epoch processing flags for $G$ (CCD and recomputed FoV), $G_\mathrm{BP}$, $G_\mathrm{RP}$, $G_\mathrm{RVS}$ and RVs; the time series themselves come through datalink (p. 907).
- **`vari_rad_vel_statistics`:** statistics of processed RVs (p. 907).
- **`galaxy_candidates`** (about 3 million, `vari_best_class_name = 'GALAXY'`) and **`qso_candidates`** (2.2 million, `vari_best_class_name = 'AGN'`, with `vari_best_class_prob`; `vari_agn_membership_score` lives only there) (p. 907-908).
- All published sources are candidates. The DR3 SOS table of upper-main-sequence oscillators was not published in DR4 (p. 908).

![gdr4 doc10 vari pipeline](../../../assets/images/gdr4_doc10_vari_pipeline.png)
*Fig. 15.1 of the DR4 documentation, p. 909. Overview of the DR4 variability pipeline. Follow the arrows from GVD to classification and on to the SOS boxes; yellow boxes are archive tables. Note the three SOS input channels: classifier, Special Variability Detection (SVD) and extractors.*

## 2. Global processing (15.2)

### 2.1 Input data (15.2.2)
- **Astrometry:** positions, proper motions and parallaxes feed the literature cross-match (Gavras et al. 2023, updated) and the classifiers. Epoch astrometry, identical to the datalink product `epoch_astrometry` plus filters, is used for the first time, in microlensing and in `spurious_signal` (p. 908). See [[Epoch astrometry in Gaia DR4, per-transit local plane coordinates that let you refit the astrometry yourself]].
- **Photometry:** 66 months, 25 July 2014 (10:30 UTC) to 20 January 2020 (22:00 UTC). FoV $G$ transits are recomputed from per-CCD data with the PhotometricCCDToFovMean operator; these recomputed values are not in the archive but can be rebuilt (p. 908).
- **RVS:** spectra not used; epoch RVs and $G_\mathrm{RVS}$ used by several SOS modules (p. 909).
- **Astrophysical parameters:** not used in processing, only in some validation (p. 909).
- **Selection:** at least 5 finite FoV transits in $G$, which gives 2.0 billion sources (p. 910).

### 2.2 Time and magnitudes (15.2.3.2)
Times are Barycentric JD in TCB minus 2 455 197.5 d: OBMT is converted to JD(TCB), then corrected for light-travel time to the barycentre (p. 910). Magnitudes use the Vega zero points of sections 5.4.2.2 and 6.3.5. See [[Two problems of a Julian Date in UTC, leap seconds and the TDB scale, and why transit times are given in BJD_TDB]] (Gaia uses TCB, not TDB, so convert before comparing with TESS ephemerides) and [[Vega zero points, from a magnitude to a physical flux and a photon rate]].

### 2.3 The operator chain
Operators are chained in a hierarchy of derived time series with provenance kept (Fig. 15.2). In order (pp. 910-913):

| # | Operator | What it does |
|---|---|---|
| 1 | RemoveOneCCDFromRowAcOperator | removes AF2 points on CCD row 5 when AC > 1200 (calibration problem) |
| 2 | RemoveNaNNegativeAndZeroValuesOperator | drops NaN, negative, zero fluxes ($G$ per-CCD, BP, RP) |
| 3 | RemoveDuplicateObservationsOperator | removes transit pairs closer than 105 min ("far double detections" of bright stars) |
| 4 | FlagBitmaskFilterDr4Operator | drops BP/RP transits with a hot column or numerical saturation |
| 5 | RemoveTransitCcdOutliersMadOperator | per-CCD outliers in $G$ |
| 6 | PhotometricCcdToFovMeanOperator | recomputes the FoV $G$ flux (not published) |
| 7 | GaiaFluxToMagOperator | flux to Vega magnitude |
| 8 | MultibandOutlierRemovalOperator | multi-band outlier logic (below) |
| 9 | TimeIntervalFilter | removes bad OBMT ranges, found on 1 million uniform sources, separately per band |
| 10 | ExtremeValueCleaning | removes $G > 24.5$, $G_\mathrm{BP} > 24$, $G_\mathrm{RP} > 23.5$ |
| 11 | ExtremeErrorCleaningMagnitudeDependent | error quantile cuts: $G$ 0.03 % and 99.9 %, BP 0.01 % and 99.95 %, RP 0.01 % and 99.9 % |
| 12 | ErrorRenormalizationOperator | renormalised uncertainties (Evans et al. 2026), not published |
| 13 | RemoveOutliersFaintAndBrightOperator (ROFABO) | IQR-based removal of large-error and extreme points, unless coherent in time or magnitude; main input for most modules |
| 14 | GaiaMagToFluxOperator | back to flux for flux-based algorithms |

The **multiband outlier operator** (introduced in DR3) uses the quasi-simultaneity of $G$, BP, RP (same `transit_id`) (p. 911-912):
1. In each band a transit is a candidate outlier if $\mathrm{iqrMedianMag} = \lvert m - \mathrm{median}(m)\rvert/\mathrm{IQR}(m) > 3$.
2. Each flagged band counts $+1$ (brighter) or $-1$ (fainter); the sum runs from $-3$ to $+3$. If $\lvert\Sigma\rvert \ge 2$ and the $G$ outlier has the same sign as another band, the candidates are kept as real signal. Outliers in BP and RP but not in $G$ are real outliers. A lone candidate with no other bands measured is kept.
3. If only one band is a candidate and the others exist, the threshold drops to 1 and the logic repeats; a candidate of opposite sign to $G$ is the one flagged.
4. Remaining BP/RP candidates are outliers if their iqrMedianMag divided by that in $G$ exceeds 5 (repeated with threshold 1).
5. Error outliers: $\lvert\sigma - \mathrm{median}(\sigma)\rvert/\mathrm{IQR}(\sigma)$ above 20 in $G$, 10 in BP and RP.

It keeps real flares and eclipses, but cannot catch "impostor" transits from a neighbour, since those deviate in all bands together (p. 912). This matters for transit candidates in crowded fields.

![gdr4 doc10 operator chain](../../../assets/images/gdr4_doc10_operator_chain.png)
*Fig. 15.2 of the DR4 documentation, p. 911. The operator chain. Read it top to bottom: each box is a derived time series; branches show which cleaned version each module uses (for example ROFABO for transits, the ErrorRenormalization stage for rotation and flares).*

Other data types: $G_\mathrm{RVS}$ and RV series use a MAD-based outlier remover plus the duplicate remover; RP epoch spectra (for LPVs) are cut by 7 array indices at each end (BpRpSpectraCut); astrometric series get the filters of sections 15.11.2 and 15.19.2 (p. 913).

### 2.4 Statistical parameters (15.2.3.3)
Computed for every cleaned series with at least one FoV transit (p. 914): time span and mean time; mean, median, standard deviation, skewness, kurtosis (magnitude and flux); minimum, maximum, trimmed range, Abbe value, one-band Stetson index, IQR, MAD, an S/N measure, and the maximum of $\lvert m_i - \mathrm{med}\rvert/\sigma_i$. Pearson and Spearman correlations for the three band pairs, on paired transits only. The two-band Stetson index (BP vs RP, $G$ vs RP, $G$ vs BP) measures correlated residuals. Published in `vari_summary` and `vari_rad_vel_statistics`.

**Known bug:** the two-band Stetson code was wrong when one band extends to later times. In a 1 % sample, the fraction of sources whose corrected value differs by more than 0.1 (0.2) is 2.9 (2.0) % for `stetson_mag_bp_rp`, 6.8 (4.7) % for `stetson_mag_g_rp`, 8.4 (5.7) % for `stetson_mag_g_bp` (p. 914).

### 2.5 Period search and models (15.2.3.4)
Applied to cleaned $G$ series with at least 10 FoV transits, without requiring the source to be variable (unlike DR3) (p. 914).

**Fourier model** (eq. 15.1, p. 915), used inside SOS modules but not exported generically:
$$y(t) = \sum_{n=1}^{N_f}\sum_{k=1}^{N_h(n)} A_{n,k}\cos(2\pi k f_n t + \psi_{n,k}) + \sum_{i=0}^{N_p} c_i t^i ,$$
with $N_f$ frequencies, up to $N_h(n)$ harmonics each (only significant ones kept), a polynomial of degree $N_p$, and $t$ counted from the middle of the series.

**Generalised least-squares periodogram.** At each trial frequency the series is fitted with $\theta_1 + \theta_2\cos(2\pi f_i t) + \theta_3\sin(2\pi f_i t)$ (floating mean), and the normalised, negated squared residuals form the power (p. 915). See [[Periodogram false alarm probability and bootstrap probability for Gaia DR4 spectroscopic binaries]].

> [!math]- FAP bound and SDE (p. 915)
> For the best peak at $f_\max$ with normalised power $P_\max$, $N$ observations and $D_t$ the variance of the epochs, the Baluev (2008) bound used is
> $$\mathrm{FAP} \le (1-P_\max)^{\frac{N-3}{2}} + \frac{\Gamma\!\left(\frac{N-1}{2}\right)}{\Gamma\!\left(\frac{N-2}{2}\right)}\, f_\max \sqrt{4\pi D_t}\,(1-P_\max)^{\frac{N-4}{2}}\sqrt{P_\max}.$$
> (The PDF prints the gamma ratio as $e^{\ln\Gamma - \ln\Gamma}$; the placement of the square roots is garbled in the text extraction, check p. 915.) The first term is the single-frequency probability; the second counts the effective number of independent frequencies up to $f_\max$, which grows with $f_\max$ and with the time span through $\sqrt{D_t}$ (my reading). FAP is truncated to $[10^{-300}, 1]$ and stored as $\log_{10}$, so `phot_g_freq_fap < -2` means FAP < 1 %.
>
> Signal detection efficiency: $\mathrm{SDE} = \left(P(f) - \overline{P(f)}\right)/\sigma_P$, the height of the peak above the mean periodogram in units of its scatter.

**Binning:** peaks are also picked in $B$ logarithmic bins, $\delta_B = (\log f_\max - \log f_0)/B$, bin $k$ spanning $[10^{\log f_0 + k\delta_B}, 10^{\log f_0 + (k+1)\delta_B}]$, narrower at low frequency to reduce alias risk (p. 916).

**Configuration** (p. 916):

| Model | Setting |
|---|---|
| Photometric frequency search (GPU) | $\ge 10$ $G$ transits, no detrending, least squares with floating mean, $f_\min = 4.124\times10^{-4}$ d$^{-1}$ (about 2424 d), $f_\max = 25$ d$^{-1}$ (57.6 min), step $2.5\times10^{-5}$ d$^{-1}$, quadratic refinement on 3 samples |
| Photometric scan-angle model | harmonics $k = 0, 2, 4$ ("K024") |
| Astrometric periodograms | circular model; second one adds scan-angle terms "K35" |
| Astrometric scan-angle model | scan-angle only, $k = 3, 5$ ("K35") |

Published in `spurious_signal`: `phot_g_freq`, `phot_g_freq_ampl`, `phot_g_freq_sde`, `phot_g_freq_fap`; the K024 and K35 fields of section 6 (pp. 916-917).

### 2.6 GVD, classification and SOS hand-offs (15.2.3.5 to 15.2.3.7)
- GVD uses FoV and per-CCD photometry, with separate treatment of photometric Primary and Secondary sources. `vari_gvd_classifier_feature` publishes only sources with GVD probability > 0.045, plus about 11M SVD sources later classified; sources above 0.5 go to classification (p. 917). (Section 15.3 itself quotes about 13 million SVD additions, p. 919; the two numbers are not reconciled in the text, check.)
- Classification takes GVD probability $\ge 0.5$ and runs one-versus-rest (`Ovr`, primary results), a preliminary `Multiclass`, and their `-Cv` cross-validation versions (p. 917).
- Highly scored sources feed the AGN, Cepheid, compact companion, EB (unpublished preliminary classifier), LPV, planetary transit, PMS oscillator, RR Lyrae and YSO modules (p. 918).
- Each SOS module takes a list from the classifier, an SVD module, or an extractor (p. 918).
- Verification: several hundred automated rules per module (range, cardinality, nullity) (p. 918).

## 3. Detection, classification and unsupervised learning (15.3 to 15.5)

### 3.1 General Variability Detection (15.3)
Processes nearly 2 billion sources; about 392 million have `gvd_probability` > 0.045: `VARIABLE` ($\ge 0.5$) and `POSSIBLE` ($0.045 < p< 0.5$). About 13 million more, below 0.5, were set `VARIABLE` by SVD and confirmed by the short-timescale, rotation or flare modules (p. 919). DR3 used a fixed 25 % detection rate; DR4 uses training sets, and the archive lets users go down to lower `gvd_probability` to trade completeness for purity.

**Empirical p-values.** Because photometric uncertainties are underestimated, p-values of metrics such as reduced $\chi^2$ and IQR are computed against empirical distributions built in magnitude or colour bins from a large random sample with roughly flat magnitude distribution. This yields nearly flat p-value distributions across the catalogue (p. 920).

![gdr4 doc10 chi2 pvalue](../../../assets/images/gdr4_doc10_chi2_pvalue.png)
*Fig. 15.3 of the DR4 documentation, p. 920. Reduced $\chi^2$ p-value distribution in $G$ for all GVD sources. A flat distribution is what constant stars should give; the spike near 0 is the variable population.*

**Two classifiers.** Photometric Primary (bit 1 of `phot_proc_flag`, well-behaved) and Secondary sources get separate p-value calibrations, attribute sets and training sets (p. 920):

| | Primary | Secondary |
|---|---|---|
| Training set | 244 thousand: 120 thousand variables + about 124 thousand constants (p-values spread 0 to 1) | about 252 000: 120 000 variables + about 132 000 constants |
| CST predicted CST / VARIABLE | 123 276 / 725 | 129 777 / 2 770 |
| VARIABLE predicted CST / VARIABLE | 733 / 119 267 | 4 941 / 115 059 |
| Training contamination | 0.60 % | 3.05 % |

(Table 15.1, p. 921.) Both are XGBoost; a source is variable when posterior probability > 50 %. The CST set may contain some real variables (about 500 CST Primaries have p-value between 0 and 0.01, Fig. 15.4), and the VARIABLE set deliberately contains low-amplitude variables, such as planetary transits, for sensitivity (p. 921).

**Attributes** (Table 15.2, p. 922): shared by both include `reduced_chi_squared_mag_g_fov_pval`, `stetson_mag_g_fov_pval`, `stetson_mag_bp_rp_pval`, `kurtosis_mag_g_fov_right_pval`, `abbe_mag_g_fov_right_pval`, `abbe_mag_g_fov_left_pval`, `iqr_mag_g_fov_pval`, `log_qso_var`, `non_qso_prob`, `spearman_bp_rp_pval`, `median_mag_bp_minus_rp`, `median_mag_g_fov`, `median_mag_rp`, `log_std_dev_mag_g_ccd`, `abbe_folded_mag_g_fov`. The others (outlier, skewness, `spearman_g_ipd`, `pearson_bp_rp`, `log_range_mag_g_fov`, `std_dev_mag_bp_over_rp`, `log_std_dev_mag_g_fov`) are used by only one of the two; which one is marked by a tick in the PDF table that the text extraction does not preserve, check p. 922.

**Steps** (pp. 922-923): cross-match, VARIABLE and CST training sets per source type, attribute reduction, training, application to all sources with $\ge 5$ valid FoV transits, validation. Validation compares with the cross-match, focusing on sources not in training (p. 924). Details: [[DPACP-244_General_Variability_Detection]].

![gdr4 doc10 gvd skymap](../../../assets/images/gdr4_doc10_gvd_skymap.png)
*Fig. 15.5 of the DR4 documentation, p. 923. GVD detection rate per HEALPix level 6 cell. High-rate patches sit in very dense fields near the Galactic centre; visual checks of their reduced $\chi^2$ supported them.*

### 3.2 General classification (15.4)
All about 278 million GVD `VARIABLE` sources get scores for **48 classes and subclasses** from up to four classifiers in `vari_classifier_result`; about 26 million get a unique best class (p. 924). The number of classes nearly doubled and the number of best-classed sources roughly doubled with respect to DR3. The DR4 table format changed: one row per (source, classifier), one column per class. See [[Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class]] and [[DPACP-258_Supervised_Classification_of_Variable_Sources]].

**Inputs** (p. 925): cleaned $G$, BP, RP series and their statistics and periods, astrometry, mean XP spectra, synthetic photometry, and local environment (density and median colour within fixed radii from 1″ to 100″).

**Classifiers** (Table 15.3, p. 925): XGBoost via H2O. Training set of one million sources; each model uses a subset; `used_in_training` marks training rows.

| `classifier_name` | Type | Rows for |
|---|---|---|
| `Ovr` | one-versus-rest (48 binary models in one row) | all sources |
| `OvrCv` | cross-validation of Ovr | training sources only |
| `Multiclass` | preliminary multiclass | only sources sent to SOS, only 6 classes (CEP, ELL, EP, LPV, MICROLENSING, RR) |
| `MulticlassCv` | its cross-validation | same |

Scores of training sources are biased (overfitting); the `-Cv` row gives an unbiased score. For one unbiased score per source: take `Ovr` where `used_in_training` is false and `OvrCv` otherwise (p. 927). The Multiclass results are kept for traceability and are not recommended for general use.

**Classes** (Table 15.4, p. 926), columns `prob_<class>`. Those most relevant here: `prob_ep` (exoplanetary transit), `prob_ecl`, `prob_ea_eb`, `prob_ew`, `prob_ell`, `prob_hb`, `prob_rs` (RS CVn), `prob_solarlike`, `prob_yso`, `prob_microlensing`, `prob_other` (anonymous, possibly spurious). `OTHER` is the highest-scored class for the vast majority of variables but is never a best class (p. 932).

**Features** (pp. 927-929), in ten groups (counts as printed): colour (34: 10 BP and 10 RP coefficients normalised by $10^{(15-\mathrm{median\_mag\_g\_fov})/2.5}$, broadband colours, synthetic SDSS/JKC/IPHAS colours, Wesenheit $G - 2(G_\mathrm{BP}-G_\mathrm{RP})$ using medians); `is_primary`; amplitudes (21); environment (8); astrometry (14: `parallax`, `parallax_error`, `parallax_over_error` not zero-point corrected, total pm and significance, `pmdec`, `ruwe`, `ipd_gof_harmonic_amplitude`, absolute $G$ and $W_G$ with $\pm 2\sigma$ bounds); period search (28: GLS and hybrid periodogram in full range 0.0004-25 d$^{-1}$ and sub-ranges 0.0004-0.1, 0.1-1, 1-25 d$^{-1}$); 3-harmonic Fourier model at the GLS frequency and half of it (22: `model_a1_g_fov`, R21, R31, $\Phi_{21}$, $\Phi_{31}$...); correlations (4, including Spearman of $G$ with scan angle); BP/RP std ratio; $G$ distribution statistics (25, including Butler & Bloom `qso_variability`, `non_qso_variability`, and Richards et al. 2011 features). The hybrid periodogram (Saha & Vivas 2017) is GLS power divided by the Lafler-Kinman statistic, better for non-sinusoidal shapes like eclipses. GLS was recomputed on CPU for this, so periods in `vari_classifier_feature` can differ numerically from `spurious_signal` (p. 927).

**Best class selection** (pp. 929-932). Per-class thresholds and extra cuts (Table 15.5): e.g. AGN max score 0.99 plus astrometric significance, `phot_g_corr_ipd`, density cuts; GALAXY Ovr 0.8; ACV and SDB and SPB Ovr 0.85; MICROLENSING merged 0.999. Scores were used three ways: Ovr only, "merged" (OvrCv replaces Ovr for training sources), or "max" of the two. For classes feeding an SOS, membership in the SOS table makes the source eligible (Table 15.6: e.g. EP needs Ovr(Cv) 0.8 or Multiclass(Cv) 0.9 and `in_vari_planetary_transit`; MICROLENSING 0.9 and 0.9; YSO 0.8). If a source qualifies for several classes, **the smallest class wins regardless of score**, to promote rare types, so the top-scored class is not always the best class. Subclasses are generally not best classes, except BLAZAR (of AGN) and HB (of ELL); subclass probabilities need not sum to the superclass score (p. 932).

Naming note: section 15.4.3 calls the best-class score `classifier_best_class_score`, while 15.1.2 lists `classifier_best_class_prob` (pp. 907, 925). Check the datamodel before querying.

### 3.3 Unsupervised representation learning (15.5)
`vari_unsupervised` gives 101 836 005 variable sources an 18-dimensional latent description learned without labels (p. 933). Fields: `model_name` (`VADE_BRIGHT` or `VADE_FAINT`), `latent_coordinates` and `latent_coordinates_error` (arrays of means and standard deviations), `visualization_coordinate1`, `visualization_coordinate2` and their errors. No class labels. Uses: similarity search, anomaly detection, selection by region.

**Inputs** (p. 934): primary photometry, `gvd_probability` > 0.5, at least 40 valid $G$ FoV transits (90 % of primary variables pass).
1. Recomputed $G$ FoV series as (a) a light curve folded at twice the inverse hybrid frequency, maximum at phase 0, min-max normalised, and (b) a $\Delta m$-$\Delta t$ map (0-3 mag in 20 bins plus overflow; lag edges 2500, 1000, 500, 200, 100, 50, 20, 2, 0.33, 0.13, 0.04 d).
2. XP mean spectra, 60 pseudo-wavelengths per band clipped to samples 5-54, divided by the 99.5th percentile of joint BP+RP flux (keeps colour, removes flux level).
3. RVS mean spectra for median $G \le 15$, 876 pixels (about 847-869 nm), standardised, NaN and $> 4\sigma$ positive outliers masked.
Plus three log scalars: $G$ standard deviation, hybrid frequency, its amplitude.

**Model** (pp. 934-935): stage 1, four autoencoders (one per representation); stage 2, a Variational Deep Embedding network (VaDE, Gaussian-mixture prior) fuses them into 18 dimensions, returning a Gaussian per source. A separate network maps the means to 2D by minimising the UMAP cost (15 neighbours). The 2D map keeps neighbourhoods, not distances: use the 18 coordinates for any distance analysis.

| Model | Range | Inputs | Sources |
|---|---|---|---|
| `VADE_BRIGHT` | median $G \le 15$ | time series, XP, RVS | 6 472 477 |
| `VADE_FAINT` | median $G > 15$ | time series, XP | 95 363 528 |

The two frames are unrelated: never mix `model_name` in distances, clustering or neighbour searches (p. 935).

**Validation** (p. 936): classifiers trained on the latent space agree with supervised classification at better than 90 % for all dominant classes; RRab and RRc separate, with RRd between them; selections fall in the right CMD locus although parallaxes and extinctions were never inputs; most Hey & Aerts (2024) non-radial pulsators recovered. **No spurious-signal filtering** was applied: use `spurious_signal` (Table 15.11 criteria were calibrated on exactly this sample). See [[Unsupervised multimodal embeddings of Gaia DR4 variables, two-stage VaDE and the vari_unsupervised table]] and [[DPACP-298_Neural_Network_Organisation_of_Variables]].

## 4. Specific Object Studies (15.6 to 15.18)

| Section | Table | Count | Core method | Page |
|---|---|---|---|---|
| 15.6 | `vari_agn` | about 1 966 000 (about 1 649 000 in Gaia-CRF4, about 317 000 new) | SF index, Butler & Bloom metrics, CRF4 comparison | 937 |
| 15.7 | `vari_cepheid` | 19 339 (19 309 Cepheids + 30 non-Cepheids) | PL/PW relations, Fourier diagnostics | 939 |
| 15.8 | `vari_compact_companion` | 6224 | ellipsoidal amplitude, modified minimum mass ratio | 943 |
| 15.9 | `vari_eclipsing_binary` | about 2.4 million | two Gaussians + cosine geometric model | 946 |
| 15.10 | `vari_long_period_variable` | about 4.4 million | multi-band, multi-period Fourier; C/O from RP spectra | 952 |
| 15.11 | `vari_microlensing` | 1360 | Paczynski Levels 0-2 + astrometric Level 3 | 960 |
| 15.12 | `vari_planetary_transit` | 1007 (Table 18.19) | SparseBLS on $G$, BP, RP | 1017 |
| 15.13 | `vari_pms_oscillator` | 323 | 3-frequency fits, H$\alpha$ from XP, IR excess | 1019 |
| 15.14 | `vari_rrlyrae` | 246 380 | PA and Fourier diagrams, MACCHINOS | 1024 |
| 15.15 | `vari_short_timescale` | 8 386 659 (text also gives 4 437 454 for the table, see 4.10) | variogram on per-CCD $G$ | 1027 |
| 15.16 | `vari_rotation_modulation` | 18 237 848 | segmented GLS, activity cycles, colour-magnitude slopes | 1029 |
| 15.17 | `vari_flaring_star` | 107 847 flares in 89 355 stars | brighter-and-bluer test against quiescent model | 1037 |
| 15.18 | `vari_yso` | 218 341 | Q/M indices, $G$ vs $G-G_\mathrm{RP}$ slope | 1050 |

### 4.1 Active galactic nuclei (15.6)
Second Gaia variable AGN catalogue, selected by agreement with the QSO-like Gaia-CRF4 sources (p. 936). Input: classifier AGN candidates with more than 20 distinct observing days in $G$. Consecutive filters on: structure-function index (slope of $\log \mathrm{SF}$ vs $\log\tau$); `non_qso_variability` vs `qso_variability`; `ruwe` vs `abbe_mag_g_fov`; parallax and pm consistent with zero (normal distributions); maximum density within 100″; an upper limit on scan-angle correlation (p. 937). Fractional variability uses median flux and `mad_mag_g_fov` squared instead of mean and variance, because some outliers survive ROFABO (p. 938). The Galactic plane and Magellanic Cloud cores are almost empty because of the density filter. About 140 000 of the 317 000 new candidates have an AllWISE counterpart within 3″ (S/N $\ge 3$ in W1-W3) and fall in the AGN region of W1-W2 vs W2-W3. `vari_agn` has 20 additional variability parameters (p. 939). See [[AGN variability in Gaia DR4, structure functions, damped random walk metrics and GLEAN2]] and [[Structure function and correlation function]].

### 4.2 Cepheids (15.7)
19 339 objects. Attributes: period, peak-to-peak amplitudes, mean magnitudes and epoch of maximum in $G$, BP, RP, $G_\mathrm{RVS}$; $G$ Fourier parameters; for a subsample, mean RV, epoch of minimum, RV amplitude; metallicity for F and 1O classical Cepheids when enough harmonics; $A_G$ for Galactic classical Cepheids; a combined pulsation plus orbit fit for binarity (published only inside a restricted orbital parameter domain) (p. 939).
Input cuts (p. 941): classifier candidates; at least 12 $G$ FoV transits after cleaning; at least 5 transits to publish RV series and 12 to model the RV curve; $G$ amplitude > 0.1 mag; second period searched only with more than 40 transits and model scatter > 0.025 mag.
Calibration: PL in $G$ and PW with $W = G - 1.90(G_\mathrm{BP}-G_\mathrm{RP})$, used per sky region (LMC, SMC, M31, M33, NGC 6822, MW). In the MW only PW (no reliable reddening). LMC/SMC relations from Ripepi et al. (2026) on DR3; MW PW recalibrated with DR4 photometry and parallaxes (p. 941). The binary fit needs more than 30 RV points, F-mode only (p. 942). Literature comparison: about 7500 (MW), 10270 (MCs), 2300 (M31), 700 (M33) known Cepheids. See [[DR4 Cepheid and RR Lyrae period-Wesenheit relations and consolidated intensity-averaged photometry]].

### 4.3 Compact companions (15.8)
Goal: dormant BH, NS or WD companions to optical stars showing large ellipsoidal modulation (p. 943). Input: several million classifier ellipsoidals. The characterisation period is doubled, $P = 2/f_\mathrm{char}$, assuming the detected peak is the second harmonic, with $P_\mathrm{err} = P\,(f_\mathrm{char,err}/f_\mathrm{char})$. First cuts: $P > 0.25$ d, more than 25 $G$ transits, $P/P_\mathrm{err} > 10$, $P$ < $G$ time range.

Model (eqs. 15.2-15.3, p. 944):
$$G = A_0 + \sum_{i=1}^{3}\left[a_{i,c}\cos\frac{2\pi i}{P}(t-T_0) + a_{i,s}\sin\frac{2\pi i}{P}(t-T_0)\right], \qquad A_i = \sqrt{a_{i,c}^2 + a_{i,s}^2},$$
seven free parameters, $T_0$ fixed by $a_{2,s}=0$; $A_0$ is `model_mean_g`. Amplitude cuts: $0.33 < A_2/\mathrm{range} < 0.6$, $A_2/\sigma_{A_2} > 7$, $A_1/\sigma > 3$ or $A_3/\sigma > 3$, $A_1/A_2 < 1$ and $A_3/A_2 < 0.3$.

> [!math]- Ellipsoidal amplitude and the modified minimum mass ratio (eqs. 15.4-15.6, p. 944)
> Gomel et al. (2021a), eq. 1:
> $$A_2 \approx \frac{\alpha_2 f^3 E^3(q)\, q \sin^2 i\; C(q,f)}{L/L_0}$$
> (the extraction places $L/L_0$ ambiguously; check p. 944). Symbols: $f$ fill-out factor, $i$ inclination, $q = M_2/M_1$, $E(q)$ Eggleton (1983) volume-averaged Roche-lobe radius in units of the semi-major axis, $\alpha_2$ the ellipsoidal coefficient from limb and gravity darkening (expected 1-2), $C(q,f)$ a correction rising from 1 at $f=0$ to about 1.5 at $f \gtrsim 0.9$.
> Why it works (my step): the tidal bulge height scales as $(R/a)^3 q$; with $R = f\,E(q)\,a$ the star fills a fraction $f$ of its Roche lobe, so $(R/a)^3 = f^3E^3(q)$ and the amplitude grows with $q$. For a fixed observed $A_2$, choosing the most favourable geometry ($f = 0.95$, $i = 90^\circ$) gives the smallest $q$ that can produce it, a minimum mass ratio.
> Adopted: $f = 0.95$, $i = 90^\circ$, $\alpha_2 = 1.3$ (Claret 2019) with adopted uncertainty 0.1; solved within $10^{-9} < \hat q_\min < 100$. Because the distribution is skewed, two lower bounds are published:
> `mod_min_mass_ratio_one_sigma` $\equiv \hat q_\min - \sigma_-(\hat q_\min)$ (15.9th percentile) and `mod_min_mass_ratio_three_sigma` $\equiv \hat q_\min - 3\sigma_-$ (0.135th percentile). If no solution exists, the minimum $\alpha_2$ giving $\hat q_\min = 100$ is computed.

Final cuts (p. 945): $P < 50$ d, $\hat q_\min > 0.5$, `parallax_over_error` > 5, $W_{RP} < 4.5\log P + 7.2$ with $W_{RP} = G_\mathrm{RP} - 1.3(G_\mathrm{BP}-G_\mathrm{RP}) + 5\log(\varpi/1000) + 5$. The parallax cut removes most artificial periods. New in DR4: off-main-sequence stars up to the red clump are kept (DR3 was MS only), obvious red giants rejected; three groups appear: early MS above the Kraft break ($M_G < 4$), late MS below it, and slightly evolved stars (p. 946). See [[Ellipsoidal tidal distortion and relativistic beaming in short-period compact binaries]].

### 4.4 Eclipsing binaries (15.9)
About 2.4 million candidates; physical parameters for a subset are in NSS (section 11.7, [[Eclipsing binary model in Gaia DR4 NSS, Roche geometry, fill factors and g_rank]]). Each has an orbital frequency, a geometric $G$ model (up to two Gaussians for eclipses plus a cosine for ellipsoidal variation, six model types) and a `global_ranking` in [0, 1] (p. 947). Input: ECL and ELL from a preliminary classifier (its scores are published only in this table), $P > 0.2$ d (as DR3) and global ranking > 0.42 (0.4 in DR3).

Model choice (pp. 947-948): two best frequencies from each of GLS, String Length, PDM; up to six candidates plus multiples (half, double); seven model types plus a constant for each; drop unrealistic models; select by BIC, with models within $\lvert\Delta\mathrm{BIC}\rvert < 30$ resolved by a predefined type ranking. 96.4 % of candidates have two Gaussians, 2.6 % one Gaussian, 1.0 % only a sine. Uncertainties by jackknife.

New in DR4 (p. 948): BP and RP fits reuse the $G$ shape and refit only depths and reference level; `bp_usable`/`rp_usable` are true when the band's global ranking > 0.45 and its difference from $G$ > -0.156 (`delta_global_ranking_bp_min_g`, `delta_global_ranking_rp_min_g`); `frequency_rv_consistency_flag` compares with the RV period; `sample_classification` (groups like `2G-A`, `2GE-B`, `1G`, `0GE`) from Mowlavi et al. (2023b). About 1.4 million (text also says nearly 1.5 million) cross-match known EBs; at least 60 % of periods agree with the literature (p. 952).

![gdr4 doc10 eb hrd](../../../assets/images/gdr4_doc10_eb_hrd.png)
*Fig. 15.14 of the DR4 documentation, p. 951. Observational HRD of the about 400k EB candidates (red) with relative parallax uncertainty better than 10 %, the 255k literature EBs among them (green), and a 4.5 million random background (grey). (Pass 1 caption said 5 %; the PDF caption says 10 %.) The EBs follow the main sequence and its binary-broadened upper envelope.*

### 4.5 Long period variables (15.10)
Third all-sky LPV catalogue (Mowlavi et al. 2026). Comparison with DR3 (p. 952):

| | DR3 | DR4 |
|---|---|---|
| Candidates | about 1.7 million | about 4.4 million |
| Duration | 34 months | 66 months |
| Mean $G$ transits | 41 | 78 |
| Amplitude limit | QR5($G$) > 0.1 mag | down to 6.5 mmag (64 % below 0.1 mag) |
| Periods | 1 period, $G$ only, 392 240 sources | up to 3 periods, multi-band: 664 881 (1), 360 068 (2), 183 389 (3) |
| RV periods | 9614 (FPR) | 104 842 (76 % single) |
| Chemistry | boolean `is_cstar` | string `chemical_type` (`C`, `O`, empty) |

`score_lpv` measures period reliability across $G$, BP, RP and RV, not the probability of being an LPV. 45 parameters are published; `model_phot_multiband_info` is empty because of a late bug (p. 953).
Input cuts: LPV or Mira from the classifiers, mean(BP) - mean(RP) > 1, $G$ S/N > 2 if mean $G \ge 13$, at least 20 good RP points, $N_{G_\mathrm{RP}} > 13$ after outlier removal.
**Period search** (p. 954): least squares on $3.4\times10^{-4}$ to 0.03 d$^{-1}$ (33.3 to 2941 d), step $1.7\times10^{-5}$ d$^{-1}$, peaks kept while Baluev FAP < 0.01, up to three. Two frequencies match if their accumulated phase difference over the series stays below 0.5 cycles; a frequency is kept if found in at least two bands. Primary period must exceed 35 d (aliasing); published primaries run 35.0 to 1874.0 d, secondaries and tertiaries 32.9 to 5630.9 d, first RV periods 35.0 to 1862.4 d.
**Models** (pp. 954-955): each period contributes $f$ and $2f$ in all three bands; RV models use $f$, and $2f$, $3f$ by F-test with Bonferroni at 0.05. Publication requires, among others, small relative errors, primary period > 35 d, passing the scan-angle spurious test, and Ovr LPV probability > 0.95 or RV confirmation of a photometric period (or twice it). RV models need $G_\mathrm{RVS} < 14$, more than $3 + 7N_\mathrm{freq}$ RVs, and further quality cuts.
**Carbon stars** (pp. 955-956): RP epoch spectra filtered by Abbe value (pseudo-wavelength 19-46); peaks at least 2.5 apart; C-rich if $36.5 < \mathrm{PWL}_\max < 40.5$ and $28.75 < \mathrm{PWL}_\min < 31.25$; O-rich outside that box if $\mathrm{PWL}_\max \ge 32$, $\mathrm{PWL}_\min \le 38$, $\mathrm{PWL}_\min \le \mathrm{PWL}_\max - 0.5$; at least 40 % of valid spectra must show two maxima. Result: 28 436 C-rich and 2 005 545 O-rich, 45.8 % typed, 54.2 % left empty. About 90 % of ground-based carbon stars are typed C; S-type and hot C stars still cannot be identified. OGLE-III comparison (73 115 matches): agreement within 10 % for 39.5 % (primary period) or 45.9 % (closest period) (p. 958). See [[Long-period variables in Gaia DR4, multi-period Fourier models, RV-photometry ratios and carbon star identification]].

![gdr4 doc10 lpv period dist](../../../assets/images/gdr4_doc10_lpv_period_dist.png)
*Fig. 15.18 of the DR4 documentation, p. 957. Primary periods, DR4 (red, 1 208 338) vs DR3 (blue, 392 240). The DR4 excess is largest below 50 d (no 0.1 mag amplitude cut any more) and between 800 and 1200 d (longer baseline; DR3 had nothing beyond 1015 d). The sharp floor is the 35 d limit.*

### 4.6 Microlensing (15.11): photometric levels
1360 candidates. DR4 combines photometry (detection, fits) with epoch astrometry (interpretation, choice of the final solution) (p. 960). See [[Lensing magnification and the point-lens amplification]], [[Lens equation and Einstein radius]] and [[Microlensing parallax, the Einstein crossing time and how the lens mass is obtained]].

Blended magnitude per band (eqs. 15.7-15.10): $m = m_0 - 2.5\log[f_S(A(t)-1)+1]$, with $f_S = F_S/(F_S+F_B)$. Lensing is achromatic, but blend light has a different SED, so each band gets its own $m_0$ and $f_S$. Einstein radius (15.11): $\theta_E = \sqrt{\frac{4GM_L}{c^2}\left(\frac{1}{D_L}-\frac{1}{D_S}\right)}$.

> [!math]- Paczynski magnification from the lens equation (my steps, standard)
> Point lens, angles in units of $\theta_E$: $u = \theta - 1/\theta$, so $\theta^2 - u\theta - 1 = 0$ and $\theta_\pm = \tfrac12\left(u \pm \sqrt{u^2+4}\right)$.
> Magnification of each image is the area ratio $A_\pm = \left\lvert\frac{\theta}{u}\frac{d\theta}{du}\right\rvert$. With $d\theta_\pm/du = \tfrac12(1 \pm u/\sqrt{u^2+4})$:
> $$A_\pm = \frac12 \pm \frac{u^2+2}{2u\sqrt{u^2+4}}, \qquad A = A_+ + A_- = \frac{u^2+2}{u\sqrt{u^2+4}} \quad (15.13).$$
> Rectilinear motion: $u(t) = \sqrt{\tau^2 + u_0^2}$, $\tau = (t-t_\max)/t_E$ (15.12). At $u = 1$, $A = 3/\sqrt5 \approx 1.34$ (my step).
> Light centroid relative to the source: $\Delta\theta = \frac{A_+\theta_+ + A_-\theta_-}{A_+ + A_-} - u$. Using $A_+ - A_- = 1$ and $\theta_+ + \theta_- = u$, $\theta_+ - \theta_- = \sqrt{u^2+4}$, one gets
> $$\Delta u = \frac{u}{u^2+2} \quad (15.21),$$
> maximal ($1/(2\sqrt2) \approx 0.354\,\theta_E$) at $u = \sqrt2$, so the astrometric signal peaks later and lasts longer than the photometric one (my step).

**Levels** (p. 961, pp. 966-967):

| Level | Parameters (archive names) | Fit |
|---|---|---|
| 0 | `paczynski0_u0`, `paczynski0_te`, `paczynski0_tmax`, `paczynski0_g0`, `paczynski0_bp0`, `paczynski0_rp0` | Nelder-Mead, max 15 000 evaluations; $t_E$ starts at 60 d; $\lvert u_0\rvert$ stored |
| 1 | same with `paczynski1_` prefix + `paczynski1_fs_g`, `paczynski1_fs_bp`, `paczynski1_fs_rp` | from Level 0, $f_S$ start at 1, max 5000 evaluations |
| 2 | + `paczynski2_parallax_north`, `paczynski2_parallax_east`; no blending | two branches ($u_0>0$, $u_0< 0$), 40 runs each; $t_{0,\mathrm{par}} = t_\max$; geocentric fit stored heliocentric |
| 3 | `paczynski3_delta_ra_source`, `paczynski3_delta_dec_source`, `paczynski3_varpi_source`, `paczynski3_pmra_source`, `paczynski3_pmdec_source`, `paczynski3_einstein_radius` | linear least squares on AL epoch astrometry |

Level 2 trajectory (eqs. 15.14-15.18): $\tau' = \tau + \delta\tau$, $\beta' = u_0 + \delta\beta$, $\delta\tau = \pi_{E,N}q_N + \pi_{E,E}q_E$, $\delta\beta = \pi_{E,N}q_E - \pi_{E,E}q_N$, with $\mathbf q(t) = \mathbf s_\perp(t) - \mathbf s_\perp(t_{0,\mathrm{par}}) - (t-t_{0,\mathrm{par}})\dot{\mathbf s}_\perp(t_{0,\mathrm{par}})$. Gaia's offset from Earth (about 1 % of an au) is ignored. Binary lenses and finite sources are not modelled (Gaia cadence typically 30 days).

**Error rescaling** (eqs. 15.26-15.27, p. 964): original errors gave reduced $\chi^2 \ll 1$ for real events, so $\sigma^\mathrm{new}_G = \sqrt{\sigma_\mathrm{gdr4}^2 + \sigma_\mathrm{exp}^2}$, with $\sigma_\mathrm{exp} = \sqrt{30}\times10^{0.17\times13.5-5.2}$ for $G< 13.5$ and $\sqrt{30}\times10^{0.17G-5.2}$ otherwise. BP and RP errors are multiplied by 10.

**Extractor** (pp. 964-965) over about $2\times10^9$ series: bright event of more than two points with $\mathrm{median}(m_G) - m_{G,i} > 3\sigma$; then achromaticity (colour change within $3\sigma$, colour scatter $\chi^2$ p-value $\ge 10^{-15}$), a single rise and fall (5$\sigma$ changes), skewness-Abbe ($\log_{10}A < 0.05$ and $\log_{10}A < 0.8\log_{10}(-S) - 0.6$), colour $1.0 < \mathrm{BP-RP} < 4.0$, baseline constancy (p-value $\ge 10^{-15}$). Score starts at 1 and is multiplied by 0.95, 0.7, 0.2, 0.9, 0.7 for each failed test. 225 390 sources scored > 0.41 and went to SOS. The classifier channel added 159 803 sources with MICROLENSING $\ge 0.90$ (p. 966). SOS produced 385 887 successful fits.

**Membership score** (pp. 967-968): multiplicative penalties (amplitude < 0.25 mag: 0.6; 0.25-0.5 mag: 0.9; no reduced $\chi^2 < 10$: 0.5; $t_E$ outside 2-500 d: 0.2; $\lvert u_0\rvert > 1.5$: 0.7; and others). Level 3 runs only with score $\ge 0.8$, Level 2 success and usable astrometry.

### 4.7 Microlensing (15.11): astrometric Level 3, selection and dark lenses
Epoch astrometry input (p. 963): CCD-level `epoch_astrometry` through AstroElementaryFilterOperator: keep `ccd_proc_flags` 0 or 8192 with finite positive errors, $3\sigma$ MAD clipping per transit, at least five CCDs per transit, inverse-variance combination to one AL normal point.

> [!math]- Level 3: a six-parameter linear astrometric fit (eqs. 15.19-15.25, 15.32-15.36, pp. 961-969)
> With the Level 2 parameters fixed, the dimensionless separation along and across the relative motion uses the AL and AC parallax factors $p_\mathrm{AL}, p_\mathrm{AC}$ and scan angle $\psi$:
> $$\tau_a = \frac{t-t_0}{t_E} + \pi_E\left[\cos(\psi-\phi)p_\mathrm{AL} + \sin(\psi-\phi)p_\mathrm{AC}\right],\quad \beta_a = u_0 + \pi_E\left[\sin(\psi-\phi)p_\mathrm{AL} - \cos(\psi-\phi)p_\mathrm{AC}\right],$$
> ($\phi$ the position angle of $\boldsymbol\pi_E$). Rotating to North-East gives $\mathbf u$, then $\Delta\mathbf u = \mathbf u/(u^2+2)$ and its AL projection $\Delta u_\mathrm{AL} = \cos\psi\,\Delta u_N + \sin\psi\,\Delta u_E$.
> The AL observable becomes
> $$w_\mathrm{AL} = \sin\psi\,\Delta\alpha^* + \cos\psi\,\Delta\delta + p_\mathrm{AL}\varpi + t_\mathrm{rel}(\sin\psi\,\mu_{\alpha^*} + \cos\psi\,\mu_\delta) + \theta_E\,\Delta u_\mathrm{AL}.$$
> Since $\Delta u_\mathrm{AL}$ is known at each epoch, the model is linear in $\mathbf p = (\Delta\alpha^\ast, \Delta\delta, \varpi, \mu_{\alpha^\ast}, \mu_\delta, \theta_E)$, with design-matrix row $(\sin\psi_i, \cos\psi_i, p_{\mathrm{AL},i}, t_i\sin\psi_i, t_i\cos\psi_i, \Delta u_{\mathrm{AL},i})$ and solution $\hat{\mathbf p} = (\Lambda^T W\Lambda)^{-1}\Lambda^T W \mathbf w_\mathrm{obs}$.
> Mass and distance: from $\theta_E^2 = \kappa M_L \pi_\mathrm{rel}$ and $\pi_E = \pi_\mathrm{rel}/\theta_E$ (definitions, my step) follow
> $$M_L = \frac{\theta_E}{\kappa\pi_E},\quad \pi_\mathrm{rel} = \pi_E\theta_E,\quad \pi_L = \pi_S + \pi_E\theta_E,\quad \kappa = \frac{4G}{c^2\,\mathrm{au}} \approx 8.144\ \mathrm{mas}\,M_\odot^{-1}.$$
> Posteriors come from Gaussian draws of $\pi_S$, $\theta_E$, $\pi_{E,E}$, $\pi_{E,N}$; non-positive $\theta_E$ draws are excluded; medians and 16-84 % intervals reported.

Caveats of Level 3 (pp. 963, 969): no lens or blend light in the astrometric model, so diluted shifts make $\theta_E$ (and $M_L$) a **lower bound**; formal errors are optimistic (Level 2 parameters treated as exact). Branch choice: positive $\theta_E$ beats non-positive regardless of $\chi^2$; else lower Level 3 reduced $\chi^2$; recorded by FlagNegative; only the adopted branch is archived.

**Selection** (p. 969-970): membership > 0.8, `paczynski0_g0` < 19, `paczynski2_chi2_dof` < 0.5, `paczynski2_te` > 20 d, $1 < G_\mathrm{BP}-G_\mathrm{RP} < 4$ gave 4498 for visual inspection by five people; 757 accepted (set A). Literature events (OGLE-IV, KMTNet, MOA, ASAS-SN, Gaia Alerts, ZTF) in the DR4 window: 849, of which 244 already in A; the other 605 are set B (no magnitude limit). A ∪ B = 1362; two AGN-classified sources were removed, leaving 1360. Names follow GaiaDR4-ULENS-NNNN sorted by baseline brightness; add "L" for the lens (p. 971).

![gdr4 doc10 ulens te hist](../../../assets/images/gdr4_doc10_ulens_te_hist.png)
*Fig. 15.22 of the DR4 documentation, p. 970. Level 0 $t_E$ for set A (757, blue) and set B (605, orange); medians 52.0 and 48.9 d. The histograms are not corrected for detection efficiency, so they are not the true $t_E$ distribution.*

**DR3 comparison** (pp. 971-972): DR3 had 363 events; 246 recovered (240 same `source_id`, 6 by 1″ match; 112 in set A, 134 in set B); 117 lost through changed cuts and reinterpretation. For common events, 86 % of $\lvert u_0\rvert$ and 96 % of $t_E$ agree within a factor 2 at Level 0 (72 % and 89 % at Level 1); typical $t_\max$ difference 1.2 d (Level 0), 1.5 d (Level 1). **Literature:** 878 matched (273 A, 605 B); 484 set A events are apparently new (p. 973); the text later says 482 new after removing the two AGN (p. 974). Nine events overlap `vari_short_timescale` and stay in the table. One overlaps NSS: GaiaDR4-ULENS-0059 (`source_id` 5842035376687579904), RUWE 1.43868 for 5 parameters and 1.3213571 with the NSS acceleration model, so NSS did not absorb the residuals while the microlensing model does.

![gdr4 doc10 ulens example](../../../assets/images/gdr4_doc10_ulens_example.png)
*Fig. 15.26 of the DR4 documentation, p. 975. GaiaDR4-ULENS-0059. Look at the bottom panels: the 5-parameter AL residuals show an excursion near peak brightness that the Level 3 microlensing model removes. A lesson for astrometric planet searches: a transient centroid shift can masquerade as orbital or acceleration signal.*

![gdr4 doc10 ulens 5p vs l3](../../../assets/images/gdr4_doc10_ulens_5p_vs_l3.png)
*Fig. 15.33 of the DR4 documentation, p. 978. 5-parameter vs Level 3 parallax and proper motion in three magnitude bins. Bright outliers are events whose standard astrometry is biased by the lensing shift; a faint group with Level 3 proper motion exactly zero marks failed solutions.*

**Problematic cases** (p. 979): Level 3 gave $\theta_E$ for 1276 events; for 84 others $\theta_E$ and $\chi^2$ are exactly zero (failures, mostly $G > 19$, set B). GaiaDR4-ULENS-0809 is missing from `gaia_source` (astrometry in `all_source_astrometry`; $\theta_E$ about 40 mas but outlier-ridden). ULENS-1280: use Level 0/1, not Level 2/3. ULENS-0683, -0834, -0991: repeated brightenings, may be cataclysmic variables. ULENS-0834 and -0996: early rise possibly affected by a parasitic source.

**Dark lenses** (15.11.5.4-5, p. 983, p. 1013): 8 lenses with $M_L < 0.075\,M_\odot$ (brown dwarfs), 17 with $1.4 \le M_L < 3\,M_\odot$ (neutron-star range), 11 with $M_L \ge 3\,M_\odot$ (black-hole range); 28 massive dark-lens candidates, listed in Table 15.7 with unofficial "underworld" names ending in "-isia" (e.g. ULENS-0826 Izanamisia). Classification is tentative (no blending in Levels 2-3). The mass sample: 1276 $\theta_E$ → 625 with $G_0 < 19$ and $\theta_E/\sigma > 1$ → 336 after visual checks and dropping negative $\theta_E$ → 192 with $t_E > 40$ d and $\pi_E/\sigma > 1$; of these 28 exceed $1.4\,M_\odot$ (18 in the bulge region $\lvert b\rvert\le10^\circ$, $\lvert l\rvert\le30^\circ$; 6 with $D_L/\sigma_{D_L} \ge 3$).

> [!math]- Is the lens too faint to be a star? (eqs. 15.39-15.42, pp. 1013-1014)
> Non-source light from Level 1: $F_\mathrm{lens} = (1-f_{S,G})F_0$, so
> $$G_\mathrm{lens} = G_0 - 2.5\log_{10}(1-f_{S,G}),\qquad \sigma^2_{G_\mathrm{lens}} = \sigma^2_{G_0} + \left(\frac{2.5}{\ln 10}\frac{\sigma_{f_{S,G}}}{1-f_{S,G}}\right)^2 ,$$
> the second from $\partial G/\partial f_S = (2.5/\ln10)/(1-f_S)$ (my step). Expected main-sequence lens: $L/L_\odot = 0.23 M^{2.3}$ ($M< 0.43$), $M^4$ ($0.43\le M< 2$), $1.4M^{3.5}$ ($M\ge2$), and
> $$G_\mathrm{mass} = 4.67 - 2.5\log_{10}(L/L_\odot) + 5\log_{10}(D_L/\mathrm{kpc}) + 10 ,$$
> where the $+10$ comes from writing the distance in kpc (my step: $5\log_{10}(D/10\,\mathrm{pc}) = 5\log_{10}(D/\mathrm{kpc}) + 5\log_{10}100 = 5\log_{10}(D/\mathrm{kpc}) + 10$). If $G_\mathrm{lens} > G_\mathrm{mass}$, the lens is fainter than a main-sequence star of that mass: a dark-lens candidate. Only 6 events have $f_{S,G} \le 0.9$; 22 show no measurable blend. No extinction, metallicity or multiplicity included.

![gdr4 doc10 darklens glens](../../../assets/images/gdr4_doc10_darklens_glens.png)
*Fig. 15.68 of the DR4 documentation, p. 1015. Inferred blend magnitude vs expected main-sequence magnitude for the 28 events above 1.4 $M_\odot$. Points in the grey zone (right of the dashed line) are fainter than a star of that mass would be; the lower strip holds events with no measurable blend light. Big markers: well-constrained $D_L$.*

### 4.8 PMS oscillators (15.13)
323 candidates of PMS $\delta$ Sct, $\gamma$ Dor and hybrids; first three frequencies with amplitudes, phases and S/N (p. 1019). Input: classifier YSO, DSct, GDor or Herbig Ae/Be with probability > 0.5; at least 40 $G$ epochs; $\lvert b\rvert \le 15^\circ$; H$\alpha$ emission in XP. H$\alpha$ flux integrated over pseudo-wavelength 13-17 (616-665 nm), continuum from 10-13 (599-616 nm) and 17-20 (665-688 nm) (p. 1020). The 4 d$^{-1}$ satellite frequency and eight harmonics are filtered; search 0.1-26 d$^{-1}$; bootstrap errors. Classes: $\delta$ Sct $5< f< 80$ d$^{-1}$, $\gamma$ Dor $0.25< f< 5$ d$^{-1}$, hybrid both (p. 1021). Final selection: CU8 $T_\mathrm{eff}$ 5400-8400 K, $\log g$ 1.5-4.5; IR excess from AllWISE/unWISE/2MASS ($K-W2 > 0.02$); reject amplitudes > 0.2 mag (for $f > 2$ d$^{-1}$), frequencies within 0.09 d$^{-1}$ of 12 d$^{-1}$, $G > 17$, YSO probability < 0.6. Groups (Table 15.8, p. 1022): AllWISE 284 (Golden 26, Silver 72, Bronze 186), not-WISE 29 (7, 8, 14), 1 extra, 9 known. See [[YSO variability in Gaia DR4, Q-M morphology, colour-magnitude slopes and PMS oscillators]].

### 4.9 RR Lyrae (15.14)
246 380 confirmed; $G_\mathrm{RVS}$ light curves for 63 900, RV curves for 7634 (p. 1024). Input: classifier candidates; at least 12 $G$ transits; at least 12 transits for RV; $G$ amplitude > 0.05 mag; $0.2 \le P \le 1.0$ d; second period only with more than 40 transits and scatter > 0.039 mag. Tools: PA diagram, $\phi_{21}$ and $\phi_{31}$ vs $P$; [Fe/H] from $P$, $A_2$, $\phi_{31}$ (Muraveva et al. 2025); $A_G$ for RRab from amplitude and period (p. 1025). New in DR4: photometric and RV quality flags, a uniformity index, a rise-time skewness parameter, a Blazhko flag; RRd and anomalous RRd identification; mass and metallicity for RRd. Validation against 414 082 known RR Lyrae (p. 1026) and the MACCHINOS machine-learning cascade for new stars (p. 1027; [[DPACP-304_MACCHININOS]], [[MACCHININOS funnel architecture for rare-class validation in Gaia DR4 RR Lyrae]]).

### 4.10 Short-timescale variables (15.15)
8 386 659 candidates with timescales below 0.5-1 day (p. 1027). Input: per-CCD data, $G < 19$, more than 20 FoV transits. Variogram analysis (IQR-based in DR4) against a detection threshold $\gamma_\mathrm{det}(\bar m)$, magnitude-dependent fainter than $G = 16$ and constant brighter, with detection lag $\tau_\mathrm{det} < 0.5$ d; then least squares on per-CCD data from 20 min to 1 day; `abbe_mag_g_fov` between 0.7 and 2 to exclude LPVs (p. 1028). Unlike DR3, no extra quality cuts: of the 8 386 659, only 5 124 621 pass a (BP+RP)/G flux ratio < 1.8, 3 754 543 have `ruwe` < 1.1, 5 902 223 have `visibility_periods_used` > 15, 4 883 705 have `astrometric_excess_noise` < 0.9. "Care should be taken." The same page says the table includes 4 437 454 candidates with fields amplitude estimate, number of FoV transits (at least 8 CCDs), mean FoV Abbe, `variogram_num_points`, `variogram_char_timescales`, `variogram_values`, frequency; the mismatch with 8 386 659 is not explained (check archive). Of the list, 46 % of the 80 % sent to classification have a class; largest: EBs 17 %, RR Lyrae 3 %, solar-like 1 %, LPV 1 % (p. 1029).

### 4.11 (summary) What the activity modules share
Both rotation and flare modules use the ErrorRenormalizationOperator stage, **not outlier-cleaned**, to keep flares (p. 1030). Details in [[DPACP-305_Magnetic_Activity]] and [[Gaia DR4 magnetic variability catalogue, rotation periods, activity cycles and flares]].

### 4.12 Solar-like rotational modulation (15.16)
18 237 848 sources over a baseline of about 1866 days; rotation periods for 17 028 155, cycles for 3 126 885, both for 2 050 121; 132 929 Kepler-field stars kept for colour-magnitude correlations only (p. 1029). (Section 15.16 writes the table as `vari_rotational_modulation`, while 15.1.2 and 15.17 write `vari_rotation_modulation`; check the archive.)

| Category (Table 15.9, p. 1030) | Sources |
|---|---|
| Colour-magnitude correlation + rotation period | 14 978 304 |
| + activity cycle | 1 076 764 |
| + rotation period and cycle | 2 050 121 |
| correlation only | 132 929 |
| Total | 18 237 848 |

Selection (eqs. 15.46-15.49, pp. 1030-1031): $-1.3851 + 4.4(G_\mathrm{BP}-G_\mathrm{RP}) < M_G < 2.873 + 3.545(G_\mathrm{BP}-G_\mathrm{RP})$ for $0.6 \le G_\mathrm{BP}-G_\mathrm{RP} < 1.7$, and $2.0999 + 2.35(\ldots) < M_G < 0.853 + 4.733(\ldots)$ for $\ge 1.7$, extended to include PMS stars; at least one segment shorter than 140 d with at least 12 valid points, or $G < 17.6$ with more than 30 points.

Model (15.50): $m(t) = a_m + b_m\cos(2\pi t/P) + c_m\sin(2\pi t/P)$ per band, stored per segment in `segments_g_a0_term`, `segments_g_cos_term`, `segments_g_sin_term` and the `bp`/`rp` equivalents (pp. 1031-1032). Semi-amplitude of the fit is $\sqrt{b_m^2 + c_m^2}$ (my step).
Steps (pp. 1032-1033): overlapping segments, maximum length raised from 120 to 140 d; GLS per segment; flare-like residual outliers removed and the search repeated; significant if FAP $\le 0.025$, or FAP $\le 10^{-4}$ when found in a single segment or only in the full series; at least one segment with phase coverage PC $\ge 0.55$ (DR3: 0.4). Final period is the mode of segment periods: `best_rotation_period`, `best_rotation_period_error`, `best_rotation_period_fap`; new `min_fit_amplitude`, `max_fit_amplitude`.
Cycles (pp. 1033-1034): GLS on the full $G$ series between 200 d (avoid scanning-law signals) and $0.75T$ (at least 1.5 cycles); FAP < $10^{-4}$; periods up to about 1400 d. Fields `cycle_period`, `cycle_period_error`, `cycle_period_fap`.
Colour-magnitude: per segment robust regression of $G$ on $G_\mathrm{BP}-G_\mathrm{RP}$: `segments_colour_mag_slope`, `segments_colour_mag_intercept`, `segments_correlation_coefficient`, `segments_correlation_significance` (p. 1034). Positive correlation: redder when fainter (spot-dominated).
Validation (p. 1035): gold (period in at least two segments < 140 d), silver (one segment), bronze (full series only); reproducible from published fields, not a column. Agreement $\lvert P_\mathrm{Gaia} - P_\mathrm{lit}\rvert/P_\mathrm{lit} < 0.2$: about 70 % for gold vs space and ground surveys. Cycles: about 19 % direct agreement, about 48 % including half and double (p. 1036).

![gdr4 doc10 rotation tess](../../../assets/images/gdr4_doc10_rotation_tess.png)
*Fig. 15.75 of the DR4 documentation, p. 1036. Gaia DR4 vs TESS rotation periods for the gold sample. The main ridge is the 1:1 line; the fainter parallel ridges are half and double harmonics, the main source of disagreement.*

### 4.13 Solar-like flares (15.17)
107 847 flares in 89 355 stars (p. 1037). Input: all `vari_rotation_modulation` sources. Candidates are points brighter **and** bluer than the segment's colour-magnitude relation, or with large positive residuals from the rotation model (p. 1039). Quiescent state from the harmonic model at the flare epoch, or the segment mean (`segments_quiet_g_mean`, `segments_quiet_bp_mean`, `segments_quiet_rp_mean`). Confirmation (eqs. 15.57-15.58, p. 1040):
$$G_\mathrm{out} - G_\mathrm{quiet} < -3\sqrt{\sigma^2_{G_\mathrm{quiet}} + \sigma^2_{G_\mathrm{out}}},\qquad (G_\mathrm{BP}-G_\mathrm{RP})_\mathrm{out} - (G_\mathrm{BP}-G_\mathrm{RP})_\mathrm{quiet} < -3\sqrt{\sigma^2_\mathrm{quiet} + \sigma^2_\mathrm{out}} .$$
Arrays `flares_time`, `flares_g_amplitude`, `flares_bp_amplitude`, `flares_rp_amplitude` (p. 1042). Spurious events rejected using the per-transit corrected flux-excess factor. External check (Table 15.10, p. 1043): 831 stars in common with TESS catalogues and 13 with K2; 6 flares seen by both Gaia and TESS, 2 by Gaia and K2.

### 4.14 Young Stellar Objects (15.18)
New DR4 module, 218 341 sources (p. 1050). Input: Ovr best class YSO with probability > 0.8 (some from OvrCv); Multiclass rejected as less reliable (p. 1045).
**Colour-magnitude slope** (pp. 1046-1047): G, RP and $G-G_\mathrm{RP}$ aligned on common transit ids and binned per day (TimeBinningOperator); Mahalanobis rejection at $d^2 > 16.3$ (about $4\sigma$ for a bivariate Gaussian); orthogonal distance regression; $\theta = \arctan m$ in `slope_gvs_g_rp`. Label only with at least 20 bins, $G$ amplitude > 0.1 mag, Spearman($G$, RP) $\ge 0.9$. Classes: SB short brightening $1.1 \le \theta < 1.3$; FA fluctuating accretion $1.3$-$1.38$; I intermediate $1.38$-$1.48$; CI colour-independent $\ge 1.48$.

![gdr4 doc10 yso slope](../../../assets/images/gdr4_doc10_yso_slope.png)
*Fig. 15.80 of the DR4 documentation, p. 1047. Why outlier rejection matters: one residual point missed by ROFABO turns the CMD slope from $\theta = 1.53$ rad to 0.33 rad (source 2192411930793375616).*

**Q/M analysis** (pp. 1047-1049): minimum epochs from bootstrapping constant stars: 38 ($G< 11$), 54 ($11 \le G < 12$), 38 ($G \ge 12$). Timescale from GLS (0.001-2.5 d$^{-1}$, step $5\times10^{-5}$, FAP < 0.001) or else a structure-function fit $\mathrm{SF}(\tau) = C_0 + C_1(1 - e^{-\tau/t_0})$ (blind range 0.4-35 d flagged). Timescale > 250 d means long-trend L (DR3 used half the light-curve duration). Waveform by Savitzky-Golay (window 25 % of epochs, second order).

> [!math]- Q and M indices (eqs. 15.60-15.61, p. 1049)
> $$M = \frac{\langle m_{10\%}\rangle - m_{50\%}}{\sigma_m},\qquad Q = \frac{\sigma_r^2 - \langle\sigma^2\rangle}{\sigma_m^2 - \langle\sigma^2\rangle}.$$
> $\langle m_{10\%}\rangle$ is the mean of the brightest and faintest deciles, $\sigma_r^2$ the residual variance after subtracting the waveform, $\langle\sigma^2\rangle$ the mean squared error. Subtracting $\langle\sigma^2\rangle$ removes noise from both numerator and denominator, so $Q \to 0$ for a perfectly periodic signal and $Q \to 1$ when the waveform explains nothing (my reading). In magnitudes, $M > 0.25$ means dips, $M < -0.25$ bursts.
> Classes: P ($0\le Q< 0.11$, $\lvert M\rvert\le0.25$), EB ($Q< 0.11$, $M>0.25$), QPS ($0.11\le Q\le0.61$, $\lvert M\rvert\le0.25$), QPD ($0.11\le Q\le0.61$, $M>0.25$), APD ($Q>0.61$, $M>0.25$), B ($Q>0.11$, $M<-0.25$), S ($Q>0.61$, $\lvert M\rvert\le0.25$), plus L.

Quality cuts (pp. 1049-1050): `abs(phot_g_corr_ipd) < 0.41` and (`abs(phot_g_corr_exf) < 0.8` with `phot_g_nobs_common_xp >= 10`, or `phot_g_nobs_common_xp < 2`); ecliptic-latitude cuts on narrow GLS period ranges; $\varpi/\sigma_\varpi > 5$; $\exp(-0.3(G-15) - 1) < \varpi$. Overlaps: 40 EBs, 699 flaring stars, 31 034 rotators, 214 PMS oscillators (392 in Leccia et al.), 12 972 short-timescale.

## 5. Planetary transits (15.12)
Gaia is not a transit survey, but its multi-epoch photometry shows transit-like signals (p. 1017). DR3: 173 known planets recovered plus 41 new candidates, 2 confirmed by RV (Panahi et al. 2022). DR4 table `vari_planetary_transit` has **1007** entries (Table 18.19, p. 1373): known transiting planets, previously reported TOIs, and new candidates (Binnenfeld et al. 2026). See [[Planetary transit detection in sparse Gaia photometry and the vari_planetary_transit table]] and [[Transiting exoplanet detection and TESS synergy in Gaia DR4 sparse photometry]].

### 5.1 Input and calibration (15.12.2-15.12.3)
Calibrated $G$, BP, RP epoch photometry; initial superset from the supervised classifier trained, as in DR3, on known planets whose transits are visible in Gaia data (class EP, column `prob_ep`). No extra calibration; light curves normalised before the search (p. 1017). Recall that the GVD VARIABLE training set deliberately included low-amplitude variables such as transits so that they reach classification at all (p. 921).

### 5.2 Algorithm and cuts (15.12.4)
SparseBLS (Panahi & Zucker 2021), a Box-fitting Least Squares variant for sparse data, run jointly on normalised $G$, BP, RP; periods 0.5-100 d at $\Delta f = 10^{-5}$ d$^{-1}$ (p. 1018). Ranking by SDE and

> [!math]- Transit S/N (eq. 15.45, p. 1018) and why a box
> $$\mathrm{TSNR} = \frac{d}{\sigma_\mathrm{oot}}\sqrt{N_\mathrm{it}}$$
> $d$ box depth, $\sigma_\mathrm{oot}$ out-of-transit standard deviation, $N_\mathrm{it}$ = `num_in_transit` summed over bands. It is the depth divided by the standard error of the mean of $N_\mathrm{it}$ in-transit points, $\sigma/\sqrt{N}$ (my step): with white noise the significance grows as $\sqrt{N_\mathrm{it}}$.
> Rough count (my step, using only quantities above): a transit of duration $w$ on period $P$ covers a fraction $w/P$ of phase, so with $N$ epochs per band one expects about $N w/P$ in-transit points per band. For $w/P$ of a few per cent and tens of epochs, that is of order one to a few points per band, which is why the three bands are searched jointly and why ingress and egress cannot be resolved: the published model is a box.
> In-transit test from the datamodel (p. 2653): $\lvert\mathrm{mod}(t - T_0 + P/2, P) - P/2\rvert < w/2$.

Cuts: $\mathrm{SDE} > 6$, $\mathrm{TSNR} > 7.5$, depth < 40 mmag (against deep stellar eclipses), then visual inspection of unfolded and folded curves and of the in-transit point distribution (p. 1018).

### 5.3 Columns of `vari_planetary_transit` (datamodel, pp. 2653-2654)

| Column | Type, unit | Meaning |
|---|---|---|
| `solution_id`, `source_id` | | identifiers |
| `transit_reference_time` | double, BJD(TCB) - 2 455 197.5 d | mid-transit epoch $T_0$ |
| `transit_period` | double, d | most probable strictly periodic $P$ |
| `transit_depth` | float, mmag | box depth $d$ |
| `transit_duration` | float, d | box duration $w$ (no ingress or egress) |
| `num_in_transit` | byte | in-transit observations summed over bands |

### 5.4 Verification and caveats (15.12.5)
Contents: automated plus visual candidates, known planets, TOIs. Known planets and TOIs are reference populations; their inclusion does not mean the Gaia period, epoch, depth or duration beat dedicated surveys (p. 1019). A non-negligible false-positive fraction is expected among new candidates: eclipsing binaries, stellar variability, sparse-sampling signals. Inclusion is not confirmation; parameters are not ephemerides.

## 6. Spurious signals and scan-angle artefacts (15.19)
Non-astrophysical signals arise from how the instrument records data and how quantities are extracted. The best-studied are scan-angle dependent signals (Holl et al. 2023a) from extended sources and partially resolved binaries as the scan direction rotates (p. 1051). `spurious_signal` replaces DR3's `vari_spurious_signals` (photometric variables only) and covers nearly all sources with photometric and astrometric statistics. Recommendations are preliminary. See [[Scan-angle spurious variability signals in Gaia DR4 and the spurious_signal table]], [[Scan-angle spurious variability in Gaia light curves and the IPD and flux-excess correlations]], [[Gaia scanning law, six-hour spin and 63-day precession at 45 degrees, and why the number of transits depends on ecliptic latitude]].

**Quick guide** (p. 1051): `phot_g_corr_exf` (with a lower limit on `phot_g_nobs_common_xp`), `phot_g_corr_ipd` (with `phot_g_n_obs_excl_epsl`), `phot_g_scanangle_sig24` (with `phot_g_n_obs`), `astro_circ_scanangle_freq_fap`, `astro_circ_scanangle_freq_offset`, `astro_scanangle_sig35` (each with `astro_n_obs`).

### 6.1 Inputs (15.19.2)
Photometry: ROFABO $G$ RFoV series (`phot_g_n_obs`), BP and RP for the excess-factor fields. Astrometry: `epoch_astrometry` with part of the "original run filter" of 11.1.3.1: AF only; reject undefined time, abscissa, error, scan angle or parallax factor; drop data before OBMT 34 312 712 497 959 428 (29 November 2014, 23:33:20 TCB); AstroFlagFilter (b); per-transit sigma clipping; TransitTooCloseObmtFilter; weighted mean per transit (p. 1052). Because of AstroFlagFilter (b), **all sources brighter than $G \sim 6$ have no astrometric statistics**.

### 6.2 Correlation statistics
- **`phot_g_corr_exf` ($r_\mathrm{exf}$):** Spearman correlation of $G$ magnitude with the corrected excess flux $C^\ast = C - f(G_\mathrm{BP}-G_\mathrm{RP})$, $C = (I_\mathrm{BP}+I_\mathrm{RP})/I_G$ (Riello et al. 2021 with DR4 coefficients). Near 1: emission lines correlated with $G$, partially resolved binary, or window-class calibration jumps. Needs all three bands; $N$ in `phot_g_nobs_common_xp` (the text also writes `phot_g_n_obs_common_xp`; check); at least 11 points recommended (pp. 1052-1053).
- **`phot_g_corr_ipd` ($r_\mathrm{ipd}$):** Spearman correlation of $G$ (in flux) with the IPD GoF scan-angle model $M_\mathrm{ipd}(\psi)$ sampled at each observation's scan angle (from `commanded_scan_law`), excluding EPSL ($N$ = `phot_g_n_obs_excl_epsl`). **Values near -1** signal strong scan-angle dependence. The DR3 field `spearman_corr_ipd_g_fov` had the opposite sign because of a wrong `ipd_gof_harmonic_phase` (p. 1053). Papers typically cut $\lvert r_\mathrm{ipd}\rvert$ and $r_\mathrm{exf}$ below 0.6-0.8 (p. 1057).

### 6.3 Photometric scan-angle model (K024)
$$b(\psi) = c_0 + c_2\cos2\psi + s_2\sin2\psi + c_4\cos4\psi + s_4\sin4\psi$$
Fields: `phot_g_scanangle_ampl24`, `_ampl2`, `_ampl4`, their `_over_error`, significances `_sig24`, `_sig2`, `_sig4`, and `_red_chi2`, `_f2` (p. 1054).

> [!math]- Where the naive thresholds 3.44 and 4.03 come from (p. 1054)
> The significance $x$ is defined so that $x^2$ follows $\chi^2$ with $k$ degrees of freedom for a constant point source: $k=2$ for one harmonic (cos and sin), $k=4$ for two.
> Survival function of $\chi^2_k$ at $y = x^2$ (my step): $k=2$: $P = e^{-y/2}$; $k=4$: $P = e^{-y/2}(1 + y/2)$. So
> $$P(\mathrm{sig2} > x) = e^{-x^2/2},\qquad P(\mathrm{sig24} > x) = \left(1 + \tfrac{x^2}{2}\right)e^{-x^2/2}.$$
> Setting $P = 0.0027$ (two-sided $3\sigma$, the Hipparcos model-selection rule) gives $x = \sqrt{-2\ln 0.0027} = 3.44$ for sig2 and $x \approx 4.03$ for sig24.
> The document warns these are far too strict in practice: the harmonic model is misspecified for real source structure and errors are imperfect. Use the empirical Table 15.11 thresholds instead.

### 6.4 Astrometric periodograms and K35 model
Circular-orbit GLS periodogram (Delisle & Ségransan 2022) on AL data, 5-parameter model plus $c_A\cos\psi\cos(2\pi t/P) + s_A\cos\psi\sin(2\pi t/P) + c_B\sin\psi\cos(2\pi t/P) + s_B\sin\psi\sin(2\pi t/P)$, weighted with a fixed jitter fitted beforehand (p. 1055). A second periodogram adds $c_3\cos3\psi + s_3\sin3\psi + c_5\cos5\psi + s_5\sin5\psi$. Fields: `astro_circ_freq`, `astro_circ_freq_fap`, `astro_circ_scanangle_freq_offset`, `astro_circ_scanangle_freq_fap`. An absolute offset below about $1.5\times10^{-3}$ suggests the periodogram is unaffected by scan-angle signal. **Both periodograms come from the exoplanet pipeline** (Sahlmann et al. 2026). The K35 scan-angle-only model gives `astro_scanangle_ampl35`, `_ampl3`, `_ampl5`, `_over_error`, `_sig35`, `_sig3`, `_sig5`, `_red_chi2`, `_f2`; it is closely related to the NSS model of section 11.2.4.1 (p. 1056). Compare [[Scan-angle model test for spurious Gaia astrometric binaries, SA_ASTRO_3PSI and SA_PHOTO_2PSI]].

Odd harmonics for astrometry, even for photometry (my reading): a symmetric extended structure changes the measured flux the same way at $\psi$ and $\psi+180^\circ$ (even), while a centroid offset projected on the AL direction flips sign under $\psi \to \psi+180^\circ$ (odd).

### 6.5 Uses elsewhere (15.19.5.1)
The exoplanet pipeline co-models scan-angle signals with BIC model comparison and isolates spurious candidates statistically. Gaia Collaboration et al. (2026d) selected single main-sequence stars with `astro_circ_freq_fap IS NULL OR astro_circ_freq_fap > log(0.5)`, `astro_n_obs > 20`, `parallax_over_error` and `parallax > 5` (p. 1057). The SB1 pipeline includes K1 and K12 models (11.5.6.5); the astrometric binary pipeline used a K35-like model.

### 6.6 Validation: the comb (15.19.5.2)
Between 0.005 and 0.1 d$^{-1}$ the dominant-frequency histogram is a comb tied to spin-axis precession (eq. 15.62):
$$f = \frac{m f_\mathrm{prec} + n}{365.25\ \mathrm{d}},\qquad f_\mathrm{prec} = 5.8\ \mathrm{cycles\,yr^{-1}}\ (\simeq 63\ \mathrm{d}),$$
with small integers $m, n$. Strongest peaks: 31.5, 46.8, 96.1 d; in DR4 the comb persists to at least 0.2 d$^{-1}$.

> [!math]- Identify the three strongest comb peaks (my step)
> $P = 365.25/(5.8m + n)$ d. $m=1, n=0$: 62.97 d. $m=1, n=-2$: $365.25/3.8 = 96.1$ d. $m=1, n=+2$: $365.25/7.8 = 46.8$ d. $m=2, n=0$: $365.25/11.6 = 31.5$ d. All three published peaks are precession sidebands offset by $\pm 2$ cycles per year, or its first harmonic.

Of 252 327 141 GVD variables with at least 10 transits, the excess at comb frequencies is 40.9 million (16.2 %); among the 112 960 508 with FAP < 1 % (`phot_g_freq_fap < -2`) it reaches 30 % (p. 1058). Primary: 19.6 % of 117 million; secondary: 13 % of 134 million (likely underestimated because noisy periodograms hide the comb). A comb period alone does not make a source non-variable (YSOs and AGN are weakly periodic).

![gdr4 doc10 scanangle comb](../../../assets/images/gdr4_doc10_scanangle_comb.png)
*Fig. 15.81 of the DR4 documentation, p. 1058. Dominant $G$ frequency of GVD variables. Vertical lines are the comb of eq. 15.62 ($m \in [0,4]$, $n \in [-3,5]$); spikes sit one to three orders of magnitude above the smooth background.*

**Empirical cuts** (Table 15.11, p. 1059), calibrated by Huijse et al. (2026) on primary sources with at least 40 transits:

| Median $G$ | Flag dominant frequency as spurious if |
|---|---|
| $\le 15$ | `phot_g_scanangle_sig24 > 7.984`, or `5.469 < phot_g_scanangle_sig24 <= 7.984` and `astro_scanangle_sig35 > 3.715` |
| $> 15$ | `phot_g_scanangle_sig24 > 7.206` |

On constants: `phot_g_scanangle_sig24 > 8` flags about 1 % of `NON_VARIABLE` sources; `astro_scanangle_sig35 > 3.7` flags about 3 % of astrometrically constant sources, about 1 % with `astrometric_primary_flag = 'true'` from `all_source_astrometry` (pp. 1058-1059).

**Cardinality** (Table 15.12, p. 1060):

| Field (condition) | Filled | Empty |
|---|---|---|
| `phot_g_n_obs` | 1 981 200 449 | 2 998 303 |
| `phot_g_freq` (n_obs $\ge$ 10) | 1 811 599 422 | 172 599 330 |
| `phot_g_corr_exf` (common_xp $\ge$ 6) | 1 533 566 606 | 450 632 146 |
| `phot_g_corr_ipd` (excl_epsl $\ge$ 6) | 1 911 345 162 | 72 853 590 |
| `phot_g_scanangle_ampl24` (excl_epsl $\ge$ 15, sig24 $\ge$ 1) | 1 507 306 155 | 476 892 597 |
| `astro_n_obs` | 1 706 878 055 | 277 320 697 |
| `astro_circ_freq` (astro_n_obs $\ge$ 15, fap $\le$ -0.3) | 661 040 327 | 1 323 158 425 |
| `astro_circ_scanangle_freq_offset` | 453 750 190 | 1 530 448 562 |
| `astro_scanangle_ampl35` (astro_n_obs $\ge$ 15, sig35 $\ge$ 1) | 1 391 867 744 | 592 331 008 |

Note: models are stored only when the significance is at least 1, so a null `phot_g_scanangle_sig24` usually means "not significant", not "missing data" (with 744 photometric and 2517 astrometric exceptions below 1).

## Comparison with DR3

| Item | DR3 | DR4 | Page |
|---|---|---|---|
| Variables | 14.2 million, about 30 types | 281.1 million VARIABLE + 110.8 million POSSIBLE | 906 |
| Detection | fixed 25 % rate | XGBoost, two classifiers, empirical p-values | 919-920 |
| Period search | only variables | all sources with $\ge$ 10 transits | 914 |
| Classification | multi-stage | 48 one-vs-rest models, all scores published | 924 |
| Unsupervised | none (Huijse et al. 2025 on DR3 outside the release) | `vari_unsupervised`, 101.8 million | 933 |
| Astrometric time series in CU7 | no | microlensing and `spurious_signal` | 908 |
| Spurious table | `vari_spurious_signals`, variables only | `spurious_signal`, nearly all sources, astrometric fields added; $r_\mathrm{ipd}$ sign corrected | 1051, 1053 |
| UMS oscillators | published | not published | 908 |
| YSO SOS | none | `vari_yso` | 1043 |
| LPV | 1.7 million, 1 period | 4.4 million, up to 3 periods, `chemical_type` | 952 |
| EB ranking cut | 0.4 | 0.42 | 947 |
| Microlensing | 363 events, photometry | 1360 events, + Level 3 astrometry | 971 |
| Rotation | 120 d segments, PC $\ge$ 0.4 | 140 d segments, PC $\ge$ 0.55, cycles added | 1032-1033 |
| Compact companions | MS only | up to red clump | 946 |
| Transits | 173 known + 41 new | 1007 entries | 1017, 1373 |

## Using it
All blocks are untested and use only names printed in the chapter. Table and column names should be checked against the archive (two naming inconsistencies flagged above).

```sql
-- untested: transit candidates around stars with clean scan-angle statistics
SELECT t.source_id, t.transit_period, t.transit_depth, t.transit_duration,
       t.num_in_transit, s.phot_g_corr_ipd, s.phot_g_scanangle_sig24
FROM gaiadr4.vari_planetary_transit AS t
JOIN gaiadr4.spurious_signal AS s USING (source_id)
WHERE ABS(s.phot_g_corr_ipd) < 0.6
ORDER BY t.transit_depth
```

```sql
-- untested: one unbiased EP score per source (Ovr for unseen, OvrCv for training rows)
SELECT source_id, classifier_name, prob_ep
FROM gaiadr4.vari_classifier_result
WHERE (classifier_name = 'Ovr' AND used_in_training = 'false')
   OR (classifier_name = 'OvrCv')
ORDER BY prob_ep DESC
```

```sql
-- untested: astrometrically quiet single-star control sample (Gaia Collaboration 2026d recipe, p. 1057)
SELECT g.source_id, g.parallax, g.ruwe
FROM gaiadr4.gaia_source AS g
JOIN gaiadr4.spurious_signal AS s USING (source_id)
WHERE (s.astro_circ_freq_fap IS NULL OR s.astro_circ_freq_fap > LOG10(0.5))
  AND s.astro_n_obs > 20
  AND g.parallax_over_error > 5 AND g.parallax > 5
```

```sql
-- untested: activity of candidate hosts
SELECT r.source_id, r.best_rotation_period, r.best_rotation_period_fap,
       r.min_fit_amplitude, r.max_fit_amplitude, r.cycle_period, r.cycle_period_fap
FROM gaiadr4.vari_rotation_modulation AS r
JOIN gaiadr4.vari_planetary_transit AS t USING (source_id)
```

```python
# untested: apply Table 15.11 to a pandas DataFrame df with median G in 'g_med'
import numpy as np
s24, s35 = df["phot_g_scanangle_sig24"], df["astro_scanangle_sig35"]
bright = df["g_med"] <= 15
spurious = np.where(bright,
                    (s24 > 7.984) | ((s24 > 5.469) & (s24 <= 7.984) & (s35 > 3.715)),
                    s24 > 7.206)
df["dominant_freq_spurious"] = spurious   # NaN sig24 means model not stored (sig < 1)
```

## Caveats
- All variability products are automated candidates (p. 908).
- Two-band Stetson indices are biased by a bug for 2-8 % of sources (p. 914).
- GLS frequencies in `vari_classifier_feature` can differ numerically from `spurious_signal` (CPU recomputation, p. 927).
- Classifier scores of training sources are biased; use `-Cv` rows. `Multiclass` scores are for traceability only. The best class is the smallest eligible class, not the top score. Subclass probabilities need not add up (pp. 927, 932).
- Recomputed FoV $G$ and renormalised errors used by CU7 are not in the archive (pp. 908, 912).
- The multiband outlier operator cannot remove impostor transits from neighbours (p. 912).
- `vari_unsupervised` is not filtered for scan-angle signals; the two VaDE models are not comparable (pp. 935-936).
- `model_phot_multiband_info` in the LPV table is empty (bug); `score_lpv` is not an LPV probability; S-type and hot C stars are not identified (pp. 953, 958).
- EB BP/RP light curves are often noisy unless `bp_usable`/`rp_usable` (p. 948).
- Microlensing: Level 3 $\theta_E$ and masses are lower bounds if blended; formal errors optimistic; 84 failed Level 3 fits ($\theta_E = 0$); ULENS-0809 missing from `gaia_source`; ULENS-1280 Level 2 unreliable; several events may be CVs; dark-lens classes tentative (pp. 963, 969, 979, 983).
- `vari_short_timescale` was not cleaned with DR3-like astrometric and flux-ratio cuts; count mismatch 8 386 659 vs 4 437 454 (p. 1028).
- Rotation and flare series are not outlier-cleaned by design; activity-cycle reliability drops towards 1400 d; gold/silver/bronze is not a column (pp. 1030, 1034, 1035).
- `spurious_signal`: no astrometric statistics for $G \lesssim 6$; naive $\chi^2$ thresholds are too strict; a comb period alone is not proof of a spurious signal (pp. 1052, 1054, 1058).
- `vari_planetary_transit`: non-negligible false positives; Gaia-only box parameters are not ephemerides (p. 1019).

## Thesis angle
- **Transit candidates as astrometric targets.** Cross `vari_planetary_transit` with the NSS orbital and acceleration tables and with `epoch_astrometry`: a transiting candidate with an astrometric orbit would fix inclination near 90° and give a true mass. Check `num_in_transit` first; a handful of in-transit points means the period may be an alias.
- **Time standards.** `transit_reference_time` is BJD(TCB) - 2 455 197.5; convert to BJD_TDB before propagating TESS or ground ephemerides.
- **Host activity.** For each astrometric planet host, pull `best_rotation_period`, `max_fit_amplitude`, `cycle_period` and flares. Spots move the photocentre; an activity cycle near the orbital period of a long-period candidate is a red flag. The colour-magnitude slope tells whether spots or faculae dominate.
- **Spurious-signal screening for astrometric orbits.** The astrometric periodograms in `spurious_signal` were built in the exoplanet pipeline. Use `astro_circ_scanangle_freq_offset` (small absolute offset means robust), `astro_scanangle_sig35`, and `phot_g_corr_ipd` to vet planet candidates; check whether candidate periods sit on the 31.5, 46.8, 63, 96.1 d comb.
- **Microlensing as a warning and as a method.** ULENS-0059 shows a centroid excursion that the NSS acceleration model failed to absorb: transient astrometric signals exist in the epoch data. The Level 3 linear six-parameter fit is a template for adding one known-shape term to the 5-parameter model, the same logic as fitting a planet's reflex motion with fixed period.
- **Open questions:** what fraction of the 1007 transit candidates are EBs (needs RV and TESS cross-match)? How much does stellar activity bias DR4 astrometric planet periods? Can `vari_unsupervised` neighbourhoods of confirmed hosts find more hosts?

## Points to remember
- CU7 processed 2.0 billion sources ($\ge 5$ $G$ transits); 281.1 million `VARIABLE`, 110.8 million `POSSIBLE`, 46.5 million with best class.
- GVD: two XGBoost classifiers (Primary, Secondary) on empirical p-values; threshold 0.5; training contamination 0.60 % and 3.05 %.
- Classification: 48 classes, one-vs-rest; use `OvrCv` rows for training sources; best class = smallest eligible class.
- `vari_unsupervised`: 18-D VaDE latent space for 101.8 million sources; `VADE_BRIGHT` and `VADE_FAINT` never mixed.
- Period search: GLS from $4.124\times10^{-4}$ to 25 d$^{-1}$ on all sources with $\ge 10$ transits; FAP stored as log10.
- LPV: 4.4 million, up to 3 periods in at least two bands, primary period > 35 d, `chemical_type` replaces `is_cstar`.
- Microlensing: 1360 events (757 set A + 605 set B, minus 2 AGN); Level 3 fits $\theta_E$ linearly with the 5 astrometric parameters; $M_L = \theta_E/(\kappa\pi_E)$, $\kappa \approx 8.144$ mas $M_\odot^{-1}$.
- 28 massive dark-lens candidates (17 NS-range, 11 BH-range), tentative, lower-bound masses.
- Transits: 1007 entries; SparseBLS 0.5-100 d; SDE > 6, TSNR > 7.5, depth < 40 mmag; box model, Gaia-only.
- Rotation: 18.2 million stars, 140 d segments, PC $\ge 0.55$, cycles 200 d to $0.75T$; gold sample about 70 % agreement.
- Flares need brighter and bluer at $3\sigma$; 107 847 flares in 89 355 stars.
- `spurious_signal`: comb $f = (5.8m + n)/365.25$ d$^{-1}$, peaks 31.5, 46.8, 96.1 d; 16.2 % of variables (30 % at FAP < 1 %) affected.
- Table 15.11 cuts: sig24 > 7.984 (or 5.469-7.984 with sig35 > 3.715) at $G \le 15$; sig24 > 7.206 at $G > 15$.
- `phot_g_corr_ipd` near -1 is bad in DR4; its DR3 counterpart had the opposite sign.

## Questions to check yourself
1. What sets `phot_variable_flag` to `VARIABLE`, `POSSIBLE`, `NON_VARIABLE` or empty, and what GVD thresholds are involved?
2. Why does GVD use empirical p-values, and why two classifiers?
3. You want one unbiased `prob_ep` per source. Which rows of `vari_classifier_result` do you take?
4. Why can the best class differ from the highest-scored class?
5. Why must distances in `vari_unsupervised` stay within one `model_name`?
6. Derive $A(u)$ for a point lens and the centroid shift $u/(u^2+2)$.
7. Why is the Level 3 astrometric microlensing fit linear, and which parameter is added to the 5-parameter model?
8. Why are Level 3 $\theta_E$ values lower bounds when the lens is luminous?
9. Write TSNR and the three automated transit cuts. Why a box model?
10. Which periods are the strongest scan-angle comb peaks, and how do they follow from eq. 15.62?
11. Where do 3.44 and 4.03 come from, and why should you not use them?
12. Name two differences between DR3 and DR4 rotation-period processing.

> [!example]- Answers
> 1. `VARIABLE` if in any `vari_*` table; `POSSIBLE` if GVD probability between 0.045 and 0.5; `NON_VARIABLE` if processed and deemed constant; empty if not processed. VARIABLE from GVD needs $\ge 0.5$; about 13 million SVD sources were promoted below 0.5 (p. 906, p. 919).
> 2. Uncertainties are underestimated, so theoretical p-values are not flat; empirical binned distributions fix that. Primary and Secondary photometry behave differently, so they get separate calibrations, attributes and training sets (p. 920).
> 3. `Ovr` rows with `used_in_training` false, `OvrCv` rows for training sources (p. 927).
> 4. Among eligible classes, the smallest class (fewest candidates) is chosen to promote rare types; also SOS membership and extra cuts decide eligibility (p. 932).
> 5. The two models are trained independently; coordinate $i$ of one has no relation to coordinate $i$ of the other (p. 935).
> 6. From $u = \theta - 1/\theta$, images $\theta_\pm = (u\pm\sqrt{u^2+4})/2$, $A = (u^2+2)/(u\sqrt{u^2+4})$; flux-weighted centroid minus source gives $u/(u^2+2)$ (eqs. 15.13, 15.21, pp. 961-962).
> 7. With Level 2 parameters fixed, $\Delta u_\mathrm{AL}$ is known at each epoch, so $\theta_E$ multiplies a known regressor; parameters $(\Delta\alpha^\ast, \Delta\delta, \varpi, \mu_{\alpha^\ast}, \mu_\delta, \theta_E)$ (pp. 968-969).
> 8. Lens or blend light dilutes the centroid shift, which the model ignores, so a smaller $\theta_E$ is fitted (p. 963).
> 9. $\mathrm{TSNR} = (d/\sigma_\mathrm{oot})\sqrt{N_\mathrm{it}}$; SDE > 6, TSNR > 7.5, depth < 40 mmag; sparse sampling gives too few in-transit points to model ingress and egress (p. 1018).
> 10. 31.5, 46.8, 96.1 d: $365.25/(5.8m+n)$ with $(m,n) = (2,0), (1,2), (1,-2)$ (p. 1057).
> 11. Two-sided $3\sigma$ (0.27 %) on $\chi^2_2$ and $\chi^2_4$ survival functions; too strict because the harmonic model is misspecified and errors imperfect; use Table 15.11 (p. 1054, p. 1059).
> 12. Segments up to 140 d (was 120 d); phase coverage $\ge 0.55$ (was 0.4); new activity cycles and min/max amplitudes; PMS stars included (pp. 1032-1033).

## Linked References
- [[Gaia_DR4_MOC]]
- [[15_Datamodel_Key_Tables]]
- [[DPACP-244_General_Variability_Detection]], [[DPACP-258_Supervised_Classification_of_Variable_Sources]], [[DPACP-298_Neural_Network_Organisation_of_Variables]], [[DPACP-304_MACCHININOS]], [[DPACP-305_Magnetic_Activity]], [[DPACP-291_Symbiotic_Star_Candidates]]
- [[Gaia DR4 variability pipeline, general detection, supervised classification and specific object studies]]
- [[Planetary transit detection in sparse Gaia photometry and the vari_planetary_transit table]]
- [[Scan-angle spurious variability signals in Gaia DR4 and the spurious_signal table]]
- [[Microlensing parallax, the Einstein crossing time and how the lens mass is obtained]]
- [[Starspots, the solar activity cycle, and false positives in planet searches]]
- [[Transit false positive vetting and blending validation]]
