---
layout: "default"
title: "DPACP-275 Cepheids"
---
# DPACP-275 Cepheids

## Metadata
- Authors: V. Ripepi, R. Molinaro, G. Clementini, S. Leccia, M. Marconi, A. Garofalo, et al. (26 authors, last L. Eyer).
- Title as printed: "Gaia Data Release 4. Specific processing and validation of all-sky RR Lyrae and Cepheid stars - The Cepheid sample".
- Journal: A&A, Gaia DR4 special issue, manuscript no. output.
- Status as printed: A&A proofs, dated 25 November 2026 (the header still prints placeholder TeX dates "Received September 15, 1996; accepted March 16, 1997").
- PDF: DR4-DPACP-275-CepheidsDR4_presentation_paper.pdf
- Companion papers: [[DPACP-274_RR_Lyrae]] (same SOS Cep&RRL pipeline, RR Lyrae branch), [[DPACP-277_Pulsating_Stars]] (performance verification).
- Documentation chapter: [[10_Variability_Processing]].

> **Source check (2026-12-02, pass 2).** Read: abstract, introduction and pipeline changes Sect. 2.1-2.9 (p. 1-7), input data Sect. 3 (p. 7-8), visual inspection, multi-mode and final classification Sect. 4 (p. 8-10), sample properties Sect. 5 (p. 10-17, text and captions, not every table row), validation Sect. 6 and conclusions (p. 17-21). Appendices A-B only through captions. All numbers are from the paper.

## Executive Summary
`vari_cepheid` contains 19,339 entries; after visual re-analysis 30 are non-Cepheids, leaving 19,309 verified Cepheids: classical (DCEP), type II (T2CEP: BLHER, WVIR, RVTAU) and anomalous (ACEP). There are 1,174 sources with no SIMBAD counterpart and 1,095 multi-mode DCEPs; the sample includes more than 4,200 Galactic DCEPs. DR4 adds an NGC 6822 region, second-overtone DCEP relations, Galactic $A_G$ from a period-colour relation, photometric metallicities for DCEP_F and DCEP_1O, quality flags, consolidation into `gaia_source`, and an RV binarity module that fits pulsation and Keplerian orbit together. That module finds 73 binary candidates, 30 of them new, some missed or mis-solved by the generic NSS pipeline because it locked onto the pulsation. Background: [[Cepheid period-luminosity relation]], [[Variable stars as standard candles]].

### Key numbers

| Quantity | Value | Page |
|---|---|---|
| Entries in `vari_cepheid` | 19,339 | p. 9 |
| Verified Cepheids | 19,309 (18,455 OK, 854 UNCERTAIN) | p. 9-10 |
| Non-Cepheids found | 30 (16 binaries, 10 RRL, 4 too noisy, flag REJECTED) | p. 9 |
| Classification revised | 1,523 (1,281 OK, 242 UNCERTAIN), about 8% | p. 9 |
| Pulsation mode changed | 1,019 (919 OK, 100 UNCERTAIN) | p. 9 |
| Multi-mode DCEPs | 1,095 (451 added by re-analysis) | p. 9 |
| Overlap with `vari_rrlyrae` | 364 | p. 9 |
| Mean G epochs | 84 ($\sigma$ about 24) | p. 10 |
| Mean RV epochs | about 28 ($\sigma$ about 14) | p. 10 |
| Consolidated G+BP+RP / G only / RV | 12,092 / 3,361 / 838 | p. 6 |
| Binary candidates | 73 (46 trends, 27 orbits); 30 new | p. 19-20 |

Regional counts as given in the first pass (abstract, p. 1): LMC 4,965, SMC 4,817, M31 685, M33 362, NGC 6822 59, All Sky 8,421 (check against Table 6, p. 10).

## 1. Introduction
Cepheids are the primary rung of the extragalactic distance ladder through the Leavitt (PL) law; Gaia gives parallaxes, multi-band light curves and RVs together. DR3 published the previous SOS Cepheid catalogue; DR4 doubles the baseline (p. 1-2).

## 2. Changes in the pipeline since DR3

