---
title: "What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging"
type: zettel
created: 2026-11-10
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
  - "[[Gaia_DR4_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - astrometry
---

# What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging
> *Radial velocity sees the star move along one line. Astrometry sees the star trace its ellipse on the sky, so it gets the whole orbit, and with it the mass and the place to point a camera tonight.*

---

## In class (10 Nov 2026)
- An orbit outside the Solar System is fixed by **seven parameters**, the classical elements (period, time of periastron, eccentricity, semi-major axis, inclination, longitude of the node, argument of periastron). He showed the standard figure and asked us to revise the definitions ourselves.
- With many astrometric points along the orbit you fit all of them. The more accurate the points, the smaller the errors on the parameters.
- Out of the fit come the orbit on the sky, the semi-major axis, where the periastron and apoastron are (which sets how much starlight the planet gets), and the **mass of the planet**.
- The fit is also an **ephemeris**. You know where the planet is at any time, so "if I want to try to image this planet tonight, I know where to search".
- Astrometry finds giants far from their star, which are exactly the planets suited to direct imaging. So astrometric planets are natural targets for follow-up photometry and spectroscopy of the planet itself.

## Why the mass comes out (my addition)
- The sky ellipse gives the inclination $i$, so there is no $\sin i$ ambiguity as in radial velocity.
- The angular size of the stellar orbit is $\alpha = a_\star/d$. With the parallax you get $a_\star$ in AU, Kepler's third law with the period gives the total semi-major axis $a$, and $M_p/M_\star = a_\star/a$ gives $M_p$ once $M_\star$ is known.
- The Thiele-Innes form of the fit is on [[Astrometric exoplanet detection and Gaia astrometry]].

## Update (7 Dec 2026 and Gaia DR4)
- **What astrometry alone still leaves open**: Although astrometry fixes $i$, sky-plane fits leave a $\pi$ ambiguity in the ascending node and argument of periastron $(\Omega, \omega) \leftrightarrow (\Omega+\pi, \omega+\pi)$, and a near-equal-mass twin binary ($B \approx \beta$) cancels $a_0 = a\lvert B-\beta\rvert \to 0$ to mimic a planet.
- **Joint 3D astrometry + RV solution**: In 2026-12-07 Exoplanetary Astrophysics, Prof. Piotto demonstrated how combining Gaia $(\Delta\alpha^\star, \Delta\delta)$ with ground-based RV ($v_r$) gives the full 3D reflex motion, breaking $\Omega+\pi$ and solving even complex two-planet wobbles (e.g. **$\epsilon$ Eri b** at $a_0 = 1.62 \pm 0.12$ mas, $i = 32^\circ \pm 3^\circ$, and the 2:1 resonant system **HD 82943 b & c** around an F9 V star with mutual inclination $8^\circ$, Sozzetti et al. 2026; see [[Joint 3D astrometry and radial velocity orbits, breaking inclination and node degeneracies and solving multi-planet systems]]).

---

## Wikipedia definitions
- **Orbital elements**. The parameters that uniquely identify a specific orbit, six for a Keplerian orbit in space plus the epoch. ([Wikipedia](https://en.wikipedia.org/wiki/Orbital_elements))
- **Ephemeris**. A table or model giving the positions of an object at given times. ([Wikipedia](https://en.wikipedia.org/wiki/Ephemeris))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections
- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]] | [[Gaia_DR4_MOC]]
- **Source lecture note**: 2026-11-10 Exoplanetary Astrophysics, Prof. Piotto and 2026-12-07 Exoplanetary Astrophysics, Prof. Piotto
- **Prof source**: lecture_EP_10_11_2026.pdf, slides 12 to 13 and lecture_EP_07_12_2026.pdf, slides 16 to 17
- [[Keplerian orbital elements, conic sections and the two-body relative and barycentric orbit]]
- [[Gaia astrometric planets on edge-on orbits as PLATO targets for inner transiting planets]]
- [[Joint 3D astrometry and radial velocity orbits, breaking inclination and node degeneracies and solving multi-planet systems]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[Direct imaging limits, angular resolution, contrast and the old and young planet regimes]]
- **Verify**. He said "seven parameters" for the orbit. In the usual count that is six elements plus the period, or six plus the epoch, so check the slide for which seven are listed.