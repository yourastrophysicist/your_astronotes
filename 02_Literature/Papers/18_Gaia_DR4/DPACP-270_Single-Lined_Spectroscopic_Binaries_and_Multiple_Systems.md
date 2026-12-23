---
layout: "default"
title: "DPACP-270_Single-Lined_Spectroscopic_Binaries_and_Multiple_Systems"
---
# DPACP-270 Single-Lined Spectroscopic Binaries and Multiple Systems

## Metadata
- **Authors**: Y. Damerdji, E. Gosset, L. Delchambre, P. Gavras, C. Babusiaux, G. Sadowski, D. Teyssier, F. Arenou, N. Leclerc, P. Panuzzo, W. Roux, L. Mahy, A. Barbier, D. Mohamed, A. Polidoro (15 authors).
- **Title**: Gaia DR4: Single-lined spectroscopic binaries and multiple systems
- **Journal / ID**: Astronomy & Astrophysics, Gaia DR4 special issue, manuscript `DU434SBMULTI` (DPACP-270), dated 24 November 2026.
- **Status**: Proofs / submitted (received/accepted dates left as placeholder on p. 1).
- **PDF**: DR4-DPACP-270-Single-lined-spectroscopic-binaries-and-multiple-systems.pdf

> **Source check (2026-12-02, pass 2).** Read all pages 1-20: abstract, Sect. 1 (Introduction), Sect. 2 (Input data and cleaning), Sect. 3 (Linear algebra, moderate-eccentricity periodogram, empirical FAP, jackknife bootstrap), Sect. 4 (All 12 primary and composite orbital models), Sect. 5 (Workflows, auxiliary columns, covariance rescaling, combination, post-processing filters), Sect. 6 (Quality assessment, internal CU7 and `nss_two_body_orbit` checks, external SBX validation), Sect. 7 (Conclusion), and Appendices A-D (Tables A.1-A.2, B.1-B.2, C.1, Figs. D.1-D.5). All counts, equations, filter definitions, column names, and bit flags come directly from the PDF. Intermediate steps marked "(my step)" in derivations follow standard algebra.

## Executive Summary
DPACP-270 documents the Gaia DR4 Coordination Unit 4 Non-Single-Star single-lined spectroscopic binary (NSS-SB1) pipeline applied to 66 months of Gaia Radial Velocity Spectrometer (RVS; 846-872 nm Ca II triplet) epoch radial velocities for ~40 million bright stars ($G_{\rm RVS} \le 14$ mag, $T_{\rm eff} \le 14\,500$ K, $\ge 12$ valid epoch RVs, with no prior variability selection unlike DR3) (pp. 1-2). Compared to DR3, DR4 introduces a first-harmonic Keplerian periodogram tailored for moderate eccentricities, an empirical incomplete-Beta false-alarm probability (FAP) calibration, jackknife period-stability testing (`bootstrap_probability`), and eight new orbital or composite models (`Pulsation`, `SB1SB1`, `SB1TrendSB1`, `SB1ScanAngleK1,12`, `TrendSB1ScanAngleK1,12`, `PulsationSB1`, `PulsationTrendSB1`, `PulsationScanAngleK1,12`) (pp. 3-7, p. 14). The release doubles uncombined `SB1` solutions to **350 915**, expands `TrendSB1` to **77 586**, increases combined astrometric-spectroscopic solutions (`AstroSpectroSB1`) eightfold from 33 467 to **263 193**, merges **5 749** `SB1` into `EclipsingSpectroSB1`, and produces **1 028** spectroscopic triple systems (`SB1SB1`), **1 260** `SB1TrendSB1`, and **256** pulsating stars in binaries (`PulsationSB1`) (p. 1, p. 16, Tables B.1-B.2).

## 1. Introduction and Pipeline Context
Gaia DR4 covers astrometry, photometry, and spectrophotometry for ~2.8 billion objects (~2 billion consolidated), medium-resolution RVS spectra for >250 million objects, and measured radial velocities for ~40 million stars (p. 1). CU6 computes single-transit RVs via the Single Transit Analysis (STA) module (see [[Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude]]) and passes single-lined time series to the CU4 NSS spectroscopic channel (p. 2). Double-lined spectra are handled in a separate NSS-SB2 channel. Initially, the NSS spectroscopic, astrometric, and photometric channels run independently; afterwards, all NSS-SB1 solutions are passed to the NSS combiner (see [[07_Non-Single_Stars]] and [[Combined astrometric and spectroscopic orbits in Gaia DR4, AstroSpectroSB1 compatibility and acceptance cuts]]) before uncombined solutions undergo post-processing filtering (p. 2, p. 9).

## 2. Input Data and Time-Series Cleaning (Sect. 2)

### 2.1 Data Provenance and Selection (Sect. 2.1)
- **Time baseline**: 25 July 2014 to 20 January 2020 (first 66 months of Gaia operations) (p. 2).
- **No prior variability cut**: Unlike DR3, NSS-SB1 does not pre-select on `rv_chisq_pvalue` or `rv_renormalised_gof`. Every CU6/STA bright single-lined source with $G_{\rm RVS} \le 14$ mag and $T_{\rm eff} \le 14\,500$ K (expanded from 3875-8125 K in DR3) is ingested (~40 million stars). Fainter stars ($G_{\rm RVS} > 14$) only get cross-correlation functions (CCFs) from CU6/STA and are excluded (p. 2).
- **Two CU6 input modes**: Most time series come from CU6 Bright mode. A subset of preliminary astrometric binary candidates was processed in CU6 NSS mode, which shifts spectra to compensate for orbital-motion wavelength offsets; these are flagged by `astrometric_motion_corrected = True` in `all_source_rvs` (p. 2).
- **Tables and columns ingested**:
  - `rvs_epoch_parameters_single`: barycentric observation dates `obs_time_rv` (relative to J2017.5), barycentric `radial_velocity`, `radial_velocity_error`, filtered to `rv_invalid_reason = 0`.
  - `epoch_astrometry`: scan position angle $\psi$ (`scan_pos_angle`) for scan-angle models.
  - Auxiliary CU7 pulsating-star period list: 659 665 sources combining DR3 Cepheids, DR3 RR Lyrae, and FPR Long Period Variables (LPVs) (p. 2, p. 6).
- **Uncertainty inflation**: Epoch RV errors are inflated using the astrometric excess noise to absorb slitless-spectrograph wavelength zero-point jitter (p. 2).
- **Minimum transit count**: Strictly $\ge 12$ valid epoch RVs after cleaning, required to support all DR4 composite models consistently (p. 2).