### 2.1 Subregions in the sky
LMC, SMC, M31, M33, NGC 6822 (new) and All Sky (Milky Way plus other Local Group and Local Volume galaxies). In external galaxies apparent PL/PW relations test membership; Milky Way stars use absolute magnitudes from zero-point-corrected DR4 parallaxes (Table 1, p. 2-3). See [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]].

### 2.2 Interstellar absorption from period-colour relations
Calibrated on 376 Milky Way DCEPs with Groenewegen (2018) reddenings, $E(G_\mathrm{BP} - G_\mathrm{RP}) = 1.34\,E(B-V)$ (p. 3):
$$(G_\mathrm{BP} - G_\mathrm{RP})_0^\mathrm{MW} = (0.881 \pm 0.003) + (0.318 \pm 0.009)(\log P - 1.0), \qquad \sigma = 0.063\ \mathrm{mag}$$
$$A_G = 2.00\,E(G_\mathrm{BP} - G_\mathrm{RP}), \qquad E(B-V) = 0.373\,A_G$$

> [!math]- Derivation: from a period-colour relation to $A_G$ (my steps)
> 1. Observed colour $c = (G_\mathrm{BP} - G_\mathrm{RP})$ from intensity-averaged magnitudes.
> 2. Intrinsic colour predicted from the period: $c_0 = 0.881 + 0.318(\log P - 1)$.
> 3. Excess $E = c - c_0$. Scatter of the relation (0.063 mag) is the floor of the error on $E$.
> 4. $A_G = 2.00\,E$, so the floor on $A_G$ is about $2 \times 0.063 = 0.13$ mag per star.
> 5. Consistency: $E(B-V) = E/1.34$ and $A_G = 2.00 E = 2.68\,E(B-V)$, so $E(B-V) = A_G/2.68 = 0.373\,A_G$, as printed.
> The method works because Cepheid colour at given period has small scatter (narrow instability strip at fixed period).

### 2.3 Binarity analysis
Applied to stars with more than 30 RV epochs (p. 3-4).

#### 2.3.1 Trend analysis
Subtract a Fourier pulsation model from the RVs, fit residuals linearly in time, and set `binarity_flag` = True if $\lvert\beta\rvert/\sigma_\beta > 3.5$. Threshold calibrated on 65 known binary and 58 single Cepheids.

![gdr4 p275 trend snr](../../../assets/images/gdr4_p275_trend_snr.png)
*Fig. 1 of DPACP-275, p. 3. Slope S/N of RV residual trends for known binaries (orange) and single Cepheids (blue). Single stars stay below 3.5, but most known binaries also do: the trend test is pure but very incomplete, because long orbits (years) produce trends only if the baseline catches the right part.*

#### 2.3.2 Fit of the orbit and pulsation
Joint model (p. 4):
$$V(t_j) = V_\gamma + \sum_{i=1}^{n} A_i \cos(2 i \pi \phi_j + \Phi_i) + K\left[\cos(\omega + v(t_j)) + e\cos\omega\right]$$
with pulsation phase $\phi_j$, Fourier amplitudes $A_i$ and phases $\Phi_i$, systemic velocity $V_\gamma$, semi-amplitude $K$, eccentricity $e$, argument of periastron $\omega$ and true anomaly $v(t_j)$. Linearised following Gallenne et al. (2018). Accepted only if $200 \le P_\mathrm{orb} \le 2000$ d, $0.015 \le e \le 0.85$, $10 \le K \le 20$ km/s, $K/\sigma_K \ge 3$; errors from 100 bootstrap resamplings.

> [!math]- Derivation: the Keplerian term and why $\omega$ is ill-defined at small $e$ (my steps, standard celestial mechanics)
> Mean anomaly $M = 2\pi(t - T_0)/P_\mathrm{orb}$; Kepler's equation $M = E - e\sin E$; true anomaly $\tan(v/2) = \sqrt{(1+e)/(1-e)}\,\tan(E/2)$.
> The line-of-sight velocity of the Cepheid is $K[\cos(\omega + v) + e\cos\omega]$ with $K = \frac{2\pi a_1\sin i}{P_\mathrm{orb}\sqrt{1-e^2}}$.
> For $e \to 0$, $v \to M$ and the curve becomes $K\cos(\omega + M)$: only the sum $\omega + M$, i.e. $\omega - 2\pi T_0/P$, is constrained. $\omega$ and $T_0$ become degenerate, so a reported $\omega$ with small error is not meaningful for near-circular orbits (the caveat on p. 19-20). The same degeneracy explains the scatter in the $T_0$ and $\omega$ panels of Fig. 20.
> The mass function follows from $K$: $f(M) = \frac{P_\mathrm{orb} K^3 (1-e^2)^{3/2}}{2\pi G}$. With the accepted window $K$ = 10-20 km/s and $P_\mathrm{orb}$ = 200-2000 d, these are stellar companions, far above planetary signals.

