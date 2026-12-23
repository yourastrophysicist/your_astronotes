---
layout: "default"
title: "DPACP-267 Second Gaia Catalogue of Variable AGN"
---
# DPACP-267 Second Gaia Catalogue of Variable AGN

## Metadata
- Authors: M. I. Carnerero, C. M. Raiteri, E. Distefano, L. Rimoldini, M. Audard, C. Chaudet, N. Chornay, B. Holl, G. Jevardat de Fombelle, N. Mowlavi, K. Nienartowicz, P. Gavras, P. Garcia-Lario, D. W. Evans, M. Riello, and L. Eyer.
- Title as printed: "Gaia Data Release 4: The second Gaia catalogue of variable active galactic nuclei".
- Journal: A&A, Gaia DR4 special issue, manuscript no. output.
- Status as printed: A&A proofs, dated 26 November 2026.
- PDF: DR4-DPACP-267_second_gaia_catalogue_of_variable_AGN.pdf
- Documentation chapter: [[10_Variability_Processing]]

> **Source check (2026-12-02, pass 2).** Read in full: Abstract, Sect. 1-8, Appendix A, and Appendix B (p. 1-20). All numbers, equations, column names, and table entries are taken directly from the PDF.

## Executive Summary
Using Gaia DR4 data alone over the 66-month baseline (July 2014 to January 2020), the Specific Object Study module for active galactic nuclei (SOS-AGN) builds the second Gaia catalogue of variable AGNs (`vari_agn`, named GLEAN2), containing 1,966,371 sources (more than double DR3 GLEAN's 872,228; p. 1-2). Starting from 8,684,226 candidates from the upstream supervised variability classifier ([[DPACP-258_Supervised_Classification_of_Variable_Sources]]), a purity-driven filter chain guided by a preliminary [[Gaia-CRF4, quasars fix the spin and ICRF3 radio sources fix the orientation of the Gaia frame\|Gaia-CRF4]] sample (1,888,148 sources; 1,888,146 in Table 1) achieves ~89% completeness relative to variable Gaia-CRF4 AGNs and ~90% purity (bounded between 84% and 96%; p. 8, 14). Within GLEAN2, 317,494 sources (CANOE2) are not in Gaia-CRF4, and 71,686 are new candidates absent from major external AGN catalogues, mostly at $G \ge 20$ mag. For every source, `vari_agn` publishes four mandatory variability metrics (plus `structure_function_index_scatter`) and 20 additional variability features for machine learning, while `qso_candidates` publishes `vari_agn_membership_score`.

## 1. Introduction and Context
[[AGN and supermassive black holes\|Active galactic nuclei]] are powered by accretion onto supermassive black holes ($10^6$ to $10^{10}\,M_\odot$) and are the brightest persistent extragalactic sources (p. 1). Large AGN compilations exist from optical spectroscopy (SDSS, DESI, LAMOST), infrared selection (WISE, unWISE, QZO with ZTF variability), X-ray surveys (eROSITA eRASS1 and eRASS:3), and multi-catalogue syntheses (MILLIQUAS, LQAC6, Gaia-CRF4).

Gaia DR4 covers 66 months (July 2014 to January 2020) with epoch photometry in $G$, $G_{\mathrm{BP}}$, and $G_{\mathrm{RP}}$, astrometry, low-resolution XP spectra, and RVS radial velocities (p. 2). Whereas DR3 GLEAN (Carnerero et al. 2023, Paper I) identified 872,228 variable AGNs (> 21,735 new), DR4 GLEAN2 uses the longer baseline, stricter epoch sampling, updated outlier removal, and no colour cuts to build a cleaner, deeper catalogue solely from Gaia data.

## 2. The AGN Variability Module (SOS-AGN)
SOS-AGN sits inside the [[Gaia DR4 variability pipeline, general detection, supervised classification and specific object studies\|Gaia DR4 variability pipeline]] downstream of General Variability Detection (GVD, selecting sources with variability probability $\ge 0.5$; [[DPACP-244_General_Variability_Detection]]) and supervised variability classification ([[DPACP-258_Supervised_Classification_of_Variable_Sources]]), whose training set for AGNs combines Gaia-CRF3 with blazars to preserve strongly variable jet-dominated sources (p. 2).

Two key preprocessing changes distinguish DR4 SOS-AGN from DR3:
1. **Epoch sampling threshold.** Gaia often observes the same source multiple times within 24 hours. DR3 required $\ge 20$ field-of-view (FoV) transits; DR4 requires $\ge 20$ distinct observing epochs (24-hour Julian days) in the $G$ band, ensuring long-term baseline coverage for month-scale AGN variability of tenths of a magnitude (Fig. 1, p. 2).
2. **Outlier removal (`ROFABO`).** The `RemoveOutliersFaintAndBrightOperator` (`ROFABO`) was added to eliminate all transits with photometric uncertainty $> 0.5$ mag in $G$ and $> 1$ mag in $G_{\mathrm{BP}}$ and $G_{\mathrm{RP}}$ (p. 3).

Any source for which one of the four mandatory `vari_agn` parameters cannot be computed is excluded.

### 2.1 `fractional_variability_g`
The first mandatory metric is an outlier-resistant version of the fractional flux variability (Vaughan et al. 2003), replacing mean and standard deviation with the median and scaled median absolute deviation (MAD; p. 2-3). Converting magnitudes via $F = 10^{-0.4(G - ZP_G)}$ with preliminary Vega zero point $ZP_G \simeq 25.6237$ (final DR4 value $25.6273$, [[Gaia DR4 G, BP and RP passbands v3.5, zero points and the archive magnitude offsets\|passbands v3.5]], negligible impact):
$$\mathrm{fractional\_variability\_g} = \frac{\sqrt{\mathrm{MAD}^2(F) - \langle \sigma_F^2 \rangle}}{\tilde{F}}$$
where $\tilde{F} = 10^{-0.4(\tilde{G} - ZP_G)}$ (with $\tilde{G}$ equal to `median_mag_g_fov` in `vari_summary`), $\langle \sigma_F^2 \rangle$ is the mean squared flux uncertainty, and $\mathrm{MAD} = 1.4826 \times \mathrm{median}\lvert F_i - \tilde{F}\rvert$.

> [!math]- Derivation: Noise-subtracted fractional flux variability
> The classical excess variance (Vaughan et al. 2003) estimates intrinsic flux variance by subtracting the mean squared measurement error from the sample variance $S^2$:
> $$\sigma_{\mathrm{XS}}^2 = S^2 - \langle \sigma_F^2 \rangle, \qquad F_{\mathrm{var}} = \frac{\sqrt{\sigma_{\mathrm{XS}}^2}}{\bar{F}}$$
> For a Gaussian flux distribution $F \sim \mathcal{N}(\mu, \sigma^2)$, the median absolute deviation satisfies $\mathrm{median}\lvert F - \mu\rvert = \Phi^{-1}(0.75)\,\sigma \approx 0.67449\,\sigma$ (my step). Multiplying by $1/0.67449 \approx 1.4826$ yields an asymptotically unbiased estimator of $\sigma$ that resists single-epoch photometric glitches. Substituting $\mathrm{MAD}(F)$ for $S$ and $\tilde{F}$ for $\bar{F}$ gives Eq. (1). Whenever $\mathrm{MAD}^2(F) \le \langle \sigma_F^2 \rangle$, the square root is undefined and the source fails the mandatory parameter check (my step).

### 2.2 `structure_function_index`
The [[Structure function and correlation function\|structure function]] (Simonetti et al. 1985) measures mean squared magnitude difference as a function of time lag $\tau$ (p. 3):
$$\mathrm{SF}_{\mathrm{sim}}(\tau) = \langle [\mathrm{mag}(t) - \mathrm{mag}(t + \tau)]^2 \rangle$$
In $\log(\mathrm{SF}_{\mathrm{sim}})$ vs $\log(\tau)$, AGNs show a short-lag noise plateau, a steep rising power law (slope $> 0.25$), and a long-lag saturation plateau marking the characteristic timescale.

Unlike DR3 (which averaged four SF implementations), DR4 uses a single procedure:
1. Remove transits with $\sigma_G > 0.2$ mag.
2. Bin pairs in irregular logarithmic $\tau$ bins with edges chosen a priori so each bin contains a comparable number of pairs despite Gaia's irregular scanning law.
3. Fit a single least-squares straight line in $\log(\mathrm{SF}_{\mathrm{sim}})$ vs $\log(\tau)$ over $1 \le \log(\tau/\mathrm{d}) \le \log(\tau_{\max})$, where $\log\tau = 1$ ($\tau = 10$ d) marks the exit from the noise plateau and $\tau_{\max}$ is the lag where $\mathrm{SF}_{\mathrm{sim}}$ peaks.
The fitted slope is `structure_function_index` and its uncertainty is `structure_function_index_scatter`.

![gdr4 p267 lc structure function](../../../assets/images/gdr4_p267_lc_structure_function.png)
*Fig. 2 of DPACP-267, p. 3. Representative variable AGN G-band light curve (top, Gaia DR4 385000868503296) and its log-log structure function $\mathrm{SF}_{\mathrm{sim}}$ using irregular logarithmic lag binning (bottom). The red dashed line is the single least-squares fit (slope 0.70) over $1 \le \log\tau \le \log\tau_{\max}$.*

### 2.3 `qso_variability` and `non_qso_variability`
These two metrics adapt the Butler & Bloom (2011) [[AGN variability in Gaia DR4, structure functions, damped random walk metrics and GLEAN2\|damped random walk (DRW)]] structure-function framework to Gaia $G$ photometry (p. 3-4). Using ~1.5 million Gaia-CRF3 AGNs with $\ge 20$ DR4 epochs grouped in five $G$-magnitude bins, the authors fit mean structure functions with:
$$\mathrm{SF}_{\mathrm{BB}}(\tau) = \eta^2 + \sigma^2 \left[1 - \exp(-\tau/\tau_0)\right], \qquad \tau_0 = 1000\;\mathrm{d}$$
where $\eta^2$ is the photometric noise variance and $\sigma^2$ is the intrinsic DRW variance. Both parameters are then modelled as quadratics in $(\langle G \rangle - 19)$ (Eqs. 4-5, Fig. 4, p. 3-4):
$$\log \sigma^2 = a_0 + a_1(\langle G \rangle - 19) + a_2(\langle G \rangle - 19)^2$$
$$\log \eta^2 = b_0 + b_1(\langle G \rangle - 19) + b_2(\langle G \rangle - 19)^2$$

> [!math]- Derivation: From the DRW structure function to QSO and non-QSO metrics
> For a stationary Gaussian process with lag covariance $C_{ij}^{\mathrm{QSO}} = \frac{1}{2}\sigma^2 \exp(-\lvert t_i - t_j\rvert/\tau_0)$ and diagonal noise $N_{ij} = (\sigma_i^2 + \frac{1}{2}\eta^2)\delta_{ij}$ (my step, following Butler & Bloom 2011), the structure function is $\mathrm{SF}(\tau) = 2[C(0) - C(\tau)] + \eta^2 = \eta^2 + \sigma^2[1 - \exp(-\tau/\tau_0)]$, which is Eq. (3).
>
> Given a source's observation epochs $\{t_i\}$ and mean magnitude $\langle G \rangle$, Eqs. (4)-(5) fix the expected covariance matrix $\mathbf{C}$ without free per-source parameters. Inverting $\mathbf{C}$ yields the QSO-model weighted mean magnitude and the model $\chi^2_{\mathrm{QSO}}$ statistic. Combining $\chi^2_{\mathrm{QSO}}$, the observed photometric variance, and $\mathrm{Tr}(\mathbf{C}^{-1})$ produces the two Butler & Bloom likelihood-ratio statistics whose base-10 logarithms are published as `qso_variability` (goodness of fit to the DRW template) and `non_qso_variability` (excess variability relative to a constant-flux white-noise null hypothesis; p. 4).

![gdr4 p267 mean sf drw](../../../assets/images/gdr4_p267_mean_sf_drw.png)
*Fig. 3 of DPACP-267, p. 4. Average structure functions $\mathrm{SF}_{\mathrm{BB}}(\tau)$ in five $G$ magnitude bins from ~1.5 million Gaia-CRF3 AGNs ($\ge 20$ DR4 epochs), with DRW model fits (dashed curves, fixed $\tau_0 = 1000$ d).*

### 2.4 `vari_agn_membership_score`
Published exclusively in `qso_candidates` (not `vari_agn`), `vari_agn_membership_score` maps a Mahalanobis distance in variability-feature space (`qso_variability`, `non_qso_variability`, `structure_function_index`, `fractional_variability_g`, and `abbe_mag_g_fov`) onto $[0, 1]$ (note: the text says "four-dimensional feature space" while listing those five features; p. 4).

The Abbe value in `vari_summary` is printed in Eq. (6) as:
$$\mathrm{abbe\_mag\_g\_fov} = \frac{\sum_{i=1}^{N-1} (G_{i+1} - G_i)^2}{2 \sum_{i=1}^{N} (G_i - \bar{G})^2}$$
(Note: the paper's Eq. (6) omits the exponent 2 in the denominator by typo, printing $2\sum(G_i - \bar{G})$, check p. 4; standard von Neumann / Abbe definition uses $(G_i - \bar{G})^2$.) Smoothly varying light curves (like AGNs) have small Abbe values ($< 0.9$), while uncorrelated noise sits near 1.

From the feature vector $\mathbf{x}$, reference mean $\mathbf{m}$, and covariance matrix $\mathbf{C}$:
$$D^2 = (\mathbf{x} - \mathbf{m})^T \mathbf{C}^{-1} (\mathbf{x} - \mathbf{m}), \qquad \mathrm{vari\_agn\_membership\_score} = \exp\!\left(-\frac{D^2}{2\rho^2}\right)$$
with $\rho = 2.7$ so that $> 90\%$ of Gaia-CRF3 sources score $> 0.5$ (Fig. 5, p. 4-5). To avoid penalising extreme jet-dominated blazars, the score is computed separately against (1) Gaia-CRF3 and (2) BZCAT5 blazars with `range_mag_g_fov > 1.8`, taking the maximum of the two. Validation against ~1 million DR3 galaxies, ~178,000 RR Lyrae, and 11,500 Cepheids confirms strong separation (Fig. 5, p. 5).

## 3. Selection Procedure
Starting from 8,684,226 supervised-classification AGN candidates, SOS-AGN applies a sequential chain of cuts calibrated against a preliminary Gaia-CRF4 reference sample of 1,888,148 bona fide AGNs (the final Gaia-CRF4 contains 2,827,696 AGNs; footnote 5, p. 4). Unlike DR3, colour-index cuts were dropped because they removed very few contaminants while risking the exclusion of [[DPACP-221_Time_Delays_in_Lensed_Quasars\|gravitationally lensed quasar]] images (p. 5).

| Step | Criterion (exact column expression) | SOS-AGN remaining | Gaia-CRF4 remaining | Purpose |
| --- | --- | ---: | ---: | --- |
| 0 | Upstream supervised classifier AGN candidates | 8,684,226 | 1,888,148 | Initial variable AGN input |
| 1 | $\ge 20$ distinct $G$ epochs and defined mandatory metrics / score | 5,815,129 | 1,777,517 | Reliable long-term variability sampling |
| 2 | `probability > 0.98` (classifier) | 2,417,934 | 1,771,468 | High-confidence AGN classification |
| 3 | `structure_function_index > 0.25` | 2,170,103 | 1,700,978 | Reject white-noise / non-AGN variability (~5% CRF4 loss) |
| 4 | Butler & Bloom polygon (5 linear inequalities, see below) | 2,141,344 | 1,694,993 | Isolate DRW-like QSO variability |
| 5 | `abbe_mag_g_fov < 0.9`, `ruwe < 1.3`, `ruwe < -0.6 * abbe_mag_g_fov + 1.6` | 2,079,893 | 1,689,800 | Reject passive galaxies with scan-angle variability |
| 6 | `numdensity100asec < 0.007` $\mathrm{arcsec}^{-2}$ | 1,973,028 | 1,649,332 | Remove Galactic plane and Magellanic Cloud crowding |
| 7 | `phot_g_corr_ipd > -0.7` (`spurious_signal`) | 1,969,110 | 1,648,882 | Remove scan-angle spurious variability |
| 8 | `\|(parallax + 0.046)/parallax_error\| < 5` and `pm_chi < 5` | 1,966,437 | 1,648,882 | Reject foreground Galactic stars (2,594 cut by `pm_chi`) |
| 9 | Cross-SOS overlap removal (66 contaminants, 5 in CRF4) | 1,966,371 | 1,648,877 | Final `vari_agn` catalogue (GLEAN2) |

*Table built from Sect. 3.1-3.7 and Fig. A.1 (p. 4-6, 16).*

![gdr4 p267 filter sequence](../../../assets/images/gdr4_p267_filter_sequence.png)
*Fig. A.1 of DPACP-267, p. 16. Filter sequence from the 8,684,226 upstream candidates to the 1,966,371 GLEAN2 sources (left, red) alongside the guiding Gaia-CRF4 reference sample (right, blue).*

### Key filter details (Sect. 3.1-3.7)
- **Butler & Bloom polygon (Sect. 3.3, Fig. 7, p. 5):** keeps `-0.9 < qso_variability < 0.8`, `non_qso_variability > -0.05`, `non_qso_variability > -0.7 * qso_variability - 0.33`, and `non_qso_variability > 0.5 * qso_variability`.
- **Abbe and RUWE (Sect. 3.4, Fig. 8, p. 5-6):** combines smooth variability (`abbe_mag_g_fov < 0.9`) with point-source astrometry ([[Gaia DR4 ruwe is a rescaled unit weight error, and why it differs from DR3 ruwe\|RUWE]] $< 1.3$ and diagonal cut `ruwe < -0.6 * abbe_mag_g_fov + 1.6`). Extended passive galaxies exhibit both elevated `ruwe` and scan-angle-induced photometric scatter (higher Abbe), so this diagonal boundary removes them cleanly.
- **Scan-angle correlation (Sect. 3.6, Fig. 9, p. 6):** uses `phot_g_corr_ipd > -0.7` from `spurious_signal` ([[Scan-angle spurious variability in Gaia light curves and the IPD and flux-excess correlations\|IPD and flux-excess correlations]]; [[Scan-angle spurious variability signals in Gaia DR4 and the spurious_signal table\|spurious_signal table]]).
- **Astrometric zero-parallax and zero-proper-motion filter (Sect. 3.7, Eq. 9, Fig. 10, p. 6-7):** applies the [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias\|DR4 global parallax zero point]] of $-0.046$ mas (`|(parallax + 0.046)/parallax_error| < 5`) and requires the correlated bivariate normal proper-motion statistic:
$$\mathrm{pm\_chi} = \sqrt{\frac{\alpha^2 + \beta^2 - 2\alpha\beta\gamma}{1 - \gamma^2}} < 5$$
where $\alpha = \mathrm{pmra}/\mathrm{pmra\_error}$, $\beta = \mathrm{pmdec}/\mathrm{pmdec\_error}$, and $\gamma = \mathrm{pmra\_pmdec\_corr}$.

> [!math]- Derivation: Correlated proper-motion $\chi$ statistic
> Under the extragalactic null hypothesis $\boldsymbol{\mu} = (0, 0)^T$, the observed proper motion vector $(\mu_{\alpha\ast}, \mu_\delta)^T$ has covariance matrix
> $$\boldsymbol{\Sigma} = \begin{pmatrix} \sigma_{\alpha*}^2 & \gamma\,\sigma_{\alpha*}\sigma_\delta \\ \gamma\,\sigma_{\alpha*}\sigma_\delta & \sigma_\delta^2 \end{pmatrix}$$
> Inverting this $2 \times 2$ matrix gives (my step):
> $$\boldsymbol{\Sigma}^{-1} = \frac{1}{1 - \gamma^2}\begin{pmatrix} \sigma_{\alpha*}^{-2} & -\gamma(\sigma_{\alpha*}\sigma_\delta)^{-1} \\ -\gamma(\sigma_{\alpha*}\sigma_\delta)^{-1} & \sigma_\delta^{-2} \end{pmatrix}$$
> Evaluating the quadratic form $\chi^2 = \boldsymbol{\mu}^T \boldsymbol{\Sigma}^{-1} \boldsymbol{\mu}$ in terms of the normalised components $\alpha = \mu_{\alpha\ast}/\sigma_{\alpha\ast}$ and $\beta = \mu_\delta/\sigma_\delta$ yields $\chi^2 = (\alpha^2 + \beta^2 - 2\alpha\beta\gamma)/(1 - \gamma^2)$. Taking the square root gives Eq. (9). Ignoring the correlation $\gamma$ would misestimate significance along tilted Gaia scanning axes.

![gdr4 p267 bb metric plane](../../../assets/images/gdr4_p267_bb_metric_plane.png)
*Fig. 7 of DPACP-267, p. 5. `non_qso_variability` vs `qso_variability` for SOS-AGN candidates (red) and Gaia-CRF4 (blue), showing the five linear cuts that reject non-AGN contaminants.*

![gdr4 p267 ruwe abbe](../../../assets/images/gdr4_p267_ruwe_abbe.png)
*Fig. 8 of DPACP-267, p. 6. `ruwe` vs `abbe_mag_g_fov` for SOS-AGN candidates (red) and Gaia-CRF4 (blue). The vertical, horizontal, and diagonal lines isolate point-like smoothly variable AGNs from extended passive galaxies.*

### Naming and DR3 Overlap
The 1,966,371 sources in `vari_agn` are named **GLEAN2** (Gaia variabLE AgN 2). The 317,494 GLEAN2 sources outside Gaia-CRF4 are named **CANOE2** (CANdidates tO Explore 2). Cross-matching DR3 GLEAN and DR4 GLEAN2 yields 845,942 sources in common; most of the ~26,286 DR3 GLEAN sources absent from GLEAN2 failed the stricter 20-epoch sampling requirement (p. 6).

## 4. Completeness
Using GVD (variability probability $> 0.5$), 1,850,383 of the 1,888,146 Gaia-CRF4 sources (~98%) are classified as variable, setting the ceiling for any variability-based AGN selection (p. 7).

### 4.1 Comparison with SDSS DR16Q v4
In the DR3 test footprint ($+10^\circ < \delta < +50^\circ$, $130^\circ < \alpha < 220^\circ$), SDSS DR16Q v4 contains 224,752 quasars, of which 160,464 match Gaia DR4 within 1.5 arcsec (~29% undetected by Gaia). Scaling by the 0.98 GVD variability fraction predicts 157,255 expected variable SDSS quasars. GLEAN2 contains 207,328 sources in this area, 118,281 matching SDSS DR16Q (raw recovery $118{,}281/157{,}255 = 75\%$; normalised by the $32/29$ excess-to-undetected ratio gives ~83% overall completeness). The 89,047 GLEAN2 sources absent from SDSS DR16Q include 12,176 CANOE2 sources and 1,378 New Candidates (p. 7).

### 4.2 Comparison with 22 External AGN Catalogues
Cross-matching the initial GVD/classifier input against 22 AGN catalogues with $> 10{,}000$ sources gives an average filter survival fraction ($N_{\mathrm{match,GLEAN2}} / N_{\mathrm{match,ini}}$) of **~83%** (up from ~65% in DR3 GLEAN; Table 1, p. 7-8). Selected entries from Table 1:

| Catalogue | $N_{\mathrm{cat}}$ | $N_{\mathrm{match,ini}}$ | $N_{\mathrm{match,GLEAN2}}$ | Survival Ratio | $N_{\mathrm{match,CANOE2}}$ |
| --- | ---: | ---: | ---: | ---: | ---: |
| WISE C75 | 20,907,127 | 1,562,312 | 1,231,863 | 0.79 | 75,066 |
| QZO | 4,849,574 | 1,453,372 | 1,135,205 | 0.78 | 110,545 |
| WISE R90 | 4,543,530 | 1,204,866 | 1,001,506 | 0.83 | 39,953 |
| Gaia-unWISE | 2,734,464 | 2,232,644 | 1,757,112 | 0.79 | 153,107 |
| LQAC6 | 2,073,099 | 1,666,937 | 1,431,341 | 0.86 | 17,971 |
| Gaia-CRF4 | 1,888,146 | 1,852,425 | 1,648,877 | 0.89 | 0 |
| DESI DR1 (QSO) | 1,772,694 | 737,990 | 457,516 | 0.62 | 42,608 |
| Quaia | 1,295,502 | 1,284,993 | 1,216,940 | 0.95 | 13,815 |
| MILLIQUAS | 1,021,800 | 610,958 | 491,943 | 0.81 | 22,136 |
| eROSITA (eRASS:3) | 930,532 | 471,423 | 367,205 | 0.78 | 39,878 |
| SDSS DR16Q v4 | 750,414 | 472,280 | 380,858 | 0.81 | 16,451 |
| SDSS DR20Q | 243,257 | 216,812 | 187,147 | 0.86 | 9,454 |
| LAMOST5 | 52,453 | 43,702 | 42,607 | 0.97 | 135 |
| OCARS | 13,589 | 7,807 | 5,222 | 0.67 | 180 |

### 4.3 Completeness vs Brightness
Relative to variable Gaia-CRF4 sources (overall 89%), completeness is 0.15 at $G > 21$, jumps to ~0.71 at $G = 20.5$-21, stays $> 0.90$ across $G = 17.5$-20.5 (peaking at ~0.95 at $G = 18.5$-19), and then drops at the bright end for $G < 17.5$ down to 0.35 at $G = 14$-14.5 (Fig. 11, p. 7-8). Bright AGNs (especially blazars) depart from the bulk quasar Butler & Bloom DRW region. Unlike DR3 GLEAN (which manually re-injected bright known AGNs so their light curves would be published, giving 3,463 or 0.40% at $G < 17$), DR4 publishes epoch photometry for all sources, so no manual re-injection was performed (2,967 or 0.15% at $G < 17$).

![gdr4 p267 completeness vs g](../../../assets/images/gdr4_p267_completeness_vs_g.png)
*Fig. 11 of DPACP-267, p. 8. Completeness of GLEAN2 relative to variable Gaia-CRF4 sources as a function of $G$ magnitude. Peak completeness (~95%) sits at $G = 18.5$-19, with a bright-end drop caused by the Butler & Bloom DRW cuts.*

## 5. Purity
- **Conservative lower limit (84%):** fraction of GLEAN2 already in Gaia-CRF4 ($1{,}648{,}877 / 1{,}966{,}371 = 83.9\%$, assuming all CANOE2 sources were contaminants; p. 8).
- **Upper estimate (~96%):** among the 317,494 CANOE2 sources, 245,808 match at least one external AGN catalogue in Table 1 or BZCAT5, leaving **71,686 New Candidates** (4,810 of which were already new candidates in DR3 Paper I). Treating multi-method external matches as confirmed AGNs limits potential contamination to ~4%.
- **Adopted headline purity:** **~90%** (p. 14).

## 6. Sample Properties (Gaia DR4 Data)
1. **Magnitude distribution (Sect. 6.1, Fig. 12, p. 8-9):** Gaia-CRF4 peaks at $G = 20.5$, GLEAN2 at $G = 20.6$, and CANOE2 and New Candidates both at $G = 20.7$. About 89% of CANOE2 and 85% of New Candidates are fainter than $G = 20$, showing that variability selection extends into the faintest Gaia regime.
2. **Gaia colours (Sect. 6.2, Figs. 13-14, p. 9):** Using `median_mag_bp`, `median_mag_g_fov`, and `median_mag_rp` from `vari_summary`, CANOE2 and New Candidates occupy the same $G_{\mathrm{BP}} - G_{\mathrm{RP}}$ and $(G - G_{\mathrm{RP}})$ vs $(G_{\mathrm{BP}} - G)$ loci as Gaia-CRF4, concentrated near $G \simeq 20.5$-21.
3. **Sky distribution (Sect. 6.3, Fig. 15, p. 9-10):** Galactic Aitoff maps colour-coded by epoch count show the Gaia scanning law imprint, an almost empty Galactic plane, and empty Magellanic Cloud cores. A dense annulus of New Candidates surrounds the Magellanic Clouds, reflecting either residual stellar contamination or genuine AGNs in previously under-explored regions.
4. **Astrometric properties (Sect. 6.4, Fig. 16, p. 9-10):** Proper motion ($\mu_{\alpha\ast}$, $\mu_\delta$) and parallax distributions for GLEAN2, CANOE2, and New Candidates track Gaia-CRF4 closely with no excess tails.
5. **Low-resolution XP spectra (Sect. 6.5, Figs. 17-18, p. 9-11):** Most AGNs are too faint for detailed XP spectroscopy, but bright blazars reveal emission lines when calibrated with `GaiaXPy`. For 4C 71.07 ($z = 2.2130$), the DR4 XP spectrum recovers Ly$\alpha$, OI, CII, SiIV, CIV, CIII], and MgII along with the outflow blueshift measured by Raiteri et al. (2020). For 3C 273 ($z = 0.158339$), it resolves H$\alpha$, H$\beta$, H$\gamma$, H$\delta$, and Fe II in agreement with Steward Observatory spectra.

