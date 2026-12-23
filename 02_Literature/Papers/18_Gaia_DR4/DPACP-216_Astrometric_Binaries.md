---
layout: "default"
title: "DPACP-216_Astrometric_Binaries"
---
# DPACP-216 Astrometric Binaries

## Metadata
- **Authors**: F. Arenou, P. Panuzzo, N. Leclerc, J.-L. Halbwachs, S. Faes, W. Roux, U. Bastian, P. Gavras, H. Steidelmüller, S. Klioner, E. Gerlach, R. Geyer, J. Hernández, M. Ramos-Lerate, C. Babusiaux, J.-B. Delisle, B. Holl, J. Sahlmann, D. Ségransan, Y. Damerdji, N. Bauchet, G. Cassam-Chenaï, D. Teyssier, A. Barbier, D. Mohamed, A. Polidoro, and D. Pourbaix (27 authors).
- **Journal / ID**: Astronomy & Astrophysics, Gaia DR4 special issue, manuscript `output` (DPACP-216), dated 27 November 2026.
- **Status**: Proofs / submitted.
- **PDF**: DR4-DPACP-216-astrometric-binaries.pdf

> **Source check (2026-12-02, pass 2).** Read pages 1-20 in full: abstract, Sect. 1 (Introduction), Sect. 2 (2.1 Overview, 2.2 Input list, 2.3 Preprocessing, 2.4 Processing steps, 2.5 Astrometric models, 2.6 Spurious solutions), Sect. 3 (3.1 Completeness, 3.2 Statistical properties, 3.3 DR3-to-DR4 evolution, 3.4 Astrometric comparisons and 3.4.1 Parallax zero-point, 3.5 Comparison with `OrbitalAlternative`, 3.6 Comparison with SB1), Sect. 4 (4.1 Improving solutions and Cygnus X-1, 4.2 DR3-DR4-DR5 scaling, 4.3 Conclusion), and Appendices A to F (input cuts, acceptance cuts, VIMA definitions, archive parameter tables, validation figures, missing `VIMO` flux). All counts, equations, filter formulas, and table/column names come directly from the PDF. Derivations fill algebraic steps where marked "(my step)".

## Executive Summary
DPACP-216 documents the main Gaia DR4 unresolved astrometric binary pipeline, built on the 66-month baseline (nearly double DR3's 34 months) and scaling the astrometric orbit catalogue by more than a factor of 20 (pp. 1-2). Summing the main and `_supp` tables (`nss_two_body_orbit`, `nss_acceleration_astro`, `nss_vim_fl`), it delivers over **3.68 million full orbital solutions** (3 421 010 `Orbital`, 262 011 `AstroSpectroSB1`, 1 182 `AstroSpectroSB2`, 200 `VIMO`), **551 418** `OrbitalPoorlyConstrained` solutions, **3 365 820** `JerkColour` acceleration solutions, and **3 902** non-orbital VIM solutions (`VIMF`, `VIML`, `VIMA2`, `VIMA4`) (p. 7, Table 1).

Six architectural upgrades separate DR4 from DR3: replacing the `ruwe > 1.4` input filter with a statistically cleaner 118 530 288-source input list (distance, magnitude, and all-sky AGIS acceleration), switching from Occam's Razor to BIC model selection, running acceleration solutions across the full catalogue, adding scan-angle harmonic rejection (`SA_ASTRO_3PSI`, `SA_PHOTO_2PSI`) that relaxes the parallax-SNR cut from $20\,000/P$ to $\max(7, 700/P^{2/3})$, publishing Campbell elements directly with full covariances, and adding four new VIM models (`VIML`, `VIMA2`, `VIMA4`, `VIMO`) (pp. 3-6). Cross-validation against the exoplanet pipeline (`OrbitalAlternative`, [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery\|DPACP-223]]) within 200 pc shows 62% overlap and tight parameter agreement, and scaling predicts $\approx 8.6$ million astrometric orbits in Gaia DR5 (pp. 10-12).

## 1. Introduction and Scientific Context
Gaia DR3 (34 months) opened large-scale astrometric binary science with over 165 000 astrometric orbits and over 300 000 acceleration solutions (p. 2). By breaking the $\sin i$ inclination degeneracy of radial velocities, astrometric orbits yield model-independent dynamical masses, empirical mass-luminosity relations, hierarchical triple identifications, white dwarf and neutron star companions, dormant black holes (such as Gaia BH1 and BH2), and substellar/exoplanet candidates (`Gaia-ASOI-*`). With 66 months of data, DR4 expands the catalogue to over 7 million astrometric NSS solutions (more than 3 orders of magnitude larger than all ground-based orbits combined) and feeds DR4 performance verification studies of the mass-luminosity relation, dormant black holes ([[DPACP-225_Dormant_Black_Hole_Binaries\|DPACP-225]]), brown dwarfs ([[DPACP-248_Brown_Dwarfs_and_Giant_Planets\|DPACP-248]]), and exoplanets ([[DPACP-292_The_Exoplanet_Candidate_Catalogue\|DPACP-292]]) (p. 2). See [[07_Non-Single_Stars]] for the full Chapter 11 context across all NSS channels.

## 2. Detecting and Measuring Astrometric Binaries

### 2.1 Overview of the Algorithm and DR4 Upgrades
For an unresolved binary of constant luminosity, Gaia measures the motion of the flux-weighted photocentre. The photocentre follows a Keplerian ellipse around the barycentre sharing the true orbit's period $P$, eccentricity $e$, inclination $i$, longitude of ascending node $\Omega$, argument of periastron $\omega$, and periastron epoch $t_P$, with angular semi-major axis $a_0$ (p. 2, Eqs. 1-3; see [[Photocentre orbit semi-major axis a0 depends on mass fraction minus flux fraction, and why stellar twins mimic planets]]):
$$a_0 = \left(\frac{M_2}{M_1 + M_2} - \frac{F_2}{F_1 + F_2}\right)(a_1 + a_2), \qquad a_1 M_1 = a_2 M_2$$
$$f(\mathcal{M}) = \frac{(a_0/\varpi)^3}{(P/365.25)^2} = (M_1 + M_2)\left(\frac{M_2}{M_1 + M_2} - \frac{F_2}{F_1 + F_2}\right)^3$$
with $P$ in days and $a_0, \varpi$ in mas (so $a_0/\varpi$ is in au). For a dark companion ($F_2 = 0$), $a_0 \simeq a_1$ and $f(\mathcal{M}) = M_2^3 / (M_1 + M_2)^2$. For equal-mass, equal-luminosity twins ($M_2/M_1 \approx F_2/F_1 \approx 1$), $a_0 \to 0$, producing a tiny wobble that mimics an exoplanet around a single star (see [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]]).

> [!math]- Derivation: photocentre semi-major axis and astrometric mass function
> Let the primary (1, brightest) and secondary (2, faintest) lie at displacements $\mathbf{r}_1$ and $\mathbf{r}_2$ from the barycentre. Barycentric balance requires $M_1 \mathbf{r}_1 + M_2 \mathbf{r}_2 = \mathbf{0}$, so writing the relative separation vector $\mathbf{r} = \mathbf{r}_1 - \mathbf{r}_2$ (my step):
> $$\mathbf{r}_1 = \frac{M_2}{M_1 + M_2}\,\mathbf{r}, \qquad \mathbf{r}_2 = -\frac{M_1}{M_1 + M_2}\,\mathbf{r}.$$
> The flux-weighted photocentre position relative to the barycentre is (my step):
> $$\mathbf{r}_0 = \frac{F_1 \mathbf{r}_1 + F_2 \mathbf{r}_2}{F_1 + F_2} = \frac{F_1 M_2 - F_2 M_1}{(M_1 + M_2)(F_1 + F_2)}\,\mathbf{r} = \left(\frac{M_2}{M_1 + M_2} - \frac{F_2}{F_1 + F_2}\right)\mathbf{r}.$$
> Taking semi-major axes gives $a_0 = (B - \beta)(a_1 + a_2)$, where $B = M_2/(M_1+M_2)$ is the mass fraction and $\beta = F_2/(F_1+F_2)$ is the flux fraction (Eq. 1, p. 2). By Kepler's third law in solar units, $(a/\mathrm{au})^3 / (P/\mathrm{yr})^2 = M_1 + M_2$ where $a = (a_1 + a_2)/\varpi$. Substituting $a = a_0 / [\varpi(B - \beta)]$ yields (my step):
> $$\frac{(a_0/\varpi)^3}{(P/365.25)^2} = (M_1 + M_2)(B - \beta)^3 = f(\mathcal{M}).$$
> Setting $F_2 = 0$ ($\beta = 0$) recovers $f(\mathcal{M}) = M_2^3 / (M_1 + M_2)^2$.