![gdr4 p275 binary disentangling](../../../assets/images/gdr4_p275_binary_disentangling.png)
*Fig. 2 of DPACP-275, p. 5. Joint pulsation-orbit disentangling for binary Cepheid Gaia DR4 506797039902075776: raw RV folded on pulsation period (top), isolated Keplerian orbital RV (middle), and clean pulsation RV after subtracting the orbit (bottom).*

### 2.4 Metallicity
DCEP_F: updated fourth-order polynomial in G and RP Fourier amplitudes and ratios. DCEP_1O: new linear relation in `ampG`, $A_1^G$, $\phi_{21}^G$, $\phi_{21}^\mathrm{RP}$ and $\phi_\mathrm{rise}$ (p. 4-5). Coefficients: see p. 4-5.

### 2.5 New period-luminosity relations
PW classification relations recalibrated on Galactic Cepheids with RUWE < 1.4 and DR4 zero-point-corrected parallaxes (Table 2). Zero points are 0.10-0.23 mag brighter than in DR3, self-consistent with DR4 parallaxes (p. 5). See [[DR4 Cepheid and RR Lyrae period-Wesenheit relations and consolidated intensity-averaged photometry]].

### 2.6 PL and PW relations for second-overtone DCEPs
Using OGLE 2O classifications, single-mode DCEP_2O plus multi-mode stars with dominant 2O: 335 in the LMC and 322 in the SMC with full three-band photometry. No Milky Way calibration (too few known 2O). Table 3 (p. 6):

| Galaxy | Relation | Slope | Zero point | rms | N |
|---|---|---|---|---|---|
| SMC | PW | -3.605 ± 0.127 | 15.705 ± 0.029 | 0.171 | 322 |
| SMC | PL (G) | -3.530 ± 0.188 | 16.784 ± 0.048 | 0.251 | 322 |
| LMC | PW | -3.487 ± 0.043 | 15.158 ± 0.010 | 0.101 | 335 |
| LMC | PL (G) | -3.435 ± 0.071 | 16.419 ± 0.019 | 0.182 | 335 |

The galaxy assignment of the rows follows the order of the extracted table (check p. 6). The PW scatter is smaller than PL scatter in both galaxies, as expected from removing reddening and part of the instability-strip width.

### 2.7 Quality flags
Phase uniformity index (Madore and Freedman 2005), well sampled if UI > 0.95:
$$\mathrm{UI} = \frac{N}{N-1}\left[1 - \sum_{l=1}^{N}(\phi_{l+1} - \phi_l)^2\right]$$
and `lc_quality_flag_x` (ratio of data dispersion to model residuals; above 3 is high quality) for G, BP, RP, GRVS and RV (p. 6).

> [!math]- Derivation: limits of UI (my steps)
> Sort the $N$ phases in [0, 1) and close the circle ($\phi_{N+1} = \phi_1 + 1$), so the gaps sum to 1.
> Perfectly even sampling: every gap is $1/N$, $\sum \Delta\phi^2 = N \cdot N^{-2} = 1/N$, so $\mathrm{UI} = \frac{N}{N-1}(1 - 1/N) = 1$.
> All points at one phase: one gap of 1, the others 0, $\sum\Delta\phi^2 = 1$, so $\mathrm{UI} = 0$.
> UI > 0.95 therefore means the gap structure is close to even. It catches the scanning-law case of many epochs bunched at a few phases, which a large $N$ alone does not reveal.

### 2.8 Consolidated sources
12,092 consolidated in G, BP and RP (`eligibility_flag_phot_all`), 3,361 in G only (`eligibility_flag_phot`), 838 in RV (`eligibility_flag_rv`); GRVS not consolidated (p. 6).

