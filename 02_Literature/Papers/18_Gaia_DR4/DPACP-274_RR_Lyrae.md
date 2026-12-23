---
layout: "default"
title: "DPACP-274 RR Lyrae"
---
# DPACP-274 RR Lyrae

## Metadata
- Authors: G. Clementini, A. Garofalo, R. Molinaro, V. Ripepi, S. Leccia, L. Monti, et al. (23 authors, last L. Eyer).
- Title as printed: "Gaia Data Release 4: Specific processing and validation of all-sky RR Lyrae and Cepheid stars. The RR Lyrae sample".
- Journal: A&A, Gaia DR4 special issue, manuscript no. output.
- Status as printed: A&A proofs, dated 24 November 2026.
- PDF: DR4-DPACP-274-RRLyrae.pdf
- Companion papers: [[DPACP-275_Cepheids]] (same pipeline, Cepheid branch, full binarity formalism), [[DPACP-277_Pulsating_Stars]] (performance verification, PL/PW relations), [[DPACP-304_MACCHININOS]] (ML validation).
- Documentation chapter: [[10_Variability_Processing]].

> **Source check (2026-12-02, pass 2).** Read: abstract and introduction (p. 1-2), pipeline Sect. 2.1-2.3 including binarity, aRRd, Blazhko, metallicity and consolidation (p. 3-6), input data and validation Sect. 3 (p. 6-11), RVS time series and binaries Sect. 4 (p. 11-16), astrophysical parameters Sect. 5 (p. 16-20), consolidation and cleaning Sect. 6-7 (p. 20-22), completeness and purity Sect. 8 and conclusions (p. 22-24). Appendices A-E (p. 25-33) only through captions and the tables cited in the text. All numbers are from the paper.

## Executive Summary
`vari_rrlyrae` contains 246,380 RR Lyrae stars confirmed by the Specific Object Study (SOS) Cep&RRL pipeline (246,377 after cleaning), from $\langle G\rangle$ = 7.652 to 21.080 mag, over the Milky Way, 99 globular clusters, the Magellanic Clouds and 21 dwarf satellites; 18,092 are new discoveries. DR4 adds: a three-peak period finder, GRVS epoch photometry, light-curve quality and phase-uniformity flags, the rise time `phi_rise`, anomalous double-mode (aRRd) and Blazhko detection, new metallicity relations, RRd masses, and ML validation (MACCHININOS). Over 96.8% of the stars have their intensity-averaged G magnitude consolidated into `gaia_source`. The binarity module exists but was switched off for RR Lyrae in the production run.

### Key numbers (Table 7, p. 22)

| Sample | `vari_rrlyrae` | after cleaning |
|---|---|---|
| Literature-known | 228,288 | 228,287 |
| New discoveries | 18,092 | 18,090 |
| Total | 246,380 | 246,377 |
| LMC / SMC / All-Sky regions | 35,246 / 4,970 / 206,164 | 35,246 / 4,970 / 206,162 |
| RRab | 168,024 | 168,048 (after reclassification) |
| RRc | 69,832 | 69,805 |
| RRd | 7,355 | 7,355 |
| aRR59 / aRR61 / aRR68 | 419 / 0 / 750 | same |
| Blazhko candidates | 36,033 | 36,031 |
| [Fe/H] (RRab, RRc, RRd) | 190,193 | 190,192 (190,165 reliable) |
| A(G) (RRab) | 140,262 | 140,261 |
| RV series with `num_clean_epochs_rv` >= 12 | 7,645 | 7,644 |
| RV series with 0-11 epochs | 419 | 419 |
| `average_rv` from Fourier / simple mean | 4,622 / 3,012 | same |
| GRVS series >= 12 epochs / 0-11 | 63,900 / 37,810 | 63,899 / 37,810 |
| Consolidated G+GBP+GRP / G only / RV | 78,948 / 160,135 / 960 | 78,946 / 160,135 / 959 |

Inside the All-Sky region: 2,068 stars in 99 globular clusters, 1,187 in 5 dwarf spheroidals, 108 in 16 ultra-faint dwarfs (p. 1).

## 1. Introduction
RR Lyrae are ancient (at least 9-10 Gyr), low-mass radial pulsators: RRab with periods of about 0.42-1 d, RRc about 0.2-0.42 d, plus double-mode RRd. They are standard candles for old populations ([[Variable stars as standard candles]]). DR3 published 270,905 RRLs; DR4 extends the baseline to 66 months and adds RV and GRVS time series for bright stars (p. 1-2).

## 2. The SOS Cep&RRL pipeline

### 2.1 Refactoring
Common trunk (period search, Fourier modelling, classification into RRL and Cepheid branches) followed by type-specific branches (p. 3). The Cepheid side is in [[DPACP-275_Cepheids]].

### 2.2 Software developments and new parameters

#### 2.2.1 Three-peak algorithm
The top three Lomb-Scargle frequencies are each fitted with a Fourier model; the one giving the lowest scatter wins. This reduces alias errors (e.g. picking 1 d aliases or half/double periods).

