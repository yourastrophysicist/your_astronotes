---
layout: "default"
title: "DPACP-221 Time Delays in Lensed Quasars"
---
# DPACP-221 Time Delays in Lensed Quasars

## Metadata
- Authors: Gaia Collaboration, C. M. Raiteri, M. I. Carnerero, J. Braine, L. Delchambre, C. Ducourant, et al. (Gaia Collaboration paper).
- Title as printed: "Gaia Data Release 4: Time delays in lensed quasars".
- Journal: A&A, Gaia DR4 special issue, manuscript no. output.
- Status as printed: A&A proofs, dated 28 November 2026 (received 29 September 2026).
- PDF: DR4-DPACP-221-time_delays_in_lensed_quasars.pdf
- Documentation chapter: [[10_Variability_Processing]]

> **Source check (2026-12-02, pass 2).** Read: Abstract, Sect. 1-4 (p. 2-7), Sect. 5 individual notes (p. 7-15), Sect. 6-7 automated validation and conclusions (p. 15-17), Appendix B Monte Carlo check, Appendix C variance upper-bound derivation, and Table D.1 in full (p. 22-25). All numbers and equations are from the PDF.

## Executive Summary
Using 66-month Gaia DR4 $G$-band light curves (25 July 2014 to 20 January 2020), this paper measures gravitational-lensing time delays between multiple images of confirmed strongly lensed quasars, free from atmospheric seeing and seasonal solar-conjunction gaps (p. 2-4). Combining two complementary techniques (Method 1: cubic-spline and data-data shifting; Method 2: Gaussian Process Regression cross-correlated via the locally normalised Discrete Correlation Function) with low-degree polynomial microlensing detrending where required, the authors measure delays with $< 20\%$ uncertainty for **45 image pairs**, including **22 first-time measurements** and **17 cosmologically useful delays with $\le 5\%$ uncertainty** (6 of them new: WGD0259-2338, DESJ0340-2545, J0826+7002, J1247-3253, J1344+6200, and SDSSJ1349+1227; p. 2, 17). An independent, parameter-free automated 9-diagnostic pipeline on normalised fluxes broadly validates these delays and demonstrates scalability to millions of Gaia quasar candidates and Rubin LSST.

## 1. Introduction: Time-Delay Cosmography and Microlensing
When a foreground galaxy or cluster strongly lenses a background quasar ([[Gravitational lensing - intro]], [[Strong vs weak lensing]]), multiple images follow different geometric path lengths and traverse different gravitational potentials. Every image displays the same intrinsic quasar variability, shifted in magnitude (different magnification) and in time by a delay $\tau$ ranging from hours to years (p. 2).

### The Hubble Tension Context
Because $\tau \propto 1/H_0$ (Refsdal 1964; [[Lensing time delays and H0]]), measuring $\tau$ together with $z_{\mathrm{lens}}$, $z_{\mathrm{QSO}}$, and a lens mass model yields a one-step, distance-ladder-independent measurement of $H_0$ (p. 3):
- Early-Universe CMB (Planck Collaboration 2020, flat $\Lambda$CDM): $H_0 = 67.4 \pm 0.5\;\mathrm{km\,s^{-1}\,Mpc^{-1}}$.
- Local distance ladder: SH0ES Cepheids + SN Ia (Riess et al. 2022) gives $73.04 \pm 1.04\;\mathrm{km\,s^{-1}\,Mpc^{-1}}$; H0DN Collaboration (2026) gives $73.50 \pm 0.81\;\mathrm{km\,s^{-1}\,Mpc^{-1}}$ ($7.1\sigma$ tension with Planck).
- Prior strong-lensing time-delay cosmography: H0LiCOW (6 lenses, Wong et al. 2020) $73.3^{+1.7}_{-1.8}$; TDCOSMO (8 lenses, 2025) $71.6^{+3.9}_{-3.3}$; TDCOSMO (3 lenses, Williams et al. 2026) $73.5^{+2.7}_{-2.8}$; STRIDES J0408-5354 (Shajib et al. 2020) $74.2^{+2.7}_{-3.0}$; TDCOSMO SDSSJ1433+6007 (Sheu et al. 2026b) $73.2^{+4.8}_{-4.7}\;\mathrm{km\,s^{-1}\,Mpc^{-1}}$.

About 364 multiply imaged quasars are known (87 quads/triples, 277 doubles; Ducourant et al. 2026), with time delays previously published for 71 systems, mostly from ground-based campaigns (COSMOGRAIL, H0LiCOW, STRIDES, TDCOSMO).

