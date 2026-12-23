---
layout: "default"
title: "Running Median and Biweight Light Curve Filters"
---
# Running Median and Biweight Light Curve Filters

Detrending algorithms flatten out-of-transit stellar variability and residual instrumental trends.

## 1. Cadence-Based Against Time-Window Running Median

A **cadence-based** filter averages or takes the median over $N$ consecutive array indices (for example 51 points) regardless of their timestamps. Across a data gap, the window mixes points from disconnected segments of the light curve and distorts the baseline.

A **time-window** filter selects all points within a physical time duration $\Delta T$ around each timestamp $t_i$,

$$y_{\text{smooth}}(t_i) = \text{median}\left( \{ y_k \mid \lvert t_k - t_i\rvert \le \frac{\Delta T}{2} \} \right)$$

- Time-windowing prevents mixing data across gaps, although near a gap edge fewer points remain inside the half-window.
- Breakdown point of the median is $50\%$ (tolerable corruption fraction before failure).
- Essential practice is to mask all in-transit points before computing the baseline. Even a large time-windowed median is pulled downward by sharp transit dips if unmasked, producing a step in the baseline, underestimating the transit depth $\delta$, and biasing the inferred planet radius $R_p$ small.

## 2. Two-Axis Selection and Tukey Biweight Location Estimator

To avoid transit and flare contamination, selection is applied on both axes, horizontally via a symmetric temporal window ($\pm \Delta T / 2$ around $t_i$) and vertically via outlier rejection (such as sigma clipping) or smooth flux-distance weighting.

The Tukey biweight estimator provides a smoother, more efficient robust estimate than the simple median by weighting data points according to their distance from the local centre $M$:

$$u_i = \frac{y_i - M}{c \cdot \text{MAD}}$$

Weights:

$$w(u_i) = (1 - u_i^2)^2 \quad \text{if } \lvert u_i\rvert \le 1, \quad w(u_i) = 0 \quad \text{if } \lvert u_i\rvert > 1$$

Biweight location:

$$Y_{\text{biweight}} = M + \frac{\sum (y_i - M) (1 - u_i^2)^2}{\sum (1 - u_i^2)^2}$$

Typically with tuning constant $c = 6.0$ or $c = 9.0$.

## Related Notes
- [[Malavolta 10 - Light Curve Filtering and Detrending Techniques]]
- [[Savitzky-Golay Filtering for Stellar Time Series]]



## Vault Connections

- **Prof source**: Filtering methods.pdf, pp. 3 to 4 and lecture03_TESS_filtering.pdf
- **Source lecture note**: 2026-11-25 Astrophysics Laboratory 2, Prof. Malavolta
- [[Light curve detrending glitches, window size overfitting, border effects and median granularity]]
- [[Detrending TESS light curves with wotan, biweight against Huber spline and the window_length parameter]]

## Linked References

- [[Laboratory Exercise - TESS Target Pixel Extraction and Filtering]]
- [[Savitzky-Golay Filtering for Stellar Time Series]]
- [[Astrophysics_Laboratory_2_MOC]]


