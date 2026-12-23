---
title: "Sky background from an annulus, the outer radius, enough pixels and no neighbours, and the median of the ring"
type: zettel
created: 2026-11-09
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - photometry
  - python
---

# Sky background from an annulus, the outer radius, enough pixels and no neighbours, and the median of the ring

> *We cannot see the sky under the star, so we measure it in a ring around it.*

---

## Why
The counts inside the aperture are star plus sky. The sky is never dark: at Asiago the nearby cities, even Milan, light it. Left in, the sky is counted as star flux and biases the transit depth, and so the planet radius. Over the small region around a star the sky can be taken as constant.

## The ring
Pixels with $r_{\rm in} \le d < r_{\rm out}$ from the refined centre. The inner radius already holds all the flux of the star, so the ring holds only sky.

## Choosing the outer radius
1. **Enough pixels.** Several pixels beyond the inner radius, in class "seven, eight, 10 pixels larger". One pixel more gives too few pixels for a good estimate.
2. **No other star.** The PSF of a neighbour spreading into the ring raises the sky and biases it high.

Isolated field: about 25 px works. Crowded field: keep the ring clear, and if needed shrink the inner radius, never so far that it loses flux of the target.

## The value
The **median** of the ring pixels, $S$, subtracted pixel by pixel inside the aperture:

$$F_\star = \sum_{d_i<r_{\rm in}} (F_i - S) = \sum_{d_i<r_{\rm in}} F_i - N_{\rm ap}\,S$$

The median is the simple choice he made, other estimators are allowed. It resists a few outliers in the ring (a cosmic ray, a hot pixel, a faint star) where the mean would not (my reading).

```python
# rebuilt from the audio, not copied from his notebook
annulus = (dist >= inner_radius) & (dist < outer_radius)
sky = np.median(frame[annulus])
aperture = dist < inner_radius
flux_star = np.sum(frame[aperture] - sky)
```

## In our WASP-12 b report

We measure the local sky median in a 13–20 px annulus ($\sim 730\ \mathrm{px} > 1.5\times \max\mathrm{FWHM}$, median $\mathrm{FWHM} \approx 5\ \mathrm{px}$) around the 7 px target aperture and propagate the sky uncertainty in quadrature; two cloud passages raise sky brightness by up to $2.7\times$. See [[Choosing the aperture and the reference stars from the scatter outside the transit]] and WASP-12 b Report Companion, every section and every choice explained.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-11-09 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture05_aperture_photometry.pdf, pp. 1 to 5
- [[Inner aperture radius for a defocused star, all the star flux inside and nothing from neighbours]]
- [[Local sky background, valid only around its own star]]
- [[Marking a star with a filled annulus in matplotlib, np.outer, and linspace against arange]]
- [[Aperture Photometry and Optimal Aperture Selection]]
- [[Aperture versus PSF photometry, isolated or crowded, unstable or stable PSF, cheap or expensive]]
