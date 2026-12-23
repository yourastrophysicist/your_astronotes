---
layout: "default"
title: "DPACP-254 Long Period Variables"
---
# DPACP-254 Long Period Variables

## Metadata
- Authors: N. Mowlavi, M. Trabucchi, T. Lebzelter, M. Audard, C. Chaudet, N. Chornay, et al. (16 authors, last L. Eyer).
- Title as printed: "Gaia Data Release 4: The third Gaia catalogue of Long-Period Variable candidates".
- Journal: A&A, Gaia DR4 special issue, manuscript no. output.
- Status as printed: A&A proofs, dated 30 November 2026.
- PDF: DR4-DPACP-254-Long_Period_Variables.pdf
- Documentation chapter: [[10_Variability_Processing]] (the paper refers to Sect. 15.10 of the DR4 documentation for the chemical-type and period-search details).

> **Source check (2026-12-02, pass 2).** Read in full: abstract and introduction (p. 1-2), catalogue construction Sect. 2 (p. 2-4), catalogue quality Sect. 3.1-3.5 (completeness, purity, carbon stars, periods, models; p. 4-11), study cases Sect. 4 (p. 11-14), summary (p. 14), Appendices A-E (p. 15-19). Appendix F (supplementary tables and figures, p. 19-23) only skimmed through its captions. All numbers are from the paper.

## Executive Summary
The third Gaia catalogue of Long-Period Variable candidates (`vari_long_period_variable`, called DR4-LPV) holds 4,437,454 sources, more than double DR3, with no amplitude cut. For the first time it publishes multi-periodic Fourier models: up to three fundamental periods per source (first period > 35 d) for 1,208,338 sources in G, GBP and GRP, plus independent radial-velocity (RV) Fourier models for 104,842 of them. A new two-dimensional classifier on epoch RP spectra gives a chemical type to 2,033,981 sources, of which 28,436 are carbon stars.

The main lessons for users: `score_lpv` grades the period, not LPV membership; the CU5 mean magnitude is biased faint for large-amplitude stars; the LPV catalogue is complementary to OGLE (Gaia finds long secondary periods where OGLE finds overtones); and about 30% of RV-modelled sources are ellipsoidal binaries, while long secondary periods are found in 45 to 60% of the rest. Background: [[Pulsating stars and Mira variables]], [[Asymptotic giant branch AGB]], [[Long-period variables in Gaia DR4, multi-period Fourier models, RV-photometry ratios and carbon star identification]].

### Key numbers

| Quantity | Value | Page |
|---|---|---|
| LPV candidates | 4,437,454 | p. 3 |
| DR2 / DR3 LPV catalogues | 151,761 (G amplitude > 0.2 mag) / 1,720,588 (> 0.1 mag) | p. 2 |
| FPR RV time series | 9,614 DR3 LPVs | p. 2 |
| Photometric models (1 / 2 / 3 periods) | 1,208,338 (664,881 / 360,068 / 183,389) | p. 3 |
| RV models (1 / 2 / 3 periods) | 104,842 (95,787 / 7,957 / 1,098) | p. 3 |
| Chemical type assigned | 2,033,981 (46%) | p. 3 |
| Carbon stars | 28,436 (1.4% of typed) | p. 3 |
| O-rich | 2,005,545 | p. 16 |
| Purity (parallax better than 10%) | about 95% (94-96%) | p. 8 |
| Ellipsoidal candidates among RV-modelled | 31,310 (about 30%) | p. 13 |
| Sources with G < 6 mag | 725 | p. 5 |

## 1. Introduction
LPVs are cool, luminous, pulsating giants of low and intermediate mass on the red giant branch (RGB) and asymptotic giant branch (AGB). Galactic LPV studies were limited by distances (only a few maser parallaxes); Gaia gives distances, velocities and variability together. DR4 has more than 2000 d of three-band photometry, RV time series for bright stars and epoch low-resolution spectra (p. 2). A companion paper (Clementini et al. 2026) uses the LPV PL relations for Galactic distances.

## 2. Catalogue construction

### 2.1 Filtering criteria
Input from `vari_classifier_result` ([[DPACP-258_Supervised_Classification_of_Variable_Sources]]), p. 2-3:

| Step | Criterion | Sources |
|---|---|---|
| 1 | `prob_lpv` > 0.5 in `Ovr` | 5,087,920 |
| 2 | `prob_m` > 0.5 in `Ovr` | +109,932 |
| 3 | `prob_lpv` > 0.5 in `Multiclass` | +466,038 |
| | Initial list (OvrCv and MulticlassCv used for training sources) | 5,663,338 |
| 4 | `mean_mag_bp` - `mean_mag_rp` > 1 mag | -63,997 |
| 5 | `std_dev_over_rms_err_mag_g_fov` > 2 if `mean_mag_g_fov` > 13 | -883,176 |
| 6 | `num_selected_g_fov` >= 20 and `num_selected_rp` >= 20 | -278,511 |
| 7 | 5 processing failures; 195 overlaps moved to other catalogues (158 Cepheids, 24 microlensing, 8 AGN, 5 YSOs) | |
| | Final DR4-LPV | 4,437,454 |

- The LPV group of the one-versus-rest classifier contains LPV, LSP, M, M\|SR, OSARG, PPN, SARG, SR, SRA, SRB, SRC, SRD and SRS. The irregular class L is excluded from both the LPV group and the "rest" mixture.
- The signal-to-noise cut is skipped for G < 13 so that bright stars with gating or saturation are not lost; in practice this retains only 42 sources.
- A processing-configuration issue left 552 training sources out of the input list.
- More potential LPVs remain in the classification table without models.

