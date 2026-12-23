---
title: "Poisson error of a CCD count, converting ADU to electrons before taking the square root"
type: zettel
created: 2026-10-13
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - CCD
  - photon-noise
  - gain
  - error-propagation
---

# Poisson error of a CCD count, converting ADU to electrons before taking the square root

> *The square root rule holds for the things that were counted, the photoelectrons, so the number in the image must be multiplied by the gain before the root is taken.*

---

## The rule
Photons arrive at random with a constant mean rate, so their number in an exposure follows Poisson statistics, and the uncertainty on $N$ counted events is

$$\sigma_N = \sqrt{N}.$$

Example of the lecture. A star that gives 100 photons is measured as $100 \pm 10$, from the photon noise alone. All the other errors are added to this.

## Where the mistake is made
The image holds ADU, not electrons. With the gain $g$ in $e^-$/ADU,

$$N_e = g\,N_{\rm ADU}, \qquad \sigma_e = \sqrt{g\,N_{\rm ADU}}, \qquad \sigma_{\rm ADU} = \frac{\sigma_e}{g} = \sqrt{\frac{N_{\rm ADU}}{g}}.$$

Taking $\sqrt{N_{\rm ADU}}$ directly is wrong by a factor $\sqrt{g}$.

## Worked example
A pixel reads $10\,000$ ADU above the bias, with $g = 2\ e^-$/ADU.

| | value |
| :--- | :--- |
| electrons | $N_e = 20\,000$ |
| correct error in electrons | $\sqrt{20\,000} = 141\ e^-$ |
| correct error in ADU | $141 / 2 = 71$ ADU |
| wrong error, root of the ADU | $\sqrt{10\,000} = 100$ ADU |
| relative error, correct | $0.71\%$ |
| relative error, wrong | $1.0\%$ |

With $g > 1$ the wrong recipe overestimates the error, with $g < 1$ it underestimates it. Only for $g = 1$ are the two the same.

## Order of the operations
1. Subtract the bias, which is an offset and carries no photons.
2. Multiply by the gain to get electrons.
3. Take the square root for the photon noise, and add the readout noise in quadrature, $\sigma_e^{2} = N_e + \sigma_{\rm RON}^{2}$.
4. For an absolute flux divide by the quantum efficiency to go from electrons to photons.

The relative error does not depend on the unit, $\sigma_e/N_e = \sigma_{\rm ADU}/N_{\rm ADU} = 1/\sqrt{g\,N_{\rm ADU}}$, which is a quick way to check a pipeline.

---

## Wikipedia definitions

- **Poisson distribution**. A discrete distribution for the number of events in a fixed interval when events occur independently at a constant mean rate. ([Wikipedia](https://en.wikipedia.org/wiki/Poisson_distribution))
- **Shot noise**. Noise that comes from the discrete nature of the carriers of a signal, such as photons or electrons. ([Wikipedia](https://en.wikipedia.org/wiki/Shot_noise))
- **Propagation of uncertainty**. The effect of the uncertainties of variables on the uncertainty of a function of them. ([Wikipedia](https://en.wikipedia.org/wiki/Propagation_of_uncertainty))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Poisson distribution for three mean values, the width grows as the square root of the mean|600](https://commons.wikimedia.org/wiki/Special:FilePath/Poisson_pmf.svg?width=700)
*Poisson distribution for three mean values, the width grows as the square root of the mean* ([Commons file page](https://commons.wikimedia.org/wiki/File:Poisson_pmf.svg))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Slides**: lecture_13_10_2026.pdf, slide 10
- **Source lecture note**: 2026-10-13 Astrophysics Laboratory 2, Prof. Piotto
- [[Photon noise and statistics]]
- [[CCD gain as the match between full well and analogue to digital saturation]]
- [[CCD noise sources]]
- [[The CCD equation]]
- [[Science Frame Calibration and Variance Propagation]]
- [[Measuring the readout noise from the scatter of a bias frame]]
- **Verify**: the lecturer speaks of photons, the slide says the statistics must be computed on the photoelectrons. The two differ by the quantum efficiency, and the detector counts electrons. The worked numbers are mine.
