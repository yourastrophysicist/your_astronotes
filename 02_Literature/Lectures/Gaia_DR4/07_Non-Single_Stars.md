---
layout: "default"
title: "07_Non-Single_Stars"
---
# 07_Non-Single_Stars

Gaia DR4 documentation, release 1.0 (ESA/DPAC, 2026), Part III, chapter 11 "Non-single stars".
Reference index [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read from `GaiaDR4_documentation_1.0.pdf` (PDF page numbers; PDF 582 is printed 574): Sect. 11.1 Intro, table layout, counts, and full pre-processing (pp. 582-590); Sect. 11.2 Astrometric binaries in full (pp. 590-613, cross-checked with [[DPACP-216_Astrometric_Binaries\|DPACP-216]]); Sect. 11.3 Alternative astrometric orbit processing / exoplanet pipeline in full (pp. 613-615); Sect. 11.4 Resolved binaries: models, BIC, post-processing, auxiliary quantities, and known issues (pp. 616-626, pp. 645-648, cross-checked with [[DPACP-299_Astrometry_of_Resolved_Pairs\|DPACP-299]]); Sect. 11.5 SB1 channel: input, cleaning, linear algebra, periodogram, FAP, models, composites, covariance rescaling, and filter tables (pp. 649-667); Sect. 11.6 SB2 channel: input, cleaning, orthogonal filter, models, and filter tables (pp. 682-693, p. 705); Sect. 11.7 Eclipsing binaries in full: input, Roche potential, mesh, SOM global solver, LM local solver, `g_rank`, EB+SB combination, and known issues (pp. 705-719); Sect. 11.8 Combined solutions and caveats (pp. 719-725, pp. 738-739); Sect. 11.9 NSS masses in full (pp. 739-750). Everything below is from the PDF unless marked "(my step)".

## Why this matters

Chapter 11 is the technical manual for every binary, triple, brown-dwarf, compact-object, and exoplanet orbit published in Gaia DR4. It specifies which archive table holds each solution, what physical model was fitted, how significance and goodness-of-fit are defined, which cuts shape the selection function, and how `nss_masses` turns orbits into component masses and exoplanet HRD probabilities. For an astrometry and exoplanet thesis, knowing these exact cuts and known bugs (`_supp` superseding main tables, residual scan-angle spikes, component swaps, `nss_masses` HRD caveats) is mandatory before querying the archive or modelling sample completeness.

## 11.1 Introduction, Table Layout, and Pre-Processing

### 11.1.1 Overview and Archive Table Layout
Gaia detects astrometric, resolved, spectroscopic, and eclipsing binaries from its multi-epoch astrometry, photometry, and RVS radial velocities (p. 582). Five separate pipelines ingest dedicated input lists and test orbital or trend models. Only when binarity is detected in two instruments with mutually compatible orbits does the Combiner attempt a joint fit (`AstroSpectroSBx` or `EclipsingSpectroSBx`). Purity was prioritised over completeness because instrumental effects, especially scan-angle modulation of partially resolved sources, generate false periodicities.

**New in DR4 compared with DR3**: spatially resolved pairs ($120\,\mathrm{mas} \lesssim \rho < 4''$) are processed jointly for the first time, multi-companion orbits get their own table (`nss_multiple_orbits`), Campbell elements replace Thiele-Innes constants, and `_supp` tables repair a bright-star pre-processing bug. NSS solutions supersede the single-star values in `gaia_source` wherever they improve them (e.g. parallax of an astrometric binary or systemic RV of a spectroscopic binary) (pp. 582-585; see [[Gaia DR4 non-single star tables and solution types, from nss_two_body_orbit to nss_resolved_pair]]).

| Archive table | `_supp` table? | Content |
|---|---|---|
| `nss_two_body_orbit` | Yes (`_supp`) | Full two-body orbits: `Orbital`, `OrbitalPoorlyConstrained`, `OrbitalAlternative`, `VIMO`, `SB1`, `SB2`, `EclipsingBinary`, `AstroSpectroSB1/2`, `EclipsingSpectroSB1/2`, `Pulsation` |
| `nss_multiple_orbits` | Yes (`_supp`) | Multi-companion / ternary systems: `OrbitalAlternativeAcceleration`, `OrbitalAlternativeJerk`, `OrbitalAlternativeMultiple`, `SB1SB1`, `SB2SB1`, `SB1TrendSB1`, `SB2TrendSB1` |
| `nss_acceleration_astro` | Yes (`_supp`) | Astrometric open-arc trends: `JerkColour`, `VIMA2`, `VIMA4` |
| `nss_non_linear_spectro` | No | Spectroscopic polynomial trends: `TrendSB1` (and composite trend models) |
| `nss_vim_fl` | No | Fixed and linear variability-induced movers: `VIMF`, `VIML` |
| `nss_resolved_pair` | Yes (`_supp`) | Jointly fitted resolved pairs (`FX`, `LN`, `AC`, `JK`, `DA`, `DJ`) and optical pairs (`optical_pair` / `OP`) |
| `nss_multiplicity` | No | Full 170.7M-pair resolved input graph (`number_of_pairs`, `related_sources`) |
| `nss_masses` | Yes (`_supp`) | Derived component masses (`m1`, `m2`, `m2_lower`, `m2_upper`), flux ratios, and HRD low-mass/exoplanet probabilities (Sect. 11.9) |

![gdr4 doc07 nss scheme](../../../assets/images/gdr4_doc07_nss_scheme.png)
*Fig. 11.1 of the DR4 documentation, p. 583. The NSS architecture: astrometric, photometric, and RVS epoch data feed five independent channels (Resolved, OrbitalAlternative, Astrometric, Eclipsing, Spectroscopic). Only Astrometric, Eclipsing, and Spectroscopic enter the Combiner; OrbitalAlternative and Resolved go straight to post-processing, and all orbital/pair outputs feed `nss_masses`.*

### 11.1.2 Source Counts per Solution Type (Table 11.1, p. 586)
An asterisk indicates that the count sums the main and `_supp` tables.

| `solution_type` | Archive table | Count |
|---|---|---:|
| `EclipsingBinary` | `nss_two_body_orbit` | 1 182 252 |
| `EclipsingSpectroSB1` / `EclipsingSpectroSB2` | `nss_two_body_orbit` | 5 749 / 429 |
| `SB1` | `nss_two_body_orbit` | 350 915 |
| `SB2` | `nss_two_body_orbit` | 6 680 |
| `TrendSB1` | `nss_non_linear_spectro` | 78 400 |
| `SB1SB1` / `SB2SB1` / `SB1TrendSB1` / `SB2TrendSB1` | `nss_multiple_orbits` | 1 028 / 240 / 1 260 / 58 |
| `Pulsation` | `nss_two_body_orbit` | 4 355 |
| `AstroSpectroSB1` / `AstroSpectroSB2` | `nss_two_body_orbit`* | 262 011 / 1 182 |
| `Orbital` | `nss_two_body_orbit`* | 3 421 010 |
| `OrbitalPoorlyConstrained` | `nss_two_body_orbit`* | 551 418 |
| `OrbitalAlternative` | `nss_two_body_orbit`* | 135 859 |
| `OrbitalAlternativeAcceleration` / `Jerk` / `Multiple` | `nss_multiple_orbits`* | 9 367 / 4 418 / 1 099 |
| `JerkColour` | `nss_acceleration_astro`* | 3 365 820 |
| `VIMO` / `VIMA2` / `VIMA4` | `two_body` / `acceleration`* | 200 / 38 / 89 |
| `VIMF` / `VIML` | `nss_vim_fl` | 2 841 / 934 |
| `ResolvedPairFixed` | `nss_resolved_pair`* | 20 032 214 |
| `ResolvedPairLinear` | `nss_resolved_pair`* | 1 844 267 |
| `DiverseJerk` / `DiverseAcceleration` | `nss_resolved_pair`* | 473 758 / 471 765 |
| `OpticalPair` | `nss_resolved_pair` (`optical_pair`) | 9 915 773 |

### 11.1.3 Pre-Processing of Epoch Astrometry (pp. 587-590)
Only AF along-scan (AL) centroids (`centroidPosAl`) are used; across-scan (`centroidPosAc`) is ignored. Users reprocessing `epoch_astrometry` can reproduce most filters with ESA's `nsstools` Python library:
1. **Basic cleaning**: Reject `NaN`/non-finite time, abscissa, uncertainty, scan angle, or parallax factor; reject blended (`blended = true`), low-priority double detections (unpublished flag), yielding-peak transits (`TransitYieldingPeakFilter`, unpublished flag), and Calibration Faint Star observations (keep `g_class > 1` or `g_mag <= 13.3`).
2. **`TransitObmtFilter`**: Drop all observations before OBMT `34312712497959428` (29 November 2014, 23:33:20 TCB; reproduce via `obs_time_tcb > 154999999999813535`). This removes the early EPSL phase plus ~1.5 months beyond it (see [[DPACP-216_Astrometric_Binaries\|DPACP-216]] Sect. 4.1).
3. **`AstroFlagFilter` and the Epoch Flag Bug**: Accepts `aeCcdProcFlags` = `0` and `8192` (mostly AF1) across AF1-AF9. Bright stars ($G \lesssim 6$) use **gate 4**, which requires additional accepted flags `9024` and `9040` (AF1) and `832` (AF2-AF9). Due to a configuration error in the original run, those extra flags were applied to **gate 0** instead of **gate 4**, filtering out bright stars ($G \lesssim 6$) and admitting extra observations in faint gate 0 ($G \sim 11\text{-}13$). A supplementary run fixed this into `_supp` tables (`nss_two_body_orbit_supp`, `nss_acceleration_astro_supp`, `nss_multiple_orbits_supp`, `nss_resolved_pair_supp`, `nss_masses_supp`), and **astrometric solutions in `_supp` supersede the main tables** (pp. 588, 590; see [[Gaia DR4 epoch flag bug, missing bright binaries and the supp tables that supersede the main NSS tables]]).
4. **`AstroTransitSigmaClipping` and binning**: Require $\ge 5$ valid CCDs per transit before and after $3\sigma$ MAD clipping around the transit median; remove transit pairs too close in time; compute weighted mean per transit (reducing CPU time by $\sim 8\times$).

**TUWE (Transit Unit-Weight Error)**: Because NSS models do not fit chromaticity, within-transit CCD scatter can exceed formal errors. A transit unit-weight error estimated from the MAD of normalised intra-transit residuals rescales transit uncertainties whenever $\mathrm{TUWE} > 1.1$ (about **2.5%** of astrometric binaries, median inflation factor **1.15**) (p. 589; see [[TUWE, the transit unit-weight error that inflates binned along-scan uncertainties in Gaia DR4 NSS processing]]).

**Perspective acceleration**: Corrected for stars with $\varpi > 5$ mas and known RV before fitting (pp. 589-590):
$$\mu_r = \frac{\mathrm{RV}\,\varpi \times 24\pi \times \mathrm{yeardays}}{180 \times \mathrm{aum}}, \qquad \Delta w = \mu_r\, t\left(f_\varpi \varpi + f_{\mu_{\alpha^\star}}\mu_{\alpha^\star} + f_{\mu_\delta}\mu_\delta\right)$$
with $t$ in years from J2017.5.

> [!math]- Derivation: perspective acceleration shift $\Delta w$
> A star moving radially at velocity $v_r = \mathrm{RV}$ changes its distance $d(t) = d_0 + v_r t$ and therefore its parallax $\varpi(t) \approx \varpi_0 (1 - \mu_r t)$ and angular proper motion $\boldsymbol{\mu}(t) \approx \boldsymbol{\mu}_0 (1 - 2\mu_r t)$ (my step), where $\mu_r = v_r / d_0 = \mathrm{RV}\,\varpi / \mathrm{aum}$ in $\mathrm{yr}^{-1}$ (with unit conversion factors between $\mathrm{km\,s^{-1}}$, mas, au, and Julian year). Differentiating the tangential motion and projecting onto the AL scan direction adds an apparent quadratic acceleration $-2\mu_r \boldsymbol{\mu} \cdot \hat{\mathbf{s}} \cdot \frac{t^2}{2} = -\mu_r t (\mu_{\alpha^\star}\sin\psi + \mu_\delta\cos\psi) t$ plus a secular parallax drift $-\mu_r t f_\varpi \varpi$ (my step). Subtracting $\Delta w$ removes this purely geometric effect so nearby high-RV stars do not trigger false acceleration solutions.

## 11.2 Astrometric Binaries

### 11.2.1 Photocentre Orbit and DR3-to-DR4 Upgrades
For an unresolved binary with masses $M_1, M_2$ and $G$-band fluxes $F_1, F_2$, Gaia tracks the flux-weighted photocentre. Its semi-major axis $a_0$ around the barycentre is (p. 590):
$$a_0 = \left(\frac{M_2}{M_1 + M_2} - \frac{F_2}{F_1 + F_2}\right)(a_1 + a_2), \qquad a_1 M_1 = a_2 M_2.$$
It shares $P, e, i, \Omega, T_P$ with the true component orbits. For a dark companion ($F_2 = 0$), $a_0 \approx a_1$. For a twin binary ($M_2 \approx M_1$, $F_2 \approx F_1$), $a_0 \to 0$, producing a tiny astrometric wobble that mimics an exoplanet around a single star (see [[Photocentre orbit semi-major axis a0 depends on mass fraction minus flux fraction, and why stellar twins mimic planets]] and [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]]).

