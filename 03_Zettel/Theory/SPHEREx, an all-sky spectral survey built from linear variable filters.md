---
title: "SPHEREx, an all-sky spectral survey built from linear variable filters"
type: zettel
created: 2026-11-10
moc:
  - "02_MOC - Planet X and SPHEREx study path"
tags:
  - zettel
  - theory
  - spherex
  - infrared
  - space-missions
---

# SPHEREx, an all-sky spectral survey built from linear variable filters
> *SPHEREx takes no spectra in the usual sense. Every detector sits behind a filter whose colour changes along the array, and the spacecraft steps the sky across it, so each point of the sky is seen at many wavelengths.*

---

## The instrument
- Launched 12 March 2025 on a Falcon 9 from Vandenberg, together with PUNCH. Sun-synchronous low Earth orbit, about 700 km, 97 deg inclination.
- A 20 cm three-mirror telescope with a 3.5 x 11 deg field of view, no moving parts after the cover and sunshield deployed.
- Six 2K x 2K HgCdTe detectors (2040 x 2040 usable pixels in the Level 2 images), pixel about 6.15 arcsec.
- Each detector is covered by a **linear variable filter** (LVF). The pass band moves continuously along one axis of the array, so a star seen once gives one narrow band, and the same star seen again after a small step gives the next band.

## Bands (IRSA)
| Detector | Range ($\mu$m) | $R = \lambda/\Delta\lambda$ |
|---|---|---|
| D1 | 0.75 - 1.09 | 39 |
| D2 | 1.10 - 1.62 | 41 |
| D3 | 1.63 - 2.41 | 41 |
| D4 | 2.42 - 3.82 | 35 |
| D5 | 3.83 - 4.41 | 112 |
| D6 | 4.42 - 5.00 | 128 |

IRSA counts 102 spectral channels, Wikipedia says 96 bands. The two count differently, so quote the IRSA number and say where it comes from. The high $R$ of D5 and D6 is there for the ice bands (CO$_2$ at 4.27 $\mu$m, CO at 4.67 $\mu$m).

## Survey
- The whole sky at least four times in the two-year mission, about one full sky every six months, with far more visits near the ecliptic poles (the deep fields, the southern one moved off the LMC).
- Forecast 5$\sigma$ point-source depth per channel. About AB 19.5 to 19.9 all sky after four passes and about 1.5 mag deeper in the deep fields (arXiv 2403.19740 gives about 21.6 at $\lambda < 3.82\,\mu$m). An older spec quoted 18.5 AB (arXiv 1412.4872). A single exposure is much shallower.
- The near-infrared sky from space is dominated by zodiacal light, which SPHEREx models in every image, see [[Zodiacal and exozodiacal dust, a noise source for imaging and a probe of the planetary system]].

## Three science goals
1. **Inflation**. A 3D map of hundreds of millions of galaxies with low-resolution redshifts measures $f_{\rm NL}$, the non-Gaussianity left by inflation. See [[Cosmological inflation]], [[Photometric redshifts]], [[Galaxy power spectrum and Poisson shot noise]].
2. **History of galaxies**. Fluctuations of the extragalactic background light in the deep fields.
3. **Ices**. Absorption of H$_2$O, CO, CO$_2$ and CH$_3$OH ices against background stars in molecular clouds and discs, the origin of water in planetary systems. See [[Interstellar medium components and gas cycle]].

## Why it matters for Planet X
SPHEREx revisits every spot of the sky, so anything that moves between visits leaves a trace. It was not designed to find faint Solar System bodies, and its depth (above) is the number that decides what it can find, see [[Reflected-light brightness of a distant Solar System planet falls as the fourth power of distance]].

---

## Wikipedia definitions

- **SPHEREx**. NASA astrophysics mission (Spectro-Photometer for the History of the Universe, Epoch of Reionization and Ices Explorer), a near-infrared space observatory surveying the whole sky in many colour bands, launched in March 2025. ([Wikipedia](https://en.wikipedia.org/wiki/SPHEREx))

> Definitions paraphrased from Wikipedia (CC BY-SA). Numbers from IRSA (irsa.ipac.caltech.edu/Missions/spherex.html) and spherex.caltech.edu, read 10 Nov 2026.

---

## Vault Connections

- **Parent MOC**: 02_MOC - Planet X and SPHEREx study path
- **Project prep**: 01_Prep - Planet X and SPHEREx
- [[SPHEREx Level 2 spectral image, IMAGE, FLAGS, VARIANCE, ZODI, PSF and the WCS-WAVE table]]
- [[Building a spectrum of one sky position from many SPHEREx exposures]]
- [[Spectrograph types]]
- [[Magnitudes and photometric systems]]
- [[Persistence in near-infrared detectors, latent images after a bright star]]
