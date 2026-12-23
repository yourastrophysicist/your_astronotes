---
layout: "default"
title: "15_Datamodel_Key_Tables"
---
# 15_Datamodel_Key_Tables

Gaia DR4 documentation, release 1.0 (ESA/DPAC, 2026), Part V, chapter 25 (Datamodel description).
Reference index [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read: the complete chapter 25 TOC and table-level descriptions across all 19 groups (doc p. 1644 to p. 2729), and column-by-column schemas for `gaia_source` (pp. 1645-1680), `all_source_flags` (pp. 1712-1718), `all_source_rvs` (pp. 1745-1780), `epoch_astrometry` (pp. 1783-1799), `bright_source_astrometry` (pp. 2059-2070), `dr3_neighbourhood` (pp. 2087-2088), all core NSS tables (`nss_acceleration_astro` + `_supp`, `nss_epoch_flags`, `nss_masses` + `_supp`, `nss_multiple_orbits` + `_supp`, `nss_multiplicity`, `nss_non_linear_spectro`, `nss_resolved_pair` + `_supp`, `nss_two_body_orbit` + `_supp`, `nss_vim_fl`, pp. 2179-2286), exoplanet PV tables (`gaia_exoplanet_candidates`, `nss_orbital_alternative_validation_criteria_k1_a0`, `_k1_a23`, `_k2_a0`, `rv_combined_orbital_solutions`, `rv_constrained_multiple_systems`, `rv_constrained_single_systems`, pp. 2309-2310, 2370-2427), RVS spectroscopy tables (`rvs_epoch_parameters_double`, `rvs_epoch_parameters_single`, `rvs_epoch_spectrum`, `rvs_mean_spectrum`, `rvs_transit_description`, `rvs_two_body_orbit`, pp. 2518-2558), and core/exoplanet variability tables (`vari_classifier_result`, `vari_compact_companion`, `vari_eclipsing_binary`, `vari_epoch_flags`, `vari_planetary_transit`, `vari_rad_vel_statistics`, `vari_summary`, pp. 2607-2724). All column names are exact (underscores restored from the PDF text layer). Page links are PDF pages (printed page + 8). Chapter 25 contains schema listings only (no figures).

## Why this matters
Chapter 25 spans 1 086 pages and documents every TAP table and DataLink product in Gaia DR4. Rather than reading it cover to cover, this note gives the complete table-level directory of all 19 groups and then breaks down column by column the exact schemas, types, units, flags, and caveats for the **astrometry, NSS, exoplanet, RVS, and variability** tables needed for an exoplanet and astrometry thesis.

## 1. Complete table-level directory of Gaia DR4 (Chapter 25, pp. 1644-2729)
All TAP table names take the `gaiadr4.` prefix in ADQL; column data types are Java types (`byte`, `short`, `int`, `long`, `float`, `double`, `boolean`, `string`, plus fixed/variable arrays). DataLink products are served through the Massive Data service in either `DATAMODEL_STANDARD` (IVOA-compliant) or `DATAMODEL_GAIA` (DPAC-internal, documented in Chapter 25) (p. 1644, p. 2193). See [[Gaia ESA Archive access in DR4, TAP and ADQL for tables, DataLink for epoch products and bulk Parquet download]].

| Sec | Group | Tables (TAP unless marked `[DL]` for DataLink) and table-level role |
|---|---|---|
| 25.1 | Main source catalogue (p. 1645) | `gaia_source` (consolidated main catalogue, ~2.0B sources); `spurious_signal` (scan-angle harmonic statistics to detect spurious signals, p. 1681) |
| 25.2 | All-source catalogues (p. 1691) | `all_source_astrometry` (AGIS astrometry for nearly all sources); `all_source_flags` (product/DataLink availability flags, p. 1712); `all_source_match` (cross-match of main superset with SEA and CF, p. 1719); `all_source_photometry` ($G$/BP/RP photometry for all sources, p. 1722); `all_source_rvs` (RVS mean RV, `vbroad`, $G_\mathrm{RVS}$, RV stats, p. 1745); `crowded_field_source_environment_match` (CF-to-SEA matches, p. 1781) |
| 25.3 | Astrometry `[DL]` (p. 1783) | `epoch_astrometry` `[DL: EPOCH_ASTROMETRY]` (per-transit CCD local-plane astrometry, ~129.6B rows); `epoch_image` `[DL]` (SM and AF window images, p. 1800) |
| 25.4 | Astrophysical parameters (p. 1817) | `ap_chem` (GSP-Spec abundances); `ap_class` (DSC, OA, UCA Gaia-only classes, p. 1851); `ap_class_ir` (DSC Gaia+IR classes, p. 1859); `ap_emission` (ESP-CS/ESP-ELS, p. 1864); `ap_hot` (ESP-HS, p. 1876); `ap_rvs` (GSP-Spec + FLAME from mean RVS, p. 1883); `ap_rvs_epoch` (epoch GSP-Spec for RR Lyrae/Cepheids, p. 1909); `ap_xp` (GSP-Phot, FLAME, ESP-UCD/ELS from mean XP, p. 1937); `ap_xp_epoch` (epoch ESP-UCD, p. 1960); `ap_xp_supp` (3-library GSP-Phot, p. 1963); `interstellar_medium_params` & `interstellar_medium_spectra` (DIB-Spec, pp. 2001-2007); `mcmc_samples_gsp_phot` `[DL]` (p. 2009); `oa_neuron_information` & `oa_neuron_xp_spectra` (pp. 2014-2025); `total_galactic_extinction_map` & `_opt` (pp. 2027-2029); `training_sources_dsc` & `training_sources_uca_oa` (pp. 2031-2032); `uca_neuron_information` & `uca_neuron_xp_spectra` (pp. 2033-2038) |
| 25.5 | Auxiliary (p. 2040) | `bam_observation` (Basic-Angle Monitor interferometer); `commanded_scan_law` (66-month scanning law, p. 2042); `gaia_gap` (excluded processing intervals, p. 2045); `gbot_observation` (ground-based Gaia orbit tracking, p. 2048); `onboard_detection_af_xp` & `onboard_detection_rvs` (ASD7 object logs, pp. 2050-2055) |
| 25.6 | Bright stars (p. 2059) | `bright_source_astrometry` (48 of 50 brightest stars from special SIF mode); `bright_source_epoch_astrometry` `[DL]` (49 of 51 brightest stars, p. 2071) |
| 25.7 | Cross-match (p. 2087) | `dr3_neighbourhood` (DR4-to-E/DR3 proximity links within 2 arcsec, 2.45B rows) |
| 25.8 | Crowded fields (p. 2090) | `crowded_field_coverage_map` (HEALPix scan counts); `crowded_field_epoch_astrometry` `[DL]` (p. 2092); `crowded_field_epoch_photometry` `[DL]` (SM $G$-band lightcurves, p. 2104); `crowded_field_image` `[DL]` (calibrated SIF FITS, p. 2107); `crowded_field_image_summary` (p. 2111); `crowded_field_source` (p. 2114) |
| 25.9 | Extragalactic (p. 2129) | `galaxy_candidates` & `galaxy_morphology_input_list` (pp. 2129-2140); `qso_candidates` & `qso_morphology_input_list` (pp. 2165-2177); `grav_lens_combination`, `_component`, `_input_list`, `_observation`, `_outlier`, `_redshift`, `grav_lens_xp_mean_spectrum` `[DL]` (pp. 2141-2161) |
| 25.10 | Non-single stars (p. 2179) | `nss_acceleration_astro` (+ `_supp`); `nss_epoch_flags` `[DL: EPOCH_FLAGS_NSS]`; `nss_masses` (+ `_supp`); `nss_multiple_orbits` (+ `_supp`); `nss_multiplicity`; `nss_non_linear_spectro`; `nss_resolved_pair` (+ `_supp`); `nss_two_body_orbit` (+ `_supp`); `nss_vim_fl`; `optical_pair` (chance alignments) |
| 25.11 | Performance verification (p. 2288) | `gaia_exoplanet_candidates` (p. 2309); `nss_orbital_alternative_validation_criteria_k1_a0`, `_k1_a23`, `_k2_a0` (pp. 2370-2380); `rv_combined_orbital_solutions`, `rv_constrained_multiple_systems`, `rv_constrained_single_systems` (pp. 2391-2427); `bh_two_body_orbit` (dormant BHs, p. 2295); `nearest_stars_dynamics` (359 stars $< 10$ pc, p. 2354); `gbms`, `gbms_multiples`, `gbms_selection_function` (bottom of MS, pp. 2311-2321); `lmc_smc_members` & `m31_m33_members` (pp. 2322-2353); `resolved_pair_orbit` (p. 2384); `asteroid_family_proper_elements`, `astrometric_satellite_detections`, `astrometric_satellite_phys_model`, `onboard_sso_af_detection` (pp. 2288-2294, 2381) |
| 25.12 | Photometry (p. 2428) | `epoch_photometry` `[DL: EPOCH_PHOTOMETRY]` (FoV $G$/BP/RP lightcurves); `epoch_photometry_ccd` `[DL]` (SM+AF CCD $G$ lightcurves, p. 2436); `synthetic_photometry_gspc` (standardized synthetic photometry from XP, p. 2446) |
| 25.13 | Reference frame (p. 2454) | `frame_rotator_source` (input QSOs for CRF4); `gaia_crf4` (defining table with `in_crf4`, p. 2456); `gaia_crf4_external_names` (external QSO cross-matches, p. 2458) |
| 25.14 | Science alerts (p. 2459) | `alerts_mixedin_sourceids`; `science_alerts` (photometric alerts 2014-2020, p. 2460); `sso_alerts` (Gaia-FUN-SSO asteroid alerts, p. 2462) |
| 25.15 | Simulation (p. 2464) | `gaia_source_simulation` (GOG observed-error simulation); `gum_galaxy`, `gum_mw`, `gum_qso`, `gum_sn` (GUMS true intrinsic catalogues, pp. 2469-2484) |
| 25.16 | Solar System (p. 2485) | `sso_observation` (per-CCD astrometry + transit $G$/BP/RP); `sso_reflectance_spectrum` (16-band mean spectra, p. 2494); `sso_source` (identities, orbits, shapes, taxonomy, p. 2496); `sso_xp_epoch_spectrum` `[DL]` (p. 2503) |
| 25.17 | Source environment (p. 2510) | `gaia_source_environment` (SEAPipe companions); `residual_image` `[DL]` (2D reconstructed image around source, p. 2516) |
| 25.18 | Spectroscopy (p. 2518) | `rvs_epoch_parameters_double` `[DL]`; `rvs_epoch_parameters_single` `[DL: EPOCH_PARAMETERS_RVS_SINGLE]`; `rvs_epoch_spectrum` `[DL]`; `rvs_mean_spectrum` `[DL: MEAN_SPECTRUM_RVS]`; `rvs_transit_description`; `rvs_two_body_orbit`; `xp_continuous_mean_spectrum` `[DL]`; `xp_epoch_crowding` `[DL]`; `xp_epoch_spectrum` `[DL]`; `xp_summary` |
| 25.19 | Variability (p. 2579) | `vari_agn`, `vari_cepheid`, `vari_classifier_feature`, `vari_classifier_result`, `vari_compact_companion`, `vari_eclipsing_binary`, `vari_epoch_flags` `[DL: EPOCH_FLAGS_VARI]`, `vari_flaring_star`, `vari_gvd_classifier_feature`, `vari_long_period_variable`, `vari_microlensing`, `vari_planetary_transit`, `vari_pms_oscillator`, `vari_rad_vel_statistics`, `vari_rotation_modulation`, `vari_rrlyrae`, `vari_short_timescale`, `vari_summary`, `vari_unsupervised`, `vari_yso` |

**Differences from previous data models (25.20, p. 2729):** DR4 adds epoch-level DataLink products across astrometry, photometry, RVS, XP, and flags, splits consolidated `gaia_source` from the `all_source_*` superset tables, introduces `*_supp` NSS companion tables, and unifies column naming conventions while preserving existing table names where common with DR3.

## 2. Main source, flags, and astrometry tables (column by column)

### 2.1 `gaia_source` [TAP] (25.1.1, pp. 1645-1680)
Consolidated main catalogue (~2.0 billion sources with high-quality astrometry and photometry). Unlike DR3, different columns for the same `source_id` can originate from different DPAC modules. See [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]].

