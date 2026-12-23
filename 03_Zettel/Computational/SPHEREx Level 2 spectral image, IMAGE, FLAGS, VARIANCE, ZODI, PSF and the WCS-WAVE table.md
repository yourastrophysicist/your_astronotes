---
title: "SPHEREx Level 2 spectral image, IMAGE, FLAGS, VARIANCE, ZODI, PSF and the WCS-WAVE table"
type: zettel
created: 2026-11-10
moc:
  - "02_MOC - Planet X and SPHEREx study path"
tags:
  - zettel
  - computational
  - spherex
  - fits
  - data-reduction
---

# SPHEREx Level 2 spectral image, IMAGE, FLAGS, VARIANCE, ZODI, PSF and the WCS-WAVE table
> *One SPHEREx exposure on one detector is one multi-extension FITS file. The image is calibrated but still carries the zodiacal light, and the wavelength of every pixel is in its own table.*

---

## File
- Path pattern `level2/<planning period>/l2b-v<version>-<date>/<detector>/`, for example `level2_2025W19_2B_0073_2D3_spx_l2b-v20-2025-247.fits` (exposure 0073, detector 3).
- Releases at IRSA. QR2 (from Oct 2025) and QR3 (from Sep 2026). QR1 is retired. See [[FITS file structure, header data units, the primary HDU and its keywords]].

## Extensions
| HDU | Content | Unit |
|---|---|---|
| PRIMARY | header only, `VERSION` of the pipeline | |
| IMAGE | 2040 x 2040 float32 surface brightness, **zodi not subtracted** | MJy/sr |
| FLAGS | int32 bitmap | |
| VARIANCE | per pixel | (MJy/sr)$^2$ |
| ZODI | zodiacal light model | MJy/sr |
| PSF | version < 7.0, cube 101 x 101 x 121, an 11 x 11 grid over the detector, 10x oversampled | |
| EPSF | version $\ge$ 7.0 (QR3), table of 33 x 33 ePSFs per zone, 5x oversampled | |
| WCS-WAVE | lookup table of central wavelength and bandwidth on an 11 x 11 grid | $\mu$m |

The image header also carries `DETECTOR`, `OBSID`, `PSF_FWHM` and two extra WCS, `A` (0-based pixels) and `W` (spectral).

## Flags
Bit numbers are written in the FLAGS header as `MP_*` keywords. TRANSIENT 0, OVERFLOW 1, SUR_ERROR 2, PHANTOM 4, REFERENCE 5, NONFUNC 6, DICHROIC 7, MISSING_DATA 9, HOT 10, COLD 11, FULLSAMPLE 12, PHANMISS 14, NONLINEAR 15, PERSIST 17, OUTLIER 19, SOURCE 21.

**Trap.** In the IRSA example about 4.13 of 4.16 million pixels carry SOURCE. Masking every nonzero flag throws away the whole image. Build the mask bit by bit.
```python
bad = (1<<0)|(1<<1)|(1<<6)|(1<<9)|(1<<10)|(1<<11)|(1<<15)|(1<<17)|(1<<19)
good = (flags & bad) == 0
```
PERSIST is the latent image of [[Persistence in near-infrared detectors, latent images after a bright star]], which mimics a faint source that does not move with the sky.

## Wavelength of a pixel
```python
from astropy.io import fits
from astropy.wcs import WCS
h = fits.open(url)
spec = WCS(h["IMAGE"].header, fobj=h, key="W"); spec.sip = None
wl, bw = spec.pixel_to_world(x, y)      # central wavelength and bandwidth
```
The spatial WCS is TAN-SIP. Read `numpy` arrays as `data[y, x]`, see [[FITS axis order against numpy shape, NAXIS1 counts the columns]].

## Science image
`IMAGE - ZODI`, in MJy/sr. To get a point-source flux, multiply by the pixel solid angle (calibration file `solid_angle_pixel_map`) and fit the PSF, see [[Effective PSF, an oversampled empirical PSF per detector zone, and how to use the SPHEREx EPSF table]].

> Source: IRSA SPHEREx intro and cutout tutorials, read 10 Nov 2026 (code BSD-3).

---

## Vault Connections

- **Parent MOC**: 02_MOC - Planet X and SPHEREx study path
- **Project prep**: 01_Prep - Planet X and SPHEREx
- [[Reading FITS header keywords, values and comments with astropy]]
- [[Calibration flow of a raw CCD frame, dark and bias subtraction, normalised flat and the error of the master frames]]
- [[Poisson error of a CCD count, converting ADU to electrons before taking the square root]]
- [[Querying SPHEREx at IRSA, SIA2 collections, TAP tables and IBE cutouts with astroquery]]
- [[SPHEREx, an all-sky spectral survey built from linear variable filters]]