### 2.2 Pre-Processing Cleaning Rules (Sect. 2.2)
Before any model fitting, the input builder applies seven cleaning steps (pp. 2-3):
1. Drop transits lacking astrometric or photometric data.
2. Require finite date, finite RV in $[-1000, 1000]\,{\rm km\,s}^{-1}$, and $\sigma_{\rm RV} \ge 0.001\,{\rm km\,s}^{-1}$.
3. Drop CU6/STA measurements flagged as outliers in RV, $G_{\rm RVS}$, `vbroad`, or `ccfmax` (the paper notes `ccfmax` filtering proved overly aggressive in several cases).
4. For $G_{\rm RVS} > 12$ mag, drop deblended or reblended transits.
5. **Bimodal gap filter (Miras)**: Bin RVs into 30 uniform-width bins and count consecutive empty bins (`n_sucessive_empty_bins`, note single `c` in archive spelling). If $>20$ consecutive bins are empty, drop the measurements on the less-populated side of the gap and record the dropped count in `n_edge_observations`.
6. **Partially double-lined routing**: Sources with $< 10$ double-lined transits cannot be processed by NSS-SB2; their 2D RVs are replaced by 1D CU6/STA velocities (`radial_velocity_single`, `radial_velocity_single_error` in `rvs_epoch_parameters_double`) and routed to NSS-SB1, flagged by `fraction_double_lined > 0` in `all_source_rvs` and bit flag 26.
7. If $< 12$ measurements remain, return an empty solution and raise Flag 8 (if $< 12$ before cleaning) or Flag 9 (if $< 12$ after cleaning).

## 3. Computational Tools (Sect. 3)

### 3.1 Linear Algebra Tools (Sect. 3.1)
Because of the ~40 million target volume, Bayesian sampling is not used. Instead, five deterministic linear algebra tools are employed (p. 3):
1. Normal equations for $(2 \times 2)$ and $(4 \times 4)$ systems inside the periodogram.
2. Eigenvalue decomposition (Cardano-Ferrari formulas for $\le 4 \times 4$ systems) and Moore-Penrose pseudo-inverse during non-linear model refinement.
3. Separable-variable reduction (projecting out linear parameters $\gamma, A, B$ inside Levenberg-Marquardt).
4. Cholesky decomposition for `TrendSB1` so the normal matrix updates incrementally as polynomial degree increases.
5. Jacobi preconditioning of positive semi-definite matrices before eigenvalue or Cholesky decomposition, eliminating the need to rescale observation dates in high-order trends and stabilising gradient descent at short periods.

### 3.2 Moderate-Eccentricity Periodogram (Sect. 3.2.1-3.2.2)
The DR3 least-squares periodogram fitted a pure sine wave, losing sensitivity to moderate eccentricities where power spreads into harmonics. DR4 introduces a two-step linearised Keplerian periodogram evaluated on a regular frequency grid from $f_{\min} = \frac{1}{1.5\Delta T}$ to $f_{\max} = 4\,{\rm d}^{-1}$ in steps of $\Delta f = \frac{1}{100\Delta T}$, where $\Delta T$ is the time baseline (going below $1/\Delta T$ enables automatic trend detection) (pp. 3-4).

> [!math]- Derivation: First-harmonic Keplerian periodogram (Eqs. 1-12, pp. 3-4)
> **Step 1: Fit fundamental + first harmonic (Eq. 1).**
> At trial frequency $f$, fit:
> $${\rm RV}(t) = a_0 + a_1 \cos(2\pi f t) + b_1 \sin(2\pi f t) + a_2 \cos(4\pi f t) + b_2 \sin(4\pi f t)$$
> Let $C_1 = \cos(2\pi ft)$, $S_1 = \sin(2\pi ft)$, $C_2 = \cos(4\pi ft)$, $S_2 = \sin(4\pi ft)$, and define the weighted covariance $\mathrm{cov}(x,y) = \langle xy \rangle - \langle x \rangle \langle y \rangle$ with inverse-variance weights $w_i = 1/\sigma_i^2$ (my step: eliminating $a_0$ via weighted mean subtraction yields the $4\times 4$ centred normal equations, Eq. 11):
> $$\mathbf{C} \begin{pmatrix} a_1 \\ b_1 \\ a_2 \\ b_2 \end{pmatrix} = \begin{pmatrix} \mathrm{cov}(C_1, {\rm RV}) \\ \mathrm{cov}(S_1, {\rm RV}) \\ \mathrm{cov}(C_2, {\rm RV}) \\ \mathrm{cov}(S_2, {\rm RV}) \end{pmatrix}, \quad C_{jk} = \mathrm{cov}(X_j, X_k)$$
> solved by normal equations (controlling the determinant only), then $a_0 = \langle {\rm RV} \rangle - a_1\langle C_1 \rangle - b_1\langle S_1 \rangle - a_2\langle C_2 \rangle - b_2\langle S_2 \rangle$.
>
> **Step 2: Approximate $(e, T_0)$ from harmonic amplitudes and phases (Eqs. 2-3).**
> For a Keplerian RV curve at small-to-moderate $e$, the first-order harmonic expansion gives amplitude ratio $R_2/R_1 \approx e$ and phase difference $\phi_1 - \phi_2 \approx 2\pi f T_0$ (my step: from Bessel-function expansion of $\cos(v+\omega)$ to $O(e)$):
> $$e \approx \sqrt{\frac{a_2^2 + b_2^2}{a_1^2 + b_1^2}}, \qquad T_0 \approx \frac{\mathrm{atan2}(-b_1, a_1) - \mathrm{atan2}(-b_2, a_2)}{2\pi f}$$
> If $e > 0.95$, set $P(f) = \mathrm{NaN}$ to prevent divergence.
>
> **Step 3: Solve Kepler's equation and fit linearised Keplerian model (Eqs. 4-8, 12).**
> Compute mean anomaly $M(t) = 2\pi f (t - T_0)$, eccentric anomaly $E(t) = M(t) + e\sin E(t)$, and true anomaly $v(t)$ via:
> $$\cos v(t) = \frac{\cos E(t) - e}{1 - e\cos E(t)}, \qquad \sin v(t) = \frac{\sqrt{1-e^2}\sin E(t)}{1 - e\cos E(t)}$$
> To stay fast across 40M stars, $\cos v$ and $\sin v$ are nearest-neighbour interpolated on a precomputed grid of $1000$ eccentricities $\times$ $8192$ phases.
> Expand the Keplerian velocity ${\rm RV}(t) = \gamma + K[\cos(v+\omega) + e\cos\omega]$ using $\cos(v+\omega) = \cos v\cos\omega - \sin v\sin\omega$ (my step):
> $${\rm RV}(t) = \gamma + A[\cos v(t) + e] + B\sin v(t), \quad A = K\cos\omega, \quad B = -K\sin\omega$$
> (Footnote 1 on p. 3 corrects a sign typo in Eq. 10 of Gosset et al. 2025, where the minus sign in $B$ was omitted in print though correct in code.)
> With $C_v = \cos v(t) + e$ and $S_v = \sin v(t)$, solve the $(2\times 2)$ normal equations (Eq. 12):
> $$\begin{pmatrix} \mathrm{cov}(C_v, C_v) & \mathrm{cov}(C_v, S_v) \\ \mathrm{cov}(C_v, S_v) & \mathrm{cov}(S_v, S_v) \end{pmatrix} \begin{pmatrix} A \\ B \end{pmatrix} = \begin{pmatrix} \mathrm{cov}(C_v, {\rm RV}) \\ \mathrm{cov}(S_v, {\rm RV}) \end{pmatrix}$$
> and recover $\gamma = \langle {\rm RV} \rangle - A\langle C_v \rangle - B\langle S_v \rangle$.
>
> **Step 4: Periodogram statistic (Eqs. 9-10).**
> Comparing the constant-RV $\chi_0^2 = \sum_{i=1}^N [({\rm RV}(t_i) - a_0)/\sigma_i]^2$ against the Keplerian $\chi^2 = \sum_{i=1}^N [({\rm RV}(t_i) - a_0 - A(\cos v(t_i)+e) - B\sin v(t_i))/\sigma_i]^2$:
> $$P(f) = \frac{\chi_0^2 - \chi^2}{\chi^2}\frac{N - 5}{4}$$
> which approximately follows an $F(4, N-5)$ distribution under white noise (exact for the 5-parameter Eq. 1 model).

