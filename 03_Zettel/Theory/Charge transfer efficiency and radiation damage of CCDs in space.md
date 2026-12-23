---
title: "Charge transfer efficiency and radiation damage of CCDs in space"
type: zettel
created: 2026-10-07
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - CCD
  - CTE
  - radiation-damage
  - space-instrumentation
---

# Charge transfer efficiency and radiation damage of CCDs in space

> *Each pixel to pixel shift keeps a fraction CTE of the charge, the loss compounds over thousands of shifts, and in space energetic particles damage the silicon lattice so the CTE falls year after year.*

---

## Definition
The charge transfer efficiency is the fraction of the electrons in a pixel that arrives in the next pixel in one shift. After $N$ shifts

$$\frac{Q_{\rm out}}{Q_{\rm in}} = \mathrm{CTE}^{N} \simeq 1 - N\,(1 - \mathrm{CTE}) = 1 - N\,\mathrm{CTI}.$$

## Worked case, a PLATO CCD
A charge packet in the far corner needs about 4500 parallel shifts to reach the serial register and up to 4500 serial shifts to reach the output, $N \approx 9000$.

| CTE | fraction surviving $N = 9000$ | loss |
| :--- | :--- | :--- |
| 0.99999 | 0.914 | 8.6% |
| 0.999999 | 0.991 | 0.9% |
| 0.9999999 | 0.9991 | 0.09% |

So even five nines are not enough. The efficiency has to be good to the sixth or seventh digit.

## Why it is hard to correct
- The loss depends on the **position** on the chip (number of shifts) and on the **signal level**.
- The lost electrons are trapped and released later, so sources leave a **trail** along the readout direction, which shifts the centroid and removes flux from the aperture.
- It is a physical process of moving charge with clocked voltages. Some loss is unavoidable.

## Radiation damage
- A satellite at **L2, 1.5 million km** from the Earth (PLATO, JWST), has no protection from the magnetic field of the Earth. In low orbit there is partial protection.
- Cosmic rays and, more important, the **energetic charged particles of the solar wind** hit the silicon and damage the crystal lattice. The defects act as traps.
- So every parameter measured on the ground before launch **changes in flight**, and has to be monitored. Some procedures recover part of the efficiency of the pixels from time to time, but never all of it.
- Example from the lecture. The TESS team says the saved launch fuel lets TESS stay in its orbit for a hundred years. The orbit may last, the detectors will not.

---

## Wikipedia definitions

- **Charge-coupled device**. An integrated circuit of coupled capacitors in which each capacitor can transfer its charge to a neighbour. ([Wikipedia](https://en.wikipedia.org/wiki/Charge-coupled_device))
- **Lagrange point**. A point of equilibrium for a small body under the gravity of two massive orbiting bodies. ([Wikipedia](https://en.wikipedia.org/wiki/Lagrange_point))
- **Solar wind**. A stream of charged particles, mostly electrons, protons and alpha particles, released from the corona of the Sun. ([Wikipedia](https://en.wikipedia.org/wiki/Solar_wind))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Charge transfer in a CCD|600](https://commons.wikimedia.org/wiki/Special:FilePath/CCD_charge_transfer_animation.gif?width=700)
*Charge transfer in a CCD* ([Commons file page](https://commons.wikimedia.org/wiki/File:CCD_charge_transfer_animation.gif))

![The Lagrange points of the Sun-Earth system|600](https://commons.wikimedia.org/wiki/Special:FilePath/Lagrange_points2.svg?width=700)
*The Lagrange points of the Sun-Earth system* ([Commons file page](https://commons.wikimedia.org/wiki/File:Lagrange_points2.svg))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Slides**: lecture_13_10_2026.pdf, slide 5
- **Source lecture note**: 2026-10-07 Astrophysics Laboratory 2, Prof. Piotto
- [[CCD readout chain]]
- [[CCD noise sources]]
- [[Cosmic rays and bad pixels]]
- [[PLATO focal plane, 104 CCDs, normal and fast cameras and on-board photometry]]
- [[Full frame CCD, frame transfer CCD and CMOS readout architectures compared]]
- [[CCD parameter table and what each number means for photometry]]
- [[Charge transfer trails and saturation bleeding, how to tell them apart in a CCD image]]
- **Verify**: the recording says 1.5 billion km for L2, the correct value is 1.5 million km. The trail and position dependence are on slide 5 of the 2026-10-13 deck (WFC3/UVIS on HST), which also says the CTE falls with ageing and cosmic ray hits.