### 2.2 Carbon star identification
TiO and other oxides shape RP spectra of O-rich giants, CN and C2 those of C-rich giants. The pseudo-wavelengths of the two highest peaks discriminate them. Band shapes change along the cycle, so features are measured per epoch and combined (p. 3). Two changes from DR3:
1. noisy epoch spectra are rejected by their Abbe value, and peak locations come from the distribution of peak positions over all valid spectra;
2. the classification uses a box in the plane of the larger versus smaller peak pseudo-wavelength, not the separation $\Delta\lambda_\mathrm{RP}$ alone; ambiguous sources stay unclassified.

Carbon-star fraction rises with decreasing metallicity: 0.18% in the bulge, 1.4% in the disk, 23.6% in the LMC, 58.0% in the SMC. The Clouds supply 43% of all DR4 carbon stars (p. 7).

### 2.3 Period determination and model fits
See also Appendix B below. Least-squares periodogram, up to three frequencies extracted iteratively by pre-whitening, reconciled across bands into a common set detected in at least two bands. Each photometric series is fitted with the common periods, each with $f$ and $2f$. RV series get their own periods, each with up to $f$, $2f$, $3f$. The same reference time is used for all models of a source (p. 3).

Number of published RV frequencies 1 to 8: 79,461, 19,626, 4,469, 944, 278, 53, 9 and 2 sources. No source reaches nine.

Amplitude measures:
- QR5: 95th minus 5th percentile of a time series, in `vari_summary` (photometry) and `vari_rad_vel_statistics` (RV).
- $A$: semi-amplitude of a Fourier term.
- `model_[g,rp,bp,rv]_qr5_residuals`: QR5 of residuals after the model, in DR4-LPV.

### 2.4 Quality score
`score_lpv` grades the reliability of the periodicity, not the probability of being an LPV (p. 4):

| Score | Meaning | N |
|---|---|---|
| 1 | no period (3,229,116) or period not common to G + GRP (130,248) | 3,359,364 |
| 2 | at least one period common to G + GRP (17,067 also with RV) | 593,755 |
| 3 | at least one period common to G + GRP + GBP, no RV period | 408,217 |
| 4 | as 3, plus RV period(s) | 76,118 |

The faint limit gets brighter with score; score 4 is limited by RVS availability (Fig. B.1).

## 3. Catalogue quality

### 3.1 Completeness

#### 3.1.1 With respect to OGLE
OGLE is not uniform: about 500 epochs per target in the LMC over 8 yr, about 850 in the SMC over 13 yr, about 230 in the bulge, about 130 in the disk (p. 4).

| Region | Miras | SRVs | OSARGs |
|---|---|---|---|
| LMC | 90% | 99% | 83% |
| SMC | 91% | 98% | 66% |
| Bulge | 98% | 98% | 95% |
| Disk (OGLE-IV, Miras only) | 99% | | |

- LMC Miras missing above I = 17: 143 of 356; 34 absent from classification, 82 with no best class, 2 non-LPV class, 25 filtered for too few GRP points.
- OSARGs fail mainly through small amplitudes (about 0.01 mag in I). One third are absent from classification, about 10% have too low probability, and 99% of the rest fail the G signal-to-noise cut. OGLE wins through its about 500 epochs although Gaia is more precise per epoch (3-8 mmag in G against 6-10 mmag in I at I = 15-17).
- Disk Miras stay complete to the faintest bins because of more G epochs (mean 88 against 62 in the bulge).
- Overall completeness against OGLE is above 92%, above 90% to G of about 18 for Miras and SRVs, and to G of about 16.7 for OSARGs with QR5(G) > 0.06 mag (p. 5).

![gdr4 p254 ogle recovery](../../../assets/images/gdr4_p254_ogle_recovery.png)
*Fig. 3 of DPACP-254, p. 5. Recovery rate of OGLE LPVs versus OGLE I magnitude in the LMC, SMC, bulge and disk. Look at the blue OSARG curves collapsing at I of about 15-16 in the Clouds (small amplitudes), while Miras (red) stay near 100% down to I of about 17.*

#### 3.1.2 With respect to ASAS-SN
ASAS-SN (V up to about 17) lists 300,616 LPVs (11,251 Miras, 205,161 SRVs, 185 LSPs, 84,019 irregulars). DR4-LPV recovers 90% with a 2 arcsec match, 92% for $\Delta V$ > 0.15 mag against 79% in DR3. Per type: LSPs and Miras 97%, SRVs 92%. The loss at the bright end starts near the ASAS-SN saturation at V = 10-11 and is partly a crossmatch artefact: a 5 arcsec radius keeps about 90% down to V of about 9 (p. 5).

#### 3.1.3 Well-studied field LPVs
497 SIMBAD LPVs with more than 60 references. 479 recovered. The 18 missing: six symbiotics (RS Oph, RR Tel, Z And, AG Dra, AX Per, V835 Cen), nine bright giants with 2.3 < V < 5.2, the post-AGB test star V814 Her (correctly absent), RS Peg (only 19 good GRP points) and RT Nor (the configuration issue). Excluding symbiotics and V814 Her, only 11 are missing (p. 5-6).

### 3.2 Purity

#### 3.2.1 With respect to OGLE
Candidates without an OGLE counterpart: 24% of 102,718 in the LMC, 17% of 16,361 in the SMC, 67% of 671,492 in the bulge. They lie at the bright and faint ends and at small amplitudes, and grow towards crowded Cloud centres (21 to 38% in the LMC, 11 to 44% in the SMC). In the bulge the new fraction rises from 55% at |b| < 3 deg to 92% at b < -5 deg; only 20-50% of that rise is explained by fewer OGLE epochs (p. 6).

