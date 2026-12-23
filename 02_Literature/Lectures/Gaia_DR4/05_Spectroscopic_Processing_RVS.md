---
layout: "default"
title: "05_Spectroscopic_Processing_RVS"
---
# 05_Spectroscopic_Processing_RVS

Gaia DR4 documentation, release 1.0 (ESA/DPAC, 2026), Part II, chapter 6 (Spectroscopic data). Authors: P. Sartoretti, R. Blomme, G. Seabroke.
Reference index [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read the whole chapter in the PDF, doc p. 462 to p. 536: introduction and product tables 6.1 to 6.9 (pp. 462 to 477), pipeline overview and new functionalities (pp. 477 to 479), input data, trending epochs, filters, initial calibrations and auxiliary data, Tables 6.10 to 6.14 (pp. 480 to 489), calibration models (bias, cosmetics, wavelength, LSF, AC peak, GRVS zero point, pp. 489 to 496), processing steps 6.4.1 to 6.4.9 with Eqs. 6.6 to 6.11 (pp. 496 to 524), verification, post-processing, invalidation Tables 6.17 to 6.23 and the renormalised goodness of fit (pp. 524 to 536). All numbers below are from these pages. Archive column names are written with underscores (the PDF text shows spaces). Steps marked "(my step)" are standard physics or arithmetic that I added. The thesis comments are my own. The detailed validation lives in the companion papers: [[DPACP-241_RVS_Products]] (pipeline, GRVS, mean spectra), [[DPACP-240_Epoch_Spectra_and_Radial_Velocities]] (epoch data), [[DPACP-243_Statistical_Parameters_RV_Vbroad_Grvs]] (time-series statistics) and [[DPACP-154_Deblending_RVS_Spectra]] (deblending).

## Why this matters

For an exoplanet or binary thesis, the RVS gives two things that astrometry alone cannot: the radial velocity that completes the 3D space motion, and epoch radial velocities that can confirm or reject a companion seen in an astrometric orbit. DR4 releases every epoch RV, epoch spectrum, epoch GRVS and epoch vbroad for the first time, including the invalid ones. You need to know which flags to trust, how the errors were inflated, which systematic corrections are already applied, and where the faint-star limit really sits. The general physics is in [[Radial velocity from stellar spectra]] and [[Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude]].

## 6.1 Introduction and products

The RVS disperses the light of a star over about 1000 pixels and the CCD exposure is fixed at 4.4 s, so faint spectra are intrinsically noisy. Reliable RVs for faint stars need many transits combined, up to the full ten-year mission for the faintest (p. 462).

| Release | Baseline | RVs | Depth | New products |
|---|---|---|---|---|
| DR2 | 22 months | about 7 million, mostly FGK | GRVS = 12 | first RVs |
| DR3 | 34 months | 34 million | GRVS = 14 | vbroad, GRVS, a subset of mean spectra |
| DR4 | 66 months | about 250 million measured, 84 672 577 valid | RVS limit, G ≈ 17 | all epoch products, invalid results published |

*Sources: p. 462, p. 463, p. 527.*

Two principles frame the whole chapter (p. 463):

- **Transparency.** About two thirds of the roughly 250 million RVs are flagged unreliable, but all are released with an invalid reason and quality metrics. You choose purity or completeness.
- **Independence.** The documentation recommends treating the DR4 RV catalogue as independent from DR3.

Mean and epoch spectra are released in full with no invalid flag. Their quality is given by a separate signal-to-noise field. Calibrated spectra of bright stars go downstream to Apsis ([[11_Astrophysical_Parameters_Apsis]], see [[GSP-Spec chemistry from RVS spectra in DR4, calibrated metallicities and flags]]), and the per-transit results feed the NSS ([[07_Non-Single_Stars]]) and Variability ([[10_Variability_Processing]]) pipelines.

### 6.1.1 Mean (per-source) products

At least two valid transits are needed for a per-source RV, vbroad or mean spectrum. A per-source `grvs_mag` is computed even from one valid transit but is then flagged invalid (p. 463).

| Table | Content | Access |
|---|---|---|
| `gaia_source` | only validated essentials (Table 6.1) | TAP |
| `all_source_rvs` | everything the RVS pipeline produced per source, valid and invalid (Tables 6.2, 6.3) | TAP |
| `rvs_two_body_orbit` | LIA orbits for about 638 966 stars (Table 6.4) | TAP |
| `rvs_mean_spectrum` | mean spectra (Table 6.5) | DataLink |

*Sources: p. 463, p. 470. See also [[Gaia DR4 RVS data products, archive tables and validity flags]].*

#### `gaia_source` (Table 6.1)

Only values validated by CU6 enter `gaia_source` (p. 464):

| Column | Meaning |
|---|---|
| `radial_velocity`, `radial_velocity_error` | combined RV and its uncertainty (km s⁻¹) |
| `rv_nb_transits` | transits used |
| `rv_expected_sig_to_noise` | expected SNR of the combined spectra used |
| `rv_renormalised_gof` | RV variability statistic (see 6.5.2.3) |
| `rv_invalid_reason` | invalidity reason |
| `rv_single_outlier_probability` | probability that the RV is spurious |
| `has_systemic_rv` | LIA systemic velocity exists (SB1 with orbit) |
| `rv_assumed_sb2` | star assumed double-lined |
| `vbroad`, `vbroad_error`, `vbroad_nb_transits`, `vbroad_invalid_reason` | line broadening |
| `grvs_mag`, `grvs_mag_error`, `grvs_mag_nb_transits`, `grvs_mag_invalid_reason` | RVS-band magnitude |
| `external_apparent_grvs`, `external_apparent_grvs_origin` | GRVS from non-RVS data |
| `fraction_double_lined`, `fraction_emission_lines` | fraction of transits with two components or emission |
| `rvs_spec_sig_to_noise` | SNR of the mean spectrum |

New in DR4 is a **consolidation** step when all pipelines are merged (p. 464, Chapter 18, see [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]). For a small number of bright stars the `radial_velocity` or `vbroad` in `gaia_source` comes from the NSS spectroscopic-binary solution or a Variability pulsation model, not from RVS. `radial_velocity_origin` and `vbroad_origin` record which. Both of those pipelines build their models from `rvs_epoch_parameters_single`.

Rules for binaries and emission-line stars (p. 465):

- `rv_assumed_sb2` stars get no mean parameters. Only about one third of them are confirmed SB2 by NSS. Not every star with double-lined transits is classified SB2.
- For all other stars, double-lined transits are excluded from the mean.
- `fraction_emission_lines` > 0.4: no mean parameters, only a mean spectrum. If 0 < `fraction_emission_lines` ≤ 0.4, the emission transits are dropped.
- `external_apparent_grvs` > 14: no epoch RV, no epoch vbroad. Only epoch spectra and epoch `grvs_mag` exist.

#### `all_source_rvs` (Tables 6.2 and 6.3)

New in DR4, the complete per-source output of the RVS pipeline, including all of `gaia_source`'s RVS content. Invalid results are the majority of the entries (p. 466). Key fields beyond Table 6.1:

| Group | Columns |
|---|---|
| Validity | `radial_velocity_single_is_valid`, `vbroad_is_valid`, `grvs_mag_is_valid`, `in_gaia_source`, `nb_transits_total` |
| Single-star RV | `radial_velocity_single`, `radial_velocity_single_error`, `raw_rad_vel_single_error`, `rv_single_method_used`, `rv_nb_deblended_transits`, `rv_visibility_periods_used`, `rv_chisq_pvalue` |
| Template actually used | `rv_template_teff`, `rv_template_logg`, `rv_template_fe_h`, `rv_template_vsini`, `redetermine_ap_hot_stars` |
| Parameters associated with the star | `rv_atm_param_star_teff`, `rv_atm_param_star_logg`, `rv_atm_param_star_fe_h`, `rv_atm_param_origin`, `rv_atm_param_gb_catalogue` |
| Binaries | `astrometric_motion_corrected`, `has_systemic_rv`, `radial_velocity_sys`, `radial_velocity_sys_error` |
| Scan angle | `radial_velocity_scan_angle`, `radial_velocity_scan_angle_error`, `scan_angle_signal_significance`, `scan_angle_signal_amplitude`, `scan_angle_signal_phase` |
| Flux | `grvs_flux`, `grvs_flux_error` (electrons s⁻¹) |

*Source: Table 6.2, pp. 467-468.*

For hot stars with `rv_atm_param_star_teff` > 6500 K and `external_apparent_grvs` ≤ 12 the template is re-determined and `redetermine_ap_hot_stars` is set (p. 466). The template parameters are a choice of template, not the best astrophysical parameters of the star (p. 506).

Table 6.3 holds time-series statistics computed by the Non Constancy Detection module in MTA, for `external_apparent_grvs` ≤ 14 (RV and GRVS series) and ≤ 12 (vbroad series) (p. 468). A "robust" version is computed after removing the outliers flagged in `outlier_status` of the epoch table. Full treatment in [[DPACP-243_Statistical_Parameters_RV_Vbroad_Grvs]].

For RVs: `rv_time_duration`, `rv_nb_stat_transits`, min/max/amplitude/mean/median (`rv_median`, `rv_median_error`), `rv_mad`, `rv_std_dev`, `rv_skewness`, `rv_kurtosis`, `rv_abbe_value`, `rv_interquartile_range`, `rv_uwe`, `rv_pc05`, `rv_pc95`, `rv_mean_of_errors`, `rv_mean_ccf_max`, and `_robust` versions of most of them (e.g. `rv_amplitude_robust`, `rv_std_dev_robust`, `rv_uwe_robust`). For vbroad: `vbroad_mean`, `vbroad_mad`, `vbroad_std_dev`, `vbroad_pc05`, `vbroad_pc95`. For GRVS: `grvs_mag_mean`, `grvs_mag_median`, `grvs_mag_mad`, `grvs_mag_std_dev`, `grvs_mag_pc05`, `grvs_mag_pc95`, `grvs_mag_amplitude_robust`, `grvs_mag_nb_stat_transits_robust` (pp. 468-470).

#### `rvs_two_body_orbit` (Table 6.4)

LIA results for about 638 966 stars (flag `has_systemic_rv`). LIA does not detect binaries. It adds `semi_amplitude_primary` and `center_of_mass_velocity` (also copied to `radial_velocity_sys`) to an astrometric orbit from a **preliminary** NSS run. `period`, `t_periastron`, `eccentricity`, `inclination` and `arg_periastron` are inherited from that preliminary astrometric orbit. A significant number of those astrometric binaries were not confirmed in the final NSS run (p. 470). Other columns: `rv_nb_combined_transits`, `rv_nb_deblended_transits`, the errors of each parameter, `center_of_mass_vel_semi_ampl_corr`, `max_line_integral`, `max_line_integral_error` (p. 471).

#### `rvs_mean_spectrum` (Table 6.5)

Columns: `flux`, `flux_error`, `combined_transits`, `combined_ccds`, `deblended_ccds`, `combined_ccd_in_index`, `index`, `normalisation_method`, `combination_method`, `is_contaminated`, `has_spikes`, `invalid_radial_velocity` (p. 471). No mean spectrum for `rv_assumed_sb2` stars, for stars with fewer than two valid transits, and in rare cases where `fraction_emission_lines` is 0.4. `has_rvs` in `all_source_flags` says whether a mean spectrum exists and whether its signal is strong or low.

### 6.1.2 Epoch (per-transit) products

One record per transit. All tables except `rvs_transit_description` are DataLink products, not TAP (p. 472). See [[Gaia DR4 epoch radial velocities in rvs_epoch_parameters_single and how to use them for binaries and planets]].

#### `rvs_epoch_parameters_single` (Table 6.6)

All single-lined transits, valid or not (pp. 472-474):

| Column | Meaning |
|---|---|
| `radial_velocity` | barycentric epoch RV, only for `external_apparent_grvs` ≤ 14 |
| `radial_velocity_error` | corrected uncertainty (Eq. 6.7) |
| `raw_radial_velocity_error` | uncorrected model uncertainty |
| `radial_velocity_mc_error` | Monte Carlo uncertainty |
| `radial_velocity_status` | processing status bits (e.g. astrometric motion correction, blending) |
| `rad_vel_bary_corr` | barycentric correction applied (km s⁻¹) |
| `obs_time_rv`, `obs_time_bary_corr` | mean observing time of the CCDs used (JD), its barycentric correction (ns) |
| `emission_lines`, `els_probability` | deep-learning emission flag (for sources brighter than about 13), per-CCD probability |
| `rv_outlier_probability` | probability that this epoch RV is spurious |
| `rv_outlier_condition`, `outlier_status` | outlier in the star's time series |
| `rv_assumed_sb2` | transit of an assumed SB2 |
| `vbroad`, `vbroad_error` | only for `external_apparent_grvs` ≤ 12 |
| `grvs_flux`, `grvs_flux_error`, `grvs_mag`, `grvs_mag_error`, `grvs_zero_point` | epoch flux and magnitude, with the transit zero point |
| `expected_sig_to_noise` | predicted SNR from flux, background, readout noise and CCD configuration |
| `rv_systematic_corr` | systematic RV correction already applied (km s⁻¹) |
| `rv_validity_flag`, `rv_invalid_reason`, `vbroad_validity_flag`, `vbroad_invalid_reason`, `grvs_validity_flag`, `grvs_invalid_reason` | validity |

#### `rvs_epoch_parameters_double` (Table 6.7)

Double-lined transits: `radial_velocity_primary`, `radial_velocity_secondary` with errors and validity flags, `is_reordered` (primary/secondary swapped), `covariance_v1_v2` (km² s⁻²), `vbroad_primary`, `vbroad_secondary`, template `teff`/`logg`/`fe_h` for both components, a single-star TodCorLight velocity `radial_velocity_single`, and system flux and magnitude (pp. 474-475). Double-lined transits of stars with `rv_assumed_sb2` = false are attributed to a background star and are excluded from MTA.

#### `rvs_epoch_spectrum` (Table 6.8)

Up to three CCD spectra per transit are normalised, interpolated onto 846 to 870 nm with step 0.025 nm, and averaged. Errors propagate photon, background and readout noise and instrumental effects. Bins with no CCD sample are NaN. Columns: `flux`, `flux_error`, `obs_time_rv`, `combined_ccds`, `deblended_ccds`, `combined_ccd_in_index`, `index`, `normalisation_method`, `is_contaminated` (p. 476). Epoch spectra exist for **all** valid transits, so most have SNR < 1. A single transit at `external_apparent_grvs` ∼ 13.5 has SNR ∼ 1. `has_epoch_rvs` in `all_source_flags` says whether the expected signal is strong, faint or very faint.

#### `rvs_transit_description` (Table 6.9)

Per-CCD record in TAP: `is_ccd_valid`, `ccd_invalid_reason`, `ccd_status`, `ccd_obs_times` (OBMT), `ccd_used_in_combine` (pp. 476-477). CCDs with `is_ccd_valid` = false never reach MTA.

### 6.1.3 Pipeline overview

The pipeline was written by CU6, integrated by DPCC (CNES) in the SAGA framework, and run on a Hadoop cluster with 2500 cores and 18 TB RAM: about 5 million CPU hours, about 180 days, 600 TB of disk (p. 477). About 27 billion CCD spectra were processed, ten times DR3 (2.8 billion), which was itself ten times DR2 (280 million).

![gdr4 doc05 rvs pipeline](../../../assets/images/gdr4_doc05_rvs_pipeline.png)
*Fig. 6.1 of the DR4 documentation, p. 478. The six RVS pipelines. SourceInit and EpochInit prepare data. Scatter, Calibration and FullExtraction work per trending epoch. STAMTA works per source in Bright, NSS or Faint mode. Look at which arrows carry calibration products (GenericTrending, ScatterMaps) downstream.*

#### 6.1.3.1 New in the DR4 pipeline

(pp. 477-479)

| Feature | What changed |
|---|---|
| Faint mode | for `external_apparent_grvs` > 14, the CCF is computed on the combined epoch spectrum, then epoch CCFs are combined. Still logged as `rv_single_method_used` = 2. Restricted to faint stars because it slightly degrades vbroad. |
| Outlier probability | balanced random forest on the C-function shape gives `rv_single_outlier_probability` (source) and `rv_outlier_probability` (epoch) |
| Astrometric binaries | epoch spectra of bright candidate astrometric binaries shifted for the orbital motion on the sky, then LIA |
| Background | second-order correction in Scatter |
| Wavelength calibration | pivoted and scaled field angles; the three CCDs solved together with a common RV per source; optimised breakpoints |
| Contaminants | third method: an empirical model of bright contaminants beyond the window overlap; contaminated transits are invalidated, not corrected |

The astrometric-motion correction matters for a planet thesis: the wavelength calibration uses field angles from single-star astrometry, so for an astrometric binary the along-scan position error $\Delta\eta$ shifts the wavelength scale and biases epoch RVs. The effect is significant only for nearby bright binaries with large orbits (p. 479).

## 6.2 Properties of the input data

### 6.2.1 Input from upstream

IDT data types used: `SpectroObservation` (three CCD spectra per transit, on-board magnitude, window, truncation), `ObjectLogRvs`, `ObjectLogRvsRotSmear`, `AcShift`, `PreScan`, `SpectroObservationVo` (empty Virtual Object windows for calibration) (p. 480). From astrometry: preliminary AGIS 4.1 positions, OGA3 attitude, CorrectiveOga3, the IDU4 crossmatch and the spurious-detection list (see [[03_Astrometric_Processing_AGIS]]). Also Gaia DR3 Apsis parameters, DR3 G and GRP, and the `ExtPhotSystem` zero points from photometry ([[04_Photometric_Processing_G_BP_RP]]). New in DR4: orbital models of candidate astrometric binaries from a preliminary NSS run, fed to STAMTA.

Quality warning (p. 480): errors in AGIS or OGA3 propagate into the wavelength calibration and hence into epoch RVs (usually only a few transits, not the mean). Wrong atmospheric parameters give template mismatch for every transit and can produce spurious RVs.

#### 6.2.1.1 Trending epochs

Breakpoints are events that make the wavelength zero point jump. The DR4 data, 25 July 2014 (OBMT 1078.38) to 20 January 2020 (OBMT 9100.3), have 25 breakpoints, hence 26 trending epochs (p. 480). Physical breakpoints: decontaminations (OBMT 1317.0, 2330.6, 4112.7), refocusing (1443.9, 2574.5), safe modes (5263.70, 6295.0), EPSL/NSL transition (1192.13), precession reversal (8345.81). Twelve more come from OGA3 basic-angle jumps and may vanish in DR5.

Table 6.10 (p. 481) lists all 26 epochs, TE0 (1078.38 to 1192.13 rev) to TE13B (8627.92 to 9100.30 rev). The shortest is TE6D (43.41 rev), the longest TE8 (888.79 rev, ending in a safe mode). TE3 to TE6 and TE13 are split into A, B, C... sub-epochs by basic-angle jumps.

Bad-data intervals cover about 7.6 % of the observing time and are published in `gaia_gap` with a `reason` field. TE2, TE4A and TE6A are shortened by payload cool-down after decontamination; TE9 by the safe mode after the nominal transponder failed (recovered about ten days later) (p. 481).

#### 6.2.1.2 Filters

(p. 482)

| Filter | Level | Effect |
|---|---|---|
| `external_apparent_grvs` > 18 | source | never enters the pipeline |
| AGIS not 4.1, not converged, duplicated, or < 5 observations | source | all transits removed, no `rvs_transit_description` |
| along-scan field angle uncertainty > 200 mas | transit | `ccd_invalid_reason` = 10 |
| inside a `gaia_gap` bad-data interval | transit | `ccd_invalid_reason` = 1 |
| Scatter uses only `external_apparent_grvs` ≥ 15; Calibration only ≤ 10; FullExtraction ≤ 18 | per pipeline | |
| truncated windows | per pipeline | excluded in Scatter (also AC size < 10), excluded in Calibration except rectangular-truncated, kept and deblended in FullExtraction |

### 6.2.2 Initial calibration models and CCD table

First-guess trending functions for each calibration type (Wavelength, GrvsZeropoint, LSF-AL, LSF-AC, AC-Peak), configuration and trending epoch come from dry runs and are updated in Calibration (p. 483). The CCD gains range from 1.6797 to 1.8562 ADU per electron (Table 6.11), with listed bad columns per CCD.

### 6.2.3 Auxiliary data

**Ground-based RVs** (`AuxRadVel`, p. 484). The zero point of the wavelength scale is fixed by standard stars.

| Type | Catalogue | Stars |
|---|---|---|
| Calibration | CU6GB-cal ($\sigma(V_\mathrm{rad}) \sim 0.1$ km s⁻¹) | 2 973 |
| Calibration | XHIP ($\sigma < 1$ km s⁻¹, grades A or B, zero point tied to CU6GB-cal) | 5 584 |
| Validation | 14 catalogues, largest SEGUE 188 348, LAMOST 158 008, APOGEE 142 438, GES 54 614 | 580 361 |
| Total | | 588 918 |

With the extra cut GRVS < 9.3 in Calibration, 2 861 CU6GB-cal and 5 232 XHIP stars remain (Table 6.12).

**Atmospheric parameters** (`AuxAtmParams`, about 71 million stars, Table 6.13, pp. 485-486). The biggest sources are Gaia XP (Andrae et al. 2023b, origin ID 50, 66 996 445 entries, about 54 million used with G < 17.5), LAMOST DR7 (1 614 388), Kepler (872 936), APOGEE DR17 (507 812), RAVE DR5 (357 115) and GALAH DR3 (288 662). Priority for a star: `AuxAtmParams` if origin ≠ 50; then DR3 GSP-Spec (3600 < Teff < 8000 K), ESP-HS (7000 to 50000 K), ESP-UCD (< 2700 K); then origin 50 if 3100 ≤ Teff ≤ 6900 K in both it and GSP-Phot; then GSP-Phot; then an internal estimate for bright stars; else solar defaults Teff = 5500 K, log g = 4.5, [Fe/H] = 0 (p. 486).

![gdr4 doc05 atm param dist](../../../assets/images/gdr4_doc05_atm_param_dist.png)
*Fig. 6.2 of the DR4 documentation, p. 487. Atmospheric parameters attached to the ∼250 million stars with an RV, before post-processing. About 63 % come from GSP-Phot, 1.5 % GSP-Spec, 1 % ESP-HS, 18 % Andrae et al. (2023b), 1.5 % other catalogues, about 15 % solar defaults and about 0.5 % from DetermineAp. The spikes at Teff = 5550 K, [Fe/H] = 0 and log g = 4.5 are the default-parameter stars: a template-mismatch risk for faint stars.*

**Synthetic library** (pp. 487-488): 6639 spectra. MARCS, 3828 spectra, 2500 ≤ Teff < 7000 K (step 100 K to 3900 K, 250 K from 4000 K), log g −0.5 to +5.0, [Fe/H] −5.0 to +1.0, one [α/Fe] per [Fe/H] (0.2 for [Fe/H] ≤ −1.0; 0.1 at −0.75 and −0.25; 0.0 at −0.5 and ≥ 0.0). TLUSTY/SYNSPEC OBA, 2811 spectra, 7000 to 55000 K. All RVs of hot stars (Teff > 14500 K for GRVS ≤ 12, Teff > 8500 K for GRVS > 12) are invalid.

A **restricted library** of 28 models (Table 6.14, chosen from the Gaia Universe Model Snapshot) is used in DetermineAP and TodCor to save time (p. 488).

**Auxiliary GRVS**: synthetic $G^\mathrm{ref}_\mathrm{RVS}$ for 244 477 stars, computed with GaiaXPy from DR3 RP spectra and the RVS bandpass, for non-variable stars with fewer than half their transits deblended, RVS-derived GRVS between 5 and 8.6, and `external_apparent_grvs` > 5 (pp. 488-489). Link to synthetic photometry: [[DPACP-286_Synthetic_Photometry_BP_RP]].

**Ground-based spectra** for LSF-AL: 2 210 stars (NARVAL 672, ESPaDOnS 419, UVES 502, PEPSI 23, FEROS 578, MEGARA 16), resampled to 0.0067 nm over 835 to 880 nm (p. 489).

## 6.3 Calibration models

### 6.3.1 to 6.3.2 Bias, cosmetics, dark, saturation

Bias non-uniformity sequences were taken 15 times in 66 months; the set closest in time is used (p. 489). Column-resolution ScatterMaps confirmed the pre-launch list of 23 defects and found new ones: 70 defects in total, 4 new since DR3. Most new ones sit next to hot columns, fed by serial charge-transfer inefficiency (p. 490). Dark current: $2.80 \times 10^{-4}$ electrons pixel⁻¹ s⁻¹ at 163 K. RVS uses no TDI gates in nominal observing, so the brightest stars saturate; FullExtraction keeps spectra with up to 40 saturated samples (masked) (p. 491).

![gdr4 doc05 rvs focal plane](../../../assets/images/gdr4_doc05_rvs_focal_plane.png)
*Fig. 6.3 of the DR4 documentation, p. 490. The 12 RVS CCDs (3 strips, 4 rows). A star crosses three CCDs per transit, 4.4 s each. On-board GRVS ≤ 7 gives 2D windows (Class 0, 1260 or 1296 AL by 10 AC pixels); fainter stars get 1D windows with the 10 AC pixels summed (Class 1). Note the field angles η and ζ in the corner: they are the inputs of the wavelength calibration.*

### 6.3.3 Wavelength calibration

The most important calibration for RVs. The wavelength of a sample is a function of the field angles $(\eta, \zeta)$ of the source when that sample crosses the CCD fiducial line (AL pixel 2253.5) (p. 491). Range used: 846 to 870 nm, sample about 0.0245 nm, about 8.6 km s⁻¹. The method is self-calibration: lines in bright calibrator spectra are identified against synthetic templates (see [[Gaia RVS wavelength calibration is a self-calibration on field angles with standard stars fixing the zero point]] and the generic [[Wavelength calibration]]).

$$\lambda_\mathrm{observed} = \lambda_\mathrm{rest}\left(1 + \frac{V^{(s)}}{c}\right) = C_{00} + C_{10}\eta + C_{20}\eta^2 + C_{01}\zeta + C_{11}\eta\zeta \qquad (6.1)$$

with $\eta = 1000\,(\eta_s - \eta_0)$ and $\zeta = 10\,(\zeta_s - \zeta_0)$, where $(\eta_s, \zeta_s)$ are the calibrator's field angles and $(\eta_0, \zeta_0)$ the pivot points of Table 6.15 (values for each FoV-row-strip, for 860.5 nm crossing the fiducial time) (p. 492).

> [!math]- Derivation: why a zero-point star set is unavoidable
> Write Eq. 6.1 for line $k$ of calibrator $s$: $\lambda_k(1 + V^{(s)}/c) = C_{00} + \dots$. Add a constant $\delta$ to $C_{00}$ and shift every star by $\delta V$ with $\lambda_k\,\delta V/c = \delta$. For a narrow band ($\lambda_k \approx 860$ nm for all lines) both sides change by the same amount, so the fit cannot tell a dispersion-law offset from a common velocity offset of the calibrators (my step). The degeneracy is broken by fixing $V^{(s)}$ for standard stars with ground-based RVs (Sect. 6.2.3.1) (p. 493).
>
> Scale of the problem (my arithmetic): $\delta\lambda = \lambda\,\delta V/c = 860\ \mathrm{nm} \times (1\ \mathrm{km\,s^{-1}})/(299\,792\ \mathrm{km\,s^{-1}}) \approx 2.9 \times 10^{-3}$ nm per km s⁻¹. A 0.1 km s⁻¹ zero-point error is about 1/85 of a sample (0.0245 nm). Pivoting and scaling the field angles keeps the normal equations well conditioned (p. 492).

The calibration is solved per calibration unit (30 h), per CCD and FoV, in each trending epoch. In DR4 the three CCDs are solved together with a common RV per source. Trending functions then give the coefficients at any time and position (p. 493).

![gdr4 doc05 c00 trend](../../../assets/images/gdr4_doc05_c00_trend.png)
*Fig. 6.21 of the DR4 documentation, p. 525. Trending of $C_{00}$ (wavelength zero point) for row 5, strip 16, FoV1. Steps at refocusing (R: OBMT 1443.9, 2574.6, 5406.2, 7447.7) and decontamination (D: 1317, 2330.6, 4112). This is why the data are split into trending epochs: the zero point moves by about 0.2 nm over the mission, roughly 70 km s⁻¹ if left uncorrected (my reading of the axis and arithmetic).*

### 6.3.4 Line Spread Function

The RVS LSF uses the astrometric LSF model (p. 493):

$$L(u) = H_0(u) + \sum_{n=1}^{N} h_n H_n(u) \qquad (6.2)$$

with $H_0$ a fixed mean profile, $H_n$ fixed basis functions from theoretical LSFs, and amplitudes $h_n$ fitted to data and trended in time.

| Property | LSF-AL | LSF-AC |
|---|---|---|
| CaU duration | 1 h | 0.5 h |
| Input | calibrated spectra of stars with ground-based spectra | 2D windows |
| Data per CaU | 1-6 spectra | ∼10 2D windows |
| Basis functions $N$ | 8 | 5 |
| Wavebands | 1 | 12 (2 nm each) |
| Model | high-res spectra convolved with AL BFs | AC BFs only |
| Sun phase dependence | no | yes |
| Trending | median or linear | spline |

*Table 6.16, p. 494.*

LSF-AL makes the templates (synthetic spectrum convolved with the LSF), so it enters both wavelength calibration and RV measurement. A single global LSF-AL (median $h_n$ over all records, grid $-20.5 \le u \le 20.5$ samples, step 0.125) is published so users can simulate RVS spectra (p. 494). LSF-AC drives deblending and flux-loss estimates. The 10-pixel window holds only the core, so the wings are extrapolated linearly to zero at ±20 pixels (p. 495). Compare with [[Instrumental profile stability in radial velocity spectrographs]].

![gdr4 doc05 lsf al ac](../../../assets/images/gdr4_doc05_lsf_al_ac.png)
*Fig. 6.5 of the DR4 documentation, p. 493. AL and AC LSFs at minimum and maximum FWHM within trending epoch 3 (FoV 1, row 4, strip 16). The AL LSF broadens from best focus (OBMT 1527.5) to worst focus (OBMT 2279.5) before decontamination 5. A changing LSF changes the template, so an untrended LSF would bias RVs and vbroad.*

**AC peak position** (p. 495):

$$AC_\mathrm{CCD} = \sum_{m=0}^{2}\sum_{n=0}^{2} P_{mn}\eta^m\zeta^n + A\sin\theta + B\cos\theta + C\sin 2\theta + D\cos 2\theta \qquad (6.3)$$

with $\theta$ the Sun phase. $A$ to $D$ model the NSL precession and are not needed in the EPSL. CaU 30 h, 600 to 700 windows per CaU per configuration.

### 6.3.5 GRVS zero point

Calibrated every 30 h in each of the 24 configurations (12 CCDs × 2 FoVs) from stars in `AuxGrvs` (pp. 495-496):

$$ZP_\mathrm{spec} = G^\mathrm{ref}_\mathrm{RVS} + 2.5\log(\mathrm{TotFlux}), \qquad ZP_\mathrm{CaU} = \mathrm{Med}(ZP_\mathrm{spec}) \qquad (6.4, 6.5)$$

$$\sigma_{ZP_\mathrm{CaU}} = 0.5\,[P(ZP_\mathrm{spec}, 84.15) - P(ZP_\mathrm{spec}, 15.85)]$$

The $ZP_\mathrm{CaU}$ sequence is trended with second-degree polynomials. The final common zero point is $ZP_\mathrm{grvs} = 21.31847$ (p. 465).

## 6.4 Processing steps

### 6.4.1 SourceInit and 6.4.2 EpochInit

SourceInit selects sources (`external_apparent_grvs` < 18) and potential contaminants, drops unreliable astrometry (AGIS not converged, fewer than five IDU-matched or astrometrically matched observations, duplicates), and attaches auxiliary data (p. 496). EpochInit prepares batches per trending epoch; its one science task is the uniform bias offset, the median of pre-scan bursts (1024 samples every 70 minutes), linearly interpolated downstream (pp. 496-497).

### 6.4.3 Scatter: the background

The background is dominated by solar straylight. Scatter objects are built from VO windows and the borders of faint-star spectra (on-board magnitude > 15, untruncated, AC size 10), after bias, gain and dark correction and rejection of saturated samples, cosmics, defects and nearby contaminants (no RVS window, brighter than target + 2 mag, within about 2500 AL × 20 AC pixels) (p. 497). The median background builds a ScatterMap folded by revolution: one revolution along AL from 8 revolutions of data, typically 600 AL × 40 AC cells, a new set every 48 h. New in DR4: 600 × 28 cells during Galactic Plane Scans and other low-density periods, and a second-order correction (residuals binned in 6 s, stored when > 0.1 electrons pix⁻¹) (p. 498).

![gdr4 doc05 scattermap](../../../assets/images/gdr4_doc05_scattermap.png)
*Fig. 6.6 of the DR4 documentation, p. 498. Straylight ScatterMaps for rows 4 to 7 of strip 16 against solar phase (electrons pixel⁻¹ per 4.4 s). The background repeats with each rotation, which is why folding by revolution works. For a faint star with a few electrons per pixel, the 10-20 electron peaks are larger than the stellar signal.*

### 6.4.4 Calibration

Uses non-blended transits of stars brighter than `external_apparent_grvs` ∼ 10 (pp. 498-500). Steps: bias, saturation flag (above 50 000 ADU; pixels carry 65 535), gain, dark, ScatterMap subtraction (reject total negative flux or background > 100 electrons pixel⁻¹ s⁻¹), flux loss from LSF-AC, defect and contaminant rejection, cosmics, bright-contaminant rejection, optimal 2D-to-1D collapse, cut to 846 to 870 nm, TotFlux, filter response removal, 2nd-degree continuum with $[-3, +10]\sigma$ clipping, emission-line rejection, atmospheric parameters, and calibrator selection:

| Calibration | Stars used | CaU |
|---|---|---|
| Wavelength | `external_apparent_grvs` < 9.3 and 4500 < Teff < 6500 K | 30 h |
| LSF-AC profile and AC peak | 2D windows, `external_apparent_grvs` < 7 | 0.5 h (profile), 30 h (peak in 6.3.4.3) |
| LSF-AL | stars with ground-based spectra, ≤ 10 | 1 h |
| GRVS zero point | stars in `AuxGrvs`, ≤ 10 | 30 h |

*Note: p. 500 gives 0.5 h "for the LSF-AC profile and peak position", while Sect. 6.3.4.3 on p. 495 gives 30 h for the AC peak position. Check p. 495 and p. 500.*

**Bright-contamination test** (p. 500): a target transit is contaminated if

$$|\Delta AL| < 1000\ \mathrm{pixels} \quad \text{and} \quad |\Delta AC| \le 10^{(0.13\,\Delta\mathrm{mag} + 1.3)}\ \mathrm{pixels}, \qquad \Delta\mathrm{mag} = G_\mathrm{RVS}(\mathrm{target}) - G_\mathrm{RVS}(\mathrm{contaminant})$$

with both magnitudes from `external_apparent_grvs`. Worked numbers (my arithmetic): equal magnitudes give $10^{1.3} \approx 20$ pixels; a contaminant 5 mag brighter ($\Delta$mag = +5) gives $10^{1.95} \approx 89$ pixels.

### 6.4.5 FullExtraction

All spectra of all magnitudes, plus VOs and spurious detections (removed only after deblending) (pp. 501-503). Differences from Calibration: calibration results applied, deblending done, rejections less strict, epoch `grvs_mag` computed.

| Step | Rule |
|---|---|
| Saturation | > 50 000 ADU flagged; full well about 190 000 electrons ≈ 336 000 ADU; > 40 saturated samples rejected |
| Background | reject GRVS ≤ 12 with negative total flux; background > 100, or > 40 with uncertainty > 0.4 electrons pixel⁻¹ s⁻¹ |
| Nearby contaminant (no window) | flag `isMissingPointBgContribution` in `ccd_status`; excluded from per-source `grvs_mag` |
| Cosmics | ≥ 100 affected samples rejected |
| Deblending | truncated windows deblended (`isDeblended`, `isReblended`); poor cases rejected via the reciprocal condition number; 3 × 3 boxcar for `external_apparent_grvs` > 14; no deblending of WC0, only flags `WC0BlendedWithWC0`, `WC0BlendedWithWC1` |
| Flux | sum 846-870 nm, flux-loss corrected, divided by 4.4 s, common zero point; CCD fluxes combined into epoch `grvs_flux`, `grvs_mag` |
| Bright contaminant (empirical model) | `ccd_invalid_reason` = 78, excluded from all per-source parameters |
| Normalisation | 2nd-degree continuum for bright stars; median flux for fainter than about 12 or `rv_template_teff` < 3500 K |
| Emission lines, jumps, gradients | flagged or removed |

The deblending algorithm is in [[DPACP-154_Deblending_RVS_Spectra]] and [[RVS slitless spectrum deblending by SVD, noise amplification, and DR4 per-transit flags]]. Deblended transits are excluded from `grvs_mag`, and `WC0BlendedWithWC0` cases from RVs (p. 502).

![gdr4 doc05 deblended epoch rv](../../../assets/images/gdr4_doc05_deblended_epoch_rv.png)
*Fig. 6.22 of the DR4 documentation, p. 526. Accuracy (top) and external precision (bottom) of valid epoch RVs against CU6GB and APOGEE constant stars, deblended (red) versus non-blended (blue). Accuracy agrees; deblended precision is worse by about 20-30 %. There are no red points brighter than about 7 because 2D windows are never deblended.*

The empirical bright-contaminant model adds two conditions to the geometric test above (p. 503): the epoch `grvs_mag` is ≤ 14 and not null, and the epoch is anomalously bright, $G_\mathrm{RVS}(\mathrm{meas.}) - G_\mathrm{RVS}(\mathrm{target}) <$ threshold. The threshold is a cubic in `external_apparent_grvs` on [10, 14] with coefficients $[-1.95851691 \times 10^{-2}, 6.20258334 \times 10^{-1}, -6.62805202, 2.37058799 \times 10^{1}]$, held at −0.1339760 and −1.2579189264 outside.

Budget (p. 503, p. 524): about 27 billion CCD spectra in, about 8 billion removed, about 5.7 billion of those (∼70 %) because deblending failed. About 19 billion were processed successfully, about 26 % of them deblended.

**6.4.5.1 Determine atmospheric parameters.** If no parameters are available: for `external_apparent_grvs` ≤ 12, Pearson correlation against the 28-model restricted library (`rv_atm_param_origin` = 333); for fainter stars, solar defaults (`rv_atm_param_origin` = 0) (pp. 503-504).

### 6.4.6 STAMTA modes

STA produces epoch CCFs, epoch spectra and (bright stars) epoch RVs and vbroad. MTA combines them per source (pp. 504-505).

| Mode | Stars | Products | Note |
|---|---|---|---|
| Bright | `external_apparent_grvs` ≤ 14 | epoch and mean | at ≈ 14 the 3-CCD SNR is about 0.7 and most epoch RVs are spurious |
| NSS | candidate astrometric binaries ≤ 14 | as Bright, plus astrometric-motion correction and LIA | 1 464 816 sources with preliminary orbits; flagged `astrometric_motion_corrected`, epoch bit 54 `hasAstrometricMotionCorrected` in `radial_velocity_status` |
| Faint | > 14 (up to 18 input; on-board limit 16.2, briefly 16.5) | mean RV, mean spectrum, mean GRVS, epoch spectra | at 16 with 32 transits (typical) SNR about 0.6; most mean RVs spurious |

**6.4.7 Combine template.** Per-transit parameters can differ when estimated internally; this step merges them into one set per star, published as `rv_template_teff`, `rv_template_logg`, `rv_template_fe_h` (p. 505).

### 6.4.8 Single-transit analysis (epoch data)

Every RV module finds the extremum of a C-function measuring similarity between spectrum and template (one module actually returns a $\chi^2$). Only single- or double-lined spectra are modelled (p. 505). Emission-line transits (`emission_lines` = true) get no RV or vbroad, only the epoch spectrum. Epoch vbroad comes from RvFou for GRVS < 12 and 3500 ≤ Teff ≤ 14 500 K (p. 506).

#### 6.4.8.1 STA architecture

Bright/NSS chain (Fig. 6.8, p. 507): systematic RV shift (6.4.8.6), GenerateTemplate, normalise template, ReDetermineApHotStars, epoch vbroad (GRVS ≤ 12), TodCorLight then TodCorHeavy for double-lined candidates, epoch RV with the broadened template, Integrator, error correction (6.4.8.7) (pp. 506-508).

- **TodCor** is a 2D cross-correlation (Zucker & Mazeh 1994) followed by $\chi^2$ minimisation. It returns both RVs, the brightness ratio, both vbroad and errors, and applies an F-test between single- and double-lined models. TodCorLight assumes equal spectral type and broadening with a low F-test threshold. Only suspected multiples go to TodCorHeavy, which rejects the single-lined model only at 99.9 % confidence. SB2 orbits: [[Spectroscopic binary models in Gaia DR4, SB1, SB2, trends and composite solutions]].
- **Faint chain** (Fig. 6.9, p. 508): no vbroad, no epoch RV, only a CCF from the combined epoch spectrum.

#### 6.4.8.2 Normalisation and combination

![gdr4 doc05 normalisation flow](../../../assets/images/gdr4_doc05_normalisation_flow.png)
*Fig. 6.10 of the DR4 documentation, p. 509. CCD spectrum normalisation. GRVS ≤ 12 with negative median flux is removed (`ccd_invalid_reason` 24, 25 or 26). Fainter stars get a flux offset (`ccd_status` bit 23). The continuum comes from the template (Normalise-temp, bit 22, Teff > 6500 K), a polynomial (3500-6500 K) or the median flux (Normalise-degraded, bit 24, for cool or low-flux spectra). Follow the "median flux > 30" branches: low-flux spectra always end in degraded normalisation.*

Fluxes and errors are divided by the continuum. The CCD spectra are not released; the three are combined onto 846 to 870 nm, step 0.025 nm, missing values NaN, and the epoch spectrum is renormalised by its median (p. 509, Fig. 6.11 on p. 510).

#### 6.4.8.3 Radial velocity and vbroad

In Bright/NSS the three CCDs keep separate CCFs (they differ slightly in zero point, range and sampling), which are combined on a common velocity grid. In Faint the three spectra are combined first (pp. 509-510).

**vbroad** (GRVS ≤ 12): RvFou loops over a grid of vbroad, convolves the LSF-convolved template with the rotation profile, cross-correlates per CCD and combines. The vbroad that maximises the combined CCF peak is the epoch value. It is called vbroad, not $v\sin i$, because macroturbulence, residual instrumental effects, template mismatch or an undetected secondary also broaden the lines (p. 510). See [[Gaia DR4 GRVS magnitude and vbroad from RVS spectra]].

**Epoch RV** (GRVS ≤ 14): the template is broadened by a default, not by the measured vbroad (not yet validated):

$$v_\mathrm{broad}^\mathrm{default} = \begin{cases} 0\ \mathrm{km\,s^{-1}} & \log T_\mathrm{eff} \le 3.8 \\ \text{linear in } \log T_\mathrm{eff} & 3.8 < \log T_\mathrm{eff} < 3.9 \\ 100\ \mathrm{km\,s^{-1}} & \log T_\mathrm{eff} \ge 3.9 \end{cases}$$

unless ReDetermineApHotStars gave a value. The value used is `rv_template_vsini` (pp. 510-511). In temperature (my arithmetic): $10^{3.8} \approx 6310$ K and $10^{3.9} \approx 7943$ K.

Three methods (David et al. 2014): RvFou (Fourier cross-correlation), RvDir (Pearson correlation), RvMdM (minimum distance). RvDir and RvMdM showed a repeating pattern for faint stars, so only RvFou is used for GRVS > 11. The Integrator stores the median of the three if TodCor did not reject the single-lined model, otherwise the TodCorHeavy pair (p. 511).

#### 6.4.8.4 Generate template

The synthetic spectrum nearest to the star's parameters is chosen by (p. 511):

$$D = \frac{|T_\mathrm{eff} - T_\mathrm{eff}^\mathrm{tpl}|}{100} + \frac{|\log g - \log g^\mathrm{tpl}|}{3} + \frac{|[\mathrm{Fe/H}] - [\mathrm{Fe/H}]^\mathrm{tpl}|}{2} \qquad (6.6)$$

with Teff in K. The weights are ad hoc, chosen to favour Teff. Worked example (my arithmetic): a mismatch of 100 K costs $D = 1$, the same as 3 dex in log g or 2 dex in [Fe/H]. So Teff dominates the choice. It is convolved with the LSF-AL of each CCD (a combined LSF in the Faint run) and resampled to 0.00747 nm. The template extends beyond 846 to 870 nm so it can be shifted over the RVS velocity range of ±1000 km s⁻¹ (p. 512).

#### 6.4.8.5 Flags

`isValid` (set to 0 on a computational failure), `isAmbiguous` (single-CCD RVs inconsistent within errors, usually noise; listed in `radial_velocity_status`), `suspectedMultiple` (TodCorLight prefers two components) (p. 512). An ambiguous epoch can still feed a meaningful method-2 mean RV.

#### 6.4.8.6 Systematic RV correction

A dry run against literature RVs showed an offset depending on time and magnitude (pp. 512-513). First a per-time-bin correction sets the median offset to zero; then a 7-degree polynomial in magnitude (per FoV and CCD row, limited to GRVS 3.5 to 13, held at the border values outside, Fig. 6.13 on p. 514) is applied by shifting the CCD spectra before STA. This removes the offset on the median per GRVS bin, not star by star. The applied value is `rv_systematic_corr`.

![gdr4 doc05 rv offset time](../../../assets/images/gdr4_doc05_rv_offset_time.png)
*Fig. 6.12 of the DR4 documentation, p. 513. Gaia minus ground-based epoch RV against OBMT before correction. Thick red lines are medians per trending epoch, the thin line the global median. TE0 and TE1 sit well above the global median (near 0.2 and 0.12 km s⁻¹, my reading of the plot), TE2 below it, and TE 5D, 6/7A, 9 and 13B also stand out. These are offsets of the size of the bright-star precision, so they had to be removed.*

#### 6.4.8.7 Epoch RV uncertainty correction

STA errors underestimate the epoch scatter (pp. 513-516):

$$\mathrm{RVError}_\mathrm{corr} = \sqrt{A + B(G_\mathrm{RVS})\,\mathrm{RVError}^2} \qquad (6.7)$$

$$z_\mathrm{source} = \mathrm{dispersion}\left[\frac{RV_i - \mathrm{median}(RV)}{\mathrm{RVError}_i}\right], \qquad z_\mathrm{source,GB} = \mathrm{dispersion}\left[\frac{RV_i - RV_\mathrm{GB}}{\sqrt{\mathrm{RVError}_i^2 + \mathrm{RVError}_\mathrm{GB}^2}}\right] \qquad (6.8, 6.9)$$

where dispersion is half the 15.85 to 84.15 percentile range and the $RV_i$ already carry the systematic correction.

> [!math]- Derivation: how A and B are found
> 1. If the errors are right, $(RV_i - \mathrm{median})/\sigma_i$ has unit dispersion, so $z_\mathrm{source} \approx 1$. The half 15.85-84.15 range equals $\sigma$ for a Gaussian, and is robust to a few outliers (my step).
> 2. Suppose the true per-epoch scatter is $\sigma_\mathrm{true}^2 = A + B\,\sigma_\mathrm{raw}^2$: a floor $A$ plus a rescaling $B$ of the internal error (my reading of Eq. 6.7). Then the corrected z-score of a constant star is $z_\mathrm{corr} \approx z\,\sigma_\mathrm{raw}/\sqrt{A + B\sigma_\mathrm{raw}^2}$ (my step).
> 3. For a grid of $A$, find in each magnitude bin the $B$ that makes the median $z_\mathrm{corr} = 1.0$ (p. 515).
> 4. Fit a 5-degree polynomial $B(G_\mathrm{RVS})$ over GRVS 3 to 14. Pick the $A$ that brings the high-quality ground-based $z_\mathrm{GB}$ closest to 1: $A = 0.02$ (units not printed; km² s⁻² if RVError is in km s⁻¹, my reading).
> 5. The polynomial (Eq. 6.10):
> $$B = 7.8146038320653192\times10^{-4}G^5 - 2.8485029136372929\times10^{-2}G^4 + 3.8110718469028160\times10^{-1}G^3 - 2.2406743009303907\,G^2 + 5.3790510926722277\,G - 2.7580932807261211$$
> with $G \equiv G_\mathrm{RVS}$.
> 6. Check: recomputing $z$ with corrected errors gives medians very close to 1.0 for all data and for the high-quality subset (p. 515).

![gdr4 doc05 zscore correction](../../../assets/images/gdr4_doc05_zscore_correction.png)
*Fig. 6.15 of the DR4 documentation, p. 515. Top left: median z-score after a B per magnitude bin. Top right: B against GRVS (black) and the 5-degree fit (red); B rises steeply above GRVS ≈ 12, reaching about 5 at 14. Bottom: z-score after the correction. Blue crosses are the ground-based comparison. The steep B at the faint end means faint epoch errors were inflated by more than a factor 2 (my reading: $\sqrt{B} \approx 2.2$ at B = 5).*

`radial_velocity_error` holds the corrected value, `raw_radial_velocity_error` the original (p. 516).

### 6.4.9 Multi-transit analysis (mean data)

MTA receives epoch RVs, vbroad, CCFs, epoch GRVS and calibrated CCD spectra (p. 516). Transits excluded from the combination: `ccd_invalid_reason` = 71 (duplicated), 76 (double-lined), 77 (emission line), 78 (nearby contamination), 81 (WC0 blended with WC0). Whole sources excluded: `rv_assumed_sb2`, or `fraction_emission_lines` > 0.4 (these still get a mean spectrum, not shifted to rest frame).

The barycentric correction is computed at the individual source position, not at the FoV reference direction, which brings its uncertainty to order 1 cm s⁻¹ (p. 516). Barycentric correction and `rv_systematic_corr` are already applied to all epoch RVs, CCFs and spectra (p. 517). See [[Barycentric velocity correction and flux-weighted exposure time in radial velocity surveys]].

#### 6.4.9.1 `radial_velocity_single`

| `rv_single_method_used` | `external_apparent_grvs` | Method |
|---|---|---|
| 1 | ≤ 11 | median of the epoch RVs; error = uncertainty on the median |
| 2 | 11 to 14 | per-CCD CCFs combined into epoch CCFs, then all combined, RvFou |
| 2 (Faint) | > 14 | epoch CCFs from combined epoch spectra, then combined, RvFou |
| 5 | about 6000 stars | `radial_velocity_scan_angle` promoted |

*Source: p. 517.*

Error calibration against APOGEE DR17 (Katz et al. 2023, Sect. 7): add a floor of 0.112 km s⁻¹ to `raw_rad_vel_single_error`, then multiply by a factor $f$ (pp. 517-518):

$$f(G) = \begin{cases} 1 & G \le 11 \\ 1.3 & 11 < G \le 14 \\ 3.9478\times10^{-3}G^3 + 1.4786\times10^{-1}G^2 - 6.5161\,G + 52.7110 & G > 14 \end{cases}$$

with $G$ = `external_apparent_grvs`, the cubic anchored to 1.3 at 14. The text says the floor "is added"; whether linearly or in quadrature is not stated on p. 517 (check Katz et al. 2023). Check of the anchor (my arithmetic): at $G = 14$, $3.9478\times10^{-3}\cdot2744 + 0.14786\cdot196 - 6.5161\cdot14 + 52.7110 = 10.833 + 28.981 - 91.225 + 52.711 = 1.30$. Good.

![gdr4 doc05 rv error scaling](../../../assets/images/gdr4_doc05_rv_error_scaling.png)
*Fig. 6.17 of the DR4 documentation, p. 518. RV error scaling factor against `external_apparent_grvs`: 1 up to 11, 1.3 from 11 to 14, then the cubic rising above 3 at the faint end. The step at 11 compensates the change of method.*

#### 6.4.9.2 Scan-angle RV

For resolved or partially resolved pairs not flagged SB2, the secondary biases the epoch RVs by an amount that depends on the projected separation along scan, which varies sinusoidally with scan angle (pp. 518-519). Computed for `external_apparent_grvs` ≤ 14 from valid single-star epoch RVs (excluding contamination, duplication, emission):

$$V(\psi) = V_0 + c\cos\psi + s\sin\psi \qquad (6.11)$$

$$\texttt{radial\_velocity\_scan\_angle} = V_0, \quad \texttt{scan\_angle\_signal\_amplitude} = \sqrt{c^2 + s^2}, \quad \texttt{scan\_angle\_signal\_phase} = \mathrm{atan2}(s, c)$$

> [!math]- Derivation: Eq. 6.11 is a linear least-squares fit
> With $a = \sqrt{c^2+s^2}$ and $\phi = \mathrm{atan2}(s,c)$, $c\cos\psi + s\sin\psi = a\cos(\psi - \phi)$, a single sinusoid in scan angle (my step). The model is linear in $(V_0, c, s)$, so with $n$ epochs and weights $w_i = 1/\sigma_i^2$ the solution is $\hat{\mathbf{p}} = (X^T W X)^{-1}X^T W \mathbf{V}$ with rows $X_i = (1, \cos\psi_i, \sin\psi_i)$ (my step). $V_0$ is the RV with the scan-angle-dependent bias averaged out. The significance definition follows Halbwachs et al. (2023, Sect. 2.3.2).

The signal counts as significant if $\vert$`radial_velocity_scan_angle`$\vert < 150$ and either `scan_angle_signal_significance` > 25, or > 15 together with `ipd_frac_multi_peak` > 50 (from `all_source_astrometry`) (p. 519). Then (about 6000 sources) `radial_velocity_single` and its error are copied from the scan-angle values, `rv_single_method_used` = 5, the epoch RVs are set invalid and `rv_single_outlier_probability` = NaN. The method is not robust: outliers and poor sampling make spurious amplitudes. Check the epoch RVs. Link: [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]].

