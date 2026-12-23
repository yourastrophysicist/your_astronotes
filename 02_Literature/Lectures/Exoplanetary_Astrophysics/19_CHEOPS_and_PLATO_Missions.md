---
layout: "default"
title: "19_CHEOPS_and_PLATO_Missions"
---
# Lesson 19 – Dedicated Characterization Missions: CHEOPS and PLATO


*Exoplanetary Astrophysics, Prof. Giampaolo Piotto (Lecture 22/12/2025)*  
*Index: [[Exoplanetary_Astrophysics_MOC]]*

---

## The Transition from Discovery to High-Precision Characterization


While Kepler and TESS were designed as wide-angle discovery surveys to map exoplanetary occurrence, the field's current frontier is **high-precision bulk characterization**: determining the radius $R_p$, mass $M_p$, bulk density $\bar{\rho}_p$, and evolutionary age $\tau_\star$ of individual planets to sub-percent accuracy.

![exo 2025-12-22 p09 cheops followup](../../../assets/images/exo_2025-12-22_p09_cheops_followup.png)
*CHEOPS as a follow-up mission, radii from transits combined with masses from radial velocity surveys. Source: lecture_22_12_2025.pdf, p. 9.*

Without combining high-precision radius ($< 2\%$) and mass ($< 10\%$), the internal composition of small planets ($R_p \le 2.0 R_\oplus$) remains degenerate among rocky cores, water worlds, and mini-gas envelopes.

---

## CHEOPS: CHaracterizing ExOPlanet Satellite (ESA S1 Mission)


CHEOPS represents the European Space Agency's first Small-class (S1) mission, developed by an international consortium led by the University of Bern with major scientific and optical leadership from INAF and the University of Padova:

![exo 2025-12-22 p12 cheops spacecraft](../../../assets/images/exo_2025-12-22_p12_cheops_spacecraft.png)
*The CHEOPS spacecraft, 1.3 m long and 250 kg. Source: lecture_22_12_2025.pdf, p. 12.*

### 1. Mission Parameters


- **Launch**: December 18, 2019, aboard a Soyuz-Fregat rocket from CSG Kourou.
- **Platform**: Mass $\approx 280\text{ kg}$; 3-axis stabilized platform with star trackers providing $8''$ RMS pointing jitter.
- **Telescope**: 33 cm aperture ($f/8$) Ritchey-Chrétien optical design with a 300 mm primary mirror and a $20'$ circular field of view.

### 2. The Deliberate Defocusing Strategy


Unlike imaging systems that strive for sharp diffraction cores, CHEOPS deliberately defocuses the stellar PSF into a smooth circular disk spanning **$\approx 30\text{ pixels}$ in diameter ($30''$)**:
- **Mitigating Flat-Field Errors**: Spreading starlight across hundreds of pixels averages out intra-pixel sensitivity variations and pixel-to-pixel quantum efficiency variations ($PRNU \sim 0.1\%$).
- **Preventing Saturation**: Enables long exposure times on bright benchmark stars ($V \sim 6 - 12\text{ mag}$) without saturating the CCD potential wells.
- **Photometric Precision**: Delivers an ultra-stable photometric precision of **$\approx 15 - 20\text{ ppm}$ over a 6-hour transit** for $V \approx 9$ stars.

### 3. Core Science Exploitations


- **Targeted Follow-Up**: Pointing at single, pre-selected planetary targets identified by RV surveys (HARPS/ESPRESSO) or TESS mono-transits to catch transits and refine orbital ephemerides.
- **Atmospheric Phase Curves**: Measuring optical planetary phase curves (reflected light and day-night thermal redistribution) to extract geometric albedos and longitudinal brightness maps.
- **TTV Architecture Refinement**: Tracking secular and resonant timing variations across multi-year baselines.

---

## PLATO: PLAnetary Transits and Oscillations of Stars (ESA M3 Mission)


PLATO is the third Medium-class (M3) mission in ESA's Cosmic Vision program:
- **Launch**: 2026/2027 aboard Ariane 6 to the Sun-Earth $L_2$ Lagrange point.
- **Nominal Science Duration**: 4 years nominal (with consumables sized for $>8$ years).

![exo 2025-12-22 p43 plato methods](../../../assets/images/exo_2025-12-22_p43_plato_methods.png)
*PLATO methods. Transit photometry, asteroseismology and ground-based RV give the planet radius, mass and age. Source: lecture_22_12_2025.pdf, p. 43.*

### Core Science Objective