On the OGLE-IV-only footprint: 40,167 new candidates with QR5(G) > 0.8 mag (55,191 matched to OGLE-IV Miras) and 2,633,862 new smaller-amplitude LPVs. The QR5(G) = 0.8 mag line is the G counterpart of OGLE's I-band peak-to-peak 0.8 mag Mira limit. New candidates with periods follow the period-amplitude patterns of confirmed ones (Fig. 5), so they are likely genuine. But 95%, 84%, 85% (LMC, SMC, bulge) and 75% (outer bulge and disk) of new candidates have no published period, against 68-71% of confirmed ones. An overdensity at P of about 1000 d and QR5(G) up to 0.15 mag in the Clouds may be LSPs OGLE misses (p. 6-7).

#### 3.2.2 Purity in the HR diagram from ASAS-SN
719,683 DR4-LPV sources have $\varpi/\sigma_\varpi > 10$; 164,692 match ASAS-SN: 160,859 LPVs, 2,681 non-LPVs, 1,152 unclassified, so 98% pure. Contaminants are faint, so the authors split the HRD by a line (p. 7-8):
$$M_G = 3\,(G_\mathrm{BP} - G_\mathrm{RP}) - 6.25 \quad (G_\mathrm{BP} - G_\mathrm{RP} < 2.7), \qquad M_G = 1.89\,(G_\mathrm{BP} - G_\mathrm{RP}) - 3.25 \ \text{(redder)}$$

| Side | LPV | non-LPV | unclassified | Contamination |
|---|---|---|---|---|
| Below line | 1,269 | 2,472 | 246 | 66% (62-68%) |
| Above line | 159,590 | 209 | 906 | 0.13% (up to 0.69%) |

Worst case transposed to the full sample: 35,027 contaminants among 51,380 below the line and 4,637 among 668,303 above, so 94.5% purity; magnitude-amplitude binning gives 94-96%. Contaminants are rotational variables (77%) and YSOs (8%), about 2.7 mag fainter and 1.6 mag bluer than LPVs. Absolute magnitudes use $1/\varpi$ without zero-point correction, fine for relative errors up to 20% (at most 0.43 mag); see [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]].

![gdr4 p254 hrd asassn](../../../assets/images/gdr4_p254_hrd_asassn.png)
*Fig. 6 of DPACP-254, p. 8. Observational HR diagram of LPV candidates with $\varpi/\sigma_\varpi > 10$ (a) and of ASAS-SN matches colour-coded by ASAS-SN type (b). The dashed line separates the giant branch from the faint, bluer contaminants: rotational variables (red) and YSOs (green) cluster below it.*

### 3.3 Carbon star identification: validation
- Extinction: in 38,282 LPVs with 10.5 < GRP < 11.5, $\varpi/\sigma_\varpi > 10$, |b| > 5 deg and $(G_\mathrm{BP} - G_\mathrm{RP})_0 \ge 2.5$, the unclassified fraction rises from about 3% at $A_{550} < 2$ to about 8% at $A_{550}$ = 2-5 mag. $E(G_\mathrm{BP} - G_\mathrm{RP}) = 0.413\,A_{550}$ (Wang and Chen 2019). Extinction does not move sources between C and O types: shifting low-extinction sources by the drift of 2.5 mag of extinction crosses no box boundary (p. 7-8).
- SIMBAD sample (77% typed): no K, M or O-rich star classified C-rich; no C, SC or N star classified O-rich. Unclassified: 25% of O-rich (83/328), 16% of C-rich (19/119). S stars split 19 O-rich, 10 unclassified, 3 C-rich.
- Bergeat et al. (2002) carbon groups: 290 of 384 matched within 5 arcsec, 264 (91%) classified C-rich, 24 untyped, only 2 O-rich (RU Cam, V4152 Sgr, both hydrogen-deficient carbon stars). Intermediate-temperature HdC2-HdC3 stars are all misclassified as O-rich, HdC0-HdC1 left unclassified, HdC5-HdC7 mostly right (2 of 15 wrong).
- Faint red stars (APOGEE O-rich, G >= 17, GBP - GRP >= 4): 686 O-rich, 0 C-rich, 798 (54%) unclassified. Of 70 infrared carbon stars, 10 C-rich, 0 O-rich, 60 (86%) unclassified.
- Risk of calling a carbon star O-rich is below 3% at 95% confidence (p. 8).

### 3.4 Period determination

#### 3.4.1 Comparison with OGLE
151,439 crossmatches. Periods agree within 10% for 54% (63% after removing the 15% with OGLE periods below 35 d). Miras 95.1% (89% SMC, 94% LMC and bulge, 97% disk). In the bulge 1.6% of Miras have Gaia period twice OGLE's (OGLE light curves too short) and 0.4% half (Gaia picks the harmonic). SRVs 31% and OSARGs 21% (54% and 36% allowing any of the three periods) (p. 9).

Three off-diagonal structures:
1. stripes between 1:1 and 2:1, ratio about 1.4 near 50 d rising to near 2 at 200 d: adjacent radial orders (fundamental and first overtone in SRVs, first to third overtones in OSARGs);
2. arches below about 150 d: Gaia aliases;
3. Gaia period above about 350 d with OGLE period below about 100 d: OGLE has the first-overtone period (sequences a1, a2, b2), Gaia the sequence-D LSP (Fig. 8). The LSP is OGLE's second or third period in a quarter to a third of Cloud stars and in under 10% in the bulge.

A stripe of OSARGs below the RGB tip in the PL diagram comes from true periods below 35 d aliased with the Gaia precession period: the signal is in the data but not extracted (p. 10). See [[Gaia scanning law, six-hour spin and 63-day precession at 45 degrees, and why the number of transits depends on ecliptic latitude]].