![gdr4 p267 sky epochs](../../../assets/images/gdr4_p267_sky_epochs.png)
*Fig. 15 of DPACP-267, p. 10. Galactic Aitoff sky maps of GLEAN2 (top), CANOE2 (middle), and New Candidates (bottom) colour-coded by number of $G$-band epochs. Note the empty Galactic plane, the Gaia scanning-law loops, and the annulus of New Candidates around the Magellanic Clouds.*

![gdr4 p267 blazar 4c71 07](../../../assets/images/gdr4_p267_blazar_4c71_07.png)
*Fig. 17 of DPACP-267, p. 11. Top: 66-month DR4 $G$-band light curve of blazar 4C 71.07 ($z = 2.2130$, vertical dashed line marks end of DR3). Bottom: Gaia DR4 XP spectrum (black) vs Raiteri et al. (2020) ground-based spectrum (blue), resolving broad emission lines and their outflow blueshift.*

## 7. Broadband Multi-Wavelength Characterisation
- **Near-infrared (2MASS, Sect. 7.1, Figs. 19-20, p. 10-11):** 3 arcsec cross-match with $S/N > 10$ yields 84,947 counterparts. Most overlap Gaia-CRF4, with a faint blue ($H - K$ low) blob that connects smoothly to the main distribution (unlike an isolated blob in DR3).
- **Mid-infrared (AllWISE and UnWISE, Sect. 7.2, Figs. 21-22, p. 11-12):**
  - AllWISE (3 arcsec, $S/N > 3$ in W1, W2, W3): 1,371,525 matches. Only 546 CANOE2 (~0.4%) have $W2 - W3 < 1$ and 4,166 (~3%) have $W1 - W2 < 0.2$ (some along the WISE blazar strip). New Candidates cluster near $0.4 \lesssim W1 - W2 \lesssim 0.5$ and $2 \lesssim W2 - W3 \lesssim 3.5$.
  - UnWISE (3 arcsec, $S/N > 3$ in W1, W2): 1,889,068 matches. A boundary blob near $W1 - W2 \sim 0.5$, $G - W1 \sim 5.5$ and a tail at $W1 - W2 \sim 0$ toward high $G - W1$ match Salvato et al. (2022) inactive galaxies or mildly obscured AGNs rather than Galactic stars.
