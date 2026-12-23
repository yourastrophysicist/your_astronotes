---
title: "Confirmed exoplanet census of October 2026 and the small overlap between mass and radius samples"
type: zettel
created: 2026-10-13
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - demographics
  - statistics
---

# Confirmed exoplanet census of October 2026 and the small overlap between mass and radius samples

> *About 6,400 planets are confirmed, three quarters of them from transits. The planets with a measured mass and the planets with a measured radius are mostly different planets, so the density is known for a minority.*

---

## The numbers quoted in class (status of 12 October 2026)

| quantity | value | how sure |
|---|---|---|
| confirmed planets | 6,445 (6,455 on 15 October) | slides of 19 October |
| multi-planet systems | more than 1,000 | clear in the recording |
| from Kepler | 2,786 | garbled, verify |
| found by transits | 4,781 (74.2%) | slide 3 |
| found by radial velocity | 1,203 (18.7%) | slide 3 |
| microlensing, imaging | 292, 97 | slide 3 |
| transiting (any discovery method) | 4,811 | slide 3 |
| with a true mass | 2,192 | slide 3 |
| with minimum mass $M \sin i$ only | 1,100 | slide 3 |
| with a radius | 4,822 | slide 3 |

![exo 2026-10-19 p03 census tables](../../assets/images/exo_2026-10-19_p03_census_tables.png)

- **Minimum overlap (my check).** $2{,}192 + 4{,}822 - 6{,}445 = 569$, so at least 569 planets have both a true mass and a radius, hence a density. The true number is larger only if many planets have neither, which is rare since almost every planet has one of the two.
- A planet's discovery method can differ from the methods used later to measure it (slide 4). That is why 4,811 transit while only 4,781 were found by transit.

- Order of the methods by yield. Transits, then radial velocities, then microlensing, with astrometry near the bottom.
- TESS is still observing and keeps adding candidates and confirmed planets.
- Microlensing should grow strongly with the **Roman Space Telescope**, and astrometry with the Gaia release of December 2026 ([[Gaia astrometric planets on edge-on orbits as PLATO targets for inner transiting planets]]).

## What is measured for whom
- **Radius.** Almost all the radii come from transits.
- **Mass.** For many radial velocity planets the inclination is unknown and may never be known, so the number is the minimum mass $M_p \sin i$.
- The census table also counts planets in bins of radius and of mass, following [[Working classes of exoplanets by radius and by mass]].

## The overlap problem
- The set of planets with a mass and the set with a radius overlap only in a small part.
- The interesting quantity needs both.

  $$\rho = \rho_\oplus\,\frac{M/M_\oplus}{(R/R_\oplus)^3}$$

- Without the density the kind of planet (rocky, water rich, gas rich) stays open ([[Exoplanet mass-radius and mass-density diagrams and planetary diversity]]).
- Reason (my addition). Kepler observed faint stars, so most of its planets are out of reach for radial velocities, and most radial velocity planets do not transit because the transit probability is $R_\star/a$.
- PLATO was conceived to reduce this dichotomy, with bright targets and a planned radial velocity follow-up ([[PLATO mission strategy, input catalogue and ground-based follow-up]]).

## What statistics are possible
- The sample is limited, and more so once it is divided into classes, but it is enough to start.
- Frequencies are wanted as a function of the spectral type of the host star and of the class of planet.
- For **Jupiter-like planets** the frequencies are statistically significant.
- For **Earth-like planets** there is no reliable number yet. Many more Neptunes and Jupiters are known than Earth-size planets, and the uncertainties are very large.
- The counts are not frequencies. They have to be corrected for what each method can detect ([[Exoplanet demographic distributions and survey completeness]]).

---

## Wikipedia definitions

- **Exoplanet**. A planet outside the Solar System. Several thousand are confirmed, most of them found by the transit method. ([Wikipedia](https://en.wikipedia.org/wiki/Exoplanet))
- **Methods of detecting exoplanets**. The set of indirect and direct techniques, led in yield by transit photometry and Doppler spectroscopy. ([Wikipedia](https://en.wikipedia.org/wiki/Methods_of_detecting_exoplanets))
- **Minimum mass**. The lower limit $M \sin i$ obtained from radial velocities when the orbital inclination is unknown. ([Wikipedia](https://en.wikipedia.org/wiki/Minimum_mass))
- **Nancy Grace Roman Space Telescope**. A NASA infrared observatory whose bulge survey is designed to find planets by microlensing. ([Wikipedia](https://en.wikipedia.org/wiki/Nancy_Grace_Roman_Space_Telescope))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-13 Exoplanetary Astrophysics
- [[Combining radial velocity and transits, true mass, radius and bulk density]]
- [[Kepler mission results, K2 and the abundance of small planets]]
- [[Survey design trade-offs, aperture, field of view and target brightness]]
- **Checked 2026-10-20** against the deck lecture_19_10_2026.pdf (archive of 12 October), except the Kepler count. These counts change every week, so quote them with the date.
- 2026-10-19 Exoplanetary Astrophysics
