---
title: "Mean period from a joint fit of a decaying orbit, and why it cannot predict later transits"
type: zettel
created: 2026-12-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - transit-timing
  - ephemeris
  - wasp-12
---

# Mean period from a joint fit of a decaying orbit, and why it cannot predict later transits

> *Two groups of transits seven years apart fix one straight line. If the period is shrinking, the slope of that line is the period halfway between the groups, precise and still wrong for next year.*

---

## Derivation
Let the period change by a constant amount per orbit, $P' \equiv \mathrm{d}P/\mathrm{d}E$. The transit times are

$$T(E) = T_0 + P_0E + \tfrac12P'E^2 .$$

A model with a constant period fitted to two groups of transits at epochs $E_1$ and $E_2$ has only one slope that passes through both,

$$\bar P = \frac{T(E_2)-T(E_1)}{E_2-E_1} = P_0 + \tfrac12P'(E_1+E_2),$$

which is the instantaneous period at the midpoint $(E_1+E_2)/2$.

## Our numbers
- Epochs counted from the $T_0$ of Collins et al. (2017), so $E_1 = 139$ (Asiago, February 2013) and $E_2 \simeq 2455$ (TESS, January 2020).
- $\mathrm{d}P/\mathrm{d}t = -28.8$ ms/yr gives $P' = P\,\mathrm{d}P/\mathrm{d}t = -9.96\times10^{-10}$ d per orbit.
- Expected mean period, $1.09142022 - \tfrac12(9.96\times10^{-10})(2594) \simeq 1.0914189$ d.
- Joint fit, $P = 1.091419014 \pm 0.000000095$ d, which is $1.1\sigma$ from the expectation.
- Published 2009 to 2015 period, $1.09142030(14)$ d. The joint value is 0.111 s shorter, $7.4\sigma$.

## Why the fit looks fine
Two groups cannot show a curvature. The fit has a free $T_0$ and a free $P$, so it absorbs the decay completely and leaves regular residuals. The problem appears only when the period is compared with one measured at another epoch.

## Consequence
The error on $\bar P$ describes the straight line between the groups. It says nothing on how well the line predicts a transit outside them. The missing term $\tfrac12P'E^2$ at the end of January 2027 ($E \simeq 4818$) is about 17 min relative to the 2012 period.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]] and [[Exoplanetary_Astrophysics_MOC]]
- **Used in**: WASP-12 b Report Companion, every section and every choice explained, section 6
- **Paper**: [[Collins_2017_Transit_Timing_WASP-12b_Qatar-1b]]
- [[Linear against quadratic ephemeris, the O-C diagram and the Delta BIC of a decaying orbit]]
- [[Tidal orbital decay, the constant phase lag model and the modified stellar quality factor Q prime]]
- [[Mid-transit time precision and ephemeris drift, why follow-up can miss a transit]]
- [[Laboratory Exercise - Joint Transit Modeling and MCMC Analysis]]