![gdr4 p254 gaia vs ogle period](../../../assets/images/gdr4_p254_gaia_vs_ogle_period.png)
*Fig. 7 of DPACP-254, p. 9. First Gaia DR4 photometric period against first OGLE period for 151,439 cross-matches. Miras follow the 1:1 line tightly (95.1% within 10%), while the upper-left cloud shows Gaia detecting sequence-D LSPs where OGLE reports shorter overtone periods. The grey region marks the 35 d Gaia lower period limit.*

#### 3.4.2 Photometric versus RV periods
- Many sources sit on 1:1 and 2:1. The 1:1 fraction depends on amplitude: 12-20% for the 62% of sources with G semi-amplitude below 0.05 mag, 73-74% for 0.2-1 mag (p. 10).
- 84% of 2:1 sources have G semi-amplitude below 0.05 mag, median RV semi-amplitude 12 km/s: ellipsoidal binaries.
- A cluster with short photometric periods (up to about 70 d) and RV periods of 400-700 d: LSP stars, with $P_\mathrm{RV,1}/P_\mathrm{phot,1} \approx 10$.
- Warning: for O-rich stars the fraction with first RV period below 0.6 times the photometric one rises from 13-17% at GBP - GRP = 2-3 to 22% (bright) and 40% (fainter than GRP of about 10) above GBP - GRP = 5. For large-amplitude stars (QR5(G) > 2) fainter than GRP of about 10 it reaches 59% above GBP - GRP = 5, likely because molecular bands spoil RVS velocities (p. 10).

![gdr4 p254 phot vs rv period](../../../assets/images/gdr4_p254_phot_vs_rv_period.png)
*Fig. 9 of DPACP-254, p. 10. First photometric versus first RV period. The upper diagonal is 1:1 (pulsation seen in both), the lower one 2:1 (ellipsoidal binaries: RV at the orbital period, light at half of it). The blob at $P_\mathrm{RV}$ of 400-700 d with short photometric periods is the LSP population. Cyan curves are the Eq. B.1 matching tolerance.*

### 3.5 Light curve models and mean magnitudes
Unexplained amplitude fraction:
$$f_\mathrm{QR5} = \frac{\mathrm{QR5}_\mathrm{residuals}}{\mathrm{QR5}_\mathrm{time\ series}}$$
0 is a perfect model, 1 explains nothing. It can exceed 1 because QR5 of residuals is not bounded by the fit, unlike the variance. Noise changes $f_\mathrm{QR5}$ by less than 5% for 98% of sources. Large-amplitude pulsators are fitted better; more fundamentals lower $f_\mathrm{QR5}$ (p. 10-11).

Three mean G magnitudes:

| Estimate | Column | Table | Behaviour |
|---|---|---|---|
| CU7 mean of cleaned series | `mean_mag_g_fov` | `vari_summary` | recommended for statistics, all variables |
| Fourier constant | `model_g_mean_mag` | `vari_long_period_variable` | only 27% of LPVs (80% of QR5(G) > 0.8 mag) |
| CU5 weighted-flux mean | `phot_g_mean_mag` | `all_source_photometry` | biased faint for large amplitudes |

CU7 mean minus Fourier constant: typically 0.05-0.1 mag for Miras, above 0.5 mag for about 1%, below 0.01 mag for QR5(G) < 0.1 mag. CU7 minus CU5: negligible below QR5(G) = 1 mag, -0.14 mag for 1-3 mag, -0.40 mag above 3 mag (medians; p. 18).

> [!math]- Derivation: why the inverse-variance weighted flux mean is biased faint (my steps, following the argument of p. 18)
> CU5 takes $\bar F = \sum_i w_i F_i / \sum_i w_i$ with $w_i = 1/\sigma_i^2$. For a photon-limited source $\sigma_i^2 \propto F_i$, so $w_i \propto 1/F_i$.
> Then $\bar F = \sum_i 1 / \sum_i (1/F_i) = N / \sum_i F_i^{-1}$, the harmonic mean of the epoch fluxes.
> The harmonic mean is never above the arithmetic mean, with equality only for constant flux. The gap grows with the spread of $F_i$, that is with amplitude.
> In magnitudes, a smaller mean flux is a fainter mean magnitude, hence $\texttt{mean\_mag\_g\_fov} - \texttt{phot\_g\_mean\_mag} < 0$ growing with QR5(G), as in Fig. D.1.

## 4. Illustrative study cases

### 4.1 Period-luminosity relations
Wesenheit indices narrow the sequences but are not luminosities: their colour term depends on temperature and chemistry, and they assume one extinction law (p. 11). See [[Variable stars as standard candles]] and [[DR4 Cepheid and RR Lyrae period-Wesenheit relations and consolidated intensity-averaged photometry]].
$$W_{G_\mathrm{RP}} = M_{G_\mathrm{RP}} - 1.3\,(G_\mathrm{BP} - G_\mathrm{RP}), \qquad W_{J,K_s} = K_s - 0.686\,(J - K_s)$$

> [!math]- Derivation: why a Wesenheit index is reddening-free (my steps)
> Observed $G_\mathrm{RP} = G_{\mathrm{RP},0} + A_\mathrm{RP}$ and colour $c = c_0 + E$, with $E = A_\mathrm{BP} - A_\mathrm{RP}$.
> Define $W = G_\mathrm{RP} - R\,c$. Then $W = G_{\mathrm{RP},0} - R c_0 + (A_\mathrm{RP} - R E)$.
> Choosing $R = A_\mathrm{RP}/E$ cancels the extinction term. The paper uses $R = 1.3$ for Gaia and 0.686 for 2MASS. This holds only for one extinction law and only to the extent the band extinction coefficients do not depend on the star's colour, hence "approximately free of extinction".