| Column group | Exact columns (types/units where key) | Role and DR4 notes |
|---|---|---|
| Identifiers & indexing | `solution_id`, `designation`, `source_id` (long), `random_index`, `healpix_id` (level 12 string), `healpix29` (level 29 long for HATS) | `source_id` is not stable across releases (use `dr3_neighbourhood`) (p. 1680) |
| Provenance / origin (new in DR4) | `winning_source_id_astro`, `winning_source_id_phot`, `astrometry_origin` (`all_source_astrometry`, `gaia_source_environment`, `crowded_field_source`, `nss_acceleration_astro`, `nss_two_body_orbit`, `nss_vim_fl`, `nss_multiple_orbits`), `g_photometry_origin`, `colour_origin`, `radial_velocity_origin`, `vbroad_origin`, `ap_origin`, `extinction_origin` | Always check `astrometry_origin` before mixing single-star and NSS astrometry (pp. 1647-1679) |
| Reliability & bias (new in DR4) | `unreliable_astrometry` (boolean: AGIS 6p only; true for 441M, null for 223M; prefer `gaia_source` over `all_source_astrometry` where 92 554 differ), `unreliable_g_photometry`, `blended` (byte), `tentative_parallax_bias` (double, mas) | **Subtract** `tentative_parallax_bias` from `parallax` (Lindegren et al. 2026 recipe, p. 1652) |
| Core astrometry (`ref_epoch` = J2017.5) | `ra`, `dec` (deg), `parallax` (mas), `pm`, `pmra`, `pmdec` (mas yr$^{-1}$), `pseudocolour` ($\mu$m$^{-1}$), all `*_error` (mas / mas yr$^{-1}$ / $\mu$m$^{-1}$), `parallax_over_error`, 15 pairwise `*_corr` up to `pmdec_pseudocolour_corr` | Reference epoch shifted from J2016.0 (DR3) to J2017.5 (DR4) (pp. 1649-1654) |
| Fit diagnostics & IPD | `astrometric_n_obs_al`, `astrometric_n_obs_ac`, `astrometric_n_good_obs_al`, `astrometric_gof_al`, `astrometric_chi2_al`, `astrometric_excess_noise`, `astrometric_params` (short), `astrometric_primary_flag`, `rv_used_in_astrometry`, `nu_eff_used_in_astrometry`, `astrometric_matched_transits`, `visibility_periods_used`, `astrometric_sigma5d_max`, `ruwe` (float), `ipd_gof_harmonic_amplitude`, `ipd_gof_harmonic_phase`, `ipd_frac_multi_peak`, `ipd_frac_odd_win`, `ipd_frac_high_gof` (new in DR4: % single-peak windows above 95th-percentile IPD GoF, 0 outside AGIS) | `ruwe` uses $\nu = N_\mathrm{good,AL} - 6$ and is **null** for 2p, SEAPipe, CF, `nss_two_body_orbit`, `nss_vim_fl`, `nss_multiple_orbits`, and non-Jerk `nss_acceleration_astro`. Starting in DR4, `astrometric_gof_al` is generally more useful than `ruwe` (p. 1660) |
| Photometry, RVS, Variability, AP summary | `phot_g_mean_mag`, `phot_bp_mean_mag`, `phot_rp_mean_mag`, `bp_rp`, `phot_variable_flag`, `phot_variable_score`, `phot_variable_best_class`, `radial_velocity`, `radial_velocity_error`, `rv_invalid_reason`, `rv_assumed_sb2`, `fraction_double_lined`, `has_systemic_rv`, `vbroad`, `teff`, `logg`, `mh`, `ag`, `ebpminrp`, `distance_gspphot` | Summary fields copied from `all_source_photometry`, `all_source_rvs`, `all_source_flags`, and `ap_xp`/`ap_rvs` (pp. 1668-1679) |

**`astrometric_params` bit code (short, p. 1652):** replaces DR3's `astrometric_params_solved`. Key values: `3` (2p: $\alpha,\delta$), `31` (5p), `95` (6p: 5p + pseudocolour $C$), `479` (acceleration + $C$), `2015` (jerk + $C$), `2079` (5p + Orbital), `2463` (Orbital + acceleration), `3999` (Orbital + jerk), `4127` (VIM), `6175` (VIMO). See [[Gaia DR4 astrometric_params bit code, from 2-parameter to orbital, acceleration and VIM solutions]] and [[RUWE in Gaia DR4, renormalised for six parameters, null for NSS solutions, with astrometric_gof_al as the better fit statistic]].

### 2.2 `all_source_flags` [TAP] (25.2.2, pp. 1712-1718)
Complete 35-column index for filtering DataLink availability and product membership across the entire DR4 superset:

| Column | Type | Meaning |
|---|---|---|
| `solution_id`, `source_id`, `designation`, `random_index_as` | long/string | Identifiers and random subset index |
| `in_gaia_source` | boolean | Present in consolidated `gaia_source` |
| `phot_variable_flag` | string | `'VARIABLE'`, `'POSSIBLE'`, `'NON_VARIABLE'`, or empty (not processed) |
| `phot_variable_score` | float | GVD variability score in $[0, 1]$ |
| `phot_variable_best_class` | string | Union of `vari_classifier_result` and SOS tables (36 class codes incl. `'EP'`, `'ECL'`, `'AGN'`, `'GALAXY'`) |
| `in_qso_candidates`, `in_galaxy_candidates` | boolean | Membership in integrated extragalactic tables (unfiltered!) |
| `lens_num_components` | int | Number of components in gravitational lens tables |
| `non_single_star` | short | Bitmask indicating presence in NSS tables (`!= 0` means NSS solution exists) |
| `sea_env_flag` | byte | Nature of Source Environment Analysis environment |
| `has_xp`, `has_all_source_rvs_rv`, `has_all_source_rvs_vbroad`, `has_rvs` | bool / byte | Availability of mean XP spectrum, mean RVS RV/vbroad, and mean RVS spectrum (`has_rvs` is byte) |
| `has_epoch_astrometry`, `has_epoch_image`, `has_epoch_photometry`, `has_epoch_rv`, `has_epoch_xp`, `has_epoch_rvs`, `has_mcmc_gspphot`, `has_residual_image` | bool / byte | DataLink epoch-product availability (`has_epoch_rvs` is byte; check before calling DataLink) |
| `in_ap_class`, `in_ap_class_ir`, `in_ap_xp`, `in_ap_xp_supp`, `in_ap_rvs`, `in_ap_chem`, `in_ap_emission`, `in_ap_hot`, `in_ap_rvs_epoch`, `in_ap_xp_epoch` | boolean | Presence in the 10 astrophysical-parameter tables |

### 2.3 `epoch_astrometry` [DataLink: `EPOCH_ASTROMETRY`] (25.3.1, pp. 1783-1799)
Individual focal-plane astrometric measurements for all main-pipeline sources (~129.6 billion rows; check `all_source_flags.has_epoch_astrometry = 'true'`). One row per `(source_id, transit_id)` pair; per-CCD columns are 10-element arrays `[SM, AF1, ..., AF9]` (10th element null on row 4 where WFS2 replaces AF9) (p. 1783). See [[Epoch astrometry in Gaia DR4, per-transit local plane coordinates that let you refit the astrometry yourself]].

| Column group | Exact columns (type, unit) | Meaning |
|---|---|---|
| Reference & ID | `solution_id` (long), `source_id` (long), `transit_id` (long), `ra0` (double, deg), `dec0` (double, deg), `agis_source_excess_noise` (float, mas) | Reference point $(\alpha_0, \delta_0)$ repeated per transit; `transit_id` encodes OBMT via `204800 * ((transit_id >> 17) & 0x000003FFFFFFFFFF)` |
| Timing & scan geometry | `obs_time_tcb` (`long[10]`, ns), `obs_time_bary_corr` (long, ns), `scan_pos_angle` (`double[10]`, deg), `zeta` (double, deg AC field angle), `parallax_factor_al` (double), `parallax_factor_ac` (double), `colour_factor_al` (`float[10]`), `colour_factor_ac` (`float[10]`), `nu_eff_used_in_astrometry` (float, $\mu$m$^{-1}$), `nu_eff_error` (float) | Barycentric timing, scan angle $\psi$, parallax projection factors, and chromaticity factors for refitting astrometry |
| Local plane coordinates (LPC) | `centroid_pos_al` (`double[10]`, mas, $w$), `centroid_pos_ac` (`double[10]`, mas, $z$), `calculated_pos_ac` (double, mas), `centroid_pos_error_al` (`float[10]`, mas), `centroid_pos_error_ac` (`float[10]`, mas), `used_by_agis_al` (`boolean[10]`), `used_by_agis_ac` (`boolean[10]`) | 1D AL ($w$) and AC ($z$) residuals relative to $(\alpha_0, \delta_0)$ plus AGIS usage masks |
| Flags & instrument | `transit_acq_flags`, `transit_proc_flags`, `ccd_proc_flags` (`int[10]`), `multipeak`, `blended`, `ipd_error_al` (`float[10]`), `ipd_error_ac` (`float[10]`), `g_mag` (float), `g_class`, `gates` (`short[10]`), `source_dist_to_last_ci` (`int[10]`), `ac_rate`, `sub_pixel_coord` (`float[10]`), `mu` (`float[10]`) | Per-CCD gating, charge-injection distance, IPD error, multipeak/blend indicators |

### 2.4 `bright_source_astrometry` [TAP] (25.6.1, pp. 2059-2070) and `dr3_neighbourhood` [TAP] (25.7.1, pp. 2087-2088)
- **`bright_source_astrometry` (60 columns, 48 of 50 brightest stars):** mirrors the core astrometric columns of `gaia_source` (`solution_id`, `source_id`, `designation`, `ref_epoch`, `matched_source_id` linking to main source list, `ra`, `dec`, `parallax`, `pmra`, `pmdec`, `pm`, `pseudocolour`, all `*_error`, 15 pairwise `*_corr`, `astrometric_n_obs_al/ac`, `astrometric_n_good_obs_al`, `astrometric_gof_al`, `astrometric_chi2_al`, `mean_parallax_factor_al`, `astrometric_excess_noise`, `astrometric_params`, `astrometric_primary_flag`, `rv_used_in_astrometry`, `nu_eff_used_in_astrometry`, `astrometric_matched_transits`, `visibility_periods_used`, `astrometric_sigma5d_max`, `matched_transits`, `ruwe`, `scan_direction_strength_k1..k4`, `scan_direction_mean_k1..k4`, `ecl_lon`, `ecl_lat`).
- **`dr3_neighbourhood` (6 columns, 2 448 832 159 rows):** links DR4 to E/DR3 within 2 arcsec after $-1.5$ yr proper-motion propagation: `source_id` (DR4), `dr3_source_id` (E/DR3), `angular_distance` (mas), `magnitude_difference` ($G_\mathrm{DR4}-G_\mathrm{DR3}$, mag), `proper_motion_propagation` (boolean), `probable_match` (boolean: $< 60$ mas and $-0.25 \le \Delta G \le 0.35$ mag). See [[The dr3_neighbourhood table and the probable_match rule for linking Gaia DR4 sources to DR3]].

## 3. Non-Single Star (NSS) tables and `_supp` companions (column by column, 25.10)
**Critical DR4 rule:** five core NSS tables have a companion `*_supp` table (`nss_acceleration_astro_supp`, `nss_masses_supp`, `nss_multiple_orbits_supp`, `nss_resolved_pair_supp`, `nss_two_body_orbit_supp`) with the **exact same schema** as the main table. They hold solutions (particularly for bright stars) that were missed in the nominal DR4 workflow and added late for completeness (p. 2192, p. 2201, p. 2223, p. 2253, p. 2280). **Always `UNION ALL` the main table and its `_supp` table.**

### 3.1 `nss_two_body_orbit` (+ `_supp`) [TAP] (25.10.12-13, pp. 2254-2280)
5 901 111 rows in the main table covering astrometric (`Orbital`, `OrbitalAlternative`, `OrbitalTargetedSearch`), spectroscopic (`SB1`, `SB2`, `SB1C`, `SB2C`), eclipsing, VIM (`VIMO`), and combined (`AstroSpectroSB1`, `EclipsingSpectro`) two-body orbits.

| Column group | Exact columns | Notes |
|---|---|---|
| Model & correlation | `solution_id`, `source_id`, `solution_type` (string), `original_solution_types` (`string[3]`), `subtype`, `bit_index` (long mask for `correlations`), `correlations` (`float[]`, upper triangle column-major) | Decode `correlations` using `bit_index` |
| Fit quality | `obj_func_value`, `gof`, `significance`, `efficiency`, `bic`, `flags` (long), `tuwe`, `tuwe_uncertainty_rescaled` (boolean), `astrometric_jitter` (+ error) | See [[TUWE, the transit unit-weight error that inflates binned along-scan uncertainties in Gaia DR4 NSS processing]] and [[BIC model selection in Gaia DR4 NSS processing, the Delta BIC of 10 and the simplest-model rule]] |
| Astrometry & Keplerian orbit | `ra`, `dec`, `parallax`, `pmra`, `pmdec`, `period` (d), `t_periastron` (d), `eccentricity`, `inclination` (deg), `arg_periastron` (deg), `pos_ascending_node` (deg), `semi_major_axis` (mas), `a_thiele_innes`, `b_thiele_innes`, `f_thiele_innes`, `g_thiele_innes` (mas), all with `*_error` | DR4 publishes both Thiele-Innes and Campbell elements (see [[Thiele-Innes constants and Campbell elements, the conversion and why Gaia DR4 publishes Campbell elements]]) |
| Spectroscopic & eclipsing | `center_of_mass_velocity`, `semi_amplitude_primary`, `semi_amplitude_secondary` (km s$^{-1}$), `mass_function` (`float[2]`), `conf_spectro_period`, `bootstrap_probability`, `esinw`, `ecosw`, `mass_ratio`, `fill_factor_primary/secondary`, `temperature_primary/secondary`, `g_luminosity_ratio`, `eclipse_time_primary/secondary` | Populated according to `solution_type` |