#### 2.2.2 Test of light and RV curve modelling
Models that do not converge, or whose peak-to-peak amplitude exceeds 2.2 mag (light) or 100 km/s (RV), are discarded. Then `peak_to_peak_x` (or `peak_to_peak_rv`) is NULL and `int_average_x` (or `average_rv`) is the simple mean of the observations (p. 3).

#### 2.2.3 Quality flags
- Phase uniformity index of Madore and Freedman (2005): `uniformity_index_g`, `_bp`, `_rp`, `_grvs`, `_rv`. Near 1 means even phase coverage.
- Empirical signal-to-noise:
$$\texttt{lc\_quality\_flag\_x} = \frac{\sigma_\mathrm{data}}{\mathrm{rms}_\mathrm{Fourier\ residuals}}$$
and `rv_quality_flag` for RV. Values above 3 indicate clean curves.

> [!math]- Derivation: what lc_quality_flag measures (my steps)
> If the light curve is a perfect periodic signal of variance $V_s$ plus white noise of variance $\sigma^2$, then $\sigma_\mathrm{data}^2 = V_s + \sigma^2$ and a correct Fourier model leaves residual rms $\sigma$.
> So $\texttt{lc\_quality\_flag} = \sqrt{1 + V_s/\sigma^2}$: it grows with the signal-to-noise of the pulsation.
> Any non-periodic extra variance $V_x$ (amplitude or phase modulation, a second mode, a companion) inflates the residual rms to $\sqrt{\sigma^2 + V_x}$, lowering the flag. That is why a low flag on a bright star is used as a Blazhko indicator (Sect. 2.2.9): bright stars have small $\sigma$, so a low ratio must come from $V_x$.

#### 2.2.4 Rise time `phi_rise`
Phase interval from minimum to maximum light: about 0.1-0.2 for asymmetric RRab, above 0.2 for nearly sinusoidal RRc. Meant to help separate short-period RRab from RRc.

#### 2.2.5 Revised sky subregions
LMC, SMC, M31, M33, plus NGC 6822 (new, for Cepheids) and All-Sky. External systems share one distance, so apparent magnitudes test membership against PL/PW relations; Milky Way stars need parallaxes. LMC box: centre RA = 82.5 deg, Dec = -68.25 deg, RA 67.50-97.50 deg, Dec -75.00 to -62.00 deg. SMC box: centre RA = 16 deg, Dec = -73 deg, RA 0-30 deg, Dec -76 to -70 deg (p. 4).

#### 2.2.6 Amplitude ratios
Amp(G)/Amp(GBP), Amp(G)/Amp(GRP), Amp(GBP)/Amp(GRP), Amp(G)/Amp(GRVS) from the Fourier models. Pulsators change temperature and so have wavelength-dependent amplitudes; contact eclipsing binaries, the main contaminant of RRc, have nearly grey eclipses.

#### 2.2.7 Binarity analysis
For sources with more than 30 RV epochs (p. 4):
1. **Trend analysis**: fit a straight line to RV residuals around the Fourier pulsation model versus time; flag if slope S/N > 3.5 (calibrated on Cepheids).
2. **Simultaneous orbit and pulsation fit** with the linearised formulation of Gallenne et al. (2018), giving $K$, $e$, $\omega$, $P_\mathrm{orb}$.
3. **Validation**: export only if $200 \le P_\mathrm{orb} \le 2000$ d, $0.015 \le e \le 0.85$, $10 \le K \le 20$ km/s, $\mathrm{S/N}_K \ge 3$; bootstrap errors.

> [!math]- Derivation: the combined pulsation plus orbit RV model (my steps, standard form)
> $$v_r(t) = \gamma + \sum_{k=1}^{N} \left[a_k \cos(2\pi k t/P) + b_k \sin(2\pi k t/P)\right] + K\left[\cos(\nu(t) + \omega) + e\cos\omega\right]$$
> The Fourier sum is the pulsation, the last term the Keplerian orbit with true anomaly $\nu(t)$ from Kepler's equation $M = E - e\sin E$, $\tan(\nu/2) = \sqrt{(1+e)/(1-e)}\tan(E/2)$.
> The orbit term is non-linear in $e$, $\omega$, $P_\mathrm{orb}$. Over a time span short compared with $P_\mathrm{orb}$, it is close to linear in time, which is why step 1 can screen for a linear trend in the residuals. Gallenne et al. linearise the Keplerian part to avoid unstable direct fits. See [[DPACP-275_Cepheids]] for the formalism as printed.

#### 2.2.8 Anomalous double-mode RRL stars
Classes and boundaries (Table 1, p. 5):

| Class | Period ratio | Reference period (d) | Physical meaning |
|---|---|---|---|
| RRd | 0.724 < P1O/Pf < 0.752 | 0.30 < Pf < 0.62 | fundamental + first overtone |
| aRR59 | 0.58 < P1O/Pf < 0.60 | 0.35 < Pf < 0.65 | possibly second overtone + longer mode |
| aRR61 | 0.61 < PX/P1O < 0.62 | 0.25 < P1O < 0.35 | first overtone + extra mode |
| aRR68 | 0.66 < P1O/Pf < 0.69 | 0.35 < Pf < 0.65 | first overtone + longer mode (about 0.686) |

