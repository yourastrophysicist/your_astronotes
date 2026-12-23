---
layout: "default"
title: "DPACP-245 Astrophysical Parameters Validation"
---
# DPACP-245 Astrophysical Parameters Validation

## Metadata
- **Authors:** U. Heiter, A. Lobel, R. Carballo, C. Soubiran, G. Kordopatis, N. Brouillet, M. Fouesneau, A. J. Korn, et al.
- **Title:** Gaia Data Release 4: Scientific validation of the astrophysical parameters
- **Journal:** A&A, Gaia DR4 special issue (manuscript no. output, dated November 27, 2026)
- **Status:** check, received/accepted dates left blank in this version
- **PDF:** DR4-DPACP-245-astrophysical_parameters_validation.pdf

> **Source check (2026-12-02, pass 2).** Read in full: abstract, Sect. 1 and Table 1 (pp. 1-2), Sect. 2.1 overview of every module (pp. 3-4), UCA, QSOC, UGC (pp. 4-6), TGE and DIB-Spec (pp. 6-9), GSP-Phot, GSP-Spec, FLAME (pp. 9-14), ESP-HS, ESP-CS, ESP-UCD (pp. 14-20), cross-validation Sects. 3.1, 3.2, 3.4, 3.6, 3.7, 3.8 (pp. 20-31) and conclusions (pp. 30-31). Sects. 3.3 and 3.5 were read in pass 1 and their numbers are kept. Thesis remarks are my own context.

## Executive Summary
Companion validation paper to [[DPACP-237_Astrophysical_Parameters]]. All 14 Apsis modules were validated individually (sanity, internal, external) and across modules in eight test suites. Headline: atmospheric parameters from different modules agree to about 100 K in Teff, less than 0.1 dex in log g and about 0.1 dex in [M/H]; extinction agrees between general and specialised modules except for accreting young stars; masses, radii and ages are broadly consistent with external constraints and clusters. Well-defined failure regions: GSP-Spec Teff above 6000 K, hot-star metallicities, GSP-Phot metallicities below 5500 K, accreting T Tauri stars, close pairs, and FLAME age errors that are a bit too small (p. 1).

## 1. Introduction and Table 1
- Units: log g in cm s⁻² in the archive, written as dex in the text (p. 1).
- Gaia-only processing kept, with one exception: DSC also used infrared photometry (CatWISE). Epoch data used only by ESP-UCD and GSP-Spec. GSP-Spec publishes raw ("uncalibrated", "not-calibrated") and calibrated values (p. 2).

Cross-validation suites (Table 1, p. 2):

| Suite | Modules compared |
|---|---|
| Extragalactic | DSC, QSOC |
| Extinction | GSP-Phot, GSP-Spec, ESP-HS (and ESP-CS in Sect. 3.2) |
| XP/RVS | GSP-Phot vs GSP-Spec |
| Metallicity | GSP-Phot, GSP-Spec, FLAME |
| LRMA (luminosity, radius, mass, age) | GSP-Phot, FLAME |
| Star clusters | GSP-Phot, GSP-Spec, FLAME |
| Hot stars | GSP-Phot, ESP-HS |
| Cool stars | GSP-Phot, GSP-Spec, ESP-CS |

## 2.1 Overview of module validation
(pp. 3-4)
- **DSC**: quasar and galaxy purities up by several percent over DR3 (new algorithms plus CatWISE mode).
- **OA**: quality categories 0 to 6 per cluster (0 most similar). Several tens of millions in categories 0 to 2 are mostly low-z galaxies, QSOs, G or K stars; about 12 million in category 6 match no known type.
- **GSP-Phot**: about 1 billion sources; precise Teff, reliable log g; metallicities good, in particular for Teff > 5500 K.
- **GSP-Spec**: several tens of millions; new polynomial calibration against literature (suffix `_calib`).
- **FLAME**: limit G = 19 instead of 18.25; from about 300 to about 500 million (GSP-Phot input) and from about 5 to 29 million (GSP-Spec input); models now span [M/H] −3.2 to +0.45 dex instead of solar only.
- **ESP-ELS**: classification checked on about 10 000 SIMBAD sources. Spectral-type purity and completeness > 60% for most labels; best purity WD (90%), worst O (about 40%); completeness highest for UCD, M, AGB (about 99%), lowest for K (about 40%).
- **ESP-CS**: limit G = 18.25 instead of 13, so about 2 to about 4 million RVS sources.
- **ESP-UCD**: results with Teff < 2700 K almost doubled; range extended to 3000 K, adding 1.5 million sources. Teff offsets of about 100 K against some catalogues come from their calibrations. More than 80 000 sources have youth index > 0.25, at least 5000 of them are YSOs in SIMBAD. Epoch RP for almost 9000 sources.

