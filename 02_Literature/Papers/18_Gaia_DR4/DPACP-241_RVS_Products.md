---
layout: "default"
title: "DPACP-241 RVS Products"
---
# DPACP-241 RVS Products

## Metadata
- **Authors:** P. Sartoretti, R. Blomme, A. Guerrier, D. Katz, P. Panuzzo, G. M. Seabroke, K. Benson, Y. Frémat, et al.
- **Title:** Gaia Data Release 4: Derivation and publication of the RVS data products
- **Journal:** A&A, Gaia DR4 special issue (manuscript no. aa62452-26, dated November 30, 2026)
- **Status:** Received 6 August 2026 (acceptance date not printed)
- **PDF:** DR4-DPACP-241-RVS_products.pdf

> **Source check (2026-12-02, pass 2).** Read Sects. 1-11 and Appendices A and G in full: abstract, introduction, observations and scope (pp. 1-4), pipeline architecture, calibration and three exclusion levels (pp. 4-7, Table 1-2), `FullExtraction` 17 steps and spectrum S/N (pp. 8-14, Fig. 3), epoch and multi-transit RV derivation, scan-angle model, uncertainty calibration, LIA and invalidation (pp. 15-21, Table 4, Figs. 6-7), self-contained $G_\mathrm{RVS}$ photometry and validation (pp. 21-29, Tables 5-6, Figs. 10-11), `vbroad` invalidation (pp. 29-31, Table 8), archive tables, sample selection and DR5 preview (pp. 31-33, Table 9), and known coding errors (Appendix G, Table G.1, p. 45). The remarks on exoplanet host selection and follow-up are my own context.

## Executive Summary
This paper is the entry-point overview for all Radial Velocity Spectrometer (RVS; 845-872 nm, $R \simeq 11\,500$) products in Gaia DR4, built from 66 months of data (~27 billion CCD spectra across 312 247 580 sources). For the first time, DPAC publishes the complete pipeline output at both epoch and combined source levels, including measurements flagged invalid, under a transparency policy backed by bit-encoded `*_invalid_reason` flags (p. 1). DR4 delivers ~250 million source RVs (84.7 million valid, reaching $G_\mathrm{RVS} \simeq 16$, two magnitudes fainter than DR3), 230 million $G_\mathrm{RVS}$ magnitudes (130 million valid), 7.1 million `vbroad` values (2.6 million valid, $G_\mathrm{RVS} \le 11$), ~250 million combined spectra and ~7 billion epoch spectra. Unlike radial velocities and `vbroad`, which have companion papers, $G_\mathrm{RVS}$ photometry has no separate paper and is documented completely in Sect. 7 here. See [[Gaia DR4 RVS data products, archive tables and validity flags]] and [[05_Spectroscopic_Processing_RVS]] for the full CU6 context.

## 1. Scope, Observations, and Magnitude Regimes
RVS is a slitless, medium-resolution ($R \simeq 11\,500$), near-infrared (845-872 nm) integral-field spectrograph with 12 CCDs arranged in 3 along-scan (AL) strips by 4 across-scan (AC) rows (p. 2). Over the 66-month DR4 baseline (25 July 2014 to 20 January 2020), RVS collected roughly 27 billion CCD spectra. Because the spectrograph is slitless, spectra of nearby stars overlap on the focal plane: roughly 5.7 billion CCD spectra (~21% of all processed spectra, about half of all blended ones) could not be deblended and were discarded before single-transit analysis (p. 2; see [[DPACP-154_Deblending_RVS_Spectra]]).

All pipeline decisions, algorithm switches, production cutoffs and publication validity limits are anchored to the external apparent magnitude `external_apparent_grvs` ($G_\mathrm{RVS}^\mathrm{ext}$), computed from DR4 $G$ and $G_\mathrm{RP}$ photometry so that the magnitude grid is independent of RVS itself (Table 1, p. 6).

| $G_\mathrm{RVS}^\mathrm{ext}$ threshold | Pipeline or publication meaning | Reference |
| --- | --- | --- |
| $\le 11$ | Multi-transit RV uses Method 1 (median of valid epoch RVs); `vbroad` valid limit | Table 1, p. 6; Sect. 6.2.1, p. 17 |
| $> 11$ | Multi-transit RV switches to Method 2 (combined epoch Fourier CCFs); `vbroad` produced up to 12 but invalidated for $11 < G_\mathrm{RVS}^\mathrm{ext} \le 12$ | Table 1, p. 6; Table 8, p. 31 |
| $> 12$ | `vbroad` production limit; valid RV limit for hottest stars ($T_\mathrm{eff} > 8500$ K) | Table 1, p. 6; Fig. 6, p. 18 |
| $> 13$ | Bright-neighbour contamination module no longer applied (only effective up to $G_\mathrm{RVS}^\mathrm{ext} \lesssim 12$-13) | Sect. 5.1, p. 10 |
| $> 14$ | Switch from BRIGHT mode to FAINT mode in `STAMTA`; epoch RVs and epoch $G_\mathrm{RVS}$ not produced; CCD spectra merged before epoch CCF; deblended spectra get $3\times 3$ boxcar smoothing; valid RV limit for cool ($T_\mathrm{eff} \le 3500$ K) and warm ($6500 < T_\mathrm{eff} \le 8500$ K) stars | Table 1, p. 6; Sect. 5.1, p. 9; Fig. 6, p. 18 |
| $> 14.4$ | On-board RVS readout window changes (only brightest faint sources beyond 14.4; check exact window class split on p. 6) | Table 1, p. 6 |
| $> 16$ | Valid multi-transit RV limit for FGK stars ($3500 < T_\mathrm{eff} \le 6500$ K) and valid multi-transit $G_\mathrm{RVS}$ limit | Table 1, p. 6; Sect. 6.2.3, p. 19 |
| $\approx 18$ | Approximate faint limit of sources entering CU6 (`all_source_rvs`, 312 247 580 sources) | Table 1, p. 6; Sect. 9, p. 31 |

