---
layout: "default"
title: "DPACP-265 GSP-Spec"
---
# DPACP-265 GSP-Spec

## Metadata
- **Authors:** P. A. Palicio, A. Recio-Blanco, P. de Laverny, C. Navarrete, C. Ordenovic, N. Nardetto, et al.
- **Title:** Gaia Data Release 4: The General Stellar Parametriser from Spectroscopy (GSP-Spec)
- **Journal:** A&A, Gaia DR4 special issue (manuscript no. output, dated November 24, 2026)
- **Status:** check, received/accepted dates left blank in this version
- **PDF:** DR4-DPACP-265-Gspspec.pdf

> **Source check (2026-12-02, pass 2).** Read in full: Sect. 1 and 2.1 to 2.3 pipeline, grids, abundances (pp. 1-4), Sect. 3 post-processing: polynomial, astrometric and asteroseismic calibrations (pp. 4-6), Sect. 4.1 stacked results (pp. 6-8), Sect. 4.2 epoch results (pp. 8-10), Sect. 5 flags and recommendations (pp. 9-11), Sect. 6 conclusions (pp. 11-12), Appendix B literature comparison (pp. 17-19) and Appendix A captions. Tables in Appendix F were not read line by line. Thesis remarks are my own context.

## Executive Summary
GSP-Spec derives Teff, log g, [M/H], [α/Fe] and individual abundances from Gaia RVS spectra alone (R ≈ 11 500, Ca II triplet region). In DR4 it covers about 35.75 million stars, six times DR3, down to S/N > 5, with 95% in 2 < G < 15.25. New: rotational-broadening grids, a grid up to 14 000 K, Ca II triplet cores masked, CU6 line spread function, three log g calibration routes (polynomial, astrometric, asteroseismic) recorded in `loggCalibFlag`, abundances of 21 species for 3 267 383 stars (8 new elements), and epoch parameters for 8 475 Cepheids and RR Lyrae. After calibration the median offsets to the literature are about 50 K, 0.12 dex in log g and 0.05 dex in [M/H] and [α/Fe]. The module chapter is [[11_Astrophysical_Parameters_Apsis]]; validation is in [[DPACP-245_Astrophysical_Parameters_Validation]].

## 2. The GSP-Spec pipeline in DR4
### 2.1 Main improvements
(pp. 2-3)
- Input: any stacked spectrum with S/N > 5 (DR3: S/N > 20): 22 127 848 spectra with 5 < S/N < 15 and 13 322 505 with S/N ≥ 15. Median RV uncertainty at the faint limit 2.4 ± 1.0 km/s.
- Epoch: almost 188 000 transit spectra of about 8 475 Cepheids and RR Lyrae (selected from DR3 CU7 variability), Doppler-corrected with epoch CU6 velocities; no S/N limit; sources with vbroad > 20 km/s excluded.
- Continuum renormalisation loop now stops at ΔTeff < 20 K, Δlog g < 0.01, Δ[M/H] < 0.05, Δ[α/Fe] < 0.1 dex (maximum 50 iterations); Monte Carlo realisations increased from 50 to 100.
- Cool stars (Teff ≲ 4000 K): TiO gives a pseudo-continuum well below unity, degenerate with the parameters. A dedicated cool-giant pipeline exists but was not used in DR4.
- Broadening: seven vbroad domains (Table F.1). S/N < 15 uses grid A (vbroad = 0, as DR3); S/N ≥ 15 uses grids B to G by vbroad; no vbroad measurement means grid B; epoch spectra use B to D.
- ANN: a separate data-driven network trained on 64 305 observed RVS spectra (962 wavelength points, S/N > 50) crossmatched with APOGEE DR17 (about 82%) and GALAH DR3 (about 18%), with label errors below 200 K, 0.2, 0.1, 0.1 dex. Not calibrated. Published in auxiliary columns (`*_gspspec_ann`); the main table is recommended.
- Cost: 160.2 CPU-years for 35 450 353 sources, plus 7.3 for epochs and 4.9 for post-processing.