- **Radio (Sect. 7.3, Table 2, Figs. 23-27, p. 12-13):** Cross-match within 1.5 arcsec (VLASS `quality flag=0`; FIRST `Sidelobe_Prob` in $[0, 0.05]$):

| Survey | Band (GHz) | Sky Coverage (%) | $N_{\mathrm{cat}}$ | $N_{\mathrm{cross}}$ (GLEAN2) |
| --- | ---: | ---: | ---: | ---: |
| FIRST | 1.4 | 25.6 | 946,432 | 20,955 |
| VLASS | 3.0 | 82 | 3,347,423 | 48,610 |
| NVSS | 1.4 | 82 | 1,773,484 | 18,221 |
| RACS | 0.888 | 83 | 2,297,596 | 24,469 |

  - Compactness $C = F_{\mathrm{total}}/F_{\mathrm{peak}}$: $> 95\%$ (VLASS) and $99\%$ (RACS) have $C \le 2$ (compact cores).
  - Radio spectral index $\alpha_{\mathrm{radio}}$ ($F_\nu \propto \nu^{-\alpha}$ between 1.4 and 3.0 GHz, 25,820 sources): ~55% have flat spectra ($\alpha_{\mathrm{radio}} < 0.5$, typical of blazars; ~23% of BZCAT blazars show steeper $\alpha_{\mathrm{radio}}$ due to non-simultaneous variability bias).
  - Radio loudness $R_L = F_{5\,\mathrm{GHz}}/F_B$ (extrapolating 3 GHz VLASS to 5 GHz and converting reddening-corrected Gaia to Bessell $V, R, B$): almost 98% have $R_L > 10$ (radio-loud).