## 2. Pipeline Architecture and the Three Exclusion Levels
The RVS data processing runs through six specialised pipelines followed by a post-processing validation stage (Sect. 4, pp. 4-5, Fig. 1):
1. `SourceInit`: selects the 312 247 580 input sources and prepares auxiliary astrometry, photometry and atmospheric parameters.
2. `EpochInit`: gathers raw RVS CCD windows and transit metadata.
3. `Scatter`: models the 2D straylight background across the focal plane as a function of heliotropic spin phase.
4. `Calibration`: calibrates bias, readout noise, CCD gain, bad columns, AL wavelength scale, AC LSF and throughput across 26 trending epochs, setting the global photometric zero point $\mathrm{ZP}_{G_\mathrm{RVS}} = 21.318467$ mag (p. 4).
5. `FullExtraction`: runs 17 sequential reduction steps on every CCD spectrum, including cosmic-ray removal, straylight subtraction, deblending, wavelength and flux calibration, and barycentric correction (pp. 8-11).
6. `STAMTA`: performs Single-Transit Analysis (STA) and Multi-Transit Analysis (MTA) in three distinct operational modes: BRIGHT ($G_\mathrm{RVS}^\mathrm{ext} \le 14$), NSS (~1.5 million astrometric binary candidates fed to LIA and epoch processing), and FAINT ($G_\mathrm{RVS}^\mathrm{ext} > 14$).

![gdr4 p241 pipeline](../../../assets/images/gdr4_p241_pipeline.png)
*Fig. 1 of DPACP-241, p. 5. Architecture of the six RVS pipelines from initialisation and instrument calibration to `FullExtraction`, `STAMTA` and post-processing invalidation.*

A central design choice of Gaia DR4 is separating data quality control into three distinct exclusion levels (Sect. 4.5, pp. 4-5; Table 2, p. 7). Understanding which level removed or flagged a transit is essential when reconstructing why a star has fewer combined transits than expected.

| Exclusion level | Where it happens | Published in archive? | Enters source combination? | Flag / table |
| --- | --- | --- | --- | --- |
| Level 1: Upstream removal | `FullExtraction` (before `STAMTA`) | CCD spectrum discarded; transit disappears only if all 3 CCDs are discarded | No | `ccd_invalid_reason` in `rvs_transit_description` (no `ccd_status` entry) |
| Level 2: Processing invalidation ("P") | Inside `STAMTA` (STA or start of MTA) | Yes, published as invalid epoch | No, excluded from multi-transit combination | `rv_invalid_reason` / `grvs_mag_invalid_reason` / `vbroad_invalid_reason`; `ccd_status` recorded |
| Level 3: Post-processing invalidation ("PP") | After `STAMTA` (quality cuts, ML outlier, mag/Teff cuts) | Yes, published as invalid | Yes, already contributed to multi-transit combination before flagging | Source-level and epoch-level `*_invalid_reason` bitmasks (no `rvs_transit_description` counterpart) |

## 3. `FullExtraction` (17 Steps) and Spectrum S/N
`FullExtraction` transforms raw telemetry into calibrated, barycentre-corrected 1D CCD spectra in 17 steps (Sect. 5.1, pp. 8-11). Key numerical thresholds that directly affect downstream RV and photometry quality include:
- **Saturation:** pixels above 50 000 ADU are flagged saturated. The 16-bit numerical ceiling is 65 535 ADU, well below the physical CCD full-well capacity of ~190 000 e$^-$, so saturation occurs at the ADC limit.
- **Astrometric AL accuracy:** 1 mas along-scan translates to $\approx 146\ \mathrm{m\,s^{-1}}$ in radial velocity. Any transit whose predicted AL coordinate uncertainty exceeds $\sigma_\eta > 200$ mas ($\approx 30\ \mathrm{km\,s^{-1}}$) is excluded.
- **Deblending and boxcar smoothing:** overlapping windows are separated by SVD ([[DPACP-154_Deblending_RVS_Spectra]]). For deblended spectra with $G_\mathrm{RVS}^\mathrm{ext} > 14$, a $3\times 3$ boxcar smoothing filter is applied to suppress deblending noise before extraction.
- **Barycentric correction (step 12):** computed per transit at the exact source coordinates to ~1 $\mathrm{cm\,s^{-1}}$ accuracy, avoiding the ~200 $\mathrm{m\,s^{-1}}$ error that would arise from using the field-of-view centre.
- **Bright-neighbour contamination (step 13):** a cubic polynomial threshold $T(G_\mathrm{RVS}^\mathrm{ext})$ flags transits contaminated by a nearby bright source. For $G_\mathrm{RVS}^\mathrm{ext} \lesssim 12$-13, this catches ~87% of contaminated transits at the cost of excluding ~6 valid transits for every contaminated one (p. 2, p. 10).

The expected single-transit signal-to-noise ratio per spectral sample follows a first-order photon, straylight and readout-noise budget (Eqs. 2-3, p. 11):

$$\mathrm{S/N} = \frac{S_s \sqrt{n_\mathrm{ccd}}}{\sqrt{S_s + S_\mathrm{stray} + \sigma_\mathrm{RON}^2}}, \qquad S_s = 10^{-0.4\left(G_\mathrm{RVS} - \mathrm{ZP}_{G_\mathrm{RVS}}\right)}\frac{t_\mathrm{exp}}{n_\mathrm{samp}}.$$

