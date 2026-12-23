---
title: "Physical and numerical saturation levels as inputs of the photometry software"
type: zettel
created: 2026-10-13
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - CCD
  - saturation
  - PSF-photometry
  - aperture-photometry
---

# Physical and numerical saturation levels as inputs of the photometry software

> *The reduction software must be told both the full well and the top number of the converter, because a profile cut flat at the top means lost photons, and only a fit that ignores those pixels can still measure the star.*

---

## Two numbers to give
- **Physical saturation.** The full well, for example $2\times10^{5}\ e^-$. Above it the charge bleeds.
- **Numerical saturation.** A 16 bit converter writes at most $2^{16} = 65\,536$. A signal that would be $2^{18}$ is recorded as $2^{16}$. The counts are capped, and a cut through the star along one row shows a flat top near 65 000 ADU.

In ADU the usable ceiling is the lower of the two,

$$N_{\rm sat} = \min\!\left(\frac{N_{\rm FW}}{g},\ 2^{n}\right).$$

## Why the software needs them
The software has to know why the profile of a star stops at a flat level, and it uses the number differently in the two kinds of photometry.

| | aperture photometry | PSF fitting photometry |
| :--- | :--- | :--- |
| what it does | adds the counts inside an aperture | fits the known profile of a star to the pixels |
| saturated pixels | the photons that were not recorded are lost, nothing can be done | pixels at or above $N_{\rm sat}$ are **excluded from the fit** |
| result for a saturated star | flux too low, the star must be flagged and dropped | flux recovered from the wings, where the counts are real |

So with a PSF the instruction to the software is to fit everything below the saturation count and to forget everything at that count.

## Gain examples from the lecture
The gain is chosen so that the converter does not saturate before the pixel does.

| full well | gain that fits 16 bit | meaning |
| :--- | :--- | :--- |
| $60\,000\ e^-$ | 1 | one ADU per electron |
| $120\,000\ e^-$ | 2 | one ADU per two electrons |
| $180\,000\ e^-$ | 3 | one ADU per three electrons |

Check, $180\,000 / 65\,536 = 2.7$, so a gain of 3 keeps the full well below the numerical limit.

---

## Wikipedia definitions

- **Analog-to-digital converter**. A system that converts an analogue signal into a digital signal. ([Wikipedia](https://en.wikipedia.org/wiki/Analog-to-digital_converter))
- **Point spread function**. The response of a focused imaging system to a point source. ([Wikipedia](https://en.wikipedia.org/wiki/Point_spread_function))
- **Photometry (astronomy)**. The measurement of the flux or intensity of light radiated by astronomical objects. ([Wikipedia](https://en.wikipedia.org/wiki/Photometry_(astronomy)))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Slides**: lecture_13_10_2026.pdf, slides 7 to 8
- **Source lecture note**: 2026-10-13 Astrophysics Laboratory 2, Prof. Piotto
- [[CCD gain as the match between full well and analogue to digital saturation]]
- [[Full Well Capacity and Charge Saturation]]
- [[Linearity and saturation]]
- [[Aperture photometry]]
- [[PSF photometry]]
- [[Charge transfer trails and saturation bleeding, how to tell them apart in a CCD image]]
- **Verify**: in the recording he says the first camera on HST had "eight digits" and $2^{8} = 4096$. $4096$ is $2^{12}$, so 12 bit is assumed, as in the note of 2026-10-07. He also says the gain "can be only integer numbers", this year's slide 10 only says typically 1 to 2 and does not say integer, real gains are often non integer (for example 1.9 $e^-$/ADU), to check with Prof. Malavolta for the Asiago camera.
