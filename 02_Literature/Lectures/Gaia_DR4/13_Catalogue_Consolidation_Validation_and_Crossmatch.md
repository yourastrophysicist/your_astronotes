---
layout: "default"
title: "13_Catalogue_Consolidation_Validation_and_Crossmatch"
---
# 13_Catalogue_Consolidation_Validation_and_Crossmatch

Gaia DR4 documentation, release 1.0 (ESA/DPAC, 2026), Part IV, Chapters 18 (Consolidation), 19 (Validation), 20 (Cross-match with external catalogues), 21 (Cross-match with Gaia DR3), and 22 (Catalogue statistics and plots).
Reference index [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read in full: Chapter 18 (doc pp. 1335-1374), Chapter 19 across all validation sections 19.1 to 19.22 (pp. 1375-1421), Chapters 20 and 21 (pp. 1422-1430), `gaia_source` statistics Table 22.1 (pp. 1431-1437), and Chapter 22 figure captions (pp. 1582-1626). Table 18.15 (p. 1357) has blank count cells in the PDF itself for `VIMA2` and `VIMA4`; noted explicitly. Page links are PDF pages (printed page + 8).

## Why this matters
In Gaia DR4, `gaia_source` is no longer the homogeneous output of one pipeline. A row in `gaia_source` can carry an NSS orbital astrometry solution, a SEAPipe or crowded-field parallax, a variable-star mean magnitude, or a binary systemic radial velocity, and you must inspect the `*_origin` columns to know what you are using. Part IV also documents the global, cross-pipeline validation of all 100+ tables (exposing concrete bugs in NSS, variability, XP, RVS, ISM, and gaps), explains why ~3% of DR3 `source_id` values changed, and gives the exact SQL recipe to reach 2MASS, Pan-STARRS, and AllWISE now that DR4 ships no external cross-matches.

## 1. Data integration (Chapter 18.2)
The Main Database (MDB) Integrator merges outputs from all DPAC pipelines by `source_id` (doc p. 1336). For astrometry, it combines the Cycle-3 source list, Cycle-4 cross-match updates (IDU-04 merges, splits, deletions), and AGIS-04 solutions:
- **Total integrated sources:** **2 793 009 568** sources, each with at least one observation (Table 18.1, p. 1337). IDU-04 added 463 619 087 new sources, 7 274 104 from merges, and 111 421 174 from splits.
- **AGIS-04.8.1 updates:** 2 720 045 168 sources (97.4%) received an AGIS-04 solution with at least two parameters; 72 964 400 retained prior-cycle positions/proper motions to preserve time series (pp. 1337-1338).
- **Solution types (Table 18.2, p. 1338):** 865 078 646 two-parameter (2p) and 1 854 966 522 six-parameter (6p). There is no cycle mixing per source: a 2p AGIS-04 solution removes an older AGIS-03 proper motion.
- **Proper motion origins (Table 18.4, p. 1339):** AGIS-04 66.41%, none 33.58%.
- **RVS and photometry (pp. 1339-1340):** 312 247 580 radial velocities reach the integrator, of which **84 672 577** are valid. 2 318 879 865 sources have both $G_{\mathrm{BP}}$ and $G_{\mathrm{RP}}$, while 403 881 533 have neither (Table 18.6).

## 2. Source consolidation and SCON (Chapter 18.3)
Five pipelines generate independent `source_id` pools with distinct bit layouts inside the 64-bit integer (pp. 1341-1343):

| Pipeline | Archive table | Source IDs | Consolidated in SCON? |
|---|---|---|---|
| Nominal cross-match (XM) | `all_source_astrometry` | 2 793 009 568 | Yes (base) |
| Source environment (SEAPipe) | `gaia_source_environment` | 217 242 690 | Yes (XM1, XM3) |
| Crowded field (CF, 9 regions) | `crowded_field_source` | 19 719 087 | Yes (XM2, XM3) |
| Very bright stars (VBS) | `bright_source_astrometry` | 49 | No (positional `matched_source_id` only) |
| Lensed quasars (GravLens) | `grav_lens_component` | 7 286 992 | No (positional `matched_source_id` only) |

![gdr4 doc13 sourceid bits](../../../assets/images/gdr4_doc13_sourceid_bits.png)
*Fig. 18.1 of the DR4 documentation, p. 1343. Bit structure of 64-bit `source_id` types: HEALPix level 12 (top bits), DPC code, 25-bit running number, and component number. Main, CF, and VBS IDs are even; SEAPipe and GravLens components are odd and reuse the parent running number.*

The **Source Consolidator (SCON)** executes three pairwise cross-matches (p. 1343):
- **XM1:** nominal XM vs SEAPipe (stored in `all_source_match`).
- **XM2:** nominal XM vs CF (stored in `all_source_match`).
- **XM3:** SEAPipe vs CF (stored in `crowded_field_source_environment_match`).

Unmatched SEAPipe and CF sources are added to `gaia_source` as new entries. In XM1 (pp. 1344-1345), internal SEAPipe duplicates within 80 mas are resolved first (4 925 561 losers), then matched to XM within **120 mas** (~11% of SEAPipe sources remain unmatched). When an AGIS 6p solution meets a SEAPipe 5p solution, the winner is chosen by comparing the combined astrometric precision metric (eq. 18.1, p. 1345):
$$\mathrm{QUADSUM} = \sqrt{\sigma^2_{\mu_{\alpha*}} + \sigma^2_{\mu_\delta} + (0.445\,\sigma_\varpi)^2}.$$

> [!math]- Derivation: why the 0.445 weight on parallax error in QUADSUM (my step)
> Over a baseline $T \approx 5.5\ \mathrm{yr}$, proper-motion precision scales as $\sigma_\mu \sim \sigma_\varpi / (T/\sqrt{12}) \approx 0.63\,\sigma_\varpi$ (or empirically $\sigma_{\mu_\alpha} \approx 0.556\,\sigma_\varpi$, $\sigma_{\mu_\delta} \approx 0.496\,\sigma_\varpi$ from GOG, Chapter 2). Weighting $\sigma_\varpi$ by $0.445$ places parallax uncertainty on the same numerical scale as the two proper-motion uncertainties (in mas yr$^{-1}$) so neither dominates the Euclidean sum.

The ratio $\mathrm{QUADSUM}_{\mathrm{AGIS}} / \mathrm{QUADSUM}_{\mathrm{SEAPipe}}$ is stored as `astrometric_error_ratio`; ratios $> 1$ make SEAPipe win. SEAPipe "secondary" components never win over AGIS because their formal errors were not computed accurately.

**SCON known bug (p. 1344):** The `matched` column in `gaia_source_environment` flags 32 753 330 unmatched sources, whereas the true unmatched count is 24 788 330; **7 965 000** sources marked `matched = false` actually have a match in `all_source_match`.

## 3. Parameter consolidation for `gaia_source` (Chapter 18.4)
The Consolidation Integrator (COIN) supersedes core single-star pipeline values whenever a specialised pipeline provides a better model (pp. 1353-1363). See [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]].

