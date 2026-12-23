---
layout: "default"
title: "DPACP-276 PMS Oscillators"
---
# DPACP-276 PMS Oscillators

## Metadata
- Authors: S. Leccia, V. Ripepi, M. Marconi, A. Garofalo, R. Molinaro, G. Clementini, et al. (19 authors, last L. Eyer).
- Title as printed: "Gaia Data Release 4: Specific processing and validation of pre-main sequence oscillators".
- Journal: A&A, Gaia DR4 special issue, manuscript no. output.
- Status as printed: A&A proofs, dated 30 November 2026.
- PDF: DR4-DPACP-276-PMSOscillators.pdf
- Documentation chapter: [[10_Variability_Processing]]. Sister paper on variable YSOs: [[DPACP-250_Variable_YSOs]].

> **Source check (2026-12-02, pass 2).** Read: abstract, introduction and pipeline Sect. 2 (p. 1-5), sample selection Sect. 3 and final sample Sect. 4 (p. 5-8), grading, SED analysis, HR diagram, Spitzer diagram and confidence score Sect. 5 (p. 8-13), TESS verification Sect. 6, literature cross-match Sect. 7 and conclusions (p. 13-16), appendix figure captions (p. 21-23). Table rows of Tables 1-3 and A.x not transcribed. All numbers are from the paper.

## Executive Summary
`vari_pms_oscillator` is the first official run of the `PMSOscillator` Specific Object Study. It searches the Galactic plane ($\lvert b\rvert < 15^\circ$) for intermediate-mass pre-main-sequence (PMS) pulsators: PMS $\delta$ Scuti, PMS $\gamma$ Doradus and hybrids. It combines G, GBP, GRP light curves with H$\alpha$ from XP epoch spectra, CU8 astrophysical parameters, 2MASS and WISE infrared colours, and SED modelling. The archive table has 323 sources, limited by the validation deadline; a further 240 were recovered afterwards, giving a 563-source master catalogue at CDS (163 Robust, 338 Strong, 62 Plausible), including 90 new PMS pulsator candidates. About 65% have visually coherent folded light curves. Background: [[Young stellar object disks]], [[YSO variability in Gaia DR4, Q-M morphology, colour-magnitude slopes and PMS oscillators]].

### Key numbers

| Quantity | Value | Page |
|---|---|---|
| Initial pool (best class DSCT_SXPHE, GDOR or YSO, prob >= 0.5) | about 3 million | p. 5 |
| Total pipeline catalogue for frequency histograms | about 1 million | p. 21 |
| Archive `vari_pms_oscillator` | 323 (314 pipeline + 9 added by hand) | p. 7 |
| Recovered after release | 240 | p. 7 |
| Master CDS catalogue | 563 | p. 7, 15 |
| Robust / Strong / Plausible | 163 / 338 / 62 | p. 12 |
| New PMS pulsator candidates | 90 | p. 15 |
| In `vari_yso` | 393 (70%) | p. 14-15 |
| TESS light curves / matches | 390 / 64 (16.4%) | p. 13-14 |
| G epochs | 46 to 180, median 88 | p. 2-6 |

## 1. Introduction
Intermediate-mass PMS stars (Herbig Ae/Be and their lower-mass relatives) cross the classical instability strip while contracting towards the ZAMS. Their $\delta$ Sct p modes and $\gamma$ Dor g modes probe interiors that are still adjusting, so asteroseismology can test PMS ages and masses where HR-diagram tracks disagree. Before Gaia, samples came from targeted cluster studies and space photometry of a few dozen stars (p. 1-2).

## 2. The PMS Oscillator pipeline

### 2.1 Selection method
Inputs: G, GBP, GRP time series and XP epoch spectra (p. 2-3).
- Latitude: $\lvert b\rvert < 15^\circ$, plus $G \le 17$ and more than 40 clean epochs.
- H$\alpha$ from XP (RP) epoch spectra by direct integration over pseudo-wavelengths 13-17 (616-665 nm), continuum from fixed windows 10-13 (599-616 nm) and 17-20 (665-688 nm). Negative equivalent width flags emission; flagged spectra were inspected visually.

