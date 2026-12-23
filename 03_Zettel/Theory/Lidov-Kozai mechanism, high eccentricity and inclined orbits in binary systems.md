---
title: "Lidov-Kozai mechanism, high eccentricity and inclined orbits in binary systems"
type: zettel
created: 2026-12-14
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - celestial-mechanics
  - lidov-kozai
  - eccentricity
---

# Lidov-Kozai mechanism, high eccentricity and inclined orbits in binary systems

> *Secular gravitational perturbations from an inclined outer stellar companion exchange orbital inclination for eccentricity, transforming circular coplanar planets into extreme eccentric or misaligned worlds.*

---

## The orbital architecture puzzle

Collapse of a rotating protostellar cloud produces a flat protoplanetary disk roughly perpendicular to the stellar spin axis, so nascent planets are expected to occupy nearly circular, coplanar, prograde orbits as in the Solar System. Yet exoplanet surveys reveal many planets with extreme eccentricities (such as `HD 80606 b` with $e = 0.93$, $P = 111\text{ d}$, $a = 0.45\text{ au}$, comparable to Halley's comet) and large spin-orbit misalignments (see [[Rossiter-McLaughlin effect and spin-orbit obliquity]]).

## Secular exchange of $i$ and $e$

In a hierarchical three-body system where an inner planet orbits one component of a wide binary at high mutual inclination $i_{\rm mut}$ relative to the binary orbital plane, secular quadrupole perturbations cause libration of the argument of pericentre $\omega$ and periodic anti-correlated oscillations between eccentricity $e$ and inclination $i_{\rm mut}$.

To quadrupole order, the component of angular momentum perpendicular to the outer binary plane is conserved,

$$L_z \propto \sqrt{1 - e^2}\,\cos i_{\rm mut} = \mathrm{const},$$

so driving $i_{\rm mut}$ down toward the binary plane pumps $e$ upward toward unity whenever the initial inclination exceeds the critical Lidov-Kozai threshold

$$i_{\rm crit} = \arccos\!\left(\sqrt{\frac{3}{5}}\right) \approx 39.2^\circ.$$

Combined with tidal dissipation at periastron, high-eccentricity Lidov-Kozai cycles can also shrink the semi-major axis and leave behind misaligned hot Jupiters (**high-eccentricity tidal migration**).

## Benchmark systems in class

- **16 Cygni A and B (`lecture_09_12_2025.pdf pp. 27 to 29`)**. Nearly identical solar twins ($T_{\rm eff} = 5760\text{ K}$, $\log g = 4.28$ and $4.35$), yet `16 Cyg B` hosts a $1.7\,M_{\rm J}$ giant planet on an $800\text{ d}$ highly eccentric orbit and has 6 times less photospheric lithium. Numerical three-body integrations of the binary companion `16 Cyg A` reproduce large-amplitude $i$–$e$ Kozai cycles (`p. 29`).
- **HD 80606 b (`p. 30`)**. A $P = 111\text{ d}$, $e = 0.93$ planet in a wide binary whose extreme periastron passage produces dramatic Spitzer $4.5\,\mu\text{m}$ flash heating.

---

## Figures

![exo 2025-12-09 p30 hd80606 kozai](../../assets/images/exo_2025-12-09_p30_hd80606_kozai.png)
*Extreme eccentric orbit of HD 80606 b ($e = 0.93$, $P = 111\text{ d}$), its Spitzer $4.5\,\mu\text{m}$ periastron flash curve, and the Lidov-Kozai mechanism* (lecture_09_12_2025.pdf, p. 30).

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-12-14 Exoplanetary Astrophysics, Lecture 21
- **Prof source**: lecture_09_12_2025.pdf, pp. 27 to 30
- [[Solar System orbital architecture, coplanar prograde, and the retrograde exoplanet puzzle]]
- [[Rossiter-McLaughlin effect and spin-orbit obliquity]]
- [[Mutual inclinations of triple systems and von Zeipel-Lidov-Kozai peaks in Gaia DR4]]