### 3.2 `nss_acceleration_astro` (+ `_supp`) [TAP] (25.10.1-2, pp. 2179-2192)
3 365 947 rows in the main table for non-linear proper motion (7p acceleration, 9p/10p jerk, VIMA2, VIMA4):
- **Core columns:** `solution_id`, `source_id`, `solution_type`, `correlations[]`, `obj_func_value`, `gof`, `significance`, `efficiency`, `flags`, `astrometric_jitter`, `ra`, `dec`, `parallax`, `pmra`, `pmdec`, `pseudocolour` (plus `*_error`), `acceleration_ra`, `acceleration_dec` (mas yr$^{-2}$), `derivative_acceleration_ra`, `derivative_acceleration_dec` (mas yr$^{-3}$), VIM columns (`ref_flux_g`, `flux_factor_cms_vim`, `d_ra_var_bary`, `d_dec_var_bary`, `pm_ra_var_bary`, `pm_dec_var_bary`), `ruwe` (null for non-Jerk), `tuwe`, `tuwe_uncertainty_rescaled`.

### 3.3 `nss_multiple_orbits` (+ `_supp`) [TAP] (25.10.6-7, pp. 2202-2223)
16 681 rows in the main table for two-Keplerian systems or one Keplerian orbit + acceleration/jerk/RV trend:
- **Orbit 1:** mirrors `nss_two_body_orbit` (`a_thiele_innes`..`g_thiele_innes`, `period`, `t_periastron`, `eccentricity`, `inclination`, `arg_periastron`, `pos_ascending_node`, `semi_major_axis`, `semi_amplitude_primary/secondary`, `bootstrap_probability`, all with `*_error`).
- **Orbit 2:** second set suffixed with `2` (`a_thiele_innes2`..`g_thiele_innes2`, `period2`, `t_periastron2`, `eccentricity2`, `inclination2`, `arg_periastron2`, `pos_ascending_node2`, `semi_major_axis2`, `semi_amplitude_primary2`, `bootstrap_probability2`).
- **Trends:** `acceleration_ra`, `acceleration_dec`, `derivative_acceleration_ra`, `derivative_acceleration_dec`, and spectroscopic polynomial derivatives `first_derivative_velocity` through `fourth_derivative_velocity`.

### 3.4 `nss_masses` (+ `_supp`) [TAP] (25.10.4-5, pp. 2196-2201)
4 323 300 rows of inferred primary and secondary masses from orbital NSS solutions. See [[Low-mass and exoplanet candidate HRD probabilities in Gaia DR4 nss_masses, how a planet candidate is flagged]].

| Column | Type / unit | Meaning |
|---|---|---|
| `solution_id`, `source_id` | long | Identifiers |
| `m1`, `m1_lower`, `m1_upper` | float ($M_\odot$) | Primary mass median and 16th/84th percentiles |
| `m2`, `m2_lower`, `m2_upper` | float ($M_\odot$) | Secondary mass median and 16th/84th percentiles |
| `fluxratio`, `fluxratio_lower`, `fluxratio_upper` | float | Secondary-to-primary flux ratio (16th/50th/84th percentiles) |
| `combination_method`, `m1_ref`, `flag` | string / int | Solution combination method, primary mass source, quality flag |
| `exoplanet_candidate_hrd_proba` | float | Probability secondary is in exoplanet mass range under dark-companion HRD analysis |
| `lowmass_candidate_hrd_proba` | float | Probability secondary is below brown-dwarf mass limit |
| `correlations` | `float[]` | Parameter correlation vector |

### 3.5 Other NSS tables (`nss_epoch_flags`, `nss_non_linear_spectro`, `nss_resolved_pair`, `nss_vim_fl`, `nss_multiplicity`)
- **`nss_epoch_flags` `[DL: EPOCH_FLAGS_NSS]` (11 columns, pp. 2193-2195):** `solution_id`, `source_id`, `source_id_secondary`, `solution_type`, `transit_id`, `al_ccd_used` (`boolean[10]`), `al_used`, `g_used`, `bp_used`, `rp_used`, `rv_used`. Essential when refitting `epoch_astrometry` to reproduce NSS outlier masks (note: p. 2193 flags known issues on ESA COSMOS).
- **`nss_non_linear_spectro` [TAP] (42 columns, pp. 2226-2234):** spectroscopic trends and scan-angle RV models: `solution_type`, `subtype`, `bit_index`, `correlations[]`, `obj_func_value`, `gof`, `efficiency`, `flags`, `rv_n_obs_primary`, `rv_n_good_obs_primary`, `mean_velocity`, `first_derivative_velocity`..`fourth_derivative_velocity` (km s$^{-1}$ day$^{-k}$), `velocity_offset` (SB2 line intercept), `velocity_primary_rms`, `velocity_secondary_rms`, `additive_noise_primary/secondary`, `velocity_scan_angle_sine1/cosine1/sine2/cosine2`, `degree_of_trend`, `largest_gap_in_pseudo_phase`, `f_statistics`, `sb2_orth_corr_coeff`, `n_sucessive_empty_bins`, `n_edge_observations`.
- **`nss_resolved_pair` (+ `_supp`) [TAP] (91 columns, pp. 2235-2253):** physically bound resolved pairs (`source_id`, `source_id_secondary`, `solution_type`, `ra/dec/pmra/pmdec_primary`, `parallax`, `*_diff`, `acceleration_*_primary/diff`, `derivative_acceleration_*_primary/diff`, `ra/dec/pmra/pmdec_barycentre`, `fractional_mass_from_acceleration`, `separation` (mas), `separation_au` (AU), `bic`, `delta_bic_not_retained_models[]`, `curvature_relative_motion`, `physical_flags[]`, `tuwe_primary/secondary`, `total_mass_from_separation_au`, `primary_inv_companion_mass_low_lim`, `secondary_inv_companion_mass_low_lim`, `position_angle`, `accelerations_angle`).
- **`nss_vim_fl` [TAP] (34 columns, pp. 2281-2286):** fixed-luminosity Variability-Induced Movers (`ref_flux_g`, `vim_d_ra/dec` in mas, `derivative_vim_d_ra/dec` in mas yr$^{-1}$, `tuwe`, `tuwe_uncertainty_rescaled`).
- **`nss_multiplicity` [TAP] (4 columns, pp. 2224-2225):** `solution_id`, `source_id`, `number_of_pairs`, `related_sources` (`long[]`, up to 20 pairs within 4 arcsec).

## 4. Exoplanet and RV-constrained PV tables (column by column, 25.11)

### 4.1 `gaia_exoplanet_candidates` [TAP, PV] (25.11.5, pp. 2309-2310)
9 595 rows (Table 18.19, p. 1373): master PV index of all Gaia exoplanet candidates from astrometry, RV, and transits (including DR3 candidates). Compact 7-column index:

| Column | Type | Meaning |
|---|---|---|
| `source_id` | long | Gaia DR4 `source_id` (join key to NSS, `vari_planetary_transit`, and `gaia_source`) |
| `gaia_candidate_id` | string | Progressive ID: `Gaia-ASOI-*` (from 00073), `Gaia-TROI-*` (from 00214), `Gaia-RVOI-*` (from 00010) |
| `gaia_confirmed_id` | string | Confirmed Gaia discoveries (`Gaia-1b`, `Gaia-2b`, ...) |
| `known_system` | string | Common host name if previously known (e.g. `Proxima Cen`) |
| `origin` | string | Semicolon-separated selection pointers: `ExoProba` (`exoplanet_candidate_hrd_proba > 0.1`), `LowmassProba` (`< 0.1`, `lowmass_candidate_hrd_proba > 0.5`, `m2_lower < 0.02865` $M_\odot$), `M2Upper` (`m2_upper < 0.02865` $M_\odot$), `PDark` (`p_dark > 0`), `KnownOrbit` |
| `solution_type` | string | Semicolon-separated solution types from `nss_two_body_orbit` or `nss_multiple_orbits` |
| `comments` | string | Notes, including false-positive tags (`SB2`, `EB`, `DIB`, etc.) for discarded candidates |

### 4.2 `nss_orbital_alternative_validation_criteria_*` [TAP, PV] (25.11.12-14, pp. 2370-2380)
Three PV tables providing the full statistical vetting diagnostics for the `OrbitalAlternative` astrometric exoplanet pipeline (see [[Gaia DR4 exoplanet pipeline, OrbitalAlternative solutions, BIC model choice and the five filters]] and [[Scan-angle model test for spurious Gaia astrometric binaries, SA_ASTRO_3PSI and SA_PHOTO_2PSI]]):

- **`nss_orbital_alternative_validation_criteria_k1_a0` (31 columns, pp. 2370-2373, one Keplerian `K1A0`):**