### 2.9 Model convergence and fallback
Fourier models that do not converge or exceed 2.2 mag (light) or 100 km/s (RV) peak-to-peak are rejected; then the mean magnitude is the intensity average of the observations and the RV the simple mean. `phi_rise` (minimum to next maximum, Schmidt 1991): about 0.1-0.2 for skewed curves, above 0.2 for sinusoidal ones (p. 7).

## 3. Application to the DR4 data
- G, BP, RP, GRVS photometry and RVs; epoch RVs only for `external_apparent_grvs` <= 14 (p. 7).
- Candidates from supervised classification ([[DPACP-258_Supervised_Classification_of_Variable_Sources]]). A low probability level of 0.3 recovers about 19K literature Cepheids. 97% of known Cepheids have classifier probability 0.90-1.0 (93% above 0.99), so new candidates were taken from > 0.99 descending to 0.90.
- At least 12 G epochs needed; BP and RP modelled if they have at least 12. In the LMC, SMC, M31, M33 and NGC 6822 only G is used (uniform reddening).
- A scan-angle artefact cut on IPD-based parameters with upper threshold -0.7 (check p. 8 for the exact parameter); see [[Scan-angle spurious variability signals in Gaia DR4 and the spurious_signal table]]. More than 7,000 new candidates remained for visual inspection.

## 4. Visual inspection and correction

### 4.1 Visual inspection
- Clouds: known OGLE Cepheids exempt if period agrees within 1%. M31 and M33: same 1% rule. NGC 6822: all inspected. All Sky: everything, since literature types are often unreliable (p. 8).
- Diagnostics: light curves in all bands, P-R21, P-R31, P-$\phi_{21}$, P-$\phi_{31}$, PL and PW position, amplitude ratios Amp(GBP)/Amp(GRP) and Amp(G)/Amp(GRP). M31, M33, NGC 6822 (G of about 20-21) use only G and PL.
- Hard cases: DCEP_1O and ACEP_1O versus RRc (P < 0.4 d) and RRab (0.85 < P < 1.0 d) when parallax errors exceed 10-20%; DCEP_1O versus ACEP_1O near 0.7-0.8 d; ACEP_F versus RRab near 0.6 d and versus DCEP_F at 1.0-1.4 d.
- Contact binaries mimic DCEP_1O and sometimes WVIR: fold at P and 2P and check amplitude ratios.
- **New: CMD loops.** Folded G versus (GBP - GRP) loops. Radial pulsators have loops whose major axis is inclined at about 60-65 deg (phase lag between radius and temperature changes); binaries give near-vertical tracks of 80-90 deg. Plotted for 2,082 pulsators with `lc_quality_flag` > 7 and UI > 0.95. 1O pulsators have narrow loops of nearly zero area; T2CEPs trace wider loops (p. 8).

![gdr4 p275 loop area angle](../../../assets/images/gdr4_p275_loop_area_angle.png)
*Fig. 4 of DPACP-275, p. 8. Loop area in the G versus GBP - GRP plane against the major-axis slope angle, for DCEP, ACEP, BLHER and WVIR. All pulsators cluster at 50-68 deg; 1O stars (blue) have near-zero area; WVIR have the largest loops. Eclipsing binaries would sit at 80-90 deg, empty here.*

> [!math]- Why pulsators make inclined loops and eclipses do not (my steps)
> A pulsator changes both radius $R$ and $T_\mathrm{eff}$: $L \propto R^2T^4$. Colour tracks $T$, magnitude tracks $L$. Because $R$ and $T$ do not peak at the same phase, brightness and colour trace an ellipse (a loop) rather than a line; its tilt reflects $dM/d(\mathrm{colour})$ along the cycle.
> A contact binary at roughly constant temperature changes projected area only, so G varies with little colour change: a near-vertical line in the CMD (the same logic as the colour-independent slope class for YSOs in [[DPACP-250_Variable_YSOs]]).

### 4.2 Multi-mode Cepheids
Sources with excess scatter were re-analysed for a second mode: F-test p < 0.01 and $\Delta$AIC > 10; bootstrap period errors. 451 new multi-mode DCEPs, total 1,095 (Table 4) (p. 9).

