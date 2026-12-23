---
layout: "default"
title: "DPACP-243 Statistical Parameters RV Vbroad Grvs"
---
# DPACP-243 Statistical Parameters RV Vbroad Grvs

## Metadata
- **Authors:** A. Lobel, K. Benson, L. Guy, G. M. Seabroke, M. Smith, P. Sartoretti, D. Katz, A. Guerrier, R. Blomme, D. Chosson, Y. Frémat, E. Gosset, O. Marchal, P. Panuzzo, Y. Damerdji, M. David, R. Haigron, H. E. Huckle, P. de Laverny, A. Recio-Blanco, P. Alonso Palicio, N. Cristi-Cambiaso, F. Thévenin, S. Baker, A. Barbier, L. Casamiquela, M. Cropper, C. Dolding, C. Hottier, T. Mazeh, F. Royer, O. Snaith, C. Soubiran, O. Vanel, K. Weingrill, D. Bashi, N. Brouillet, E. Caffau, L. Chemin, S. Faigler, and N. Leclerc
- **Title:** Gaia Data Release 4: Statistical parameters for radial velocity, line broadening, and RVS magnitude time series
- **Journal:** A&A, Gaia DR4 special issue (manuscript no. output, dated November 17, 2026)
- **Status:** Received 18 August 2026, accepted 6 November 2026
- **PDF:** DR4-DPACP-243-Statistical_Parameters_for_RV_Vbroad_and_Grvs.pdf
- **Reference index:** [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read the entire paper, pp. 1 to 24 of DR4-DPACP-243-Statistical_Parameters_for_RV_Vbroad_and_Grvs.pdf: abstract and Sect. 1 (pp. 1-2), Sect. 2 regular/robust definitions, ADQL example, RV/$G_\mathrm{RVS}$/`vbroad` summaries, Tables 1-4, V737 Cen & RS Cyg, and `rv_chisq_pvalue`/amplitude analysis (pp. 2-11), Sect. 3.1 transit outlier detection (`rv_outlier_condition`, `outlier_status`) (pp. 11-14), Sect. 3.2 SB1 (AI Cep), exoplanet host (CS Pyx), and ellipsoidal binary (7 Lyn) demonstrations (pp. 14-15), Sect. 4 discussion and summary (pp. 15-16), Appendices A-D parameter distributions (pp. 18-22), and Appendix E Tables E.1-E.4 (pp. 23-24). Thesis remarks and derivation steps marked "(my step)" are my own context.

## Executive Summary
The Non-Constancy Detection (NCD) module runs at the end of the CU6 RVS pipeline to compute **47 source-level statistical parameters** in `all_source_rvs` and **two transit-level outlier flags** (`rv_outlier_condition`, `outlier_status`) in `rvs_epoch_parameters_single` for the $\sim 40$ million bright RVS sources ($G_\mathrm{RVS}^\mathrm{ext} \le 14$, $\ge 2$ valid transits; **40 005 978 sources**, **1 343 407 434 RV transits**) (p. 1, Table E.4, p. 24). Because Gaia's scanning law produces irregular, sky-dependent cadences, NCD pairs classical ("regular") estimators with **robust** estimators computed after rejecting outlier transits via interquartile range (IQR) plus cross-correlation function (CCF) quality checks. This lets users screen for RV-constant stars, high-amplitude SB1s (up to $700\ \mathrm{km\,s^{-1}}$), pulsators, ellipsoidal binaries, and low-amplitude exoplanet hosts (down to $K \approx 300\ \mathrm{m\,s^{-1}}$, e.g. CS Pyx b) via TAP queries before downloading DataLink epoch tables.

## 1-2. The 47 NCD Statistical Parameters (`all_source_rvs`)
NCD processes valid transits (`rv_validity_flag = 't'`, `grvs_validity_flag = 't'`, `vbroad_validity_flag = 't'`) for $G_\mathrm{RVS}^\mathrm{ext} \le 14$, excluding potential emission-line stars and SB2s ($\ge 10$ double-lined epochs). `vbroad` statistics exist only for $G_\mathrm{RVS}^\mathrm{ext} \le 12$ (7 139 909 sources). Basic parameters require $\ge 2$ valid transits (skewness $\ge 3$, kurtosis $\ge 4$); if outlier rejection leaves only 1 valid transit (93 260 sources), only `rv_mean_robust` is provided so users can identify that transit (pp. 3-4).

| Category | Count | Archive columns in `all_source_rvs` (Tables 1-3, pp. 7-8) |
|---|---|---|
| **RV Regular** (18) | 18 | `rv_nb_stat_transits`, `rv_time_duration`, `rv_min`, `rv_max`, `rv_amplitude`, `rv_mean`, `rv_median`, `rv_mean_of_errors`, `rv_mad` (scaled $\times 1.4826$), `rv_std_dev` (Bessel $N-1$), `rv_skewness`, `rv_kurtosis`, `rv_abbe_value`, `rv_interquartile_range`, `rv_uwe`, `rv_pc05`, `rv_pc95`, `rv_mean_ccf_max` (`RvDir`) |
| **RV Robust** (14) | 14 | `rv_nb_stat_transits_robust`, `rv_chisq_pvalue`, `rv_min_robust`, `rv_max_robust`, `rv_amplitude_robust` (capped at $700\ \mathrm{km\,s^{-1}}$), `rv_mean_robust`, `rv_median_robust`, `rv_mean_of_errors_robust`, `rv_std_dev_robust`, `rv_interquartile_range_robust`, `rv_uwe_robust`, `rv_pc05_robust`, `rv_pc95_robust`, `rv_mean_ccf_max_robust` |
| **$G_\mathrm{RVS}$ Regular & Robust** (7 + 2) | 9 | Regular: `grvs_mag_nb_transits`, `grvs_mag_mean`, `grvs_mag_median`, `grvs_mag_mad`, `grvs_mag_std_dev`, `grvs_mag_pc05`, `grvs_mag_pc95`. Robust (IQR-filtered): `grvs_mag_nb_stat_transits_robust`, `grvs_mag_amplitude_robust` |
| **`vbroad` Regular** (6, $G_\mathrm{RVS}^\mathrm{ext} \le 12$) | 6 | `vbroad_nb_transits`, `vbroad_mean`, `vbroad_mad` ($\times 1.4826$), `vbroad_std_dev`, `vbroad_pc05`, `vbroad_pc95` |

> [!math]- Derivation: Key NCD Estimators (Normalised MAD, IQR Fences, Weighted $\chi^2$ P-value, Abbe)
> 1. **Normalised MAD (Sect. 2.1, p. 2):** for a Gaussian $X \sim \mathcal{N}(\mu, \sigma^2)$, the median of $\lvert X - \mu\rvert$ satisfies $\Phi(\mathrm{MAD}/\sigma) = 3/4$ (my step), so:
> $$\mathrm{MAD}_\mathrm{norm} = \frac{1}{\Phi^{-1}(3/4)}\,\mathrm{median}\bigl(|v_j - \mathrm{median}(v)|\bigr) \simeq 1.4826\,\mathrm{MAD}$$
> used for `rv_mad` and `vbroad_mad`.
>
> 2. **IQR outlier fences (Sect. 3.1, pp. 11-12):** with $\mathrm{IQR} = Q_3 - Q_1$:
> $$v_j < Q_1 - k\cdot\mathrm{IQR} \quad \text{or} \quad v_j > Q_3 + k\cdot\mathrm{IQR}$$
> NCD uses $k = 3$ (large outliers, vs classical Tukey $k = 1.5$) for RV and $G_\mathrm{RVS}$, and a lower-only fence with $k = 1.1$ for normalised `CcfMax` $\in [0, 1]$ (high `CcfMax` means a better template match, so no upper fence is applied).
>
> 3. **Weighted $\chi^2$ P-value (`rv_chisq_pvalue`, Sect. 2.5.1, p. 9):** computed on non-outlier transits $j = 1,\dots,N_\mathrm{rob}$ with inverse-variance weights $w_j = 1/\epsilon_j^2$ ($\epsilon_j =$ `radial_velocity_error`) (my step, standard formulation matching p. 9):
> $$\bar{v}_w = \frac{\sum_j v_j / \epsilon_j^2}{\sum_j 1/\epsilon_j^2}, \qquad \chi^2 = \sum_{j=1}^{N_\mathrm{rob}} \frac{(v_j - \bar{v}_w)^2}{\epsilon_j^2}, \qquad P = Q\!\left(\frac{N_\mathrm{rob}-1}{2},\,\frac{\chi^2}{2}\right)$$
> where $Q$ is the upper regularised incomplete gamma function. Under constant RV with accurate Gaussian errors, $P \sim U(0, 1)$; $P < 0.05$ flags candidate RV variables (allowing a 5% false-positive rate among constant stars).
>
> 4. **Abbe first-difference test (`rv_abbe_value`, Sect. 2.1, p. 2):** ratio of mean square successive difference to sample variance (same form as von Neumann $\eta/2$); random noise gives $\sim 1$, whereas smooth correlated variability gives small values.

### 2.4-2.5 Population behaviour of RV, $G_\mathrm{RVS}$, `vbroad`, and `rv_chisq_pvalue`
- **Transit counts (Fig. 1, p. 3):** regular `rv_nb_stat_transits` peaks near $\sim 34$ transits (range 2-209); outlier removal shifts the robust peak to $\sim 22$ transits ($\sim 12$ transits removed on average, crossover near 28).
- **Peak-to-peak amplitude (Fig. 4, p. 5):** regular `rv_amplitude` extends to $2000\ \mathrm{km\,s^{-1}}$ for faint stars ($G_\mathrm{RVS}^\mathrm{ext} > 12$), whereas `rv_amplitude_robust` is capped at **$700\ \mathrm{km\,s^{-1}}$** because transits beyond $\pm 350\ \mathrm{km\,s^{-1}}$ from the robust median are flagged.
- **Chi-square P-value census (Sect. 2.5.1, Fig. 9, p. 9):**
  - **21.99 million** stars hit the numerical floor $P \le 10^{-16}$ (largely faint stars $G_\mathrm{RVS}^\mathrm{ext} \ge 12$-13 where transit uncertainties do not grow fast enough to match internal scatter and residual outliers).
  - **8.60 million** stars have $0 < P \le 0.05$ (**7.17M** with $0 < P \le 0.01$, **5.88M** with $0 < P \le 0.001$), including $\sim 1.4$M known DR4 NSS sources. Among 17.77M stars with $P > 0$ and $\ge 2$ robust transits, 7.61M ($\sim 43\%$) have `rv_nb_stat_transits_robust >= 10` and $0 < P \le 0.05$.
- **Amplitude vs $G_\mathrm{RVS}$ amplitude (Fig. 10, p. 10):** RV-constant stars cluster at `rv_amplitude_robust` $\lesssim 2\ \mathrm{km\,s^{-1}}$, `grvs_mag_amplitude_robust` $\lesssim 0.5$ mag, and `rv_mean_of_errors_robust` $< 10\ \mathrm{km\,s^{-1}}$. Above $G_\mathrm{RVS}^\mathrm{ext} \ge 13.0$, inflated `rv_amplitude_robust` ($> 100\ \mathrm{km\,s^{-1}}$) and $P \simeq 0$ must be treated with caution.
- **`vbroad` (Fig. 7, p. 8):** `vbroad_mean` spans $5$-730 $\mathrm{km\,s^{-1}}$ with peak near $\sim 12\ \mathrm{km\,s^{-1}}$ (rising toward fainter stars $10 \le G_\mathrm{RVS}^\mathrm{ext} \le 12$).
- **Pulsation examples (Sect. 2.4.2-2.4.3):**
  - Classical Cepheid **V737 Cen** ($G_\mathrm{RVS}^\mathrm{ext} = 5.48$, 78 transits, $P_\mathrm{puls} \simeq 7.066$ d, Fig. 6): `rv_amplitude_robust = 22.73` km/s, `rv_mean_of_errors_robust = 173` m/s, `grvs_mag_amplitude_robust = 0.24` mag.
  - Carbon-rich Mira **RS Cyg** ($G_\mathrm{RVS}^\mathrm{ext} \simeq 4.34$, 49 transits, $P_\mathrm{puls} = 395$-434 d, Fig. 8): `rv_amplitude_robust = 18.38` km/s, `grvs_mag_amplitude_robust = 0.8` mag, and correlated `vbroad` cycles (`vbroad_std_dev = 3.02` km/s, full amplitude $\sim 12$ km/s).

![gdr4 p243 amp pvalue](../../../assets/images/gdr4_p243_amp_pvalue.png)
*Fig. 10 of DPACP-243, p. 10. `rv_amplitude_robust` vs `grvs_mag_amplitude_robust` colour-coded by `rv_chisq_pvalue` (top left) and `rv_mean_of_errors_robust` (top right), plus magnitude-binned distributions (bottom).*

## 3.1 Transit-Level Outlier Detection (`rv_outlier_condition` & `outlier_status`)
In DR3, IQR filtering alone worked down to $G_\mathrm{RVS} \simeq 12$ but under-detected faint RV outliers (detection rate scaled as a square root of magnitude instead of linearly) (p. 12). DR4 therefore augments IQR with transit-level CCF diagnostics from `RvDir`, `RvFou`, and `RvMdM` (`CcfMax`, `CcfSigFwhm`, `CcfNoise`, `CcfKurtosis`).

### Eight transit properties and four Boolean test-cases (Tables E.1-E.2, p. 23)
- **Prop1-Prop4:** large IQR outlier ($k=3$) in transit RV, `CcfSigFwhm`, `CcfNoise`, or `CcfKurtosis`.
- **Prop5:** non-robust `rv_amplitude > 800` km s$^{-1}$; **Prop6:** $\lvert v_j - \mathrm{median}_\mathrm{IQR}\rvert > 350\ \mathrm{km\,s^{-1}}$; **Prop7:** `CcfSigFwhm > 1000` km/s or NaN; **Prop8:** `CcfMax < 0.15` (in `RvDir`/`RvFou`) or NaN.
- **Top 4 ranked test-cases** (ordered by minimising `rv_mean_robust` residuals against CU6 `AuxRadVel` RV-constant standards):
  - Case 1: $(\text{Prop1} \lor \text{Prop2} \lor \text{Prop3}) \land \text{Prop4} \land \text{Prop8}$
  - Case 2: $(\text{Prop1} \lor \text{Prop4}) \land \text{Prop6} \land \text{Prop7} \land \text{Prop8}$
  - Case 3: $\text{Prop5} \lor \text{Prop6}$
  - Case 4: $\text{Prop8} \land \text{Prop7}$
- Logical OR combinations of these 4 cases yield 15 outlier levels (`1=FFFT` to `15=TTTT`), mapped linearly onto **`rv_outlier_condition` $\in [0.70, 0.98/1.00]$ in steps of $0.02$** (`0` = not an RV outlier).

![gdr4 p243 outlier condition](../../../assets/images/gdr4_p243_outlier_condition.png)
*Fig. 12 of DPACP-243, p. 11. Top: histogram of `rv_outlier_condition >= 0.7` (19.59% of all RV transits). Bottom: number of RV outlier transits per source by magnitude; above $G_\mathrm{RVS}^\mathrm{ext} > 13.0$ almost every star has at least one outlier transit (peak at 6-8).*

![gdr4 p243 rv before after outliers](../../../assets/images/gdr4_p243_rv_before_after_outliers.png)
*Fig. 13 of DPACP-243, p. 12. Transit RV vs $G_\mathrm{RVS}$ before (top left) and after (top right) removing `rv_outlier_condition >= 0.7`, cleanly eliminating the extreme $\pm 500$ km/s wings (bottom panels).*

### `outlier_status` (Table E.3, p. 23; Table E.4, p. 24)
`outlier_status` is an integer case code (not a bitmask) combining RV, `vbroad`, $G_\mathrm{RVS}$, and `CcfMax` outliers (`-1` = invalid transit `rv_validity_flag = 'f'`, ignore; `0` = clean in all four, 78.6%; `1` = RV only; `2` = `vbroad` only; `3` = $G_\mathrm{RVS}$ only; `8` = `CcfMax` only; `4, 5, 6, 7, 9, 12, 13` = multi-channel combinations; `10, 11, 14, 15` have zero occurrences).

| Channel / cut (Table E.4, p. 24) | Parent transits | Outlier transits | Outlier fraction (%) |
|---|---|---|---|
| **All four channels (`outlier_status > 0`)** | 1 343 407 434 (40 005 978 sources) | - | **21.4%** |
| **RV (`rv_outlier_condition >= 0.7`)** | 1 343 407 434 | 263 229 434 | **19.59%** (`>0.7`: 13.62%; `>0.9`: 10.43%) |
| **$G_\mathrm{RVS}$ (IQR $k=3$)** | 942 916 444 (36 695 636 sources) | 7 180 500 | **0.77%** |
| **`vbroad` (IQR $k=3$, $G_\mathrm{RVS}^\mathrm{ext} \le 12$)** | 118 766 120 (7 139 909 sources) | 977 983 | **0.82%** |
| **`CcfMax` (lower IQR $k=1.1$)** | 1 343 407 434 | 17 060 000 | **1.27%** |

![gdr4 p243 outlier status](../../../assets/images/gdr4_p243_outlier_status.png)
*Fig. 14 of DPACP-243, p. 13. Distribution of `outlier_status` (top: 78.6% clean at 0, 21.4% flagged across 1-13), transit $G_\mathrm{RVS}$ histogram (bottom left), and RV distributions by outlier channel (bottom right).*

## 3.2 Science Demonstrations: SB1s, Exoplanet Hosts, and Ellipsoidal Binaries
1. **High-amplitude eclipsing SB1 AI Cep (Fig. 16 top, p. 14):** $G_\mathrm{RVS}^\mathrm{ext} = 8.15$, `rv_amplitude_robust = 495.31` km/s, `rv_chisq_pvalue = 0`, `rv_mean_of_errors_robust = 8.1` km/s, `grvs_mag_amplitude_robust = 0.67` mag. Multi-scale Lomb-Scargle + Keplerian fit (28 transits) gives $P_\mathrm{orb} = 4.225295$ d, $e = 0.064$, $K = 228.3 \pm 2$ km/s, $\gamma = -27.77 \pm 1.27$ km/s (showing why `rv_median_robust = 52.31` km/s differs from $\gamma$ in sparsely sampled binaries).
2. **Low-amplitude exoplanet search (Fig. 16 bottom, pp. 3, 14-15):** querying `external_apparent_grvs <= 10.0`, `rv_chisq_pvalue < 0.0001`, `rv_nb_stat_transits_robust >= 50`, `rv_amplitude_robust < 2` returns **3 484 sources**, yielding **14 G/F dwarfs** with converged Keplerian orbits ($300 < K < 900\ \mathrm{m\,s^{-1}}$), including **4 known giant-planet hosts**: HD 178911B, 70 Vir, HD 68638A, and **CS Pyx** (HD 73256, $G_\mathrm{RVS}^\mathrm{ext} = 7.09$, 77 transits over 1805 d). For CS Pyx, DR4 recovers $P_\mathrm{orb} = 2.54753$ d, $K = 327 \pm 37\ \mathrm{m\,s^{-1}}$, $e = 0.144 \pm 0.105$, $\gamma = 29.604 \pm 0.024\ \mathrm{km\,s^{-1}}$, `rv_chisq_pvalue` $= 2.6 \times 10^{-13}$, $\mathrm{FAP} \simeq 10^{-8}$, confirming CS Pyx b (Udry et al. 2003).
3. **Ellipsoidal binary 7 Lyn (Fig. 17, p. 15):** K0/5 III ($G_\mathrm{RVS}^\mathrm{ext} = 4.39$, 58 transits over 1869 d), $P_\mathrm{orb} = 124.94$ d, $e = 0.011$, $K = 16.56$ km/s, $\gamma = -10.62$ km/s. Phased $G_\mathrm{RVS}$ (`grvs_mag_amplitude_robust = 0.18` mag) shows **two minima per orbit ($P_\mathrm{phot} = P_\mathrm{orb}/2$)** from tidally distorted projected surface area, and phased `vbroad` (`vbroad_mean = 19.31` km/s, amplitude $2.2$ km/s vs $\pm 0.3$ km/s error) varies in sync with the orbit, cleanly separating ellipsoidal binaries from radial pulsators like V737 Cen and RS Cyg.

![gdr4 p243 rv exoplanet sb1](../../../assets/images/gdr4_p243_rv_exoplanet_sb1.png)
*Fig. 16 of DPACP-243, p. 14. Phased DR4 RV curves for AI Cep (top, $K = 228.3$ km/s) and exoplanet host CS Pyx (bottom, $K = 327 \pm 37$ m/s, $P_\mathrm{orb} = 2.54753$ d), spanning three orders of magnitude in RV amplitude.*

![gdr4 p243 7lyn ellipsoidal](../../../assets/images/gdr4_p243_7lyn_ellipsoidal.png)
*Fig. 17 of DPACP-243, p. 15. Multi-product phased curves for ellipsoidal binary 7 Lyn ($P_\mathrm{orb} = 124.94$ d): RV (top), double-wave $G_\mathrm{RVS}$ at $P_\mathrm{orb}/2$ (middle), and phase-locked `vbroad` (bottom).*

## Using it
All queries below are **untested** and use only table/column names printed in DPACP-243 (Sect. 2.3 p. 3, Tables 1-4 pp. 7-8, Sect. 3.2.1 p. 14).

```sql
-- Untested ADQL (adapted from Sect. 2.3, p. 3): screen bright low-amplitude RV variables (exoplanet / pulsator candidates)
SELECT source_id, external_apparent_grvs,
       rv_nb_stat_transits, rv_mean, rv_median,
       rv_nb_stat_transits_robust, rv_mean_robust, rv_median_robust,
       rv_amplitude_robust, rv_chisq_pvalue, rv_mean_of_errors_robust,
       rv_uwe_robust, rv_mean_ccf_max_robust,
       grvs_mag_mean, grvs_mag_nb_stat_transits_robust,
       grvs_mag_is_valid, grvs_mag_amplitude_robust
FROM gaiadr4.all_source_rvs
WHERE external_apparent_grvs <= 10.0
  AND rv_median IS NOT NULL
  AND rv_chisq_pvalue < 0.0001
  AND rv_nb_stat_transits_robust >= 50
  AND rv_amplitude_robust < 2.0
  AND 1.0 * rv_nb_stat_transits_robust / rv_nb_stat_transits >= 0.30   -- avoid >70% outlier stars (p. 13, 15)
```

```sql
-- Untested ADQL: select clean RV-constant host stars (e.g. vetting astrometric exoplanet candidates against hidden SB1s)
SELECT source_id, external_apparent_grvs, rv_median_robust,
       rv_chisq_pvalue, rv_amplitude_robust, rv_mean_of_errors_robust,
       rv_nb_stat_transits_robust, rv_mean_ccf_max_robust
FROM gaiadr4.all_source_rvs
WHERE external_apparent_grvs <= 12.0
  AND rv_nb_stat_transits_robust >= 15
  AND rv_chisq_pvalue > 0.05
  AND rv_mean_of_errors_robust < 2.0
  AND rv_mean_ccf_max_robust >= 0.15
```

## Caveats and Known Limitations
- **Faint-end $P \le 10^{-16}$ and amplitude inflation ($G_\mathrm{RVS}^\mathrm{ext} \ge 12$-13):** transit errors do not grow fast enough to match internal scatter and residual outliers, causing 21.99M stars to hit $P \le 10^{-16}$ and inflating `rv_amplitude_robust` (pp. 9-11, p. 15).
- **High outlier fraction ($> 70\%$):** if $> 70\%$ of a source's RV transits are flagged as outliers, the surviving transits are typically poor quality and both regular and robust statistics should be distrusted (p. 13, p. 15).
- **M-type stars ($T_\mathrm{eff} \le 3800$ K):** template mismatch produces multimodal RV time series and negative-velocity asymmetry ($< -500$ km/s) that escape outlier rejection (pp. 4-5, p. 15).
- **Low `rv_mean_ccf_max` ($< 0.1$):** indicates suboptimal template matches or noisy transits (Appendix D, p. 22).
- **Exclusions and magnitude limits:** emission-line stars and SB2s ($\ge 10$ double-lined epochs) are excluded; `vbroad` statistics exist only for $G_\mathrm{RVS}^\mathrm{ext} \le 12$; `rv_mean` / `rv_median_robust` is not equal to an SB1 systemic $\gamma$-velocity (pp. 3-4, p. 14).
- **Different `rv_outlier_condition` thresholds:** NCD uses $\ge 0.70$ to compute robust statistics, whereas DPACP-240 uses $\ge 0.76$ for bit 9 epoch invalidation (DPACP-240 p. 8).

## Relevance for a thesis
For an exoplanet and astrometry thesis, NCD parameters in `all_source_rvs` provide an instant TAP-level vetting layer before downloading DataLink epoch RVs:
- **Screening astrometric exoplanet candidates:** check `rv_chisq_pvalue`, `rv_amplitude_robust`, `rv_mean_of_errors_robust`, and `rv_nb_stat_transits_robust` to spot hidden short-period SB1s or brown dwarfs among astrometric candidates ($G_\mathrm{RVS}^\mathrm{ext} \le 12$).
- **Finding quiet hosts or hot-Jupiter RV signals:** as CS Pyx b proves, for bright stars ($G_\mathrm{RVS}^\mathrm{ext} \le 10$, $\ge 50$ robust transits), Gaia DR4 RVs alone can detect $K \gtrsim 300\ \mathrm{m\,s^{-1}}$ hot Jupiters, or put an upper limit on short-period companions when $P > 0.05$.
- **Distinguishing orbital motion from stellar activity/pulsation:** combine `rv_amplitude_robust`, `grvs_mag_amplitude_robust`, and `vbroad_std_dev` (Table 4) to tell non-eclipsing companions apart from Cepheids, Miras, and ellipsoidal giants.

## Points to remember
- NCD computes 47 source-level parameters in `all_source_rvs` (18 regular + 14 robust RV, 7+2 $G_\mathrm{RVS}$, 6 `vbroad`) and 2 transit flags (`rv_outlier_condition`, `outlier_status`) in `rvs_epoch_parameters_single` for ~40M stars ($G_\mathrm{RVS}^\mathrm{ext} \le 14$).
- Always start variability screening with robust parameters (`rv_chisq_pvalue`, `rv_amplitude_robust`, `rv_nb_stat_transits_robust`, `rv_mean_of_errors_robust`) and check `rv_mean_ccf_max_robust >= 0.15`.
- DR4 augments IQR ($k=3$) with CCF diagnostics (`CcfMax`, `CcfSigFwhm`, `CcfNoise`, `CcfKurtosis`) via 4 ranked Boolean test-cases mapped to `rv_outlier_condition` $\in [0.70, 1.00]$ (0 = clean).
- 21.4% of all transits have `outlier_status > 0`, dominated by RV outliers (19.59%, 263.2M transits) vs 0.77% $G_\mathrm{RVS}$, 0.82% `vbroad`, 1.27% `CcfMax`; `outlier_status = -1` means invalid transit.
- `rv_amplitude_robust` is capped at $700\ \mathrm{km\,s^{-1}}$ (transits $> \pm 350$ km/s from median are flagged).
- 8.60M stars have $0 < P \le 0.05$ (candidate RV variables), while 21.99M hit $P \le 10^{-16}$ due to underestimated faint-end transit errors ($G_\mathrm{RVS}^\mathrm{ext} \ge 12$-13).
- Distrust both regular and robust statistics if $> 70\%$ of RV transits are flagged as outliers, or for faint M dwarfs with multimodal template-mismatch RVs.
- Bright stars with $\ge 50$ robust transits reach down to $K \approx 300\ \mathrm{m\,s^{-1}}$ (confirming hot Jupiter CS Pyx b at $K = 327 \pm 37\ \mathrm{m\,s^{-1}}$).
- Combining RV, $G_\mathrm{RVS}$, and `vbroad` distinguishes ellipsoidal binaries ($P_\mathrm{phot} = P_\mathrm{orb}/2$, phased `vbroad`) from radial pulsators.

## Questions to check yourself
1. Why did Gaia DR4 add CCF-shape diagnostics to the DR3 IQR filter for RV outlier transit detection?
2. Why do 21.99 million stars have `rv_chisq_pvalue <= 1e-16`, and why does that not mean all of them are real binaries?
3. What ADQL cuts in `all_source_rvs` isolate bright low-amplitude RV variables like the exoplanet host CS Pyx?
4. When should you distrust both regular and robust NCD statistics for a source?
5. How does combining RV, $G_\mathrm{RVS}$, and `vbroad` time series help separate ellipsoidal binaries (like 7 Lyn) from pulsators (like V737 Cen or RS Cyg)?
6. Why is `rv_mad` multiplied by $1.4826$, and what IQR fence multipliers $k$ are used for RV/$G_\mathrm{RVS}$ versus `CcfMax`?
7. What is the difference between `rv_outlier_condition` and `outlier_status`, and what does `outlier_status = -1` mean?
8. Why is `rv_amplitude_robust` capped at $700\ \mathrm{km\,s^{-1}}$?

> [!example]- Answers
> 1. IQR alone under-detected faint RV outliers ($G_\mathrm{RVS}^\mathrm{ext} > 12$, scaling as a square root of magnitude instead of linearly). CCF properties (`CcfMax`, `CcfSigFwhm`, `CcfNoise`, `CcfKurtosis`) expose bad transits even when the RV itself is not extreme (p. 12).
> 2. At faint magnitudes ($G_\mathrm{RVS}^\mathrm{ext} \ge 12$-13), internal RV scatter grows faster than `rv_mean_of_errors_robust` and some outliers survive; inverse-variance weighting ($1/\epsilon_j^2$) then drives $\chi^2$ huge and $P$ to the $10^{-16}$ numerical floor (pp. 9-10).
> 3. `external_apparent_grvs <= 10.0`, `rv_median IS NOT NULL`, `rv_chisq_pvalue < 0.0001`, `rv_nb_stat_transits_robust >= 50`, and `rv_amplitude_robust < 2` (returns 3 484 stars, including 4 known giant-planet hosts) (p. 3, p. 14).
> 4. When $> 70\%$ of RV transits are flagged as outliers, when `rv_mean_ccf_max < 0.1`, at $G_\mathrm{RVS}^\mathrm{ext} \ge 13$ with huge amplitudes and $P \simeq 0$, or for M-type stars with multimodal template-mismatch RVs (pp. 13, 15, 22).
> 5. Ellipsoidal binaries show a double-wave $G_\mathrm{RVS}$ light curve at $P_\mathrm{orb}/2$ (two unequal minima per orbit from tidal distortion) synchronized with orbital RV and `vbroad`, whereas radial pulsators (Cepheids, Miras) share the same period $P_\mathrm{puls}$ in RV and $G_\mathrm{RVS}$ (p. 6, p. 15).
> 6. $1.4826 \simeq 1/\Phi^{-1}(3/4)$ makes MAD asymptotically equal to $\sigma$ for a normal distribution. RV and $G_\mathrm{RVS}$ use $k = 3$ (large outliers), while `CcfMax` uses a lower-only fence with $k = 1.1$ (p. 2, pp. 11-12).
> 7. `rv_outlier_condition` $\in [0.70, 1.00]$ (0 = clean) encodes the 15 RV-only Boolean test-case combinations; `outlier_status` (0-15, not a bitmask) encodes outlier membership across all four channels (RV, $G_\mathrm{RVS}$, `vbroad`, `CcfMax`), and `-1` marks an invalid transit (`rv_validity_flag = 'f'`) to ignore (pp. 12-14, p. 23).
> 8. Prop6 flags any transit differing by $> 350\ \mathrm{km\,s^{-1}}$ from the IQR robust median, bounding peak-to-peak robust amplitudes to $\le 700\ \mathrm{km\,s^{-1}}$ (p. 5, p. 23).

## Linked References
- [[05_Spectroscopic_Processing_RVS]]
- [[Gaia DR4 RVS data products, archive tables and validity flags]]
- [[DPACP-240_Epoch_Spectra_and_Radial_Velocities]]
- [[DPACP-241_RVS_Products]]
- [[DPACP-154_Deblending_RVS_Spectra]]
- [[Keplerian radial velocity and Doppler semi-amplitude]]
- [[Gaia_DR4_MOC]]
