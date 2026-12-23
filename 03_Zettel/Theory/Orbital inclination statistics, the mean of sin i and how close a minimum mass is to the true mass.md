---
title: "Orbital inclination statistics, the mean of sin i and how close a minimum mass is to the true mass"
type: zettel
created: 2026-11-16
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - radial-velocity
  - statistics
---

# Orbital inclination statistics, the mean of sin i and how close a minimum mass is to the true mass
> *Radial velocities give $M_p\sin i$. For one planet $i$ is unknown, but for many planets oriented at random the statistics of $\sin i$ are known, and they say a minimum mass is usually close to the true one.*

---

## In class (16 Nov 2026)
- If orbital orientations are random on the sky, the orbit normals are uniform on a sphere, so the probability of an inclination between $i$ and $i + di$ is $\sin i\,di$ ($i$ measured from the plane of the sky, $i = 90°$ edge-on).
- Piotto's two calculations, both useful when the ~1,200 RV planets are used statistically.
- **Mean of $\sin i$.**

  $$\langle\sin i\rangle = \int_0^{\pi/2}\sin i\cdot\sin i\,di = \frac{\pi}{4} \simeq 0.79,$$

  so on average the minimum mass is about 80% of the true mass, as for an orbit at $i = \arcsin(\pi/4) = 51.8°$.
- **Chance of a nearly face-on orbit.**

  $$P(i < i_0) = \int_0^{i_0}\sin i\,di = 1 - \cos i_0, \qquad P(i < 10°) = 0.015.$$

  Only 1.5% of orbits are within 10° of face-on, where $M_p\sin i$ would underestimate the mass by more than a factor 5.7.
- **Deck check (2026 deck, pp. 20 to 22).** The slide says it outright, "mean inclination is 52 degrees and you measure 80% of the true mass". For $\theta < 10°$ it prints $P = 0.03$ ($\sin i = 0.17$), but its own formula $P(i< \theta) = 1 - \cos\theta$ gives 0.015. Keep 1.5%. The 0.03 is twice that, as if both face-on senses ($i < 10°$ and $i > 170°$) were counted without renormalising over $0$ to $\pi$.

![exo 2026-11-16 p21 mean inclination](../../assets/images/exo_2026-11-16_p21_mean_inclination.png)
*Mean of $\sin i$ for random orientations* (p. 21 of lecture_EP_16_11_2026.pdf).

![exo 2026-11-16 p22 face on probability](../../assets/images/exo_2026-11-16_p22_face_on_probability.png)
*Probability of a nearly face-on orbit, note the 0.03* (p. 22 of lecture_EP_16_11_2026.pdf).

## Useful consequences (my check)
- $P(\sin i > 0.5) = \cos 30° = 0.87$, so 87% of minimum masses are within a factor 2 of the true mass.
- $P(\sin i > 0.8) = 0.6$.
- This is why the late-1980s claims (Campbell, Walker and Yang 1988, Latham 1989) could not be confirmed as planets on their own: a single object could still be a brown dwarf or a star on a face-on orbit, even if that is unlikely.
- Transits fix $i \simeq 90°$, astrometry gives $i$ directly, so either one turns $M_p\sin i$ into $M_p$.

---

## Machine-checked in Lean (2026-11-23)


- `mean_sin_incl` and `mean_sin_incl_slide` prove $\langle\sin i\rangle = \pi/4$, both on $[0, \pi/2]$ and with the slide's weight $2\pi\sin i$ on $[0, \pi]$.
- `prob_incl_lt` and `prob_incl_lt_slide` prove $P(i < \theta) = 1 - \cos\theta$ in both versions.
- `prob_face_on_10deg` proves $0.015 < 1 - \cos 10° < 0.016$, from the Taylor bound on $\cos$ and $3.14 < \pi < 3.15$. So the slide's printed 0.03 contradicts its own formula, checked by machine.
- `prob_sin_gt_half` proves $P(\sin i > 1/2) = \sqrt3/2$.
- Still informal: the isotropy assumption itself, that orbit normals are uniform on the sphere.

---

## Wikipedia definitions
- **Minimum mass**. The lower bound of the mass of an object found with radial velocities, $M\sin i$, used because the inclination is unknown. ([Wikipedia](https://en.wikipedia.org/wiki/Minimum_mass))
- **Orbital inclination**. The angle between the orbital plane and a reference plane, for exoplanets the plane of the sky, so $90°$ means edge-on. ([Wikipedia](https://en.wikipedia.org/wiki/Orbital_inclination))

> Definitions paraphrased from Wikipedia (CC BY-SA).

---

## Vault Connections
- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-16 Exoplanetary Astrophysics, Prof. Piotto
- **Prof source**: lecture_EP_11_11_2025.pdf (2025/2026 RV deck) and lecture_EP_16_11_2026.pdf, slides 20 to 22 (this year)
- [[Keplerian radial velocity and Doppler semi-amplitude]]
- [[Combining radial velocity and transits, true mass, radius and bulk density]]
- [[Pre-1995 exoplanet candidates from Campbell Walker Yang 1988 to PSR B1257+12]]
- [[Astrometric exoplanet detection and Gaia astrometry]]
