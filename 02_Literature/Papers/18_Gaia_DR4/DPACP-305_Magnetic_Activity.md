---
layout: "default"
title: "DPACP-305 Magnetic Activity"
---
# DPACP-305 Magnetic Activity

## Metadata
- **Authors:** E. Distefano, A. C. Lanzafame, A. F. Lanza, S. Messina, I. Pagano, M. Audard, C. Chaudet, N. Chornay, B. Holl, G. Jevardat de Fombelle, N. Mowlavi, K. Nienartowicz, L. Rimoldini, P. García-Lario, P. Gavras, D. W. Evans, M. Riello, and L. Eyer
- **Title:** Gaia Data Release 4: A galactic census of stellar magnetic activity
- **Journal:** A&A, Gaia DR4 special issue (manuscript no. output, dated November 17, 2026)
- **Status:** Received 22 September 2026, accepted 10 November 2026
- **PDF:** DR4-DPACP-305-magnetic-activity.pdf
- **Companion code:** `https://github.com/elisadistefa/A-galactic-census-of-stellar-magnetic-activity` (p. 20)

> **Source check (2026-12-02, pass 2).** Read the entire paper, including Sect. 1 (pp. 1-2), Sect. 2 pipeline and activity indicators (pp. 2-8), Sect. 3 catalogue validation (pp. 8-13), Sect. 4 results and scientific applications (pp. 13-19), Sect. 5-6 conclusions and data availability (pp. 19-20), Appendix A DR2-DR3-DR4 comparison (pp. 22-23), and Appendix B binary contamination diagnostics (pp. 23-26). All numbers, equations, and column names come from the PDF.

## Executive Summary
Over the 1 866-day DR4 baseline, the upgraded CU7 rotational-modulation pipeline delivers the largest homogeneous census of stellar magnetic variability to date: 18 295 881 sources in total, providing 17 018 280 photometric rotation periods ($0.28 \lesssim P_\mathrm{rot} \le 60$ d), 3 118 934 candidate magnetic activity cycles (200 to $\sim 1400$ d), 89 355 flaring stars, and 52 840 radial-velocity periods (p. 1, p. 19). Rotation, cycle, colour-correlation, and RV results are published in `gaiadr4.vari_rotation_modulation`, while flares live in `gaiadr4.vari_flaring_star` (also printed as `gaiadr4.vari_flaring_stars` on p. 7 and p. 20; check exact archive table name). Detection efficiency rises by more than an order of magnitude over DR3. The expanded sample dissolves the DR3 LAFR/LASR/HAR islands into a continuous period-amplitude diagram structured by two transition amplitudes ($A_1 = 0.0087$ mag, $A_2 = 0.031$ mag) tied to spot- versus faculae-dominated variability, confirms that 15% of stars with significant colour-brightness correlation are "blueing" variables, and supplies magnetic-activity diagnostics for 2 603 513 M dwarfs and 2 391 confirmed exoplanet hosts (pp. 14-19).

| Product / Subset | Count | Archive Table | Source Page |
|---|---|---|---|
| Total magnetic-variability catalogue | 18 295 881 | `gaiadr4.vari_rotation_modulation` | p. 19 |
| Photometric rotation periods (total) | 17 018 280 | `gaiadr4.vari_rotation_modulation` | p. 4 |
| Gold tier ($\ge 2$ segments agree within 20%) | 7 465 988 | reconstructed via SQL | p. 4 |
| Silver tier (1 segment) | 3 988 413 | reconstructed via SQL | p. 4 |
| Published Bronze tier (full TS only, cleaned) | 5 563 879 | reconstructed via SQL | p. 4 |
| Candidate magnetic activity cycles (200-1400 d) | 3 118 934 | `gaiadr4.vari_rotation_modulation` | p. 18 |
| Sources with both $P_\mathrm{rot}$ and $P_\mathrm{cyc}$ | 2 050 121 | `gaiadr4.vari_rotation_modulation` | p. 18 |
| Flaring stars | 89 355 | `gaiadr4.vari_flaring_star` | p. 19 |
| Periodic RVS radial-velocity signals | 52 840 | `gaiadr4.vari_rotation_modulation` | p. 19 |

## 1. Context and Scope
Magnetic variability in late-type stars (main-sequence dwarfs, RS CVn active binaries, and pre-main-sequence T Tauri stars) arises from the interplay of rotation, convection, and evolving photospheric active regions made of cool dark spots and bright faculae (p. 1). This connects directly to [[Starspots, the solar activity cycle, and false positives in planet searches]]. Because Gaia acquires quasi-simultaneous $G$, $G_\mathrm{BP}$, and $G_\mathrm{RP}$ photometry over a 1 866-day baseline, a single pipeline can probe timescales from minutes-long flares to multi-year activity cycles, while simultaneously measuring brightness-colour correlations that diagnose spot versus facular dominance (p. 2).

Relative to DR3, DR4 adds three new capabilities: magnetic-cycle detection, stellar flare detection, and RVS radial-velocity period searches (p. 2). It also relaxes the DR3 sky-sampling exclusion so regions with sparser Gaia cadence, including the original Kepler field near ecliptic latitude $\lvert\beta\rvert \approx 65^\circ$, are now processed for colour-magnitude correlations and long-term cycles even when no dense 140-day segment exists (p. 2).

## 2. Method
Input photometric time series come from the CU7 variability preprocessing chain (see [[Gaia DR4 variability pipeline, general detection, supervised classification and specific object studies]]): $G$-band recomputed field-of-view (RFOV) photometry and $G_\mathrm{BP}, G_\mathrm{RP}$ field-of-view (FOV) photometry processed up to `ErrorRenormalizationOperator` (ENRO) (p. 3). Note that archive epoch photometry does not include these CU7 preprocessing steps (p. 20).

### 2.1 Input Sample Selection
Candidate late-type and pre-main-sequence stars are selected in the $(G_\mathrm{BP}-G_\mathrm{RP}, M_G)$ diagram, expanded relative to DR3 to include pre-main-sequence stars (p. 3):
- For $0.6 \le G_\mathrm{BP}-G_\mathrm{RP} < 1.7$ mag:
  $$-1.3851 + 4.4\,(G_\mathrm{BP}-G_\mathrm{RP}) < M_G < 2.873 + 3.545\,(G_\mathrm{BP}-G_\mathrm{RP})$$