## 2.2 Extragalactic products
**UCA** (pp. 4-5): three SOMs (stars, galaxies, quasars); each source goes to the best-matching unit, outlier if too far or ambiguous. F1 scores (Table 2):

| Type | Source type F1 | Subtype F1 |
|---|---|---|
| Star | 99.98% | 87.19% |
| Galaxy | 93.69% | 61.39% |
| Quasar | 85.22% | 71.73% |

Errors fall mostly in adjacent subtypes; OBA stars are confused with white dwarfs, late M with UCDs (so UCD precision is low), and K stars with quasars at 1.5 < z < 2.5 because SOM prototypes average out the quasar noise. Stellar contaminants in the plane are flagged in the third digit of `flags_uca`: galaxies when the BMU distance exceeds 2.81 × 10⁻⁵; quasars when `bp_rp` > 0.155, `parallax` > 0.205, `gaia_phot_bp_rp_excess_factor_corr` > 0.18 or `ruwe` > 5. The flags cut quasar candidates from 12 million to 850 thousand (about 7%) and galaxy candidates from 43 million to 1 million (less than 2.5%).

**QSOC** (p. 5): runs on `classprob_dsc_combmod_quasar` > 0.01, plus 6.1 million sources around lens candidates. At 20 < G < 20.5 the number with |Δz| < 0.1 rose from 70 in DR3 to 648 in DR4 (the paper calls this "a factor of 61%"; check, p. 5); at G = 20.5, 80% have |Δz| < 0.1 against 44% in DR3. The gain comes mostly from colour and absolute-magnitude likelihoods added to the cross-correlation; better S/N gives at most 5%. Plateau at about 95% for G ≲ 18 (host galaxy blending, weak lines smeared by BP/RP).

**UGC** (p. 6): z up to 0.6 for 13.5 ≤ G ≤ 21.5; 6.4 million candidates (DR3 1.4 million), limit pushed from G = 21 to 21.5. Completeness about 98%, quasar contamination about 1%, stellar contamination depends on density (globular clusters bad). Training used SDSS extinction < 0.5, so high-extinction sources get too-high redshifts. Against SDSS DR17 for 534 169 galaxies: mean difference 0.002, standard deviation 0.033, best at z < 0.35. See [[12_Integrated_Extragalactic_Tables]].

## 2.3 Interstellar medium
**TGE** (pp. 6-9)
- At high latitude only levels 6 or 7 (0.46 to 0.92° resolution) are possible; at low latitude up to level 11 (0.029°).
- Compared with Planck reddening converted with $R_V$ = 3.1 and scaled by 0.86 (Schlafly et al. 2010): an offset of about 0.1 mag in TGE $A_0$, independent of magnitude, inherited from GSP-Phot, not corrected in the catalogue. After subtracting it, agreement is good at |b| > 30°.
- Not reliable at |b| < 2 to 3° towards |l| < 90°. Caution towards LMC and SMC (a cloud at 0.4 < $A_0$ < 0.9 at small $A_V$).
- `a0_uncertainty` is the error of the mean, not the spread inside the pixel.
- At high extinction TGE is lower than Planck, better at higher HEALPix levels. Two explanations: tracers sample low-extinction holes; binning in $A_V$ ignores Planck errors (regression to the mean).

![gdr4 p245 tge planck](../../../assets/images/gdr4_p245_tge_planck.png)
*Fig. 7 of DPACP-245, p. 8. TGE $A_0$ against Planck $A_V$ per HEALPix at low extinction. The red fit sits about 0.1 mag above the dashed one-to-one line at $A_V$ = 0. That intercept is the GSP-Phot offset; subtract it yourself.*

> [!math]- Derivation: why binning in Planck $A_V$ biases the slope (my step)
> Let true extinction $x$, Planck measures $u = x + \epsilon_u$, TGE measures $v = x + \epsilon_v$. Binning on $u$ and averaging $v$ gives $E[v\lvert u] = E[x\rvert u]$. For a population with variance $\sigma_x^2$, $E[x\vert u] = \bar x + \frac{\sigma_x^2}{\sigma_x^2+\sigma_u^2}(u - \bar x)$. The slope is $\sigma_x^2/(\sigma_x^2+\sigma_u^2) < 1$. At high $u$ the binned TGE values fall below the identity even with no physical difference. This is the regression-to-the-mean effect the paper cites.

