---
title: "Building a spectrum of one sky position from many SPHEREx exposures"
type: zettel
created: 2026-11-10
moc:
  - "02_MOC - Planet X and SPHEREx study path"
tags:
  - zettel
  - computational
  - spherex
  - spectroscopy
  - python
---

# Building a spectrum of one sky position from many SPHEREx exposures
> *Every SPHEREx exposure gives one point of the spectrum, at the wavelength the filter has at that pixel. Collect the same sky position from all exposures and sort by wavelength.*

---

## Recipe
1. Find all exposures covering the position (TAP or SIA2, all six detectors), see [[Querying SPHEREx at IRSA, SIA2 collections, TAP tables and IBE cutouts with astroquery]].
2. In each, convert the sky position to a pixel with **that image's own** spatial WCS. Pointings differ, so never reuse a pixel index.
3. Read $\lambda$ and $\Delta\lambda$ at that pixel from the `W` WCS.
4. Take `IMAGE - ZODI` and `VARIANCE` there (or a PSF fit for a point source), and the FLAGS bits you trust.
5. Sort by $\lambda$, and combine points in the same channel with weights $1/\sigma^2$.

```python
def sample(url, coord):
    with fits.open(url) as h:
        hdr = h["IMAGE"].header
        x, y = WCS(hdr).world_to_pixel(coord); ix, iy = int(round(float(x))), int(round(float(y)))
        if not (0 <= ix < hdr["NAXIS1"] and 0 <= iy < hdr["NAXIS2"]): return None
        w = WCS(hdr, fobj=h, key="W"); w.sip = None
        wl, bw = w.pixel_to_world(ix, iy)
        return wl.to_value("um"), bw.to_value("um"), \
               h["IMAGE"].data[iy, ix] - h["ZODI"].data[iy, ix], \
               h["VARIANCE"].data[iy, ix], h["FLAGS"].data[iy, ix]
```
(my composition from the IRSA intro code, not an IRSA example).

## Statistics
Points in one channel from different epochs are independent, so the combined value is the weighted mean, the maximum likelihood estimate under Gaussian noise, see [[Factorised likelihood for independent measurements]] and [[Maximum likelihood with Gaussian noise gives least squares and the Moore-Penrose pseudo-inverse]]. A variable source breaks this, and the scatter between epochs then measures the variability.

## Uses
- Ice absorption (H$_2$O 3.0 $\mu$m, CO$_2$ 4.27, CO 4.67) against background stars.
- Spectra of known asteroids and TNOs, water ice and silicates. For a mover, step 2 uses its ephemeris position at each epoch, not a fixed coordinate.
- Colours from the spectrum, see [[Color indices]] and [[Interstellar reddening and the reddening vector]].

---

## Vault Connections

- **Parent MOC**: 02_MOC - Planet X and SPHEREx study path
- **Project prep**: 01_Prep - Planet X and SPHEREx
- [[SPHEREx Level 2 spectral image, IMAGE, FLAGS, VARIANCE, ZODI, PSF and the WCS-WAVE table]]
- [[SPHEREx, an all-sky spectral survey built from linear variable filters]]
- [[Diffuse interstellar bands and polycyclic aromatic hydrocarbons]]
- [[Icy moons with subsurface oceans, Europa, Enceladus and Titan, and the missions JUICE, Europa Clipper and Dragonfly]]
