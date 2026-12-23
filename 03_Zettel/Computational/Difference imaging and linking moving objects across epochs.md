---
title: "Difference imaging and linking moving objects across epochs"
type: zettel
created: 2026-11-10
moc:
  - "02_MOC - Planet X and SPHEREx study path"
tags:
  - zettel
  - computational
  - time-domain
  - moving-objects
  - planet-x
---

# Difference imaging and linking moving objects across epochs
> *Subtract two images of the same field and the fixed stars cancel. What remains moved or changed. Join the leftovers from several epochs along a physical orbit and a moving body appears.*

---

## Difference imaging
- Align the two images, match their photometric scale and their PSFs, subtract. The residuals are transients, variables and movers.
- The PSFs never match by themselves. **Alard and Lupton 1998** fit a convolution kernel that turns the sharper image into the blurrier one. **Bramich 2008** fits a free pixel kernel. **Zackay, Ofek and Gal-Yam 2016** (ZOGY) give the optimal subtraction in Fourier space with a proper noise image.
- Every transient survey uses it (PTF, ZTF, DES, Rubin). For the same kernel idea see [[Convolution layers, kernels as feature detectors and why flattening loses spatial correlation]].
- Residuals of bright stars, saturation, persistence and cosmic rays make false sources. A real/bogus classifier sorts them, as [[Decision trees for transit vetting, Gini impurity, greedy splits and overfitting]] sorts transit candidates.

## In SPHEREx
- The same sky is seen through different parts of the LVF on different visits, so a difference must compare **the same wavelength**, not the same detector pixel. Pair exposures by `WCS-WAVE`.
- Subtract `ZODI` first, because it changes with the season.
- A slow mover (under about 2 arcsec per day between close exposures) cancels with itself. A body at hundreds of AU seen on visits months apart does not, see [[Parallax and orbital motion of a body at hundreds of AU, why motion is easy and depth is hard]].

## Linking
1. Detect residuals in each epoch above a threshold (for example 5$\sigma$ with the VARIANCE plane).
2. Drop known asteroids and TNOs (SkyBoT, JPL Horizons).
3. For each trial distance $r$, undo the Earth's parallax and look for three or more detections on one slow path. Three positions are the minimum for an orbit, as for [[HR 8799, four directly imaged giants and orbits solved from multi-epoch images]].
4. The best $r$ is the distance.

## What other 2026 teams found
- novax (englszz). Two QR2 D1 epochs, 8$\sigma$, 218 residuals, one matched to asteroid 1994 WZ3, no injection test.
- lzphellipe. CNN real/bogus and shift and stack, 50% completeness at mag 18.5 on a synthetic sky.
- Andrei25Ciuta. Parallax linking, recovered Makemake at 52.65 AU against 52.62 from Horizons, but only when told where to look.

---

## Wikipedia definitions

- **Image subtraction**. Subtracting the pixel values of one image from another to show what changed in position, brightness or shape, the basis of difference imaging in time-domain astronomy. ([Wikipedia](https://en.wikipedia.org/wiki/Image_subtraction))

> Definitions paraphrased from Wikipedia (CC BY-SA), read 10 Nov 2026.

---

## Vault Connections

- **Parent MOC**: 02_MOC - Planet X and SPHEREx study path
- **Project prep**: 01_Prep - Planet X and SPHEREx
- [[Injection-recovery tests and out-of-ensemble misspecification]]
- [[Transit false positive vetting and blending validation]]
- [[Flat field as a relative efficiency map normalised to one, and why it needs the same filter]]
- [[Querying SPHEREx at IRSA, SIA2 collections, TAP tables and IBE cutouts with astroquery]]