- LMC (distance modulus 18.477 mag), `score_lpv` >= 3: 23,087 first periods, 12,319 second periods. Fundamental and low-order overtone sequences are visible; C-rich stars lie below O-rich on sequences C', C and D.
- Galaxy: volume-limited within a nominal 3 kpc, $\varpi/\sigma_\varpi > 5$, $\varpi > 1/3$ mas, `score_lpv` >= 3, 33,278 LPVs. The limit is chosen so that Miras are not lost: their moving photocentre degrades astrometry, so large-amplitude stars fail parallax cuts first. At 3 kpc the selection retains 97% of QR5(G) > 2 mag sources (p. 11).
- A Galactic sequence at $W_{G_\mathrm{RP}} > -5.5$ holds ellipsoidal binaries: 55% have $P_\mathrm{RV,1}/P_\mathrm{phot,1} = 2$ against 7% for the rest.
- Galactic O-rich Miras and SRVs on sequence C (250-500 d) are about 0.6 mag brighter in $W_{G_\mathrm{RP}}$ than the LMC relation (QR5(G) > 2), but agree within 0.1 mag in $W_{J,K_s}$: metallicity acting on molecular bands in the Gaia colour term (p. 12).
- Other Local Group galaxies: five times more candidates than DR3; Sgr dSph supplies 93%; IC 10 still has no period (16 faint members).

![gdr4 p254 lmc period wesenheit](../../../assets/images/gdr4_p254_lmc_period_wesenheit.png)
*Fig. 11 of DPACP-254, p. 11. LMC period-Wesenheit ($W_{G_{\mathrm{RP}}}$) diagram for `score_lpv >= 3`, using first (top, N = 23,087) and second (bottom, N = 12,319) photometric periods. Pulsation sequences and sequence D (LSPs) are resolved, and black contours show C-rich stars shifted below O-rich stars on sequences C', C, and D.*

### 4.2 Ellipsoidal, pulsating and long-secondary-period variables
Approach of Gaia Collaboration et al. (2023) for the FPR, applied to the 104,842 RV-modelled sources (p. 12-13):
1. **ELL versus LPV** (their Eq. 9) in the $A_{G,1}$ versus $A_{\mathrm{RV},1}$ plane: ellipsoidals have larger RV amplitude at given light amplitude. 31,310 ELL (about 30%). About half have RV/photometric period ratio 2, only about 10% have 1.
2. **Pulsating versus LSP** (their Eq. 10) in dominant period versus dominant G semi-amplitude (the dominant period, not the first, so LSPs are not missed): 40,198 pulsating (55%) and 33,334 LSP (45%) candidates. LSPs follow sequence D. Restricting to periods above 200 d (150 d) would remove about 6% (2%).

Notes:
- Multi-periodic LSPs have their shortest period on sequence A (second overtone) and longest-to-shortest ratio mostly 5-15; 16% have ratio below 3. The ratio cannot be used to select LSPs.
- About 9,100 more LSPs with long RV periods (400-700 d) and about ten times shorter photometric periods: LSPs reach almost 60%. The majority of LPVs may host an LSP.

![gdr4 p254 ell amplitudes](../../../assets/images/gdr4_p254_ell_amplitudes.png)
*Fig. 14 of DPACP-254, p. 12. G versus RV semi-amplitude for the 104,842 sources with both models. The dashed line (Eq. 9 of Gaia Collaboration 2023) cuts off the ellipsoidal clump at lower right: small light amplitude, RV semi-amplitudes of about 10 km/s (30%).*

LSP physics: two scenarios, binarity (a companion of about 0.1 $M_\odot$ in a dusty comet-like cloud) and oscillatory convective modes. For LSP-matched periods with $A_{G,i} < 0.35$ mag (25,469 sources), the RV-minus-G phase difference is about 0.79 cycles below 250 d (rising as period decreases) and concentrates at 0.73 cycles above 250 d. In the binary picture this puts the companion behind the giant at the light minimum, half an orbit from the dust-occultation geometry; Planquart et al. (2026) reconcile this with gas near the companion and dust on the far side (p. 13).

![gdr4 p254 lsp phase](../../../assets/images/gdr4_p254_lsp_phase.png)
*Fig. 16 of DPACP-254, p. 13. Phase difference between RV and G models versus matched period, $A_{G,i} < 0.35$ mag, ellipsoidals excluded. The dense clump at about 0.73 cycles for periods of 300-1000 d is the LSP signature used to test the binary model.*

> [!math]- Derivation: why ellipsoidal light varies at half the orbital period (my steps)
> A tidally distorted giant shows its largest projected area twice per orbit (at both quadratures) and its smallest twice (at both conjunctions). So the flux goes as $\cos(2 \cdot 2\pi t/P_\mathrm{orb})$ to first order, period $P_\mathrm{orb}/2$.
> The RV of the giant is a single sinusoid at $P_\mathrm{orb}$ for a near-circular orbit.
> Hence $P_\mathrm{RV}/P_\mathrm{phot} = 2$. The light amplitude is small (ellipsoidal effect scales as $(R/a)^3$, a standard result) while the orbital RV of a giant with a close companion is of order 10 km/s, which is why ELL sit at small $A_G$ and large $A_\mathrm{RV}$.

### 4.3 Field carbon stars in the Gaia-2MASS diagram
$M_{K_s}$ versus $W_{\mathrm{RP},\mathrm{BP}-\mathrm{RP}} - W_{K_s,J-K_s}$, 3 kpc sample without score cut. At |b| > 3 deg, O-rich and C-rich separate. A tail of 145 C-rich stars extends to $M_{K_s} > -5$ on the giant branch, outside the LMC boundary of Lebzelter et al. (2018); SIMBAD confirms carbon stars including 27 R-type, 5 J-type and 1 CH star. At |b| <= 3 deg, about 3% of O-rich stars move right, likely uncorrected extinction (p. 13-14).

