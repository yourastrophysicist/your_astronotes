---
title: "Calibration flow of a raw CCD frame, dark and bias subtraction, normalised flat and the error of the master frames"
type: zettel
created: 2026-10-13
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - CCD
  - calibration
  - error-propagation
  - flat-field
  - bias
---

# Calibration flow of a raw CCD frame, dark and bias subtraction, normalised flat and the error of the master frames

> *The raw frame is not ready for photometry. An offset and a thermal signal are subtracted, a sensitivity map is divided out, and every one of these frames brings its own error into the final pixel.*

---

## The frames
| frame | exposure | what it contains |
| :--- | :--- | :--- |
| science (raw) | $t_{\rm exp}$, shutter open | stars and sky, thermal electrons, bias |
| dark | $t_{\rm exp}$, shutter closed | thermal electrons, bias |
| bias | 0 s, shutter closed | bias only |
| flat | uniform light, same filter | pixel response, bias |

## The flow as told in the lecture
1. **Science minus dark.** The dark is taken in the same way as the science frame, so it holds the thermal electrons and the bias together. One subtraction removes both.
2. **Flat minus bias.** The bias is an artificial number and has nothing to do with the response of the pixels.
3. **Normalise the flat to one.** Divide by its mean after the bias subtraction. If the mean is 60 000, divide by 60 000. In this way the division does not change the real number of photons of the science image.
4. **Divide.**

   $$S_i^{\rm corr} = \frac{S_i - D_i}{f_i}, \qquad f_i = \frac{F_i - B_i}{\langle F - B\rangle}$$

When the dark current is negligible (a detector cooled with liquid nitrogen), $D_i$ is replaced by the master bias. This is the flow on slides 16 and 18 of this year's deck, which have no dark frame at all.

## Why the flat is exposed to high counts
The flat is a true exposure with photon noise. A high level, below saturation, makes its relative error small. With $N_e$ electrons per pixel the relative error is $1/\sqrt{N_e}$.

## Error of each step
General rule for $F(x_1,\dots,x_n)$ with independent errors,

$$\sigma_F^{2} = \sum_{i=1}^{n}\left(\frac{\partial F}{\partial x_i}\,\sigma_i\right)^{2}, \qquad F = x_1 \pm x_2 \Rightarrow \sigma_F^{2} = \sigma_1^{2}+\sigma_2^{2}, \qquad F = \frac{x_1}{x_2} \Rightarrow \frac{\sigma_F^{2}}{F^{2}} = \frac{\sigma_1^{2}}{x_1^{2}}+\frac{\sigma_2^{2}}{x_2^{2}} .$$

Applied to the flow, all in electrons, with $g$ the gain and $N$ frames in each master,

$$\sigma_{\rm mb} = \frac{\sigma_{\rm RON}}{\sqrt{N}}, \qquad \sigma_{\rm flat}^{2} = g\,(F-B) + \sigma_{\rm RON}^{2} + \sigma_{\rm mb}^{2}, \qquad \sigma_{\rm mf} = \frac{\sigma_{\rm flat}}{\sqrt{N}},$$

$$\sigma_{S-B}^{2} = g\,(S-B) + \sigma_{\rm RON}^{2} + \sigma_{\rm mb}^{2}, \qquad \left(\frac{\sigma_{\rm corr}}{S^{\rm corr}}\right)^{2} = \frac{\sigma_{S-B}^{2}}{g^{2}(S-B)^{2}} + \left(\frac{\sigma_{\rm mf}}{g\,(F-B)}\right)^{2}.$$

## Worked example
$\sigma_{\rm RON} = 7\ e^-$, $g = 2\ e^-$/ADU, $N = 30$, flat at 30 000 ADU above the bias.

| quantity | value |
| :--- | :--- |
| master bias | $7/\sqrt{30} = 1.3\ e^-$ |
| single flat | $\sqrt{60\,000 + 49 + 1.6} = 245\ e^-$ |
| master flat | $245/\sqrt{30} = 45\ e^-$, relative $0.075\%$ |
| star pixel at 5000 ADU | $\sqrt{10\,000 + 49 + 1.6} = 100\ e^-$, relative $1.0\%$ |
| corrected pixel | $\sqrt{1.0^{2} + 0.075^{2}}\,\% = 1.003\%$ |

The flat adds almost nothing to one pixel. It matters for bright stars and for the precision of a light curve at the level of one part in a thousand.

---

## Wikipedia definitions

- **Dark-frame subtraction**. A way to reduce the fixed pattern of thermal signal by subtracting an exposure taken with the shutter closed. ([Wikipedia](https://en.wikipedia.org/wiki/Dark-frame_subtraction))
- **Flat-field correction**. A technique that removes the pixel to pixel sensitivity variations and the distortions of the optical path from a digital image. ([Wikipedia](https://en.wikipedia.org/wiki/Flat-field_correction))
- **Propagation of uncertainty**. The effect of the uncertainties of variables on the uncertainty of a function of them. ([Wikipedia](https://en.wikipedia.org/wiki/Propagation_of_uncertainty))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Slides**: lecture_13_10_2026.pdf, slides 15 to 18
- **Source lecture note**: 2026-10-13 Astrophysics Laboratory 2, Prof. Piotto
- [[Science Frame Calibration and Variance Propagation]]
- [[CCD calibration steps]]
- [[Malavolta 03 - Science Frame Correction and Error Propagation]]
- [[Measuring the readout noise from the scatter of a bias frame]]
- [[Flat field as a relative efficiency map normalised to one, and why it needs the same filter]]
- [[Poisson error of a CCD count, converting ADU to electrons before taking the square root]]
- [[CCD Dark Current and Thermal Generation]]
- **Verify**: in the recording the science frame is corrected with the dark, this year's slides 16 and 18 (unchanged from last year) use only the master bias. Still to check which one the Asiago data need. The slide writes $\sigma_{\rm master\ bias} = \sqrt{(\mathrm{RON}\cdot\mathrm{GAIN})^{2}/30}$ with RON in ADU. The same master bias is subtracted from all the flats, so its error does not average down with $N$, a small term that the slide formula ignores. The worked numbers are mine.
