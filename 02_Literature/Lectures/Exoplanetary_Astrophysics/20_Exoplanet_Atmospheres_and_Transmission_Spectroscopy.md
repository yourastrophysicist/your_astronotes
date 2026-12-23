---
layout: "default"
title: "20_Exoplanet_Atmospheres_and_Transmission_Spectroscopy"
---
# Lesson 20 – Exoplanet Atmospheres and Transmission Spectroscopy


*Exoplanetary Astrophysics, Prof. Giampaolo Piotto (Lecture 23/12/2025)*  
*Index: [[Exoplanetary_Astrophysics_MOC]]*

> **Source check (2026-10-27).** Slides: lecture_23_12_2025.pdf. They cover reflection spectra (Cahoy et al. 2010), transmission spectroscopy and the scale height, WASP-43b (Kreidberg et al. 2015), high-resolution cross-correlation spectroscopy (CRIRES, H$_2$O in HD 189733 b), opacities, the first detection of Na in HD 209458 b (Charbonneau et al. 2002), the Sing et al. (2016) survey, LBT results (Nascimbeni et al. 2013), JWST and WASP-39 b, the K2-18 b DMS debate (Madhusudhan et al. 2023, 2025, and the reanalyses), the ELT and Ariel. The equations below are standard. The per-band wavelengths, the Ariel instrument ranges and the HRCCS velocity numbers are background, not checked line by line against the slides. A table of scale heights and ppm signals for four planets was removed on this date because its numbers were not sourced.

---

## Observing Channels for Exoplanet Atmospheres


Atmospheric characterization provides the link between bulk planetary properties and environmental chemistry. Three primary observational geometries are employed in modern exoplanetology:

---

## Transmission Spectroscopy: Mathematical Formulation


During a primary transit, starlight filters horizontally through an annular atmospheric ring of thickness $\delta R_p(\lambda)$ at the planetary day-night terminator:

The wavelength-dependent apparent transit depth is:

$$\delta(\lambda) = \left( \frac{R_{\text{eff}}(\lambda)}{R_\star} \right)^2 \approx \frac{R_p^2 + 2 R_p h_{\text{eff}}(\lambda)}{R_\star^2} = \delta_0 + \Delta \delta(\lambda)$$

where the spectral modulation depth is:

$$\Delta \delta(\lambda) \approx \frac{2 R_p h_{\text{eff}}(\lambda)}{R_\star^2}$$

### The Atmospheric Scale Height $H$


The effective atmospheric absorbing height $h_{\text{eff}}(\lambda)$ scales with the **isothermal pressure scale height** $H$:

$$H \equiv \frac{k_B T_{\text{eq}}}{\mu g_p} = \frac{k_B T_{\text{eq}} R_p^2}{\mu G M_p}$$

where:
- $k_B$: Boltzmann constant ($1.38 \times 10^{-23}\text{ J K}^{-1}$).
- $T_{\text{eq}}$: Planetary equilibrium temperature:

  $$T_{\text{eq}} = T_\star \left( \frac{R_\star}{2a} \right)^{1/2} (1 - A_B)^{1/4}$$

  with Bond albedo $A_B$.
- $\mu$: Mean molecular weight of the atmosphere:
  - Primordial $H_2/He$ atmosphere: $\mu \approx 2.3\text{ amu}$.
  - Water-rich atmosphere ($H_2O$): $\mu \approx 18\text{ amu}$.
  - Secondary terrestrial atmosphere ($N_2 / CO_2$): $\mu \approx 28 - 44\text{ amu}$.
- $g_p$: Planetary surface gravity ($g_p = G M_p / R_p^2$).

### Transmission Spectral Modulation Amplitude


Because an absorption line with cross-section $\sigma(\lambda)$ becomes optically thick across $\Delta N \sim 3 - 5$ scale heights ($h_{\text{eff}} \approx 4-5 H$):

$$\Delta \delta_{\text{feature}} \approx \frac{2 R_p (n H)}{R_\star^2} \approx \frac{8 - 10 R_p H}{R_\star^2}$$

The slides (p. 8) give the orders of magnitude $H_{\rm Earth} \sim 8$ km and $H_{\rm hot\ Jupiter} \sim 500$ km.

Notice that small planets around M dwarfs yield transmission signals an order of magnitude larger than around G dwarfs, because $R_\star$ is much smaller ($\Delta \delta \propto R_\star^{-2}$).

---

## Chemical Fingerprints and Spectral Physics


### 1. Key Molecular Signatures


- **Water Vapor ($H_2O$)**: Dominant infrared absorber in hydrogen-rich atmospheres. Vibrational-rotational absorption bands at $0.94, 1.15, 1.40, 1.90,$ and $2.70\ \mu\text{m}$.
- **Carbon Dioxide ($CO_2$)**: Intense fundamental vibration mode centered at **$4.3\ \mu\text{m}$**. First definitively detected by the JWST Transiting Exoplanet Community ERS team in **WASP-39b** (Nature 2023).
- **Carbon Monoxide ($CO$)**: Strong ro-vibrational bands at $2.3\ \mu\text{m}$ and $4.6\ \mu\text{m}$. The $C/O$ abundance ratio serves as a critical tracer of planet formation location relative to the $H_2O, CO_2,$ and $CO$ snow lines in the protoplanetary disk.
- **Methane ($CH_4$)**: Strong absorption bands at $1.66, 2.3, 3.3,$ and $7.7\ \mu\text{m}$. Expected in cool atmospheres ($T_{\text{eq}} \lesssim 1000\text{ K}$), where thermochemical equilibrium converts $CO$ to $CH_4$.