- For $G_\mathrm{BP}-G_\mathrm{RP} \ge 1.7$ mag:
  $$2.0999 + 2.35\,(G_\mathrm{BP}-G_\mathrm{RP}) < M_G < 0.853 + 4.733\,(G_\mathrm{BP}-G_\mathrm{RP})$$

Sampling requirements were relaxed relative to DR3 (p. 3):
1. Maximum segment length increased from 120 d to **140 d**, keeping $\ge 12$ observations per segment (motivated by Kepler starspot lifetimes).
2. Sources with no valid 140-day segment are now still analysed on the full time series if $G < 17.6$ mag and $N_\mathrm{obs} > 30$, retaining $\sim 98\%$ of Kepler solar-like stars without flooding the catalogue with poorly sampled faint sources.

### 2.2 Rotational Modulation Analysis
The period search runs over $0.28 \lesssim P_\mathrm{rot} \le 60$ d on the $G$-band time series (avoiding the 0.25 d Gaia scanning-law alias at the short end, and retaining the DR2/DR3 60 d upper limit) (p. 3). When valid 140-day segments exist, a Lomb-Scargle search runs on each segment and on the full time series. Candidate periods are grouped within a 20% relative tolerance; the largest consistent group wins (ties broken by lowest mean false-alarm probability, FAP), and the final $P_\mathrm{rot}$ is the group mean (p. 3).

Four pipeline upgrades were introduced in DR4 (p. 3):
1. **Longer segments:** 140 d instead of 120 d ($\ge 12$ epochs).
2. **Iterative boxplot outlier cleaning:** after an initial sinusoidal fit, residuals outside $[Q_1 - 1.5\,\mathrm{IQR},\; Q_3 + 1.5\,\mathrm{IQR}]$ (where $\mathrm{IQR} = Q_3 - Q_1$) are rejected and the period search is repeated. This preserves spotted stars that have isolated flares, but can also clip narrow eclipses and make eclipsing binaries look more sinusoidal (Appendix B).
3. **Tiered Baluev (2008) FAP thresholds:** $\mathrm{FAP} < 0.025$ for periods confirmed across multiple segments, and $\mathrm{FAP} < 10^{-4}$ for periods from a single segment (or full time series).
4. **Higher phase coverage:** minimum phase coverage raised from 40% to **55%** of the rotational cycle in at least one contributing segment, suppressing phase-sampling aliases.

The authors note that Gaussian processes with quasi-periodic kernels are poorly constrained on Gaia's sparse cadence (gaps of tens of days) and computationally prohibitive for millions of stars, favouring segmented sinusoidal modelling (p. 4).

### 2.3 Catalogue Samples (Gold, Silver, Bronze)
There is no explicit tier flag column in `gaiadr4.vari_rotation_modulation`, but the three quality tiers can be reconstructed uniquely from the published columns (p. 4):
- **Gold** (7 465 988 stars): period independently recovered within 20% in $\ge 2$ segments of 140 d ($\mathrm{FAP} < 0.025$).
- **Silver** (3 988 413 stars): period recovered in 1 segment of 140 d ($\mathrm{FAP} < 10^{-4}$).
- **Bronze** (10 815 582 initial; **5 563 879 published**): period detected only in the full time series, with no independent segment confirmation.

### 2.4 Cleaning of the Bronze Sample
Scanning-law systematics create spurious period peaks at **30.9, 41.5, and 53.7 d** (p. 4). Gold shows no prominent peaks there; Silver shows weak peaks (<1% of sources each); raw Bronze shows strong spikes. Cleaning raw Bronze with the IPD correlation indicator `corripd` (`phot_g_corr_ipd` in `gaiadr4.spurious_signals`) at $\lvert\mathrm{corripd}\rvert < 0.42$ removes $\sim 90\%$ of sources within $\pm 0.5$ d of those three alias periods while retaining $\sim 69\%$ of sources elsewhere (a stricter $\lvert\mathrm{corripd}\rvert < 0.16$ would remove 95% of aliases but keep only 41% of other sources) (p. 4). Of the 10 815 582 initial Bronze stars, 5 300 829 pass $\lvert\mathrm{corripd}\rvert < 0.42$, and 263 050 additional Bronze stars are retained because they are candidate magnetic cycles (whose 200-1400 d periods lie outside these scanning-law peaks), giving 5 563 879 published Bronze stars (p. 4).

![gdr4 p305 period tiers](../../../assets/images/gdr4_p305_period_tiers.png)
*Fig. 1 of DPACP-305, p. 5. Rotation-period distributions of Gold (a), Silver (b), raw Bronze (c), and published Bronze (d) samples. Dashed orange lines mark the scanning-law peaks at 30.9, 41.5, and 53.7 d, strongly suppressed by the $\lvert\mathrm{corripd}\rvert \le 0.42$ cut.*

Because Gold requires $\ge 2$ dense 140-day segments, Gold sources concentrate near $\lvert\beta\rvert \approx 45^\circ$ and are almost absent near the ecliptic poles (where only the commissioning Ecliptic Pole Scanning Law gives a single dense segment, feeding Silver and Bronze). Published Bronze is much more uniform across the sky (Fig. 2, pp. 4, 6).

### 2.5 Photometric Activity Indicators
Computed independently per 140-day segment (and full time series) in each band $X \in \{G, G_\mathrm{BP}, G_\mathrm{RP}\}$ (p. 5):
1. **Percentile activity index** (total variability, robust to outliers; analogous to Basri et al. 2011 $R_\mathrm{per}$):
   $$A_{\mathrm{perc},X} = m_{95\mathrm{th},X} - m_{5\mathrm{th},X}$$
   The catalogue directly stores the maximum segment $A_{\mathrm{perc},G}$; full-time-series and other band summaries can be derived from the segment arrays.
2. **Sinusoidal fitted amplitude** (periodic rotational component only):
   $$m_X(t) = c_{0,X} + c_{\sin,X}\sin\!\left(\frac{2\pi t}{P}\right) + c_{\cos,X}\cos\!\left(\frac{2\pi t}{P}\right), \qquad A_{\mathrm{fit},X} = 2\sqrt{c_{\sin,X}^2 + c_{\cos,X}^2}.$$
   The catalogue directly stores minimum, mean, and maximum $A_{\mathrm{fit},G}$ (identical for Bronze sources, which have only one full-TS fit) and the sinusoidal coefficients for $G_\mathrm{BP}$ and $G_\mathrm{RP}$ (pp. 5-6).

