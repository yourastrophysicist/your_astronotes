---
title: "Observation metadata from a FITS header, time scale, site, target, and keywords missing in old data"
type: zettel
created: 2026-11-02
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - FITS
  - time-scales
---

# Observation metadata from a FITS header, time scale, site, target, and keywords missing in old data

> *A photometric point needs its time, exposure and airmass, and a time means nothing without its scale.*

---

## Per frame and per night
- Per frame, in arrays filled in a loop: `JD`, `EXPTIME`, `AIRMASS`.
- Once: site longitude, latitude and height, target right ascension and declination.

## The time scale
The JD of a header is on some scale, given by `TIMESYS` when it exists. UTC is not the barycentric dynamical time BJD_TDB. Using the wrong scale gives a wrong conclusion, above all in time-domain work.

If `TIMESYS` is missing, as in our 2013 data, look up the instrument documentation, or a paper using the same instrument, and only in the last resort assume UTC.

## Coordinates
A header can carry the telescope pointing as well as the target position. They can differ slightly. Use the target.

## Keywords differ
Our Asiago frames use `OBJCTRA`, `OBJCTDEC`, `SITELONG`, `SITELAT` and `HEIGHT`. There is no `RA`, `DEC` or `SITEELEV`. Read the whole header before concluding a value is missing.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-11-02 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture03_science_analysis.pdf, pp. 5 to 7
- [[Reading FITS header keywords, values and comments with astropy]]
- [[Converting a Julian Date to ISO calendar time with astropy Time]]
- [[Saving calibrated frames with pickle, the name built from the original, and no header inside]]
- Next step, 4 November: [[BJD_TDB with astropy, EarthLocation, SkyCoord with space motion, mid-exposure time and light_travel_time]]. Our header says `JD / JD at start`, so the frame time is the start plus half of `EXPTIME`.