#### 6.4.9.3 LIA: `radial_velocity_sys`

Run in NSS mode on about 1.5 million candidate astrometric binaries (`astrometric_motion_corrected`); results for about 638 966 (`has_systemic_rv`). These stars also keep `radial_velocity_single` (pp. 520-521). Period, eccentricity and phase are fixed from astrometry. For each trial $(v_\mathrm{sys}, K)$ the orbit predicts an RV per epoch, each epoch CCF is sampled at that RV, and the samples are summed. The pair with the largest total correlation wins. Full note: [[Line Integral Analysis, systemic velocity and semi-amplitude from Gaia RVS CCFs with a known astrometric orbit]].

> [!math]- Derivation: the LIA objective
> For a Keplerian orbit with known $P$, $e$, $T_0$ and $\omega$ (my step, standard):
> 1. Mean anomaly $M_j = 2\pi(t_j - T_0)/P$; solve Kepler's equation $E_j - e\sin E_j = M_j$.
> 2. True anomaly $\tan(\nu_j/2) = \sqrt{(1+e)/(1-e)}\tan(E_j/2)$.
> 3. Model RV $v_j(v_\mathrm{sys}, K) = v_\mathrm{sys} + K[\cos(\nu_j + \omega) + e\cos\omega]$.
> 4. LIA maximises $\mathcal{L}(v_\mathrm{sys}, K) = \sum_j C_j\big(v_j(v_\mathrm{sys}, K)\big)$, with $C_j(v)$ the CCF of epoch $j$ (p. 521); `max_line_integral` is the maximum.
>
> The advantage over fitting epoch RVs is that low-SNR epochs whose CCF peak is ambiguous still add correlation at the right velocity. The $\omega$ convention for the primary versus the photocentre: check Bashi et al. (2026). Physics of $K$: [[Keplerian radial velocity and Doppler semi-amplitude]]. Combining $K$ with the astrometric orbit: [[Astrometric and spectroscopic mass functions in Gaia DR4 and how the companion mass follows]].