Three model families cover different regimes: **Acceleration** ($P \gg T_4$, open parabolic/cubic arc), **Orbital** (closed or well-constrained Keplerian orbit), and **Variability-Induced Mover (VIM)** (photocentre shifts driven by flux variations of one component) (p. 2).

| Upgrade area | Gaia DR3 | Gaia DR4 (DPACP-216) |
|---|---|---|
| Input selection | `ruwe > 1.4` (biased against small $a_0$, favoured blends) | 118.5M sources: 500 pc, $G < 16.5$, all-sky AGIS acceleration + targeted lists (p. 3, App. A) |
| Model selection | Occam's Razor (least complex acceptable model) | Lowest BIC ($\chi^2 + k\ln N - 2\ln L_0$), allowing orbits to beat accelerations (p. 3) |
| Acceleration search | Restricted input list | Entire Gaia catalogue inside AGIS (p. 3) |
| Spurious mitigation | Strict $\varpi/\sigma_\varpi > 20\,000/P$ and $s > 158/\sqrt{P}$ | Scan-angle test (`SA_ASTRO_3PSI`, `SA_PHOTO_2PSI`) + IPD cuts, relaxing to $\varpi/\sigma_\varpi > \max(7, 700/P^{2/3})$ (pp. 5-6) |
| Orbital representation | Thiele-Innes constants ($A, B, F, G$) | Campbell elements ($a_0, i, \Omega, \omega$) with full covariances (pp. 3-4) |
| Robustness | No per-source outlier rejection / simpler noise | Single-transit outlier rejection + quadrature astrometric jitter (pp. 3-4) |
| VIM models | `VIMF` only (with $\varpi/\sigma_\varpi > 30$) | `VIMF`, `VIML`, `VIMA2`, `VIMA4`, `VIMO` (pp. 3, 5) |

### 2.2 Properties of the Input List (Sect. 2.2 and Appendix A)
Running a blind periodic search on 2 billion sources is too CPU-intensive, so DR4 constructs a physically motivated union of six sub-samples totalling **118 530 288 unique sources** (p. 3, p. 14, App. A; see [[Gaia DR4 astrometric binary input list, distance and magnitude limited samples instead of a RUWE cut]]). The distance limit was set at 500 pc rather than 200 pc because low-mass-function systems ($f(\mathcal{M}) < 10^{-6}$) are still detectable beyond 200 pc.

| Sub-sample | Selection criteria | Sources |
|---|---|---:|
| Distance-limited | $\varpi + 2\sigma_\varpi > 2$ mas, $\varpi > 3\sigma_\varpi$, `visibility_periods_used > 12`, `astrometric_params = 95` (6p AGIS) | 56 235 757 |
| Magnitude-limited | $G < 16.5$, GoF $F_2 > 0$, $\varpi > 0.1$ mas, `visibility_periods_used > 12`, `astrometric_params = 95` (58 403 893 unique from distance list) | 63 483 560 |
| AGIS Accelerations | $G < 18$, $\varpi > 0.5$ mas, $\varpi/\sigma_\varpi > 20$, 2D acceleration or jerk significance $> 3$, `visibility_periods_used > 11`, `astrometric_sigma5d_max < 100` mas | 14 253 041 |
| Resolved accelerations | Component accelerations found in resolved pairs | 539 348 |
| High-$f(\mathcal{M})$ recovery | `ruwe > 1.15`, $16.5 < G < 19$, $\varpi + 2\sigma_\varpi < 2$, `ipd_gof_harmonic_amplitude < 0.2`, `ipd_frac_multi_peak <= 1` | 1 733 501 |
| Black hole candidates | MS or RGB stars with potential BH companions from Müller-Horn et al. (2026) | 40 692 |
| **Total unique** | Union of the six sub-samples | **118 530 288** |

### 2.3 Preprocessing (Sect. 2.3)
Each field-of-view (FoV) transit contains up to 9 AF CCD observations measuring the along-scan (AL) local plane coordinate (LPC). CCD observations deviating by more than $3\sigma$ from the transit median AL LPC are rejected; the surviving observations are binned per transit provided at least **5 CCD observations** remain (p. 3). Because chromaticity is not fitted in the astrometric binary models, unmodelled chromatic dispersion is absorbed by multiplying CCD uncertainties by the Transit Unit-Weight Error (`tuwe`) whenever $\texttt{tuwe} > 1.1$, affecting about **2.5%** of sources (see [[TUWE, the transit unit-weight error that inflates binned along-scan uncertainties in Gaia DR4 NSS processing]]). Binned transits are then corrected for perspective acceleration.

A late-discovered epoch-flag bug omitted proper flag handling for bright stars in the main run, triggering a supplementary reprocessing whose tables carry the `_supp` suffix and **complement or supersede** the main tables (p. 3; see [[Gaia DR4 epoch flag bug, missing bright binaries and the supp tables that supersede the main NSS tables]]).

### 2.4 Processing Steps and BIC Model Selection (Sect. 2.4)
Four independent modules run on every source meeting their transit and visibility-period thresholds (visibility periods are groups of observations separated by gaps $\ge 4$ d): the scan-angle diagnostic model, acceleration (`JerkColour`), orbital (`Orbital` / `OrbitalPoorlyConstrained`), and VIM (`VIMF`, `VIML`, `VIMA2`, `VIMA4`, `VIMO`). Valid solutions are ranked by increasing Bayesian Information Criterion (p. 3; see [[BIC model selection in Gaia DR4 NSS processing, the Delta BIC of 10 and the simplest-model rule]]):
$$\mathrm{BIC} = \chi^2 + k\ln N - 2\ln L_0, \qquad \ln L_0 = -\sum_{i=1}^N \ln\sqrt{2\pi\sigma_i^2}$$
where $k$ is the number of free parameters, $N$ is the number of binned transits, and $\sigma_i$ includes the astrometric jitter. Because `JerkColour` is fitted on unbinned observations inside AGIS, its $\chi^2$ and BIC are re-evaluated on the binned transits for a fair comparison. The lowest-BIC solution goes to the combination module (to attempt combination with an RVS spectroscopic orbit); if no combination succeeds (or none is attempted, as for VIM), the astrometric post-processing filter decides publication (p. 3).

### 2.5 Astrometric Models (Sect. 2.5 and Appendices C, D)
All models use reference epoch $t_0 = \mathrm{J2017.5}$, barycentric time $t_B$ (corrected for Rømer delay) in days, $\Delta t = (t_B - t_0)/365.25$ in years, scan angle $\theta$, and AL parallax factor $f_w(t)$ (p. 4).

#### 2.5.1 Acceleration Solutions (`JerkColour`, `nss_acceleration_astro`)
Computed inside AGIS on unbinned epoch astrometry with native AGIS weighting, outlier rejection, and simultaneous pseudocolour $\hat{\nu}_{\rm eff}$ estimation (p. 4, Eqs. 4-6; see [[Acceleration and jerk solutions for long-period astrometric binaries, the JerkColour model and significances s7 and s9]]):
$$w(t) = \Delta\alpha^\star_0\sin\theta + \Delta\delta_0\cos\theta + \varpi f_w(t) + \mu_{\alpha^\star}\Delta t\sin\theta + \mu_\delta\Delta t\cos\theta + \frac{g_{\alpha^\star}\sin\theta + g_\delta\cos\theta}{2}(\Delta t^2 - T_A^2) + \frac{\dot{g}_{\alpha^\star}\sin\theta + \dot{g}_\delta\cos\theta}{6}(\Delta t^2 - T_B^2)\Delta t + (\hat{\nu}_{\rm eff} - \nu_{\rm eff}) C_w$$
with decorrelation constants $T_A = 1.5$ yr (decoupling acceleration from position) and $T_B = 2.0$ yr (decoupling jerk from proper motion). Overall significance is $\max(s_7, s_9)$, where $s_7$ is the 2D covariance-weighted norm of $(g_{\alpha^\star}, g_\delta)$ and $s_9$ is the same for $(\dot{g}_{\alpha^\star}, \dot{g}_\delta)$:
$$s_7 = \sqrt{\frac{g_{\alpha^\star}^2\sigma_{g_\delta}^2 + g_\delta^2\sigma_{g_{\alpha^\star}}^2 - 2g_{\alpha^\star}g_\delta\,\mathrm{cov}(g_{\alpha^\star}, g_\delta)}{\sigma_{g_{\alpha^\star}}^2\sigma_{g_\delta}^2 - \mathrm{cov}^2(g_{\alpha^\star}, g_\delta)}}$$
and analogously for $s_9$ with $\dot{g}_{\alpha^\star}, \dot{g}_\delta$.