> [!math]- Derivation: equivalent width from a pseudo-continuum (my steps)
> Define the continuum $F_c(\lambda)$ as the straight line joining the mean fluxes of the two side windows (the dashed line in Fig. 2).
> $\mathrm{EW} = \int_{\lambda_1}^{\lambda_2}\left(1 - \frac{F(\lambda)}{F_c(\lambda)}\right)d\lambda$ over the H$\alpha$ window.
> Absorption ($F < F_c$) gives EW > 0; emission ($F > F_c$) gives EW < 0. In pseudo-wavelength units the integral is a sum over the sampled RP points.
> Weakness: at XP resolution the "line" window is wide and the continuum is a linear interpolation across a curved SED. A steep or curved slope can push $F$ above the line without real emission, which is why the paper notes false positives and plans $r$ versus $r - \mathrm{H}\alpha$ diagrams for DR5 (p. 16).

![gdr4 p276 halpha xp](../../../assets/images/gdr4_p276_halpha_xp.png)
*Fig. 2 of DPACP-276, p. 4. Multi-epoch RP spectra (grey, 82 epochs) and median (red) of Gaia DR4 1648327402207566608. Pink: H$\alpha$ window; blue: continuum windows; dashed: estimated continuum. The bump above the dashed line in the pink band is the emission signal ($R_{\mathrm{H}\alpha}$ = -1.847).*

- Instability strip: $1 < \log g < 4.5$ and $5400 < T_\mathrm{eff} < 8400$ K, from DR4 CU8 tables (`ap_xp` GSP-Phot, `ap_rvs` GSP-Spec, `ap_emission`), with a DR3 GSP-Phot fallback requiring spatial and parallax compatibility (3$\sigma$ or 20%) with known star-forming regions (Table 2 lists regions with $\lvert b\rvert < 15^\circ$). This is a fixed temperature window, not a luminosity-dependent theoretical strip ($\log T_\mathrm{eff}$ = 3.73-3.92) (p. 10).

![gdr4 p276 pipeline](../../../assets/images/gdr4_p276_pipeline.png)
*Fig. 1 of DPACP-276, p. 3. Flowchart of the `PMSOscillator` pipeline from G, GBP, GRP time series and XP epoch spectra through latitude and H$\alpha$ selection, > 40 epoch check, three-frequency Fourier extraction with bootstrap uncertainties, and instability/colour checks.*

### 2.2 Frequency analysis method
- Pre-whitening of 4 d$^{-1}$ and its first six harmonics (the scanning-law signal, [[Gaia scanning law, six-hour spin and 63-day precession at 45 degrees, and why the number of transits depends on ecliptic latitude]]).
- Search 0.1-26.0 d$^{-1}$, up to three frequencies with SNR > 4 (Breger criterion), each validated with an F-test at 95% confidence.
- Global non-linear Fourier fit, errors from 200 bootstrap iterations (p. 4):
$$m(t) = z_p + \sum_{i=1}^{3} A_i \cos(2\pi f_i t + \phi_i)$$

> [!math]- Derivation: frequency resolution and why 26 d$^{-1}$ is reachable (my steps)
> Rayleigh resolution $\Delta f = 1/T$. With $T \approx 1881.7$ d, $\Delta f \approx 5.3\times10^{-4}$ d$^{-1}$, as quoted. Two modes closer than this cannot be separated.
> A 27 d TESS sector has $\Delta f \approx 0.037$ d$^{-1}$, about 70 times coarser. This is why Gaia can split close modes that TESS blends (Sect. 6).
> For even sampling at interval $\delta t$ the Nyquist limit is $1/(2\delta t)$. Gaia sampling is irregular (transit pairs separated by 106.5 min within a scan, plus random gaps), so there is no sharp Nyquist limit and frequencies well above the mean sampling rate can be recovered. The price is a complex spectral window with strong aliases at the 4 d$^{-1}$ spin frequency and its harmonics, which are pre-whitened and rejected.

### 2.3 Classification method
Operational classes (p. 4-5):

| Class | Frequency range |
|---|---|
| $\delta$ Sct | $5 < f < 80$ d$^{-1}$ |
| $\gamma$ Dor | $0.25 < f < 5$ d$^{-1}$ |
| Hybrid | frequencies in both regimes |

Only three frequencies are extracted, so in $0.25 < f < 5$ d$^{-1}$ g-mode pulsation and spot modulation cannot be told apart (p. 5).

### 2.4 Post-processing and output
Instability-strip and infrared checks are applied after the pipeline, using CU8 tables and external photometry.

