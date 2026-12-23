---
layout: "default"
title: "08_Solar_System_Objects"
---
# 08_Solar_System_Objects

Gaia DR4 documentation, release 1.0 (ESA/DPAC, 2026), Part III, chapter 12 (Solar System Objects).
Reference index [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read in the PDF: section 12.1 introduction and changes since DR3 (doc p. 751 to p. 756), section 12.2 catalogue content (p. 757 to p. 764), section 12.3 processing steps in full including identification, CCD IPD, astrometric reduction, astrometric error model, photometry, photometric error model, shapes and rotation, spectrophotometry, spectrophotometric error model, taxonomy, and heliocentric orbits (p. 764 to p. 815), and section 12.4 quality assessment and validation summaries for centroid fitting, astrometry, photometry, spectrophotometry, taxonomy, and orbits (p. 816 to p. 824, p. 837 to p. 840, p. 845 to p. 846, p. 854 to p. 857, p. 861 to p. 864, p. 871 to p. 881). Page numbers are PDF pages (printed page + 8). Archive column names are written with underscores; the PDF text layer renders underscores as spaces.

## Why this matters
Asteroids are the one Gaia population where the target moves noticeably during a single CCD crossing, so this chapter shows Gaia's astrometric model in its clearest one-dimensional form. The same geometry governs stellar astrometry: the along-scan (AL) coordinate is precise to sub-milliarcsecond level, the across-scan (AC) coordinate is coarse, and rotating to equatorial coordinates produces strongly correlated RA and Dec errors. The orbit-fitting pipeline is also a clean worked example of iterative weighted linear least squares with a full 2x2 covariance per observation and TCB time-tagging, the same numerical machinery used in astrometric exoplanet orbits.

## 12.1 SSO data in Gaia DR4

### 12.1.1 Introduction, scanning geometry, windows, and pipeline
- **Time span:** 5 August 2014 to 20 January 2020 (nominal mission plus extension, about 66 months) (p. 751).
- **Terminology:** a *transit* is one crossing of the focal plane; an *observation* is the measurement from one individual CCD. Astrometry is published per CCD (up to 9 AF strips per transit), while $G$, $G_\mathrm{BP}$, and $G_\mathrm{RP}$ photometry are published per transit (p. 751, p. 787).
- **Headline counts:** 8 283 838 transits of 436 551 objects; 7 149 713 transits have a calibrated $G$ magnitude; 100 648 objects have 16-band mean reflectance spectra and an unsupervised taxonomic classification (p. 752, p. 800).
- **Reference catalogue:** known asteroids are taken from the Astorb orbital-element file dated 15 January 2025 (Table 12.2 notes 25 January 2025 for the operational update; p. 751, p. 758).

**Scanning geometry.** Detections cluster in time with the 6 h spin of Gaia. The ecliptic is crossed by the two fields of view at intervals of about 106 minutes (PFOV to FFOV) and about 254 minutes (FFOV to PFOV). Under the Nominal Scanning Law the spin axis precesses on a 45 deg cone around the Sun direction with a 63-day period. As a result, asteroids are never observed at solar elongations below 45 deg from the Sun or below 45 deg from opposition (p. 752). Because Gaia never observes near zero phase angle, it cannot measure the opposition brightness surge.

![gdr4 doc08 scan ecliptic](../../../assets/images/gdr4_doc08_scan_ecliptic.png)
*Fig. 12.1 of the DR4 documentation, p. 753. Allowed and forbidden sectors of the ecliptic in a frame rotating with Gaia about the Sun. The empty 45 deg wedges toward the Sun and toward opposition explain why Gaia never sees asteroids at zero phase angle.*

**Windows and motion smearing.** For $G > 16$, AF windows are 12 x 12 pixels binned in AC to a single 1D sample, so only AL information is downlinked. Full 2D windows are sent only for $G < 13$, and intermediate sources ($13 \le G \le 16$) receive 18 x 12 windows (also 1D binned in AC) (p. 753, p. 766). The onboard window is propagated from SM to AF1-AF9 assuming a fixed star. An asteroid moving at 13.6 mas s$^{-1}$ AL travels one pixel during a single CCD exposure (4.4 s), so its peak reaches the edge of a 12-pixel window between AF1 and AF5; positions from AF5 or AF6 to AF9 can become truncated and unusable (p. 753). See [[Gaia SSO astrometry is one-dimensional, the along-scan and across-scan error ellipse and correlated RA-Dec errors]].

![gdr4 doc08 error ellipse](../../../assets/images/gdr4_doc08_error_ellipse.png)
*Fig. 12.2 of the DR4 documentation, p. 754. The astrometric error ellipse is about 1 mas wide along scan and hundreds of mas long across scan. Rotating from (AL, AC) to (RA, Dec) makes the equatorial uncertainties appear large and strongly correlated.*

**Pipeline overview.** Three branches run mostly in parallel from the matched transit list: astrometry (identification, preliminary reduction, motion-deconvolved centroiding, final reduction, heliocentric orbits), spectrophotometry (epoch and mean reflectance spectra, unsupervised taxonomy), and $G$/BP/RP photometry (calibrated epoch magnitudes, triaxial ellipsoid shape and spin inversion) (p. 755).

![gdr4 doc08 pipeline](../../../assets/images/gdr4_doc08_pipeline.png)
*Fig. 12.3 of the DR4 documentation, p. 755. General design of the Gaia DR4 SSO processing pipeline, showing the three parallel flows for astrometry, spectrophotometry, and photometry.*

### 12.1.2 Main changes since DR3 and FPR
Compared to Gaia DR3 and the Focused Product Release (FPR) (p. 756):
- **Identifiers:** all SSO tables carry `source_id`, while `number_mp` and `denomination` are stored only in `sso_source`, so a join on `source_id` is required. The column `type` in `sso_source` separates categories (Table 12.1).
- **Motion-deconvolved centroids:** centroids are now computed directly by the SSO IPD module, deconvolving the PSF from the source motion rather than relying on fixed-star IDU centroids.
- **Photometry:** epoch-integrated $G_\mathrm{BP}$ and $G_\mathrm{RP}$ fluxes and magnitudes are published alongside $G$ for all SSOs (p. 787).
- **Heliocentric orbits:** the dynamical model upgrades from INPOP10e (DR3) to INPOP19a, adds 23 massive minor planets as perturbers (none in FPR), and uses a TCB-consistent solar mass parameter directly (fixing the small time/length scale discrepancy corrected a posteriori in FPR) (p. 756, p. 804).
- **New scientific products:** triaxial ellipsoid shapes and spin states from photometric inversion (55 510 objects), and an unsupervised 33-class spectral taxonomy (100 648 objects).
- **Solar analogues:** updated to four trusted solar analogues (Hyades 64, 16 Cyg B, Hyades 142, Hyades 106), fixing the NUV reddening and 900 nm band shift noted in DR3 reflectance spectra (p. 796, p. 856 to p. 857).
- **Secondary table:** `onboard_sso_af_detection` provides preliminary one-per-transit positions (including transits rejected by the main SSO pipeline), with typical uncertainties of about 55 mas in RA and 45 mas in Dec (p. 756).

| `type` | Category | Objects in DR4 |
|---|---|---|
| 2 | Natural satellite | 42 |
| 3 | Asteroid | 434 237 |
| 4 | Comet | 314 |
| 5 | Unidentified SSO | 1 957 |

*Table 12.1, p. 756. Total: 436 551 objects (note: sum of rows is 436 550; check p. 752 vs p. 756 for the 1-object rounding/pluto difference).*

## 12.2 Catalogue content

### 12.2.1 Object selection
As in DR2 and DR3, an off-line preprocessor generated an input transit-ID list before entering the main pipeline (p. 757). The DR4 input selection is three times larger than DR3 and covers four populations: known asteroids (NEOs, MBAs, Trojans, Centaurs, TNOs), natural satellites, comets, and unmatched moving objects. Note that downstream pipeline filters reduce the input list to the final published catalogue.

### 12.2.2 Known asteroids
Passages were predicted from Astorb osculating elements, the Gaia orbit, and the scanning law, then matched to IDT detections first in crossing time (0.1 s) and then in sky coordinates (nominal 1.5 arcsec, iterated with 0.9 arcsec and 5 arcsec windows; Table 12.2) (p. 757 to p. 758).

| Field | Parameter | Value |
|---|---|---|
| 1 | Time range | 25 July 2014 to 20 January 2020 |
| 2 | Orbital elements | Astorb, 25 January 2025 |
| 3 | Candidate SSOs tested | 1 436 110 |
| 4 | Gaia orbit | 15 January 2025 |
| 5 | Magnitude limit | $G < 21.3$ mag |
| 6 | Time window | 0.1 s |
| 7 | Space window | 0.9 arcsec and 5 arcsec in iterations |
| 8 | Minimum number of transits | 1 |

*Table 12.2, p. 758.*

The input list contained **9 848 486 transits for 509 229 known asteroids**: about 257 000 asteroids (8 931 178 transits) have at least 10 transits, and about 172 000 (7 756 186 transits) have at least 20 transits (p. 758). Faint asteroids (IAU number above about 50 000) suffer selection bias at large phase angles where they drop below Gaia's detection limit, reducing their transit counts (p. 759).

For the first time in DR4, contaminant filtering was disabled for a list of 21 bright ($G < 14$) binary asteroids supplied by B. Carry (e.g. (22) Kalliope, (45) Eugenia, (87) Sylvia, (90) Antiope, (216) Kleopatra, (617) Patroclus) so that faint ($G \approx 20$) satellites would not be discarded. Aside from Pluto-Charon, only the satellite of (22) Kalliope is matched with certainty, and users should expect extra faint contaminants around these 21 primaries (p. 759 to p. 760).

![gdr4 doc08 semimajor axes](../../../assets/images/gdr4_doc08_semimajor_axes.png)
*Fig. 12.4 of the DR4 documentation, p. 758. Semimajor axis distribution of 363 664 known asteroids with at least four matched transits in the DR4 input list, spanning NEOs, the main belt (MBA), Jupiter Trojans, Centaurs, and trans-Neptunian objects (Pluto marked).*

### 12.2.3 Natural satellites
All 44 observable natural satellites (2 Mars, 18 Jupiter, 14 Saturn, 7 Uranus, 3 Neptune) were matched at least once against ephemerides from V. Lainey (2016), yielding 2 407 input transits (Table 12.3, p. 760 to p. 761). Scattered light from the host planet increases false matches for the Galilean satellites, the innermost Saturnian moons, and faint moons of Uranus and Neptune (Miranda and Proteus show computed-vs-IDT offsets near 1 arcsec; Fig. 12.7, p. 762). Two satellites had all candidate transits suppressed downstream, leaving 42 published in DR4 (Table 12.1).

### 12.2.4 Comets
Using 1 696 periodic-comet orbits from the IMCCE Comet Data Base (2023), 35 800 potentially visible passages yielded 3 912 IDT-matched transits for 500 comets (236 seen only 1-3 times, 145 with $\ge 10$ transits, maximum 66 transits for P/2016-P1) (p. 762). Comets appear 3-4 mag fainter in Gaia than ground-based predictions, so magnitude cannot be used to vet matches, making comet identifications less reliable than asteroids. Duplicate entries present in both Astorb and the Comet DB were cleaned; 314 comets survive into DR4 (Table 12.1).

### 12.2.5 Unmatched objects
A blind search without prior ephemerides rescues moving objects with poor orbits or uncatalogued discoveries (p. 762 to p. 764). It relies on IDT along-scan velocity $V_\mathrm{AL} > 1.5$ mas s$^{-1}$, which became reliable only after 1 December 2016 (IDT Run 1214), restricting the blind search to 37 months of DR4 data. Detections are linked across PFOV-FFOV, FFOV-PFOV, and 6 h spin intervals by checking that positional displacement matches $V_\mathrm{AL}$ and that magnitudes and $V_\mathrm{AL}$ agree:
- **Mode 1 (2 consecutive transits):** 84% of unmatched bundles, with a significant fraction of spurious pairs.
- **Mode 2 ($\ge 3$ transits in a chain):** relaxed thresholds because multiple consistency checks suppress false links; 385 objects have $\ge 3$ transits and 43 have $\ge 5$ transits.
The input list contained 5 727 transits in 2 542 chains (1 957 objects published as `type = 5`). A flagship example is a 40-transit chain over 6 days in October 2017 that turned out to be asteroid 2023 XK36, missed by standard matching because its 2025 Astorb ephemeris was off by more than 150 arcsec in 2017 (Fig. 12.8, p. 763 to p. 764).

## 12.3 Processing steps

### 12.3.1 Identification of objects
Because SSOs move too fast for IGSL or stellar cross-match ([[Gaia cross-match, linking detections to sources and why wrong matches give spurious astrometry]]), pre-computed Gaia-centric ephemerides are indexed on a HEALPix grid ($N_\mathrm{side} = 2^{10}$, resolution 3.44 arcmin) in an Apache Cassandra database (p. 764). Candidates retrieved by `{HEALPix, Epoch}` are numerically re-integrated and filtered by two quantitative criteria (p. 765):
1. **Current Ephemeris Uncertainty (CEU):**
   $$\mathrm{CEU} = \sigma_o + (t - t_0)\dot{\sigma}_o < \epsilon, \quad \epsilon = 10\text{ arcsec}$$
   (Eq. 12.1), where $\sigma_o$ is the $1\sigma$ Astorb orbit RMS at epoch $t_0$ and $\dot{\sigma}_o$ is its growth rate.
2. **Positional match (Pineau et al. 2011):** using the haversine angular distance $d$ (Eq. 12.2) projected onto a local 2D plane,
   $$\frac{d}{\sigma_{xc}\sqrt{1 - (\rho_c \sigma_{xc} \sigma_{yc})^2}} \le k, \quad k = 3.43935$$
   (Eq. 12.3), corresponding to 2D $3\sigma$ (99.7% completeness), with transit uncertainty fixed to 0.5 arcsec and SSO uncertainty $\sigma_{\alpha s} = \sigma_{\delta s} = \mathrm{CEU}$.

No magnitude criterion is used because absolute magnitudes, phase slopes, and rotational lightcurves are poorly known and could reject faint satellites. If multiple candidates pass, the one minimizing quadratic distance is chosen; validation shows a correct-identification rate close to 100% (uncertainty $< 1\%$) (p. 765).

### 12.3.2 Signal processing at CCD level
Inputs are the 10 electron-count arrays $C_{s,i,j}$ ($s=0$ for SM, $s=1\dots 9$ for AF1-AF9), total background $B_{s,i,j}$, integration time $T_s$ in TDI units, and calibrated solar-colour PSFs $\phi_s(x,y)$ (p. 766). Processing runs in two stages:
1. **IDU centroid filtering (preliminary):** retains IDU fixed-star centroids only when the centroid lies within an unbiased central zone $[-R_x, +R_x]$ of the window; when a motion-smeared signal $\Phi_s$ approaches a window edge, fitting a pure stellar PSF $\phi_s$ introduces systematic biases $\Delta x_s$ and $\Delta f_s$ (Fig. 12.9, p. 767 to p. 768).
2. **SSO Image Parameter Determination (IPD):** fits the centroid $(x_s, y_s)$, flux $f_s$, and angular extension $e_s$ directly by convolving the PSF with both the 2D source motion and a Lommel-Seeliger illuminated triaxial-ellipsoid unit image $I(1\vert x,y)$ (p. 769 to p. 771). In DR4, centroids still assume a point source for the final astrometry (no photocentre-offset correction applied), while $e_s$ is estimated with a sphere model as a by-product (p. 772).

> [!math]- Derivation: Motion-smeared extended-source IPD model and Poisson ML (Eqs. 12.5-12.10)
> Let $(\mu_{s,x}, \mu_{s,y})$ be the residual AL and AC proper motion of the SSO relative to stars (in samples per TDI), and $T_s$ the CCD integration time in TDIs.
> 1. **Motion-spread PSF $\Phi_s$:** because AL and AC motion occur simultaneously, the PSF $\phi_s(x,y)$ is convolved along the motion segment of length $L_s = T_s\sqrt{\mu_{s,x}^2 + \mu_{s,y}^2}$ with unit direction $(n_{s,x}, n_{s,y}) = (\mu_{s,x}, \mu_{s,y})/\sqrt{\mu_{s,x}^2 + \mu_{s,y}^2}$ (Eq. 12.7, p. 770):
>    $$\Phi_s(\mu_{s,x}, \mu_{s,y} \mid x, y) = \frac{1}{L_s}\int_{-L_s/2}^{+L_s/2} \phi_s(x - n_{s,x}u,\, y - n_{s,y}u)\,\mathrm{d}u.$$
> 2. **Extended-source convolution $\Psi_s$:** scaling the normalized unit-source photometric distribution $I(1\vert x,y)$ ($\iint I(1\vert x,y)\,\mathrm{d}x\,\mathrm{d}y = 1$) to angular extension $e_s$ gives $I(e_s\lvert x,y) = I(1\rvert x/e_s, y/e_s)$ (normalized by $1/e_s^2$ in flux conservation, my step). Convolving with $\Phi_s$ yields (Eq. 12.8, p. 770):
>    $$\Psi(e_s, \mu_{s,x}, \mu_{s,y} \mid x, y) = \int_{-\infty}^{+\infty}\int_{-\infty}^{+\infty} I(e_s \mid u, v)\,\Phi_s(\mu_{s,x}, \mu_{s,y} \mid x-u, y-v)\,\mathrm{d}u\,\mathrm{d}v.$$
> 3. **Predicted electron counts:** for sample $(i,j)$ (Eq. 12.5, p. 769):
>    $$M_{s,i,j} = B_{s,i,j} + T_s f_s\,\Psi(e_s, \mu_{s,x}, \mu_{s,y} \mid i - x_s, j - y_s).$$
> 4. **Poisson Maximum Likelihood:** maximizing the Poisson likelihood over all window samples gives (Eq. 12.9 for 2D windows, Eq. 12.10 with $N_y = 1$ for 1D windows, p. 771):
>    $$l_s(e_s, f_s, x_s, y_s) = \prod_{i,j} \frac{M_{s,i,j}^{C_{s,i,j}}}{C_{s,i,j}!}\,e^{-M_{s,i,j}}.$$
>    Taking $\ln l_s$ and setting partial derivatives to zero (my step) yields the standard Poisson score equations solved numerically; see [[Gaia image parameter determination, maximum-likelihood LSF fit for transit time, flux and background]].

![gdr4 doc08 ipd convolution](../../../assets/images/gdr4_doc08_ipd_convolution.png)
*Fig. 12.11 of the DR4 documentation, p. 771. The four 1D-integrated functions in SSO IPD along AL pixels $x$: pure Gaussian PSF $\phi_s$ (top left), motion-spread PSF $\Phi_s$ for $L_s = 5$ AL pixels (top right), asymmetric illuminated ellipsoid profile $I_s$ (bottom left), and final convolved template $\Psi_s$ (bottom right).*

### 12.3.3 Astrometric processing
Each transit produces up to 9 positions (AF1-AF9; row 4 has only 8 AF CCDs), keyed in `sso_observation` by `observation_id` $= 10 \times \text{transit\_id} + \text{AF strip}$ (p. 773 to p. 775).
- **Coordinate chain:** Window Reference System $\to$ Scanning Reference System (CU3 geometric calibration at solar effective wavenumber $\nu_\mathrm{eff} = 0.001561$ nm$^{-1}$) $\to$ CoMRS $\to$ BCRS with relativistic annual aberration. Epochs are converted from OBMT to TCB.
- **Unapplied corrections (left to orbit computers):** photocentre-to-barycentre shift from self-shadowing, gravitational light deflection in the solar field, and light-travel time from the SSO to Gaia (epochs are arrival times at Gaia) (p. 775).
- **Apparent zigzag motion:** because 1D windows align to integer AC pixels while spin-axis precession shifts the window by up to 4 AC pixels per CCD, raw RA-Dec positions appear to zigzag across the transit. Accounting for the elongated AC error ellipse, all points agree with linear sky motion (Fig. 12.13, p. 775 to p. 777).
- **Filtering stages (12.3.3.5):** (1) missing IPD centroids; (2) "weird cases" (all SM CCDs, eliminated samples, AOCS updates, non-nominal gating, invalid `distToLastCi`, missing or known bad attitude, $\lvert\text{ac\_rate}\rvert > 1.2$, preliminary $G > 22$; truncated windows are no longer rejected since DR3); (3) uncertainty-magnitude envelope $\epsilon_{\mathrm{AL,min}}(G) < \epsilon_\mathrm{AL} < \epsilon_{\mathrm{AL,max}}(G)$ (Eq. 12.11, Fig. 12.14, p. 779 to p. 780); (4) iterative linear-motion outlier removal on gnomonic tangent-plane coordinates; (5) minimum remaining positions per transit set to 2 in DR4 (only single-position transits are rejected) (p. 781).
- **Archive outputs in `sso_observation`:** rejection/quality codes `astrometric_outcome_ccd` and `astrometric_outcome_transit`; Gaia barycentric state (`x_gaia`, `y_gaia`, `z_gaia`, `vx_gaia`, `vy_gaia`, `vz_gaia`) and geocentric state (`*_geocentric`); scan orientation `position_angle_scan` (p. 781).

![gdr4 doc08 transit example](../../../assets/images/gdr4_doc08_transit_example.png)
*Fig. 12.13 of the DR4 documentation, p. 776. One SSO transit on the sky (400 x 300 mas). Large dots are published AF positions, dot clouds show the elongated AC uncertainties perpendicular to the scan arrow (AL), red lines show the apparent zigzag, and the black line with squares is the linear motion fit.*

### 12.3.4 Error model for astrometry
Each transit's full $18 \times 18$ covariance matrix $W$ across up to 9 AF CCDs is decomposed into a block-diagonal random part (uncorrelated between CCDs) plus a constant systematic part (common to all CCDs in the transit; transits are assumed mutually uncorrelated) (Eq. 12.15, p. 782):
$$W = \mathrm{diag}(W_1, \dots, W_9) + \begin{pmatrix} W_s & \cdots & W_s \\ \vdots & & \vdots \\ W_s & \cdots & W_s \end{pmatrix}.$$
In `sso_observation`, $W_n$ is stored as `ra_error_random`, `dec_error_random`, `ra_dec_correlation_random`, and $W_s$ as `ra_error_systematic`, `dec_error_systematic`, `ra_dec_correlation_systematic`. See [[Gaia DR4 asteroid astrometric error model, random and systematic covariance per transit]].

Three independent contributions are added in quadrature (Eq. 12.20, p. 785):
$$\sigma_\mathrm{combined} = \sqrt{\sigma_\mathrm{centroid}^2 + \sigma_\mathrm{excessNoise}^2 + \sigma_\mathrm{attitude}^2}.$$
- **Centroiding:** dominates AL random errors for $G \gtrsim 16$. For $G > 13$ (1D windows), the AC coordinate is the window centre with a rectangular-distribution variance; for $G < 13$ (2D windows), AC uncertainty is about $3\times$ AL uncertainty. Typical RA and Dec errors are $\sim 500$ mas while AL precision is often $< 1$ mas (p. 782 to p. 783).
- **Excess noise (Eqs. 12.16-12.19):** empirical magnitude-dependent terms added in AL and AC (both random and systematic) because bright objects show residuals larger than formal centroid errors, possibly from photocentre offsets or finite angular size (p. 783 to p. 785). Systematic AL excess noise drops to 0 for $G \ge 16$; systematic AC drops to 0 for $G \ge 14.378$.
- **Attitude (Table 12.4):** OGA3 attitude errors have typical frequencies around 0.2 Hz (correlated across adjacent 4.5 s CCDs, uncorrelated from AF1 to AF9). DR4 reuses the AGIS 3.2 values from DR3 because the analysis could not be redone for AGIS 4.8 (p. 785).

| Attitude term (Table 12.4, p. 785) | AL (mas) | AC (mas) |
|---|---|---|
| Systematic (transit-wide) | 0.051 | 2.3 |
| Random (per CCD) | 0.20 | 1.37 |

![gdr4 doc08 excess noise](../../../assets/images/gdr4_doc08_excess_noise.png)
*Fig. 12.15 of the DR4 documentation, p. 784. Empirical astrometric excess noise against preliminary $G$ magnitude for random AL (black), random AC (brown), systematic AL (red), and systematic AC (orange).*

### 12.3.5 Photometry processing and 12.3.6 Error model for photometry
SSO $G$-band epoch photometry uses PhotPipe AF1-AF9 CCD fluxes (SM excluded), keeping only CCDs with valid astrometry (`astrometric_outcome_ccd <= 1`) and transits with `astrometric_outcome_transit` not equal to 5 or 6, and free of calibration failures or satellite events (p. 786). The transit $G$ flux is the inverse-variance weighted mean over accepted AF CCDs (Eqs. 12.21-12.23, p. 786 to p. 787):
$$w_{fi} = \frac{1}{\text{flux\_error}_i^2}, \qquad \Phi = \frac{\sum_i w_{fi}\,\text{flux}_i}{\sum_i w_{fi}}, \qquad G = -2.5\log_{10}\Phi + G_0, \qquad \Phi_\mathrm{err} = \left(\sum_i w_{fi}\right)^{-1/2}.$$
Epoch $G_\mathrm{BP}$ and $G_\mathrm{RP}$ fluxes and magnitudes are also published in DR4 (Eqs. 12.24-12.25), excluding numerical saturation and hot columns. Final photometric cuts remove epoch magnitudes $> 20.7$ mag, magnitude errors $> 0.2$ mag, relative flux errors $> 0.3$, and all measurements between revolution days 1122.5 and 1142.5 (set to NaN; XP fields are also NaN whenever $G$ is NaN) (p. 787).

**Photometric error renormalization:** formal `g_flux_error`, `bp_flux_error`, and `rp_flux_error` are inflated in quadrature by magnitude-binned additional flux uncertainties tabulated in Tables 12.5 ($G$, 3.0 to 21.0 mag), 12.6 ($G_\mathrm{BP}$, 3.5 to 23.5 mag), and 12.7 ($G_\mathrm{RP}$, 2.0 to 21.0+ mag) (p. 787 to p. 790).

### 12.3.7 Shapes and rotation states
Sparse reduced magnitudes (normalized to 1 au from Sun and observer, differenced relative to the first epoch to suppress surface albedo scale) are inverted using a genetic algorithm (30 independent attempts per object) assuming a homogeneous triaxial ellipsoid ($a \ge b \ge c$) with an analytical Lommel-Seeliger scattering law (Muinonen & Lumme 2015) (p. 791 to p. 792). See [[Asteroid spin and triaxial shape from sparse Gaia photometry by genetic-algorithm inversion]].
- **Eligibility:** at least 25 transits with $G$ uncertainty $< 0.05$ mag. Out of 432 001 numbered asteroids with photometry, 77 432 met this threshold (354 569 excluded).
- **Acceptance cuts:** discard solutions with phase slope outside $[0.02, 0.060]$ mag deg$^{-1}$, spin period $< 2.4$ h (spin barrier), or two/more ambiguous period solutions. Result: **55 510 accepted solutions**.
- **Seven parameters in `sso_source`:** `spin_period` (hours; negative = retrograde), `pole_long`, `pole_lat` (ecliptic deg), `ba_ratio` ($b/a$), `ca_ratio` ($c/a$), `mag_phase_slope` (linear slope at 20 deg phase), and `phi0` (rotational phase at first Gaia transit, 0 when the $b$-axis meridian faces Gaia), plus `*_2` columns when a second pole/shape solution shares the same spin period, `extrapolated_mag` (linear extrapolation to zero phase, without opposition surge), `n_photometry_transits`, and bitmask `phot_inversion_flags` (bits 0-2 indicate rejection; bits 3-6 indicate quality) (p. 792 to p. 793).

![gdr4 doc08 lutetia shape](../../../assets/images/gdr4_doc08_lutetia_shape.png)
*Fig. 12.55 of the DR4 documentation, p. 846. Rosetta and VLT/SPHERE reference shape models of (21) Lutetia (left) and (2867) Steins (right), used to validate Gaia DR4 SSO photometry and ellipsoid inversion.*

### 12.3.8 Spectrophotometry processing and 12.3.9 Error model
BP and RP windows span about 45 AL pixels (each $60 \times 180$ mas), larger than AF windows, so asteroids leaving AF windows can still yield reflectance spectra (p. 796). Field angles at BP/RP epochs (45, 50, 55 s after AF1) are interpolated from known ephemerides (or linear transit fit for unmatched SSOs) and passed to PhotPipe.

**Solar analogue stars (Table 12.8).** To remove the solar spectrum without ground-based telluric errors or DR3 NUV reddening, each asteroid epoch spectrum is divided by the normalized mean BP/RP spectrum of four trusted solar analogues (Table 12.8, p. 796):

| HD | Common name | Gaia DR4 `source_id` | $T_\mathrm{eff}$ (K) | $[\mathrm{Fe/H}]$ (dex) | $\log g$ | $G_\mathrm{BP} - G_\mathrm{RP}$ | $E(G_\mathrm{BP}-G_\mathrm{RP})$ |
|---|---|---|---|---|---|---|---|
| 28099 | Hyades 64 | `3313689422030650496` | $5795 \pm 24$ | $0.154 \pm 0.016$ | $4.47 \pm 0.04$ | 0.8196 | 0 |
| 186427 | 16 Cyg B | `2135550755683407232` | $5639.60^{+2.136}_{-1.186}$ | $0.054 \pm 0.008$ | $4.26^{+0.002}_{-0.0007}$ | 0.8261 | 0 |
| 30246 | Hyades 142 | `3309006602007842048` | $5795 \pm 15$ | $0.12 \pm 0.01$ | $4.58 \pm 0.03$ | 0.8205 | 0 |
| 29461 | Hyades 106 | `3309170875916905856` | $5690.97^{+1.26}_{-1.63}$ | $-0.1162^{+0.007}_{-0.006}$ | $4.31^{+0.03}_{-0.04}$ | 0.8076 | 0.0002 |

*Table 12.8, p. 796. Physical parameters quoted from Gaia DR3 (nominal solar $G_\mathrm{BP} - G_\mathrm{RP} = 0.818 \pm 0.029$ mag, Eq. 12.29).*

**Epoch reflectance, 16-band averaging, and filtering.** Each epoch spectrum ($i=0\dots 59$, BP kept in $[330, 630]$ nm, RP in $[660, 1050]$ nm, excluding the BP/RP overlap) is normalized at 550 nm via the mean over $[525, 575]$ nm ($\xi_t$, Eqs. 12.30-12.33, p. 797). Anomalous epochs are flagged in `spectrophotometric_outcome_transit` (0 = used; 1 = before decontamination run 4 at OBMT 1324.101 rev; 2 = AC motion $> 10$ mas s$^{-1}$; 3-5 = missing BP/RP; 6-8 = ARS outside $[5,55]$; 9-10 = upstream PhotPipe/saturation/hot-column issue; 11-14 = masked/outlier samples; 15 = negative integrated flux; p. 798 to p. 799).

Sources with $\ge 3$ valid transits are averaged into **16 wavelength bands** ($\pm 20$ nm wide): 360, 400, 440, 480, 520, 560, 600, 690, 730, 770, 810, 850, 890, 930, 970, 1010 nm, using two passes of $2.5\,\mathrm{MAD}$ clipping and inverse-variance weighting (Eqs. 12.34-12.35), then renormalized to $R(550)=1$ (Eq. 12.36). Source-level quality filters reject objects with $>5$ missing bands, a BP-to-RP jump $\lvert\mu_m - \eta\rvert > 0.3$ at 726 nm, RP scatter $\sigma_m > 0.2$ in 682-726 nm, or BP intercept $\lvert\zeta - 1.0\rvert > 0.15$ at 550 nm (p. 800). Each band receives a `reflectance_spectrum_flag` (RSF):
- `0`: good quality.
- `1`: potentially poor ($\lvert R(\lambda_i) - S(\lambda_i)\rvert > \sigma_R(\lambda_i)$ from a Schoenberg smoothing cubic spline $S(\lambda)$ with smoothing parameter 0.0007).
- `2`: compromised (NaN, $R > 3$ or $R < 0.2$, $\sigma_R > 0.5$, or $\lvert R(\lambda_i) - S(\lambda_i)\rvert > 3\sigma_R(\lambda_i)$). Sources with $>5$ bands at RSF = 2 are dropped.

Uncertainties propagate analytically through all four steps (ratio to solar analogue, $\xi_t$ normalization, inverse-variance band mean, final $R(550)$ normalization; Eqs. 12.37-12.40, p. 801) and are published in `sso_reflectance_spectrum` (`reflectance_spectrum`, `reflectance_spectrum_error`, `wavelength`, `num_of_spectra`, `reflectance_spectrum_flag`) for **100 648 SSOs**.

### 12.3.10 Taxonomic classification
For the first time in Gaia, DR4 publishes an unsupervised spectral taxonomy built solely from Gaia reflectance spectra (p. 801 to p. 802). See [[Gaia DR4 asteroid taxonomy from reflectance spectra, KL divergence, minimum spanning tree and fuzzy K-means]].
1. Each $L$-band spectrum $s_i$ is normalized into a discrete probability distribution $s_{ij} \leftarrow s_{ij}/\sum_{j=1}^L s_{ij}$ (Eq. 12.41).
2. Pairwise spectral dissimilarity is the symmetrized Kullback-Leibler divergence (Eq. 12.42):
   $$d_\mathrm{KL}(s_i, s_k) = \sum_{j=1}^{L} (s_{ij} - s_{kj})\log\frac{s_{ij}}{s_{kj}}.$$
3. On high-SNR spectra ($\mathrm{SNR} > 50$), Prim's algorithm constructs a Minimum Spanning Tree (MST); cutting Prim's trajectory at a Davies-Bouldin threshold and requiring at least 20 SSOs per cluster yields **33 classes** (p. 802, p. 861).
4. Fuzzy K-means assigns membership probabilities across all 33 classes to every one of the 100 648 spectra (even low-SNR ones). Outputs in `sso_source`: `taxonomic_class` (1 to 33, argmax class) and `taxonomic_class_probability` (33-element probability array).

### 12.3.11 Heliocentric orbits
Any asteroid (or elliptic comet, though cometary orbits omit non-gravitational forces and are unreliable) with at least 3 transits enters the Gaia-only orbit fit (p. 803). Everything is formulated strictly in **TCB** (including the solar mass parameter $GM_\odot$), because the $\sim 20$ s TCB-TDB offset matters for objects moving tens of mas s$^{-1}$ (p. 804). See [[Gaia-only asteroid orbits, weighted least squares with full RA-Dec covariance in TCB and their agreement with JPL]].

> [!math]- Derivation: Dynamical model and weighted linear least squares with 2x2 covariance (Eqs. 12.43-12.51)
> 1. **Equations of motion (ICRF, TCB):** integrated with a Gragg-Bulirsch-Stoer integrator (Apache Commons) simultaneously with the variational equations (Eqs. 12.43-12.46, p. 804):
>    $$\ddot{\mathbf r}_i = -(GM_\odot + Gm_i)\frac{\mathbf r_i}{r_i^3} + \mathbf f_{p|\mathrm{Grav}} + \mathbf f_{p|\mathrm{relat}},$$
>    $$\mathbf f_{p|\mathrm{Grav}} = -\sum_{j \ne i} Gm_j\left(\frac{\mathbf r_i - \mathbf r_j}{r_{ij}^3} + \frac{\mathbf r_j}{r_j^3}\right), \qquad \mathbf f_{p|\mathrm{relat}} \simeq \frac{GM_\odot}{c^2 r_i^3}\left[\left(\frac{4GM_\odot}{r_i} - \dot{r}_i^2\right)\mathbf r_i + 4(\mathbf r_i \cdot \dot{\mathbf r}_i)\dot{\mathbf r}_i\right]$$
>    (note: the PDF text on p. 804 omits the factor 4 and minus sign inside the bracket of Eq. 12.46 due to PDF glyph rendering; standard 1PN Schwarzschild term written here, check p. 804). Planetary positions come from INPOP19a; 23 massive minor planets (Table 12.9) are interpolated from pre-integrated Chebyshev polynomials.
> 2. **2x2 observation covariance and whitening:** for each observation $j$, the $(O-C)$ residual vector is $(\Delta\alpha_j\cos\delta_j, \Delta\delta_j)^T$ with $2\times 2$ covariance
>    $$\gamma_j = \begin{pmatrix} \sigma_{\alpha^*\alpha^*} & \sigma_{\alpha^*\delta} \\ \sigma_{\alpha^*\delta} & \sigma_{\delta\delta} \end{pmatrix}, \qquad W_j = \gamma_j^{-1}$$
>    (Eq. 12.48, p. 806). Planetary aberration and finite-distance general-relativistic light deflection (Klioner 2003a, up to several mas at moderate elongations) are added to the computed positions $C$.
> 3. **Normal equations:** minimizing the weighted residual sum of squares (Eq. 12.49)
>    $$Q = \frac{1}{N_i}\sum_{j=0}^{N_i-1} (O-C)_j^T W_j (O-C)_j$$
>    via the whitened linear system $\sqrt{W}\,d\lambda = \sqrt{W}\,A\,dq$ (Eq. 12.47, where $A$ is the Jacobian of $(\alpha^\ast, \delta)$ with respect to the 6D Cartesian initial state vector) gives the differential correction and formal covariance:
>    $$\overline{dq} = (A^T W A)^{-1} A^T W\,d\lambda, \qquad \mathrm{Cov}(\overline{dq}) = (A^T W A)^{-1}.$$
>    This is identical in structure to [[Generalized least squares and correlated measurement errors]].
> 4. **Convergence and outlier rejection:** Carpino et al. (2003) $\chi^2$ rejection removes $\lvert O-C\rvert > 5\sigma$ outliers. Iterations stop when $c_1 = \lvert Q_{k+1}-Q_k\rvert/Q_{k+1} < p$ (Eq. 12.50) or normalized step norm $c_2 = \sqrt{\Delta X^T M \Delta X / N} < p$ (Eq. 12.51), starting at $p=10^{-8}$, $n_\mathrm{max}=15$, relaxing $p \to 10p$ up to twice ($p$ was relaxed in $\sim 11\%$ of orbits) (p. 807).

Selected massive perturbers from Table 12.9 (p. 805, in units of $10^{-12}\,M_\odot$): Pluto (7340), (1) Ceres (472.0), (4) Vesta (130.0), (2) Pallas (103.0), (10) Hygiea (41.90), (704) Interamnia (16.30), (15) Eunomia (15.70), (511) Davida (15.30), (3) Juno (13.50), (52) Europa (12.90), (16) Psyche (12.20), plus 12 more down to (624) Hektor (5.000).

**Sample counts and acceptance criterion.** Of 450 013 input sources (45 natural satellites and 2 138 unknown bodies excluded, 96 238 asteroids with $< 3$ transits excluded), 351 272 asteroids and 320 comets were processed (p. 807). Reliable orbits must satisfy Eq. 12.52:
$$(0 < c_1 < 10^{-7}) \wedge (N_\mathrm{transits} \ge 6) \wedge \big[(W > 0.05 \wedge a < 5.5) \vee (N_\mathrm{transits} \ge 10 \wedge a \ge 5.5)\big],$$
where $W$ is the observed arc length divided by the Keplerian period ($\sim 1$ for MBAs). This replaces the blunt FPR cut $\sigma_a/a < 10^{-4}$ and accepts **276 921 reliable orbits** (119 098 more than FPR) over the $\sim 6$-year span (p. 808).

![gdr4 doc08 sigma a](../../../assets/images/gdr4_doc08_sigma_a.png)
*Fig. 12.18 of the DR4 documentation, p. 809. Relative semimajor axis uncertainty $\sigma_a/a$ vs. $a$ (au): all processed orbits (black), orbits accepted by Eq. 12.52 (green-blue), FPR orbits (red), and the old FPR cut $\sigma_a/a < 10^{-4}$ (horizontal line). Main-belt orbits reach $\sigma_a/a \le 10^{-9}$.*

**Post-fit residuals.** For $G > 11.5$, accepted normalized AL residuals $\Delta\mathrm{AL}/\sigma_\mathrm{AL}$ are tightly Gaussian ($\mu = 0.018$, $\sigma = 1.099$). For $G \le 11.5$, the distribution is clearly non-Gaussian (best-fit $\mu = 0.067$, $\sigma = 2.070$), likely from unmodelled photocentre offsets of large bright asteroids (p. 810 to p. 812). Overall, 90% of sources have $\lvert\Delta\mathrm{AL}\rvert \le 8$ mas and $\lvert\Delta\mathrm{AL}/\sigma_\mathrm{AL}\rvert \le 1.8$, with a tiny global offset $(\Delta\mathrm{AL}, \Delta\mathrm{AC}) \approx (0, 13)$ mas.

![gdr4 doc08 al residuals norm](../../../assets/images/gdr4_doc08_al_residuals_norm.png)
*Fig. 12.21 of the DR4 documentation, p. 812. Normalized AL post-fit residuals $\Delta\mathrm{AL}/\sigma_\mathrm{AL}$: accepted observations with $G > 11.5$ (green, Gaussian $\sigma = 1.099$) vs. bright $G \le 11.5$ (blue accepted, red all, non-Gaussian $\sigma = 2.070$).*

## 12.4 Quality assessment and validation

### 12.4.1 Quality control of centroid fitting
Simulations with GASS confirm that fixed-star IDU centroids suffer large motion-dependent biases near window edges, which the motion-corrected SSO IPD removes (Figs. 12.25-12.26, p. 817 to p. 818). Angular size estimates $e_s$ (assuming a Lommel-Seeliger sphere) recover the largest projected dimension for resolved asteroids, while smaller projections become indistinguishable from point sources (Figs. 12.30-12.32, p. 822 to p. 824).

### 12.4.2 Quality control of astrometry
Out of 9 487 823 transits entering astrometric reduction, 8 283 838 survive, a **12.7% rejection rate** (higher than DR3, driven mainly by CCD-level filtering leaving fewer than 2 positions per transit, filter T-13) (p. 823). Checking single-transit derived AL motion against ephemerides shows a minimum residual of $\sim 0.01$ mas s$^{-1}$ around $G = 14$, but reveals an unexplained systematic offset reaching $-0.005$ mas s$^{-1}$ in AL at $G = 12$ and $-0.01$ mas s$^{-1}$ in AC (with AC scatter $\sim 2\times$ formal errors) (p. 838).

### 12.4.3 Validation of photometry
Numbered asteroids contribute 7 123 579 non-null $G$ measurements up to asteroid (826 802) (p. 838).
- **Phase slopes:** high-correlation ($r > 0.8$) linear phase-magnitude fits cluster in the expected $0.02$ to $0.06$ mag deg$^{-1}$ range; low-correlation fits on faint high-numbered asteroids can yield unphysical negative or $>0.10$ slopes (Fig. 12.49, p. 840).
- **Spin periods, poles, and shapes:** compared against DAMIT shape models, most inverted pole orientations agree within 20 deg (worse for bright objects numbered $< 500$ and very faint objects $> 23\,000$). Oblate spheroids ($b/a \approx 1$) are hard to invert, whereas prolate spheroids ($c = b < a$) yield accurate periods; most correctly inverted objects have $c/b > 0.6$ (p. 845 to p. 846). Note that (4) Vesta violates the homogeneous-albedo assumption because of strong surface albedo variations (p. 839).
- **Spacecraft targets:** Gaia $G$ lightcurves of Rosetta targets (21) Lutetia and (2867) Steins match high-resolution PDS shape models closely (p. 846, p. 854).

### 12.4.4 Validation of spectrophotometry
Average SNR is defined over the 12 interior bands (omitting 360, 400, 970, and 1010 nm for consistency with DR3; Eq. 12.65, p. 855):
$$\langle\mathrm{SNR}\rangle = \frac{1}{12}\sum_{i=3}^{14}\frac{R(\lambda_i)}{\sigma_R(\lambda_i)}.$$
The distribution across all 100 648 spectra is quasi-lognormal peaking at $\langle\mathrm{SNR}\rangle = 13$ (dominated below 13 by $G > 19$ asteroids; Fig. 12.59). Extreme edge bands carry the largest errors (Fig. 12.60). The updated four-star DR4 solar analogue spectrum agrees with Hyades 64 to $< 1\%$ across the spectrum (about 3% near 370 nm), eliminating the DR3 NUV reddening and fixing the 900 nm absorption band depth and centre on basaltic asteroids like (4) Vesta (p. 856 to p. 857).

![gdr4 doc08 spectra snr](../../../assets/images/gdr4_doc08_spectra_snr.png)
*Fig. 12.59 of the DR4 documentation, p. 855. Mean $\langle\mathrm{SNR}\rangle$ distribution of all 100 648 SSO reflectance spectra (top) and split by $G$ magnitude bin (bottom), showing the peak at $\langle\mathrm{SNR}\rangle = 13$ and the steep SNR drop for $G > 19$.*

### 12.4.5 Validation of taxonomy
Across the 33 clusters, the maximum class probability $P_\mathrm{max}$ peaks around 0.2 overall and rises sharply with brightness and SNR (p. 861). Classification certainty is quantified by the normalized Shannon entropy (Eqs. 12.66-12.67, $K=33$, p. 864):
$$H(p) = -\sum_{x=1}^{K} p(x)\ln p(x), \qquad H_\mathrm{norm}(p) = \frac{H(p)}{\ln K} \in [0, 1].$$
Low $H_\mathrm{norm}$ means probability concentrates in one class; high $H_\mathrm{norm}$ signals an uncertain assignment. Some classes (such as class 14) act as diagnostic buckets for spectra with unflagged defects in the reddest bands (p. 863).

**External comparison (Tholen, SMASS, DeMeo):** Gaia DR4 resolves fine sub-structures inside classical complexes (p. 871 to p. 875): in SMASS, S/Sa/Sl map mainly to Gaia class 3, Sk/Sq to class 11, D-types cleanly to class 5, R-types to class 19, and most V-types to class 33. O and Q types show the lowest $P_\mathrm{max}$, while D and R show high $P_\mathrm{max}$ with low dispersion.

![gdr4 doc08 smass confusion](../../../assets/images/gdr4_doc08_smass_confusion.png)
*Fig. 12.84 of the DR4 documentation, p. 874. Weighted confusion matrix between SMASS taxonomic classes (rows) and Gaia DR4 unsupervised clusters (columns). Note the clean mappings of D (class 5), R (class 19), S/Sa (class 3), and Sk/Sq (class 11).*

### 12.4.6 Validation of orbits
- **Precision and completeness:** about 345 000 converged orbits exist before the Eq. 12.52 cut (215 000 with $\sigma(a)/a < 10^{-7}$; 295 000 with $< 10^{-4}$). Completeness stays above 80% for the first 150 000 numbered asteroids (p. 876 to p. 877).
- **Gaia DR4 vs. JPL2024:** across 48 398 of the first 50 000 numbered asteroids, $\Delta a/a$ has median $1.359 \times 10^{-11}$ and scatter $1.485 \times 10^{-9}$, with no bias or scale offset at the $\sim 2\times 10^{-9}$ level (Fig. 12.90, p. 878).
- **Formal error underestimation:** normalized differences $\Delta a / \sqrt{\sigma_\mathrm{Gaia}^2 + \sigma_\mathrm{JPL}^2}$ are wider than $\mathcal{N}(0,1)$, indicating formal uncertainties are underestimated by up to a factor of $\sim 2$ for bright asteroids and a few tens of percent for the bulk (p. 880).
- **Internal code check:** an independent in-house orbit code on the same Gaia data agrees $\sim 4\times$ better than JPL, showing implementation choices alone shift $\Delta a/a$ by $\sim 2\times 10^{-10}$ (p. 881).

![gdr4 doc08 gaia vs jpl](../../../assets/images/gdr4_doc08_gaia_vs_jpl.png)
*Fig. 12.90 of the DR4 documentation, p. 878. Histogram of $\Delta a/a$ between Gaia DR4 and JPL2024 orbits for 48 398 of the first 50 000 numbered asteroids (median $1.359\times 10^{-11}$, scatter $1.485\times 10^{-9}$).*

## Using it

The SSO archive spans three TAP tables (`gaiadr4.sso_source`, `gaiadr4.sso_observation`, `gaiadr4.sso_reflectance_spectrum`) plus DataLink epoch spectra (`sso_xp_epoch_spectrum`) and the PV table `onboard_sso_af_detection`.

**ADQL: join `sso_source` and `sso_observation` for a specific asteroid (untested)**
```sql
SELECT s.number_mp, s.denomination, s.type,
       o.observation_id, o.transit_id, o.epoch,
       o.ra, o.dec,
       o.ra_error_random, o.dec_error_random, o.ra_dec_correlation_random,
       o.ra_error_systematic, o.dec_error_systematic, o.ra_dec_correlation_systematic,
       o.position_angle_scan, o.g_mag, o.g_flux, o.g_flux_error,
       o.astrometric_outcome_ccd, o.astrometric_outcome_transit
FROM gaiadr4.sso_source AS s
JOIN gaiadr4.sso_observation AS o USING (source_id)
WHERE s.type = 3 AND s.number_mp = 21
ORDER BY o.epoch ASC
```

**ADQL: clean high-SNR reflectance spectra with taxonomy (untested)**
```sql
SELECT s.source_id, s.number_mp, s.denomination,
       s.taxonomic_class, s.taxonomic_class_probability,
       r.wavelength, r.reflectance_spectrum, r.reflectance_spectrum_error,
       r.reflectance_spectrum_flag, r.num_of_spectra
FROM gaiadr4.sso_source AS s
JOIN gaiadr4.sso_reflectance_spectrum AS r USING (source_id)
WHERE s.type = 3
  AND s.taxonomic_class IS NOT NULL
  AND r.reflectance_spectrum_flag = 0
```

**Python: reconstruct 2x2 RA-Dec covariance and project to AL precision (untested)**
```python
import numpy as np

def sso_total_cov_and_al_err(ra_err_r, dec_err_r, rho_r,
                             ra_err_s, dec_err_s, rho_s, pa_scan_deg):
    """Combine random + systematic 2x2 covariances (mas^2) and project onto AL."""
    Wr = np.array([[ra_err_r**2, rho_r * ra_err_r * dec_err_r],
                   [rho_r * ra_err_r * dec_err_r, dec_err_r**2]])
    Ws = np.array([[ra_err_s**2, rho_s * ra_err_s * dec_err_s],
                   [rho_s * ra_err_s * dec_err_s, dec_err_s**2]])
    W = Wr + Ws  # single-CCD total covariance in (alpha*, delta)
    theta = np.deg2rad(pa_scan_deg)
    u_al = np.array([np.sin(theta), np.cos(theta)])  # unit vector along scan
    sigma_al = np.sqrt(u_al @ W @ u_al)
    return W, sigma_al
```

## Caveats
- **Unapplied astrometric corrections:** published RA/Dec are arrival-time directions at Gaia without light-travel time, solar gravitational light bending, or photocentre-to-barycentre shift. Orbit fits must apply both light-time and general-relativistic deflection (p. 775, p. 806).
- **Bright-end non-Gaussianity and underestimated errors:** for $G \le 11.5$, normalized AL residuals have $\sigma \approx 2.07$ and formal orbit errors are underestimated by up to a factor of $\sim 2$, likely from unmodelled photocentre offsets (p. 812, p. 880).
- **Attitude model reused from DR3:** DR4 SSOs reuse AGIS 3.2 attitude noise numbers and only reject a priori known bad-attitude epochs (no epoch-by-epoch attitude quality grading as in DR3) (p. 785).
- **Comets, natural satellites, and binary-asteroid contaminants:** comet orbits lack non-gravitational forces and are unreliable; natural satellite matches near bright planets have higher contamination; contaminant filtering was disabled for 21 known binary asteroids (p. 759, p. 762, p. 803).
- **Unmatched 2-transit chains:** 84% of unmatched bundles have only 2 transits and carry significant spurious pairings (p. 763).
- **Reflectance spectrum flags and taxonomy:** `reflectance_spectrum_flag = 0` is not infallible; visually bad edge bands can survive and cluster into specific noisy taxonomic classes (e.g. class 14). Always inspect `taxonomic_class_probability` or compute $H_\mathrm{norm}$ (p. 800, p. 863).
- **Photometric inversion limits:** assumes a homogeneous triaxial ellipsoid and simple rotation; fails for tumbling bodies, strong albedo-variegated bodies like (4) Vesta, and oblate spheroids ($b/a \approx 1$). `extrapolated_mag` is a linear zero-phase extrapolation without the opposition surge (p. 792 to p. 793, p. 839).

## Thesis angle (astrometry and exoplanets)
Although asteroids are not exoplanet hosts, this chapter is a direct methodological training ground for an astrometry and exoplanets thesis:
- **1D scan geometry:** the AL/AC error ellipse and its rotation into correlated $(\alpha^\ast, \delta)$ covariances are the exact same geometry that governs `epoch_astrometry` in stellar exoplanet fitting (see [[Epoch astrometry in Gaia DR4, per-transit local plane coordinates that let you refit the astrometry yourself]]).
- **Block-structured covariance:** splitting transit covariance into per-CCD random $W_n$ plus transit-wide systematic $W_s$ is the same statistical idea behind transit-level binning and TUWE inflation in NSS astrometric orbits (see [[TUWE, the transit unit-weight error that inflates binned along-scan uncertainties in Gaia DR4 NSS processing]]).
- **Time scales:** seeing why a 20 s TCB-TDB shift breaks moving-object orbits reinforces why all Gaia epoch astrometry and transit timing (`vari_planetary_transit`) must keep TCB vs. TDB strictly separated (see [[Two problems of a Julian Date in UTC, leap seconds and the TDB scale, and why transit times are given in BJD_TDB]]).

## Points to remember
- Gaia DR4 contains 8 283 838 transits of 436 551 SSOs (434 237 asteroids, 314 comets, 42 natural satellites, 1 957 unmatched), 7 149 713 $G$ transits, 100 648 reflectance spectra, 55 510 ellipsoid shape/spin solutions, and 276 921 accepted orbits.
- Under the 45 deg Nominal Scanning Law, Gaia never observes asteroids within 45 deg of the Sun or opposition, so it never samples the opposition surge.
- SSO astrometry is effectively 1D: AL precision is often $< 1$ mas while RA and Dec errors look like $\sim 500$ mas because of the elongated, strongly correlated AC uncertainty.
- Always use the full 2x2 RA-Dec correlation and the split into per-CCD random (`*_random`) and per-transit systematic (`*_systematic`) covariance in `sso_observation`.
- DR4 SSO IPD convolves the solar-type PSF with the 2D source motion ($\Phi_s$) and an illuminated ellipsoid profile ($I_s$), removing fixed-star IDU window-edge bias.
- Epochs are TCB arrival times at Gaia; light-travel time, solar light bending, and photocentre shifts are not applied to published positions.
- `sso_source` holds identifiers (`number_mp`, `denomination`), `type`, shapes/spins, and taxonomy; `sso_observation` holds per-CCD positions, errors, and transit $G$/BP/RP photometry.
- Heliocentric orbits are Gaia-only, computed in TCB with INPOP19a and 23 massive asteroid perturbers; main-belt orbits reach $\sigma_a/a \le 10^{-9}$ and agree with JPL2024 to $\sim 1.5\times 10^{-9}$ scatter.
- Formal astrometric and orbital uncertainties are underestimated for bright asteroids ($G \le 11.5$, normalized AL residual $\sigma = 2.07$), likely due to unmodelled photocentre offsets.
- Updated four-star solar analogues fix the DR3 NUV reddening and 900 nm band distortion in the 16-band reflectance spectra.
- Taxonomy is unsupervised (symmetrized KL divergence, Prim's MST on $\mathrm{SNR} > 50$ spectra, fuzzy K-means into 33 classes); check `taxonomic_class_probability` and normalized Shannon entropy $H_\mathrm{norm}$.

## Questions to check yourself
1. Why does an asteroid with 13.6 mas s$^{-1}$ AL motion lose usable positions in the late AF CCDs?
2. What is the difference between the random and systematic astrometric uncertainties in `sso_observation`, and how do they combine in the transit covariance matrix $W$?
3. Why do RA and Dec errors look $\sim 500$ mas even when AL precision is below 1 mas?
4. Which three physical effects are deliberately left unapplied to published SSO positions in `sso_observation`, and why?
5. How does DR4 SSO IPD improve on DR3/IDU centroiding for moving sources?
6. Which time scale is used for SSO epochs and orbit integration, and why does the $\sim 20$ s difference from TDB matter more for asteroids than for stars?
7. Write the weighted least-squares correction $\overline{dq}$ for the heliocentric orbit and explain where the 2x2 RA-Dec covariance enters.
8. State the four parts of the DR4 orbit acceptance criterion (Eq. 12.52) and explain the role of $W$.
9. Why cannot Gaia measure the opposition surge, and what does `extrapolated_mag` provide instead?
10. How did Gaia DR4 fix the NUV reddening and 900 nm band shift seen in DR3 asteroid reflectance spectra?
11. What does a high normalized Shannon entropy $H_\mathrm{norm}$ tell you about an asteroid's `taxonomic_class`?

> [!example]- Answers
> 1. Onboard windows are propagated from SM to AF1-AF9 assuming a fixed star. At 13.6 mas s$^{-1}$ AL, the asteroid moves 1 pixel per 4.4 s CCD exposure and reaches the edge of a 12-pixel window between AF1 and AF5, truncating the flux and biasing late AF centroids (p. 753, p. 775).
> 2. Random ($W_n$) is independent from CCD to CCD; systematic ($W_s$) is common to all CCDs within one transit (with transits assumed uncorrelated). $W = \mathrm{diag}(W_1,\dots,W_9) + \mathbf{1}\mathbf{1}^T \otimes W_s$ (Eq. 12.15, p. 782).
> 3. For $G > 13$ the window is 1D binned in AC, giving an AC uncertainty of hundreds of mas. Rotating the stretched (AL, AC) error ellipse into (RA, Dec) projects the large AC error onto both RA and Dec, while the tight AL precision is preserved in their strong correlation (p. 754, p. 783).
> 4. Photocentre-to-barycentre offset, solar gravitational light bending, and light-travel time from the SSO to Gaia. Light bending and light-time depend on the Gaia-asteroid distance and orbital model, so they are left to orbit computers (p. 775).
> 5. DR4 SSO IPD fits a PSF convolved with the 2D source motion ($\Phi_s$) and an illuminated ellipsoid profile ($\Psi_s$) via Poisson ML, removing the systematic edge bias that occurs when fitting a fixed-star PSF to a motion-smeared signal (p. 767 to p. 771, p. 818).
> 6. TCB (Barycentric Coordinate Time), including a TCB-compatible $GM_\odot$. At speeds of tens of mas s$^{-1}$, a $\sim 20$ s TCB-TDB offset shifts predicted positions by hundreds of mas, far exceeding Gaia's sub-mas precision (p. 804).
> 7. $\overline{dq} = (A^T W A)^{-1} A^T W\,d\lambda$, where $W_j = \gamma_j^{-1}$ is the inverse of the $2\times 2$ covariance matrix of $(\alpha^\ast, \delta)$ for each observation (Eqs. 12.47-12.49, p. 806).
> 8. $(0 < c_1 < 10^{-7})$ (formal convergence), $N_\mathrm{transits} \ge 6$ (minimum data), and either $(W > 0.05 \wedge a < 5.5\text{ au})$ or $(N_\mathrm{transits} \ge 10 \wedge a \ge 5.5\text{ au})$ for distant TNOs. $W$ is the observed arc length divided by the Keplerian period (Eq. 12.52, p. 807 to p. 808).
> 9. The 45 deg solar-aspect scanning law forbids observations within 45 deg of opposition (zero phase). `extrapolated_mag` linearly extrapolates the reduced magnitudes to zero phase using the fitted `mag_phase_slope` (p. 752, p. 793).
> 10. By replacing the DR3 solar analogue set with the normalized mean BP/RP spectrum of four trusted, unreddened solar analogues (Hyades 64, 16 Cyg B, Hyades 142, Hyades 106), matching Hyades 64 within 1% (3% near 370 nm) (p. 796, p. 856 to p. 857).
> 11. $H_\mathrm{norm} \to 1$ means the fuzzy K-means membership probability is spread across many of the 33 classes, so the top label `taxonomic_class` is uncertain (p. 864).

## Linked References
- [[Gaia SSO astrometry is one-dimensional, the along-scan and across-scan error ellipse and correlated RA-Dec errors]]
- [[Gaia DR4 asteroid astrometric error model, random and systematic covariance per transit]]
- [[Gaia-only asteroid orbits, weighted least squares with full RA-Dec covariance in TCB and their agreement with JPL]]
- [[Asteroid spin and triaxial shape from sparse Gaia photometry by genetic-algorithm inversion]]
- [[Gaia DR4 asteroid taxonomy from reflectance spectra, KL divergence, minimum spanning tree and fuzzy K-means]]
- [[Generalized least squares and correlated measurement errors]]
- [[Weighted least squares]]
- [[Asteroid belt, Kirkwood gaps and near-Earth asteroids]]
- [[Astrometric exoplanet detection and Gaia astrometry]]
- [[Gaia image parameter determination, maximum-likelihood LSF fit for transit time, flux and background]]
- [[Gaia DR4 SSO motion-deconvolved IPD, convolving the PSF with 2D motion and an illuminated ellipsoid]]
- [[Epoch astrometry in Gaia DR4, per-transit local plane coordinates that let you refit the astrometry yourself]]
- [[TUWE, the transit unit-weight error that inflates binned along-scan uncertainties in Gaia DR4 NSS processing]]
- [[Two problems of a Julian Date in UTC, leap seconds and the TDB scale, and why transit times are given in BJD_TDB]]
- [[Gaia_DR4_MOC]]