| Quantity | Default core table | Can be superseded by | Origin column |
|---|---|---|---|
| Astrometry | `all_source_astrometry` (AGIS) | NSS, SEAPipe, CF | `astrometry_origin` |
| $G$ photometry | `all_source_photometry` (PhotPipe) | VariPipe (Cepheid, RR Lyrae, EB), SEAPipe, CF | `g_photometry_origin` |
| $G_{\mathrm{BP}}$, $G_{\mathrm{RP}}$ | `all_source_photometry` | VariPipe (only if both bands provided) | `colour_origin` |
| Radial velocity | `all_source_rvs` (RVS) | VariPipe (Cepheid, RR Lyrae), NSS, LIA (`rvs_two_body_orbit`) | `radial_velocity_origin` |
| `vbroad` | `all_source_rvs` | ESP-HS (`ap_hot`) | `vbroad_origin` |
| $T_{\mathrm{eff}}, \log g, [\mathrm{M/H}]$ | GSP-Phot (`ap_xp`) | RR Lyrae `[M/H]`, ESP-CS, ESP-HS, GSP-Spec, ESP-UCD | `ap_origin` |
| $A_G, E(BP-RP)$ | GSP-Phot (`ap_xp`) | RR Lyrae, ESP-ELS | `extinction_origin` |

### 3.1 Astrometry consolidation (18.4.1)
![gdr4 doc13 astrometry tree](../../../assets/images/gdr4_doc13_astrometry_tree.png)
*Fig. 18.4 of the DR4 documentation, p. 1356. Astrometry decision tree for `gaia_source`: eligible NSS solutions supersede first, then SCON resolves AGIS vs SEAPipe vs CF, unmatched SEAPipe/CF sources are added, and duplicate/quality filters run last.*

Rules (p. 1355):
1. Eligible NSS solutions from `nss_acceleration_astro`, `nss_two_body_orbit`, `nss_vim_fl`, or `nss_multiple_orbits` supersede AGIS (`nss_resolved_pair` is not used in DR4).
2. Otherwise SCON selects between AGIS, SEAPipe, and CF (1708 unmatched SEAPipe secondaries with parent distance $> 2$ arcsec or formal error $< 1.6\ \mu$as are excluded).
3. When SEAPipe or CF wins, the nominal `source_id` in `gaia_source` is preserved and the winning pipeline ID is recorded in `winning_source_id_astro`. Correlations in `gaia_source` cover only the first 5 or 6 parameters; fetch full orbital covariances from the table named in `astrometry_origin`.

In total, **77 533 931** AGIS solutions were superseded (p. 1356). Complete breakdown from Table 18.15 (p. 1357):

