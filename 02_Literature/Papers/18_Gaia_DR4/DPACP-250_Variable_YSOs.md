---
layout: "default"
title: "DPACP-250 Variable YSOs"
---
# DPACP-250 Variable YSOs

## Metadata
- Authors: M. Audard, M. Madarász, J. Roquette, M. Szilágyi, G. Marton, T. Juhász, P. Ábrahám, A. Kóspál, et al. (20 authors, last L. Eyer).
- Title as printed: "Gaia Data Release 4. Characterising the variability of young stellar objects".
- Journal: A&A, Gaia DR4 special issue, manuscript no. output.
- Status as printed: A&A proofs, dated 23 November 2026.
- PDF: DR4-DPACP-250-variableyso.pdf
- Documentation chapter: [[10_Variability_Processing]] (the paper points to Sect. 15.18 and 15.19 of the DR4 documentation for the outlier rejection example and the spurious-signal coefficients).

> **Source check (2026-12-02, pass 2).** Read in full: abstract and introduction (p. 1-2), input data (p. 2-3), pipeline Sect. 3.1-3.3 (p. 3-6), results Sect. 4 (p. 6-10), discussion Sect. 5.1-5.4 (p. 10-12), conclusions (p. 13), Appendices A-D with Tables D.1 and D.2 (p. 14-19). All numbers are taken directly from the paper.

## Executive Summary
Gaia DR4 adds a dedicated Specific Object Study (SOS) for young stellar objects (YSOs). It is published in `vari_yso` for 218,341 candidates selected from the supervised classification module ([[DPACP-258_Supervised_Classification_of_Variable_Sources]]). Each source goes through two independent paths:
1. a periodicity-asymmetry (Q/M) characterisation of the G light curve, giving a timescale, an amplitude and one of eight morphological classes;
2. an orthogonal distance regression (ODR) slope fit in the (G - GRP, G) colour-magnitude plane, giving an angle and, for the best sources, one of four colour labels that separate extinction-like from accretion-like behaviour.

The classes are empirical light-curve descriptions, not unique physical diagnoses (p. 2). The main new caveat of DR4 is that the periodicity index Q is unreliable when the light-curve variance is close to the noise floor. The paper gives a user diagnostic, $R = (\texttt{std\_dev\_over\_rms\_err\_mag\_g\_fov})^2 \ge 2$ (see [[Periodicity index Q diverges near the photometric noise floor, so cut on the variance ratio R]]).

### Key numbers

| Quantity | Value | Page |
|---|---|---|
| Sources in `vari_yso` | 218,341 | p. 2 |
| of which `classifier_best_class_name = 'YSO'` (Ovr) | 218,305 | p. 2 |
| Sources with best class YSO in `vari_classifier_result` (Ovr) | 369,411 | p. 2 |
| Sources with `prob_yso` > 0.5 (Ovr) | about 1.4 M | p. 2 |
| SOS input (`prob_yso` > 0.8) | about 570k from Ovr, plus OvrCv | p. 3 |
| Sources with a morphological class | 207,875 (95.2%) | p. 6 |
| Sources with a timescale | 84% | p. 1 |
| Sources with slope | 218,045 (99.9%) | p. 9 |
| Sources with `colour_label` | 16,142 (7.4%) | p. 9 |
| Median binned points per source (slope path) | 33 (79 in the original G series) | p. 5 |
| SIMBAD matches within 1 arcsec | 60,637 | p. 6 |
| 2MASS / unWISE counterparts within 2 arcsec | 209,437 (95.92%) / 203,200 (93.07%) | p. 12 |

## 1. Introduction: why a YSO SOS
YSO variability comes from several mechanisms on different scales (p. 2):
- $\kappa$-mechanism pulsation (covered by the PMS oscillator SOS, [[DPACP-276_PMS_Oscillators]]);
- rotational modulation by magnetic spots (periodic or quasi-periodic, see [[Gaia DR4 magnetic variability catalogue, rotation periods, activity cycles and flares]]);
- variable accretion (stochastic variability, bursts, long-term changes; EXor and FUor objects are the extreme cases);
- dusty structures in the inner disk (UXor, AA Tau) causing periodic or aperiodic extinction events, called dippers ([[Young stellar object disks]]);
- flares and eclipses.

Cody et al. (2014) showed in NGC 2264 that dippers, bursters, stochastic and quasi-periodic stars separate in the plane of periodicity and asymmetry, but morphology and mechanism do not map one to one. Gaia DR3 gave about $8 \times 10^4$ variable YSO candidates (Marton et al. 2023) but no light-curve characterisation. DR4 adds it. The SOS complements the supervised classifier and the unsupervised embeddings ([[Unsupervised multimodal embeddings of Gaia DR4 variables, two-stage VaDE and the vari_unsupervised table]]): those say "this is YSO-like", the SOS describes the variability itself.

## 2. Input data

### 2.1 Sample selection
- Out of 278 million sources flagged variable by the General Variability Detection (GVD) classifier, the supervised classifiers assign probabilities to 48 classes ([[Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class]]). The YSO class bundles CTTS, DIP, FUOR, GTTS, HAEBE, IMTTS, TTS, UXOR, WTTS and YSO (p. 2).
- Only the `Ovr` (one-versus-rest) classifier was used. The `Multiclass` classifier was unreliable for YSOs: even at p > 0.99 its YSOs scattered over the sky following scanning-law artefacts.
- For training sources the cross-validation classifier `OvrCv` probabilities were used.
- Threshold: `prob_yso` > 0.8 (p. 3).
- Of the 36 `vari_yso` sources without best class YSO, 28 have `prob_yso` > 0.8 but a different final best class, and 8 are training sources with `prob_yso` < 0.5 in Ovr but > 0.8 in OvrCv.

