---
layout: "default"
title: "DPACP-309 Global Patterns in the Quasar Proper Motions"
---
# DPACP-309 Global Patterns in the Quasar Proper Motions

## Metadata
- **Authors:** Gaia Collaboration, S.A. Klioner, E. Gerlach, L. Lindegren, F. Mignard, R. Geyer, U. Bastian, J. Meichsner, et al.
- **Publication:** Astronomy & Astrophysics, Gaia DR4 special issue (manuscript no. `GaiaCRF4-applications`, dated November 25, 2026; status: proofs)
- **PDF:** DR4-DPACP-309-Global-Patterns-in-the-Quasar-Proper-Motions.pdf
- **Reference index:** [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read pages 1 to 14 (Sects. 1 to 7) and pages 21 to 27 (Appendices A, B, and C) of DR4-DPACP-309-Global-Patterns-in-the-Quasar-Proper-Motions.pdf. Pages 15 to 20 are the author list and start of Appendix A (equations A.1-A.5 not read directly; Appendix A tables and conclusions on p. 21 read in full). All numbers, equations, ADQL queries, and table values come directly from the PDF.

## Executive Summary
DPACP-309 analyses the proper-motion vector field of **2 827 696** quasars in Gaia-CRF4 (`gaiadr4.gaia_crf4`) using vector spherical harmonics (VSH) to measure or bound three global physical signals (p. 1, p. 2):
1. **Solar System barycentre acceleration (glide, $l=1$ spheroidal):** Detected at **$40\sigma$** in the bright subset ($G^\ast \le 20.5$, 1 677 317 quasars, VSH $l_{\max} = 10$): $\lvert\mathbf{a}\rvert = (2.69 \pm 0.06) \times 10^{-10}\ \mathrm{m\ s}^{-2}$ ($8.48 \pm 0.20\ \mathrm{km\ s}^{-1}\ \mathrm{Myr}^{-1}$, $\lvert\mathbf{g}\rvert = 5.83 \pm 0.14\ \mu\mathrm{as\ yr}^{-1}$) towards $\alpha = 268.5^\circ \pm 2.3^\circ$, $\delta = -32.2^\circ \pm 1.6^\circ$, or $(l, b) = (358.2^\circ \pm 1.7^\circ, -3.2^\circ \pm 1.9^\circ)$, so clean that it appears directly in 1D medians of $\mu_{\alpha\ast}$ and $\mu_\delta$ (p. 1, p. 7, p. 13).
2. **Cosmological proper motion (CPM, distance-dependent dipole):** Remains undetected in DR4 (uncertainty $\sim 75$-$87\ \mu\mathrm{as\ yr}^{-1}\ \mathrm{Mpc}$ vs expected $78.01\ \mu\mathrm{as\ yr}^{-1}\ \mathrm{Mpc}$), and does not bias the glide ($\lvert\rho_{\max}\rvert \le 0.02$, shift $< 0.003\ \mu\mathrm{as\ yr}^{-1}$) (p. 8 to p. 10).
3. **Low-frequency gravitational waves (quadrupole, $l=2$):** Accounting for Gaia's astrometric response function $R(\nu)$ ($T = 5.28\ \mathrm{yr}$, $\nu \lesssim 6.00\ \mathrm{nHz}$) and cosmic variance, 95% confidence upper limits are $h_{70}^2 \overline{\Omega}_{\mathrm{gw}}^s \le 0.0028$ (single GW) and $h_{70}^2 \overline{\Omega}_{\mathrm{gw}} \le 0.0073$ (isotropic SGWB) (p. 1, p. 12).

See also [[Solar System acceleration glide, cosmological proper motion, and GW bounds in Gaia-CRF4]] and [[Gaia-CRF4, quasars fix the spin and ICRF3 radio sources fix the orientation of the Gaia frame]].

## 1. Selection and Properties of Gaia-CRF4 Quasars (Sects. 1 & 2)
Gaia-CRF4 consists of sources processed by the core astrometric pipeline (IDU-AGIS, [[03_Astrometric_Processing_AGIS]]) in `gaiadr4.all_source_astrometry` with `astro_pipeline = 3`, `quality_flag = 0`, and full six-parameter solutions `astrometric_params_solved = 95`, combined with `in_crf4 = 'true'` in `gaiadr4.gaia_crf4` (p. 2). External identifiers are stored in `gaiadr4.gaia_crf4_external_names`.

- **Photometric quantities used:** Magnitude $G^\ast$ equals `phot_g_mean_mag` from `gaiadr4.all_source_photometry` when `unreliable_g = false`, and `raw_g_mean_mag` from `all_source_astrometry` otherwise (only 1144 Gaia-CRF4 sources have `unreliable_g = true`). Colour is the photometric effective wavenumber $\tilde{\nu}_{\mathrm{eff}}$ (`nu_eff_used_in_astrometry`); 86 616 sources have the default value $1.43\ \mu\mathrm{m}^{-1}$ (p. 2).
- **Sky coverage vs DR3:** Sky density reaches $\sim 200\ \mathrm{deg}^{-2}$ away from Galactic extinction, with **14 510** sources at $\lvert\sin b\rvert < 0.1$ compared to only **293** in Gaia-CRF3. Median proper-motion uncertainties improved by more than a factor of 2 relative to Gaia-CRF3, and the sky distribution of statistical weight ($\sum(\sigma_{\mu_{\alpha\ast}}^{-2} + \sigma_{\mu_\delta}^{-2})$ per $\mathrm{deg}^2$) is more homogeneous, making high-degree VSH fits more stable (pp. 2-3).
- **Why the $G^\ast \le 20.5$ cut:** Sources fainter than $G^\ast = 20.5$ make up 40.68% of the catalogue (1 150 379 sources) but contribute only **$\sim 3\%$** of the total proper-motion statistical weight ($< 0.0035\ (\mu\mathrm{as\ yr}^{-1})^{-2}\ \mathrm{deg}^{-2}$), while exhibiting stronger astrometric systematics. Dropping them barely changes formal errors while reducing systematics (p. 3, p. 5).

Table 1 summary (p. 4):

| Quantity | Unit | Full sample ($N = 2\,827\,696$): $Q_{0.25}$ / $Q_{0.50}$ / $Q_{0.75}$ | Bright ($G^\ast \le 20.5$, $N = 1\,677\,317$): $Q_{0.25}$ / $Q_{0.50}$ / $Q_{0.75}$ |
|---|---|---|---|
| $G^\ast$ | mag | 19.83 / 20.36 / 20.70 (min 12.87, max 22.99) | 19.47 / 19.95 / 20.26 (min 12.87, max 20.50) |
| $\tilde{\nu}_{\mathrm{eff}}$ | $\mu\mathrm{m}^{-1}$ | 1.462 / 1.512 / 1.555 | 1.496 / 1.539 / 1.573 |
| $\sigma_{\mu_{\alpha\ast}}$ | $\mu\mathrm{as\ yr}^{-1}$ | 145.72 / 257.78 / 496.38 | 108.15 / 164.02 / 238.80 |
| $\sigma_{\mu_\delta}$ | $\mu\mathrm{as\ yr}^{-1}$ | 134.09 / 232.95 / 452.28 | 100.67 / 149.88 / 209.22 |
| $\rho_{\mu_{\alpha\ast}, \mu_\delta}$ | dimensionless | $-0.154$ / $+0.017$ / $+0.197$ | $-0.128$ / $+0.019$ / $+0.178$ |
| `astrometric_gof_al` | dimensionless | $-0.317$ / $+0.428$ / $+1.424$ | $-0.311$ / $+0.367$ / $+1.215$ |

![gdr4 p309 crf4 sky](../../../assets/images/gdr4_p309_crf4_sky.png)
*Fig. 1 of DPACP-309, p. 3. Sky density (HEALPix level 7, $0.210\ \mathrm{deg}^2$ pixels, Hammer-Aitoff Galactic coordinates) of all 2 827 696 Gaia-CRF4 quasars (left) and the 1 677 317 bright ($G^\ast \le 20.5$) subset (right), showing strongly improved Galactic-plane coverage over DR3.*

## 2. Vector Spherical Harmonics Framework (Sect. 3)
The proper-motion vector field $\boldsymbol{\mu}(\alpha, \delta) = \mu_{\alpha\ast} \mathbf{e}_\alpha + \mu_\delta \mathbf{e}_\delta$ is expanded in toroidal ($\mathbf{T}_{lm}$) and spheroidal ($\mathbf{S}_{lm}$) VSH up to degree $l_{\max}$ (Eq. 1, p. 4):
$$\boldsymbol{\mu}(\alpha,\delta) = \sum_{l=1}^{l_{\max}} \left\{ t_{l0}\mathbf{T}_{l0} + s_{l0}\mathbf{S}_{l0} + 2\sum_{m=1}^{l} \left( t_{lm}^{\Re}\mathbf{T}_{lm}^{\Re} - t_{lm}^{\Im}\mathbf{T}_{lm}^{\Im} + s_{lm}^{\Re}\mathbf{S}_{lm}^{\Re} - s_{lm}^{\Im}\mathbf{S}_{lm}^{\Im} \right) \right\}$$
There are $2(2l+1)$ real coefficients at degree $l$ and $2l_{\max}(l_{\max}+2)$ total coefficients (240 for $l_{\max} = 10$). Fits use full $2\times 2$ $(\mu_{\alpha\ast}, \mu_\delta)$ covariances and iterative residual-centred outlier clipping with clip limit $\kappa = 3$ ($X_i < \kappa X_{0.5}$, removing 11 195 sources = 0.67% of the bright sample) (p. 4, p. 21).

- **Rotationally invariant powers (Eqs. 6-9, p. 5):**
  $$P_l^T = t_{l0}^2 + 2\sum_{m=1}^{l}\left[(t_{lm}^{\Re})^2 + (t_{lm}^{\Im})^2\right], \qquad P_l^S = s_{l0}^2 + 2\sum_{m=1}^{l}\left[(s_{lm}^{\Re})^2 + (s_{lm}^{\Im})^2\right], \qquad P_l = P_l^T + P_l^S$$
  Noise-bias-corrected powers subtract the squared formal uncertainties: $\hat{P}_l^T = P_l^T - N_l^T$, $\hat{P}_l^S = P_l^S - N_l^S$. Mean power per harmonic is $C_l^T = P_l^T/(2l+1)$ and $C_l^S = P_l^S/(2l+1)$; the mean-square signal on the sphere at degree $l$ is $P_l / (4\pi)$.
- **Equatorial to Galactic transform (Eqs. 2-5, p. 4):** Uses the exact Hipparcos defining constants $\alpha_G = 192.85948^\circ$, $\delta_G = +27.12825^\circ$, $l_\Omega = 32.93192^\circ$ via $\mathbf{R}_g = \mathbf{R}_z(-l_\Omega)\mathbf{R}_x(\pi/2 - \delta_G)\mathbf{R}_z(\pi/2 + \alpha_G)$. Rather than transforming VSH coefficients via Wigner matrices, the authors transform the proper motions and covariances to Galactic coordinates and fit VSH directly.

## 3. Acceleration of the Solar System (Sect. 4 & Appendix A)

### 3.1 VSH Glide Measurement (Sect. 4.1)
The Solar System barycentre acceleration $\mathbf{a} = c\mathbf{g}$ produces a spheroidal dipole ($l=1$ glide) (Eqs. 10-12, p. 5):
$$g_x = -\sqrt{\frac{3}{4\pi}} s_{1,1}^{\Re}, \qquad g_y = +\sqrt{\frac{3}{4\pi}} s_{1,1}^{\Im}, \qquad g_z = +\sqrt{\frac{3}{8\pi}} s_{1,0}, \qquad |\mathbf{g}|^2 = \frac{3}{8\pi} P_1^S$$
Fitting the bright sample ($G^\ast \le 20.5$) with $l_{\max} = 10$ (chosen because mean powers $C_l^{T,S}$ sit at $0.5$-$1.5\ \mu\mathrm{as}^2\ \mathrm{yr}^{-2}$ for $l \le 9$ and flatten to a $0.2$-$0.3\ \mu\mathrm{as}^2\ \mathrm{yr}^{-2}$ random-noise floor at $l \ge 10$) and 300 000 bootstrap resamplings (inflating formal errors by 1.03-1.05x; fit UWE = 1.0777) yields Table 2 (p. 5, p. 7):

| Coordinate / Quantity | Value | $\pm 1\sigma$ (bootstrap) | Correlations |
|---|---|---|---|
| $g_x, g_y, g_z$ (Equatorial, $\mu\mathrm{as\ yr}^{-1}$) | $-0.13, -4.94, -3.11$ | $0.20, 0.14, 0.16$ | $\rho_{xy}=-0.03,\ \rho_{xz}=-0.09,\ \rho_{yz}=-0.13$ |
| $\alpha, \delta$ (Equatorial direction) | $268.5^\circ, -32.2^\circ$ | $2.3^\circ, 1.6^\circ$ | $\rho_{\alpha,\delta} = -0.07$ |
| $g_X, g_Y, g_Z$ (Galactic, $\mu\mathrm{as\ yr}^{-1}$) | $+5.82, -0.19, -0.33$ | $0.14, 0.17, 0.20$ | $\rho_{XY}=+0.00,\ \rho_{XZ}=-0.04,\ \rho_{YZ}=-0.16$ |
| $a_X, a_Y, a_Z$ ($\mathrm{km\ s}^{-1}\ \mathrm{Myr}^{-1}$) | $+8.46, -0.27, -0.48$ | $0.20, 0.24, 0.29$ | same as $g_X, g_Y, g_Z$ |
| $l, b$ (Galactic direction) | $358.2^\circ, -3.2^\circ$ | $1.7^\circ, 1.9^\circ$ | $\rho_{l,b} = -0.16$ |
| $\lvert\mathbf{g}\rvert$ ($\mu\mathrm{as\ yr}^{-1}$) | $5.83$ | $0.14$ | $40\sigma$ detection ($C_1^S \simeq 95\ \mu\mathrm{as}^2\ \mathrm{yr}^{-2}$) |
| $\lvert\mathbf{a}\rvert$ ($\mathrm{km\ s}^{-1}\ \mathrm{Myr}^{-1}$ / $10^{-10}\ \mathrm{m\ s}^{-2}$) | $8.48$ / $2.69$ | $0.20$ / $0.06$ | Including $G^\ast > 20.5$ shifts $\lvert\mathbf{g}\rvert$ by only $\simeq 0.05\ \mu\mathrm{as\ yr}^{-1}$ |

- **Stability checks:** Stable across $l_{\max} \ge 3$, across 0.5-mag bins up to $G^\ast \le 20.5$ (Fig. 4), across $\tilde{\nu}_{\mathrm{eff}}$ quartiles (Fig. 5), and after removing galaxy-classified sources (`source_category` bit 0), extended/double sources (`sea_env_flag > 0`), `astrometric_gof_al > 5`, or `unreliable_astrometry = true` (all shifts are a fraction of $1\sigma$) (pp. 5-6).
- **Comparison with EDR3 and Galactic models:** Direction matches Gaia EDR3 and tilts slightly toward negative $Y, Z$ (general direction of the LMC/SMC). Amplitude ($5.83 \pm 0.14\ \mu\mathrm{as\ yr}^{-1}$) is **$2.1\sigma$ (4% level) larger** than Gaia EDR3 ($5.05 \pm 0.35\ \mu\mathrm{as\ yr}^{-1}$), close to the value assumed in ICRF3, and significantly larger than simple Milky Way potential expectations (p. 7).

![gdr4 p309 glide vs mag](../../../assets/images/gdr4_p309_glide_vs_mag.png)
*Fig. 4 of DPACP-309, p. 6. Galactic glide components $g_X$, $g_Y + 3$, and $g_Z$ versus $l_{\max}$ for the full sample and 0.5-mag bins of $G^\ast$. Values are flat for $l_{\max} \ge 3$ across all bins with $G^\ast \le 20.5$; only the faintest bin ($G^\ast > 20.5$, rightmost point in each group) deviates.*

![gdr4 p309 accel direction](../../../assets/images/gdr4_p309_accel_direction.png)
*Fig. 7 of DPACP-309, p. 8. Density map of 300 000 bootstrap realisations of the acceleration direction in Galactic coordinates (full sky left, zoom right), centred at $(l, b) = (358.2^\circ, -3.2^\circ)$ slightly offset toward the LMC/SMC.*

### 3.2 Glide in Simple 1D Sample Statistics (Sect. 4.2)
For the first time in Gaia, the glide is visible without VSH fitting (pp. 7-9):
$$\mu_{\alpha*}^g = -g_x\sin\alpha + g_y\cos\alpha, \qquad \mu_\delta^g = -g_x\sin\delta\cos\alpha - g_y\sin\delta\sin\alpha + g_z\cos\delta$$
Integrating over the sphere (Eqs. 15-16) gives $\overline{\mu_{\alpha\ast}^g} = 0$ and $\overline{\mu_\delta^g} = \frac{\pi}{4} g_z = -2.53\ \mu\mathrm{as\ yr}^{-1}$ (from Table 2). The actual unweighted means of the bright Gaia-CRF4 sample are **$+0.11$** and **$-2.65\ \mu\mathrm{as\ yr}^{-1}$**.

![gdr4 p309 pm medians glide](../../../assets/images/gdr4_p309_pm_medians_glide.png)
*Fig. 8 of DPACP-309, p. 9. Gaussian-smoothed ($2.5^\circ$) 1D medians of $\mu_{\alpha\ast}$ vs $\alpha$ (left) and $\mu_\delta$ vs $\delta$ (right) for full Gaia-CRF4 (blue) and $G^\ast \le 20.5$ (red), directly matching the dashed Table 2 glide curves.*

### 3.3 Outlier-Filtering Selection Bias Trap (Appendix A, p. 21)
Tables A.1 and A.2 (p. 21) demonstrate a critical methodological trap:
- **Residual-centred clipping ($X_i < \kappa X_{0.5}$, Table A.1):** Stable across $\kappa = 2.0$ to $5.0$ ($\lvert\mathbf{g}\rvert = 5.876$ down to $5.814\ \mu\mathrm{as\ yr}^{-1}$; adopted $\kappa = 3.0$ gives $5.834\ \mu\mathrm{as\ yr}^{-1}$, UWE = 1.078).
- **Zero-centred proper-motion clipping ($Y_i < p$, Table A.2):** Severely biases $\lvert\mathbf{g}\rvert$ toward zero even for seemingly mild cuts! At $p = 3.0$ (removing only 3.0% of sources, 50 040 of 1.68M), $\lvert\mathbf{g}\rvert$ drops from $5.814$ to **$5.314\ \mu\mathrm{as\ yr}^{-1}$**; at $p = 2.0$ it collapses to $3.642\ \mu\mathrm{as\ yr}^{-1}$. Gaia-CRF4's own construction cut $Y_i < 5$ introduces no measurable bias in DR4 (~50 sources affected), but in **Gaia DR5** (proper-motion errors $\sim 2.8\times$ smaller) the glide must be accounted for in the initial sample selection.

## 4. Cosmological Proper Motion (Sect. 5)
The Solar System's velocity relative to the CMB ($\lvert\mathbf{v}_{\mathrm{CMB}}\rvert = 369.82\ \mathrm{km\ s}^{-1}$ towards $l = 264.021^\circ, b = 48.253^\circ$) induces a distance-dependent reflex proper motion towards the CMB antapex (Eqs. 17-20, p. 8):
$$\boldsymbol{\mu}_c = D^{-1}\left[\mathbf{c} - (\mathbf{c}\cdot\mathbf{u})\mathbf{u}\right], \qquad \mathbf{c} = (75.73, -16.18, +9.43)\ \mu\mathrm{as\ yr}^{-1}\ \mathrm{Mpc}, \qquad |\mathbf{c}| = 78.01\ \mu\mathrm{as\ yr}^{-1}\ \mathrm{Mpc}$$
where $D$ is transverse comoving distance in Mpc. Because peculiar velocities disturb Hubble distances at $D \lesssim 20$-$40\ \mathrm{Mpc}$, DPACP-309 cross-matches `all_source_astrometry` ($G^\ast \le 20.5$, $D > 1.5\ \mathrm{Mpc}$) with two redshift-independent galaxy catalogues:
- **Dataset C (Cosmicflows-4):** 21 506 galaxies (brightest member per group), median $D = 250.7\ \mathrm{Mpc}$ (80% of statistical weight in 60 galaxies with $D \le 20\ \mathrm{Mpc}$).
- **Dataset H (HECATEv2, `f_Dist = 0`):** 11 738 galaxies, median $D = 123.4\ \mathrm{Mpc}$ (80% of weight in 245 galaxies with $D \le 20\ \mathrm{Mpc}$).

Key fits from Table 3 (simultaneous with $l_{\max} = 10$ VSH, pp. 9-10):

| Fit | Dataset | $N$ | $\hat{K}$ or $\lvert\hat{\mathbf{c}}\rvert$ ($\mu\mathrm{as\ yr}^{-1}\ \mathrm{Mpc}$) | $\phi_1$ (vs $\mathbf{g}$) | $\phi_2$ (vs $\mathbf{c}$) |
|---|---|---|---|---|---|
| 1 | C (constrained along $\mathbf{c}$) | 21 506 | $\hat{K} = -406.8 \pm 135.3$ | $95.17^\circ$ | $180^\circ$ |
| 2 | H (constrained along $\mathbf{c}$) | 11 738 | $\hat{K} = -206.8 \pm 87.0$ | $95.17^\circ$ | $180^\circ$ |
| 3 | C (free 3D vector) | 21 506 | $\lvert\hat{\mathbf{c}}\rvert = 364.9 \pm 147.6$ | $96^\circ$ | $173^\circ$ |
| 4 | H (free 3D vector) | 11 738 | $\lvert\hat{\mathbf{c}}\rvert = 198.0 \pm 74.9$ | $141^\circ$ | $134^\circ$ |
| 8 | H ($D_{\min} = 20\ \mathrm{Mpc}$) | 11 493 | $\lvert\hat{\mathbf{c}}\rvert = 498.9 \pm 201.0$ | $97^\circ$ | $176^\circ$ |
| 11 | H in Gaia DR3 (free 3D) | 3 112 | $\lvert\hat{\mathbf{c}}\rvert = 540.5 \pm 218.6$ | $84^\circ$ | $159^\circ$ |

- **Why no detection:** All fits prefer a negative/anti-aligned dipole ($\phi_2 \ge 134^\circ$). Nearby galaxies have $\sim 3\times$ worse proper-motion errors (median $\sim 500\ \mu\mathrm{as\ yr}^{-1}$), $> 90\%$ have non-point-like structure (`sea_env_flag != 0`), and correlated local peculiar velocities (a few hundred $\mathrm{km\ s}^{-1}$) also scale as $D^{-1}$ (pp. 9-10).
- **Zero bias on Solar System glide:** $\mathbf{c}$ and $\mathbf{g}$ are nearly orthogonal ($84.83^\circ$), max parameter correlation is $\lvert\rho_{\max}\rvert \le 0.02$, and including CPM shifts $\mathbf{g}$ by $< 0.003\ \mu\mathrm{as\ yr}^{-1}$. In **Gaia DR5**, formal CPM uncertainty should drop to **$\sim 30\ \mu\mathrm{as\ yr}^{-1}\ \mathrm{Mpc}$** (p. 10, p. 13).

## 5. Low-Frequency Gravitational Waves (Sect. 6 & Appendices B, C)

### 5.1 VSH Power Spectrum and Quadrupole Stability (Sect. 6.2)
Compared to Gaia-CRF3, higher-degree VSH powers ($l \ge 2$) fell by **more than one order of magnitude** to $0.5$-$1.5\ \mu\mathrm{as}^2\ \mathrm{yr}^{-2}$ for $l \le 9$ and $0.2$-$0.3\ \mu\mathrm{as}^2\ \mathrm{yr}^{-2}$ for $l \ge 10$ (p. 5, p. 11). Toroidal power still exceeds spheroidal power ($C_2^T > C_2^S$ for all $l_{\max}$), indicating residual proper-motion systematics rather than a pure GW signal.

![gdr4 p309 vsh powers](../../../assets/images/gdr4_p309_vsh_powers.png)
*Fig. 6 of DPACP-309, p. 7. Mean toroidal (blue) and spheroidal (green) VSH powers $C_l^T, C_l^S$ for $2 \le l \le 14$ ($l_{\max} = 14$ fit, $G^\ast \le 20.5$). Power drops by $> 10\times$ since DR3 and flattens to $0.2$-$0.3\ \mu\mathrm{as}^2\ \mathrm{yr}^{-2}$ at $l \ge 10$.*

![gdr4 p309 quadrupole vs lmax](../../../assets/images/gdr4_p309_quadrupole_vs_lmax.png)
*Fig. 10 of DPACP-309, p. 12. Mean quadrupole powers $C_2^T$ (blue) and $C_2^S$ (green) versus $l_{\max}$. $C_2^S$ is stable across $l_{\max}$, and $C_2^T$ stabilises for $l_{\max} \ge 8$; $l_{\max} = 10$ is adopted for Table 4.*

Table 4 (p. 13) publishes all 10 equatorial quadrupole VSH coefficients ($\mu\mathrm{as\ yr}^{-1}$, $l_{\max} = 10$) and their full $10\times 10$ covariance matrix:
- Toroidal $\mathbf{t}_2 = (t_{2,0}, \sqrt{2}t_{2,1}^{\Re}, \sqrt{2}t_{2,1}^{\Im}, \sqrt{2}t_{2,2}^{\Re}, \sqrt{2}t_{2,2}^{\Im}) = (1.378, 0.429, -0.990, -0.742, 1.197)\ \mu\mathrm{as\ yr}^{-1}$ (diagonal variances $0.154$ to $0.278\ \mu\mathrm{as}^2\ \mathrm{yr}^{-2}$).
- Spheroidal $\mathbf{s}_2 = (s_{2,0}, \sqrt{2}s_{2,1}^{\Re}, \sqrt{2}s_{2,1}^{\Im}, \sqrt{2}s_{2,2}^{\Re}, \sqrt{2}s_{2,2}^{\Im}) = (-0.232, -0.321, 0.832, -1.106, 0.435)\ \mu\mathrm{as\ yr}^{-1}$ (diagonal variances $0.163$ to $0.335\ \mu\mathrm{as}^2\ \mathrm{yr}^{-2}$).

### 5.2 Astrometric Response Function and Three GW Regimes (Sects. 6.1, 6.3 & Appendices B, C)
Proper motions are only sensitive to the **sine** component of a continuous GW relative to the mean epoch $t_0$ (the cosine component shifts mean positions, not proper motions), and only **5/6** of the GW proper-motion power lies in the $l=2$ quadrupole (dipole $l=1$ is identically zero) (pp. 10-11, p. 22).

![gdr4 p309 gw response](../../../assets/images/gdr4_p309_gw_response.png)
*Fig. 9 of DPACP-309, p. 11. Astrometric response function $R(\nu) = d^2(\pi\nu T)$ versus $y = \pi\nu T$ (top axis: $P_{\mathrm{gw}}$ in units of $T = 5.28\ \mathrm{yr}$, $\nu \simeq y \times 1.910\ \mathrm{nHz}$). Nearly unity for $P_{\mathrm{gw}} > 6T$ ($R > 0.95$) and drops steeply as $P_{\mathrm{gw}} \to T$.*

> [!math]- Derivation: GW response function, quadrupole energy density, and cosmic variance (Appendices B & C, pp. 22-27)
> For a continuous plane GW of frequency $\nu$ and sine strain vector $\mathbf{h}_s = (h_s^+, h_s^\times)'$ observed over $[t_0 - T/2, t_0 + T/2]$ with $y = \pi\nu T$, linear-regression proper-motion perturbations follow (Eqs. B.1-B.3, p. 22):
> $$\delta\boldsymbol{\mu} = 2\pi\nu\,d(y)\,\mathbf{D}\mathbf{h}_s, \qquad d(y) = \frac{3}{y^3}(\sin y - y\cos y) = 1 - \frac{1}{10}y^2 + \frac{1}{280}y^4 + \mathcal{O}(y^6)$$
> Defining the astrometric response function $R(\nu) = d^2(\pi\nu T)$, the quadrupole power is (Eq. B.9, p. 22):
> $$P_2 = P_2^T + P_2^S = \frac{5\pi}{9}(2\pi\nu)^2 R(\nu)\,h_s^2, \qquad P_2^T = P_2^S = \frac{P_2}{2}$$
> From the Isaacson stress-energy tensor normalised by the closure density $T_{\mathrm{cl}} = 3c^2 H_0^2/(8\pi G)$, $\Omega_{\mathrm{gw}} = \Omega_{\mathrm{gw}}^c + \Omega_{\mathrm{gw}}^s$ with $\Omega_{\mathrm{gw}}^s = (2\pi\nu)^2 h_s^2 / (12 H_0^2)$ (Eqs. B.10-B.15). Substituting $P_2$ yields the response-weighted partial energy density $\overline{\Omega}_{\mathrm{gw}}^s = R(\nu)\Omega_{\mathrm{gw}}^s$ (Eqs. B.16-B.18, p. 23):
> $$\overline{\Omega}_{\mathrm{gw}}^s = \frac{3}{20\pi H_0^2} P_2 \quad \Longrightarrow \quad h_{70}^2 \overline{\Omega}_{\mathrm{gw}}^s = 0.000437944\,\frac{P_2^S}{1\ \mu\mathrm{as}^2\ \mathrm{yr}^{-2}}$$
>
> **Three physical regimes:**
> - **Case A (single GW):** Using the conservative frequentist eigenvalue bound $Q_{\mathrm{eig}}(\hat{\mathbf{x}}, \mathbf{C}) = (\lvert\hat{\mathbf{x}}\rvert + \Phi^{-1}(0.95)\sqrt{\lambda_{\max}})^2$ (Eq. C.4, tighter than the ellipse bound $Q_{\mathrm{ell}}$ whenever condition number $\kappa(\mathbf{C}) \le 4.09$ for $k=5$) applied to $\mathbf{s}_2$ gives **$h_{70}^2 \overline{\Omega}_{\mathrm{gw}}^s \le 0.0028$** (Eq. 21, p. 12).
> - **Case B (finite ensemble of $N$ GWs):** Energy densities add quadratically while proper-motion vector fields add linearly (Eq. B.26 via STF matrices $\mathbf{Q}^X$), so GWs can cancel on the sky; **no upper limit** on $\overline{\Omega}_{\mathrm{gw}}^s$ is possible (Eqs. B.29-B.30, p. 24).
> - **Case C (isotropic unpolarised SGWB):** By the central limit theorem, all 10 components of $\mathbf{p}_2 = (\mathbf{t}_2', \mathbf{s}_2')'$ are independent $\mathcal{N}(0, \Sigma^2)$ draws where $\Sigma^2$ is the **cosmic variance**, so $P_2 / \Sigma^2 \sim \chi_{10}^2$ with $\mathbb{E}[P_2] = 10\Sigma^2$, and random phases give $h_s^2 = h^2/2$, allowing a bound on the **total** response-weighted energy density $\overline{\Omega}_{\mathrm{gw}} = \int d\ln\nu\,R(\nu)\Omega_{\mathrm{gw}}(\nu)$ (Eqs. B.34-B.38, p. 25):
> $$\overline{\Omega}_{\mathrm{gw}} = \frac{3}{10\pi H_0^2}\mathbb{E}[P_2] = \frac{3}{\pi H_0^2}\Sigma^2$$
> In the noiseless limit, cosmic variance alone relaxes the 95% bound by $10/k_{10,0.05} \simeq 2.53788$ ($k_{10,0.05} \simeq 3.9403$). Including measurement covariance $\mathbf{C}$ and unknown systematics $\mathbf{x} \neq 0$, solving $T(u^\ast) = \hat{\mathbf{p}}_2'(\mathbf{C} + \mathbf{I}_{10} u^\ast)^{-1}\hat{\mathbf{p}}_2 = r_{10,0.05}$ for the unique root $u^\ast$ gives a valid (conservative) 95% upper bound $\Sigma^2 \le u^\ast$ (Appendix C.2, pp. 26-27), yielding **$h_{70}^2 \overline{\Omega}_{\mathrm{gw}} \le 0.0073$** for $\nu \lesssim 6.00\ \mathrm{nHz}$ ($T = 5.28\ \mathrm{yr}$, Eq. 22, p. 12).

### 5.3 Spatial Covariance Curves (Sect. 6.4)
The astrometric Hellings-Downs (Hellings-Downs-Book-Flanagan) correlation curve is **strictly equivalent** to the VSH powers and carries zero extra information beyond VSH (p. 12). Unlike pulsar timing or VLBI (few thousand sources), Gaia has 1.68M homogeneously weighted quasars so direct VSH fitting is superior, and preliminary tests of the astrometric HD curve on DR4 did not improve the GW limits (pp. 12-13).

## 6. Using It (ADQL)
Retrieving Gaia-CRF4 astrometry and photometry (printed on p. 2, untested):
```sql
-- Untested (from DPACP-309 Sect. 2, p. 2)
SELECT asa.*, crf.*
FROM gaiadr4.all_source_astrometry AS asa
JOIN gaiadr4.gaia_crf4 AS crf
USING (source_id)
WHERE crf.in_crf4 = 'true'
```
```sql
-- Untested (from DPACP-309 Sect. 2, p. 2)
SELECT asp.*
FROM gaiadr4.all_source_photometry AS asp
JOIN gaiadr4.gaia_crf4 AS crf
USING (source_id)
WHERE crf.in_crf4 = 'true'
```

## 7. Caveats and Known Limitations
- **Do not split on `pseudocolor` ($\hat{\nu}_{\mathrm{eff}}$):** Because `pseudocolor` is co-estimated with proper motions in AGIS, splitting quasars on `pseudocolor` creates an artificial glide dependence; always use photometric `nu_eff_used_in_astrometry` ($\tilde{\nu}_{\mathrm{eff}}$) (pp. 6-7).
- **Do not clip on zero-centred proper-motion norms:** Filtering on $Y_i < p$ instead of fit-centred residuals $X_i < \kappa X_{0.5}$ biases the glide strongly toward zero even at $p = 3$ (Appendix A, p. 21).
- **2.1$\sigma$ amplitude tension with EDR3:** The DR4 glide ($5.83 \pm 0.14\ \mu\mathrm{as\ yr}^{-1}$) is $2.1\sigma$ larger than EDR3 ($5.05 \pm 0.35\ \mu\mathrm{as\ yr}^{-1}$) and above simple Galactic potential predictions; residual systematics in EDR3 (and possibly DR4) require further scrutiny (p. 7, p. 13).
- **Toroidal systematic excess:** $C_2^T > C_2^S$ persists from DR3, confirming that quadrupole powers are still dominated by proper-motion systematics (p. 11).
- **Lower GW frequency bound $\nu_1$:** Left unspecified because the distant-source approximation ($P_{\mathrm{gw}} \ll t_{\mathrm{lb}}$) breaks down gradually at ultra-low frequencies where the source term enters (p. 25).

## 8. Thesis Angle
- **Systematics floor benchmark:** Establishes the ultimate global proper-motion floor of DR4 ($0.14\ \mu\mathrm{as\ yr}^{-1}$ dipole precision, $0.2$-$1.5\ \mu\mathrm{as}^2\ \mathrm{yr}^{-2}$ higher-order VSH powers) and gives exact ADQL joins for `gaiadr4.gaia_crf4` + `all_source_astrometry` if you need local quasar control samples around target stars.
- **Methodological discipline:** Two concrete warnings for any astrometric thesis: (1) never test for systematics by binning on a jointly fitted AGIS parameter like `pseudocolor`; (2) never clip outliers relative to zero when searching for a subtle net signal (always clip relative to the fitted model).

## Points to remember
- Gaia-CRF4 has 2 827 696 quasars (`all_source_astrometry` with `astro_pipeline=3`, `quality_flag=0`, `astrometric_params_solved=95`, `in_crf4='true'`), with 14 510 near the Galactic plane ($\lvert\sin b\rvert < 0.1$, vs 293 in DR3).
- Cutting at $G^\ast \le 20.5$ removes 40.68% of sources (1.15M) but only ~3% of statistical weight, leaving 1 677 317 quasars with median $\sigma_{\mu_{\alpha\ast}} = 164.02$, $\sigma_{\mu_\delta} = 149.88\ \mu\mathrm{as\ yr}^{-1}$ ($>2\times$ better than DR3).
- Solar System acceleration is detected at $40\sigma$ ($l_{\max} = 10$, 300k bootstraps): $\lvert\mathbf{g}\rvert = 5.83 \pm 0.14\ \mu\mathrm{as\ yr}^{-1}$, $\lvert\mathbf{a}\rvert = (2.69 \pm 0.06)\times 10^{-10}\ \mathrm{m\ s}^{-2}$ towards $(l, b) = (358.2^\circ \pm 1.7^\circ, -3.2^\circ \pm 1.9^\circ)$.
- The glide is visible directly in unweighted sample means ($+0.11, -2.65\ \mu\mathrm{as\ yr}^{-1}$ vs expected $0, -2.53\ \mu\mathrm{as\ yr}^{-1}$) and smoothed 1D medians of $\mu_{\alpha\ast}$ vs $\alpha$ and $\mu_\delta$ vs $\delta$.
- DR4's glide amplitude is $2.1\sigma$ larger than EDR3 ($5.05 \pm 0.35\ \mu\mathrm{as\ yr}^{-1}$), close to ICRF3, and slightly tilted toward the LMC/SMC.
- Never split on `pseudocolor` (co-estimated in AGIS) or clip on zero-centred $Y_i < p$ (biases $\lvert\mathbf{g}\rvert$ down by $0.5\ \mu\mathrm{as\ yr}^{-1}$ even at $p=3$).
- Cosmological proper motion ($\lvert\mathbf{c}\rvert = 78.01\ \mu\mathrm{as\ yr}^{-1}\ \mathrm{Mpc}$) is undetected in DR4 (Cosmicflows-4 & HECATEv2) due to extended galaxy structure ($>90\%$ `sea_env_flag != 0`) and peculiar velocities, and does not bias the glide ($\lvert\rho_{\max}\rvert \le 0.02$).
- Higher-degree VSH powers ($l \ge 2$) fell $>10\times$ since DR3 to $0.2$-$1.5\ \mu\mathrm{as}^2\ \mathrm{yr}^{-2}$, with $C_2^T > C_2^S$ still indicating systematics.
- Proper motions only sense the sine GW component weighted by $R(\nu) = d^2(\pi\nu T)$ ($T = 5.28\ \mathrm{yr}$, $\nu \lesssim 6.00\ \mathrm{nHz}$); 95% upper limits are $h_{70}^2 \overline{\Omega}_{\mathrm{gw}}^s \le 0.0028$ (single GW) and $h_{70}^2 \overline{\Omega}_{\mathrm{gw}} \le 0.0073$ (SGWB, including cosmic variance), while a small finite ensemble (case B) yields no upper bound.
- The astrometric Hellings-Downs curve contains strictly no information beyond VSH powers and did not improve DR4 GW bounds.

## Questions to check yourself
1. Why did DPACP-309 drop the 1.15 million Gaia-CRF4 quasars fainter than $G^\ast = 20.5$, and how much statistical weight was lost?
2. Why does splitting Gaia-CRF4 by `pseudocolor` ($\hat{\nu}_{\mathrm{eff}}$) produce a spurious trend in the glide whereas splitting by `nu_eff_used_in_astrometry` ($\tilde{\nu}_{\mathrm{eff}}$) does not?
3. What happens if you clip quasar outliers using a zero-centred proper-motion cut $Y_i < 3$ instead of a fit-centred residual cut $X_i < 3 X_{0.5}$?
4. How does the Gaia DR4 Solar System acceleration compare to Gaia EDR3, ICRF3, and simple Milky Way potential models?
5. Why is the cosmological proper motion (CPM) not biasing the Solar System acceleration measurement even though both are dipoles on the sky?
6. Why did HECATEv2 give smaller formal CPM uncertainties than Cosmicflows-4 despite having nearly half as many galaxies?
7. Why can quasar proper motions not place an upper limit on the energy density of a small number of superposed GWs (case B), yet can constrain an isotropic SGWB (case C)?
8. Why does the SGWB bound ($0.0073$) constrain the total $\overline{\Omega}_{\mathrm{gw}}$ while the single-GW bound ($0.0028$) only constrains the partial $\overline{\Omega}_{\mathrm{gw}}^s$, and what role does cosmic variance play?
9. Why did DPACP-309 choose direct VSH fitting over the astrometric Hellings-Downs correlation curve?

> [!example]- Answers
> 1. Quasars with $G^\ast > 20.5$ suffer larger astrometric systematics and deviate in $g_X, g_Y, g_Z$ (Fig. 4), yet contribute only ~3% of total proper-motion statistical weight despite being 40.68% of the sample (p. 5).
> 2. `pseudocolor` is solved jointly with proper motions inside AGIS, creating statistical correlations that induce selection bias when binning on it; `nu_eff_used_in_astrometry` comes from photometry and is independent of astrometry (pp. 6-7).
> 3. Clipping on $Y_i < 3$ removes only 3% of sources but biases the glide amplitude down from $5.814$ to $5.314\ \mu\mathrm{as\ yr}^{-1}$ because it preferentially removes sources aligned with the true glide (Table A.2, p. 21).
> 4. Direction agrees well with EDR3 (slightly tilted toward negative $Y, Z$ / LMC-SMC), but the amplitude ($5.83 \pm 0.14\ \mu\mathrm{as\ yr}^{-1}$) is $2.1\sigma$ larger than EDR3 ($5.05 \pm 0.35\ \mu\mathrm{as\ yr}^{-1}$), close to ICRF3, and significantly higher than simple Galactic potential expectations (p. 7).
> 5. CPM scales as $D^{-1}$ (negligible for distant quasars) and $\mathbf{c}$ is nearly orthogonal to $\mathbf{g}$ ($84.83^\circ$); in simultaneous fits $\lvert\rho_{\max}\rvert \le 0.02$ and $\mathbf{g}$ shifts by $< 0.003\ \mu\mathrm{as\ yr}^{-1}$ (p. 8, p. 10).
> 6. Because CPM weight scales as $D^{-2}$, 80% of statistical weight sits in galaxies within $D \le 20\ \mathrm{Mpc}$, and HECATEv2 contains 245 such nearby galaxies versus only 60 in Cosmicflows-4 (p. 10).
> 7. For a few GWs, proper-motion vector fields add linearly and can cancel while energy densities add quadratically. For an isotropic SGWB ($N \to \infty$), the central limit theorem makes the 10 quadrupole coefficients $\mathcal{N}(0, \Sigma^2)$ draws whose variance $\Sigma^2$ is directly proportional to $\overline{\Omega}_{\mathrm{gw}}$ (p. 12, pp. 24-25).
> 8. For a single GW, proper motions only sense the sine component $h_s$ (not $h_c$). For an SGWB, random phases equalize sine and cosine power ($h_s^2 = h^2/2$), constraining total $\overline{\Omega}_{\mathrm{gw}}$; cosmic variance ($\chi_{10}^2$ distribution of one Universe's realisation) relaxes the 95% bound by a factor $10/k_{10,0.05} \simeq 2.54$ even without measurement noise (p. 25).
> 9. The astrometric HD curve is strictly derived from VSH powers with no extra information; Gaia's 1.68M homogeneously weighted quasars allow direct VSH fitting, and preliminary HD tests on DR4 did not improve the GW limits (pp. 12-13).

## Linked References
- [[Solar System acceleration glide, cosmological proper motion, and GW bounds in Gaia-CRF4]]
- [[Gaia-CRF4, quasars fix the spin and ICRF3 radio sources fix the orientation of the Gaia frame]]
- [[03_Astrometric_Processing_AGIS]]
- [[DPACP-297_Content_and_Properties]]
- [[Gaia_DR4_MOC]]
