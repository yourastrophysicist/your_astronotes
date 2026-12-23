---
title: "Checking a light curve filter, transit mask margin, scatter next to the transit and the median error as the overfitting test"
type: zettel
created: 2026-11-30
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - tess
  - detrending
  - wotan
---

# Checking a light curve filter, transit mask margin, scatter next to the transit and the median error as the overfitting test

> *Mask the transit with a small margin, measure the scatter only next to the transit, and compare it with the median photometric error: much lower scatter means the filter is fitting noise.*

---

## 1. Mask the transit before filtering

Without a mask, a biweight filter with a short window absorbs part of the transit, and the flattened transit almost disappears. With the in-transit points excluded, the same filter works even with a window much shorter than the suggested value.

- Ephemeris from the ExoFOP **TOI** table (Period, Epoch as $T_c$, duration in hours converted to days). An older ground-based ephemeris propagated to the TESS epoch can shift the predicted transit.
- Mask width = transit duration enlarged by **at least 10 %**, chosen by looking at the phase-folded plot:

$$T_{\text{window}} = 1.10\, T_{14}$$

```python
from wotan import transit_mask, flatten
mask = transit_mask(time=time, period=Period, duration=1.10*Transit_duration, T0=Transit_time)  # True = in transit
flux_flat, trend = flatten(time, sap_flux, method='biweight', window_length=0.5,
                           break_tolerance=0.5, return_trend=True, mask=mask)
```

The 2025 notebook enlarged the window to twice the duration. The 2026 notebook uses 10 %.

## 2. Where to measure the scatter

The filter has most trouble just outside a transit, so the standard deviation is computed only there: within one transit duration of mid-transit, with the in-transit points removed.

$$\text{selection} = \left(\lvert t_{\text{fold}} \rvert < T_{14}\right) \wedge \lnot\,\text{mask}$$

```python
std_selection = (np.abs(phase_folded_time) < Transit_duration) & (~mask)
```

The 2025 notebook used all out-of-transit points (`~mask`). That hides the effect of the mask, because the mask helps exactly next to the transit.

## 3. The overfitting test

If the filter has removed the red noise, only white noise is left, and the scatter of the flattened curve should be **comparable to the median error**

$$\sigma_{\text{flat}} \approx \operatorname{median}\left(\frac{\sigma_{F,i}}{F_{\text{trend},i}}\right)$$

- $\sigma_{\text{flat}} \ll$ median error: the trend follows the stochastic noise, overfitting.
- $\sigma_{\text{flat}} \gg$ median error: residual stellar or instrumental signal.

Statistics are not enough. A window that passes the test can still distort the transit centre, so always look at single transits and at the whole light curve.

## 4. Numbers in the course example (GJ 3470 b, TESS sector 44, SAP)

$T_c = 2459500.53574$ BJD_TDB, $P = 3.3367$ d, $T_{14} = 1.858$ h, 310 points in the selection.

| Filter (biweight) | STD next to transit |
|---|---|
| 0.10 d, no mask | 0.001421 |
| 0.10 d, mask | 0.001187 (19.71 % better) |
| 0.5 / 1.0 / 1.5 d, mask, SAP | 0.001201 / 0.001210 / 0.001220 |
| 0.5 / 1.0 / 1.5 d, mask, PDCSAP | 0.001167 / 0.001170 / 0.001171 |
| median error | 0.001215 (SAP), 0.001217 (PDCSAP) |

The 0.10 d masked filter sits slightly below the error and still mismodels the transit centre. The longer windows give similar scatter, and from 0.5 d up the in-transit flux is modelled well. Prof's advice for biweight: window at least 0.5 d. Too short spoils the transit centre, too long misses stellar or instrumental signals, so compare the models over the whole light curve.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Prof source**: lecture03_TESS_lightcurve_filtering.pdf (2026 version, 26 Nov 2026), cells 4 to 23
- **Source lecture note**: 2026-11-25 Astrophysics Laboratory 2
- [[Light curve detrending glitches, window size overfitting, border effects and median granularity]]
- [[Detrending TESS light curves with wotan, biweight against Huber spline and the window_length parameter]]
- [[Running Median and Biweight Light Curve Filters]]
- [[Laboratory Exercise - TESS Target Pixel Extraction and Filtering]]
