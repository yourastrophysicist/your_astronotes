---
title: "BJD_TDB with astropy, EarthLocation, SkyCoord with space motion, mid-exposure time and light_travel_time"
type: zettel
created: 2026-11-04
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - python
  - astropy
  - timing
---

# BJD_TDB with astropy, EarthLocation, SkyCoord with space motion, mid-exposure time and light_travel_time

> *Four objects: where we were, where the star was, when the middle of the exposure was, and the light travel time between them.*

---

## Steps
1. **Observatory**: `coord.EarthLocation.from_geodetic(lon=..*u.deg, lat=..*u.deg, height=..*u.m)` from the header site keywords.
2. **Target at J2000**: `coord.SkyCoord(ra, dec, unit=(u.hourangle, u.deg), frame='icrs', obstime=Time('J2000'), pm_ra_cosdec=..., pm_dec=..., distance=coord.Distance(parallax=..*u.mas), radial_velocity=...)`.
3. **Target tonight**: `target.apply_space_motion(new_obstime=Time(jd[0], format='jd', scale='utc', location=observatory))`. One position for the night is enough.
4. **Mid-exposure times**: `Time(jd, format='jd', scale='utc', location=observatory) + TimeDelta(exptime/2., format='sec')`, since the header JD is at the start.
5. **Light travel time**: `ltt = tm.light_travel_time(target_now)`, barycentric by default. It is a `TimeDelta`, so ask for a unit, `ltt.to_value(u.min)`.
6. **Result**: `bjd_tdb = (tm.tdb + ltt).jd`.

## Checks
- Units are attached by multiplication (`*u.deg`), otherwise astropy cannot interpret the number.
- Always pass `format` and `scale`, otherwise astropy assumes them.
- `location` must be on the `Time`, or the observatory term is lost.
- A plot of `light_travel_time` over one year (step 0.25 d) is a sinusoid of amplitude about $8.3\cos\beta$ min. A good sanity check.

## From the documentation (course notebook)
- `light_travel_time(target, kind='barycentric')` returns a `TimeDelta` already in **TDB** seconds. Added to the time it gives the barycentric time, relativistic correction included. The UTC to TDB change of scale is done separately with `.tdb`.
- It assumes the source is at a large distance and neglects finite-distance effects.
- Over a few hours the motion of a star outside the Solar System is negligible, so one `apply_space_motion` at the first frame serves the night.

## The notebook example (GJ 3470)
```python
target_j2000 = coord.SkyCoord('07:59:05.8395356736', '+15:23:29.236065000',
    unit=(u.hourangle, u.deg), frame='icrs', obstime=Time('J2000'),
    pm_ra_cosdec=-185.706*u.mas/u.yr, pm_dec=-56.994*u.mas/u.yr,
    distance=(34.0172*u.mas).to(u.pc, equivalencies=u.parallax()),
    radial_velocity=26.341*u.km/u.s)
jd = array_jd + array_exptime/86400./2.        # same shift in days, not used further
tm = Time(array_jd, format='jd', scale='utc', location=observatory) + TimeDelta(array_exptime/2, format='sec')
bjd_tdb = tm.tdb + tm.light_travel_time(target, kind='barycentric')
```
Coordinates from SIMBAD / Gaia EDR3. The distance comes from the parallax with `u.parallax()`, an alternative to `coord.Distance(parallax=...)`. The notebook keeps `bjd_tdb` as a `Time`, take `.jd` for the number. Source lecture03_science_analysis.pdf, pp. 7 to 9.

## Our values
`SITELAT = 45.84848`, `SITELONG = 11.56900`, `HEIGHT = 1366.0` m, `EXPTIME = 5.00` s, so the mid-exposure shift is 2.5 s.

## In our WASP-12 b report

On the 2509 Asiago frames (`2013 February 4`, 4.88 h duration), converting mid-exposure UTC JD to $\mathrm{BJD_{TDB}}$ adds a barycentric correction that drifts from $+7.43$ to $+7.45\ \mathrm{min}$ over the night (`astropy.time.Time.light_travel_time`). See WASP-12 b Report Companion, every section and every choice explained.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-11-04 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture03_science_analysis.pdf, pp. 8 to 12
- [[Two problems of a Julian Date in UTC, leap seconds and the TDB scale, and why transit times are given in BJD_TDB]]
- [[Target coordinates for barycentric correction, ICRS J2000, proper motion, parallax and radial velocity from SIMBAD]]
- [[Converting a Julian Date to ISO calendar time with astropy Time]]
- [[Barycentric Julian Date and Time System Conversions]]
