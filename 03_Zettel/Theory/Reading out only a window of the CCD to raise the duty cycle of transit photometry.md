---
title: "Reading out only a window of the CCD to raise the duty cycle of transit photometry"
type: zettel
created: 2026-10-14
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - CCD
  - readout
  - observing-strategy
  - transits
---

# Reading out only a window of the CCD to raise the duty cycle of transit photometry

> *With exposures of a few seconds the readout eats a large part of the night. Saving only the strip of the CCD that holds the target and the comparison stars shortens the readout and gives the time back to the photons.*

---

## The duty cycle

$$\eta = \frac{t_{\rm exp}}{t_{\rm exp} + t_{\rm read}}$$

the fraction of the total time spent collecting light. The readout is not part of the exposure.

## The example from the lecture
| case | $t_{\rm exp}$ | $t_{\rm read}$ | cycle | $\eta$ |
| :--- | :---: | :---: | :---: | :---: |
| full frame | 5 s | 5 s | 10 s | 50% |
| half the frame | 5 s | 2.5 s | 7.5 s | 67% |

Half the rows, half the readout, and $5/7.5 = 0.67$. For a transit observed for hours this is a third more photons in the same night.

## Which axis to cut
Cutting along the direction in which the charge is shifted saves time, since fewer rows are transferred and digitised. Cutting the other axis saves little or nothing, so usually only one of the two sizes is reduced. This is why the frames of each group have a different number of rows (*verify* which axis on the AFOSC frames, the recording is unclear here).

## The TASTE frames
The WASP-12 night of 4 February 2013 saved rows 200 to 1099 out of a chip about 2000 rows tall, with 4 by 4 binning, so frames of 534 by 225 pixels (from the header, `Y-START`, `Y-STOP`, `BINX`, `BINY`). Binning sums the charge of 16 pixels before the reading, which reduces the number of values to digitise as well.

## The trade-off
- Fewer comparison stars fit in a narrow window. The window is chosen at the telescope, before the night, with the target and enough reference stars inside it.
- The window for the Asiago night (6 and 7 November) has to be planned the same way.

---

## Wikipedia definitions

- **Duty cycle**. The fraction of a period during which a system is active. ([Wikipedia](https://en.wikipedia.org/wiki/Duty_cycle))
- **Binning**. Combining the charge of adjacent pixels into one super pixel during the readout (standard CCD term, see [Wikipedia, Charge-coupled device](https://en.wikipedia.org/wiki/Charge-coupled_device)).

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-14 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture01_bias_analysis.pdf, p. 9 and lecture_08_10_2025.pdf, slides 8 to 9
- [[CCD readout time, duty cycle and planning exposures at the telescope]]
- [[Full frame CCD, frame transfer CCD and CMOS readout architectures compared]]
- [[FITS axis order against numpy shape, NAXIS1 counts the columns]]
- [[TASTE project transit timing variations and differential photometry]]