> [!math]- Derivation: photocentre orbit semi-major axis $a_0$
> Relative to the barycentre, $M_1 \mathbf{r}_1 + M_2 \mathbf{r}_2 = \mathbf{0}$. Writing $\mathbf{r} = \mathbf{r}_1 - \mathbf{r}_2$ gives $\mathbf{r}_1 = \frac{M_2}{M_1+M_2}\mathbf{r}$ and $\mathbf{r}_2 = -\frac{M_1}{M_1+M_2}\mathbf{r}$ (my step). The flux-weighted photocentre lies at:
> $$\mathbf{r}_0 = \frac{F_1 \mathbf{r}_1 + F_2 \mathbf{r}_2}{F_1 + F_2} = \frac{F_1 M_2 - F_2 M_1}{(M_1 + M_2)(F_1 + F_2)}\,\mathbf{r} = \left(\frac{M_2}{M_1 + M_2} - \frac{F_2}{F_1 + F_2}\right)\mathbf{r}.$$
> Taking semi-major axes yields $a_0 = (B - \beta)(a_1 + a_2)$, with mass fraction $B = M_2/(M_1+M_2)$ and flux fraction $\beta = F_2/(F_1+F_2)$.

**Main changes from DR3** (p. 591): BIC model selection replaces DR3's Occam's Razor (allowing an orbit to beat an acceleration); all-sky AGIS acceleration search; scan-angle diagnostic model (`SA_ASTRO_3PSI`, `SA_PHOTO_2PSI`); improved astrometric jitter and single-transit outlier rejection; Campbell elements published directly with full covariances instead of Thiele-Innes constants; four new VIM models (`VIML`, `VIMA2`, `VIMA4`, `VIMO`). See [[DPACP-216_Astrometric_Binaries\|DPACP-216]] for the full paper.

### 11.2.2 Input List (pp. 591-592)
DR3's `ruwe > 1.4` cut missed low-amplitude binaries and preferentially selected partially resolved blends. DR4 builds a physically grounded union of six sub-samples totalling **118 530 288 unique sources** (see [[Gaia DR4 astrometric binary input list, distance and magnitude limited samples instead of a RUWE cut]]):

| Sub-sample | Criteria | Sources |
|---|---|---:|
| Distance-limited (500 pc) | $\varpi + 2\sigma_\varpi > 2$ mas, $\varpi > 3\sigma_\varpi$, `visibility_periods_used > 12`, `astrometric_params = 95` | 56 235 757 |
| Magnitude-limited | $G < 16.5$, $F_2 > 0$, $\varpi > 0.1$ mas, `visibility_periods_used > 12`, `astrometric_params = 95` | 63 483 560 |
| AGIS Accelerations | $G < 18$, $\varpi > 0.5$ mas, $\varpi/\sigma_\varpi > 20$, 2D accel. or jerk sig. $> 3$, vis. per. $> 11$, `astrometric_sigma5d_max < 100` mas | 14 253 041 |
| Resolved accelerations | Accelerating components from resolved-pair processing | 539 348 |
| Faint distant recovery | `ruwe > 1.15`, $16.5 < G < 19$, $\varpi + 2\sigma_\varpi < 2$, `ipd_gof_harmonic_amplitude < 0.2`, `ipd_frac_multi_peak <= 1` | 1 733 501 |
| BH candidates | Müller-Horn et al. (2025/2026) MS/RGB candidates | 40 692 |

The 500 pc horizon retains low-mass-function systems ($f(\mathcal{M}) < 10^{-6}$) detectable beyond 200 pc; the all-sky acceleration list reduced the loss of genuine binaries from 7% to 2.4%.

### 11.2.3 Processing Steps and Common Cuts (pp. 592-593)
All model families are fitted independently once transit and visibility-period thresholds are met (orbital: $> 13$ transits and $\ge 13$ visibility periods). **Common validity cuts**: efficiency $> 0$; $\sigma_\varpi < \sqrt{0.5}$ mas (doc p. 593 prints $0.5$ mas; DPACP-216 App. B prints $\sqrt{0.5}$ mas, check p. 593 vs DPACP-216 p. 14) if $G < 18$; (`SA_ASTRO_3PSI < 5.2` OR `gof < 3`); `ipd_gof_harmonic_amplitude < 2`; `SA_PHOTO_2PSI < 10`; `SA_ASTRO_3PSI < 10`; `ipd_frac_multi_peak < 10`; `matchedObsWithMultiPeak < 6`; `matchedObsWithBlendedPeaks < 6`. Valid models are ranked by lowest $\mathrm{BIC} = \chi^2 + k\ln N - 2\ln L_0$ (with `JerkColour` re-evaluated on binned transits) and the winner goes to the Combiner.

### 11.2.4 Astrometric Models

#### 11.2.4.1 Scan-angle model (p. 593)
Elongated or partially resolved sources bias AL centroids and $G$ flux as a function of scan angle $\psi$. Coupled with Gaia's 63-day precession and 1-year revolution, this generates fake periodicities. The diagnostic model fits:
$$w(t) = c_0 + \Delta\alpha^\star_0\sin\psi + \Delta\delta_0\cos\psi + \varpi f_w(t) + \mu_{\alpha^\star}\Delta t\sin\psi + \mu_\delta\Delta t\cos\psi + c_3\cos 3\psi + s_3\sin 3\psi$$
$$F(t) = F_0 + c_2\cos 2\psi + s_2\sin 2\psi$$
whose vector significances are `SA_ASTRO_3PSI` and `SA_PHOTO_2PSI` (cut at $< 10$ overall, $< 5$ for $P < 1$ yr; see [[Scan-angle model test for spurious Gaia astrometric binaries, SA_ASTRO_3PSI and SA_PHOTO_2PSI]]).

#### 11.2.4.2 Acceleration solutions (`JerkColour`, pp. 594-595)
For long-period binaries whose covered arc is a parabola or cubic, AGIS fits unbinned epoch astrometry simultaneously with pseudocolour $\hat{\nu}_{\rm eff}$:
$$w(t) = w_{\rm 5p}(t) + \frac{g_{\alpha^\star}\sin\psi + g_\delta\cos\psi}{2}(\Delta t^2 - T_A^2) + \frac{\dot{g}_{\alpha^\star}\sin\psi + \dot{g}_\delta\cos\psi}{6}(\Delta t^2 - T_B^2)\Delta t + (\hat{\nu}_{\rm eff} - \nu_{\rm eff})C_w$$
with $T_A = 1.5$ yr (decorrelating acceleration from position) and $T_B = 2.0$ yr (decorrelating jerk from proper motion). Columns in `nss_acceleration_astro`: `acceleration_ra`, `acceleration_dec` ($\mathrm{mas\,yr^{-2}}$), `derivative_acceleration_ra`, `derivative_acceleration_dec` ($\mathrm{mas\,yr^{-3}}$), `pseudocolour`. Significance is $\max(s_7, s_9)$, where $s_7$ is the Mahalanobis norm of $\mathbf{g} = (g_{\alpha^\star}, g_\delta)^T$ (see [[Acceleration and jerk solutions for long-period astrometric binaries, the JerkColour model and significances s7 and s9]]):
$$s_7 = \sqrt{\mathbf{g}^T \mathbf{C}_g^{-1} \mathbf{g}} = \sqrt{\frac{g_{\alpha^\star}^2\sigma_{g_\delta}^2 + g_\delta^2\sigma_{g_{\alpha^\star}}^2 - 2g_{\alpha^\star}g_\delta\,\mathrm{cov}(g_{\alpha^\star},g_\delta)}{\sigma_{g_{\alpha^\star}}^2\sigma_{g_\delta}^2 - \mathrm{cov}^2(g_{\alpha^\star},g_\delta)}}$$
and identically for $s_9$ using $\dot{\mathbf{g}}$. Validity: `gof < 25`, $\varpi/\sigma_\varpi > 20$, significance $> 5$, DoF $\ge 20$.

#### 11.2.4.3 Orbital solutions (`Orbital` and `OrbitalPoorlyConstrained`, pp. 595-597)
Twelve parameters: 5 astrometric + 7 orbital ($P, T_P, e$ and Campbell elements $a_0, i, \Omega, \omega$), with no chromaticity term:
$$w(t) = w_{\rm 5p}(t) + \frac{a_0(1-e^2)}{1 + e\cos\nu}\Big\{\sin\psi\,[\cos(\nu+\omega)\sin\Omega + \sin(\nu+\omega)\cos\Omega\cos i] + \cos\psi\,[\cos(\nu+\omega)\cos\Omega - \sin(\nu+\omega)\sin\Omega\cos i]\Big\}.$$
Pipeline steps: pseudo-periodogram grid ($f < 0.1\,\mathrm{d}^{-1}$, so $P < 10$ d is NOT searched) solving linear Thiele-Innes $(A, B, F, G)$ -> Levenberg-Marquardt in Thiele-Innes -> reject at most 1 outlier transit -> add quadrature astrometric jitter until `gof = 0` -> final fit directly in Campbell elements with full covariance.