> [!math]- Derivation of the first-order RVS epoch S/N budget
> **Variables:**
> - $S_s$: source signal in electrons per spectral sample on one CCD.
> - $G_\mathrm{RVS}$: apparent RVS magnitude; $\mathrm{ZP}_{G_\mathrm{RVS}} = 21.318467$ mag is the DR4 global zero point (1 e$^-$ s$^{-1}$ reference).
> - $t_\mathrm{exp} = 4.4$ s: exposure time per RVS CCD transit.
> - $n_\mathrm{samp} = 1000$: approximate number of spectral samples across the 845-872 nm passband.
> - $n_\mathrm{ccd} = 3$: number of AL RVS CCDs crossed in a complete transit.
> - $S_\mathrm{stray} \approx 70\ \mathrm{e^-}$ per sample: typical straylight background per CCD sample.
> - $\sigma_\mathrm{RON}^2 = 9\ (\mathrm{e^-})^2$: readout noise variance per sample ($\sigma_\mathrm{RON} \approx 3\ \mathrm{e^-}$).
>
> **Steps:**
> 1. From the zero-point definition, the total integrated source flux in $\mathrm{e^-\,s^{-1}}$ across the RVS band is $F = 10^{-0.4(G_\mathrm{RVS} - \mathrm{ZP}_{G_\mathrm{RVS}})}$.
> 2. Over one CCD crossing of duration $t_\mathrm{exp}$, the total source counts are $F\,t_\mathrm{exp}$, giving a mean signal per spectral sample of $S_s = F\,t_\mathrm{exp} / n_\mathrm{samp}$ (Eq. 3, p. 11).
> 3. Assuming Poisson noise on the source ($S_s$) and straylight ($S_\mathrm{stray}$) plus Gaussian readout noise ($\sigma_\mathrm{RON}^2$), the variance in one sample on one CCD is $\mathrm{Var}_1 = S_s + S_\mathrm{stray} + \sigma_\mathrm{RON}^2$ (my step).
> 4. Summing $n_\mathrm{ccd}$ independent CCDs multiplies the signal by $n_\mathrm{ccd}$ and the variance by $n_\mathrm{ccd}$, so the transit S/N per sample scales as $n_\mathrm{ccd} S_s / \sqrt{n_\mathrm{ccd}\mathrm{Var}_1} = S_s\sqrt{n_\mathrm{ccd}} / \sqrt{S_s + S_\mathrm{stray} + \sigma_\mathrm{RON}^2}$ (Eq. 2, p. 11).
> 5. In the bright photon-dominated limit ($S_s \gg S_\mathrm{stray} + \sigma_\mathrm{RON}^2$), $\mathrm{S/N} \propto \sqrt{S_s} \propto 10^{-0.2 G_\mathrm{RVS}}$. In the faint background-dominated limit ($S_s \ll 79\ \mathrm{e^-}$, i.e., $G_\mathrm{RVS} \gtrsim 10.6$), $\mathrm{S/N} \propto S_s \propto 10^{-0.4 G_\mathrm{RVS}}$, which is why the faint-end S/N drops steeply with magnitude.

Combining $n$ transits improves the combined spectrum S/N roughly as $\sqrt{n}$, as illustrated across magnitude and transit count in Fig. 3.

![gdr4 p241 combined snr](../../../assets/images/gdr4_p241_combined_snr.png)
*Fig. 3 of DPACP-241, p. 13. Combined RVS spectrum S/N as a function of $G_\mathrm{RVS}^\mathrm{ext}$ binned by the number of combined transits $n$. The steeper slope beyond $G_\mathrm{RVS}^\mathrm{ext} \sim 11$ marks the transition from photon-noise to straylight-dominated noise.*

## 4. Radial Velocities: Single-Star Methods, LIA, Calibration, and Invalidation
Multi-transit radial velocities (`radial_velocity_single` in `all_source_rvs`) require at least two valid transits (`rv_nb_combined_transits >= 2`). Sources flagged as assumed SB2 (`rv_assumed_sb2`) or assumed emission-line stars (`fraction_emission_lines > 0.4`) receive no multi-transit RV. In total, 658 745 sources in BRIGHT and 61 569 224 in FAINT have no multi-transit RV (Sect. 6.2, p. 17).

### 4.1 Single-star derivation methods (`rv_single_method_used`)
Three numerical methods are active in DR4 (values 3 and 4 are unused; Sect. 6.2.1, pp. 17-18):
- **Method 1 ($G_\mathrm{RVS}^\mathrm{ext} \le 11$, `rv_single_method_used = 1`):** $V_R^\mathrm{multi}$ is the median of the valid epoch radial velocities, with raw formal uncertainty given by the asymptotic standard error of the median:
  $$\sigma_{V_R}^\mathrm{raw} = \sqrt{\frac{\pi}{2}}\,\frac{\sigma}{\sqrt{\texttt{rv\_nb\_transits}}},$$
  where $\sigma$ is the standard deviation of the valid epoch RVs (Eq. 5, p. 17). Note that the time-series statistics from [[DPACP-243_Statistical_Parameters_RV_Vbroad_Grvs]] relate directly to $V_R^\mathrm{multi}$ only for Method 1.
- **Method 2 ($G_\mathrm{RVS}^\mathrm{ext} > 11$, `rv_single_method_used = 2`):** $V_R^\mathrm{multi}$ is extracted with `RvFou` from the average of the epoch Fourier CCFs. For $11 < G_\mathrm{RVS}^\mathrm{ext} \le 14$, CCD-level CCFs are combined into an epoch CCF; for $G_\mathrm{RVS}^\mathrm{ext} > 14$ (FAINT mode), the CCD spectra are merged first and one epoch CCF is extracted per transit. The formal uncertainty follows Zucker & Mazeh (1994) (Eq. 6, p. 18):
  $$\sigma_{V_R}^\mathrm{raw} = \sqrt{\frac{C^2 - 1}{M N C'' C}},$$
  where $C$ and $C''$ are the combined CCF value and its second derivative at the peak, $N$ is the number of spectral bins, and $M = \texttt{rv\_nb\_combined\_transits}$. (Since $C'' < 0$ at a maximum and $0 < C < 1$, both numerator and denominator are negative, making the ratio positive.)