- **X-ray (eROSITA eRASS:3, Sect. 7.4, Figs. 28-30, p. 13-14):** Western Galactic hemisphere cross-match within 20 arcsec (minimum of the separation distribution) yields 443,682 unique identifications, including 57,202 CANOE2 and 5,405 New Candidates. New Candidates concentrate at $G \gtrsim 19$ and $F_X \lesssim 2 \times 10^{-13}\;\mathrm{erg\,s^{-1}\,cm^{-2}}$, lying in the high X-ray-to-optical flux ratio regime expected for AGNs.

## 8. Archive Table `vari_agn` and the 20 Additional ML Features (Appendix B)
A major DR4 addition is the publication of 20 extra variability features in `vari_agn` alongside the four mandatory parameters and `structure_function_index_scatter` (p. 4, 16-20). All 20 are defined mathematically in Appendix B:

| Column name in `vari_agn` | Formula / definition (Appendix B, p. 16-20) | What it captures |
| --- | --- | --- |
| `beyond1std` | Fraction of magnitudes with $\|x_i - \bar{x}_w\| > 1\sigma$ | Tail weight beyond $1\sigma$ around error-weighted mean |
| `ratio_mid20` | $(F_{60} - F_{40})/(F_{95} - F_5)$ | Central 20% flux concentration |
| `ratio_mid35` | $(F_{67.5} - F_{32.5})/(F_{95} - F_5)$ | Central 35% flux concentration |
| `ratio_mid50` | $(F_{75} - F_{25})/(F_{95} - F_5)$ | Interquartile flux concentration |
| `ratio_mid65` | $(F_{82.5} - F_{17.5})/(F_{95} - F_5)$ | Central 65% flux concentration |
| `ratio_mid80` | $(F_{90} - F_{10})/(F_{95} - F_5)$ | Central 80% flux concentration |
| `linear_trend` | Least-squares linear slope of $G(t)$ vs $t$ | Secular dimming ($> 0$) or brightening ($< 0$) |
| `max_slope` | $\max_i \|(x_{i+1} - x_i)/(t_{i+1} - t_i)\|$ | Steepest consecutive rate of change (AGNs sit at intermediate values, Fig. B.1) |
| `fraction_obs_near_median_mag` | Fraction of points with $\|x_i - x_{\mathrm{med}}\| < (x_{\max} - x_{\min})/10$ | Concentration around median magnitude |
| `pair_slope_trend` | $(N_{\mathrm{dec}} - N_{\mathrm{inc}})/(N - 1)$ | Asymmetry between brightening ($x_{i+1} < x_i$) and dimming steps |
| `max_deviation_over_median_mag` | $\max(\|x_i - x_{\mathrm{med}}\|)/x_{\mathrm{med}}$ | Largest fractional magnitude excursion |
| `stetson_k` | $N^{-1/2} \sum \|z_i\| / \sqrt{\sum z_i^2}$ with $z_i = \sqrt{\frac{N}{N-1}}\frac{x_i - \bar{x}_w}{s_i}$ | Residual kurtosis (~0.798 for Gaussian noise; $> 1$ for non-Gaussian variability) |
| `mean_variance` | $\sigma / \bar{x}$ | Relative magnitude scatter |
| `stetson_l` | $J \cdot \mathrm{stetson\_k} / 0.798$ ($J =$ `stetson_mag_g_fov` in `vari_summary`) | Combined temporal correlation and peakedness (~1 for Gaussian noise) |
| `range_cumulative_sum` | $\max_i \zeta_i - \min_i \zeta_i$, $\zeta_i = \frac{1}{N\sigma}\sum_{j=1}^i(x_j - \bar{x})$ | Cumulative drift from mean (large for AGNs, Fig. B.2) |
| `trimmed_range_over_median_flux` | $(F_{95} - F_5)/F_{50}$ | Outlier-resistant relative flux spread |
| `eta_e` | $\sigma^{-2} \sum w_i(x_{i+1}-x_i)^2 / \sum w_i$, $w_i = (t_{i+1}-t_i)^{-2}$ | Sampling-weighted von Neumann ratio (small for smooth AGN curves) |
| `anderson_darling` | Sigmoid $1/[1 + \exp(-10(A^2 - 0.3))]$ of normal Anderson-Darling $A^2$ | Soft score in $[0, 1]$ for departure from normality |
| `g_skew` | $(x_{\mathrm{med}} - x_{\mathrm{med}}[0:p]) + (x_{\mathrm{med}} - x_{\mathrm{med}}[1-p:1])$, $p=0.03$ | Median-based skewness ($< 0$ dips, $> 0$ brightenings) |
| `half_range_g` | $\frac{1}{2}(x_{\mathrm{med},95} - x_{\mathrm{med},5})$ | Half-amplitude between median of faintest 5% and brightest 5% |

