---
title: "High-resolution spectroscopy of exoplanet atmospheres, Doppler trails and the square root of N lines gain"
type: zettel
created: 2026-12-22
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - atmospheres
  - high-resolution-spectroscopy
  - doppler-effect
---

# High-resolution spectroscopy of exoplanet atmospheres, Doppler trails and the square root of N lines gain

> *Individual planetary absorption lines are buried below the noise in a single spectrum, but combining many resolved lines boosts the signal-to-noise ratio by $\sqrt{N_{\mathrm{lines}}}$, while the planet's rapid orbital motion pulls its spectral trail away from stationary stellar and telluric lines.*

---

## Core idea
In high-resolution spectroscopy (HRS), we do not initially need to isolate any single chemical feature. Just as radial velocity searches combine thousands of stellar lines to measure the star's reflex motion, atmospheric HRS combines all resolved planetary absorption lines across the bandpass to detect the Doppler shift of the planet itself.

## Signal-to-noise scaling
In the photon-limited regime, combining $N_{\mathrm{lines}}$ spectral lines gives:

$$
\mathrm{SNR}_{\mathrm{planet}} = \frac{S_p \sqrt{N_{\mathrm{lines}}}}{\sqrt{S_\star + \sigma_{\mathrm{bg}}^2 + \sigma_{\mathrm{read}}^2 + \sigma_{\mathrm{dark}}^2}}
$$

where $S_p$ and $S_\star$ are the planet and star signals per resolution element, and $\sigma_{\mathrm{bg}}, \sigma_{\mathrm{read}}, \sigma_{\mathrm{dark}}$ represent background, readout, and dark noise. At low spectral resolution ($R \sim 100$), molecular bands blur together and individual lines are lost; at high resolution ($R \sim 30{,}000\text{--}100{,}000$), many sharp lines remain separable.

## Why planetary motion separates the signal
- The host star moves slowly around the barycentre (down to $\sim 10\text{ cm s}^{-1}$ for an Earth-Sun analogue).
- Telluric lines from the Earth's atmosphere remain essentially fixed at zero velocity relative to the observer.
- By contrast, the planet orbits fast ($\sim 30\text{ km s}^{-1}$ for the Earth around the Sun).
- Over a time series of spectra (for example, 42 sequential exposures), planetary lines trace a slanted path in wavelength versus time, moving from redshift to blueshift around the orbit.
  - Phase $0.25$ (first quadrature): maximum redshift away from the observer.
  - Phase $0.75$ (second quadrature): maximum blueshift toward the observer.
- For reflected starlight, the stellar light reflected by the planet carries the Doppler shift of **both** the star's motion and the planet's orbital motion.

## Total measured planetary velocity
The observed velocity of the planetary lines in ground-based data is:

$$
V_p = V_{\mathrm{RV}} + V_{\mathrm{sys}} + V_{\mathrm{bary}}
$$

where $V_{\mathrm{RV}}$ is the variable Keplerian radial velocity of the planet around the barycentre, $V_{\mathrm{sys}}$ is the constant systemic velocity (proper motion of the star-planet barycentre), and $V_{\mathrm{bary}}$ is the observer's velocity due to the Earth's motion (which varies across multi-day campaigns and must be corrected).

## Vault Connections
- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-12-22 - Exoplanetary Astrophysics (Lecture 24, Prof. Piotto)
- **Prof source**: lecture_23_12_2025.pdf, pp. 11 to 14 (2025/2026 reference deck)
- [[Transiting exoplanets as double-lined spectroscopic eclipsing binaries, model-independent mass ratio and true masses]]
- [[Exoplanet atmospheric scale height and transmission spectroscopy]]
- [[Photon-limited radial velocity precision, pixels, number of lines, signal to noise and resolution]]
- [[Barycentric velocity correction and flux-weighted exposure time in radial velocity surveys]]