![gdr4 doc05 lia ccf](../../../assets/images/gdr4_doc05_lia_ccf.png)
*Fig. 6.18 of the DR4 documentation, p. 520. Epoch CCFs stacked by orbital phase (bright = high correlation). The dashed curve is the best RV curve; its offset is $v_\mathrm{sys}$ and its amplitude $K$. Read it as "summing the image along the curve".*

#### 6.4.9.4 Mean spectra

CCD spectra are shifted to rest frame (epoch RVs for `external_apparent_grvs` ≤ 12; `radial_velocity_single` for fainter; no shift for emission-line stars), interpolated onto start λ = 846 nm, Δλ = 0.025 nm, 961 bins, and averaged, excluding saturated, cosmic-ray or poorly deblended samples (pp. 521-523). `flux_error` is the error on the mean (it varies near the edges as fewer CCDs contribute). `rvs_spec_sig_to_noise` = median of `flux[i]/flux_error[i]`. Spectra with artefacts get `has_spikes`.

![gdr4 doc05 rvs spectra types](../../../assets/images/gdr4_doc05_rvs_spectra_types.png)
*Fig. 6.20 of the DR4 documentation, p. 522. RVS spectra of six Hipparcos stars from M6 to B2. M stars: TiO bands (Teff < 3500 K is < 0.5 % of valid RVs). FGK (∼96 %): Ca II triplet plus Fe, Si, Ti lines, hence the best precision. F0: Paschen lines appear and log g mismatch costs precision. Bright hot stars up to Teff ≃ 14 500 K can be valid; the hottest are all invalid.*