Detect and characterize **terrestrial exoplanets up to the habitable zone of solar-like (F5–K7) stars**, providing a full bulk inventory (radius, mass, density, and age) of true Earth-Sun analogs.

---

## The PLATO Multi-Telescope Camera Array


A monolithic telescope cannot combine a wide field of view ($>2,000\text{ deg}^2$) with large aperture ($>0.5\text{ m}$) without intolerable geometric aberrations (astigmatism, coma, distortion). PLATO solves this via a segmented, **multi-camera optical array**:

![exo 2025-12-22 p46 plato camera](../../../assets/images/exo_2025-12-22_p46_plato_camera.png)
*The PLATO cameras, 24 normal and 2 fast cameras with overlapping fields. Source: lecture_22_12_2025.pdf, p. 46.*

### Camera Array Specifications


- **24 "Normal" Cameras (NCams)**:
  - 12 cm dioptric refractor telescopes ($f/3$), each feeding a focal plane of 4 CCDs ($4510 \times 4510$ pixels each, $18\ \mu\text{m}$ pitch).
  - Grouped into four sub-arrays of 6 cameras whose lines of sight are tilted by **$9.2^\circ$** from the central instrument pointing axis.
  - Generates an overlapping sky coverage where the central field is monitored by 24 cameras simultaneously, intermediate regions by 18, 12, or 6 cameras.
  - Cadence: $25\text{ seconds}$.
- **2 "Fast" Cameras (FCams)**:
  - Point toward the center; operate in two broad spectral bands (Red and Blue) at a rapid cadence of **$2.5\text{ seconds}$**.
  - Monitor bright benchmark stars ($V \le 8$) and act as the spacecraft's fine guidance sensors (FGS).
- **Total Field of View**: Over **$2,132\text{ deg}^2$** on the sky.
- **Focal Plane Detector Area**: Total of **104 CCDs ($26 \times 4$)**, comprising **$>2.1$ Gigapixels**, making PLATO the largest digital imaging system ever built for space astronomy.

---

## Asteroseismology: Unlocking the Stellar Age and Interior


PLATO's ultra-high photometric precision enables continuous measurement of non-radial p-mode acoustic stellar pulsations:

![exo 2025-12-22 p42 astero params](../../../assets/images/exo_2025-12-22_p42_astero_params.png)
*Stellar radius and mass uncertainties from asteroseismology and Gaia for PLATO stars. Source: lecture_22_12_2025.pdf, p. 42.*

### Asteroseismic Scaling Relations


1. **Large Frequency Separation ($\Delta \nu$)**:
   The frequency spacing between acoustic modes of consecutive radial orders ($n$) directly probes the stellar mean density:

   $$\Delta \nu \propto \sqrt{\bar{\rho}_\star} \propto \left( \frac{M_\star}{M_\odot} \right)^{1/2} \left( \frac{R_\star}{R_\odot} \right)^{-3/2}$$

2. **Frequency of Maximum Power ($\nu_{\text{max}}$)**:
   Proportional to the acoustic cut-off frequency, scaling directly with surface gravity:

   $$\nu_{\text{max}} \propto \frac{g_\star}{\sqrt{T_{\text{eff}}}} \propto \left( \frac{M_\star}{M_\odot} \right) \left( \frac{R_\star}{R_\odot} \right)^{-2} \left( \frac{T_{\text{eff}}}{T_{\text{eff}, \odot}} \right)^{-1/2}$$

3. **Small Frequency Separation ($\delta \nu_{02}$)**:
   Sensitive to the sound speed gradient in the stellar core, which decreases as hydrogen fuses into helium, providing a direct measurement of the **stellar age**:

   $$\tau_\star \text{ determined to } < 10\% \text{ accuracy}$$

By pairing asteroseismic stellar parameters ($M_\star, R_\star, \tau_\star$) with transit photometry ($R_p/R_\star$) and ESPRESSO radial velocities ($M_p$), PLATO will deliver the first accurately age-dated bulk density measurements for Earth-sized habitable zone planets across the Galaxy.

---

## Cross-Links & Vault Navigation


- Master Map of Content: [[Exoplanetary_Astrophysics_MOC]]
- Previous Lecture: [[18_Space_Transit_Surveys_TTVs_and_Resonances]]
- Next Lecture: [[20_Exoplanet_Atmospheres_and_Transmission_Spectroscopy]]
- Related Notes: Transit photometry and Mandel-Agol formulation | Mass-radius diagram and interior models

## Linked References


- [[Space transit observatories and CHEOPS-PLATO missions]]
- [[Exoplanetary_Astrophysics_MOC]]