### 2.2 Input time series
- G recomputed field-of-view (`RFOV`) and GRP series after the pre-processing chain up to `RemoveOutliersFaintAndBrightOperator` (`ROFABO`). GBP is not used (p. 3).
- The slope path needs simultaneous G, GRP and G - GRP. A new `TimeBinningOperator` takes the ROFABO series plus `colourTimeSeriesOperator_RFOV_G_RP`, keeps only transit IDs common to all three, and groups consecutive points closer than 1 d. Bin time is the mean time; bin value and uncertainty are the medians.

## 3. Pipeline

### 3.1 Periodicity and asymmetry analysis (path 1)
Steps: minimum epoch cut, timescale, phase-folded waveform, Q and M, class (p. 3).

#### 3.1.1 Index definitions
Asymmetry index, `asymmetry_index_g`:
$$M = \frac{\langle m_{10\%} \rangle - m_{50\%}}{\sigma_m}$$
where $\langle m_{10\%}\rangle$ is the mean of the points in the upper and lower deciles, $m_{50\%}$ the median, $\sigma_m$ the standard deviation. In magnitudes, $M > 0$ means dips (faint outliers dominate), $M < 0$ bursts, $M \approx 0$ symmetric. M needs no timescale.

Periodicity index, `periodicity_index_g`:
$$Q = \frac{\sigma_r^2 - \langle \sigma^2 \rangle}{\sigma_m^2 - \langle \sigma^2 \rangle}$$
with $\sigma_r^2$ the variance of residuals after subtracting the waveform from the folded curve, $\sigma_m^2$ the variance of the raw curve, $\langle\sigma^2\rangle$ the mean squared photometric error. $Q \approx 0$ periodic, $Q \approx 1$ stochastic.

> [!math]- Derivation: why Q is the "fraction of unexplained intrinsic variance"
> Write each magnitude as $m_i = s(\phi_i) + n_i + e_i$, with $s$ the periodic waveform, $n_i$ the non-repeating intrinsic signal, $e_i$ the noise with variance $\sigma_i^2$. Assume the three are uncorrelated (my step).
> - Raw variance: $\sigma_m^2 = \mathrm{Var}(s) + \mathrm{Var}(n) + \langle\sigma^2\rangle$.
> - If the Savitzky-Golay waveform recovers $s$ exactly, the residuals are $r_i = n_i + e_i$, so $\sigma_r^2 = \mathrm{Var}(n) + \langle\sigma^2\rangle$.
> - Subtract the noise from both: $\sigma_r^2 - \langle\sigma^2\rangle = \mathrm{Var}(n)$ and $\sigma_m^2 - \langle\sigma^2\rangle = \mathrm{Var}(s) + \mathrm{Var}(n)$.
> - Hence $Q = \mathrm{Var}(n) / [\mathrm{Var}(s) + \mathrm{Var}(n)]$, which lies in [0, 1].
>
> Q leaves [0, 1] when the estimates break this ideal: if the waveform overfits noise, $\sigma_r^2 < \langle\sigma^2\rangle$ and the numerator goes negative. If $\sigma_m^2 \to \langle\sigma^2\rangle$, the denominator goes to zero and Q diverges. That is exactly the failure analysed in Sect. 5.1 (p. 10).

#### 3.1.2 Minimum number of epochs
Bootstrapping on 47,201 constant stars from `GVD_Merged_trainingset` (DR3 used the GAPS Andromeda field). The interquartile range is tracked as epochs are removed. The minimum count is where 95% of realisations deviate by less than 1$\sigma$ (34.1%) from the original IQR (p. 3-4).

| G range | DR4 minimum epochs | DR3 minimum epochs |
|---|---|---|
| G < 11 | 38 | 31 (outside 9.5-13.5) |
| 11 <= G < 12 | 54 | 62 (9.5 <= G <= 13.5) |
| G >= 12 | 38 | 62 up to 13.5, then 31 |

The higher count near G = 12 tracks a known instrumental feature, narrower in DR4 (p. 4).

#### 3.1.3 Timescale estimation
Two steps (p. 4):
1. **GLS periodogram** (Zechmeister and Kürster 2009), inverse-squared-error weights, fixed grid $f_{\min} = 0.001\ \mathrm{d^{-1}}$, $f_{\max} = 2.5\ \mathrm{d^{-1}}$ (about 1000 d to 0.4 d), $\Delta f = 5\times10^{-5}\ \mathrm{d^{-1}}$. Fixed grid allows the GPU periodogram and homogeneity over the sky. Baluev (2008) FAP of the highest peak, threshold 0.001.
2. **Structure function** if no significant period:
$$\mathrm{SF}(\tau) = \frac{1}{N(\tau)} \sum_{i>j} (m_i - m_j)^2 = C_0 + C_1 \left(1 - e^{-\tau/t_0}\right)$$
$N(\tau)$ pairs at lag $\tau = t_i - t_j$; $C_0$ noise floor, $C_1$ variability amplitude, $t_0$ turnover timescale. See [[Structure function and correlation function]].

> [!math]- Derivation: where the unimodal SF model comes from
> For a stationary process with variance $V$ and autocorrelation $\rho(\tau)$, $\langle (m(t+\tau) - m(t))^2\rangle = 2V[1 - \rho(\tau)]$ (my step, from expanding the square).
> For an exponential (damped random walk) autocorrelation $\rho(\tau) = e^{-\tau/t_0}$ this becomes $2V(1 - e^{-\tau/t_0})$, so $C_1 = 2V$.
> White measurement noise of variance $\sigma^2$ adds $2\sigma^2$ at every lag, which is the constant $C_0$.
> Limits: for $\tau \ll t_0$, $\mathrm{SF} \approx C_0 + C_1 \tau/t_0$ (linear rise); for $\tau \gg t_0$, $\mathrm{SF} \to C_0 + C_1$ (plateau). The turnover $t_0$ is taken as the characteristic timescale. The same model family is used for AGN in [[DPACP-267_Second_Gaia_Catalogue_of_Variable_AGN]].

