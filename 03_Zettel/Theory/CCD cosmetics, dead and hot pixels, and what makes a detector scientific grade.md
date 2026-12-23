---
title: "CCD cosmetics, dead and hot pixels, and what makes a detector scientific grade"
type: zettel
created: 2026-10-07
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - CCD
  - cosmetics
  - bad-pixels
---

# CCD cosmetics, dead and hot pixels, and what makes a detector scientific grade

> *The CCD in a phone and the CCD at a telescope come from the same process. The scientific one is the best fraction of a percent of the production, with nearly every pixel working and behaving alike.*

---

## What cosmetics means
A 4000 by 4000 CCD has 16 million pixels, and each is a small piece of silicon that can have its own problems. Each of the parameters of the table (quantum efficiency, full well, linearity, dark current) can differ from pixel to pixel.

| defect | behaviour |
| :--- | :--- |
| **dead (dark) pixel** | does not respond to light |
| **hot (bright) pixel** | releases electrons by itself, whatever light arrives |
| low response pixel | for example below 50% of its neighbours |
| **bad column** | a fault blocks the transfer or the reading of a whole column |

## Phone against telescope
- In a phone the defects are hidden by software that corrects and smooths the image before it is shown. That is fine for a qualitative picture.
- For a **quantitative** measurement of the flux of a star it is not allowed. The defects must be few and known.
- Requirement quoted in the lecture. Bad pixels **far below 1%** of the total.
- Price. A phone sensor costs cents, a scientific CCD up to about **100,000 euro**. The production process is the same, only the very best devices are selected for science and the others go to industry.
- The differences between the two classes are in **linearity, quantum efficiency and cosmetics**.

## How the defects are handled in the reduction
- A **bad pixel mask** flags dead and hot pixels and bad columns.
- The **flat field** corrects the pixel to pixel differences in sensitivity, see [[Flat Field Frame and Pixel Response Non-Uniformity]].
- Dithering moves the star on the detector so that no star always sits on the same defect.

---

## Wikipedia definitions

- **Charge-coupled device**. An integrated circuit of coupled capacitors used as an image sensor. ([Wikipedia](https://en.wikipedia.org/wiki/Charge-coupled_device))
- **Defective pixel**. A pixel that does not function properly. The term covers dead, stuck and hot pixels on displays and sensors. ([Wikipedia](https://en.wikipedia.org/wiki/Defective_pixel))
- **Flat-field correction**. A technique that removes pixel to pixel differences in sensitivity and distortions of the optical path. ([Wikipedia](https://en.wikipedia.org/wiki/Flat-field_correction))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![A CCD sensor|600](https://commons.wikimedia.org/wiki/Special:FilePath/Ccd-sensor.jpg?width=700)
*A CCD sensor* ([Commons file page](https://commons.wikimedia.org/wiki/File:Ccd-sensor.jpg))

![A dark frame, showing hot pixels and thermal signal with no light|600](https://commons.wikimedia.org/wiki/Special:FilePath/Dark_Frame.jpg?width=700)
*A dark frame, showing hot pixels and thermal signal with no light* ([Commons file page](https://commons.wikimedia.org/wiki/File:Dark_Frame.jpg))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-07 Astrophysics Laboratory 2, Prof. Piotto
- **Prof source**: lecture_08_10_2025.pdf and lecture_13_10_2026.pdf, slides 5 to 7
- [[Cosmic rays and bad pixels]]
- [[Flat Field Frame and Pixel Response Non-Uniformity]]
- [[CCD calibration steps]]
- [[CCD Dark Current and Thermal Generation]]
- [[CCD parameter table and what each number means for photometry]]
- **Verify**: the mask and dithering paragraph is a standard addition.