**DIB-Spec** (p. 9): kinematic check of the 862.1 nm carrier, rest wavelength 862.3141 nm in vacuum (Zhao et al. 2024). With |Z| ≤ 100 pc, `flags8621` ≤ 2, stacked S/N > 80, the LSR velocity follows Galactic rotation: positive in quadrants I and III rising with distance, negative in II and IV. Positive components up to about 40 km/s between l ≈ 180° and 240° match the Perseus arm in ¹²CO. Detectable distance is shorter between 90° and 180° and towards the centre in quadrant IV. See [[Diffuse interstellar bands and polycyclic aromatic hydrocarbons]].

## 2.4 Stellar modules
### GSP-Phot
(pp. 9-10)
- Method nearly unchanged; the BP/RP instrument model improved a lot, especially in BP, which rescued metallicities ("essentially useless in GDR3").
- Asteroseismic log g (Yu et al. 2018, Serenelli et al. 2017): error statistics half of DR3; below 0.1 dex for log g ≳ 3.5; giants mostly below 0.3 dex.
- Predicted $\nu_\text{max}$ and $\Delta\nu$ from GSP-Phot Teff, M, R match Kepler well, suggested as initial guesses for TESS or PLATO pipelines.
- Against GALAH DR4 and MWM DR19 (G < 18): median Teff difference 100 K (GALAH) and 127 K (MWM); log g excellent with GALAH, 0.1 to 0.2 dex systematics with MWM; [M/H] good above 5500 K, median differences 0.2 to 0.4 dex below.
- Close pairs (within 1.5″): filter on the corrected flux excess factor (Fabricius 2026, Sect. 14.3).

> [!math]- Derivation: predicting $\nu_\text{max}$ and $\Delta\nu$ from GSP-Phot (standard scaling relations, my step)
> $$\frac{\nu_\text{max}}{\nu_{\text{max},\odot}} \approx \frac{M/M_\odot}{(R/R_\odot)^2\sqrt{T_\text{eff}/T_{\text{eff},\odot}}},\qquad \frac{\Delta\nu}{\Delta\nu_\odot} \approx \sqrt{\frac{M/M_\odot}{(R/R_\odot)^3}}$$
> The first follows the acoustic cut-off frequency, $\nu_\text{ac}\propto g/\sqrt{T_\text{eff}}$ with $g\propto M/R^2$; the second is the sound-crossing time, $\propto\sqrt{\bar\rho}$. GSP-Phot gives M, R and Teff, so both are predicted. Agreement tests M and R together. See [[Stellar scaling relations]] and [[Asteroseismology for stellar mass, radius and age, and why the planet age equals the star age]].

![gdr4 p245 gspphot surveys](../../../assets/images/gdr4_p245_gspphot_surveys.png)
*Fig. 14 of DPACP-245, p. 12. GSP-Phot Teff, log g and [M/H] residuals against MWM DR19 (left) and GALAH DR4 (right) for G < 18. Look at the [M/H] panels: the running median bends away from zero below about 5500 K.*

### GSP-Spec
(pp. 10-13)
- More than 35 million sources, about 6 times DR3. Three versions of the main parameters (raw, calibrated, ANN); calibrated strongly recommended.
- Known issue: calibrated [α/Fe] and abundances whose raw value is NaN must be discarded.
- Gaia FGK Benchmark Stars v3: 150 in common (140 HQ, 7 MQ, 3 GS). Teff: about 500 K too cool above 6000 K (already in DR3; the XUpLim and XUncer flags include a safe Teff range); below 6000 K bias almost negligible, dispersion about 100 K. Panel statistics in Fig. 15: Teff −5.7 ± 129.3 K, log g 0.1 ± 0.1, [M/H] −0.03 ± 0.11, [α/Fe] −0.01 ± 0.06 dex.
- Abundances (Mg, Si, Ca, Ti, Cr, Fe, Ni only): biases of 0.1 to 0.2 dex; mild Teff gradient for [Si/Fe] and [Fe/H]; [Mg/Fe] largest offset −0.16 dex with no Teff trend, consistent with a 0.10 to 0.15 dex overestimate reported for solar-type stars.

![gdr4 p245 gspspec gbs](../../../assets/images/gdr4_p245_gspspec_gbs.png)
*Fig. 15 of DPACP-245, p. 12. Calibrated GSP-Spec Teff, log g, [M/H] and [α/Fe] minus Gaia FGK Benchmark Stars v3, coloured by GS, MQ, HQ. Note the −500 K Teff drop above 6000 K, while the other three panels are flat.*

See [[GSP-Spec chemistry from RVS spectra in DR4, calibrated metallicities and flags]] and [[DPACP-265_GSP-Spec]].

