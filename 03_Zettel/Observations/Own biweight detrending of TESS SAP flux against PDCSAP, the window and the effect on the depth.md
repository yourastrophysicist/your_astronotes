---
title: "Own biweight detrending of TESS SAP flux against PDCSAP, the window and the effect on the depth"
type: zettel
created: 2026-12-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - observations
  - tess
  - detrending
  - photometry
  - wasp-12
---

# Own biweight detrending of TESS SAP flux against PDCSAP, the window and the effect on the depth

> *PDCSAP arrives cleaned by a pipeline. SAP with our own filter keeps every step in our hands, and then the difference must be measured.*

---

## What we did
1. SAP flux of Sector 20, cadence 2 min. Keep finite flux and zero quality flag, 16 551 of 18 954 cadences.
2. Mask 10% more than the transit duration around each predicted mid-time.
3. `wotan` biweight in a time window of 1.5 d, twelve transit durations.
4. Divide the flux by the trend.

Out-of-transit scatter 2172 ppm, mean formal error 1958 ppm.

## Why each choice
- **Biweight.** Points far from the local centre get zero weight, so outliers do not pull the trend. The time-based window handles the gap in the middle of the sector.
- **Mask.** A filter that sees the transit follows it and fills it in. Without the mask the depth shrinks.
- **1.5 d.** Much longer than the transit (3 h) and longer than the orbit (1.09 d), so the filter cannot follow a single event. It is still short enough for the 1.5% drift over the sector.

## Tests

| Change | Effect on $k$ |
| :--- | :--- |
| window from 1 to 3 d | at most $1.2\times10^{-4}$, half the statistical error of the test |
| PDCSAP instead of SAP | $+4.4\times10^{-4}$ |
| crowding correction applied to SAP, joint fit | $+5.7\times10^{-4}$ |

PDCSAP is deeper because it already removes the light of neighbouring stars.

## What Wong et al. do instead
They use PDCSAP, short segments and a polynomial whose order is set by the BIC, because they want the phase curve, and PDCSAP has less correlated noise. A 1.5 d filter would distort a signal with a period of 1.09 d. For a transit fit the loss does not matter.

---

## Figures

![report tess sector](../../assets/images/report_tess_sector.png)
*SAP flux of Sector 20 with the biweight trend, and the flattened light curve with the model* (our own report figure, `Astrolab/5_report/figures/`).

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Used in**: WASP-12 b Report Companion, every section and every choice explained, section 4
- **Paper**: [[Wong_2022_TESS_Revisits_WASP-12]]
- [[TESS SAP vs PDCSAP Flux and Cotrending Basis Vectors]]
- [[Detrending TESS light curves with wotan, biweight against Huber spline and the window_length parameter]]
- [[Checking a light curve filter, transit mask margin, scatter next to the transit and the median error as the overfitting test]]
- [[Light curve detrending glitches, window size overfitting, border effects and median granularity]]
- [[Third light in a transit, CROWDSAP and the M-dwarf pair of WASP-12]]