## 5. Summary
Several periods per source, RV periods, full model parameters, improved chemical types. Large-amplitude variables are almost exhaustively recovered; the limits are faint small-amplitude OSARGs. Contamination about 5%. DR5 (not before end of 2030) will double baseline and epochs (p. 14).

## Appendix A: chemical type procedure
1. **Abbe filter** over pseudo-wavelengths 19-46: keep epoch spectra with Abbe value not above median + 5 MAD. Count in `num_rp_spectra_valid_abbe` (3,759,182 sources > 0).
2. **Two maxima**: maxima closer than 2.5 PWL merged; dominant peak located with K-Means++ and median; epochs off by more than 1.5 PWL removed (validMax). Second peak on the majority side, same 1.5 PWL rejection (twoValidMax). Count in `num_rp_spectra_two_valid_maxima` (3,715,072 sources > 0).
3. **Type** only if $N_\mathrm{twoValidMax} \ge 0.4\,N_\mathrm{validAbbe}$ (2,034,115 sources). C-rich box: $36.5 < \max(\mathrm{PWL}_1, \mathrm{PWL}_2) < 40.5$ and $28.75 < \min < 31.25$. O-rich region: $\max \ge 32$ plus upper bounds on min (check p. 15, the printed inequalities are garbled in extraction). Result in `chemical_type` (C, O, or null) (p. 15-16).

![gdr4 p254 cstar peak box](../../../assets/images/gdr4_p254_cstar_peak_box.png)
*Fig. A.1 of DPACP-254, p. 15. Larger versus smaller peak pseudo-wavelength of the median RP spectra: all sources (top), those passing the 0.4 ratio (middle), unclassified (bottom). The red box is the C-rich region, the grey line bounds the O-rich region, the dashed red line is a separation of 9.5 PWL. Note how the C-rich clump is a compact island that a pure separation cut (DR3) would mix with O-rich stars.*

Spectral fields (eight, against two in DR3):

| Field | Meaning |
|---|---|
| `num_rp_spectra_valid_abbe` | epoch spectra passing the Abbe filter |
| `num_rp_spectra_two_valid_maxima` | spectra in the twoValidMax set |
| `median_wl_rp_maximum` | dominant peak location PWL1 |
| `median_wl_rp_minimum` | location of the flux minimum between the peaks |
| `median_delta_wl_rp` | PWL1 - PWL2 (difference of medians, not median of differences as in DR3; negative if the second peak is redder) |
| `median_rp_flux_ratio_max_max` | dominant over second peak flux (below 1 for 5 sources) |
| `median_rp_flux_ratio_max_min` | dominant peak over inter-peak minimum (below 1 for 82 sources) |
| `chemical_type` | C, O or null |

## Appendix B: period search and model fitting
- At least 20 epochs for G, GBP, GRP and 10 for RV. Periodogram over 0.00034-0.03 d$^{-1}$ (33-2941 d), step $1.7\times10^{-5}$ d$^{-1}$; Baluev FAP < 0.01 per frequency; up to 3 frequencies by pre-whitening; frequencies refined in a non-linear fit, so published fundamentals span 32.9 to 5631 d. The 14,087 fundamentals longer than about 2000 d are all second or third periods and are trends, not periods (p. 16-17).
- Period matching (Eq. B.1): two periods match if the phase difference accumulated by the last cycle stays below half a cycle.

> [!math]- Derivation: the half-cycle matching rule (my notation)
> Over a series of duration $T$, period $P_1$ completes $n = T/P_1$ cycles. If the true period is $P_2$, the phase drift after $n$ cycles is $n\,\lvert P_1 - P_2\rvert/P_1$ cycles.
> Requiring drift $< 1/2$ for each series: $\frac{\lvert P_1 - P_2\rvert}{P_1}\,\frac{T_1}{P_1} < \frac12$ (and likewise with $T_2$).
> The tolerance on the relative period difference is $P/(2T)$: wide for long periods, tight for short ones. That is why the cyan bands in Fig. 9 widen towards long periods. Check the exact printed form of Eq. B.1 on p. 17.

- Ordering: by number of series detecting the period, then G, GRP, GBP precedence, then extraction order. So periods are not ordered by amplitude.
- Fourier model (Eq. B.2):
$$y(t) = y_0 + \sum_{k=1}^{N_\mathrm{freq}} A_k \cos\!\left[2\pi f_k (t - t_\mathrm{ref}) + \phi_k\right]$$
$N_\mathrm{freq}$ = 2, 4 or 6 (photometry), 1-8 (RV); phases in radians; fundamental photometric frequencies at indices 0, 2, 4 of `model_phot_frequency` (errors in `model_phot_frequency_error`).
- `model_phot_multiband_info` is null for all sources because of an archive-building problem, and cannot be recovered.

Publication criteria (photometric model):

| Criterion | Value |
|---|---|
| First period | > 35 d |
| Constant term | $\sigma(y_0) < 0.3 \times$ QR5(G) |
| Relative frequency error | < 0.1 |
| Amplitude, phase errors (G and GRP) | $\sigma(A_1)/A_1 < 0.5$, $\sigma(\phi_1) < \pi/2$ |
| Largest G semi-amplitude | < 0.7 QR5(G) (0.51 for a sinusoid, 0.64 for a square wave) |
| Scan-angle spurious signal | $S_\mathrm{astro} \times S_\mathrm{phot} < 80$ (`astro_scanangle_ampl35_over_error`, `phot_g_scanangle_ampl24_over_error`) |
| Membership | LPV group probability > 0.95, or first period confirmed in RV (same or half RV period) |

RV model: period > 35 d with $G_\mathrm{RVS} < 14$; $-600 < y_0 < +600$ km/s; QR5(RV) < 500 km/s; enough RV epochs (formula on p. 17); $\sigma(y_0) < 0.1$ QR5(RV); relative frequency error < 0.1 and amplitude error < 0.3; $A_1 <$ QR5(RV); phase error < $\pi/2$.