For aRR59 the shorter (second-overtone) period is stored in `p1_o` because there is no `p2_o` field for RRLs.

#### 2.2.9 Blazhko effect
Quasi-periodic amplitude and phase modulation, timescales from days (shortest 2.23 d) to thousands of days; incidence 30-60% in the Galactic field, 30-40.3% in the bulge, 20% LMC, 22% SMC, lower limit 11.4 ± 0.4% from LINEAR and ZTF. Training: 462 known bright Blazhko stars plus bulge Blazhko stars. Rule: after removing RRd and aRRd, residual variability with a significant secondary periodicity and `lc_quality_flag_g` < 3.0 gives `blazhko_flag` = true (p. 5).

#### 2.2.10 Metallicity of single-mode RRLs
DR3 used Nemec et al. (2013) $\phi_{31}$ relations transformed from the Kepler system. DR4 uses the Muraveva et al. (2025) ML relations in period, $\phi_{31}$ and $A_2$ from Gaia G light curves, calibrated on spectroscopic metallicities over the full RRL range (Crestani et al. 2021 scale). Errors: Monte Carlo error plus intrinsic rms in quadrature, fixing the overestimated DR3 errors. RMSE on the training sample: 0.28 dex (RRab), 0.21 dex (RRc) (p. 17).

#### 2.2.11 Mass and metallicity of RRd stars
Nemec et al. (2024), Eq. 1:
$$[\mathrm{Fe/H}] = 7.59 - 13.25\sqrt{P_f}$$
valid for $0.7418 \le P_\mathrm{1O}/P_f \le 0.7477$ and $0.45 \le P_f \le 0.59$ d; error 0.17 dex (rms); accepted only within [-3.0, 0.5] dex. Mass from Marconi et al. (2015):
$$\log M = -0.85 - 2.8\log(P_\mathrm{1O}/P_f) - 0.097\left([\mathrm{Fe/H}] + \log Z_\odot\right)$$
with $Z_\odot = 0.0139$, $\sigma_{\log M} = 0.004$ dex, and $\sigma_M = M\ln 10\,\sigma_{\log M}$ (p. 5-6). (The extracted text prints "M =", but the paper says the relation yields the mass on a logarithmic scale; check p. 5.)

> [!math]- Derivation: error propagation for M and the sensitivity to the period ratio (my steps)
> With $y = \log_{10} M$, $M = 10^y$, so $dM/dy = M\ln 10$ and $\sigma_M = M\ln 10\,\sigma_y$. For $M = 0.73\,M_\odot$ and $\sigma_y = 0.004$: $\sigma_M \approx 0.73 \times 2.303 \times 0.004 \approx 0.0067\,M_\odot$.
> Sensitivity: $\partial\log M/\partial\log(P_\mathrm{1O}/P_f) = -2.8$. Across the allowed ratio window 0.7418-0.7477, $\Delta\log(P_\mathrm{1O}/P_f) \approx \log(0.7477/0.7418) \approx 0.0034$, so $\Delta\log M \approx -0.0096$: the ratio alone moves the mass by about 2%.
> Metallicity: $\partial\log M/\partial[\mathrm{Fe/H}] = -0.097$, so 1 dex lower [Fe/H] raises $\log M$ by 0.097 (about 25% in mass). The RRd mass is mostly a metallicity estimate in disguise, and [Fe/H] itself comes from $P_f$.

### 2.3 Source consolidation
New in DR4: the best parameter from any module is promoted to `gaia_source`. For pulsators the intensity-averaged magnitude from the Fourier model (or from the data if the fit fails) estimates the static magnitude better than the arithmetic mean in magnitudes, and the Fourier mean RV is better than the simple RV mean (p. 6). GRVS photometry was not consolidated. See [[DR4 Cepheid and RR Lyrae period-Wesenheit relations and consolidated intensity-averaged photometry]].

> [!math]- Derivation: why intensity averaging (my steps)
> The intensity mean is $\langle m\rangle_I = -2.5\log_{10}\left(\frac{1}{P}\int_0^P 10^{-0.4 m(t)}dt\right)$, while the magnitude mean is $\overline{m} = \frac1P\int m\,dt$.
> Because $10^{-0.4m}$ is convex in $m$, Jensen's inequality gives $\frac1P\int 10^{-0.4m}dt \ge 10^{-0.4\overline m}$, so $\langle m\rangle_I \le \overline m$: the intensity mean is brighter.
> For a sinusoid $m = \overline m + A\sin\phi$, write $10^{-0.4m} = 10^{-0.4\overline m}e^{-kA\sin\phi}$ with $k = 0.4\ln 10 = 0.921$. Averaging over phase, $\langle e^{-kA\sin\phi}\rangle \approx 1 + (kA)^2/4$, so $\overline m - \langle m\rangle_I \approx \frac{2.5}{\ln 10}\frac{(kA)^2}{4} \approx 0.23\,A^2$ mag. For $A = 0.5$ mag (peak-to-peak 1 mag) the gap is about 0.06 mag, growing quadratically for larger RRab amplitudes.

