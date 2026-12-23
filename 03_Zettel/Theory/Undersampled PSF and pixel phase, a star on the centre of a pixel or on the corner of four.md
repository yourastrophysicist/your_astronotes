---
title: "Undersampled PSF and pixel phase, a star on the centre of a pixel or on the corner of four"
type: zettel
created: 2026-10-13
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - PSF
  - sampling
  - HST
  - PSF-photometry
  - detectors
---

# Undersampled PSF and pixel phase, a star on the centre of a pixel or on the corner of four

> *When the pixels are large compared with the image of a star, the recorded shape depends on where the star falls inside a pixel, and the same star gives two different images.*

---

## Well sampled and undersampled
- **Well sampled.** The PSF covers many pixels. Its shape can be measured from the image, a typical PSF is built and then fitted to each star.
- **Undersampled.** The pixel is comparable to the width of the PSF, so almost all the light is in one or a few pixels and the profile cannot be read from one star.
- Sampling criterion of slide 37, the FWHM of a Gaussian PSF should cover at least about 2.4 pixels,

  $$\frac{\mathrm{FWHM}}{p} \gtrsim 2 \text{ to } 2.4 ,$$

  with $p$ the pixel scale in arcsec.

## Why HST is undersampled
The pixels are kept large so that the camera covers a large enough field of the sky. The diffraction image is small,

$$\mathrm{FWHM} \simeq 1.03\,\frac{\lambda}{D} = 1.03\times\frac{550\times10^{-9}}{2.4}\times206\,265'' \approx 0.05'' ,$$

and with pixels of $0.04''$ this is about 1.2 pixels.

## Pixel phase
| position of the star | recorded image |
| :--- | :--- |
| centre of a pixel | one bright pixel with faint neighbours |
| corner between four pixels | four pixels with about the same counts |

- The two images belong to the same star with the same flux. A Gaussian fitted to them gives two different widths and neither is right.
- The fit needs a model of the PSF on a grid finer than the pixel, built from many stars at different phases, often with dithered exposures. Piotto says that people have worked on this for decades and that the best photometry from HST is now routine.

## When it matters for the laboratory
At Asiago the seeing is 2 to 4 arcsec and the star covers many pixels, so the images are well sampled and aperture photometry does not see the pixel phase. The problem belongs to space cameras with a wide field, such as HST, TESS and PLATO.

---

## Wikipedia definitions

- **Nyquist-Shannon sampling theorem**. A signal with no frequencies above a limit is fully determined by samples taken at twice that limit. ([Wikipedia](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem))
- **Undersampling**. Sampling a signal at a rate below the Nyquist rate. ([Wikipedia](https://en.wikipedia.org/wiki/Undersampling))
- **Full width at half maximum**. The width of a profile measured between the points where it has half of its maximum value. ([Wikipedia](https://en.wikipedia.org/wiki/Full_width_at_half_maximum))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Slides**: lecture_13_10_2026.pdf, slide 37
- **Source lecture note**: 2026-10-13 Astrophysics Laboratory 2, Prof. Piotto
- [[Point Spread Function (PSF)]]
- [[PSF photometry]]
- [[Aperture photometry]]
- [[Atmospheric seeing]]
- [[PSF set by the instrument, the spherical aberration of HST and the defocused triangular PSF of CHEOPS]]
- [[Photometric precision for an 84 ppm Earth transit, isolated versus crowded stars]]
- [[PLATO focal plane, 104 CCDs, normal and fast cameras and on-board photometry]]
- **Verify**: the camera name is lost in the transcript ("33, 100 HSP"), WFC3 is assumed and the $0.04''$ pixel is its UVIS channel. The 2.4 pixel figure is on slide 37, the usual Nyquist statement is 2 pixels per FWHM. The numbers of the HST estimate are mine.