| Column group | Exact columns (type, unit) | Meaning |
|---|---|---|
| Identity & samples | `source_id` (long), `solution_type`, `solution_origin`, `model_type` (`K1A0`), `strict_sample` (boolean), `gold_sample` (boolean), `gaia_candidate_id` (`Gaia-ASOI-NNNNN`), `white_dwarf_candidate` (boolean) | Primary exoplanet sample flags (`strict_sample`, `gold_sample`) |
| BIC model selection | `dbic_k0` ($\min\mathrm{BIC}_{K0A\ast H\ast} - \mathrm{BIC}_\mathrm{model}$), `dbic_k1`, `dbic_k1_hp` ($\min\mathrm{BIC}_{K1A\ast H+} - \mathrm{BIC}_\mathrm{model}$) | Margin against 5p/acceleration/jerk and scan-angle harmonic models |
| Periodogram & fit | `periodogram_period` (float, d), `periodogram_log10fap` (float), `reduced_chi2_with_jitter`, `reduced_chi2_without_jitter` | Significance of Keplerian period |
| Scan-angle 3rd harmonic test | `dfreq_h3` (double, d$^{-1}$), `scanangle_ampl_h3`, `scanangle_ampl_h3_error` (float, mas), `semi_major_axis_h3`, `semi_major_axis_h3_error` (float, mas) | Vetting against spurious $3\psi$ scan-angle signals |
| Dark-companion & mass inference | `spectral_range` (string), `tier` (string), `metallicity_conditionned` (boolean), `p_dark` (float), `c_bright` (float), `p_dark_raw`, `c_bright_raw`, `spectral_type_eem`, `m1_g_rp_eem` ($M_\odot$), `m1_origin`, `m2_dark` ($M_J$) | HRD mixture-model probability of dark companion (`p_dark`) and dark-inversion companion mass in Jupiter masses (`m2_dark`) |

- **`nss_orbital_alternative_validation_criteria_k1_a23` (17 columns, pp. 2374-2376, `K1A2`/`K1A3` one Keplerian + acceleration/jerk):** `source_id`, `solution_type`, `solution_origin`, `model_type`, `dbic_k0`, `dbic_k1_hp`, `dbic_k1_a0_h0`, `dbic_k1_a2_h0`, `periodogram_period`, `periodogram_log10fap`, `reduced_chi2_with_jitter`, `reduced_chi2_without_jitter`, `dfreq_h3`, `scanangle_ampl_h3` (+ error), `semi_major_axis_h3` (+ error).
- **`nss_orbital_alternative_validation_criteria_k2_a0` (29 columns, pp. 2377-2380, `K2A0` two-Keplerian three-body):** adds `strict_sample`, `dbic_k2_hp`, `periodogram2_period`, `periodogram2_log10fap`, `dfreq2_h3`, `semi_major_axis2_h3` (+ error), `mass_inner` / `mass_outer` ($M_\odot$, + `*_origin`), `hill_ratio` (Hill stability criterion), and `mutual_inclination_posterior` (`float[180]`, 1-deg bins). See [[Mutual inclinations of triple systems and von Zeipel-Lidov-Kozai peaks in Gaia DR4]].

### 4.3 `rv_combined_orbital_solutions`, `rv_constrained_single_systems`, `rv_constrained_multiple_systems` [TAP, PV] (25.11.17-19, pp. 2391-2427)
All three tables use **asymmetric upper/lower uncertainties** (`*_error_p`, `*_error_m`) and angles in **radians** (`argument_periastron`, `longitude_node`, `inclination`), unlike `nss_two_body_orbit` (degrees). See [[Validating Gaia DR4 astrometric exoplanets with radial velocities and proper motion anomalies]].
- **`rv_combined_orbital_solutions` (59 columns, pp. 2391-2397):** joint Gaia + external RV fits for up to 2 companions (`source_id`, `source_name`, `dev_ra`, `dev_dec` in mas, `parallax`, `pmra`, `pmdec`, and for companions `1` and `2`: `period*`, `t_periastron*`, `eccentricity*`, `semi_major_axis*` in mas, `argument_periastron*`, `longitude_node*`, `inclination*`, each with `_error_p`/`_error_m`).
- **`rv_constrained_single_systems` (92 columns, pp. 2418-2427):** Gaia astrometry constrained by known single-planet RV orbits: `source_id`, `solution_type`, `fit_bic`, `dev_ra/dec`, `parallax`, `pmra/dec`, `accel_ra/dec`, `deriv_accel_ra/dec`, Thiele-Innes (`a..g_thiele_innes`), Campbell (`period`, `t_periastron`, `eccentricity`, `semi_major_axis`, `argument_periastron`, `longitude_node`, `inclination`), `astrometric_jitter`, `combination_method`, `m1` ($M_\odot$), `m2_lower` ($M_J$), plus literature RV priors (`source_name`, `n_plan`, `param_ids`, `param_ads_codes`, `k_rv` in m s$^{-1}$, `p_rv`, `t0_rv`, `e_rv`, `arg_per_rv`, `m_star_rv`, `m_plan_rv` in $M_J$, `m_plan_rv_prov`, `a0_rv` in mas).
- **`rv_constrained_multiple_systems` (186 columns, pp. 2398-2417):** same layout expanded to 2 astrometric companions (`*1`, `*2`, `m2_lower`, `m3_lower`) and up to 4 literature RV planets (`k_rv1..4`, `p_rv1..4`, `m_plan_rv1..4`, `a0_rv1..4`).

## 5. RVS spectroscopy tables (column by column, 25.2.5 and 25.18)

### 5.1 `all_source_rvs` [TAP] (25.2.5, pp. 1745-1780)
101 columns holding mean RVS radial velocities, spectral broadening, $G_\mathrm{RVS}$ magnitudes, scan-angle RV diagnostics, and full/robust RV time-series statistics. See [[Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude]].

| Column group | Exact columns (types/units) | Meaning |
|---|---|---|
| Validity & IDs | `solution_id`, `source_id`, `designation`, `random_index_as`, `in_gaia_source`, `radial_velocity_single_is_valid` (bool), `rv_invalid_reason` (long), `vbroad_is_valid` (bool), `vbroad_invalid_reason` (short), `grvs_mag_is_valid` (bool), `grvs_mag_invalid_reason` (short), `nb_transits_total` (int) | Always filter on `radial_velocity_single_is_valid = 'true'` |
| Multiplicity & emission | `rv_assumed_sb2` (bool), `fraction_double_lined` (float), `fraction_emission_lines` (float) | Flags SB2 and emission-line stars |
| Single-star RV & fit | `radial_velocity_single` (km s$^{-1}$), `radial_velocity_single_error`, `raw_rad_vel_single_error`, `rv_single_method_used` (byte), `rv_nb_transits`, `rv_nb_deblended_transits`, `rv_visibility_periods_used`, `rv_expected_sig_to_noise`, `rv_single_outlier_probability`, `rv_renormalised_gof`, `rv_chisq_pvalue`, `astrometric_motion_corrected` (bool) | Core single-star RV and constancy test (`rv_chisq_pvalue`) |
| Template parameters | `rv_template_teff` (K), `rv_template_logg`, `rv_template_fe_h`, `rv_template_vsini` (km s$^{-1}$), `rv_atm_param_origin`, `rv_atm_param_gb_catalogue`, `rv_atm_param_star_teff/logg/fe_h`, `redetermine_ap_hot_stars` | Synthetic template used for cross-correlation |
| Systemic & scan-angle RV | `has_systemic_rv` (bool), `radial_velocity_sys` (+ error, km s$^{-1}$), `radial_velocity_scan_angle` (+ error), `scan_angle_signal_significance`, `scan_angle_signal_amplitude`, `scan_angle_signal_phase` (deg) | Binary systemic velocity and scan-angle spurious RV diagnostic |
| Broadening & $G_\mathrm{RVS}$ | `vbroad`, `vbroad_error` (km s$^{-1}$), `vbroad_nb_transits`, `grvs_flux`, `grvs_flux_error` (e$^-$ s$^{-1}$), `grvs_mag`, `grvs_mag_error`, `grvs_mag_nb_transits`, `external_apparent_grvs`, `external_apparent_grvs_origin`, `rvs_spec_sig_to_noise` | Line broadening and RVS band photometry |
| RV time-series stats (raw + `_robust`) | `rv_time_duration` (d), `rv_nb_stat_transits`, `rv_min`, `rv_max`, `rv_amplitude`, `rv_mean`, `rv_median`, `rv_median_error`, `rv_mad`, `rv_std_dev`, `rv_skewness`, `rv_kurtosis`, `rv_abbe_value`, `rv_interquartile_range`, `rv_uwe`, `rv_pc05`, `rv_pc95`, `rv_mean_of_errors`, `rv_mean_ccf_max`; plus outlier-removed `_robust` counterparts (`rv_nb_stat_transits_robust` through `rv_mean_ccf_max_robust`), plus `vbroad_mean/mad/std_dev/pc05/pc95` and `grvs_mag_mean/median/mad/std_dev/pc05/pc95/amplitude_robust/nb_stat_transits_robust` | Fast TAP-side screening for RV-variable binaries/planets without downloading DataLink epoch RVs |