### 2.2 Reference grids
(p. 3)
- 4D grid (Teff, log g, [M/H], [α/Fe]) of 77 141 spectra, 2600 ≤ Teff ≤ 14 000 K, each convolved with the rotational profiles of Table F.1.
- FGKM spectra (≤ 8000 K) as in DR3 with Grevesse et al. (2007) solar abundances, plus new molecular lists (NaH, CrH, PO, TiH, CaO, HCN, HCl, H₂O, C₂), VALD Stark broadening and Turbospectrum V19.1.5.
- Hot spectra (> 8000 K) from the CU6 grid, without [α/Fe] variation, so [α/Fe] was set by the classical relation (my rewrite of the piecewise rule in the text):
$$[\alpha/\text{Fe}] = \begin{cases} 0 & [\text{M/H}] \ge 0\\ -0.4\,[\text{M/H}] & -1 \le [\text{M/H}] \le 0\\ +0.4 & [\text{M/H}] \le -1\end{cases}$$
Hot spectra were renormalised to match the cool grid continuum at 8000 K.
- 5D grids for abundances: about 575 000 spectra per element, up to about 750 800 for Ca, Ti, Fe. **No rotational broadening** in these grids, so abundances of fast rotators need care.
- LSF: DR3 used a Gaussian at R ∼ 11 500; DR4 uses the CU6 LSF to remove systematic differences between the two fields of view (Fig. F.1). Excluding the Ca II triplet cores improves Teff, log g, [M/H] against the literature and barely changes [α/Fe].

### 2.3 Individual chemical abundances
(pp. 3-4) 21 species in `ap_chem`, Teff ≤ 8000 K, with the atmospheric parameters fixed: the 12 DR3 elements (N, Mg, Si, S, Ca, Ti, Cr, Fe I, Ni, Zr, Ce, Nd), Fe II, and 8 new (Na, Al, P, Cl, K, Sr, Sm, Hf). In `ap_rvs`, [Fe/H] = [Fe/M] + [M/H]. See [[GSP-Spec chemistry from RVS spectra in DR4, calibrated metallicities and flags]].

## 3. Post-processing calibrations
### 3.1 Polynomial correction
(p. 4) Raw parameters are corrected with a 2D polynomial in reduced temperature and gravity, fitted to differences against literature catalogues (39 catalogues, 907 158 stars):
$$\Delta X = \sum_{n=0}^{5}\sum_{m=0}^{5} C_{n,m}\,t^n(\log g)^m,\qquad t = \frac{T_\text{eff}}{5750\ \text{K}}$$
with $X_\text{calib} = X_\text{raw} - \Delta X$ (my reading of the sign convention; check p. 4). For log g this is kept only above 9000 K (`loggCalibFlag` = 0).

### 3.2 Astrometric surface gravities
(pp. 4-5) For cool dwarfs the spectrum constrains log g poorly. Following de Laverny et al. (2026), log g is computed from the parallax and photometry, with the spectroscopic log g only as a seed for the bolometric correction, the Teff-colour inversion and the E(BP−RP) to $A_G$ conversion. Distances: mode of the posterior with corrected DR4 parallaxes and the Bailer-Jones et al. (2018) prior.

> [!math]- Derivation: astrometric log g and the binary sequence offset
> From $g = GM/R^2$ and $L = 4\pi R^2\sigma T_\text{eff}^4$, eliminate $R^2 = L/(4\pi\sigma T_\text{eff}^4)$ (my step):
> $$g = \frac{4\pi\sigma GM\,T_\text{eff}^4}{L}\ \Rightarrow\ \log g = \log g_\odot + \log\frac{M}{M_\odot} + 4\log\frac{T_\text{eff}}{T_{\text{eff},\odot}} - \log\frac{L}{L_\odot}$$
> $L$ comes from $G$, the distance, $A_G$ and $BC_G$: $\log(L/L_\odot) = -0.4\,(G + 5 + 5\log\varpi_\text{as} - A_G + BC_G - M_{\text{bol},\odot})$ ($\varpi$ in arcsec, my step).
> Equal-mass unresolved binary: the photometry gives $L_\text{obs} = 2L$ while Teff and the assumed M are those of one star. Then
> $$\Delta\log g = -\log_{10}2 \approx -0.30\ \text{dex}$$
> which matches the secondary sequence offset of about −0.3 dex seen in Fig. 2, and corresponds to the 0.753 mag shift in the HRD ($2.5\log_{10}2$). Unequal pairs give smaller shifts, so the sequence blurs into the main one; the paper does not claim a definitive binary attribution.

