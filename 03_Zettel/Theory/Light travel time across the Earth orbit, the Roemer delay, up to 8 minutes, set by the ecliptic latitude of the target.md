---
title: "Light travel time across the Earth orbit, the Roemer delay, up to 8 minutes, set by the ecliptic latitude of the target"
type: zettel
created: 2026-11-04
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - timing
---

# Light travel time across the Earth orbit, the Roemer delay, up to 8 minutes, set by the ecliptic latitude of the target

> *The distance to the star does not matter. Only the part of the Earth's orbit along the line of sight does.*

---

## The geometry
With $\vec r$ the Earth (observatory) position from the Solar System barycentre and $\hat n$ the direction to the target,

$$\Delta t = \frac{\vec r\cdot\hat n}{c}, \qquad t_{\rm bary} = t_{\rm obs} + \Delta t$$

- Earth on the target's side: light reaches us first, $\Delta t > 0$, add it.
- Earth on the far side: light reaches us later, $\Delta t < 0$, subtract.
- Zero when $\vec r \perp \hat n$.

## Size
1 AU / $c$ = 499 s = 8.3 min, so the correction is at most about $\pm 8.3$ min, and two observations six months apart can differ by about 16.6 min.

## Ecliptic latitude $\beta$
In ecliptic coordinates the amplitude is $\approx 8.3\,\mathrm{min}\,\cos\beta$.
- $\beta = 90^\circ$, at the ecliptic pole: the orbit is seen face on, no variation.
- $\beta = 0$, on the ecliptic: full swing over the year.
- The ecliptic longitude against the Earth's position fixes the sign on a given night.

A smaller term comes from the observatory position on the rotating Earth (up to about 21 ms, one Earth radius over $c$).

## Our target
WASP-12 (Dec about $+29.7^\circ$, RA about $6^{\rm h}30^{\rm m}$) lies a few degrees from the ecliptic, so the correction is close to the full $\pm 8$ min. Compute it, do not assume it.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-11-04 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture03_science_analysis.pdf, pp. 9 to 11
- [[Two problems of a Julian Date in UTC, leap seconds and the TDB scale, and why transit times are given in BJD_TDB]]
- [[Barycentric Julian Date and Time System Conversions]]
- [[Pulsar timing method, lighthouse beams, clock stability and the light-travel-time signal of a planet]]
