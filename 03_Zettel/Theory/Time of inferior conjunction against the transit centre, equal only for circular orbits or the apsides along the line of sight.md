---
title: "Time of inferior conjunction against the transit centre, equal only for circular orbits or the apsides along the line of sight"
type: zettel
created: 2026-11-30
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - transit
  - ephemeris
  - eccentricity
---

# Time of inferior conjunction against the transit centre, equal only for circular orbits or the apsides along the line of sight

> *$T_c$ is the time of inferior conjunction, not by definition the middle of the transit. The two coincide for $e = 0$ or for a special orientation of an eccentric orbit.*

---

## 1. Definition

Inferior conjunction is the moment when the planet lies between star and observer. In the sky plane it is close to the minimum projected distance between the planet and the centre of the star. Papers often call $T_c$ "centre of transit time" or "mid-transit time", but strictly the transit midpoint is

$$t_{\rm mid} = \tfrac{1}{2}\left(t_1 + t_4\right),$$

the time halfway between first and fourth contact.

## 2. When they coincide

On a circular orbit the planet moves at constant speed and the chord is symmetric about conjunction, so $t_{\rm mid} = T_c$.

On an eccentric orbit the orbital speed changes along the chord (faster on the periastron side), so ingress and egress are not symmetric in time about conjunction and $t_{\rm mid} \neq T_c$ in general. The exception is an orbit whose line of apsides lies along the line of sight, $\omega = 90^\circ$ or $270^\circ$, where the orbit is mirror symmetric about the conjunction. The offset is small for hot Jupiters, which have $e \approx 0$.

## 3. In practice

- `batman` takes $T_c$ as `params.t0`, the time of inferior conjunction.
- The course plan is to build the model first and then check whether the $T_c$ given as input really falls at the centre of the modelled transit (said in class, *verify* in the notebook).
- For our fits with $e = 0$ the two are the same number, but the name in the report should be "time of inferior conjunction".

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Prof source**: Light curve modelling.pdf, p. 6
- **Source lecture note**: 2026-11-30 Astrophysics Laboratory 2
- [[Transit forward model and its parameters, period, conjunction time, eccentricity, radius ratio, a over Rstar or stellar density, b or inclination]]
- [[Exoplanet Transit Geometry and Impact Parameter]]
- [[Phase curves, occultations and grazing transits]]
- [[Transit Modeling with batman]]