### 4.3 Final classification
19,339 initial; 30 non-Cepheids (classification flag REJECTED); 19,309 verified. Classification flag OK for 18,455, UNCERTAIN for 854, of which 754 in All Sky; more than 30% of UNCERTAIN have periods of 0.6-1 d where types and RRLs overlap. 364 double members with `vari_rrlyrae` (Table 7). Against SIMBAD (2.5 arcsec): 123 generic variables now Cepheids (89 OK, 34 UNCERTAIN), 979 with another SIMBAD type (640 OK, 339 UNCERTAIN), 1,174 without SIMBAD counterpart (845 OK, 329 UNCERTAIN) (p. 9-10).

Classes in Table 5: DCEP_F, DCEP_1O, DCEP_2O, multi-mode (e.g. DCEP_1O2O), ACEP_F, ACEP_1O, BLHER, WVIR, RVTAU, plus BINARY, RRL, NONE for rejected.

## 5. Properties of the DR4 Cepheids

### 5.1 Number of epochs
Mean 84 G epochs ($\sigma$ about 24); MW 87, LMC 85, SMC 84; M31 50, M33 57, NGC 6822 41. RV: about 28 epochs; about 3,448 (MW), 316 (LMC), 114 (SMC) Cepheids with RV series (p. 10).

### 5.2 Spatial distribution
T2CEPs in all Galactic components, concentrated in the bulge; ACEPs and T2CEPs in the Clouds follow the old spheroids. M31 DCEPs trace the spiral arms; M31 also has 12 RVTAU (11 OK, 1 UNCERTAIN); NGC 6822 has one RVTAU and one UNCERTAIN WVIR. DCEP_F found in NGC 2366 and NGC 2976 (M81 group, 3.3 and 3.6 Mpc) (p. 10-11, p. 17).

### 5.3 Period-amplitude relations
DCEP_1O at shorter periods and lower amplitudes than DCEP_F; the Hertzsprung progression shows as an amplitude dip near P = 10 d. Distant galaxies are dominated by P > 10 d bright Cepheids (selection) (p. 11).

![gdr4 p275 pa dceps](../../../assets/images/gdr4_p275_pa_dceps.png)
*Fig. 5 of DPACP-275, p. 11. G-band period-amplitude diagrams of DCEPs in six galaxies (red F, blue 1O, cyan multi-mode). Note the amplitude dip near 10 d in the MW and LMC (Hertzsprung progression) and how M31, M33 and NGC 6822 only show long-period Cepheids.*

### 5.4 Amplitude ratios
- Photometric ratios Amp(GBP)/Amp(GRP), Amp(G)/Amp(GRP), Amp(G)/Amp(GBP) for `lc_quality_flag` > 5 depend on period, fitted as Ratio = $a\log_{10}P + b$, and differ with host metallicity. Extinction compresses amplitudes ($A_\mathrm{obs} = A_\mathrm{int} + \Delta A_\lambda$, $\Delta A_\lambda < 0$); the ratio shifts would be about -0.063, -0.040 and -0.007. DCEP_F ratios show a dip at P about 10 d and a rise to 15-20 d (p. 12-13).
- RV scaling: median $A_G/A_\mathrm{RV}$ of 1.35 (DCEP_F) and 1.38 (DCEP_1O) in units of 100 mag/(km/s) as plotted, scaled MAD about 0.25, for `lc_quality_flag` > 5 and `eligibility_flag_rv` True. Useful to scale RV templates and get the systemic velocity from one or two spectra (check units on p. 13).

### 5.5 Fourier parameters
$R_{k1} = A_k/A_1$ and $\phi_{k1} = \phi_k - k\phi_1$. Overtones have lower R21, R31 and tight sequences; the Hertzsprung progression is clearest in $\phi_{21}$; RVTAU have large R scatter from alternating minima (p. 13-14).

### 5.6 PL and PW relations
Milky Way absolute $W$ with $\varpi/\sigma_\varpi \ge 10$ and astrometric cuts; LMC sequences clean by type and mode; SMC broadened by line-of-sight depth. M31, M33, NGC 6822 only apparent G PL, flattening at the faint end (p. 14-15).