### 3.3 Empirical False-Alarm Probability (Sect. 3.2.3)
Because trial frequencies are correlated by irregular Gaia sampling, no exact analytical distribution exists for $\Theta = \max_f P(f)$ (see [[Periodogram false alarm probability and bootstrap probability for Gaia DR4 spectroscopic binaries]]). DR4 computes thousands of offline empirical cumulative distribution functions (ECDFs) of $\Theta$ for Gaussian white noise sampled at the actual observation epochs of RVS standard stars, and fits each ECDF by Nelder-Mead to the maximum-of-uncorrelated-$F$ functional form (Eq. 13, p. 4):
$$\mathrm{ECDF}(\Theta) = I_x^c\!\left(\frac{a}{2}, \frac{b}{2}\right), \qquad x = \frac{a\Theta}{a\Theta + b}$$
where $I_x$ is the regularised incomplete Beta function. Interpolating $(a, b, c)$ over $(N, \Delta T)$ with $\Delta T$ in days yields (Eq. 14, p. 4):
$$a = 4.2557803840, \qquad b = 1.0221381344\,N - 5.1081082594$$
$$c = \exp\!\left(10.3067558848 - \frac{30.8890662135}{N} + 0.9835185721 \frac{\Delta T}{2000}\right)$$
Compared to DR3's median-ECDF-per-$N$ lookup, this analytical approximation improves probability accuracy in **78%** (78.6% annotated in Fig. 1) of cases (pp. 4-5). Processing uses a **5% FAP threshold** (95% confidence limit): up to 100 peaks exceeding this threshold are retained, storing `conf_spectro_period`, `n_significant_periods`, and `highest_peaks_ratio`. If no peak passes, Flag 10 is set.

![gdr4 p270 ecdf accuracy](../../../assets/images/gdr4_p270_ecdf_accuracy.png)
*Fig. 1 of DPACP-270, p. 5. Maximum error of the DR4 analytical incomplete-Beta CDF approximation (y-axis) vs. the DR3 median-ECDF lookup (x-axis), coloured by number of observations $N$. Below the 1:1 line (78.6% of cases), DR4 is more accurate.*

### 3.4 Jackknife Bootstrap Probability (Sect. 3.2.4)
After the best period is selected, a leave-one-out jackknife omits one RV epoch per iteration ($N$ iterations), refits Eq. (8), and tests whether the peak remains above the 95% confidence level using Eq. (13). The fraction of iterations passing defines `bootstrap_probability` (pp. 4-5). Note that `bootstrap_probability` depends strongly on the 95% threshold choice.

## 4. Underlying Orbital and Composite Models (Sect. 4)
DR3 only included `SB1`, `TrendSB1`, and unpublished `StochasticSB1`. DR4 expands to **five primary models** (three published, two unpublished) and **seven composite models** fitted to residuals (see [[Spectroscopic binary models in Gaia DR4, SB1, SB2, trends and composite solutions]]) (pp. 5-7).

| Model (`solution_type`) | Category | Archive Table | Free Non-Linear Space | Notes |
|---|---|---|---|---|
| `SB1` | Primary (pub.) | `nss_two_body_orbit` | $(f, e, T_0)$ | Single Keplerian; 9 starting points; Lucy-Sweeney circularisation |
| `TrendSB1` | Primary (pub.) | `nss_non_linear_spectro` | Linear (degree $d \le 4$) | Triggered when peak hits $f_{\min} = 1/(1.5\Delta T)$; Hipparcos formalism |
| `Pulsation` | Primary (pub.) | `nss_two_body_orbit` | $(e, T_0)$ ($P$ fixed) | Fixed CU7 period; strictly linear if circularised |
| `StochasticSB1` | Primary (unpub.) | Not published directly | None | Returned if no deterministic fit succeeds; can still merge into `AstroSpectroSB1` |
| `ScanAngleK1,12` | Primary (unpub.) | Not published directly | Linear in $\cos\psi, \sin\psi$ | 1st or 1st+2nd harmonic in `scan_pos_angle` $\psi$; nested F-test at 99.865% |
| `SB1SB1` | Composite | `nss_multiple_orbits` | $(P_1,e_1,T_{01},P_2,e_2,T_{02})$ | Two Keplerians (11 total params); outer $P_2 > P_1$ |
| `SB1TrendSB1` | Composite | `nss_multiple_orbits` | $(P, e, T_0)$ | Keplerian + polynomial trend ($6+d$ params; trend can be 1st or 2nd) |
| `SB1ScanAngleK1,12` | Composite | `nss_two_body_orbit` | $(P, e, T_0)$ | Keplerian + $\psi$ harmonics (Eqs. 23-24) |
| `TrendSB1ScanAngleK1,12` | Composite | `nss_non_linear_spectro` | Strictly linear | Polynomial trend + $\psi$ harmonics (Eqs. 25-26) |
| `PulsationSB1` | Composite | `nss_multiple_orbits` | $(e_1,T_{01},P_2,e_2,T_{02})$ | Fixed CU7 $P_1$ + companion `SB1`; skips $P_2 = P_1/2$ or $P_1/3$ |
| `PulsationTrendSB1` | Composite | `nss_multiple_orbits` | $(e_1, T_{01})$ (linear if $e_1=0$) | Fixed CU7 $P_1$ + polynomial trend |
| `PulsationScanAngleK1,12` | Composite | `nss_two_body_orbit` | $(e_1, T_{01})$ (linear if $e_1=0$) | Fixed CU7 $P_1$ + $\psi$ harmonics |