> [!math]- Derivation: Sinusoidal peak-to-peak amplitude and one-day alias relation
> **1. Peak-to-peak amplitude (Eqs. 2-3, p. 5):**
> Combine the sine and cosine terms with phase shift $\phi_X = \mathrm{atan2}(c_{\cos,X}, c_{\sin,X})$ (my step):
> $$c_{\sin,X}\sin\!\left(\frac{2\pi t}{P}\right) + c_{\cos,X}\cos\!\left(\frac{2\pi t}{P}\right) = \sqrt{c_{\sin,X}^2 + c_{\cos,X}^2}\,\sin\!\left(\frac{2\pi t}{P} + \phi_X\right).$$
> Since $\sin(\cdot)$ spans $[-1, +1]$, the semi-amplitude is $\sqrt{c_{\sin,X}^2 + c_{\cos,X}^2}$ and the peak-to-peak amplitude is $A_{\mathrm{fit},X} = 2\sqrt{c_{\sin,X}^2 + c_{\cos,X}^2}$.
>
> **2. One-day ground-based alias relation (Eq. 6, p. 11):**
> Sampling a signal of frequency $f_\mathrm{true} = 1/P_\mathrm{Gaia}$ with a nightly window of period $T_\mathrm{ZTF} = 1$ d (window harmonics at $f_w = 1/(n T_\mathrm{ZTF})$ or integer multiples; the paper writes $1/(n T_\mathrm{ZTF})$ with $n = 1, 2$) convolves the true spectrum with the window function, shifting power to beat frequencies:
> $$\frac{1}{P_\mathrm{ZTF}} = \left|\pm \frac{1}{P_\mathrm{Gaia}} \pm \frac{1}{n T_\mathrm{ZTF}}\right|, \qquad T_\mathrm{ZTF} = 1\;\mathrm{d},\; n = 1, 2.$$
>
> **3. Abbe index (Eq. B.2, p. 23):**
> For a time-ordered series $\{G_i\}_{i=1}^N$ with mean $\bar{G}$,
> $$A = \frac{\sum_{i=1}^{N-1} (G_{i+1} - G_i)^2}{2 \sum_{i=1}^{N} (G_i - \bar{G})^2}.$$
> For pure uncorrelated white noise, $\mathbb{E}[(G_{i+1}-G_i)^2] = 2\sigma^2$ and $\mathbb{E}[(G_i-\bar{G})^2] \approx \sigma^2$, so $A \approx 1$ (my step). For a smooth slowly varying signal (rotational modulation sampled densely relative to $P_\mathrm{rot}$), adjacent points are strongly correlated so $A \ll 1$. Narrow eclipses or poorly sampled fast binaries produce large jumps between consecutive points, pushing $A$ toward 1 (Fig. B.2).

### 2.6 Flare Detection
Following Distefano et al. (2026), candidate flares are flagged by two routes: (1) photometric outliers from the linear $(G, G_\mathrm{BP}-G_\mathrm{RP})$ relation within a segment, and (2) outliers from the rotational sinusoidal model when $P_\mathrm{rot}$ is detected (pp. 6-7). Candidates must pass consistency tests requiring statistically significant brightening and simultaneous blueing across $G, G_\mathrm{BP}, G_\mathrm{RP}$ (each CCD transit integrates for $\sim 4.4$ s; consecutive transits are separated by 106.5 min or 4.2 h, followed by multi-day/week gaps).

The quiescent baseline is defined either by the rotational sinusoidal model (`reference_model = 0`, more reliable) or by the outlier-clipped segment mean (`reference_model = 1`, larger uncertainty) (p. 7, p. 13). Flare amplitudes in `gaiadr4.vari_flaring_star` are lower limits because sparse sampling rarely hits the flare peak. Lower limits on flare temperatures and energies are not stored in the table, but can be computed with the companion GitHub scripts (p. 7).

### 2.7 Colour-Magnitude Correlation Analysis
For every segment with $\ge 12$ valid epochs in all three bands (even if no rotation period is found), a robust linear regression fits $G$ vs $G_\mathrm{BP}-G_\mathrm{RP}$ and computes the Pearson correlation coefficient $r_0(G, G_\mathrm{BP}-G_\mathrm{RP})$ and its $p$-value (p. 7). Published segment arrays:
- `segments_color_mag_slope`
- `segments_color_mag_intercept`
- `segments_correlation_coefficient`
- `segments_correlation_significance`

Physical meaning: $r_0 > 0$ means redder when fainter (cool starspot dominated); $r_0 \approx 0$ indicates weak colour change (increasing bright faculae contribution); $r_0 < 0$ means bluer when fainter ("blueing" variables) (p. 7).

### 2.8 Activity Cycle Detection
Candidate magnetic cycles are searched on the full 1 866-day $G$-band time series via a generalised Lomb-Scargle periodogram (Zechmeister & Kürster 2009) over $200\;\mathrm{d} \le P_\mathrm{cyc} \le 0.75\,T \approx 1400\;\mathrm{d}$ (p. 7). The 200 d lower limit avoids the $\sim 182$ d scanning-law alias; the $0.75\,T$ upper limit requires at least $\sim 1.3$ cycles. Published columns: `cycle_period`, `cycle_period_error`, `cycle_period_fap` (Baluev 2008), filtered at $\mathrm{FAP} < 10^{-4}$ (p. 7).

### 2.9 Radial-Velocity Period Detection
The exact same generalised Lomb-Scargle pipeline, period range (200 to $0.75\,T$? Wait: check p. 8, text says "over the same period range and using the same Lomb-Scargle analysis, false-alarm probability threshold, and uncertainty estimation adopted for the activity-cycle search", though Fig. 11 compares $P_\mathrm{RV}/P_\mathrm{rot}$ where $P_\mathrm{rot} \le 60$ d; check exact RV period search range in archive documentation), and $\mathrm{FAP} < 10^{-4}$ threshold were applied to Gaia RVS epoch radial velocities, yielding 52 840 periodic RV signals with period, error, and FAP (pp. 7-8).