### FLAME
(pp. 11-14)
- Two flavours (`ap_xp`, `ap_rvs`); the `ap_rvs` one used preliminary calibrated GSP-Spec inputs. New: model L, Teff, [M/H], log g; Lebreton & Reese (2020) optimisation; solar-metallicity prior removed.
- **Wide binaries** (Lindegren et al. 2026): both components 0.8 to 1.5 $M_\odot$ (below 0.8 ages unconstrained, above 1.5 ages below about 1 Ga), age error < 4 Ga, G < 15. 24 808 pairs (`ap_xp`): median offset −0.39σ, 66% within 1σ, 87% within 3σ. 9881 pairs (`ap_rvs`): −0.32σ, 59% and 89%. σ is half the width of the confidence interval. Expected 99% within 3σ, so age errors are underestimated or systematics are missing. An over-density near (4, 11) Ga is probably a low-quality secondary with too old an age.
- **StarHorse** (Queiroz et al. 2023), unfiltered: `ap_xp` 767 795 stars, mass median 6% with MAD 6%, slight trend below 1.2 $M_\odot$; age −0.3 ± 1.0 Ga (inputs differ by 25 K, +0.06 dex, −0.01 dex). `ap_rvs` 631 871 stars (Fig. 19 caption says 631 844; check p. 15): mass 7 ± 7%, age −0.6 ± 1.3 Ga, FLAME often younger (inputs differ by −125 K, 0.06 dex, −0.05 dex); HQ subset (66%) gives 6 ± 7%.

![gdr4 p245 flame wide binaries](../../../assets/images/gdr4_p245_flame_wide_binaries.png)
*Fig. 17 of DPACP-245, p. 15. Left: FLAME age of component 1 against component 2 in wide binaries (`ap_xp`), with KDE contours at 50, 80, 90%. Right: age difference in units of σ for `ap_xp` and `ap_rvs`. The histograms are narrow but have wings beyond ±3σ: about 11 to 13% of pairs instead of 1%.*

> [!math]- Derivation: what the wide-binary test measures (my step)
> If both ages are unbiased with Gaussian errors $\sigma_1$, $\sigma_2$, then $\Delta = \tau_1 - \tau_2 \sim \mathcal{N}(0, \sigma_1^2+\sigma_2^2)$. The paper scales by a single σ per pair, so the expected spread of $\Delta/\sigma$ is about $\sqrt 2$ if $\sigma_1\approx\sigma_2$. Even with that factor, the fraction beyond 3σ should be small; 11 to 13% points to heavy tails, i.e. occasional large errors (bad secondary, binarity, wrong phase). The median offset of −0.3σ to −0.4σ means component 1 is systematically younger than component 2 in the ordering used (check how components are labelled, p. 13).

See [[FLAME masses, radii and ages in Gaia DR4 and their validation]] and [[DPACP-238_Masses_and_Ages_FLAME]].

### ESP-HS
(p. 14)
- New: parallaxes and evolutionary tracks to constrain log g in BP/RP-only mode; [Fe/H] and $R_0$ fitted. BP/RP+RVS mode is more accurate (G < 14 and Paschen lines).
- [Fe/H] is the least constrained, worse above 9000 K; start fixed at solar. Above 30 000 K Teff is underestimated increasingly with temperature and log g overestimated by 0.15 dex against Holgado et al. (2022); clusters with PARSEC suggest log g underestimated.
- $R_0$ improves for $A_0$ > 0.5 and shows systematics against Maíz Apellániz & Barbá (2018) for O stars, possibly from different extinction functions and the 360 to 1000 nm range used. Cluster $A_V$ against Hunt & Reffert (2024) agrees fairly, higher $R_0$ giving larger $A_V$.

### ESP-CS
(pp. 15-17)
- About 4.0 × 10⁶ sources with RVS activity; 84% have relative uncertainty below 1 on the combined index; index independent of S/N, errors grow at low S/N.
- DR3 to DR4 correlation: ΔW 0.72 to 0.83, $R'_\text{IRT}$ 0.53 to 0.75, depending on the AP set.
- The three lines T1, T2, T3 (849.8, 854.2, 866.2 nm) follow well-defined mutual relations; accretors populate the high-emission tails. No significant departure from LTE established.
- Against LAMOST (Huang et al. 2024, R ≃ 1800): correlation about 0.4 per line, slopes 1.3 to 1.6, offsets about 0.01 nm, Teff-dependent residuals. ESP-CS is a reliable *relative* activity measure; absolute calibration across surveys needs care.
- T Tauri parameters against CASPAR, Manara et al. (2023), Gaia-ESO: Teff bias about 3%, scatter 7%; log g scatter about 0.3 dex; metallicities poor; $\dot M$ bias about −0.2 dex, scatter 0.95 dex; masses and radii less reliable. $R'_\text{IRT}$ correlates with $\dot M$ up to log($\dot M$/$M_\odot$ yr⁻¹) ≈ −7.5.