### 4.1 Model Equations and Fitting Rules (Sect. 4.2-4.11)
- **`SB1` (Sect. 4.2)**: For each significant periodogram frequency (plus the CU7 frequency if classified as an eclipsing binary and significant in RV), Levenberg-Marquardt with separable variables runs from **9 starting points**: 1 from Eqs. (2-3) (new in DR4) plus an $e \in \{0, 0.5\} \times T_0 \in \{0, 0.25, 0.5, 0.75\}/f$ grid. The $(3\times 3)$ steps use Moore-Penrose pseudo-inverse to avoid $e=0$ singularities. Covariance is then computed from Schlesinger (1910) partial derivatives of the non-linear model (Eq. 15, p. 5):
  $${\rm RV}(t) = \gamma + K[\cos(v(t) + \omega) + e\cos\omega]$$
  If ill-conditioned (Flag 13), or if an F-test (Lucy-Sweeney, Flag 14) fails to reject $e=0$, the orbit is forced circular (${\rm RV}(t) = \gamma + K\cos M$, $\omega=0$, Eqs. 16-17).
  - **Flag 28 (photometric period check)**: Phase-fold Gaia $G$-band photometry at the SB1 period and compute Stetson (1996) string length; Flag 28 activates if the photometry is significantly ordered (warns of intrinsic variables, also flags eclipsing/ellipsoidal binaries).
  - **Flag 29 (oscillation candidate)**: Triggered when $K \le 2\,{\rm km\,s}^{-1}$, `rv_template_teff <= 5000 K`, and `rv_template_logg <= 3 dex` (p. 6).
- **`TrendSB1` (Sect. 4.3)**: Triggered automatically when the top periodogram peak lies at $f_{\min}$. Polynomials up to degree $d=4$ are added incrementally via Cholesky + Jacobi preconditioning until an F-test at **99.865%** confidence stops improvement, with at most two local extrema inside $\Delta T$. Published in the Hipparcos formalism (p. 6).
- **`Pulsation` (Sect. 4.4)**: Tested on 659 665 CU7 Cepheids, RR Lyrae, and LPVs; requires 95% confidence at the fixed CU7 period (else Flag 11). Uses the Keplerian form rather than Fourier series because it is better behaved on sparse RVs (p. 6).
- **`ScanAngleK1,12` (Sect. 4.5)**: Fits ${\rm RV}(t) = \gamma + a\cos\psi + b\sin\psi$ (Eq. 18) vs. constant RV (F-test at 99.865%), then compares against adding $a_2\cos(2\psi) + b_2\sin(2\psi)$ (Eq. 19) at 99.865% (p. 6).
- **Residual search and composite models (Sect. 4.6-4.11)**: After subtracting the premier model, if residuals exceed observational uncertainties, a second model (`SB1`, `TrendSB1`, or `ScanAngleK1,12` if not already used) is attempted provided the premier model is not `StochasticSB1`, has no Flag 29, and (if `SB1`) has `significance > 5`. A composite model is rejected back to the premier model if its significance $< 5$ or Eichhorn (1989) `efficiency` $\notin (0, 1]$. Two consecutive trends halt with Flag 23; for `PulsationSB1`, $P_2 = P_1/2$ or $P_1/3$ are skipped. For `SB1SB1` (Eqs. 20-21), the residual periodogram restricts $P_2 > P_1$ and fits all 11 parameters jointly:
  $${\rm RV}(t) = \gamma + K_1[\cos(v_1(t)+\omega_1) + e_1\cos\omega_1] + K_2[\cos(v_2(t)+\omega_2) + e_2\cos\omega_2]$$

## 5. Processing Workflow, Auxiliary Columns, Combination, and Filtering (Sect. 5 & Appendices A, C)

### 5.1 Three-Stage Workflow (Sect. 5.1)
The pipeline runs in three stages: (i) premier model fitting, (ii) secondary model fitting on residuals, and (iii) joint composite-model optimisation, followed by combination (for basic models) and post-processing filtering (pp. 7-8).

![gdr4 p270 flowchart](../../../assets/images/gdr4_p270_flowchart.png)
*Fig. 2 of DPACP-270, p. 8. Simplified NSS-SB1 pipeline flowchart from input cleaning through premier model, residual search, composite fitting, combination, and final filtering into the archive tables.*

### 5.2 Auxiliary Quantities and Covariance Rescaling (Sect. 5.2-5.3)
Beyond standard orbital elements and `goodness_of_fit`, `significance`, and `efficiency`, NSS-SB1 outputs:
- `n_sucessive_empty_bins`, `n_edge_observations`: bimodal Mira gap filter counts.
- `conf_spectro_period`, `n_significant_periods`, `highest_peaks_ratio`, `bootstrap_probability`: periodogram diagnostics (2-element arrays for `SB1SB1` and `SB1TrendSB1`).
- `largest_gap_in_phase`: maximum phase gap relative to $P$ (or $\Delta T$ for `TrendSB1`; first period for composites).
- `f_statistics`: F-test confidence against a constant-RV null hypothesis.
- `mass_function`: companion lower mass limit (for `TrendSB1`, assumes $e=0$ and $P = \Delta T$; 2-element array for `SB1SB1` and `SB1TrendSB1`).

**Covariance rescaling (Sect. 5.3)**: Every covariance matrix is rescaled to $\mathrm{goodness\_of\_fit} = 0$ (Halbwachs et al. 2023, Eq. 2). When the initial GoF is negative, this shrinks uncertainties and **artificially inflates `significance`**. Users can recover the unrescaled significance from `goodness_of_fit`, `rv_n_good_obs_primary`, and the number of model parameters. For `SB1SB1` and `PulsationSB1`, `significance` refers specifically to the **secondary** orbit (p. 9).

### 5.3 Combination and Post-Processing Filters (Sect. 5.4-5.5, Appendix A)
All basic solutions are sent to the NSS combiner (p. 9). Successful merges disappear from the pure spectroscopic tables and enter `AstroSpectroSB1` or `EclipsingSpectroSB1` (even `StochasticSB1` and `StochasticSB1ScanAngleK1,12` can combine with astrometric orbits!). Uncombined solutions then pass through up to 25 post-processing filters (Table A.1, p. 15):

