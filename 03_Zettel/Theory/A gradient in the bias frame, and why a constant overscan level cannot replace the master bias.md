---
title: "A gradient in the bias frame, and why a constant overscan level cannot replace the master bias"
type: zettel
created: 2026-10-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - CCD
  - bias
  - overscan
  - calibration
---

# A gradient in the bias frame, and why a constant overscan level cannot replace the master bias

> *The overscan gives one bias level. If the bias changes across the chip, one level is wrong, and the full master bias frame has to be subtracted.*

---

## Profiles of the master bias
```python
median_row    = np.average(median_bias, axis=1)   # one value per row
median_column = np.average(median_bias, axis=0)   # one value per column
```
Plot each against its index. Rows and columns are swapped between array and plot, check with `.shape`.

## What the lecture showed
- Along the rows the level is flat, about 0.4 e from first to last row.
- Along the columns it rises by about 4 e from the first column to the last.

## The overscan
- A region of the detector not exposed to light, read together with the image. The mean of its values at the start and end of the rows is sometimes used as the bias level.
- This works only if the bias is the **same everywhere** on the frame.
- With a gradient, a single level over-corrects one side and under-corrects the other. Use the full master bias frame.
- The flat notebook says the same, the overscan can replace the median bias only if there is no variation along the horizontal axis. In the notebook frames the overscan is two low strips at the sides, left out of statistics with `[:, 12:-12]`. See [[Overscan strips, trimming the frames against excluding the edge columns from statistics]].
- In the notebook bias (GJ 3470) the column profile shows the larger variation, which is why it is plotted along x. Source lecture01_bias_analysis.pdf, pp. 12 to 14.

## Our frames (WASP-12, Asiago 2013)
- Rows flat within 1.4 e.
- Columns, the gradient goes the other way. Column 0 at 1051 e, column 1 at 1667 e, then a steep fall over 20 to 30 columns (1309 e at column 5, 1241 e at column 30), then a slow drift from 1239 e (column 50) to 1236.5 e (column 500).
- The left edge needs a decision, cut it or check it, before choosing comparison stars there.

## Why it matters for the error
The gradient also inflates the standard deviation of the master bias frame. See [[Three estimates of the error of a master bias, header RON, pixel by pixel scatter and the scatter of the frame]].

---

## Wikipedia definitions

- **Bias frame**. An image taken with zero exposure time that records the offset level of the detector electronics. ([Wikipedia](https://en.wikipedia.org/wiki/Bias_frame))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-21 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture01_bias_analysis.pdf, pp. 12 to 13
- [[Bias Frame and Electronic Offset]]
- [[Master bias as the median of the bias stack, and its error RON over root N]]
- [[Reading out only a window of the CCD to raise the duty cycle of transit photometry]]
- **Verify**: whether our window contains any overscan columns. The edge columns may be a prescan or the edge of the readout window, not checked against the AFOSC documentation.
