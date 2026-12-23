---
layout: "default"
title: "DESI Collaboration (2024) — DESI 2024 VI: Cosmological Constraints from BAO"
---
## Metadata
- **Authors**: DESI Collaboration (A. G. Adame et al., 203 authors in the arXiv record)
- **Year**: 2024 (arXiv), published 2025
- **arXiv ID**: [arXiv:2404.03002](https://arxiv.org/abs/2404.03002)
- **Journal**: *JCAP* 02 (2025) 021
- **Sub-field**: astro-ph.CO
- **Key Observatory / Code**: Dark Energy Spectroscopic Instrument (DESI) on the Mayall 4 m telescope, Data Release 1 (first year of observations)

---

## Executive Summary
DESI measures the baryon acoustic oscillation (BAO) scale in galaxies, quasars and the Lyman-$\alpha$ forest from its first year of data: over 6 million extragalactic objects in seven redshift bins over $0.1< z< 4.2$. The BAO feature gives the transverse comoving distance $D_M(z)$ and the Hubble rate $H(z)$ (through $D_H = c/H$), or their combination, in units of the sound horizon $r_d$. DESI alone agrees with flat $\Lambda$CDM with $\Omega_m = 0.295\pm0.015$. The headline result is a mild preference, when DESI is combined with the CMB or with supernovae, for a time-varying dark energy with $w_0>-1$ and $w_a< 0$, at $2.5\sigma$ to $3.9\sigma$ depending on the supernova sample.

---

## Key Equations & Theoretical Framework
**Observables.** BAO is a standard ruler of comoving length $r_d$ (the sound horizon at the baryon drag epoch, $\approx 147$ Mpc in Planck $\Lambda$CDM). DESI quotes, per redshift bin,

$$\frac{D_M(z)}{r_d},\qquad \frac{D_H(z)}{r_d} = \frac{c}{H(z)\,r_d},\qquad \frac{D_V(z)}{r_d},\quad D_V \equiv \left[z\,D_M^2(z)\,D_H(z)\right]^{1/3}$$

the transverse one from the angular BAO scale, the radial one from the BAO scale along the line of sight, and $D_V$ where the signal is too weak to split them. $D_M$ is the transverse comoving distance of [[Radial comoving distance]] and [[Angular diameter distance]] ($D_M = (1+z)\,d_A$).

**Why BAO alone constrains $\Omega_m$ but not $H_0$.** All distances scale as $c/H_0$, so BAO alone measures $H_0 r_d$ and the shape of $E(z) = H(z)/H_0$, hence $\Omega_m$. Breaking the $H_0$-$r_d$ degeneracy needs a prior on $r_d$, which DESI takes from BBN ($\Omega_b h^2$) plus the CMB acoustic angle $\theta_\ast$.

**Dark energy parametrization** (CPL):

$$w(a) = w_0 + w_a(1-a)$$

$\Lambda$ is $w_0=-1$, $w_a=0$.

---

## Observational Data & Methodology
- **Target / Sample**: bright galaxy sample, luminous red galaxies, emission line galaxies, quasars, and Lyman-$\alpha$ forest absorption in quasar spectra; over 6 million objects, $0.1< z< 4.2$, seven redshift bins.
- **Instrument Setup**: 5000-fibre robotic spectrograph on the Kitt Peak Mayall telescope.
- **Method**: BAO fits to the clustering two-point statistics (companion DESI 2024 III and IV papers), combined here into cosmological fits alone and with Planck CMB, Planck+ACT CMB lensing, and the Pantheon+, Union3 and DES-SN5YR supernova samples.

---

## Critical Findings & Scientific Impact
1. DESI BAO alone: flat $\Lambda$CDM with $\Omega_m = 0.295\pm0.015$; with a BBN prior and the CMB acoustic angle, $H_0 = 68.52\pm0.62$ km/s/Mpc, on the CMB side of the Hubble tension.
2. DESI + CMB (anisotropies and lensing): $\Omega_m = 0.307\pm0.005$, $H_0 = 67.97\pm0.38$ km/s/Mpc.
3. Constant $w$: DESI alone gives $w = -0.99^{+0.15}_{-0.13}$, consistent with $\Lambda$.
4. $w_0w_a$CDM: DESI+CMB prefers $w_0>-1$, $w_a< 0$ at $2.6\sigma$; adding supernovae, the departure from $\Lambda$CDM is $2.5\sigma$ (Pantheon+), $3.5\sigma$ (Union3), $3.9\sigma$ (DES-SN5YR). The significance depends on the SN sample, which is why it is read as a hint, not a detection.
5. Neutrinos: in flat $\Lambda$CDM, DESI+CMB gives $\sum m_\nu < 0.072$ eV (95%) with a $\sum m_\nu>0$ prior, close to the minimum allowed by oscillations; much weaker outside $\Lambda$CDM.

---

## Vault Cross-References
- Core Theory: [[Matter power spectrum and BAO]], [[Angular diameter distance]], [[Radial comoving distance]], [[ΛCDM current parameters]]
- Related: [[Eisenstein_2005_BAO_Detection_SDSS_LRGs]], [[Supernova Hubble diagram]]
- Map of Content: [[Observational_Cosmology_MOC]]

*Source: arXiv abstract of 2404.03002 (v3), checked 2026-11-29. Numbers above are from the abstract; the $D_M$, $D_H$, $D_V$ definitions are the standard BAO conventions used in the paper.*