### 5.2 `rvs_epoch_parameters_single` [DataLink: `EPOCH_PARAMETERS_RVS_SINGLE`] (25.18.2, pp. 2527-2541) and `rvs_epoch_parameters_double` [DataLink] (25.18.1, pp. 2518-2526)
- **`rvs_epoch_parameters_single` (32 columns):** `solution_id`, `source_id`, `transit_id`, `rv_validity_flag`, `rv_invalid_reason`, `vbroad_validity_flag`, `vbroad_invalid_reason`, `grvs_validity_flag`, `grvs_invalid_reason`, `emission_lines`, `rv_assumed_sb2`, `radial_velocity` (km s$^{-1}$), `radial_velocity_error`, `radial_velocity_status` (long), `rad_vel_bary_corr` (km s$^{-1}$), `obs_time_bary_corr` (ns), `obs_time_rv` (BJD in TCB $- 2\,455\,197.5$ d), `raw_radial_velocity_error`, `radial_velocity_mc_error`, `els_probability` (`float[3]`), `rv_outlier_probability`, `rv_outlier_condition`, `outlier_status` (byte), `vbroad`, `vbroad_error`, `grvs_flux`, `grvs_flux_error`, `grvs_mag`, `grvs_mag_error`, `grvs_zero_point`, `expected_sig_to_noise`, `rv_systematic_corr`.
- **`rvs_epoch_parameters_double` (40 columns):** adds per-transit SB2 velocities `radial_velocity_primary` (+ error, `rv_validity_flag_primary`), `radial_velocity_secondary` (+ error, `rv_validity_flag_secondary`), `is_reordered` (boolean: primary/secondary swapped), `covariance_v1_v2` (km$^2$ s$^{-2}$), `template_teff/logg/fe_h_primary/secondary`, `vbroad_primary/secondary` (+ error, validity flags), alongside `radial_velocity_single` (+ error, validity), `obs_time_rv`, `rad_vel_bary_corr`, `grvs_*`, `expected_sig_to_noise`, `rv_systematic_corr`.

### 5.3 `rvs_two_body_orbit` [TAP] (25.18.6, pp. 2556-2558)
21 columns storing preliminary Line Integral Analysis (LIA) binary orbits from RVS (p. 2556):
- **Columns:** `solution_id`, `source_id`, `rv_nb_combined_transits`, `rv_nb_deblended_transits`, `center_of_mass_velocity` (+ error, km s$^{-1}$), `semi_amplitude_primary` (+ error, km s$^{-1}$), `period` (+ error, d), `t_periastron` (+ error, d), `center_of_mass_vel_semi_ampl_corr`, `max_line_integral` (+ error), `eccentricity` (+ error), `arg_periastron` (+ error, deg), `inclination` (+ error, deg).
- **Important caveat (p. 2556):** a fraction of LIA binaries were **not** confirmed in the final NSS pipeline, and any source with `all_source_rvs.radial_velocity_single_is_valid = False` is also considered to have an invalid `rvs_two_body_orbit` solution.

### 5.4 `rvs_transit_description` [TAP], `rvs_mean_spectrum` [DataLink], `rvs_epoch_spectrum` [DataLink] (pp. 2542-2555)
- **`rvs_transit_description` (8 columns, pp. 2550-2555):** `solution_id`, `source_id`, `transit_id`, `is_ccd_valid` (`boolean[3]`), `ccd_invalid_reason` (`byte[3]`), `ccd_status` (`long[3]`), `ccd_obs_times` (`long[3]`, OBMT), `ccd_used_in_combine` (`boolean[3]`). Tracks deblending/validity across the 3 RVS CCD strips (see [[RVS slitless spectrum deblending by SVD, noise amplification, and DR4 per-transit flags]]).
- **`rvs_mean_spectrum` `[DL: MEAN_SPECTRUM_RVS]` (14 columns, pp. 2546-2549):** `source_id`, `solution_id`, `flux` (`float[961]`, normalized on 846-870 nm in 0.025 nm steps), `flux_error` (`float[961]`), `combined_transits`, `combined_ccds`, `deblended_ccds`, `combined_ccd_in_index` (`short[]`), `index` (`short[]`), `normalisation_method`, `combination_method`, `is_contaminated`, `has_spikes`, `invalid_radial_velocity`.
- **`rvs_epoch_spectrum` `[DL]` (12 columns, pp. 2542-2545):** `solution_id`, `source_id`, `transit_id`, `flux` (`float[961]`), `flux_error` (`float[961]`), `obs_time_rv` (BJD in TCB $- 2\,455\,197.5$ d), `combined_ccds`, `deblended_ccds`, `combined_ccd_in_index[]`, `index[]`, `normalisation_method`, `is_contaminated`.

## 6. Variability tables (column by column for core/exoplanet tables, 25.19)

### 6.1 `vari_planetary_transit` [TAP] (25.19.12, pp. 2653-2654)
1 007 rows of SparseBLS transiting-exoplanet candidates (7 columns). See [[Planetary transit detection in sparse Gaia photometry and the vari_planetary_transit table]].

| Column | Type / unit | Meaning |
|---|---|---|
| `solution_id`, `source_id` | long | Identifiers |
| `transit_reference_time` | double (BJD in TCB $- 2\,455\,197.5$ d) | Mid-transit reference epoch |
| `transit_period` | double (day) | Most probable orbital period |
| `transit_depth` | float (mmag) | Transit depth in millimagnitudes |
| `transit_duration` | float (day) | Transit duration |
| `num_in_transit` | byte | Number of in-transit observations |

### 6.2 `vari_classifier_result` [TAP] (25.19.4, pp. 2607-2611)
54 columns giving supervised variability classification probabilities across 48 classes (see [[Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class]]):
- **Metadata (6 columns):** `solution_id`, `source_id`, `classifier_name` (`'Ovr'`, `'OvrCv'`, `'Multiclass'`, `'MulticlassCv'`; filter on `'Ovr'` for a unique row per source, or `*-Cv` for unbiased training-set predictions), `classifier_best_class_name`, `classifier_best_class_prob`, `used_in_training` (boolean).
- **48 class probabilities (`float`):** `prob_acep`, `prob_acv`, `prob_acyg`, `prob_agn`, `prob_arrd`, `prob_bcep`, `prob_be_gcas`, `prob_blap`, `prob_blazar`, `prob_cep`, `prob_cp`, `prob_cv`, `prob_dcep`, `prob_dsct_sxphe`, `prob_ea_eb`, `prob_ecl`, `prob_ell`, `prob_ep` (transiting planet), `prob_ew`, `prob_galaxy`, `prob_gdor`, `prob_hb`, `prob_l`, `prob_lpv`, `prob_m`, `prob_microlensing`, `prob_n`, `prob_other`, `prob_rcb`, `prob_rr`, `prob_rrab`, `prob_rrc`, `prob_rrd`, `prob_rs`, `prob_rv`, `prob_s`, `prob_sdb`, `prob_sdor`, `prob_sn`, `prob_solarlike`, `prob_spb`, `prob_sxari`, `prob_syst`, `prob_t2cep`, `prob_wd`, `prob_wr`, `prob_yso`, `prob_zzlep`.

### 6.3 `vari_rad_vel_statistics` [TAP] (25.19.14, pp. 2657-2662) and `vari_epoch_flags` [DataLink] (25.19.7, pp. 2625-2626)
- **`vari_rad_vel_statistics` (20 columns, using only `vari_epoch_flags.rv_used = true`):** `solution_id`, `source_id`, `num_selected_rv` (short), `mean_obs_time_rv` (BJD in TCB $- 2\,455\,197.5$ d), `time_duration_rv` (d), `min_rv`, `max_rv`, `mean_rv`, `median_rv`, `range_rv`, `trimmed_range_rv`, `std_dev_rv`, `skewness_rv`, `kurtosis_rv`, `mad_rv`, `abbe_rv`, `iqr_rv`, `stetson_rv`, `std_dev_over_rms_err_rv`, `outlier_median_rv`.
- **`vari_epoch_flags` `[DL: EPOCH_FLAGS_VARI]` (9 columns):** `solution_id`, `source_id`, `transit_id`, `g_ccd_used` (`boolean[10]`), `g_rfov_ccd_used` (`boolean[10]`), `bp_used`, `rp_used`, `grvs_used`, `rv_used`.