### Microlensing as an Extrinsic Contaminant
Stars in the lensing galaxy produce independent extrinsic [[Microlensing parallax, the Einstein crossing time and how the lens mass is obtained\|microlensing]] variations along each image's sightline as the quasar accretion disc crosses a microlens Einstein radius $R_E$ in the source plane (Eq. 1, p. 3):
$$R_E = D_{\mathrm{OS}} \left(\frac{4 G M}{c^2} \frac{D_{\mathrm{LS}}}{D_{\mathrm{OL}} D_{\mathrm{OS}}}\right)^{1/2}$$
where $D_{\mathrm{OL}}$, $D_{\mathrm{OS}}$, and $D_{\mathrm{LS}}$ are the angular diameter distances between observer, lens, and source, and $M$ is the microlens mass.

> [!math]- Derivation: Microlensing timescales and time-delay scaling with $H_0$
> 1. **Einstein radius and crossing times:** The angular Einstein radius of a point mass $M$ is $\theta_E = \sqrt{\frac{4GM}{c^2}\frac{D_{\mathrm{LS}}}{D_{\mathrm{OL}}D_{\mathrm{OS}}}}$ ([[Lens equation and Einstein radius]]). Projecting $\theta_E$ onto the source plane at distance $D_{\mathrm{OS}}$ gives $R_E = D_{\mathrm{OS}}\theta_E$, which is Eq. (1) (my step). With effective transverse velocity $v$, the Einstein crossing time is $t_E = R_E / v$ and the source-size crossing time for an accretion disc of radius $R_S$ is $t_S = R_S / v$. Across 204 lensed quasars, Avila-Vera et al. (2026) find medians $t_E = 11.29 \pm 0.05$ yr and $t_S = 2.59 \pm 0.07$ yr (vs Mosquera & Kochanek 2011: 20.6 yr and 0.61 yr), with only a ~9% mean probability of $> 0.32$ mag magnification. Thus microlensing mostly adds slow, low-amplitude drifts over multi-year timescales, motivating low-degree polynomial detrending.
> 2. **Time-delay cosmography scaling:** The arrival-time difference between images $i$ and $j$ is $\tau_{ij} = \frac{D_{\Delta t}}{c} \Delta \phi_{ij}$, where the time-delay distance $D_{\Delta t} = (1 + z_L)\frac{D_{\mathrm{OL}} D_{\mathrm{OS}}}{D_{\mathrm{LS}}} \propto H_0^{-1}$ (my step, see [[Lensing time delays and H0]]). Hence the fractional error on $\tau_{ij}$ propagates directly into the fractional error on $H_0$, which is why $\le 5\%$ delay precision is the cosmological benchmark.

## 2. Gaia DR4 Lensed Quasar Sample and Light Curves
Cross-matching confirmed lensed quasars (Ducourant et al. 2026) with Gaia DR4 yields **576 images** of **256 lensed quasars** (214 doubles, 22 triples, 19 quads, 1 quintuple, giving **404 image pairs**; p. 4-5):
- **Angular separations:** 0.322 arcsec to 22.5 arcsec (from 10-digit DR4 coordinates).
- **Photometry:** $G$-band light curves only (better sampling and higher precision than $G_{\mathrm{BP}}$, $G_{\mathrm{RP}}$). Preliminary zero points `C5PPV-190` were used rather than final `C5PPV-221` (tiny constant magnitude offset, zero impact on delays; footnote 2, p. 4).
- **Colour distribution:** lensed quasar images span a wider region in $(G_{\mathrm{BP}} - G)$ vs $(G - G_{\mathrm{RP}})$ than Gaia-CRF3 (Fig. 1, p. 5), which is why [[DPACP-267_Second_Gaia_Catalogue_of_Variable_AGN]] dropped colour cuts in DR4 SOS-AGN.
- **Pre-selection:** ~400 images with $\ge 50$ $G$-band data points or $> 25$ distinct Julian-day epochs, visually inspected for clear variability, cleaned with a photometric error cap (typically 0.1 mag), and daily-binned via inverse-variance weighted mean (weights $1/\sigma_i^2$) so multiple transits on the same Julian day do not over-weight single epochs (p. 4).

![gdr4 p221 sample properties](../../../assets/images/gdr4_p221_sample_properties.png)
*Fig. 1 of DPACP-221, p. 5. Properties of the 576 Gaia DR4 images (404 pairs) of 256 confirmed lensed quasars: Gaia colour-colour diagram with the DR3 AGN selection box in yellow (left), mean $G$-band magnitude distribution peaking near $G \sim 19.5$-20 (middle), and angular separation distribution (right).*

## 3. Methods
Two independent source-by-source methods are run on the cleaned, daily-binned $G$-band light curves, plus a third automated pipeline in Sect. 6 (p. 4-6, 15-17).