SF fit details:
- Pairs binned in $\log_{10}\tau$ at 0.1 dex. Bins with fewer than 3 pairs widen symmetrically by 0.02 dex up to 0.3 dex, else discarded.
- Bin uncertainty: standard deviation of SF values in the bin over the square root of the number of pairs.
- MIGRAD minimisation, reduced $\chi^2$ in $\log_{10}$ space, bounds $t_0 \in [0.4, 2500]$ d, $C_0 \in [10^{-9}, 10^{-1}]$, $C_1 \in [10^{-5}, 100]$. Accepted if finite and inside bounds.

Decision: GLS FAP < 0.001 gives the GLS period as `timescale_g` (method in `timescale_method_g`). Else the SF $t_0$ if valid. Else no timescale and only M. `amplitude_g` (peak-to-peak of the observed series, not a fit) is stored for all. Timescale > 250 d means class L, so every Q uses at least 7-8 cycles in the 1800-2000 d DR4 light curves.

Four changes relative to the DR3 pilot (Mas et al. 2026), p. 4:

| Item | DR3 pilot | DR4 |
|---|---|---|
| GLS FAP threshold | 0.01 | 0.001 |
| SF adaptive binning | not triggered in most cases (design choice) | fully working |
| SF cost function | sum of squared residuals over data variance | reduced $\chi^2$ in $\log_{10}$ space |
| Long-trend threshold | half the light-curve duration (about 2 cycles) | fixed 250 d |
| Frequency grid | dynamic per source | fixed, finer step |

#### 3.1.4 Waveform estimation
Phase-fold at the timescale, Savitzky-Golay filter adapted to uneven sampling, window 25% of the epochs, second-order polynomial. Unchanged from DR3 (p. 4).

#### 3.1.5 Morphological classification
Cody et al. (2014) thresholds, unchanged, stored in `periodicity_asymmetry_class_g` (p. 4, Table 1):

| Class | Name | Q range | M range |
|---|---|---|---|
| P | Strictly periodic | < 0.11 | \|M\| <= 0.25 |
| EB | Eclipsing binary | < 0.11 | M > 0.25 |
| QPS | Quasi-periodic symmetric | 0.11-0.61 | \|M\| <= 0.25 |
| QPD | Quasi-periodic dipper | 0.11-0.61 | M > 0.25 |
| APD | Aperiodic dipper | > 0.61 | M > 0.25 |
| B | Burster | > 0.11 | M < -0.25 |
| S | Stochastic | > 0.61 | \|M\| <= 0.25 |
| L | Long-trend | timescale > 250 d | |

![gdr4 p250 example lightcurves](../../../assets/images/gdr4_p250_example_lightcurves.png)
*Fig. A.1 of DPACP-250, p. 14. One example per class: full light curve (top) and phase-folded curve (bottom). Compare the clean P and EB folds (Q = 0.01) with the noisy S fold (Q = 0.92), the single dip of QPD (M = 1.05), and the upward bursts of B (M = -0.83).*

### 3.2 Magnitude-slope analysis (path 2)
Variable extinction moves a star along the reddening vector (fainter and redder). Accretion gives CMD tracks steeper than the extinction vector (p. 5). G - GRP is used instead of GBP - GRP because YSOs are red and faint GBP is unreliable.

#### 3.2.1 Outlier rejection
Only 33 binned points per source (median), so one outlier can swing the slope. Hard rejection with the squared Mahalanobis distance in (G - GRP, G):
$$D^2 = (\mathbf{x} - \bar{\mathbf{x}})^\mathsf{T} \Sigma^{-1} (\mathbf{x} - \bar{\mathbf{x}}) > 16.3$$
with sample mean $\bar{\mathbf{x}}$ and covariance $\Sigma$. Under a bivariate Gaussian, $D^2 \sim \chi^2(2)$ and 16.3 is the 99.97th percentile.

> [!math]- Check of the 16.3 threshold (my step)
> For 2 degrees of freedom the $\chi^2$ survival function is $P(D^2 > x) = e^{-x/2}$. With $x = 16.3$: $e^{-8.15} \approx 2.9\times10^{-4}$, so the retained fraction is about 99.97%, as stated.

#### 3.2.2 Slope fitting
Fit $G = m (G - G_\mathrm{RP}) + c$ by ODR, because both axes have errors and ordinary least squares would bias the slope. Iteratively reweighted non-linear least squares (Levenberg-Marquardt). The variance of the orthogonal residual of point $i$ is approximated as
$$\sigma_{\perp,i}^2 = \frac{m^2 \sigma_{x,i}^2 + \sigma_{y,i}^2}{m^2 + 1}$$
Iterate until the slope changes by less than $10^{-6}$ or 20 iterations. The covariance is rescaled by the reduced $\chi^2$. If the covariance is singular (near-vertical tracks), axes are swapped, refitted, and transformed back. Output angle $\theta = \arctan(m)$ in radians (p. 5).

> [!math]- Derivation: orthogonal residual variance (my steps)
> The perpendicular distance of $(x_i, y_i)$ from $y = mx + c$ is $d_i = (y_i - m x_i - c)/\sqrt{1 + m^2}$.
> Propagate independent errors: $\mathrm{Var}(y_i - m x_i) = \sigma_{y,i}^2 + m^2\sigma_{x,i}^2$.
> Divide by $1 + m^2$: $\mathrm{Var}(d_i) = (m^2\sigma_{x,i}^2 + \sigma_{y,i}^2)/(m^2 + 1)$. Weights $w_i = 1/\mathrm{Var}(d_i)$ depend on $m$, hence the iteration.
> Note that $\theta = \pi/2 = 1.57$ is a vertical track: G changes with no change of G - GRP.