## 3. Application to DR4: input data and selections
- FoV-integrated G, GBP, GRP time series, RV from RVS, and GRVS epoch magnitudes computed from G and GRP with the Sartoretti et al. (2023) transformation. Operators: `MultibandOutlierRemovalOperator` (MORO), `RemoveOutliersFaintAndBrightOperator` (ROFABO), `RvsMadOutlierRemovalToPhotometricOperator` (p. 6).
- About 18.5 million Cepheid and RRL candidates from the supervised classification ([[DPACP-258_Supervised_Classification_of_Variable_Sources]]) entered SOS Cep&RRL; about 7.3 million received `fmembershipscore` = 1 in the RRL branch (p. 7).
- Clean epochs per confirmed RRL: 74 in G on average (median 70), 63 in GBP, 62 in GRP, 19 in GRVS, 31 in RV (p. 8).

### 3.1 Reference sample and validation
- Literature reference set of 188,126 RRLs, 188,042 retrieved; overall 228,288 known RRLs recovered.
- New candidates validated with MACCHININOS: 29,828 confirmed (23,063 known, 6,765 new). MACCHININOS Ultra-light (no Fourier parameters) adds 11,327 new (p. 7). See [[MACCHININOS funnel architecture for rare-class validation in Gaia DR4 RR Lyrae]].
- 364 sources appear both in `vari_rrlyrae` and `vari_cepheid` (Table D.1).

![gdr4 p274 bailey diagram](../../../assets/images/gdr4_p274_bailey_diagram.png)
*Fig. 1 of DPACP-274, p. 7. Period-amplitude (Bailey) diagram (`peak_to_peak_g` vs Period) for the 246,380 confirmed DR4 RR Lyrae stars. The red dashed line marks the empirical boundary separating RRab (right/upper locus) from RRc (left/lower locus).*

### 3.2 DR4 versus DR3
202,415 of the 246,380 were in DR3 `vari_rrlyrae`. About 25% of DR3 RRLs were not recovered, but about 44,000 not in DR3 were added (about 23,000 from the literature, more than 18,000 new). Reasons: full reprocessing, new `source_id` assignments (some DR3 sources split), changed photometry of faint and blended sources. Cross-match DR3 and DR4 by position, not by ID (p. 9).

![gdr4 p274 light rv curves](../../../assets/images/gdr4_p274_light_rv_curves.png)
*Fig. 4 of DPACP-274, p. 9. Unfolded time series (left column per star) and phase-folded DR3 (middle) vs DR4 (right) light and RV curves across G, GBP, GRP, GRVS, and RV for an RRab (left) and RRc (right) star. The DR4 baseline resolves the period alias that blurred the DR3 RRab curves.*

### 3.3 RRd and aRRd stars
8,524 double-mode stars: 7,355 RRd and 1,169 aRRd (750 aRR68, 419 aRR59). No aRR61 because the window 0.61-0.62 is too narrow compared to the full 0.60-0.64 range (p. 10).

For 6,634 RRd stars inside the validity window: [Fe/H] mean -1.78, median -1.69, $\sigma$ = 0.27 dex, secondary broad peak near -2.1; mass mean 0.73 $M_\odot$, median 0.71, $\sigma$ = 0.04, secondary peak near 0.77 $M_\odot$.

![gdr4 p274 rrd feh mass](../../../assets/images/gdr4_p274_rrd_feh_mass.png)
*Fig. 6 of DPACP-274, p. 10. Photometric [Fe/H] (left) and mass (right) of 6,634 RRd stars. Both are bimodal: the main metal-poor halo peak at -1.6 to -1.7 dex goes with the 0.70 $M_\odot$ mass peak, and the broad -2.1 dex bump with the 0.77 $M_\odot$ bump, as the mass relation's [Fe/H] term predicts.*

### 3.4 Candidate Blazhko stars
36,033 flagged; mean G 18.24, median 18.75; a peak at G of about 19.2-19.8 from the Clouds. Control sample: 447 of 462 known Blazhko stars classified RRL, 136 flagged; of these 109 clearly modulated, 23 suspect, 4 not. Of 311 unflagged, 122 obvious and 133 suspected Blazhko, 56 none. So the threshold misses about 50% of true Blazhko stars by design, to keep purity. Bulge test: 2,919 of 3,141 recovered as RRL, 714 flagged. Overall detection 25.3% (850 of 3,366) (p. 10-11).

Incidence (lower limits): 14.6% all-sky, 21% LMC, 20% SMC, 12% Bulge-up, 11% Bulge-down, about 13.5% outside those regions. Blazhko period recovery for the bright sample: 46%, 63.2% for firmly confirmed stars.

