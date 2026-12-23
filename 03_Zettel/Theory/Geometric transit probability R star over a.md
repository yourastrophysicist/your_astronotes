---
title: "Geometric transit probability R star over a"
type: zettel
created: 2026-10-06
moc:
  - "[[Computational_Astrophysics_MOC]]"
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - transit-probability
  - observational-bias
---

# Geometric transit probability R star over a

> *For a randomly oriented circular orbit the chance that a planet transits is about the stellar radius divided by the semi-major axis, so close-in planets are favoured.*

---

## Derivation (circular orbit, standard geometry)
The planet transits if its orbital plane passes within a cylinder of radius $R_\star$ pointed at the observer. On a sphere of radius $a$ the transiting orbits fill a band of area $2\pi a\cdot 2R_\star$ out of the total $4\pi a^{2}$,

$$P_{\rm tr}=\frac{2\pi a\,(2R_\star)}{4\pi a^{2}}=\frac{R_\star}{a}.$$

A finer version uses $(R_\star+R_p)/a$ and an eccentricity factor $1/(1-e^2)$.

## Eccentric orbits and the survey count (Exoplanets, 2026-11-30)
With $e$ and $\omega$ known from RVs (Winn 2011),

$$p_{\rm tra} = \frac{R_\star \pm R_p}{a}\,\frac{1+e\sin\omega}{1-e^2},\qquad p_{\rm occ} = \frac{R_\star \pm R_p}{a}\,\frac{1-e\sin\omega}{1-e^2},$$

plus including grazing transits, minus for full ones. Marginalising over $\omega$ leaves $1/(1-e^2)$ for both. The limit for $R_p \ll R_\star$, $e = 0$ is $p_{\rm tra} \approx 0.005\,(R_\star/R_\odot)(a/1\,\text{AU})^{-1}$. Piotto assumes orbits oriented at random, "not sure it's completely true". The number of stars needed is in [[Transit survey yield, N about one over eta times the transit probability, and why surveys watch hundreds of thousands of stars]], the Solar System values in [[Solar System planets seen in transit from outside, depth, probability, duration and time in transit]]. Source: 2026-11-30 Exoplanets, lecture_EP_30_11_2026.pdf, pp. 8 to 10, and lecture_EP_01_12_2026.pdf, p. 6.

## Numbers
- Earth seen from outside the Solar System. $R_\odot/1\ \text{AU}=6.96\times10^{5}/1.496\times10^{8}\approx0.47\%$, so about **200 Sun-like stars** with an Earth are needed to catch one transit.
- Jupiter at $5.2\ \text{AU}$, about $0.09\%$.
- A dwarf planet at $40\ \text{AU}$, about $0.01\%$.
- The lecturer set the Earth and Jupiter computation as an exercise, the numbers above are the standard result.

## Consequences
- The probability **falls with distance**, so transit surveys are biased toward close-in planets.
- Hence missions observe huge numbers of stars, see [[Survey design trade-offs, aperture, field of view and target brightness]].
- Smaller stars increase the depth for a fixed planet size, not the probability.

---

## Wikipedia definitions

- **Astronomical transit**. The passage of a small body in front of a larger one. ([Wikipedia](https://en.wikipedia.org/wiki/Planetary_transit))
- **Orbital inclination**. The angle between the orbital plane and a reference plane, here the plane of the sky. ([Wikipedia](https://en.wikipedia.org/wiki/Orbital_inclination))
- **Impact parameter**. The offset between the stellar and planet centres at mid-transit. ([Wikipedia](https://en.wikipedia.org/wiki/Impact_parameter))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Geometry of a transit|600](https://commons.wikimedia.org/wiki/Special:FilePath/Transit_diagram_angles.png?width=700)
*Geometry of a transit* ([Commons file page](https://commons.wikimedia.org/wiki/File:Transit_diagram_angles.png))

![exo 2026-11-30 p09 transit probability](../../assets/images/exo_2026-11-30_p09_transit_probability.png)
*Transit and occultation probabilities with eccentricity and blind-survey marginalisation* (p. 9 of lecture_EP_30_11_2026.pdf, Winn 2011).

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]] and [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-06 Computational Astrophysics
- **Prof source**: POD_CA25_Lecture1_introduction to_Exoplanets.pdf, slide 33
- [[Exoplanet Transit Geometry and Impact Parameter]]
- [[Exomoons and transiting dwarf planets as open detection problems]]
- [[Exoplanet demographic distributions and survey completeness]]