![gdr4 p265 kiel astrometric](../../../assets/images/gdr4_p265_kiel_astrometric.png)
*Fig. 2 of DPACP-265, p. 5. Kiel diagram with astrometric log g for 8 935 506 stars (S/N > 15, Teff < 7000 K). The red clump at log g ≈ 2.5 and the turn-off are sharp. The grey arrow marks a sequence about 0.3 dex below the lower main sequence, likely near-equal-mass binaries. Vertical streaks below 4500 K are normalisation artefacts.*

### 3.3 Asteroseismic correction
(pp. 5-6) For giants, calibrate to the seismic scale using $\nu_\text{max} \propto g/\sqrt{T_\text{eff}}$ (seismic log g precise to 0.01 to 0.03 dex). The correction $\Delta\log g_\text{seis} \equiv \log g_\text{GSP} - \log g_\text{seis}$ is modelled as
$$\Delta\log g_\text{seis} = \mathbf c\cdot\left[1,\ \log g_\text{GSP},\ [\text{M/H}],\ G,\ \frac{T_\text{eff}}{5750\ \text{K}},\ \log_{10}\frac{L}{L_\odot}\right]$$
with $\mathbf c$ depending on the region of parameter space. 288 198 GSP-Spec stars have $\nu_\text{max}$ from Kepler, K2 and TESS (including a reanalysis of TESS extended-mission cycle 2). Shallow decision trees (scikit-learn `DecisionTreeRegressor`) partition the space; within each leaf a linear fit gives $\mathbf c$ (Table 1 of Palicio et al. 2026b). MAE 0.06 dex. Applicability is graded with the 5D Mahalanobis distance $D$ to the training centroid:
$$D = \sqrt{(\mathbf x - \boldsymbol\mu)^T\Sigma^{-1}(\mathbf x - \boldsymbol\mu)}$$
(standard definition, my addition), with flags 2 ($D$ < 5.13), 3 (5.13 to 7.13), 4 (≥ 7.13).

![gdr4 p265 loggcalibflag](../../../assets/images/gdr4_p265_loggcalibflag.png)
*Fig. 3 of DPACP-265, p. 5. Calibrated Kiel diagram coloured by asteroseismic `loggCalibFlag` 2, 3, 4. Flag 2 covers the red clump and lower RGB, where the seismic training set lives. Flag 4 marks the upper RGB and a patch of F dwarfs: far from the training data, the correction is extrapolated.*

**Rule for `loggCalibFlag`** (p. 11):

| Value | Method | Condition |
|---|---|---|
| 0 | polynomial (Eq. 1) | Teff > 9000 K |
| 1 | astrometric | cooler, and log g = 3.5 (3.0 if S/N < 10) minus astrometric log g within 1σ |
| 2 | asteroseismic | otherwise, $D$ < 5.13 |
| 3 | asteroseismic | 5.13 ≤ $D$ < 7.13 |
| 4 | asteroseismic | $D$ ≥ 7.13 |