![gdr4 p274 blazhko threshold](../../../assets/images/gdr4_p274_blazhko_threshold.png)
*Fig. 10 of DPACP-274, p. 11. Top: `lc_quality_flag_g` for the visually classified control sample (blue clear Blazhko, orange suspect, green none). Bottom: completeness (blue) and purity (green) versus threshold. At the adopted value 3 (red) purity is about 0.8 but completeness under 0.5: a deliberate purity-first choice.*

## 4. RVS radial velocity and GRVS time series
- `gaia_source` has an RV for 16,452 RRLs, but epoch RVs exist only for `external_apparent_grvs` <= 14, about G <= 15 for RRLs (p. 11).
- Text gives 7,263 RRLs with `num_clean_epochs_rv` >= 12, while Table 7 gives 7,645 (check p. 11 and 22).
- New in DR4: epoch RVs for bright RRLs and Cepheids from cross-correlation with synthetic templates whose $T_\mathrm{eff}$, $\log g$, [Fe/H] were chosen for pulsators ([[DPACP-240_Epoch_Spectra_and_Radial_Velocities]]).

### 4.1 Validation and consolidation of RV data
- GRVS: 63,900 processed, 63,369 Fourier-modelled (`lc_quality_flag_grvs` 0.179-18.206, `uniformity_index_grvs` 0.518-0.994), 531 simple intensity means.
- RV: 7,645 processed, 4,622 modelled (`rv_quality_flag` 0.147-86.275, `uniformity_index_rvs` 0.762-0.994), 3,012 simple means.
- Consolidation: thresholds (Table 2) then visual inspection of each RV curve: 960 RRLs with `average_rv` in `gaia_source`.
- Check against `radial_velocity_single` in `all_source_rvs` (`radial_velocity_single_is_valid` = TRUE), 7,278 stars: mean difference 1.74 km/s, median -0.04, standard deviation 67.95 km/s. For 950 consolidated: mean -0.78, median -0.77, standard deviation 5.28 km/s (p. 13).
- Baade-Wesselink comparison for 4 literature stars confirms the RV quality (Fig. A.1).

### 4.2 Candidate binary RR Lyrae
Only TU UMa (Gaia DR4 4022618712476736896, orbit about 23 yr) is a spectroscopically confirmed RRL binary. OGLE-BLG-RRLYR-02792 (0.26 $M_\odot$) turned out a Binary Evolution Pulsator, not a true RRL (p. 14).

- The binarity module was not run in production (no time to validate, export glitch).
- Proof of concept: 82 `vari_rrlyrae` stars are flagged in the NSS tables; 18 lack RV series and 7 have fewer than 12 RVs, leaving 57. Of all tested, only Gaia DR4 2156534144822785792 (S/N = 5.2) passes S/N > 3.5. The Cepheid threshold seems too strict for RRLs.
- Three stars with orbit and pulsation separated (Fig. 16): RY Lep (2966129192287164544), RTS J034338.1-250411 (5082275006547809536, 17 RVs), Gaia DR3 5536810124179315072 (13 RVs). Orbital periods: check p. 15 (not extracted).

![gdr4 p274 orbit pulsation split](../../../assets/images/gdr4_p274_orbit_pulsation_split.png)
*Fig. 16 of DPACP-274, p. 16. Decoupling of pulsation and orbit for three RRLs. Top: RV folded at the pulsation period, smeared by the orbit. Middle: orbital RV folded at $P_\mathrm{orb}$ (note the eccentric shapes). Bottom: clean pulsation curve after removing the orbit. This is the kind of RV signal an exoplanet-style Keplerian fit must separate from pulsation.*

### 4.3 RR Lyr itself
$P_\mathrm{puls}$ = 0.56677 d, Blazhko period 40.8 d decreasing to 38.8 d, with a 3.8-4.8 yr cycle of Blazhko strength. DR4 light curves show no Blazhko modulation (high quality flags), as if Gaia sampled the weak part of the cycle. In 14 of 44 RVS transits (the brightest) two RVs were measured, separated by 9 to 27 km/s and largest at maximum light: RR Lyr got `rv_assumed_sb2` but NSS does not confirm SB2. Use the single-star RVs (TodCorLight) for those transits (p. 16).

## 5. Astrophysical parameters
`StellarParametersDerivation` computes: [Fe/H] for RRab and RRc (Muraveva et al.), [Fe/H] and mass for RRd (Sect. 2.2.11), and A(G) for RRab with a (G - GRP) colour using the DR2/DR3 formulation (p. 16).

### 5.1 Metallicity for RRab and RRc
- 190,193 stars with [Fe/H], 183,559 of them RRab or RRc.
- Against 123 high-resolution (R about 35,000) Crestani et al. stars: tight 1:1 within ±0.5 dex; outliers RW TrA (photometric -3.0 against +0.13, a misclassified subtype), DO Hya and AN Ser (0.6-0.8 dex off) (p. 17-18).