> [!math]- Derivation: Thiele-Innes $(A, B, F, G)$ to Campbell $(a_0, i, \Omega, \omega)$ conversion
> The Thiele-Innes constants linearise the orbital projection onto sky coordinates via $X(t) = \cos E - e$ and $Y(t) = \sqrt{1-e^2}\sin E$:
> $$A = a_0(\cos\omega\cos\Omega - \sin\omega\sin\Omega\cos i), \qquad B = a_0(\cos\omega\sin\Omega + \sin\omega\cos\Omega\cos i)$$
> $$F = a_0(-\sin\omega\cos\Omega - \cos\omega\sin\Omega\cos i), \qquad G = a_0(-\sin\omega\sin\Omega + \cos\omega\cos\Omega\cos i).$$
> To invert back to Campbell elements (my step, standard Binnendijk/Halbwachs formulas), form the sums and differences:
> $$u = \frac{A^2 + B^2 + F^2 + G^2}{2}, \qquad v = AG - BF = a_0^2\cos i$$
> whence $a_0 = \sqrt{u + \sqrt{u^2 - v^2}}$ and $\cos i = v / a_0^2$. Next:
> $$\omega + \Omega = \mathrm{atan2}(B - F,\, A + G), \qquad \omega - \Omega = \mathrm{atan2}(-B - F,\, A - G),$$
> yielding $\omega$ and $\Omega$ up to the astrometric $\pi$ node ambiguity $(\omega, \Omega) \leftrightarrow (\omega+\pi, \Omega+\pi)$ (resolved only by radial velocities). DR4 uses Thiele-Innes for the linear grid and initial LM fit, then refits directly in Campbell elements so users get clean Campbell covariances (see [[Thiele-Innes constants and Campbell elements, the conversion and why Gaia DR4 publishes Campbell elements]]).

**Degenerate cases**: Nearly circular ($e < \sigma_e$ and [$e < 0.0005$ or ($e < 0.2$ and $\sigma_\omega > 2\pi$)]) refits with $e = \omega = 0$ (reporting last eccentric $e$ with `NaN` error). Nearly face-on ($1 - \lvert\cos i\rvert < 0.02$ and $\sigma_\Omega > \pi$) refits with $i = 0$ or $\pi$ and $\Omega = 0$.

**Significance and publication cuts**: Significance is $s = a_0 / \sigma_{a_0}$; $s > 5$ gives `Orbital`, $s < 5$ gives `OrbitalPoorlyConstrained` (kept for spectroscopic combination and as a filtered "bonus" DR5 reservoir, of which a significant fraction may be noise; see [[Gaia DR4 astrometric orbital solutions, significance a0 over sigma a0 and Orbital versus OrbitalPoorlyConstrained]]). Note that $\varpi/\sigma_\varpi > 700/P^{2/3}$ via Kepler's third law and $\sigma_{a_0} \approx 1.25\,\sigma_\varpi$ enforces a period-independent cap $f(\mathcal{M}) < (s/11)^3 \lesssim 0.3\,M_\odot$ on low-significance spurious orbits (derived in [[DPACP-216_Astrometric_Binaries\|DPACP-216]]).

| Criterion | `Orbital` (pub.) | `OrbitalPoorlyConstrained` (pub.) |
|---|---|---|
| $\varpi/\sigma_\varpi$ | $> \max(7, 700/P^{2/3})$ | $> \max(15, 1500/P^{2/3})$ |
| DoF, `visibility_period_available` | $\ge 25$, $\ge 25$ | $\ge 25$, $\ge 25$ |
| $\sigma_e$ / $e$ | $\sigma_e \le 0.5$ (if NaN, $e \le 0.2$) | $\sigma_e \le 0.5$ (if NaN, $e \le 0.2$), $e \le 0.95$ |
| $\sigma_i$ | $\le \pi/2.5$ | $\le \pi$ |
| Extra | $P > 10$ d, `gof < 25`, $P < 1$ yr strict IPD/SA cuts | `gof < 6`, $P \ge 365.25$ d, $s \ge 1$, $s_{\rm alt} = a_0/(\sigma_\varpi\sqrt{\nu}) > 2$ |

#### 11.2.4.4 Variability-Induced Movers (`VIMF`, `VIML`, `VIMA2`, `VIMA4`, `VIMO`, pp. 598-604)
If one component of an unresolved binary varies in flux, the photocentre shifts along the line joining the components even without orbital motion. VIM fits run only if $\sigma_f = \sqrt{\frac{1}{N}\sum(\bar{F}/F_i - 1)^2} > 0.01$ and $\chi_F^2 > 2$ (see [[Variability-induced movers, photocentre motion from a variable component of an unresolved binary]]):
- **`VIMF`** (`nss_vim_fl`): static separation; adds $[\bar{F}/F(t) - 1](D_{\alpha^\star}\sin\psi + D_\delta\cos\psi)$ (`vim_d_ra`, `vim_d_dec`).
- **`VIML`** (`nss_vim_fl`): linear relative motion (`derivative_vim_d_ra`, `derivative_vim_d_dec`).
- **`VIMA2` / `VIMA4`** (`nss_acceleration_astro`): quadratic/cubic accelerated motion of the variable component, introducing the barycentre-coincidence flux factor $\bar{F}_{\rm cms} = \frac{1 + M_C/M_V}{M_C/M_V}\frac{F_C}{\bar{F}}$ (`flux_factor_cms_vim`), `acceleration_rho`, and variable-star offsets/PMs/jerks relative to the barycentre.
- **`VIMO`** (`nss_two_body_orbit`): full Keplerian orbit of the variable star (semi-major axis $a_V$ in `semi_major_axis`), modulating the Campbell orbit by $[1 - \bar{F}_{\rm cms}\bar{F}/F(t)]$, significance $s = \bar{F}_{\rm cms} a_V / \sigma_{\bar{F}_{\rm cms} a_V}$.

All VIM models require $G < 15$, $\sigma_\varpi < 0.1$ mas, $\varpi/\sigma_\varpi > 10$ ($\max(10, 1000/P^{2/3})$ for `VIMO`), DoF $\ge 30$, and $\lvert\bar{F}_{\rm cms} - 1\rvert > 0.1$ for `VIMA`/`VIMO` to avoid faint-star photometric noise blow-up. **Known bug**: `ref_flux_g` was not populated for `VIMO` in the archive, and other VIM models publish median flux while fitting with mean flux ([[DPACP-216_Astrometric_Binaries\|DPACP-216]] App. F).

### 11.2.5 Quality Assessment and Validation (pp. 604-613)
- The 1-year hole of DR3 is much reduced; median $\sigma_e \approx 0.1$; no orbits below $P = 10$ d.
- Below $P \approx 200$ d, scan-angle cuts leave a "frequency comb" in the period histogram (and residual spikes such as $P = 92$ d that users must remove via `astro_scanangle_ampl35_over_error <= 5` in `spurious_signals`).
- Inclinations show a geometric deficit of edge-on orbits; $T_P/P$ deviates from uniform at long, eccentric, low-significance orbits.
- GoF degrades for bright stars, peaking near **$11.5 \lesssim G \lesssim 13$** where saturation begins (Fig. 11.6).
- NSS parallaxes show no systematic bias against AGIS, and astrometric vs spectroscopic periods in combined solutions agree with zero bias (with a $\le 1\sigma$ positive Lucy-Sweeney eccentricity bias at short periods and low significance).

![gdr4 doc07 orbital quality cuts](../../../assets/images/gdr4_doc07_orbital_quality_cuts.png)
*Fig. 11.3 of the DR4 documentation, p. 605. `Orbital` solutions: parallax S/N vs period (top left, sharply truncated by $\max(7, 700/P^{2/3})$), parallax S/N vs period S/N (top right), significance vs period coloured by GoF (bottom left), and $\sigma_e$ vs period (bottom right, precision degrades beyond $\sim 2000$ d).*

![gdr4 doc07 ecc period](../../../assets/images/gdr4_doc07_ecc_period.png)
*Fig. 11.4 of the DR4 documentation, p. 606. Left: eccentricity vs period coloured by astrometric mass function (circularisation envelope clearly visible). Right: period histogram for all solutions and for $f_M > 0.3\,M_\odot$, showing the 1-yr dip, peak near 1000-2000 d, and short-period comb structure.*

![gdr4 doc07 orbital gof](../../../assets/images/gdr4_doc07_orbital_gof.png)
*Fig. 11.6 of the DR4 documentation, p. 608. Median (orange) and MAD (green) of GoF for `Orbital` solutions vs $G$ magnitude (top left, note bump near $G \sim 11.5\text{-}13$ from saturation/gates), $G_{BP}-G_{RP}$ (top right), parallax (bottom left), and HRD coloured by GoF (bottom right).*

## 11.3 Alternative Astrometric Orbit Processing (the Exoplanet Pipeline)

Dedicated to small-amplitude, low-S/N Keplerian orbits: planetary-mass companions, brown dwarfs, and near-equal-mass binaries (pp. 613-615; full details in Sahlmann et al. 2026, [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery\|DPACP-223]]; see [[Gaia DR4 exoplanet pipeline, OrbitalAlternative solutions, BIC model choice and the five filters]]).

**Input list (5 798 902 sources)**: Union of (1) all sources within 200 pc at $3\sigma$ (no $G$ limit, `parallax_over_error > 3`, 6-parameter AGIS solution, `visibility_periods_used > 14`); (2) DR3 exoplanet-pipeline sources; (3) confirmed exoplanet host stars as of September 2025. Uses the same transit-binned epoch astrometry as Sect. 11.2, **without** `tuwe` inflation.

**Models and processing**: Maximises $\ln L$ across **21 evaluated models** (including scan-angle and trend models), of which **4 are publishable**:
- `OrbitalAlternative` (`nss_two_body_orbit`): 13 params (12 orbital + non-linear `astrometric_jitter`; 9 linear, 4 non-linear).
- `OrbitalAlternativeAcceleration` (`nss_multiple_orbits`): 15 params (11 linear, 4 non-linear).
- `OrbitalAlternativeJerk` (`nss_multiple_orbits`): 17 params (13 linear, 4 non-linear).
- `OrbitalAlternativeMultiple` (`nss_multiple_orbits`, two Keplerians): 20 params (13 linear, 7 non-linear).

Steps: (1) fit single-star model and compute periodogram; only if the highest peak's FAP is below threshold are acceleration, jerk, and Keplerian models evaluated; (2) pick lowest $\mathrm{BIC} = k\ln n - 2\ln L$, with an extra penalty for two-Keplerian models.

**Five sequential offline filters** (pp. 614-615): (1) parallax significance $> 2$; (2) semi-major axis significance $> 0.5$; (3) period robust against scan-angle signals; (4) astrometric mass function $< 0.5\,M_\odot$; (5) $\Delta\mathrm{BIC} > 0$.