## Comparison with Gaia DR3
| Property | Gaia DR3 (GLEAN, Paper I) | Gaia DR4 (GLEAN2, DPACP-267) |
| --- | --- | --- |
| Baseline | 34 months | 66 months |
| Sampling requirement | $\ge 20$ FoV transits in $G$ | $\ge 20$ distinct 24-h Julian-day epochs in $G$ |
| Outlier filtering | Standard DR3 operators | Added `ROFABO` ($\sigma_G > 0.5$ mag, $\sigma_{\mathrm{BP/RP}} > 1$ mag) |
| Structure function slope | Average of 4 methods | Single irregular log-binned fit ($\sigma_G \le 0.2$ mag) |
| Colour cuts | Applied | Removed (avoids dropping lensed quasars) |
| Bright AGN re-injection | Yes (to publish light curves; 3,463 at $G < 17$) | No (all DR4 epoch photometry is published; 2,967 at $G < 17$) |
| Total variable AGNs | 872,228 (> 21,735 new) | 1,966,371 (317,494 CANOE2; 71,686 New Candidates) |
| External catalogue survival | ~65% average | ~83% average |
| Extra ML features in `vari_agn` | None | 20 variability metrics (Appendix B) |

## Using It
Example ADQL query joining `vari_agn`, `vari_summary`, `qso_candidates`, `spurious_signal`, and `gaia_source` using only table and column names printed in the paper (untested):

