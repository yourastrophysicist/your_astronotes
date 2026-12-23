---
title: "Aperture versus PSF photometry, isolated or crowded, unstable or stable PSF, cheap or expensive"
type: zettel
created: 2026-10-14
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - photometry
  - aperture-photometry
  - PSF-photometry
  - PSF
---

# Aperture versus PSF photometry, isolated or crowded, unstable or stable PSF, cheap or expensive

> *Aperture photometry sums the pixels and asks nothing about the shape of the star. PSF photometry fits a model of that shape. The choice depends on the crowding of the field and on how stable the PSF is.*

---

## The two methods
- **Aperture photometry.** The sky is the median of the pixels in an annulus around the star. The flux is the sum inside a circle minus the sky scaled to the number of pixels,

  $$N_\star = \sum_{i \in \rm ap} N_i - n_{\rm pix}\,\tilde N_{\rm sky} .$$

  For extended sources the aperture can take any shape.
- **PSF photometry.** A two dimensional model of the PSF, analytic or empirical, is fitted to the pixels. Flux, position and sky come out together from one fit,

  $$N_i \simeq F_\star\,\mathrm{PSF}(x_i - x_0,\ y_i - y_0) + N_{\rm sky} .$$

## The table of slide 40
| | aperture | PSF fitting |
| :--- | :--- | :--- |
| field | isolated targets only | crowded fields and source confusion, isolated targets too |
| knowledge of the PSF | none needed | needed a priori, or derived from isolated bright stars in the field |
| stability of the PSF | fine when the PSF changes fast (unstable weather) | needs a PSF stable through the observations |
| control | none on what falls in the aperture | fit quality checks, goodness of fit, outlier removal |
| cost | computationally cheap | computationally expensive |

## Reading the table
- The two rows on the PSF go in opposite directions. A fit with the wrong PSF puts a systematic error on every star, while a sum does not care about the shape as long as the aperture holds the light.
- PSF photometry also works for **undersampled** data, when the PSF is known on a grid finer than the pixel.
- With a saturated core, PSF photometry fits only the wings below the saturation level. Aperture photometry has lost those photons for good.
- Examples on the slides. Nascimbeni et al. 2011 (TASTE I) for the annulus, and Nardiello et al. 2019 for PSF photometry of TESS stars in clusters, where a contaminant sits next to the target.

## For the laboratory
The Asiago target is an isolated star with a seeing that changes during the night, so aperture photometry is the right choice. PSF photometry is the route to the highest accuracy in crowded fields, and the course does not use it.

---

## Wikipedia definitions

- **Photometry (astronomy)**. The measurement of the flux or intensity of light radiated by astronomical objects. ([Wikipedia](https://en.wikipedia.org/wiki/Photometry_(astronomy)))
- **Point spread function**. The response of a focused imaging system to a point source. ([Wikipedia](https://en.wikipedia.org/wiki/Point_spread_function))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Slides**: lecture_13_10_2026.pdf, slides 38 to 40
- **Source lecture note**: 2026-10-13 Astrophysics Laboratory 2, Prof. Piotto
- [[Aperture photometry]]
- [[PSF photometry]]
- [[Aperture Photometry and Optimal Aperture Selection]]
- [[Undersampled PSF and pixel phase, a star on the centre of a pixel or on the corner of four]]
- [[Physical and numerical saturation levels as inputs of the photometry software]]
- [[PSF set by the instrument, the spherical aberration of HST and the defocused triangular PSF of CHEOPS]]
- [[Differential Photometry and Comparison Star Selection]]
- **Verify**: in class he left the table to the slides, so this zettel is from slides 38 to 40 only. The two formulas are standard and not on the slides.