#### 2.5.2 Orbital Solutions (`Orbital` and `OrbitalPoorlyConstrained`, `nss_two_body_orbit`)
Fitted in four stages (p. 4):
1. **Pseudo-periodogram**: linear least-squares fit of $\Delta\alpha^\star_0, \Delta\delta_0, \varpi, \mu_{\alpha^\star}, \mu_\delta$ and Thiele-Innes parameters $(A, B, F, G)$ over a grid of frequencies $f < 0.1\,\mathrm{d}^{-1}$ ($P > 10$ d; shorter periods are NOT searched), eccentricities, and periastron times; pick minimum $\chi^2$.
2. **Thiele-Innes refinement**: Levenberg-Marquardt non-linear fit in Thiele-Innes representation.
3. **Outlier and jitter**: reject at most one outlier transit per source, then compute and add astrometric jitter in quadrature to transit uncertainties.
4. **Campbell fit**: final fit directly in Campbell elements $(a_0, i, \Omega, \omega)$ with full covariance matrix (no chromaticity term; p. 4, Eq. 7; see [[Thiele-Innes constants and Campbell elements, the conversion and why Gaia DR4 publishes Campbell elements]]):
$$w(t) = w_{\rm 5p}(t) + \frac{a_0(1-e^2)}{1 + e\cos\nu(t_B)}\Big\{\sin\theta\,[\cos(\nu+\omega)\sin\Omega + \sin(\nu+\omega)\cos\Omega\cos i] + \cos\theta\,[\cos(\nu+\omega)\cos\Omega - \sin(\nu+\omega)\sin\Omega\cos i]\Big\}.$$

**Degenerate edge cases** (p. 4):
- **Nearly circular**: if $e < \sigma_e$ and ($e < 0.0005$ or [$e < 0.2$ and $\sigma_\omega > 2\pi$]), refit fixing $e = \omega = 0$. The table still reports the last Campbell eccentric $e$ with `NaN` uncertainty.
- **Nearly face-on**: if $1 - \lvert\cos i\rvert < 0.02$ and $\sigma_\Omega > \pi$, refit fixing $i = 0$ and $\Omega = 0$. The table reports the last Campbell $i$ with `NaN` uncertainty.
- **Both circular and face-on**: treated as circular only, which can inflate $\sigma_\Omega$ and $\sigma_{t_P}$.

**Significance and solution classes** (pp. 4-5; see [[Gaia DR4 astrometric orbital solutions, significance a0 over sigma a0 and Orbital versus OrbitalPoorlyConstrained]]):
- Nominal significance $s = a_0 / \sigma_{a_0}$. Solutions with $s > 5$ are `Orbital`; those with $s < 5$ are `OrbitalPoorlyConstrained`.
- `OrbitalPoorlyConstrained` solutions are retained both for spectroscopic combination and as a filtered "bonus" reservoir of long-period orbits for DR5, using the alternative significance $s_{\rm alt} = a_0 / (\sigma_\varpi \sqrt{\nu}) > 2$ (where $\nu$ is degrees of freedom, so $\sigma_\varpi\sqrt{\nu}$ approximates the per-epoch precision).

#### 2.5.3 Variability-Induced Movers (`VIMF`, `VIML`, `VIMA2`, `VIMA4`, `VIMO`)
Triggered only when photometric variability passes $\sigma_f > 0.01$ and $\chi_F^2 > 2$ (p. 5, Eqs. 8-9; see [[Variability-induced movers, photocentre motion from a variable component of an unresolved binary]]):
$$\sigma_f = \sqrt{\frac{1}{N}\sum_{i=1}^N \left(\frac{\bar{F}}{F_i} - 1\right)^2}, \qquad \chi_F^2 = \sum_{i=1}^N \left(\frac{F_i}{\sigma_{F_i}}\right)^2 - \frac{1}{N}\left(\sum_{i=1}^N \frac{F_i}{\sigma_{F_i}}\right)^2$$
where $\bar{F}$ is the mean $G$-band flux.
- **`VIMF`** (`nss_vim_fl`, Eq. 10): static separation. Adds $[\bar{F}/F(t) - 1](D_{\alpha^\star}\sin\theta + D_\delta\cos\theta)$, where $(D_{\alpha^\star}, D_\delta)$ is the variable star's offset from the photocentre at $F(t) = \bar{F}$.
- **`VIML`** (`nss_vim_fl`): linear relative motion, replacing $D_{\alpha^\star}, D_\delta$ with $D_{\alpha^\star} + \dot{D}_{\alpha^\star}\Delta t$ and $D_\delta + \dot{D}_\delta\Delta t$; significance from $(\dot{D}_{\alpha^\star}, \dot{D}_\delta)$.
- **`VIMA2` / `VIMA4`** (`nss_acceleration_astro`, Eq. 11 and App. C Eqs. C.1-C.7, pp. 5, 14-15): quadratic (`VIMA2`) and cubic (`VIMA4`) accelerated motion of the variable component, introducing the dimensionless barycentre-coincidence flux factor:
$$\bar{F}_{\rm cms} = \frac{1 + M_C/M_V}{M_C/M_V}\,\frac{F_C}{\bar{F}}$$
where $M_C, F_C$ are mass and flux of the constant component and $M_V$ is mass of the variable component. `VIMA2` adds an acceleration coefficient $\rho_g$ (`acceleration_rho`, $\mathrm{yr}^{-2}$) and `VIMA4` adds variable-star jerk $(\dot{g}_{\alpha^\star}, \dot{g}_\delta)$ (`derivative_acceleration_ra_var`, `derivative_acceleration_dec_var`).
- **`VIMO`** (`nss_two_body_orbit`, Eqs. 12-13, p. 5): full Keplerian orbit of the variable star with semi-major axis $a_V$, modulating the Campbell orbital term by $[1 - \bar{F}_{\rm cms}\bar{F}/F(t)]$; significance $s = \bar{F}_{\rm cms} a_V / \sigma_{\bar{F}_{\rm cms} a_V}$.

### 2.6 Spurious Solutions and Acceptance Criteria (Sect. 2.6 and Appendix B)
Partially resolved binaries produce elongated images whose centroid $w(t)$ and $G$ flux depend on the scan angle $\theta$. Coupled with Gaia's 63-day precession and 1-year revolution, this creates fake orbital periods at beat frequencies (pp. 5-6). DR4 fights this with IPD cuts and a dedicated scan-angle model (p. 6, Eqs. 14-15; see [[Scan-angle model test for spurious Gaia astrometric binaries, SA_ASTRO_3PSI and SA_PHOTO_2PSI]]):
$$w(t) = c_0 + w_{\rm 5p}(t) + c_{w,3}\cos(3\theta) + s_{w,3}\sin(3\theta), \qquad F(t) = F_0 + c_{F,2}\cos(2\theta) + s_{F,2}\sin(2\theta)$$
whose vector significances are `SA_ASTRO_3PSI` and `SA_PHOTO_2PSI`.