```sql
-- untested
SELECT
    v.source_id,
    g.ra, g.dec, g.parallax, g.parallax_error, g.pmra, g.pmdec, g.ruwe,
    s.median_mag_g_fov, s.abbe_mag_g_fov,
    v.fractional_variability_g, v.structure_function_index,
    v.qso_variability, v.non_qso_variability,
    v.range_cumulative_sum, v.eta_e,
    q.vari_agn_membership_score,
    sp.phot_g_corr_ipd
FROM gaiadr4.vari_agn AS v
JOIN gaiadr4.gaia_source AS g ON v.source_id = g.source_id
JOIN gaiadr4.vari_summary AS s ON v.source_id = s.source_id
LEFT JOIN gaiadr4.qso_candidates AS q ON v.source_id = q.source_id
LEFT JOIN gaiadr4.spurious_signal AS sp ON v.source_id = sp.source_id
WHERE s.median_mag_g_fov BETWEEN 17.5 AND 20.5
  AND v.structure_function_index > 0.25
  AND g.ruwe < 1.3
```

## Caveats and Known Limitations
- **Bright-end incompleteness:** completeness relative to Gaia-CRF4 falls for $G < 17.5$ down to 0.35 at $G = 14$-14.5 mag because bright AGNs (especially blazars) depart from the Butler & Bloom DRW polygon; unlike DR3, none were manually re-injected (p. 7-8).
- **Residual galaxy and stellar contamination:** 41,525 GLEAN2 sources (~2%; 20,320 in CANOE2, 4,880 New Candidates) overlap with the DR4 galaxy candidate table (some may host active nuclei; p. 15). A dense annulus of New Candidates around the Magellanic Clouds may include stellar contaminants (p. 9).
- **Excluded high-proper-motion AGN candidates:** the `pm_chi < 5` cut removes 2,594 sources, which may include rare genuine AGNs with apparent astrometric jitter from relativistic jets or unresolved structure (p. 6).
- **Preliminary zero point in `fractional_variability_g`:** computed with $ZP_G \simeq 25.6237$ instead of the final $25.6273$, with negligible effect on a flux ratio (footnote 2, p. 2).
- **Preliminary Gaia-CRF4 reference:** filtering used a preliminary 1,888,148-source Gaia-CRF4 (final Gaia-CRF4 has 2,827,696 sources; footnote 5, p. 4).

