---
layout: "default"
title: "DPACP-240 Epoch Spectra and Radial Velocities"
---
# DPACP-240 Epoch Spectra and Radial Velocities

## Metadata
- **Authors:** R. Blomme, Y. Frémat, O. Marchal, P. Sartoretti, A. Guerrier, D. Katz, P. Panuzzo, G. M. Seabroke, K. Benson, R. Haigron, A. Lobel, M. Smith, S. Baker, A. Barbier, L. Casamiquela, D. Chosson, M. Cropper, Y. Damerdji, P. Di Matteo, C. Dolding, E. Gosset, C. Hottier, T. Mazeh, F. Royer, O. Snaith, C. Soubiran, O. Vanel, K. Weingrill, D. Bashi, N. Brouillet, E. Caffau, L. Chemin, M. David, S. Faigler, N. Leclerc, F. Thévenin, F. Crifo, H. E. Huckle, G. Jasniewicz, G. Plum, N. Samaras, C. Turon, and Y. Viala
- **Title:** Gaia Data Release 4: Epoch Radial Velocity Spectrometer spectra and radial velocities
- **Journal:** A&A, Gaia DR4 special issue (manuscript no. aa62554-26, dated November 5, 2026)
- **Status:** check, received/accepted dates left blank in this version
- **PDF:** DR4-DPACP-240-epoch_spectra_and_radial_velocities.pdf
- **Reference index:** [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read the entire paper, pp. 1 to 21 of DR4-DPACP-240-epoch_spectra_and_radial_velocities.pdf: abstract and Sect. 1 (pp. 1-2), Sect. 2 data reduction and Table 1 (p. 2), Sect. 3 archive data access (pp. 3-4), Sect. 4 properties of epoch spectra (pp. 4-6), Sect. 5 flagging invalid RV data and Table 2 (pp. 6-9), Sect. 6 large-scale RV properties and validation (pp. 9-11), Sect. 7-8 use cases and conclusions (pp. 11-12), Appendix A epoch spectrum reduction (pp. 14-15), Appendix B epoch RV derivation and SB2s (pp. 15-16), Appendix C-F example spectra, $\pm 450/\pm 930$ km/s line coincidences, faint stacking, and Monte Carlo errors (pp. 17-19), and Appendix G Table G.1 archive columns (pp. 20-21). Thesis remarks and derivation steps marked "(my step)" are my own context.

## Executive Summary
Gaia DR4 is the first full release to publish per-transit (epoch) RVS spectra and epoch radial velocities (RVs) over the 66-month baseline (only 9 614 LPV sources had epoch RVs in the DR3 Focused Product Release) (p. 1). The Single Transit Analysis (STA) pipeline combines up to three 4.4 s CCD spectra per transit into **6 910 785 949 epoch spectra** for **296 037 326 sources** (down to $G_\mathrm{RVS} \approx 16$-18, most with $\mathrm{S/N} < 1$) and derives **1 350 138 497 epoch RVs** for **40 528 415 sources** ($G_\mathrm{RVS} \le 14$: 1 349 351 185 single-lined + 787 312 double-lined). Nearly half of the epoch RVs are flagged invalid (**696 260 959 valid** across 29 956 949 sources), but **both valid and invalid measurements are published** so users can trade purity against completeness.

## 1-2. Pipeline Runs and Data Reduction (STA)
STA runs source by source immediately ahead of Multi-Transit Analysis (MTA) in three operational runs defined by `external_apparent_grvs` (derived from DR3 $G$ and $G_\mathrm{RP}$, or on-board $G_\mathrm{RVS}$ when unavailable) (p. 2, p. 14):

| Dataset / Run | Number of transits | Number of sources | Notes (Table 1, p. 2) |
|---|---|---|---|
| **Bright run** ($G_\mathrm{RVS} \le 14$) | 1 943 626 498 | 39 192 635 | Epoch spectra + epoch RVs + CCFs |
| **NSS run** ($G_\mathrm{RVS} \le 14$) | 78 649 015 | 1 468 031 | Astrometric binary candidates; adds small wavelength correction for primary astrometric offset |
| **Faint run** ($G_\mathrm{RVS} > 14$) | 6 997 778 533 | 271 586 914 | Epoch spectra + epoch CCFs only; **no epoch RVs** |
| **Total input to STA** | 9 020 054 046 | 312 247 580 | All CU6 sources in `all_source_rvs` |
| **Published epoch spectra** | 6 910 785 949 | 296 037 326 | In `rvs_epoch_spectrum` (barycentric, 846-870 nm, $\Delta\lambda = 0.025$ nm) |
| **Single-lined epoch RVs (all / valid)** | 1 349 351 185 / **695 483 605** | 40 490 772 / **29 919 407** | Valid = `rv_invalid_reason = 0` |
| **Double-lined epoch RVs (all / valid)** | 787 312 / **777 354** | 37 643 / **37 542** | Valid = both `rv_validity_flag_primary` and `_secondary` true |

### Epoch spectrum construction (Appendix A, pp. 14-15)
1. **Trim & barycentric shift:** trim RVS filter wings to 846.0-870.5 nm, shift to solar-system barycentric frame, and apply the CTI systematic RV shift (`rv_systematic_corr`) directly to the wavelength grid without resampling fluxes.
2. **CCD exclusion:** drop calibration-faint stars, negative spectra at $G_\mathrm{RVS} \le 12$, spectra with $>300$ masked pixels (cosmic rays, saturation, bad deblending), and non-emission spikes (bit 62 of `ccd_invalid_reason`).
3. **Per-CCD normalisation (Appendix A.3):**
   - Bright FGK ($G_\mathrm{RVS} \le 12$, median flux $> 30$, $3500 < T_\mathrm{eff} < 6500$ K): iterative 2nd-degree polynomial ($3\sigma$ low / $10\sigma$ high Poisson clip; flipped for emission lines).
   - Bright hot ($G_\mathrm{RVS} \le 12$, median $> 30$, $T_\mathrm{eff} \ge 6500$ K): ratio-to-normalised-template 2nd-degree polynomial fit (Santos-Peral et al. 2020) to remove hot-star RV offsets.
   - Bright cool ($T_\mathrm{eff} \le 3500$ K, strong TiO) or low flux (median $\le 30$): **degraded normalisation** (divide by constant median flux, flagged `isDegradedNormalisation` in `ccd_status`).
   - Faint ($G_\mathrm{RVS} > 12$): straylight over-subtraction creates negative fluxes, so a **constant flux offset** (`isfluxOffsetApplied`) brings the median to the flux expected from `external_apparent_grvs`, followed by degraded normalisation.
4. **Epoch combination (Appendix A.4):** resample the up to 3 CCDs onto a uniform **846-870 nm grid ($\Delta\lambda = 0.025$ nm)**, average fluxes, RMS-average errors, and re-normalise by the constant median (skipped for double-lined or negative-median spectra). Resampling degrades spectral resolution by $\sim 4\%$, and faint deblended spectra ($G_\mathrm{RVS} > 14$) get a 3-bin box-car smooth (`isBoxCarDeblended`).

### Epoch RV derivation (Sect. 2.2 & Appendix B, pp. 2, 15-16)
See [[Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude]] and [[Gaia DR4 epoch radial velocities in rvs_epoch_parameters_single and how to use them for binaries and planets]].
- **Template selection (Appendix B.1):** uses CU6 auxiliary atmospheric parameters (`rv_atm_param_star_teff/logg/fe_h`), falling back to 28 restricted templates (bright) or solar parameters ($G_\mathrm{RVS} > 12$), plus `ReDetermineApHotStars` for bright hot stars (`redetermine_ap_hot_stars`). Convolved with CCD/FoV/time LSF and rotational broadening via `GenerateTemplate` (10x oversampled, covering $\pm 1000\ \mathrm{km\,s^{-1}}$). No white-dwarf templates exist.
- **Pass 1 ($G_\mathrm{RVS} \le 12$):** `RvFou` with unbroadened template measures epoch `vbroad`; `TodCor` ($G_\mathrm{RVS} < 11$) tests single vs double-lined templates (28-template grid). Sources with $\ge 10$ double-lined epochs are flagged `rv_assumed_sb2`; double-lined epochs go to `rvs_epoch_parameters_double`, single-lined epochs of the same source go to `rvs_epoch_parameters_single`.
- **Pass 2 ($G_\mathrm{RVS} \le 14$, single-lined):** runs three modules over $[-1000, +1000]\ \mathrm{km\,s^{-1}}$: direct-space CCF (`RvDir`), Fourier CCF (`RvFou`), and $\chi^2$ minimisation (`RvMdM`), taking their **median** (`radial_velocity_status` records which contributed). For $G_\mathrm{RVS} \le 11$, 48% come from `RvDir`, 26% `RvMdM`, 23% `RvFou`, 3% mean of `RvFou`+`RvMdM`. For **$G_\mathrm{RVS} > 11$, only `RvFou` is used** because `RvDir` and `RvMdM` show repeating velocity artefacts at low S/N (footnote 11, p. 16).
- **CTI shift and error inflation (Appendix B.3):** a magnitude-dependent polynomial corrects CTI velocity offsets (recorded in `rv_systematic_corr`). Uncertainties are inflated via z-score calibration (see Derivation below; not applied to `rvs_epoch_parameters_double`). An alternative simulated uncertainty `radial_velocity_mc_error` (Appendix F, p. 19) is interpolated in a 1000-trial MC table using noise-equivalent magnitude; it agrees well with `radial_velocity_error` except it has no constant floor.

> [!math]- Derivation: Uniform-RV Threshold ($577\ \mathrm{km\,s^{-1}}$) and z-Score Error Inflation
> 1. **Excessive standard deviation cutoff (Eq. 1, p. 8):** if pure noise produces epoch RVs uniformly distributed on $[-1000, +1000]\ \mathrm{km\,s^{-1}}$ (width $L = 2000\ \mathrm{km\,s^{-1}}$), the variance of $U(-L/2, L/2)$ is $\mathrm{Var}(V) = \frac{1}{L}\int_{-L/2}^{L/2} v^2\,\mathrm{d}v = L^2/12$ (my step), so:
> $$\sigma = \frac{2000.0}{\sqrt{12}} = 577\ \mathrm{km\,s^{-1}}$$
> Any source with `rv_std_dev >= 577` km s$^{-1}$ carries no significant velocity information and is invalidated (bit 12).
>
> 2. **Epoch RV uncertainty calibration (Appendix B.3, p. 16; cf. [[05_Spectroscopic_Processing_RVS]] Eq. 6.7):**
> $$\mathrm{RV}_{\mathrm{uncert,corr}} = \sqrt{A + B(G_\mathrm{RVS}) \times \mathrm{RV}_\mathrm{uncert}^2}$$
> *(Note: DPACP-240 p. 16 prints $\sqrt{A + B(G_\mathrm{RVS}) \times \mathrm{RV}_\mathrm{uncert}}$ without the square on $\mathrm{RV}_\mathrm{uncert}$, a typographical slip; the documentation Eq. 6.7, p. 513 confirms $\sqrt{A + B\cdot\mathrm{RVError}^2}$ with $A = 0.02$.)* For each source, $z_i = (\mathrm{RV}_i - \mathrm{median}(\mathrm{RV}))/\mathrm{RV}_{\mathrm{uncert}, i}$. Parameters $A$ and polynomial $B(G_\mathrm{RVS})$ are tuned so the median z-score dispersion equals $1.0$ per magnitude bin.

## 3. Archive Tables and Access Strategy
Individual CCD spectra are not released. Pre-select targets via TAP tables before pulling epoch data via **DataLink** (pp. 3-4, Table G.1 pp. 20-21):
- **TAP pre-selection:**
  - `all_source_flags`: `has_epoch_rvs` (`3`: $G_\mathrm{RVS} \le 12$; `2`: $12 < G_\mathrm{RVS} \le 14$; `1`: $G_\mathrm{RVS} > 14$; `0`: none). Warning: `has_epoch_rv` must be paired with `external_apparent_grvs <= 14` (known issue footnote 6, p. 4; see [[DPACP-241_RVS_Products]]).
  - `all_source_rvs`: all 312 247 580 CU6 sources, including **243 419 sources** with epoch RVs (115 621 with $\ge 1$ valid epoch RV) absent from `gaia_source` due to poor astrometry (their astrometry is in `all_source_astrometry`).
  - `gaia_source`: consolidated valid source RVs only (CU4/CU7 may supersede CU6).
  - `rvs_transit_description`: per-CCD `ccd_status` and `ccd_invalid_reason`.
- **DataLink epoch tables (all include `obs_time_rv` = BJD in TCB $- 2\,455\,197.5$):**
  - `rvs_epoch_spectrum`: `flux`, `flux_error`, `combined_ccds`, `deblended_ccds`, compressed missing-CCD arrays (`index`, `combined_ccd_in_index`), `is_contaminated`, `normalisation_method`.
  - `rvs_epoch_parameters_single`: `radial_velocity`, `radial_velocity_error`, `raw_radial_velocity_error`, `radial_velocity_mc_error`, `rv_invalid_reason`, `rv_systematic_corr`, `rv_outlier_probability`, `rv_outlier_condition`, `outlier_status`, `vbroad`, `grvs_mag`, `expected_sig_to_noise`, `els_probability`, `emission_lines`, `rv_assumed_sb2`, `radial_velocity_status`.
  - `rvs_epoch_parameters_double`: `rv_validity_flag_primary`, `rv_validity_flag_secondary`, `rv_systematic_corr`, `expected_sig_to_noise`, `els_probability`, `rv_assumed_sb2` (plus velocities/covariance).

## 4. Properties of Epoch Spectra
- **S/N distribution (Figs. 1-2, p. 4):** peaks at $\mathrm{S/N} \approx 0.15$ (most epoch spectra have $\mathrm{S/N} < 1$); magnitude peaks near $G_\mathrm{RVS} \approx 16$. Wide vertical spread at fixed $G_\mathrm{RVS}$ comes from varying solar straylight. The **jump at $G_\mathrm{RVS} = 12$** occurs because `expected_sig_to_noise` switches from measured median flux ($G_\mathrm{RVS} \le 12$) to flux predicted from `external_apparent_grvs` ($G_\mathrm{RVS} > 12$) to avoid negative S/N.
- **Completeness and epoch counts (Figs. 3-4, p. 5):** near 100% completeness for `has_epoch_rvs = 3` over $G = 5$-12, and near 100% overall up to $G = 16$ (zero beyond $G = 18$; incomplete at $G < 5$). A dip in median epochs around $G_\mathrm{RVS} = 7$-9 marks the 2D-to-1D window switch.
- **NaNs and normalisation (Figs. 5-7, pp. 5-6):** barycentric shifting leaves NaNs mostly at the blue edge (and slightly at the red edge); pixels masked on all 3 CCDs are also NaN. Constant-median normalisation sits visibly below the true continuum for bright stars (Fig. 7).

![gdr4 p240 snr grvs](../../../assets/images/gdr4_p240_snr_grvs.png)
*Fig. 1 of DPACP-240, p. 4. Distributions of epoch `expected_sig_to_noise` (top, peaking at $\sim 0.15$), $G_\mathrm{RVS}$ (middle, peaking near 16), and their 2D correlation (bottom, showing the $G_\mathrm{RVS} = 12$ definition switch and the $G_\mathrm{RVS} = 14$ epoch-RV cutoff).*

## 5. Flagging Invalid Epoch RVs (`rv_invalid_reason`)
Just over half of all epoch RVs are valid (`rv_invalid_reason = 0`). Multiple bits can be set on the same transit (Table 2, p. 9):

| Bit | Name | Fraction (%) | Trigger condition (Sect. 5, pp. 6-9) |
|---|---|---|---|
| **1** | Hot star | 1.665 | $T_\mathrm{eff} > 14\,500$ K at $G_\mathrm{RVS} \le 12$, or $T_\mathrm{eff} > 8500$ K at $G_\mathrm{RVS} > 12$ (Fig. 8) |
| **3** | Emission line | 0.023 | `emission_lines = true` (RVs also **nulled**), `fraction_emission_lines > 0.4`, or $\sim 2700$ post-processing ELS |
| **6** | Large uncertainty | 0.002 | STA uncertainty $\ge 1000\ \mathrm{km\,s^{-1}}$ |
| **8** | Contamination | 0.363 | Non-overlapping bright neighbour adds excess flux above `external_apparent_grvs` |
| **9** | Outlier probability | **43.913** | ML `rv_outlier_probability` ($G_\mathrm{RVS} > 11$, $T_\mathrm{eff} \in [3700, 6500]$ K) above linear cutoff $-0.5\,G_\mathrm{RVS} + 7.0$ (1 at $G_\mathrm{RVS}=12 \to 0$ at $14$), **or** `rv_outlier_condition >= 0.76` |
| **10** | Scan angle signal | 0.011 | Significant sinusoidal RV vs scan-angle fit (`rv_single_method_used = 5`; Fig. 10) |
| **11** | No RV | 6.130 | No module converged (CCF peak at $\pm 1000\ \mathrm{km\,s^{-1}}$ edge, `fraction_emission_lines >= 0.4`, or $G_\mathrm{RVS} > 14$) |
| **12** | Excessive std dev | 0.258 | Source `rv_std_dev >= 577` km s$^{-1}$ (uniform noise floor) |
| **13** | Template mismatch | 1.588 | 2D UMAP spurious-high-RV cluster, or `rv_atm_param_origin = 888` |
| **14** | Method discrepancy | 0.001 | Only 2 of 3 modules returned RVs ($G_\mathrm{RVS} < 11$) differing by $> 200\ \mathrm{km\,s^{-1}}$ |
| **15** | Duplicated transit | 0.016 | Two transits of same source $< 1$ s apart (fainter one flagged) |
| **16** | Only one transit | 0.191 | Only 1 valid epoch RV remains after flagging (high spurious rate) |
| **17** | No atm. params | $2.7 \times 10^{-5}$ | Pipeline bug set $T_\mathrm{eff} = 0.0$ |
| **62** | Other reasons | 0.010 | Transit belongs to `rv_assumed_sb2` source |

**Bit 9 trade-off (Fig. 9, pp. 7-8):** keeps unreliable-RV contamination **$< 1\%$ up to $G_\mathrm{RVS} = 13.2$** (rising to $\sim 7\%$ at $G_\mathrm{RVS} = 14$), at the price of discarding **$\sim 6$ reliable transits per unreliable one** (ratio improves beyond $G_\mathrm{RVS} = 13.2$).

![gdr4 p240 outlier flagging](../../../assets/images/gdr4_p240_outlier_flagging.png)
*Fig. 9 of DPACP-240, p. 7. Bit 9 calibration: (a) RV wings ($\lvert\mathrm{RV}\rvert > 525$ km/s) at $G_\mathrm{RVS} = 13.0$-13.25; (b) linear `rv_outlier_probability` cutoff $-0.5\,G_\mathrm{RVS} + 7.0$; (c) residual contamination ($< 1\%$ to $13.2$, $\sim 7\%$ at $14$); (d) ratio of reliable to unreliable transits discarded ($\sim 6:1$).*

## 6. Large-Scale Epoch RV Properties and Validation
- **Flagging impact (Fig. 11, p. 10):** cleans the massive uniform background of spurious high-RV transits, leaving a few known residual features: a negative-velocity spoke at $G_\mathrm{RVS} \approx 12$-12.5 (Mira-like stars given solar templates), a horizontal stripe at **$+450\ \mathrm{km\,s^{-1}}$** in $G_\mathrm{RVS} = 10$-12 from Ca II triplet line coincidences at $\pm 450$ and $\pm 930\ \mathrm{km\,s^{-1}}$ (Appendix D, Fig. D.1), and a vertical stripe at $G_\mathrm{RVS} = 5.016$ (minimum encodable on-board $G_\mathrm{RVS}$).
- **Epoch counts (Figs. 12-14, p. 10):** up to **209 epochs/source**; all-RV histogram peaks near **34 epochs**, while valid-RV histogram peaks at **2 epochs** because bit 9 removes many faint epochs and bit 16 removes 1-epoch sources.
- **Accuracy & precision vs Soubiran+18 and APOGEE DR17 (Fig. 15, p. 11):** median accuracy is **$< 50\ \mathrm{m\,s^{-1}}$** across most magnitudes. Internal precision (`radial_velocity_error`) is **$< 1\ \mathrm{km\,s^{-1}}$ up to $G_\mathrm{RVS} = 10$**, rising to $\sim 20\ \mathrm{km\,s^{-1}}$ at $G_\mathrm{RVS} = 14$. Deblended transits have **zero accuracy bias** and **20-30% worse precision**.
- **Error calibration (Figs. 16-17, p. 11):** z-score dispersion sits slightly below $1.0$ (close to $1.0$ on top-quality standards), meaning `radial_velocity_error` is mildly conservative; a sharp step at $G_\mathrm{RVS} = 12$ in Fig. 17 comes from the faint-end flux offset removing ultra-low-S/N outliers.

![gdr4 p240 rv vs grvs valid](../../../assets/images/gdr4_p240_rv_vs_grvs_valid.png)
*Fig. 11 of DPACP-240, p. 10. Epoch RV vs $G_\mathrm{RVS}$ for all transits (left) and valid transits (`rv_invalid_reason = 0`, right). Notice the residual $+450$ km/s line-coincidence stripe at $G_\mathrm{RVS} = 10$-12, the Mira spoke at $G_\mathrm{RVS} \approx 12$-12.5, and the $G_\mathrm{RVS} = 5.016$ vertical line.*

![gdr4 p240 rv accuracy precision](../../../assets/images/gdr4_p240_rv_accuracy_precision.png)
*Fig. 15 of DPACP-240, p. 11. Epoch RV accuracy (top, $< 50$ m/s) and internal precision (bottom, $< 1$ km/s to $G_\mathrm{RVS} = 10$) vs $G_\mathrm{RVS}$ for unblended (blue) and deblended (red) transits.*

![gdr4 p240 zscore dispersion](../../../assets/images/gdr4_p240_zscore_dispersion.png)
*Fig. 16 of DPACP-240, p. 11. z-score dispersion test of `radial_velocity_error` vs $G_\mathrm{RVS}$ (red: all standards; blue pluses: highest-quality standards), staying close to 1.0 up to $G_\mathrm{RVS} \approx 13.5$.*

![gdr4 p240 rv error grvs](../../../assets/images/gdr4_p240_rv_error_grvs.png)
*Fig. 17 of DPACP-240, p. 11. Density of valid `radial_velocity_error` vs $G_\mathrm{RVS}$. The step at $G_\mathrm{RVS} = 12$ arises from the faint-star flux offset.*

## 7. Science Use Cases and Using It
Highlighted use cases (Sect. 7 & Appendix E, pp. 11-12, 19): (1) re-combining epoch spectra using CU4 binary orbits or CU7 pulsation curves to sharpen mean spectra; (2) excluding artefact-affected epochs before stacking; (3) co-adding millions of low-S/N faint epoch spectra (e.g. 13.7M spectra of 639k faint stars in Fig. E.1 reveals weak Fe/Ti/Si lines alongside Ca II); (4) recovering good epochs flagged only by conservative bit 9 (`rv_outlier_probability`) or checking hot stars (bit 1) relative to their intrinsic error.

All snippets below are **untested** and use only table/column names printed in DPACP-240 (Table G.1, pp. 20-21).

```sql
-- Untested ADQL: pre-select bright targets with high-quality epoch RVs before DataLink retrieval
SELECT f.source_id, r.external_apparent_grvs, r.rv_invalid_reason,
       r.rv_template_teff, r.fraction_double_lined, r.fraction_emission_lines
FROM gaiadr4.all_source_flags AS f
JOIN gaiadr4.all_source_rvs AS r USING (source_id)
WHERE f.has_epoch_rvs IN (2, 3)            -- 3: GRVS <= 12, 2: 12 < GRVS <= 14
  AND r.external_apparent_grvs <= 12.0
  AND r.rv_invalid_reason = 0
  AND r.fraction_double_lined = 0
```

```python
# Untested Python: filter downloaded DataLink rvs_epoch_parameters_single table
# Always also verify source-level rv_invalid_reason if 0 < fraction_double_lined < 1!
valid = epoch_df[
    (epoch_df['rv_invalid_reason'] == 0)
    & (epoch_df['outlier_status'] == 0)
    & (epoch_df['emission_lines'] == False)
]
# To recover faint epochs dropped only by bit 9 (2**9 = 512) for a specific star:
recoverable = epoch_df[
    (epoch_df['rv_invalid_reason'] == 512)
    & (epoch_df['rv_outlier_probability'] < 0.3)
]
```

## Caveats and Known Limitations
- **Normalisation, NaNs, and missing faint hot-star epochs:** constant-median normalisation sits too low for bright stars; barycentric edges and all-3-CCD masked pixels are NaN; faint hot stars with only 1 epoch have missing epoch spectra (pp. 5-6).
- **Mixed SB1/SB2 flagging bug:** for **36 679 sources** with $0 < \mathrm{fraction\_double\_lined} < 1$, source-level invalidation bits (including bit 1, bit 13, bit 62) were not always propagated to single-lined epochs; always check the source `rv_invalid_reason` too (pp. 6-9).
- **Spurious secondary CCF peaks and cool-star scatter:** Ca II line coincidences at $\pm 450$ and $\pm 930\ \mathrm{km\,s^{-1}}$ produce a $+450\ \mathrm{km\,s^{-1}}$ stripe at $G_\mathrm{RVS} = 10$-12; cool stars with strong TiO bands can show unphysical RV scatter; Miras with solar templates create a negative-RV spoke at $G_\mathrm{RVS} = 12$-12.5 (pp. 9, 11, 18).
- **Strict bit 9 cut:** discards $\sim 6$ reliable transits per unreliable one between $G_\mathrm{RVS} = 12$ and $13.2$; inspect `rv_outlier_probability` directly when studying individual targets (p. 8, p. 12).
- **No white-dwarf templates:** white dwarfs can receive incorrect RVs (p. 15).
- **Double-lined errors not inflated:** z-score uncertainty inflation was not applied to `rvs_epoch_parameters_double` (p. 16).

## Relevance for a thesis
For an exoplanet and astrometry thesis, `rvs_epoch_parameters_single` ($< 1\ \mathrm{km\,s^{-1}}$ per transit at $G_\mathrm{RVS} \le 10$, accuracy $< 50\ \mathrm{m\,s^{-1}}$) is a powerful vetting and joint-fitting dataset:
- **False-positive rejection:** stellar and brown-dwarf companions on short-to-intermediate orbits induce $\mathrm{km\,s^{-1}}$ RV shifts that immediately rule out planetary mass for astrometric candidates.
- **Unresolved-companion & activity checks:** bit 10 flags scan-angle RV signals from partially resolved pairs, and `els_probability` / bit 3 flags chromospheric or disk emission.
- **Joint astrometric + RV orbit fits:** for bright massive companions (brown dwarfs, low-mass stars, or super-Jupiters), combine `obs_time_rv`, `radial_velocity`, and `radial_velocity_error` with DR4 epoch astrometry, checking `deblended_ccds` and bit 9 if you need extra epochs at $G_\mathrm{RVS} = 11$-13.

## Points to remember
- DR4 publishes 6.91 billion epoch spectra (296M sources, mostly $\mathrm{S/N} < 1$) and 1.35 billion epoch RVs (40.5M sources, $G_\mathrm{RVS} \le 14$); 696.3M epoch RVs are valid.
- Both valid and invalid epoch RVs are published in DataLink tables (`rvs_epoch_parameters_single`, `rvs_epoch_parameters_double`); pre-select via `all_source_flags.has_epoch_rvs` (3/2/1/0) and `all_source_rvs`.
- Single-lined epoch RVs are the median of `RvDir`, `RvFou`, and `RvMdM` for $G_\mathrm{RVS} \le 11$, switching to `RvFou` only for $11 < G_\mathrm{RVS} \le 14$.
- CTI offsets are removed by shifting CCD wavelengths (`rv_systematic_corr`); errors are inflated via z-score calibration (mildly conservative, z-score dispersion $\lesssim 1$).
- Bit 9 (`rv_outlier_probability` linear cut from 1 at $G_\mathrm{RVS}=12$ to 0 at 14, or `rv_outlier_condition >= 0.76`) accounts for 43.913% of all transits, keeping contamination $< 1\%$ to $G_\mathrm{RVS}=13.2$ while discarding $\sim 6$ good transits per bad one.
- Median accuracy is $< 50\ \mathrm{m\,s^{-1}}$; internal precision is $< 1\ \mathrm{km\,s^{-1}}$ up to $G_\mathrm{RVS} = 10$, rising to $\sim 20\ \mathrm{km\,s^{-1}}$ at $G_\mathrm{RVS} = 14$.
- Deblended epochs have zero velocity bias and 20-30% worse precision.
- Watch out for the $+450\ \mathrm{km\,s^{-1}}$ Ca II line-coincidence stripe ($G_\mathrm{RVS} = 10$-12), the $G_\mathrm{RVS} = 12$ error step, and the 36 679 mixed SB1/SB2 stars missing source-to-epoch bit propagation.

## Questions to check yourself
1. Down to what $G_\mathrm{RVS}$ limit are epoch RVs computed, and what is stored for fainter stars?
2. Which three methods are combined to form a single-lined epoch RV, and why does this change at $G_\mathrm{RVS} > 11$?
3. What causes the step in `radial_velocity_error` (and `expected_sig_to_noise`) at $G_\mathrm{RVS} = 12$?
4. Why does bit 9 (`outlier_probability`) dominate epoch RV invalidations, and what is the trade-off in contamination vs lost good transits?
5. What causes the spurious horizontal stripe at $+450\ \mathrm{km\,s^{-1}}$ in valid epoch RVs?
6. Where does the `rv_std_dev >= 577` km s$^{-1}$ threshold (bit 12) come from?
7. What is the mixed SB1/SB2 flagging bug affecting 36 679 stars, and how do you guard against it?
8. Why are epoch spectra normalised by a constant median, and what happens to bright stars and faint hot 1-epoch stars?

> [!example]- Answers
> 1. Epoch RVs are computed only for `external_apparent_grvs <= 14`. Fainter stars (`Faint run`) get epoch spectra in `rvs_epoch_spectrum` and internal epoch CCFs (for MTA), but no epoch RVs (p. 2).
> 2. `RvDir` (direct CCF), `RvFou` (Fourier CCF), and `RvMdM` ($\chi^2$ minimisation), combined via their median. Above $G_\mathrm{RVS} = 11$, `RvDir` and `RvMdM` show repeating velocity artefacts at low S/N, so only `RvFou` is used (p. 2, p. 16).
> 3. Above $G_\mathrm{RVS} = 12$, a constant flux offset is added to counter straylight over-subtraction and `expected_sig_to_noise` switches from measured median flux to the flux predicted from `external_apparent_grvs`, eliminating ultra-low-S/N outliers (p. 4, p. 11).
> 4. Faint noise creates uniform random RVs across $\pm 1000\ \mathrm{km\,s^{-1}}$; bit 9 flags 43.913% of transits to keep contamination $< 1\%$ up to $G_\mathrm{RVS} = 13.2$ ($\sim 7\%$ at 14), at the cost of flagging $\sim 6$ reliable transits per unreliable one (pp. 7-9).
> 5. When noise hides the main CCF peak, the red-most Ca II line aligns with another strong line at velocity shifts of $\pm 450$ and $\pm 930\ \mathrm{km\,s^{-1}}$, creating a secondary CCF peak (p. 9, p. 18).
> 6. A uniform random distribution over $[-1000, +1000]\ \mathrm{km\,s^{-1}}$ has standard deviation $2000/\sqrt{12} = 577\ \mathrm{km\,s^{-1}}$ (Eq. 1, p. 8).
> 7. For sources with $0 < \mathrm{fraction\_double\_lined} < 1$, source-level invalidation bits (hot star, template mismatch, SB2) were not always propagated to their single-lined epochs; check the source-level `rv_invalid_reason` in `all_source_rvs` too (p. 6).
> 8. Constant-median normalisation avoids distorting the shape of low-S/N spectra, but sits visibly below the true continuum for bright stars; due to an oversight, faint hot stars with only 1 epoch were not normalised and are missing from `rvs_epoch_spectrum` (p. 6).

## Linked References
- [[05_Spectroscopic_Processing_RVS]]
- [[DPACP-241_RVS_Products]]
- [[DPACP-243_Statistical_Parameters_RV_Vbroad_Grvs]]
- [[DPACP-154_Deblending_RVS_Spectra]]
- [[DPACP-239_Emission-Line_Stars]]
- [[Gaia DR4 RVS data products, archive tables and validity flags]]
- [[Gaia DR4 epoch radial velocities in rvs_epoch_parameters_single and how to use them for binaries and planets]]
- [[Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude]]
- [[Gaia_DR4_MOC]]