| Filter | Definition (Table A.1, p. 15) | Applies To (Table A.2) |
|---|---|---|
| 1 | Non-singular covariance matrix | All solutions |
| 2 | `efficiency` $\in [0.1, 1]$ | All solutions |
| 3 | `significance` $\ge 3 + 3/P + \max(G_{\rm RVS} - 9 - \lfloor N/50 \rfloor, 0)$ | `SB1*`, `Pulsation*`, `SB1TrendSB1`, `SB1SB1`, `PulsationSB1` |
| 4 | $K_2/\sigma_{K_2} \ge 3 + 3/P_2 + \max(G_{\rm RVS} - 9 - \lfloor N/50 \rfloor, 0)$ | `SB1SB1`, `PulsationSB1` |
| 5 / 6 | `goodness_of_fit` $\le 10$ (Filter 5) or $\le 20$ (Filter 6) | Filter 5: `SB1*`, `TrendSB1*`, `SB1TrendSB1`, `SB1SB1`; Filter 6: `Pulsation*`, `PulsationTrendSB1`, `PulsationSB1` |
| 7 | `largest_gap_in_phase` $\le 0.4$ | `SB1*`, `Pulsation*`, `SB1TrendSB1`, `SB1SB1`, `PulsationSB1` |
| 8 / 9 | `bootstrap_probability[0] >= 0.5` (8); `[1] >= 0.5` (9) | 8: `SB1*`, `SB1TrendSB1`, `SB1SB1`; 9: `SB1SB1`, `PulsationSB1` |
| 10 | $N \ge 35$ if $G_{\rm RVS} = \mathrm{NaN}$, else $N \ge 50$? (check p. 15 exact phrasing: `rv_n_good_obs_primary >= 35, 50 for grvs_mag = NaN, >= 50 respectively`, likely a typo in Table A.1 for the $G_{\rm RVS}$ magnitude threshold) | All solutions |
| 11 | `goodness_of_fit` $\ge -0.2 \times N$ | `SB1*`, `TrendSB1*`, `SB1TrendSB1`, `SB1SB1` |
| 12 | $\gamma \in (-600, 600)\,{\rm km\,s}^{-1}$ | All solutions |
| 13 / 14 | $K < 350\,{\rm km\,s}^{-1}$ (13); $K_2 < 350\,{\rm km\,s}^{-1}$ (14) | 13: all with primary $K$; 14: `SB1SB1`, `PulsationSB1` |
| 15-20 | $\sigma_\omega < 2\pi$ (15/16), $\sigma_{T_0} < P$ (17/18), $\sigma_P < P/2$ (19/20) | Primary (15,17,19) and secondary (16,18,20) orbits |
| 21 / 22 | $P_2 > 2 P_1$ (21) and $P_2 > 10\,{\rm d}$ (22) | `SB1SB1` (both); `PulsationSB1` (22 only) |
| 23 / 24 | $(K > 5\,{\rm km\,s}^{-1}) \mid (T_{\rm eff} > 5000\,{\rm K}) \mid (\log g > 3)$ (23: primary, 24: secondary) | Removes cool-giant oscillations from `SB1*`, `SB1TrendSB1`, `SB1SB1`, `PulsationSB1` |
| 25 | Not in CU6 exclusion list ($\ge 12$ valid RVs in final CU6 dataset) | All solutions |

### 5.4 Quality Bit Flags (Appendix C, Table C.1, p. 17)

| Bit | Label | Meaning |
|---|---|---|
| 8 / 9 | `BAD UNCHECKED / CHECKED NUMBER OF TRANSITS` | $< 12$ transits before (8) or after (9) cleaning |
| 10 / 11 | `NO SIGNIFICANT PERIODS / PULSATION PERIOD` | Periodogram peak below 95% confidence |
| 12 / 13 | `REFINED SOLUTION DOES NOT CONVERGE / NOT DEF. POS. COV.` | Elliptical fit failed (>1000 iter) or singular covariance |
| 14 | `LUCY TEST APPLIED` | Lucy-Sweeney circularisation test applied |
| 15 / 16 | `CIRCULAR SOLUTION DOES NOT CONVERGE / NOT DEF. POS. COV.` | Circular fit diverged or singular covariance |
| 17 | `TREND SOLUTION NOT DEF. POS. COV.` | Singular trend covariance |
| 18-21 | `REFINED / CIRCULAR PULSATION ...` | Convergence or covariance failures for `Pulsation` |
| 22 | `SOLUTION OUTSIDE E LOGP ENVELOP` | Solution outside the $e$-$\log P$ envelope |
| 23 | `MODEL AND ITS RESIDUAL ARE BOTH TRENDS` | Halted composite search |
| 24 / 25 | `COMPOSITE SOLUTION DOES NOT CONVERGE / NOT DEF. POS. COV.` | Composite fit failure |
| 26 | `SOME TRANSITS ARE DOUBLE LINED` | Routed from `rvs_epoch_parameters_double` ($< 10$ SB2 transits) |
| 27 | `SCAN ANGLE SOLUTION NOT DEF. POS. COV.` | Singular scan-angle covariance |
| 28 | `PERIOD SIGNIFICANT IN PHOTOMETRY ALSO` | $G$-band string-length test confirms RV period |
| 29 | `CANDIDATE STELLAR OSCILLATIONS` | $K \le 2\,{\rm km\,s}^{-1}$, $T_{\rm eff} \le 5000$ K, $\log g \le 3$ dex |

## 6. Quality Assessment, Counts, and Verification (Sect. 6 & Appendix B)

### 6.1 Solution Tallies (Tables B.1-B.2, p. 16)

| Solution Type | Uncombined Count | Combined into `AstroSpectroSB1` (`Orbital` + `OrbitalPoorlyConstrained`) | Combined into `EclipsingSpectroSB1` |
|---|---|---|---|
| `SB1` | **350 915** | **232 881** (214 333 + 18 548) | **5 749** |
| `SB1ScanAngleK1` | **5 406** | **5 272** (5 015 + 257) | 0 |
| `SB1ScanAngleK12` | **248** | **288** (275 + 13) | 0 |
| `TrendSB1` | **77 586** | **19 555** (11 225 + 8 330) | 0 |
| `TrendSB1ScanAngleK1` | **1 213** | **454** (267 + 187) | 0 |
| `TrendSB1ScanAngleK12` | **28** | **27** (17 + 10) | 0 |
| `StochasticSB1` | 0 (unpub.) | **1 024** (729 + 295) | 0 |
| `StochasticSB1ScanAngleK1` | 0 (unpub.) | **2 246** (2 050 + 196) | 0 |
| `StochasticSB1ScanAngleK12` | 0 (unpub.) | **264** (228 + 36) | 0 |
| `Pulsation` / `ScanAngleK1` / `K12` | **4 355** / **69** / **4** | 0 | 0 |
| `SB1SB1` | **1 028** | 0 | 0 |
| `SB1TrendSB1` | **1 260** | 0 | 0 |
| `PulsationSB1` | **256** | 0 | 0 |
| `PulsationTrendSB1` | **21** | 0 | 0 |