> [!math]- Derivation: why $\varpi/\sigma_\varpi > 700/P^{2/3}$ sets a period-independent mass-function ceiling
> From empirical performance for periods shorter than the mission baseline, $\sigma_{a_0} \approx 1.25\,\sigma_\varpi$ (p. 6). Using the astrometric mass function $f(\mathcal{M}) = (a_0/\varpi)^3 / (P/365.25)^2$, solve for $a_0$ (my step):
> $$a_0 = \varpi \left(\frac{P}{365.25}\right)^{2/3} f(\mathcal{M})^{1/3}.$$
> Dividing by $\sigma_{a_0} \approx 1.25\,\sigma_\varpi$ gives the orbital significance scaling (p. 6):
> $$s = \frac{a_0}{\sigma_{a_0}} \approx \frac{1}{1.25}\left(\frac{\varpi}{\sigma_\varpi}\right)\left(\frac{P}{365.25}\right)^{2/3} f(\mathcal{M})^{1/3}.$$
> Imposing the DR4 cut $\varpi/\sigma_\varpi > 700\,P^{-2/3}$ implies (my step):
> $$s > \frac{700}{1.25 \times 365.25^{2/3}}\,f(\mathcal{M})^{1/3} \approx 11.0\,f(\mathcal{M})^{1/3} \implies f(\mathcal{M}) < \left(\frac{s}{k}\right)^3, \quad k \approx 11\,M_\odot^{-1/3}.$$
> For low-significance spurious orbits near $s \approx 5\text{-}7$, this caps $f(\mathcal{M}) \lesssim (7/11)^3 \approx 0.26 \lesssim 0.3\,M_\odot$ independently of period (p. 6), rejecting fake black holes while preserving high-significance genuine compact objects and short-period main-sequence binaries.

Even after `SA_ASTRO_3PSI` filtering, higher-order scan-angle harmonics leave residual vertical spikes in $f(\mathcal{M})$ vs $P$, notably at **$P = 92$ days** (Fig. 1). Users are explicitly instructed to exclude $P < 1$ yr solutions with `astro_scanangle_ampl35_over_error > 5` from the `spurious_signals` table (p. 6). For VIM models, photometric uncertainty introduces an extra model error $\sigma_{\rm mod}$ that blows up at low flux SNR and large separations, forcing a hard cut $G < 15$ and $\lvert\bar{F}_{\rm cms} - 1\rvert > 0.1$ (p. 6).

![gdr4 p216 fm vs period scanangle](../../../assets/images/gdr4_p216_fm_vs_period_scanangle.png)
*Fig. 1 of DPACP-216, p. 6. Astrometric mass function $f(\mathcal{M})$ (parallax zero-point corrected) vs. period ($P < 500$ d) for published `Orbital` solutions, coloured by `astro_scanangle_ampl35_over_error`. Red vertical bands (especially at $P = 92$ d) trace residual scan-angle spurious orbits; Gaia BH1 is marked by the star.*

#### Complete Acceptance and Publication Cuts (Appendix B, p. 14)

| Model / Stage | Execution thresholds | Acceptance / Publication criteria |
|---|---|---|
| **Common (all models)** | - | Efficiency $> 0$; $\sigma_\varpi < \sqrt{0.5}$ mas if $G < 18$; (`SA_ASTRO_3PSI < 5.2` OR `gof < 3`); `ipd_gof_harmonic_amplitude < 2`; `SA_PHOTO_2PSI < 10`; `SA_ASTRO_3PSI < 10`; `ipd_frac_multi_peak < 10`; `matchedObsWithMultiPeak < 6`; `matchedObsWithBlendedPeaks < 6` |
| **`JerkColour`** | Transits $> 11$ | `gof < 25`, $\varpi/\sigma_\varpi > 20$, significance $> 5$, DoF $\ge 20$ |
| **Orbital (general)** | Transits $> 13$, vis. per. $\ge 13$ | $\varpi/\sigma_\varpi > \max(5, 500/P^{2/3})$, `gof < 25`, $P > 10$ d, DoF $\ge 20$; if $P < 1$ yr: `ipd_gof_harmonic_amplitude < 0.5`, `SA_PHOTO_2PSI < 5`, `SA_ASTRO_3PSI < 5`, `ipd_frac_multi_peak = 0`, `matchedObsWithMultiPeak = 0`, `matchedObsWithBlendedPeaks = 0` |
| **`Orbital` (pub.)** | - | $\varpi/\sigma_\varpi > \max(7, 700/P^{2/3})$, DoF $\ge 25$, `visibility_period_available >= 25`, $\sigma_e \le 0.5$ (if NaN, $e \le 0.2$), $\sigma_i \le \pi/2.5$ |
| **`OrbitalPoorlyConstrained` (pub.)** | - | $\varpi/\sigma_\varpi > \max(15, 1500/P^{2/3})$, DoF $\ge 25$, `visibility_period_available >= 25`, $\sigma_e \le 0.5$ (if NaN, $e \le 0.2$), $e \le 0.95$, $\sigma_i \le \pi$, `gof < 6`, $P \ge 365.25$ d, significance $\ge 1$, $s_{\rm alt} = a_0/(\sigma_\varpi\sqrt{\nu}) > 2$ |
| **`VIMF`** | Transits $> 8$, vis. per. $\ge 8$ | `gof < 25`, $\varpi/\sigma_\varpi > 10$, $\sigma_\varpi < 0.1$ mas, sig. $> 5$, DoF $\ge 30$, $G < 15$, $\sigma_f > 0.08$ |
| **`VIML`** | Transits $> 11$, vis. per. $\ge 11$ | Same as `VIMF` except $\sigma_f > 0.05$ and $\sqrt{\sigma_{\Delta\alpha^\star_{V\lvert B}}^2 + \sigma_{\Delta\delta_{V\rvert B}}^2} < 1.0$ mas |
| **`VIMA2` / `VIMA4`** | Transits $> 12/14$, vis. per. $\ge 12/14$ | `gof < 25`, $\varpi/\sigma_\varpi > 10$, sig. $> 5$, $\sigma_\varpi < 0.1$ mas, DoF $\ge 30$, $G < 15$, $\sigma_f > 0.05$, $\bar{F}_{\rm cms}/\sigma_{\bar{F}_{\rm cms}} > 3$, $\lvert\rho_g/\sigma_{\rho_g}\rvert > 3$, norm$(\Delta\alpha^\star_{V\lvert B},\Delta\delta_{V\rvert B})$ SNR $> 3$, $\lvert\bar{F}_{\rm cms}-1\rvert > 0.1$, $\lvert\bar{F}_{\rm cms}-1\rvert > 5\sigma_{\bar{F}_{\rm cms}}$; `VIMA4` adds norm$(\dot{g}_{\alpha^\star},\dot{g}_\delta)$ SNR $> 3$ |
| **`VIMO`** | Transits $> 14$, vis. per. $\ge 14$ | $G < 15$, $\sigma_f > 0.05$, $\varpi/\sigma_\varpi > \max(10, 1000/P^{2/3})$, `gof < 25`, $P > 10$ d, sig. $> 5$, $\sigma_\varpi < 0.1$ mas, $\bar{F}_{\rm cms}/\sigma > 10$, $a_V/\sigma_{a_V} > 5$, $\lvert\bar{F}_{\rm cms}-1\rvert > 0.1$ and $> 5\sigma$, DoF $\ge 30$, $\sigma_i < \pi$, $\sigma_\Omega < \pi$, $\sigma_\omega < 2\pi$, plus $P < 1$ yr short-period cuts |

## 3. Analysis and Validation of the Solutions

### 3.1 Published Counts and Completeness (Sect. 3.1, Table 1)
Summing main and `_supp` archive tables (p. 7, Table 1):

| `solution_type` | Archive table | Count |
|---|---|---:|
| `Orbital` | `nss_two_body_orbit` + `_supp` | 3 421 010 |
| `AstroSpectroSB1` | `nss_two_body_orbit` + `_supp` | 262 011 |
| `AstroSpectroSB2` | `nss_two_body_orbit` + `_supp` | 1 182 |
| `OrbitalPoorlyConstrained` | `nss_two_body_orbit` + `_supp` | 551 418 |
| `VIMO` | `nss_two_body_orbit` | 200 |
| `JerkColour` | `nss_acceleration_astro` + `_supp` | 3 365 820 |
| `VIMA2` | `nss_acceleration_astro` + `_supp` | 38 |
| `VIMA4` | `nss_acceleration_astro` + `_supp` | 89 |
| `VIMF` | `nss_vim_fl` | 2 841 |
| `VIML` | `nss_vim_fl` | 934 |