### 6.4 `vari_compact_companion` [TAP] (25.19.5, pp. 2612-2615) and `vari_eclipsing_binary` [TAP] (25.19.6, pp. 2616-2624)
- **`vari_compact_companion` (26 columns):** ellipsoidal-modulation compact companion candidates: `period`, `t0_g/bp/rp`, `harmonic_model_params_g/bp/rp` (`float[6]`, mag), `model_mean_g/bp/rp` (all with `*_error`), `mod_min_mass_ratio`, `mod_min_mass_ratio_one_sigma` (15.9th pct), `mod_min_mass_ratio_three_sigma` (0.135th pct), `alpha` (ellipsoidal coefficient).
- **`vari_eclipsing_binary` (50 columns):** `global_ranking` ($[0,1]$), `reference_time`, `frequency` (d$^{-1}$), `geom_model_reference_level`, `geom_model_gaussian1/2_phase/sigma/depth`, `geom_model_cosine_half_period_amplitude/phase`, `model_type`, `num_model_parameters`, `reduced_chi2`, `derived_primary/secondary_ecl_phase/duration/depth`, `frequency_rv_consistency_flag`, `sample_classification`, `bp_usable`, `rp_usable`, `delta_global_ranking_bp/rp_min_g`, `g_skewness`, `g_signal_to_noise`, `g_median`, `g_num_obs`, `classification_score`.

### 6.5 `vari_summary` [TAP] (25.19.18, pp. 2693-2724)
132 columns summarizing all variability time series and SOS table memberships:
- **Per-band statistics (5 bands: `g_fov`, `bp`, `rp`, `grvs`, `gccd`):** `num_selected_*`, `mean_obs_time_*`, `time_duration_*`, `min_mag_*`, `max_mag_*`, `mean_mag_*`, `median_mag_*`, `range_mag_*`, `trimmed_range_mag_*`, `std_dev_mag_*`, `skewness_mag_*`, `kurtosis_mag_*`, `mad_mag_*`, `abbe_mag_*`, `iqr_mag_*`, `stetson_mag_*` (omitted for `gccd`), `std_dev_over_rms_err_mag_*`, `outlier_median_*`, plus flux moments (`mean/median/std_dev/skewness/kurtosis_flux_*`) for `g_fov`, `bp`, `rp`.
- **Two-band indices (9 columns):** `stetson_mag_g_bp`, `stetson_mag_g_rp`, `stetson_mag_bp_rp`, `pearson_mag_g_bp/g_rp/bp_rp`, `spearman_g_bp/g_rp/bp_rp`.
- **17 SOS membership booleans:** `in_vari_classifier_result`, `in_vari_classifier_feature`, `in_vari_gvd_classifier_feature`, `in_vari_unsupervised`, `in_vari_rrlyrae`, `in_vari_cepheid`, `in_vari_planetary_transit`, `in_vari_short_timescale`, `in_vari_long_period_variable`, `in_vari_eclipsing_binary`, `in_vari_rotation_modulation`, `in_vari_flaring_star`, `in_vari_pms_oscillator`, `in_vari_agn`, `in_vari_yso`, `in_vari_microlensing`, `in_vari_compact_companion`.

## Using it

**ADQL: join `gaia_exoplanet_candidates` with unioned `nss_two_body_orbit` (+ `_supp`), `nss_masses` (+ `_supp`), and K1A0 validation criteria (untested)**
```sql
SELECT c.source_id, c.gaia_candidate_id, c.known_system, c.origin,
       o.solution_type, o.period, o.period_error, o.eccentricity,
       o.inclination, o.semi_major_axis, o.significance, o.tuwe,
       m.m1, m.m2, m.exoplanet_candidate_hrd_proba,
       v.gold_sample, v.strict_sample, v.p_dark, v.m2_dark, v.dbic_k0
FROM gaiadr4.gaia_exoplanet_candidates AS c
JOIN (
    SELECT * FROM gaiadr4.nss_two_body_orbit
    UNION ALL
    SELECT * FROM gaiadr4.nss_two_body_orbit_supp
) AS o ON c.source_id = o.source_id
LEFT JOIN (
    SELECT * FROM gaiadr4.nss_masses
    UNION ALL
    SELECT * FROM gaiadr4.nss_masses_supp
) AS m ON c.source_id = m.source_id
LEFT JOIN gaiadr4.nss_orbital_alternative_validation_criteria_k1_a0 AS v
       ON c.source_id = v.source_id
WHERE v.gold_sample = 'true'
```

**ADQL: screen bright stars for RV-variable exoplanet/binary hosts with epoch data available (untested)**
```sql
SELECT g.source_id, g.ra, g.dec, g.parallax - g.tentative_parallax_bias AS plx_corr,
       g.phot_g_mean_mag, g.astrometric_gof_al,
       r.radial_velocity_single, r.radial_velocity_single_error,
       r.rv_chisq_pvalue, r.rv_amplitude_robust, r.rv_nb_stat_transits_robust,
       f.has_epoch_astrometry, f.has_epoch_rv
FROM gaiadr4.gaia_source AS g
JOIN gaiadr4.all_source_rvs AS r USING (source_id)
JOIN gaiadr4.all_source_flags AS f USING (source_id)
WHERE g.phot_g_mean_mag < 12
  AND r.radial_velocity_single_is_valid = 'true'
  AND r.rv_assumed_sb2 = 'false'
  AND r.rv_chisq_pvalue < 0.001
  AND f.has_epoch_astrometry = 'true'
  AND f.has_epoch_rv = 'true'
```

**Python: fetch `EPOCH_ASTROMETRY` and `EPOCH_FLAGS_NSS` via Astroquery DataLink (untested)**
```python
from astroquery.gaia import Gaia

source_ids = [1234567890123456789]  # replace with DR4 source_id
dl_astro = Gaia.load_data(ids=source_ids, data_release='Gaia DR4',
                          retrieval_type='EPOCH_ASTROMETRY',
                          data_structure='INDIVIDUAL')
dl_flags = Gaia.load_data(ids=source_ids, data_release='Gaia DR4',
                          retrieval_type='EPOCH_FLAGS_NSS',
                          data_structure='INDIVIDUAL')
```

## Caveats
- **Missing `_supp` union:** querying only `nss_two_body_orbit`, `nss_acceleration_astro`, `nss_multiple_orbits`, `nss_resolved_pair`, or `nss_masses` silently drops late-added bright-star solutions in the `*_supp` tables (pp. 2192, 2201, 2223, 2253, 2280).
- **Angle unit mismatch across tables:** `nss_two_body_orbit` and `rvs_two_body_orbit` store `inclination`, `arg_periastron`, and `pos_ascending_node` in **degrees**, whereas `rv_combined_orbital_solutions`, `rv_constrained_single_systems`, and `rv_constrained_multiple_systems` store them in **radians** (pp. 2254-2279, 2394, 2403, 2423).
- **Parallax bias sign:** subtract `tentative_parallax_bias` from `parallax` in `gaia_source` (p. 1652).
- **`ruwe` nulls:** `ruwe` is null for 2p, SEAPipe, CF, `nss_two_body_orbit`, `nss_vim_fl`, `nss_multiple_orbits`, and non-Jerk `nss_acceleration_astro`; prefer `astrometric_gof_al` for general goodness-of-fit comparisons (p. 1660).
- **`rvs_two_body_orbit` validity:** preliminary LIA orbits include systems not confirmed by NSS; reject any row whose `all_source_rvs.radial_velocity_single_is_valid = False` (p. 2556).
- **Multiple rows per `source_id` in `vari_classifier_result`:** filter `classifier_name = 'Ovr'` to avoid duplicate rows from `'OvrCv'`, `'Multiclass'`, and `'MulticlassCv'` (p. 2607).
- **`nss_epoch_flags` known issues:** Chapter 25 explicitly notes known issues documented on ESA COSMOS for `nss_epoch_flags` (p. 2193); check the known-issues page before relying on it blindly.

## Thesis angle (astrometry and exoplanets)
For an exoplanet and astrometry thesis, the core DR4 working stack is seven tables:
1. **`gaia_source` + `all_source_flags`:** host star astrometry (`parallax - tentative_parallax_bias`, `astrometry_origin`, `astrometric_params`, `astrometric_gof_al`) and DataLink availability flags (`has_epoch_astrometry`, `has_epoch_rv`).
2. **`gaia_exoplanet_candidates`:** 7-column entry point indexing all 9 595 ASOI/RVOI/TROI candidates and known false positives (`comments`).
3. **`nss_two_body_orbit` (+ `_supp`) & `nss_multiple_orbits` (+ `_supp`):** astrometric/spectroscopic orbital elements and `tuwe`.
4. **`nss_masses` (+ `_supp`) & `nss_orbital_alternative_validation_criteria_k1_a0` / `_k1_a23` / `_k2_a0`:** `gold_sample`, `strict_sample`, `p_dark`, `m2_dark`, scan-angle $3\psi$ harmonic vetting (`scanangle_ampl_h3`), `hill_ratio`, and `mutual_inclination_posterior`.
5. **`rv_combined_orbital_solutions` & `rv_constrained_*_systems`:** benchmark joint RV+Gaia solutions for known giant planets.
6. **`epoch_astrometry` + `nss_epoch_flags` [DataLink]:** raw 10-CCD LPC measurements to refit orbits jointly with external RV/imaging data (see [[Fitting Gaia DR4 epoch astrometry yourself, observation variance and the Gaiasupdate tool]]).
7. **`all_source_rvs` + `rvs_epoch_parameters_single` [DataLink] + `vari_planetary_transit`:** RV constancy/time-series screening and SparseBLS transit candidates.

