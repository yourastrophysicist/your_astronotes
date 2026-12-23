---
title: "Charge transfer trails and saturation bleeding, how to tell them apart in a CCD image"
type: zettel
created: 2026-10-13
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - CCD
  - CTE
  - saturation
  - blooming
---

# Charge transfer trails and saturation bleeding, how to tell them apart in a CCD image

> *Both leave a streak next to a bright star, but a transfer trail is on one side only, behind the star with respect to the readout, while bleeding goes in both directions.*

---

## The two mechanisms
**Charge transfer inefficiency.** The image is read by shifting the charge row by row toward the readout register, 4000 shifts for the far side of a 4000 pixel CCD. At each shift a few electrons stay behind. When the next rows are read those electrons are found in pixels where no star is.

**Saturation (bleeding).** The potential that holds the electrons in a pixel can keep only the full well capacity. A star that is too bright keeps freeing electrons, and the excess migrates to the adjacent pixels, along the columns or along the rows depending on the device.

## How to tell them apart
| | CTE trail | bleeding |
| :--- | :--- | :--- |
| direction | **one side** only, the pixels read after the star | **both sides** of the star |
| when it is made | during the readout | during the exposure |
| star needs to be saturated | no, it only needs to be bright | yes |
| effect on the bright star | loses electrons | loses the electrons above full well |
| effect on a faint neighbour in the streak | gains electrons that are not its own | gains electrons that are not its own |
| changes with time | yes, gets worse as the detector ages | no, fixed by the full well |

## The size of a trail
After $N$ shifts the charge that reaches the output is $\mathrm{CTE}^{N}$ of the original, so the charge left in the trail of a star $N$ rows from the register is

$$\Delta Q \simeq Q\,(1 - \mathrm{CTE}^{N}) \simeq Q\,N\,(1-\mathrm{CTE}).$$

The trail is longer and brighter for brighter stars and for stars far from the register. In relative terms the difference between bright and faint stars is smaller, but it is there.

## Why it gets worse
- The efficiency falls with the **age** of the CCD.
- The main cause is the impact of high energy cosmic rays, which contaminate or damage the silicon crystal.
- The slide shows WFC3/UVIS, the latest camera on HST. Detectors outside the atmosphere are much less protected than those on the ground.
- From time to time the teams take actions that recover part of the efficiency, never all of it.

## What the software does
- For both effects there is software that puts the lost electrons back to their star and removes them from the neighbours.
- Every such correction **adds uncertainty**. The luminosity of the bright star and, even more, that of the faint star in the streak end with larger errors.

---

## Wikipedia definitions

- **Charge-coupled device**. An integrated circuit of coupled capacitors in which each capacitor can transfer its charge to a neighbour. ([Wikipedia](https://en.wikipedia.org/wiki/Charge-coupled_device))
- **Blooming (CCD)**. The spill of charge from a saturated pixel into its neighbours, seen as a streak through a bright source. ([Wikipedia](https://en.wikipedia.org/wiki/Charge-coupled_device#Blooming))
- **Wide Field Camera 3**. The most recent imaging instrument of the Hubble Space Telescope, installed in 2009. ([Wikipedia](https://en.wikipedia.org/wiki/Wide_Field_Camera_3))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Blooming, charge of a saturated star spilling in both directions along the columns|600](https://commons.wikimedia.org/wiki/Special:FilePath/Blooming_ccd.jpg?width=700)
*Blooming, charge of a saturated star spilling in both directions along the columns* ([Commons file page](https://commons.wikimedia.org/wiki/File:Blooming_ccd.jpg))

![Charge transfer in a CCD, the step that leaves electrons behind|600](https://commons.wikimedia.org/wiki/Special:FilePath/CCD_charge_transfer_animation.gif?width=700)
*Charge transfer in a CCD, the step that leaves electrons behind* ([Commons file page](https://commons.wikimedia.org/wiki/File:CCD_charge_transfer_animation.gif))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Slides**: lecture_13_10_2026.pdf, slides 5 to 7
- **Source lecture note**: 2026-10-13 Astrophysics Laboratory 2, Prof. Piotto
- [[Charge transfer efficiency and radiation damage of CCDs in space]]
- [[Full Well Capacity and Charge Saturation]]
- [[CCD gain as the match between full well and analogue to digital saturation]]
- [[Persistence in near-infrared detectors, latent images after a bright star]]
- [[Physical and numerical saturation levels as inputs of the photometry software]]
- **Verify**: the distinction came from a question of a student at 18:17 of the recording. The trail formula is the first order expansion of $\mathrm{CTE}^N$ and was not written in class.