### 3.1 Method 1: Light-Curve Shifting and Matching
Because strong lensing multiplies flux by a constant factor per image, it produces a constant magnitude offset plus a time shift $\tau$ (p. 4-5):
- **Grid search:** shift image 1 to match image 2 (and vice versa) on a 12-hour time grid and 0.01 mag brightness grid, minimising $\chi^2 / (N_{\mathrm{match}} - 2)$ (2 fitted parameters: time shift and magnitude shift).
- **8 matching configurations:** four pairs in each shift direction (1 to 2 and 2 to 1): (i) data-data (typical time tolerance ~30 d, $N_{\mathrm{match}} \gtrsim 40$), (ii) spline-data (~20 d, $\gtrsim 50$), (iii) data-spline (2 d, $\gtrsim 100$), and (iv) spline-spline (1 d, $\gtrsim 1900$). Cubic splines are built on binned nodes spaced 1-3 months apart (wider spacing for noisy or gapped curves).
- **Parameter tuning and empirical error:** 8-10 spline node spacings and 2-3 time tolerances are tested; the adopted Method-1 delay is the mean of the 8 cases minimising their dispersion while lying within $1\sigma$ of the parameter-grid mean, and the Method-1 uncertainty $\sigma_1$ is the standard deviation across the 8 cases.
- **Monte Carlo verification (Appendix B, p. 22):** 1,000 noisy DRW light-curve realisations modelled on DESJ0501-4118 ($\tau = 120$ d, $\Delta m = 0.22$ mag) give a dispersion of 0.6 d across the 8 cases, smaller than the reported $\sigma_1 = 1.3$ d, confirming that the empirical error is conservative.
- **Microlensing detrending:** applied only when post-match magnitude residuals drift by tenths of a magnitude over time. A polynomial of degree 1, 2, or 3 is fitted to each image and subtracted from both data and splines before re-matching, choosing the degree that minimises residuals.

### 3.2 Method 2: Gaussian Process Regression (GPR) + Discrete Correlation Function (DCF)
Method 2 models each daily-binned light curve with [[Gaussian process regression as conditioning of a multivariate Gaussian\|Gaussian Process Regression]] ([[Gaussian Process Regression in Light Curve Detrending]]; p. 6):
- **Kernel:** $\mathrm{Constant} \times \mathrm{Matern}(\nu = 1.5) + \mathrm{White}$, capturing amplitude, correlated stochastic variability with fixed smoothness $\nu = 1.5$, and extra noise. Convergence is insensitive to initial conditions, making Method 2 essentially parameter-free.
- **Cross-correlation:** 1-day sampled GPR predictions (~1,950 points) are cross-correlated with the locally normalised DCF (Edelson & Krolik 1988; Welsh 1999). To handle asymmetric peaks, the DCF centroid $\tau_c = \sum r_i \tau_i / \sum r_i$ is averaged over thresholds from 80% to 99% of $r_{\max}$.
- **FR/RSS Monte Carlo uncertainties:** for pairs agreeing with Method 1, 1,000 light-curve realisations are generated by flux randomisation (Gaussian draws within GPR predictive error) and random subset selection (sampling $N$ points with repetition removal, dropping ~700 of the 1,950 daily points). The final Method-2 delay is the median of the 1,000 centroid averages, with $1\sigma$ bounds at the 15.87th and 84.14th percentiles.

### Summary Comparison of the Three Pipelines
| Feature | Method 1 (Shifting & Matching) | Method 2 (GPR + DCF) | Automated Analysis (Sect. 6) |
| --- | --- | --- | --- |
| Input quantity | Daily-binned $G$ magnitude | Daily-binned $G$ magnitude | Zero-mean, unit-variance normalised $G$ flux |
| Interpolation | Cubic splines (1-3 mo nodes) + raw data | GPR: Constant $\times$ Matern($\nu=1.5$) + White | Hermite polynomials (1-day grid) |
| Matching / Lag metric | Reduced $\chi^2/(N_{\mathrm{match}}-2)$, 8 cases | Locally normalised DCF centroid (80-99%) | 3 schemes (i-i, i-d, d-i) $\times$ 3 metrics ($\chi^2$, $r$, $r/\chi^2$) |
| Microlensing detrending | Degree 1, 2, or 3 polynomial if needed | Same detrended curves if needed | None |
| Uncertainty estimator | Std dev of 8 cases (empirical) | 1,000 FR/RSS MC (15.87/84.14 pct) | $1.4826 \times \mathrm{MAD}$ of 9 estimates (dispersion, not formal error) |
| Tuning required | Per-source node spacing & tolerance | Effectively parameter-free | Fully parameter-free ($\tau \in [-800, +800]$ d) |

## 4. Combined Results and Error Bound
Sign convention: a positive time delay $\tau > 0$ means the brightness variations of the first image lead those of the second image (p. 6).

Because Methods 1 and 2 analyse the same light curves, their errors are correlated. The authors combine them via the unweighted mean $\bar{t} = (t_1 + t_2)/2$ (avoiding bias toward whichever method reports a smaller error) and a conservative uncertainty bound (Eq. 2, p. 6):
$$\sigma = \sqrt{\left(\frac{\sigma_1 + \sigma_2}{2}\right)^2 + \left(\frac{t_1 - t_2}{2}\right)^2}$$
where $\sigma_2 = \max(\sigma_{2,\mathrm{low}}, \sigma_{2,\mathrm{high}})$.