*(Note: summing the `AstroSpectroSB1` column gives 262 011; the abstract quotes 263 193, which also includes astrometric combinations from other spectroscopic channels such as SB2, check [[07_Non-Single_Stars]].)*

### 6.2 Diagnostics of `SB1`, `TrendSB1`, and `Pulsation` (Sect. 6.1-6.3)
- **Dropping the DR3 variability cut**: 4.2% of uncombined `SB1` solutions have `rv_chisq_pvalue > 0.01` (would have been missed in DR3), dropping to 0.5% in `AstroSpectroSB1` and 0% in `EclipsingSpectroSB1` (Fig. 5, p. 9).
- **1-year scan-angle gap**: Uncombined `SB1` and `AstroSpectroSB1` show a deficit around $P \approx 1$ yr, whereas `SB1ScanAngleK1,12` shows an excess there (Fig. 9) and systematically higher `rv_n_good_obs_primary` (Fig. 7) (pp. 9-10).
- **Short-period low-$K$ overfitting**: Despite Filter 11 (`goodness_of_fit >= -0.2 * N`) and Filter 8 (`bootstrap_probability >= 0.5`), spurious overfitted solutions remain visible at low $N$, short $P$, and small $K$ in uncombined `SB1` (Figs. 10, 11, 12), creating a negative-GoF shoulder in Fig. 6. A sharp discontinuity at $K = 5\,{\rm km\,s}^{-1}$ comes from Filter 23 (pp. 9-11).
- **CMD and parallax**: Uncombined `SB1` lacks cool giants because of the cool-giant $K > 5\,{\rm km\,s}^{-1}$ filter (referred to as Filter 14 in the text on p. 9/11, actually Filter 23 in Table A.1), while `EclipsingSpectroSB1` concentrates in hot luminous stars (larger radii increase eclipse probability) (Figs. 15-16, pp. 9, 11).
- **`TrendSB1` (Sect. 6.2)**: Combined `TrendSB1` -> `AstroSpectroSB1` has systematically higher GoF and a higher fraction of degree 3-4 trends than uncombined `TrendSB1`, because combined systems have shorter orbital periods relative to the 66-month baseline (Fig. 17, pp. 10, 12).
- **`Pulsation` (Sect. 6.3)**: Only **4 355** accepted out of **659 665** CU7 candidates, cleanly separating RR Lyrae (short $P$), classical Cepheids (intermediate $P$), and LPVs (long $P$) in $e$-$\log P$ (Fig. 18). The low yield reflects both the inadequacy of a Keplerian approximation for complex pulsations (to be replaced in DR5) and the fact that many pulsators are classified as double-lined by CU6 (pp. 11-12).

![gdr4 p270 sb1 elogp](../../../assets/images/gdr4_p270_sb1_elogp.png)
*Fig. 9 of DPACP-270, p. 10. Eccentricity vs. log period across SB1 subclasses. Uncombined `SB1` and `AstroSpectroSB1` show a 1-year gap, whereas scan-angle-corrected solutions fill the 1-year regime.*

![gdr4 p270 k logp](../../../assets/images/gdr4_p270_k_logp.png)
*Fig. 10 of DPACP-270, p. 10. Velocity semi-amplitude $K$ vs. period across SB1 subclasses. The sharp step at $K = 5\,{\rm km\,s}^{-1}$ in uncombined `SB1` comes from Filter 23; spurious short-period low-$K$ solutions remain visible.*

![gdr4 p270 gof vs n](../../../assets/images/gdr4_p270_gof_vs_n.png)
*Fig. 11 of DPACP-270, p. 10. `goodness_of_fit` vs. `rv_n_good_obs_primary` ($N$). The blue cluster at low $N$ and negative GoF in uncombined `SB1` shows persistent overfitted solutions.*

![gdr4 p270 pulsation elogp](../../../assets/images/gdr4_p270_pulsation_elogp.png)
*Fig. 18 of DPACP-270, p. 12. $e$-$\log P$ diagram for `Pulsation` solutions coloured by $K$, cleanly separating RR Lyrae ($P \sim 0.5$ d), Cepheids ($P \sim 2$-50 d), and LPVs ($P \gtrsim 100$ d).*

### 6.3 Internal and External Period Validation (Sect. 6.3.1, 6.4, 6.5)
All CU7 period match rates are evaluated at the $5\sigma$ level (pp. 11-13):

| Reference Catalogue / Table | Matched Sample | Period Recovery Rate | Key Notes |
|---|---|---|---|
| `vari_eclipsing_binary` (Fig. 19) | 7 176 `SB1`, 36 `SB1ScanAngle` | `SB1`: 61.6% true (4.0% half, 4.2% double); `ScanAngle`: 58.3% | Harmonic aliasing accounts for ~8.2% |
| `vari_cepheid` / `vari_rrlyrae` / `vari_compact_companion` (Fig. 20) | 122 / 38 / 25 | 53.7% / 86.8% / 92.0% (`SB1`) | Cepheids remain hardest (as in DR3); 1/1 `ScanAngle` Cepheid recovered |
| `vari_long_period_variable` RV periods (Fig. 21) | 17 769 total (13 497 `SB1`, 3 883 `AstroSpectroSB1`, 389 `ScanAngle`) | 91.9% (`SB1`), 98.2% (`AstroSpectroSB1`), 71.7% (`ScanAngle`) | Photometric LPV periods match only ~12% |
| `vari_rotation_modulation` RV periods (Fig. 22) | 41 391 total (33 180 `SB1`, 7 731 `AstroSpectroSB1`, 480 `ScanAngle`) | 98.7% (`SB1`), 96.2% (`AstroSpectroSB1`), 77.7% (`ScanAngle`) | Photometric rotation periods match only ~12% |
| `nss_two_body_orbit` + `_supp` vs. `SB1SB1` (Fig. 23) | 761 unique sources (816 solutions; 24 have both EB + astrometric) | **86.8%** inner (38), **96.5%** outer (747); 22/24 dual-matched | Strong confirmation of spectroscopic triples |
| `nss_two_body_orbit` + `_supp` vs. `PulsationSB1` (Fig. 24) | 15 unique sources | **100%** outer (11/11 clean); 73.3% overall | 4/15 have $P_{\rm puls} \approx P_{\rm orb}$ (likely misclassified ellipsoidal variables) |
| External SBX catalogue via `dr3_neighbourhood` (Figs. 25-26) | 503 `SB1`, 562 `AstroSpectroSB1`, 55 `EclipsingSpectroSB1`, 44 `ScanAngle`, 15 `SB1TrendSB1`, 13 `SB1SB1`, 1 `PulsationSB1` | **~75%** overall; **100%** inner for `SB1SB1` (1 outer outlier) | Lowest recovery in `SB1TrendSB1` |