## Thesis Angle
For an astrometry or exoplanet thesis, GLEAN2 (`vari_agn`) is both a benchmark extragalactic control sample and a cautionary case study in systematics:
- **Zero-parallax and zero-proper-motion diagnostics:** the 1.97 million sources (and especially the 317,494 CANOE2 sources outside preliminary Gaia-CRF4) can test local parallax zero-point variations (`parallax + 0.046`) and proper-motion noise floors across sky position and magnitude.
- **Scan-angle and extended-source contamination:** the `ruwe` vs `abbe_mag_g_fov` and `phot_g_corr_ipd > -0.7` cuts show directly how unresolved structure and scan-angle-dependent LSF mismatch mimic both astrometric excess noise and photometric variability, the exact same systematic that produces false astrometric binaries and exoplanet candidates in [[07_Non-Single_Stars]].
- **Open work:** auditing the 2,594 `pm_chi >= 5` rejected candidates for jet-induced astrometric jitter, or cross-matching the 71,686 New Candidates with DR4 epoch astrometry and [[DPACP-221_Time_Delays_in_Lensed_Quasars\|lensed quasar]] searches.

## Points to Remember
- GLEAN2 (`vari_agn`) contains 1,966,371 variable AGNs selected solely from 66-month Gaia DR4 data, more than double DR3 GLEAN (872,228).
- Sampling was tightened from $\ge 20$ FoV transits (DR3) to $\ge 20$ distinct 24-hour Julian-day epochs (DR4), plus `ROFABO` outlier rejection ($\sigma_G > 0.5$ mag).
- Four mandatory `vari_agn` parameters drive the selection: `fractional_variability_g`, `structure_function_index`, `qso_variability`, and `non_qso_variability`; `vari_agn_membership_score` lives in `qso_candidates`.
- `structure_function_index` uses a single irregular log-binned linear fit over $1 \le \log\tau \le \log\tau_{\max}$ after removing points with $\sigma_G > 0.2$ mag.
- Butler & Bloom DRW parameters ($\tau_0 = 1000$ d) are calibrated on ~1.5 million Gaia-CRF3 AGNs with quadratic $\langle G \rangle - 19$ scaling for $\log\sigma^2$ and $\log\eta^2$.
- Colour cuts were removed in DR4 so lensed quasar images are not accidentally discarded.
- Passive galaxies with scan-angle variability are suppressed by `abbe_mag_g_fov < 0.9`, `ruwe < 1.3`, `ruwe < -0.6 * abbe_mag_g_fov + 1.6`, and `phot_g_corr_ipd > -0.7`.
- Astrometric cuts use the DR4 global parallax zero point (`|(parallax + 0.046)/parallax_error| < 5`) and correlated proper-motion `pm_chi < 5`.
- Completeness is ~89% against variable Gaia-CRF4 (peaking at ~95% at $G = 18.5$-19, dropping to 35% at $G = 14$-14.5 with no manual bright-end re-injection).
- Purity is ~90% (84% lower bound from Gaia-CRF4 alone, ~96% including external AGN catalogues).
- CANOE2 (317,494 sources outside Gaia-CRF4) and New Candidates (71,686 sources) are predominantly faint ($G \ge 20$, peaking at $G = 20.7$).
- `vari_agn` adds 20 ML variability features (Appendix B), including Stetson K/L, cumulative sum range, `eta_e`, `g_skew`, and percentile flux ratios.

