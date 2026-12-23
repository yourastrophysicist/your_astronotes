---
layout: "default"
title: "15_Planetary_Transits_Geometry_and_Rossiter_McLaughlin"
---
# Lesson 15 – Planetary Transits I: Geometry and Rossiter-McLaughlin


*Exoplanetary Astrophysics, Prof. Giampaolo Piotto (Lecture 01/12/2025)*  
*Index: [[Exoplanetary_Astrophysics_MOC]]*

> **Source check (2026-10-27).** Slides: lecture_EP_01_12_2025.pdf. In order they cover the RM effect with the summary of tracks, rotational broadening, XO-3b, RV spectrographs (HARPS, HARPS-N, ESPRESSO, NIRPS, GAPS), and then transits: exoplanet.eu counts of 01/12/2025 (4597 transiting planets), phase curves (WASP-43, Stevenson et al. 2017), transit geometry (Seager and Mallen-Ornelas 2003; Winn 2011) and transit probability. The ingress formulas were corrected on this date (they had a spurious factor 2). The probability table, the RM amplitude, the $\psi$ relation and the Winn et al. (2010) obliquity trend are background from Winn's review, not from the slides.

---

## Transit Orbital Geometry and Impact Parameter


A planetary transit occurs when an exoplanet's orbital plane is aligned such that the planet crosses the disk of its host star along the observer's line of sight:

### 1. The Impact Parameter $b$


The impact parameter $b$ is the projected distance between the planet center and the stellar disk center at mid-transit, expressed in units of stellar radii $R_\star$:

$$b \equiv \frac{a \cos i}{R_\star} \left( \frac{1 - e^2}{1 + e \sin \omega} \right)$$

For circular orbits ($e = 0$):

$$b = \frac{a \cos i}{R_\star}$$

where $i$ is the orbital inclination ($i = 90^\circ$ corresponds to a central, equatorial crossing where $b = 0$).

### 2. Geometric Transit Criteria


- **Full Transit (Internal Ingress/Egress)**:

  $$b \le 1 - \frac{R_p}{R_\star} = 1 - k$$

- **Grazing Transit**:

  $$1 - k < b \le 1 + k$$

- **No Transit**:

  $$b > 1 + k$$

  where $k \equiv R_p / R_\star$ is the planet-to-star radius ratio.

### 3. Geometric Transit Probability $\mathcal{P}_{\text{tr}}$


Assuming an isotropic distribution of orbital planes in space (uniform probability in $\cos i$ over $[0, 1]$), the geometric probability that a planet on a circular orbit transits is:

$$\mathcal{P}_{\text{tr}} = \int_0^{\cos i_{\text{crit}}} d(\cos i) = \cos i_{\text{crit}} = \frac{R_\star + R_p}{a} \approx \frac{R_\star}{a}$$

For eccentric orbits:

$$\mathcal{P}_{\text{tr}} = \frac{R_\star + R_p}{a (1 - e^2)} \approx \frac{R_\star}{a (1 - e^2)}$$

**Representative geometric transit probabilities**

| Planet class | Semi-major axis $a$ | Stellar radius $R_\star$ | Probability $\mathcal{P}_{\rm tr}$ |
| :--- | :--- | :--- | :--- |
| Hot Jupiter | 0.05 AU | 1.0 $R_\odot$ (G2V) | ~ 9.3% (~ 1 in 11) |
| Warm Neptune | 0.20 AU | 1.0 $R_\odot$ (G2V) | ~ 2.3% (~ 1 in 43) |
| Earth-Sun analog | 1.00 AU | 1.0 $R_\odot$ (G2V) | ~ 0.47% (~ 1 in 215) |
| Habitable M-dwarf planet | 0.05 AU | 0.2 $R_\odot$ (M4V) | ~ 1.9% (~ 1 in 53) |

---

## Transit Timescales and Analytical Durations


The transit profile is demarcated by four contact points:
- $t_1$: First contact (planet exterior disk first touches stellar limb).
- $t_2$: Second contact (planet completely interior to stellar disk; start of flat bottom).
- $t_3$: Third contact (planet interior disk first touches opposite stellar limb).
- $t_4$: Fourth contact (planet completely exits stellar disk).

### 1. Total Transit Duration ($T_{\text{tot}} = t_4 - t_1$)


$$T_{\text{tot}} = \frac{P}{\pi} \arcsin\left( \frac{R_\star}{a} \frac{\sqrt{(1 + k)^2 - b^2}}{\sin i} \right)$$

For $a \gg R_\star$ and circular orbits ($e = 0$):

$$T_{\text{tot}} \approx \frac{P R_\star}{\pi a} \sqrt{(1 + k)^2 - b^2}$$