See [[Gaia DR4 magnetic activity indicators from RVS, the Ca II IRT index and the H alpha index]].

### ESP-UCD
(pp. 17-20): epoch RP spectra (ridge regression reconstruction) give Teff and Hα pEW time series in `ap_xp_epoch`; publication was incomplete (known issue). Six examples (Fig. 24): five known young UCDs with discs (e.g. a M7.5 brown dwarf of 0.04 to 0.05 $M_\odot$ in Cha I; an M6 Upper Sco member with a protoplanetary disc) show Hα variability explained by variable accretion; one new detection, Gaia DR4 6087055289459376256 in ν Cen (Sco-Cen), with no prior SIMBAD record of Hα emission. Most sources show no such clear emission.

## 3. Cross-module validation
### 3.1 Extragalactic
(pp. 20-21) DESI DR1 AGN/Galaxy VAC (completeness 99.2%, purity 98.3%): 201 902 quasars with G = 18 to 20.1, z = 0.15 to 4.45, of which 201 618 have a QSOC redshift. Metrics on $x = (z_\text{pred} - z_\text{true})/(1+z_\text{true})$: catastrophic if |x| > 0.15; bias = mean x of non-catastrophic; NMAD = 1.4826 × median(|x − median(x)|).

| Selection | z range with 1 − f_c > 0.88 | mean 1 − f_c | bias | NMAD |
|---|---|---|---|---|
| no filter | 0.7 to 3.2 | 0.964 | −7.1 × 10⁻⁴ | 3.9 × 10⁻³ |
| filtered (either rule) | about 0.2 to 3.9 | about 0.977 | about −4 × 10⁻⁴ | 3.5 × 10⁻³ |

Rules: (2) `redshift_qsoc_logprob` > 3.4 & `redshift_qsoc_prob` > 0.64 & `zscore_qsoc` > 0.5; (3) `classprob_dsc_combmodalpha_quasar` > 0.6 & `redshift_qsoc_prob` > 0.64. Completeness 0.941 (z 0.7 to 3.2), 0.852 (0.2 to 3.8), 0.767 (0.2 to 4.0) for selections 1, 2, 3.

### 3.2 Extinction
(pp. 21-23)

| Comparison | N | Mean Δ$A_0$ | σ |
|---|---|---|---|
| GSP-Phot − ESP-HS (`flags_esphs` ≤ 1) | 5 991 411 | −0.08 mag | |
| ESP-CS − GSP-Phot, $p_\text{CTTS}$ < 0.1 | 2 922 787 | +0.06 mag | 0.17 mag |
| ESP-CS − GSP-Phot, $p_\text{CTTS}$ ≥ 0.1 | 10 427 | −2.14 mag | 1.76 mag |

The 0.1 threshold is for this test only, not a universal classification cut. GSP-Phot, lacking an accretion component, absorbs the blue excess into higher extinction (1 to 6 mag where ESP-CS gives ≲ 1 mag). The comparison does not say which is right.

![gdr4 p245 espcs a0 ctts](../../../assets/images/gdr4_p245_espcs_a0_ctts.png)
*Fig. 27 of DPACP-245, p. 23. ESP-CS against GSP-Phot $A_0$. Left, $p_\text{CTTS}$ < 0.1: tight one-to-one. Right, $p_\text{CTTS}$ ≥ 0.1: ESP-CS stays below 1 mag while GSP-Phot spreads to 6 mag. A photospheric model on an accreting star turns UV excess into dust.*

See [[ESP-CS accretion rates in Gaia DR4 need the CTTS probability from two temperature scales before they mean accretion]].

### 3.3 XP and RVS consistency
(pp. 23-25) Sample: 9 414 913 stars in GSP-Spec GS with GSP-Phot MARCS, S/N > 15, RUWE < 1.4, ϖ/σ > 5. Calibrated GSP-Spec minus GSP-Phot medians (robust σ): Teff −51 (153) K, log g −0.04 (0.10) dex, [M/H] −0.10 (0.17) dex. Calibration cuts the log g dispersion from 0.7 to 0.2 dex. Red clump Kiel diagrams in Fig. 29.

### 3.4 Metallicities
(pp. 25-26) `mh_gspphot` vs `mh_gspspec_calib` for 100 000 MQ stars: zero points differ by 0.1 dex (GSP-Phot more metal-rich), worse on the metal-poor side, MAD 0.14 dex. Both recover the "Poor Old Heart" (GSP-Phot most clearly at G < 17; GSP-Spec in MQ, with scanning-law imprints) and the "Three Phases" in [M/H] versus circularity η = $L_z/L_\text{circ}$ (η taken from Chandra et al. 2024). GSP-Phot overestimates [M/H] of the oldest radial-orbit phase, which should stay below [Fe/H] ≈ −1, and underestimates some circular-orbit stars. `mh_gspspec_calib` reproduces the open-cluster radial gradient.

