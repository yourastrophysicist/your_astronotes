---
title: "Operational definition of magnitude, the chain of mirrors, filter, detector and atmosphere"
type: zettel
created: 2026-10-13
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - photometry
  - magnitudes
  - throughput
  - quantum-efficiency
  - filters
---

# Operational definition of magnitude, the chain of mirrors, filter, detector and atmosphere

> *What the CCD counts is the spectrum of the star multiplied by every element the light crossed, integrated over wavelength, so a measured magnitude belongs to the instrument until all these factors are known.*

---

## The factors
| symbol | element | note from the lecture |
| :--- | :--- | :--- |
| $F(\lambda)$ | spectral energy distribution of the star | the real emission, different for each star |
| $R^{n}(\lambda)$ | reflectivity of the mirrors | about 90% for each mirror, $n$ is the number of reflections |
| $T(\lambda)$ | transmission of the filter | selects the band |
| $\mathrm{QE}(\lambda)$ | quantum efficiency of the CCD | photons into electrons |
| $E(\lambda)$ | transmission of the atmosphere | changes with the conditions and with the altitude of the star |

## The definition
The electrons collected by a telescope of area $A$ in a time $t$ are

$$N_e = A\,t\int_{\lambda_1}^{\lambda_2} \frac{\lambda}{hc}\,F(\lambda)\,E(\lambda)\,R^{n}(\lambda)\,T(\lambda)\,\mathrm{QE}(\lambda)\,d\lambda ,$$

and the instrumental magnitude is

$$m_{\rm inst} = -2.5\log_{10}\frac{N_e}{t} + \mathrm{const}.$$

## The mirrors multiply
Every reflection costs the same fraction, so the losses are a power of $n$.

| reflections | throughput with $R = 0.90$ |
| :--- | :--- |
| 1 | 0.90 |
| 2 | 0.81 |
| 3 | 0.73 |
| 4 | 0.66 |

A telescope with a Nasmyth focus and a relay loses a third of the light before the filter. The reflectivity also depends on wavelength and on the coating, and it falls as the coating ages.

## What follows
- Two instruments give two different magnitudes for the same star, because the product under the integral is different. The differences are the colour terms of a transformation between systems.
- Photons at the detector are not the luminosity of the star. That needs the distance, $L = 4\pi d^{2} F$.
- For a telescope on the ground $F$ is the flux outside the atmosphere times the atmospheric transmission. Interstellar absorption is there for space telescopes too.
- In differential photometry of stars in the same field almost all the factors are common to target and comparison, and they cancel in the ratio. What remains is the part that depends on colour.

---

## Wikipedia definitions

- **Apparent magnitude**. A measure of the brightness of a celestial object as observed from Earth. ([Wikipedia](https://en.wikipedia.org/wiki/Apparent_magnitude))
- **Photometric system**. A set of well defined passbands with a known sensitivity to incident radiation. ([Wikipedia](https://en.wikipedia.org/wiki/Photometric_system))
- **Reflectance**. The fraction of incident electromagnetic power that is reflected at a surface. ([Wikipedia](https://en.wikipedia.org/wiki/Reflectance))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Slides**: lecture_13_10_2026.pdf, slides 27 to 31
- **Source lecture note**: 2026-10-13 Astrophysics Laboratory 2, Prof. Piotto
- [[Vega zero points, from a magnitude to a physical flux and a photon rate]]
- [[Magnitudes and photometric systems]]
- [[Filter systems and bandpasses]]
- [[Quantum Efficiency in Astronomical Detectors]]
- [[Photometric system conversion and color terms]]
- [[Atmospheric extinction]]
- [[Effective Area]]
- [[CCDs are colour blind, filters above the focal plane, the Bayer mask and unfiltered transit surveys]]
- [[Differential Photometry and Comparison Star Selection]]
- **Verify**: the integral is written by me in photon counting form from the list of factors on slides 27 to 31, whose own formula did not survive the text extraction. The slide shows the reflectivity of the Subaru mirrors and the Gaia passbands. The transcript says "Fracton law" where the reflection to the power $n$ is meant, and "you don't have to take into account the transmission of your filter" where he says that one does.
