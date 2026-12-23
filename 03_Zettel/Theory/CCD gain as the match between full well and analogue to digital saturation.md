---
title: "CCD gain as the match between full well and analogue to digital saturation"
type: zettel
created: 2026-10-07
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - CCD
  - gain
  - dynamic-range
  - saturation
---

# CCD gain as the match between full well and analogue to digital saturation

> *The gain says how many electrons one ADU stands for, and it is chosen so that the pixel fills at about the same level where the converter runs out of numbers.*

---

## Two saturations
- **Physical saturation.** A pixel holds at most the full well capacity $N_{\rm FW}$, about $10^{5}\ e^-$ for a modern CCD and up to 2 or $3\times10^{5}$. Beyond it the electrons leak into the neighbours along the column (blooming).
- **Digital saturation.** An A/D converter with $n$ bits gives at most $2^{n}$ numbers. With 16 bits the counts stop at $65\,536$ whatever the charge is.

## The gain

$$N_{e} = g\,N_{\rm ADU}, \qquad g\ [e^-/\text{ADU}]$$

A good setup makes the two limits coincide,

$$g \simeq \frac{N_{\rm FW}}{2^{n}}, \qquad \frac{10^{5}}{65\,536} \approx 1.5\ e^-/\text{ADU},$$

which is why scientific CCDs today have gains between 1 and 2.

## The trade-off
- With few bits (the first systems, 12 bit, 4096 levels) one has to assign many electrons to one ADU to cover the full well, for example $g = 10^{5}/4096 \approx 24\ e^-/\text{ADU}$. Then the electrons are no longer counted one by one and precision is lost. The quantisation error is $g/\sqrt{12}$ electrons.
- With $g \approx 1$ and few bits the converter saturates long before the pixel does and the bright end is wasted.
- The **dynamic range** is the ratio of the largest to the smallest measurable signal,

  $$\mathrm{DR} = \frac{\min(N_{\rm FW},\ g\,2^{n})}{\sigma_{\rm RON}}.$$

## From ADU back to photons

$$N_{\gamma}(\lambda) = \frac{g\,N_{\rm ADU}}{\mathrm{QE}(\lambda)}$$

The gain turns counts into electrons and the quantum efficiency turns electrons into photons, which is the link between the numbers in the image and the luminosity of the star. Poisson errors must be computed on **electrons**, never on ADU,

$$\sigma_{\rm ADU} = \frac{\sqrt{g\,N_{\rm ADU}}}{g} = \sqrt{\frac{N_{\rm ADU}}{g}}.$$

The reduction software needs $g$, the read noise and the saturation level as inputs.

---

## Wikipedia definitions

- **Analog-to-digital converter**. A system that converts an analogue signal into a digital signal. ([Wikipedia](https://en.wikipedia.org/wiki/Analog-to-digital_converter))
- **Dynamic range**. The ratio between the largest and smallest measurable values of a quantity. ([Wikipedia](https://en.wikipedia.org/wiki/Dynamic_range))
- **Quantum efficiency**. A measure of the electrical response of a photodetector to light, the ratio of converted electrons to incident photons. ([Wikipedia](https://en.wikipedia.org/wiki/Quantum_efficiency))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Blooming, charge of a saturated star spilling along the columns|600](https://commons.wikimedia.org/wiki/Special:FilePath/Blooming_ccd.jpg?width=700)
*Blooming, charge of a saturated star spilling along the columns* ([Commons file page](https://commons.wikimedia.org/wiki/File:Blooming_ccd.jpg))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Slides**: lecture_13_10_2026.pdf, slides 8 to 10
- **Source lecture note**: 2026-10-07 Astrophysics Laboratory 2, Prof. Piotto
- [[Full Well Capacity and Charge Saturation]]
- [[Linearity and saturation]]
- [[Janesick Photon Transfer Method for Gain and Readout Noise]]
- [[The CCD equation]]
- [[Photon noise and statistics]]
- [[CCD parameter table and what each number means for photometry]]
- [[Physical and numerical saturation levels as inputs of the photometry software]]
- [[Poisson error of a CCD count, converting ADU to electrons before taking the square root]]
- **Verify**: the lecturer says the first converters had eight digits and gives 4096 levels, which is $2^{12}$, so 12 bit is assumed here. The 2026-10-13 slides do not mention the HST converter. Slide 10 gives a typical gain of 1 to 2 with a 16 bit converter. The quantisation term and the dynamic range formula are standard additions.