| `solution_type` | Main table | `_supp` table | Total (Table 11.7, p. 615) |
|---|---|---:|---:|
| `OrbitalAlternative` | 132 616 | 3 243 | **135 859** |
| `OrbitalAlternativeAcceleration` | 8 680 | 732 | **9 412** (Table 11.1 lists 9 367, check p. 586 vs p. 615) |
| `OrbitalAlternativeJerk` | 4 073 | 384 | **4 457** (Table 11.1 lists 4 418, check p. 586 vs p. 615) |
| `OrbitalAlternativeMultiple` | 1 065 | 37 | **1 102** (Table 11.1 lists 1 099, check p. 586 vs p. 615) |

Note: `OrbitalAlternative` solutions are **excluded from the Combiner** (p. 721). Validation uses inclination distributions, cross-checks with Sect. 11.2 (62% overlap within 200 pc), and period agreement with Gaia spectroscopic orbits.

## 11.4 Resolved Binaries

New in DR4: simultaneous astrometric fitting of spatially resolved pairs ($120\,\mathrm{mas} \lesssim \rho < 4''$, $G_2 \le 20$, $\varpi > 0.1$ mas; **170 697 312** input pairs recorded in `nss_multiplicity`, **22 829 105** published physical pairs) (pp. 616-648; full paper [[DPACP-299_Astrometry_of_Resolved_Pairs\|DPACP-299]]; see [[Resolved pairs in Gaia DR4, common-parallax fits and the nss_resolved_pair table]]).

### 11.4.1-11.4.3 Models, BIC Selection, and CoM Geometry Test
All models are nested subsets of a 17-parameter common-parallax AGIS expansion (with secondary parametrised differentially relative to primary): `FX` (7p, common PM), `LN` (9p, linear relative motion), `OP` (10p, independent parallaxes differing by $\ge 3\sigma$), `AC` (13p, mutual acceleration), `OA` (14p, optical + acceleration), and `JK` (17p, mutual acceleration + jerk). Unlike `nss_acceleration_astro`, `ra_primary`/`dec_primary` and `ra_diff`/`dec_diff` are evaluated at exact $\Delta t = 0$ (J2017.5) including $-\frac{1}{2}\dot{\mu}T_A^2$ so exact separations are recovered.

**Model selection**: Acceleration/jerk models require $\varpi/\sigma_\varpi \ge 20$ and $\ge 3\sigma$ acceleration/jerk significance; optical models require $\lvert\varpi_1-\varpi_2\rvert/\sqrt{\sigma_1^2+\sigma_2^2} \ge 3$. Among eligible models, all within $\Delta\mathrm{BIC} \le 10$ of $\mathrm{BIC}_{\min}$ are equivalent and the **simplest model** (fewest parameters) is published (see [[BIC model selection in Gaia DR4 NSS processing, the Delta BIC of 10 and the simplest-model rule]]).

**Centre-of-mass test (`AC`/`JK` -> `DA`/`DJ`)**: In a genuine two-body visual binary, the acceleration vectors of both components must point toward each other (angle $\approx 180^\circ$) along the separation vector (Fig. 11.17). Pairs failing this geometric test are re-categorised as `DiverseAcceleration` (`DA`, 471 765) or `DiverseJerk` (`DJ`, 473 758), flagging **945 523 candidate hierarchical triples** (4.1% of physical pairs). Post-processing removes distant optical pairs leaking into `LN` via the orbital-velocity bound $\Delta\mu \le 2\pi(M_1+M_2)^{1/2}\varpi^{3/2}\rho^{-1/2}$ at $M_1+M_2 = 100\,M_\odot$ (Fig. 11.20) and caps physical accelerations at $\lvert\dot{\mu}\rvert/\varpi \le 10\,\mathrm{au\,yr^{-2}}$.

![gdr4 doc07 resolved ac da dj](../../../assets/images/gdr4_doc07_resolved_ac_da_dj.png)
*Fig. 11.17 of the DR4 documentation, p. 625. Angle between the two component acceleration vectors (`accelerations_angle`) vs angle with the separation vector (`radius_vector_acceleration_angle`) separating `ResolvedPairAcceleration` (top/bottom left, concentrated near $180^\circ$ and $0^\circ$) from `DiverseAcceleration` (top right) and `DiverseJerk` (bottom right).*

![gdr4 doc07 resolved counts](../../../assets/images/gdr4_doc07_resolved_counts.png)
*Fig. 11.20 of the DR4 documentation, p. 629. Resolved-pair counts by model type before (purple) and after (green) post-processing. Note the huge drop in `ResolvedPairLinear` where distant chance alignments exceeding the $100\,M_\odot$ orbital-velocity bound were filtered out.*

### 11.4.7 Auxiliary Quantities and Multiplicity Chains (pp. 645-647)
Table 11.11 lists `nss_multiplicity` linked chains (124.5M isolated pairs with `number_of_pairs = 1`, 42.2M with 2, up to 7 537 in globular cluster NGC 6752). Table 11.13 defines four published auxiliary quantities:
- `curvature_relative_motion` ($\chi_{2-1}$, Eq. 11.62): curvature of the relative sky trajectory; for `DA`/`DJ`, $a_{b,i} \sim 1/\chi_i$ estimates the distance from component $i$ to its CoM with the hidden third star.
- `primary_inv_companion_mass_low_lim` ($M_{b,1}$) and `secondary_inv_companion_mass_low_lim` ($M_{b,2}$): lower mass limits on an invisible companion.
- `significance_of_additional_parameters` ($s$, Eq. 11.64) and its frequentist $F$-test equivalent $F = \frac{N-p_2}{p_2-p_1}\frac{\chi_{p_1}^2 - \chi_{p_2}^2}{\chi_{p_2}^2}$ (Eq. 11.65) across the 5 nested transitions (`FX->LN`, `LN->OP`, `LN->AC/DA`, `AC->JK`, `AC->OA`).
- `position_angle` ($\theta$, North through East).

### 11.4.8 Known Issues and Shortcomings (p. 648)
- **Known bugs**: (a) no epoch outlier flags in the public archive for `DA` and `DJ`; (b) `nss_resolved_pair_supp` misses the **274** (273 in DPACP-299) pairs with primary $G_1 < 7$, containing instead 5 666 pairs ($10 \le G \le 13$) whose solutions changed after the gate-filter fix; (c) `flags`, `astrometric_n_obs_al_secondary`, and `astrometric_n_good_obs_al_secondary` are all `NULL` in `nss_resolved_pair`.
- **Shortcomings**: no chromaticity or parallax-bias correction; `gof_with_astrometric_jitter` is not renormalised (overestimated by $\sim 3.5$ near $G \sim 11.5$, p. 623); `num_used_primary`/`secondary` used instead of `visibility_periods_used` (allowing poorly sampled loops in `JK`/`DJ`); no scan-angle, Keplerian, or VIM models; overlapping pairs (`number_of_pairs > 1`) fitted independently.

## 11.5 Spectroscopic Binaries: Single-Lined Channel (`SB1`)

### 11.5.1-11.5.3 Input and Time-Series Cleaning (pp. 649-651)
Input: all CU6 RVS stars ($G_{\rm RVS} < 14$), expanded in DR4 to include hot ($T_{\rm eff} > 8125$ K) and cool ($T_{\rm eff} < 3875$ K) stars. Cleaning rules:
- Barycentric `obs_time_rv` (relative to J2017.5), `radial_velocity`, `radial_velocity_error` from `rvs_epoch_parameters_single`; finite values only, $RV \in [-1000, 1000]\,\mathrm{km\,s^{-1}}$, $\sigma_{\rm RV} \ge 0.001\,\mathrm{km\,s^{-1}}$.
- **Excess-noise RV inflation** (wavelength zero-point fluctuations):
  $$\sigma_{\rm RV,inflated}^2 = \sigma_{\rm RV}^2 + \left[0.146\,(\mathrm{km\,s^{-1}\,mas^{-1}}) \times \texttt{excess\_noise}\,(\mathrm{mas})\right]^2.$$
- Drop CU6 outliers (RV, $G_{\rm RVS}$, `vbroad`, `ccfmax`, though `ccfmax` was overly aggressive in some cases) and deblended/reblended transits for $G_{\rm RVS} > 12$.
- **Mira bimodal gap filter**: Split RVs into 30 uniform bins; if $> 20$ consecutive bins are empty, drop the smaller group (`n_edge_observations`, `n_sucessive_empty_bins`).
- Targets with $< 10$ double-lined transits (`fraction_double_lined > 0`) are routed here using 1D RVs (`radial_velocity_single`).
- Minimum **12 cleaned RVs** required (else rejected with flag 8 or flag 9).

### 11.5.4-11.5.5 Linear Algebra, Two-Harmonic Periodogram, and FAP (pp. 651-654)
Linear algebra uses normal equations for $2\times 2$ and $4\times 4$ periodogram systems, eigenvalue decomposition + pseudo-inverse (Cardano-Ferrari for $\le 4\times 4$) with separable variables for non-linear refinement, Cholesky updates for polynomial trends, and Jacobi preconditioning.

**Periodogram**: Unlike DR3's pure-sine Lomb-Scargle (which missed eccentric orbits), DR4 fits a two-harmonic Fourier expansion $RV(t) = a_0 + a_1\cos(2\pi ft) + b_1\sin(2\pi ft) + a_2\cos(4\pi ft) + b_2\sin(4\pi ft)$ on frequencies from $1/(1.5\Delta T)$ to $4\,\mathrm{d}^{-1}$ (step $1/(100\Delta T)$), estimates approximate $(e, T_0)$ from the harmonic ratio (Eqs. 11.67-11.68):
$$e \approx \sqrt{\frac{a_2^2 + b_2^2}{a_1^2 + b_1^2}}, \qquad T_0 \approx \frac{\mathrm{atan2}(-b_1, a_1) - \mathrm{atan2}(-b_2, a_2)}{2\pi f},$$
solves Kepler's equation for $\nu(t)$, and fits the linearised Keplerian $RV(t) = \gamma + A[\cos\nu(t)+e] + B\sin\nu(t)$ ($A = K\cos\omega$, $B = -K\sin\omega$) to form the F-ratio periodogram $P(f) = \frac{\chi_0^2 - \chi^2}{\chi^2}\frac{N-5}{4}$.

**Empirical FAP and bootstrap**: Fitted to white-noise periodogram maxima sampled at real RVS dates (better than DR3 in 78% of cases; threshold **FAP = 5%**, up to 100 peaks kept; see [[Periodogram false alarm probability and bootstrap probability for Gaia DR4 spectroscopic binaries]]):
$$\mathrm{ECDF} = I_x^c(a/2, b/2), \qquad x = \frac{a\Theta}{a\Theta + b}$$
with $a = 4.2557803840$, $b = 1.0221381344\,N - 5.1081082594$, $c = \exp(10.3067558848 - 30.8890662135/N + 0.9835185721\,\Delta T/2000)$. Leave-one-out jackknife gives `bootstrap_probability`.

