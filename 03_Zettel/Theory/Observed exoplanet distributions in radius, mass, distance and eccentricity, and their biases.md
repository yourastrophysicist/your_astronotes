---
title: "Observed exoplanet distributions in radius, mass, distance and eccentricity, and their biases"
type: zettel
created: 2026-10-19
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - demographics
  - statistics
  - selection-bias
---

# Observed exoplanet distributions in radius, mass, distance and eccentricity, and their biases

> *Among the 6,445 known planets, small and low-mass planets outnumber giants even though giants are easier to find, close-in planets dominate because the methods favour them, masses span more than four orders of magnitude, and eccentricities take any value, unlike the Solar System.*

---

## The general trends (lecture of 19 October 2026)
| quantity | what the census shows | how much to trust it |
|---|---|---|
| radius | 78.8% of the 4,826 planets with a radius have $R \le 6\,R_\oplus$, the largest bin is 2 to 6 $R_\oplus$ (43.4%) | robust, the bias goes the other way |
| mass | of the 2,197 with a true mass, 22.7% have $M \le 10\,M_\oplus$ and 37.6% have $M > 300\,M_\oplus$. In the 0 to 100 $M_\oplus$ zoom the peak is at 2 to 6 $M_\oplus$ | the mass sample is pulled towards giants, read it with care |
| semi-major axis | about 960 planets below 0.15 AU, the Earth sits in the tail | strongly biased by the methods |
| mass range | from below an Earth mass to the 13 $M_J$ border, about 4130 $M_\oplus$ | robust |
| eccentricity | most planets near $e = 0$ like the Solar System, with a long tail of high $e$ | the spike is partly fits with $e$ fixed to 0 |

> Numbers from the slides of 19 October 2026 (NASA Exoplanet Archive, 12 and 15 October). In class the "37.6%" threshold was heard as 100 $M_\oplus$, the slide says 300.

![exo 2026-10-19 p05 mass radius samples](../../assets/images/exo_2026-10-19_p05_mass_radius_samples.png)

- **Why the two samples disagree.** A radius comes from a transit, so the radius sample is almost the transit sample, where small planets win easily. A true mass needs a strong RV signal ($K \propto M_p$) on a planet that also transits, or TTVs, so giants are over-represented. The slide subtitle says it in one line, "masses and radii, different samples".

![exo 2026-10-19 p07 mass range zoom](../../assets/images/exo_2026-10-19_p07_mass_range_zoom.png)

- **Small beats large.** Large planets are easier to detect by transit and by radial velocity, so the excess of small planets is real and not a selection effect. In the Solar System the split is about 50-50 (four rocky, four giants), which is not the general case.
- **Close beats far, but do not believe it.** Transits and radial velocities, which found most planets, are far more efficient for short periods. A transit needs the alignment, with probability $R_\star / a$, and the radial velocity amplitude falls as $P^{-1/3}$. The plot of number against distance is "strongly biased by the observational techniques" and there is a second bias he will discuss later.
- **A second bias in distance (slide 8).** Low-mass planets are easier to find around low-mass stars, and those planets tend to have shorter orbits. So the excess of close-in planets mixes the method bias with a host-star bias. The slide ends "I think the question is open." Kepler also saw nothing beyond about 1 AU, because three transits in about 4 years need $P \lesssim 1.3$ yr.

![exo 2026-10-19 p08 distance histogram](../../assets/images/exo_2026-10-19_p08_distance_histogram.png)

- **Eccentricity.** Most planets sit at $e \approx 0$ like the Solar System, but many have high eccentricity (slide 9). The high values are probably mostly a result of evolution after formation, through gravitational interactions between planets in multi-planet systems and through interaction of the forming planet with its disk. Part of the spike at zero is short-period planets fitted with $e$ fixed to 0 after tidal circularisation (my addition).

![exo 2026-10-19 p09 eccentricity](../../assets/images/exo_2026-10-19_p09_eccentricity.png)

- **Everything on one plot.** The archive mass-period diagram shows each method in its own corner, and Earth and Venus below every RV planet at their period.

![exo 2026-10-19 p02 mass period](../../assets/images/exo_2026-10-19_p02_mass_period.png)

## Why the distributions matter
- The distribution of the main parameters constrains formation and evolution. The clearest example is the radius valley ([[Small exoplanets and the Fulton radius valley]]).
- The properties of planets depend on many parameters at once. Size and mass of the planet, type of host star, period or semi-major axis, metallicity of the system, age. With few planets per bin, every statistic is partial. His warning. The next lectures may feel confusing, and that is the state of the field, not a fault of the student.

## Selection functions in one line each (my addition)

$$\mathcal{P}_{\rm tr} \simeq \frac{R_\star}{a} \propto P^{-2/3}, \qquad K \propto M_p \sin i\, P^{-1/3}, \qquad \alpha_{\rm astrom} \propto \frac{M_p\, a}{M_\star\, d}$$

- Transits and radial velocities fall with distance, astrometry grows with it. The empty region around 1 to 10 AU and below Saturn mass is a hole in detectability, not in nature ([[Exoplanet detection methods compared, mass and semi-major axis coverage and biases]]).

---

## Wikipedia definitions

- **Selection bias**. Distortion of a statistical result because the sample is not chosen at random from the population. ([Wikipedia](https://en.wikipedia.org/wiki/Selection_bias))
- **Orbital eccentricity**. The amount by which an orbit deviates from a circle, 0 for circular and between 0 and 1 for elliptical. ([Wikipedia](https://en.wikipedia.org/wiki/Orbital_eccentricity))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-19 Exoplanetary Astrophysics
- [[Confirmed exoplanet census of October 2026 and the small overlap between mass and radius samples]]
- [[Working classes of exoplanets by radius and by mass]]
- [[Exoplanet demographic distributions and survey completeness]]
- [[Exoplanetary Diversity and Solar System Non-Representativeness]]
- [[Solar System orbital architecture, coplanar prograde, and the retrograde exoplanet puzzle]]
- [[Geometric transit probability R star over a]]
- **Checked 2026-10-20** against the slide deck lecture_19_10_2026.pdf. 37.6% is $M > 300\,M_\oplus$ in the true-mass sample. The summary slides were made with ChatGPT and carry archive sources, the histograms of slides 6 to 9 come from an older teaching page.