![gdr4 p275 pw mw lmc smc](../../../assets/images/gdr4_p275_pw_mw_lmc_smc.png)
*Fig. 11 of DPACP-275, p. 14. Period-Wesenheit relations for DR4 Cepheids in the Milky Way (top, absolute $W_{\mathrm{abs}}$ with $\varpi/\sigma_\varpi \ge 10$ and astrometric quality cuts), LMC (middle, apparent $W$), and SMC (bottom, apparent $W$). LMC sequences separate cleanly by type and mode, while SMC sequences broaden due to line-of-sight depth.*

### 5.7-5.9 CMDs, RVs, multi-mode properties
MW CMD spreads diagonally from reddening (Fig. 13). Average RVs mapped on the sky (Fig. A.15). Petersen diagram of double-mode DCEPs (Fig. 16); F/2O ratios may come from 1O periods with non-linear modes. SOS metallicity distributions trace the enrichment of SMC, LMC and MW (Fig. 17). A smoothed Galactocentric $A(G)$ map (Gaussian kernel 0.5 kpc, Sun at $R_\mathrm{gc}$ = 8.18 kpc) is shown in Fig. 18 (p. 15-17).

## 6. Validation

### 6.1 Classification against OGLE-IV
- Completeness: 90.7% (MW/All Sky), 96.0% (LMC), 94.9% (SMC); at least 96% for Galactic DCEPs against Pietrukowicz et al. (2021) (p. 18).
- Missing: very bright stars without reliable parallaxes (Polaris, $\beta$ Dor); most of the 671 non-alias missing OGLE Cepheids in crowded bulge and Cloud cores where BP/RP fail.
- Classification recall above 97% for the dominant DCEP subtypes in all three regions (12,574 OGLE matches).

### 6.2 RV validation
Against `all_source_rvs` for 3,743 stars: robust $\sigma$ = 4.8 km/s, 483 (13%) beyond 3$\sigma$. For 798 consolidated (`eligibility_flag_rv` True): $\sigma$ = 3.1 km/s, 16 (2%) outliers. Epoch RV curves match VELOCE with no shift (p. 18-19).

### 6.3 Metallicities
Robust reduced-major-axis fit against Trentin et al. (2026) high-resolution abundances, 10,000 bootstrap iterations:
$$[\mathrm{Fe/H}]_\mathrm{T26} = (1.367 \pm 0.141)\,[\mathrm{Fe/H}]_\mathrm{SOS} + (0.025 \pm 0.041), \qquad \mathrm{RMS} = 0.293\ \mathrm{dex}$$
The slope above 1 shows SOS metallicities compress the true range (p. 19).

> [!math]- Derivation: robust RMA slope and what slope 1.367 means (my steps)
> RMA line through the bivariate medians with slope $b = \mathrm{sign}(r)\,s_y/s_x$, where $s$ are scale-normalised MADs. Unlike OLS ($b = r s_y/s_x$), it is symmetric in $x$ and $y$ and not attenuated by errors in $x$.
> A slope of 1.367 means a 1 dex spread in SOS [Fe/H] corresponds to 1.37 dex in spectroscopic [Fe/H]. A Galactic gradient measured from raw SOS values would be about 1/1.367 = 0.73 of the true one, so rescale before gradient work.

### 6.4 Binarity validation
- 73 candidates: 46 linear trends, 27 full orbits (p. 19-20).
- **VELOCE**: six common orbits agree 1:1 in $P_\mathrm{orb}$, $e$ and $K$.
- **NSS two-body orbits**: 15 in common after removing cases where NSS fitted the pulsation as an orbit. Periods agree well; SOS tends to slightly lower $e$; $T_0$ and $\omega$ scatter.
- **New**: 30 candidates (12 orbits, 18 trends), including systems where NSS locked onto the pulsation period.

![gdr4 p275 sos vs nss](../../../assets/images/gdr4_p275_sos_vs_nss.png)
*Fig. 20 of DPACP-275, p. 20. SOS orbital parameters (y) against Gaia DR4 NSS (x) for common binary Cepheids. $P_\mathrm{orb}$ lies on the 1:1 line (one outlier at long period), $e$ mostly agrees, while $T_0$ and $\omega$ scatter widely: the degeneracy expected for low-eccentricity orbits.*