### 11.5.6-11.5.7 Models, Composites, Rescaling, and Filters (pp. 655-666)
Base models: **`SB1`** ($RV(t) = \gamma + K[\cos(\nu+\omega)+e\cos\omega]$, 9 starting points per peak, circular fallback + Lucy-Sweeney F-test), **`TrendSB1`** (polynomial up to degree 4, F-test at 99.865%), **`Pulsation`** (Keplerian with CU7 period fixed), and unpublished `StochasticSB1` and `ScanAngleK1`/`ScanAngleK12` ($RV = \gamma + a_1\cos\psi + b_1\sin\psi [+ a_2\cos 2\psi + b_2\sin 2\psi]$, 99.865% F-tests). After subtracting a significant premier model ($s > 5$, not `StochasticSB1`, no Flag 29), residuals are searched for a second component (`SB1`, `TrendSB1`, or `ScanAngleK1,12`), producing composite models **`SB1SB1`** (Eq. 11.86, 11 params, outer period $> P_1$), **`SB1TrendSB1`** (Eq. 11.87), **`SB1ScanAngleK1,12`**, **`TrendSB1ScanAngleK1,12`**, and **`Pulsation*`** (see [[Spectroscopic binary models in Gaia DR4, SB1, SB2, trends and composite solutions]]).

- **Flags**: Flag 20 warns that the $G$ light curve folds on the orbital period (intrinsic variability, eclipses, or ellipsoidal). Flag 29 flags $K \le 2\,\mathrm{km\,s^{-1}}$ with cool giant templates (possible oscillations).
- **Covariance rescaling**: Rescaled to `gof = 0`, which **inflates significance when the initial `gof` was negative** (recoverable from `gof` and `rv_n_good_obs_primary`, p. 664).
- **Post-processing filters (Table 11.14, p. 664)** for `SB1`: non-singular covariance; `efficiency` $\in [0.1, 1]$; `gof` $\le 10$ and $\ge -0.2\times\texttt{rv\_n\_good\_obs\_primary}$; `largest_gap_in_phase <= 0.4`; `bootstrap_probability >= 0.5`; $\gamma \in (-600, 600)\,\mathrm{km\,s^{-1}}$; $K < 350\,\mathrm{km\,s^{-1}}$; $\sigma_\omega < 2\pi$; $\sigma_{T_0} < P$; $\sigma_P < P/2$; ($K > 5\,\mathrm{km\,s^{-1}}$ OR `rv_template_teff > 5000` K OR `rv_template_logg > 3`); not in CU6 exclusion list; and
  $$\texttt{significance} \ge 3 + \frac{3}{P} + \max\!\left(\texttt{grvs\_mag} - 9 - \mathrm{floor}\!\left(\frac{\texttt{rv\_n\_good\_obs\_primary}}{50}\right),\, 0\right).$$

## 11.6 Spectroscopic Binaries: Double-Lined Channel (`SB2`)

Input: stars with $\ge 10$ double-lined transits (`rv_assumed_sb2 = true` in `all_source_rvs`), limited to $G_{\rm RVS} \le 12$ (pp. 682-693). Double-lined pairs (`radial_velocity_primary`, `radial_velocity_secondary`, errors, and `covariance_v1_v2`) come from `rvs_epoch_parameters_double` (treated as unsorted), while blended single-lined epochs are converted to equal pairs. Same excess-noise RV inflation ($0.146\,\mathrm{km\,s^{-1}\,mas^{-1}}$) applies, followed by an **orthogonal regression filter** on $RV_2$ vs $RV_1$ (`sb2_orth_corr_coeff <= -0.5` required in post-processing) to drop blended outliers.

**Fitting**: Minimises $\chi^2$ on $\lvert RV_1 - RV_2\rvert$ over $(f, e, T_0, \omega)$ from 64 starting points, then separates $K_- = \mathrm{cov}(\Phi, RV_+)/\mathrm{var}(\Phi)$, $K_1 = (K_+ + K_-)/2$, $K_2 = (K_+ - K_-)/2$, swapping components so the **primary is the more massive** ($M_2/M_1 = K_1/K_2$). Composite models include `SB2SB1` (240) and `SB2TrendSB1` (58).

**Post-processing filters (Table 11.21, p. 692)**: non-singular covariance; `efficiency` $\in [0.1, 1]$; `significance >= 5`; `largest_gap_in_phase <= 0.4`; `bootstrap_probability >= 0.5`; `sb2_orth_corr_coeff <= -0.5`; $\gamma \in (-600, 600)\,\mathrm{km\,s^{-1}}$; $K_1 < 350\,\mathrm{km\,s^{-1}}$; $\sigma_\omega < 2\pi$; $\sigma_{T_0} < P$; $\sigma_P < P/2$; **`gof <= 50`** (permissive because template mismatch underestimates RV errors); (`significance >= 50` OR `period > 5` d OR `eccentricity <= 0.1`); not in CU6 exclusion list. External recovery rate is **85% to 95%** (p. 705).

## 11.7 Eclipsing Binaries (`EclipsingBinary`)

### 11.7.1-11.7.3 Input and Asynchronous Roche Physical Model (pp. 705-709)
Input: **2 393 191** EB/ellipsoidal candidates from variability processing; **~1.6 million** processed (global ranking $\ge 0.5$, $\ge 21$ $G$ points, $\ge 3$ points per eclipse); **1 182 252** published. **New in DR4**: combined $G + G_{\rm RP}$ fits ($\ge 15$ $G_{\rm RP}$ points) when $E(BP-RP) < 0.1$ (from Lallement et al. 2019 3D map) and the fit improves, constraining both $T_{\rm eff,1}$ and $T_{\rm eff,2}$ ($G_{\rm BP}$ is not used due to reddening).

The Wilson-Devinney-like simulator models stellar surfaces as equipotentials of the asynchronous Roche potential (Eq. 11.104, p. 706):
$$P_i(x,y,z) = \frac{1}{r} + q_i\left[\frac{1}{\sqrt{d^2 - 2dx + r^2}} - \frac{x}{d^2}\right] + \frac{1}{2} d^3 f_i^2 (1+e)(q_i+1)(x^2 + y^2)$$
where $q_i = M_j/M_i$, $d$ is separation in units of periastron distance, and $f_i = \omega_i/\omega$ is set to periastron synchronisation $f^2 = (1+e)/(1-e)^3$ for eccentric orbits (Eq. 11.105, Hut 1981). Fill factors $s = r_{\rm pole}/r_{\rm crit}$ define **detached** ($s_1, s_2 < 1$), **semi-detached** (one $s = 1$), and **overcontact** ($s > 1$, forced circular & synchronous). Surfaces use a quadrilateral mesh ($N = 3000$ on the larger star, Fig. 11.73), blackbody fluxes, square-root limb darkening, gravity brightening (exponent 1 above 7700 K), and iterated mutual irradiation (third light and spots disabled in DR4; see [[Eclipsing binary model in Gaia DR4 NSS, Roche geometry, fill factors and g_rank]]).

![gdr4 doc07 eb roche mesh](../../../assets/images/gdr4_doc07_eb_roche_mesh.png)
*Fig. 11.73 of the DR4 documentation, p. 708. Roche surface meshes at two phases showing emitted flux (top) and local temperature departures from gravity brightening and mutual irradiation (bottom) for $T_{\rm eff,1} = 7000$ K ($s_1 = 1$), $T_{\rm eff,2} = 5000$ K ($s_2 = 0.98$), $q = 0.5$, $N = 3000$.*

### 11.7.4-11.7.6 Solver, `g_rank`, Filtering, and EB+SB Combination (pp. 709-716)
1. **Global optimization**: Compares the observed LC against a precomputed library of **3 023 187** synthetic LCs (55% detached, 26% semi-detached, 19% overcontact) accelerated **~150x** by a Kohonen Self-Organizing Map (14 396 clusters, search radius 2 -> ~20 000 comparisons), returning $N_{\rm LC} = 6$ circular and $N_{\rm LC} = 3$ eccentric seeds.
2. **Local optimization**: Levenberg-Marquardt fits fill factors, $(e\sin\omega, e\cos\omega)$, $i$, $T_{\rm eff,1}$ (both $T_{\rm eff}$ only for $G+G_{\rm RP}$), $q$ (only if at least one $s > 0.7$, else fixed), and $t_Z$. **Period $P$ is NOT fitted** (fixed from variability, so $\sigma_P$ is excluded from the covariance).
3. **Model selection and relabelling**: Simplest model within $\Delta\mathrm{BIC} \le 10$ wins (tie-breaker: lowest $F_2$). Components are relabelled post-fit so primary is **more luminous in $G$** ($L_2/L_1 \le 1$); check `bit_index`/`subtype` to see which temperature was fitted.
4. **Unweighted quality metric `g_rank`** (Eq. 11.106, p. 714): Because $F_2$ peaks near 1.5 with a long tail, `g_rank` $= -0.11\log_{10}(\mathrm{FVU}) - 3.45$ (higher is better, immune to underestimated photometric errors).
5. **Post-processing filters (p. 714-715)**: $F_2 \le 50$, `efficiency` $\in (0.1, 1]$, valid covariance, parameters away from boundaries, $\sigma_i \le 90^\circ$, $\sigma_\omega \le 180^\circ$.
6. **EB + SB combination**: Triggered when $\lvert P_{\rm EB} - P_{\rm SB}\rvert/P < 10^{-3}$, `sb2_orth_corr_coeff > -0.5` (for SB2), and initial combined $F_2 < 250$. Minimises $\chi^2_{\rm combined} = \chi^2_{\rm EB} + \lambda\chi^2_{\rm SB}$ with $\lambda = (\chi^{2,\mathrm{init}}_{\rm SB}/\mathrm{DoF}_{\rm SB})/(\chi^{2,\mathrm{init}}_{\rm EB}/\mathrm{DoF}_{\rm EB})$, testing component assignments (2 for SB1, 4 for SB2) because EB primary is more luminous while SB primary is more massive.

### 11.7.7 Known Issues (pp. 716-719)
- **Underestimated uncertainties**: First-order LM covariances without MCMC underestimate true errors (even after Halbwachs rescaling).
- **$i$-radii-third-light degeneracy**: Individual radii are unreliable, so only relative **radius sums** are published (`r_pole_sum`, `r_L1_point_sum`, `r_sphere_sum`). Unmodelled third light makes eclipses shallower, mimicking lower $i$.
- **Spurious eccentricities near $\omega \approx 90^\circ$ and $270^\circ$ (Fig. 11.75)**: An eccentric binary viewed along its semi-major axis has eclipses half a period apart, indistinguishable from circular in a single-band LC.

![gdr4 doc07 eb omega ecc](../../../assets/images/gdr4_doc07_eb_omega_ecc.png)
*Fig. 11.75 of the DR4 documentation, p. 718. Density map of $\omega$ vs $e$ for published `EclipsingBinary` solutions. The horizontal overdensities at $\omega \approx 90^\circ$ and $270^\circ$ are spurious eccentric fits caused by the circular-eccentric viewing degeneracy along the semi-major axis (most real EBs sit at $e = \omega = 0$).*

## 11.8 Combined Solutions and Post-Treatment

Only two instrument pairs are combined: **Astrometric + Spectroscopic** (`AstroSpectroSB1/2`, long periods) and **Eclipsing + Spectroscopic** (`EclipsingSpectroSB1/2`, short periods) (pp. 719-739; see [[Combined astrometric and spectroscopic orbits in Gaia DR4, AstroSpectroSB1 compatibility and acceptance cuts]]). `OrbitalAlternative` and `JerkColour` are NOT combined.