Of the `Orbital`, `AstroSpectroSB1`, and `OrbitalPoorlyConstrained` sources, **6 695** pass exoplanet-candidate cuts in `nss_masses` (`exoplanet_candidate_hrd_proba > 0.1` OR (`m2_lower < 0.03` AND `lowmass_candidate_hrd_proba > 0.5`) OR `m2_upper < 0.03`) (p. 10, footnote 1).

Even with the cleaner input list, completeness varies strongly across the sky: crowding and extinction suppress detections in the Galactic plane and Galactic centre, while higher transit counts at high ecliptic latitudes boost the detection rate (Fig. 3, pp. 6-8). Acceleration solutions were truncated at $\varpi = 0.5$ mas ($\approx 2$ kpc) even though Gaia could detect them farther away. Any population study of binary rates or period distributions must model both the sky density factor and the parallax-SNR/significance truncations (Fig. 4, p. 8).

![gdr4 p216 sky density factor](../../../assets/images/gdr4_p216_sky_density_factor.png)
*Fig. 3 of DPACP-216, p. 8. Sky density factor (HEALPix level 6, Galactic coordinates, $d < 500$ pc, normalised by the all-sky median) for `JerkColour` (left), `Orbital` (middle), and `OrbitalPoorlyConstrained` (right). Crowding in the Galactic plane and Magellanic Clouds causes strong deficits (blue), while high ecliptic latitudes show excesses (red).*

### 3.2 Statistical Properties of Orbital Parameters (Sect. 3.2)
Parameters expected to be uniform ($\Omega, \omega, t_P$) are uniform except at the longest periods (where partial coverage produces an excess of high $e$ and of $t_P, \omega$ near 0) (p. 7). The inclination distribution shows a clear **deficit of edge-on orbits** (and a smaller deficit of face-on orbits) relative to an isotropic $\sin i$ distribution; because DR4 fits Campbell elements directly, this confirms that the bias comes from Gaia's 1D observation geometry rather than Thiele-Innes parametrisation (contradicting Makarov 2025).

Testing physical plausibility on 503 204 `Orbital` + `AstroSpectroSB1` systems within 500 pc ($\varpi/\sigma_\varpi > 10$ with valid $T_{\rm eff}, \log g$) shows the period-eccentricity envelope and normalised periastron distance $r_p / R_\star = a(1-e)/R_\star$ cleanly respecting the Roche-lobe overflow boundary (Fig. 5, pp. 7-8). For `JerkColour`, $(g_{\alpha^\star}, g_\delta)$ show zero correlation with $(\mu_{\alpha^\star}, \mu_\delta)$ and no parallax bias vs `ruwe` or $G$ down to $G = 18$ (pp. 7-8).

![gdr4 p216 period ecc](../../../assets/images/gdr4_p216_period_ecc.png)
*Fig. 5 of DPACP-216, p. 8. Period-eccentricity diagram (left) and eccentricity vs. normalised periastron distance $r_p/R_\star$ (right) for 503 204 `Orbital` + `AstroSpectroSB1` binaries within 500 pc. Note the sharp $P = 10$ d search floor and adherence to the Roche-lobe overflow envelope.*

### 3.3 Astrometric Binaries from Gaia DR3 to Gaia DR4 (Sect. 3.3)
- **DR3 accelerations graduated to DR4 orbits**: **92%** of DR3 `Acceleration9` (84 293 / 91 268, mean $P = 1\,288$ d) and **67%** of DR3 `Acceleration7` (166 647 / 246 947, mean $P = 1\,705$ d) became `Orbital` or `AstroSpectroSB1` in DR4 (p. 8).
- **Unconfirmed DR3 orbits**: ~**11 000** (~**6.5%**) of DR3 orbits were not confirmed in DR4 (out of 158 000 in common). Missing DR3 orbits preferentially had $P < 1$ yr, poor GoF, large parallax, and large $a_0$ (spurious 34-month fits confusing parallax or scan-angle signals with an orbit), though some genuine systems were also removed by the stricter short-period cuts (e.g., neutron star candidate Gaia DR4 `2995961897685517312` from El-Badry et al. 2024a was cut by `SA_ASTRO_3PSI > 5`) (p. 8).
- **Common orbits (Fig. 7)**: Parameters and uncertainties agree well (apart from the global DR3-DR4 parallax zero-point shift and long-period truncation in DR3). Smaller DR4 uncertainties yield more low-$e$ and low-$\sin i$ solutions (pp. 8-9).
- **Refuted DR3 compact-object mimics**: Among the 9 `Orbital` + 2 `AstroSpectroSB1` DR3 high-mass-function candidates discarded by RV follow-up in Simon et al. (2026), 5 `Orbital` + 2 `AstroSpectroSB1` remain in DR4; all now have `m2_upper < 1.8` $M_\odot$ in `nss_masses` (one is an SB2, one a triple with a 20 d inner period, and five changed period substantially) (p. 9).

![gdr4 p216 dr3 vs dr4](../../../assets/images/gdr4_p216_dr3_vs_dr4.png)
*Fig. 7 of DPACP-216, p. 9. Common `Orbital` + `AstroSpectroSB1` solutions between DR3 (yellow) and DR4 (blue) for eccentricity (top) and inclination (bottom). Left: histograms (dashed curve shows isotropic $\sin i$, revealing the edge-on deficit). Middle: DR3 vs DR4. Right: normalised differences vs mean period (red = running median near 0; blue = Gaussian MAD near 1).*

### 3.4 Astrometric Comparisons with AGIS and Parallax Zero-Point (Sect. 3.4)
Comparing NSS (`Orbital` + `AstroSpectroSB1`) parallaxes and proper motions against single-star AGIS (`all_source_astrometry`) requires accounting for the correlation $\rho$ between the two fits on the same epoch data (p. 9).

> [!math]- Derivation: estimating the AGIS-NSS correlation $\rho$ from small-orbit pairs
> For $\Delta = \varpi_{\rm NSS} - \varpi_{\rm AGIS}$, the exact variance is $\sigma_\Delta^2 = \sigma_{\rm NSS}^2 + \sigma_{\rm AGIS}^2 - 2\rho\,\sigma_{\rm NSS}\sigma_{\rm AGIS}$. Defining the naively normalised difference $d = \Delta / \sqrt{\sigma_{\rm NSS}^2 + \sigma_{\rm AGIS}^2}$:
> $$\mathrm{Var}(d) = \frac{\sigma_{\rm NSS}^2 + \sigma_{\rm AGIS}^2 - 2\rho\,\sigma_{\rm NSS}\sigma_{\rm AGIS}}{\sigma_{\rm NSS}^2 + \sigma_{\rm AGIS}^2} = 1 - \frac{2\rho\,\sigma_{\rm NSS}\sigma_{\rm AGIS}}{\sigma_{\rm NSS}^2 + \sigma_{\rm AGIS}^2}.$$
> Assuming unbiased uncertainties for tiny orbits ($a_0 < 0.05$ mas, 2 515 sources) and $\sigma_{\rm NSS} \approx \sigma_{\rm AGIS}$, solving for $\rho$ gives (p. 9):
> $$\rho \approx \frac{\sigma_{\rm NSS}^2 + \sigma_{\rm AGIS}^2}{2\sigma_{\rm NSS}\sigma_{\rm AGIS}}\left(1 - \mathrm{MAD}^2(d)\right) \approx 1 - \mathrm{MAD}^2(d),$$
> yielding average correlations $\rho \approx 0.51$ ($\varpi$), $0.21$ ($\mu_{\alpha^\star}$), and $0.41$ ($\mu_\delta$).

After accounting for $\rho$, the running MAD of $\Delta / \sigma_\Delta$ rises strongly with brightness, RUWE, and $a_0$ (Fig. E.1, Fig. E.2): **AGIS single-star uncertainties underestimate true errors on NSS stars by a factor of $\sim 3$ for bright stars and $> 5$ on proper motions at long periods**, because AGIS jointly solves for weighting and excess noise (p. 9). Therefore, AGIS formal uncertainties in `all_source_astrometry` cannot be compared at face value to NSS uncertainties. Median NSS-minus-AGIS parallax differences remain at the $\mu$as level (except near $P \approx 1$ yr where AGIS absorbs orbital motion into parallax), and depend only weakly on pseudocolour, confirming that omitting chromaticity in NSS caused no systematic bias.