## 4. Results
### 4.1 Stacked spectra
(pp. 6-8)
- Quality samples (definitions in [[11_Astrophysical_Parameters_Apsis]], Eqs. 16.27 to 16.29): GS 32 130 497, MQ 9 503 176, HQ 4 674 293 stars.
- The MDF separates a bell-shaped thin disc at [M/H] ≳ −1 with low [α/Fe] from a thick-disc tail with high [α/Fe]. Strict cuts remove about 90% of the metal-poor tail (weaker lines, fainter stars).
- Thin-disc radial metallicity gradient and a metallicity excess in the vertical phase spiral (Fig. A.1, 11.5 million stars) are recovered; the sky map of median [M/H] shows the expected disc structure (Fig. 8).

![gdr4 p265 kiel quality](../../../assets/images/gdr4_p265_kiel_quality.png)
*Fig. 6 of DPACP-265, p. 7. Calibrated Kiel diagrams for GS (32.1M), MQ (9.5M) and HQ (4.7M). Moving to HQ sharpens the subgiant branch and lower main sequence but removes most cool dwarfs.*

![gdr4 p265 chem alpha mh](../../../assets/images/gdr4_p265_chem_alpha_mh.png)
*Fig. 7 of DPACP-265, p. 7. MDF (top) and calibrated [α/Fe] vs [M/H] (bottom) for GS, MQ and HQ. The high-α thick-disc sequence is visible in all three; HQ loses most stars below [M/H] ≈ −1.*

**Literature comparison** (Appendix B, pp. 17-18), HQ, S/N > 100, raw → calibrated, values printed in the panels of Fig. B.1:

| Reference | Quantity | n | Median raw | Median calibrated | σ calibrated |
|---|---|---|---|---|---|
| MWM DR19 | Teff | 61 467 | 0.93 K | 46.94 K | 121.17 K |
| MWM DR19 | [M/H] | 61 467 | 0.04 | −0.04 | 0.07 |
| GALAH DR4 | Teff | 25 533 | −100.83 K | −19.48 K | 73.53 K |
| GALAH DR4 | [M/H] | 25 533 | 0.02 | −0.03 | 0.09 |
| APOKASC-3 | log g | 2 137 | −0.23 | −0.02 | 0.11 |

Note that MWM is compared with its *raw* Teff, and the calibrated Teff leaves a trend from about −300 K at 7000 K to positive values below 5000 K against MWM. The seismic log g bias vanishes after calibration.

![gdr4 p265 literature comparison](../../../assets/images/gdr4_p265_literature_comparison.png)
*Fig. B.1 of DPACP-265, p. 18. GSP-Spec HQ raw (left) and calibrated (right) minus MWM DR19, GALAH DR4 and APOKASC-3. Look at the last row: the −0.23 dex raw log g offset for giants becomes −0.02 dex. The calibrated Teff against MWM (top right) still slopes with temperature.*

### 4.2 Epoch spectra
(pp. 8-10)
- Example: classical Cepheid DT Cyg (source_id 1853025642297186688), period 2.498 d, phase $\phi = \{JD/P\} + \phi_0$ with $\phi_0$ setting Teff maximum at zero. Epochs kept if δTeff < 125 K, δlog g < 0.25, log χ² ≤ −3.
- Teff and log g follow the pulsation, with an asymmetric cycle (G ≈ 5.9 at Teff ≈ 6150 K expanding, phase ≈ 0.2; G ≈ 5.7 contracting, phase ≈ 0.75). After 2σ clipping: [M/H] = 0.19 ± 0.02, [α/Fe] = 0.14 ± 0.03 dex. Literature [Fe/H] spans −0.15 to 0.18.
- Golden sample: S/N > 5, log χ² < −2.5, relative precision on Teff and log g better than 5%. Instability-strip edges set for validation: log g = 14 log₁₀(Teff) − 52.25 (blue) and − 49.5 (red), log g between 0.25 and 5. SPIPS models agree with the loops (Fig. 11).

![gdr4 p265 dtcyg epoch](../../../assets/images/gdr4_p265_dtcyg_epoch.png)
*Fig. 10 of DPACP-265, p. 9. DT Cyg epoch Teff, log g, [M/H] and [α/Fe] against phase (two cycles), coloured by G. Teff swings about 400 K and log g about 0.4 dex, while [M/H] and [α/Fe] stay flat within about ±0.05 dex: a check that the parametrisation separates pulsation from composition.*