## Comparison with DR3
From Appendix C (p. 17-18):
- A quarter of DR3-LPV (444,258) is absent from DR4-LPV: 41.8% now class L (slow irregular), 13.9% in the classifier but unclassified, 7.6% still LPV but filtered, 9.3% with another source ID within 1 arcsec, 27.5% with no classifier source within 1 arcsec. Losses concentrate at the faint end.
- DR3 required QR5(G) > 0.1 mag; DR4 has no amplitude cut. Sources below 0.1 mag make 64% of DR4-LPV and explain the growth. Above about 0.2 mag the catalogues are similar.
- DR3: one period, `is_cstar` flag from $\Delta\lambda_\mathrm{RP} > 7$ (reliable for $7 < \Delta\lambda_\mathrm{RP} < 11$, GBP < 19; 30,023 candidates). DR4: up to three periods, RV periods, `chemical_type` from a 2D box (28,436). Only about 19,500 carbon candidates are common.
- ASAS-SN large-amplitude recovery 92% against 79%.
- Versus CU8 (`spectraltype_espels` in `ap_xp`, carbon class AGBC with `flags_espels_spectraltype = 0`): 99.84% agreement on 1,157,421 common sources (1,811 disagreements); 21,769 of 28,436 LPV carbon stars recovered by CU8, and 21,769 of 23,559 CU8 carbon stars recovered here (p. 19).

## Archive columns produced (selection)

| Column | Table | Meaning |
|---|---|---|
| `score_lpv` | `vari_long_period_variable` | period reliability 1-4 |
| `model_phot_frequency`, `model_phot_frequency_error` | same | up to 6 frequencies, fundamentals at 0, 2, 4 |
| `model_g_mean_mag` | same | Fourier constant in G |
| `model_[g,rp,bp,rv]_qr5_residuals` | same | QR5 of residuals |
| `model_phot_multiband_info` | same | null for all (archive bug) |
| eight RP spectral fields, `chemical_type` | same | see Appendix A |
| `mean_mag_g_fov`, `std_dev_over_rms_err_mag_g_fov`, `num_selected_g_fov` | `vari_summary` | CU7 statistics |
| `prob_lpv`, `prob_m` | `vari_classifier_result` | classifier probabilities |

## Using it
Secure multi-band periods with a chemical type (untested):
```sql
SELECT l.source_id, l.score_lpv, l.chemical_type, l.model_phot_frequency,
       l.model_g_mean_mag, s.mean_mag_g_fov
FROM gaiadr4.vari_long_period_variable AS l
JOIN gaiadr4.vari_summary AS s USING (source_id)
WHERE l.score_lpv >= 3
```

Volume-limited Galactic sample as in Sect. 4.1 (untested):
```sql
SELECT l.source_id, g.parallax, g.parallax_error, l.score_lpv
FROM gaiadr4.vari_long_period_variable AS l
JOIN gaiadr4.gaia_source AS g USING (source_id)
WHERE g.parallax > 1.0/3 AND g.parallax/g.parallax_error > 5
  AND l.score_lpv >= 3
```

Fundamental periods from the frequency array (untested):
```python
import numpy as np
f = np.asarray(row["model_phot_frequency"])     # cycles per day, up to 6 entries
P_fund = 1.0 / f[[0, 2, 4][:len(f)//2]]          # fundamentals at indices 0, 2, 4 (p. 17)
# periods above ~2000 d among 2nd/3rd are trends, not periods (p. 17 footnote)
```

Carbon stars (untested):
```sql
SELECT source_id, median_delta_wl_rp, median_wl_rp_maximum
FROM gaiadr4.vari_long_period_variable
WHERE chemical_type = 'C'
```

## Caveats and Known Limitations
- First periods below 35 d not published; short OSARG periods alias with the precession period (p. 10).
- Periods near scanning-law spurious values (especially below 100 d) need caution (Appendix E, p. 19); see [[Scan-angle spurious variability signals in Gaia DR4 and the spurious_signal table]]. Spurious periods are not filtered in Fig. 11.
- Second and third periods above about 2000 d are trends.
- Coolest O-rich stars: RV periods much shorter than photometric in up to 59% of cases; inspect RV series when RV and photometric periods are not 1:1 or 2:1.
- RV period need not match photometric period at any score; 28,724 RV models belong to scores 1-2.
- `score_lpv` = 1 does not mean no model: 130,248 have periods common to G+GBP or GRP+GBP only.
- CU5 mean magnitudes biased faint for large amplitudes; use `mean_mag_g_fov` for statistics.
- Moving photocentres of Miras degrade astrometry, biasing parallax-quality cuts at large distance.
- Chemical type for only 46%; many unclassified are O-rich; no S-type class; HdC2-HdC3 stars misclassified as O-rich.
- `model_phot_multiband_info` null everywhere.
- New candidates without periods in crowded Cloud centres need confirmation; about 5% contamination by rotational variables and YSOs.
- Completeness-oriented studies should also query `vari_classifier_result`.
- 552 training sources lost to a configuration issue (e.g. RT Nor).