#### 6.4.9.5 vbroad

Median of valid epoch values. Excluded epochs: out of range, deblended, algorithm failure, or before the decontamination at OBMT 1317 (water ice on the optics broadened the lines). About 7 million stars with `external_apparent_grvs` ≤ 12 have a value; about 2.6 million are valid (p. 523).

#### 6.4.9.6 GRVS magnitude

$$G_\mathrm{RVS} = \texttt{grvs\_mag} = -2.5\log(\texttt{grvs\_flux}) + ZP_\mathrm{grvs}, \qquad ZP_\mathrm{grvs} = 21.31847$$

`grvs_flux` is the median of epoch fluxes, excluding deblended, contaminated, duplicated and emission-line epochs but keeping negative fluxes (faint stars with over-subtracted background) (p. 523). Not provided for `rv_assumed_sb2`.

> [!math]- Derivation: `grvs_mag_error`
> From $m = -2.5\log_{10}F + ZP$: $dm/dF = -2.5/(F\ln 10)$, so $\sigma_m = \frac{2.5}{\ln 10}\frac{\sigma_F}{F} \approx 1.0857\,\sigma_F/F$ (my step). The documentation then adds a 0.002 mag floor in quadrature (p. 465):
> $$\sigma_{G_\mathrm{RVS}} = \sqrt{\left(\frac{2.5}{\ln 10}\frac{\sigma_F}{F}\right)^2 + 0.002^2}$$
> A 1 % flux error gives 0.0109 mag, so the floor only matters above about SNR 500 (my arithmetic).