## 3. Catalogue Validation
### 3.1 Detection Efficiency
Detection efficiency is defined operationally as $\eta = N_\mathrm{det} / N_\mathrm{sel}$ (Eq. 4, p. 8). Across most magnitudes and ecliptic latitudes, DR4 achieves $\eta$ more than an order of magnitude higher than DR2 and DR3 (Fig. 5). Efficiency peaks at intermediate $G$ (around $G \approx 13$-14 mag, reaching $\sim 20\%$), dips locally at bright-star CCD gate and window-class transitions, and declines at faint $G$. Versus ecliptic latitude $\beta$, $\eta$ peaks sharply at $\lvert\beta\rvert \approx 45^\circ$ (up to $\sim 30\%$) with secondary peaks at the ecliptic poles from the commissioning EPSL (p. 8). Recovery efficiency also decreases toward longer $P_\mathrm{rot}$.

![gdr4 p305 det efficiency](../../../assets/images/gdr4_p305_det_efficiency.png)
*Fig. 5 of DPACP-305, p. 9. Rotational-modulation detection efficiency $\eta = N_\mathrm{det}/N_\mathrm{sel}$ in DR2 (orange), DR3 (blue), and DR4 (black) versus $G$ magnitude (top) and ecliptic latitude $\beta$ (bottom). DR4 is more than an order of magnitude higher everywhere while preserving the scanning-law shape.*

### 3.2 Sensitivity to Low-Amplitude Modulation
The lower envelope of $\max(A_\mathrm{perc})$ vs $G$ tracks the median renormalised single-epoch $G$-band uncertainty, yet coherent periodic signals are recovered even below single-epoch noise because multiple epochs combine in each segment (Fig. 6, pp. 8-9). Independent Gaia-TESS matches confirm genuine detections down to $A_\mathrm{fit} = 1.50$ and $2.18$ mmag (Fig. 7, pp. 8, 10).

### 3.3 Validation Against Literature Rotation Periods
Gaia $P_\mathrm{rot}$ was compared with TESS (Hey & Aerts 2024; Gao et al. 2025; Boyle et al. 2026 TARS), K2, CoRoT, ASAS, ASAS-SN, ZTF, HATNet, and Catalina (p. 9). A direct match requires $\lvert P_\mathrm{Gaia} - P_\mathrm{lit}\rvert / P_\mathrm{lit} < 0.2$ (Eq. 5, allowing for spot evolution and differential rotation), plus harmonic matches $P_\mathrm{Gaia} \approx 0.5\,P_\mathrm{lit}$ and $2\,P_\mathrm{lit}$ (pp. 9-10).
- **Overall agreement (direct + harmonics):** **69%** for Gold, **56%** for Silver, and **50%** for Bronze, independently validating the internal tier ranking (Fig. 8, p. 10).
- **TESS comparison (Fig. 9a):** shows a clear 1:1 line and a secondary $P_\mathrm{TESS} \approx 2\,P_\mathrm{Gaia}$ harmonic sequence. Note that even TARS vs Kepler has 20.3% non-harmonic discrepancies (pp. 10-11).
- **ZTF comparison (Fig. 9b):** for Gold-ZTF pairs, 72.0% match directly or harmonically, and another 17.9% lie on the 1-day ground-based alias curves of Eq. (6), accounting for **89.9%** of Gold pairs (unexplained fraction: 10.1% Gold, 12.2% Silver, 19.0% Bronze) (p. 11).

### 3.4 Validation of Magnetic-Cycle Periods
Cross-matching with Kepler cycles (Reinhold et al. 2017; 189 stars) and $P > 190$ d periods in ZTF (97 stars) and ASAS-SN (372 stars) gives direct agreement of 28%, 10%, and 17% (53%, 41%, and 48% including harmonics) (Fig. 10, pp. 11-12). However, a 20 000-trial permutation test yields random-association expectations of 28%, 12%, and 15% ($p$-values 0.574, 0.790, and 0.191), showing no statistically significant excess over random matches (p. 11). This reflects different observables (Kepler cycles track quarter-to-quarter rotational amplitude, whereas Gaia tracks mean brightness) and the inherent difficulty of long-period cycles over short baselines.

### 3.5 Validation of Radial-Velocity Periods
The distribution of $P_\mathrm{RV}/P_\mathrm{rot}$ for stars with both measurements peaks sharply at **1** and **2** (Fig. 11, pp. 11-12):
- $P_\mathrm{RV}/P_\mathrm{rot} \approx 1$: either spot/faculae-induced RV jitter at $P_\mathrm{rot}$ in single active stars, or synchronised binaries ($P_\mathrm{orb} \approx P_\mathrm{rot}$).
- $P_\mathrm{RV}/P_\mathrm{rot} \approx 2$: either two opposite active longitudes giving a double-wave light curve at $P_\mathrm{rot}/2$, or ellipsoidal/spotted binaries where $P_\mathrm{RV} = P_\mathrm{orb}$ and photometry has two waves per orbit (p. 12).

### 3.6 Flare Validation
Cross-matching `vari_flaring_star` with TESS (Pietras et al. 2022; Seli et al. 2025), K2 (Ilin et al. 2021), and ZTF (Lavrukhina et al. 2026) yields **8 coincident flare detections** (6 in TESS, 2 in K2; Table 1, Figs. 12-13, pp. 13-14).

| External Flare Catalogue | Common Stars | Coincident Flares | Reference Model Illustrated |
|---|---|---|---|
| Pietras et al. (2022) (TESS) | 562 | 6 | `reference_model = 1` (mean) |
| Seli et al. (2025) (TESS) | 731 | 5 | `reference_model = 1` (mean) |
| TESS (union) | 831 | 6 | `reference_model = 1` (mean) |
| Ilin et al. (2021) (K2) | 13 | 2 | `reference_model = 0` (sinusoid) |
| Lavrukhina et al. (2026) (ZTF M dwarfs) | 14 | 0 | - |

One Gaia-TESS match is an eclipsing binary, confirming the pipeline can detect flares even on top of eclipses (p. 13).

