---
title: "Dome flats and sky flats, high counts below the non-linear regime"
type: zettel
created: 2026-11-06
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - observations
  - flat-field
  - calibration
---

# Dome flats and sky flats, high counts below the non-linear regime

> *A flat is a picture of a uniform source, out of focus, as bright as the detector can take while it still answers linearly.*

---

## What the flat corrects
- dust or inhomogeneities along the optical path, mirrors, sensor window and the filter itself, which give dark spots and smudges;
- pixel sensitivity variations;
- cosmetic defects, pixels that read systematically low or high. The production of the chip (stamping a 512 by 512 matrix on the silicon, for example) can leave defects over hundreds of pixels across the detector;
- vignetting, the darkening of the corners when the optics block part of the light.

One flat for each filter, lens and telescope combination, since each filter has its own defects.

## Two ways to take it
| | dome flats | sky flats |
| :--- | :--- | :--- |
| source | white screen lit by a halogen lamp, very close, out of focus | sky near dusk or dawn |
| light level | easily controlled, at leisure | dim enough to avoid saturation, brighter than the stars |
| constraints | none on time | short window, preferably a field with few stars, good weather |
| preference | preferred | |

## How to expose it
- Noise sources in a flat are readout, photon noise and pixel non-uniformity. Dark current is negligible for a cooled CCD and an exposure of a few seconds.
- Take many exposures to beat the noise down.
- Each frame as high as possible to make photon noise small, but below saturation and below the **non-linear regime**, where the photoelectrons no longer grow linearly with exposure time.
- The notebook flats sit near 56 700 e at gain 1.91, about 29 700 ADU.

---

## Wikipedia definitions

- **Vignetting**. A reduction of brightness at the periphery of an image compared with its centre. ([Wikipedia](https://en.wikipedia.org/wiki/Vignetting))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source notebook**: lecture02_flat_analysis.pdf, pp. 1 to 2 (Prof. Malavolta)
- [[Malavolta 02 - Flat Field Analysis and Sensitivity Mapping]]
- [[Flat field as a relative efficiency map normalised to one, and why it needs the same filter]]
- [[Flat Field Frame and Pixel Response Non-Uniformity]]
- [[Full Well Capacity and Charge Saturation]]
- [[Physical and numerical saturation levels as inputs of the photometry software]]