| Region | N with [Fe/H] (DR3 -> DR4) | DR4 mean ± $\sigma$ | DR4 median | DR3 mean |
|---|---|---|---|---|
| Milky Way | 114,653 -> 160,375 | -1.45 ± 0.40 | -1.46 | -1.07 |
| LMC | 16,295 -> 25,697 | -1.63 ± 0.29 | -1.64 | -1.31 |
| SMC | 2,634 -> 4,121 | -1.87 ± 0.29 | -1.87 | -1.66 |

DR3 dispersions were about 0.62-0.66 dex. Within globular clusters and dSphs the internal scatter is 0.11-0.26 dex; $\omega$ Cen shows 0.32 dex (real spread); Sculptor -1.84 ± 0.23 against -1.68 literature; Ursa Major II -2.01 ± 0.22 against -2.47 (3 stars) (p. 19).

![gdr4 p274 bailey feh](../../../assets/images/gdr4_p274_bailey_feh.png)
*Fig. 18 of DPACP-274, p. 17. Bailey diagram of the 190,193 RRLs with [Fe/H], colour-coded by metallicity. At fixed amplitude, metal-rich RRab (orange) sit at shorter periods than metal-poor ones (blue): the Oosterhoff-like period shift that the period-$\phi_{31}$-$A_2$ relations exploit.*

### 5.2 G-band absorption for RRab
140,262 RRab with `g_absorption`. Limits: crowding in globular-cluster cores corrupts GRP and inflates A(G) (M62, M15); low GRP S/N at faint magnitudes. Low-extinction faint systems still give acceptable means (Ursa Minor 0.12 ± 0.13 mag, Ursa Major II 0.22 ± 0.04 mag). Literature $A_V$ converted with $R_G = 2.516 \pm 0.036$. Recommendation: exclude $r < r_h$ in clusters and use individual values for G > 18.5 or high reddening with caution (p. 19-20). See [[Monochromatic extinction A0 versus band extinctions AV and AG in Gaia DR4]].

![gdr4 p274 hrd rrl](../../../assets/images/gdr4_p274_hrd_rrl.png)
*Fig. 22 of DPACP-274, p. 20. DR4 HR diagram of low-extinction sources with $\sigma_\varpi/\varpi < 10\%$, with about 31,000 RRLs within 10 kpc and $(G_\mathrm{BP} - G_\mathrm{RP})_0 < 1$ overlaid in blue. The RRLs sit on the horizontal branch at $M_G \approx 0.5$, a check that A(G) and the parallaxes are consistent.*

## 6. Selection criteria for consolidation
Automated thresholds on errors, amplitudes, `lc_quality_flag`, `uniformity_index` (>= 0.96 in G, >= 0.95 in BP and RP) and Fourier parameters (Table 6, p. 20-21):
- `eligibilityFlagPhotAll`: G, GBP, GRP consolidated, 78,948 stars (about 32.0%; includes 507 with only G photometry; 5 rejected from `gaia_source` on astrometric grounds but still in `vari_rrlyrae`).
- `eligibilityFlagPhot`: G only, 160,135.
- Unconsolidated: 7,297 (about 3.0%).

## 7. Cleaning and final accounting
- **7.1 Short-period RRab misclassified as RRc** (P up to about 0.4 d): listed in Table D.2 with `phi_rise`; their photometric [Fe/H] is invalid. `phi_rise` would have caught only 3 of them, so its limits need retuning for DR5.
- **7.2 Export errors**: null errors for valid values (e.g. `int_average_grvs_error`); `num_harmonic_for_p1_rv`, `num_harmonic_for_p2_rv`, `num_harmonics_for_p1_grvs`, `num_harmonics_for_p2_grvs` null except for the 960 RRLs and 838 Cepheids with consolidated RV; identical `r21_rv` and `r21_grvs` (and their errors); `r21_g` > 1 for 10 sources, e.g. 4113704665237748864 with `r21_g` = 6.78 ± 1907.84 from a period alias (0.9089 d in DR4 against 0.454 d in DR3) (p. 21).
- **7.3 Rejected**: one source (4063441109747065472). The 7,297 unconsolidated faint stars were not inspected, often lack BP/RP and have one-harmonic fits: treat with caution.
- **7.4 Parallax inconsistencies**: 12 stars whose parallax puts them below the horizontal branch; photometric distances from the PW relation put 5 of them back on the HB (Table D.2, p. 22).

## 8. Completeness and purity
Against OGLE-IV with a 1 arcsec match (Table 8, p. 23):

| Region | Completeness | Matched / OGLE |
|---|---|---|
| LMC | 93.46% | 34,393 / 36,800 |
| SMC | 98.19% | 4,728 / 4,815 |
| Bulge-Up | 94.15% | 3,073 / 3,264 |
| Bulge-Down | 93.61% | 3,559 / 3,802 |

All improve on DR3. Subtype purity: RRab above 99.8% everywhere; RRc 95.9-97.6%; RRd 77.1% (LMC), 87.5% (SMC), but 39.3% (Bulge-Up) and 14.3% (Bulge-Down), because crowding raises residuals above the 0.038 mag threshold of the double-mode search, so RRab are called RRd (p. 24).