## Questions to Check Yourself
1. Why did DR4 replace the DR3 20 FoV-transit requirement with 20 distinct Julian-day epochs for SOS-AGN?
2. How is `fractional_variability_g` made resistant to photometric outliers, and when is it undefined?
3. How does the DR4 structure-function slope computation differ from DR3, and why are irregular log bins used?
4. How does the Butler & Bloom DRW structure function $\mathrm{SF}_{\mathrm{BB}}(\tau)$ separate AGNs from white noise and periodic stars?
5. Why is `vari_agn_membership_score` computed as the maximum over two reference samples (Gaia-CRF3 and BZCAT5 blazars)?
6. Why were colour cuts removed in DR4 SOS-AGN?
7. How do `ruwe`, `abbe_mag_g_fov`, and `phot_g_corr_ipd` work together to suppress passive galaxies?
8. Why does the proper-motion filter `pm_chi` include `pmra_pmdec_corr` ($\gamma$) instead of simply summing $\alpha^2 + \beta^2$?
9. Why does GLEAN2 completeness drop sharply for bright AGNs ($G < 17.5$), and why were they not manually re-injected as in DR3?
10. How are the 84% lower bound and ~96% upper estimate on GLEAN2 purity constructed?

> [!example]- Answers
> 1. Gaia can observe a source several times within 24 hours; requiring 20 distinct Julian days guarantees baseline coverage across weeks to years to detect month-scale AGN variability (p. 2).
> 2. Mean and standard deviation are replaced by median $\tilde{F}$ and $1.4826 \times \mathrm{median}\lvert F_i - \tilde{F}\rvert$, with `ROFABO` removing transits with $\sigma_G > 0.5$ mag. It is undefined whenever $\mathrm{MAD}^2(F) \le \langle \sigma_F^2 \rangle$ (p. 2-3).
> 3. DR4 replaces DR3's four-method average with a single least-squares fit over $1 \le \log\tau \le \log\tau_{\max}$ (after dropping $\sigma_G > 0.2$ mag). Irregular log bins keep pair counts roughly uniform across lags despite Gaia's irregular scanning law (p. 3).
> 4. $\mathrm{SF}_{\mathrm{BB}}(\tau) = \eta^2 + \sigma^2[1 - \exp(-\tau/\tau_0)]$ predicts a magnitude-calibrated temporal covariance matrix; `non_qso_variability` rejects flat white noise while `qso_variability` tests consistency with red-noise DRW scaling (p. 3-5).
> 5. Extreme blazars (`range_mag_g_fov > 1.8` in BZCAT5) have variability amplitudes far outside the bulk Gaia-CRF3 distribution and would otherwise get low scores (p. 4).
> 6. Colour cuts removed very few contaminants while risking the exclusion of unusual genuine AGNs such as gravitationally lensed quasar images (p. 5).
> 7. Extended passive galaxies suffer scan-angle-dependent flux modulation, producing high `ruwe`, high `abbe_mag_g_fov` (less smooth variation), and strong negative `phot_g_corr_ipd` (p. 5-6).
> 8. Gaia's scanning law correlates $\mu_{\alpha\ast}$ and $\mu_\delta$; `pm_chi` is the true 2D Mahalanobis distance $\sqrt{\boldsymbol{\mu}^T \boldsymbol{\Sigma}^{-1} \boldsymbol{\mu}}$ accounting for $\gamma$ (p. 6).
> 9. Bright AGNs (such as blazars) depart from the Butler & Bloom DRW polygon. In DR3 they were manually re-injected so their light curves would be published; DR4 publishes all epoch photometry automatically (p. 7-8).
> 10. Lower bound: $1{,}648{,}877 / 1{,}966{,}371 = 84\%$ are in Gaia-CRF4. Upper estimate: 245,808 of the 317,494 CANOE2 sources match external AGN catalogues, leaving only 71,686 (~4%) unconfirmed New Candidates (p. 8).

## Linked References
- [[AGN and supermassive black holes]]
- [[AGN variability in Gaia DR4, structure functions, damped random walk metrics and GLEAN2]]
- [[Gaia-CRF4, quasars fix the spin and ICRF3 radio sources fix the orientation of the Gaia frame]]
- [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]]
- [[Gaia DR4 ruwe is a rescaled unit weight error, and why it differs from DR3 ruwe]]
- [[Scan-angle spurious variability in Gaia light curves and the IPD and flux-excess correlations]]
- [[Scan-angle spurious variability signals in Gaia DR4 and the spurious_signal table]]
- [[Structure function and correlation function]]
- [[DPACP-221_Time_Delays_in_Lensed_Quasars]]
- [[DPACP-244_General_Variability_Detection]]
- [[DPACP-258_Supervised_Classification_of_Variable_Sources]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