#### 3.2.3 Slope classification
`colour_label` only when: at least 20 binned points, peak-to-peak G amplitude > 0.1 mag, Spearman correlation between GRP and G >= 0.9. `slope_gvs_g_rp` and `slope_gvs_g_rp_error` are published for all. Categories set by visual inspection of several hundred light curves (p. 5, Table 3 p. 9):

| Label | $\theta$ (rad) | Behaviour | N | % |
|---|---|---|---|---|
| SB, Short brightening | 1.10-1.30 | burster-like brief brightenings | 644 | 4.0 |
| FA, Fluctuating accretion | 1.30-1.38 | alternating short brightening and dimming, symmetric | 2,410 | 14.9 |
| I, Intermediate | 1.38-1.48 | mixture of FA and CI | 8,547 | 52.9 |
| CI, Colour-independent | >= 1.48 | large G variability with small GRP variability, near-vertical | 4,541 | 28.1 |
| Total | | | 16,142 | 100.0 |

Sources with $\theta < 1.1$ get no label.

![gdr4 p250 slope categories](../../../assets/images/gdr4_p250_slope_categories.png)
*Fig. A.2 of DPACP-250, p. 15. One source per slope category. Left of each pair: G (green) and GRP (red) light curves, faint points unbinned. Right: CMD with the ODR line and $\theta$. Watch how the track steepens from SB ($\theta$ = 1.20) to CI ($\theta$ = 1.51), and the rejected outlier marked x in the FA panel.*

### 3.3 Post-processing quality filters
Applied after both paths (p. 5-6):

| Filter | Condition | Removed |
|---|---|---|
| Spurious signal (from `spurious_signal` table) | `\|phot_g_corr_ipd\| < 0.41` AND ( (`\|phot_g_corr_exf\| < 0.8` AND `phot_g_nobs_common_xp >= 10`) OR `phot_g_nobs_common_xp < 2` ) | about 40% |
| Scanning-law periods | ecliptic-latitude cuts in narrow GLS period ranges (Holl et al. 2023); SF sources kept if they have a G amplitude or a G vs G - GRP correlation | another 4% |
| Parallax quality | $\varpi/\sigma_\varpi > 5$ and $\exp(-0.3(G - 15) - 1) < \varpi$, G the median series magnitude | about 16% |
| SOS overlaps | known non-YSOs found in other SOS tables | fewer than 200 |

The spurious-signal coefficients are explained in [[Scan-angle spurious variability in Gaia light curves and the IPD and flux-excess correlations]] and [[Scan-angle spurious variability signals in Gaia DR4 and the spurious_signal table]]. The 10-pair requirement removes discrete features in the `phot_g_corr_ipd` vs `phot_g_corr_exf` plane. Sources without excess-factor values are kept because Q/M needs only G.

## 4. Results

### 4.1 General properties
- **CMD** (Fig. 1): most sources lie above the main sequence. About 1,000 sources sit between the white dwarf sequence and the main sequence in GBP - GRP but move to G - GRP > 2.5 in the G - GRP CMD: they are very red, about 170 SIMBAD matches, mostly OrionV* (p. 6).
- About 1,400 sources overlap the reddened red clump: some contamination, but no cut was applied, to keep known YSOs.
- About 11,750 sources at G - GRP = 1.7-2.3 lie with the constant stars; about 1,000 SIMBAD matches, mixed Star, RSCVnV*, LongPeriodV*_Candidate and many YSO types.
- **Sky** (Fig. 2): Orion, Taurus, Perseus, Ophiuchus, Sco-Cen, and the Galactic plane. The Galactic centre deficit (extinction) already existed in the 570k input.
- **Distances** with $d = 1/\varpi$, acceptable because all parallaxes are > 0.2 mas with relative error < 20%: peaks at 100-200 pc (Taurus, Ophiuchus, Sco-Cen) and 300-500 pc (Orion, Vela, Aquila, Polaris flare, Lacerta, Perseus); decline beyond 1.5 kpc; maximum around 5 kpc.
- 2,458 sources within 100 pc; 718 in SIMBAD, 95% Low-Mass*, Star or EmLine*; only 31 YSO types (e.g. EI, EM, EP Cha in $\eta$ Cha; ZZ Tau, V518 Ori, MP Mus). Mostly nearby M dwarfs or brown dwarfs.

![gdr4 p250 sky distribution](../../../assets/images/gdr4_p250_sky_distribution.png)
*Fig. 2 of DPACP-250, p. 7. Galactic Aitoff map of `vari_yso` (log density). The dense clumps are the nearby star-forming regions (Orion at lower right near l = 200-210, Taurus-Perseus near l = 160-170, Ophiuchus above the centre). The thin band is the more distant Galactic-plane population, and the hole at the centre is extinction.*

SIMBAD main types (1 arcsec, Table D.1, p. 18):

| Type | N | Type | N |
|---|---|---|---|
| Star | 17,264 | RSCVnV* | 1,765 |
| YSO_Candidate | 16,620 | BYDraV* | 703 |
| YSO | 6,051 | EclBin | 559 |
| OrionV* | 5,743 | Variable* | 396 |
| EmLine* | 4,714 | LongPeriodV*_Candidate | 330 |
| TTauri* | 3,629 | LongPeriodV* | 253 |
| Low-Mass* | 1,790 | Eruptive* / TTauri*_Candidate | 42 / 17 |

Total 60,637.

### 4.2 Variability characteristics

#### 4.2.1 Morphological classes
GLS gives most Q < 0.7, SF drives larger Q. Asymmetry is more frequent at larger Q (p. 6).

