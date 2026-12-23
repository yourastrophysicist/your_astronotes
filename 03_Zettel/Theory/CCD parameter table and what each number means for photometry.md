---
title: "CCD parameter table and what each number means for photometry"
type: zettel
created: 2026-10-07
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - CCD
  - structure-note
  - photometry
---

# CCD parameter table and what each number means for photometry

> *Every entry of a CCD data sheet is either an input of the reduction software or a constraint on how to observe, so the table has to be understood line by line.*

---

## The table as discussed in the lecture
| parameter | meaning | typical value today | where it enters | zettel |
| :--- | :--- | :--- | :--- | :--- |
| **Quantum efficiency** | detected electrons over incident photons, a function of wavelength | above 90% near 500-600 nm, falling to the blue and the red (50% was excellent in the 1980s) | conversion of electrons to photons | [[Quantum Efficiency in Astronomical Detectors]], [[Flat field as a relative efficiency map normalised to one, and why it needs the same filter]] |
| **Spectral response** | the wavelength range where the QE is useful | about 350-1000 nm for silicon | choice of filters | [[Quantum efficiency]], [[CCDs are colour blind, filters above the focal plane, the Bayer mask and unfiltered transit surveys]] |
| **Full well capacity** | largest number of electrons a pixel holds | $10^{5}$ to $3\times10^{5}\ e^-$ | physical saturation, blooming | [[Full Well Capacity and Charge Saturation]], [[Physical and numerical saturation levels as inputs of the photometry software]] |
| **Linearity** | constancy of the electrons per photon ratio with flux | linear from very low flux to close to full well | bright and faint ends of the photometry | [[Linearity and saturation]] |
| **Cosmetics** | dead and hot pixels, bad columns | far below 1% of the pixels | bad pixel mask | [[CCD cosmetics, dead and hot pixels, and what makes a detector scientific grade]] |
| **Dark current** | thermal electrons with no light, growing linearly with time | negligible when cooled | subtracted, adds noise | [[CCD Dark Current and Thermal Generation]] |
| **Readout noise** | error made when the charge is converted to a voltage and a number | a few electrons | noise floor of faint sources | [[CCD Readout Noise and Output Amplifier]], [[Measuring the readout noise from the scatter of a bias frame]] |
| **Charge transfer efficiency** | fraction of charge kept per shift | 0.999999 or better | flux loss and trails, worse in space | [[Charge transfer efficiency and radiation damage of CCDs in space]], [[Charge transfer trails and saturation bleeding, how to tell them apart in a CCD image]] |
| **Dynamic range** | ratio of the largest to the smallest measurable signal, physical or numerical | $10^{4}$ to $10^{5}$ | choice of exposure time | [[CCD gain as the match between full well and analogue to digital saturation]] |
| **Readout gain** | electrons per ADU | 1 to 2 $e^-$/ADU | every error calculation | [[Janesick Photon Transfer Method for Gain and Readout Noise]], [[Poisson error of a CCD count, converting ADU to electrons before taking the square root]] |
| **Readout time** | time to read the whole chip | under a second to a minute | cadence, duty cycle | [[CCD readout time, duty cycle and planning exposures at the telescope]] |

## Dark current in the words of the lecture
The silicon atoms of the crystal vibrate because the device is not at absolute zero. The warmer the CCD, the more often this thermal energy frees an electron. That electron is collected by the pixel and **cannot be told apart** from a photoelectron. An image taken with no light still has counts, and they grow about linearly with the exposure time,

$$N_{\rm dark} = D(T)\,t_{\rm exp}, \qquad D(T) \propto T^{3/2}\exp\!\left(-\frac{E_g}{2 k_B T}\right), \qquad \sigma_{\rm dark} = \sqrt{N_{\rm dark}}.$$

The mean is subtracted. Its Poisson noise stays.

## Linearity in the words of the lecture
One photon gives one electron (times the QE) only in a limited range. At very low flux the pixel may fail to deliver the electron, at very high flux electrons are lost. Photographic plates and the first CCDs were linear over a very narrow range of brightness, which was a major problem. Modern CCDs are linear almost up to the full well and the small residual is easy to correct.

