---
title: "Two problems of a Julian Date in UTC, leap seconds and the TDB scale, and why transit times are given in BJD_TDB"
type: zettel
created: 2026-11-04
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - timing
  - photometry
---

# Two problems of a Julian Date in UTC, leap seconds and the TDB scale, and why transit times are given in BJD_TDB

> *A time needs a place and a scale. The header gives the wrong place and a broken scale.*

---

## The place
The header JD is when the photons reached the observatory. Over the year the Earth moves by up to 2 AU, so the same event arrives at different times. Fix: refer the time to the barycentre of the Solar System, see [[Light travel time across the Earth orbit, the Roemer delay, up to 8 minutes, set by the ecliptic latitude of the target]].

## The scale
- UTC counts SI seconds, but **leap seconds** are inserted because the Earth rotation slows, to keep civil time in step with the Sun. UTC is therefore not continuous, and a UTC year does not always have the same length.
- **TDB** (Barycentric Dynamical Time) runs uniformly, with no jumps, and includes the relativistic effects of the Earth's motion and of the Solar System potential. It continues the old ephemeris time, so orbits of comets and asteroids stay consistent over centuries.

## The standard

$$\mathrm{BJD_{TDB}} = \text{barycentric place} + \text{TDB scale}$$

Transit and eclipse times go in $\mathrm{BJD_{TDB}}$. A $\mathrm{BJD_{UTC}}$ fixes the place and keeps the jumps, so it is still wrong.

## When it matters
Anything timed to minutes or seconds: transits, eclipses, variable stars, supernovae, gamma-ray bursts. Not galaxy evolution.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-11-04 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture03_science_analysis.pdf, pp. 8 to 9
- [[Time keeping in astronomy]]
- [[Barycentric Julian Date and Time System Conversions]]
- [[Observation metadata from a FITS header, time scale, site, target, and keywords missing in old data]]
- [[BJD_TDB with astropy, EarthLocation, SkyCoord with space motion, mid-exposure time and light_travel_time]]