> [!math]- Derivation: Eq. (2) as an upper bound on the correlated mean variance (Appendix C)
> For $N$ estimators $\{t_i\}$ of the same quantity, the formal variance of the unweighted mean $\bar{t} = \frac{1}{N}\sum_{i=1}^N t_i$ is (Eq. C.1, p. 22-23):
> $$\sigma_{\bar{t}}^2 = \frac{1}{N^2}\sum_{i=1}^N\sum_{j=1}^N \sigma_{i,j}^2 = \frac{1}{N^2}\sum_{i=1}^N\sum_{j=1}^N \rho_{i,j}\,\sigma_i\sigma_j$$
> Because the cross-method correlation $\rho_{i,j} \le 1$ is unknown (and expected to be near 1 on identical data), setting $\rho_{i,j} = 1$ yields a strict upper bound (Eq. C.2):
> $$\sigma_{\bar{t}}^2 \le \frac{1}{N^2}\sum_{i=1}^N\sum_{j=1}^N \sigma_i\sigma_j = \left(\frac{1}{N}\sum_{i=1}^N \sigma_i\right)^2$$
> For $N = 2$, this is $\left(\frac{\sigma_1 + \sigma_2}{2}\right)^2$. Adding the inter-method sample variance $\sigma_t^2 = \frac{1}{N}\sum_{i=1}^N (t_i - \bar{t})^2 = \left(\frac{t_1 - t_2}{2}\right)^2$ to capture systematic bias between methods gives Eq. (2).

Overall yield (Table D.1, p. 24-25):
- **45 image pairs** with combined uncertainty $< 20\%$ (13 of which required polynomial microlensing detrending).
- **22 new time delays** measured for the first time in the literature.
- **17 cosmologically useful delays** with uncertainty $\le 5\%$ (**6 new**).

