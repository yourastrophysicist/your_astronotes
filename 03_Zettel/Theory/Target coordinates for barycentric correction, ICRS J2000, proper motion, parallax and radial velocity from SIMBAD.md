---
title: "Target coordinates for barycentric correction, ICRS J2000, proper motion, parallax and radial velocity from SIMBAD"
type: zettel
created: 2026-11-04
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - astrometry
  - timing
---

# Target coordinates for barycentric correction, ICRS J2000, proper motion, parallax and radial velocity from SIMBAD

> *A J2000 position is a position at J2000. Move the star to the night you observed it.*

---

## What to copy from SIMBAD
| Quantity | Meaning | Unit |
| :--- | :--- | :--- |
| RA, Dec (ICRS, ep=J2000) | position at epoch J2000 | h:m:s, d:m:s |
| proper motion | angular velocity on the sky, RA term is $\mu_\alpha\cos\delta$ | mas/yr |
| parallax | distance, $d[\mathrm{pc}] = 1000/\varpi[\mathrm{mas}]$ | mas |
| radial velocity | motion along the line of sight, if listed | km/s |

## Why each one
- **Epoch.** The coordinates refer to where the equator and the $\gamma$ point were in 2000. Precession moves them.
- **Proper motion.** The star moved between J2000 and the observation (13 years for our 2013 data). `apply_space_motion` uses it.
- **Parallax and radial velocity.** The 3D space motion needs a distance and a line of sight velocity.

## Practice
- The header also has coordinates (ours `OBJCTRA`, `OBJCTDEC`), and they can be the telescope pointing, not the target. Prefer SIMBAD.
- On 4 November 2026 the Strasbourg site was down, so the CfA (Harvard) mirror was used.
- Each group copies its own target's values, not the lecturer's.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-11-04 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture03_science_analysis.pdf, pp. 10 to 11
- [[BJD_TDB with astropy, EarthLocation, SkyCoord with space motion, mid-exposure time and light_travel_time]]
- [[Observation metadata from a FITS header, time scale, site, target, and keywords missing in old data]]
- [[Precession nutation aberration parallax]]