| `astrometry_origin` | `astrometric_params` | Records | Model type |
|---|---|---|---|
| `all_source_astrometry` | 3 | 142 225 512 | AGIS 2-par |
| `all_source_astrometry` | 95 | 1 759 109 251 | AGIS 6-par |
| `gaia_source_environment` | 31 | 81 332 459 | SEAPipe 5-par |
| `crowded_field_source` | 3 | 1 522 628 | CF 2-par |
| `crowded_field_source` | 95 | 8 663 650 | CF 6-par |
| `nss_two_body_orbit` | 2079 | 4 167 265 | Orbital |
| `nss_two_body_orbit` | 6175 | 178 | VIMO |
| `nss_acceleration_astro` | 2015 | 2 995 624 | JerkColour (10-par) |
| `nss_acceleration_astro` | 4575 | *(blank in PDF)* | VIMA2 |
| `nss_acceleration_astro` | 6111 | *(blank in PDF)* | VIMA4 |
| `nss_multiple_orbits` | 2079 | 1 065 | OrbitalAlternative |
| `nss_multiple_orbits` | 2463 | 8 678 | OrbitalAlternativeAcceleration |
| `nss_multiple_orbits` | 3999 | 4 070 | OrbitalAlternativeJerk |
| `nss_vim_fl` | 4127 | 4 127 | VIMFL |

See [[Gaia DR4 astrometric_params bit code, from 2-parameter to orbital, acceleration and VIM solutions]].

### 3.2 Photometry, RV, and AP consolidation
- **Photometry (pp. 1357-1358):** 4 686 947 PhotPipe $G$ solutions were superseded; when Cepheid and RR Lyrae solutions both exist, RR Lyrae wins; winning SEAPipe/CF IDs go into `winning_source_id_phot`.
- **Radial velocity (pp. 1359-1360):** 966 990 RVS velocities were superseded (VariPipe > NSS spectroscopic > LIA `rvs_two_body_orbit` > RVS). Only valid RVs enter `gaia_source`; `rv_invalid_reason` and `vbroad_invalid_reason` explain missing values.
- **Astrophysical parameters (pp. 1360-1363):** GSP-Spec supersedes GSP-Phot for FGKM stars only when `radial_velocity_error` $< 3\ \mathrm{km\ s}^{-1}$, `vbroad` $< 20\ \mathrm{km\ s}^{-1}$, and RVS $\mathrm{S/N} > 20$. 986 813 543 sources take both AP and extinction from `ap_xp` (Table 18.18). See [[Consolidated astrophysical parameters in Gaia DR4 gaia_source and the ap_origin flag]].

![gdr4 doc13 phot tree](../../../assets/images/gdr4_doc13_phot_tree.png)
*Fig. 18.5 of the DR4 documentation, p. 1358. Photometry consolidation decision tree: unmatched SEAPipe/CF sources are added, and eligible VariPipe solutions (RR Lyrae, Cepheid, EB) supersede PhotPipe.*

![gdr4 doc13 rv tree](../../../assets/images/gdr4_doc13_rv_tree.png)
*Fig. 18.6 of the DR4 documentation, p. 1360. Radial velocity consolidation decision tree: VariPipe (RR Lyrae, Cepheid) takes top priority, followed by NSS spectroscopic, then LIA (`rvs_two_body_orbit`), then single-star RVS.*

![gdr4 doc13 ap tree](../../../assets/images/gdr4_doc13_ap_tree.png)
*Fig. 18.7 of the DR4 documentation, p. 1362. Astrophysical parameter consolidation decision tree across RR Lyrae, ESP-CS, ELS/OBA/FGKM/C-star branches (ESP-HS, GSP-Spec criterion), UCD, and GSP-Phot.*

### 3.3 Known consolidation issues in `gaia_source` (18.4.2)
From pp. 1362-1363 (see [[Known gaia_source problems in Gaia DR4, NSS sources without parallax and duplicate pairs within 120 mas]]):
1. **NSS missing-astrometry bug (~3.5M sources):** All 2 995 624 `JerkColour`, 539 790 `OrbitalPoorlyConstrained`, and 1 108 `AstroSpectroSB2` rows have **null parallax and proper motion in `gaia_source`**; read them directly from `nss_acceleration_astro` or `nss_two_body_orbit`.
2. **Flag/bias mismatch:** `unreliable_astrometry` and `tentative_parallax_bias` differ between `gaia_source` and `all_source_astrometry` for 92 554 sources because they depend on $G$ and $G$ can be superseded.
3. **Photometry flag mismatch:** ~33 000 sources have `unreliable_g_photometry = false` in `gaia_source` but flagged true in `all_source_photometry` (the latter is believed correct).
4. **Residual duplicates (< 120 mas):** ~88 000 SEAPipe/CF pairs matched to each other but not to nominal XM entered `gaia_source` as close duplicates (some CF pairs have separation 0).
5. **Dropped SEAPipe/CF winners (~3M sources):** ~3 million sources whose better SEAPipe/CF astrometry lost an AGIS duplicate resolution were excluded from `gaia_source`.