Not classified: 10,466 sources. Of these 4,376 failed the epoch cut (median G 19.1, median 29 epochs, against 17.8 and 79 for the catalogue), 45 got no timescale (only M), and 6,045 have Q out of range (4,390 with Q < 0, 1,655 with Q > 1) (p. 7).

Table 2 (p. 8):

| Class | N | DR4 % | DR3 % | DR4 with R >= 2, % |
|---|---|---|---|---|
| P | 4,465 | 2.1 | 1.0 | 1.8 |
| EB | 1,182 | 0.6 | 0.5 | 0.6 |
| QPS | 54,213 | 26.1 | 33.7 | 27.3 |
| QPD | 22,973 | 11.1 | 19.3 | 12.9 |
| APD | 17,413 | 8.4 | 3.9 | 9.1 |
| B | 36,037 | 17.3 | 18.6 | 19.2 |
| S | 40,305 | 19.4 | 5.3 | 15.9 |
| L | 31,287 | 15.1 | 17.6 | 13.2 |
| Total | 207,875 | 100 | 100 | 100 (167,842 retained) |

Why S quadruples and QPS/QPD drop: the stricter FAP and the longer baseline push marginal periodogram peaks to the SF, and the DR4 SF fit is accepted whenever finite and inside bounds (DR3 also discarded fits near the limits). SF sources occupy high Q, so they become S or APD rather than QPS. The doubling of P is the counterpart. Removing R < 2 sources changes class fractions by at most 3.5 percentage points, so noise does not explain the DR3 difference (p. 8).

![gdr4 p250 q m plane](../../../assets/images/gdr4_p250_q_m_plane.png)
*Fig. 4 of DPACP-250, p. 8. Periodicity (Q) versus asymmetry (M) density distribution for SOS YSOs, with contours split by timescale method: GLS (red, mainly Q < 0.7) and structure function (black, mainly Q > 0.7). Asymmetric bursts and dips are more common at larger Q.*

#### 4.2.2 Timescales and amplitudes
- GLS timescales show residual scanning-law artefacts and aliasing from 500 d up to the 1000 d grid limit.
- Amplitudes look bimodal: most at 0.05-0.5 mag (stochastic and quasi-periodic), a tail to several mag (bursters, aperiodic dippers).
- SF timescales pile up at the fit bounds: only $\tau = 0.55$-2000 d is realistic. These entries were kept (not nulled) for lack of time before delivery (p. 8).
- Rejecting $\tau$ within 5% of the bounds removes 38,897 sources, 37.3% of SF timescales (22,866 at the lower bound, 16,031 at the upper).
- With that filter and the DR3 long-trend definition: 67.8% of timescales in the rotation regime (0.5-16 d) and 25.0% in the intermediate regime (20-250 d), against 62% and 24% in DR3 (p. 9). The DR3 bimodality around 50-100 d is not reproduced: it was likely scanning-law driven.

![gdr4 p250 amplitude timescale](../../../assets/images/gdr4_p250_amplitude_timescale.png)
*Fig. 5 of DPACP-250, p. 8. Peak-to-peak G amplitude versus timescale for GLS (top) and structure function (bottom). Most sources lie at 0.05-0.5 mag, while dippers and bursters extend to several magnitudes. Vertical stripes in GLS are residual scanning-law aliases; spikes at 0.4 d and 2500 d in SF are fitting-bound pile-ups.*

![gdr4 p250 timescale hist](../../../assets/images/gdr4_p250_timescale_hist.png)
*Fig. 6 of DPACP-250, p. 9. Timescales of non-L sources by method. GLS (blue) peaks at 3-5 d and falls above 20 d, SF (red) is flat. The sum (grey) is one broad distribution, with no separate intermediate peak. Shaded: rotation (green) and intermediate (orange) regimes. The red spike at 0.4 d is the SF lower bound.*

Amplitude versus Q and M (Fig. 7, p. 9): larger amplitudes for aperiodic and asymmetric sources. Bursters ($M < 0$) plateau at 0.7-1 mag; dippers ($M > 0$) span about 0.3 to 4 mag, consistent with disk occultations (Fischer et al. 2023).

#### 4.2.3 Colour-magnitude slope
Most sources have slopes near zero with poor correlation and larger GRP than G variability (Fig. A.3). Two loci with positive correlation (p. 9):
- $\theta$ = 1.1-1.6: the physical locus used for labels;
- correlation 0.7-0.9 at $\theta \approx \pi/4 = 0.78$: an artefact. When GRP is flat, G and G - GRP differ only by a constant, so the points fall on a 45 degree line.

### 4.3 Overlaps and misclassification
Overlaps listed in `vari_summary` (p. 9-10):

| Other SOS table | Overlap |
|---|---|
| `vari_rotation_modulation` | 31,034 |
| `vari_short_timescale` | 12,972 |
| `vari_flaring_star` | 699 |
| `vari_pms_oscillator` | 214 (392 in the full PMS catalogue) |
| `vari_eclipsing_binary` | 40 |

Missing known YSOs (p. 10):
- V960 Mon (Gaia DR4 3101809648715338752) and V883 Ori (Gaia DR4 3016106909210376704): classified LPV, processed by the LPV SOS ([[DPACP-254_Long_Period_Variables]]).
- Gaia 18dvy (Gaia DR4 2059895933266183936): `prob_yso` 0.79 in Ovr, no best class.
- FU Ori (Gaia DR4 3336092864798790144): 0.95 in Ovr but 0.74 in OvrCv, which was the one used.
- V346 Nor (Gaia DR4 5943849809885902720): low Ovr probability, probably too few points.

## 5. Discussion

