---
title: "Light curve detrending glitches, window size overfitting, border effects and median granularity"
type: zettel
created: 2026-11-25
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - tess
  - detrending
---

# Light curve detrending glitches, window size overfitting, border effects and median granularity

> *A detrending filter fails quietly when its window is too narrow, hits an edge, crosses a gap, or steps coarsely with a pure median.*

---

## Window size overfitting and underfitting

In sliding-window detrending, the window width $\Delta T$ controls the timescale separation between slow stellar variability and the transit dip.

- **Window too small** (for example $\Delta T = 0.1\ \mathrm{d}$). The baseline model tracks short-timescale random fluctuations caused by photometric noise. This overfitting artificially lowers the out-of-transit residual scatter ($\chi^2$ or RMS) while deforming or absorbing real transit structure.
- **Window too large**. The baseline fails to follow genuine stellar rotation or instrumental curvature, leaving correlated trends in the flattened light curve.

Reasonable window lengths depend on the transit duration and the stellar variability timescale, and must be checked visually over both the full light curve and individual transits, not by out-of-transit RMS alone.

In the 2026 course notebook (GJ 3470 b) a masked 0.10 d biweight still mismodels the transit centre while its scatter is already slightly below the median error; prof advises at least 0.5 d for biweight. The test itself, scatter next to the transit against the median error, is in [[Checking a light curve filter, transit mask margin, scatter next to the transit and the median error as the overfitting test]].

## Border effects at edges and gaps

A symmetric time window of width $\Delta T$ centred on $t_i$ selects points satisfying $\lvert t_k - t_i \rvert \le \Delta T / 2$. Near the start or end of a time series, or next to a data gap, one side of the window is empty, so only half of the baseline interval contains data.

With fewer reference points, a transit occurring close to the edge or gap pulls the local baseline down and can be mistaken for a smooth stellar trend. Transits without sufficient out-of-transit baseline before ingress or after egress should be discarded from the analysis.

## Gaps and median granularity

- **Gap bridging**. Cadence-based filters and unsplit splines interpolate across spacecraft data gaps using points from disconnected observing blocks, creating artefacts near gap edges.
- **Median granularity**. When a window contains relatively few points, a simple unweighted median jumps in discrete steps between adjacent data values, whereas a smoothly weighted estimator such as Tukey's biweight varies continuously across the light curve.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-11-25 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: Filtering methods.pdf, pp. 9 to 10 and lecture03_TESS_lightcurve_filtering.pdf (2026)
- [[Checking a light curve filter, transit mask margin, scatter next to the transit and the median error as the overfitting test]]
- [[Running Median and Biweight Light Curve Filters]]
- [[Savitzky-Golay Filtering for Stellar Time Series]]
- [[Detrending TESS light curves with wotan, biweight against Huber spline and the window_length parameter]]