![gdr4 p274 ogle confusion](../../../assets/images/gdr4_p274_ogle_confusion.png)
*Fig. 23 of DPACP-274, p. 23. Confusion matrices of OGLE-IV class (rows) against Gaia SOS class (columns, percentages are purity) in four regions. Look at the RRd column in the bulge: most Gaia RRd there are OGLE RRab.*

## 9. Conclusions and DR5
DR4 RRLs: more stars, better periods, new parameters, consolidated photometry. DR5 to-dos stated: a `p2_o` field, `phi_rise` retuning, export fixes, binarity module for RRLs.

## Archive columns (new in DR4, selection)

| Column | Meaning |
|---|---|
| `uniformity_index_g/_bp/_rp/_grvs/_rv` | phase coverage uniformity (Madore and Freedman 2005) |
| `lc_quality_flag_x`, `rv_quality_flag` | data std over Fourier residual rms |
| `phi_rise` | rise time, minimum to maximum, in phase |
| `blazhko_flag` | Blazhko candidate |
| `int_average_grvs`, `peak_to_peak_grvs` | GRVS mean and amplitude |
| `average_rv`, `peak_to_peak_rv` | mean RV and amplitude |
| `g_absorption` | A(G) for RRab |
| `p1_o` | first-overtone period (also the P2 of aRR59) |
| `num_clean_epochs_rv`, `num_clean_epochs_grvs` | cleaned epochs |

## Using it
Clean RRab with metallicity and a good fit (untested):
```sql
SELECT source_id, pf, peak_to_peak_g, int_average_g, metallicity, g_absorption,
       lc_quality_flag_g, uniformity_index_g, blazhko_flag
FROM gaiadr4.vari_rrlyrae
WHERE best_classification = 'RRab'      -- check the column name in the datamodel
  AND peak_to_peak_g IS NOT NULL         -- Fourier fit succeeded (p. 3)
  AND lc_quality_flag_g > 3
  AND uniformity_index_g >= 0.96
```
Column names `pf`, `metallicity` and `best_classification` are the DR3 names and are not printed in this paper: check the DR4 datamodel.

RRLs flagged in NSS, for orbit-pulsation work (untested):
```sql
SELECT r.source_id, r.average_rv, r.num_clean_epochs_rv
FROM gaiadr4.vari_rrlyrae AS r
JOIN gaiadr4.nss_two_body_orbit AS n USING (source_id)
WHERE r.num_clean_epochs_rv >= 12
```

Compare SOS and spectroscopic RVs (untested):
```sql
SELECT r.source_id, r.average_rv - s.radial_velocity_single AS drv
FROM gaiadr4.vari_rrlyrae AS r
JOIN gaiadr4.all_source_rvs AS s USING (source_id)
WHERE s.radial_velocity_single_is_valid = 'true'
```

## Comparison with DR3
- 246,380 confirmed (DR3: 270,905); 202,415 common; about 44,000 added; about 25% of DR3 lost (reprocessing, ID changes) (p. 9).
- Metallicities: Muraveva et al. ML relations replace Nemec et al. (2013); means shift lower by 0.2-0.4 dex and dispersions fall from about 0.62-0.66 to 0.29-0.40 dex; errors no longer overestimated.
- New: three-peak period finder, GRVS photometry, quality and uniformity flags, `phi_rise`, aRRd classes, RRd masses, Blazhko flag, NGC 6822 region, consolidation into `gaia_source`, template-based epoch RVs.
- Completeness against OGLE-IV better in all four regions.

## Caveats and Known Limitations
- Export bugs (Sect. 7.2): null errors with valid values, null harmonic counts, duplicated RV/GRVS Fourier ratios, `r21_g` > 1 for 10 sources.
- 7,297 unconsolidated faint RRLs not inspected; risk of eclipsing-binary contamination.
- Short-period RRab misclassified as RRc: [Fe/H] invalid for them (27 known, maybe more).
- RRd purity in the bulge 14-39%.
- No aRR61 detected (window too narrow).
- Blazhko flag misses about half of real Blazhko stars.
- Binarity module not run for RRLs; S/N > 3.5 threshold too strict for RRLs.
- RR Lyr has spurious SB2 transits; use single-star RVs.
- A(G) unreliable in cluster cores, at G > 18.5 and at high reddening.
- 12 stars with parallaxes below the HB.
- 364 sources in both RRL and Cepheid tables.
- RV count inconsistency 7,263 versus 7,645 (check p. 11).

## Thesis angle
- **Pulsation versus Keplerian signals.** Fig. 16 shows exactly the problem of separating a periodic intrinsic signal from an orbit. For an exoplanet thesis using Gaia RVs or epoch astrometry, RRLs are a negative control: any NSS orbit around an RRL must be checked against pulsation and Blazhko periods. The 82 NSS-flagged RRLs are a small, concrete test sample.
- **Distance ladder for astrometry checks.** RRL PW distances test the parallax zero point at faint magnitudes ([[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]]); the 12 parallax outliers show what goes wrong.
- **Selection.** Use `peak_to_peak_g` not null, `lc_quality_flag_g` > 3, `uniformity_index_g` >= 0.96; take consolidated magnitudes from `gaia_source`.
- **Open.** RRL binarity is essentially unexplored; DR4 RV series of 7,645 stars plus NSS flags could yield the first sample, with a lower trend threshold than 3.5.

