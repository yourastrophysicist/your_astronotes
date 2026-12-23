---
title: "CCD readout time, duty cycle and planning exposures at the telescope"
type: zettel
created: 2026-10-07
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - CCD
  - readout
  - observing-strategy
---

# CCD readout time, duty cycle and planning exposures at the telescope

> *Readout time does not matter when reducing data that already exist, but it decides what can be observed. It sets the cadence, the fraction of the night spent collecting photons and how short an exposure is worth taking.*

---

## Duty cycle
With exposure time $t_{\rm exp}$ and readout time $t_{\rm read}$

$$\eta = \frac{t_{\rm exp}}{t_{\rm exp} + t_{\rm read}}, \qquad \Delta t_{\rm cadence} = t_{\rm exp} + t_{\rm read}.$$

- 1987 case from the lecture. $t_{\rm exp} = 2$ s on bright cluster stars, $t_{\rm read} = 150$ s, so $\eta \approx 1.3\%$. Almost the whole night is spent reading.
- Today the readout takes from a fraction of a second to about a minute.
- $t_{\rm read}$ grows with the number of pixels, since a larger CCD needs more transfers, and depends on the electronics. Reading faster raises the read noise (standard addition).

## Variability
To follow variations on a time scale $\tau$ one needs $\Delta t_{\rm cadence} \ll \tau$. A star that varies in 0.1 s cannot be studied with a CCD that reads in 10 s. Fast work needs frame transfer CCDs or CMOS, see [[Full frame CCD, frame transfer CCD and CMOS readout architectures compared]].

## The planning loop
1. Choose $t_{\rm exp}$ so that the target stays **below saturation** and inside the linear range, see [[CCD gain as the match between full well and analogue to digital saturation]].
2. Check that the cadence resolves the phenomenon (a transit ingress lasts minutes).
3. If the readout is slow one is tempted to expose longer to improve $\eta$, but then the saturation level limits the exposure.
4. Defocusing the telescope spreads the light over more pixels and allows longer exposures on bright stars, the trick used by TASTE (standard practice, not said in this lecture).

## For the lab
The reduction does not need $t_{\rm read}$. Planning an observing run does, together with every other parameter of the table.

---

## Wikipedia definitions

- **Charge-coupled device**. An integrated circuit of coupled capacitors used as an image sensor, read by shifting the charge to an output amplifier. ([Wikipedia](https://en.wikipedia.org/wiki/Charge-coupled_device))
- **Analog-to-digital converter**. A system that converts an analogue signal into a digital one. Its speed is part of the readout time. ([Wikipedia](https://en.wikipedia.org/wiki/Analog-to-digital_converter))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-07 Astrophysics Laboratory 2, Prof. Piotto
- **Prof source**: lecture_08_10_2025.pdf, slides 8 to 10
- [[CCD readout]]
- [[CCD readout chain]]
- [[CCD Readout Noise and Output Amplifier]]
- [[TASTE project transit timing variations and differential photometry]]
- [[Exposure Time Smearing in Transit Photometry]]
- [[CCD parameter table and what each number means for photometry]]