![gdr4 p265 cepheid rrlyr hrd](../../../assets/images/gdr4_p265_cepheid_rrlyr_hrd.png)
*Fig. 11 of DPACP-265, p. 10. HR diagram of the best Cepheids (FU, FO, T2) and RR Lyrae (RRab, RRc) with SPIPS pulsation loops and the adopted instability-strip edges. The edges of Deka et al. (2024) for fundamental Cepheids are tighter.*

## 5. Flags and recommendations
### 5.1 Parameter flags
(pp. 10-11) Full list in [[11_Astrophysical_Parameters_Apsis]] (Table 16.14). What changed:
- vbroadT, vbroadG, vbroadM now apply only to S/N < 15 spectra (processed with vbroad = 0).
- vradT, vradG, vradM: bias from an artificial Doppler shift; 0, 1, 2, 9 (extreme, with filtering).
- fluxNoise: 0 to 9 from parameter uncertainties, as DR3, now on mean values.
- extrapol: maximum Teff extended from 7625 K and 9000 K to 12 000 K and 15 000 K; log g lower limit for extrapol = 0 raised from 0.25 to 1.0.
- negFlux: 0 (no negative flux), 1 (one or two points), 9 (more). nanFlux 9 if any NaN. emission 9 if CU6 sees emission. nullFluxErr 9 if 100 realisations give identical parameters.
- New validVbroad: 1 if CU6 vbroad exists and raw Teff > 8000 K, 0 if ≤ 8000 K, 9 if no vbroad.
- New variabilityFlag: 1 if CU7 detected variability.
- New Mflag from the maximum normalised flux: 0 (< 1.2), 1 (1.2 to 1.4), 2 (1.4 to 1.6), 3 (≥ 1.6), 9 (not computable). It flags cool M stars whose steep slope pushes flux above unity, unlike the models.
- New loggCalibFlag (table above).

### 5.2 Abundance flags
(p. 11) XUpLim: detectability against an upper-limit threshold (depends on line physics, atomic data, S/N, LSF, transits, fit quality). XUncer: the grid stops at [X/Fe] = +2.0, so the 84th percentile is clipped and the upper error is underestimated for high values, mostly at low S/N. Both 0 to 2 (decreasing quality), 9 filtered. Coefficients extended to the new elements (Table F.9).

### 5.3 Recommendations
(p. 11)
1. Start with the first 12 parameter flags (indices 0 to 11) equal to zero: about 35.8 million → about 3.2 million stars (9%).
2. Then relax or tighten for the science case, using validVbroad to loggCalibFlag; variabilityFlag, Mflag and loggCalibFlag help for specific stellar types.
3. Calibration is always required (theirs or a custom one). Check which log g calibration was applied.
4. Select on atmospheric parameters before abundances (abundances assume them fixed). Start with XUpLim ≤ 1 and XUncer ≤ 1.
5. Calibrated abundances are a first guess, not tuned to any stellar type; custom calibration is better, especially for Z > 38.
6. An SVM-based outlier cleaning for abundances is given in Sect. 6 of Palicio et al. (2026b).

## 6. Conclusions
(pp. 11-12) Precision improves by about 2 in Teff, log g, [M/H] and about 3 in [α/Fe] over DR3. Archive: `ap_rvs`, `ap_chem` (3 267 383 stars with at least one abundance; about 306 000 with Fe II), `ap_rvs_epoch` (8 475 variables); 1 287 066 GSP-Spec stars appear in `gaia_source` (with **raw** values there).