## Points to remember
- 246,380 RRLs, 18,092 new; 99 globular clusters, Clouds, 21 dwarfs.
- Three-peak period search picks among the top three Lomb-Scargle peaks.
- Failed Fourier fit: `peak_to_peak_x` NULL, mean is the simple mean.
- `lc_quality_flag` = data std over residual rms; above 3 is clean; below 3 with secondary period means Blazhko candidate.
- 36,033 Blazhko candidates, incidence at least 14.6%; threshold keeps purity, loses half.
- RRd [Fe/H] $= 7.59 - 13.25\sqrt{P_f}$; masses mean 0.73 $M_\odot$.
- aRR68 and aRR59 found; aRR61 none.
- [Fe/H] for 190,193 stars, scatter much lower than DR3.
- 960 RRLs with consolidated RV, scatter 5.28 km/s against `radial_velocity_single`.
- Binarity module not run in production; only one star passes S/N > 3.5.
- Completeness against OGLE-IV 93.5-98.2%; RRd purity poor in the bulge.
- 96.8% of RRLs have consolidated G in `gaia_source`.

## Questions to check yourself
1. How does the three-peak algorithm reduce aliasing?
2. How do you tell that a Fourier model failed for a source?
3. What do `uniformity_index_g` and `lc_quality_flag_g` measure, and what thresholds are used?
4. Why is a low `lc_quality_flag_g` a Blazhko indicator, and why does the chosen threshold miss half the Blazhko stars?
5. Write the RRd metallicity and mass relations and their validity window.
6. Why were no aRR61 stars found?
7. Why is the intensity-averaged magnitude preferred over the mean magnitude?
8. What are the three steps of the binarity module, and why was it not applied to RRLs in DR4?
9. Why is RRd purity high in the Clouds and low in the bulge?
10. What is odd about RR Lyr in DR4 RVS data?
11. Which export bugs affect `vari_rrlyrae`?
12. How did the metallicity distributions change from DR3 to DR4?

> [!example]- Answers
> 1. It fits Fourier models at the three highest Lomb-Scargle peaks and keeps the lowest-scatter one (p. 3).
> 2. `peak_to_peak_x` is NULL and `int_average_x` is a simple mean (non-convergence or amplitude > 2.2 mag or 100 km/s) (p. 3).
> 3. Phase coverage evenness and data std over residual rms; flag > 3 clean; uniformity >= 0.96 (G) or 0.95 (BP, RP) for consolidation (p. 3, p. 20).
> 4. Modulation adds non-periodic residual variance. Threshold 3 was chosen for purity; in the control sample it flags 136 of 447, missing about half (p. 10-11).
> 5. $[\mathrm{Fe/H}] = 7.59 - 13.25\sqrt{P_f}$, $0.7418 \le P_\mathrm{1O}/P_f \le 0.7477$, $0.45 \le P_f \le 0.59$ d; $\log M = -0.85 - 2.8\log(P_\mathrm{1O}/P_f) - 0.097([\mathrm{Fe/H}] + \log Z_\odot)$ (p. 5).
> 6. The search window 0.61-0.62 was narrower than the 0.60-0.64 range of the class (p. 10).
> 7. It approximates the static (non-pulsating) magnitude; the magnitude mean is biased faint by an amount growing with amplitude (p. 6).
> 8. Trend S/N in residuals, joint linearised fit, validation limits. Not run: no time to validate and an export glitch (p. 14).
> 9. Crowding raises residuals above the 0.038 mag double-mode threshold, so bulge RRab are called RRd (p. 24).
> 10. 14 bright transits show two RVs (9-27 km/s apart), so `rv_assumed_sb2` is set, but NSS does not confirm SB2; no Blazhko modulation seen (p. 16).
> 11. Null errors, null harmonic counts, identical `r21_rv`/`r21_grvs`, `r21_g` > 1 for 10 sources (p. 21).
> 12. Shifted lower (MW -1.07 to -1.45, LMC -1.31 to -1.63, SMC -1.66 to -1.87) with dispersion down from about 0.65 to 0.29-0.40 dex (p. 19).

## Linked References
- [[Variable stars as standard candles]]
- [[DR4 Cepheid and RR Lyrae period-Wesenheit relations and consolidated intensity-averaged photometry]]
- [[MACCHININOS funnel architecture for rare-class validation in Gaia DR4 RR Lyrae]]
- [[Gaia DR4 variability pipeline, general detection, supervised classification and specific object studies]]
- [[DPACP-275_Cepheids]]
- [[DPACP-277_Pulsating_Stars]]
- [[DPACP-304_MACCHININOS]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