![gdr4 p270 sb1sb1 recovery](../../../assets/images/gdr4_p270_sb1sb1_recovery.png)
*Fig. 23 of DPACP-270, p. 13. Period comparison between `SB1SB1` spectroscopic triples and `nss_two_body_orbit` astrometric/eclipsing orbits (761 unique systems): 86.8% inner-period and 96.5% outer-period recovery.*

![gdr4 p270 sb1sb1 examples](../../../assets/images/gdr4_p270_sb1sb1_examples.png)
*Fig. D.5 of DPACP-270, p. 20. Eight illustrative `SB1SB1` spectroscopic triple systems showing total RV curve phased on $P_1$ (left), inner orbit only (middle), and outer orbit only (right), all with `bootstrap_probability` $\ge 0.958$.*

## 7. Comparison with Gaia DR3
- **Input scope**: Baseline extended from 34 to 66 months; $T_{\rm eff}$ upper limit raised from 8125 K to 14 500 K; pre-selection on `rv_chisq_pvalue < 0.01` and `rv_renormalised_gof` removed (recovering 4.2% of uncombined `SB1` that DR3 skipped) (p. 2, p. 9).
- **Periodogram and FAP**: Replaced pure-sine least-squares periodogram with first-harmonic Keplerian periodogram + 9th starting point; replaced per-$N$ median ECDF with analytical incomplete-Beta $(N, \Delta T)$ fit (more accurate in 78% of cases); added jackknife `bootstrap_probability` (pp. 3-5).
- **Models and yields**: Added 8 new models (`Pulsation` + 7 composites); uncombined `SB1` doubled to 350 915; `AstroSpectroSB1` grew eightfold from 33 467 to 263 193; Jacobi preconditioning fixed degree 3-4 `TrendSB1` divergence; first catalogue of 1 028 `SB1SB1` triples and 256 `PulsationSB1` (p. 1, p. 6, p. 14).

## 8. Using It

### ADQL: High-purity SB1 and SB1SB1 selection (untested)
```sql
-- Clean uncombined SB1 solutions excluding Flag 28 (photometric variability)
-- and Flag 29 (cool-giant oscillations), requiring stable jackknife period
SELECT s.source_id, s.solution_type, s.period, s.eccentricity,
       s.semi_amplitude_primary, s.goodness_of_fit, s.significance,
       s.bootstrap_probability, s.rv_n_good_obs_primary, s.flags
FROM gaiadr4.nss_two_body_orbit AS s
WHERE s.solution_type = 'SB1'
  AND s.bootstrap_probability = 1.0
  AND s.significance > 8
  AND s.goodness_of_fit > -2
  AND s.rv_n_good_obs_primary >= 20
  AND (MOD(FLOOR(s.flags / POWER(2, 28)), 2) = 0)
  AND (MOD(FLOOR(s.flags / POWER(2, 29)), 2) = 0);
```

### ADQL: Retrieving `SB1SB1` triples cross-matched with astrometric orbits (untested)
```sql
SELECT m.source_id, m.solution_type, m.significance, m.goodness_of_fit,
       o.solution_type AS two_body_type, o.period AS astrom_or_eb_period
FROM gaiadr4.nss_multiple_orbits AS m
JOIN gaiadr4.nss_two_body_orbit AS o
  ON m.source_id = o.source_id
WHERE m.solution_type = 'SB1SB1';
```

*(Note: verify exact column names for `semi_amplitude_primary`, `period`, `eccentricity`, and `flags` in `nss_two_body_orbit` against the DR4 datamodel before running; DPACP-270 prints `solution_type`, `goodness_of_fit`, `significance`, `bootstrap_probability`, `rv_n_good_obs_primary`, `efficiency`, `conf_spectro_period`, `n_significant_periods`, `highest_peaks_ratio`, `largest_gap_in_phase`, `f_statistics`, `mass_function`, `n_sucessive_empty_bins`, and `n_edge_observations`.)*

## 9. Caveats and Known Limitations
- **Outdated CU6 input snapshot**: CU6 ran a final epoch-RV validation/invalidation pass *after* NSS-SB1 finished. Filter 25 removes sources that dropped below 12 valid RVs in the final CU6 set, but surviving `SB1` and combined solutions can still contain individual epochs flagged invalid in the published `rvs_epoch_parameters_single` table (p. 2, p. 9).
- **Short-period low-$K$ overfitting**: Overfitted solutions persist at small `rv_n_good_obs_primary`, short periods, and small $K$, causing a negative-GoF tail (Figs. 6, 10-12). This is why [[DPACP-292_The_Exoplanet_Candidate_Catalogue\|DPACP-292]] enforces `bootstrap_probability = 1`, `significance > 8`, and TESS vetting to isolate 36 planetary SB1 candidates (pp. 9-11).
- **Covariance rescaling bias**: Rescaling covariances to $\mathrm{GoF} = 0$ inflates `significance` whenever initial GoF $< 0$ (p. 9).
- **Aggressive `ccfmax` cleaning**: The CU6 `ccfmax` outlier rejection was noted as overly aggressive in some cases (p. 2).
- **Limited Keplerian pulsation model**: Only 4 355 of 659 665 CU7 pulsators yield `Pulsation` solutions; 4 of 15 `PulsationSB1` matched with `nss_two_body_orbit` are likely misclassified ellipsoidal variables (pp. 11, 13).
- **Astrometric-motion correction artefacts**: `astrometric_motion_corrected = True` RVs (CU6 NSS mode) can inject low-amplitude outliers mimicking planetary signals (noted in [[DPACP-292_The_Exoplanet_Candidate_Catalogue\|DPACP-292]]).

## 10. Relevance for a Thesis
For an exoplanet or astrometric-binary thesis, DPACP-270 is the reference manual for trusting low-$K$ Gaia RVs and hierarchical triples:
- **Planetary SB1 vetting**: Always check `bootstrap_probability`, `goodness_of_fit` (beware negative-GoF inflated `significance`), `rv_n_good_obs_primary`, `astrometric_motion_corrected`, and Flags 28 and 29, and re-fit directly on published `rvs_epoch_parameters_single` (`rv_invalid_reason = 0`) because of the CU6 post-processing mismatch.
- **Combined orbits and triples**: The eightfold jump to 263 193 `AstroSpectroSB1` and 1 028 `SB1SB1` (which overlap with `OrbitalAlternativeMultiple`, used in [[DPACP-248_Brown_Dwarfs_and_Giant_Planets\|DPACP-248]] for 60 joint 3-body fits) enables direct dynamical mass and mutual-inclination studies of brown dwarfs and giant planets in triple systems.

