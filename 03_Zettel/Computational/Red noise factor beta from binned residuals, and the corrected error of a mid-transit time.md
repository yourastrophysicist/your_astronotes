---
title: "Red noise factor beta from binned residuals, and the corrected error of a mid-transit time"
type: zettel
created: 2026-12-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - computational
  - statistics
  - red-noise
  - transit-timing
  - wasp-12
---

# Red noise factor beta from binned residuals, and the corrected error of a mid-transit time

> *Average the residuals in bins. White noise falls with the square root of the number of points. If it falls more slowly, the error bars on slow quantities are too small.*

---

## Definition
Bin the residuals in groups of $n$ points, with $m$ bins. For white noise of scatter $\sigma_1$ the scatter of the bin means is

$$\sigma_n^{\rm white} = \frac{\sigma_1}{\sqrt n}\sqrt{\frac{m}{m-1}}, \qquad \beta(n) = \frac{\sigma_n^{\rm measured}}{\sigma_n^{\rm white}} .$$

$\beta = 1$ is white noise. With a correlated part, $\sigma_n^2 = \sigma_w^2/n + \sigma_r^2$, $\beta$ grows with $n$.

## Which bin size
The one of the feature that carries the information. A mid-transit time comes from ingress and egress, about 24 min long, so we average $\beta$ over bins of 10 to 30 min.

| | $\beta$ |
| :--- | :---: |
| Asiago, 10 to 30 min | 1.46 |
| TESS, 10 min | 1.08 |
| TESS, 30 min | 1.23 |
| TESS, 120 min | 1.68 |

Leonardi et al. (2024) call 1.5 to 2 normal for good ground-based photometry. Wong et al. (2022) find 1.01 to 1.23 in the four TESS sectors.

## What we do with it
We multiply the error of the Asiago mid-transit time by 1.46, which gives $\pm0.00026$ d (22 s). The parameters of the joint fit in the table are not inflated. That is a limit to admit if asked, and the parameters most exposed are the ones that depend on ingress and egress.

## Jitter and beta do different jobs
Jitter raises the error of every point equally and keeps them independent. It repairs the size of the noise. Beta measures how much the noise remembers. A light curve can need both, and ours does.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Used in**: WASP-12 b Report Companion, every section and every choice explained, section 6
- **Paper**: [[Leonardi_2024_TASTE_V_WASP-12b_Orbital_Decay]]
- **Paper**: [[Wong_2022_TESS_Revisits_WASP-12]]
- [[Testing transit residuals, mean, scatter over error, the Kolmogorov-Smirnov test and what it misses]]
- [[Red noise and detrending in transit photometry, Pont 2006 and Kepler-11]]
- [[Gaussian Process Regression in Light Curve Detrending]]
- [[Same night, two pipelines, our Asiago mid-transit time against TASTE V]]
