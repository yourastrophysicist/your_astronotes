---
title: "Measuring the readout noise from the scatter of a bias frame"
type: zettel
created: 2026-10-13
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - CCD
  - bias
  - readout-noise
  - calibration
---

# Measuring the readout noise from the scatter of a bias frame

> *A zero second exposure contains no photoelectrons and no thermal electrons, so its mean is the offset added by the electronics and its scatter is the readout noise.*

---

## What a bias frame is
- The reading system adds a **constant number** to every pixel, so that the noise never produces negative values. This constant is the bias.
- It is measured with the shutter closed and an exposure time of **zero seconds**. The CCD is only read. There is no time for photons and no time for dark current.
- The expected signal is zero. If the image shows 200, the bias is 200 ADU.

## Two results from one image
The pixels are not all exactly 200, because every pixel went through the reading circuit and took its error.

| quantity | how to get it | unit |
| :--- | :--- | :--- |
| bias level | mean (or median) of the frame | ADU |
| readout noise | standard deviation of the frame, `np.std(bias_frame)` | ADU |

$$\bar B = \frac{1}{N_{\rm pix}}\sum_{i} B_i, \qquad \sigma_{\rm RON}[\mathrm{ADU}] = \sqrt{\frac{1}{N_{\rm pix}}\sum_i (B_i - \bar B)^2}, \qquad \sigma_{\rm RON}[e^-] = g\,\sigma_{\rm RON}[\mathrm{ADU}].$$

- The bias **does not follow Poisson statistics**. Its only error is the readout noise, which is close to Gaussian.
- The readout noise is in every image that is read, science frames and flats included. Subtracting the bias removes the offset, not the noise.

## A cleaner estimate
If the bias has structure across the chip (a gradient, a pattern in the columns), the standard deviation of one frame is larger than the true noise. The difference of two bias frames removes the fixed structure,

$$\sigma_{\rm RON}[\mathrm{ADU}] = \frac{\sigma(B_1 - B_2)}{\sqrt{2}}.$$

## Master bias
The mean of $N$ bias frames has a smaller error on each pixel,

$$\sigma_{\rm master\ bias} = \frac{\sigma_{\rm RON}}{\sqrt{N}}, \qquad N = 30 \ \Rightarrow\ \sigma_{\rm master\ bias} = 0.18\,\sigma_{\rm RON}.$$

## When it matters
- For bright sources the photon noise dominates and the readout noise is almost irrelevant.
- For **faint sources** the readout noise becomes one of the main errors, since it is paid once for every pixel in the aperture, $\sigma^{2} = N_\star + n_{\rm pix}\,\sigma_{\rm RON}^{2}$.

---

## Wikipedia definitions

- **Bias frame**. An image taken with zero exposure time that records the offset level of the detector electronics. ([Wikipedia](https://en.wikipedia.org/wiki/Bias_frame))
- **Standard deviation**. A measure of the spread of a set of values around their mean. ([Wikipedia](https://en.wikipedia.org/wiki/Standard_deviation))
- **Normal distribution**. A continuous probability distribution, symmetric around its mean, fixed by mean and variance. ([Wikipedia](https://en.wikipedia.org/wiki/Normal_distribution))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![Gaussian distributions, the histogram of a bias frame has this shape with a width equal to the readout noise|600](https://commons.wikimedia.org/wiki/Special:FilePath/Normal_Distribution_PDF.svg?width=700)
*Gaussian distributions, the histogram of a bias frame has this shape with a width equal to the readout noise* ([Commons file page](https://commons.wikimedia.org/wiki/File:Normal_Distribution_PDF.svg))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Slides**: lecture_13_10_2026.pdf, slides 11 to 12
- **Source lecture note**: 2026-10-13 Astrophysics Laboratory 2, Prof. Piotto
- [[Bias Frame and Electronic Offset]]
- [[CCD Readout Noise and Output Amplifier]]
- [[Janesick Photon Transfer Method for Gain and Readout Noise]]
- [[Laboratory Exercise - Bias Frame Calibration and RON Measurement]]
- [[Poisson error of a CCD count, converting ADU to electrons before taking the square root]]
- [[Flat field as a relative efficiency map normalised to one, and why it needs the same filter]]
- In Python on our frames (21 October), [[Master bias as the median of the bias stack, and its error RON over root N]] and [[Three estimates of the error of a master bias, header RON, pixel by pixel scatter and the scatter of the frame]]. Our 30 frames give 7.20 e pixel by pixel against 7.60 e in the header.
- **Verify**: the value 200 ADU is the example of the lecture, not the Asiago camera. The two frame difference is a standard addition and was not in the lecture. This year's slide 18 (same as last year) writes $\sigma_{\rm master\ bias} = \sqrt{(\mathrm{RON}\cdot\mathrm{GAIN})^{2}/30}$, which is the same formula with the noise first converted to electrons.