## 7. Conclusions
19,309 verified Cepheids, the most complete Galactic DCEP inventory to date, with consolidated photometry, metallicities, $A_G$ and binarity information (p. 21).

## Archive columns (selection, names as printed)

| Column | Meaning |
|---|---|
| `binarity_flag` | RV residual trend S/N > 3.5 |
| orbital parameters ($P_\mathrm{orb}$, $e$, $\omega$, $K$, $T_0$) | from the joint fit (exact column names: see Table A.3) |
| `uniformity_index_x`, `lc_quality_flag_x` | sampling and fit quality |
| `phi_rise` | rise time |
| `eligibility_flag_phot_all`, `eligibility_flag_phot`, `eligibility_flag_rv` | consolidation flags |
| `external_apparent_grvs` | RVS selection (<= 14 for epoch RVs) |

## Using it
Galactic DCEPs with consolidated RV and binarity flag (untested):
```sql
SELECT c.source_id, c.binarity_flag, c.eligibility_flag_rv, g.parallax, g.ruwe
FROM gaiadr4.vari_cepheid AS c
JOIN gaiadr4.gaia_source AS g USING (source_id)
WHERE c.eligibility_flag_rv = 'true'
  AND g.parallax / g.parallax_error >= 10
  AND g.ruwe < 1.4
```

Cepheids that are also NSS orbits, to check for pulsation-locked solutions (untested):
```sql
SELECT c.source_id, n.period AS p_nss
FROM gaiadr4.vari_cepheid AS c
JOIN gaiadr4.nss_two_body_orbit AS n USING (source_id)
```
Then compare `p_nss` with the pulsation period: a match means NSS fitted the pulsation. `period` is the DR3 NSS column name; check the DR4 datamodel.

Rescale photometric metallicities (untested):
```python
feh_spec_scale = 1.367 * feh_sos + 0.025   # Eq. 14, p. 19; RMS 0.293 dex
```

## Comparison with DR3
- PW zero points 0.10-0.23 mag brighter, calibrated with DR4 parallaxes (self-consistent, no net distance bias when used with DR4 parallaxes) (p. 5).
- New NGC 6822 region, DCEP_2O relations, $A_G$, DCEP_1O metallicities, UI and quality flags, `phi_rise`, fallback means, consolidation, binarity module, CMD-loop inspection.
- Epochs: DR3 was limited in the bulge, M31 and M33 by the scanning law; DR4 nearly doubles the time span and gives good periods there (p. 10).
- Many more RV series than DR3.

## Caveats and Known Limitations
- Polaris, $\beta$ Dor and other very bright Cepheids missing.
- Crowded cores (bulge, Clouds) lose Cepheids because BP/RP fail.
- 854 UNCERTAIN, concentrated in All Sky and at 0.6-1 d; 364 objects double-listed with RRLs.
- 30 rejected objects still in `vari_cepheid`; use the corrected classifications of Table 5.
- Low-$e$ orbits: $\omega$ ill-defined though reported; SOS slightly underestimates $e$ against NSS.
- Trend test misses most known binaries (Fig. 1); orbit window 200-2000 d and $K$ = 10-20 km/s is narrow.
- Photometric [Fe/H] compressed; rescale with Eq. 14.
- Distant galaxies: G-only PL, biased to long periods.
- Export issue shared with RRLs: harmonic counts for RV and GRVS null except for the 838 RV-consolidated Cepheids (see [[DPACP-274_RR_Lyrae]], p. 13).

## Thesis angle
- **Why joint fits matter for orbits.** The SOS-versus-NSS comparison shows a generic Keplerian pipeline can lock onto an intrinsic period. For astrometric or RV planet searches around variable stars, always fit the intrinsic signal and the orbit together, or at least compare the NSS period with known variability periods. Related: [[Variability-induced movers, photocentre motion from a variable component of an unresolved binary]], [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery]].
- **$\omega$ degeneracy** at small $e$ is the same problem as for low-eccentricity exoplanet orbits: report $\sqrt{e}\cos\omega$, $\sqrt{e}\sin\omega$ or flag $\omega$.
- **Parallax tests.** DCEP PW distances against DR4 parallaxes test the zero point at bright magnitudes.
- **Selection.** RUWE < 1.4, $\varpi/\sigma_\varpi \ge 10$, consolidated photometry and RV, classification flag OK.
- **Open.** Completeness of binary Cepheids, companions with $K$ outside 10-20 km/s, orbits longer than the baseline.