`external_apparent_grvs` comes from a transformation of DR3 G and GRP in most cases, otherwise from the on-board magnitude (RP spectra or astrometric images) (p. 524). It drives all magnitude decisions in the pipeline because measured `grvs_mag` is unreliable for faint stars.

## 6.5 Quality assessment and validation

### 6.5.1 Verification

Automated Verification monitors data volumes, window class, blending, invalid counts, bias, total detection noise, barycentric correction, calibrator numbers and trending plots (pp. 524-525). STAMTA is checked against Table 6.12 catalogues and open-cluster RVs.

### 6.5.2 Post-processing and invalidation

Invalid results are published (unlike earlier releases) in `all_source_rvs` and `rvs_epoch_parameters_single`. CCD spectra rejected in FullExtraction are not published but their reason sits in `rvs_transit_description` (pp. 525-526).

#### 6.5.2.1 Per-source counts

| Product | Produced | Valid |
|---|---|---|
| `radial_velocity_single` | 250 019 611 | 84 672 577 (Bright 37 971 446, Faint 46 701 131) |
| `grvs_mag` | 230 201 075 | 130 282 133 |
| `vbroad` | 7 139 909 | 2 594 988 |

*Source: p. 527.*

Of the valid RVs, 96.2 % have `rv_template_teff` in (3500, 6500] K, 3.2 % in (6500, 8500] K, 0.4 % below 3500 K and 0.2 % above 8500 K. No valid RVs for cool and (6500, 8500] K stars fainter than 14 (bit26) or for hot stars fainter than 12 (bit0) (p. 528). Extreme RV candidates at low SNR can be spurious CCF peaks and need ground follow-up. About 40 % of mean spectra have `rvs_spec_sig_to_noise` below 1.

