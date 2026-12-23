---
title: "Detrending TESS light curves with wotan, biweight against Huber spline and the window_length parameter"
type: zettel
created: 2026-11-25
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - tess
  - detrending
  - python
---

# Detrending TESS light curves with wotan, biweight against Huber spline and the window_length parameter

> *In wotan every detrending method shares the `window_length` keyword, even when its mathematical meaning changes completely.*

---

## Why `wotan` is used in the course

Although sliding-window detrending is conceptually straightforward, handling real light-curve quirks (flares, gaps, edge effects, outlier weighting) reliably is error-prone. The course uses the `wotan` package (Hippke et al. 2019, AJ 158, 143) via `flatten(...)` and `transit_mask(...)`.

```python
from wotan import flatten, transit_mask

mask = transit_mask(time=time, period=period, duration=2.0 * duration_days, T0=t0)
flat_flux, trend = flatten(
    time,
    flux,
    method='biweight',
    window_length=0.5,
    break_tolerance=0.5,
    return_trend=True,
    mask=mask,
)
```

## Choosing two algorithms for the report and exam

For the Astrophysics Laboratory 2 report and oral defence, two filtering algorithms must be compared.

1. **`biweight` (mandatory baseline)**. Tukey's biweight time-window filter is the reliable default for transit photometry because it resists flares and outliers while remaining smooth across normal cadences.
2. **One additional algorithm from Hippke et al. (2019)**, for example **Huber spline (`hspline`)**, chosen so that you can explain its mathematical mechanism and main parameters from the paper and documentation.

For the exam, you are expected to explain how the two algorithms you selected work and what their parameters control, rather than memorising every method in `wotan`.

## The `window_length` parameter trap

Every `flatten` call uses the same argument name `window_length`, regardless of `method`. Its physical and mathematical definition depends on the algorithm.

- For `method='biweight'`, `window_length` is the full width $\Delta T$ (in units of `time`, days) of the sliding temporal window centred on each cadence.
- For `method='hspline'` (Huber spline), `window_length` sets the spacing between adjacent spline knots in units of `time` (days), not a moving-average window.

Always check the Hippke et al. (2019) paper and the `wotan` documentation for the exact definition of `window_length` and any extra dependencies (such as `scikit-learn` for Huber regression, or the repository version linked in the course setup instructions).

## In our WASP-12 b report

We detrend TESS Sector 20 SAP flux (`16,551 / 18,954` finite zero-flag cadences) using `wotan` `biweight` with a `1.5 d` window ($\approx 12\,T_{14}$) and a `1.1 * T14` transit mask, leaving `2172 ppm` OOT scatter (`1958 ppm` mean formal error); windows from 1 to 3 d move $k$ by $\le 1.2\times 10^{-4}$, whereas `PDCSAP` raises $k$ by $4.4\times 10^{-4}$. See [[Own biweight detrending of TESS SAP flux against PDCSAP, the window and the effect on the depth]] and WASP-12 b Report Companion, every section and every choice explained.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-11-25 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: Filtering methods.pdf, p. 11 and lecture03_TESS_filtering.pdf
- [[Running Median and Biweight Light Curve Filters]]
- [[Light curve detrending glitches, window size overfitting, border effects and median granularity]]
- [[Using scientific code responsibly - documentation, versions and notebook state]]
