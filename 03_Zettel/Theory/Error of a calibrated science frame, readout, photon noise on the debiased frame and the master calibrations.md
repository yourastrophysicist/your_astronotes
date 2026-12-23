---
title: "Error of a calibrated science frame, readout, photon noise on the debiased frame and the master calibrations"
type: zettel
created: 2026-11-02
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - CCD
  - error-propagation
  - calibration
---

# Error of a calibrated science frame, readout, photon noise on the debiased frame and the master calibrations

> *Subtracting the bias adds absolute errors in quadrature, dividing by the flat adds relative errors in quadrature, and the photon term is taken after the bias is gone.*

---

## Debiasing
With the raw frame $S$ in electrons and $D = S - B$,

$$\sigma_D^2 = \sigma_{\rm RON}^2 + D + \sigma_B^2.$$

The photon variance equals the counts. It uses $D$, not $S$, because the bias is an instrumental offset and is not Poissonian.

## Flat division
With $C = D/F$,

$$\sigma_C = C\,\sqrt{\left(\frac{\sigma_D}{D}\right)^2 + \left(\frac{\sigma_F}{F}\right)^2}.$$

## Why the photon term comes before the flat
The error must be computed on the photons actually received by the detector, not on the photons a perfectly manufactured CCD would have recorded. So it uses $D$, after the bias and before the flat (course notebook).

## The order, as the notebook gives it
1. Bias error in quadrature with the readout noise.
2. Photon noise of the debiased frame in quadrature with step 1.
3. Flat division, propagating with the error of step 2 for the debiased frame.

```python
science_debiased = science_data - median_bias          # science_data already times GAIN
science_corrected = science_debiased / median_normalized_flat
science_debiased_errors = np.sqrt(readout_noise**2 + median_bias_error**2 + science_debiased)
science_corrected_errors = science_corrected * np.sqrt(
    (science_debiased_errors / science_debiased)**2
    + (median_normalized_flat_errors / median_normalized_flat)**2)
```
`median_bias_error` here is the per-pixel map from the bias notebook, `readout_noise` and `gain` come from the header of each frame. The error budget is readout, bias, flat, and photon noise of target plus sky. The notebook says to use the same bias error and readout noise as for the flat.

## In practice
Overscan pixels can give $D \le 0$, which raises runtime warnings in the square root and the division. They hold no science and can be ignored.

## In our WASP-12 b report

We apply this exact pixel variance equation across all 2509 Asiago frames ($F = (S - B)/f$, adding the sky annulus median uncertainty in quadrature), leaving cosmic-ray outliers unmasked in the fiducial reduction and verifying sensitivity via $5\sigma$ clipping ($< 0.2\,\sigma$ shift in $k$, $0.9\ \mathrm{s}$ in $T_c$). See WASP-12 b Report Companion, every section and every choice explained.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-11-02 Astrophysics Laboratory 2, Prof. Malavolta
- **Source notebook**: lecture03_science_analysis.pdf, pp. 1 to 4
- [[Error of the master flat, readout, bias error and lamp photon noise, divided by the factor and combined as a mean]]
- [[Poisson distribution and its normal limit, and the course rule on the normal distribution]]
- **Verify**: the flat notebook used a fixed `readout_noise = 7.4` e and a scalar `bias_std = 1.3` e, the science notebook uses the header `RDNOISE` (7.10 e) and the per-pixel bias error map. The two are not quite "the same estimates". Ask or decide in our own notebooks.
- [[Propagation of independent Gaussian errors, the sum of squared partial derivatives]]
- [[Relative errors of a product or a ratio add in quadrature]]
- [[Master bias as the median of the bias stack, and its error RON over root N]]
- [[Calibration flow of a raw CCD frame, dark and bias subtraction, normalised flat and the error of the master frames]]