### 5.1 Reliability of the periodicity index
The code was frozen before production, so the paper documents the problem and gives a diagnostic instead of reprocessing (p. 10).
- All 4,390 Q < 0 sources have residual variance below the noise floor while total variance is above it. None has both terms negative.
- As $\sigma_m^2 \to \langle\sigma^2\rangle$, Q diverges.
- Diagnostic, Eq. 4:
$$R = \frac{\sigma_m^2}{\langle\sigma^2\rangle} \approx (\texttt{std\_dev\_over\_rms\_err\_mag\_g\_fov})^2$$
from `vari_summary`. It normalises by the mean squared error rather than the squared mean error; the difference is about 6% on average. RFOV G errors are the scatter of the per-CCD measurements, not formal errors.
- Q < 0 sources: median R = 1.65; all sources with Q: 4.66.
- Fig. B.1: R = 1.02 gives Q = -1.334 with no coherent fold; R = 14.72 gives Q = -0.025 with a clear periodic signal. R separates them, Q and amplitude do not (p. 11).

Extent (R < 2 called marginal):
- 34,896 sources, 19.1% of those with Q.
- Marginal fraction versus Q: minimum 8.4% near Q = 0.45, 100% at Q = -0.5, 54% at the top end. U-shaped between 0.11 and 0.61.
- Sign of Q is not a reliability boundary: 59.1% marginal in $-0.05 \le Q < 0$, 41.8% in $0 \le Q < 0.05$, 26.6% in $0.05 \le Q < 0.10$.
- Per class: QPD 6.0%, B 10.5%, APD 12.0%, EB 18.8%, P 33.8%, S 33.7%. Noise is symmetric, so noise-dominated sources land in the symmetric classes P and S.
- Magnitude drives it: almost none brighter than G = 16; 14.2% at 17-18, 30.4% at 18-19, 40.5% at 19-20. Marginal median G 18.68 (others 17.5), median GBP - GRP 3.16 (others 2.84).
- Epoch number and phase coverage show no dependence on Q or R.
- GLS timescales: median R 7.42, 9.5% marginal. SF timescales: median R 2.74, 32.5% marginal.
- Cutting R < 2 keeps 147,737 sources (80.9% of those with Q), still more than six times the 23,213 with Q in DR3.
- The slope labels are unaffected: labelled sources have median R 448 and none is marginal (the text says 15,179 labelled sources here, against 16,142 in Table 3; check p. 11-12).

![gdr4 p250 marginal fraction](../../../assets/images/gdr4_p250_marginal_fraction.png)
*Fig. 9 of DPACP-250, p. 11. Top: marginal fraction (R < 2) versus G, with source counts in grey. The fraction is zero to G = 16 and climbs to about 40% at G = 19-20. Bottom: $\log_{10} R$ by class, dotted line at R = 2. P and S (34%) are the least reliable, QPD (6%) the most.*

### 5.2 Comparison between the two pipeline approaches
Fig. 10 crosses colour labels with Q/M classes (p. 12). Bursters are most frequent in SB, as expected for accretion bursts. QPS is most common in FA and I, so accretion shapes even quasi-periodic curves. CI is dominated by APD then QPD. The methods agree in spirit but cannot cleanly separate mechanisms.

![gdr4 p250 colour vs qm](../../../assets/images/gdr4_p250_colour_vs_qm.png)
*Fig. 10 of DPACP-250, p. 12. Percentage of each colour label (rows, sum to 100%) per Q/M class. Read the SB row: B reaches 31.5%. Read the CI row: APD 28.9% and QPD 25.9%, the dipper classes.*

### 5.3 2MASS and unWISE cross-match
Uniform 2 arcsec radius; separations peak below 0.2 arcsec. unWISE fluxes converted to Vega magnitudes with zero point 22.5 for positive nanomaggie fluxes (p. 12, Table D.2 p. 18):

| Band | N | Median (mag) | Std of distribution (mag) |
|---|---|---|---|
| Gaia G | 218,341 | 17.78 | 1.50 |
| 2MASS J | 209,437 | 14.34 | 1.24 |
| 2MASS H | 209,437 | 13.55 | 1.29 |
| 2MASS Ks | 209,437 | 13.22 | 1.32 |
| unWISE W1 | 202,052 | 13.00 | 1.38 |
| unWISE W2 | 199,248 | 12.87 | 1.41 |

Median colours (all six bands): G - W2 = 4.74, J - W2 = 1.32, Ks - W2 = 0.32, W1 - W2 = 0.13. The small W1 - W2 says the sample is not dominated by embedded objects, though red tails show a subset with infrared excess. Extinction values from `gaia_source` exist for 218,020 sources (Fig. D.1-D.2, p. 17); see [[Monochromatic extinction A0 versus band extinctions AV and AG in Gaia DR4]].

### 5.4 Evolutionary status
- H - Ks versus W1 - W2 with Koenig and Leisawitz (2014) boundaries, W1 <= 13: of 79,291 sources, 9,166 (11.56%) in the Class II region and 367 (0.46%) in Class I, total 12.02%. Highest for APD (2,618/7,481, 35.00%). No W3, so this is region occupancy, not the full scheme (p. 12).
- Spectral index from an unweighted fit over Ks, W1, W2:
$$\alpha_\mathrm{IR} = \frac{d\log(\lambda F_\lambda)}{d\log\lambda}$$

| Interval | Boundaries | N of 147,436 | % |
|---|---|---|---|
| Class I-like | > +0.3 | 126 | 0.09 |
| Flat-like | -0.3 to +0.3 | 435 | 0.30 |
| Class II-like | -1.6 to -0.3 | 8,747 | 5.93 |
| Class III-like | <= -1.6 | 138,128 | 93.69 |
| of which thin-disc-like | -2.5 to -1.6 | 95,194 | 64.57 |
| of which photosphere-like | <= -2.5 | 42,934 | 29.12 |

These are not disk fractions: the slope uses uncorrected 2.16-4.60 µm photometry only.

