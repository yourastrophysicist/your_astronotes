---
title: "Red noise and detrending in transit photometry, Pont 2006 and Kepler-11"
type: zettel
created: 2026-12-14
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - transit-photometry
  - red-noise
  - detrending
---

# Red noise and detrending in transit photometry, Pont 2006 and Kepler-11

> *Correlated instrumental and astrophysical trends limit transit surveys far more than pure photon noise, so light curves must be detrended before any period search runs.*

---

## White noise versus red noise

In pure uncorrelated (white) photon noise with per-cadence uncertainty $\sigma_w$, averaging $N$ points inside a transit reduces the photometric error as $N^{-1/2}$. Real ground- and space-based light curves also suffer from **correlated (red) noise** (Pont, Zucker & Queloz 2006) caused by pointing jitter, pixel response non-uniformity, thermal drifts, airmass variations, and stellar rotation or granulation.

When binning over $N$ cadences spanning a transit duration ($\sim 3\text{--}13\text{ h}$), the binned variance follows

$$\sigma_N^2 = \frac{\sigma_w^2}{N} + \sigma_r^2,$$

where $\sigma_r$ is the red-noise floor that does not average down over the transit timescale. Neglecting $\sigma_r$ severely overestimates transit signal-to-noise and floods candidate lists with false alarms.

## Detrending before transit search

Before running a transit search algorithm, slow non-planetary trends must be modelled and divided out (**detrending**), flattening the baseline around unity while preserving short transit dips (Perryman 2018, p. 190). On `Kepler-11` (Lissauer et al. 2011a, Fig. 1), detrending removes multi-percent raw instrumental jumps and drifts so that six sets of periodic sub-percent transits become immediately visible around normalized flux $1.000$.

For practical detrending implementations with `wotan` (sliding biweight and Huber spline) and the risk of window overfitting, see [[Detrending TESS light curves with wotan, biweight against Huber spline and the window_length parameter]] and [[Light curve detrending glitches, window size overfitting, border effects and median granularity]].

---

## Figures

![exo 2025-12-02 p24 kepler11 detrending](../../assets/images/exo_2025-12-02_p24_kepler11_detrending.png)
*Raw (top) and detrended (bottom) 30-min cadence Kepler-11 light curve (Lissauer et al. 2011a, via Perryman 2018 Fig. 6.19) showing instrumental trends removed prior to transit search* (lecture_EP_02_12_2025.pdf, p. 24).

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]] and [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-12-14 Exoplanetary Astrophysics, Lecture 21
- **Prof source**: lecture_EP_02_12_2025.pdf, p. 24
- [[Box-fitting Least Squares versus Transit Least Squares, BLS against TLS periodograms]]
- [[Detrending TESS light curves with wotan, biweight against Huber spline and the window_length parameter]]
- [[Light curve detrending glitches, window size overfitting, border effects and median granularity]]
