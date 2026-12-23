---
title: "Master bias as the median of the bias stack, and its error RON over root N"
type: zettel
created: 2026-10-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - CCD
  - bias
  - readout-noise
  - calibration
---

# Master bias as the median of the bias stack, and its error RON over root N

> *Combining N bias frames pixel by pixel shrinks the error of the bias correction by root N. It does not touch the readout noise of the science frames.*

---

## Why combine
One bias frame carries the full readout noise in every pixel (about 7 e on the Asiago CCD). Subtracting it from a science frame would add that error to each pixel.

## The error
With the same $\sigma_{\rm RON}$ on each of $N$ frames, the average rule gives

$$\sigma_{\bar B}^2 = \frac{1}{N^2}\sum_{i=1}^{N}\sigma_{\rm RON}^2 = \frac{\sigma_{\rm RON}^2}{N}, \qquad \sigma_{\bar B} = \frac{\sigma_{\rm RON}}{\sqrt N}.$$

Our frames, $7.60/\sqrt{30} = 1.39$ e.

## Median rather than mean
`np.median(stack, axis=0)`. A bad frame or a cosmic ray in one frame does not pull the median. For Gaussian noise the median is slightly noisier than the mean, about $1.25\,\sigma/\sqrt N$ (standard result, not said in class).

## How many frames
- More frames always help, never to zero. From 30 to 60 frames only gains $\sqrt 2$.
- 30 is the compromise between the error and the time spent taking them. The right number depends on the detector.

## What it does not do
The readout noise of each science and flat frame is paid at every readout. The master bias only reduces the error that the bias correction itself adds.

## In our WASP-12 b report

On the 30 Asiago bias frames (`2013 February 4`, gain $2.73\ \mathrm{e^-\,ADU^{-1}}$, nominal $\sigma_{\mathrm{RON}} = 7.6\ \mathrm{e^-}$), the difference of consecutive pairs divided by $\sqrt{2}$ gives $\sigma_{\mathrm{RON}} = 7.57 \pm 0.10\ \mathrm{e^-}$, and the report assigns $\sigma_B = 7.6 / \sqrt{30} = 1.4\ \mathrm{e^-}$ to the median master bias (an exact median of Gaussian noise has $\sqrt{\pi/2}\sigma/\sqrt{30} \approx 1.74\ \mathrm{e^-}$, a negligible difference inside the quadrature budget). See WASP-12 b Report Companion, every section and every choice explained.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-21 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture01_bias_analysis.pdf, pp. 11 and 14 to 16
- [[Measuring the readout noise from the scatter of a bias frame]]
- [[Propagation of independent Gaussian errors, the sum of squared partial derivatives]]
- [[Stacking CCD frames in a three dimensional numpy array with np.empty and enumerate]]
- [[Three estimates of the error of a master bias, header RON, pixel by pixel scatter and the scatter of the frame]]
- [[Calibration flow of a raw CCD frame, dark and bias subtraction, normalised flat and the error of the master frames]]
- [[Bias Frame and Electronic Offset]]