## Points to Remember
- NSS-SB1 processes ~40M bright stars ($G_{\rm RVS} \le 14$, $T_{\rm eff} \le 14\,500$ K, $N \ge 12$) over 66 months with no prior variability cut.
- The DR4 periodogram fits fundamental + first harmonic ($f, 2f$) to estimate $(e, T_0)$, then fits the linearised Keplerian model on $f \in [1/(1.5\Delta T), 4]\,{\rm d}^{-1}$.
- FAP uses an empirical incomplete-Beta ECDF $I_x^c(a/2, b/2)$ calibrated on RVS standard stars (5% FAP threshold), improving on DR3 in 78% of cases.
- `bootstrap_probability` is a leave-one-out jackknife fraction of iterations where the best period stays above 95% confidence.
- DR4 adds 8 new models (`Pulsation` + 7 composite models), doubling uncombined `SB1` to 350 915 and growing `AstroSpectroSB1` eightfold to 263 193.
- Flag 28 tests if the RV period also orders $G$-band photometry (string-length test); Flag 29 flags cool giants with $K \le 2\,{\rm km\,s}^{-1}$ as oscillation candidates.
- Covariance matrices are rescaled to $\mathrm{GoF} = 0$, which artificially inflates `significance` when initial GoF is negative.
- `SB1SB1` triples (1 028 systems) recover 86.8% of inner and 96.5% of outer periods in `nss_two_body_orbit`, and 100% of inner periods in SBX.
- A CU6 post-processing pass invalidated some epoch RVs *after* NSS-SB1 ran, so published `SB1` orbits can differ slightly from re-fits of published epoch RVs.
- Overfitted solutions persist at small $N$, short $P$, and small $K$ in uncombined `SB1`; strict cuts on `bootstrap_probability`, `significance`, and GoF are mandatory for planetary work.

## Questions to Check Yourself
1. Why did Gaia DR4 replace the pure-sine least-squares periodogram from DR3 with a first-harmonic Keplerian periodogram?
2. How are the initial eccentricity $e$ and periastron time $T_0$ approximated from the $(f, 2f)$ Fourier fit, and when is $P(f)$ set to NaN?
3. How is the false-alarm probability (FAP) calibrated in DR4, and how much better is it than DR3's median ECDF?
4. How is `bootstrap_probability` computed, and what does it depend on?
5. How does the DR4 pipeline decide automatically to fit `TrendSB1` instead of `SB1`, and what numerical fix enabled degree 3-4 polynomials?
6. What are the rules for accepting a composite model (such as `SB1SB1` or `PulsationSB1`) on the residuals of a premier model?
7. What do Flag 28 and Flag 29 warn against in the `SB1` catalogue?
8. Why does covariance rescaling artificially inflate `significance` for some solutions, and what does `significance` mean for `SB1SB1`?
9. Why can a published DR4 `SB1` solution differ slightly from a re-fit of the published `rvs_epoch_parameters_single` time series?
10. Why did only 4 355 out of 659 665 CU7 pulsators receive a `Pulsation` solution?

> [!example]- Answers
> 1. A pure sine loses power into harmonics for moderate eccentricities; fitting $(f, 2f)$ to approximate $(e, T_0)$ and then fitting the linearised Keplerian model keeps sensitivity to eccentric orbits while avoiding non-Keplerian intrinsic variability (p. 3).
> 2. $e \approx \sqrt{(a_2^2+b_2^2)/(a_1^2+b_1^2)}$ and $T_0 \approx [\mathrm{atan2}(-b_1,a_1)-\mathrm{atan2}(-b_2,a_2)]/(2\pi f)$; $P(f)$ is set to NaN if $e > 0.95$ (pp. 3-4).
> 3. Offline ECDFs of $\max P(f)$ on white noise at RVS standard-star epochs are fitted to $I_x^c(a/2,b/2)$ and interpolated over $(N, \Delta T)$; it improves accuracy over DR3's median ECDF in 78% of cases (pp. 4-5).
> 4. Leave-one-out jackknife omitting one RV epoch per iteration ($N$ runs) and recording the fraction where the peak stays above the 95% confidence threshold; it depends strongly on that threshold (pp. 4-5).
> 5. When the top periodogram peak falls on the lower frequency bound $f_{\min} = 1/(1.5\Delta T)$; Jacobi preconditioning + Cholesky decomposition eliminated the DR3 divergence for degree 3-4 polynomials (p. 6).
> 6. Residuals must exceed uncertainties, premier model cannot be `StochasticSB1` or have Flag 29 (and if `SB1`, must have `significance > 5`), composite must have `significance >= 5` and `efficiency` $\in (0, 1]$, two trends are forbidden (Flag 23), and `PulsationSB1` skips $P_2 = P_1/2$ or $P_1/3$ (pp. 6-7).
> 7. Flag 28 flags RV periods that also order Gaia $G$-band photometry via a string-length test (intrinsic variables or eclipsing/ellipsoidal binaries); Flag 29 flags cool giants ($T_{\rm eff} \le 5000$ K, $\log g \le 3$ dex) with $K \le 2\,{\rm km\,s}^{-1}$ as oscillation candidates (p. 6, p. 17).
> 8. Rescaling covariances to $\mathrm{GoF} = 0$ shrinks errors when initial GoF $< 0$, boosting `significance`; for `SB1SB1` and `PulsationSB1`, `significance` refers to the secondary orbit (p. 9).
> 9. CU6 ran an extra epoch-RV invalidation pass after NSS-SB1 finished, so some published solutions still used epochs later marked invalid in `rvs_epoch_parameters_single` (p. 2, p. 9).
> 10. A Keplerian curve poorly approximates non-radial or overtone pulsations, and many pulsating stars are flagged double-lined by CU6 and excluded from the single-lined channel (p. 11).

## Linked References
- [[Gaia_DR4_MOC]]
- [[07_Non-Single_Stars]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]]
- [[DPACP-225_Dormant_Black_Hole_Binaries]]
- [[Single-lined spectroscopic binaries and triples in Gaia DR4 RVS]]
- [[Periodogram false alarm probability and bootstrap probability for Gaia DR4 spectroscopic binaries]]
- [[Spectroscopic binary models in Gaia DR4, SB1, SB2, trends and composite solutions]]
- [[Combined astrometric and spectroscopic orbits in Gaia DR4, AstroSpectroSB1 compatibility and acceptance cuts]]
- [[Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude]]
- [[The dr3_neighbourhood table and the probable_match rule for linking Gaia DR4 sources to DR3]]
