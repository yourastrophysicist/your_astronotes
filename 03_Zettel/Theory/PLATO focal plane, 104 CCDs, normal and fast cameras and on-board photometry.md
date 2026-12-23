---
title: "PLATO focal plane, 104 CCDs, normal and fast cameras and on-board photometry"
type: zettel
created: 2026-10-07
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - PLATO
  - CCD
  - missions
---

# PLATO focal plane, 104 CCDs, normal and fast cameras and on-board photometry

> *PLATO carries 104 CCDs of 4510 by 4510 pixels, about 2.1 gigapixels, which is too much to send to the ground, so most of the photometry is done on board.*

---

## Numbers
- CCD format **4510 by 4510 pixels**, so $4510^{2} \approx 2.03\times10^{7}$ pixels each.
- **26 cameras with 4 CCDs each**, $26\times4 = 104$ CCDs and $104 \times 2.03\times10^{7} \approx 2.1\times10^{9}$ pixels.
- Sensitive area about $0.74\ \text{m}^2$ (last year's slide. The recording sounds like 0.24).
- **24 normal cameras**. Classical full frame CCDs, exposure **25 s**.
- **2 fast cameras** for the very bright stars. **Frame transfer** CCDs, exposure **2.5 s**, ten times shorter, so bright stars do not saturate. Half of each CCD is masked.

## Telemetry limit
At 25 s cadence the raw data rate would be

$$\frac{2.1\times10^{9}\ \text{pixels} \times 16\ \text{bit}}{25\ \text{s}} \approx 1.3\ \text{Gbit/s},$$

far beyond the downlink from L2 (my estimate, the lecture only says the telemetry does not allow it). So for most stars only a small **window** of pixels around the star is used, and the photometry, the same operation done by hand in the lab, is done **automatically by on-board software**.

## Exoplanetary Astrophysics, 21 Dec 2026
- The lecture confirms **24 normal and 2 fast cameras**, the fast ones for stars brighter than about magnitude 8 at 2.5 s, the normal ones at 25 s.
- Spoken area **0.72 m$^2$** of CCDs, "the largest focal plane" flown. The 2025 slide gives 0.74 m$^2$.
- Images are downloaded for about 20,000 stars, the rest is centroiding and aperture photometry on board. The central computer was built in Italy under Rosario Cosentino. The pointing of the cameras is in [[PLATO camera layout, four groups of six cameras offset by 9 degrees and a field seen by 6 to 24 cameras]]. Source 2026-12-21 Exoplanetary Astrophysics (`60:53 to 67:03`).

## Why it matters
- The detector parameters must be known before launch and tracked in flight because the CCDs degrade, see [[Charge transfer efficiency and radiation damage of CCDs in space]].
- The point spread function work for PLATO is done in Padova, see [[PLATO mission strategy, input catalogue and ground-based follow-up]].

---

## Wikipedia definitions

- **PLATO**. PLAnetary Transits and Oscillations of stars, an ESA space telescope planned for launch in March 2027, the third medium-class mission of the Cosmic Vision programme. ([Wikipedia](https://en.wikipedia.org/wiki/PLATO_(spacecraft)))
- **Charge-coupled device**. An integrated circuit of coupled capacitors used as an image sensor. ([Wikipedia](https://en.wikipedia.org/wiki/Charge-coupled_device))
- **Lagrange point**. A point of equilibrium for a small body under the gravity of two massive orbiting bodies. PLATO will orbit the Sun-Earth L2 point. ([Wikipedia](https://en.wikipedia.org/wiki/Lagrange_point))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Visualisation of the PLATO spacecraft with its 26 cameras|600](https://commons.wikimedia.org/wiki/Special:FilePath/ESA_Plato_mission_visualisation.jpg?width=700)
*Visualisation of the PLATO spacecraft with its 26 cameras* ([Commons file page](https://commons.wikimedia.org/wiki/File:ESA_Plato_mission_visualisation.jpg))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]] and [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-07 Astrophysics Laboratory 2, Prof. Piotto
- **Prof source**: lecture_08_10_2025.pdf, slide 6 and lecture_laboratory_07_10_2025.pdf, slides 47 to 50
- [[PLATO mission strategy, input catalogue and ground-based follow-up]]
- [[PLATO benchmark stars and the B1 B2 B3 levels]]
- [[Full frame CCD, frame transfer CCD and CMOS readout architectures compared]]
- [[Survey design trade-offs, aperture, field of view and target brightness]]
- [[TESS Target Pixel Files and Custom Aperture Masks]]
- [[Undersampled PSF and pixel phase, a star on the centre of a pixel or on the corner of four]]
- **Verify**: the split 24 plus 2 is from the mission description, the lecture only says two telescopes are for bright stars. Area 0.74 against 0.24 square metres.
