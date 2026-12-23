---
layout: "default"
title: "Savitzky-Golay Filtering for Stellar Time Series"
---
# Savitzky-Golay Filtering for Stellar Time Series

The Savitzky-Golay filter smooths time-series data by fitting a local low-degree polynomial via linear least squares across a moving window.

## Mathematical Formulation
For window size $2m + 1$ centered on index $i$, a polynomial of degree $d$ is fitted:

$$p_i(t) = \sum_{k=0}^d a_k (t - t_i)^k$$

The smoothed value is simply the polynomial evaluated at the center:

$$y_{\text{SG}}(t_i) = p_i(t_i) = a_0$$

Because the least-squares normal equations are linear, the fitted value $a_0$ is expressed as a discrete linear convolution with fixed filter coefficients $C_j$:

$$y_{\text{SG}}(t_i) = \sum_{j=-m}^m C_j \, y_{i+j}$$

## Performance Characteristics
- **Advantages**: preserves sharp peak heights, widths, and asymmetric slopes significantly better than moving average filters.
- **Vulnerabilities**: sensitive to non-Gaussian outliers (cosmic rays, flares); exhibits edge oscillations (Runge phenomenon) near data gaps; must be computed with transits masked.

```python
from scipy.signal import savgol_filter

# Window length must be odd; polynomial order typically 2 or 3
smooth_flux = savgol_filter(out_of_transit_flux, window_length=101, polyorder=2)
```

## Related Notes
- [[Malavolta 10 - Light Curve Filtering and Detrending Techniques]]
- [[Running Median and Biweight Light Curve Filters]]



## Vault Connections

- **Prof source**: Filtering methods.pdf, p. 4 and lecture03_TESS_filtering.pdf
- **Lecture note**: 2026-11-25 Astrophysics Laboratory 2, Prof. Malavolta (noted as cadence-based and unsuitable for transit light curves with gaps or sharp dips)

## Linked References

- [[Running Median and Biweight Light Curve Filters]]
- [[Astrophysics_Laboratory_2_MOC]]