## 4. Filtering, partitioning, and table counts (Chapter 18.5)
- **Quality vs completeness (p. 1366):** `gaia_source` requires *both* eligible astrometry and eligible photometry. Nearly 9 million sources with good astrometry but no PhotPipe photometry, and nearly 41 million with good photometry but no AGIS astrometry, are excluded. Good AGIS/CF astrometry requires: error-ellipse semi-major axis $< 100$ mas, converged, $\ge 5$ observations, not spurious, and not duplicate. Alternative pipelines selected by COIN are treated as always good.
- **Partitioning and format (pp. 1367-1370):** Partitioned into 1788 variable-level HEALPix tiles (levels 2 to 6, $\le 3.5\times 10^6$ `all_source_astrometry` rows per tile) and published exclusively in **VOParquet** (Apache Parquet with embedded VOTable header).
- **Selected table counts (Table 18.19, pp. 1371-1374):**

| Table | Rows | Size |
|---|---|---|
| `gaia_source` | 2 000 033 276 | 586 GB |
| `gaia_source_with_rv` | 84 325 724 | 29 GB |
| `all_source_astrometry` | 2 793 009 568 | 610 GB |
| `epoch_astrometry` | 129 625 750 708 | 62 TB |
| `epoch_astrometry_golden_sample` | 7 213 483 663 | 3.6 TB |
| `epoch_photometry` | 121 845 163 512 | 7.2 TB |
| `dr3_neighbourhood` | 2 448 832 159 | 29 GB |
| `nss_two_body_orbit` | 5 901 111 | 2.7 GB |
| `nss_acceleration_astro` | 3 365 947 | 1.2 GB |
| `nss_multiple_orbits` | 16 681 | 128 MB |
| `nss_masses` | 4 323 300 | 171 MB |
| `nss_resolved_pair` | 22 829 105 | 8.4 GB |
| `gaia_exoplanet_candidates` | 9 595 | 138 kB |
| `vari_planetary_transit` | 1 007 | 8.6 MB |
| `bh_two_body_orbit` | 126 | 117 kB |
| `nearest_stars_dynamics` | 1 077 | 666 kB |

## 5. Global catalogue validation (Chapter 19)
Chapter 19 documents the independent, transversal validation across DR4's 100+ tables (main paper: [[DPACP-215_Catalogue_Validation]]). Performance-verification tables did not pass through this global validation.

### 5.1 Methods (19.2, pp. 1376-1379)
1. Per-column statistics (nulls, min/max, mean/std, robust scatter estimate from 10th/90th percentiles, kurtosis).
2. Internal consistency (NaN/range rules, logical relations, cross-pipeline agreement, time-gap checks, negative-parallax checks, QSO spatial isotropy).
3. Comparison with GOG 21 simulations on HEALPix level 6 vs $G$.
4. External catalogues (Gaia-ESO open clusters, HST globular cluster proper motions from Libralato et al. 2022, OGLE-IV, MPCORB, Planck).
5. Statistical diagnostics: two-sample Kolmogorov-Smirnov, Jensen-Shannon divergence, UMAP, t-SNE (for RVS spectra), and local Moran's I.

### 5.2 Key table-by-table findings (19.3-19.22, pp. 1379-1421)

