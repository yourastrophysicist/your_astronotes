---
title: "TRAPPIST-1 and Compact Resonant Planetary Systems"
type: zettel
created: 2026-09-28
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - transits
  - resonances
---

# TRAPPIST-1 and Compact Resonant Planetary Systems

> *The TRAPPIST-1 system is a benchmark compact planetary laboratory consisting of seven Earth-sized, temperate rocky worlds locked in a multi-body Laplace resonant chain around an ultra-cool M dwarf.*

---

## Core Physical Intuition

The TRAPPIST-1 system (Gillon et al. 2016, Nature; 2017, Nature) represents one of the most remarkable architectures in observational astrophysics. The central star is an ultra-cool M8V red dwarf located at $d \approx 12.1\text{ pc}$ (mass $M_\star \approx 0.0898 M_\odot \approx 94 M_{\text{Jup}}$, radius $R_\star \approx 0.119 R_\odot \approx 1.21 R_{\text{Jup}}$, effective temperature $T_{\text{eff}} \approx 2566\text{ K}$, and luminosity $L_\star \approx 5.2 \times 10^{-4} L_\odot$).

Orbiting this star are seven transiting Earth-sized terrestrial planets (designated b, c, d, e, f, g, h). Remarkably, the entire planetary system is packed within a distance of only $\sim 0.06\text{ AU}$ from the host star:
- The innermost planet (TRAPPIST-1b) orbits at $a \approx 0.0115\text{ AU}$ ($P \approx 1.51\text{ days}$).
- The outermost planet (TRAPPIST-1h) orbits at $a \approx 0.0619\text{ AU}$ ($P \approx 18.77\text{ days}$).
- For comparison, Mercury orbits our Sun at $0.387\text{ AU}$. The entire TRAPPIST-1 system would fit well inside one-fifth of Mercury's semi-major axis.

Because the host star is very cool and faint, the circumstellar habitable zone is compressed to orbital distances between $\approx 0.028\text{ AU}$ and $\approx 0.05\text{ AU}$, placing planets **e, f, and g** directly within the temperate regime where liquid water can exist stably on a planetary surface.

---

## Key Derivations & Resonant Dynamics

The orbital periods of all seven planets form an unbroken chain of first-order and second-order Mean Motion Resonances (MMRs):

$$P_b : P_c \approx 8:5, \quad P_c : P_d \approx 5:3, \quad P_d : P_e \approx 3:2, \quad P_e : P_f \approx 3:2, \quad P_f : P_g \approx 4:3, \quad P_g : P_h \approx 3:2$$

The generalized three-body Laplace resonance angle for adjacent triplets $(k, k+1, k+2)$ is librating:

$$\phi = p \lambda_k - (p + q) \lambda_{k+1} + q \lambda_{k+2}$$

where $\lambda$ are mean longitudes, and the libration of $\phi$ around a fixed equilibrium value protects the planets from close chaotic encounters.

Because the planets perturb each other gravitationally at each conjunction, their transit times deviate from strict periodicity. These **Transit Timing Variations (TTVs)** exhibit amplitudes of tens of minutes. Inverting these TTV signals yields precise, non-Doppler dynamical mass measurements without the $\sin i$ ambiguity:

$$\Delta t_{\text{TTV}} \propto \frac{M_{\text{pert}}}{M_\star} P_{\text{transit}}$$

Combined with ultra-precise transit depths $\delta = (R_p / R_\star)^2$ from Spitzer, Kepler/K2, HST, and JWST, the bulk densities $\bar{\rho}_p = M_p / (\frac{4}{3}\pi R_p^3)$ are determined to within $\sim 2-3\%$ precision, confirming pure rocky, Earth-like core-to-mantle fractions with modest volatile or water fractions.

---

## Astrophysical Context

1. **Formation Pathway**: The resonant chain cannot form in-situ because in-situ formation yields dynamically un-entangled orbits. The configuration is the definitive signature of gentle, convergent disk migration in an unevaporated gaseous protoplanetary disk, where planets get captured into resonances sequentially before gas dispersal freezes the architecture.
2. **Atmospheric Retention**: Orbiting an active M dwarf exposes the planetary atmospheres to intense X-ray and Extreme UV (EUV) flares and coronal mass ejections. Observations with JWST (MIRI and NIRSpec) are currently testing whether TRAPPIST-1b and 1c retain thick atmospheres or are bare rocky cores stripped by thermal and non-thermal atmospheric escape.

---

## Connections & Zettel Links

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Prof source**: lecture_EP_07_10_2025.pdf, slides 3 to 4 and introduction_lecture_28_09_2026.pdf
- **Master Lecture Reference**: [[00_Introduction_and_Course_Overview]], [[18_Space_Transit_Surveys_TTVs_and_Resonances]]
- **Related Zettels**:
  - [[Transit timing variations and resonant multi-planet dynamics]]
  - [[Exoplanet demographic distributions and survey completeness]]
  - [[Exoplanetary Diversity and Solar System Non-Representativeness]]
  - [[Mandel-Agol analytical transit light curve model]]