## 4. Results and Discussion
### 4.1 Period-Amplitude Diagram and Colour-Brightness Correlations
To eliminate magnitude-dependent selection effects and suppress binaries, the authors build a homogeneous reference sample of $\sim 1.2$ million stars: Gold + Silver, $13.3 < G < 15.5$ mag, `Abbe < 0.74`, `minchi < 5.37`, $\lvert\mathrm{corripd}\rvert \le 0.7$, and $\lvert\mathrm{correxf}\rvert \le 0.7$ (`phot_g_corr_exf` in `gaiadr4.spurious_signals`) (p. 13).

In DR4, the three DR3 islands (LAFR, LASR, HAR) merge into a nearly continuous distribution (Fig. 14), though a relative dearth around $P_\mathrm{rot} \approx 20$ d persists (open whether observational or intrinsic) (pp. 13-14). Colour-coding by median $r_0(G, G_\mathrm{BP}-G_\mathrm{RP})$ reveals clear vertical structure (Fig. 15). Piecewise-linear regression selected by BIC identifies **two transition amplitudes**:
$$A_1 = 0.0087\;\mathrm{mag}, \qquad A_2 = 0.031\;\mathrm{mag}$$
(p. 14). These divide the continuous $P$-$A$ plane into three regimes:
- **Low-amplitude ($< A_1$):** weak or near-zero $r_0$ (higher facular contribution), preferentially populated by $1.1$-$1.2\,M_\odot$ stars (GSP-Phot masses, Fig. 16). Encompasses former LAFR plus the bottom of LASR.
- **Intermediate ($A_1$ to $A_2$):** rising positive $r_0$, growing population of $0.5$-$1.0\,M_\odot$ stars.
- **High-amplitude ($> A_2$):** strong positive $r_0$ (cool-spot dominated), matching the former HAR boundary; $\sim 0.5\,M_\odot$ stars trace the upper envelope at intermediate/long periods.
- **Kraft-break sequence ($P \lesssim 2$-3 d):** a distinct sequence of $1.3$-$1.4\,M_\odot$ stars extending from intermediate into lower high-amplitude regimes, filling the former DR3 gap (p. 15).

![gdr4 p305 pa diagram](../../../assets/images/gdr4_p305_pa_diagram.png)
*Fig. 14 of DPACP-305, p. 16. Period-amplitude diagram in DR3 (left) vs DR4 (right) for homogeneous samples ($13.3 < G < 15.5$ mag). The DR3 LAFR/LASR/HAR islands merge into a continuous distribution.*

![gdr4 p305 pa colour corr](../../../assets/images/gdr4_p305_pa_colour_corr.png)
*Fig. 15 of DPACP-305, p. 16. DR4 period-amplitude diagram colour-coded by median colour-brightness correlation $r_0(G, G_\mathrm{BP}-G_\mathrm{RP})$ (left) and source density (right), with horizontal dashed lines at the two transition amplitudes $A_1 = 0.0087$ mag and $A_2 = 0.031$ mag.*

### 4.2 Blueing Variables
Restricting to segments with statistically significant colour-brightness correlation ($p < 0.1$), the distribution of $\mathrm{med}[r_0(G, G_\mathrm{BP}-G_\mathrm{RP})]$ is bimodal: a dominant positive peak (reddening when fainter, spot-dominated) and a distinct negative peak around $r_0 \approx -0.5$ (bluer when fainter, "blueing variables") (Fig. 17, pp. 15, 17). Among stars with significant correlations, **15%** have $\mathrm{med}[r_0] < -0.3$, **12%** have $< -0.5$, and **3%** have $< -0.7$. Previously proposed mechanisms (such as close active binaries) explain only a minority; the physical origin of most blueing variables remains open (p. 15).

### 4.3 Rotation and Magnetic Activity in Open Clusters
Cross-matching with Hunt & Reffert (2024) yields **101 043** rotational variables in open clusters (p. 15). Applying the homogeneous-sample cuts of Sect. 4.1 and restricting to solar-mass stars ($0.9 < M/M_\odot < 1.1$ from GSP-Phot) traces three diagnostics from $\sim 8$ Myr to $\sim 1$ Gyr (Fig. 18, pp. 16-18):
1. **Median $P_\mathrm{rot}$:** drops from $\sim 4$ d in the youngest bins to $\sim 3$ d (pre-main-sequence contraction spin-up), then rises to $\sim 5.5$ d at $\sim 1$ Gyr (magnetic braking). Above $\sim 200$ Myr it rises more slowly than the Spada & Lanzafame (2020) and YREC models because Gaia's period-selection efficiency drops toward longer periods, biasing the detected sample toward faster rotators.
2. **Upper activity envelope ($P_{90}(A_\mathrm{max})$):** falls steadily from $\sim 0.16$ mag in the youngest clusters to $\sim 0.04$ mag at $\sim 1$ Gyr.
3. **Median $r_0$:** drops from $r_0 \approx 0.7$-0.8 in young clusters to $\sim 0.25$ at $\sim 1$ Gyr, indicating a shift from spot-dominated variability toward an increasing facular contribution as stars age.

![gdr4 p305 cluster age](../../../assets/images/gdr4_p305_cluster_age.png)
*Fig. 18 of DPACP-305, p. 18. Age evolution of median $P_\mathrm{rot}$ (left, vs Spada & Lanzafame 2020 and YREC $1\,M_\odot$ tracks), 90th-percentile maximum amplitude (middle), and median $r_0$ (right) for solar-mass open-cluster stars ($0.9 < M/M_\odot < 1.1$).*

### 4.4 Kepler Targets
Cross-matching with Santos et al. (2019, 2021) identifies **148 891** Kepler stars (printed as 148 991 on p. 2 and 148 891 on p. 17; check exact count). Within this overlap, Gaia DR4 detects 15 142 rotation periods (8 185 also have Kepler $P_\mathrm{rot}$, mostly Bronze; 6 957 are new) and **2 024** candidate magnetic cycles (189 in Reinhold et al. 2017 plus 1 835 new) (p. 17). Because Gaia observes simultaneously in three bands, the global colour-brightness correlation $r_{0,\mathrm{ts}}$ adds a spot-vs-faculae axis to monochromatic Kepler $S_\mathrm{ph}$: high-$S_\mathrm{ph}$ stars show strong positive $r_{0,\mathrm{ts}}$, whereas low-$S_\mathrm{ph}$ stars span weaker and negative values (Fig. 19, pp. 18-19).

