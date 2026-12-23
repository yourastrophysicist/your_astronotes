---
title: "Querying SPHEREx at IRSA, SIA2 collections, TAP tables and IBE cutouts with astroquery"
type: zettel
created: 2026-11-10
moc:
  - "02_MOC - Planet X and SPHEREx study path"
tags:
  - zettel
  - computational
  - spherex
  - python
  - archives
---

# Querying SPHEREx at IRSA, SIA2 collections, TAP tables and IBE cutouts with astroquery
> *Ask the archive which exposures cover a position, then download only a small cutout of each. Three services do this, and they differ in speed and freshness.*

---

## Services
- **SIA2** (`Irsa.query_sia`). Collections `spherex_qr3`, `spherex_qr3_deep`, `spherex_qr2`, `spherex_qr2_deep`. Columns `access_url`, `cloud_access`. Lags ingestion by about a day. `Irsa.list_collections(servicetype='SIA', filter='spherex')` lists them.
- **TAP** (`Irsa.query_tap`, ADQL). Tables `spherex.artifact` (column `uri`) joined to `spherex.plane` on `planeid`. Plane columns `poly`, `energy_bandpassname` (`'SPHEREx-D1'` to `'SPHEREx-D6'`), `time_bounds_lower`, `time_bounds_upper`. Sees new weekly data at once.
- **IBE cutouts**. Append `?center=<ra>,<dec>deg&size=<s>` (or `px`, `arcsec`, `arcmin`) to any `https://irsa.ipac.caltech.edu/ibe/data/spherex/...fits` URL. Both parameters are required. HTTP 400 is bad syntax, 500 means no overlap. The cutout has every extension of the parent and keeps its orientation, not north up.
- **Cloud**. AWS S3 bucket `nasa-irsa-spherex` (us-east-1), a mirror. Cutouts do not work there.

## Every D2 exposure of a position, as cutouts
```python
import astropy.units as u
from astropy.coordinates import SkyCoord
from astroquery.ipac.irsa import Irsa

c = SkyCoord(210.80227, 54.34895, unit="deg")
q = f'''
SELECT 'https://irsa.ipac.caltech.edu/' || a.uri ||
       '?center={c.ra.deg},{c.dec.deg}deg&size=0.1' AS uri, p.time_bounds_lower
FROM spherex.artifact a JOIN spherex.plane p ON a.planeid = p.planeid
WHERE 1 = CONTAINS(POINT('ICRS', {c.ra.deg}, {c.dec.deg}), p.poly)
  AND p.energy_bandpassname = 'SPHEREx-D2'
ORDER BY p.time_bounds_lower'''
tab = Irsa.query_tap(q).to_table()     # IRSA's example returned 84 rows
```

## Downloading many
- `astropy.utils.data.conf.remote_timeout = 120`, retry on `TimeoutError`, `HTTPError`, `IncompleteRead`.
- `ThreadPoolExecutor(max_workers=10)`. IRSA's example went from 1.4 min serial to 0.1 min for 84 cutouts.
- Keep `time_bounds_lower` (MJD) with each file, it is the epoch for the motion analysis.

## For the hackathon
For a moving body the position changes between epochs, so either query a box along its predicted path, or take a fixed field and look for what moves inside it. Known asteroids and TNOs in a field come from SkyBoT (IMCCE) or JPL Horizons, the same role SIMBAD plays in [[Target coordinates for barycentric correction, ICRS J2000, proper motion, parallax and radial velocity from SIMBAD]].

> Source: IRSA SPHEREx archive data access page and tutorials, IBE cutouts page, read 10 Nov 2026.

---

## Vault Connections

- **Parent MOC**: 02_MOC - Planet X and SPHEREx study path
- **Project prep**: 01_Prep - Planet X and SPHEREx
- [[SPHEREx Level 2 spectral image, IMAGE, FLAGS, VARIANCE, ZODI, PSF and the WCS-WAVE table]]
- [[Building a spectrum of one sky position from many SPHEREx exposures]]
- [[Difference imaging and linking moving objects across epochs]]