### 3.5 Radii and masses
(pp. 25-27) 100 000 random stars.
- `ap_xp`, GSP-Phot vs FLAME: radii agree to 0.3% median, more than 80% within 2%; masses +3% offset (FLAME higher above 4500 K), MAD 1.5%.
- GSP-Phot vs `ap_rvs` FLAME (MQ): MAD 5.7% in R, 10.7% in M, with a split at Teff = 5300 K; above it (mostly dwarfs) FLAME radii are 3.8% smaller and masses centred within 2%.

![gdr4 p245 radius mass xval](../../../assets/images/gdr4_p245_radius_mass_xval.png)
*Fig. 35 of DPACP-245, p. 27. Relative radius (left) and mass (right) differences, GSP-Phot minus RVS-based FLAME, against `teff_gspspec_calib` for 100 000 MQ stars. The break at 5300 K separates giants and dwarfs.*

### 3.6 Star clusters
(pp. 26-27) About 230 000 members (Cantat-Gaudin et al. 2020, refined with Hunt & Reffert 2024), 40 to more than 700 per cluster, clusters younger than 0.1 Ga excluded; references from PARSEC isochrones. Table 3:

| Residual | Module | Median | MAD |
|---|---|---|---|
| ΔTeff | GSP-Phot | 226 K | 342 K |
| ΔTeff | GSP-Spec | 6 K | 160 K |
| Δlog g | GSP-Phot | −0.18 | 0.17 dex |
| Δlog g | GSP-Spec | −0.48 | 0.44 dex |
| Δ$A_G$ | GSP-Phot | 0.31 | 0.22 mag |
| ΔM/M | FLAME | 0.01 | 0.11 |
| Δτ/τ | FLAME | 0.80 | 0.10 |
| Δτ/τ | GSP-Phot | 0.82 | 0.15 |

The Δτ/τ medians of 0.80 and 0.82 look inconsistent with the text, which says ages are consistent and gives NGC 188 a FLAME median of 7.2 Ga (MAD 0.8) against 6.8 Ga in the literature. Check the definition in Table 3 (p. 28). GSP-Phot overestimates Teff in general but underestimates it for giants and supergiants at 5000 to 8000 K; GSP-Spec underestimates Teff for hot stars and log g for giants. In NGC 188, blue stragglers get younger and binary-sequence stars older FLAME ages.

### 3.7 Hot stars
(pp. 27-30) `ap_hot` × `ap_xp`: 8 038 721 A, 4 598 696 B, 408 282 O stars; with `flags_esphs` 0 or 1: 4 981 478 A, 1 004 500 B, 5434 O. ESP-HS lower limit 7500 K, GSP-Phot reaches 7200 K.
- Teff: A and B residuals centred within about 100 K, A-star HWHM below about ±500 K; O stars ±2000 to ±4000 K. About 65 000 sources (about 1% of the B sample) are variable F and A stars to which ESP-HS assigns too high $A_0$ and Teff by about 3000 to 5000 K.
- log g: A stars offset below 0.1 dex; B stars HWHM ≃ 0.15 dex.
- $A_0$: A stars ±0.12 mag; B stars +0.1 mag above $A_0$ ≳ 2; O stars +0.15 mag.
- [Fe/H]: ESP-HS minus GSP-Phot shifted by about +0.3 dex (A), +0.8 dex (B), +1.1 dex (O), with spikes; even A-star wide binaries keep a 0.3 dex shift. Hot-star metallicities are not usable for abundance work.

### 3.8 Cool stars
(pp. 29-31)

| ESP-CS − GSP-Phot | $p_\text{CTTS}$ < 0.1 | $p_\text{CTTS}$ ≥ 0.1 |
|---|---|---|
| Teff | +24 K (σ 285 K) | −1121 K (σ 1201 K) |
| [M/H] | +0.16 dex (σ 0.27) | +1.22 dex (σ 1.11) |

BP/RP constrains metallicity only weakly even for non-accretors; agreement is internal consistency, not accuracy.

## 4. Conclusions
(p. 30) Three exceptions to the Gaia-only, mean-data baseline: epoch spectra (GSP-Spec for Cepheids and RR Lyrae, ESP-UCD for UCDs), IR data in DSC, and calibrated GSP-Spec values. New products (UCA SOMs, DIBs, high-resolution TGE, hot-star metallicities, accretion, UCD youth) all show "scientifically meaningful performance". Remaining systematics are characterised and can be mitigated with the quality indicators and calibrated values.