## Putting it together

$$N_\gamma = \frac{g\,(N_{\rm ADU} - \text{bias}) - D\,t_{\rm exp}}{\mathrm{QE}(\lambda)}, \qquad \sigma_{e}^{2} = N_{\star} + n_{\rm pix}\left(N_{\rm sky} + N_{\rm dark} + \sigma_{\rm RON}^{2}\right)$$

The first relation ties the number in the image to the photons from the star, the second is the error budget of [[The CCD equation]].

## Two uses
1. **Reducing data**. Gain, read noise and saturation level are inputs of the photometry software.
2. **Planning observations**. Exposure time, saturation and readout time decide what can be observed and how.

---

## Wikipedia definitions

- **Quantum efficiency**. A measure of the electrical response of a photodetector to light, also called the incident photon to converted electron ratio. ([Wikipedia](https://en.wikipedia.org/wiki/Quantum_efficiency))
- **Dark current**. The small current that flows through a photosensitive device even when no photons enter it, from charges generated thermally in the detector. ([Wikipedia](https://en.wikipedia.org/wiki/Dark_current_(physics)))
- **Bias frame**. An image taken with no exposure time, which contains only the signal added by the readout electronics. ([Wikipedia](https://en.wikipedia.org/wiki/Bias_frame))
- **Band gap**. The energy range in a solid where no electronic states exist, the energy needed to promote an electron from the valence to the conduction band. ([Wikipedia](https://en.wikipedia.org/wiki/Band_gap))
- **Dynamic range**. The ratio between the largest and smallest measurable values of a quantity. ([Wikipedia](https://en.wikipedia.org/wiki/Dynamic_range))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Quantum efficiency against wavelength for the WFPC2 CCDs of the Hubble Space Telescope|600](https://commons.wikimedia.org/wiki/Special:FilePath/Quantum_efficiency_graph_for_WFPC2-en.svg?width=700)
*Quantum efficiency against wavelength for the WFPC2 CCDs of the Hubble Space Telescope* ([Commons file page](https://commons.wikimedia.org/wiki/File:Quantum_efficiency_graph_for_WFPC2-en.svg))

![A dark frame|600](https://commons.wikimedia.org/wiki/Special:FilePath/Dark_Frame.jpg?width=700)
*A dark frame* ([Commons file page](https://commons.wikimedia.org/wiki/File:Dark_Frame.jpg))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-07 Astrophysics Laboratory 2, Prof. Piotto
- **Prof source**: lecture_08_10_2025.pdf and lecture_13_10_2026.pdf, slides 3 to 12
- [[Charge-Coupled Device]]
- [[CCD basics]]
- [[CCD noise sources]]
- [[CCD calibration steps]]
- [[Bias Frame and Electronic Offset]]
- [[The CCD equation]]
- [[Photometric precision for an 84 ppm Earth transit, isolated versus crowded stars]]
- [[Full frame CCD, frame transfer CCD and CMOS readout architectures compared]]
- [[CCDs are colour blind, filters above the focal plane, the Bayer mask and unfiltered transit surveys]]
- [[Charge transfer trails and saturation bleeding, how to tell them apart in a CCD image]]
- [[Persistence in near-infrared detectors, latent images after a bright star]]
- [[Physical and numerical saturation levels as inputs of the photometry software]]
- [[Poisson error of a CCD count, converting ADU to electrons before taking the square root]]
- [[Measuring the readout noise from the scatter of a bias frame]]
- [[Flat field as a relative efficiency map normalised to one, and why it needs the same filter]]
- [[Calibration flow of a raw CCD frame, dark and bias subtraction, normalised flat and the error of the master frames]]
- **Verify**: the typical values column mixes the lecture (QE, full well, gain, cosmetics) with standard values (read noise, CTE, dynamic range, spectral range). The slide table itself is not in the vault yet, compare when the slides are released.
