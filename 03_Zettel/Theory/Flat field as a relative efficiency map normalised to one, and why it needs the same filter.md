---
title: "Flat field as a relative efficiency map normalised to one, and why it needs the same filter"
type: zettel
created: 2026-10-13
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - CCD
  - flat-field
  - calibration
  - quantum-efficiency
---

# Flat field as a relative efficiency map normalised to one, and why it needs the same filter

> *Each pixel is its own detector with its own efficiency, and the flat field is the map of those efficiencies relative to the average, valid only for the wavelengths it was taken with.*

---

## The idea
- A single number such as "QE of 90%" is not enough. The quantum efficiency differs from pixel to pixel, and the difference itself changes with wavelength.
- Light the whole CCD with the **same flux**. Every pixel should give the same count. What comes out instead is a structured image, with brighter and darker regions.
- The structure comes from how the device was made. Modern CCDs are thinned to raise their efficiency, and the removal of the surface leaves some pixels thicker and some thinner.

## Normalisation
Subtract the bias $B_i$ from the flat $F_i$ and divide by the mean, so that the average pixel is 1,

$$f_i = \frac{F_i - B_i}{\langle F - B \rangle}, \qquad \langle f \rangle = 1 .$$

| value of $f_i$ | meaning |
| :--- | :--- |
| 1.00 | average pixel |
| 0.95 | turns into electrons 95% of what the average pixel does |
| 1.02 | 2% more responsive than the average |

A value above 1 is not an efficiency above 100%. It is relative to the mean, an arithmetic consequence of forcing the average to 1.

## The correction

$$S_i^{\rm corr} = \frac{S_i - B_i}{f_i}$$

After this division all the stars are on the same level whatever pixel they fell on. That is needed for absolute photometry and for differential photometry, where target and comparison stars sit on different pixels.

## Why the same filter
- $f_i$ depends on wavelength. The flat made with B photons (around 450 nm) is different from the flat made with V photons.
- So an image taken in B is corrected with a flat taken through the B filter, and so on for each band.
- The flat is also taken close in time to the science images, daily on slide 13, to correct the images of the same day.

## Why it is hard to take
- The illumination must really be uniform over the whole detector, with twilight sky or a lit screen in the dome.
- On the way to the focal plane the light meets reflections and other artificial effects, so the illumination that reaches the CCD is not perfectly flat.

## The flat has its own error
A flat is a true exposure, so it has photon noise. Flats are bias subtracted, averaged and then normalised, and the error of the master flat goes into every corrected pixel,

$$\left(\frac{\sigma_{S^{\rm corr}}}{S^{\rm corr}}\right)^{2} = \frac{\sigma_{S-B}^{2}}{(S-B)^{2}} + \frac{\sigma_{f}^{2}}{f^{2}} .$$

With flats of $30\,000\ e^-$ per pixel and 30 frames, $\sigma_f/f = 1/\sqrt{30 \times 30\,000} \approx 0.1\%$.

---

## Wikipedia definitions

- **Flat-field correction**. A technique that removes the pixel to pixel sensitivity variations and the distortions of the optical path from a digital image. ([Wikipedia](https://en.wikipedia.org/wiki/Flat-field_correction))
- **Quantum efficiency**. A measure of the electrical response of a photodetector to light, the ratio of converted electrons to incident photons. ([Wikipedia](https://en.wikipedia.org/wiki/Quantum_efficiency))
- **Back-illuminated sensor**. A sensor thinned and lit from the back side so that more light reaches the photosensitive layer. ([Wikipedia](https://en.wikipedia.org/wiki/Back-illuminated_sensor))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Slides**: lecture_13_10_2026.pdf, slides 13 to 14
- **Source lecture note**: 2026-10-13 Astrophysics Laboratory 2, Prof. Piotto
- [[Flat Field Frame and Pixel Response Non-Uniformity]]
- [[Quantum Efficiency in Astronomical Detectors]]
- [[Science Frame Calibration and Variance Propagation]]
- [[Laboratory Exercise - Flat Field Processing and PRNU Mapping]]
- [[Measuring the readout noise from the scatter of a bias frame]]
- [[CCDs are colour blind, filters above the focal plane, the Bayer mask and unfiltered transit surveys]]
- [[Differential Photometry and Comparison Star Selection]]
- How the course builds it in code, [[Normalisation factor of each flat, the median of a central box with np.median over axis (1,2)]], [[Normalise each flat before the median, a lamp that varies more than photon noise allows]], [[Error of the master flat, readout, bias error and lamp photon noise, divided by the factor and combined as a mean]], [[Dome flats and sky flats, high counts below the non-linear regime]].
- In the course notebook the reference is the **median of a central 50 by 50 box** of each frame, not the mean of the whole frame as in the formula above (lecture02_flat_analysis.pdf, p. 7).
- **Verify**: the recording says the flat is taken "during the day", slide 13 says twilight sky (sky flats) or lamps on a screen in the dome. The 0.1% example is mine. The transcript writes "thread feed" and "prep field" for flat field.