## 3. Sample selection and quality criteria
- Classification probability raised from 0.5 to 0.6: most candidates cluster just above 0.5 (degenerate types), and this cut removes about two-thirds of the intermediate sample (p. 6).
- $f_1$ SNR > 12; $f_1$ found within 1% in G, GBP and GRP; frequencies within 0.02 d$^{-1}$ of 4 d$^{-1}$ or harmonics rejected.
- Youth: visual confirmation of H$\alpha$ emission or filled-in profile in epoch and mean XP spectra.
- Infrared excess (Table 1, Fig. 3): 2MASS plus AllWISE colours $(J-H)$, $(J-K_s)$, $(K_s - W2)$, $(W1-W2)$, $(W1-W3)$, $(W1-W4)$. $(W1-W3)$ and $(W1-W4)$ are combined with OR (Koenig and Leisawitz 2014): some sources have negative $W1-W3$ but positive $W1-W4$, i.e. excess only at long wavelength. Larger $K_s - W2$ means earlier, more embedded stages. Without AllWISE, unWISE plus 2MASS planes are used.

## 4. The final sample compilation
- 9 sources added by hand (Table 3): failed strict IR colours, failed IR and strip, or marginally failed $T_\mathrm{eff}$ with strong H$\alpha$ (e.g. Gaia DR4 2209766862845871104) (p. 7).
- Archive core: 323 fully inspected. Post-release: 240 more. No physical or methodological difference between the two subsets; the split is the data-ingestion cutoff. Master catalogue: 563.
- Visual taxonomy of folded light curves, published as `Folded_LC_Class` (CDS catalogue):

| Class | Meaning | Fraction |
|---|---|---|
| 1 | clean periodicity | 12% |
| 2 | noisy but coherent | 53% |
| 3 | binary or rotational | 8% |
| 4 | spurious or noise | 27% |

So 65% (classes 1 and 2) are robust pulsator candidates; users should prioritise them (p. 8).

![gdr4 p276 folded lc classes](../../../assets/images/gdr4_p276_folded_lc_classes.png)
*Fig. 4 of DPACP-276, p. 9. Examples of the four folded-light-curve classes. Compare the clean sinusoids of class 1 with the eclipses in class 3 (e.g. $f_1$ = 1.10 d$^{-1}$) and the incoherent scatter of class 4, where some $f_1$ near 11-12 or 25 d$^{-1}$ are artefacts.*

## 5. Validation strategy and quality grading

### 5.1 Empirical photometric grading (Types and Groups)
Table 4 separates spectral confirmation (Type) from photometric properties (Group) (p. 8-9):

| Type | Definition |
|---|---|
| A | CU8 validation: `classprob_espels_ttauristar` > 0.5 or `classprob_espels_herbigstar` > 0.4 in `ap_emission` (H$\alpha$ a plus) |
| B | no CU8 validation, robust H$\alpha$ emission |
| C | neither |

| Group | Criteria |
|---|---|
| Gold | $K_s - W2 > 1.5$, Type A, CU7 probability > 0.9 |
| Silver | $K_s - W2 > 1.0$ and CU7 > 0.8 (any Type); includes $K_s - W2 > 1.5$ failing CU7 > 0.9 |
| Bronze | remaining with CU7 > 0.6 |

CU7 probability is the maximum of `cls_yso_1vsrest_prob`, `cls_dsct_prob`, `cls_puls_pms_prob`.

### 5.2 Physical validation: SED analysis and evolutionary status
Photometry: Gaia G, GBP, GRP; 2MASS J, H, Ks; AllWISE W1-W4 for all 563. Two tools (p. 8-12):
1. **VOSA**: bolometric luminosity by integrating the dereddened SED, ATLAS9 models for the unobserved UV and far-IR; distances $d = 1000/\varpi$; $A_V$ formal errors about 0.1-0.5 mag.
2. **sedfitter** (Robitaille 2017): radiative-transfer grids to classify geometry (naked star, disk, envelope; Class I, II, III).

#### 5.2.1 HR diagram
$T_\mathrm{eff}$ from CU8, $L_\mathrm{bol}$ from VOSA, for 562 of 563 (one lacks IR). Confirmed PMS (mostly disk-bearing) sit well above the ZAMS between the 1.0 and 10.0 Myr PARSEC isochrones, contracting along radiative Henyey tracks. A subset is hotter than the strip's blue edge; a few lie below the ZAMS ($\log L_\mathrm{bol}/L_\odot \lesssim 0$), explained by the $T_\mathrm{eff}$-$A_V$ degeneracy: heavily obscured warm stars look cooler. With the +1$\sigma$ temperature error (often 1000 K or more for obscured stars) they fall inside the strip and above the ZAMS (p. 10-11).

