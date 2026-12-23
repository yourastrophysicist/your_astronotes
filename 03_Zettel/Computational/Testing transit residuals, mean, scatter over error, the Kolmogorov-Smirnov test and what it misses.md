---
title: "Testing transit residuals, mean, scatter over error, the Kolmogorov-Smirnov test and what it misses"
type: zettel
created: 2026-12-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - computational
  - statistics
  - residuals
  - kolmogorov-smirnov
  - wasp-12
---

# Testing transit residuals, mean, scatter over error, the Kolmogorov-Smirnov test and what it misses

> *A good fit is a statement on the residuals with numbers. Give the mean with its error, the scatter over the error bar, and a test of the shape.*

---

## The three numbers
1. **Mean.** It should be zero within $\sigma/\sqrt N$. Asiago gives $16\pm57$ ppm. TESS gives $-45\pm17$ ppm, $2.6\sigma$ from zero.
2. **Scatter over error.** The ratio should be 1. A value above 1 means that the errors are too small or the model is incomplete.
3. **Shape.** The Kolmogorov-Smirnov statistic $D$ is the largest distance between the cumulative distribution of $r_n/\sigma_n$ and that of a unit Gaussian. The probability is the chance of a distance at least this large if the residuals were Gaussian.

| | Asiago | TESS |
| :--- | :---: | :---: |
| residual scatter [ppm] | 2840 | 2163 |
| over formal error | 2.28 | 1.10 |
| over total error with jitter | 1.05 | 1.00 |
| KS probability, formal errors | $2\times10^{-58}$ | $7\times10^{-11}$ |
| KS probability, with jitter | 0.17 ($D = 0.022$) | 0.012 |

## How to read them
- The formal errors of Asiago are rejected beyond doubt. The jitter is needed.
- A probability of 0.17 does not prove that the residuals are Gaussian. It says that this test finds no contradiction.
- The low TESS value has a cause. The model has no phase curve and no occultation, see [[Occultation of WASP-12 b found in the TESS fit residuals]].

## What the test misses
- **Outliers.** $D$ is most sensitive near the median, where the cumulative function is steep. Six Asiago points lie beyond $5\sigma$ out of 2509, and they move the cumulative curve by only $6/2509 = 0.0024$. We test them by removing them ($k$ changes by $0.2\sigma$, the mid-time by 0.9 s).
- **Correlation.** The test ignores the order of the points. Shuffled residuals give the same $D$. Red noise needs the test in [[Red noise factor beta from binned residuals, and the corrected error of a mid-transit time]].
- **Fitted errors.** The jitter was estimated from the same residuals, so the tabulated probability is only approximate and tends to be too large (the Lilliefors problem).

---

## Figures

![report taste fit](../../assets/images/report_taste_fit.png)
*Asiago transit with the joint model, and the residuals in the lower panel* (our own report figure, `Astrolab/5_report/figures/`).

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Used in**: WASP-12 b Report Companion, every section and every choice explained, section 6
- [[Red noise factor beta from binned residuals, and the corrected error of a mid-transit time]]
- [[Photometric jitter term as excess noise]]
- [[Likelihood Function for Photometric Time Series]]
- [[Poisson distribution and its normal limit, and the course rule on the normal distribution]]
- [[Astrophysics Lab 2 Report Specifications and AA Format]]
