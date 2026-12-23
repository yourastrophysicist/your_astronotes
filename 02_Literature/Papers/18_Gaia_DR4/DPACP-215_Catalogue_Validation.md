---
layout: "default"
title: "DPACP-215 Catalogue Validation"
---
# DPACP-215 Catalogue Validation

## Metadata
- **Authors:** C. Fabricius, C. Babusiaux, X. Luri, M. Manteiga, T. Muraveva, C. Reyle, F. Spoto, A. Vallenari, et al.
- **Publication:** Astronomy & Astrophysics, Gaia DR4 special issue (manuscript no. DPACP-215, dated November 30, 2026; status: proofs)
- **PDF:** DR4-DPACP-215-Catalogue-validation.pdf
- **Reference index:** [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read pages 1 to 35 of DR4-DPACP-215-Catalogue-validation.pdf (entire paper, Sects. 1 to 14, Tables 1-3, and figure captions). All numbers, table names, column names, equations, and caveats come directly from the PDF.

## Executive Summary
DPACP-215 presents the independent, transversal validation of Gaia DR4 across **122 tables** and more than **4 500 columns** after conversion to the final archive data model (p. 2). Whereas each DPAC pipeline validates its own internal outputs, this paper cross-checks pipelines against each other (AGIS, NSS, SEAPipe, SIF-CF, PhotPipe, RVS, Apsis, variability, SSO, extragalactic), against GOG/GUMS 21 simulations, and against external benchmarks (HST, Hipparcos, APOGEE, CALSPEC/NGSL, Gaia-ESO, OGLE-IV, DAMIT, Planck) (pp. 1-2). It confirms large gains in close-pair resolution (0.2-0.8 arcsec) and completeness down to $G \approx 20.6$, while documenting concrete traps users must handle: underestimated astrometric uncertainties (1.3x in M4, up to 4x for binaries, up to 10% even when $\epsilon = 0$), a $\sim -60\ \mu$as parallax bias shared by AGIS and SEAPipe, 1-2 mas field-dependent offsets in SIF-CF, close-pair photometry identity swaps across six branches (A-F), bright-end XP singular covariances, overestimated GSP-Phot extinctions in the local bubble, and column bugs in variability and chemical abundance tables (p. 1, p. 32).

## 1. Validation framework and benchmarks (Sects. 1-2)
- **Seven astrometric pipelines feeding `gaia_source` (Table 1, p. 7):** AGIS 6p (1 759M), AGIS 2p (142M), SEAPipe (81M), SIF-CF (10M), NSS 2-body orbit (4M), NSS Acceleration (3M), NSS Multiple orbits (14k), NSS VIM FL (3k).
- **External benchmarks:** Open clusters (Cantat-Gaudin et al. 2020: 2 043 OCs, 125k members; Hunt & Reffert 2024: 159 OCs, 19 314 members), wide binaries (El-Badry et al. 2021, ~700k pairs), HST globular cluster proper motions (Libralato et al. 2022: 23 GCs and 2 860 stars in M4/NGC 6121), Hipparcos, APOGEE DR17 Red Clump, CALSPEC/NGSL, Gaia-ESO Survey (2 068 stars for abundances, 13 229 for emission-line stars), SoS RVs, DAMIT (9 733 asteroids), and Planck extinction maps.
- **Simulations & epoch refits:** Full-sky HEALPix level-4 comparisons against GOG/GUMS 21 (`gum_mw`, `gum_galaxy`, `gum_qso`, `gaia_source_simulation`), plus independent epoch-astrometry refits using the DR4 version of **BINARYS** (Leclerc et al. 2023) and epoch-dependent $\nu_{\mathrm{eff}}$ tests on 312 Cepheid calibrators (p. 6, pp. 8-10).

## 2. Key Equations
1. **Hipparcos minus Gaia reference-frame orientation and spin rotation** (footnote 2, p. 8):
$$\Delta_{\mathrm{H}-\mathrm{G}} = \mathbf{M}\boldsymbol{\varepsilon}, \qquad \mathbf{M} = \begin{bmatrix} -\sin\delta\cos\alpha & -\sin\delta\sin\alpha & \cos\delta \\ \sin\alpha & -\cos\alpha & 0 \end{bmatrix},$$
yielding $\boldsymbol{\varepsilon} = (-0.401, -1.138, +0.335) \pm 0.004\ \mathrm{mas}$ and $\boldsymbol{\omega} = (-0.072, 0.215, 0.077) \pm 0.004\ \mathrm{mas\ yr}^{-1}$.

> [!math]- Derivation: infinitesimal frame rotation matrix $\mathbf{M}$ (my step)
> A small rigid rotation $\boldsymbol{\varepsilon} = (\varepsilon_x, \varepsilon_y, \varepsilon_z)^T$ shifts a unit sky vector $\mathbf{u} = (\cos\delta\cos\alpha, \cos\delta\sin\alpha, \sin\delta)^T$ by $\delta\mathbf{u} = \boldsymbol{\varepsilon}\times\mathbf{u}$. Projecting $\delta\mathbf{u}$ onto the local tangent-plane basis vectors $\mathbf{p} = (-\sin\alpha, \cos\alpha, 0)^T$ (East, $\Delta\alpha^\ast$) and $\mathbf{q} = (-\sin\delta\cos\alpha, -\sin\delta\sin\alpha, \cos\delta)^T$ (North, $\Delta\delta$) gives $\Delta\alpha^\ast = \mathbf{p}\cdot(\boldsymbol{\varepsilon}\times\mathbf{u}) = (\mathbf{u}\times\mathbf{p})\cdot\boldsymbol{\varepsilon} = \mathbf{q}\cdot\boldsymbol{\varepsilon}$ and $\Delta\delta = \mathbf{q}\cdot(\boldsymbol{\varepsilon}\times\mathbf{u}) = (\mathbf{u}\times\mathbf{q})\cdot\boldsymbol{\varepsilon} = -\mathbf{p}\cdot\boldsymbol{\varepsilon}$, which are the two rows of $\mathbf{M}$ (my step).

2. **Normalised RV difference for wide-binary uncertainty validation** (p. 19):
$$\Delta_{\mathrm{norm}} = \frac{\mathrm{RV}_1 - \mathrm{RV}_2}{\sqrt{\sigma_{\mathrm{RV},1}^2 + \sigma_{\mathrm{RV},2}^2}}.$$

## 3. Completeness and close-pair resolution (Sect. 3)
- **Depth:** Full astrometric solutions stay complete down to **$G \approx 20.6$** in dense fields such as $(l, b) = (330^\circ, -4^\circ)$, dropping to $G \approx 19.2$ in extreme crowding (Baade's window) (p. 5). Across 23 globular clusters (excluding SIF-CF), completeness is ~100% for $G < 18$ and 50% at $G \sim 21$ at moderate densities ($10^4\text{-}6\times 10^5\ \mathrm{stars\ deg}^{-2}$), peaking at ~80% at $G \sim 16$ at higher densities (p. 6).
- **Close-pair resolution:** Dramatically improved over DR3 between **0.2 and 0.8 arcsec** via IDU DIPD/RANSAC, SEAPipe, and SIF-CF (p. 5). Near the ecliptic plane ($\lvert\beta\rvert < 5^\circ$), bright stars ($G < 16$, wider 1.1 arcsec vs 0.7 arcsec windows) create diagonal blind spots near 1 arcsec (p. 4).

![gdr4 p215 pair sep](../../../assets/images/gdr4_p215_pair_sep.png)
*Fig. 4 of DPACP-215, p. 5. Source-pair separation completeness in a $0.5^\circ$ field at $(l, b) = (330^\circ, -4^\circ)$ for DR4 (red) vs DR3 (blue), demonstrating the major gain below 1 arcsec.*

- **Residual duplicates and dropped sources:** Fewer than 120 000 unmerged duplicate pairs below 0.12 arcsec remain in `gaia_source` (0.01% of the catalogue, all involving SEAPipe/SIF-CF except one AGIS-NSS pair at 115 mas). About **8.7 million** sources with good AGIS astrometry (`quality_flag = 0`) lack PhotPipe $G$ and are excluded from `gaia_source`; ~2 million SEAPipe secondaries are dropped when a preferred AGIS solution fails admission (pp. 4-6).

## 4. Astrometry and cross-pipeline consistency (Sects. 4, 6)
- **High-PM artefact filtering:** Among 7.0M sources with $\mu > 50\ \mathrm{mas\ yr}^{-1}$, removing `unreliable_astrometry = true` leaves 3.2M; adding `astrometric_sigma5d_max <= 10`, $\lvert\varpi/\sigma_\varpi\rvert \ge 5$, and zero blended transits leaves 2.7M with almost no negative parallaxes. **Critical trap:** filtering on `astrometric_sigma5d_max < 10` silently drops all SEAPipe and NSS rows where that column is null (p. 7).

![gdr4 p215 pm plx filters](../../../assets/images/gdr4_p215_pm_plx_filters.png)
*Fig. 7 of DPACP-215, p. 7. Proper motion vs parallax for $\mu > 50\ \mathrm{mas\ yr}^{-1}$ sources: unfiltered (top), removing `unreliable_astrometry` (middle), and adding strict quality/blending cuts (bottom).*

- **Parallax zero point:** AGIS shows a bias near **$-60\ \mu$as** (subtract `tentative_parallax_bias`). Open clusters confirm near-zero residuals for $G > 10.5$, but **~0.015 mas discontinuities** persist for bright red stars ($G < 10.5$, $G_{\mathrm{BP}} - G_{\mathrm{RP}} \sim 2\text{-}2.5$) (pp. 7-8).

![gdr4 p215 oc plx color](../../../assets/images/gdr4_p215_oc_plx_color.png)
*Fig. 8 of DPACP-215, p. 9. Open-cluster differential parallax ($\varpi - \varpi_{\mathrm{cluster}}$) vs $G$ and $G_{\mathrm{BP}} - G_{\mathrm{RP}}$, showing near-zero residuals at $G > 10.5$ and bright-red discontinuities at $G < 10.5$.*

- **Error underestimation and `epoch_astrometry`:**
  - NSS orbital vs AGIS single-star parallaxes show up to **4x uncertainty underestimation** for high-RUWE/orbital sources (pp. 8-9).
  - Gaia vs HST proper motions in M4 give MAD $\sim 0.13\ \mathrm{mas\ yr}^{-1}$ and **1.3x** error underestimation.
  - Refitting `epoch_astrometry` with BINARYS reveals AGIS underestimates `agis_source_excess_noise` ($\epsilon_0$) because $\epsilon_0$ is not recomputed after final outlier rejection, causing up to **10% parallax error underestimation** even for well-behaved stars with rescaled $\epsilon = 0$ (p. 9).
  - **Overlapping 2D windows ($G < 13$):** For bright close pairs in overlapping 2D windows, duplicate "yielding" peaks can both carry `used_by_agis_al = true` in `epoch_astrometry` (p. 9).

![gdr4 p215 nss agis dispersion](../../../assets/images/gdr4_p215_nss_agis_dispersion.png)
*Fig. 10 of DPACP-215, p. 9. Robust running dispersion of normalised (NSS minus AGIS) parallax differences vs RUWE, excess noise, semi-major axis, period, $G$, and visibility periods, reaching ~4x formal error underestimation.*

- **Cross-pipeline astrometry (Sect. 6.1):** SEAPipe parallaxes agree with AGIS within a few dozen $\mu$as and share the same $\sim -60\ \mu$as bias (apply the AGIS bias recipe to SEAPipe too) (p. 14). In contrast, **SIF-CF shows 1 to 2 mas field-dependent parallax offsets** and proper-motion zero-point shifts; exclude SIF-CF via `astrometry_origin` for precision astrometry (p. 15, p. 32).

![gdr4 p215 seapipe agis plx](../../../assets/images/gdr4_p215_seapipe_agis_plx.png)
*Fig. 24 of DPACP-215, p. 14. Median parallax difference (SEAPipe minus AGIS) vs $G$ (red) vs AGIS `tentative_parallax_bias` (blue), proving SEAPipe inherits the same zero-point bias.*

![gdr4 p215 sifcf plx bias](../../../assets/images/gdr4_p215_sifcf_plx_bias.png)
*Fig. 26 of DPACP-215, p. 15. Median parallax difference (AGIS minus SIF-CF) vs $G$ in Sgr I, NGC 4372, and SMC, exposing 1-2 mas field-dependent offsets in SIF-CF.*

## 5. Photometry, XP, RVS, NSS, SSO, Extragalactic, Variability, APs, ISM (Sects. 5, 7-13)

| Section / Domain | Key validation findings and concrete bugs | Page |
|---|---|---|
| **Photometry & Source Identity** (5, 6.2) | `all_source_photometry`: 2 750 168 309 rows (75% BP, 79% RP); `gaia_source`: 2 000 033 276 (86% BP, 90% RP). For close pairs, 25% disagree by $> 0.2$ mag across IDU `raw_g_mean_mag`, PhotPipe, and SEAPipe along **six branches (A-F)** from blend/resolved swaps. Neither $C$ nor $C^\ast$ is stored; compute $C^\ast$ via UDF `gaia_phot_bp_rp_excess_factor_corr`. | 11-16 |
| **XP spectra** (7) | DR3 $< 400$ nm bug is fixed (CALSPEC/NGSL), but $G < 11$ shows $< 5\%$ global offset and up to 10% red-end systematic. Mean $G_{\mathrm{BP}}$ disagrees with `bp_integrated_spectrum` (strong colour term + faint-red tail). Unmasked 4-sample charge injections in ungated (`bp/rp_gate = 4`) epoch XP spectra; $> 10\%$ of bright ($G < 11$) mean XP covariances are numerically singular in double precision. | 16-18 |
| **RVS & High-res spectra** (8-9) | 250 019 611 RVs in `all_source_rvs`, 84 672 577 (33.9%) have `radial_velocity_single_is_valid = true` (cutting $\lvert\mathrm{RV}\rvert > 600\ \mathrm{km\ s}^{-1}$ from 17.3% to 0.25%, though 10-28% of invalid RVs carry real signal). ~300 000 valid RVs missing from `gaia_source` (duplicate losers). $\mathrm{RV}_{\mathrm{Gaia}} - \mathrm{RV}_{\mathrm{APOGEE}}$ shifts $+0.15\ \mathrm{km\ s}^{-1}$ per $-1$ dex `[Fe/H]`. `vbroad` matches GES $v\sin i$ up to ~100 km s$^{-1}$ (dispersion ~12 km s$^{-1}$), underestimates above. | 18-21 |
| **Non-Single Stars** (10) | Campbell elements provided directly. A few thousand `OrbitalAlternative*` rows have correlations outside $[-1, 1]$; `goodness_of_fit` in `AstroSpectroSB1/2` and `EclipsingSpectroSB1/2` is underestimated due to a bug using rescaled RV errors. | 21 |
| **SSOs & Extragalactic** (11-12) | 340k+ Gaia-only asteroid orbits ($a$ precision to $10^{-10}$), 314 comets tighter than ground data, 55 510 spin inversions (91% period agreement with DAMIT). In `grav_lens_components`, high-PM stars misclassified as QSOs create fake lens chains (14 093 seeds with $\mu > 50\ \mathrm{mas\ yr}^{-1}$). | 22-26 |
| **Variability** (13) | Zero/negative errors (`segments_rotation_period_error`), duplicated RV/$G_{\mathrm{RVS}}$ Fourier columns, out-of-range parameters, and divergent `vari_rrlyrae.average_rv` (prefer `gaia_source.radial_velocity`). | 26-27 |
| **APs & ISM** (14-15) | DSC and UCA agree for 96.6% of $1.10\times 10^9$ jointly classified sources. Dropping the DR3 exponential extinction prior caused GSP-Phot to strongly overestimate $A_0$ in the local bubble (median `azero_gspphot_lower` = 0.36 mag within 50 pc; TGE maps sit ~+0.1 mag above Planck). In `ap_chem`, require uncalibrated abundance non-null before using calibrated values (`flags_gspspec = 9` bug). `ap_hot` lacks $\log g$ sensitivity (clumps near 4); `ap_emission` `[Fe/H]` is unreliable. | 27-32 |

![gdr4 p215 local bubble a0](../../../assets/images/gdr4_p215_local_bubble_a0.png)
*Fig. 46 of DPACP-215, p. 29. Extinction $A_0$ for local-bubble stars ($\varpi > 20$ mas, $d < 50$ pc) vs $G_{\mathrm{BP}} - G_{\mathrm{RP}}$ in GSP-Phot (`azero_gspphot_lower`, left), ESP-CS (middle), and ESP-HS (right), showing the severe GSP-Phot local-bubble overestimation.*

## 6. Using it
Safe ADQL selection query (untested) implementing DPACP-215 Table 3 rules without accidentally dropping NSS/SEAPipe rows:

```sql
-- (untested) Clean astrometric sample keeping NSS and SEAPipe while excluding SIF-CF
SELECT source_id, ra, dec,
       parallax - COALESCE(tentative_parallax_bias, 0.0) AS parallax_corr,
       parallax_error, astrometry_origin, phot_g_mean_mag,
       gaia_phot_bp_rp_excess_factor_corr(bp_rp, phot_bp_rp_excess_factor) AS c_star
FROM gaiadr4.gaia_source
WHERE astrometry_origin != 'crowded_field_source'
  AND (unreliable_astrometry = false OR unreliable_astrometry IS NULL)
  AND (astrometric_sigma5d_max <= 10.0 OR astrometric_sigma5d_max IS NULL)
  AND parallax > 10.0
LIMIT 100;
```

## 7. Summary of Caveats (Table 3, p. 32)
1. Check `unreliable_astrometry` for AGIS, and never filter blindly on nullable auxiliary columns like `astrometric_sigma5d_max` if keeping NSS/SEAPipe.
2. Subtract `tentative_parallax_bias` for **both** AGIS and SEAPipe parallaxes.
3. Account for underestimated formal errors (1.3x in M4, up to 4x for binaries, up to 10% even when $\epsilon = 0$).
4. Exclude SIF-CF parallaxes and proper motions (`astrometry_origin != 'crowded_field_source'`) unless field-specific offsets are corrected.
5. For close pairs, cross-check $G$ across PhotPipe, IDU `raw_g_mean_mag`, and SEAPipe, and cut on $C^\ast$ via `gaia_phot_bp_rp_excess_factor_corr`.
6. Watch for duplicate `used_by_agis_al = true` peaks in overlapping 2D bright-star windows ($G < 13$) in `epoch_astrometry`.
7. Do not trust GSP-Phot $A_0$ blindly (local-bubble bias), `ap_hot` $\log g$, `ap_emission` `[Fe/H]`, or `vari_rrlyrae.average_rv`; check uncalibrated abundances before calibrated ones in `ap_chem`.

## 8. Thesis angle (exoplanets and astrometry)
DPACP-215 is the mandatory pre-flight checklist before running any DR4 exoplanet or astrometry analysis:
1. **Null-safe queries:** Always guard `astrometric_sigma5d_max` cuts with `OR IS NULL` so you do not discard NSS planet hosts and SEAPipe companions.
2. **Host-star distances and masses:** Subtract `tentative_parallax_bias` (for AGIS and SEAPipe), inflate formal errors (~10% floor even at $\epsilon=0$, more for bright/binary stars), and do **not** feed biased local-bubble GSP-Phot $A_0$ into stellar mass/radius isochrones for $d < 50$ pc planet hosts.
3. **Bright-star epoch refits ($G < 13$):** Check for overlapping-window duplicate peaks with `used_by_agis_al = true` before fitting orbits to `epoch_astrometry`.
4. **NSS vetting:** Do not rely solely on `goodness_of_fit` in `AstroSpectroSB1/2` (underestimated due to RV error rescaling bug), and filter out `OrbitalAlternative*` rows with correlations outside $[-1, 1]$.

## Points to remember
- DPACP-215 validates 122 tables (>4 500 columns) across all 7 astrometric pipelines, GOG 21 simulations, and external benchmarks.
- Close-pair completeness jumps sharply over DR3 between 0.2 and 0.8 arcsec; depth reaches $G \approx 20.6$ in dense fields.
- Filtering on `astrometric_sigma5d_max < 10` silently drops NSS and SEAPipe rows (where that column is null).
- AGIS formal errors are underestimated by 1.3x (M4 vs HST), up to 4x (NSS binaries), and up to 10% even when $\epsilon = 0$ (because $\epsilon_0$ is not recomputed after outlier rejection).
- SEAPipe shares AGIS's $\sim -60\ \mu$as parallax bias; SIF-CF has 1-2 mas field-dependent offsets and should be excluded for precision astrometry.
- Close-pair $G$ magnitudes disagree by $>0.2$ mag in 25% of pairs across six diagnostic branches (A-F); compute $C^\ast$ via UDF `gaia_phot_bp_rp_excess_factor_corr`.
- $>10\%$ of bright ($G < 11$) mean XP covariances are singular in double precision; ungated epoch XP spectra have unmasked 4-sample charge injections.
- `nss` `AstroSpectroSB1/2` and `EclipsingSpectroSB1/2` `goodness_of_fit` is underestimated; some `OrbitalAlternative*` rows have correlations outside $[-1,1]$.
- GSP-Phot overestimates local-bubble extinction (median `azero_gspphot_lower` = 0.36 mag within 50 pc) after dropping the DR3 exponential prior; TGE sits ~+0.1 mag above Planck.
- In `ap_chem`, require uncalibrated abundance non-null before using calibrated values (`flags_gspspec = 9` bug).

## Questions to check yourself
1. Why does filtering on `astrometric_sigma5d_max < 10` accidentally remove NSS and SEAPipe sources from `gaia_source`?
2. Why are AGIS parallax uncertainties underestimated by up to 10% even for well-behaved stars with rescaled `astrometric_excess_noise = 0`?
3. How do SEAPipe and SIF-CF parallax biases compare to AGIS, and how should each be treated?
4. What causes the six branches (A-F) when comparing $G$ magnitudes from IDU, PhotPipe, and SEAPipe for close pairs, and how do you compute $C^\ast$ in DR4?
5. What happens in `epoch_astrometry` for pairs of bright stars ($G < 13$) observed in overlapping 2D windows?
6. Why is `goodness_of_fit` underestimated in `AstroSpectroSB1/2` and `EclipsingSpectroSB1/2`?
7. Why is `azero_gspphot` biased high in the local bubble ($d < 50$ pc), and why must you check uncalibrated columns before calibrated ones in `ap_chem`?
8. What creates fake gravitational-lens chains in `grav_lens_components`?

> [!example]- Answers
> 1. `astrometric_sigma5d_max` is null for SEAPipe and NSS rows in `gaia_source`, so a numeric `< 10` SQL predicate evaluates to unknown and drops them (p. 7).
> 2. AGIS does not recompute `agis_source_excess_noise` ($\epsilon_0$) after final outlier rejection, leaving formal errors underestimated by up to 10% even when rescaled $\epsilon = 0$ (p. 9).
> 3. SEAPipe shares AGIS's $\sim -60\ \mu$as bias (apply the AGIS bias recipe); SIF-CF has 1-2 mas field-dependent offsets and should be excluded via `astrometry_origin` unless corrected (pp. 14-15, p. 32).
> 4. Blend vs resolved-component identity swaps between pipelines; $C^\ast$ is not stored as a column and must be computed with the archive UDF `gaia_phot_bp_rp_excess_factor_corr` (p. 13, pp. 15-16).
> 5. Duplicate "yielding" peaks in overlapping 2D windows can both be marked `used_by_agis_al = true` (p. 9).
> 6. A bug used rescaled RV uncertainties when computing `goodness_of_fit` (p. 21).
> 7. DR4 dropped the DR3 exponential extinction prior in GSP-Phot (giving median `azero_gspphot_lower` = 0.36 mag within 50 pc). In `ap_chem`, a `flags_gspspec = 9` bug can populate calibrated values when the uncalibrated abundance is null (p. 27, p. 29).
> 8. High-proper-motion stars ($\mu > 50\ \mathrm{mas\ yr}^{-1}$, 14 093 seeds) misclassified as QSOs get clustered into fake multi-image lens chains (p. 26).

## Linked References
- [[Cross-pipeline validation caveats in Gaia DR4 astrometry, photometry, and APs]]
- [[Gaia DR4 content in numbers and the multi-pipeline gaia_source curation]]
- [[DPACP-297_Content_and_Properties]]
- [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
- [[01_Introduction_to_Gaia_DR4]]
- [[02_Simulated_Data_and_Pre-processing]]
- [[all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4]]
- [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]]
- [[Known gaia_source problems in Gaia DR4, NSS sources without parallax and duplicate pairs within 120 mas]]
- [[Validation of the Gaia DR4 catalogue, statistics, internal consistency, GOG simulations and external comparisons]]
- [[SEAPipe source environment analysis, selection function, and secondary error caveats]]
- [[Gaia_DR4_MOC]]
