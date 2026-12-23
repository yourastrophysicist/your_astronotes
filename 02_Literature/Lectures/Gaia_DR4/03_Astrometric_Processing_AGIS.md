---
layout: "default"
title: "03_Astrometric_Processing_AGIS"
---
# 03_Astrometric_Processing_AGIS

Gaia DR4 documentation, release 1.0 (ESA/DPAC, 2026), Part II, Chapter 4 ("Astrometric data").
Reference index: [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read Chapter 4 "Astrometric data", doc p. 299 to doc p. 394 (Sects. 4.1 through 4.6, including Sect. 4.1.10 epoch/Galactic transformations, all 24 products in Sect. 4.1.1, secondary processing/flags in Sect. 4.4.3, acceleration solutions in Sect. 4.4.9, epoch astrometry/images/onboard detections in Sect. 4.5, and full Tables 4.7-4.9 in Sect. 4.6). Only the planetary-ephemeris details of Sects. 4.2.1-4.2.3 and the long Table 4.1 of literature radial velocities were skimmed. All page links use PDF page numbers (8 higher than printed page numbers). Many algorithmic details are deferred by the documentation to Hernandez et al. (2026).

## Why this matters
Every parallax, proper motion, acceleration, and astrometric orbit in Gaia DR4 comes out of this chapter. If you fit exoplanets or binaries to `epoch_astrometry`, you are fitting the exact same along-scan (AL) local plane coordinates that AGIS fitted, with the same attitude, calibration, and systematics. You need to know what `ruwe`, `astrometric_gof_al`, and `astrometric_excess_noise` mean in DR4 (all three were rescaled), why the global parallax zero point is $-46\ \mu\mathrm{as}$, when to use `all_source_astrometry` vs `gaia_source`, and how to construct the observation variance to reproduce AGIS or fit an orbit.

## 1. Public Astrometric Data Products (Sect. 4.1.1)
Up to DR3, astrometric processing published only two products (`gaia_source` and the reference-frame source list). In DR4, the concept of `gaia_source` changed and the release expands to **24 public astrometric products** covering **2014-07-25 to 2020-01-20** (reference epoch **J2017.5 TCB**, 1.5 yr later than DR3) (pp. 300-303, p. 386):

| Group | Table / Product | Content & Scale | Page |
|---|---|---|---|
| **Major** | `all_source_astrometry` | All sources treated by core processing (~2.8 billion, regardless of quality); `source_id` links to epoch data via DataLink; `astro_pipeline=3` selects AGIS | p. 300 |
| **Major** | `gaia_source` | Consolidated catalogue ("almost exactly 2 billion" sources) with "optimal" astrometry (some AGIS solutions superseded by NSS, SEA, bright-star, or crowded-field; see `astrometry_origin`) + photometry, RVS, APs | p. 300, p. 363 |
| **Major** | `epoch_astrometry` | Individual per-CCD astrometric measurements (mostly 1D AL, some 2D) in local plane coordinates (DataLink) | p. 300 |
| **Major** | `epoch_image` | Electronically pre-calibrated SM and AF CCD windows with sky placement and shear terms (DataLink) | p. 301 |
| **Additional** | `crowded_field_source`, `crowded_field_epoch_astrometry`, `crowded_field_image`, `crowded_field_image_summary`, `crowded_field_coverage_map`, `CrowdedFieldMultiOrderCoverageMap` | ~19 million sources in 9 crowded fields (5 globular clusters, LMC, SMC, 2 Galactic bulge fields) + full SM images and HEALPix/FITS coverage maps | p. 301 |
| **Additional** | `bright_source_astrometry`, `bright_source_epoch_astrometry` | Special AF-window processing for 49 of the 51 brightest stars on the sky | p. 301 |
| **Auxiliary** | `onboard_detection_af_xp` | All confirmed onboard SM detections (~$3\times 10^{11}$ rows, TAP), including deleted/lost/spurious detections and Virtual Objects; ~0.18 arcsec precision | p. 301, pp. 383-384 |
| **Auxiliary** | `bam_observation`, `gbot_observation`, `commanded_scan_law`, `gaia_gap` | Raw BAM interferograms (incl. 1-month EPSL), ground-based Gaia optical tracking, planned pointing (accurate to a few dozen arcsec), excluded pipeline gap intervals | pp. 302-303 |
| **Auxiliary** | Time transformations, Gaia barycentric ephemeris, Solar-system ephemerides (INPOP19a + natural satellites) | Text files + Python tools on ESA Cosmos FTP (not in Archive TAP); bi-directional OBMT/TCB/$T_G$ and barycentric TCB state vectors | p. 302 |
| **Auxiliary** | `frame_rotator_source`, `gaia_crf4`, `gaia_crf4_external_names` | ~1.9M quasars + ~3000 VLBI sources used by Frame Rotator; ~2.8M CRF4 candidates (~2M members in doc p. 303; 2 827 696 `in_crf4='true'` in DPACP-309); ~7.5M external catalogue cross-match rows | p. 303 |

## 2. Overview of Core Processing and Reference Systems (Sects. 4.1.2 to 4.1.4)

![gdr4 doc03 agis overview](../../../assets/images/gdr4_doc03_agis_overview.png)
*Fig. 4.1 of the DR4 documentation, p. 304. Astrometric core processing overview: inputs (left), AGIS iterative blocks (Source, Attitude, Calibration, Global + iteration manager, centre), and output parameter groups (right).*

- **AGIS principle:** Weighted least-squares fit of the global astrometric model to CCD observations. Only **primary sources** (27 032 984 in DR4) are used to solve for the common Attitude, Calibration, and Global blocks; all other sources (~2.7 billion) then receive a **secondary solution** with those common parameters held fixed (p. 303, p. 358). See [[AGIS, the Gaia astrometric global iterative solution as block-iterative least squares]].
- **Inputs (pp. 304-306):** AstroElementaries (IDU image centroids and fluxes per FoV transit), source list (~2.7 billion, 90% keeping their DR3 `source_id`), match table, initial attitude (true attitude stays within $< 60''$ of commanded, mostly $< 20''$), time ephemeris, Gaia ephemeris, INPOP19a solar-system ephemerides, BAM basic-angle corrector, quasar/ICRF3 list, and radial velocities.
- **Coordinate transformation chain (p. 306-307):**
  1. **BCRS** (origin at Solar System barycentre, axes aligned with ICRS, time = TCB) $\xrightarrow{\text{GREM}}$
  2. **CoMRS** (origin at Gaia centre of mass, kinematically non-rotating, proper time $T_G$, axes aligned with ICRS) $\xrightarrow{\text{Attitude}}$
  3. **SRS** (Scanning Reference System, fixed to optics, rotates at $\sim 60''\ \mathrm{s}^{-1}$) $\xrightarrow{\text{Geometric calibration + time ephemeris}}$
  4. **CCD pixel coordinates:** AL coordinate is observation time $t_{\mathrm{obs}}$ crossing a fiducial observation line; AC coordinate $\mu$ is pixel column (p. 307). See [[Gaia measures along-scan transit times, why only the one-dimensional AL coordinate carries the astrometry]].

![gdr4 doc03 ref systems](../../../assets/images/gdr4_doc03_ref_systems.png)
*Fig. 4.2 of the DR4 documentation, p. 306. Chain of reference systems and transformations from BCRS (astrometric catalogue) through CoMRS and SRS down to CCD pixel coordinates $(t_{\mathrm{obs}}, \mu)$.*

## 3. Source Motion Models and Transformations (Sects. 4.1.5, 4.1.6, 4.1.10)

### 3.1 Standard Model of Stellar Motion (Sect. 4.1.5)
Assumes uniform rectilinear motion relative to the Solar System barycentre, $\mathbf{b}(t) = \mathbf{b}_{\mathrm{ep}} + (t - t_{\mathrm{ep}})\mathbf{v}$ (p. 312). With the normal triad $[\mathbf{p}, \mathbf{q}, \mathbf{r}]$ (East, North, radial), the Gaia-centric coordinate direction is (Eq. 4.7, p. 313):
$$\bar{\mathbf{u}}(t) = \Big\langle \mathbf{r} + (t_B - t_{\mathrm{ep}})(\mathbf{p}\,\mu_{\alpha*} + \mathbf{q}\,\mu_\delta + \mathbf{r}\,\mu_r) - \mathbf{b}_G(t)\,\frac{\varpi}{A} \Big\rangle, \qquad t_B = t + \frac{\mathbf{r}'\mathbf{b}_G(t)}{c}$$
where $\langle\cdot\rangle$ normalises, $\mathbf{b}_G(t)$ is Gaia's barycentric position, and $t_B - t$ is the **Roemer delay** ($\le 500\ \mathrm{s}$, during which Barnard's Star moves $\sim 160\ \mu\mathrm{as}$). Only $(\alpha, \delta, \varpi, \mu_{\alpha\ast}, \mu_\delta)$ are fitted; $\mu_r = v_r \varpi / A$ is fixed using DR3 RVS or literature RVs (Table 4.1; $\mu_r = 0$ if unknown). Perspective acceleration reaches $\Delta \simeq 4.9\ \mathrm{mas}$ for Barnard's Star; neglected light-time effects reach $\le 10\ \mu\mathrm{as}$ after 10 years (pp. 313-315). Binaries, exoplanet hosts, VIMs, and extended sources misfit this model and are flagged for Object Processing (p. 316). See [[Standard model of stellar motion, the five astrometric parameters, Roemer delay and perspective acceleration]].

### 3.2 Orthogonalised Acceleration and Jerk Model (Sect. 4.1.6)
Four extra parameters (2D acceleration $\dot{\boldsymbol{\mu}}$ and 2D jerk $\ddot{\boldsymbol{\mu}}$) are added inside the brackets of Eq. 4.7 (p. 317):
$$+ \frac{1}{2}\big[(t_B - t_{\mathrm{ep}})^2 - T_A^2\big](\mathbf{p}\dot{\mu}_{\alpha*} + \mathbf{q}\dot{\mu}_\delta + \mathbf{r}\dot{\mu}_r) + \frac{1}{6}\big[(t_B - t_{\mathrm{ep}})^2 - T_B^2\big](t_B - t_{\mathrm{ep}})(\mathbf{p}\ddot{\mu}_{\alpha*} + \mathbf{q}\ddot{\mu}_\delta + \mathbf{r}\ddot{\mu}_r)$$
> [!math]- Derivation: Orthogonalisation constants $T_A$ and $T_B$ (Sect. 4.1.6, p. 317)
> For uniform sampling on $[-T/2, +T/2]$, requiring the quadratic term to be orthogonal to the constant position term gives $\int_{-T/2}^{T/2} (\tau^2 - T_A^2)\,d\tau = 0 \Rightarrow T_A^2 = T^2/12$ (my step). Requiring the cubic term to be orthogonal to the linear proper-motion term gives $\int_{-T/2}^{T/2} \tau^2(\tau^2 - T_B^2)\,d\tau = 0 \Rightarrow T_B^2 = 3T^2/20$ (my step).
> With $T = 1928\ \mathrm{days}$ (DR4 span), the optimum is $T_A = 1.52\ \mathrm{yr}$ and $T_B = 2.044\ \mathrm{yr}$; DR4 adopts exact round values **$T_A = 1.5\ \mathrm{Julian\ yr}$** and **$T_B = 2.0\ \mathrm{Julian\ yr}$**. Consequently, the published position is the midpoint of the fitted positions at **J2016.0 and J2019.0** (where the acceleration term vanishes), and the published proper motion is the mean motion between **J2015.5 and J2019.5** (where the jerk term vanishes) (p. 317). This explains why NSS acceleration/jerk positions differ from instantaneous J2017.5 positions (see [[DPACP-226_High-Accuracy_Dynamics]]).

See [[Gaia DR4 acceleration solutions, a 10-parameter model with orthogonalised acceleration and jerk terms]].

### 3.3 Epoch Propagation and Galactic Transformations (Sect. 4.1.10)
> [!math]- Derivation: Rigorous reversible epoch propagation and Galactic covariance transform (pp. 325-331)
> **Epoch propagation ($T_0 \to T = T_0 + t$, Eqs. 4.26-4.38, pp. 325-328):** With $A_V = 4.740\,470\,464\ \mathrm{km\ yr\ s}^{-1}$, $\mathbf{v} = (A_V/\varpi_0)(\mathbf{p}_0\mu_{\alpha\ast0} + \mathbf{q}_0\mu_{\delta 0} + \mathbf{r}_0\mu_{r0})$ and distance factor $f = b_0/b = [1 + 2\mu_{r0}t + (\mu_0^2 + \mu_{r0}^2)t^2]^{-1/2}$:
> $$\mathbf{u} = \big[\mathbf{r}_0(1 + \mu_{r0}t) + \boldsymbol{\mu}_0 t\big] f, \qquad \varpi = \varpi_0 f$$
> $$\boldsymbol{\mu} = \big[\boldsymbol{\mu}_0(1 + \mu_{r0}t) - \mathbf{r}_0\mu_0^2 t\big] f^3, \qquad \mu_r = \big[\mu_{r0} + (\mu_0^2 + \mu_{r0}^2)t\big] f^2$$
> Covariances propagate via the $6\times 6$ Jacobian $\mathbf{C} = \mathbf{J}\mathbf{C}_0\mathbf{J}'$ (Eqs. 4.41-4.76), augmenting the $5\times 5$ astrometric covariance with $[C_0]_{i6} = [C_0]_{i3}(v_{r0}/A)$ and $[C_0]_{66} = [C_0]_{33}(v_{r0}^2 + \sigma_{v_{r0}}^2)/A^2 + (\varpi_0 \sigma_{v_{r0}}/A)^2$ (Eq. 4.40). Setting $v_{r0} = 0$ with an appropriate dispersion $\sigma_{v_{r0}}$ propagates unknown perspective-acceleration uncertainty properly.
>
> **ICRS to Galactic transform (Eqs. 4.77-4.100, pp. 328-331):** Uses the exact Hipparcos defining angles $\alpha_G = 192.85948^\circ$, $\delta_G = +27.12825^\circ$, $l_\Omega = 32.93192^\circ$ via $\mathbf{r}_{\mathrm{Gal}} = \mathbf{A}'_G \mathbf{r}_{\mathrm{ICRS}}$ with $\mathbf{A}'_G = \mathbf{R}_z(-l_\Omega)\mathbf{R}_x(90^\circ - \delta_G)\mathbf{R}_z(\alpha_G + 90^\circ)$. Proper motions transform as $\boldsymbol{\mu}_{\mathrm{Gal}} = \mathbf{A}'_G \boldsymbol{\mu}_{\mathrm{ICRS}}$, and the $5\times 5$ covariance transforms via the block-diagonal Jacobian $\mathbf{J} = \mathrm{diag}(\mathbf{G}, 1, \mathbf{G})$ where $\mathbf{G} = [\mathbf{p}_{\mathrm{Gal}}\ \mathbf{q}_{\mathrm{Gal}}]'\,\mathbf{A}'_G\,[\mathbf{p}_{\mathrm{ICRS}}\ \mathbf{q}_{\mathrm{ICRS}}]$ is a $2\times 2$ orthogonal tangent-plane rotation.

## 4. Error Model, Goodness of Fit, and Rescaled RUWE (Sect. 4.1.7)
All three headline GoF diagnostics were **redefined and rescaled** in DR4 (Table 4.2, p. 318):

| Quantity | Symbol | DR2/DR3 field | DR4 field |
|---|---|---|---|
| chi-square | $\chi^2$ | `astrometric_chi2_al` | `astrometric_chi2_al` |
| formal standard score | $z$ | `astrometric_gof_al` (DR2) | not given |
| raw source excess noise | $\epsilon$ | `astrometric_excess_noise` | `agis_source_excess_noise` (`epoch_astrometry` only) |
| scaled UWE | $u_S$ | `ruwe` | not given |
| scaled standard score | $z_S$ | `astrometric_gof_al` (DR3) | not given |
| **rescaled UWE** | $u_R$ | not given | **`ruwe`** |
| **rescaled standard score** | $z_R$ | not given | **`astrometric_gof_al`** |
| **rescaled excess noise** | $\epsilon_R$ | not given | **`astrometric_excess_noise`** |

> [!math]- Derivation: From AL residuals to DR4 $z_R$, `ruwe` ($u_R$), and $\epsilon_R$ (pp. 318-322)
> In the final secondary solution, observation weights $w_l \in \{0, 1\}$ follow a **Heaviside step** (replacing DR3's Huber downweighting), so `astrometric_n_good_obs_al` ($n_{\mathrm{good}}$) and degrees of freedom $\nu = n_{\mathrm{good}} - 6$ are exact (AC observations are ignored in the source update) (pp. 318-319):
> $$\chi^2 = \sum_l \frac{R_l^2 w_l}{\tilde{\sigma}_l^2}, \qquad \tilde{\sigma}_l^2 = \sigma_{\mathrm{IPD},l}^2 + \epsilon_{\mathrm{cal},l}^2, \qquad u = \sqrt{\frac{\chi^2}{\nu}}$$
> The Wilson-Hilferty transformation maps UWE $u$ to the approximately Gaussian standard score $z$:
> $$z = G(u; \nu) = \sqrt{\frac{9\nu}{2}}\left[u^{2/3} - 1 + \frac{2}{9\nu}\right]$$
> 1. **Magnitude/colour scaling:** $u_S = u / u_0(G, C)$ with $C = \hat{\nu}_{\mathrm{eff}}$ and $u_0$ set to the 39th ($G > 13$) or 32nd ($G < 13$) percentile of $z$, giving $z_S = G(u_S; \nu)$.
> 2. **DR4 width rescaling:** Because $z_S$ is still wider than $\mathcal{N}(0,1)$ (especially near $G \approx 11.4$, Fig. 4.4), DR4 divides by an empirical magnitude function $z_0(G)$: $z_R = z_S / z_0(G)$ (`astrometric_gof_al`), and inverts Wilson-Hilferty to obtain **$u_R = G^{-1}(z_R; \nu)$ (`ruwe`)** (pp. 320-321).
> 3. **Rescaled excess noise:** Raw $\epsilon$ is the smallest value making $\sum_l R_l^2 w_l / (\tilde{\sigma}_l^2 + \epsilon^2) \le \nu$; DR4 publishes $\epsilon_R = \epsilon\sqrt{(u^2 - u_0^2)/(u^2 - 1)}$ (0 if $u \le 1$ or $u \le u_0$). `astrometric_excess_noise_sig` is removed; use $\max(0, z_R)$ instead.
> 4. **Reproducing AGIS from `epoch_astrometry` (Eq. 4.25, p. 322):** Use observation variance $(\texttt{centroid\_pos\_error\_al})^2 + (\texttt{agis\_source\_excess\_noise})^2$; **drop the excess-noise term** when fitting a binary or exoplanet orbit.

![gdr4 doc03 standard score](../../../assets/images/gdr4_doc03_standard_score.png)
*Fig. 4.3 of the DR4 documentation, p. 320. For 0.66M sources with $10 < G < 11$: formal $z$ (blue) peaks near 3.5 from calibration errors; DR3-style $z_S$ (red) is centred but too wide; DR4 rescaled $z_R$ (grey) matches $0.72\times\mathcal{N}(0,1)$ on its negative flank ($z > 3$ rejects 76%, 28%, and 20% respectively).*

![gdr4 doc03 z0 vs g](../../../assets/images/gdr4_doc03_z0_vs_g.png)
*Fig. 4.4 of the DR4 documentation, p. 321. Empirical rescaling curve $z_0(G)$ used to form $z_R = z_S / z_0(G)$ and DR4 `ruwe`. Note the sharp peak ($z_0 \approx 3.55$) around $G = 11.4$ near gate/window-class transitions.*

See [[Gaia DR4 ruwe is a rescaled unit weight error, and why it differs from DR3 ruwe]] and [[Astrometric excess noise in Gaia DR4, a rescaled additive misfit in mas]].

## 5. Relativity, Time Scales, and External Inputs (Sects. 4.1.8, 4.1.9, 4.1.11, 4.2)
- **GREM (Sect. 4.1.8, p. 323):** Models light propagation to $\sim 0.1\ \mu\mathrm{as}$: gravitational deflection by the Sun, planets, and Moon (post-Newtonian + enhanced post-post-Newtonian terms + giant-planet quadrupole fields). No deflection outside the Solar System.
- **Time scales (Sect. 4.1.9, p. 324):** Technical clock timeline is OBMT (not strictly continuous across clock resets); the Gaia time ephemeris (fitted to one-way ground-station time transfer) maps OBMT $\leftrightarrow$ TCB. Constants: IAU resolutions through 2015, CODATA 2014, IERS Bulletin C leap seconds, INPOP19a ephemerides (Sect. 4.1.11, p. 331).
- **Gaia orbit & GBOT (Sects. 4.2.2, 4.2.3, pp. 335-336):** $1\ \mu\mathrm{as}$ of aberration corresponds to $\sim 1\ \mathrm{mm\ s}^{-1}$ in velocity; barycentric position requirement is 150 m.
- **BAM data (Sect. 4.2.4, pp. 337-347):** The Basic Angle varies by $\sim 1\ \mathrm{mas}$ (2-3 mas peak-to-valley) with a ~6-hour period locked to the heliotropic spin phase $\Omega$:
  $$\Delta\Gamma(t) = C_0 + \sum_{k=1}^{K} \left(C_k\cos k\Omega + S_k\sin k\Omega\right)$$
  with harmonics detected up to $k = 8$ (45 min). The BAM CCD reads every 23 930 TDI periods (23.518404 s); cross-correlation in 9-rev spans produces a ~10-min-knot cubic spline plus a jump list (jumps $> 0.1\ \mathrm{mas}$ normally trigger a calibration breakpoint). See [[Gaia basic angle, the BAM interferometer and the six-hour basic-angle variation]], [[DPACP-290_Monitoring_the_Basic_Angle]], and [[AVU-BAM_Basic_Angle_Monitoring_66_months]].

![gdr4 doc03 heliotropic phase](../../../assets/images/gdr4_doc03_heliotropic_phase.png)
*Fig. 4.6 of the DR4 documentation, p. 339. Preceding ($p$) and following ($f$) viewing directions separated by $\Gamma$; spin axis $z$, solar aspect angle $\xi$ (nominal $45^\circ$), heliotropic spin phase $\Omega$ increasing at $\sim 60''\ \mathrm{s}^{-1}$.*

![gdr4 doc03 bam fringes](../../../assets/images/gdr4_doc03_bam_fringes.png)
*Fig. 4.9 of the DR4 documentation, p. 343. BAM fringe shifts in PFoV and FFoV across DR4 (OBMT revolutions). Grey bars mark decontaminations; jumps are not always common to both FoVs, so each FoV is analysed separately.*

## 6. Calibration, Global, Attitude, and Pseudocolour Models (Sect. 4.3)
AGIS minimises $\|\mathbf{f}^{\mathrm{obs}} - \mathbf{f}^{\mathrm{calc}}(\mathbf{s}, \mathbf{n})\|_M$ with weights $W_l = w_l / (\sigma_l^2 + \epsilon_i^2 + \epsilon_c^2(t_l))$ (pp. 347-348):
- **Geometric calibration (Sect. 4.3.2, p. 349):** $\eta^{\mathrm{obs}} = \eta^{(0)}_{ng} + \frac{1}{2}f\,\Delta\Gamma(t) + \Delta\eta + \delta\eta(f, t, \eta, \zeta)$, with 17 parameters through 33 functions (~5.7 million calibration parameters total). New in DR4: refined gate/window-class partitions, pixel-scale terms, richer chromatic/magnitude terms, window decentring, and AC scan-rate effects.
- **Global block (Sect. 4.3.3, pp. 349-350):** Includes VBAC (B-spline in time + Fourier series in $\Omega$ scaled by heliocentric distance), FOC (8 Legendre polynomials of orders 0-3 in $\eta,\zeta$, 40-min knots per FoV), and AC scan-rate PSF distortion (during the 4.4 s CCD transit). PPN $\gamma$ was **not** fitted (targeted for DR5). Importantly, the term **$\delta C_{1,0} \propto \cos\Omega$** (degenerate with global parallax zero point) was constrained to zero rather than fitted (unlike DR3), contributing to DR4's $-46\ \mu\mathrm{as}$ global parallax zero point (p. 350, p. 390).
- **Attitude and Calibration Excess Noise (Sect. 4.3.4, pp. 350-355):** Unit quaternion cubic B-splines (30 s knots), effective attitude $q_e(t, g) = q_p(t)\,q_c(t, g)$ combining primary attitude with a corrective attitude for micro-clanks and medium-frequency fluctuations. DR4 replaces DR3's attitude excess noise with **calibration excess noise** $\epsilon_c$ binned by CCD, FoV, magnitude, and 60-day time intervals (Fig. 4.13). See [[Gaia attitude model, quaternion B-splines, micro-clanks and the corrective attitude]].

![gdr4 doc03 cal excess noise](../../../assets/images/gdr4_doc03_cal_excess_noise.png)
*Fig. 4.13 of the DR4 documentation, p. 352. AL calibration excess noise ($\mu\mathrm{as}$) versus $G$ magnitude, colour-coded by OBMT revolution. Floor sits at $\sim 50$-$100\ \mu\mathrm{as}$ for $G = 6$-$15$ and rises steeply at bright ($G < 6$) and faint ($G > 17$) ends.*

- **Pseudocolour prior (Sect. 4.3.5, p. 356):** Photometric $\nu_{\mathrm{eff}}$ is blended with default $1.43 \pm 0.085\ \mu\mathrm{m}^{-1}$:
  $$\tilde{\nu}_{\mathrm{eff}} = \frac{1.43 + \nu_{\mathrm{eff}}\,\sigma(\nu_{\mathrm{eff}})^{-1.4}}{1 + \sigma(\nu_{\mathrm{eff}})^{-1.4}}, \qquad \sigma(\tilde{\nu}_{\mathrm{eff}}) = 0.085\big(1 + \sigma(\nu_{\mathrm{eff}})^{-1.4}\big)^{-0.5}$$
  clamped to $[1.08, 1.90]\ \mu\mathrm{m}^{-1}$, used for PSF/LSF selection (`nu_eff_used_in_astrometry`) and as a Gaussian prior on the fitted `pseudocolor` ($\hat{\nu}_{\mathrm{eff}}$). See [[Six-parameter and two-parameter solutions in Gaia DR4, pseudocolour prior and Galactic prior fallback]].

## 7. Processing Steps, Solvers, Reference Frame, and Acceleration Solutions (Sect. 4.4)

### 7.1 Primary Selection, Hybrid CG Solver, and Outer Loop (Sects. 4.4.1, 4.4.2, 4.4.5, 4.4.6)
- **Primaries (p. 358):** HEALPix level 7, $20 \times 100$ $(G, \nu_{\mathrm{eff}})$ bins per cell, 5-18 best sources/bin by astrometric weight, 75% of all $G < 13$ stars, plus reference-frame quasars. Pre-conditions (Table 4.5): colour available, `ruwe` $< 1.5$, `ipd_frac_multi_peak` $< 3$, `ipd_gof_harmonic_amplitude` $< 2$, relegation factor $< 25$, `visibility_periods_used` $\ge 10$. Total: **27 032 984 primaries**.
- **Primary solution scale (p. 360):** ~164 million unknowns (135M source, 20M attitude, 5.7M calibration, 3.0M global) + ~30M corrective-attitude parameters, fitted to ~18.4 billion elementary observations (redundancy $\sim 112$).
- **Hybrid SI-CG solver (pp. 364-365):** Runs Simple Iteration (SI) until outlier weights settle, then switches to Conjugate Gradients (CG) with a Gauss-Seidel preconditioner (~2x faster than Accelerated SI, ~4x faster than SI).
- **Outer AGIS-PhotPipe-IDU loop (pp. 366-367):** Five LSF/DIPD runs and six AGIS runs alternated in Cycle 4; final iteration updates were $\sim 2\ \mu\mathrm{as}$ (AL attitude), $\sim 1\ \mu\mathrm{as}$ (calibration), and $\sim 0.4\ \mu\mathrm{as}$ (primary parallaxes).

![gdr4 doc03 outer loop](../../../assets/images/gdr4_doc03_outer_loop.png)
*Fig. 4.15 of the DR4 documentation, p. 367. Outer Cycle 4 iteration loop between IDU (centroids & cross-match), AGIS (astrometry, attitude, calibration), and PhotPipe (colours & fluxes).*

### 7.2 Secondary Solution, Acceptance Criteria, and New Flags (Sect. 4.4.3)
Processed nearly **115 billion FoV transits**, yielding **2.72 billion converged AGIS solutions** (`astro_pipeline=3` in `all_source_astrometry`): **1 855 million 6p** (`astrometric_params=95`) and **865 million 2p** (`astrometric_params=3`) (p. 362). There are **no 5p solutions** in DR4.
- **6p acceptance (Eq. 4.124, p. 362):** $N_{\mathrm{vpu}} \ge 8$ and $\sigma_{5d,\max} < 50\ \mathrm{mas}$ (with $T = 5.49076\ \mathrm{yr}$; relaxed from DR3's $N_{\mathrm{vpu}} \ge 9$ and magnitude-dependent $\sigma_{5d,\max}$). Failing sources get a 5p fit with a Galactic prior and publish only $(\alpha, \delta)$ as 2p (`gaia_source` requires $N_{\mathrm{tr,astr}} \ge 5$ and $\sigma_{\mathrm{pos,max}} < 100\ \mathrm{mas}$, Eq. 4.125). **Never combine 2p catalogue positions directly with external epochs** (no covariances published and Galactic prior is mixed in); use `epoch_astrometry` instead (p. 362).
- **AC inner loop (p. 361):** Two iterations recompute AC coordinate $\mu$ so `epoch_astrometry` matches AGIS.
- **`blended_flag` (p. 361):** `0` = non-blended transits only; `1` = blended transits only; `2` = mixed (**14.1 million** sources, expected mostly poor). Per-transit flag is `blended` in `epoch_astrometry`; count is `blended_transits`.
- **`quality_flag` and `duplicated_source` (pp. 361-363):** Bitwise `quality_flag=0` means high confidence (required for AGIS solutions to enter `gaia_source`). Duplicate radius tightened from $0.18''$ (DR3) to **$0.12''$** (DR4).
- **`unreliable_astrometry` (pp. 363-364):** New warning flag against spurious 6p solutions caused by inconsistent cross-matches down to $\sim 0.15''$. Flags **23.97%** of high-confidence 6p solutions (median $G^\ast = 20.7$-$20.9$), but only **0.6%** at $G < 16$ and **1.7%** at $G < 18$. Undefined (`NULL`) for `astro_pipeline != 3` or `quality_flag > 0`; `false` for accepted 2p. Note that 8% of validated frame-rotator quasars are flagged, so ignore it when external validation exists; otherwise it "could advantageously replace a conventional cut based on `ruwe` or `astrometric_gof_al`". See [[all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4]].

### 7.3 Reference Frame Alignment and Gaia-CRF4 (Sects. 4.4.7 & 4.4.8)
> [!math]- Derivation: Small-angle frame rotation, spin, and Galactic acceleration glide (pp. 368-370)
> Relative to ICRS ($C$), the AGIS frame $\tilde{C}$ has small-angle offset $\boldsymbol{\varepsilon}(t) = \boldsymbol{\varepsilon}_0 + (t - t_{\mathrm{ep}})\boldsymbol{\omega}$ giving $C = \tilde{C} + \boldsymbol{\varepsilon}\times\tilde{C}$. Solving for spin $\boldsymbol{\omega}$ jointly with the Solar System's Galactic acceleration glide $\mathbf{a} = \mathbf{g}/c$ avoids biasing $\boldsymbol{\omega}$ (Eq. 4.133, p. 370):
> $$\begin{bmatrix} \tilde{\mu}_{\alpha*} \\ \tilde{\mu}_\delta \end{bmatrix} = \begin{bmatrix} -\sin\delta\cos\alpha & -\sin\delta\sin\alpha & \cos\delta & -\sin\alpha & \cos\alpha & 0 \\ \sin\alpha & -\cos\alpha & 0 & -\sin\delta\cos\alpha & -\sin\delta\sin\alpha & \cos\delta \end{bmatrix} \begin{bmatrix} \omega_X \\ \omega_Y \\ \omega_Z \\ a_X \\ a_Y \\ a_Z \end{bmatrix}$$

- **Orientation $\boldsymbol{\varepsilon}_0$:** ICRF3 S/X radio sources (4536 total, 3262 counterparts, **2835 used**, 427 = 13% rejected; ICRF3 positions propagated J2015.0 to J2017.5 for Galactic acceleration) (p. 306, p. 370).
- **Spin $\boldsymbol{\omega}$:** 1 883 052 quasar candidates (text on p. 370 states both "1 883 052 were actually used" and "8766 (~0.5%) were rejected", check p. 370). New in DR4: frame alignment is determined from **6p secondary-mode** solutions of the primaries, and the primary attitude is rotated before the main secondary run so primary 5p vs secondary 6p frame offsets vanish (p. 370).
- **`gaia_crf4` (Table 4.6, p. 372):** Built from 47 QSO catalogues (IDs 0-47, 11 from Gaia/DPAC), coded as bits in `found_in_catalogue` and `catalogue_id`. See [[Gaia-CRF4, quasars fix the spin and ICRF3 radio sources fix the orientation of the Gaia frame]] and [[DPACP-309_Global_Patterns_in_the_Quasar_Proper_Motions]].

### 7.4 Acceleration Solutions (Sect. 4.4.9)
Unlike DR3 (which pre-selected bad single-star fits inside NSS), DR4 ran the **10-parameter** (5p + pseudocolour + 2D acceleration + 2D jerk; `astrometric_params = 2015`) secondary solution at TU Dresden for **2.793 billion sources**, obtaining **1.716 billion valid 10p solutions** (no 7p/acceleration-only solutions were run) (pp. 371-374). A **10p release candidate** of **14 253 041 sources** (p. 373; p. 374 prints 14.23 million, check) was delivered to NSS using six cuts: $\varpi > 0.5\ \mathrm{mas}$ ($d < 2\ \mathrm{kpc}$), $G < 18$, $3\sigma$ 2D acceleration or jerk, `visibility_periods_used` $> 11$, 9D error ellipsoid max semi-axis $< 100\ \mathrm{mas}$, and $\varpi/\sigma_\varpi > 20$ (leaving only ~0.4% / ~60 000 suspiciously large $> 1.1\ \mathrm{au\ yr}^{-2}$ cases) (pp. 373-374).

## 8. Astrometric Epoch Data (Sect. 4.5)

### 8.1 Epoch Astrometry and Local Plane Coordinates (Sect. 4.5.1)
Published for the first time in three tables: `epoch_astrometry`, `bright_source_epoch_astrometry`, and `crowded_field_epoch_astrometry` (DataLink) (p. 379). Rows give SM and AF centroids as **Local Plane Coordinates (LPCs)** representing **Gaia-centric coordinate directions** (freed from attitude, geometric/chromatic calibration, aberration, and Solar System light bending; valid to $\mu\mathrm{as}$ within $\sim 1'$ of tangent point $(\alpha_0, \delta_0)$ at J2017.5) (pp. 375-376). Thus you **cannot** use them to fit Gaia's orbit, planetary masses, or instrument calibration, but you **can** fit parallax, proper motion, accelerations, Keplerian orbits (with/without RVs/photometry), VIMs, and microlensing.

![gdr4 doc03 lpc scan angle](../../../assets/images/gdr4_doc03_lpc_scan_angle.png)
*Fig. 4.16 of the DR4 documentation, p. 377. Celestial LPCs $(a, d)$ (East, North) and scan-aligned LPCs $(w, z)$ related by scan position angle $\theta$ ($+w$ along scan, $+z$ across scan).*

> [!math]- Derivation: Gnomonic projection $(a, d) \leftrightarrow (w, z)$ and Keplerian orbit model (pp. 377-378)
> For coordinate direction $\mathbf{c}$ near reference triad $[\mathbf{p}_0, \mathbf{q}_0, \mathbf{r}_0]$ (Eqs. 4.134-4.142):
> $$a = \frac{\mathbf{p}_0'\mathbf{c}}{\mathbf{r}_0'\mathbf{c}}, \qquad d = \frac{\mathbf{q}_0'\mathbf{c}}{\mathbf{r}_0'\mathbf{c}}, \qquad \begin{cases} w = a\sin\theta + d\cos\theta \\ z = -a\cos\theta + d\sin\theta \end{cases}$$
> With $s = \sin\theta$, $c = \cos\theta$, Roemer-corrected time $t_B = t + \mathbf{r}_0'\mathbf{b}_G(t)/c$, parallax factors $f_w = f_a s + f_d c$, $f_z = -f_a c + f_d s$, and Thiele-Innes orbital elements $(A, B, F, G)$ with elliptical rectangular coordinates $(X(t_B), Y(t_B))$:
> $$w = s\,a_T + c\,d_T + (t_B - T)(s\,\mu_{\alpha*} + c\,\mu_\delta) + f_w\varpi + X(cA + sB) + Y(cF + sG)$$
> $$z = -c\,a_T + s\,d_T + (t_B - T)(-c\,\mu_{\alpha*} + s\,\mu_\delta) + f_z\varpi + X(sA - cB) + Y(sF - cG)$$
> Note that $w$ and $z$ errors are uncorrelated (and $\sigma_z \gg \sigma_w$), whereas $a$ and $d$ errors are strongly correlated.

- **SM caveat (Sect. 4.5.1.4, pp. 379-380):** SM centroid uncertainties (`centroidPosErrorAl`) are clearly underestimated (especially $G < 10$, no SM calibration excess noise); **avoid SM centroids whenever possible** or estimate an empirical inflation factor.
- **`Gaiasupdate` (Sect. 4.5.1.5, p. 380):** Open-source Python package on ESA Cosmos that fetches `epoch_astrometry`, reproduces the `all_source_astrometry` single-star fit, and serves as a template for custom orbital/external-data models. See [[Gaia DR4 epoch astrometry, local plane coordinates w and z and the scan angle theta]] and [[Fitting Gaia DR4 epoch astrometry yourself, observation variance and the Gaiasupdate tool]].

### 8.2 Epoch Images and Onboard Detections (Sects. 4.5.2 & 4.5.3)
- **`epoch_image` (pp. 380-383):** Pre-calibrated $I \times L$ SM/AF windows with affine shear coordinates $w_{i,l} = w_{0,0} + i\Delta w + l c_w$, $z_{i,l} = z_{0,0} + l\Delta z + i v_z$ (Eq. 4.144). Calibration is **"purely geometric"** (no colour/magnitude terms, since individual pixels lack a single colour/magnitude). DPAC strongly warns that quantitative use requires enormous effort and is unsupported; check `gaia_source_environment`, `residual_image`, `galaxy_candidates`, and `grav_lens_combination` first.
- **`onboard_detection_af_xp` (pp. 383-384):** All confirmed SM+AF1 onboard detections (~$3\times 10^{11}$ rows, TAP), including deleted/un-downlinked/spurious detections and Virtual Objects. Coordinates are 4-byte floats (~0.18 arcsec AC sample precision; worst-case 110 mas at $\alpha > 256^\circ$) representing coordinate directions. Practical use: check what was in the **other FoV** at the same `transitId` (same time, row, pixel) to diagnose `epoch_astrometry` outliers!

## 9. Results: Astrometric Properties of Gaia DR4 (Sect. 4.6)
"Core astrometry" (`astro_pipeline=3` and `quality_flag=0` in `all_source_astrometry`) comprises **1 982 430 065 sources**: **1 835 244 762 6p** (of which **439 906 205 = 23.97%** have `unreliable_astrometry=true`, median $G^\ast = 20.9$) and **147 185 303 2p** (median $G^\ast = 21.1$) (p. 385).

### 9.1 Formal Uncertainties and Summary Statistics (Tables 4.7 & 4.8, pp. 386-388)
Table 4.7 (1835 million 6p sources, p. 386):

| Quantity | $G^\ast = 9$-$12$ | 13 | 15 | 17 | 18 | 19 | 20 | 21 | Unit |
|---|---|---|---|---|---|---|---|---|---|
| 6p fraction | 99.98 | 99.95 | 99.98 | 99.94 | 99.90 | 99.75 | 97.81 | 69.30 | % |
| $\sigma_\alpha$ at J2017.5 | 0.0067 | 0.0070 | 0.0150 | 0.0398 | 0.071 | 0.141 | 0.315 | 1.549 | mas |
| $\sigma_\delta$ at J2017.5 | 0.0056 | 0.0056 | 0.0122 | 0.0327 | 0.058 | 0.111 | 0.243 | 1.415 | mas |
| $\sigma_\varpi$ | 0.0084 | 0.0086 | 0.0188 | 0.0503 | 0.089 | 0.171 | 0.372 | 1.956 | mas |
| $\sigma_{\mu_{\alpha\ast}}$ | 0.0046 | 0.0048 | 0.0101 | 0.0268 | 0.048 | 0.096 | 0.216 | 1.024 | $\mathrm{mas\ yr}^{-1}$ |
| $\sigma_{\mu_\delta}$ | 0.0039 | 0.0040 | 0.0085 | 0.0228 | 0.040 | 0.080 | 0.176 | 0.968 | $\mathrm{mas\ yr}^{-1}$ |
| $\sigma_{\hat{\nu}_{\mathrm{eff}}}$ | 0.0014 | 0.0016 | 0.0037 | 0.0099 | 0.017 | 0.032 | 0.057 | 0.083 | $\mu\mathrm{m}^{-1}$ |
| Median `astrometric_gof_al` ($z_R$) | 0.928 | 0.655 | 0.432 | 0.438 | 0.409 | 0.409 | 0.378 | 0.426 | dimensionless |
| Median `ruwe` ($u_R$) | 1.024 | 1.017 | 1.011 | 1.011 | 1.011 | 1.011 | 1.011 | 1.024 | dimensionless |
| Median $\epsilon_R$ (for $z_R > 2$) | 0.157 | 0.132 | 0.151 | 0.267 | 0.425 | 0.874 | 2.034 | 5.019 | mas |
| Mean `visibility_periods_used` | 39.6 | 39.0 | 38.4 | 37.4 | 36.9 | 35.3 | 31.6 | 12.7 | count |
| Mean FoV transits / good AL obs | 85.3 / 748 | 83.1 / 728 | 82.3 / 719 | 80.2 / 701 | 79.0 / 690 | 74.3 / 649 | 64.1 / 559 | 16.9 / 145 | count |
| `ipd_frac_high_gof` (new in DR4) | 5.3 | 3.2 | 8.0 | 6.9 | 0.9 | 0.6 | 0.2 | 0.2 | % |
| `unreliable_astrometry` = true | 0.4 | 0.5 | 0.7 | 1.7 | 3.0 | 5.7 | 16.0 | 97.5 | % |

- For the 147M 2p sources (Table 4.8, p. 387), median positional uncertainties are 4-29 mas, mean `visibility_periods_used` is 5.4-7.5, and `ipd_frac_multi_peak` reaches 55.5% at $G^\ast = 15$ (many bright 2p sources are unresolved/close multiples).
- **Underestimation of formal errors (p. 388):** Formal uncertainties are underestimated by a factor **1.05 to 1.3** (smallest uncertainties occur in the ecliptic polar caps $\lvert\beta\rvert > 45^\circ$). See [[Gaia DR4 formal astrometric uncertainties are underestimated by a factor 1.05 to 1.3]].
- **Four bright primary outliers (pp. 387-388):** $\epsilon$ Aur (`205499655244862208`), $\gamma$ Sge (`1823067317718285440`), $\delta$ Sgr (`4049506483413484672`), and $\sigma$ Lib (`6227443304915069056`), $G = 2.31$-$2.90$, were the only primaries in the $G < 3.0$ calibration-excess-noise bin, causing $\epsilon_c$ to over-fit single residuals (effective L1 fit) and making their formal errors and `ruwe` an order of magnitude too small. Refit them from `epoch_astrometry`.

![gdr4 doc03 parallax uncertainty](../../../assets/images/gdr4_doc03_parallax_uncertainty.png)
*Fig. 4.21 of the DR4 documentation, p. 388. Formal parallax uncertainty vs $G^\ast$ for all 6p (left), `unreliable_astrometry=false` (middle), and `true` (right). White curves: 10th, 50th, 90th percentiles. The four bottom-left outliers are the $G < 3$ bright primaries.*

### 9.2 Systematic Errors: Parallaxes and Proper Motions (Sect. 4.6.3)
- **Global parallax zero point (pp. 389-390):** Median parallax of 1.88M Gaia-CRF4 quasars is **$-46\ \mu\mathrm{as}$** in DR4 (vs $-20\ \mu\mathrm{as}$ in DR3, $-28\ \mu\mathrm{as}$ in DR2), partly because $\delta C_{1,0}$ was fixed to zero. The column `tentative_parallax_bias` in `gaia_source` gives $Z(G^\ast, \tilde{\nu}_{\mathrm{eff}}, \alpha, \delta)$ from Lindegren et al. (2026): 20-30 $\mu\mathrm{as}$ more negative than DR3 on average, but with a **much weaker colour dependence**, especially for $G^\ast < 13$. See [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]].
- **Proximity bias (pp. 391-392):** New effect noted in DR4: systematic parallax bias up to **$\sim 13\ \mu\mathrm{as}$** between components separated by $< 1''$; much smaller beyond $\sim 2''$, and possibly absent for $G^\ast < 13$.

![gdr4 doc03 qso parallax](../../../assets/images/gdr4_doc03_qso_parallax.png)
*Fig. 4.22 of the DR4 documentation, p. 389. Parallaxes of 1.88M Gaia-CRF4 quasars in four magnitude bins, systematically shifted negative relative to zero.*

![gdr4 doc03 qso maps](../../../assets/images/gdr4_doc03_qso_maps.png)
*Fig. 4.23 of the DR4 documentation, p. 390. Smoothed ($5^\circ$) maps of 796 445 quasars ($G^\ast < 20$), DR4 (left) vs DR3 (right): parallax (top), $\mu_{\alpha\ast}$ (middle), $\mu_\delta$ (bottom). Proper-motion systematics fall dramatically and reveal the Galactic acceleration glide.*

![gdr4 doc03 lmc maps](../../../assets/images/gdr4_doc03_lmc_maps.png)
*Fig. 4.24 of the DR4 documentation, p. 391. Small-scale ($0.1^\circ$ smoothing) LMC parallax maps, DR4 (left) vs DR3 (right), for $G = 16$-$18$ (top, 826k stars) and $G = 18$-$20$ (bottom, 6.38M stars). Small-scale RMS drops by a factor of 0.3-0.4.*

Table 4.9 (p. 392), RMS systematic errors in DR4 (DR3 in brackets):

| Sample | Angular scales | Parallax ($\mu\mathrm{as}$) | Proper motion ($\mu\mathrm{as\ yr}^{-1}$) |
|---|---|---|---|
| QSO | $> 10^\circ$ | 7.1 (7.7) | 3.2 (8.0) |
| QSO | $> 7^\circ$ | 7.5 (8.2) | 3.4 (9.1) |
| QSO | $> 5^\circ$ | 7.7 (8.7) | 3.5 (9.9) |
| QSO | $> 3^\circ$ | 8.0 (9.5) | 3.7 (11.0) |
| QSO | $> 2^\circ$ | 8.0 (10.1) | 3.8 (11.8) |
| QSO | $> 1^\circ$ | 8.0 (11.6) | 4.1 (13.4) |
| LMC ($G = 16$-$18$) | $0.1$-$4.5^\circ$ | 2.9 (7.3) | n/a |
| LMC ($G = 18$-$20$) | $0.1$-$4.5^\circ$ | 3.5 (11.4) | n/a |

Subtracting the Galactic acceleration ($5\ \mu\mathrm{as\ yr}^{-1}$ towards the Galactic centre) reduces the $5^\circ$ QSO proper-motion RMS from $3.5$ to **$2.8\ \mu\mathrm{as\ yr}^{-1}$**. The LMC small-scale RMS ($\sim 3\ \mu\mathrm{as}$) may be optimistic for low ecliptic latitudes ($\lvert\beta\rvert \lesssim 45^\circ$) because the LMC sits near the south ecliptic pole ($\beta \simeq -85^\circ$) (pp. 391-392).

### 9.3 Angular Resolution and Filtering (Sects. 4.6.4 & 4.6.5)
Thanks to Cycle 4 IDU-DIPD improvements, DR4 resolves many more close pairs at **$0.15$-$0.6''$** (minimum separation **$0.12''$**), mostly as full 6p-6p pairs (Fig. 4.25), revealing Opik's law and the equal-magnitude twin excess at $0.3$-$1''$ (pp. 392-393).

![gdr4 doc03 resolution pairs](../../../assets/images/gdr4_doc03_resolution_pairs.png)
*Fig. 4.25 of the DR4 documentation, p. 393. Neighbours within $5''$ of 2.79M core astrometry sources at $G^\ast = 15 \pm 0.05$, split by solution type (6p-6p, 6p-2p, 2p-6p, 2p-2p). Close pairs down to $0.12''$ are resolved primarily as 6p-6p.*

## 10. Using It (ADQL & Python)
High-quality core astrometry subset following Sect. 4.6.5 (p. 394, untested):
```sql
-- Untested (filtering example from DR4 doc Sect. 4.6.5, p. 394)
SELECT source_id, ra, dec, parallax, pmra, pmdec,
       ruwe, astrometric_gof_al, astrometric_excess_noise,
       unreliable_astrometry, blended_flag
FROM gaiadr4.all_source_astrometry
WHERE astro_pipeline = 3
  AND quality_flag = 0
  AND astrometric_params = 95
  AND blended_flag = 0
  AND astrometric_gof_al < 8
  AND astrometric_sigma5d_max < 5
```
Note: `gaia_source` uses `astrometry_origin` to track when NSS/SEA/bright/crowded-field solutions replace AGIS, and includes `tentative_parallax_bias`. For `epoch_astrometry` orbit fitting (Eq. 4.25, p. 322, and Eq. 4.141, p. 378, untested):
```python
# Untested (from DR4 doc Eq. 4.25 p. 322 and Eq. 4.141 p. 378)
# To reproduce AGIS single-star fit:
var_agis = centroid_pos_error_al**2 + agis_source_excess_noise**2
# To fit a binary or exoplanet orbit (drop excess noise, exclude SM CCDs):
var_orbit = centroid_pos_error_al**2
```

## 11. Comparison with Gaia DR3
| Aspect | Gaia DR3 | Gaia DR4 |
|---|---|---|
| Time span & reference epoch | 34 months, J2016.0 TCB | 66 months (2014-07-25 to 2020-01-20), **J2017.5 TCB** |
| Solution types | 5p, 6p, 2p | **6p (`astrometric_params=95`) and 2p (`3`) only**; no 5p |
| Public astrometric products | 2 (`gaia_source`, CRF3) | **24** (incl. `all_source_astrometry`, `epoch_astrometry`, `epoch_image`, `onboard_detection_af_xp`) |
| `ruwe` / `astrometric_gof_al` / `excess_noise` | $u_S$, $z_S$, raw $\epsilon$ + `_sig` | **Rescaled** $u_R$, $z_R$, $\epsilon_R$; `_sig` removed (use $\max(0, z_R)$) |
| Secondary weighting | Huber | **Heaviside step** ($w_l \in \{0, 1\}$, exact $\nu$) |
| 6p acceptance | $N_{\mathrm{vpu}} \ge 9$, mag-dependent $\sigma_{5d,\max}$ | $N_{\mathrm{vpu}} \ge 8$, $\sigma_{5d,\max} < 50\ \mathrm{mas}$ + new `unreliable_astrometry` |
| Duplicate radius / resolution | $0.18''$ | **$0.12''$**; many more pairs at $0.15$-$0.6''$ |
| Global parallax zero point | $-20\ \mu\mathrm{as}$ | **$-46\ \mu\mathrm{as}$** ($\delta C_{1,0} = 0$), but weaker colour dependence |
| Small-scale parallax / PM systematics | LMC 7.3-11.4 $\mu\mathrm{as}$; QSO PM 8.0-13.4 $\mu\mathrm{as\ yr}^{-1}$ | **LMC 2.9-3.5 $\mu\mathrm{as}$; QSO PM 3.2-4.1 $\mu\mathrm{as\ yr}^{-1}$** (0.3-0.4x) |
| Acceleration solutions | Pre-selected in NSS | **10p (accel + jerk) run on 2.79B sources in AGIS**; 14.25M delivered to NSS |

## 12. Caveats and Known Limitations
- **Global parallax zero point ($-46\ \mu\mathrm{as}$)** and **proximity bias** (up to $\sim 13\ \mu\mathrm{as}$ for pairs $< 1''$); always consult `tentative_parallax_bias` (pp. 389-392).
- **Formal errors underestimated by 1.05 to 1.3x**, plus four $G < 3$ bright primaries ($\epsilon$ Aur, $\gamma$ Sge, $\delta$ Sgr, $\sigma$ Lib) whose formal errors and `ruwe` are an order of magnitude too small (p. 388).
- **SM epoch astrometry uncertainties underestimated** (especially $G < 10$); avoid SM centroids where possible (p. 380).
- **2p positions** cannot be combined directly with external epochs due to missing covariances and the Galactic prior (p. 362).
- **Filtering bias:** Strict cuts (`astrometric_gof_al < 8`, `blended_flag = 0`, `unreliable_astrometry = false`) remove real binaries, crowded-field stars, and 8% of valid quasars (p. 364, p. 394).
- **Epoch images** use purely geometric calibration and are not supported for quantitative analysis by DPAC (pp. 382-383).
- **Two minor doc inconsistencies to check:** p. 370 says 1 883 052 quasars were used AND 8766 rejected; p. 373 says 14 253 041 10p candidates while p. 374 says 14.23 million (check pp. 370, 373-374).

## 13. Thesis Angle
For an exoplanet and astrometry thesis:
- **Sample selection:** Start from `gaia_source` (for optimal NSS/SEA solutions) or `all_source_astrometry` (`astro_pipeline=3`, `quality_flag=0`) for pure single-star AGIS baselines. Do **not** blindly reuse DR3 `ruwe < 1.4` cuts without checking DR4's rescaled `ruwe` ($u_R$) and `astrometric_gof_al` ($z_R$) distributions; use `unreliable_astrometry = false` and `blended_flag = 0` for clean single-star control samples, and keep high-$z_R$ / NSS stars as exoplanet/binary targets.
- **Custom orbit fitting:** Download `epoch_astrometry` via DataLink, drop SM CCDs and `blended = true` transits, use `centroid_pos_error_al**2` (dropping `agis_source_excess_noise`), apply `tentative_parallax_bias` at the epoch level (as in [[DPACP-226_High-Accuracy_Dynamics]]), and check `onboard_detection_af_xp` at matching `transitId` if an outlier epoch might be a bright star in the other FoV.

## Points to remember
- Gaia DR4 spans 66 months (2014-07-25 to 2020-01-20), reference epoch **J2017.5 TCB**, with **24 public astrometric products** including `all_source_astrometry` (~2.8B), `gaia_source` (~2.0B), `epoch_astrometry`, `epoch_image`, and `onboard_detection_af_xp` (~$3\times 10^{11}$).
- AGIS solves ~164M unknowns on **27.03M primaries** using a hybrid SI-CG solver (and 5-6 outer IDU-PhotPipe-AGIS loops), then runs a single secondary update on 2.72B sources.
- Every accepted full solution in DR4 is **six-parameter** (`astrometric_params=95`, pseudocolour with Gaussian prior); there are no 5p solutions. Failing sources fall back to Galactic-prior **2p** positions (`3`), which cannot be combined directly with external epochs.
- Secondary solutions use **Heaviside weights** ($w_l \in \{0, 1\}$), making degrees of freedom $\nu = n_{\mathrm{good}} - 6$ exact; AC data are ignored in the source update.
- `ruwe` ($u_R$), `astrometric_gof_al` ($z_R$), and `astrometric_excess_noise` ($\epsilon_R$) are all **rescaled** in DR4; `astrometric_excess_noise_sig` is gone (use $\max(0, z_R)$).
- `unreliable_astrometry` flags 23.97% of high-confidence 6p solutions (median $G^\ast = 20.7$-$20.9$; only 0.6% at $G < 16$) against spurious cross-match solutions.
- Global parallax zero point is **$-46\ \mu\mathrm{as}$** (worse than DR3's $-20\ \mu\mathrm{as}$ because $\delta C_{1,0} = 0$), but `tentative_parallax_bias` has much weaker colour dependence; proximity bias reaches $\sim 13\ \mu\mathrm{as}$ for pairs $< 1''$.
- Small-scale parallax systematics (LMC 2.9-3.5 $\mu\mathrm{as}$) and QSO proper-motion systematics (3.2-4.1 $\mu\mathrm{as\ yr}^{-1}$) improved by a factor of 2.5-3.3 over DR3; formal uncertainties remain underestimated by 1.05-1.3x.
- `epoch_astrometry` gives scan-aligned Local Plane Coordinates $(w, z)$ representing coordinate directions (aberration & light bending removed) with scan angle $\theta$ and parallax factor $f_w$; avoid SM centroids, drop `agis_source_excess_noise` when fitting orbits, and use `Gaiasupdate` as a starting point.
- 10p acceleration+jerk solutions (`astrometric_params=2015`, orthogonalised with $T_A = 1.5\ \mathrm{yr}$, $T_B = 2.0\ \mathrm{yr}$) were computed for 1.716B sources in AGIS, with 14.25M delivered to NSS.
- Reference frame: 2835 ICRF3 S/X sources fix orientation, ~1.88M quasars fix spin jointly with the Galactic acceleration glide, using 6p secondary-mode primary solutions before the main secondary run.
- Minimum angular resolution tightened to **$0.12''$** with many more 6p-6p pairs at $0.15$-$0.6''$.

## Questions to check yourself
1. Why does Gaia need two fields of view separated by a basic angle, and why is DR4's global parallax zero point ($-46\ \mu\mathrm{as}$) worse than DR3's ($-20\ \mu\mathrm{as}$)?
2. Trace the four reference systems from BCRS to CCD pixels and state which physical model connects each pair.
3. How is DR4 `ruwe` ($u_R$) computed from $\chi^2$, and why is a DR3 threshold of 1.4 not automatically valid in DR4?
4. What are the acceptance criteria for a 6p solution in DR4, what is published if they fail, and why can 2p positions not be combined directly with external epochs?
5. Why are $T_A = 1.5\ \mathrm{yr}$ and $T_B = 2.0\ \mathrm{yr}$ introduced in the 10p acceleration/jerk model, and what epochs do the tabulated position and proper motion represent?
6. Which two extragalactic sets fix the orientation and spin of the Gaia frame, what six parameters are solved in Eq. 4.133, and what changed in DR4's frame-alignment procedure?
7. Write $w$ for a single star plus Keplerian orbit in local plane coordinates. What physical effects are already removed from $w$, and what observation variance should you use to (a) reproduce AGIS vs (b) fit an exoplanet orbit?
8. Why are SM centroids discouraged in `epoch_astrometry`, and why do `epoch_image` windows use a "purely geometric" calibration?
9. What happened to the four bright primary stars ($\epsilon$ Aur, $\gamma$ Sge, $\delta$ Sgr, $\sigma$ Lib) in Fig. 4.21?
10. How can `onboard_detection_af_xp` help diagnose an anomalous outlier in `epoch_astrometry`?

> [!example]- Answers
> 1. Measuring stars simultaneously across a large basic angle ($\sim 106.5^\circ$) yields absolute parallaxes rather than relative ones. In DR4, the calibration term $\delta C_{1,0}\propto\cos\Omega$ (degenerate with global parallax) was constrained to zero rather than fitted, shifting the global zero point to $-46\ \mu\mathrm{as}$ (p. 350, p. 390).
> 2. BCRS $\xrightarrow{\text{GREM}}$ CoMRS $\xrightarrow{\text{Attitude}}$ SRS $\xrightarrow{\text{Geometric model + time ephemeris}}$ CCD pixels $(t_{\mathrm{obs}}, \mu)$ (Fig. 4.2, pp. 306-307).
> 3. From $\chi^2 \to u = \sqrt{\chi^2/\nu} \to u_S = u/u_0(G, \hat{\nu}_{\mathrm{eff}}) \to z_S = G(u_S;\nu) \to z_R = z_S/z_0(G) \to u_R = G^{-1}(z_R;\nu)$. Because DR4 rescales both the centre ($u_0$) and width ($z_0(G)$) using Heaviside weights, $u_R$ has a different tail distribution from DR3's $u_S$ (pp. 318-321).
> 4. $N_{\mathrm{vpu}} \ge 8$ and $\sigma_{5d,\max} < 50\ \mathrm{mas}$ (Eq. 4.124). Failing sources get a Galactic-prior 5p fit and publish only $(\alpha, \delta)$ as 2p (`astrometric_params=3`). They lack published covariances and mix the Galactic prior irrecoverably with Gaia data; use `epoch_astrometry` instead (pp. 362-363).
> 5. $T_A^2 \approx T^2/12$ and $T_B^2 \approx 3T^2/20$ orthogonalise acceleration against position and jerk against proper motion. The tabulated position is the midpoint of J2016.0 and J2019.0, and the proper motion is the mean over J2015.5-J2019.5 (p. 317).
> 6. 2835 ICRF3 S/X radio sources fix orientation $\boldsymbol{\varepsilon}_0$; ~1.88M quasars fix spin $\boldsymbol{\omega}$ solved jointly with Galactic acceleration $\mathbf{a}$ (6 unknowns: $\omega_X,\omega_Y,\omega_Z,a_X,a_Y,a_Z$). New in DR4: aligned using 6p secondary-mode primary solutions, then attitude is rotated before the main secondary run (p. 370).
> 7. $w = s a_T + c d_T + (t_B - T)(s\mu_{\alpha\ast} + c\mu_\delta) + f_w\varpi + X(cA + sB) + Y(cF + sG)$ (Eq. 4.141). Attitude, calibration, aberration, and Solar System light bending are already removed. Use `centroid_pos_error_al**2 + agis_source_excess_noise**2` to reproduce AGIS, and drop `agis_source_excess_noise` when fitting an orbit (p. 322, pp. 375-378).
> 8. SM uncertainties are underestimated (no SM calibration excess noise, Fig. 4.17). Individual pixels in `epoch_image` do not have a single well-defined colour or magnitude, so chromatic/magnitude calibration terms cannot be applied to them (p. 380, p. 382).
> 9. They were the only four primaries in the $G < 3.0$ calibration-excess-noise bin, so $\epsilon_c$ over-fitted single residuals, making their formal errors and `ruwe` an order of magnitude too small (pp. 387-388).
> 10. Matching `transitId` (time, row, pixel) in `onboard_detection_af_xp` reveals whether a bright star or spurious detection was simultaneously present in the other FoV on the focal plane (p. 384).

## Linked References
- [[AGIS, the Gaia astrometric global iterative solution as block-iterative least squares]]
- [[Gaia measures along-scan transit times, why only the one-dimensional AL coordinate carries the astrometry]]
- [[Standard model of stellar motion, the five astrometric parameters, Roemer delay and perspective acceleration]]
- [[Gaia DR4 acceleration solutions, a 10-parameter model with orthogonalised acceleration and jerk terms]]
- [[Gaia DR4 ruwe is a rescaled unit weight error, and why it differs from DR3 ruwe]]
- [[Astrometric excess noise in Gaia DR4, a rescaled additive misfit in mas]]
- [[Gaia basic angle, the BAM interferometer and the six-hour basic-angle variation]]
- [[Gaia attitude model, quaternion B-splines, micro-clanks and the corrective attitude]]
- [[Six-parameter and two-parameter solutions in Gaia DR4, pseudocolour prior and Galactic prior fallback]]
- [[all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4]]
- [[Gaia-CRF4, quasars fix the spin and ICRF3 radio sources fix the orientation of the Gaia frame]]
- [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]]
- [[Gaia DR4 formal astrometric uncertainties are underestimated by a factor 1.05 to 1.3]]
- [[Gaia DR4 epoch astrometry, local plane coordinates w and z and the scan angle theta]]
- [[Fitting Gaia DR4 epoch astrometry yourself, observation variance and the Gaiasupdate tool]]
- [[DPACP-290_Monitoring_the_Basic_Angle]]
- [[AVU-BAM_Basic_Angle_Monitoring_66_months]]
- [[DPACP-309_Global_Patterns_in_the_Quasar_Proper_Motions]]
- [[DPACP-226_High-Accuracy_Dynamics]]
- [[02_Simulated_Data_and_Pre-processing]]
- [[Annual stellar parallax]]
- [[Proper motion and stellar kinematics]]
- [[Unresolved binary flux contamination and Gaia RUWE]]
- [[Astrometric exoplanet detection and Gaia astrometry]]
- [[What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging]]
- [[Gaia DR4 exoplanet candidates, why the release waited and what to expect]]
- [[Gaia_DR4_MOC]]