## Points to remember
- 19,339 entries, 19,309 verified Cepheids; 1,095 multi-mode; more than 4,200 Galactic DCEPs.
- Six regions, NGC 6822 new.
- $A_G = 2.00\,E(G_\mathrm{BP} - G_\mathrm{RP})$ from a period-colour relation with 0.063 mag scatter.
- Binarity: trend S/N > 3.5, then joint pulsation plus Keplerian fit; 73 candidates, 30 new.
- NSS sometimes fits the pulsation as an orbit.
- PW zero points 0.10-0.23 mag brighter than DR3, consistent with DR4 parallaxes.
- DCEP_2O PL/PW for LMC (335) and SMC (322).
- UI > 0.95 and `lc_quality_flag` > 3 define good curves.
- CMD loops: pulsators 60-65 deg, binaries 80-90 deg.
- Completeness against OGLE-IV 90.7-96.0%.
- Consolidated RVs scatter 3.1 km/s against `all_source_rvs`.
- SOS [Fe/H] must be stretched by 1.367 to match spectroscopy.

## Questions to check yourself
1. How is $A_G$ derived for Galactic DCEPs and what limits its precision?
2. What are the two stages of the binarity module and the acceptance limits?
3. Why can NSS mis-solve binary Cepheids, and how does SOS avoid it?
4. Define UI and show its limits.
5. Why are DR4 PW zero points brighter than DR3 and why is that not a distance bias?
6. How do CMD loops separate pulsators from eclipsing binaries?
7. What criteria detected the 451 extra multi-mode Cepheids?
8. Why are LMC PW sequences tighter than SMC ones?
9. What does the slope 1.367 in the metallicity comparison imply?
10. Why is $\omega$ unreliable for low-eccentricity binary Cepheids?
11. Which Cepheids are missing and why?
12. Which period ranges cause most classification confusion with RR Lyrae?

> [!example]- Answers
> 1. Intrinsic colour from the period-colour relation, excess times 2.00; limited by the 0.063 mag scatter (p. 3).
> 2. Linear trend in residuals with $\lvert\beta\rvert/\sigma_\beta > 3.5$; joint linearised fit accepted for 200-2000 d, $e$ 0.015-0.85, $K$ 10-20 km/s, $K/\sigma_K \ge 3$ (p. 3-4).
> 3. The pulsation RV signal is large and periodic, so a pure Keplerian fit can lock onto it; SOS models pulsation and orbit simultaneously (p. 20).
> 4. $\mathrm{UI} = \frac{N}{N-1}[1 - \sum\Delta\phi^2]$; 1 for even phases, 0 for all at one phase (p. 6).
> 5. Recalibrated with DR4 zero-point-corrected parallaxes; used with the same parallaxes they are self-consistent (p. 5).
> 6. Pulsator loops tilt at about 60-65 deg (radius-temperature phase lag), binaries are near vertical at 80-90 deg (p. 8).
> 7. F-test p < 0.01 and $\Delta$AIC > 10 on sources with excess scatter (p. 9).
> 8. The SMC has a large line-of-sight depth (p. 14).
> 9. SOS compresses the abundance range; gradients from raw SOS values are too shallow (p. 19).
> 10. As $e \to 0$ only $\omega + M$ is constrained, so $\omega$ and $T_0$ are degenerate (p. 19-20).
> 11. Very bright stars (Polaris, $\beta$ Dor) and stars in crowded cores (p. 18).
> 12. 0.6-1 d overall; specifically P < 0.4 d (RRc), 0.85-1.0 d (RRab), 0.6 d (ACEP_F/RRab), 0.7-0.8 d (DCEP_1O/ACEP_1O), 1.0-1.4 d (ACEP_F/DCEP_F) (p. 8-10).

## Linked References
- [[Cepheid period-luminosity relation]]
- [[Variable stars as standard candles]]
- [[DR4 Cepheid and RR Lyrae period-Wesenheit relations and consolidated intensity-averaged photometry]]
- [[DPACP-274_RR_Lyrae]]
- [[DPACP-277_Pulsating_Stars]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
