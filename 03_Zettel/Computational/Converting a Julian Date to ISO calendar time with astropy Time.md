---
title: "Converting a Julian Date to ISO calendar time with astropy Time"
type: zettel
created: 2026-10-14
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - computational
  - astropy
  - time
  - julian-date
---

# Converting a Julian Date to ISO calendar time with astropy Time

> *A Julian Date is a count of days, good for arithmetic and useless for a human. `astropy.time.Time` turns it into a calendar date, with the format and the time scale stated explicitly.*

---

## From the header to a date
```python
from astropy.time import Time

bias00_time = bias00_fits[0].header['JD']
print('{0:.6f}'.format(bias00_time))       # 2456328.250557

bias00_t = Time(bias00_time, format='jd', scale='utc')
bias00_t.iso                                # '2013-02-04 18:00:48.125'
```
- `format` says how the input number is written (`'jd'`, `'mjd'`, `'isot'`), `scale` says which clock it refers to (`'utc'`, `'tdb'`). Both must be given, the object does not guess.
- Printed, `bias00_t` is a Time object. Its attributes (`.iso`, `.mjd`, `.isot`) give the same instant in other formats.
- ISO is the international standard for writing dates, year-month-day and then hours, minutes, seconds.

## Check with the header
`DATE-OBS = '2013-02-04T18:00:48.1'`. The conversion gives the same instant, with one more decimal. The header already has the date here, but some files do not, and then the conversion is done by hand.

## Reading a JD by eye
A Julian day starts at **noon** UT. The fraction 0.25 is six hours after noon, so 18:00 UT, and 0.000557 days are 48 seconds.

## Why it matters for transits
The JD in the header is UTC at the observatory. A transit time has to be on a uniform clock and referred to the barycentre of the Solar System, the $BJD_{\rm TDB}$. The difference between JD and BJD comes in a later lecture, see [[Barycentric Julian Date and Time System Conversions]]. The header also carries `MJD` (JD − 2 400 000.5) and `HJD`, the heliocentric date at the middle of the exposure.

---

## Wikipedia definitions

- **Julian day**. The continuous count of days since the beginning of the Julian period, used by astronomers, with days starting at noon. ([Wikipedia](https://en.wikipedia.org/wiki/Julian_day))
- **ISO 8601**. The international standard for writing dates and times. ([Wikipedia](https://en.wikipedia.org/wiki/ISO_8601))
- **Coordinated Universal Time**. The primary time standard for civil time, kept close to mean solar time by leap seconds. ([Wikipedia](https://en.wikipedia.org/wiki/Coordinated_Universal_Time))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-14 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture01_bias_analysis.pdf, p. 8
- [[Barycentric Julian Date and Time System Conversions]]
- [[Reading FITS header keywords, values and comments with astropy]]
- [[Scipy and astropy quick reference]]