## Comparison with DR3
| Item | DR3 | DR4 |
|---|---|---|
| S/N limit | > 20 | > 5 |
| Sources | about 6 million | about 35.75 million |
| Grid Teff | to 8000 K | to 14 000 K |
| Broadening | vbroad = 0 | 7 vbroad grids for S/N ≥ 15 |
| LSF | Gaussian R ∼ 11 500 | CU6 LSF |
| Ca II cores | fitted | masked |
| Normalisation loop | fixed iterations | convergence criteria, max 50 |
| MC realisations | 50 | 100 |
| Elements | 12 + Fe II | 21 species (8 new) |
| log g calibration | polynomial | polynomial / astrometric / seismic |
| Epochs | none | 8 475 Cepheids and RR Lyrae |

## Caveats and known limitations
- Always use calibrated values, and discard calibrated [α/Fe] or abundances whose raw value is NaN ([[DPACP-245_Astrophysical_Parameters_Validation]], p. 11).
- Teff about 500 K too cool above 6000 K against benchmark stars ([[DPACP-245_Astrophysical_Parameters_Validation]], p. 11).
- Abundance grids have no rotational broadening; no abundances above 8000 K (p. 3).
- New elements rely on weak lines; no Cl calibration; Z > 38 hard to calibrate (p. 11).
- Cool M stars: TiO pseudo-continuum, check Mflag (p. 10).
- Quality cuts bias against metal-poor stars (p. 7).
- Astrometric log g assumes a single star; equal-mass binaries sit 0.3 dex low (p. 5).
- Seismic log g with flag 4 is extrapolated (p. 6).
- ANN values are uncalibrated and may inherit APOGEE/GALAH biases (p. 3).
- Epoch [M/H] and [α/Fe] need heavy clipping (p. 8).

## Using it
Untested; `flags_gspspec` is a digit string, so positions are read with SUBSTRING (1-based in ADQL).

First-12-flags-zero selection with calibrated parameters:
```sql
-- untested
SELECT source_id, teff_gspspec_calib, logg_gspspec_calib, mh_gspspec_calib,
       alphafe_gspspec_calib, flags_gspspec
FROM gaiadr4.ap_rvs
WHERE SUBSTRING(flags_gspspec, 1, 12) = '000000000000'
```

Dwarfs with astrometric log g (loggCalibFlag is flag index 15, character 16):
```sql
-- untested
SELECT source_id, logg_gspspec_calib, flags_gspspec
FROM gaiadr4.ap_rvs
WHERE SUBSTRING(flags_gspspec, 16, 1) = '1'
```

Abundance only where the raw value exists:
```sql
-- untested
SELECT source_id, mgfe_gspspec_calib, mgfe_gspspec_linescatter
FROM gaiadr4.ap_chem
WHERE mgfe_gspspec IS NOT NULL
```
The `mgfe` name follows the `xxfe_gspspec` pattern printed in the documentation; check the exact element code in the archive.

## Thesis angle
- GSP-Spec is the main source of spectroscopic [M/H], [α/Fe] and element ratios for bright hosts (G ≲ 15). Giant-planet occurrence rises with host metallicity, and [M/H] feeds the FLAME `_spec` masses, so host chemistry and mass come from the same spectrum.
- For dwarf hosts check `loggCalibFlag` = 1 (astrometric): it uses the parallax, so it inherits any binary light. A host sitting about 0.3 dex below the main sequence in astrometric log g is a candidate unresolved equal-mass binary, which also matters for the astrometric planet signal. See [[Unresolved binary flux contamination and Gaia RUWE]].
- F-type hosts above 6000 K: calibrated Teff may still be too cool; compare with GSP-Phot.
- Fast rotators (common among hot hosts): abundances from non-rotating grids are biased.
- Open: refractory-to-volatile ratios (e.g. [Mg/Fe], [Si/Fe]) for hosts versus non-hosts at fixed [M/H]; the HQ sample with XUpLim, XUncer ≤ 1 is the place to try it.