- **Method 5 (scan-angle model, ~6 000 sources, `rv_single_method_used = 5`):** For partially resolved binaries or extended sources whose epoch RVs vary sinusoidally with scan position angle $\theta$, the pipeline fits
  $$V(\theta) = V_0 + c\cos\theta + s\sin\theta$$
  (Eq. 7, p. 18), publishing amplitude $\sqrt{c^2+s^2}$ (`scan_angle_signal_amplitude`) and quality metric `scan_angle_signal_significance` for all sources with $G_\mathrm{RVS}^\mathrm{ext} \le 14$. The model overwrites `radial_velocity_single` with $V_0$ (also stored in `radial_velocity_scan_angle`) and invalidates the epoch RVs when $\lvert V_0\rvert < 150\ \mathrm{km\,s^{-1}}$ and either `scan_angle_signal_significance > 25` or (`scan_angle_signal_significance > 15` and `ipd_frac_multi_peak > 50`).

### 4.2 Empirical uncertainty calibration
The raw formal uncertainties `raw_rad_vel_single_error` ($\sigma_{V_R}^\mathrm{raw}$) are underestimated and are calibrated in post-processing against APOGEE DR17 (Eqs. 8-9, p. 18):

$$\sigma_{V_R} = f_\mathrm{scale}\sqrt{\left(\sigma_{V_R}^\mathrm{raw}\right)^2 + 0.112^2}\quad [\mathrm{km\,s^{-1}}],$$

where $0.112\ \mathrm{km\,s^{-1}}$ is the constant calibration floor, and $f_\mathrm{scale}$ depends on $x = G_\mathrm{RVS}^\mathrm{ext}$:
- $f_\mathrm{scale} = 1$ for $x \le 11$,
- $f_\mathrm{scale} = 1.3$ for $11 < x \le 14$ (which also bridges the Method 1 to Method 2 transition at $x = 11$),
- $f_\mathrm{scale} = 3.9478 \times 10^{-3}\,x^3 + 0.14786\,x^2 - 6.5161\,x + 52.7110$ for $x > 14$ (anchored to $1.3$ at $x = 14$).

![gdr4 p241 rv uncertainty](../../../assets/images/gdr4_p241_rv_uncertainty.png)
*Fig. 6 of DPACP-241, p. 18. Valid calibrated multi-transit RV uncertainty `radial_velocity_single_error` vs $G_\mathrm{RVS}^\mathrm{ext}$ in four template $T_\mathrm{eff}$ regimes. Notice the step at $G_\mathrm{RVS}^\mathrm{ext} = 11$ (Method 1 to Method 2), the uptick near $G_\mathrm{RVS}^\mathrm{ext} \simeq 8$ (reduced transit count), and the dashed vertical validity cutoffs at 12 (hot stars), 14 (cool and warm stars) and 16 (FGK stars).*

### 4.3 Line Integral Analysis (LIA) for astrometric binaries
For 638 966 sources preliminarily identified as astrometric binaries (a subset of the ~1.5 million candidates processed in NSS mode), CU6 runs Line Integral Analysis (LIA) to derive the systemic velocity and spectroscopic semi-amplitude directly from the 2D stack of epoch CCFs along the known astrometric orbital phase (Sect. 6.2.2, p. 19; see [[Line Integral Analysis, systemic velocity and semi-amplitude from Gaia RVS CCFs with a known astrometric orbit]]). Results are published in `rvs_two_body_orbit`. However, 51 717 of these targets (8.1%) were not confirmed in the final `nss_two_body_orbit` catalogue.

### 4.4 Multi-transit RV invalidation breakdown
Validation separates BRIGHT ($G_\mathrm{RVS}^\mathrm{ext} \le 14$) and FAINT ($G_\mathrm{RVS}^\mathrm{ext} > 14$) dramatically (Sect. 6.2.3, pp. 19-21, Table 4 and Fig. 7):
- **BRIGHT:** only 5.1% of produced multi-transit RVs are invalid. The top drivers are UMAP template mismatch (bit 20, 57.8% of BRIGHT invalids) and hot-star validity limits (bit 0, 33.2%).
- **FAINT:** 77.8% of produced multi-transit RVs are invalid. The dominant drivers are the machine-learning outlier classifier `rv_single_outlier_probability` (bit 23, 88.9% of FAINT invalids) and the $G_\mathrm{RVS}^\mathrm{ext} > 16$ validity cutoff (bit 5, 50.6%; multiple bits can fire simultaneously).

![gdr4 p241 validation stats](../../../assets/images/gdr4_p241_validation_stats.png)
*Fig. 7 of DPACP-241, p. 21. Valid-to-produced fractions (top left), produced source counts (bottom left) and dominant invalidation reasons (right) as a function of `external_apparent_grvs` for source RV, `vbroad` and `grvs_mag`.*

## 5. Self-Contained $G_\mathrm{RVS}$ Photometry (Sect. 7)
Because $G_\mathrm{RVS}$ has no companion paper, Sect. 7 (pp. 21-29) gives the complete recipe for both epoch (`rvs_epoch_parameters_single`) and multi-transit (`all_source_rvs` / `gaia_source`) RVS magnitudes.