![gdr4 doc05 rv precision](../../../assets/images/gdr4_doc05_rv_precision.png)
*Fig. 6.24 of the DR4 documentation, p. 528. Median `radial_velocity_single_error` against `external_apparent_grvs` by template temperature. FGK stars (green) sit near 0.12 km s⁻¹ at the bright end and rise above 10 km s⁻¹ at GRVS 16. The jump at 11 is the change of method. Hot stars (blue) stop at 12, warm stars (orange) at 14.*

Figure 6.23 (p. 527) shows the median number of transits used: a drop near `external_apparent_grvs` ≈ 7 where 2D windows give way to truncatable 1D windows and spurious detections around bright stars cause deblending failures, recovery above about 9, and a rise at ∼14 because boxcar smoothing during deblending reduces exclusions. Figure 6.25 (p. 529): about 93 % of valid vbroad are for 3500 ≤ `rv_template_teff` < 7500 K, 7 % for 7500 to 14 500 K.

**`rv_invalid_reason`, per source** (Tables 6.17 and 6.18, pp. 530-531). Counts include entries with no value.

| Bit | Name | Bright+NSS (≤ 14) | Faint (> 14) | Criterion |
|---|---|---|---|---|
| 0 | hot star | 686 569 | 3 876 907 | ≤ 12 and `rv_template_teff` > 14 500 K, or > 12 and > 8500 K |
| 2 | suspected sb2 | 34 265 | 0 | `fraction_double_lined` ≥ 0.1 |
| 3 | emission line | 9 561 | 0 | `fraction_emission_lines` > 0.4 + list |
| 5 | faint star | 0 | 123 081 454 | `external_apparent_grvs` > 16 |
| 8 | excessive uncertainty | 54 | 19 443 | error > 1000 km s⁻¹ |
| 9 | invalid ccf | 26 648 | 0 | UMAP |
| 12 | out of range | 0 | 0 | $\lvert v\rvert > 1000$ km s⁻¹ |
| 20 | template mismatch | 1 173 144 | 137 640 | UMAP or `rv_atm_param_origin` = 888 |
| 22 | contamination | 10 424 | 44 505 | list (Katz et al. 2023 method) |
| 23 | outlier probability | 151 004 | 188 819 514 | Bright: = 2, only 3700 ≤ Teff ≤ 6500 K; Faint: > 1 − 0.5 (G − 14) |
| 24 | no rv | 658 745 | 61 569 224 | no value, usually < 2 transits |
| 25 | excessive stddev | 901 | 0 | ≤ 11 and `rv_std_dev` ≥ 577 km s⁻¹ |
| 26 | faint no rv outlier probability | 0 | 20 380 558 | Teff < 3700 K or > 6500 K |
| 27 | no atm params | 77 020 | 15 572 163 | star Teff = 0 |
| 28 | only one transit | 68 | 0 | ≤ 11, one transit left |

> [!math]- Reading the Faint outlier cut (bit 23)
> Invalid if outlier probability $> 1 - 0.5\,(G - 14)$ with $G$ = `external_apparent_grvs` (my arithmetic): at $G = 14$ the threshold is 1 (nothing cut), at 15 it is 0.5, at 16 it is 0 (everything cut, which joins bit 5). So the allowed outlier probability tightens linearly over the faint mode. Table 6.18 names the field "rv outlier probability"; at source level the column is `rv_single_outlier_probability` (check p. 531).

**`grvs_mag_invalid_reason`** (Table 6.19, p. 532):

| Bit | Name | Bright+NSS | Faint | Criterion |
|---|---|---|---|---|
| 1 | too faint star | 0 | 123 081 454 | > 16 |
| 2 | contamination | 10 424 | 44 505 | list |
| 3 | no value | 3 344 607 | 78 701 898 | |
| 4 | too few transits | 945 738 | 38 893 666 | Bright: `grvs_mag` < 13 and nb < 2, or ≥ 13 and nb < 3, or `nb_transits_total` ≤ 5; Faint: nb < 3 or total ≤ 5 |
| 5 | excessive uncertainty | 6 457 | 40 746 | `grvs_mag_error` > 16 mag |
| 6 | out of range | 75 884 | 109 659 294 | `grvs_flux` < MinFlux |

MinFlux is printed as "1024 / 3×`grvs_mag_nb_transits`" in Table 6.19 and as "1024 √3 e⁻/s" for epochs in Table 6.23; the extraction loses the layout. Check pp. 532 and 535 for the exact expression.

**`vbroad_invalid_reason`** (Table 6.20, p. 532): bit0 invalid rv 2 695 037; bit1 too faint (> 11) 37 292 334; bit4 cool star (< 3500 K) 222 647; bit6 too few transits (≤ 5) 34 431 626; bit7 no vbroad 33 520 757; bit8 hot star (> 25 000 K) 18 521. Note that valid vbroad effectively needs `external_apparent_grvs` ≤ 11, although epochs are computed to 12.

#### 6.5.2.2 Epoch counts and invalidation

| Product | Produced | Valid |
|---|---|---|
| single epoch RV | 1 349 351 185 | 695 483 605 |
| epoch `grvs_mag` | 6 075 345 849 | 1 106 415 873 |
| single epoch vbroad | 247 159 539 | 56 289 316 |
| double RV / double vbroad | 787 312 | 777 354 / 575 492 |

*Source: p. 530.* Double-lined values are not post-processed. Epoch spectra are never invalidated; about 83 % have SNR below 1 (p. 532).

Some epoch flags are set during processing (and the epoch is then excluded from MTA), others in post-processing (the epoch was already used in the mean). For `radial_velocity_single`, epochs with bit3 emission line, bit8 contamination, bit15 duplicated transit and bit62 other reasons are discarded; epochs with other flags were used (p. 531).

**Epoch `rv_invalid_reason`** (Table 6.21, p. 533):

| Bit | Name | Count | Criterion | In mean? |
|---|---|---|---|---|
| 1 | hot star | 23 934 986 | as bit0 per source | yes |
| 3 | emission line | 337 417 | `emission_lines`, `fraction_emission_lines` > 0.4, or validation | no |
| 6 | large uncertainty | 27 379 | error > 1000 km s⁻¹ | yes |
| 8 | contamination | 5 220 682 | `ccd_invalid_reason` 78 or 81 | no |
| 9 | outlier probability | 631 230 761 | `rv_outlier_probability` = 2, or ≥ 7.0 − 0.5 G, or `rv_outlier_condition` ≥ 0.76 | yes |
| 10 | scan angle signal | 158 866 | method 5 | yes |
| 11 | no rv | 88 111 273 | | |
| 12 | excessive stddev | 3 705 320 | `rv_std_dev` ≥ 577 km s⁻¹ | yes |
| 13 | template mismatch | 22 821 286 | UMAP or origin 888 | yes |
| 14 | method discrepancy | 20 995 | two methods differ > 200 km s⁻¹, ≤ 11 | yes |
| 15 | duplicated transit | 229 633 | `ccd_invalid_reason` 71 | no |
| 16 | only one transit | 2 739 230 | | yes |
| 17 | no atm params | 395 | | yes |
| 62 | other reasons | 139 491 | `rv_assumed_sb2` | no |