## Points to remember
- Prefix all DR4 TAP tables with `gaiadr4.`; check `all_source_flags` (`has_epoch_*`, `non_single_star`, `in_ap_*`) before issuing DataLink downloads.
- Always `UNION ALL` the five `nss_*_supp` tables with their main tables (`nss_two_body_orbit`, `nss_acceleration_astro`, `nss_multiple_orbits`, `nss_resolved_pair`, `nss_masses`) to avoid missing bright-star solutions.
- In `gaia_source`, check `astrometry_origin`, `astrometric_params`, and `unreliable_astrometry`, and **subtract** `tentative_parallax_bias` from `parallax`.
- `ruwe` is renormalized for 6 parameters ($\nu = N_\mathrm{good,AL}-6$) and is null for 2p, SEAPipe, CF, and almost all NSS tables; `astrometric_gof_al` is the better general fit statistic in DR4.
- `epoch_astrometry` stores 10-element per-CCD arrays `[SM, AF1..AF9]` (10th element null on row 4) in local plane coordinates (`centroid_pos_al`, `centroid_pos_ac`) with `ra0`, `dec0` repeated per transit.
- `gaia_exoplanet_candidates` is only 7 columns wide: join it on `source_id` to `nss_two_body_orbit` (+ `_supp`), `nss_masses` (+ `_supp`), `nss_orbital_alternative_validation_criteria_*`, and `vari_planetary_transit`.
- Watch angle units: `nss_two_body_orbit` and `rvs_two_body_orbit` use degrees, whereas `rv_combined_orbital_solutions` and `rv_constrained_*` use radians (with asymmetric `_error_p`/`_error_m`).
- In `all_source_rvs`, always require `radial_velocity_single_is_valid = 'true'`; use `rv_chisq_pvalue` and the `*_robust` time-series stats to screen RV variability before downloading `EPOCH_PARAMETERS_RVS_SINGLE`.
- `rvs_mean_spectrum` and `rvs_epoch_spectrum` store 961-element normalized flux arrays spanning 846-870 nm in 0.025 nm steps.
- In `vari_classifier_result`, filter `classifier_name = 'Ovr'` for a unique classification per source; `vari_summary` has 132 columns including 17 `in_vari_*` membership booleans.

## Questions to check yourself
1. Why do `nss_two_body_orbit_supp`, `nss_acceleration_astro_supp`, `nss_multiple_orbits_supp`, `nss_resolved_pair_supp`, and `nss_masses_supp` exist, and which stars are most affected?
2. Which sign convention applies to `gaia_source.tentative_parallax_bias`?
3. Why does the DR4 documentation say `astrometric_gof_al` is generally more useful than `ruwe` starting with DR4?
4. What do the 10 array elements in `epoch_astrometry.centroid_pos_al` represent, and when is the 10th element null?
5. Why is `gaia_exoplanet_candidates` only 7 columns wide, and what are its five `origin` selection pointers?
6. What key exoplanet-vetting diagnostics live in `nss_orbital_alternative_validation_criteria_k1_a0` and `_k2_a0` that are not in `nss_two_body_orbit`?
7. What unit trap occurs when comparing orbital angles between `nss_two_body_orbit` and `rv_combined_orbital_solutions`?
8. What validity caveat applies to `rvs_two_body_orbit`?
9. Why should you filter `classifier_name = 'Ovr'` when querying `vari_classifier_result`?
10. Which DataLink retrieval types fetch epoch astrometry, NSS epoch masks, single-star epoch RVs, and mean RVS spectra?

> [!example]- Answers
> 1. They hold NSS solutions missed in the nominal DR4 workflow and added late for completeness, with identical schemas to the main tables; bright stars are the most affected (p. 2192, p. 2280).
> 2. Subtract `tentative_parallax_bias` from `parallax` to obtain the bias-corrected parallax (p. 1652).
> 3. Because `ruwe` is null for 2p, SEAPipe, CF, `nss_two_body_orbit`, `nss_vim_fl`, `nss_multiple_orbits`, and non-Jerk `nss_acceleration_astro`, whereas `astrometric_gof_al` accounts for degrees of freedom $\nu$ and is Gaussianised (p. 1660).
> 4. `[SM, AF1, AF2, ..., AF9]`. The 10th element (AF9) is null on CCD row 4, where WFS2 replaces AF9 (p. 1783).
> 5. It is a compact master PV index table meant to be joined on `source_id` to NSS and variability tables. The five `origin` pointers are `ExoProba`, `LowmassProba`, `M2Upper`, `PDark`, and `KnownOrbit` (p. 2309 to p. 2310).
> 6. `strict_sample`, `gold_sample`, BIC margins (`dbic_k0`, `dbic_k1_hp`), periodogram FAP, 3rd scan-angle harmonic amplitude (`scanangle_ampl_h3`), HRD dark-companion probability (`p_dark`), dark-inversion mass in $M_J$ (`m2_dark`), and in `_k2_a0` the Hill stability ratio (`hill_ratio`) and 180-bin `mutual_inclination_posterior` (p. 2370 to p. 2380).
> 7. `nss_two_body_orbit` stores `inclination`, `arg_periastron`, and `pos_ascending_node` in degrees, whereas `rv_combined_orbital_solutions` and `rv_constrained_*` store them in radians (p. 2394).
> 8. It contains preliminary LIA solutions (some unconfirmed in NSS), and any source with `all_source_rvs.radial_velocity_single_is_valid = False` is considered to have an invalid `rvs_two_body_orbit` solution (p. 2556).
> 9. Because `vari_classifier_result` can hold up to four rows per source (`Ovr`, `OvrCv`, `Multiclass`, `MulticlassCv`); `'Ovr'` is published for all sources and gives a unique row per source (p. 2607).
> 10. `EPOCH_ASTROMETRY`, `EPOCH_FLAGS_NSS`, `EPOCH_PARAMETERS_RVS_SINGLE`, and `MEAN_SPECTRUM_RVS` (pp. 1783, 2193, 2527, 2546).

## Linked References
- [[Gaia_DR4_MOC]]
- [[01_Introduction_to_Gaia_DR4]]
- [[10_Variability_Processing]]
- [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
- [[14_Gaia_ESA_Archive_and_Performance_Verification]]
- [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]]
- [[Gaia DR4 astrometric_params bit code, from 2-parameter to orbital, acceleration and VIM solutions]]
- [[RUWE in Gaia DR4, renormalised for six parameters, null for NSS solutions, with astrometric_gof_al as the better fit statistic]]
- [[Epoch astrometry in Gaia DR4, per-transit local plane coordinates that let you refit the astrometry yourself]]
- [[Fitting Gaia DR4 epoch astrometry yourself, observation variance and the Gaiasupdate tool]]
- [[The dr3_neighbourhood table and the probable_match rule for linking Gaia DR4 sources to DR3]]
- [[Planetary transit detection in sparse Gaia photometry and the vari_planetary_transit table]]
- [[Gaia DR4 Performance Verification tables, peer-reviewed convenience catalogues including gaia_exoplanet_candidates]]
- [[Gaia DR4 NSS supplementary tables (_supp) and why bright-star queries must union them]]
- [[Gaia DR4 exoplanet pipeline, OrbitalAlternative solutions, BIC model choice and the five filters]]
- [[Low-mass and exoplanet candidate HRD probabilities in Gaia DR4 nss_masses, how a planet candidate is flagged]]
- [[TUWE, the transit unit-weight error that inflates binned along-scan uncertainties in Gaia DR4 NSS processing]]
- [[BIC model selection in Gaia DR4 NSS processing, the Delta BIC of 10 and the simplest-model rule]]
- [[Thiele-Innes constants and Campbell elements, the conversion and why Gaia DR4 publishes Campbell elements]]
- [[Scan-angle model test for spurious Gaia astrometric binaries, SA_ASTRO_3PSI and SA_PHOTO_2PSI]]
- [[Validating Gaia DR4 astrometric exoplanets with radial velocities and proper motion anomalies]]
- [[Mutual inclinations of triple systems and von Zeipel-Lidov-Kozai peaks in Gaia DR4]]
- [[Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude]]
- [[RVS slitless spectrum deblending by SVD, noise amplification, and DR4 per-transit flags]]
- [[Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class]]
- [[Gaia ESA Archive access in DR4, TAP and ADQL for tables, DataLink for epoch products and bulk Parquet download]]
