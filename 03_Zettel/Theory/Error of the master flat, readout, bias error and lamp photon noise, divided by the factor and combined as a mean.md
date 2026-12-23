---
title: "Error of the master flat, readout, bias error and lamp photon noise, divided by the factor and combined as a mean"
type: zettel
created: 2026-11-06
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - flat-field
  - error-propagation
  - calibration
---

# Error of the master flat, readout, bias error and lamp photon noise, divided by the factor and combined as a mean

> *Three terms in quadrature for each frame, divided by the factor of that frame, then combined as if the median were a mean.*

---

## Error of one debiased flat
For a bias had only the readout noise. A flat has three contributors, with dark current neglected for short exposures,

$$\sigma_{D_i}^2 = \sigma_{\rm RON}^2 + \sigma_B^2 + D_i, \qquad D_i = g\,F_i^{\rm ADU} - B .$$

- Only sums and differences are involved, so the terms add in quadrature.
- Photons arrive at a constant mean rate and independently of each other, so they are Poissonian and the variance equals the number of photoelectrons. It is taken on the **debiased** frame $D_i$, because the bias does not contribute to photon noise.
```python
photon_noise = np.sqrt(np.abs(stack))      # abs avoids the warning from the negative overscan
stack_error = np.sqrt(readout_noise**2 + bias_std**2 + photon_noise**2)
```

## After normalisation
The factor $n_i$ is treated as errorless, so the error is divided by the same number,

$$\sigma_{f_i} = \frac{\sigma_{D_i}}{n_i}, \qquad \texttt{(stack\_error.T / normalization\_factors).T}$$

## Combining the frames
The median has no analytic form. Approximate it with the mean,

$$\bar f = \frac{1}{N}\sum_{i=1}^{N} f_i, \qquad \frac{\partial \bar f}{\partial f_i} = \frac{1}{N} \;\Rightarrow\; \sigma_{\bar f}^2 = \sum_{i=1}^{N}\frac{\sigma_{f_i}^2}{N^2}, \qquad \sigma_{\bar f} = \frac{1}{N}\sqrt{\sum_{i=1}^{N}\sigma_{f_i}^2}$$

(the derivation the notebook leaves to the reader, from [[Propagation of independent Gaussian errors, the sum of squared partial derivatives]]).
```python
median_normalized_flat_errors = np.sqrt(np.sum(stack_normalized_error**2, axis=0)) / n_images
```
The notebook marks a fix of 3 November 2025, the square root of the sum was missing. A version without `np.sqrt` gives a variance divided by $N$, wrong in value and in units.

## The assumption
Replacing the median by the mean is a strong assumption made for this case. In general one must check that the noise is white. The median of Gaussian data is noisier than the mean by about $\sqrt{\pi/2} \simeq 1.25$, so this error is a slight underestimate.

## Order of magnitude
With the notebook values ($\sigma_{\rm RON} = 7.4$ e, $\sigma_B = 1.3$ e, $D \simeq 56\,700$ e, $N = 30$), photon noise dominates, $\sigma_{D} \simeq 238$ e, $\sigma_{f_i} \simeq 0.42\%$ and $\sigma_{\bar f} \simeq 0.077\%$ per pixel (my arithmetic). It matches the 0.1% estimate of Prof. Piotto.

## In our WASP-12 b report

From 30 debiased Asiago flats normalised by the median of the central $50\times 50$ pixel box, the master flat inside columns 14 to 524 spans $f \in [0.858, 1.027]$ with a median relative uncertainty of $0.058\%$, negligible next to single-exposure photon noise. See WASP-12 b Report Companion, every section and every choice explained.

## Trap
Forgetting the square root. Taking photon noise on the raw flat with the bias still in. Forgetting to divide the error by the factor.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source notebook**: lecture02_flat_analysis.pdf, pp. 12 to 13 (Prof. Malavolta)
- [[Malavolta 02 - Flat Field Analysis and Sensitivity Mapping]]
- [[Propagation of independent Gaussian errors, the sum of squared partial derivatives]]
- [[Master bias as the median of the bias stack, and its error RON over root N]]
- [[Error of a calibrated science frame, readout, photon noise on the debiased frame and the master calibrations]]
- [[Flat field as a relative efficiency map normalised to one, and why it needs the same filter]]
- [[Broadcasting a per-frame factor over a 3D stack with the transpose, checked against machine epsilon]]
- **Verify**: the notebook takes `readout_noise = 7.4` e as the "STD single frame" and `bias_std = 1.3` e as the "median STD of each pixel", while lecture01 printed 7.75 e and 1.37 e. Use the values of our own bias notebook.