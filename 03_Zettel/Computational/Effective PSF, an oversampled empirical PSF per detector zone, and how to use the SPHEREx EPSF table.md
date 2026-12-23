---
title: "Effective PSF, an oversampled empirical PSF per detector zone, and how to use the SPHEREx EPSF table"
type: zettel
created: 2026-11-10
moc:
  - "02_MOC - Planet X and SPHEREx study path"
tags:
  - zettel
  - computational
  - spherex
  - psf
  - photometry
---

# Effective PSF, an oversampled empirical PSF per detector zone, and how to use the SPHEREx EPSF table
> *SPHEREx pixels (6.15") are about as large as its PSF, so a star is undersampled. The effective PSF is built from many stars at different sub-pixel positions, which recovers the shape on a finer grid than the pixels.*

---

## Why an ePSF
- Undersampled, the image of a star depends on where it falls inside a pixel, see [[Undersampled PSF and pixel phase, a star on the centre of a pixel or on the corner of four]].
- Stacking many stars by their sub-pixel phase gives the **effective PSF**, the PSF already convolved with the pixel response, sampled on an oversampled grid (Anderson and King 2000 for HST).
- The PSF changes across the detector and with wavelength along the LVF, so there is one ePSF per zone.

## SPHEREx EPSF table (QR3, `VERSION` $\ge$ 7.0)
- One row per zone. Columns `XCENTER`, `YCENTER` (pixel), `XWIDTH`, `YWIDTH`, `NSTAR`, `CWAVE` ($\mu$m), `EPSF` (33 x 33). Header `OVSMPX = OVSMPY = 5`.
- Calibration files have 21 x 21 = 441 zones, on S3 under `qr3/epsf/`. Older images (QR2) have the `PSF` cube instead, so use the calibration file for them.

## Use
```python
import numpy as np
from astropy.table import Table
from photutils.psf import ImagePSF

# position on the parent image, from a cutout header (0-based A WCS)
xo = 1 + xc - hdr["CRPIX1A"]; yo = 1 + yc - hdr["CRPIX2A"]
t = Table(h["EPSF"].data)
k = np.argmin(np.hypot(xo - t["XCENTER"], yo - t["YCENTER"]))
psf = ImagePSF(data=t["EPSF"][k], oversampling=(5, 5))
stamp = psf.evaluate(X, Y, flux=1.0, x_0=x0, y_0=y0); stamp /= stamp.sum()
```
The oversampled array must be shifted, binned to native pixels and normalised before it is used as a model, which `ImagePSF` does.

## Two uses for the challenge
1. **PSF photometry** of a faint mover, better than an aperture when the source is near the noise, see [[Aperture versus PSF photometry, isolated or crowded, unstable or stable PSF, cheap or expensive]].
2. **Injecting fake planets**. A synthetic source made with the true ePSF of that zone looks exactly like a real one, which makes [[Injection-recovery tests and out-of-ensemble misspecification]] honest.

> Source: IRSA tutorial "Understanding and Extracting the ePSF Extension in a SPHEREx Cutout" (17 Sep 2026), read 10 Nov 2026.

---

## Vault Connections

- **Parent MOC**: 02_MOC - Planet X and SPHEREx study path
- **Project prep**: 01_Prep - Planet X and SPHEREx
- [[Point Spread Function (PSF)]]
- [[PSF photometry]]
- [[Star Centroiding via Marginal Profiles and 2D Gaussian Fitting]]
- [[PSF set by the instrument, the spherical aberration of HST and the defocused triangular PSF of CHEOPS]]
- [[SPHEREx Level 2 spectral image, IMAGE, FLAGS, VARIANCE, ZODI, PSF and the WCS-WAVE table]]
