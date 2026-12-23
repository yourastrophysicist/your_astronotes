---
layout: "default"
title: "11_High_Precision_Spectrographs_and_Doppler_Measurement"
---
# Lesson 11 – Radial Velocity II: High-Precision Spectrographs


*Exoplanetary Astrophysics, Prof. Giampaolo Piotto (Lecture 17/11/2025)*  
*Index: [[Exoplanetary_Astrophysics_MOC]]*

---

## The Doppler Measurement Threshold and Precision Milestones


Detecting an Earth-mass planet in the habitable zone of a solar-type star ($K \sim 9\text{ cm s}^{-1}$) demands an instrumental measurement stability of $\sigma_{\text{RV}} \lesssim 10\text{ cm s}^{-1}$ sustained over years:

![exo 2025-11-17 p02 rv precision](../../../assets/images/exo_2025-11-17_p02_rv_precision.png)
*Evolution of radial velocity precision with time, up to ESPRESSO at the VLT. Source: lecture_EP_17_11_2025.pdf, p. 2.*

### The Sub-Atomic Detector Shift Challenge


Consider a high-resolution echelle spectrograph with resolving power $R = \frac{\lambda}{\Delta \lambda} \approx 115,000$ and a typical CCD detector with physical pixel pitch $\Delta x_{\text{pix}} = 15\ \mu\text{m}$.
- A single detector pixel spans a velocity width of:

  $$\Delta v_{\text{pix}} = \frac{c}{R \cdot n_{\text{samp}}} \approx \frac{3 \times 10^8\text{ m s}^{-1}}{115,000 \times 3.2} \approx 815\text{ m s}^{-1}\text{ pixel}^{-1}$$

- To measure an Earth-reflex signal ($K = 0.09\text{ m s}^{-1}$), the physical displacement of the spectrum on the silicon detector is:

  $$\Delta x = \Delta x_{\text{pix}} \cdot \frac{K}{\Delta v_{\text{pix}}} = 1.5 \times 10^{-5}\text{ m} \cdot \frac{0.09}{815} \approx 1.6 \times 10^{-9}\text{ m} = 1.6\text{ nm}$$

- For a $10\text{ cm s}^{-1}$ precision threshold, the required centroid shift corresponds to **$\approx 10^{-4}$ of a pixel**—equivalent to the physical diameter of a few silicon lattice atoms.

---

## Environmental Stabilization and Systematic Drift Sources


Because physical shifts of nanometers mimic planetary signals, high-precision spectrographs must eliminate all environmental instabilities:

**Environmental sensitivities**

| Physical variable | Induced velocity shift | Engineering requirement |
| :--- | :--- | :--- |
| Atmospheric pressure $P$ | ~ 300 m/s per 1 mbar | High vacuum (< $10^{-5}$ mbar) |
| Temperature $T$ | ~ 100 m/s per 1 K | Active control (< 0.001 K) |
| Telescope guiding and pointing | ~ 10 to 50 m/s per arcsec | Fiber double scrambling |

### 1. Refractive Index of Air ($\Delta P$)


The wavelength of light in air is $\lambda_{\text{air}} = \lambda_{\text{vac}} / n_{\text{air}}$. The refractive index of air depends on barometric pressure according to the Edlén formula:

$$\frac{\partial n_{\text{air}}}{\partial P} \approx 2.7 \times 10^{-7}\text{ mbar}^{-1} \implies \frac{\Delta v}{c} = \frac{\Delta n}{n} \implies \Delta v \approx 80 - 100\text{ m s}^{-1}\text{ mbar}^{-1}$$

A weather-induced barometric change of only $1\text{ mbar}$ produces an apparent Doppler shift three orders of magnitude larger than an Earth analog. Consequently, spectrographs like HARPS and ESPRESSO operate within high-vacuum stainless steel vessels maintained at:

$$P < 10^{-5}\text{ mbar}$$

### 2. Thermal Expansion ($\Delta T$)