| Domain / Table | Validation summary and concrete caveats | Page |
|---|---|---|
| **Astrometry & `epoch_astrometry`** (19.3-19.5) | Hard resolution limit 120 mas broken by consolidation duplicates; PySpark refit of ~2M sources from 129.6B `epoch_astrometry` transits reproduces `all_source_astrometry` within errors; `bright_source_epoch_astrometry` matches `bright_source_astrometry` counts. | 1379-1385 |
| **Crowded fields** (19.6) | 19 719 087 sources, 662 551 394 $G$-band epochs; 0% NaN/flux-ratio inconsistency; noise inflation: 86.9% PASS, 9.9% WARN, 3.212% FAIL. Compare CF photometry only to `all_source_photometry` with `quality_flag = 0`. | 1385-1387 |
| **NSS** (19.7) | `nss_multiple_orbits`: 294 of 16 681 rows have correlations far outside $[-1,1]$; 19 have errors up to $10^{10}$ mas and entered `gaia_source`. `nss_two_body_orbit`: some `OrbitalAlternative` rows have `arg_periastron` in $[-180,180]$ deg instead of $[0,360]$ deg. | 1387-1388 |
| **Photometry** (19.9) | `epoch_photometry` (2.75M sample): null rates 0.09% ($G$), 16.11%/22.32% ($G_{\mathrm{BP}}$ flux/mag), 17.42%/18.82% ($G_{\mathrm{RP}}$); $\lvert z\rvert>5$ outliers <1% per band. `epoch_photometry_ccd`: `phot_ccd_proc_flags` bit 6 is set on many AF transits from unpropagated IDU flags, causing fewer PhotPipe than AGIS observations. | 1389-1392 |
| **XP spectra** (19.10) | `xp_continuous_mean_spectrum`: 51 BP + 55 RP optimized B-spline coefficients; ~1% have poorly conditioned/numerically singular covariance matrices; sharp edge emission lines smoothed out. `xp_epoch_spectrum`: 60 samples, uncalibrated across epochs, unmasked 4-sample charge injections, small CCD-row/gate pseudo-wavelength shifts (fix in GaiaXPy). | 1393-1394 |
| **RVS & RVS spectra** (19.11-19.12) | Wide-binary check confirms contamination triangular pattern; `rvs_epoch_parameters_single` computed for $G_{\mathrm{RVS}}\le 14$ (metadata only fainter); `rvs_epoch_spectrum` is not post-processed/invalidated and can contain huge normalised values; single bad epoch can distort `rvs_mean_spectrum`. | 1395-1398 |
| **SSOs** (19.13) | 434 237 asteroids, 42 natural satellites, 314 comets, 1 957 unidentified (`number_mp = 0` for non-asteroids; 6 shared names: Europa, Rhea, Dione, Io, Titania, Leda). 5 013 `sso_alerts`. Uranian satellites AL residuals 1-2 mas (15 mas offset vs DE442 = ephemeris error). `sso_xp_epoch_spectrum` has 10-15% masked samples (inspect case-by-case); `sso_reflectance_spectrum` (100 648 spectra, $\ge 3$ epochs) best in 480-970 nm, degraded $< 480$ nm and at 1010 nm. | 1398-1404 |
| **Variability** (19.16) | `vari_rotation_modulation`: `cycle_period_error` = 0 for NaN periods, negative `segments_rotation_period_error`. `vari_rrlyrae`: zero-value errors, duplicated columns, `average_rv` disagrees by $>100\ \mathrm{km\ s}^{-1}$ with `gaia_source` for 771 stars (prefer `gaia_source`). `vari_short_timescale.variogram_num_points` is uniformly 1. `spurious_signal` (~2B rows) passed cleanly. | 1407-1411 |
| **APs & ISM** (19.17-19.19) | `ap_rvs`: some rows fail percentile ordering; `ap_rvs_epoch` shows substantial scatter vs `ap_rvs`. `mcmc_samples_gsp_phot`: `mh` bifurcation traced to `[Fe/H]` rather than `mh_gspphot`. `interstellar_medium_spectra`: continuum slightly off (DIB EW errors underestimated), 864.8 nm DIB shifted blueward. `total_galactic_extinction_map_opt` is ~+0.1 mag above Planck. | 1411-1416 |
| **Selection function & Aux** (19.20-19.22) | `commanded_scan_law` tracks actual pointing within 30 arcsec (3 phase jumps at rev 1326.561, 4795.659, 8348.511). `onboard_detection_af_xp`: odd `xp_offset` 4% more common; `res_ref_time mod 8 = 6`; faint `g_mag` quantisation needs weighting $w(g) = (f(g+1)-f(g))/(\mathrm{int}(f(g+1))-\mathrm{int}(f(g)))$ with $f(g)=\exp((g+263)/69.5)$ (eq. 19.1, p. 1417; values 5, 9, 13, 18, 25 unreachable). `gaia_gap`: ASTRO/PHOTO/SPECTRO gap definitions are not unified; SPECTRO interprets gap times as observation time instead of AF1/transit time, misapplying propagated AGIS gaps. `bam_observation` cadence 23.5 s; `gbot_observation` traces L2 Lissajous orbit. | 1416-1421 |

See [[Validation of the Gaia DR4 catalogue, statistics, internal consistency, GOG simulations and external comparisons]].

## 6. Cross-match with external catalogues (Chapter 20)
DR4 ships **no pre-computed external cross-matches** (doc p. 1422). Reach 2MASS, Pan-STARRS, and AllWISE by chaining `dr3_neighbourhood` to the DR3 best-neighbour tables ([[Linking Gaia DR4 sources to 2MASS, Pan-STARRS and AllWISE through dr3_neighbourhood and the DR3 best-neighbour tables]]).

| External survey (via DR3 best-neighbour) | Unmatched (`probable_match = '1'`) | Unmatched (`angular_distance < 60` only) | `source_id` changed |
|---|---|---|---|
| Pan-STARRS | 0.87% | 0.53% | 2.9% |
| 2MASS | 0.62% | 0.36% | 3.6% |
| AllWISE | 0.63% | 0.43% | 3.0% |

(From p. 1423; DR3 entries tied to $>1$ DR4 source occur at the $10^{-5}$ level.)

## 7. Cross-match with Gaia DR3 (Chapter 21)
DR3 and DR4 are formally independent; a matching `source_id` does not guarantee the same star (p. 1425). `dr3_neighbourhood` is a 2-arcsec cone search propagating DR4 positions linearly back by 1.5 yr (J2017.5 $\to$ J2016.0). A pair gets **`probable_match = '1'`** when:
$$\text{angular\_distance} < 60\ \mathrm{mas} \quad \text{and} \quad -0.25 \le G_{\mathrm{DR4}} - G_{\mathrm{DR3}} \le +0.35\ \mathrm{mag}$$
(pp. 1425-1426).

