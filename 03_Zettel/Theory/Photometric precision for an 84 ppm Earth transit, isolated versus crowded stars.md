---
title: "Photometric precision for an 84 ppm Earth transit, isolated versus crowded stars"
type: zettel
created: 2026-10-07
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - photometry
  - transit
  - noise-budget
---

# Photometric precision for an 84 ppm Earth transit, isolated versus crowded stars

> *A transit is a dark disk in front of a bright star, so the signal is a small fractional flux drop, and at 84 ppm every error of the detector chain has to be minimised or corrected.*

---

## Size of the signal

$$\delta = \left(\frac{R_p}{R_\star}\right)^{2}, \qquad \delta_{\rm Jup} = \left(\frac{71\,492}{695\,700}\right)^{2} \approx 1.06\%, \qquad \delta_\oplus = \left(\frac{6\,371}{695\,700}\right)^{2} \approx 84\ \text{ppm}$$

The lecture quotes 2% for a Jupiter, the geometric value is about 1%.

## Photon budget
A light curve is a set of points, one per exposure, and each point has an error bar. With photon noise alone the relative error of a point with $N$ detected photoelectrons is $1/\sqrt{N}$, so reaching $\sigma = \delta_\oplus$ in one point needs

$$N \geq \frac{1}{\delta_\oplus^{2}} \approx 1.4\times10^{8}\ e^-,$$

more than a thousand full wells of $10^{5}\ e^-$. The flux must be spread over many pixels and many exposures (PLATO adds many 25 s images and many cameras). This estimate is a standard addition, not from the lecture.

## Everything else adds on top

$$\sigma_{\rm tot}^{2} = \sigma_{\rm photon}^{2} + \sigma_{\rm sky}^{2} + \sigma_{\rm dark}^{2} + \sigma_{\rm RON}^{2} + \sigma_{\rm flat}^{2} + \sigma_{\rm CTE,\,nonlin}^{2} + \sigma_{\rm star}^{2}$$

- The host star itself is active. Even the Sun, a quiet star, varies.
- The detector terms are the subject of the parameter table, see [[CCD parameter table and what each number means for photometry]].

## Isolated or crowded
- **Isolated bright star** (the lab case, TASTE and TESS targets). Noise comes from the star and the detector, and **aperture photometry** works, see [[Aperture photometry]].
- **Crowded field** such as a globular cluster. Aperture photometry does not work because the apertures overlap. One has to know how the light of a point source is distributed on the detector, the point spread function, and fit it star by star, see [[PSF photometry]] and [[Crowding limitation]].
- Peter Stetson, author of the first widely used software for photometry on digital images (DAOPHOT), is quoted in the lecture with the line that photometry is not astronomy, it is art.

---

## Wikipedia definitions

- **Shot noise**. Noise that can be modelled by a Poisson process, here the random arrival of photons. ([Wikipedia](https://en.wikipedia.org/wiki/Shot_noise))
- **Signal-to-noise ratio**. A measure that compares the level of a desired signal to the level of background noise. ([Wikipedia](https://en.wikipedia.org/wiki/Signal-to-noise_ratio))
- **Point spread function**. The response of a focused imaging system to a point source, the blurred image of a single speck of light. ([Wikipedia](https://en.wikipedia.org/wiki/Point_spread_function))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]] and [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-07 Astrophysics Laboratory 2, Prof. Piotto
- **Prof source**: lecture_08_10_2025.pdf, slide 5 and lecture_13_10_2026.pdf, slides 38 to 40
- [[Transit Depth and Ingress-Egress Timescales]]
- [[Photon noise and statistics]]
- [[The CCD equation]]
- [[Signal-Noise Ratio]]
- [[Point spread function]]
- [[Solar granulation, faculae and supergranulation as noise sources]]
- [[Photometric jitter term as excess noise]]
- [[PSF set by the instrument, the spherical aberration of HST and the defocused triangular PSF of CHEOPS]]
- [[Undersampled PSF and pixel phase, a star on the centre of a pixel or on the corner of four]]
- **Verify**: Jupiter depth, 2% in the recording against 1% geometric.
