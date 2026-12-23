---
layout: "default"
title: "12_Integrated_Extragalactic_Tables"
---
# 12_Integrated_Extragalactic_Tables

Gaia DR4 documentation, release 1.0 (ESA/DPAC, 2026), Part III, chapter 17 (Integrated extragalactic tables).
Reference index [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read in full: sections 17.1 to 17.3 (doc p. 1293 to p. 1300), section 17.4.1 to 17.4.3 (p. 1300 to p. 1308), section 17.4.4 class-overlap tables and text (p. 1309 to p. 1310, p. 1316 to p. 1318), sections 17.4.5 to 17.4.7 (p. 1319 to p. 1329), and sections 17.5 to 17.6 (p. 1329 to p. 1333). Page links are PDF pages (printed page + 8). All counts, flags, and official ADQL queries come directly from the PDF.

## Why this matters
Gaia DR4 consolidates its extragalactic candidates into two integrated TAP tables, `qso_candidates` and `galaxy_candidates`, built for **completeness rather than purity**. If you query either table unfiltered (for example as zero-parallax astrometric calibrators, background reference sources, or a veto list to remove extragalactic contaminants from a stellar sample), you will pull in millions of misclassified Milky Way stars. This chapter documents the exact two-step population rules, module overlaps, redshift failure modes, stellar/NSS contamination counts, and official ADQL recipes to extract clean samples.

## 17.1 Introduction: completeness-driven integration
Both `qso_candidates` and `galaxy_candidates` merge outputs from multiple independent DPAC modules: Apsis ([[DSC, the Gaia DR4 discrete source classifier and its posterior class probabilities\|DSC]], QSOC, UGC, OA, and the new DR4 UCA), CU7 variability (`Vari-Classification`, `Vari-AGN`), CU4 surface-brightness profile fitting, and Gaia-CRF4 (p. 1293 to p. 1294).

- **Two-step population rule:**
  1. **Source list (eligibility):** each contributing module's eligibility rule is evaluated separately; any source passing *any* module's rule enters the table.
  2. **Field population:** *all* available parameters from *every* module (including non-eligible modules OA and UCA) are populated for every row in the table, even when a source failed that specific module's eligibility rule (p. 1294).
- **Consequence:** a non-null parameter from a module does **not** guarantee that the module considered the source eligible. Use the bitmask `source_selection_flags` or explicit module-level ADQL cuts to isolate eligible subsets (p. 1294).
- **Main-catalogue flags:** membership in `qso_candidates` and `galaxy_candidates` is flagged by two boolean columns in `all_source_flags` (p. 1293).
- **On-board acquisition bias:** for point-like quasars, on-board selection is governed mainly by faint-end magnitude; for AGN in resolved host galaxies, spatial extent relative to pixel and PSF sizes also limits detection (p. 1294).

## 17.2 Content of the `qso_candidates` table
Total rows: **5 370 820** (p. 1296). The label "quasar" is used broadly to encompass broad-emission-line QSOs, BAL quasars, AGN, and blazars (p. 1294). A companion table `qso_morphology_input_list` records the external input catalogues (`catalogue_id`) fed to the surface-brightness module (p. 1296).

### 17.2.1-17.2.3 Modules, selection rules, and accountability

| Module | Eligibility rule (Table 17.1, p. 1296) | Selected sources | Featured parameters (Table 17.2, p. 1297) | Notes |
|---|---|---|---|---|
| Gaia-CRF4 | All sources from `gaia_crf4` (`gaia_crf_source = 'true'`) | 2 827 696 | 2 827 696 | Accepted via `in_crf4`; external IDs in `gaia_crf4_external_names` |
| Surface brightness | `host_galaxy_flag != 4` | 350 108 | 2 907 152 | 167 880 have `host_galaxy_detected`; focuses on host galaxies |
| Vari-Classification | `vari_best_class_name = 'AGN'` | 2 243 133 | 2 561 954 | 6 342 sources differ from `vari_classifier_result` (6 204 are `BLAZAR` there) |
| Vari-AGN | All sources from `vari_agn` | 1 966 371 | 1 966 371 | `vari_agn_membership_score` is exclusive to `qso_candidates` |
| DSC | Quasar probability $> 0.5$ in *any* of 6 DSC classifiers | 4 043 245 | 5 348 158 | `classlabel_dsc` is `Combmod` only; `classlabel_dsc_joint` is purer; `ap_class_ir` unused |
| QSOC | `zscore_qsoc > 0.5` and `redshift_qsoc_logprob > 3` | 2 346 841 | 4 728 420 | 411k have `flags_qsoc = 0`; input uses `Combmod` $P_\mathrm{QSO} \ge 0.01$ |
| OA (SOM) | Not eligible (populates `classlabel_oa` only) | N/A | 3 803 643 | Redundant with `oa_neuron_information` and `ap_class` |
| UCA (SOM, new in DR4) | Not eligible (populates `classlabel_uca` only) | N/A | 4 297 449 | New in DR4; redundant with `uca_neuron_information` and `ap_class` |

*Tables 17.1 and 17.2, p. 1296 to p. 1297.*

**Pairwise overlaps among eligible `qso_candidates` modules (Table 17.3, p. 1297):**

| Module | Gaia-CRF4 | Surface brightness | Vari-Classification | Vari-AGN | DSC | QSOC |
|---|---|---|---|---|---|---|
| Gaia-CRF4 | 2 827 696 | 334 384 | 2 169 576 | 1 925 814 | 2 192 344 | 1 605 014 |
| Surface brightness | 334 384 | 350 108 | 38 377 | 33 083 | 20 769 | 158 549 |
| Vari-Classification | 2 169 576 | 38 377 | 2 243 133 | 1 966 340 | 1 997 746 | 1 415 053 |
| Vari-AGN | 1 925 814 | 33 083 | 1 966 340 | 1 966 371 | 1 813 195 | 1 361 286 |
| DSC | 2 192 344 | 20 769 | 1 997 746 | 1 813 195 | 4 043 245 | 1 549 970 |
| QSOC | 1 605 014 | 158 549 | 1 415 053 | 1 361 286 | 1 549 970 | 2 346 841 |

Gaia-CRF4 overlaps almost completely with Surface brightness (334k/350k), Vari-Classification (2.17M/2.24M), and Vari-AGN (1.93M/1.97M) because DR4 Gaia-CRF4 ingested those extragalactic outputs during construction, unlike Gaia-CRF3 in EDR3 (p. 1297, p. 1330).

## 17.3 Content of the `galaxy_candidates` table
Total rows: **8 120 093** (p. 1299). Only about one third of DSC galaxies have 5p/6p parallaxes and proper motions (versus nearly 91% of DSC quasars), because extended brightness profiles degrade astrometric convergence (p. 1298). Companion input table: `galaxy_morphology_input_list`.

### 17.3.1-17.3.3 Modules, selection rules, and accountability

| Module | Eligibility rule (Table 17.4, p. 1300) | Selected sources | Featured parameters (Table 17.5, p. 1300) | Notes |
|---|---|---|---|---|
| Surface brightness | All sources produced by Surface brightness module | 3 412 904 | 3 412 904 | Sersic, de Vaucouleurs, and combined profiles |
| Vari-Classification | `vari_best_class_name = 'GALAXY'` | 2 970 618 | 3 079 525 | Exclusive to `galaxy_candidates` (not in `vari_classifier_result`); 921 sources differ (792 `BLAZAR` -> `AGN`) |
| DSC | Galaxy probability $> 0.5$ in *any* of 6 DSC classifiers | 2 780 453 | 8 119 959 | Text on p. 1298 has a typo saying "quasar"; Table 17.4 correctly says "galaxy" |
| UGC | All sources accepted by UGC (unpublished internal flag) | 6 388 643 | 6 388 643 | `redshift_ugc` published **only** for eligible sources; builds own input list (independent of DSC) |
| OA (SOM) | Not eligible (`classlabel_oa` only) | N/A | 4 987 086 | Redundant with `oa_neuron_information` / `ap_class` |
| UCA (SOM, new in DR4) | Not eligible (`classlabel_uca` only) | N/A | 7 475 544 | New in DR4; redundant with `uca_neuron_information` / `ap_class` |

*Tables 17.4 and 17.5, p. 1298 to p. 1300.*

**Why UGC jumped from 1.4M (DR3) to 6.39M (DR4):** the processed magnitude limit was extended from $G = 21$ to $G = 21.5$ mag, where more than half of all DR4 UGC galaxy redshifts reside, and UGC now builds its own input list rather than depending on DSC probabilities (p. 1298, p. 1319).

**Pairwise overlaps among eligible `galaxy_candidates` modules (Table 17.6, p. 1301):**

| Module | Surface brightness | Vari-Classification | DSC | UGC |
|---|---|---|---|---|
| Surface brightness | 3 412 904 | 1 879 916 | 837 174 | 2 870 654 |
| Vari-Classification | 1 879 916 | 2 970 618 | 1 226 491 | 2 837 977 |
| DSC | 837 174 | 1 226 491 | 2 780 453 | 1 562 356 |
| UGC | 2 870 654 | 2 837 977 | 1 562 356 | 6 388 643 |

## 17.4 Characteristics of the extragalactic tables

### 17.4.1 Source overlap statistics
- **In `qso_candidates`:** about 2 million sources do not overlap with Gaia-CRF4, overwhelmingly from the completeness-driven DSC selection ($\sim 1.8$ million unique to DSC, collapsing to only **2 826** unique sources when restricted to `DSC-Joint`; Figs. 17.1 and 17.3). Only 73 557 Vari-Classification AGN and 15 724 Surface brightness sources lie outside Gaia-CRF4. About 151k Gaia-CRF4 sources are not selected by any other QSO module (rising to 331k with `DSC-Joint`) (p. 1300 to p. 1303).
- **In `galaxy_candidates`:** DSC contributes $\sim 1.12$ million unique sources (text p. 1302 says around 1.8 million; Venn Fig. 17.2 shows 1 123 922 unique to DSC, dropping to $\sim 46$k with `DSC-Joint`; check p. 1302). UGC contributes 2 190 050 unique sources, Surface brightness 422 526 (text says 179k for a subset; Fig. 17.2 shows 422 526), and Vari-Classification 43 217 (Fig. 17.2). About 348k Gaia-CRF4 sources also appear in `galaxy_candidates` (extended AGN/host galaxies).

![gdr4 doc12 qso venn](../../../assets/images/gdr4_doc12_qso_venn.png)
*Fig. 17.1 of the DR4 documentation, p. 1301. Quadruple Venn diagram of the main contributors to `qso_candidates` (full DSC, Surface brightness, Vari-Classification, Gaia-CRF4). Nearly 1.8 million sources come solely from completeness-driven DSC.*

![gdr4 doc12 qso venn joint](../../../assets/images/gdr4_doc12_qso_venn_joint.png)
*Fig. 17.3 of the DR4 documentation, p. 1303. Same quadruple Venn diagram for `qso_candidates` replacing full DSC with the purer `DSC-Joint` class: DSC-only sources drop from ~1.8 million to 2 826.*

![gdr4 doc12 galaxy venn](../../../assets/images/gdr4_doc12_galaxy_venn.png)
*Fig. 17.2 of the DR4 documentation, p. 1302. Quadruple Venn diagram of the main contributors to `galaxy_candidates` (DSC, Surface brightness, Vari-Classification, UGC). UGC dominates the unique galaxy yield (2.19 million).*

### 17.4.2 Sky distribution of source counts
- **DSC and QSOC:** strong overdensities along the Galactic plane and in the LMC/SMC, reflecting heavy Milky Way and Magellanic Cloud stellar contamination (Fig. 17.5, p. 1304 to p. 1306). `DSC-Joint` removes almost all of this Galactic-plane contamination.
- **UGC:** clean of Galactic-plane and Magellanic overdensities because UGC applies an explicit spatial mask.
- **Vari-Classification:** avoids the Galactic plane and LMC/SMC due to consolidation filtering; a minor low-latitude strip toward the Galactic anticentre in `AGN` carries lower `vari_agn_membership_score`.
- **Surface brightness:** displays additional sky holes caused by survey masks and Gaia scanning-law angular-coverage gaps.

![gdr4 doc12 qso sky modules](../../../assets/images/gdr4_doc12_qso_sky_modules.png)
*Fig. 17.5 of the DR4 documentation, p. 1305. Galactic sky density (HEALPix level 6, log scale) for each QSO module: Gaia-CRF4 (top left), full DSC (top right), DSC-Joint (middle left), QSOC (middle right), Vari-Classification (bottom left), and Surface brightness (bottom right). Notice the LMC/SMC and Galactic plane contamination in full DSC and QSOC.*

### 17.4.3 Source attribute distributions ($G$ magnitude and $G_\mathrm{BP} - G_\mathrm{RP}$ colour)
Plots use an optimized $G$ magnitude where missing or `unreliable_g` values are replaced by `raw_g_mean_mag` (p. 1304).
- **`qso_candidates` $G$ magnitude (Fig. 17.7):** all pure modules start fainter than $G = 12.8$ mag (`DSC-Joint` has no source brighter than $\sim 16$ mag) and rise log-linearly to $G \approx 20-21$ mag. Full DSC and QSOC add bright stellar tails all the way down to $G \approx 1.9$ mag and faint tails to $G \approx 22.7$ mag.
- **`galaxy_candidates` $G$ magnitude (Fig. 17.8):** pure modules span $G \approx 15-22$ mag (`DSC-Joint`: 15.5-22; `Vari-Classification`: 17.5-22; `Surface brightness`: 18.2-22.1; `UGC`: 15.3-21.95 with one bright galaxy at 13.7 mag), while full DSC extends from $G = 1.5$ to $23.1$ mag (p. 1304).
- **$G_\mathrm{BP} - G_\mathrm{RP}$ colour (Figs. 17.9-17.10):** pure QSO modules peak narrowly around $G_\mathrm{BP} - G_\mathrm{RP} \approx 0.65$ mag, whereas full DSC and QSOC show broad stellar wings. The QSO `Surface brightness` sample peaks redder at $G_\mathrm{BP} - G_\mathrm{RP} \approx 1.5$, matching `galaxy_candidates` (peak $\approx 1.65$) because it targets resolved host galaxies (p. 1307 to p. 1309).

![gdr4 doc12 qso gmag](../../../assets/images/gdr4_doc12_qso_gmag.png)
*Fig. 17.7 of the DR4 documentation, p. 1307. $G$ magnitude histograms per module in `qso_candidates`. Full DSC (orange) and QSOC (pink) produce the unphysical bright tail down to $G \approx 1.9$ mag.*

![gdr4 doc12 qso color](../../../assets/images/gdr4_doc12_qso_color.png)
*Fig. 17.9 of the DR4 documentation, p. 1308. $G_\mathrm{BP} - G_\mathrm{RP}$ colour histograms in `qso_candidates`. Pure QSO modules peak tightly near 0.65, while Surface brightness (purple) peaks at 1.5 like galaxies and full DSC/QSOC show wide stellar tails.*

### 17.4.4 Class overlap statistics
Cross-tabulating `classlabel_dsc` (`Combmod`), `classlabel_dsc_joint`, `vari_best_class_name`, `classlabel_oa`, and `classlabel_uca` across modules highlights where classifiers disagree (p. 1309 to p. 1318):
- **DSC `Combmod` in `qso_candidates` (Table 17.7, p. 1309):** 62.0% (3 314 279) are labelled `quasar`, 32.8% (1 753 373) `star`, 5.1% (272 431) `galaxy`, and 0.2% `unclassified`. Among QSOC-eligible sources, 28.3% (664 614) are labelled `star` by DSC `Combmod`. Among Surface-brightness QSOs, 58.5% (204 852) are labelled `galaxy` and 36.0% `star`.
- **DSC-Joint in `qso_candidates` (Table 17.8, p. 1310):** 79.3% (4 240 481) are `unclassified` (strict purity cut), 19.3% (1 031 547) `quasar` (36.4% of CRF4, 44.4% of Vari-Classification), and 1.4% `galaxy`.
- **Vari-Classification in `qso_candidates` (17.4.4.1.2):** 12% of sources carrying a `vari_best_class_name` are not `AGN`, mostly `GALAXY` (8%).
- **OA and UCA in `galaxy_candidates` (Tables 17.17 and 17.19, pp. 1317-1318):** OA classifies 92.2% (4 598 280) of its overlapping rows as `OA Galaxy`, 6.8% `OA Star`, and 1.0% `OA Quasar`. UCA classifies 91.2% (6 818 163) as `UCA Galaxy` (agreeing with 95.6% of Surface brightness, 92.6% of UGC, and 99.6% of Vari-Classification `GALAXY`), 8.0% `UCA Star`, and 0.8% `UCA Quasar`.

### 17.4.5 Redshifts
- **Publication asymmetry:** UGC publishes `redshift_ugc` ($z \in [0.0, 0.6]$, dropping sharply above $z = 0.4$; Fig. 17.12) **only** for its 6 388 643 eligible sources. QSOC publishes `redshift_qsoc` ($z \in [0.0, 6.389]$, plus an alternate `redshiftalt_qsoc`) for **4 728 420** rows even though only **2 346 841** pass QSOC eligibility and only **411k** have `flags_qsoc = 0` (p. 1297, p. 1319 to p. 1320).
- **QSOC vs. UGC vs. SIMBAD (Fig. 17.13):** 204 475 sources have eligible redshifts from both QSOC and UGC (median $G = 20.71$ mag); 79 343 match SIMBAD within 1 arcsec (4 042 QSOC-SIMBAD within 0.01; 19 511 UGC-SIMBAD within 0.01; 285 both). Because 90% of these common sources are galaxies, UGC is accurate while QSOC fails onto single-line aliases ($H\beta$ in RP at $z \approx 0.5$, Mg II in BP at $z \approx 1.0$, plus $z \approx 0.015$ and $z \approx 4.1$). In **99.55%** of QSOC discrepancies ($\lvert\Delta z\rvert > 0.01$), `flags_qsoc` is non-zero (p. 1320).
- **Morphology vs. redshift (Figs. 17.16-17.17):** fitted de Vaucouleurs and Sersic radii in `galaxy_candidates` decrease smoothly with `redshift_ugc` as expected cosmologically, with the Sersic radius-redshift slope depending on Sersic index (p. 1324 to p. 1325).

![gdr4 doc12 qsoc redshift](../../../assets/images/gdr4_doc12_qsoc_redshift.png)
*Fig. 17.11 of the DR4 documentation, p. 1319. Eligible QSOC redshift distribution in `qso_candidates` across modules. Note the sharp alias spikes at $z \approx 0.5$ and $z \approx 1.0$ (especially in Surface brightness, red), which vanish when restricting to `flags_qsoc = 0` (black).*

![gdr4 doc12 redshift corner](../../../assets/images/gdr4_doc12_redshift_corner.png)
*Fig. 17.13 of the DR4 documentation, p. 1321. Corner comparison of eligible `redshift_qsoc`, `redshift_ugc`, and SIMBAD $z$ (full log range left; $z < 0.5$ linear zoom right). Red points (UGC accurate) pile onto horizontal QSOC alias stripes at $z \approx 0.015, 0.5, 1.0, 4.1$.*

### 17.4.6 Sources with stellar parameters and NSS overlap
Because stellar pipelines run irrespective of extragalactic classification, substantial overlaps occur and serve as a direct tracer of stellar contamination (p. 1324 to p. 1327):

| Stellar / NSS product | Source table / flag | In `qso_candidates` | In `galaxy_candidates` | Dominant origin |
|---|---|---|---|---|
| GSP-Phot $T_\mathrm{eff}$ | `ap_xp` ($G < 20$, has $\varpi$) | 1 553 466 | 683 018 | Inevitable stellar contaminants (DSC/QSOC) |
| Valid RVS radial velocity | `all_source_rvs.radial_velocity_single_is_valid` ($G_\mathrm{RVS} < 16$) | 41 577 | 9 774 | Mostly DSC/QSOC/UGC; negligible in Vari-Class (37 / 480) and Surface brightness (434 / 60) |
| Non-Single Star flag | `all_source_flags.non_single_star != 0` | 82 573 | 116 265 | Mostly resolved binary pairs classified as stars |

### 17.4.7 Sources in common between the two extragalactic tables
Exactly **475 489** sources appear in both `qso_candidates` and `galaxy_candidates` (p. 1327 to p. 1329):
- **Dominant nature:** mostly galaxies (over 80%, or 388 132, are UGC-eligible; UCA labels 436 601 as `GALAXY` vs. 11 193 as `QSO`; OA labels 390 888 as `GALAXY` vs. 11 966 as `QSO`).
- **Host-galaxy QSOs:** 317 462 of the 350 108 QSO Surface-brightness sources fall in the overlap, including **156 326 of 167 880 (93%)** of those with `host_galaxy_detected`.
- **Gaia-CRF4 overlap:** 347 704 common sources are in `gaia_crf4`, highlighting the extended-galaxy/AGN-host component inside Gaia-CRF4 (Table 17.21, p. 1329).

## 17.5 Recommendations for exploitation (purer samples)
Taking the union of purity-oriented modules (dropping full DSC and QSOC) removes the bright/faint stellar tails and the Galactic-plane/LMC/SMC overdensities (p. 1329 to p. 1332).

| Table | Full rows | Purer query rows | Surviving fraction (DR4) | Surviving fraction (DR3) | Common between purer samples |
|---|---|---|---|---|---|
| `qso_candidates` | 5 370 820 | 2 919 816 | 54% | 29% | 330 268 |
| `galaxy_candidates` | 8 120 093 | 6 967 282 | 86% | 60% | 330 268 |

- **Purer QSO sample (2 919 816 sources):** adds only 92 106 sources beyond Gaia-CRF4 (2 827 696), and Vari-AGN adds only 14 beyond Vari-Classification. The brightest objects are 3C273 ($G = 12.87$, `3700386905605055360`), IRAS 09149-6206 ($G = 12.94$, `529877870731114854`), and NGC 4151 ($G = 13.37$, `1535808699355081728`) (p. 1330).
- **Purer Galaxy sample (6 967 282 sources):** adds 578 639 sources beyond UGC (mainly Surface brightness). The 330 268 sources shared with the purer QSO sample are mostly QSOs with fitted host galaxies (p. 1332).

![gdr4 doc12 purer samples](../../../assets/images/gdr4_doc12_purer_samples.png)
*Fig. 17.21 of the DR4 documentation, p. 1331. Galactic sky density (HEALPix level 6) of the full `qso_candidates` and `galaxy_candidates` tables (top) vs. the purer samples (bottom). Filtering removes the Galactic-plane and Magellanic Cloud stellar overdensities.*

![gdr4 doc12 purer gmag](../../../assets/images/gdr4_doc12_purer_gmag.png)
*Fig. 17.22 of the DR4 documentation, p. 1332. $G$ magnitude histograms of the purer QSO (solid blue) and purer galaxy (solid orange) samples compared with the full tables (dashed). The entire $G < 12.8$ stellar tail disappears.*

## 17.6 Module-specific ADQL queries and Using it

Section 17.6 points to the Gaia DR4 archive documentation page for full per-module eligibility ADQL templates using `source_selection_flags` and module columns (p. 1333). Below are the two official purer-sample queries from Section 17.5 plus practical thesis recipes.

**Official purer QSO sample (Section 17.5.1, p. 1330; returns 2 919 816 rows):**
```sql
SELECT * FROM gaiadr4.qso_candidates
WHERE (gaia_crf_source = 'true'
   OR host_galaxy_flag != 4
   OR classlabel_dsc_joint = 'quasar'
   OR vari_best_class_name = 'AGN'
   OR fractional_variability_g IS NOT NULL)
```

**Official purer Galaxy sample (Section 17.5.2, pp. 1330-1332; returns 6 967 282 rows):**
```sql
SELECT * FROM gaiadr4.galaxy_candidates
WHERE (vari_best_class_name = 'GALAXY'
   OR MOD(source_selection_flags, 2) != 0
   OR classlabel_dsc_joint = 'galaxy'
   OR redshift_ugc IS NOT NULL)
```
*(Note: `MOD(source_selection_flags, 2) != 0` selects bit 0, the Surface brightness sample; equivalently, check that at least one of `flags_sersic`, `flags_de_vaucouleurs`, or `flags_combined` is not null.)*

**ADQL: astrometric zero-point calibrator QSOs with clean QSOC redshifts (untested):**
```sql
SELECT q.source_id, g.ra, g.dec, g.parallax, g.parallax_error,
       g.tentative_parallax_bias, g.phot_g_mean_mag,
       q.redshift_qsoc, q.flags_qsoc
FROM gaiadr4.qso_candidates AS q
JOIN gaiadr4.gaia_source AS g USING (source_id)
WHERE q.gaia_crf_source = 'true'
  AND q.flags_qsoc = 0
  AND q.zscore_qsoc > 0.5
  AND q.redshift_qsoc_logprob > 3
```

**ADQL: veto genuine extragalactic sources from a stellar/NSS query without losing bright Milky Way stars (untested):**
```sql
SELECT g.source_id, g.ra, g.dec, g.parallax, g.phot_g_mean_mag
FROM gaiadr4.gaia_source AS g
LEFT JOIN gaiadr4.qso_candidates AS q USING (source_id)
WHERE g.phot_g_mean_mag < 16
  AND (q.source_id IS NULL
       OR NOT (q.gaia_crf_source = 'true'
               OR q.classlabel_dsc_joint = 'quasar'
               OR q.vari_best_class_name = 'AGN'))
```

## Caveats
- **Do not use unfiltered tables:** millions of rows in both `qso_candidates` (46% dropped by purer query) and `galaxy_candidates` (14% dropped) are Milky Way or Magellanic Cloud stars, extending down to $G \approx 1.5-1.9$ mag (p. 1304).
- **Non-null column $\ne$ module eligibility:** because step 2 populates all available parameters for every selected row, a non-null `redshift_qsoc` (4.73M rows) does not mean QSOC accepted the source (2.35M eligible; 411k `flags_qsoc = 0`) (p. 1294, p. 1319).
- **QSOC single-line redshift aliases:** on faint galaxies ($G \approx 20.7$), QSOC clusters at $z \approx 0.5$, $1.0$, $0.015$, and $4.1$; always require `flags_qsoc = 0` for clean QSOC redshifts (p. 1320).
- **Extended-source astrometry in `galaxy_candidates` and `gaia_crf4`:** only $\sim 1/3$ of DSC galaxies have parallaxes/proper motions, and 347 704 `gaia_crf4` sources overlap `galaxy_candidates` (mostly AGN with resolved host galaxies) (p. 1298, p. 1329).
- **`vari_best_class_name` label discrepancy:** 6 342 rows in `qso_candidates` (6 204 `BLAZAR`) and 921 rows in `galaxy_candidates` (792 `BLAZAR`) appear as `AGN` here rather than their sub-class in `vari_classifier_result`, and `vari_best_class_name = 'GALAXY'` exists *only* in `galaxy_candidates` (p. 1295, p. 1299).
- **Resolved binaries masquerading as extragalactic sources:** 82 573 `qso_candidates` and 116 265 `galaxy_candidates` have `all_source_flags.non_single_star != 0`, overwhelmingly resolved stellar binary pairs (p. 1326 to p. 1327).

## Thesis angle (astrometry and exoplanets)
1. **Astrometric parallax zero-point checks:** quasars have zero true parallax, making them the gold-standard check for `tentative_parallax_bias` and residual spatially correlated astrometric systematics. Always select `gaia_crf_source = 'true'` (2.83M sources) and avoid the 347 704 extended host-galaxy overlaps in `galaxy_candidates` when measuring point-source parallax biases.
2. **Do not blindly veto `in_qso_candidates` or `in_galaxy_candidates` in exoplanet/NSS searches:** 82 573 QSO candidates and 116 265 galaxy candidates have `non_single_star != 0`, and 41 577 QSO candidates have valid RVS radial velocities (stars with $G_\mathrm{RVS} < 16$). Blindly excluding all rows of these tables would discard genuine bright stars and binary systems; veto only using the purer-sample criteria.

## Points to remember
- `qso_candidates` (5 370 820 rows) and `galaxy_candidates` (8 120 093 rows) are completeness-driven unions of multiple DPAC modules and contain heavy stellar contamination if unfiltered.
- Population happens in two steps: union of eligible source IDs first, then full parameter fill from all modules (including non-eligible OA and UCA SOMs).
- A non-null parameter does not prove module eligibility; check `source_selection_flags` or the module's cut.
- Full DSC and QSOC drive the Galactic-plane, LMC/SMC, and bright-end ($G$ down to 1.5-1.9 mag) stellar contamination.
- The official purer-sample ADQL queries retain 2 919 816 QSOs (54%, vs. 29% in DR3) and 6 967 282 galaxies (86%, vs. 60% in DR3).
- For astrometric reference-frame or parallax zero-point work, restrict to `gaia_crf_source = 'true'` (2 827 696 sources), noting that 347 704 of them overlap `galaxy_candidates`.
- UGC galaxy redshifts jumped from 1.4M (DR3) to 6.39M (DR4) by extending to $G = 21.5$ mag and using UGC's own input list; `redshift_ugc` is published only for eligible sources.
- QSOC publishes 4.73M redshifts vs. 2.35M eligible and 411k with `flags_qsoc = 0`; 99.55% of QSOC redshift errors ($\lvert\Delta z\rvert > 0.01$) have `flags_qsoc != 0`.
- 475 489 sources appear in both tables (330 268 in the purer samples), dominated by galaxies (>80% UGC-eligible) and QSOs with detected host galaxies (93% of `host_galaxy_detected`).
- 82 573 `qso_candidates` and 116 265 `galaxy_candidates` have `non_single_star != 0`, mostly resolved stellar binaries entering through completeness-driven cuts.

## Questions to check yourself
1. Why can a source in `qso_candidates` have a non-null `redshift_qsoc` even though it failed the QSOC eligibility cut?
2. Which modules drive most of the stellar contamination in `qso_candidates` and `galaxy_candidates`, and how does it appear in sky maps and $G$ histograms?
3. Why did UGC galaxy redshifts increase from 1.4 million in DR3 to 6.39 million in DR4?
4. Why do only about one third of DSC galaxies have parallaxes and proper motions, compared with 91% of DSC quasars?
5. How do QSOC and UGC differ in redshift range, publication policy, and failure modes on faint galaxies?
6. What happens to the DSC-only count in `qso_candidates` when you switch from full DSC to `DSC-Joint`?
7. What are the two official purer-sample ADQL queries, and what fraction of each table survives compared with DR3?
8. Why do 475 489 sources appear in both `qso_candidates` and `galaxy_candidates`, and what are most of them?
9. Why is it dangerous to use `all_source_flags` membership in `qso_candidates` or `galaxy_candidates` as an unfiltered veto when selecting bright stars or binaries for an exoplanet thesis?

> [!example]- Answers
> 1. Because of the two-step population rule: once a source enters `qso_candidates` via *any* eligible module, all available parameters from every module are filled in, so QSOC writes `redshift_qsoc` for 4.73M rows even though only 2.35M pass its eligibility cut (p. 1294, p. 1319).
> 2. Full DSC (both tables) and QSOC (`qso_candidates`). They create strong overdensities along the Galactic plane and in the LMC/SMC, plus bright stellar tails down to $G \approx 1.5-1.9$ mag and faint tails to $G \approx 22.7-23.1$ mag (p. 1304 to p. 1307).
> 3. UGC extended its magnitude limit from $G = 21$ to $G = 21.5$ mag (where more than half of DR4 UGC redshifts lie) and built its own input list instead of relying on DSC (p. 1298, p. 1319).
> 4. Extended galaxy surface-brightness profiles degrade Gaia's point-source IPD and astrometric convergence (p. 1298).
> 5. QSOC covers $z \in [0, 6.389]$ and publishes non-eligible redshifts; on faint galaxies it clusters on single-line aliases ($z \approx 0.5, 1.0, 0.015, 4.1$, with 99.55% of $\lvert\Delta z\rvert > 0.01$ errors having `flags_qsoc != 0`). UGC covers $z \in [0, 0.6]$ (dropping above 0.4), publishes only eligible redshifts, and matches SIMBAD accurately on galaxies (p. 1319 to p. 1320).
> 6. DSC-only sources drop from $\sim 1.8$ million to 2 826 (Figs. 17.1 and 17.3, p. 1301 to p. 1303).
> 7. Union of purity-oriented modules (dropping full DSC and QSOC): for QSOs (`gaia_crf_source = 'true'`, `host_galaxy_flag != 4`, `classlabel_dsc_joint = 'quasar'`, `vari_best_class_name = 'AGN'`, or `fractional_variability_g IS NOT NULL`) returning 2 919 816 rows (54% vs. 29% in DR3); for galaxies (`vari_best_class_name = 'GALAXY'`, `MOD(source_selection_flags, 2) != 0`, `classlabel_dsc_joint = 'galaxy'`, or `redshift_ugc IS NOT NULL`) returning 6 967 282 rows (86% vs. 60% in DR3) (p. 1330 to p. 1332).
> 8. Because galaxies with active nuclei or resolved host galaxies satisfy eligibility rules in both tables; >80% are UGC-eligible galaxies, and 93% (156 326 of 167 880) of QSOs with `host_galaxy_detected` appear in both (p. 1327 to p. 1329).
> 9. Because unfiltered tables contain 41 577 + 9 774 stars with valid RVS radial velocities ($G_\mathrm{RVS} < 16$) and 82 573 + 116 265 NSS sources (mostly resolved stellar binary pairs), so a blind veto would discard genuine bright stars and binaries (p. 1324 to p. 1327).

## Linked References
- [[Gaia_DR4_MOC]]
- [[10_Variability_Processing]]
- [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
- [[15_Datamodel_Key_Tables]]
- [[DSC, the Gaia DR4 discrete source classifier and its posterior class probabilities]]
- [[Integrated extragalactic tables in Gaia DR4, qso_candidates and galaxy_candidates and how to filter purer samples]]
- [[Solar System acceleration glide, cosmological proper motion, and GW bounds in Gaia-CRF4]]