**Period compatibility**:
- Astro-Spectro (Eq. 11.107, p. 720): $[(P_2 \bmod P_1) < 5\sigma_{\max} \lor (P_2 \bmod P_1) < 0.1 P_1 \lor (P_2 \bmod P_1) > 0.9 P_1] \land (P_2/P_1 < 1.15)$. Non-orbital `TrendSBx` and `StochasticSBx` RVs are also tested using the astrometric orbit's period leverage!
- Eclipsing-Spectro: $\Delta P / P \le 10^{-3}$.

**Joint astrometric-spectroscopic coupling** (p. 721): Adds $RV_1(t) = \gamma + K_1[\cos(\nu+\omega_1) + e\cos\omega_1]$ to Eq. 11.9, linking $K_{1,2}$ to the true semi-major axes $a_{1,2} = \mathring{a}_{1,2}/\varpi$ (in au):
$$K_{1,2} = \frac{\kappa}{P}\frac{a_{1,2}\sin i}{\sqrt{1-e^2}}, \qquad \kappa = \frac{2\pi \times 1\,\mathrm{au}}{86400\,\mathrm{s}} \approx 10\,879\,\mathrm{km\,s^{-1}\,d\,au^{-1}}.$$

> [!math]- Derivation: the coupling constant $\kappa \approx 10\,879$ and flux-ratio recovery
> In an elliptical orbit of semi-major axis $a_1$ and period $P$, the orbital velocity semi-amplitude along the line of sight is $K_1 = \frac{2\pi a_1 \sin i}{P\sqrt{1-e^2}}$ (my step). Converting $a_1$ from au ($1.495978707\times 10^8$ km) and $P$ from days ($86\,400$ s) yields:
> $$\kappa = \frac{2\pi \times 1.495978707\times 10^8\,\mathrm{km}}{86\,400\,\mathrm{s}} = 10\,878.96\,\mathrm{km\,s^{-1}\,d\,au^{-1}} \approx 10\,879.$$
> Combining $a_0/\varpi$ from astrometry with $K_1$ and $i$ from `AstroSpectroSB1` gives $a_1$ directly, so comparing $a_0$ against $a_1$ directly constrains the flux ratio $F_2/F_1$ (and resolves the $\pi$ ambiguity on $\omega$).

**Acceptance cuts**:
- `AstroSpectroSB1` (Eq. 11.111, p. 723): $P > 10$ d, `visibility_periods_used > 25`, $F_{2,\mathrm{AS,astro}} < F_{2,\mathrm{astro}}$, $s_{a_0} > \max(s_{\mathrm{in}}, 5)$ (NOT applied to `AstroSpectroSB2`!), $s_{K_{\mathrm{AS}}} \ge 3$, $\lvert K_{\mathrm{AS}} - K_{\rm spectro}\rvert \le 5\sigma$, $\varpi/\sigma_\varpi > \max(7, 700/P^{2/3})$, $\sigma_e < 0.5$, $\sigma_i < 2\pi/5$, $\sigma_\Omega < 2\pi$, $\sigma_\omega < 2\pi$, $\sigma_{T_P} < P$, $F_{2,\mathrm{AS,astro}} < 10$, $F_{2,\mathrm{AS,spectro}} < 10$ ($50$ for SB2). `StochasticSBx` inputs add reduced $\chi^2 > 15$, RV SNR $> 2.5$, and Eq. 11.112.
- `EclipsingSpectroSBx` (Eq. 11.113, p. 724): $s_K \ge 3$, `efficiency >= 0.1`, $\lvert F_{2,\mathrm{ES}} - F_{2,\mathrm{spectro}}\rvert < 20$.

**Counts and caveats (pp. 724, 730, 738-739)**:
- **254 389** `AstroSpectroSBx` in main + **8 804** new in `_supp` (total 262 011 `AstroSpectroSB1` + 1 182 `AstroSpectroSB2`).
- **6 177** (6 178 in Table 11.1) `EclipsingSpectroSBx`, of which **560** (536 SB1 + 24 SB2) should have been rejected because spectroscopic $F_2$ used rescaled uncertainties.
- **686** `EclipsingSpectro` systems (582 SB1, 104 SB2) require a component swap (list on ESA known-issues page).
- `AstroSpectroSB2` had its semi-major axis significance filter disabled; astrometric $F_2$ for `AstroSpectroSBx` also used rescaled uncertainties; most $G < 5.5$ sources missed the main run (partially fixed by `_supp`).

![gdr4 doc07 combined ecc period](../../../assets/images/gdr4_doc07_combined_ecc_period.png)
*Fig. 11.79 of the DR4 documentation, p. 724. Period-eccentricity distribution of combined solutions: `EclipsingSpectroSBx` sit below 10 d (mostly circular), while `AstroSpectroSBx` start sharply at $P = 10$ d and reach $10^4$ d.*

![gdr4 doc07 astrospectro orb6](../../../assets/images/gdr4_doc07_astrospectro_orb6.png)
*Fig. 11.96 of the DR4 documentation, p. 735. External validation of `AstroSpectroSBx` inclination (left), semi-major axis (middle), and $\omega$ (right) against the Sixth Catalog of Orbits of Visual Binary Stars (Orb6), confirming unbiased 3D orbital orientation.*

## 11.9 NSS Masses (`nss_masses`)

### 11.9.1 Mass Functions and Table Content (pp. 739-740)
`nss_masses` combines all NSS orbits with primary mass estimates to derive $M_1$, $M_2$ (or `m2_lower`/`m2_upper`), flux ratio $F_2/F_1$, and exoplanet HRD probabilities (see [[Astrometric and spectroscopic mass functions in Gaia DR4 and how the companion mass follows]] and [[The nss_masses table in Gaia DR4, m1, m2, flux ratio, m1_ref and combination_method]]):
$$(M_1 + M_2)\left(\frac{M_2}{M_1+M_2} - \frac{F_2}{F_1+F_2}\right)^3 = \frac{(a_0/\varpi)^3}{(P/365.25)^2}$$
$$f(M) = \frac{M_2^3 \sin^3 i}{(M_1+M_2)^2} = 1.0385\times 10^{-7}\,K_1^3 (1-e^2)^{3/2} P$$
with $P$ in days, $a_0, \varpi$ in mas, and $K_1$ in $\mathrm{km\,s^{-1}}$.

> [!math]- Derivation: the spectroscopic mass function constant $1.0385\times 10^{-7}$ and small-mass limit
> From $K_1 = \frac{2\pi a_1 \sin i}{P\sqrt{1-e^2}}$ and $a_1 = \frac{M_2}{M_1+M_2} a$, cube $K_1$ and substitute Kepler's third law $a^3 = \frac{G(M_1+M_2)P^2}{4\pi^2}$ (my step):
> $$K_1^3 = \frac{8\pi^3}{P^3(1-e^2)^{3/2}}\frac{M_2^3\sin^3 i}{(M_1+M_2)^3}\frac{G(M_1+M_2)P^2}{4\pi^2} = \frac{2\pi G}{P(1-e^2)^{3/2}}\frac{M_2^3\sin^3 i}{(M_1+M_2)^2}.$$
> Rearranging gives $f(M) = \frac{P}{2\pi G M_\odot}\,K_1^3(1-e^2)^{3/2}$ in solar masses. With $G M_\odot = 1.3271244\times 10^{11}\,\mathrm{km^3\,s^{-2}}$ and $1\,\mathrm{d} = 86\,400\,\mathrm{s}$, $\frac{86\,400}{2\pi \times 1.3271244\times 10^{11}} = 1.0361\times 10^{-7}$ (doc prints $1.0385\times 10^{-7}$, standard textbook value with slightly different $G M_\odot$). In the planet/brown-dwarf limit $M_2 \ll M_1$ and $F_2 = 0$, both mass functions simplify to $M_2 \approx M_1^{2/3} f^{1/3}$ (astrometry, true mass) and $M_2\sin i \approx M_1^{2/3} f(M)^{1/3}$ (spectroscopy, minimum mass) (my step).

| `combination_method` (Table 11.24, p. 740) | Count | Output |
|---|---:|---|
| `ORBITAL_M1` | 3 548 430 | `m1`, `m2_lower`/`m2_upper` |
| `SB1_M1` | 265 031 | `m1`, `m2_lower` ($\sin i = 1$) |
| `ASTROSPECTROSB1_M1` | 240 410 | `m1`, `m2`, `fluxratio` |
| `ORBITAL_LIA_M1` | 169 884 | `m1`, `m2`, `fluxratio` |
| `ORBITAL_SB1_M1` | 83 275 | `m1`, `m2`, `fluxratio` |
| `SB2_M1` | 6 200 | `m1`, `m2` |
| `ECLIPSINGSPECTROSB1_M1` / `ECLIPSING_SB1_M1` | 5 730 / 768 | `m1`, `m2` |
| `PAIR_M1` | 1 123 | `m1`, `m2` (from resolved-pair acceleration ratio) |
| `ASTROSPECTROSB2` / `ORBITAL_SB2` | 1 117 / 631 | direct `m1`, `m2`, `fluxratio` (no $M_1$ model needed) |
| `ECLIPSINGSPECTROSB2` / `ECLIPSING_SB2` | 423 / 89 | direct `m1`, `m2` |
| `VIMO_M2` / `VIMO_M1` | 150 / 39 | `m1`, `m2` (primary or secondary variable) |

### 11.9.2-11.9.3 Primary Mass (`m1_ref`), SNR Filters, and Monte Carlo Uncertainties (pp. 740-746)
- **Primary mass sources (`m1_ref`)**: `FLAME` (`mass_flame` then `mass_flame_spec`) is default for `SB1` and `PAIR`; **`IsocLum`** (PARSEC v3.6 isochrones rescaled at $M_G > 8$ to Chevalier et al. 2023 and Mann et al. 2019, Chabrier IMF, flat SFR, `mh_gspspec` -> `mh_gspphot` -> solar metallicity, Lallement et al. 2022 3D extinction map -> `azero_gspphot`) is used whenever flux ratio is tested via $M_G = G - k_G A_0 + 5 + 5\log(\varpi/1000) + 2.5\log(1 + F_2/F_1)$ (Eq. 11.117); **`LowMass`** empirical $M_G$-mass track for $M_G > 13.647$ down to $M_G = 16.4$ ($0.05 \pm 0.025\,M_\odot$ fainter, Fig. 11.101); **`WD`** fixed $0.65 \pm 0.16\,M_\odot$ for $M_G > 8 + 3.5(G_{BP}-G_{RP})$; **`Multiple` / `MultipleLower`** uses inner-orbit total mass as outer primary.
- **Flags**: `P` (poor photometry), `M` (giant primary or `MultipleLower`), `A` (`OrbitalAlternative` used instead of `Orbital` because multiple-orbit or $3\sigma$ better jitter), `S` (low parameter SNR, e.g. `OrbitalPoorlyConstrained`).
- **SNR gates (p. 744)**: SNR$(a_0/\varpi/P^{2/3}) > 3$; SNR$(K_1 P^{1/3}\sqrt{1-e^2}) > 3$; SNR$(K_1/K_2) > 3$; inclination term $1/\sqrt{(\cos i\,\sigma_i)^2 + (\frac{1}{2}\sin i\,\sigma_i^2)^2} > 6$.
- **Uncertainties and flux-ratio stepping**: 1000 Monte Carlo draws with the full orbital covariance matrix give 16th and 84th percentiles (`lower`, `upper`) and `correlations`. For `ORBITAL_M1`, flux ratios $F_2/F_1 \in [0, 1]$ are stepped by 0.01; `fluxratio = 0` is always kept if the primary fits isochrones, so **`m2_lower` corresponds to a dark companion**. If no flux ratio fits (often triples), `fluxratio_upper IS NULL`.

