---
title: "Gaia astrometric planets on edge-on orbits as PLATO targets for inner transiting planets"
type: zettel
created: 2026-10-13
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
  - "[[Gaia_DR4_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - astrometry
  - Gaia
  - PLATO
---

# Gaia astrometric planets on edge-on orbits as PLATO targets for inner transiting planets

> *Astrometry finds distant giant planets and measures the inclination of their orbits. If planetary systems are flat, the stars whose outer giant is seen edge on are the best places to look for transits of inner planets, and so for systems built like the Solar System.*

---

## The starting point
- Astrometry is today one of the least productive methods in number of planets.
- With the Gaia release expected on **2 or 3 December 2026** Prof. Piotto expects that number to grow by more than two orders of magnitude.
- Most of the new objects will be **candidates**. Confirming them will take a large amount of work. His comment, "good thesis".

## Why these planets are special
- The astrometric signal grows with the distance of the planet from its star, so the method finds long periods and wide orbits.
$$\alpha = \frac{M_p}{M_\star}\,\frac{a}{d}$$
- Transits and radial velocities lose sensitivity there. Astrometry is complementary to them and reaches planets beyond the distance of Jupiter and Saturn ([[Astrometric exoplanet detection and Gaia astrometry]]).
- Astrometry measures the orbit on the sky, so it gives the **inclination**, and with it the true mass and not a minimum mass.

## The idea
1. Select the astrometric planets and candidates whose orbit is nearly parallel to the line of sight ($i$ close to 90 degrees).
2. Do not expect the outer planet to transit. The probability is extremely low.
3. Assume that the planets of one system share nearly the same orbital plane, as in the Solar System and in most known multiple systems.
4. Observe those stars with **PLATO** and search for transits of inner planets.

- The prize is what is still missing from the census, a system with inner small planets and outer giants, as in the Solar System.
- It is a matter of probability and may give nothing.

## Numbers behind the argument (my addition)
- A planet at semi-major axis $a$ transits if $\lvert90^\circ - i\rvert < \arcsin(R_\star/a)$. For a Sun-like star this is $0.05^\circ$ at 5 AU and $2.7^\circ$ at 0.1 AU.
- For a randomly oriented system the chance that a planet at 0.1 AU transits is $R_\star/a \simeq 4.7\%$. If the outer giant is known to be edge on to within a degree and the mutual inclinations are of a few degrees, the chance rises to several tens of percent.
- The accuracy of the astrometric inclination, a few degrees at best for most candidates, sets how sharp the selection can be.

## Candidates that support each other
- Even unconfirmed astrometric candidates are worth observing. Each planet found in the same system raises the probability that the candidate is real.
- This is the logic used for Kepler, where candidates in multiple systems were promoted to confirmed planets on statistical grounds.
- Prof. Piotto keeps a distinction. A transiting object is confirmed as a planet only when its **mass** is measured, because only the mass excludes a brown dwarf or a white dwarf. A high probability is validation ([[Transit false positive vetting and blending validation]]).

---

## In class (7 Dec 2026) and Gaia DR4 status
- Following the 2 December 2026 Gaia DR4 release, Prof. Piotto confirmed that **many hundreds of Gaia candidate planets lie inside the PLATO field** and that he is actively pushing his collaborators (**"I'm fighting with my collaborators since Friday"**) to extract the outer giants whose orbits lie nearly edge-on to the line of sight ($i \approx 90^\circ$).
- While the outer Gaia giants ($1\text{--}5$ AU, $P \sim 10$ yr) themselves have **"really, really, really very low probability"** of transiting, pairing edge-on Gaia outer giants with PLATO inner transiting Earth-analogues is the direct route to testing **whether our Solar System architecture is unique or reproducible**.
- **DR4 proof of concept (`DPACP-248`)**: Four new $< 13\,M_{\rm J}$ gold-sample outer giants already appear around known transiting-planet hosts (**TOI-1260**, **K2-284**, **TOI-1533**, **TIC 390586021**) with astrometric inclinations $i = 88^\circ, 91^\circ, 88^\circ, 96^\circ$, consistent with coplanarity ([[DPACP-248_Brown_Dwarfs_and_Giant_Planets\|DPACP-248, p. 22]]).

---

## Wikipedia definitions

- **Gaia**. An ESA astrometry mission that measured positions, parallaxes and proper motions of about two billion stars from 2014 to 2025. ([Wikipedia](https://en.wikipedia.org/wiki/Gaia_(spacecraft)))
- **PLATO**. An ESA mission that will search for transiting planets, down to Earth-size planets in the habitable zone of Sun-like stars, around bright stars. ([Wikipedia](https://en.wikipedia.org/wiki/PLATO_(spacecraft)))
- **Astrometry**. The measurement of the positions and motions of celestial bodies, used to detect planets through the wobble of the host star on the sky. ([Wikipedia](https://en.wikipedia.org/wiki/Methods_of_detecting_exoplanets#Astrometry))
- **Orbital inclination**. The tilt of an orbit, measured for exoplanets from the plane of the sky, so that 90 degrees is edge on. ([Wikipedia](https://en.wikipedia.org/wiki/Orbital_inclination))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]] | [[Gaia_DR4_MOC]]
- **Source lecture note**: 2026-10-13 Exoplanetary Astrophysics and 2026-12-07 Exoplanetary Astrophysics
- **Prof source**: lecture_EP_07_10_2025.pdf, slide 35 (2025/2026 deck)
- [[PLATO mission strategy, input catalogue and ground-based follow-up]]
- [[Geometric transit probability R star over a]]
- [[Solar System orbital architecture, coplanar prograde, and the retrograde exoplanet puzzle]]
- [[Exoplanet detection methods compared, mass and semi-major axis coverage and biases]]
- [[Kepler-90, the eight planet system and the record for planet multiplicity]]
- [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]]
