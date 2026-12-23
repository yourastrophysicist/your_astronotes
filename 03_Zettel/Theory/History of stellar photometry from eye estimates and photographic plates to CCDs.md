---
title: "History of stellar photometry from eye estimates and photographic plates to CCDs"
type: zettel
created: 2026-10-07
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - photometry
  - photographic-plates
  - history
---

# History of stellar photometry from eye estimates and photographic plates to CCDs

> *Stellar photometry went from the eye, to a century of photographic plates, to digitised plates measured by software, to CCDs in the 1980s, and each step widened the range of fluxes that could be measured quantitatively.*

---

## Timeline given in the lecture
| period | detector | how brightness was measured |
| :--- | :--- | :--- |
| millennia | the eye | visual comparison |
| about 1860-1870 onward, for a century | photographic plates | still **by eye**, comparing each star with stars of known brightness on the plate |
| late 1970s to 1980s | **digitised** photographic plates | software on the digital image |
| early 1980s onward, common from the second half of the 1980s | CCDs | software on a linear digital image |
| now | CCDs, frame transfer CCDs, CMOS | profile fitting and aperture photometry, automated on board for PLATO |

## The digitised plate stage
- The thesis of Prof. Piotto was a colour-magnitude diagram of a globular cluster from photographic plates that were digitised at Asiago. Scanning **one plate took at least a day**.
- Anecdote. Working at night in the observatory tower he was asked by his supervisor, a long time director of the Padova and Asiago observatory (the name is garbled in the recording, most likely Leonida Rosino), what he was doing. The answer, measuring stars with a computer, met complete scepticism. The professor then estimated by eye the brightness of a few stars in the field and came very close to the software values.
- The plates are not lost. Archives of plates give a **time sequence** of stellar brightness over a century, useful for variable phenomena.

## Why plates were hard
- The response of the emulsion is not linear. The photographic density follows the characteristic curve

  $$D = \gamma \log_{10} E + \text{const}, \qquad E = I\,t,$$

  only over a narrow range of exposure $E$, and it fails at low flux (reciprocity failure) and at high flux (saturation).
- The quantum efficiency of a plate is of order 1%, against more than 90% for a modern CCD (standard numbers, not from the lecture).
- So a plate needs calibration stars at every brightness, which is what the eye comparison did.

## What the CCD changed
A linear response over almost the full well, high quantum efficiency and a digital output. In ten years the colour-magnitude diagrams of the same clusters went from broad bands to very narrow sequences, see [[Colour-magnitude sequence width as a test of photometric precision and the Omega Centauri split main sequence]].

---

## Wikipedia definitions

- **Photographic plate**. A sheet of glass or metal coated with a light-sensitive emulsion, the main medium for recording images before film and digital sensors. ([Wikipedia](https://en.wikipedia.org/wiki/Photographic_plate))
- **Microdensitometer**. An optical instrument that measures optical density on microscopic scales, used to scan photographic plates. ([Wikipedia](https://en.wikipedia.org/wiki/Microdensitometer))
- **Photometry (astronomy)**. The technique of measuring the flux or intensity of light from astronomical objects. ([Wikipedia](https://en.wikipedia.org/wiki/Photometry_(astronomy)))
- **Asiago Astrophysical Observatory**. An observatory owned and operated by the University of Padua, founded in 1942 on the Asiago plateau. ([Wikipedia](https://en.wikipedia.org/wiki/Asiago_Astrophysical_Observatory))
- **Leonida Rosino**. An Italian astronomer known for the discovery of 23 supernovae. ([Wikipedia](https://en.wikipedia.org/wiki/Leonida_Rosino))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-07 Astrophysics Laboratory 2, Prof. Piotto
- **Prof source**: lecture_08_10_2025.pdf, slides 3 to 5
- [[Charge-Coupled Device]]
- [[CCD basics]]
- [[Other detectors]]
- [[Linearity and saturation]]
- [[Quantum Efficiency in Astronomical Detectors]]
- [[CCD parameter table and what each number means for photometry]]
- **Verify**: the supervisor's name and the year heard as 1915 are garbled in the recording. The characteristic curve and the 1% plate efficiency are standard additions.