- DR3 `gaia_source` rows: 1 811 709 771; `dr3_neighbourhood` rows: **2 448 832 159**.
- DR3 sources with a probable DR4 match: **1 789 319 199 (98.76%)**: 1 734 668 258 (95.75%) kept the same `source_id`, while **54 667 271 (3.02%) changed `source_id`**.
- 33 639 DR3 sources have two probable DR4 matches (61 have 3 or 4); the extra DR4 match typically has $\mu \sim 100\ \mathrm{mas\ yr}^{-1}$ (two stars blended at DR3, separated by DR4).

![gdr4 doc13 dr3 angdist](../../../assets/images/gdr4_doc13_dr3_angdist.png)
*Fig. 21.1 of the DR4 documentation, p. 1427. Proper-motion-corrected DR4-DR3 separations: spurious neighbours overtake genuine ones near 120 mas; the 60 mas cut sits cleanly before the crossover.*

![gdr4 doc13 dr3 magdiff](../../../assets/images/gdr4_doc13_dr3_magdiff.png)
*Fig. 21.2 of the DR4 documentation, p. 1428. $G_{\mathrm{DR4}} - G_{\mathrm{DR3}}$ distributions: probable matches peak narrowly around +0.02 mag, motivating the asymmetric $[-0.25, +0.35]$ mag window.*

![gdr4 doc13 dr3 two matches](../../../assets/images/gdr4_doc13_dr3_two_matches.png)
*Fig. 21.3 of the DR4 documentation, p. 1429. Proper-motion distributions for DR3 sources with two probable DR4 matches: the higher-PM DR4 counterpart peaks around 100 mas yr$^{-1}$, representing fast-moving stars that separated from a background blend between J2016.0 and J2017.5.*

**NSS limitation (p. 1426):** Only linear proper motion is used to propagate positions back 1.5 yr, so nearby binaries or exoplanet hosts with large orbital/acceleration motion can be missed or misassigned by `probable_match`. See [[The dr3_neighbourhood table and the probable_match rule for linking Gaia DR4 sources to DR3]].

## 8. Catalogue statistics and sky plots (Chapter 22)
Selected `gaia_source` statistics (2 000 033 276 rows, Table 22.1, pp. 1431-1437):

| Column | Nulls | Min | Max | Mean | Std |
|---|---|---|---|---|---|
| `parallax` | 147 284 662 | $-2.54\times 10^3$ | $3.13\times 10^3$ | 0.327 | 3.99 |
| `parallax_error` | 147 284 662 | 0.00378 | 63.3 | 0.633 | 1.16 |
| `ruwe` | 240 924 025 | 0.205 | 844 | 1.13 | 1.75 |
| `tentative_parallax_bias` | 233 744 249 | $-0.0946$ | 0.0109 | $-0.0389$ | 0.0131 |
| `visibility_periods_used` | 0 | 0 | 60 | 27.1 | 14.8 |
| `phot_g_mean_mag` | 0 | 1.21 | 23.4 | 19.5 | 1.55 |
| `radial_velocity` | 1 915 707 552 | $-993$ | 985 | $-2.43$ | 74.8 |

![gdr4 doc13 parallax bias](../../../assets/images/gdr4_doc13_parallax_bias.png)
*Fig. 22.12 of the DR4 documentation, p. 1586. Left: 6p parallax histogram. Middle: sky map of median parallax (LMC/SMC stand out). Right: median `tentative_parallax_bias` ($-0.06$ to $-0.025$ mas), showing a large-scale scanning-law pattern.*

![gdr4 doc13 ruwe hist](../../../assets/images/gdr4_doc13_ruwe_hist.png)
*Fig. 22.39 of the DR4 documentation, p. 1598. Distribution of $\log_{10}(\mathrm{ruwe})$ for 6p solutions: narrow peak at 1, long upper tail from unresolved binaries, extended objects, and bad fits.*

![gdr4 doc13 nss density](../../../assets/images/gdr4_doc13_nss_density.png)
*Fig. 22.58 of the DR4 documentation, p. 1605. Sky density of `nss_two_body_orbit` solutions across astrometric, spectroscopic, eclipsing, and resolved astrometric binaries.*

## 9. Comparison with Gaia DR3
- **Multi-pipeline `gaia_source`:** DR3 `gaia_source` held single-pipeline AGIS/PhotPipe/RVS values; DR4 introduces SCON + COIN consolidation across AGIS, NSS, SEAPipe, CF, VariPipe, LIA, and Apsis, tracked by `*_origin` columns (p. 1353).
- **Unfiltered companion tables:** DR4 publishes all 2.793B sources in `all_source_astrometry` rather than silently filtering out 793M sources (p. 1366).
- **VOParquet only:** Replaces CSV/FITS bulk dumps with 1788 HEALPix-partitioned VOParquet tiles (pp. 1367-1370).
- **No external cross-matches:** DR3 shipped best-neighbour tables to 2MASS/Pan-STARRS/AllWISE; DR4 omits them and routes users via `dr3_neighbourhood` (p. 1422).