### 5.1 Epoch $G_\mathrm{RVS}$ and flux-error calibration
In STA (BRIGHT mode, $G_\mathrm{RVS}^\mathrm{ext} \le 14$), each valid CCD spectrum is integrated in flux and converted to magnitude using $\mathrm{ZP}_{G_\mathrm{RVS}} = 21.318467$ mag. The formal epoch flux uncertainty is empirically calibrated in post-processing via Eqs. 11-18 (pp. 22-24):
- A minimum uncertainty floor of $\sigma_\mathrm{min} = 0.01$ mag is added in quadrature.
- A fifth-degree polynomial $B(G_\mathrm{RVS}^\mathrm{ext})$ evaluated over $[7, 14]$ scales the epoch flux error to match external dispersion.
- Across all produced epoch $G_\mathrm{RVS}$ measurements, **81.8%** are flagged invalid (Table 5, p. 24), heavily impacted by strict per-transit quality and contamination cuts. Median valid epoch uncertainty runs from ~0.01 mag at the bright end to ~0.3 mag at $G_\mathrm{RVS}^\mathrm{ext} = 14$.

### 5.2 Multi-transit $G_\mathrm{RVS}$, minimum flux floor, and validation
In MTA, multi-transit `grvs_mag` is derived from the mean flux across valid transits, subject to a minimum detectable flux threshold (Eq. 24, p. 25):

$$\mathrm{MinFlux} = \frac{1024}{\sqrt{3 \times \texttt{grvs\_mag\_nb\_transits}}}\quad [\mathrm{e^-\,s^{-1}}].$$

> [!math]- Derivation of the multi-transit `MinFlux` scaling
> **Variables:**
> - $\texttt{grvs\_mag\_nb\_transits}$: number of valid transits combined for `grvs_mag`.
> - Factor $3$: the three AL RVS CCDs per transit, so $3 \times \texttt{grvs\_mag\_nb\_transits}$ is the total number of CCD observations.
> - $1024\ \mathrm{e^-\,s^{-1}}$: single-CCD minimum flux threshold (corresponding to a fixed detection threshold above straylight noise).
>
> **Steps:**
> 1. In the faint background-dominated regime, the noise on the integrated band flux of a single CCD observation is roughly constant, $\sigma_1 \propto \sqrt{n_\mathrm{samp}(S_\mathrm{stray} + \sigma_\mathrm{RON}^2)}$ (my step).
> 2. Averaging $N_\mathrm{ccd} = 3 \times \texttt{grvs\_mag\_nb\_transits}$ independent CCD flux measurements reduces the noise by $1/\sqrt{N_\mathrm{ccd}}$ (my step).
> 3. Imposing a fixed signal-to-noise detection threshold therefore scales the minimum accepted flux as $\mathrm{MinFlux} = 1024 / \sqrt{3 \times \texttt{grvs\_mag\_nb\_transits}}$ (Eq. 24, p. 25).
> 4. Near $G_\mathrm{RVS}^\mathrm{ext} \sim 16$, where true source fluxes approach `MinFlux`, only positive noise fluctuations survive this cut, producing an Eddington-like bright bias in published faint `grvs_mag`.

Of the 230 million produced multi-transit `grvs_mag` values, 130 million are valid (Table 6, p. 25): only **2.5%** are invalid in BRIGHT, rising to **51.3%** in FAINT. Fig. 10 shows the dramatic cleanup achieved by applying the validity flag, and Fig. 11 summarises the uncertainty and inter-release validation:
- Median valid multi-transit uncertainty runs from ~0.004 mag ($G_\mathrm{RVS}^\mathrm{ext} \lesssim 8$) to ~0.3 mag ($G_\mathrm{RVS}^\mathrm{ext} \simeq 16$).
- Split-half tests ($z_\mathrm{split} \approx 0.73$-0.81) show that published multi-transit `grvs_mag_error` values are conservative by ~20% (p. 28, p. 44).
- Comparison against Gaia DR3 shows a mean offset DR4 $-$ DR3 $= +0.001$ mag for $G_\mathrm{RVS}^\mathrm{ext} < 12$, with an inter-release systematic floor $\sigma_\mathrm{sys} \simeq 0.6\,\sigma_\mathrm{DR4}$.

![gdr4 p241 grvs vs ext](../../../assets/images/gdr4_p241_grvs_vs_ext.png)
*Fig. 10 of DPACP-241, p. 26. Multi-transit `grvs_mag` vs `external_apparent_grvs` for all produced sources (left) and valid sources only (right). Notice how the validity cuts remove the severe faint-end scatter and outlier plumes while exposing the residual Eddington-like flattening near $G_\mathrm{RVS}^\mathrm{ext} \sim 16$.*

![gdr4 p241 grvs validation](../../../assets/images/gdr4_p241_grvs_validation.png)
*Fig. 11 of DPACP-241, p. 28. Validation of valid multi-transit `grvs_mag`: published uncertainty `grvs_mag_error` (top), residual DR4 minus `external_apparent_grvs` (middle), and DR4 minus DR3 difference (bottom) vs `external_apparent_grvs`.*

## 6. Line Broadening (`vbroad`) Invalidation
DR4 produces 7 139 909 multi-transit `vbroad` values (for $G_\mathrm{RVS}^\mathrm{ext} \le 12$), of which only 2.6 million (36.3%) are valid and **63.7%** are invalidated (Table 8, p. 31; see [[Gaia DR4 GRVS magnitude and vbroad from RVS spectra]]). Two flags explain almost all invalidations:
- **Bit 1 ($11 < G_\mathrm{RVS}^\mathrm{ext} \le 12$, 92.76% of invalid `vbroad`):** in DR4, `vbroad` in this magnitude bin shows a systematic positive bias of up to ~10 $\mathrm{km\,s^{-1}}$ for cool stars, so the entire bin is invalidated (whereas DR3 published `vbroad` down to $G_\mathrm{RVS} = 12$).
- **Bit 6 ($\le 5$ valid transits, 20.04% of invalid `vbroad`):** insufficient transits for a reliable broadening measurement.

## 7. Archive Tables and Gaia DR3 vs DR4 Comparison
Table 9 (pp. 31-33) maps every RVS product to its archive delivery mechanism:

| Table | Delivery | Contents & scope |
| --- | --- | --- |
| `gaia_source` | TAP | Valid, consolidated RVs (`radial_velocity`), `vbroad`, `grvs_mag`; check `radial_velocity_origin` and `vbroad_origin` (may come from NSS or variability, not CU6) |
| `all_source_rvs` | TAP | All 312 247 580 sources entering CU6 (valid and invalid), bitmasks (`*_invalid_reason`), `rv_single_outlier_probability`, scan-angle fit, ~47 time-series statistics; includes ~16M empty entries whose CCDs were all discarded in `FullExtraction` |
| `all_source_flags` | TAP | Boolean flags (`has_epoch_rvs`, `has_rvs`, etc.) for filtering DataLink products (**avoid `has_epoch_rv`**, see Caveats) |
| `rvs_two_body_orbit` | TAP | 638 966 LIA systemic velocities and semi-amplitudes for preliminary astrometric binaries |
| `rvs_transit_description` | TAP | Per-CCD `ccd_status` and `ccd_invalid_reason` for Level 1 and Level 2 diagnostics |
| `gaia_gap` | TAP | Spacecraft and RVS operational gaps |
| `rvs_epoch_parameters_single` | DataLink | Epoch RVs, epoch `grvs_mag`, epoch `vbroad` ($G_\mathrm{RVS}^\mathrm{ext} \le 14$) |
| `rvs_epoch_parameters_double` | DataLink | Double-lined (SB2) epoch RV pairs |
| `rvs_epoch_spectrum` | DataLink | ~7 billion calibrated epoch spectra in the barycentric frame |
| `rvs_mean_spectrum` | DataLink | ~250 million combined spectra shifted to rest frame (except emission-line stars, kept in barycentric frame) |

### Gaia DR3 vs DR4 (and DR5 preview)
| Feature | Gaia DR3 | Gaia DR4 | Gaia DR5 (Sect. 11, p. 33) |
| --- | --- | --- | --- |
| Time baseline | 34 months | 66 months | 126 months (~10.5 yr) |
| Valid source RVs | 33.8M ($G_\mathrm{RVS} \lesssim 14$) | 84.7M ($G_\mathrm{RVS} \lesssim 16$) | Deeper, longer baseline |
| Invalid outputs published? | No (suppressed) | Yes, in `all_source_rvs` with bitmasks | Yes, plus all raw bias-corrected CCD spectra (~8B currently removed) and calibrations |
| Epoch RVs & epoch spectra | Not published (except small subsets) | ~40.5M sources with epoch RVs; ~7B epoch spectra | Full epoch release |
| Valid `vbroad` limit | $G_\mathrm{RVS} \le 12$ | $G_\mathrm{RVS} \le 11$ (11-12 invalidated) | Improved faint calibration |
| Astrometric-binary LIA RVs | Not available | 638 966 sources (`rvs_two_body_orbit`) | Expanded NSS + RVS |

## 8. Using It (ADQL and Python)
> **Note:** The queries and code below are **untested**; column names are taken from DPACP-241 Table 9 and Sects. 6-9.

```sql
-- Untested ADQL: clean valid RVS sample from gaia_source with origin check
SELECT
    gs.source_id,
    gs.radial_velocity,
    gs.radial_velocity_error,
    gs.radial_velocity_origin,
    gs.grvs_mag,
    gs.grvs_mag_error,
    gs.vbroad,
    gs.vbroad_error,
    gs.vbroad_origin
FROM gaiadr4.gaia_source AS gs
WHERE gs.radial_velocity IS NOT NULL
  AND gs.grvs_mag < 14.0
```

```sql
-- Untested ADQL: diagnose why a target lacks a valid RV in gaia_source
SELECT
    r.source_id,
    r.external_apparent_grvs,
    r.radial_velocity_single,
    r.radial_velocity_single_error,
    r.raw_rad_vel_single_error,
    r.rv_single_method_used,
    r.rv_nb_combined_transits,
    r.rv_invalid_reason,
    r.rv_single_outlier_probability,
    r.rv_assumed_sb2,
    r.scan_angle_signal_amplitude,
    r.scan_angle_signal_significance
FROM gaiadr4.all_source_rvs AS r
WHERE r.source_id IN (1234567890123456789)
```

```python
# Untested Python: compute first-order RVS epoch S/N (Eqs. 2-3, p. 11)
# and calibrated multi-transit RV error (Eqs. 8-9, p. 18)
import numpy as np

def rvs_epoch_snr(grvs, zp=21.318467, t_exp=4.4, n_samp=1000.0,
                  s_stray=70.0, ron_sq=9.0, n_ccd=3.0):
    s_s = 10.0 ** (-0.4 * (grvs - zp)) * (t_exp / n_samp)
    return s_s * np.sqrt(n_ccd) / np.sqrt(s_s + s_stray + ron_sq)

def calibrate_rv_error(raw_err, grvs_ext):
    if grvs_ext <= 11.0:
        f_scale = 1.0
    elif grvs_ext <= 14.0:
        f_scale = 1.3
    else:
        x = grvs_ext
        f_scale = 3.9478e-3 * x**3 + 0.14786 * x**2 - 6.5161 * x + 52.7110
    return f_scale * np.sqrt(raw_err**2 + 0.112**2)
```

