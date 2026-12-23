---
title: "Astrometric reduction, the corrections between a measured position and a planet signal"
type: zettel
created: 2026-11-09
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - astrometry
---

# Astrometric reduction, the corrections between a measured position and a planet signal
> *The planet moves its star by micro-arcseconds. Everything else moves the measured position by much more, so all of it has to come off first.*

---

## The problem (9 Nov 2026)
- The wanted signal is the star's orbit around the barycentre of its own system, projected on the sky. For Jupiter at 10 pc this is about 0.5 mas.
- The observer is not still. Earth or a satellite orbits the Sun, and the Sun orbits the Solar System barycentre.
- The Solar System barycentre figure in class: over the years it wanders from near the Sun's centre to about two solar radii outside it, set mostly by Jupiter and then Saturn. Seen from outside, this is exactly the kind of wobble we hunt for in other stars.

## What is removed, with typical sizes (sizes are my check)
| effect | why | size |
| :--- | :--- | :--- |
| proper motion | the star's own motion through the Galaxy | up to arcsec per year |
| annual parallax | Earth's orbit changes the viewpoint | $1/d$ arcsec, 0.1 arcsec at 10 pc |
| aberration | finite speed of light plus the observer's velocity | about 20.5 arcsec, annual |
| light deflection by the Sun | general relativity bends the light path | 1.75 arcsec at the limb, about 4 mas at 90° from the Sun |
| precession and nutation | the reference frame on Earth moves | about 50 arcsec per year |
| observer orbit and barycentre | the satellite's orbit, the Sun around the barycentre | needs the ephemeris |

Only after all of these does the remaining motion belong to a companion. A star whose corrected path still bends has one, as with Sirius in 1844.


## As written on the slides (2026-11-09 deck)
- **The motion of a star on the sky** (p. 36). The slide says "five types" and then lists six: light aberration (Earth's orbital motion), parallax (change of perspective over a sidereal year), light deflection (mainly by the Sun's mass, a general relativity effect), the star's proper motion in the Galaxy, the motion of the observer, and finally the reflex motion due to the planets.
- Only after the other terms are removed, above all parallax and proper motion, can the reflex motion reveal planets. A signal-to-noise of **5 to 6** on the reflex motion is generally taken as the minimum for a detection.
- The figure on the left is the path of the Solar System barycentre relative to the Sun, the one he described in class.
- Precession is not on this list, it enters through the reference frame.

![exo 2026-11-09 p36 star motion](../../assets/images/exo_2026-11-09_p36_star_motion.png)
*The components of a star's apparent motion and the Solar System barycentre* (p. 36 of lecture_EP_09_11_2026.pdf)

---

## Wikipedia definitions

- **Aberration of light**. The apparent shift of a source's position caused by the observer's velocity relative to the light. ([Wikipedia](https://en.wikipedia.org/wiki/Aberration_(astronomy)))
- **Barycenter**. The centre of mass of two or more bodies orbiting each other. ([Wikipedia](https://en.wikipedia.org/wiki/Barycenter_(astronomy)))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-09 Exoplanetary Astrophysics, Prof. Piotto
- **Prof source**: lecture_EP_09_11_2026.pdf, slide 36
- [[Precession nutation aberration parallax]]
- [[Annual stellar parallax]]
- [[Astrometric exoplanet detection and Gaia astrometry]]
- [[Sirius B, Bessel 1844 and the first companion found by astrometry]]