## 10. Using it
Example ADQL queries (untested) using exact table and column names from Chapters 18-21:

```sql
-- (untested) Bridge DR4 gaia_source to 2MASS via dr3_neighbourhood (doc p. 1422)
SELECT gs4.source_id AS dr4_source_id,
       xm.source_id AS dr3_source_id,
       xm.original_ext_source_id
FROM gaiadr4.gaia_source AS gs4
JOIN gaiadr4.dr3_neighbourhood AS dr4_dr3
  ON gs4.source_id = dr4_dr3.source_id
JOIN gaiadr3.tmass_psc_xsc_best_neighbour AS xm
  ON dr4_dr3.dr3_source_id = xm.source_id
WHERE gs4.random_index < 1000
  AND dr4_dr3.probable_match = '1';
```

```sql
-- (untested) Recover missing NSS parallaxes for JerkColour/OrbitalPoorlyConstrained rows (Sect. 18.4.2)
SELECT gs.source_id, gs.astrometry_origin, gs.astrometric_params,
       COALESCE(gs.parallax, acc.parallax, orb.parallax) AS parallax_fixed,
       COALESCE(gs.pmra, acc.pmra, orb.pmra) AS pmra_fixed
FROM gaiadr4.gaia_source AS gs
LEFT JOIN gaiadr4.nss_acceleration_astro AS acc ON gs.source_id = acc.source_id
LEFT JOIN gaiadr4.nss_two_body_orbit AS orb ON gs.source_id = orb.source_id
WHERE gs.astrometry_origin IN ('nss_acceleration_astro', 'nss_two_body_orbit')
  AND gs.parallax IS NULL
LIMIT 100;
```

## 11. Thesis angle (exoplanets and astrometry)
1. **Always check `astrometry_origin` and fix the NSS null bug:** If you query `gaia_source` with `WHERE parallax > 10` to build a volume-limited 100-pc exoplanet host sample, you will **silently drop** all 3.5 million NSS rows (`JerkColour`, `OrbitalPoorlyConstrained`, `AstroSpectroSB2`) whose parallax is null in `gaia_source`! Join `nss_acceleration_astro` and `nss_two_body_orbit` (or query `all_source_astrometry` for a uniform baseline) so you do not throw away the very accelerating/orbiting planet hosts you want to study.
2. **Filter bad `nss_multiple_orbits` rows:** Exclude the 294 rows with correlations outside $[-1,1]$ and the 19 rows with errors up to $10^{10}$ mas that slipped into `gaia_source`.
3. **Careful with `dr3_neighbourhood` for nearby hosts:** Linear back-propagation over 1.5 yr fails for large-amplitude nearby orbits; if a known nearby planet host fails `probable_match = '1'`, relax to `angular_distance` and check manually.
4. **Watch `gaia_gap` in joint RV + astrometry work:** Because `SPECTRO` interprets gap timestamps differently from `ASTRO`, check `epoch_astrometry` and `rvs_epoch_parameters_single` flags directly rather than relying solely on `gaia_gap`.

## Points to remember
- Integration yields 2 793 009 568 sources in `all_source_astrometry` (1.85B 6p, 865M 2p, 73M prior-cycle); `gaia_source` keeps 2 000 033 276 with both good astrometry and photometry.
- SCON runs XM1 (XM-SEAPipe), XM2 (XM-CF), and XM3 (SEAPipe-CF), picking AGIS vs SEAPipe via `QUADSUM` (`astrometric_error_ratio` > 1 means SEAPipe wins).
- `gaia_source_environment.matched` has a bug: 7 965 000 sources marked unmatched actually appear in `all_source_match`.
- COIN consolidated 77 533 931 astrometric solutions, 4 686 947 $G$-band solutions, and 966 990 RVs; always read `*_origin` columns.
- Major `gaia_source` bug: ~3.5 million NSS sources (`JerkColour`, `OrbitalPoorlyConstrained`, `AstroSpectroSB2`) have null parallax and PM in `gaia_source` and must be read from the NSS tables.
- Validation found 294 `nss_multiple_orbits` rows with out-of-range correlations, ~1% singular XP mean covariance matrices, unmasked charge injections in `xp_epoch_spectrum`, negative/zero errors in variability tables, and misaligned SPECTRO gaps in `gaia_gap`.
- DR4 has no external cross-matches; bridge to 2MASS/Pan-STARRS/AllWISE via `dr3_neighbourhood` (`probable_match = '1'`: < 60 mas after 1.5-yr PM correction and $-0.25 \le \Delta G \le 0.35$).
- 3.02% of matched DR3 sources (54.7M) changed `source_id` in DR4; never join DR3 and DR4 on `source_id` alone.
- DR4 is distributed exclusively as 1788 HEALPix-partitioned VOParquet tiles.

