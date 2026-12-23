---
layout: "default"
title: "DPACP-226_High-Accuracy_Dynamics"
---
# DPACP-226 High-Accuracy Dynamics

## Metadata
- **Authors:** Gaia Collaboration, P. Kervella, P. Panuzzo, F. Arenou, L. Lindegren, F. Thevenin, S.A. Klioner, C. Babusiaux, et al.
- **Journal / ID:** Astronomy & Astrophysics, Gaia DR4 special issue, manuscript `output` (DPACP-226), dated November 26, 2026 (received 30 August 2026; accepted 25 November 2026).
- **PDF:** DR4-DPACP-226-High-accuracy-dynamics.pdf
- **Reference index:** [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read pages 1 to 21 (Sects. 1 to 6) and pages 34 to 35 (Tables A.7 and A.8) of DR4-DPACP-226-High-accuracy-dynamics.pdf in full (plus Figs. 16 and 18 on pp. 21-22). All numbers, equations, table entries, and caveats come directly from the PDF.

## Executive Summary
DPACP-226 demonstrates the scientific reach of individual-CCD Gaia DR4 `epoch_astrometry` by building the **Gaia Nearest Stars Dynamics (NSD)** catalogue for **359 sources** within 10 pc of the Sun (352 with $\varpi > 100\ \mathrm{mas}$, plus 7 ultimately found slightly beyond 10 pc; excluding 5 saturated bright stars handled in Delgado et al. 2026 and $\alpha$ Cen AB) (pp. 1-2). Modelling full 3D Cartesian trajectories with perspective acceleration, **light travel time (LTT)**, gravitational redshift (GS), convective blueshift (CS), epoch-level `tentative_parallax_bias`, and Hipparcos J1991.25 positions (for 131 stars), the study:
- measures Proxima Centauri's tangential velocity to **$\pm 33\ \mathrm{cm\ s}^{-1}$** ($23.82114 \pm 0.00032\ \mathrm{km\ s}^{-1}$) and matches geometric astrometric radial velocities to spectroscopic RVs within $-0.11 \pm 0.24\ \mathrm{km\ s}^{-1}$ across 34 unaccelerated stars (p. 1, pp. 6-7, p. 10);
- derives sub-percent, model-independent dynamical mass ratios for 28 resolved binaries and 2 hierarchical triples (Luhman 16 AB, GJ 65 AB jointly with VLTI/GRAVITY, 61 Cyg AB, 70 Oph AB, GJ 1245 B(AC)) (pp. 11-17, p. 34);
- detects photocentric orbital motion compatible with exoplanets around **19 single stars** ($5.2\ M_\oplus$ to $2.3\ M_{\mathrm{J}}$, $P = 60$-$5200\ \mathrm{d}$, including Proxima Cen, $\epsilon$ Eri, GJ 832, GJ 876, TZ Ari, GJ 3512, L 788-34, and the cool white dwarf EGGR 41), plus 5 long-period perturbation candidates and 5 bright-star 1-year saturation false positives (pp. 16-21, p. 35);
- proves that omitting LTT on high-velocity nearby stars like Barnard's Star creates a **spurious $1.43\ M_{\mathrm{J}}$ planet at $P = 32\ \mathrm{d}$** (p. 20, p. 22).

See also [[High-accuracy nearby-star astrometry and light-travel-time false positives in Gaia DR4]] and [[Astrometric reduction, the corrections between a measured position and a planet signal]].

## 1. Sample Selection and Ancillary Data (Sects. 1 & 2)
Based on the 10 pc census of Reyle et al. (2021, 373 stellar components), the study processes **359 sources** (~60 known binaries, 4 known triples). Five extremely bright stars ($\alpha$ CMa A / Sirius A, $\alpha$ CMi A / Procyon A, $\alpha$ Aql / Altair, $\alpha$ PsA / Fomalhaut A, $\alpha$ Lyr / Vega) are excluded because they live in `bright_source_epoch_astrometry` and require specialised processing; $\alpha$ Cen A and B are absent from DR4 global astrometry due to extreme brightness plus binarity (pp. 1-2).

### 1.1 Gaia DR4 Epoch Astrometry and Hipparcos Alignment (Sect. 2.1)
Individual CCD transits are taken from `epoch_astrometry` using: reference position $(\alpha_{\mathrm{ref}}, \delta_{\mathrm{ref}})$ at J2017.5 TCB, barycentric transit time $t_i = \texttt{obs\_time\_tcb}_i + \texttt{obs\_time\_bary\_corr}$, AL offset $w(t_i)$ and its uncertainty, parallax factor $f_w(t_i)$, scan angle $\theta(t_i)$, AL chromaticity factor $C_w = dw/d\nu_{\mathrm{eff}}$, and $\nu_{\mathrm{eff}}$ (p. 2).
- **Filtering:** Drops blended CCD transits, transits with individual uncertainty $> 5\times$ the FoV transit standard deviation across all 9 CCDs, and transits before **11 October 2014 02:54 UTC (JD 2456941.621855)** (end of 4th decontamination, matching AGIS start; this recovers ~1.5 months dropped by NSS pipelines) (p. 2).
- **Epoch-level parallax-bias correction (Eq. 1, p. 2):** Retrieves $\Delta\varpi$ (`tentative_parallax_bias`, measured minus true; typically $\approx -60\ \mu\mathrm{as}$, range $-75$ to $-18\ \mu\mathrm{as}$, uncertainty $2$-$4.8\ \mu\mathrm{as}$) from `all_source_astrometry` (ASA) and applies it directly to each transit:
  $$w_{\mathrm{corr}}(t_i) = w(t_i) - f_w(t_i)\,\Delta\varpi$$
- **Hipparcos J1991.25 positions:** Included for **131 sources (37%)** with clean 5-parameter solutions ($S_n = 5$; non-$S_n = 5$ binary solutions are rejected due to photocentric/flux-leakage biases; Hipparcos proper motions, parallaxes, and IAD are not used). Frame offset $\Delta_{H-G} = \mathbf{M}\boldsymbol{\epsilon}$ is removed using (Eqs. 2-4, p. 2):
  $$\boldsymbol{\epsilon} = (-0.401, -1.138, +0.335) \pm 0.004\ \mathrm{mas}$$

### 1.2 Physical Parameters and Kinematic Radial Velocities (Sects. 2.2 & 2.3)
- **Masses, radii, $T_{\mathrm{eff}}$:** Main-sequence stars use 2MASS $K_s$ + Mann et al. (2015) relations (or Gaia $G$ + Pecaut & Mamajek 2013 with $\pm 3\%$ mass/radius, $\pm 50\ \mathrm{K}$); white dwarfs and brown dwarfs come from literature/spectral-type relations (Tables A.3, A.4) (p. 2).
- **RV compilation (Sect. 2.3.1):** 62% of stars use Gaia DR4 RVS + DACE ground-based RVs (anchored to HARPS03 when available, with systematic floors of $\pm 50\ \mathrm{m\ s}^{-1}$ ESPRESSO, $\pm 80\ \mathrm{m\ s}^{-1}$ SOPHIE, $\pm 150\ \mathrm{m\ s}^{-1}$ Gaia RVS, $\pm 250\ \mathrm{m\ s}^{-1}$ HIRES/HAMILTON/APF/CES), 25% use Reyle et al. (2021), and 13% have no RV (6% very-low-mass M dwarfs, 5% WDs, 2% BDs) (p. 3).
- **Gravitational redshift (GS) and convective blueshift (CS) (Sects. 2.3.2 & 2.3.3, Eqs. 5-7, pp. 3-4):**
  $$v_{\mathrm{kin}} = v_{\mathrm{obs}} - v_{\mathrm{grav}} - v_{\mathrm{conv}}, \qquad v_{\mathrm{grav}} = \frac{GM}{Rc}$$
  $$v_{\mathrm{conv}} = \left[ 0.258\left(\frac{T_{\mathrm{eff}} - 4400\ \mathrm{K}}{1000\ \mathrm{K}}\right)^3 + 0.233 \right] v_{\mathrm{conv},\odot}, \qquad v_{\mathrm{conv},\odot} = -250 \pm 60\ \mathrm{m\ s}^{-1}$$
  For the Sun, $v_{\mathrm{grav},\odot} = +636\ \mathrm{m\ s}^{-1}$. For $T_{\mathrm{eff}} < 4000\ \mathrm{K}$ (82% of the 10 pc sample), $v_{\mathrm{conv}} = 0$; only 10% have $\lvert v_{\mathrm{conv}}\rvert > 100\ \mathrm{m\ s}^{-1}$ (max $-1.3 \pm 0.3\ \mathrm{km\ s}^{-1}$ for F-star $\gamma$ Pav). Note that Gaia RVS is calibrated against heterogeneous ground-based standard stars, so GS+CS are partially absorbed into its zero point (residual systematic $< 0.5\ \mathrm{km\ s}^{-1}$) (p. 3).

## 2. Astrometric Displacement Models and the NSD Catalogue (Sect. 3)

### 2.1 Linear, Acceleration, and Jerk Models with LTT (Sects. 3.1 & 3.2)
All three displacement models propagate 3D barycentric Cartesian coordinates $\mathbf{r}(t) = [\alpha(t), \delta(t), d(t)]$ to include perspective acceleration exactly, plus the light travel time (LTT) delay $\delta t$ (Eqs. 8-12, pp. 4-5):

> [!math]- Derivation: 3D displacement with LTT and projection to AL offset w(t) (pp. 4-5)
> With $\Delta t = t - t_0$ ($t_0 = \mathrm{J2017.5}$ TCB), the linear (6 free params + $\hat{\nu}$), constant-acceleration (+2 params $\gamma_{0,\alpha}, \gamma_{0,\delta}$), and jerk (+4 params including $J_{0,\alpha}, J_{0,\delta}$) models are:
> $$\mathbf{r}(t) = \mathbf{r}_0 + \boldsymbol{\mu}_0(\Delta t + \delta t) + \frac{1}{2}\boldsymbol{\gamma}_0(\Delta t + \delta t)^2 + \frac{1}{6}\mathbf{J}_0(\Delta t + \delta t)^3, \qquad \delta t \approx \frac{v_{\mathrm{rad},0}}{c}(t - t_0)$$
> Projecting $\Delta\alpha(t) = (\alpha(t) - \alpha_{\mathrm{ref}})\cos\delta_{\mathrm{ref}}$ and $\Delta\delta(t) = \delta(t) - \delta_{\mathrm{ref}}$ onto the Gaia scan angle $\theta(t)$ with chromaticity $C_w$ and evolving parallax $\varpi(t) = 1/d(t)$ gives (Eq. 12, p. 5):
> $$w(t) = \Delta\alpha(t)\sin\theta(t) + \Delta\delta(t)\cos\theta(t) + C_w(\nu_{\mathrm{eff}} - \hat{\nu}) + f_w(t)\,\varpi(t)$$
> Notice that $\varpi(t)$ is time-dependent via 3D Cartesian propagation, capturing secular parallax change $(d\varpi/dt)_{\mathrm{persp}}$ (e.g. $+33.996 \pm 0.020\ \mu\mathrm{as\ a}^{-1}$ for Barnard's Star, $+13.445 \pm 0.040\ \mu\mathrm{as\ a}^{-1}$ for Proxima Cen) (pp. 10-11).

- **Fitting procedure (Sect. 3.2):** 4-step Levenberg-Marquardt (`scipy.optimize.leastsq`): (1) fit 6 params with fixed $v_{\mathrm{spect}}$, (2) estimate jitter $\eta_{\mathrm{jit}} \le 1.5\ \mathrm{mas}$ from $\chi^2_{\min}$ and add in quadrature, (3) clip $> 3\sigma$ residual epochs ($< 1\%$ of data), (4) final fit with parameter uncertainties inflated so $\chi^2_{\mathrm{red}} = 1$.
- **Duplicate sources:** GJ 338 B appears under two `source_id`s (`1022456104850892928` and `1022456173572112512`); both epoch tables are fitted simultaneously with a single parameter set projected onto each record's $(\alpha_{\mathrm{ref}}, \delta_{\mathrm{ref}})$ (p. 6).

### 2.2 Astrometric Radial Velocities and Hipparcos-Gaia PMa (Sects. 3.3 & 3.4)
- **Astrometric RVs ($v_{\mathrm{astrom}}$):** Leaving $v_{\mathrm{rad}}$ free in the linear model measures RV purely geometrically from perspective acceleration. For **34 unaccelerated stars** ($\sigma(v_{\mathrm{astrom}}) < 10\ \mathrm{km\ s}^{-1}$, PMa S/N $< 5$, acceleration S/N $< 5$), $\Delta v = v_{\mathrm{astrom}} - v_{\mathrm{spect}} = \mathbf{-0.11 \pm 0.24\ \mathrm{km\ s}^{-1}}$ ($\chi^2_{\mathrm{red}} = 1.85$). Kapteyn's Star ($+244\ \mathrm{km\ s}^{-1}$) and Barnard's Star ($-111\ \mathrm{km\ s}^{-1}$) agree to **0.37%** and **0.08%** (pp. 6-7).
- **Hipparcos-Gaia DR4 PMa:** Computed over the 26.25-yr baseline (J1991.25 to J2017.5) for **125 stars (36%)**; **36 (29%)** have S/N $> 3$. Mean acceleration $\gamma_{\mathrm{PMa}} = 2\,\mathrm{PMa}/(t_{\mathrm{DR4}} - t_{\mathrm{Hip}}) = \mathrm{PMa}/13.125\ \mathrm{a}$ (Eq. 13) matches DR4 NSD accelerations ($\chi^2_{\mathrm{red}} = 0.49$, mean $\Delta\gamma = +0.059 \pm 0.256\ \mu\mathrm{as\ a}^{-2}$); outliers like BD-18 359 A ($4.9\sigma$) are strong-jerk systems (jerk S/N = 153) (p. 7).

![gdr4 p226 astrom rv](../../../assets/images/gdr4_p226_astrom_rv.png)
*Fig. 2 of DPACP-226, p. 6. Spectroscopic vs geometric astrometric radial velocities for 34 unaccelerated 10 pc stars ($\Delta v = -0.11 \pm 0.24\ \mathrm{km\ s}^{-1}$, $\chi^2_{\mathrm{red}} = 1.85$).*

![gdr4 p226 pma vs acc](../../../assets/images/gdr4_p226_pma_vs_acc.png)
*Fig. 3 of DPACP-226, p. 7. NSD DR4 angular acceleration norm vs Hipparcos-Gaia DR4 PMa acceleration ($\gamma_{\mathrm{PMa}} = \mathrm{PMa}/13.125\ \mathrm{a}$) for 125 stars. Outliers above the 1:1 line have strong jerk.*

### 2.3 The NSD Catalogue and Differences from ASA and NSS (Sects. 3.5 to 3.9)
The NSD catalogue published in the Gaia Archive contains **1074 rows** (3 models $\times$ 358 individual sources, plus Galactic $(u,v,w)$ and $(U,V,W)$) (pp. 7-8). Four systematic differences explain how NSD compares to `all_source_astrometry` (ASA) and NSS `acceleration_astro` (Sect. 3.7, pp. 8-9):
1. **LTT included** in NSD, omitted in ASA and NSS.
2. **Hipparcos J1991.25 position** included in NSD when available.
3. **Epoch convention (key for NSS comparison):** In NSS, acceleration/jerk terms are orthogonalised so that position is the mean over J2016.0/J2019.0 and proper motion over J2015.5/J2019.5 ([[03_Astrometric_Processing_AGIS\|doc Sect. 4.1.6]]). In NSD, all parameters are evaluated **instantly at J2017.5** (needed for PMa), causing a **$9\sigma$ median position difference** between NSS and NSD across 47 jerk stars (while parallaxes agree to $0.28\sigma$ and accelerations/jerks to $0.25$-$0.31\sigma$) and slightly larger NSD formal position/PM errors ($12\ \mu\mathrm{as}, 13\ \mu\mathrm{as\ a}^{-1}$ vs $7.6\ \mu\mathrm{as}, 5.1\ \mu\mathrm{as\ a}^{-1}$ in NSS).
4. **Parallax bias subtracted** in NSD, not subtracted in ASA/NSS. Across 333 stars in ASA vs NSD, parallaxes agree to $0.42\sigma$, positions to $1.1$-$1.2\sigma$, and proper motions to $1.8$-$2.2\sigma$ (57% of nearby stars have acceleration S/N $> 3$).

![gdr4 p226 asa nss nsd](../../../assets/images/gdr4_p226_asa_nss_nsd.png)
*Fig. 4 of DPACP-226, p. 9. Parameter comparison between ASA vs NSD (top, 333 stars) and NSS jerk vs NSD jerk (bottom, 47 stars). Parallaxes agree to $0.3$-$0.4\sigma$, whereas NSS vs NSD positions differ by $\sim 9\sigma$ due to orthogonalised vs instantaneous J2017.5 definitions.*

- **Individual benchmarks (Sects. 3.8 & 3.9):**
  - **Proxima Cen** ($1.302\ \mathrm{pc}$, Table 1, pp. 8-10): Linear Gaia DR4 agrees within $0.2$-$1.9\sigma$ with 47 HST/WFC3 epochs (Libralato et al. 2026); jerk model detects tangential acceleration at $3.8\sigma$, jerk at $2.6\sigma$, and improves $\chi^2_{\mathrm{Hip}}$ from 4.2 to 0.1.
  - **Barnard's Star** (p. 8, Fig. 1 & Fig. 6): Linear model matches Gaia DR4 and DACE RVs ($\gamma_{\mathrm{persp}} = +4.54204 \pm 0.00017\ \mathrm{m\ s}^{-1}\ \mathrm{a}^{-1}$, no astrophysical radial acceleration at $\pm 4.3\ \mathrm{cm\ s}^{-1}\ \mathrm{a}^{-1}$, $\varpi = 546.9887 \pm 0.0198\ \mathrm{mas}$).

## 3. Spatially Resolved Binary and Triple Systems (Sect. 4 & Table A.7)
For resolved binaries, a **15-parameter** Keplerian model fits 7 orbital elements $(a, i, e, P, T_0, \Omega, \omega)$, 5 barycentric astrometric parameters $(\alpha_G, \delta_G, \mu_{\alpha,G}, \mu_{\delta,G}, \varpi_G)$, 2 individual pseudocolours $(\hat{\nu}_A, \hat{\nu}_B)$, and the **model-independent fractional mass** $q = m_A/(m_A + m_B)$ via $\mathbf{r}_{GA} = (q-1)\mathbf{r}_{AB}$, $\mathbf{r}_{GB} = q\mathbf{r}_{AB}$ (Eq. 14, pp. 9-10). Hierarchical triples $A(BC)$ use **24 parameters** in Jacobi coordinates (two Keplerian orbits + $q_1, q_2$) (p. 10). Satisfactory orbital solutions were obtained for **28 of 60 binaries** (Table A.7, p. 34) and **2 of 5 triples** (GJ 1245 and BD-17 588).

Highlights of the 5 showcased systems (Sects. 4.2 to 4.6, pp. 11-17):

| System | Type / Data | $P$ (yr) | $q$ | Dynamical Masses ($M_\odot$) | Key Finding |
|---|---|---|---|---|---|
| **Luhman 16 AB** | L7.5 + T0.5 BD binary (Gaia only) | $23.85 \pm 0.93$ | $0.54630 \pm 0.00219$ | $M_A = 0.0332 \pm 0.0033$, $M_B = 0.0275 \pm 0.0027$ | Clean orbit despite $0.1''$ separation & faint $G$; no third body seen |
| **GJ 65 AB** | M5 + M6 active flare binary (Gaia + VLTI/GRAVITY) | $26.366 \pm 0.001$ | $0.51117 \pm 0.01060$ | $M_A = 0.1229 \pm 0.0025$, $M_B = 0.1175 \pm 0.0025$ | GRAVITY scale $-0.0376 \pm 0.0015\%$ vs Gaia; B has higher scatter (0.20 vs 0.16 mas), hinting B hosts the 136-d planet |
| **61 Cyg AB** | K5V + K7V wide binary (Gaia + Hip, $P, T_0$ fixed) | $707.1 \pm 4.7$ (fixed) | $0.52340 \pm 0.00783$ | $M_A = 0.685 \pm 0.020$, $M_B = 0.623 \pm 0.019$ | A has larger Gaia scatter (0.43 vs 0.26 mas), hinting A hosts the suspected 10-20 au planet |
| **70 Oph AB** | K0 + K4 binary (Gaia only, $P, T_0$ fixed) | $88.126 \pm 0.010$ (fixed) | $0.56610 \pm 0.00886$ | $M_A = 0.928 \pm 0.015$, $M_B = 0.711 \pm 0.015$ | $\varpi = 195.693 \pm 0.017\ \mathrm{mas}$; matches Li et al. (2026) |
| **GJ 1245 B(AC)** | M5.5 + M5.5 + M8 triple (Gaia only; outer $P_1, T_{01}, q_1$ fixed) | $P_2 = 17.052 \pm 0.037$ (inner AC) | $q_2 = 0.60833 \pm 0.00033$ | $M_B = 0.1185 \pm 0.0021$, $M_C = 0.0809 \pm 0.0021$ (inner pair labelled B, C in Fig. 11) | 0.05% mass-ratio precision on inner M-dwarf pair |

![gdr4 p226 gj65 gravity](../../../assets/images/gdr4_p226_gj65_gravity.png)
*Fig. 8 of DPACP-226, p. 14. Simultaneous Gaia DR4 + VLTI/GRAVITY orbital fit of GJ 65 AB ($P = 26.366 \pm 0.001\ \mathrm{a}$, $e = 0.61771 \pm 0.00008$). Bottom-right panels reveal a $-0.0376 \pm 0.0015\%$ angular scale offset between GRAVITY and Gaia.*

## 4. Photocentric Orbital Motion and 10 pc Exoplanets (Sect. 5 & Table A.8)

### 4.1 Periodogram Search and Selection Criteria (Sect. 5.1)
For isolated single stars (plus Proxima Cen, whose wide orbit around $\alpha$ Cen AB produces a negligible $\sim 10^{-3}\ \mathrm{m\ s}^{-1}\ \mathrm{a}^{-1}$ acceleration), DPACP-226 superimposes a **circular ($e = 0$)** Keplerian photocentric orbit on the linear uniform model (plus Hipparcos when available, without RV time series) over a period grid from **10 to 10 000 days** (~$5\times$ the 2005-day DR4 baseline) (pp. 13-15).
- **Periodogram contrast (Eq. 15, p. 15):**
  $$C_{\chi^2}(P) = \frac{\chi^2_{\max}}{\chi^2(P)} - 1$$
  using the 95th percentile of $\chi^2$ as $\chi^2_{\max}$. Across 201 apparently single 10 pc stars, median background noise is $\sigma(C_{\chi^2}) = 0.38\%$, so a candidate requires **$C_{\chi^2}(P) > 2\%$** ($\ge 5\sigma$) and **periodogram peak S/N $\ge 3$**, while not coinciding with a DR4 window-function peak.
- **1-year saturation crosstalk (310-410 d):** Five very bright stars ($G \le 3.4$: **$\tau$ Cet, $\delta$ Pav, $\beta$ Hyi, Tabit, Rana**) show spurious ~1-year orbits ($P = 350$-$385\ \mathrm{d}$, apparent $m_B = 1.8$-$10.9\ M_{\mathrm{J}}$) tightly correlated with parallax, caused by CCD core saturation; flagged `spurious` in Table A.8 (p. 15, p. 35).
- **Twin-binary false-positive mitigation:** Lammers & Winn (2026) warned of ~50% equal-mass binary false positives for M-dwarf planets; within 10 pc this is much less severe because Gaia resolves pairs down to $\sim 0.1''$ ($\sim 1\ \mathrm{au}$ at 10 pc) (p. 19).

### 4.2 Showcased Exoplanet Systems and Full Table A.8 Summary (Sects. 5.2 to 5.5)
- **Proxima Centauri (Sect. 5.2, Fig. 12):** Tentative circular orbit $P = 2106 \pm 730\ \mathrm{d}$ ($5.8 \pm 2.0\ \mathrm{a}$), $a_1 = 155 \pm 111\ \mu\mathrm{as}$, $i = 73.1 \pm 7.8^\circ$, $M_2 = 5.2 \pm 3.9\ M_\oplus$ ($0.016 \pm 0.012\ M_{\mathrm{J}}$), matching the debated Proxima c candidate ($5.21\ \mathrm{a}, 5.8\ M_\oplus$) and DPACP-292's `RvConstrained` solution ($M_2 \approx 6\ M_\oplus, i = 70 \pm 2^\circ, e = 0.5 \pm 0.3$). No correlation is found between Gaia epoch photometry (flares) and astrometric residuals (pp. 16-18).
- **$\epsilon$ Eridani (Sect. 5.3, Fig. 14):** The only star with parallax fixed to its linear-model value to prevent bright-star ($G = 3.48$) saturation crosstalk. Yields $P = 2824 \pm 376\ \mathrm{d}$ ($7.73 \pm 1.03\ \mathrm{a}$), $a_1 = 1.66 \pm 0.34\ \mathrm{mas}$, $i = 45.7 \pm 6.4^\circ$, $\Omega = 336 \pm 13^\circ$, $M_2 = 1.20 \pm 0.27\ M_{\mathrm{J}}$, aligned within $1.7\sigma$ in $i$ and $1.5\sigma$ in $\Omega$ with the outer debris disk (pp. 18-20).
- **GJ 832 b (Sect. 5.4, Fig. 15):** $P = 3598 \pm 175\ \mathrm{d}$ ($9.85 \pm 0.48\ \mathrm{a}$, nearly $2\times$ DR4 baseline), $a_1 = 1.328 \pm 0.070\ \mathrm{mas}$, $i = 51.0 \pm 3.1^\circ$, $M_2 = 0.882 \pm 0.057\ M_{\mathrm{J}}$, agreeing within $1.0\sigma$ in $P$ and $1.4\sigma$ in deprojected mass with RVs (p. 19, p. 21).

![gdr4 p226 proxima orbit](../../../assets/images/gdr4_p226_proxima_orbit.png)
*Fig. 12 of DPACP-226, p. 18. Proxima Centauri photocentric orbital model: $\chi^2$ contrast periodogram (top left, $5.9\%$), DR4 window function (middle left), best-fit circular orbit ($P = 2106 \pm 730\ \mathrm{d}$, $M_2 = 5.15 \pm 3.87\ M_\oplus$, top right), and AL residuals (bottom, $\sigma = 0.17\ \mathrm{mas}$, $N = 1409$).*

Selected highlights from the **19 single-star candidates** (labelled "Robust solutions" in Table A.8, p. 35; 17 M dwarfs, 1 K2V dwarf $\epsilon$ Eri, 1 DQ8 white dwarf EGGR 41):

| Designation | SpT | $G$ (mag) | $P$ (d) | $a_1$ (mas) | $i$ (deg) | $m_B$ ($M_{\mathrm{J}}$) | Notes |
|---|---|---|---|---|---|---|---|
| Proxima Cen | M5.5 | 9.02 | $2106 \pm 730$ | $0.16 \pm 0.11$ | $73.1 \pm 7.8$ | $0.016 \pm 0.012$ ($5.2\ M_\oplus$) | Tentative Proxima c |
| $\epsilon$ Eri | K2 | 3.48 | $2824 \pm 376$ | $1.66 \pm 0.34$ | $45.7 \pm 6.4$ | $1.20 \pm 0.27$ | Fixed $\varpi$; aligns with debris disk |
| TZ Ari | M4.5 | 10.71 | $772.5 \pm 6.4$ | $0.526 \pm 0.016$ | $132.8 \pm 3.7$ | $0.416 \pm 0.015$ | Known Saturn-mass TZ Ari b |
| IL Aqr (GJ 876) | M4 | 8.90 | $60.821 \pm 0.072$ | $0.284 \pm 0.017$ | $47.2 \pm 5.7$ | $2.26 \pm 0.14$ | Known GJ 876 b |
| GJ 832 | M1.5 | 7.78 | $3598 \pm 175$ | $1.328 \pm 0.070$ | $51.0 \pm 3.1$ | $0.882 \pm 0.057$ | Known GJ 832 b |
| L 788-34 | M4.5e | 11.57 | $5152 \pm 2251$ | $1.9 \pm 1.5$ | $97.7 \pm 9.4$ | $0.77 \pm 0.64$ | New outer giant beyond 2 inner planets |
| GJ 849 | M3.5 | 9.27 | $1914 \pm 85$ | $0.551 \pm 0.048$ | $70.8 \pm 4.0$ | $1.026 \pm 0.095$ | Known giant planet host |
| EGGR 41 | DQ8 (WD) | 13.62 | $403 \pm 12$ | $0.056 \pm 0.020$ | $108 \pm 26$ | $0.38 \pm 0.13$ | Cool white dwarf candidate |
| GJ 3512 | M5.5 | 13.11 | $2294 \pm 122$ | $0.642 \pm 0.036$ | $84.1 \pm 2.2$ | $0.472 \pm 0.033$ | Known GJ 3512 c |
| LP 655-48 | M6e | 14.92 | $1158 \pm 17$ | $0.483 \pm 0.025$ | $72.6 \pm 3.3$ | $0.456 \pm 0.026$ | High-S/N M6e candidate |

(Other 9 candidates in Table A.8: L 143-23, AD Leo, G 254-29, LP 368-128, G 258-33, L 499-56, V374 Peg, L 35-12, PM J20502-3424. Five long-period partially constrained candidates: L 100-115, Wolf 489 [DA WD], LP 666-9 [M9], AP Col, UPM J0815-2344.)

![gdr4 p226 10pc planets](../../../assets/images/gdr4_p226_10pc_planets.png)
*Fig. 16 of DPACP-226, p. 21. Companion masses vs orbital periods for the 19 single-star exoplanet candidates within 10 pc (spanning super-Earth/Neptune to Jupiter masses), with DR4 (5.5 yr) and DR5 (10.5 yr) baselines marked.*

### 4.3 Light Travel Time (LTT) False Positives (Sect. 5.6)
Omitting $\delta t \approx (v_{\mathrm{rad},0}/c)(t - t_0)$ barely affects $\epsilon$ Eri, noticeably shifts Proxima's orbital period and mass, and on **Barnard's Star** (very high proper motion $+10.4''\ \mathrm{a}^{-1}$ and $v_{\mathrm{rad}} = -111\ \mathrm{km\ s}^{-1}$) induces strong residuals that mimic a **spurious $1.43\ M_{\mathrm{J}}$ planet at $P = 32\ \mathrm{d}$ ($\chi^2_{\mathrm{red}} = 13.63$)**; restoring LTT removes the signal completely ($\chi^2_{\mathrm{red}} = 1.56$) (p. 20, p. 22). Setting $v_{\mathrm{rad}} = 0$ similarly breaks perspective acceleration and can mimic a long-period planet.

![gdr4 p226 ltt impact](../../../assets/images/gdr4_p226_ltt_impact.png)
*Fig. 18 of DPACP-226, p. 22. Impact of omitting (left) vs including (right) LTT on photocentric orbital fits for Proxima Cen (top), $\epsilon$ Eri (middle), and Barnard's Star (bottom, where omitting LTT creates a fake $1.43\ M_{\mathrm{J}}$ planet at $P = 32\ \mathrm{d}$).*

## 5. Using It (Python Epoch-Level Recipe)
Minimal skeleton applying DPACP-226's epoch-level `tentative_parallax_bias` correction (Eq. 1), barycentric time, LTT delay (Eq. 11), and AL projection (Eq. 12) to `gaiadr4.epoch_astrometry` (column names from p. 2, untested):
```python
# Untested (equations & column names from DPACP-226 Sects. 2.1 & 3.1, pp. 2-5)
import numpy as np

# Inputs from gaiadr4.epoch_astrometry & gaiadr4.all_source_astrometry
t_i = obs_time_tcb + obs_time_bary_corr        # TCB barycentric transit time
w_corr = w - f_w * tentative_parallax_bias     # Eq. 1: subtract negative bias
dt = t_i - t0                                  # t0 = J2017.5 TCB
delta_t = (v_rad_kin / c_speed) * dt           # Eq. 11: light travel time delay
# Propagate 3D Cartesian r(t0 + dt + delta_t) -> alpha(t), delta(t), varpi(t)
w_model = (
    (alpha_t - alpha_ref) * np.cos(delta_ref) * np.sin(theta)
    + (delta_t_dec - delta_ref) * np.cos(theta)
    + C_w * (nu_eff - nu_hat)
    + f_w * varpi_t
)
```

## 6. Caveats and Known Limitations
- **Bright-star core saturation ($G < 6$):** Five very bright 10 pc stars ($\tau$ Cet, $\delta$ Pav, $\beta$ Hyi, Tabit, Rana) show spurious ~1-year orbits correlated with parallax; $\epsilon$ Eri required fixing $\varpi$ to its linear-model value (p. 15, p. 18).
- **Circular, single-planet, astrometry-only fits:** The 19 planet fits assume $e = 0$, a single companion, and no simultaneous RV fitting; eccentric or multi-planet systems need joint modelling with tools such as `Orbitize!`, `Orvara`, `kepmodel`, `Binarys`, `Octofitter`, `kima`, or `ExoPlanetLab` (p. 14, p. 16, p. 20).
- **Duplicate `source_id`s:** Rare nearby stars (e.g. GJ 338 B) split across two `source_id`s require joint epoch-astrometry merging (p. 6).
- **RVS zero point and GS/CS:** Individual GS/CS corrections cannot be rigorously applied to Gaia RVS without redefining its standard-star zero point (residual systematic $< 0.5\ \mathrm{km\ s}^{-1}$) (p. 3).
- **Instantaneous vs orthogonalised epoch conventions:** Do not compare NSD positions directly against NSS `acceleration_astro` positions without converting between J2017.5 instantaneous values and NSS's orthogonalised mean epochs ($9\sigma$ offset) (p. 8).

## 7. Thesis Angle
DPACP-226 is the direct operational blueprint for a thesis fitting custom orbits to `gaiadr4.epoch_astrometry` for nearby exoplanet hosts ($d \lesssim 10$-$20\ \mathrm{pc}$):
- Follow its exact preprocessing checklist: drop blended transits, drop $> 5\sigma$ FoV-scatter CCDs, cut before JD 2456941.621855, apply `tentative_parallax_bias` at the epoch level via $w_{\mathrm{corr}} = w - f_w\Delta\varpi$, fit `pseudocolor` via $C_w(\nu_{\mathrm{eff}} - \hat{\nu})$, include LTT and perspective acceleration, and check for duplicate `source_id`s.
- Open thesis opportunities explicitly left by DPACP-226: joint eccentric + multi-planet Gaia+RV fits of the 19 single-star candidates (Table A.8) and the 5 long-period perturbation stars (including white dwarf Wolf 489 and cool WD EGGR 41), and investigating S-type planet candidates in GJ 65 AB and 61 Cyg AB.

## Points to remember
- NSD catalogue covers 359 nearby sources (352 within 10 pc; 1074 rows across linear, acceleration, and jerk models), excluding 5 saturated bright stars and $\alpha$ Cen AB.
- Epoch-level preprocessing: individual CCDs after JD 2456941.621855, drop blended and $> 5\sigma$ CCD outliers, apply $w_{\mathrm{corr}} = w - f_w \Delta\varpi$ (`tentative_parallax_bias` $\approx -60\ \mu\mathrm{as}$), include $C_w(\nu_{\mathrm{eff}} - \hat{\nu})$, and add Hipparcos J1991.25 $S_n = 5$ positions (131 stars) rotated by $\boldsymbol{\epsilon} = (-0.401, -1.138, +0.335)\ \mathrm{mas}$.
- Kinematic RVs subtract gravitational redshift ($+636\ \mathrm{m\ s}^{-1}$ solar) and convective blueshift ($-250 \pm 60\ \mathrm{m\ s}^{-1}$ solar, zero for $T_{\mathrm{eff}} < 4000\ \mathrm{K}$ = 82% of 10 pc stars).
- Geometric astrometric RVs agree with spectroscopic RVs to $-0.11 \pm 0.24\ \mathrm{km\ s}^{-1}$ ($\chi^2_{\mathrm{red}} = 1.85$) across 34 unaccelerated stars (Barnard's Star to 0.08%).
- Hipparcos-Gaia DR4 PMa acceleration ($\gamma_{\mathrm{PMa}} = \mathrm{PMa}/13.125\ \mathrm{a}$) matches DR4 NSD accelerations across 125 stars ($\chi^2_{\mathrm{red}} = 0.49$); outliers are strong-jerk binaries.
- NSS `acceleration_astro` and NSD positions differ by $9\sigma$ (while parallaxes agree to $0.28\sigma$) because NSD evaluates parameters instantaneously at J2017.5 whereas NSS orthogonalises over J2016.0/J2019.0.
- 15-parameter binary and 24-parameter Jacobi triple models give model-independent sub-percent mass ratios (e.g. GJ 1245 AC $q_2 = 0.60833 \pm 0.00033$; GJ 65 AB joint with VLTI/GRAVITY reveals a $-0.0376\%$ GRAVITY scale offset).
- Circular photocentric searches ($C_{\chi^2} > 2\%$, peak S/N $\ge 3$) detect 19 single-star exoplanet candidates ($5.2\ M_\oplus$ to $2.3\ M_{\mathrm{J}}$, $P = 60$-$5200\ \mathrm{d}$), including Proxima Cen ($5.2 \pm 3.9\ M_\oplus$), $\epsilon$ Eri ($1.20 \pm 0.27\ M_{\mathrm{J}}$, fixed $\varpi$), GJ 832 b ($0.882 \pm 0.057\ M_{\mathrm{J}}$), and DQ8 white dwarf EGGR 41.
- Five very bright stars ($\tau$ Cet, $\delta$ Pav, $\beta$ Hyi, Tabit, Rana) show spurious ~1-year orbits from CCD core saturation.
- Omitting LTT on Barnard's Star creates a fake $1.43\ M_{\mathrm{J}}$ planet at $P = 32\ \mathrm{d}$ ($\chi^2_{\mathrm{red}} = 13.63 \to 1.56$ when LTT is restored).

## Questions to check yourself
1. Why does omitting the light travel time (LTT) correction on Barnard's Star produce a false-positive planetary signal?
2. How does DPACP-226 apply `tentative_parallax_bias` directly to individual epoch astrometry measurements, and what sign does the bias have?
3. Why do NSS `acceleration_astro` and NSD jerk solutions agree to $0.28\sigma$ in parallax yet differ by $9\sigma$ in position?
4. What causes the spurious 1-year photocentric orbits seen in five very bright 10 pc stars ($\tau$ Cet, $\delta$ Pav, $\beta$ Hyi, Tabit, Rana), and how was $\epsilon$ Eri handled differently?
5. Why is the twin-binary false-positive problem less severe for M dwarfs within 10 pc than at 100-200 pc?
6. How is the Hipparcos-Gaia DR4 proper motion anomaly (PMa) converted to a mean angular acceleration $\gamma_{\mathrm{PMa}}$, and what causes stars to deviate from the 1:1 relation with DR4 NSD acceleration?
7. What did the simultaneous Gaia DR4 + VLTI/GRAVITY fit of GJ 65 AB reveal about GRAVITY's astrometric calibration and which component might host the 136-day planet?
8. Why can gravitational redshift and convective blueshift not be rigorously subtracted from Gaia RVS radial velocities on a star-by-star basis?

> [!example]- Answers
> 1. Barnard's Star has extreme proper motion ($10.4''\ \mathrm{a}^{-1}$) and radial velocity ($-111\ \mathrm{km\ s}^{-1}$); omitting $\delta t \approx (v_{\mathrm{rad},0}/c)(t - t_0)$ leaves systematic residuals that a circular-orbit search absorbs as a spurious $1.43\ M_{\mathrm{J}}$ planet at $P = 32\ \mathrm{d}$ ($\chi^2_{\mathrm{red}} = 13.63$ vs $1.56$ with LTT) (p. 20, p. 22).
> 2. Via $w_{\mathrm{corr}}(t_i) = w(t_i) - f_w(t_i)\Delta\varpi$ (Eq. 1). Because $\Delta\varpi = \varpi_{\mathrm{meas}} - \varpi_{\mathrm{true}}$ is negative for all 10 pc stars ($\approx -60\ \mu\mathrm{as}$), subtracting it increases the parallax (p. 2).
> 3. NSS orthogonalises acceleration and jerk terms so position is a mean over J2016.0/J2019.0, whereas NSD defines all parameters instantaneously at J2017.5 (needed for PMa) (pp. 8-9).
> 4. CCD core saturation for $G < 6$ creates crosstalk between the 1-year parallactic ellipse and a photocentric orbit. For $\epsilon$ Eri ($G = 3.48$), whose planet has a long 7.7-yr period, fixing $\varpi$ to its linear-model value broke the crosstalk (p. 15, pp. 18-19).
> 5. Gaia resolves individual components down to $\sim 0.1''$, which is $\sim 1\ \mathrm{au}$ at 10 pc, so equal-brightness binaries are directly resolved or detected instead of masquerading as planets (p. 19).
> 6. $\gamma_{\mathrm{PMa}} = 2\,\mathrm{PMa}/(t_{\mathrm{DR4}} - t_{\mathrm{Hip}}) = \mathrm{PMa}/13.125\ \mathrm{a}$ (Eq. 13). Deviations from the 1:1 line come from stars with strong jerk (varying acceleration over 26.25 yr), such as BD-18 359 A (p. 7).
> 7. GRAVITY showed a $-0.0376 \pm 0.0015\%$ angular separation scale offset relative to Gaia (likely spectrometer wavelength calibration for very red stars) and a $+0.00189^\circ$ PA offset. GJ 65 B has slightly higher Gaia residual scatter (0.20 vs 0.16 mas), weakly favouring B as the host (pp. 12-13).
> 8. Gaia RVS is slitless and calibrated onto heterogeneous ground-based standard stars whose velocities already mix unknown GS and CS, absorbing them into the RVS zero point (leaving $< 0.5\ \mathrm{km\ s}^{-1}$ systematic uncertainty) (p. 3).

## Linked References
- [[High-accuracy nearby-star astrometry and light-travel-time false positives in Gaia DR4]]
- [[Astrometric reduction, the corrections between a measured position and a planet signal]]
- [[Barnard star astrometric false alarm and telescope systematics]]
- [[03_Astrometric_Processing_AGIS]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[DPACP-299_Astrometry_of_Resolved_Pairs]]
- [[Gaia_DR4_MOC]]
- 2026-12-07 Exoplanets L20 (Prof. Piotto)
- [[Proxima Centauri b and d and the HARPS-N solar telescope benchmark]]
- [[Joint 3D astrometry and radial velocity orbits, breaking inclination and node degeneracies and solving multi-planet systems]]