![gdr4 p216 nss vs agis](../../../assets/images/gdr4_p216_nss_vs_agis.png)
*Fig. E.1 of DPACP-216, p. 17. NSS (`Orbital` + `AstroSpectroSB1`) minus AGIS differences vs $G$ (top), pseudocolour (middle), and RUWE (bottom). Left: median $\Delta\varpi$ ($\mu$as level). Middle/Right: correlation-scaled $\Delta\varpi/\sigma(\Delta)$ and $\Delta\mu_{\alpha^\star}/\sigma(\Delta)$ coloured by significance; blue running MAD climbs to $\sim 3$ for bright/high-RUWE stars and $> 5$ in proper motion, proving AGIS error underestimation.*

**Parallax zero-point (Sect. 3.4.1)**: The single-star calibrated parallax bias (`tentative_parallax_bias` in `gaia_source`, Lindegren et al. 2026) resides in the epoch astrometry and applies unchanged to unresolved astrometric binaries (reducing systematics by nearly an order of magnitude). It **must** be subtracted before computing $a_0/\varpi$ and $f(\mathcal{M})$, especially for distant compact objects (p. 10). Note that for partially resolved binaries, colour errors can affect the bias.

### 3.5 Comparison with the Alternative Astrometric Pipeline (`OrbitalAlternative`, Sect. 3.5)
Comparing OASPC (`Orbital` + `AstroSpectroSB1` + `OrbitalPoorlyConstrained`) against `OrbitalAlternative` ([[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery\|DPACP-223]]) within 200 pc covers **200 320 solutions for 123 729 unique sources**: **75%** have OASPC, **87%** have `OrbitalAlternative`, and **62%** have both (p. 10). Notably, out of **9 665** `OrbitalPoorlyConstrained` solutions within 200 pc, **6 576** (68%) also received an `OrbitalAlternative` solution, validating their retention.

Key pipeline differences: `OrbitalAlternative` uses the same transit-binned data without `tuwe`, searches $P < 10$ d, uses lower parallax-SNR and significance thresholds, and tests multi-companion models (orbit + acceleration/jerk or two Keplerians). Parameters for common solutions (Figs. E.3-E.5) agree closely, with two notable details (pp. 10-11):
1. Short-period ($P < 10$ d) systems missed by OASPC can receive an aliased period in OASPC.
2. About **300** nearly circular O/PC orbits were wrongly beaten by `JerkColour` because BIC was computed with the pre-circularised non-zero eccentricity (**circular BIC bug**).
3. Both pipelines exhibit the same edge-on and face-on inclination deficit, proving it is geometric rather than algorithmic.

![gdr4 p216 oaspc vs alter](../../../assets/images/gdr4_p216_oaspc_vs_alter.png)
*Fig. 8 of DPACP-216, p. 10. Proportions of OASPC-only (blue), `OrbitalAlternative`-only (yellow), and common (grey) solutions within 200 pc vs. significance, period, $a_0$, and mass function. `OrbitalAlternative` dominates at low significance, small $a_0$, and $P < 10$ d.*

### 3.6 Comparison with Spectroscopic Solutions (`SB1`, Sect. 3.6)
Using the unpublished standalone `Orbital` and `SB1` inputs that merged into `AstroSpectroSB1` (resolving the $\pi$ ambiguity on $\omega$ via SB1), Fig. E.6 shows zero median bias and unit normalised dispersion on $P$, $\omega$, and $t_P$, validating both pipelines' formal uncertainties (p. 11). Eccentricity shows a positive **Lucy-Sweeney bias** (up to $1\sigma$) for low-significance, large-$\sigma_e$ orbits at short periods in astrometry and at long periods in spectroscopy (Fig. 9, p. 12).

## 4. Discussion, `nsstools`, and Gaia DR5 Forecast

### 4.1 Improving Solutions and Cygnus X-1 Demo (`nsstools`, Sect. 4.1)
Post-production validation identified four immediate improvements users or DR5 can apply (p. 11):
1. Start epoch astrometry at `JD = 2456941.621854619` (right after the 4th decontamination/refocus) instead of `JD = 2456991.4814814813`, gaining **> 1.5 months** of extra baseline.
2. Extend the period search below $P = 10$ d.
3. Add dedicated models for simultaneously circular + face-on and edge-on orbits.
4. Apply higher-order scan-angle filtering (`spurious_signals`) or bootstrap vetting.

ESA provides `nsstools` (`https://www.cosmos.esa.int/web/gaia/dr4-nss-tools`) to refit `epoch_astrometry`. Demonstrating on **Cygnus X-1** (`Gaia DR4 2059383668236814720`, absent from DR4 NSS only because $P = 5.6$ d $< 10$ d), `nsstools` recovers: $\varpi = 0.5071 \pm 0.0087$ mas (bias-corrected, $d \approx 1972 \pm 34$ pc), $a_0 = 0.0434 \pm 0.011$ mas ($a_1 = 0.086 \pm 0.022$ au), $P = 5.6005 \pm 0.0018$ d, $t_P = -1.3065 \pm 0.5229$ d, $\Omega = 111^{+49}_{-85}{}^\circ$, $i = 133.5 \pm 21.9^\circ$. With $M_1 = 40.6 \pm 7.7\,M_\odot$, this yields $M_{\rm BH} = 21.8 \pm 7.6\,M_\odot$, matching VLBA ($21.2 \pm 2.2\,M_\odot$) (pp. 11-12).

### 4.2 DR3-DR4 Evolution and Gaia DR5 Forecast (Sect. 4.2)
Let $T_3 = 34$ mo ($\approx 1000$ d), $T_4 = 66$ mo ($\approx 2000$ d), and $T_5 = 10.5$ yr $= 126$ mo ($\approx 4000$ d) (p. 12).

> [!math]- Derivation: why DR3 -> DR4 gained 22x while DR4 -> DR5 projects 2.3x (~8.6M orbits)
> **Regime 1 ($P < T$)**: Average $\sigma_{a_0}$ dropped from $0.039$ mas (DR3) to $0.029$ mas (DR4), matching $1/\sqrt{T}$ since $0.029/0.039 \approx \sqrt{34/66}$. Detection requires $a_0 > s_{\min}\sigma_{a_0}$ with $a_0 \propto P^{2/3}/d$, so $d_{\max} \propto 1/\sigma_{a_0} \propto \sqrt{T}$. Around the median DR4 binary distance ($d \approx 1.3$ kpc), cumulative star counts in `gaia_source` ($G < 17$, $\varpi/\sigma_\varpi > 10$) scale as $N(< d) \propto d^{1.2}$. Thus $\sqrt{T}$ alone predicts only $(66/34)^{0.6} \approx 1.5\times$ more orbits below 1000 d; the observed $13\times$ jump from DR3 to DR4 came mostly from relaxed filtering. For DR4 to DR5 at $P < 2000$ d, $d_{\max}$ grows by $\sqrt{126/66} = 1.38$ ($1.3 \to 1.8$ kpc), giving a $1.47\times$ star-count factor: $3.44\text{M} \times 1.47 \approx \mathbf{5.0\text{M}}$ orbits.
>
> **Regime 2 ($P \gtrsim T$)**: The normalised period distribution $P/T$ is nearly invariant (median $P/T \approx 0.50$ in DR3 vs $0.57$ in DR4; 90th percentile $0.92$ vs $0.95$). Scaling $T$ by $T_5/T_4 = 1.91$ shifts the period window to $P \approx 4000$ d, raising $a_0$ by $1.91^{2/3} = 1.54$ while cutting $\sigma_{a_0}$ by $\sqrt{1.91} = 1.38$. Significance scales by $1.54 \times 1.38 = 2.13$, pushing $d_{\max}$ from $1.3$ to $2.8$ kpc ($1.88\times$ star counts, or $2.06\times$ including a $\sim 10\%$ rise in intrinsic binary frequency between 2000 and 4000 d). Mapping the 1.8M DR4 orbits with $P \gtrsim 2000/1.91 = 1048$ d into DR5's $P \gtrsim 2000$ d bin gives $1.8\text{M} \times 2.06 \approx \mathbf{3.6\text{M}}$ orbits.
>
> **Total DR5 projection**: $5.0\text{M} + 3.6\text{M} \approx \mathbf{8.6\text{ million}}$ astrometric orbits ($\approx 2.3\times$ DR4), before algorithmic improvements (p. 12).

