---
title: "Combining radial velocity and transits, true mass, radius and bulk density"
type: zettel
created: 2026-10-06
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - radial-velocity
  - transit
  - bulk-density
---

# Combining radial velocity and transits, true mass, radius and bulk density

> *Radial velocity gives the minimum mass, the transit gives the radius and the inclination, and together they give the true mass and the bulk density.*

---

## The two measurements
- **Radial velocity (two-body problem).** The star moves around the barycentre, the line-of-sight component gives a Doppler shift. The amplitude $K$ depends on $M_p\sin i$ and on the star mass (from its spectral type), so we only get a **minimum mass** because $0\le\sin i\le 1$.

  $$K=\left(\frac{2\pi G}{P}\right)^{1/3}\frac{M_p\sin i}{(M_\star+M_p)^{2/3}}\frac{1}{\sqrt{1-e^{2}}}$$

- **Transit (geometry).** The flux drop is $\delta\simeq(R_p/R_\star)^2$. It requires the orbit to be edge-on within one to two degrees, so $\sin i\approx1$, and the shape of the light curve fixes the inclination and other orbit parameters.

## Combining them
With a transit, $i$ is known, so $M_p\sin i$ becomes the **true mass** $M_p$. With the radius we get the volume and the **bulk density**

$$\rho_p=\frac{3M_p}{4\pi R_p^{3}}.$$

Comparison with reference densities tells whether the planet is rocky or gaseous. Earth $5.5\ \text{g/cm}^3$, Neptune $1.6$, Jupiter $1.3$, Saturn below $1$. A planet with Jupiter mass and a large radius, such as HD 209458 b ($\rho\approx0.4\ \text{g/cm}^3$, standard values), is a puffy hot Jupiter.
- **Surface-gravity route (Exoplanets, 2026-12-01).** Combining $K$, $P$ and the transit depth/duration also gives $g_p$ without $R_\star$ (Southworth et al. 2007), and then $\rho_p = 3g_p/(4\pi G R_p)$ once $R_\star$ (and hence $R_p$) comes from stellar models or stellar angular diameter and Gaia parallax (lecture_EP_01_12_2026.pdf, pp. 5 and 7, see [[Planet surface gravity from the RV amplitude, the period and the transit, without the planet mass]]).

## Practical consequences
- The best way to discover and make a first characterisation is to **combine** the two methods.
- The follow-up needs **bright stars**, because high-resolution spectroscopy for radial velocity needs many photons. That is why Kepler found thousands of planets but few have a measured mass, see [[Survey design trade-offs, aperture, field of view and target brightness]].
- Effects on the star. Jupiter moves the Sun by about $12.5\ \text{m/s}$ and the Earth by about $0.09\ \text{m/s}$, see [[Precision radial velocity spectrographs HARPS-N ESPRESSO and the 10 cm per second goal]].

---

## Wikipedia definitions

- **Radial velocity**. The velocity of an object along the line of sight, measured through the Doppler shift of its spectral lines. ([Wikipedia](https://en.wikipedia.org/wiki/Radial_velocity))
- **Doppler spectroscopy**. The planet-finding method that measures periodic radial velocity variations of a star. ([Wikipedia](https://en.wikipedia.org/wiki/Doppler_spectroscopy))
- **Astronomical transit**. A smaller body crossing the disk of a larger one, which dims the larger body slightly. ([Wikipedia](https://en.wikipedia.org/wiki/Planetary_transit))
- **Barycenter**. The centre of mass about which the star and its planet orbit. ([Wikipedia](https://en.wikipedia.org/wiki/Barycenter_(astronomy)))
- **Impact parameter**. The perpendicular offset between a path and the centre of the target, in transits the sky-projected separation at mid-transit. ([Wikipedia](https://en.wikipedia.org/wiki/Impact_parameter))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Doppler spectroscopy, the stellar spectrum shifts as the star orbits|600](https://commons.wikimedia.org/wiki/Special:FilePath/Dopspec-inline.gif?width=700)
*Doppler spectroscopy, the stellar spectrum shifts as the star orbits* ([Commons file page](https://commons.wikimedia.org/wiki/File:Dopspec-inline.gif))

![Transit light curves of the seven TRAPPIST-1 planets|600](https://commons.wikimedia.org/wiki/Special:FilePath/Curvas_de_luz_de_los_siete_planetas_de_TRAPPIST-1_durante_su_tr%C3%A1nsito.png?width=700)
*Transit light curves of the seven TRAPPIST-1 planets* ([Commons file page](https://commons.wikimedia.org/wiki/File:Curvas_de_luz_de_los_siete_planetas_de_TRAPPIST-1_durante_su_tr%C3%A1nsito.png))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]] and [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-06 Astrophysics Laboratory 2, Prof. Piotto
- **Prof source**: lecture_laboratory_07_10_2025.pdf, slides 10 to 13
- [[Keplerian radial velocity and Doppler semi-amplitude]]
- [[Exoplanet Transit Geometry and Impact Parameter]]
- [[Exoplanet mass-radius and mass-density diagrams and planetary diversity]]
- [[Mean stellar density determination from transit observables]]
- [[Planet surface gravity from the RV amplitude, the period and the transit, without the planet mass]]
