---
title: "Survey design trade-offs, aperture, field of view and target brightness"
type: zettel
created: 2026-10-06
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - missions
  - survey-design
  - TESS
  - CHEOPS
  - PLATO
---

# Survey design trade-offs, aperture, field of view and target brightness

> *Every transit mission trades the number of stars against the brightness of the stars and the time spent on each field.*

---

## The physics behind the choices
- The probability of a transit is about $R_\star/a$ (0.5% for an Earth around the Sun), so about 200 Sun-like stars with planets are needed for one transit, see [[Geometric transit probability R star over a]].
- The number of stars rises steeply toward faint magnitudes (the luminosity function is exponential in magnitude). A big mirror sees many faint stars, but **faint stars cannot be followed with high-resolution radial velocity**, which needs bright stars.

## Missions compared
| mission | design | targets | time per field | consequence |
| :--- | :--- | :--- | :--- | :--- |
| CoRoT (ESA, 2006) | small telescope, continuous stares | not designed for planets | long | a handful of planets |
| Kepler (NASA, 2009) | 0.95 m, 100 deg$^2$ | about 200,000 faint stars | 4.5 years | thousands of candidates, few masses |
| TESS (NASA, 2018) | four small cameras (about 10 to 12 cm) | bright stars, nearly the whole sky | **27 days** per sector | periods below about 13 days (two transits), many single transits |
| CHEOPS (ESA, 2019) | one 30 cm telescope | one known target at a time | as needed | refines ephemeris and radius |
| PLATO (ESA, planned March 2027) | 26 small cameras | bright stars, about 2300 deg$^2$ field | at least 2 years (up to 4) | Earth analogues around Sun-like stars |

## The follow-up chain
1. TESS finds candidates, often single transits with unknown period.
2. CHEOPS re-observes, gives the **ephemeris** (so transits are not lost) and a better radius from a higher signal-to-noise light curve.
3. ESPRESSO and HARPS-N measure the mass from the radial velocity.
4. JWST (about 25% of its time on atmospheres) and later the ELT study the atmosphere, which is best observed during transit.

A period from a single sector needs two transits, so longer periods come only by chance when a field is revisited years later.

## In class, 15 Dec 2026 (2026-12-15 lecture)

- **The refreshed optical-magnitude dichotomy (`70:55 to 76:00`, `lecture_16_12_2025.pdf p. 35`)**. Showing an updated Dec 2026 histogram of planet detections against host-star optical magnitude, Piotto stressed that transit radii peak at faint Kepler stars while RV masses peak at bright stars ($V \lesssim 11$), leaving almost no small rocky planets ($R_p < 2\,R_\oplus$) with both radius and mass. See [[The magnitude dichotomy between transit radius and radial velocity mass surveys]].
- **Ground-based surveys and Eddington (`48:45 to 63:09`, `pp. 21 to 33`)**. Ground arrays (`MEarth`, `SuperWASP`, `HATNet`, `TRAPPIST`, `NGTS`) overcome low transit probabilities via wide fields or M-dwarf targeting, but hit diurnal cycle limits against multi-hour transits. Europe's multi-telescope `Eddington` mission was cancelled before Kepler, making `PLATO` essential to fill the long-period terrestrial gap. See [[Ground-based wide-field transit surveys, MEarth, SuperWASP, HATNet, TRAPPIST and NGTS]].

---

## Wikipedia definitions

- **Transiting Exoplanet Survey Satellite**. TESS launched in April 2018 into a highly elliptical orbit of about 13.7 days and surveys most of the sky in sectors. ([Wikipedia](https://en.wikipedia.org/wiki/Transiting_Exoplanet_Survey_Satellite))
- **CHEOPS**. A European space telescope launched on 18 December 2019, with a 30 cm Ritchey-Chretien telescope that measures the sizes of known planets. ([Wikipedia](https://en.wikipedia.org/wiki/CHEOPS))
- **PLATO**. An ESA space telescope under development for launch in March 2027, the third medium-class mission of the Cosmic Vision programme. ([Wikipedia](https://en.wikipedia.org/wiki/PLATO_(spacecraft)))
- **James Webb Space Telescope**. The large infrared space telescope used for exoplanet atmospheres, among other things. ([Wikipedia](https://en.wikipedia.org/wiki/James_Webb_Space_Telescope))
- **Extremely Large Telescope**. The ESO ground telescope with a 39 m mirror, planned to start operating around 2030. ([Wikipedia](https://en.wikipedia.org/wiki/Extremely_Large_Telescope))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![TESS observing sectors across the sky|600](https://commons.wikimedia.org/wiki/Special:FilePath/TESS_science_sector_suddivision.jpg?width=700)
*TESS observing sectors across the sky* ([Commons file page](https://commons.wikimedia.org/wiki/File:TESS_science_sector_suddivision.jpg))

![Visualisation of the PLATO mission|600](https://commons.wikimedia.org/wiki/Special:FilePath/ESA_Plato_mission_visualisation.jpg?width=700)
*Visualisation of the PLATO mission* ([Commons file page](https://commons.wikimedia.org/wiki/File:ESA_Plato_mission_visualisation.jpg))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]] and [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-06 Astrophysics Laboratory 2, Prof. Piotto and 2026-12-15 Exoplanetary Astrophysics, Lecture 22
- **Prof source**: lecture_laboratory_07_10_2025.pdf, slides 34 to 44 and lecture_16_12_2025.pdf, slides 21 to 35
- [[Space transit observatories and CHEOPS-PLATO missions]]
- [[Kepler mission results, K2 and the abundance of small planets]]
- [[PLATO mission strategy, input catalogue and ground-based follow-up]]
- [[Exoplanet Transit Geometry and Impact Parameter]]
- [[The magnitude dichotomy between transit radius and radial velocity mass surveys]]
- [[Ground-based wide-field transit surveys, MEarth, SuperWASP, HATNet, TRAPPIST and NGTS]]
- **Verify**: the recording gives TESS cameras of 12 cm and CHEOPS 32 cm, official apertures are about 10.5 cm and 30 cm. The ELT aperture is 39 m, not 14 m.