![gdr4 p216 all orbits period](../../../assets/images/gdr4_p216_all_orbits_period.png)
*Fig. 10 of DPACP-216, p. 12. Period histogram of all orbital solution types in Gaia DR4. `Orbital*` (blue) dominates above $P \sim 100$ d, peaking near 1000-2000 d, while `EclipsingBinary` (orange) and `SB*` (green) dominate below 10 d and `OrbitalAlternative` (purple) extends astrometric orbits down to $P = 1$ d.*

## Archive Parameter Definitions (Appendices D and F)
Key columns published by this pipeline (pp. 16-17, Tables D.1-D.5):

| Archive table | `solution_type` | Published model columns (units) |
|---|---|---|
| `nss_acceleration_astro` | `JerkColour` | `parallax` (mas), `pmra`, `pmdec` (mas yr$^{-1}$), `acceleration_ra`, `acceleration_dec` (mas yr$^{-2}$), `derivative_acceleration_ra`, `derivative_acceleration_dec` (mas yr$^{-3}$), `pseudocolour` (nm$^{-1}$, note Table D.1 prints nm$^{-1}$ while Eq. 4 text says $\mu$m$^{-1}$, check p. 4 vs p. 16) |
| `nss_two_body_orbit` | `Orbital`, `OrbitalPoorlyConstrained` | `parallax`, `pmra`, `pmdec`, `semi_major_axis` (mas), `arg_periastron`, `pos_ascending_node`, `inclination` (deg), `eccentricity`, `period` (d), `t_periastron` (d) |
| `nss_vim_fl` | `VIMF`, `VIML` | `parallax`, `pmra`, `pmdec`, `vim_d_ra`, `vim_d_dec` (mas), `derivative_vim_d_ra`, `derivative_vim_d_dec` (mas yr$^{-1}$) |
| `nss_acceleration_astro` | `VIMA2`, `VIMA4` | `parallax`, `pmra`, `pmdec`, `acceleration_rho` (yr$^{-2}$), `flux_factor_cms_vim`, `d_ra_var_bary`, `d_dec_var_bary` (mas), `pm_ra_var_bary`, `pm_dec_var_bary` (mas yr$^{-1}$), `derivative_acceleration_ra_var`, `derivative_acceleration_dec_var` (mas yr$^{-3}$) |
| `nss_two_body_orbit` | `VIMO` | `parallax`, `pmra`, `pmdec`, `flux_factor_cms_vim`, `semi_major_axis` (mas, $a_V$), `arg_periastron`, `pos_ascending_node`, `inclination` (deg), `eccentricity`, `period` (d), `t_periastron` (d) |

**Appendix F caveat (`ref_flux_g`)**: Due to an editorial/processing bug, `ref_flux_g` was NOT populated in the archive for `VIMO` (values are listed in Table F.1 of the paper). Furthermore, for `VIMF`, `VIML`, `VIMA2`, and `VIMA4`, the archive publishes the **median** flux whereas the **mean** flux was used in the fit (p. 17).

## Using it
All snippets below are **untested** and use only table and column names printed in DPACP-216.

```sql
-- Untested ADQL: select clean Orbital solutions (main + _supp, superseding main),
-- apply parallax zero-point and residual short-period scan-angle filter
SELECT
    t.source_id,
    t.solution_type,
    t.parallax - g.tentative_parallax_bias AS plx_corr,
    t.semi_major_axis,
    t.period,
    t.eccentricity,
    t.inclination,
    m.m2_lower,
    m.m2_upper,
    m.exoplanet_candidate_hrd_proba,
    m.lowmass_candidate_hrd_proba
FROM (
    SELECT * FROM gaiadr4.nss_two_body_orbit_supp
    UNION ALL
    SELECT * FROM gaiadr4.nss_two_body_orbit
    WHERE source_id NOT IN (SELECT source_id FROM gaiadr4.nss_two_body_orbit_supp)
) AS t
JOIN gaiadr4.gaia_source AS g ON t.source_id = g.source_id
LEFT JOIN gaiadr4.spurious_signals AS s ON t.source_id = s.source_id
LEFT JOIN gaiadr4.nss_masses AS m ON t.source_id = m.source_id
WHERE t.solution_type IN ('Orbital', 'AstroSpectroSB1')
  AND (t.period >= 365.25 OR s.astro_scanangle_ampl35_over_error <= 5 OR s.astro_scanangle_ampl35_over_error IS NULL)
```

```python
# Untested Python: compute bias-corrected astrometric mass function f(M)
# and identify DPACP-216 footnote-1 exoplanet candidates
import numpy as np

plx_corr = df["parallax"] - df["tentative_parallax_bias"]  # mas
a0_au = df["semi_major_axis"] / plx_corr
f_M = (a0_au ** 3) / ((df["period"] / 365.25) ** 2)  # solar masses

exo_mask = (
    (df["exoplanet_candidate_hrd_proba"] > 0.1)
    | ((df["m2_lower"] < 0.03) & (df["lowmass_candidate_hrd_proba"] > 0.5))
    | (df["m2_upper"] < 0.03)
)
```

## Caveats and Known Limitations
- **Residual scan-angle spikes**: Higher-order scan-angle harmonics leave spurious vertical bands (especially at $P = 92$ d). Exclude $P < 1$ yr solutions with `astro_scanangle_ampl35_over_error > 5` from `spurious_signals` (p. 6).
- **Hard $P = 10$ d search floor**: Periods $P < 10$ d (such as Cygnus X-1) were not searched; short-period systems can either be missed or receive an aliased period (p. 4, p. 11).
- **Epoch-flag bug and `_supp` tables**: Bright stars were lost in the main run; always merge `_supp` tables so their astrometric solutions supersede the main tables (p. 3).
- **Parallax zero-point**: `tentative_parallax_bias` must be subtracted before computing $a_0/\varpi$ and $f(\mathcal{M})$ (p. 10).
- **AGIS uncertainty underestimation**: Single-star uncertainties in `all_source_astrometry` underestimate true errors on NSS stars by $\sim 3\times$ (bright stars) to $> 5\times$ (proper motions at long periods) (p. 9).
- **Sky-density non-uniformity**: Galactic-plane crowding and scanning-law coverage modulate completeness across the sky (Fig. 3, pp. 7-8).
- **Inclination and eccentricity biases**: Edge-on (and to a lesser extent face-on) orbits are under-detected due to Gaia's 1D geometry; low-S/N short-period astrometric orbits (and long-period SB1s) have a positive Lucy-Sweeney eccentricity bias up to $1\sigma$ (p. 7, pp. 11-12).
- **Circular BIC bug**: ~300 nearly circular orbits were lost to `JerkColour` because BIC was computed using the pre-circularised non-zero eccentricity (p. 11).
- **Missing `VIMO` `ref_flux_g` and median-vs-mean flux**: `ref_flux_g` is unpopulated for `VIMO` (see Table F.1), and other VIM models publish the median flux while using the mean flux in the fit (p. 17).

## Thesis Angle
For an exoplanet and astrometry thesis, DPACP-216 is essential for three reasons: (1) beyond 200 pc, `OrbitalAlternative` does not run, so the **6 695** OASPC exoplanet-candidate solutions (footnote 1) and any distant brown-dwarf/compact-object searches rely directly on this pipeline; (2) within 200 pc, comparing OASPC against `OrbitalAlternative` provides an independent cross-check of orbital parameters and reveals where `OrbitalPoorlyConstrained` solutions are genuine (68% match `OrbitalAlternative`); and (3) `nsstools` lets a thesis refit `epoch_astrometry` with the extra 1.5 months of early data (`JD = 2456941.62...`) and down to $P < 10$ d, while using `spurious_signals` and `tentative_parallax_bias` to keep samples clean.