## 9. Caveats and Known Limitations
Appendix G (Table G.1, p. 45) explicitly documents three genuine coding errors in DR4 alongside the astrophysical and pipeline caveats:
1. **Coding error 1 (`has_epoch_rv` in `all_source_flags`):** set to `true` for 296 460 293 sources instead of the 40 528 415 sources that actually have epoch RVs (Table 9 footnote, p. 33; Table G.1, p. 45). Use `has_epoch_rvs` or query `all_source_rvs` instead.
2. **Coding error 2 (`grvs_mag_error` for $G_\mathrm{RVS}^\mathrm{ext} > 14$):** the source-level `grvs_mag_error` used the wrong denominator in the faint regime, slightly underestimating uncertainties beyond 14 (Table G.1, p. 45).
3. **Coding error 3 (`grvs_mag_mad`):** `grvs_mag_mad` is meaningless when 0 transits are combined, and unlike `rv_mad` and `vbroad_mad`, it was **not** normalised by the Gaussian factor $1.4826$ (Table G.1, p. 45).
4. **Consolidation in `gaia_source`:** `radial_velocity` and `vbroad` in `gaia_source` can originate from NSS or variability rather than CU6; always inspect `radial_velocity_origin` and `vbroad_origin` (p. 31).
5. **LIA vs final NSS mismatch:** 51 717 (8.1%) of the 638 966 sources in `rvs_two_body_orbit` do not appear in the final `nss_two_body_orbit` table (p. 19).
6. **16 million empty rows in `all_source_rvs`:** sources whose CCD spectra were all discarded in `FullExtraction` still have rows in `all_source_rvs` with null products (p. 31).
7. **Faint-end Eddington-like bias in `grvs_mag`:** near $G_\mathrm{RVS} \sim 16$, `MinFlux` selects upward flux fluctuations (pp. 32-33).
8. **Scan-angle fit fragility:** `scan_angle_signal_amplitude` and `scan_angle_signal_significance` are published for all $G_\mathrm{RVS}^\mathrm{ext} \le 14$ sources, but sparse sampling or a single spurious epoch RV can inflate both; inspect epoch RVs before interpreting them physically (p. 18).

## 10. Relevance for a Thesis (Exoplanets and Astrometry)
For exoplanet host characterisation and Gaia astrometric-orbit follow-up, DPACP-241 is the operational manual for every RVS column:
- **Host-star RV follow-up planning:** use valid `vbroad` ($G_\mathrm{RVS}^\mathrm{ext} \le 11$) to reject rapid rotators before investing high-resolution ground-based spectrograph time, and remember that `vbroad` is intentionally invalidated in $11 < G_\mathrm{RVS}^\mathrm{ext} \le 12$ due to the ~10 $\mathrm{km\,s^{-1}}$ cool-star bias.
- **Recovering dropped planet hosts:** when a known or candidate host has no `radial_velocity` in `gaia_source`, query `all_source_rvs` and decode `rv_invalid_reason` plus `rv_single_outlier_probability`. A source dropped only for the $G_\mathrm{RVS}^\mathrm{ext} > 16$ cut or a marginal ML score is very different from one dropped for `rv_assumed_sb2` or bright-neighbour contamination.
- **Cross-checking astrometric companions:** for astrometric planet or brown-dwarf candidates, check `rvs_two_body_orbit` (LIA semi-amplitude $K$) to rule out stellar-mass binaries, keeping in mind the 8.1% LIA-to-final-NSS mismatch, and check `rv_single_method_used = 5` (scan-angle model) to spot unresolved visual binaries mimicking RV jitter.

## Points to Remember
- DR4 RVS covers 66 months (~27B CCD spectra, 312.2M input sources) and publishes both valid and invalid measurements under a bitmask transparency policy.
- Valid counts: 84.7M source RVs (to $G_\mathrm{RVS} \simeq 16$), 130M `grvs_mag`, 2.6M `vbroad` ($G_\mathrm{RVS} \le 11$), ~250M combined spectra, ~7B epoch spectra.
- Three exclusion levels exist: Level 1 upstream removal (`FullExtraction`, no `ccd_status`), Level 2 `STAMTA` invalidation ("P", excluded from combination), Level 3 post-processing invalidation ("PP", already entered combination).
- Multi-transit RV switches from Method 1 (median of epoch RVs) to Method 2 (combined Fourier CCFs) at $G_\mathrm{RVS}^\mathrm{ext} = 11$, and from BRIGHT to FAINT mode (merged CCDs before epoch CCF, no epoch RVs) at $G_\mathrm{RVS}^\mathrm{ext} = 14$.
- Calibrated RV error uses a $0.112\ \mathrm{km\,s^{-1}}$ floor and $f_\mathrm{scale} = 1$ ($\le 11$), $1.3$ ($11$-$14$), and a cubic polynomial ($>14$).
- Bright-neighbour contamination removes ~87% of contaminated bright transits ($G_\mathrm{RVS}^\mathrm{ext} \lesssim 12$-13) at the cost of ~6 valid transits per contaminated one.
- BRIGHT RV invalidation is 5.1% (UMAP template mismatch + hot stars); FAINT RV invalidation is 77.8% (ML outlier probability + $G_\mathrm{RVS}^\mathrm{ext} > 16$).
- Sect. 7 is the sole paper documentation for `grvs_mag`: 81.8% of epoch values and 51.3% of FAINT multi-transit values are invalid; split-half errors are conservative by ~20%; DR4$-$DR3 is $+0.001$ mag for $G_\mathrm{RVS}^\mathrm{ext} < 12$.
- Three coding bugs are in Table G.1: `has_epoch_rv` (296.5M instead of 40.5M), `grvs_mag_error` wrong denominator for $G_\mathrm{RVS}^\mathrm{ext} > 14$, and unnormalised `grvs_mag_mad` (missing 1.4826).
- Always check `radial_velocity_origin` and `vbroad_origin` in `gaia_source`.