![gdr4 p276 hr diagram](../../../assets/images/gdr4_p276_hr_diagram.png)
*Fig. 5 of DPACP-276, p. 10. HR diagram of the 563 PMS oscillator candidates (confirmed disk-bearing in orange, diskless candidates in blue, incomplete SED in orchid) with PARSEC isochrones (1 to 31.6 Myr), ZAMS, and the 5400-8400 K instability strip. The asymmetric error bar reflects $T_{\mathrm{eff}}$-$A_V$ degeneracy.*

> [!math]- Derivation: why $T_\mathrm{eff}$ and $A_V$ are degenerate (my steps)
> From broad-band colours alone, $c_\mathrm{obs} = c_0(T_\mathrm{eff}) + E(c)$ with $E(c) = A_V\,(k_1 - k_2)$ for band coefficients $k$.
> A hotter star (bluer $c_0$) with more extinction gives the same $c_\mathrm{obs}$ as a cooler, less reddened star. Along this line in $(T_\mathrm{eff}, A_V)$ space the SED fit is nearly flat.
> Moving the star cooler at fixed $L$ shifts it right in the HRD; underestimating $A_V$ also underestimates $L_\mathrm{bol}$, moving it down. Both push obscured stars below the ZAMS, as seen.

#### 5.2.2-5.2.4 SED modelling, infrared index, multi-grid fit
- Infrared spectral index $\alpha = d\log(\lambda F_\lambda)/d\log\lambda$; Class I/II-like if $\alpha \ge -1.6$ (used in the score).
- Multi-grid fitting: only statistically excellent fits kept, then a complexity penalty favouring the simplest geometry (naked star > disk > envelope) (p. 11-12).
- 45 sources (about 8%) failed `sedfitter` convergence (incomplete mid-IR, cloud blending) (p. 13).

#### 5.2.5 Spitzer colour-colour diagram
138 sources with IRAC photometry are placed against the Allen et al. (2004) Class I and Class II loci (Fig. 6, p. 12).

### 5.3 Multi-indicator PMS confidence score (0-10)
1. Empirical classification, up to 6 points (Type and Group).
2. Radiative topology, 2 points if `sedfitter` prefers a Class I/II disk or envelope model.
3. Photometric excess, up to 2 points: 1 from VOSA excess, 1 for $\alpha \ge -1.6$.

Tiers (Table 5, p. 12):

| Tier | Score | N | Share | Typical nature |
|---|---|---|---|---|
| Robust | >= 8 | 163 | 29% | disk-bearing Herbig Ae/Be or CTTS analogues |
| Strong | 5-7 | 338 | 60% | disk-depleted, weak-line PMS with H$\alpha$ |
| Plausible | <= 4 | 62 | 11% | near-ZAMS or marginal youth, need spectroscopy |

## 6. Independent frequency verification with TESS
390 of 563 have valid TESS light curves. With a 1% frequency tolerance, 64 (16.4%) match at least one Gaia frequency, mostly $f_1$: 22.2% for SPOC high-cadence targets, 11.5% for FFI QLP. 8 double and 2 triple matches (p. 13-14). Low overall match rates reflect different noise, cadence and window functions; where Gaia matches, it locks onto the real dominant frequency. In some stars (e.g. Gaia DR4 5224561569350531200) the 5.2 yr Gaia baseline resolves two close modes that blend in one 27 d sector.

![gdr4 p276 gaia tess example](../../../assets/images/gdr4_p276_gaia_tess_example.png)
*Fig. 7 of DPACP-276, p. 14. Gaia DR4 5224561569350531200: sparse Gaia light curve, periodogram and fold at $f_1$ = 0.4002 d$^{-1}$ (top) against TESS at 0.4006 d$^{-1}$ (bottom). Same frequency, but compare the noisy Gaia periodogram (window-function forest) with the single clean TESS peak.*