### The 17 Cosmologically Precise ($\le 5\%$) Time Delays (Table D.1)
| Lens Name | $z_{\mathrm{QSO}}$ | $z_{\mathrm{lens}}$ | Pair | Sep. (") | ML | Method 1 (d) | Method 2 (d) | Combined Delay (d) | Rel. Err | Automated AA (d) | Literature (d) |
| --- | ---: | ---: | --- | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **WGD0259-2338** (new) | 1.19 | - | A-B | 2.918 | no | $-211.1 \pm 3.8$ | $-211.2^{+5.2}_{-5.7}$ | **$-211.1 \pm 4.8$** | 2.3% | $-197.1 \pm 2.5$ | - |
| **DESJ0340-2545** (new) | 1.68 | 0.2943 | A-B | 6.809 | no | $639.8 \pm 4.7$ | $635.7^{+3.0}_{-2.9}$ | **$637.8 \pm 4.4$** | 0.7% | $610.8 \pm 33.8$ | - |
| DESJ0407-5006 | 1.515 | - | A-B | 1.721 | yes | $123.7 \pm 4.3$ | $128.7^{+6.7}_{-7.0}$ | $126.2 \pm 6.2$ | 4.9% | $121.2 \pm 0.1$ | $128.4^{+3.8}_{-3.5}$ |
| J0457-7820 | 3.145 | 0.62 | A-C | 3.124 | no | $-52.6 \pm 1.4$ | $-54.2^{+2.8}_{-2.9}$ | $-53.4 \pm 2.3$ | 4.3% | $-45.5 \pm 1.1$ | $-54.05 \pm 0.70$ |
| DESJ0501-4118 | 2.1 | - | A-B | 3.722 | no | $120.8 \pm 1.3$ | $119.9^{+4.1}_{-4.0}$ | $120.4 \pm 2.7$ | 2.2% | $117.3 \pm 1.1$ | $120 \pm 1$ (DR3) |
| J0659+1629 | 3.083 | 0.766 | A-C | 5.249 | no | $-294.1 \pm 14.3$ | $-310.3^{+10.1}_{-11.4}$ | $-302.2 \pm 15.2$ | 5.0% | $-166.4 \pm 163.4$ | $-262.2 / -309.6$ |
| **J0826+7002** (new) | 1.618 | - | A-B | 5.830 | no | $-214.4 \pm 4.3$ | $-214.0 \pm 3.4$ | **$-214.2 \pm 3.9$** | 1.8% | $-211.2 \pm 2.8$ | - |
| Q0957+561 | 1.413 | 0.3562 | A-B | 6.175 | no | $-410.4 \pm 5.4$ | $-409.6^{+3.5}_{-3.3}$ | $-410.0 \pm 4.5$ | 1.1% | $-411.4 \pm 3$ | $-417 \pm 2$ |
| SDSSJ1001+5027 | 1.839 | 0.415 | A-B | 2.927 | yes | $100.7 \pm 3.7$ | $105.3 \pm 3.8$ | $103.0 \pm 4.4$ | 4.3% | $96.3 \pm 9$ | $119.3 \pm 3.3$ |
| SDSSJ1029+2623 | 2.199 | 0.584 | A-B | 22.535 | no | $737.8 \pm 7.0$ | $731.0^{+4.8}_{-5.1}$ | $734.4 \pm 6.9$ | 0.9% | $738 \pm 4.1$ | $744 \pm 10$ |
| SDSSJ1206+4332 | 1.789 | 0.745 | A-B | 3.029 | yes | $103.7 \pm 3.0$ | $102.4^{+3.4}_{-3.9}$ | $103.1 \pm 3.5$ | 3.4% | $91.5 \pm 7.8$ | $111.3 \pm 3.0$ |
| **J1247-3253** (new) | 1.66 | - | A-B | 1.852 | no | $118.9 \pm 3.8$ | $119.3^{+5.2}_{-5.1}$ | **$119.1 \pm 4.5$** | 3.8% | $110.8 \pm 7.2$ | - |
| **J1344+6200** (new) | 2.21 | - | A-B | 4.440 | no | $312.2 \pm 4.9$ | $321.4^{+6.4}_{-7.3}$ | **$316.8 \pm 7.6$** | 2.4% | $313.6 \pm 11.3$ | - |
| **SDSSJ1349+1227** (new) | 1.722 | 0.645 | A-B | 3.011 | no | $478.4 \pm 11.0$ | $474.5^{+4.2}_{-4.6}$ | **$476.4 \pm 8.0$** | 1.7% | $463.1 \pm 14.8$ | - |
| SDSSJ1515+1511 | 2.054 | 0.742 | A-B | 2.009 | no | $211.6 \pm 4.6$ | $208.0^{+4.8}_{-4.5}$ | $209.8 \pm 5.0$ | 2.4% | $201.4 \pm 3.4$ | $210.5^{+5.7}_{-5.5}$ |
| SBS1520+530 | 1.855 | 0.761 | A-B | 1.569 | no | $153.1 \pm 3.0$ | $156.8^{+5.0}_{-4.9}$ | $155.0 \pm 4.4$ | 2.8% | $155.4 \pm 0.01$ | $130 \pm 3$ |
| J2124+1632 | 1.28 | - | A-B | 3.008 | no | $172.7 \pm 5.5$ | $170.8^{+5.1}_{-5.4}$ | $171.8 \pm 5.5$ | 3.2% | $186.3 \pm 2.3$ | $102 \pm 20.0$ |

![gdr4 p221 delay vs literature](../../../assets/images/gdr4_p221_delay_vs_literature.png)
*Fig. 2 of DPACP-221, p. 7. Global comparison between Gaia DR4 combined time delays and literature values in $\mathrm{arsinh}(\tau)$ coordinates, showing broad agreement across delays from ~7 d to > 700 d.*

![gdr4 p221 desj0340 delay](../../../assets/images/gdr4_p221_desj0340_delay.png)
*Fig. 4 of DPACP-221, p. 8. New cosmologically precise delay for DESJ0340-2545 (no microlensing correction, $637.8 \pm 4.4$ d, 0.7% error): Method 1 light curves and shifted match (left) and Method 2 GPR fits, DCF peak, and FR/RSS centroid distribution (right).*

![gdr4 p221 desj0501 delay](../../../assets/images/gdr4_p221_desj0501_delay.png)
*Fig. 7 of DPACP-221, p. 9. DR3 flagship DESJ0501-4118 confirmed with 66-month DR4 light curves ($120.4 \pm 2.7$ d, 2.2% uncertainty, no microlensing detrending).*

![gdr4 p221 sdssj1206 microlensing](../../../assets/images/gdr4_p221_sdssj1206_microlensing.png)
*Fig. 13 of DPACP-221, p. 13. SDSSJ1206+4332 showing cubic polynomial microlensing detrending (dashed-dotted curves, top) and matched residuals (bottom left), yielding $103.1 \pm 3.5$ d (3.4% uncertainty).*

## 5. Notable Individual Quasars and Literature Tensions (Sect. 5)
- **DESJ0340-2545 (p. 7-8):** 21-month delay ($637.8 \pm 4.4$ d, 0.7%), only measurable thanks to DR4's 66-month span.
- **DESJ0501-4118 (p. 8):** confirms the DR3 flagship 119-121 d lag at $120.4 \pm 2.7$ d.
- **J0408-5354 (A-B pair, p. 7):** STRIDES benchmark lens ($H_0 = 74.2^{+2.7}_{-3.0}$). DR4 gives $121.7 \pm 6.3$ d (5.2%), ~8% longer than Courbin et al. (2018) ($112.1 \pm 2.1$ d), which would shift $H_0$ downward. Image A also shows an unmatched 2015 spike, likely fast microlensing. Running Method 1 on Courbin et al.'s data yields $114.4 \pm 0.9$ d, confirming the offset is not purely methodological.
- **SDSSJ1433+6007 (A-B and A-C, p. 11):** TDCOSMO lens ($H_0 = 73.2^{+4.8}_{-4.7}$). DR4 gives slightly longer delays ($24.1 \pm 2.2$ d and $36.0 \pm 4.8$ d) without detrending, again pulling $H_0$ slightly downward.
- **SDSSJ1029+2623 (p. 10):** cluster lens with widest separation (22.535 arcsec) and longest delay ($734.4 \pm 6.9$ d, 0.9%), matching Fohlmeister et al. (2013) ($744 \pm 10$ d).
- **SDSSJ1001+5027 & SDSSJ1206+4332 (p. 10):** both show strong microlensing (cubic detrending needed; in SDSSJ1206+4332 image A faded below image B during Gaia's span, with image B oscillating 1.7x wider), yielding slightly shorter delays than older literature, likely reflecting microlensing modelling differences.
- **SBS1520+530 (p. 13):** DR4 gives $155.0 \pm 4.4$ d vs ~126-130 d in Burud et al. (2002) and Gaynullina et al. (2005); re-running Method 1 on those older datasets reproduces $127.1 \pm 2.6$ d, ruling out method bias and pointing to epoch/microlensing or sampling effects.
- **J2124+1632 (p. 14):** DR4 gives $171.8 \pm 5.5$ d (3.2%), ~70% longer than Bekov et al. (2024) ($102 \pm 20$ d, based on noisy image B photometry).
- **Short-delay stress tests (p. 10, 14-15):** 2M1134-2103 B-C ($-7.0 \pm 1.2$ d, 17%) and SDSSJ1330+3800 ($-8.8 \pm 1.1$ d, 13%) recover ~1-week lags well below Gaia's ~40 d sampling interval because both have crisp, high-amplitude variability features.

## 6. Automated Validation Pipeline (Sect. 6)
To scale time-delay detection to the 4.5 million Gaia quasar candidates (Galluccio et al. 2026) and future Rubin LSST streams, Sect. 6 tests a fully parameter-free pipeline on fluxes without microlensing detrending (p. 15-17):
1. **Preprocessing (Sect. 6.1):** remove flux outliers beyond $4.25\sigma$, daily-bin via weighted mean, and standardise each light curve to zero mean and unit variance: $f'(t) = [f(t) - \bar{f}]/\sigma_f$ (eliminating flux-ratio offsets).
2. **Nine diagnostics (Sect. 6.2):** test daily lags $\tau \in [-800, +800]$ d using Hermite polynomial daily interpolation across three schemes (i-i, i-d, d-i) and three diagnostics:
   - Shifted $\chi^2(\tau) = \sum_k \frac{[f'_1(t_k) - f'_2(t_k - \tau)]^2}{\sigma_{1,k}^2 + \sigma_{2,k}^2}$ (Eq. 3).
   - Pearson correlation $r(\tau)$ over the overlap window (Eq. 4).
   - Combined ratio $r(\tau)/\chi^2(\tau)$ (retained because $r(\tau)$ peaks are broader and can show secondary maxima).
3. **Final estimate (Sect. 6.3):** median of the 9 lags, with dispersion $\sigma_\tau = 1.4826 \times \mathrm{MAD}(\tau)$ (a sampling-sensitivity check, explicitly not a formal error).
4. **Validation (Sect. 6.4):** broadly consistent with Table D.1 (usually within $1.5\sigma$). Nine pairs differ by $> 30\%$ (J0045-3937, QJ0158-4325, J0209-3841, J0659+1629, J0834-2933, 2M1134-2103, SDSSJ1433+6007 A-C, and J2145+6345 B-C and C-D), driven by multimodal sampling aliases (e.g. J0659+1629: $-166.4 \pm 163.4$ d), uncorrected microlensing, or lags much shorter than Gaia's ~40 d cadence.

## Comparison with Gaia DR3 and DR5 Outlook
- **DR3 (34 months):** only one flagship delay published (DESJ0501-4118, 119-121 d; Carnerero et al. 2023).
- **DR4 (66 months):** 45 delays at $< 20\%$ uncertainty, 22 new, 17 at $\le 5\%$, including multi-year delays like DESJ0340-2545 (638 d) and SDSSJ1029+2623 (734 d) impossible in DR3.
- **DR5 (~10.5 years, expected end of 2030):** will double the baseline again, improving precision on long delays and expanding the cosmological sample (p. 17).

## Using It
To retrieve the Gaia DR4 astrometry and photometry of a lensed quasar pair (e.g. DESJ0340-2545 or SDSSJ1206+4332 from Table A.1, p. 21-22) and locate their epoch photometry via DataLink ([[Gaia ESA Archive access in DR4, TAP and ADQL for tables, DataLink for epoch products and bulk Parquet download\|Archive TAP/DataLink]]), query `gaia_source` with exact source IDs (untested):

```sql
-- untested
SELECT
    source_id, ra, dec, phot_g_mean_mag, parallax, pmra, pmdec, ruwe
FROM gaiadr4.gaia_source
WHERE source_id IN (
    1664316526034711296,  -- J1344+6200 image A (Table A.1, p. 22)
    1664316526033584768   -- J1344+6200 image B (Table A.1, p. 22)
)
```
Then fetch `EPOCH_PHOTOMETRY` via Gaia DataLink for both `source_id` values, filter $G$-band transits with photometric error $< 0.1$ mag, compute inverse-variance daily weighted means, and apply spline shifting or GPR + DCF.

## Caveats and Known Limitations
- **Short lags vs ~40 d cadence:** delays much shorter than Gaia's ~40 d typical sampling interval suffer large fractional errors (e.g. J2145+6345 B-C at $-18.7 \pm 4.8$ d, 26% in Method 1; p. 5, 17).
- **Fast microlensing events:** degree 1-3 polynomials remove multi-year microlensing drifts, but rapid spikes (such as the 2015 peak in J0408-5354 image A or 2017 peak in J2145+6345 image C) cannot be removed automatically and can bias delays (p. 7, 15).
- **Method-specific caveats:** Method 1 uncertainties are empirical rather than formally derived; Method 2 assumes a stationary Matern($\nu = 1.5$) Gaussian process that may not fit every quasar (p. 17).
- **Bias cancellation risk in Eq. (2):** if two methods accidentally share the same bias so $t_1 \approx t_2$, the systematic term $(t_1 - t_2)/2$ vanishes (Appendix C, p. 23).
- **Preliminary zero points:** `C5PPV-190` instead of final `C5PPV-221` introduces a tiny constant magnitude offset with zero effect on time delays (footnote 2, p. 4).

## Thesis Angle
Even for an astrometry/exoplanet-focused thesis, DPACP-221 offers directly transferable tools and physics:
- **Irregular-cadence time-series methods:** Gaia's ~40 d irregular sampling, intra-day binning, GPR with Matern($\nu=1.5$) + White kernels, and FR/RSS Monte Carlo error propagation apply directly to sparse exoplanet transit/activity light curves and epoch-astrometry detrending.
- **Close-pair resolution down to 0.322 arcsec:** demonstrates Gaia DR4's ability to resolve and photometrically track sub-arcsecond pairs (relevant to resolved binaries and [[DPACP-299_Astrometry_of_Resolved_Pairs]]).
- **Open work:** coupling the 6 new $\le 5\%$ time delays (especially DESJ0340-2545 at 0.7% and SDSSJ1349+1227 at 1.7%, both of which already have $z_{\mathrm{lens}}$) with HST/JWST lens mass modelling to measure $H_0$, or running the automated 9-diagnostic pipeline across [[DPACP-267_Second_Gaia_Catalogue_of_Variable_AGN\|GLEAN2]] pairs to confirm new gravitational lenses.

## Points to Remember
- Gaia DR4 contains 576 resolved images of 256 confirmed lensed quasars (404 pairs, separations 0.322 to 22.5 arcsec).
- Space-based Gaia $G$-band light curves (66 months) have no atmospheric seeing and no seasonal solar-conjunction gaps, though cadence is irregular (~40 d typical).
- Time delays scale as $\tau \propto 1/H_0$, so $\le 5\%$ delay precision is required for competitive $H_0$ cosmography.
- Method 1 shifts daily-binned light curves (12 h, 0.01 mag grids) across 8 data/cubic-spline combinations; Method 2 cross-correlates parameter-free Matern($\nu=1.5$) GPR fits with locally normalised DCF and 1,000 FR/RSS simulations.
- Microlensing ($t_E \approx 11.3$ yr, $t_S \approx 2.6$ yr) is mitigated by degree 1-3 polynomial detrending when post-match residuals drift by tenths of a magnitude.
- Combined delays use the unweighted mean $(t_1 + t_2)/2$ and conservative upper-bound error $\sigma = \sqrt{[(\sigma_1+\sigma_2)/2]^2 + [(t_1-t_2)/2]^2}$ (derived in Appendix C assuming $\rho_{12} = 1$).
- Yield: 45 pairs with $< 20\%$ error, 22 first-time measurements, and 17 cosmologically useful ($\le 5\%$) delays (6 new, led by DESJ0340-2545 at $637.8 \pm 4.4$ d, 0.7%).
- DR4 confirms DR3 flagship DESJ0501-4118 ($120.4 \pm 2.7$ d) and finds slightly longer delays than literature for $H_0$ lenses J0408-5354 (+8%) and SDSSJ1433+6007, both nudging $H_0$ slightly downward.
- An automated, parameter-free 9-diagnostic pipeline on normalised fluxes broadly agrees with manual results (within $1.5\sigma$), failing mainly on multimodal sampling aliases or short lags.

## Questions to Check Yourself
1. Why is time-delay cosmography ($\tau \propto 1/H_0$) an independent test of the Hubble tension?
2. What advantages and disadvantages do Gaia DR4 light curves have compared to ground-based monitoring campaigns like COSMOGRAIL?
3. Why did the authors daily-bin intra-day Gaia transits by inverse-variance weighted mean before measuring time delays?
4. Why does Method 1 match data-data, spline-data, data-spline, and spline-spline in both directions (8 cases) instead of using spline-spline alone?
5. How does Method 2 obtain uncertainties, and why is it described as essentially parameter-free?
6. Derive why $\left(\frac{\sigma_1 + \sigma_2}{2}\right)^2$ is a conservative upper bound on the statistical variance of $(t_1 + t_2)/2$.
7. How does microlensing affect lensed quasar light curves, and when does polynomial detrending fail?
8. Why did the Gaia DR4 delay for J0408-5354 (A-B) draw cosmological attention?
9. Why does the automated 9-diagnostic pipeline normalise fluxes to zero mean and unit variance, and why do 9 pairs disagree by $> 30\%$?

> [!example]- Answers
> 1. $\tau \propto D_{\Delta t}/c \propto 1/H_0$ yields a direct one-step measurement of $H_0$ independent of both the local Cepheid/SN Ia distance ladder ($73.50 \pm 0.81$) and early-Universe CMB $\Lambda$CDM ($67.4 \pm 0.5$; p. 2-3).
> 2. Advantages: all-sky coverage, sub-arcsecond space resolution (down to 0.322"), no seeing, and no seasonal solar-conjunction gaps. Disadvantage: irregular, sparser (~40 d) cadence determined by the scanning law (p. 3-4, 17).
> 3. Gaia can observe a source multiple times in one 24-hour Julian day; daily inverse-variance binning makes sampling more uniform and prevents single days from over-weighting $\chi^2$ (p. 4).
> 4. Sparse sampling can cause interpolations to invent spurious oscillations; mixing raw data with splines in both shift directions mitigates interpolation bias and gives an empirical uncertainty from the 8-case spread (p. 4-6).
> 5. Method 2 fixes the GPR Matern smoothness to $\nu = 1.5$ for all images (convergence is insensitive to initial conditions) and computes uncertainties from 1,000 FR/RSS Monte Carlo draws (15.87th/84.14th percentiles of DCF centroids; p. 6).
> 6. $\sigma_{\bar{t}}^2 = \frac{1}{4}(\sigma_1^2 + \sigma_2^2 + 2\rho_{12}\sigma_1\sigma_2)$; setting the unknown correlation $\rho_{12} \le 1$ to its maximum value 1 gives $\frac{1}{4}(\sigma_1 + \sigma_2)^2$ (Appendix C, p. 22-23).
> 7. Stars in the lens galaxy add independent extrinsic brightness drifts ($t_E \approx 11.3$ yr, $t_S \approx 2.6$ yr) per image. Low-degree polynomials remove slow drifts, but fail on rapid spikes like the 2015 peak in J0408-5354 image A (p. 3, 5, 7).
> 8. DR4 finds $121.7 \pm 6.3$ d, ~8% longer than Courbin et al. (2018) ($112.1 \pm 2.1$ d) used in the STRIDES $H_0 = 74.2^{+2.7}_{-3.0}$ measurement; a longer delay implies a lower $H_0$ (p. 7).
> 9. Zero-mean, unit-variance normalisation removes the constant lensing flux ratio without fitting an offset. The 9 $>30\%$ discrepancies arise from multimodal sampling aliases, uncorrected microlensing, or lags much shorter than the ~40 d cadence (p. 15-17).

## Linked References
- [[Time-delay cosmography with Gaia DR4 lensed quasar light curves, spline shifting and GPR cross-correlation]]
- [[Lensing time delays and H0]]
- [[Lens equation and Einstein radius]]
- [[Gravitational lensing - intro]]
- [[Strong vs weak lensing]]
- [[Microlensing parallax, the Einstein crossing time and how the lens mass is obtained]]
- [[Gaussian process regression as conditioning of a multivariate Gaussian]]
- [[Gaussian Process Regression in Light Curve Detrending]]
- [[Gaia GravLens search for multiply imaged quasars, DBSCAN components and BP-RP spectral similarity]]
- [[AGN variability in Gaia DR4, structure functions, damped random walk metrics and GLEAN2]]
- [[DPACP-267_Second_Gaia_Catalogue_of_Variable_AGN]]
- [[DPACP-299_Astrometry_of_Resolved_Pairs]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
