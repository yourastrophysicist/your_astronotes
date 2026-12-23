---
layout: "default"
title: "Solar System acceleration glide, cosmological proper motion, and GW bounds in Gaia-CRF4"
---
# Solar System acceleration glide, cosmological proper motion, and GW bounds in Gaia-CRF4

The proper motion field of distant quasars in Gaia-CRF4 (`gaiadr4.gaia_crf4`) provides an all-sky inertial benchmark for testing Galactic dynamics and cosmology via vector spherical harmonics (VSH) (DPACP-309). From 2 827 696 Gaia-CRF4 quasars, cutting to $G^\ast \le 20.5$ removes 40.68% of sources (1 150 379 faint quasars) while discarding only ~3% of statistical weight, leaving 1 677 317 sources with median $\sigma_{\mu_{\alpha\ast}} = 164.02\ \mu\mathrm{as\ yr}^{-1}$ and $\sigma_{\mu_\delta} = 149.88\ \mu\mathrm{as\ yr}^{-1}$ (p. 4, p. 5).

### 1. Solar System acceleration (secular aberration glide)
Acceleration $\mathbf{a}$ of the Solar System barycentre produces a curl-free ($l = 1$ spheroidal VSH) dipole proper motion field $\mathbf{g} = \mathbf{a}/c$:
$$\mu_{\alpha*}^g = -g_x \sin\alpha + g_y \cos\alpha, \qquad \mu_\delta^g = -g_x \sin\delta\cos\alpha - g_y \sin\delta\sin\alpha + g_z \cos\delta$$
(Eqs. 13-14, p. 7). Fitting VSH up to $l_{\max} = 10$ detects the glide at **40$\sigma$**:
- $\lvert\mathbf{g}\rvert = 5.83 \pm 0.14\ \mu\mathrm{as\ yr}^{-1}$, corresponding to $\lvert\mathbf{a}\rvert = (2.69 \pm 0.06) \times 10^{-10}\ \mathrm{m\ s}^{-2} = 8.48 \pm 0.20\ \mathrm{km\ s}^{-1}\ \mathrm{Myr}^{-1}$.
- Direction: $(l, b) = (358.2^\circ \pm 1.7^\circ, -3.2^\circ \pm 1.9^\circ)$, pointing near the Galactic Centre with a slight tilt toward negative $Y, Z$ (the Magellanic Clouds) (Table 2, p. 7).
- The signal is strong enough to appear directly in unweighted 1D medians of $\mu_{\alpha\ast}$ vs $\alpha$ and $\mu_\delta$ vs $\delta$. Its amplitude is $2.1\sigma$ higher than Gaia EDR3 ($5.05 \pm 0.35\ \mu\mathrm{as\ yr}^{-1}$), close to ICRF3, and above simple Milky Way potential expectations (p. 7).

![gdr4 p309 pm medians glide](../../assets/images/gdr4_p309_pm_medians_glide.png)
*Fig. 8 of DPACP-309, p. 9. Smoothed 1D medians of $\mu_{\alpha\ast}$ and $\mu_\delta$ for Gaia-CRF4 quasars directly tracing the Solar System acceleration glide.*

### 2. Cosmological proper motion (secular parallax)
Motion of the Sun relative to the CMB induces a distance-dependent reflex dipole $\boldsymbol{\mu}_c = D^{-1}[\mathbf{c} - (\mathbf{c}\cdot\mathbf{u})\mathbf{u}]$ with expected amplitude $\lvert\mathbf{c}\rvert = 78.01\ \mu\mathrm{as\ yr}^{-1}\ \mathrm{Mpc}$ (Eq. 18, p. 8). Cross-matching Gaia DR4 with Cosmicflows-4 (21 506 galaxies) and HECATEv2 (11 738 galaxies) yields no detection (uncertainties ~75 to 87 $\mu\mathrm{as\ yr}^{-1}\ \mathrm{Mpc}$, dominated by extended galaxy structure and local peculiar velocities). Because $\mathbf{c}$ and $\mathbf{g}$ are nearly orthogonal ($84.83^\circ$), CPM biases the glide by $< 0.003\ \mu\mathrm{as\ yr}^{-1}$ (p. 10).

### 3. Low-frequency gravitational wave limits
Higher-degree VSH powers ($l \ge 2$) fell by over an order of magnitude since DR3 to $0.5$-$1.5\ \mu\mathrm{as}^2\ \mathrm{yr}^{-2}$ ($l \le 9$), though toroidal power still exceeds spheroidal power due to residual systematics (p. 5, p. 11). Because 5/6 of gravitational-wave deflection power sits in the $l = 2$ quadrupole, the 10 quadrupole coefficients (for baseline $T = 5.28\ \mathrm{yr}$, $\nu \lesssim 6.00\ \mathrm{nHz}$) set 95% confidence upper limits of $h_{70}^2 \overline{\Omega}_{\mathrm{gw}}^s \le 0.0028$ (single GW) and $h_{70}^2 \overline{\Omega}_{\mathrm{gw}} \le 0.0073$ (isotropic SGWB including cosmic variance) (p. 12). Methodological warning: never split quasars by AGIS `pseudocolor` ($\hat{\nu}_{\mathrm{eff}}$) when testing systematics, because co-estimation with proper motions creates a fake glide trend; use photometric `nu_eff_used_in_astrometry` ($\tilde{\nu}_{\mathrm{eff}}$) instead (p. 6).

## Source
- DPACP-309: sample, VSH glide fit, CPM tests, and GW quadrupole bounds pp. 4 to 13.

## See Also
- [[DPACP-309_Global_Patterns_in_the_Quasar_Proper_Motions]]
- [[Gaia-CRF4, quasars fix the spin and ICRF3 radio sources fix the orientation of the Gaia frame]]
- [[03_Astrometric_Processing_AGIS]]
- [[Gaia_DR4_MOC]]