Thermal expansion of the heavy optical bench and the diffraction grating alters the grating groove spacing $d$:

$$\frac{\Delta \lambda}{\lambda} = \frac{\Delta d}{d} = \alpha_{\text{thermal}} \Delta T$$

For standard structural steel ($\alpha_{\text{thermal}} \approx 1.2 \times 10^{-5}\text{ K}^{-1}$), a temperature shift of $1\text{ K}$ shifts the spectrum by $\Delta v = c \cdot \alpha_{\text{thermal}} \approx 3600\text{ m s}^{-1}$. Stable operation requires multi-layered thermal shielding:

$$\Delta T < 0.001\text{ K} \quad (\le 1\text{ mK})$$

---

## Optical Fiber Feeding and Image Scrambling


Direct slit spectrographs mounted on telescope Cassegrain foci suffer from optical path variations: atmospheric seeing, telescope tracking errors, and guiding jitter move the stellar PSF across the slit, shifting the spectral illumination centroid by dozens of $\text{m s}^{-1}$.

**Optical fiber double scrambling.** Light from the telescope focus enters fiber A with non-uniform illumination. A pair of inverting lenses exchanges the near field and the far field, and fiber B then delivers uniform illumination to the spectrograph collimator.

### Mechanics of Scrambling


1. **Circular Optical Fibers**: Provide azimuthal scrambling, transforming a non-uniform stellar PSF into a symmetric, azimuthally uniform illumination pattern.
2. **Double Scrambler**: An optical relay consisting of two identical micro-lenses placed between two fiber segments. The optical train maps the **near-field** (the spatial intensity distribution at the exit face of Fiber A) into the **far-field** (the angular pupil distribution entering Fiber B), and vice-versa.
3. **Octagonal Fibers**: Modern systems (HARPS-N, ESPRESSO) incorporate octagonal cross-section fibers, which break the cylindrical symmetry of internal reflections, delivering scrambling efficiencies exceeding $99.9\%$.

---

## The ESPRESSO Spectrograph Architecture @ ESO VLT


ESPRESSO (Echelle SPectrograph for Rocky Exoplanets and Stable Spectroscopic Observations) represents the state-of-the-art facility for ultra-high-precision Doppler spectroscopy:

**ESPRESSO 4-UT combiner modes.** The light of VLT UT1 to UT4 (8.2 m each) travels through the front-end optical Coudé trains to a dual-fiber feed and into the ESPRESSO vacuum tank in the underground bunker.

- Single-UT high resolution (HR), $R \sim 140{,}000$ (1 UT, 8.2 m)
- Single-UT ultra-high resolution (UHR), $R \sim 220{,}000$ (1 UT, 8.2 m)
- 4-UT combined medium resolution (MR), $R \sim 70{,}000$ (simultaneous 16 m equivalent aperture)

### Key Technical Specifications


- **Location**: Subterranean Combined-Coudé laboratory beneath the VLT Paranal platform.
- **Wavelength Coverage**: Complete optical spectrum from $380\text{ nm}$ to $788\text{ nm}$ in a single exposure.
- **Detector Array**: Mosaic of two $9k \times 4k$ CCD detectors ($10\ \mu\text{m}$ pitch) with custom curvature to correct field astigmatism.
- **Radial Velocity Performance**: Demonstrates on-sky short-term repeatability $< 10\text{ cm s}^{-1}$ and long-term instrument drift stability $< 20\text{ cm s}^{-1}$.

---

## Cross-Links & Vault Navigation


- Master Map of Content: [[Exoplanetary_Astrophysics_MOC]]
- Previous Lecture: [[10_Radial_Velocity_Foundations_and_Keplerian_Orbits]]
- Next Lecture: [[12_AI_and_Machine_Learning_in_Exoplanet_Science]]
- Related Notes: Exoplanet detection techniques | Radial velocity method and Keplerian orbits

## Linked References


- [[High-precision spectrographs and laser frequency combs]]
- [[Exoplanetary_Astrophysics_MOC]]
