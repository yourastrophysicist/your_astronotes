---
title: "Barycentric velocity correction and flux-weighted exposure time in radial velocity surveys"
type: zettel
created: 2026-11-17
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - radial-velocity
  - timing
---

# Barycentric velocity correction and flux-weighted exposure time in radial velocity surveys

> *The observer moves at thirty kilometres per second around the Sun and hundreds of metres per second with Earth's rotation, four to five orders of magnitude above a ten centimetre per second planet signal.*

---

## Scale of the observer's motion
- Every observatory moves relative to the target star, whether on the ground or in space (HST, JWST and Ariel all orbit at least around the Sun).
- Two dominant motions set the scale of the correction on Earth.
  - **Orbital revolution around the Sun**, roughly $30\text{ km s}^{-1}$, varying along Earth's elliptical orbit in both magnitude and direction.
  - **Diurnal rotation of the Earth**, about $460\text{ m s}^{-1}$ at the equator and scaling with observatory latitude.
- Compared with the $\sim 10\text{ cm s}^{-1}$ target for an Earth-mass planet in a $1\text{ AU}$ orbit around a Sun-like star, these velocities are $4$ to $5$ orders of magnitude larger ($\sim 3\times 10^5$ dynamic range). Secondary Solar System motions also contribute at smaller scales.

## Reducing to the Solar System Barycentre
- Measured radial velocities must be transformed to the Solar System Barycentre (SSB), the most dynamically stable reference point.
- Doing so at sub-$\text{m s}^{-1}$ accuracy requires three ingredients.
  1. **Observation epoch**, known to high precision via GPS-synchronized observatory clocks and recorded in FITS headers.
  2. **Observatory position**, longitude, latitude and altitude on Earth.
  3. **Earth ephemeris and star astrometry**, planetary ephemerides (e.g. NASA JPL) combined with the target's sky coordinates, proper motion ($\alpha, \delta, \alpha', \delta'$), parallax and aberration, reducing uncertainties to a few $\text{cm s}^{-1}$ (p. 29).
- In class Piotto recommended **Wright and Eastman (2014)** (p. 28), which gives the full relativistic equations, constants and ephemeris sources for sub-$\text{m s}^{-1}$ barycentric radial velocity correction.

## Flux-weighted exposure mid-time and differential broadening
- Faint host stars require exposures of $30$ to $60\text{ min}$ to reach adequate $S/N$.
- Over a $30$ to $60\text{ min}$ exposure, the star moves across the sky (changing airmass and atmospheric absorption) and sky transparency (such as passing clouds) can fluctuate, so photons are not collected uniformly in time.
- Applying the barycentric correction to the simple geometric midpoint of the exposure introduces velocity errors when flux arrived mostly at the beginning or end of the integration. An **exposure meter** is required to compute the **flux-weighted effective time** (centroid of intensity, p. 30).
- Furthermore, over a $\sim 1\text{ h}$ integration Earth rotates and moves along its orbit, changing the projected velocity vector $\mathbf{v}_{\rm obs}\cdot\hat{\mathbf{n}}$ during the exposure (by $\sim 70\text{ m s}^{-1}$ over $72\text{ min}$ in the reference plot, p. 31). This **differential Earth velocity** smears and broadens the stellar line profile and must also be accounted for in the $10\text{ cm s}^{-1}$ regime.

---

## Wikipedia definitions
- **Barycentric Julian Date**. The Julian Date corrected for light-travel time and relativistic clock offsets to the Solar System barycentre. ([Wikipedia](https://en.wikipedia.org/wiki/Barycentric_Julian_Date))
- **Jet Propulsion Laboratory Development Ephemeris**. Standard numerical ephemerides of Solar System bodies used for high-precision astronomical reductions. ([Wikipedia](https://en.wikipedia.org/wiki/Jet_Propulsion_Laboratory_Development_Ephemeris))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Figures

![exo 2025-11-24 p27 barycentric motion](../../assets/images/exo_2025-11-24_p27_barycentric_motion.png)
*Orbital ($\pm 30\text{ km s}^{-1}$ maximum) and rotational ($\pm 460\text{ m s}^{-1}$ maximum) components of the barycentric velocity correction* (p. 27 of lecture_EP_24_11_2025.pdf).

![exo 2025-11-24 p30 exposure meter](../../assets/images/exo_2025-11-24_p30_exposure_meter.png)
*Flux-weighted intensity centroid measured by an exposure meter compared against the geometric midpoint under variable cloud cover* (p. 30 of lecture_EP_24_11_2025.pdf).

![exo 2025-11-24 p31 differential velocity](../../assets/images/exo_2025-11-24_p31_differential_velocity.png)
*Differential Earth velocity drift during a long integration ($\sim 70\text{ m s}^{-1}$ over $72\text{ min}$) causing smearing of spectral lines* (p. 31 of lecture_EP_24_11_2025.pdf).

---

## Vault Connections
- **Parent MOC**. [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**. 2026-11-17 Exoplanetary Astrophysics, Prof. Piotto
- **Prof source**. lecture_EP_24_11_2025.pdf, slides 27 to 33 (2025/2026 reference deck), the same slides are pp. 28 to 33 of lecture_EP_17_11_2026.pdf (last year's p. 33 was dropped)
- [[Target coordinates for barycentric correction, ICRS J2000, proper motion, parallax and radial velocity from SIMBAD]]
- [[BJD_TDB with astropy, EarthLocation, SkyCoord with space motion, mid-exposure time and light_travel_time]]
- [[Two problems of a Julian Date in UTC, leap seconds and the TDB scale, and why transit times are given in BJD_TDB]]