![gdr4 doc07 lowmass isoclum](../../../assets/images/gdr4_doc07_lowmass_isoclum.png)
*Fig. 11.101 of the DR4 documentation, p. 743. Low-mass CMD (left, 100 pc HRD in grey) and mass-$M_G$ relation (right), showing the rescaled PARSEC `IsocLum` track (green) and empirical `LowMass` track (red) used below $M_G = 13.647$.*

### 11.9.3.1-11.9.4 Low-Mass & Exoplanet Candidate HRD Probabilities and Validation (pp. 746-750)
Because stellar twins ($a_0 \approx 0$) sit $-0.753$ mag brighter than single main-sequence stars on the HRD, `nss_masses` computes the probability that a companion has $M_2 < M_{\max}$ assuming zero companion flux (Eq. 11.118, p. 746; see [[Low-mass and exoplanet candidate HRD probabilities in Gaia DR4 nss_masses, how a planet candidate is flagged]]):
$$P(M_2 < M_{\max}) = P_0 \times \frac{P^0_{M_1}}{P^0_{M_1} + P^{\mathrm{fr}}_{M_1}}$$
where $P_0$ is the Monte Carlo probability that $M_2 < M_{\max}$ at $F_2/F_1 = 0$, $P^0_{M_1}$ is the maximum isochrone likelihood at $F_2/F_1 = 0$, and $P^{\mathrm{fr}}_{M_1}$ is the maximum likelihood across non-zero flux ratios. Setting $M_{\max} = 80\,M_J$ gives `lowmass_candidate_hrd_proba`; $M_{\max} = 20\,M_J$ gives `exoplanet_candidate_hrd_proba`.

![gdr4 doc07 exoplanet hrd](../../../assets/images/gdr4_doc07_exoplanet_hrd.png)
*Fig. 11.103 of the DR4 documentation, p. 746. HRD positions (green) of systems with `exoplanet_candidate_hrd_proba` $> 0.5$ (left), $> 0.2$ (middle), and $< 0.2$ with `m2_lower` $< 13\,M_J$ (right, sitting on the brighter twin/pre-MS sequence).*

![gdr4 doc07 exoplanet proba m2](../../../assets/images/gdr4_doc07_exoplanet_proba_m2.png)
*Fig. 11.104 of the DR4 documentation, p. 747. `exoplanet_candidate_hrd_proba` vs `m2_lower` for `lowmass_candidate_hrd_proba > 0.5`, dropping steeply near the $20\,M_J$ cutoff (red dotted line marks $13\,M_J$).*

![gdr4 doc07 m2 fluxratio0](../../../assets/images/gdr4_doc07_m2_fluxratio0.png)
*Fig. 11.106 of the DR4 documentation, p. 749. Secondary mass distribution for astrometric solutions with `fluxratio_upper = 0` (no luminous main-sequence companion allowed). The dominant peak at $0.57 \pm 0.07\,M_\odot$ is white dwarfs; the high-mass tail holds compact objects (neutron stars, black holes) plus triples and mispositioned primaries.*

**HRD probability caveats (p. 747)**: depends on metallicity; unreliable for giants (`exoplanet_candidate_hrd_proba` is `NULL` for giant primaries, though `lowmass_candidate_hrd_proba` is still populated); assumes zero companion flux (breaks for brown dwarfs around very low-mass stars); less reliable in the "fluffy" $9 < M_G < 12$ main sequence; twins can be confused with pre-main-sequence stars.

## Using it
All snippets below are **untested** and use only table and column names printed in Chapter 11 (and DPACP-216/299).

```sql
-- Untested ADQL: select high-confidence astrometric exoplanet candidates across
-- main + _supp tables, applying parallax zero-point and scan-angle hygiene
SELECT
    t.source_id,
    t.solution_type,
    t.period,
    t.semi_major_axis,
    t.eccentricity,
    t.inclination,
    t.parallax - g.tentative_parallax_bias AS plx_corr,
    m.combination_method,
    m.m1,
    m.m2_lower,
    m.m2_upper,
    m.m1_ref,
    m.exoplanet_candidate_hrd_proba,
    m.lowmass_candidate_hrd_proba,
    m.fluxratio_upper
FROM (
    SELECT * FROM gaiadr4.nss_two_body_orbit_supp
    UNION ALL
    SELECT * FROM gaiadr4.nss_two_body_orbit
    WHERE source_id NOT IN (SELECT source_id FROM gaiadr4.nss_two_body_orbit_supp)
) AS t
JOIN gaiadr4.gaia_source AS g ON t.source_id = g.source_id
JOIN gaiadr4.nss_masses AS m ON t.source_id = m.source_id
LEFT JOIN gaiadr4.spurious_signals AS s ON t.source_id = s.source_id
WHERE t.solution_type IN ('Orbital', 'OrbitalAlternative', 'AstroSpectroSB1')
  AND m.exoplanet_candidate_hrd_proba > 0.5
  AND (t.period >= 365.25 OR s.astro_scanangle_ampl35_over_error <= 5 OR s.astro_scanangle_ampl35_over_error IS NULL)
```

```python
# Untested Python: recover un-inflated SB1 significance (Sect. 11.5.7.3)
# and check astrometric vs spectroscopic mass functions
import numpy as np

# Astrometric mass function (solar masses)
plx_corr = df["parallax"] - df["tentative_parallax_bias"]
f_astro = ((df["semi_major_axis"] / plx_corr) ** 3) / ((df["period"] / 365.25) ** 2)

# Spectroscopic mass function (solar masses)
f_spectro = 1.0385e-7 * (df["semi_amplitude_primary"] ** 3) * ((1.0 - df["eccentricity"] ** 2) ** 1.5) * df["period"]
```

## Comparison with Gaia DR3
- **Baseline and volume**: 66 months vs 34 months; $> 3.68\text{M}$ main-pipeline astrometric orbits vs $\sim 165\text{k}$ in DR3 ($> 20\times$).
- **New products**: `nss_resolved_pair` (22.8M physical pairs), `nss_multiple_orbits`, `nss_multiplicity`, four new VIM models (`VIML`, `VIMA2`, `VIMA4`, `VIMO`), `G + G_RP` eclipsing binary fits, `OrbitalAlternative*` multi-companion models, and HRD exoplanet/low-mass probabilities in `nss_masses`.
- **Methodology**: Distance/magnitude/acceleration input list replaces `ruwe > 1.4`; BIC replaces Occam's Razor; Campbell elements replace Thiele-Innes; scan-angle tests relax $\varpi/\sigma_\varpi$ from $20\,000/P$ to $\max(7, 700/P^{2/3})$; two-harmonic Keplerian SB1 periodogram replaces pure-sine Lomb-Scargle; expanded RVS $T_{\rm eff}$ range.

## Complete Caveats Checklist
1. **Epoch-flag bug (`_supp` supersedes main)**: Bright stars ($G \lesssim 5.5\text{-}6$) were lost in the main run; always merge `_supp` tables (pp. 588, 590, 738).
2. **Residual scan-angle spikes**: Filter $P < 1$ yr `Orbital` solutions with `astro_scanangle_ampl35_over_error <= 5` from `spurious_signals` (p. 606, DPACP-216 p. 6).
3. **Hard $P = 10$ d floor**: Main astrometric pipeline did not search $P < 10$ d; use `OrbitalAlternative` or `nsstools` on `epoch_astrometry` (pp. 597, 604).
4. **Parallax zero-point**: Subtract `tentative_parallax_bias` from `gaia_source` before computing $a_0/\varpi$ and $f(\mathcal{M})$ (DPACP-216 p. 10).
5. **Resolved-pair bugs**: Missing `DA`/`DJ` epoch flags, 274 bright pairs ($G_1 < 7$) missing from `_supp`, three `NULL` columns, unrenormalised `gof_with_astrometric_jitter`, independent fits for `number_of_pairs > 1` (p. 648).
6. **SB1 covariance rescaling**: Rescaling to `gof = 0` inflates significance when initial `gof < 0` (p. 664).
7. **EB degeneracies**: Underestimated LM errors, $i$-radii-third-light degeneracy (only radius sums published), spurious eccentricities at $\omega \approx 90^\circ, 270^\circ$ (pp. 716-719).
8. **Combined-solution bugs**: 560 `EclipsingSpectro` failed spectroscopic $F_2$ (rescaled errors); 686 `EclipsingSpectro` need component swap (582 SB1, 104 SB2); `AstroSpectroSB2` lacked significance filter (pp. 724, 730, 738-739).
9. **`nss_masses` HRD probability limits**: Metallicity-dependent, invalid for giants, assumes zero companion flux, noisy in $9 < M_G < 12$, twin vs pre-MS confusion (p. 747).

## Thesis Angle
Chapter 11 is the blueprint for an exoplanet/astrometry thesis in Gaia DR4:
- **Sample construction**: Combine `OrbitalAlternative` (+ `OrbitalAlternativeAcceleration`/`Jerk`/`Multiple` within 200 pc) with `Orbital` and `AstroSpectroSB1` (especially beyond 200 pc, where 6 695 OASPC systems pass exoplanet cuts), always merging `_supp` tables and applying `tentative_parallax_bias` and `spurious_signals`.
- **Twin-binary vetting**: Use `exoplanet_candidate_hrd_proba` and `lowmass_candidate_hrd_proba` from `nss_masses`, cross-checking against `nss_resolved_pair` and `nss_multiplicity` to catch S-type planets in wide binaries or nearby blends within $4''$.
- **Custom refits**: Use `nsstools` on `epoch_astrometry` to recover the extra $> 1.5$ months before OBMT `34312712497959428`, explore $P < 10$ d, or combine `OrbitalAlternative` with ground-based RVs (since `OrbitalAlternative` was excluded from the DR4 Combiner).