## Thesis angle
- **Photocentre wobble mimicking orbits.** Large-amplitude Miras have moving photocentres that degrade astrometric solutions (p. 11). In an astrometric planet search, cross-match candidates with DR4-LPV and reject giants whose "orbital" period matches an LPV period or LSP; see [[Variability-induced movers, photocentre motion from a variable component of an unresolved binary]] and [[Photocentre orbit semi-major axis a0 depends on mass fraction minus flux fraction, and why stellar twins mimic planets]].
- **Ellipsoidal binaries as calibrators.** The 31,310 ELL candidates with $P_\mathrm{RV} = 2P_\mathrm{phot}$ are a test bench for NSS orbits: compare their RV period with NSS spectroscopic or astrometric periods ([[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery]]).
- **LSP binary hypothesis.** If LSPs are 0.1 $M_\odot$ companions, epoch astrometry of nearby LSP giants could show the reflex motion. That is an open, testable question with DR4 epoch astrometry.
- **Selection.** `score_lpv` >= 3 for clean periods; `score_lpv` = 4 for RV; $\varpi/\sigma_\varpi > 5$ with $\varpi > 1/3$ mas keeps Miras unbiased.
- **Open.** No LPV period below 35 d; RV for the coolest stars; S stars; HdC stars.

## Points to remember
- 4,437,454 LPV candidates, no amplitude cut; 64% have QR5(G) < 0.1 mag.
- Up to three fundamentals, each with $f$ and $2f$, for 1,208,338 sources; RV models for 104,842.
- First period always > 35 d.
- `score_lpv` 1-4 grades the period; use >= 3 for secure periods.
- Chemical type from a 2D box of RP peak positions: 28,436 C-rich, 2,005,545 O-rich, rest null.
- C-rich fraction 0.18% bulge to 58.0% SMC (metallicity).
- Completeness against OGLE above 92%; OSARGs are the weak point.
- Purity about 95%; contaminants are rotational variables (77%) and YSOs (8%).
- Miras: 95.1% period agreement with OGLE; SRVs and OSARGs often show LSP in Gaia, overtone in OGLE.
- $P_\mathrm{RV}/P_\mathrm{phot} = 2$ marks ellipsoidal binaries; about 30% of RV-modelled sources.
- LSPs in 45 to almost 60% of non-ellipsoidal RV-modelled LPVs; RV-G phase offset about 0.73 cycles.
- Use `mean_mag_g_fov`, not `phot_g_mean_mag`, for large-amplitude LPVs.
- Galactic O-rich Miras are about 0.6 mag brighter than LMC ones in $W_{G_\mathrm{RP}}$, not in $W_{J,K_s}$.

## Questions to check yourself
1. What are the four levels of `score_lpv`, and why does it not measure the probability of being an LPV?
2. Why is the signal-to-noise cut applied only to G > 13 sources?
3. How did DR4 change carbon-star identification compared with DR3, and what does it cost?
4. Why does the CU5 weighted mean bias large-amplitude LPVs faint?
5. Why do Gaia DR4 and OGLE sometimes report periods differing by a factor of 5-15 for the same SRV or OSARG?
6. How do amplitudes and period ratios separate ellipsoidal binaries from pulsating LPVs and LSPs?
7. Why are Galactic O-rich Miras about 0.6 mag brighter in $W_{G_\mathrm{RP}}$ than LMC Miras at the same period, but not in $W_{J,K_s}$?
8. Why is the Galactic period-Wesenheit sample restricted to 3 kpc with $\varpi/\sigma_\varpi > 5$?
9. What does an RV-to-G phase difference of 0.73 cycles say about the LSP binary model?
10. Why are OSARGs the least complete LPV type?
11. Which purity is quoted and why can it not be transposed directly from the ASAS-SN crossmatch?
12. What is wrong with `model_phot_multiband_info`?

> [!example]- Answers
> 1. 1: no period or not common to G+GRP; 2: common to G+GRP; 3: common to all three bands; 4: plus RV. It grades period reliability only (p. 4).
> 2. Bright stars have lowered signal-to-noise from gating or saturation and would be wrongly rejected (p. 2).
> 3. Abbe filtering of epochs, peaks from per-source distributions, a 2D box instead of a separation cut, ambiguous cases left null. Cost: only 46% get a type (p. 3).
> 4. Weights $1/\sigma^2$ fall with flux, giving a harmonic-mean-like average dominated by faint epochs (p. 18).
> 5. Gaia picks the sequence-D long secondary period; OGLE's dense cadence picks the first-overtone pulsation (p. 9).
> 6. ELL: large $A_\mathrm{RV}$ at small $A_G$ (Eq. 9), $P_\mathrm{RV}/P_\mathrm{phot} = 2$; then Eq. 10 in dominant period versus amplitude splits pulsators and LSPs; LSPs also show $P_\mathrm{RV}/P_\mathrm{phot} \approx 10$ (p. 12-13).
> 7. The Gaia colour term is very sensitive to molecular bands, which depend on metallicity; Galactic stars are more metal-rich (p. 12).
> 8. Miras' moving photocentres degrade parallaxes, so they fail quality cuts first; 3 kpc keeps 97% of QR5(G) > 2 mag sources (p. 11).
> 9. The companion is behind the giant at LSP minimum, half an orbit from dust occultation, which challenges the comet-like dust picture unless dust trails on the far side (p. 13).
> 10. Amplitudes of about 0.01 mag are comparable to Gaia's per-epoch errors with too few epochs, and periods below 35 d are not published (p. 4).
> 11. About 95% at $\varpi/\sigma_\varpi > 10$; ASAS-SN reaches the bright LPVs while contaminants are faint, so contamination is computed on each side of a line and transposed (p. 8).
> 12. It is null for all sources because of an archive-building problem (p. 17).

## Linked References
- [[Pulsating stars and Mira variables]]
- [[Asymptotic giant branch AGB]]
- [[Long-period variables in Gaia DR4, multi-period Fourier models, RV-photometry ratios and carbon star identification]]
- [[Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class]]
- [[DR4 Cepheid and RR Lyrae period-Wesenheit relations and consolidated intensity-averaged photometry]]
- [[DPACP-258_Supervised_Classification_of_Variable_Sources]]
- [[DPACP-250_Variable_YSOs]]
- [[DPACP-277_Pulsating_Stars]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