### 2. Ingress and Egress Duration ($\tau = t_2 - t_1 = t_4 - t_3$)


$$\tau \approx \frac{P R_\star}{\pi a} \frac{k}{\sqrt{1 - b^2}} = \frac{P R_p}{\pi a \sqrt{1 - b^2}}$$

Notice that the ratio of ingress duration to total duration directly constrains the radius ratio and impact parameter (Winn 2010, for $k \ll 1$):

$$\frac{\tau}{T_{\text{tot}}} \approx \frac{k}{1 - b^2}$$

---

## The Rossiter-McLaughlin (RM) Effect


The Rossiter-McLaughlin effect is an anomalous radial velocity perturbation observed during a transit, caused by the occultation of localized velocity components of the rotating stellar photosphere (**Rossiter 1924, McLaughlin 1924, Queloz et al. 2000**):

### Mathematical Formulation


The semi-amplitude of the anomalous velocity excursion is approximately:

$$\Delta v_{\text{RM}} \approx \left( \frac{R_p}{R_\star} \right)^2 (v \sin I_\star) \sqrt{1 - b^2}$$

where $v \sin I_\star$ is the projected equatorial rotational velocity of the host star.

---

## Measuring Spin-Orbit Alignment: The Angle $\lambda$


The morphological shape of the RM anomaly directly reveals the **sky-projected spin-orbit obliquity angle $\lambda$** (the angle between the stellar rotation vector $\boldsymbol{\Omega}_\star$ and the planetary orbital angular momentum vector $\mathbf{L}_{\text{orb}}$ projected onto the plane of the sky):

```
                     SPIN-ORBIT ALIGNMENT TOPOLOGIES
 1. Well-Aligned (lambda ~ 0 deg)      2. Polar Orbit (lambda ~ 90 deg)     3. Retrograde (lambda ~ 180 deg)
    Ingress: Redshift                     Occults only blueshifted (or          Ingress: Blueshift
    Egress:  Blueshift                    redshifted) hemisphere;               Egress:  Redshift
    Symmetric antisigmoid                 Monotonic single-sign anomaly         Completely inverted curve!
```

### True 3D Stellar Obliquity $\psi$


While RM spectroscopy measures the 2D projected angle $\lambda$, the true three-dimensional stellar obliquity $\psi$ is derived via spherical trigonometry:

$$\cos \psi = \cos I_\star \cos i + \sin I_\star \sin i \cos \lambda$$

where the stellar inclination $I_\star$ is determined by combining the star's projected rotational velocity $v \sin I_\star$, stellar radius $R_\star$, and photometric rotation period $P_{\text{rot}}$:

$$\sin I_\star = \frac{(v \sin I_\star) P_{\text{rot}}}{2\pi R_\star}$$

### Astrophysical Implications


- **Hot Jupiters around cool stars ($T_{\text{eff}} \lesssim 6250\text{ K}$)**: Predominantly aligned ($\lambda \approx 0^\circ$), maintained by strong tidal dissipation in deep convective envelopes (**Winn et al. 2010**).
- **Hot Jupiters around hot stars ($T_{\text{eff}} \gtrsim 6250\text{ K}$; Kraft break)**: Show a broad range of obliquities, including polar and retrograde orbits. This is often read as evidence that some close-in giants arrived through dynamical routes (planet-planet scattering, Kozai-Lidov cycles) rather than smooth disk migration, with tides realigning the cool-star systems.

---

## Cross-Links & Vault Navigation


- Master Map of Content: [[Exoplanetary_Astrophysics_MOC]]
- Previous Lecture: [[14_Stellar_Activity_and_Radial_Velocity_Jitter]]
- Next Lecture: [[16_Transit_Light_Curve_Modeling_and_Limb_Darkening]]
- Related Notes: Transit photometry and Mandel-Agol formulation | [[Exoplanet Transit Geometry and Impact Parameter]]

## Lecture Visuals & Rossiter-McLaughlin Effect


![exo spectra p05](../../../assets/images/exo_spectra_p05.png)
*Rotational broadening of a line profile for several $v \sin i$ (Gray, Fig. 18.6) and average equatorial velocities of main sequence stars by spectral type. Source: lecture_EP_01_12_2025.pdf, p. 5.*

![exo spectra p18](../../../assets/images/exo_spectra_p18.png)
*Rossiter-McLaughlin anomaly of XO-3b observed with SOPHIE, with the fitted sky-projected obliquity $\lambda = 70^\circ$ (Hebrard et al. 2008). Source: lecture_EP_01_12_2025.pdf, p. 18.*

## Linked References


- [[Rossiter-McLaughlin effect and spin-orbit obliquity]]
- [[Exoplanetary_Astrophysics_MOC]]