## 6. Conclusions and DR5 plans
`vari_yso` gives timescales, amplitudes, Q/M classes and slope labels. Open issues: spurious GLS periods from the scanning law, SF edge convergence, sources without timescale. For DR5 (doubled baseline): Q/M on GBP and GRP, epoch XP spectra around H$\alpha$, and possibly RVS (Ca triplet) as accretion tracers (p. 13).

## Archive columns produced

| Column | Meaning |
|---|---|
| `periodicity_index_g` | Q in G |
| `asymmetry_index_g` | M in G |
| `timescale_g` | adopted timescale (d) |
| `timescale_method_g` | GLS or SF |
| `amplitude_g` | peak-to-peak G amplitude of the observed series |
| `periodicity_asymmetry_class_g` | P, EB, QPS, QPD, APD, B, S, L |
| `slope_gvs_g_rp`, `slope_gvs_g_rp_error` | ODR angle in (G - GRP, G) and its error |
| `colour_label` | SB, FA, I, CI |

Related inputs: `vari_classifier_result` (`prob_yso`, `classifier_best_class_name`), `vari_summary` (`std_dev_over_rms_err_mag_g_fov`), `spurious_signal` (`phot_g_corr_ipd`, `phot_g_corr_exf`, `phot_g_nobs_common_xp`).

## Using it
Reliable Q/M classes (untested):
```sql
SELECT y.source_id, y.periodicity_asymmetry_class_g, y.periodicity_index_g,
       y.asymmetry_index_g, y.timescale_g, y.timescale_method_g, y.amplitude_g,
       s.std_dev_over_rms_err_mag_g_fov
FROM gaiadr4.vari_yso AS y
JOIN gaiadr4.vari_summary AS s USING (source_id)
WHERE POWER(s.std_dev_over_rms_err_mag_g_fov, 2) >= 2
  AND y.periodicity_index_g BETWEEN 0 AND 1
```

Drop SF timescales at the fit bounds (untested):
```sql
SELECT source_id, timescale_g, amplitude_g
FROM gaiadr4.vari_yso
WHERE timescale_method_g = 'SF'          -- check the exact stored value in the datamodel
  AND timescale_g BETWEEN 0.55 AND 2000
```

Dippers with a colour label, for disk-occultation candidates (untested):
```sql
SELECT y.source_id, y.colour_label, y.slope_gvs_g_rp, y.asymmetry_index_g, g.parallax
FROM gaiadr4.vari_yso AS y
JOIN gaiadr4.gaia_source AS g USING (source_id)
WHERE y.periodicity_asymmetry_class_g IN ('QPD', 'APD')
  AND y.colour_label IS NOT NULL
  AND g.parallax < 10          -- drop the d < 100 pc M-dwarf contaminants
```

Python check of the slope angle (untested):
```python
import numpy as np
theta = df["slope_gvs_g_rp"]          # already an angle in radians
labelled = df[df["colour_label"].notna()]
artefact = df[np.abs(theta - np.pi/4) < 0.05]   # flat-GRP 45 degree locus, p. 9
```

## Comparison with DR3
- DR3: about $8\times10^4$ variable YSO candidates, no dedicated characterisation; DR4: 218,341 with Q/M and slope parameters (p. 2).
- Q index available for more than six times the 23,213 DR3 pilot sources, even after the R cut (p. 11).
- Epoch thresholds lower, FAP stricter, fixed 250 d long-trend limit, fixed GLS grid (table in Sect. 3.1.3).
- Class mix shifts towards S and APD (Table 2), and the 50-100 d timescale peak of DR3 disappears.

## Caveats and Known Limitations
- Q outside [0, 1]: 4,390 with Q < 0, 1,655 with Q > 1. More broadly 19.1% of Q values are marginal (R < 2). Cut on R (p. 10-11).
- Sources just above Q = 0 get a class, those just below do not, though equally reliable.
- P and S classes are the most noise-contaminated (about 34% marginal).
- SF timescales near 0.4 d and 2500 d are artefacts: use 0.55-2000 d. These were not nulled (p. 8).
- Residual scanning-law peaks in GLS timescales where no ecliptic-latitude cut could isolate them (Fig. C.1, peaks near 50, 100, 200 d were removed; p. 17). The pre-cut distribution is not in the archive.
- GLS aliasing between 500 and 1000 d.
- Some amplitudes are inflated by outliers the operators missed.
- Contamination: d < 100 pc mostly M dwarfs and brown dwarfs; about 1,400 near the reddened red clump; Star is the top SIMBAD type.
- Incompleteness: FUors and other known YSOs missing (classified LPV, or below 0.8 probability). The sample is not a census.
- $\theta \approx 0.78$ with correlation 0.7-0.9 is a flat-GRP artefact, not a physical track.
- 4,376 faint sources have no Q/M at all, only slope.
- Text gives 15,179 labelled sources in Sect. 5.1.4 versus 16,142 in Table 3 (check p. 11).

## Thesis angle
- **Astrometric jitter around young stars.** Variable YSOs can shift the photocentre if a companion or disk contributes variable light ([[Variability-induced movers, photocentre motion from a variable component of an unresolved binary]]). For any young star with an astrometric planet candidate in [[DPACP-292_The_Exoplanet_Candidate_Catalogue]] or [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery]], check `vari_yso` and flag large `amplitude_g` and dipper classes.
- **Selection.** Use `vari_yso` joined to `vari_summary` with R >= 2 and $\varpi/\sigma_\varpi > 5$ (already applied). Avoid d < 100 pc unless kinematically confirmed young.
- **Young planet hosts.** Dippers (QPD, APD; CI label) indicate inclined inner disks, so these are geometry-constrained targets where a transiting or astrometric companion would be close to the disk plane.
- **Open.** No Q/M in GBP or GRP until DR5; no H$\alpha$ epoch information yet; SF timescale reliability is limited; completeness for FUors is poor.
- Pair with [[DPACP-276_PMS_Oscillators]] for intermediate-mass PMS pulsators, and with the RUWE and acceleration solutions for binarity ([[Acceleration and jerk solutions for long-period astrometric binaries, the JerkColour model and significances s7 and s9]]).