### 2. Continuum Opacities: Rayleigh Scattering vs Clouds & Hazes


- **Rayleigh Scattering**: In cloud-free atmospheres, elastic scattering off $H_2$ molecules produces an opacity scaling as $\sigma(\lambda) \propto \lambda^{-4}$. This creates a diagnostic blue-slanted transmission slope:

  $$\frac{d R_{\text{eff}}}{d\ln \lambda} = \alpha H = -4 H$$

- **Aerosols (Clouds and Hazes)**:
  - **Clouds**: Liquid or solid condensates ($MgSiO_3, Fe, Al_2O_3$ in hot Jupiters; $H_2O$ in temperate worlds). Particles with radii larger than the observing wavelength ($a_{\text{grain}} \ge \lambda$) produce wavelength-independent grey extinction, flattening transmission spectra and concealing molecular absorption bands.
  - **Hazes**: Small organic tholins produced via photochemical dissociation in upper atmospheres, causing steep non-Rayleigh scattering slopes extending into the near-infrared.

---

## High-Resolution Cross-Correlation Spectroscopy (HRCCS)


While space-based telescopes (JWST, Hubble) measure low-to-medium resolution spectra ($R \sim 100 - 3,000$), ground-based 8-meter telescopes utilize high-resolution echelle spectrographs ($R \sim 100,000$, e.g., CRIRES+@VLT, GIANO@TNG, IGRINS):

### Doppler De-aliasing


1. The host star's lines move by only $\sim 10 - 100\text{ m s}^{-1}$, while telluric lines in Earth's atmosphere are stationary ($v = 0$).
2. In contrast, a close-in hot Jupiter accelerates across its orbit with velocities:

   $$K_p = \sqrt{\frac{G M_\star}{a}} \approx 100 - 200\text{ km s}^{-1}$$

3. The thousands of ro-vibrational lines of the planetary atmosphere shift across dozens of detector pixels during a single transit or eclipse.
4. By cross-correlating high-resolution spectra with synthetic molecular line lists, the planetary signal emerges as a prominent peak in the velocity space $(K_p, v_{\text{sys}})$, measuring:
   - Chemical detections at $>10\sigma$ confidence.
   - Atmospheric day-to-night winds ($v_{\text{wind}} \sim 1 - 5\text{ km s}^{-1}$).
   - The planet's orbital velocity $K_p$. With the stellar semi-amplitude $K_\star$ this gives the mass ratio, since both carry the same $\sin i$:

     $$M_p = M_\star \frac{K_\star}{K_p}$$

     For a non-transiting planet, $K_p$ and Kepler's third law also give the inclination, which makes this one of the few ways to get its true mass.

---

## Dedicated Atmospheric Survey Missions: Ariel


**Ariel (Atmospheric Remote-sensing Infrared Exoplanet Large-survey)** is ESA's M4 Cosmic Vision mission (launch scheduled for 2029 to Sun-Earth $L_2$):
- **Telescope**: 1-meter off-axis Cassegrain telescope ($1100 \times 730\text{ mm}$ primary mirror) cooled to $< 55\text{ K}$.
- **Spectrometers**:
  - VISPhot: Optical photometry ($0.50 - 0.60\ \mu\text{m}$).
  - FGS1 & FGS2: Near-IR photometers ($0.60 - 0.80\ \mu\text{m}$ and $0.80 - 1.10\ \mu\text{m}$).
  - NIRSpec: Low-resolution prism spectrometer ($1.10 - 1.95\ \mu\text{m}, R \sim 15$).
  - AIRS: Mid-infrared grating spectrometer covering $1.95 - 7.80\ \mu\text{m}$ with resolving power $R \approx 30 - 100$.
- **Mission Goal**: Conduct the first unbiased, homogeneous statistical census of **$\sim 1,000$ exoplanet atmospheres** ranging from super-Earths to Jupiter-mass gas giants, constraining bulk elemental compositions ($C/O, N/O, [M/H]$) and chemical evolution across the Galaxy.

---

## Cross-Links & Vault Navigation


- Master Map of Content: [[Exoplanetary_Astrophysics_MOC]]
- Previous Lecture: [[19_CHEOPS_and_PLATO_Missions]]
- Next Lecture: [[21_Protoplanetary_Disks_and_Planet_Formation_Mechanisms]]
- Related Notes: Exoplanetary atmospheres and transmission spectroscopy | [[08_Exoplanet_Atmospheric_Retrieval_Frameworks_and_TauREx]]

## Linked References


- [[Exoplanet atmospheric scale height and transmission spectroscopy]]
- [[Exoplanetary_Astrophysics_MOC]]