### 4.5 Magnetic Cycles and Flares
Of the 3 118 934 candidate magnetic cycles, **2 050 121** also have measured $P_\mathrm{rot}$, enabling large-scale tests of the $P_\mathrm{cyc}$-$P_\mathrm{rot}$ dynamo relation. The 89 355 flaring stars greatly expand the DR3 flare sample analysed in Distefano et al. (2026) (p. 18).

### 4.6 M Dwarfs and Exoplanet Studies
Using GSP-Phot masses $M < 0.6\,M_\odot$, the catalogue contains **2 603 513** M dwarfs with $P_\mathrm{rot}$ (**422 448** below $0.35\,M_\odot$, the fully convective boundary; see [[The Jao gap and a gradual change in M dwarf magnetic activity at the fully convective boundary]]), **364 670** with candidate cycles (**234 116** with both $P_\mathrm{rot}$ and $P_\mathrm{cyc}$), and **4 416** flaring M dwarfs (p. 18).

Cross-matches with the Gaia Catalogue of Nearby Stars (GCNS) and NASA Exoplanet Archive (Table 2, p. 19):

| Sample | Rotation Periods | Candidate Cycles | Flaring Stars |
|---|---|---|---|
| Nearby stars (GCNS) | 86 721 | 29 635 | 2 646 |
| Nearby M dwarfs | 62 584 | 21 810 | 90 |
| Confirmed planet hosts | 2 391 | 155 | 8 |
| M-dwarf planet hosts | 91 | 23 | 2 |

Two highlighted nearby M-dwarf cycles (Fig. 20, p. 19): confirmed planet host **GJ 1151** (Gaia DR4 `786834302080370304`, $P_\mathrm{cyc} \approx 933$ d; hosts a 390-day planet) and Bioverse target **LP 37-57** (Gaia DR4 `1070519572033023232`, $P_\mathrm{cyc} \approx 1323$ d).

![gdr4 p305 mdwarf cycles](../../../assets/images/gdr4_p305_mdwarf_cycles.png)
*Fig. 20 of DPACP-305, p. 19. Candidate magnetic cycles in nearby M dwarfs: confirmed exoplanet host GJ 1151 ($P_\mathrm{cyc} \approx 933$ d, top) and Bioverse target LP 37-57 ($P_\mathrm{cyc} \approx 1323$ d, bottom).*

## 5. Comparison with DR2 and DR3 (Appendix A)
Catalogue size grew from **147 535** (DR2) to **474 026** (DR3) to **17 018 280** (DR4) rotation periods (p. 22). The releases are not nested subsets:
- Common to DR2 and DR3: 33 767; DR2 recovered in DR4: 88 169 (including 56 267 DR2 stars absent from DR3 that reappear in DR4).
- Common to DR3 and DR4: **292 101** ($\sim 62\%$ of DR3).
- DR3 stars not recovered in DR4 are systematically fainter (mean $G \approx 16.8$ mag vs $16.0$ mag for recovered stars, Fig. A.1) and more sensitive to the stricter DR4 FAP threshold. Against external catalogues, non-recovered DR3 stars still agree at 51% (TESS), 74% (ZTF), and 61% (ASAS-SN), versus 73%, 79%, and 73% for recovered DR3 stars (Fig. A.2, p. 22). Non-recovery in DR4 therefore does not mean the DR3 period was wrong.

## 6. Assessing and Reducing Binary Contamination (Appendix B)
### B.1 External Classifications
Cross-matching with ASAS-SN and ZTF (Fig. B.1, pp. 23-24) shows rotational variables dominate (Gold 66%, Silver 52%, Bronze 59%), pulsators are negligible (1-3%), and **eclipsing binaries** are the main ambiguity (Gold 30%, Silver 38%, Bronze 32%; TARS `possible-binary` flag: 16%, 16%, 13%). Note that active close binaries can genuinely show both eclipses and rotational spot modulation.

### B.2 Statistical Light-Curve Diagnostics
ROC curves and Youden's $J = \mathrm{sensitivity} + \mathrm{specificity} - 1$ (Eq. B.1) were evaluated on sources with consistent ASAS-SN and ZTF classes (Table B.1, Fig. B.2, pp. 23-25; see [[Abbe index for separating smooth rotational modulation from eclipsing binaries in Gaia DR4]]):

| Parameter | Archive Table | AUC (Table B.1) | AUC (Text pp. 23-24) | Youden $J$ Threshold | Notes |
|---|---|---|---|---|---|
| Abbe index | `gaiadr4.vari_summary` | 0.94 | 0.939 | 0.74 | Best discriminator; keep `< 0.74` for rotational |
| Skewness | `gaiadr4.vari_summary` | 0.82 | 0.848 | 0.48 | Positive tail for eclipses |
| Stetson index | `gaiadr4.vari_summary` | 0.79 | 0.789 | 10.87 | Single-band correlated deviations |
| `minchi` (Gold+Silver) | `gaiadr4.vari_rotation_modulation` | 0.84 | 0.779 | 5.37 | Min $\chi^2$ across 140-d segments; keep `< 5.37` |
| `minchi` (Bronze) | `gaiadr4.vari_rotation_modulation` | 0.78 | 0.786 | 72.95 | Full-TS sinusoidal $\chi^2$ |
| RUWE | `gaiadr4.gaia_source` | 0.51 | 0.507 | 1.01 | Essentially no EB vs rotation power |

*(Check pp. 23-24: text and Table B.1 differ slightly on AUC for skewness and Gold+Silver `minchi`.)* RUWE fails as an EB filter (AUC $\approx 0.51$) because short-period eclipsing binaries rarely produce detectable astrometric photocentre wobble (p. 24).

![gdr4 p305 eb diagnostics](../../../assets/images/gdr4_p305_eb_diagnostics.png)
*Fig. B.2 of DPACP-305, p. 25. Normalised distributions of RUWE, Abbe index, Stetson index, skewness, and minimum $\chi^2$ (Gold+Silver and Bronze) for rotational variables (blue) vs eclipsing binaries (tan), with Youden $J$ thresholds as vertical dashed lines.*