## Comparison with DR3
| Item | DR3 | DR4 | Page |
|---|---|---|---|
| GSP-Phot [M/H] | essentially useless | usable, good above 5500 K | 9 |
| GSP-Phot log g vs asteroseismology | reference | errors halved | 9 |
| GSP-Spec | about 6 times fewer | more than 35 million | 11 |
| FLAME | G < 18.25, solar [M/H] only, 5 million RVS | G < 19, −3.2 to +0.45, 29 million RVS | 3 |
| QSOC at G = 20.5 | 44% with |Δz| < 0.1 | 80% | 5 |
| UGC | 1.4 million, G < 21 | 6.4 million, G < 21.5 | 6 |
| ESP-CS RVS | G < 13, about 2 million | G < 18.25, about 4 million | 4 |
| ESP-HS | $R_0$ = 3.1 fixed | $R_0$ and [Fe/H] fitted | 14 |

## Caveats and known limitations
- Discard calibrated GSP-Spec [α/Fe] and abundances whose raw value is NaN (p. 11).
- Close pairs (< 1.5″): filter GSP-Phot on the corrected BP/RP flux excess factor (p. 10).
- GSP-Spec Teff about 500 K too cool above 6000 K (p. 11).
- GSP-Phot [M/H] off by 0.2 to 0.4 dex below 5500 K; 0.1 dex more metal-rich than GSP-Spec (p. 10, p. 25).
- ESP-HS: [Fe/H] unreliable above 9000 K; Teff and log g biased above 30 000 K; about 65 000 F/A variables masquerade as B stars (p. 14, p. 28).
- Accreting stars: GSP-Phot Teff, $A_0$ and [M/H] strongly biased (p. 21, p. 29).
- FLAME age errors underestimated (87 to 89% within 3σ) (p. 14).
- TGE: 0.1 mag offset, unreliable at |b| < 2 to 3° in the inner Galaxy, LMC/SMC contamination (pp. 7-8).
- UGC: high-extinction regions give too-high z; globular clusters contaminated (p. 6).
- UCA: UCD class contaminated by late M stars; K stars confused with 1.5 < z < 2.5 quasars (p. 5).

## Using it
Untested; column names as printed in the paper.

QSOC quasars with the filter rule (3):
```sql
-- untested
SELECT q.source_id, q.redshift_qsoc, q.redshift_qsoc_prob
FROM gaiadr4.qso_candidates AS q
JOIN gaiadr4.ap_class AS c ON c.source_id = q.source_id
WHERE c.classprob_dsc_combmodalpha_quasar > 0.6
  AND q.redshift_qsoc_prob > 0.64
```

XP/RVS comparison sample like Sect. 3.3 (without the GS condition and S/N cut):
```sql
-- untested
SELECT g.source_id, x.teff_gspphot, r.teff_gspspec_calib,
       x.mh_gspphot, r.mh_gspspec_calib
FROM gaiadr4.gaia_source AS g
JOIN gaiadr4.ap_xp  AS x ON x.source_id = g.source_id
JOIN gaiadr4.ap_rvs AS r ON r.source_id = g.source_id
WHERE g.ruwe < 1.4 AND g.parallax / g.parallax_error > 5
  AND x.libname_gspphot = 'MARCS'
```

Python, error budget for a host after this paper (values from Sects. 2.4 and 3):
```python
# untested
import numpy as np
def inflate(sig_formal, sig_sys):
    return np.hypot(sig_formal, sig_sys)
def host_errors(teff_err_archive, mass_rel_archive):
    teff_err = inflate(teff_err_archive, 100.0)  # K, ~100 K inter-module systematics (abstract)
    mass_rel = inflate(mass_rel_archive, 0.06)   # FLAME vs StarHorse MAD 6% (ap_xp)
    return teff_err, mass_rel
```

## Thesis angle
- **External error budget for hosts.** For FGK dwarf hosts: about 100 K in Teff, < 0.1 dex in log g, about 0.1 dex in [M/H] between modules; FLAME mass 6 to 7% scatter against StarHorse and 1 to 11% against clusters; radius agreement 0.3% within `ap_xp` but 3.8% offset to `ap_rvs` dwarfs. Add these in quadrature to archive errors before converting an astrometric orbit to a planet mass ($M_p \propto M_\star^{2/3}$ at fixed period and semi-major axis in angle, so a 6% mass error gives about 4% in $M_p$; my step). See [[Host star mass from Gaia DR4 Apsis for converting an astrometric orbit into a planet mass]].
- **Which to trust.** GSP-Spec calibrated values below 6000 K; GSP-Phot above 5500 K for [M/H]; avoid GSP-Spec Teff above 6000 K for F-type hosts.
- **Young hosts.** Use ESP-CS with the CTTS probability; GSP-Phot gives too-hot Teff and too-high $A_0$ for accretors.
- **Activity as RV-jitter proxy.** ESP-CS $R'_\text{IRT}$ is a good relative index; do not mix with LAMOST without cross-calibration.
- **Open.** Wide binaries show FLAME age errors too small; a planet-host sample in wide binaries could test this directly.