## Questions to check yourself
1. What are the three pairwise cross-matches executed by SCON, and which tables store them?
2. Write the `QUADSUM` metric and state what `astrometric_error_ratio > 1` implies.
3. Which NSS tables can supersede AGIS astrometry in `gaia_source`, and which cannot?
4. When SEAPipe or CF supersedes AGIS in `gaia_source`, what happens to `source_id` and where is the winning ID stored?
5. What is the NSS missing-astrometry bug in `gaia_source`, which solution types does it hit, and how do you work around it?
6. What criteria define "good" AGIS/CF astrometry for admission to `gaia_source`?
7. What are the exact angular-distance and magnitude cuts for `probable_match = '1'` in `dr3_neighbourhood`, and why can they fail for exoplanet hosts?
8. Name three specific bugs uncovered by Chapter 19 validation outside of astrometry.

> [!example]- Answers
> 1. XM1 (nominal XM vs SEAPipe) and XM2 (nominal XM vs CF) go into `all_source_match`; XM3 (SEAPipe vs CF) goes into `crowded_field_source_environment_match` (p. 1343).
> 2. $\mathrm{QUADSUM} = \sqrt{\sigma^2_{\mu_{\alpha\ast}} + \sigma^2_{\mu_\delta} + (0.445\,\sigma_\varpi)^2}$; `astrometric_error_ratio` = AGIS/SEAPipe, so $> 1$ means SEAPipe has smaller combined error and wins (except SEAPipe secondaries, which never win) (p. 1345).
> 3. `nss_two_body_orbit`, `nss_acceleration_astro`, `nss_multiple_orbits`, and `nss_vim_fl` can supersede; `nss_resolved_pair` is not used in DR4 (p. 1355).
> 4. `source_id` stays the nominal XM ID; the winning SEAPipe or CF ID is stored in `winning_source_id_astro` (or `winning_source_id_phot` for photometry) (p. 1355, p. 1357).
> 5. ~3.5M NSS rows (all 2 995 624 `JerkColour`, 539 790 `OrbitalPoorlyConstrained`, 1 108 `AstroSpectroSB2`) have null parallax and PM in `gaia_source`; retrieve them by joining `nss_acceleration_astro` and `nss_two_body_orbit` (p. 1363).
> 6. Error-ellipse semi-major axis $< 100$ mas, converged, $\ge 5$ observations, not spurious, not duplicate (plus eligible photometry to enter `gaia_source`) (p. 1366).
> 7. Separation $< 60$ mas after 1.5-yr linear PM back-propagation and $-0.25 \le G_{\mathrm{DR4}} - G_{\mathrm{DR3}} \le +0.35$ mag; non-linear orbital/acceleration motion is not modelled, so large-wobble hosts can be misassigned (pp. 1425-1426).
> 8. Any three of: ~1% singular covariance matrices in `xp_continuous_mean_spectrum`; unmasked 4-sample charge injections in `xp_epoch_spectrum`; negative `segments_rotation_period_error` in `vari_rotation_modulation`; divergent `vari_rrlyrae.average_rv` for 771 stars; `mcmc_samples_gsp_phot` `mh` being `[Fe/H]`; misaligned SPECTRO timestamps in `gaia_gap`; +0.1 mag TGE offset vs Planck (pp. 1393-1419).

## Linked References
- [[Gaia_DR4_MOC]]
- [[01_Introduction_to_Gaia_DR4]]
- [[02_Simulated_Data_and_Pre-processing]]
- [[14_Gaia_ESA_Archive_and_Performance_Verification]]
- [[15_Datamodel_Key_Tables]]
- [[DPACP-215_Catalogue_Validation]]
- [[DPACP-297_Content_and_Properties]]
- [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]]
- [[Consolidated astrophysical parameters in Gaia DR4 gaia_source and the ap_origin flag]]
- [[all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4]]
- [[Gaia DR4 astrometric_params bit code, from 2-parameter to orbital, acceleration and VIM solutions]]
- [[Known gaia_source problems in Gaia DR4, NSS sources without parallax and duplicate pairs within 120 mas]]
- [[Validation of the Gaia DR4 catalogue, statistics, internal consistency, GOG simulations and external comparisons]]
- [[Cross-pipeline validation caveats in Gaia DR4 astrometry, photometry, and APs]]
- [[The dr3_neighbourhood table and the probable_match rule for linking Gaia DR4 sources to DR3]]
- [[Linking Gaia DR4 sources to 2MASS, Pan-STARRS and AllWISE through dr3_neighbourhood and the DR3 best-neighbour tables]]
- [[Gaia source_id encodes a HEALPix level-12 pixel and is not stable between data releases]]
- [[RUWE in Gaia DR4, renormalised for six parameters, null for NSS solutions, with astrometric_gof_al as the better fit statistic]]
- [[Unresolved binary flux contamination and Gaia RUWE]]