### B.3 Overlap with Eclipsing Binaries
A total of **85 552** sources appear in both the rotational-modulation and eclipsing-binary catalogues (p. 24). Using `derived_primary_ecl_duration` from the EB pipeline (p. 25):
- `< 0.25`: EB-like morphology (49 111 sources, 57.4%; e.g. Gaia DR4 `454877104401490304`, where boxplot clipping removed the narrow primary eclipse).
- `>= 0.30`: rotational-like morphology (25 872 sources, 30.2%; e.g. Pleiades rotator HAT 307-02888).
- `0.25` to `< 0.30`: uncertain (9 505 sources, 11.1%; plus 1 064 without a duration value).

## Using It
The query below (untested) combines `gaiadr4.vari_rotation_modulation`, `gaiadr4.vari_summary`, and `gaiadr4.spurious_signals` using the cuts printed in Sect. 4.1 and Appendix B.2 (note: exact column names for Abbe index in `vari_summary` and `minchi` / `best_rotation_period` in `vari_rotation_modulation` should be verified against the DR4 archive schema; the paper prints `cycle_period`, `cycle_period_error`, `cycle_period_fap`, `segments_correlation_coefficient`, `segments_correlation_significance`, `minchi`, `phot_g_corr_ipd`, `phot_g_corr_exf`, and `reference_model`).

```sql
-- Untested ADQL: select clean rotational-modulation + cycle candidates with low EB/instrumental contamination
SELECT
    rm.source_id,
    rm.cycle_period,
    rm.cycle_period_error,
    rm.cycle_period_fap,
    rm.minchi,
    rm.segments_correlation_coefficient,
    rm.segments_correlation_significance,
    ss.phot_g_corr_ipd,
    ss.phot_g_corr_exf
FROM gaiadr4.vari_rotation_modulation AS rm
JOIN gaiadr4.spurious_signals AS ss
    ON rm.source_id = ss.source_id
WHERE ABS(ss.phot_g_corr_ipd) <= 0.7
  AND ABS(ss.phot_g_corr_exf) <= 0.7
  AND rm.minchi < 5.37
  AND rm.cycle_period_fap < 1e-4
```
For the Bronze scanning-law clean cut, use `ABS(ss.phot_g_corr_ipd) < 0.42`. Join `gaiadr4.vari_summary` to apply the Abbe index `< 0.74` cut, and use the companion GitHub scripts to reconstruct Gold/Silver/Bronze tiers and compute flare lower-limit temperatures and energies.

## Caveats and Known Limitations
- **Eclipsing-binary contamination:** iterative boxplot clipping can remove narrow eclipses and make EBs look sinusoidal; filter with `Abbe < 0.74`, `minchi < 5.37` (Gold+Silver), and `|corripd|, |correxf| <= 0.7` for clean single-star samples (p. 3, p. 13, p. 24).
- **Long cycle periods:** cycles approaching $0.75\,T \approx 1400$ d sample only $\sim 1.3$ cycles and could be stochastic variability or secular trends; external cross-validation of cycles shows no excess over random matches (p. 7, p. 11).
- **Flare amplitudes are lower limits:** sparse sampling rarely catches the exact flare peak, and `reference_model = 1` amplitudes have larger errors than `reference_model = 0` (p. 7).
- **Scanning-law and period-selection biases:** Gold sources cluster near $\lvert\beta\rvert \approx 45^\circ$ and vanish near the ecliptic poles; recovery efficiency declines at long $P_\mathrm{rot}$, biasing old open-cluster medians toward faster rotators (p. 4, p. 16).
- **Archive epoch photometry vs pipeline input:** raw archive epoch photometry lacks the CU7 ENRO preprocessing chain (p. 20).
- **No explicit tier flag:** Gold/Silver/Bronze must be reconstructed via SQL from the published parameters (p. 4).