## Points to remember
- RVS only, about 35.75 million stars, S/N > 5, 95% at G < 15.25.
- Grids to 14 000 K, seven vbroad grids, CU6 LSF, Ca II triplet cores masked.
- Three log g routes: polynomial (> 9000 K), astrometric (dwarfs), seismic (giants, flags 2 to 4 by Mahalanobis distance).
- Astrometric log g: equal-mass binaries sit $-\log_{10}2 \approx -0.3$ dex low.
- 21 species for 3.27 million stars; abundance grids ignore rotation.
- Start with the first 12 flags at zero: 3.2 million stars (9%).
- Abundances: XUpLim and XUncer ≤ 1 to start; never use calibrated without raw.
- GS / MQ / HQ: 32.1 / 9.5 / 4.7 million.
- Calibrated vs literature: about 50 K, 0.12 dex log g, 0.05 dex [M/H] and [α/Fe]; seismic log g bias −0.23 → −0.02 dex.
- 8 475 Cepheids and RR Lyrae with epoch parameters; DT Cyg [M/H] 0.19 ± 0.02.
- gaia_source carries the raw GSP-Spec values for 1 287 066 stars.

## Questions to check yourself
1. Why did DR4 mask the Ca II triplet cores and adopt the CU6 LSF?
2. What are the five values of `loggCalibFlag` and when is each used?
3. Derive the −0.3 dex offset of the secondary sequence in astrometric log g.
4. What is the recommended starting filter on parameter flags, and how many stars remain?
5. Why be cautious with `ap_chem` abundances for fast rotators?
6. What does Mflag measure and why is it needed?
7. Why is the upper abundance uncertainty underestimated at high [X/Fe]?
8. How was [α/Fe] assigned to the hot grid?
9. What sample and model form does the asteroseismic correction use?
10. How do the GSP-Spec values in gaia_source differ from those in `ap_rvs`?

> [!example]- Answers
> 1. Masking improves Teff, log g, [M/H] against the literature (Palicio et al. 2026a) and barely changes [α/Fe]; the CU6 LSF removes systematic differences between the two fields of view (p. 3).
> 2. 0 polynomial (> 9000 K); 1 astrometric (consistent within 1σ); 2, 3, 4 seismic with Mahalanobis D < 5.13, 5.13 to 7.13, ≥ 7.13 (p. 11).
> 3. $g \propto MT^4/L$; doubling L at fixed M and T gives $\Delta\log g = -\log 2$ (p. 5).
> 4. First 12 flags zero: about 35.8 → 3.2 million (p. 11).
> 5. The 5D abundance grids have no rotational broadening (p. 3).
> 6. The maximum normalised flux; cool M-star spectra have steep slopes that exceed unity where models do not (p. 10).
> 7. The grid stops at +2.0 dex, so the 84th percentile is clipped (p. 11).
> 8. 0 for [M/H] ≥ 0, +0.4 for [M/H] ≤ −1, −0.4[M/H] in between (p. 3).
> 9. 288 198 stars with Kepler/K2/TESS $\nu_\text{max}$; linear in (1, log g, [M/H], G, Teff/5750, log L) per decision-tree leaf; MAE 0.06 dex (p. 5).
> 10. gaia_source has the raw (non-calibrated) values (p. 12, [[11_Astrophysical_Parameters_Apsis]]).

## Linked References
- [[11_Astrophysical_Parameters_Apsis]]
- [[05_Spectroscopic_Processing_RVS]]
- [[GSP-Spec chemistry from RVS spectra in DR4, calibrated metallicities and flags]]
- [[GSP-Spec, RVS stellar parameters and abundances with MATISSE-GAUGUIN and the GS, MQ and HQ quality samples]]
- [[Gaia DR4 astrophysical parameter tables, where to find host star Teff, logg, metallicity, mass and radius]]
- [[Validation of Gaia DR4 astrophysical parameters against benchmark stars and surveys]]
- [[Stellar scaling relations]], [[Alpha-Fe enhancement]]
- [[DPACP-237_Astrophysical_Parameters]], [[DPACP-245_Astrophysical_Parameters_Validation]], [[DPACP-212_Star_Clusters]]
- [[Gaia_DR4_MOC]]
