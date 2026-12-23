---
title: "Three estimates of the error of a master bias, header RON, pixel by pixel scatter and the scatter of the frame"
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
  - statistics
---

# Three estimates of the error of a master bias, header RON, pixel by pixel scatter and the scatter of the frame

> *Two methods that should agree are a test of the assumptions. When they disagree, an assumption is failing.*

---

## The three methods
| | method | code | valid when |
| :--- | :--- | :--- | :--- |
| 1 | header readout noise over $\sqrt N$ | `RDNOISE / np.sqrt(N)` | the manufacturer value is right |
| 2 | scatter of each pixel across the frames, over $\sqrt N$, peak of its histogram | `np.std(stack, axis=0) / np.sqrt(N)`, `.flatten()`, `plt.hist(..., bins=30)` | always, it measures the noise directly |
| 3 | standard deviation of the master bias frame itself | `np.std(median_bias[:, 100:400])` | only if the bias level is constant across the frame |

Method 3 mixes noise with structure. With a gradient it gives a value that is too high, and it is the **wrong** one here.

## In the lecture
Method 2 peaked at about 1.4 e, the same as method 1. Method 3 on the full frame came out higher because of the gradient, closer on a narrow column range.

## Our frames (30 WASP-12 bias, gain 2.73)
| method | value |
| :--- | :--- |
| 1, $7.60/\sqrt{30}$ | 1.39 e |
| 2, median pixel scatter 7.20 e over $\sqrt{30}$ | 1.31 e, histogram peak 1.28 to 1.32 e |
| 3, full frame | 23.9 e |
| 3, columns 100 to 400 | 1.80 e |
| extra, $\sigma(B_1 - B_2)/\sqrt2$ | 7.44 e for one frame |

Methods 1 and 2 agree within 6%. Method 3 fails, strongly on the full frame because of the left edge.

## The course notebook (30 GJ 3470 bias, gain 1.91, columns 300 to 350)
The notebook adds a fourth estimate, the scatter of **one** bias frame over $\sqrt N$.

| estimate | code | value |
| :--- | :--- | :--- |
| header RON, one frame | `RDNOISE` | 7.10 e |
| scatter of one frame, selected columns | `np.std(bias00_data[:, 300:350])` | 7.75 e |
| 1, header RON over $\sqrt{30}$ | `RDNOISE / np.sqrt(n)` | 1.30 e |
| 2b, scatter of one frame over $\sqrt{30}$ | `np.std(bias00_data[:, 300:350]) / np.sqrt(n)` | 1.42 e |
| 3, scatter of the master bias, selected columns | `np.std(median_bias[:, 300:350])` | 1.75 e |
| 2, median of the per-pixel errors | `np.median(np.std(stack, axis=0) / np.sqrt(n))` | 1.37 e |

Again the scatter of the master bias is the highest. The notebook plots the histogram of the per-pixel errors with the four values as vertical lines, to guide the choice. The per-pixel map `median_error` is saved as `median_bias_error.p` and used for the science frames, the single value as `median_bias_error_value.p`. Source lecture01_bias_analysis.pdf, pp. 14 to 16.

## Histogram trap
`plt.hist` on a 2D array makes one histogram per column. Flatten first.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-21 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture01_bias_analysis.pdf, pp. 14 to 16
- [[Measuring the readout noise from the scatter of a bias frame]]
- [[Master bias as the median of the bias stack, and its error RON over root N]]
- [[A gradient in the bias frame, and why a constant overscan level cannot replace the master bias]]
- [[Stacking CCD frames in a three dimensional numpy array with np.empty and enumerate]]