## Points to remember
- 14 modules validated singly, eight cross-validation suites (Table 1).
- Inter-module agreement: about 100 K, < 0.1 dex log g, about 0.1 dex [M/H].
- GSP-Phot log g errors halved vs DR3; Teff 100 to 127 K hotter than GALAH/MWM; [M/H] off below 5500 K.
- GSP-Spec calibrated: near-zero bias vs benchmarks below 6000 K, about −500 K above.
- FLAME wide binaries: 87 to 89% within 3σ, so age errors are too small.
- FLAME vs StarHorse: mass +6 to 7%, age −0.3 to −0.6 Ga.
- GSP-Phot vs FLAME radii agree to 0.3% in `ap_xp`.
- TGE: +0.1 mag offset to Planck, from GSP-Phot.
- Accretors: GSP-Phot $A_0$ too high by about 2 mag and Teff by about 1100 K relative to ESP-CS.
- Hot-star [Fe/H]: ESP-HS and GSP-Phot differ by +0.3 to +1.1 dex.
- QSOC: 80% |Δz| < 0.1 at G = 20.5 (DR3 44%); UGC σ_z = 0.033.

## Questions to check yourself
1. How do GSP-Phot log g errors against Kepler asteroseismology compare between DR3 and DR4?
2. What bias appears in calibrated GSP-Spec Teff above 6000 K against benchmark stars?
3. What do wide binaries reveal about FLAME age uncertainties, and what fraction would you expect within 3σ?
4. What are the median offsets between GSP-Phot and calibrated GSP-Spec in Teff, log g and [M/H]?
5. For which stars does GSP-Phot fail badly enough that ESP-CS or ESP-HS must be used instead?
6. What offset does TGE show against Planck, and where does it come from?
7. Why might TGE fall below Planck at high extinction even if both were right?
8. Which flags cut UCA quasar contamination, and by how much?
9. How do ESP-CS and GSP-Phot extinctions compare for low and high $p_\text{CTTS}$?
10. How consistent are ESP-HS and GSP-Phot metallicities for O, B, A stars?

> [!example]- Answers
> 1. Error statistics are half of DR3; below 0.1 dex on the main sequence (p. 9).
> 2. About 500 K too cool (p. 11).
> 3. 87% (`ap_xp`) and 89% (`ap_rvs`) within 3σ against an expected 99%: errors too small or missing systematics (p. 14).
> 4. −51 K, −0.04 dex, −0.10 dex (GSP-Spec minus GSP-Phot) (p. 23).
> 5. Accreting T Tauri stars (ESP-CS); OBA stars are covered by ESP-HS, but hot-star [Fe/H] is poor in both (p. 21, p. 29).
> 6. About +0.1 mag, inherited from GSP-Phot $A_0$ (p. 7).
> 7. Tracers sample low-extinction holes, and binning in noisy Planck $A_V$ gives regression to the mean (p. 9).
> 8. Third digit of `flags_uca` from `bp_rp`, `parallax`, corrected excess factor and `ruwe`; quasars 12 million to 850 thousand (p. 5).
> 9. +0.06 ± 0.17 mag for $p_\text{CTTS}$ < 0.1; −2.14 ± 1.76 mag for ≥ 0.1 (p. 23).
> 10. Not consistent: shifts of about +0.3 (A), +0.8 (B), +1.1 dex (O) (p. 29).

## Linked References
- [[11_Astrophysical_Parameters_Apsis]]
- [[Validation of Gaia DR4 astrophysical parameters against benchmark stars and surveys]]
- [[Gaia DR4 astrophysical parameter tables, where to find host star Teff, logg, metallicity, mass and radius]]
- [[FLAME masses, radii and ages in Gaia DR4 and their validation]]
- [[GSP-Spec chemistry from RVS spectra in DR4, calibrated metallicities and flags]]
- [[Total Galactic extinction maps in Gaia DR4, TGE HEALPix A0 from distant tracers]]
- [[ESP-CS accretion rates in Gaia DR4 need the CTTS probability from two temperature scales before they mean accretion]]
- [[Stellar scaling relations]]
- [[DPACP-237_Astrophysical_Parameters]], [[DPACP-238_Masses_and_Ages_FLAME]], [[DPACP-265_GSP-Spec]], [[DPACP-239_Emission-Line_Stars]]
- [[Gaia_DR4_MOC]]