Bit 9 is the big one. Threshold (my arithmetic): $7.0 - 0.5\,G$ is 1.5 at G = 11, 1.0 at 12, 0.5 at 13 and 0 at 14, so above about 12 the cut tightens fast and at 14 every epoch RV fails it. This is how the "most epoch RVs at 14 are spurious" statement is implemented.

**Epoch vbroad** (Table 6.22, p. 534): the largest flags are bit1 star too faint (> 11, 1 338 673 657), bit8 no vbroad (1 190 305 209), bit0 invalid rv (741 981 143) and bit4 deblended (398 518 424). Not used in the mean: bit2 below 4.5 km s⁻¹, bit4 deblended, bit5 before the decontamination at OBMT 1317, bit15 other.

**Epoch `grvs_invalid_reason`** (Table 6.23, p. 535): bit2 deblended, bit3 contamination and bit8 duplicated epochs are not used in the mean `grvs_mag`. Faint epochs fail mostly on bit1 too faint (> 14.4, 4 934 205 910) and bit7 outside range (4 539 736 816). **Bit9 unreliable interval** marks revolutions [5853, 5905] and [5496, 5576] for `external_apparent_grvs` > 10 (48 462 707 Bright+NSS, 129 522 657 Faint epochs).

#### 6.5.2.3 `rv_renormalised_gof`

Meant to flag RV-variable stars: about N(0, 1) for constant stars, large positive (typically > 4) for variables. Computed only for 5.5 ≤ `external_apparent_grvs` ≤ 12 and `rv_template_teff` < 14 500 K (pp. 533-534). Stages:

1. In MTA, the unit weight error of the epoch RVs about their median:
$$\mathrm{UWE} = \sqrt{\frac{1}{n-1}\sum_j\left(\frac{V_j - \bar V}{\epsilon_j}\right)^2}$$
with $n$ = `rv_nb_transits`, $V_j$ and $\epsilon_j$ the epoch `radial_velocity` and `radial_velocity_error`, $\bar V$ = `rv_median`. Stored as `rv_uwe`.
2. A calibration map of the UWE mode from about 6.7 million well-behaved stars, in 45 Teff bins of 250 K (2875 to 14125 K) and 13 GRVS bins of 0.5 mag (5.5 to 12.0), 585 cells, the four brightest bins (GRVS < 7.5) merged, poor cells set to NaN.
3. RUWE = `rv_uwe` / map mode, then
$$\texttt{rv\_renormalised\_gof} = \sqrt{4.5\,(n-1)}\left(\mathrm{RUWE}^{2/3} + \frac{2}{9(n-1)} - 1\right)$$

> [!math]- Derivation: this is the Wilson-Hilferty transform
> (My identification and steps.) If the epoch residuals are Gaussian with correct errors, $\chi^2 = (n-1)\,\mathrm{RUWE}^2$ follows $\chi^2_\nu$ with $\nu = n - 1$. Wilson and Hilferty showed that $(\chi^2/\nu)^{1/3}$ is close to normal with mean $1 - \frac{2}{9\nu}$ and variance $\frac{2}{9\nu}$. Standardise:
> $$z = \frac{(\chi^2/\nu)^{1/3} - (1 - \frac{2}{9\nu})}{\sqrt{2/(9\nu)}} = \sqrt{\frac{9\nu}{2}}\left(\mathrm{RUWE}^{2/3} + \frac{2}{9\nu} - 1\right)$$
> since $(\chi^2/\nu)^{1/3} = \mathrm{RUWE}^{2/3}$ and $\sqrt{9\nu/2} = \sqrt{4.5\,\nu}$. This is exactly the documentation's formula. Dividing by the map mode first makes "RUWE = 1" mean "typical for this Teff and magnitude", absorbing remaining error misestimates. Same idea as the astrometric statistic in [[Gaia DR4 ruwe is a rescaled unit weight error, and why it differs from DR3 ruwe]]. More in [[rv_renormalised_gof is a Wilson-Hilferty normal score of the radial velocity unit weight error]].

Validation against constant-star catalogues and known variables (SB1, SB2, Cepheids, RR Lyrae): `rv_renormalised_gof` > 4 corresponds to a variability probability of ≳ 99 %. Unreliable (overestimated) regions: cool stars (`rv_template_teff` ≲ 3625 K), faint hot stars (≳ 11 875 K with `external_apparent_grvs` > 11), and bright hot stars, partly due to the merged bins below 7.5 (p. 534).

![gdr4 doc05 uwe map](../../../assets/images/gdr4_doc05_uwe_map.png)
*Fig. 6.27 of the DR4 documentation, p. 536. Mode of the epoch RV UWE in (template Teff, GRVS) cells. Blue (UWE < 1) means epoch errors are overestimated, red (> 1) underestimated. FGK stars at GRVS 9-11 sit near 0.9-1.0; hot stars above 8000 K and the cool edge are red. Without this map, hot stars would all look RV-variable.*

## Comparison with DR3

| Aspect | DR3 | DR4 | Source |
|---|---|---|---|
| Baseline | 34 months | 66 months | p. 462 |
| RVs | 34 million to GRVS 14 | 84.7 million valid of 250 million, to G ≈ 17 | pp. 462-463, 527 |
| Invalid results | not published | published with reasons | p. 525 |
| Epoch products | not published | all epoch RVs, vbroad, GRVS, spectra | p. 463 |
| CCD spectra processed | 2.8 billion | about 27 billion | p. 477 |
| Faint processing | stops at 14 | Faint mode beyond 14 | p. 477 |
| Outlier detection | | random forest on CCF shape | p. 478 |
| Astrometric binaries | | motion correction and LIA | pp. 478-479 |
| Wavelength calibration | per CCD | three CCDs together, pivoted field angles, optimised breakpoints | p. 479 |
| Background | first order | second order; low-density ScatterMaps | p. 498 |
| Contaminants | deblending + point-background flag | plus empirical bright-contaminant model with invalidation | p. 479 |
| CCD defects | 66 (70 minus 4, my arithmetic) | 70 (4 new) | p. 490 |
| Consolidation in `gaia_source` | no | RV/vbroad may come from NSS or Variability | p. 464 |

## Using it

All blocks are untested. Table and column names are as printed in the chapter. Prefix tables with the DR4 archive schema shown in the Archive (not printed in this chapter, check [[14_Gaia_ESA_Archive_and_Performance_Verification]]). `source_id` is the standard Gaia key; the chapter refers to it on p. 486 but it is not listed in Tables 6.1 to 6.9.

**1. Bright FGK stars with valid RVs that look RV-variable** (candidate hosts with stellar or brown dwarf companions):

```sql
-- untested
SELECT source_id, radial_velocity, radial_velocity_error, rv_nb_transits,
       rv_renormalised_gof, rv_single_outlier_probability, radial_velocity_origin
FROM gaia_source
WHERE radial_velocity IS NOT NULL
  AND external_apparent_grvs BETWEEN 5.5 AND 12   -- range where rv_renormalised_gof exists
  AND rv_renormalised_gof > 4                     -- >~99 % variability probability (p. 534)
```

Avoid the problem regions (template Teff ≲ 3625 K, hot stars) by joining `all_source_rvs` and cutting on `rv_template_teff`.

**2. Recover invalid RVs and inspect why** (completeness over purity):

```sql
-- untested
SELECT source_id, radial_velocity_single, radial_velocity_single_error,
       rv_single_method_used, rv_invalid_reason, rv_template_teff,
       rv_atm_param_origin, rv_expected_sig_to_noise, rvs_spec_sig_to_noise
FROM all_source_rvs
WHERE radial_velocity_single_is_valid = 'false'
  AND external_apparent_grvs <= 14
```

The encoding of `rv_invalid_reason` (bit mask or string) is in the data model chapter ([[15_Datamodel_Key_Tables]]); check before filtering on bits. `rv_atm_param_origin` = 0 means solar default parameters (p. 504), a template-mismatch warning.

**3. LIA orbits next to the single-star RV**:

```sql
-- untested
SELECT a.source_id, a.radial_velocity_single, a.radial_velocity_sys,
       o.center_of_mass_velocity, o.semi_amplitude_primary, o.semi_amplitude_primary_error,
       o.period, o.eccentricity, o.max_line_integral
FROM all_source_rvs AS a
JOIN rvs_two_body_orbit AS o ON o.source_id = a.source_id
WHERE a.has_systemic_rv = 'true'
```

Then check whether the source also has an entry in `nss_two_body_orbit`; if not, the preliminary astrometric orbit was not confirmed (p. 504).

**4. Reproduce the epoch error inflation** (sanity check on downloaded epoch data):

```python
# untested: epoch rows from rvs_epoch_parameters_single (DataLink), G from all_source_rvs
import numpy as np

B_COEF = [7.8146038320653192e-04, -2.8485029136372929e-02, 3.8110718469028160e-01,
          -2.2406743009303907e+00, 5.3790510926722277e+00, -2.7580932807261211e+00]  # Eq. 6.10

def corrected_error(raw_err, grvs, A=0.02):
    g = np.clip(grvs, 3, 14)   # shortcut: fit range of B is GRVS 3-14 (p. 515); clipping outside is my choice
    return np.sqrt(A + np.polyval(B_COEF, g) * raw_err**2)

# compare with the published column:
# np.allclose(corrected_error(ep["raw_radial_velocity_error"], G), ep["radial_velocity_error"], rtol=1e-3)
```

Which magnitude enters $B$ (`external_apparent_grvs` or the epoch `grvs_mag`) is not stated on p. 515, so a mismatch here is informative: check.

**5. Recompute `rv_renormalised_gof` from the epochs** (needs the map mode, not published here, so this gives the un-mapped version):

```python
# untested
import numpy as np

def renorm_gof(v, err, v_median, uwe_mode=1.0):
    n = len(v)
    uwe = np.sqrt(np.sum(((v - v_median) / err) ** 2) / (n - 1))   # equals rv_uwe
    ruwe = uwe / uwe_mode
    nu = n - 1
    return np.sqrt(4.5 * nu) * (ruwe ** (2 / 3) + 2 / (9 * nu) - 1)

# v = ep["radial_velocity"], err = ep["radial_velocity_error"], v_median = row["rv_median"]
# use only epochs that MTA used (see 6.5.2.2: drop bits 3, 8, 15, 62)
```

## Caveats

Every known issue the chapter lists:

1. About two thirds of the ≈ 250 million RVs are invalid; `gaia_source` holds only valid values, `all_source_rvs` holds all (p. 463).
2. At `external_apparent_grvs` ≈ 14 the epoch SNR is about 0.7 and most epoch RVs are spurious; at 16 with 32 transits the mean SNR is about 0.6 and most mean RVs are spurious (pp. 504-505).
3. No valid RVs for hot stars fainter than 12, nor for cool or (6500, 8500] K stars fainter than 14 (p. 528). All hot-star RVs above 14 500 K (≤ 12) or 8500 K (> 12) are invalid (p. 488).
4. About 15 % of stars use solar default parameters; wrong parameters cause template mismatch in every transit and possibly spurious RVs (pp. 480, 487).
5. AGIS and OGA3 systematics can bias a few epoch RVs through the wavelength calibration (p. 480).
6. `rv_systematic_corr` corrects the median offset per magnitude bin, not each star (p. 513).
7. Epoch errors were inflated empirically; `raw_radial_velocity_error` is the uncorrected value (p. 516). Per-source errors carry a 0.112 km s⁻¹ floor and a factor 1, 1.3 or a cubic (pp. 517-518).
8. A discontinuity in precision at `external_apparent_grvs` = 11 from the change of method (p. 528).
9. Deblended epoch RVs: same accuracy, about 20-30 % worse precision (p. 526). 2D windows are never deblended; WC0-WC0 blends are excluded from RVs (p. 502).
10. The scan-angle method is not robust; verify large amplitudes or significances with the epoch RVs (p. 519).
11. Many `rvs_two_body_orbit` entries come from preliminary astrometric orbits not confirmed by the final NSS run (pp. 470, 504, 521).
12. Only about one third of `rv_assumed_sb2` stars are confirmed by NSS; SB2 stars have no mean parameters or mean spectrum (pp. 465, 471).
13. Emission-line stars (`fraction_emission_lines` > 0.4) have no mean parameters; their mean spectrum is not shifted to rest frame (p. 516).
14. In `gaia_source` some RVs and vbroad come from NSS or Variability after consolidation; check `radial_velocity_origin` and `vbroad_origin` (p. 464).
15. vbroad mixes $v\sin i$, macroturbulence, LSF residuals, template mismatch and possible unseen companions; pre-decontamination epochs were broadened by ice and are excluded (pp. 465, 510, 523).
16. `grvs_flux` can be negative for faint stars; epoch GRVS in revolutions [5853, 5905] and [5496, 5576] is unreliable for `external_apparent_grvs` > 10 (pp. 523, 535).
17. Mean and epoch spectra are never invalidated; about 40 % of mean spectra and about 83 % of epoch spectra have SNR < 1 (pp. 528, 532).
18. `rv_renormalised_gof` is overestimated for cool stars, faint hot stars and bright hot stars, and exists only for 5.5 to 12 (p. 534).
19. Extreme RVs at low SNR may be spurious CCF peaks and need follow-up (p. 528).
20. Some trending-epoch breakpoints come from OGA3 basic-angle jumps and may change in DR5 (p. 480).

## Thesis angle

- **What the RVS can and cannot see.** The best per-source precision is about 0.12 km s⁻¹ for bright FGK stars (Fig. 6.24) and the error floor is 0.112 km s⁻¹. Planetary semi-amplitudes are of order tens of m s⁻¹ (see [[Keplerian radial velocity and Doppler semi-amplitude]], [[Photon-limited radial velocity precision, pixels, number of lines, signal to noise and resolution]]), so Gaia RVS cannot detect planets. It can reject stellar or brown dwarf impostors: an astrometric "planet" around a star with `rv_renormalised_gof` > 4 or a large `rv_amplitude_robust` is suspicious.
- **Selection for host vetting.** Use `external_apparent_grvs` ≤ 12 (epoch RVs, vbroad, `rv_renormalised_gof`), `rv_template_teff` between 3700 and 6500 K (where the outlier probability is calibrated), `radial_velocity_single_is_valid` = true, and check `rv_nb_transits`, `rv_atm_param_origin` ≠ 0, `rv_nb_deblended_transits`, `astrometric_motion_corrected`.
- **Astrometric binaries.** For an NSS orbital solution, `semi_amplitude_primary` from LIA plus the astrometric orbit gives a spectroscopic mass function and so constraints on the companion mass ([[Astrometric and spectroscopic mass functions in Gaia DR4 and how the companion mass follows]], [[Combined astrometric and spectroscopic orbits in Gaia DR4, AstroSpectroSB1 compatibility and acceptance cuts]]). Only use LIA results whose orbit survived into `nss_two_body_orbit`.
- **Perspective acceleration.** Nearby high-RV stars need the RV for the secular change in proper motion ([[Standard model of stellar motion, the five astrometric parameters, Roemer delay and perspective acceleration]]). Use `radial_velocity` from `gaia_source` and its error.

## Points to remember

- `gaia_source` has only valid RVS values; `all_source_rvs` has everything, with `rv_invalid_reason`. About 84.7 million of 250 million RVs are valid.
- `external_apparent_grvs` (from photometry), not `grvs_mag`, drives every pipeline decision: epoch RV ≤ 14, epoch vbroad ≤ 12, method switch at 11 and 14, Faint mode > 14, input limit 18.
- Wavelength calibration is a self-calibration on field angles (Eq. 6.1); ground-based standard stars fix the zero point; 26 trending epochs split the mission at breakpoints.
- Templates come from 6639 synthetic spectra chosen by Eq. 6.6, which weights Teff most; wrong or default parameters cause template mismatch (bit 20).
- Epoch RVs: median of RvFou, RvDir, RvMdM (only RvFou above 11), corrected for a time and magnitude offset (`rv_systematic_corr`), errors inflated as $\sqrt{0.02 + B(G)\sigma^2}$.
- Mean RV: median of epochs (≤ 11), combined CCFs (> 11), scan-angle value for about 6000 stars; error floor 0.112 km s⁻¹ and factor 1, 1.3 or a cubic.
- LIA fits $v_\mathrm{sys}$ and $K$ by summing epoch CCFs along the orbit from a preliminary astrometric solution; about 638 966 results, not all confirmed by final NSS.
- `rv_renormalised_gof` is a Wilson-Hilferty normal score of the renormalised RV UWE; > 4 means ≳ 99 % variable; only for 5.5 to 12.
- Deblending costs 20-30 % in epoch RV precision but not accuracy; about 70 % of the 8 billion rejected CCD spectra failed deblending.
- Mean and epoch spectra are never invalidated: use `rvs_spec_sig_to_noise`, `expected_sig_to_noise`, `is_contaminated`.
- vbroad is not $v\sin i$; valid for about 2.6 million stars, effectively ≤ 11.
- $G_\mathrm{RVS} = -2.5\log(\texttt{grvs\_flux}) + 21.31847$, error from flux plus 0.002 mag floor in quadrature.
- Treat DR4 RVs as independent of DR3.

## Questions to check yourself

1. Why do faint RVS stars need the full mission to get a radial velocity, and what SNR does a single transit at GRVS 13.5 have?
2. Write Eq. 6.1. Why can the calibration not determine its own zero point?
3. Which three methods give `radial_velocity_single`, and at which `external_apparent_grvs` do they switch?
4. Write the epoch RV error correction and explain how the z-score fixes $B$ and how $A$ was chosen.
5. What does the template selection distance Eq. 6.6 weight most, and what is the consequence for faint stars with default parameters?
6. What does LIA need as input, what does it maximise, and what two quantities does it return?
7. When is a scan-angle signal declared significant, and what happens to the epoch RVs then?
8. Show that `rv_renormalised_gof` is a Wilson-Hilferty transform. For which stars is it unreliable?
9. Which epoch invalid reasons exclude a transit from the mean RV, and which do not?
10. Why are mean and epoch spectra published without an invalid flag, and what replaces it?
11. Which temperature groups have no valid RVs beyond GRVS 12 or 14, and why?
12. Can Gaia RVS detect a hot Jupiter? What can it do for an astrometric planet candidate?

> [!example]- Answers
> 1. Light is spread over about 1000 pixels and each CCD exposure is fixed at 4.4 s, so SNR per transit is low; only many transits combined give an RV. A single transit at ∼13.5 has SNR ∼ 1 (p. 462, p. 476).
> 2. $\lambda_\mathrm{rest}(1 + V^{(s)}/c) = C_{00} + C_{10}\eta + C_{20}\eta^2 + C_{01}\zeta + C_{11}\eta\zeta$. A shift of $C_{00}$ is equivalent to a common shift of the calibrators' RVs; standard stars with ground-based RVs break it (pp. 492-493).
> 3. Median of epoch RVs (≤ 11, method 1); combination of epoch CCFs with RvFou (11 to 14 from per-CCD CCFs, > 14 from combined epoch spectra, method 2); scan-angle RV for about 6000 stars (method 5) (p. 517).
> 4. $\sqrt{A + B\sigma^2}$. For each $A$ on a grid and each magnitude bin, $B$ is set so the median z-score (robust dispersion of normalised residuals about the median) is 1; $B(G)$ is fitted with a 5-degree polynomial on 3 to 14; $A = 0.02$ makes the high-quality ground-based z-score closest to 1 (pp. 513-515).
> 5. Teff (100 K counts as much as 3 dex in log g or 2 dex in [Fe/H]). Faint stars without parameters get Teff 5500 K, log g 4.5, [Fe/H] 0, so cool or hot faint stars risk template mismatch (p. 511, p. 504).
> 6. Period, eccentricity and phase from a preliminary astrometric orbit plus the epoch CCFs. It maximises the sum of CCF values sampled at the predicted RVs over a $(v_\mathrm{sys}, K)$ grid. It returns $v_\mathrm{sys}$ and $K$ (pp. 520-521).
> 7. $\lvert V_0\rvert < 150$ and significance > 25, or > 15 with `ipd_frac_multi_peak` > 50. The scan-angle RV becomes the source RV (method 5), the epoch RVs are set invalid and the outlier probability is NaN (p. 519).
> 8. With $\chi^2 = \nu\,\mathrm{RUWE}^2$, $(\chi^2/\nu)^{1/3}$ is near normal with mean $1 - 2/(9\nu)$ and variance $2/(9\nu)$; standardising gives the formula. Unreliable for template Teff ≲ 3625 K, faint hot stars (≳ 11 875 K, > 11) and bright hot stars (p. 534).
> 9. Excluded: bit3 emission line, bit8 contamination, bit15 duplicated, bit62 other (SB2). Used: all others, since they were set in post-processing (p. 531).
> 10. No post-processing is applied to spectra; quality is carried by `rvs_spec_sig_to_noise` (mean), `expected_sig_to_noise` and `is_contaminated` (epoch); about 40 % and 83 % have SNR < 1 (p. 528, pp. 531-532).
> 11. Hot stars (> 8500 K) beyond 12 (bit0); cool (< 3500 K) and (6500, 8500] K stars beyond 14 (bit26, the Faint outlier probability is only calibrated for 3700 to 6500 K). Few lines and template mismatch make their CCFs unreliable (p. 528, p. 531).
> 12. No: the best errors are about 0.12 km s⁻¹ with a 0.112 km s⁻¹ floor, above typical planetary K. It can flag stellar or brown dwarf companions through `rv_renormalised_gof`, epoch RVs and LIA $K$ (p. 517, p. 528).

## Linked References

- Papers: [[DPACP-241_RVS_Products]], [[DPACP-240_Epoch_Spectra_and_Radial_Velocities]], [[DPACP-243_Statistical_Parameters_RV_Vbroad_Grvs]], [[DPACP-154_Deblending_RVS_Spectra]], [[DPACP-270_Single-Lined_Spectroscopic_Binaries_and_Multiple_Systems]], [[DPACP-239_Emission-Line_Stars]], [[DPACP-216_Astrometric_Binaries]]
- Chapters: [[03_Astrometric_Processing_AGIS]], [[04_Photometric_Processing_G_BP_RP]], [[07_Non-Single_Stars]], [[11_Astrophysical_Parameters_Apsis]], [[13_Catalogue_Consolidation_Validation_and_Crossmatch]], [[15_Datamodel_Key_Tables]]
- Zettels (others are linked inline): [[Gaia RVS wavelength calibration is a self-calibration on field angles with standard stars fixing the zero point]], [[rv_renormalised_gof is a Wilson-Hilferty normal score of the radial velocity unit weight error]], [[Stellar velocity from Doppler shift]], [[What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging]], [[Astrometric exoplanet detection and Gaia astrometry]]
- [[Gaia_DR4_MOC]]