## 7. Cross-match with literature and new PMS candidates
471 (about 83%) match at least one YSO catalogue; 393 (70%) are in `vari_yso` ([[DPACP-250_Variable_YSOs]]). Of 92 absent from all YSO catalogues, 2 are known PMS oscillators, 26 are misclassified in SIMBAD, 64 are not in SIMBAD: 90 new PMS pulsator candidates, mostly in the high-confidence tiers (Table 6, p. 14-15).

## 8. Conclusions and DR5
First official PMSOscillator run; 563-source master catalogue at CDS with pulsation properties, ranking and subset membership (format in Table A.6). DR5 plans: lift the $\lvert b\rvert < 15^\circ$ cut, replace fixed-window H$\alpha$ with synthetic $r$ versus $r - \mathrm{H}\alpha$ diagrams (p. 15-16).

## Appendix highlights
- Frequency distributions: for about 1 million pipeline sources, $f_1$ shows strong peaks near 12 and 16 d$^{-1}$ and a group near 24 d$^{-1}$; the official 323 show low-frequency, 11-16 d$^{-1}$ and 24-26 d$^{-1}$ groups. Amplitudes of the official sources span about 0.001 to 0.2 mag with two humps (Fig. A.2). The paper does not attribute the peaks here (check p. 21); multiples of the 4 d$^{-1}$ spin frequency are the obvious suspect (my remark).
- All-sky distribution and distance distributions per star-forming region (Fig. B.1, B.2); XP epoch spectra and K-Means clustering of median XP spectra (Fig. C.1, C.2) (p. 22-23).

![gdr4 p276 freq amp hist](../../../assets/images/gdr4_p276_freq_amp_hist.png)
*Fig. A.2 of DPACP-276, p. 21. (a) Frequencies of the about 1 million pipeline sources, (b) of the 323 official sources, (c) amplitudes of the official sources, split by rank. The sharp peaks at about 12 and 16 d$^{-1}$ in (a) are far less prominent in (b): the validation removed most of them.*

## Comparison with DR3
There was no PMS oscillator SOS in DR3; this is its first run (p. 15). DR3 had only the YSO class in the classifier ([[DPACP-250_Variable_YSOs]]).

## Using it
Archive core with YSO cross-check (untested):
```sql
SELECT p.source_id, y.periodicity_asymmetry_class_g, y.colour_label
FROM gaiadr4.vari_pms_oscillator AS p
LEFT JOIN gaiadr4.vari_yso AS y USING (source_id)
```

Type A spectral confirmation from CU8 (untested):
```sql
SELECT p.source_id, e.classprob_espels_ttauristar, e.classprob_espels_herbigstar
FROM gaiadr4.vari_pms_oscillator AS p
JOIN gaiadr4.ap_emission AS e USING (source_id)
WHERE e.classprob_espels_ttauristar > 0.5 OR e.classprob_espels_herbigstar > 0.4
```
The pulsation columns of `vari_pms_oscillator` are not listed in this paper; check the DR4 datamodel. For `Folded_LC_Class` and the score tier use the CDS master table (Table A.6).

## Caveats and Known Limitations
- Only 323 of 563 validated candidates are in the archive; use the CDS table for completeness (p. 7).
- 27% of the 563 have spurious/noise folded curves and 8% look binary or rotational.
- $\gamma$ Dor versus spots ambiguous with three frequencies.
- $\lvert b\rvert < 15^\circ$ excludes parts of Orion and other high-latitude regions.
- Fixed-window XP H$\alpha$ gives false positives; visual review was needed.
- Fixed 5400-8400 K window, not a theoretical strip; $T_\mathrm{eff}$-$A_V$ degeneracy displaces obscured stars.
- 45 sources without `sedfitter` convergence; one without HRD position.
- TESS confirms only 16.4%; aliasing and window effects remain.
- Frequencies near 4 d$^{-1}$ harmonics are rejected, so genuine modes there are lost.

## Thesis angle
- **Young hosts for direct imaging and astrometry.** Robust-tier Herbig Ae/Be pulsators are young intermediate-mass stars with disks: prime targets for imaging young giant planets ([[Direct imaging limits, angular resolution, contrast and the old and young planet regimes]], [[SPHERE at the VLT, extreme adaptive optics and the young giants and disks it imaged]]). Asteroseismic ages would calibrate planet masses from cooling models.
- **Photometric variability as astrometric noise.** For young stars with NSS solutions, check pulsation amplitude and Folded_LC_Class; mmag pulsation is negligible for photocentre shifts, but class 3 (binary) sources matter.
- **Lesson on frequency analysis.** The 4 d$^{-1}$ pre-whitening and the TESS comparison are a model for validating periodic signals in sparse Gaia data, also for planet-period searches in epoch astrometry.
- **Open.** Mode identification, extension to high latitude, H$\alpha$ variability with epoch XP.