## Points to remember
- `vari_yso`: 218,341 sources from Ovr (or OvrCv) `prob_yso` > 0.8; Multiclass rejected because of scanning-law artefacts.
- Two paths: Q/M morphology in G, and ODR slope in (G - GRP, G).
- M > 0 dips, M < 0 bursts; Q near 0 periodic, near 1 stochastic.
- Timescale: GLS with FAP < 0.001 on 0.4-1000 d, else SF turnover $t_0$ in [0.4, 2500] d. Above 250 d the class is L.
- Eight classes, QPS most common (26.1%), S 19.4%, B 17.3%.
- Q is unreliable near the noise floor. Use $R = (\texttt{std\_dev\_over\_rms\_err\_mag\_g\_fov})^2 \ge 2$; 19.1% of Q values fail it.
- SF timescales trustworthy only in 0.55-2000 d.
- Colour labels SB, FA, I, CI only for 16,142 sources with >= 20 points, amplitude > 0.1 mag, Spearman >= 0.9.
- Bursters plateau at 0.7-1 mag; dippers reach 3-4 mag.
- Quality filters: spurious signal (-40%), scanning-law periods (-4%), parallax (-16%).
- Nearby (< 100 pc) sources are mostly M dwarfs; FU Ori itself is missing.
- Infrared: only 12.02% of W1 <= 13 sources sit in Class I/II colour regions.

## Questions to check yourself
1. Why did the YSO SOS exclude the `Multiclass` classifier and rely only on `Ovr` (`OvrCv`)?
2. How are M and Q defined, and what behaviours correspond to positive and negative M?
3. Show that Q is the fraction of intrinsic variance not explained by the waveform, and say when it leaves [0, 1].
4. Why was the long-trend threshold fixed at 250 d in DR4 instead of half the light-curve duration?
5. Why does the slope analysis use G - GRP instead of GBP - GRP, and why ODR instead of ordinary least squares?
6. What does $\theta = 1.57$ rad mean, and what produces the locus at $\theta \approx 0.78$?
7. What is R, which archive column gives it, and why does it work better than Q itself as a reliability flag?
8. Why are the P and S classes the most noise-contaminated?
9. Why did the S fraction rise from 5.3% (DR3) to 19.4% (DR4)?
10. Which SF timescale range is reliable, and how many SF timescales sit at the bounds?
11. Why are most `vari_yso` sources within 100 pc likely contaminants?
12. Why is FU Ori not in `vari_yso`?

> [!example]- Answers
> 1. Its YSOs, even at p > 0.99, scattered over the sky along scanning-law patterns (p. 2).
> 2. $M = (\langle m_{10\%}\rangle - m_{50\%})/\sigma_m$; $Q = (\sigma_r^2 - \langle\sigma^2\rangle)/(\sigma_m^2 - \langle\sigma^2\rangle)$. M > 0 dipping, M < 0 bursting (magnitudes) (p. 3).
> 3. With $m = s + n + e$ uncorrelated, $Q = \mathrm{Var}(n)/[\mathrm{Var}(s) + \mathrm{Var}(n)]$. It leaves [0, 1] when the waveform overfits ($\sigma_r^2 < \langle\sigma^2\rangle$) or when $\sigma_m^2 \to \langle\sigma^2\rangle$ (derivation above, p. 10).
> 4. The half-duration rule was inhomogeneous over the sky and allowed only about two cycles; 250 d gives 7-8 cycles in 1800-2000 d (p. 4).
> 5. YSOs are red and faint GBP is unreliable; both axes have errors, so OLS biases the slope (p. 5).
> 6. A vertical CMD track, G varies with no colour change. The 0.78 locus appears when GRP is flat, so G and G - GRP differ only by a constant (p. 9).
> 7. $R = \sigma_m^2/\langle\sigma^2\rangle \approx$ (`std_dev_over_rms_err_mag_g_fov`)$^2$ from `vari_summary`. It measures how far variance exceeds noise; Q can look fine or negative for both good and bad sources (p. 10-11).
> 8. Both require |M| <= 0.25 and photometric noise is symmetric, so noise-dominated curves fall there; about 34% marginal (p. 11).
> 9. Stricter FAP and longer baseline send more sources to the SF, whose fits are always accepted when in bounds and give high Q (p. 7-8).
> 10. 0.55-2000 d; 38,897 (37.3%) are within 5% of the bounds (p. 8).
> 11. Of 718 SIMBAD matches among 2,458, 95% are Low-Mass*, Star or EmLine*; only 31 are YSO types (p. 6).
> 12. Its OvrCv `prob_yso` was 0.74, below the 0.8 threshold, though Ovr gave 0.95 (p. 10).

## Linked References
- [[Young stellar object disks]]
- [[YSO variability in Gaia DR4, Q-M morphology, colour-magnitude slopes and PMS oscillators]]
- [[Periodicity index Q diverges near the photometric noise floor, so cut on the variance ratio R]]
- [[Structure function and correlation function]]
- [[Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class]]
- [[Scan-angle spurious variability in Gaia light curves and the IPD and flux-excess correlations]]
- [[Gaia DR4 variability pipeline, general detection, supervised classification and specific object studies]]
- [[DPACP-258_Supervised_Classification_of_Variable_Sources]]
- [[DPACP-276_PMS_Oscillators]]
- [[DPACP-254_Long_Period_Variables]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
