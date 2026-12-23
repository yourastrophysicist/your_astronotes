---
title: "Exoplanet detection methods compared, mass and semi-major axis coverage and biases"
type: zettel
created: 2026-10-06
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - detection-methods
  - observational-bias
---

# Exoplanet detection methods compared, mass and semi-major axis coverage and biases

> *Each detection method covers a different region of the mass versus semi-major axis plane, so the empty Solar System analogue region is a detection limit and not evidence that the Solar System is rare.*

---

## What each method measures

| method | measures | favours | main bias |
| :--- | :--- | :--- | :--- |
| Radial velocity | $M_p\sin i$, $P$, $e$ | massive planets, bright quiet stars, all periods but small $K$ at long $P$ | minimum mass only, stellar activity noise |
| Transit | $R_p/R_\star$, $i$, $P$ | large close-in planets, small stars | probability $R_\star/a$ falls with distance |
| Direct imaging | planet flux, orbit | young massive planets far from the star | needs high contrast and angular resolution |
| Timing | arrival-time delays | planets around pulsars (down to asteroid masses) | few suitable hosts |
| Microlensing | mass ratio, projected separation | wide orbits and free-floating planets | single unrepeatable event, Roman will expand it |
| Astrometry | 2D stellar wobble | massive wide planets around nearby stars | needs micro-arcsecond precision (Gaia) |

## Discovery statistics (Zingales lecture, October 2026)
- More than **6,300** confirmed exoplanets, with spikes in the yearly count from Kepler and K2.
- By method. **Transit about 74%, radial velocity about 20%, microlensing about 4%, direct imaging about 1%.**
- First planets in **1992** around a pulsar (timing), first around a main-sequence star in **1995** (51 Pegasi b). Forecast up to at least **20,000** with PLATO.

## The mass versus semi-major axis diagram (Piotto lecture)
- Plot planet mass in Jupiter masses against semi-major axis in AU, coloured by method. Transits populate small $a$, radial velocity extends to larger $a$, imaging sits far out and young.
- The region where the Solar System planets live (Jupiter at 5 AU, Earth at 1 AU) is empty. Even on 25 September 2026 it contains only the Solar System planets. This is a **technology limit**. If the region stays empty once we can detect planets there, only then could we say the Solar System is peculiar.
- We never see the planet in most methods, we see the star, so characterising the star and its activity is the main challenge, see [[Stellar activity timescales, the R prime HK index, and choice of target stars]].

## Why use several methods
The methods are complementary. Transits plus radial velocity give a bulk density, see [[Combining radial velocity and transits, true mass, radius and bulk density]]. Microlensing and imaging probe the cold outer region that transits and radial velocity miss.

---

## Wikipedia definitions

- **Methods of detecting exoplanets**. Most methods are indirect, a planet is deduced from a signal in its host star. A Sun-like star is about a billion times brighter than the light reflected by its planets, so very few planets are imaged directly. ([Wikipedia](https://en.wikipedia.org/wiki/Methods_of_detecting_exoplanets))
- **Doppler spectroscopy**. Detects planets from the periodic Doppler shift of the host star's spectrum. ([Wikipedia](https://en.wikipedia.org/wiki/Doppler_spectroscopy))
- **Pulsar planet**. A planet orbiting a pulsar, found from the delay of the pulses, the first confirmed exoplanets in 1992. ([Wikipedia](https://en.wikipedia.org/wiki/Pulsar_planet))
- **Nancy Grace Roman Space Telescope**. A NASA infrared space telescope launched on 30 August 2026 toward the Sun-Earth L2 point, with a microlensing planet survey among its goals. ([Wikipedia](https://en.wikipedia.org/wiki/Nancy_Grace_Roman_Space_Telescope))
- **Hot Jupiter**. A giant planet with a very short orbital period, easy to find in both transits and radial velocity. ([Wikipedia](https://en.wikipedia.org/wiki/Hot_Jupiter))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Confirmed exoplanets by detection method|600](https://commons.wikimedia.org/wiki/Special:FilePath/Confirmed_exoplanets_by_methods_EPE.svg?width=700)
*Confirmed exoplanets by detection method* ([Commons file page](https://commons.wikimedia.org/wiki/File:Confirmed_exoplanets_by_methods_EPE.svg))

![Discovery methods chart|600](https://commons.wikimedia.org/wiki/Special:FilePath/Exoplanets_discovery_methods_chart.png?width=700)
*Discovery methods chart* ([Commons file page](https://commons.wikimedia.org/wiki/File:Exoplanets_discovery_methods_chart.png))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]] and [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-06 Astrophysics Laboratory 2, Prof. Piotto
- **Prof source**: lecture_laboratory_07_10_2025.pdf, slides 2 to 10
- [[Exoplanet demographic distributions and survey completeness]]
- [[Gravitational microlensing of planetary systems]]
- [[Exoplanet imaging]]
- [[Astrometric exoplanet detection and Gaia astrometry]]
- [[Millisecond pulsar timing and planetary companions]]
- [[Exoplanetary Diversity and Solar System Non-Representativeness]]
- **Verify**: percentages come from the Computational Astrophysics lecture and change as the catalogue grows. Roman launched on 30 August 2026, check its microlensing schedule.
