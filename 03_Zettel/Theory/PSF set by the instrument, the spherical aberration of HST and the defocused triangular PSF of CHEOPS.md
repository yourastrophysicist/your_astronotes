---
title: "PSF set by the instrument, the spherical aberration of HST and the defocused triangular PSF of CHEOPS"
type: zettel
created: 2026-10-13
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - PSF
  - optics
  - HST
  - CHEOPS
  - space-telescopes
---

# PSF set by the instrument, the spherical aberration of HST and the defocused triangular PSF of CHEOPS

> *Even without an atmosphere a point source is not a point on the detector, and its shape can be far from an Airy pattern, by accident in HST and by design in CHEOPS. A strange PSF is not a problem as long as it is known.*

---

## Three contributions to the shape of a star
1. **Diffraction.** The central disk has a radius $\theta = 1.22\,\lambda/D$. A larger telescope gives a smaller disk, a longer wavelength a larger one. This is the limit in space.
2. **Seeing.** From the ground the atmosphere enlarges the image far beyond the diffraction disk.
3. **The optics.** Mirrors, lenses and the whole optical path leave their own signature.

## HST at launch
- The primary mirror had a strong **spherical aberration**. The first images showed each star as a core with a wide halo, far from the diffraction pattern.
- The fault was corrected by astronauts in a servicing mission, with corrective optics placed in front of the instruments.
- Today the images are close to the diffraction limit.

## CHEOPS
- A space telescope whose point sources look like a wide, roughly **triangular** blob.
- The image is defocused on purpose. The light of the star is spread over many pixels, so the measurement depends less on the response of single pixels and on the pointing jitter, and bright stars do not saturate.
- Piotto quoted Roberto Ragazzoni, who designed the telescope, joking about the triangular PSF of a telescope with the name of a pyramid.

## Why the shape (Exoplanetary Astrophysics, 21 Dec 2026)
Piotto gave the reason. The PSF was meant to be a round Airy-like disk, but the mirror mount was built without accounting for the stress of fixing the mirror to its base, so the mirror came out slightly deformed. It does not matter because CHEOPS works strongly defocused on purpose, to spread the light, lower the noise and avoid saturation, and the photometry is aperture photometry, which ignores the PSF shape. Source 2026-12-21 Exoplanetary Astrophysics (`37:16 to 39:14`).

## What it means for photometry
- The PSF must be **known**. Once the distribution of the light of a point source on the focal plane is measured, it can be fitted to every star, whatever its shape.
- The cost of a wide PSF is noise. The light covers more pixels, and each pixel adds readout noise, dark current and sky,

  $$\sigma^{2} = N_\star + n_{\rm pix}\left(N_{\rm sky} + N_{\rm dark} + \sigma_{\rm RON}^{2}\right).$$

- For a bright star the first term dominates and a wide PSF costs little. For a faint star the second term grows with $n_{\rm pix}$.

---

## Wikipedia definitions

- **Point spread function**. The response of a focused imaging system to a point source. ([Wikipedia](https://en.wikipedia.org/wiki/Point_spread_function))
- **Spherical aberration**. An optical aberration in which rays that strike a spherical surface off centre are focused at a different point than rays near the axis. ([Wikipedia](https://en.wikipedia.org/wiki/Spherical_aberration))
- **CHEOPS**. A European space telescope that measures the sizes of known exoplanets with high precision photometry of their transits. ([Wikipedia](https://en.wikipedia.org/wiki/CHEOPS))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Slides**: lecture_13_10_2026.pdf, slide 36
- **Source lecture note**: 2026-10-13 Astrophysics Laboratory 2, Prof. Piotto
- [[Point Spread Function (PSF)]]
- [[Point spread function]]
- [[Atmospheric seeing]]
- [[Angular Resolution]]
- [[Appendix B - Aberrations]]
- [[PSF photometry]]
- [[Undersampled PSF and pixel phase, a star on the centre of a pixel or on the corner of four]]
- [[The CCD equation]]
- **Verify**: he says HST was corrected after "a couple of years" with lenses. The launch was in April 1990 and the first servicing mission in December 1993, and the corrector COSTAR used small mirrors. The Ragazzoni quote is garbled in the transcript, the pyramid reading is mine. The reasons for the triangular shape were skipped in that class, and the mirror mount explanation was confirmed by Piotto on 21 Dec 2026. The CCD equation line is a standard addition.