## Points to remember
- DR4 orbits sit in `nss_two_body_orbit` (and `nss_multiple_orbits`) with Campbell elements (`semi_major_axis`, `inclination`, `pos_ascending_node`, `arg_periastron`), not DR3 Thiele-Innes constants.
- Always merge `_supp` tables: their astrometric solutions supersede the main tables after the gate-0/gate-4 epoch-flag bug.
- Pre-processing uses AF AL centroids only, $3\sigma$ MAD per-transit binning ($\ge 5$ CCDs), TUWE inflation ($> 1.1$, 2.5% of stars), and perspective acceleration ($\varpi > 5$ mas).
- Main astrometric input list has 118.5M sources (500 pc, $G < 16.5$, all-sky AGIS acceleration + recovery/BH lists) instead of `ruwe > 1.4`.
- `Orbital` requires $s = a_0/\sigma_{a_0} > 5$ and $\varpi/\sigma_\varpi > \max(7, 700/P^{2/3})$; below $s = 5$ is `OrbitalPoorlyConstrained` (bonus, potentially noise).
- Scan-angle cuts (`SA_ASTRO_3PSI`, `SA_PHOTO_2PSI`) suppress 63-day/1-yr beat artefacts; still filter $P < 1$ yr with `astro_scanangle_ampl35_over_error <= 5`.
- Exoplanet pipeline (`OrbitalAlternative*`, 5.8M sources within 200 pc) fits 21 models (4 publishable), selects by BIC, applies 5 filters ($f(\mathcal{M}) < 0.5\,M_\odot$), and is excluded from the Combiner.
- `nss_resolved_pair` is new in DR4: 22.8M physical pairs from 170.7M input pairs; `DA`/`DJ` (945 523 pairs) flag candidate hierarchical triples.
- SB1 uses a two-harmonic Keplerian periodogram (5% empirical FAP) and rescales covariances to `gof = 0`; SB2 requires $\ge 10$ double-lined transits ($G_{\rm RVS} \le 12$, `gof <= 50`).
- EBs use an asynchronous Roche mesh + Kohonen SOM (3M synthetic LCs) + LM solver, with new $G + G_{\rm RP}$ fits ($E(BP-RP) < 0.1$) and `g_rank`.
- Combined solutions cover `AstroSpectroSB1/2` (263k) and `EclipsingSpectroSB1/2` (6.2k); watch for 560 bad-RV EclipsingSpectro, 686 component swaps, and unfiltered `AstroSpectroSB2`.
- `nss_masses` gives `m2_lower` (dark companion, `fluxratio = 0`) and `exoplanet_candidate_hrd_proba` ($M_2 < 20\,M_J$) to separate planets from $-0.753$ mag stellar twins.

## Questions to check yourself
1. Why does a twin binary produce almost no photocentre motion, and how does `nss_masses` separate twins from planet hosts?
2. What is the significance of an `Orbital` solution, what threshold separates it from `OrbitalPoorlyConstrained`, and what is `s_alt`?
3. Which sub-samples replaced `ruwe > 1.4` in the DR4 astrometric binary input list?
4. Write the scan-angle model and explain which scanning-law timescales imprint spurious orbits.
5. What are $T_A$ and $T_B$ in `JerkColour`, and how does `nss_resolved_pair` treat $T_A$ differently from `nss_acceleration_astro`?
6. List the four publishable models and five offline filters of the exoplanet pipeline (`OrbitalAlternative*`).
7. How does the DR4 SB1 periodogram improve on DR3's Lomb-Scargle periodogram, and what pitfall does covariance rescaling introduce?
8. How do the `EclipsingBinary` global and local solvers work, why are only radius sums published, and why do spurious eccentricities cluster at $\omega \approx 90^\circ, 270^\circ$?
9. Write the astrometric and spectroscopic mass functions, explain why `m2_lower` corresponds to `fluxratio = 0`, and state the constant $\kappa$ linking $K_1$ to $a_1\sin i$.
10. When must you use `_supp` tables instead of the main NSS tables, and what caused the bug?
11. Which known bugs affect `EclipsingSpectroSBx` and `AstroSpectroSB2` in the Combiner?
12. Under what stellar regimes does `exoplanet_candidate_hrd_proba` fail or become unreliable?

> [!example]- Answers
> 1. $a_0 = [M_2/(M_1+M_2) - F_2/(F_1+F_2)](a_1+a_2) \to 0$ when mass and flux fractions are equal (p. 590). `nss_masses` compares the star's HRD likelihood on the single-star track ($P^0_{M_1}$) against the $-0.753$ mag brighter twin track ($P^{\rm fr}_{M_1}$) to compute $P(M_2 < 20\,M_J)$ (p. 746).
> 2. Significance is $s = a_0/\sigma_{a_0}$; $s > 5$ is `Orbital`, $s < 5$ is `OrbitalPoorlyConstrained` (p. 596). `OrbitalPoorlyConstrained` publication uses $s_{\rm alt} = a_0/(\sigma_\varpi\sqrt{\nu}) > 2$ (DPACP-216 p. 5).
> 3. Distance-limited ($< 500$ pc, 56.2M), magnitude-limited ($G < 16.5$, 63.5M), all-sky AGIS accelerations (14.3M), resolved-pair accelerations (539k), faint high-$f(\mathcal{M})$ recovery (1.73M), and Müller-Horn BH candidates (40.7k), totalling 118.5M unique sources (pp. 591-592).
> 4. $w(t) = c_0 + w_{\rm 5p}(t) + c_3\cos 3\psi + s_3\sin 3\psi$ and $F(t) = F_0 + c_2\cos 2\psi + s_2\sin 2\psi$. Beat frequencies of Gaia's 63-day precession and 1-year revolution create spurious periods (p. 593).
> 5. $T_A = 1.5$ yr and $T_B = 2.0$ yr decorrelate acceleration from position and jerk from proper motion (p. 594). `nss_acceleration_astro` publishes decoupled J2016.0/J2019.0 midpoints, whereas `nss_resolved_pair` includes $-\frac{1}{2}\dot{\mu}T_A^2$ to publish exact $\Delta t = 0$ (J2017.5) positions (DPACP-299 pp. 2-3).
> 6. Models: `OrbitalAlternative` (13p), `OrbitalAlternativeAcceleration` (15p), `OrbitalAlternativeJerk` (17p), `OrbitalAlternativeMultiple` (20p). Filters: parallax sig. $> 2$, $a_0$ sig. $> 0.5$, robust against scan-angle signals, $f(\mathcal{M}) < 0.5\,M_\odot$, $\Delta\mathrm{BIC} > 0$ (pp. 614-615).
> 7. It fits a two-harmonic Fourier series to estimate $(e, T_0)$ and evaluate a linearised Keplerian F-ratio, improving detection of eccentric orbits (pp. 651-652). Rescaling covariances to `gof = 0` inflates significance when initial `gof < 0` (p. 664).
> 8. Global: Kohonen SOM matches against 3.02M synthetic Roche LCs (~150x speedup); Local: Levenberg-Marquardt fits $e\sin\omega, e\cos\omega$ with $P$ fixed (pp. 709-713). Inclination, radii, and third light are degenerate, so only radius sums are published; viewing along the semi-major axis ($\omega = 90^\circ, 270^\circ$) gives half-period eclipse spacing identical to circular orbits (pp. 716-719).
> 9. Astrometric: $(M_1+M_2)[B-\beta]^3 = (a_0/\varpi)^3/(P/365.25)^2$; Spectroscopic: $M_2^3\sin^3 i/(M_1+M_2)^2 = 1.0385\times 10^{-7} K_1^3(1-e^2)^{3/2}P$ (p. 739). Setting $F_2 = 0$ minimises $M_2$ needed to produce $a_0$, giving `m2_lower` (p. 745). $\kappa = 2\pi\times 1\,\mathrm{au}/86400\,\mathrm{s} \approx 10\,879$ (p. 721).
> 10. Always merge `_supp` so it supersedes main tables. A configuration error applied bright-star gate-4 flag exceptions (`9024`, `9040`, `832`) to faint gate 0, dropping $G \lesssim 6$ stars and altering some $G \sim 11\text{-}13$ solutions (pp. 588, 590).
> 11. 560 `EclipsingSpectro` passed with bad spectroscopic $F_2$ (rescaled errors); 686 `EclipsingSpectro` need a component swap; `AstroSpectroSB2` had its significance filter disabled (pp. 724, 730, 738-739).
> 12. Giants (no mass-luminosity relation; `exoplanet_candidate_hrd_proba` is NULL), very low-mass stars with luminous brown-dwarf companions, the fluffy $9 < M_G < 12$ main sequence, pre-main-sequence stars (confused with twins), and poor metallicity estimates (p. 747).

## Linked References

- [[Gaia_DR4_MOC]]
- [[Gaia DR4 non-single star tables and solution types, from nss_two_body_orbit to nss_resolved_pair]]
- [[Gaia DR4 epoch flag bug, missing bright binaries and the supp tables that supersede the main NSS tables]]
- [[TUWE, the transit unit-weight error that inflates binned along-scan uncertainties in Gaia DR4 NSS processing]]
- [[Gaia DR4 astrometric binary input list, distance and magnitude limited samples instead of a RUWE cut]]
- [[Photocentre orbit semi-major axis a0 depends on mass fraction minus flux fraction, and why stellar twins mimic planets]]
- [[Scan-angle model test for spurious Gaia astrometric binaries, SA_ASTRO_3PSI and SA_PHOTO_2PSI]]
- [[Acceleration and jerk solutions for long-period astrometric binaries, the JerkColour model and significances s7 and s9]]
- [[Gaia DR4 astrometric orbital solutions, significance a0 over sigma a0 and Orbital versus OrbitalPoorlyConstrained]]
- [[Thiele-Innes constants and Campbell elements, the conversion and why Gaia DR4 publishes Campbell elements]]
- [[Variability-induced movers, photocentre motion from a variable component of an unresolved binary]]
- [[Gaia DR4 exoplanet pipeline, OrbitalAlternative solutions, BIC model choice and the five filters]]
- [[BIC model selection in Gaia DR4 NSS processing, the Delta BIC of 10 and the simplest-model rule]]
- [[Resolved pairs in Gaia DR4, common-parallax fits and the nss_resolved_pair table]]
- [[Joint astrometry of resolved pairs and hierarchical triple detection in Gaia DR4]]
- [[Periodogram false alarm probability and bootstrap probability for Gaia DR4 spectroscopic binaries]]
- [[Spectroscopic binary models in Gaia DR4, SB1, SB2, trends and composite solutions]]
- [[Eclipsing binary model in Gaia DR4 NSS, Roche geometry, fill factors and g_rank]]
- [[Combined astrometric and spectroscopic orbits in Gaia DR4, AstroSpectroSB1 compatibility and acceptance cuts]]
- [[Astrometric and spectroscopic mass functions in Gaia DR4 and how the companion mass follows]]
- [[The nss_masses table in Gaia DR4, m1, m2, flux ratio, m1_ref and combination_method]]
- [[Low-mass and exoplanet candidate HRD probabilities in Gaia DR4 nss_masses, how a planet candidate is flagged]]
- [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]]
- [[Keplerian parallax-SNR cut in Gaia DR4 astrometric binaries, how 700 over P to the two thirds caps spurious mass functions]]
- [[AGIS single-star uncertainty underestimation on Gaia DR4 non-single stars and resolved pairs]]
- Existing: [[Astrometric exoplanet detection and Gaia astrometry]], [[Gaia DR4 exoplanet candidates, why the release waited and what to expect]], [[What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging]], [[Unresolved binary flux contamination and Gaia RUWE]], [[Keplerian orbital elements, conic sections and the two-body relative and barycentric orbit]], [[Orbital inclination statistics, the mean of sin i and how close a minimum mass is to the true mass]]
- Papers: [[DPACP-216_Astrometric_Binaries]], [[DPACP-299_Astrometry_of_Resolved_Pairs]], [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery]], [[DPACP-292_The_Exoplanet_Candidate_Catalogue]], [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]], [[DPACP-225_Dormant_Black_Hole_Binaries]], DR4-DPACP-270-Single-lined-spectroscopic-binaries-and-multiple-systems.pdf
