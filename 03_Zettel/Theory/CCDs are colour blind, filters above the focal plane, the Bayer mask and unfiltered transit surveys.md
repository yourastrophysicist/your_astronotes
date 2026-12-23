---
title: "CCDs are colour blind, filters above the focal plane, the Bayer mask and unfiltered transit surveys"
type: zettel
created: 2026-10-13
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - CCD
  - filters
  - photometry
---

# CCDs are colour blind, filters above the focal plane, the Bayer mask and unfiltered transit surveys

> *A pixel turns every photon inside its quantum efficiency range into one electron and keeps no record of the wavelength, so colour only exists if a filter chose the photons before they reached the detector.*

---

## The detector does not see colour
- The response of a CCD **depends** on wavelength through $\mathrm{QE}(\lambda)$, but the output is one number per pixel. Two photons at 450 nm and 700 nm give two identical electrons.
- Without a filter the image is grey. The count in a pixel is the integral over everything the detector accepts,

  $$N_e = t_{\rm exp}\,A \int \frac{F_\lambda}{hc/\lambda}\,\mathrm{QE}(\lambda)\,d\lambda .$$

## Two ways to get colour
| | astronomical camera | phone or commercial camera |
| :--- | :--- | :--- |
| where the filter sits | one filter above the whole focal plane | a grid of small filters, one on each pixel (Bayer mask) |
| what one exposure gives | a full frame in one band, every pixel in B, or V, or R | neighbouring pixels in red, green and blue |
| how colour is made | compare separate exposures in different bands, $B - V$ and so on | software interpolates the three colours into one picture |
| cost | time, one exposure per band | resolution and photons, each pixel sees one third of the light |

With a filter of transmission $T(\lambda)$ the integral above gains a factor $T(\lambda)$, so the band is the product $T(\lambda)\,\mathrm{QE}(\lambda)$.

- There are hundreds of photometric systems. The classical one is U, B, V, R, I.
- A filter isolates one interval of the stellar spectrum. Colours come from the comparison of two such intervals.

## Why transit surveys use no filter
- A filter absorbs light, so photons are always lost.
- A survey that looks for transits wants the largest number of photons, because the photon noise falls as $1/\sqrt{N}$. Most transit surveys observe in white light, with only the response of the detector as a band.
- Colour comes later. Once a planet is known, its transit can be observed at different wavelengths to characterise it better.

---

## Wikipedia definitions

- **Bayer filter**. A colour filter array that arranges red, green and blue filters on a square grid of photosensors. ([Wikipedia](https://en.wikipedia.org/wiki/Bayer_filter))
- **Photometric system**. A set of well defined passbands with a known sensitivity to incident radiation. ([Wikipedia](https://en.wikipedia.org/wiki/Photometric_system))
- **Color index**. A simple numerical expression that gives the colour of an object, which for a star gives its temperature. ([Wikipedia](https://en.wikipedia.org/wiki/Color_index))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Bayer mask, one colour filter on each pixel of the sensor|500](https://commons.wikimedia.org/wiki/Special:FilePath/Bayer_pattern_on_sensor.svg?width=600)
*Bayer mask, one colour filter on each pixel of the sensor* ([Commons file page](https://commons.wikimedia.org/wiki/File:Bayer_pattern_on_sensor.svg))

![Side view of the Bayer mask, each pixel receives one colour only|500](https://commons.wikimedia.org/wiki/Special:FilePath/Bayer_pattern_on_sensor_profile.svg?width=600)
*Side view of the Bayer mask, each pixel receives one colour only* ([Commons file page](https://commons.wikimedia.org/wiki/File:Bayer_pattern_on_sensor_profile.svg))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Slides**: lecture_13_10_2026.pdf, slide 4
- **Source lecture note**: 2026-10-13 Astrophysics Laboratory 2, Prof. Piotto
- [[Quantum Efficiency in Astronomical Detectors]]
- [[Filter systems and bandpasses]]
- [[Magnitudes and photometric systems]]
- [[Photometric precision for an 84 ppm Earth transit, isolated versus crowded stars]]
- [[CCD parameter table and what each number means for photometry]]
- **Verify**: the integral is a standard addition, the lecture stated the idea in words. TESS and PLATO do have a very broad fixed bandpass, so "no filter" means no narrow filter.
