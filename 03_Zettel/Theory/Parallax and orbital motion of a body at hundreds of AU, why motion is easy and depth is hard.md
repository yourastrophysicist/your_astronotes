---
title: "Parallax and orbital motion of a body at hundreds of AU, why motion is easy and depth is hard"
type: zettel
created: 2026-11-10
moc:
  - "02_MOC - Planet X and SPHEREx study path"
tags:
  - zettel
  - theory
  - solar-system
  - astrometry
  - planet-x
---

# Parallax and orbital motion of a body at hundreds of AU, why motion is easy and depth is hard
> *A planet at 500 AU barely moves on its orbit, but the Earth moves around the Sun, so the planet swings back and forth on the sky by hundreds of arcseconds a year. The same parallax that measures star distances measures its distance in one year.*

---

## Two motions
- **Parallax**. The Earth's yearly orbit makes a nearby object trace an ellipse of semi-major axis $\varpi = 206265''/r$ ($r$ in AU), as in [[Annual stellar parallax]]. The ellipse is flattened by the ecliptic latitude, see [[Ecliptic system]].
- **Orbital motion**. Circular speed $v = 29.78\,{\rm km\,s^{-1}}/\sqrt{r}$, angular rate $v/r$.

| $r$ (AU) | parallax amplitude | orbital motion | $T_{\rm eq}$ |
|---|---|---|---|
| 300 | 688" | 249" per year | 16.1 K |
| 500 | 413" | 116" per year | 12.5 K |
| 700 | 295" | 70" per year | 10.5 K |

(my calculation, 10 Nov 2026). In SPHEREx pixels of 6.15", the parallax is 50 to 110 pixels.

## What follows for a search
- Between two SPHEREx visits six months apart the planet has jumped by up to twice the parallax, so it never sits under its own earlier image and never cancels in a difference, see [[Difference imaging and linking moving objects across epochs]].
- It is not a straight line. Over a year the path is the parallax loop plus a slow drift, so linking needs the reflex of the Earth's orbit, not a constant rate. The shape of the loop gives $r$ directly.
- Each visit must detect the planet **alone**. Stacking many visits works only by shifting along a trial orbit (shift and stack), which costs a search over $r$ and direction.
- So the limit is depth, not motion, see [[Reflected-light brightness of a distant Solar System planet falls as the fourth power of distance]].

## Same physics elsewhere
The yearly loop is what [[Light travel time across the Earth orbit, the Roemer delay, up to 8 minutes, set by the ecliptic latitude of the target]] is in time, and what [[Microlensing parallax, the Einstein crossing time and how the lens mass is obtained]] is in microlensing.

---

## Vault Connections

- **Parent MOC**: 02_MOC - Planet X and SPHEREx study path
- **Project prep**: 01_Prep - Planet X and SPHEREx
- [[AU calibration parallax and parsec]]
- [[Precession nutation aberration parallax]]
- [[Keplerian orbital elements, conic sections and the two-body relative and barycentric orbit]]
- [[Astrometric reduction, the corrections between a measured position and a planet signal]]
- [[Planet Nine hypothesis, clustered extreme trans-Neptunian orbits and the case against]]