## Points to remember
- First PMSOscillator SOS; $\lvert b\rvert < 15^\circ$, $G \le 17$, more than 40 epochs.
- H$\alpha$ EW from XP pseudo-wavelengths 13-17 with continuum 10-13 and 17-20; negative means emission.
- Strip: 5400-8400 K, $1 < \log g < 4.5$.
- Pre-whiten 4 d$^{-1}$ and harmonics; search 0.1-26 d$^{-1}$, three frequencies, SNR > 4, F-test.
- $\delta$ Sct 5-80, $\gamma$ Dor 0.25-5 d$^{-1}$, hybrids both.
- Archive 323, CDS 563 (240 recovered later; no difference in quality).
- Folded_LC_Class: 65% coherent (classes 1-2).
- Score 0-10: empirical 6, topology 2, excess 2; Robust 163, Strong 338, Plausible 62.
- 70% also in `vari_yso`; 90 new candidates.
- TESS confirms 16.4% (22.2% SPOC); Gaia resolves close modes thanks to $\Delta f \approx 5.3\times10^{-4}$ d$^{-1}$.

## Questions to check yourself
1. Why is H$\alpha$ emission alone insufficient to identify PMS oscillators, and what else is combined?
2. How is the XP H$\alpha$ equivalent width measured and what causes false positives?
3. How does irregular Gaia sampling allow searches up to 26 d$^{-1}$, and what is the cost?
4. Why can the pipeline not separate PMS $\gamma$ Dor pulsators from spotted rotators?
5. Why are frequencies near 4 d$^{-1}$ removed?
6. What are the components and tiers of the confidence score?
7. What is `Folded_LC_Class` and which classes should be used?
8. Why do some candidates fall below the ZAMS?
9. Why does the CDS catalogue have 563 sources and the archive 323?
10. What did the TESS comparison show, positive and negative?
11. How were the 90 new candidates defined?
12. Why was the probability threshold raised from 0.5 to 0.6?

> [!example]- Answers
> 1. Emission marks youth or accretion, not pulsation; combined with frequency analysis, CU8 $T_\mathrm{eff}$/$\log g$ strip, IR excess and SED modelling (p. 2-6).
> 2. Integration over pseudo-wavelengths 13-17 relative to a linear continuum from 10-13 and 17-20; spectral slope can mimic emission (p. 3-4).
> 3. No regular Nyquist limit; cost is strong aliases at the spin frequency and a noisy window (p. 4).
> 4. Both produce 0.25-5 d$^{-1}$ signals, and three frequencies cannot reveal g-mode period spacings (p. 5).
> 5. 4 d$^{-1}$ is the 6 h spin of the scanning law; such signals are spacecraft artefacts (p. 4, p. 6).
> 6. Empirical up to 6, radiative topology 2, photometric excess 2; Robust >= 8, Strong 5-7, Plausible <= 4 (p. 12).
> 7. Visual fold quality 1-4; use 1 (clean) and 2 (noisy but coherent) (p. 8).
> 8. $T_\mathrm{eff}$-$A_V$ degeneracy: obscured warm stars look cooler and fainter (p. 10-11).
> 9. Manual validation was finished for 323 at database closure; 240 more were validated afterwards (p. 7).
> 10. 16.4% match (22.2% SPOC, 11.5% QLP), mostly $f_1$; Gaia resolves close modes blended in a sector (p. 13-14).
> 11. Absent from all YSO catalogues, minus 2 known PMS oscillators: 26 misclassified in SIMBAD plus 64 not in SIMBAD (p. 14-15).
> 12. Most candidates pile up just above 0.5 (ambiguous); 0.6 removes about two-thirds, keeping confident ones (p. 6).

## Linked References
- [[Young stellar object disks]]
- [[YSO variability in Gaia DR4, Q-M morphology, colour-magnitude slopes and PMS oscillators]]
- [[DSC, the Gaia DR4 discrete source classifier and its posterior class probabilities]]
- [[DPACP-250_Variable_YSOs]]
- [[DPACP-258_Supervised_Classification_of_Variable_Sources]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