## Thesis Angle
Stellar magnetic activity is the primary astrophysical noise floor for radial-velocity follow-up of Gaia DR4 astrometric exoplanet candidates (see [[Validating Gaia DR4 astrometric exoplanets with radial velocities and proper motion anomalies]]) and drives atmospheric escape around M dwarfs. Cross-matching a DR4 astrometric planet-host sample with `gaiadr4.vari_rotation_modulation` and `gaiadr4.vari_flaring_star` immediately provides: (1) $P_\mathrm{rot}$ to flag RV jitter at $P_\mathrm{rot}$ or $P_\mathrm{rot}/2$, (2) `cycle_period` to separate multi-year magnetic cycles (like GJ 1151's 933 d cycle) from long-period giant planets, (3) `segments_correlation_coefficient` ($r_0$) to tell spot-dominated from faculae-dominated hosts, and (4) flare activity flags. This complements the spectroscopic Ca II IRT and H$\alpha$ indicators in [[DPACP-211_Bottom_of_the_Main_Sequence]] and [[DPACP-239_Emission-Line_Stars]]. Open thesis project: test whether DR4 astrometric exoplanet candidates with anomalous RV residuals correlate with $P_\mathrm{rot}$, $P_\mathrm{cyc}$, or high $A_\mathrm{perc}$.

## Points to Remember
- Gaia DR4 delivers 18 295 881 magnetically active stars: 17 018 280 rotation periods (0.28-60 d), 3 118 934 candidate cycles (200-1400 d), 89 355 flaring stars, and 52 840 RVS RV periods.
- Quality tiers (reconstructed via SQL): Gold (7.47M, $\ge 2$ segments within 20%, FAP $< 0.025$), Silver (3.99M, 1 segment, FAP $< 10^{-4}$), published Bronze (5.56M, full TS only, cleaned with `|phot_g_corr_ipd| < 0.42`).
- Cleaning Bronze with `|corripd| < 0.42` removes $\sim 90\%$ of scanning-law aliases at 30.9, 41.5, and 53.7 d while keeping 69% of other periods (plus 263 050 cycle candidates).
- External period agreement (direct within 20% or $0.5\times/2\times$ harmonic) is 69% (Gold), 56% (Silver), and 50% (Bronze); adding 1-day aliases accounts for 89.9% of Gold-ZTF matches.
- Detection efficiency $\eta$ jumps by more than $10\times$ from DR3 to DR4, peaking near $\lvert\beta\rvert \approx 45^\circ$ and $G \approx 13$-14 mag.
- The $P$-$A$ diagram is continuous (no DR3 LAFR/LASR/HAR islands) and structured by two transition amplitudes ($A_1 = 0.0087$ mag, $A_2 = 0.031$ mag) linked to spot- vs faculae-dominated variability.
- About 15% of stars with significant colour-brightness correlation ($p < 0.1$) are blueing variables ($\mathrm{med}[r_0] < -0.3$), whose physical origin is mostly unknown.
- In open clusters ($0.9$-$1.1\,M_\odot$), both $P_{90}(A_\mathrm{max})$ and median $r_0$ decline steadily from $\sim 8$ Myr to 1 Gyr, while median $P_\mathrm{rot}$ lags gyrochronology models at old ages due to long-period selection bias.
- The Abbe index (`< 0.74`, AUC = 0.94) is by far the best statistical filter against eclipsing-binary contamination; RUWE has essentially zero discriminating power (AUC = 0.51).
- The catalogue covers 2 603 513 M dwarfs (422 448 fully convective) and 2 391 confirmed exoplanet hosts (91 M dwarfs).

## Questions to Check Yourself
1. How are the Gold, Silver, and Bronze samples defined, and why does Bronze require the `|phot_g_corr_ipd| < 0.42` cut?
2. What are the two photometric activity indicator families, and what physical aspect does each measure?
3. What do positive, near-zero, and negative values of $r_0(G, G_\mathrm{BP}-G_\mathrm{RP})$ indicate?
4. Why did the DR3 LAFR/LASR/HAR islands merge into a continuous distribution in DR4, and what are the two transition amplitudes that structure it?
5. Why does the open-cluster median $P_\mathrm{rot}$ curve depart from gyrochronology models at ages $> 200$ Myr?
6. Why are candidate magnetic cycles near 1 400 d uncertain, and what did the external permutation test show?
7. What are the physical interpretations of the $P_\mathrm{RV}/P_\mathrm{rot} \approx 1$ and $2$ peaks?
8. Why are Gaia flare amplitudes lower limits, and what is the difference between `reference_model = 0` and `1`?
9. Why does the Abbe index outperform RUWE for suppressing eclipsing-binary contamination in `vari_rotation_modulation`?
10. Why does a DR3 rotational variable disappearing from DR4 not imply its DR3 period was wrong?

> [!example]- Answers
> 1. Gold: $\ge 2$ segments of 140 d agree within 20% (FAP $< 0.025$). Silver: 1 segment (FAP $< 10^{-4}$). Bronze: full time series only. Raw Bronze has strong scanning-law alias spikes at 30.9, 41.5, and 53.7 d; `|corripd| < 0.42` removes $\sim 90\%$ of those aliases while keeping 69% of other stars (p. 4).
> 2. Percentile amplitude $A_{\mathrm{perc},X} = m_{95\mathrm{th},X} - m_{5\mathrm{th},X}$ measures total variability robustly; sinusoidal amplitude $A_{\mathrm{fit},X} = 2\sqrt{c_{\sin,X}^2 + c_{\cos,X}^2}$ isolates the periodic rotational component (pp. 5-6).
> 3. $r_0 > 0$: redder when fainter (cool starspot dominated). $r_0 \approx 0$: weak colour change (increasing bright faculae). $r_0 < 0$: bluer when fainter (blueing variables, ~15% of significant correlations, origin mostly open) (p. 7, p. 15).
> 4. The longer baseline and pipeline upgrades dramatically improved low-amplitude completeness, filling the DR3 gaps. BIC piecewise-linear modelling of $r_0$ vs amplitude identifies $A_1 = 0.0087$ mag and $A_2 = 0.031$ mag (pp. 13-15).
> 5. Gaia's period recovery efficiency drops at longer periods, so as older clusters spin down, Gaia preferentially detects the faster rotators, pulling the observed median below the Spada & Lanzafame (2020) and YREC tracks (p. 16).
> 6. At $0.75\,T \approx 1400$ d only $\sim 1.3$ cycles are sampled, so stochastic or secular trends cannot be ruled out. Permutation tests against Kepler, ZTF, and ASAS-SN gave $p = 0.574, 0.790, 0.191$ (no significant excess over random matches, partly due to differing observables) (p. 7, p. 11).
> 7. $P_\mathrm{RV}/P_\mathrm{rot} \approx 1$: spot-induced RV jitter at $P_\mathrm{rot}$ or synchronised binaries ($P_\mathrm{orb} \approx P_\mathrm{rot}$). Ratio $\approx 2$: two opposite active longitudes giving $P_\mathrm{phot} = P_\mathrm{rot}/2$, or ellipsoidal/spotted binaries with two photometric waves per orbit (p. 12).
> 8. Sparse Gaia cadence (4.4 s transits separated by hours to weeks) rarely hits the flare peak. `reference_model = 0` measures amplitude relative to the rotational sinusoidal fit (more reliable); `1` uses the clipped segment mean (larger error) (p. 7, p. 13).
> 9. Abbe index (AUC = 0.94, threshold 0.74) directly measures point-to-point smoothness, which separates smooth spot waves from sharp eclipses; RUWE (AUC = 0.51) probes astrometric photocentre wobble, which short-period eclipsing binaries rarely produce (pp. 23-24).
> 10. Non-recovered DR3 stars are fainter ($G \approx 16.8$ vs 16.0 mag) and hit stricter DR4 FAP thresholds, yet still agree with external catalogues at 51-74%; 56 267 DR2 stars absent from DR3 also reappear in DR4 (p. 22).

## Linked References
- [[Gaia DR4 magnetic variability catalogue, rotation periods, activity cycles and flares]]
- [[Gaia DR4 magnetic activity indicators from RVS, the Ca II IRT index and the H alpha index]]
- [[The Jao gap and a gradual change in M dwarf magnetic activity at the fully convective boundary]]
- [[Starspots, the solar activity cycle, and false positives in planet searches]]
- [[Gaia DR4 variability pipeline, general detection, supervised classification and specific object studies]]
- [[Validating Gaia DR4 astrometric exoplanets with radial velocities and proper motion anomalies]]
- [[DPACP-211_Bottom_of_the_Main_Sequence]]
- [[DPACP-239_Emission-Line_Stars]]
- [[Gaia_DR4_MOC]]
