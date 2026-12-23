---
title: "Four noise sources of a CCD image, and why no operation on a single frame removes noise"
type: zettel
created: 2026-11-06
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - CCD
  - noise
  - bias
---

# Four noise sources of a CCD image, and why no operation on a single frame removes noise

> *Noise can only be beaten down by combining many frames. Every operation on one frame adds noise to it.*

---

## The four sources
| source | origin | how it is handled |
| :--- | :--- | :--- |
| readout noise (RON) | electronics of the output transistor and the external circuit | cannot be removed, it is a floor of every frame |
| dark current (DC) | thermally generated electrons | cooling the CCD |
| photon (shot) noise | photons arrive at random, Poisson statistics | more photons, the relative error falls as $1/\sqrt N$ |
| pixel response non-uniformity | each pixel has its own sensitivity, even next to each other | flat field |

## What a bias frame contains
- Zero seconds, shutter closed. No photons, so no Poisson noise and no sensitivity variations. Too short for dark current.
- The only noise left is the readout noise.
- With zero signal the pixels should scatter around zero, some negative. The analogue to digital converter only reads positive values, so a constant offset, the **bias**, is added to every pixel before conversion. It is instrumental, not astrophysical, and must be removed.
- In a real CCD the bias differs slightly from pixel to pixel and can drift by a count or two during a night or from night to night.

## The rule
- A bias frame is bias level plus readout noise. The median of many bias frames keeps the level and averages the noise down.
- The master bias does **not** remove the readout noise from the science frames. Subtracting it adds its own small error.
- No source of noise can be removed from a science image. Its effect can only be reduced by combining images.

---

## Wikipedia definitions

- **Shot noise**. Noise from the discrete nature of photons or electrons, described by a Poisson process. ([Wikipedia](https://en.wikipedia.org/wiki/Shot_noise))
- **Dark current**. The current that flows in a photosensitive device with no light falling on it. ([Wikipedia](https://en.wikipedia.org/wiki/Dark_current_(physics)))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source notebook**: lecture01_bias_analysis.pdf, pp. 1 to 2 (Prof. Malavolta)
- [[Malavolta 01 - Bias Analysis and Detector Calibration]]
- [[Bias Frame and Electronic Offset]]
- [[Measuring the readout noise from the scatter of a bias frame]]
- [[Master bias as the median of the bias stack, and its error RON over root N]]
- [[CCD Dark Current and Thermal Generation]]