## Questions to Check Yourself
1. Why does Gaia DR4 publish invalid RVS measurements in `all_source_rvs`, and how does `gaia_source` differ?
2. What are the three levels of exclusion in the RVS pipeline, and which level still allows an invalidated transit to contribute to the multi-transit value?
3. Why does the first-order RVS epoch S/N slope steepen sharply around $G_\mathrm{RVS}^\mathrm{ext} \sim 11$?
4. What changes in multi-transit RV derivation at $G_\mathrm{RVS}^\mathrm{ext} = 11$ and at $G_\mathrm{RVS}^\mathrm{ext} = 14$?
5. When is Method 5 (the scan-angle model) adopted, and why is $\lvert V_0\rvert < 150\ \mathrm{km\,s^{-1}}$ enforced?
6. Why are 77.8% of FAINT multi-transit RVs invalidated compared to only 5.1% in BRIGHT?
7. What causes the Eddington-like bright bias in multi-transit `grvs_mag` near $G_\mathrm{RVS} \sim 16$?
8. Why are multi-transit `vbroad` values invalidated for $11 < G_\mathrm{RVS}^\mathrm{ext} \le 12$ in DR4 when they were published in DR3?
9. What are the three coding errors documented in Appendix G (Table G.1)?
10. What should you check before trusting a target's `radial_velocity` in `gaia_source` or its `rvs_two_body_orbit` LIA solution?

> [!example]- Answers
> 1. DR4 adopts a transparency policy so users can recover sources dropped by conservative cuts or diagnose why a target failed, using bit-encoded `*_invalid_reason` flags in `all_source_rvs`. `gaia_source` contains only valid, consolidated values (some originating from NSS or variability rather than CU6).
> 2. Level 1 removes CCD spectra in `FullExtraction` before `STAMTA` (recorded in `rvs_transit_description` `ccd_invalid_reason`, no `ccd_status`). Level 2 ("P") invalidates transits inside `STAMTA` and excludes them from combination. Level 3 ("PP") invalidates in post-processing after the transit has already contributed to the multi-transit combination.
> 3. Around $G_\mathrm{RVS} \approx 10.6$-11, the source signal per sample $S_s$ drops below the background plus readout variance ($S_\mathrm{stray} + \sigma_\mathrm{RON}^2 \approx 79\ \mathrm{e^-}$). The scaling shifts from photon-limited ($\mathrm{S/N} \propto 10^{-0.2 G_\mathrm{RVS}}$) to background-limited ($\mathrm{S/N} \propto 10^{-0.4 G_\mathrm{RVS}}$).
> 4. At $G_\mathrm{RVS}^\mathrm{ext} = 11$, multi-transit RV switches from Method 1 (median of valid epoch RVs, $f_\mathrm{scale}=1$) to Method 2 (averaged epoch Fourier CCFs, $f_\mathrm{scale}=1.3$). At $G_\mathrm{RVS}^\mathrm{ext} = 14$, `STAMTA` switches from BRIGHT to FAINT mode: epoch RVs and epoch `grvs_mag` stop being produced, CCD spectra are merged before computing the epoch CCF, deblended spectra receive $3\times 3$ boxcar smoothing, and $f_\mathrm{scale}$ becomes a cubic polynomial.
> 5. Method 5 is adopted when $\lvert V_0\rvert < 150\ \mathrm{km\,s^{-1}}$ and either `scan_angle_signal_significance > 25` or (`> 15` with `ipd_frac_multi_peak > 50`). The $\lvert V_0\rvert$ cap is a prudential safeguard against spurious high-$\lvert V_R\rvert$ outliers overwriting `radial_velocity_single`.
> 6. In FAINT, low S/N produces many spurious CCF peaks, so the ML classifier `rv_single_outlier_probability` (bit 23, 88.9%) and the $G_\mathrm{RVS}^\mathrm{ext} > 16$ validity cutoff (bit 5, 50.6%) invalidate the majority. In BRIGHT, S/N is high and the main causes are UMAP template mismatch (bit 20, 57.8%) and hot-star limits (bit 0, 33.2%).
> 7. Multi-transit `grvs_mag` enforces $\mathrm{MinFlux} = 1024/\sqrt{3 \times \texttt{grvs\_mag\_nb\_transits}}\ \mathrm{e^-\,s^{-1}}$. Near $G_\mathrm{RVS} \sim 16$, true fluxes lie near this floor, so only upward noise fluctuations pass the cut.
> 8. In DR4 validation, `vbroad` in $11 < G_\mathrm{RVS}^\mathrm{ext} \le 12$ showed a systematic positive bias of up to ~10 $\mathrm{km\,s^{-1}}$ for cool stars, so the bin was invalidated (bit 1, 92.76% of invalid `vbroad`).
> 9. (1) `has_epoch_rv` in `all_source_flags` is true for 296 460 293 sources instead of 40 528 415; (2) source-level `grvs_mag_error` for $G_\mathrm{RVS}^\mathrm{ext} > 14$ used the wrong denominator and is slightly underestimated; (3) `grvs_mag_mad` is meaningless for 0 transits and lacks the $1.4826$ Gaussian normalisation applied to `rv_mad` and `vbroad_mad`.
> 10. In `gaia_source`, check `radial_velocity_origin` to know whether the value came from CU6, NSS or variability. For `rvs_two_body_orbit`, cross-check against `nss_two_body_orbit` because 51 717 (8.1%) of the 638 966 LIA targets were not confirmed in the final NSS catalogue.

## Linked References
- [[05_Spectroscopic_Processing_RVS]]
- [[Gaia DR4 RVS data products, archive tables and validity flags]]
- [[Gaia DR4 RVS radial velocity tables, gaia_source, all_source_rvs and the invalid majority]]
- [[Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude]]
- [[Line Integral Analysis, systemic velocity and semi-amplitude from Gaia RVS CCFs with a known astrometric orbit]]
- [[Gaia DR4 GRVS magnitude and vbroad from RVS spectra]]
- [[DPACP-154_Deblending_RVS_Spectra]]
- [[DPACP-240_Epoch_Spectra_and_Radial_Velocities]]
- [[DPACP-243_Statistical_Parameters_RV_Vbroad_Grvs]]
- [[DPACP-239_Emission-Line_Stars]]
- [[DPACP-265_GSP-Spec]]
- [[Gaia_DR4_MOC]]