## Points to remember
- DR4 scales the DR3 astrometric orbit catalogue by $> 20\times$ to $> 3.68$ million full orbits, 551 418 `OrbitalPoorlyConstrained`, and 3.37 million `JerkColour` accelerations.
- The 118.5M-source input list replaces DR3's `ruwe > 1.4` cut with 500 pc, $G < 16.5$, and all-sky AGIS acceleration samples.
- Model selection uses lowest BIC instead of DR3's Occam's Razor, allowing orbits to beat accelerations.
- Campbell elements $(a_0, i, \Omega, \omega)$ with full covariances are published directly instead of Thiele-Innes constants.
- Scan-angle cuts (`SA_ASTRO_3PSI`, `SA_PHOTO_2PSI`) and IPD cuts allowed relaxing $\varpi/\sigma_\varpi$ from $20\,000/P$ to $\max(7, 700/P^{2/3})$, which caps low-S/N spurious mass functions at $f(\mathcal{M}) \lesssim 0.3\,M_\odot$ independently of period.
- Always filter $P < 1$ yr `Orbital` solutions with `astro_scanangle_ampl35_over_error <= 5` (removes the 92-day spike) and merge `_supp` tables.
- Subtract `tentative_parallax_bias` from `gaia_source` before computing $a_0/\varpi$ and $f(\mathcal{M})$.
- AGIS single-star uncertainties in `all_source_astrometry` underestimate true errors on NSS stars by $\sim 3\times$ (parallax, bright) to $> 5\times$ (proper motions, long periods).
- Within 200 pc, OASPC and `OrbitalAlternative` overlap on 62% of sources with consistent parameters; 68% of `OrbitalPoorlyConstrained` within 200 pc match `OrbitalAlternative`.
- DR3-to-DR4's $22\times$ gain came mostly from relaxed filtering; DR4-to-DR5 ($T_5 = 10.5$ yr) projects $\approx 2.3\times$ ($\approx 8.6$ million astrometric orbits).

## Questions to check yourself
1. Why did Gaia DR4 replace the DR3 `ruwe > 1.4` input selection with a 500 pc + $G < 16.5$ + all-sky acceleration input list?
2. How does the relaxed parallax-SNR cut $\varpi/\sigma_\varpi > \max(7, 700/P^{2/3})$ act as a period-independent filter against spurious black-hole candidates?
3. What residual spurious feature remains at $P = 92$ d in `Orbital` solutions, and which table and column remove it?
4. Why does the single-star parallax bias (`tentative_parallax_bias`) still apply to unresolved astrometric binaries, and why is it critical for black hole mass functions?
5. Why is the deficit of edge-on orbits in DR4 confirmed to be geometric rather than an artefact of Thiele-Innes parametrisation?
6. What fraction of DR3 `Acceleration9` and `Acceleration7` solutions graduated to full DR4 orbits, and why were ~6.5% of DR3 orbits not confirmed?
7. Why can AGIS formal uncertainties in `all_source_astrometry` not be compared at face value to NSS uncertainties?
8. What are the two bugs affecting circular orbits and `VIMO` reference fluxes in DR4?
9. Why was Cygnus X-1 excluded from the DR4 NSS tables, and what extra baseline can `nsstools` recover?
10. Why was the 22x increase in astrometric orbits from DR3 to DR4 much larger than the $\sqrt{T}$ gain, and why is the DR4-to-DR5 gain expected to be only ~2.3x?

> [!example]- Answers
> 1. `ruwe > 1.4` missed low-amplitude binaries and preferentially picked up large spurious signals from partially resolved or blended sources; the 118.5M-source list gives a physically grounded, statistically cleaner selection function (p. 3).
> 2. Because $\sigma_{a_0} \approx 1.25\,\sigma_\varpi$ and $a_0/\varpi = (P/365.25)^{2/3} f(\mathcal{M})^{1/3}$, the cut $\varpi/\sigma_\varpi > 700/P^{2/3}$ translates to $f(\mathcal{M}) < (s/11)^3$, capping low-significance spurious orbits at $f(\mathcal{M}) \lesssim 0.3\,M_\odot$ at all periods while keeping high-significance compact objects (p. 6).
> 3. Higher-order scan-angle harmonics create a vertical band of high-$f(\mathcal{M})$ spurious orbits at $P = 92$ d; exclude $P < 1$ yr solutions with `astro_scanangle_ampl35_over_error > 5` from `spurious_signals` (p. 6, Fig. 1).
> 4. The bias is imprinted in the epoch astrometry regardless of whether a single-star or orbital model is fitted. Since $f(\mathcal{M}) \propto (a_0/\varpi)^3$, a small parallax bias at large distances (where black holes sit) causes a large fractional error in $f(\mathcal{M})$ (p. 10).
> 5. DR4 performs the final fit directly in Campbell elements (not Thiele-Innes), and both OASPC and `OrbitalAlternative` show the same edge-on deficit, proving it stems from Gaia's 1D scan geometry (pp. 7, 11).
> 6. 92% of DR3 `Acceleration9` and 67% of `Acceleration7` became DR4 orbits. The ~11 000 unconfirmed DR3 orbits were mostly $P < 1$ yr, poor-GoF fits where 34 months could not decouple parallax or scan-angle signals from orbital motion (plus stricter short-period cuts) (p. 8).
> 7. AGIS jointly fits weighting and excess noise on single-star models, underestimating true errors on binaries by $\sim 3\times$ for bright stars and $> 5\times$ on proper motions at long periods (p. 9, Fig. E.1).
> 8. About 300 nearly circular orbits lost to `JerkColour` because BIC used the pre-circularised non-zero eccentricity (p. 11); `ref_flux_g` is missing in the archive for `VIMO`, and other VIM models publish the median flux while using the mean flux in the fit (p. 17, App. F).
> 9. Cygnus X-1 has $P = 5.6$ d, below the $P = 10$ d search floor. Refitting `epoch_astrometry` with `nsstools` can also start at `JD = 2456941.621854619` instead of `2456991.4814814813`, gaining $> 1.5$ months of data (p. 11).
> 10. Below $T_3$, $\sqrt{T}$ scaling alone explains only $\sim 1.5\times$; the observed $13\times$ jump came from relaxed filtering and lower thresholds. From DR4 to DR5 ($T_5 = 10.5$ yr) with fixed cuts, $\sqrt{T}$ scaling at $P < 2000$ d gives $\approx 5.0$M orbits and the $1.91\times$ shift of $P/T$ at $P \gtrsim 2000$ d adds $\approx 3.6$M, totalling $\approx 8.6$M ($\approx 2.3\times$) (p. 12).

## Linked References
- [[Gaia_DR4_MOC]]
- [[07_Non-Single_Stars]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery]]
- [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]]
- [[DPACP-225_Dormant_Black_Hole_Binaries]]
- [[Gaia DR4 astrometric binary input list, distance and magnitude limited samples instead of a RUWE cut]]
- [[TUWE, the transit unit-weight error that inflates binned along-scan uncertainties in Gaia DR4 NSS processing]]
- [[Gaia DR4 epoch flag bug, missing bright binaries and the supp tables that supersede the main NSS tables]]
- [[Photocentre orbit semi-major axis a0 depends on mass fraction minus flux fraction, and why stellar twins mimic planets]]
- [[Scan-angle model test for spurious Gaia astrometric binaries, SA_ASTRO_3PSI and SA_PHOTO_2PSI]]
- [[Acceleration and jerk solutions for long-period astrometric binaries, the JerkColour model and significances s7 and s9]]
- [[Gaia DR4 astrometric orbital solutions, significance a0 over sigma a0 and Orbital versus OrbitalPoorlyConstrained]]
- [[Thiele-Innes constants and Campbell elements, the conversion and why Gaia DR4 publishes Campbell elements]]
- [[Variability-induced movers, photocentre motion from a variable component of an unresolved binary]]
- [[BIC model selection in Gaia DR4 NSS processing, the Delta BIC of 10 and the simplest-model rule]]
- [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]]
- [[Keplerian parallax-SNR cut in Gaia DR4 astrometric binaries, how 700 over P to the two thirds caps spurious mass functions]]
- [[AGIS single-star uncertainty underestimation on Gaia DR4 non-single stars and resolved pairs]]
