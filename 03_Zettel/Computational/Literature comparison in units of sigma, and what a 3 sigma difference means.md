---
title: "Literature comparison in units of sigma, and what a 3 sigma difference means"
type: zettel
created: 2026-12-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - computational
  - statistics
  - literature-comparison
  - wasp-12
---

# Literature comparison in units of sigma, and what a 3 sigma difference means

> *Divide the difference by the combined error. Below 3 the values are consistent, above 3 something other than chance is at work, and the job is to say what.*

---

## Definition

$$s = \frac{x_2-x_1}{\sqrt{\sigma_1^2+\sigma_2^2}}$$

This is the rule in the report instructions (slide 8), with a limit of $3\sigma$. For asymmetric errors use the one that points towards the other value.

## Our table, $x_1$ from the literature and $x_2$ ours

| | $k$ | $a/R_\star$ | $i$ | $P$ |
| :--- | :---: | :---: | :---: | :---: |
| Collins et al. 2017 | $+0.5$ | $-1.4$ | $-1.7$ | $-7.4$ |
| Wong et al. 2022 | $+3.1$ | $-1.8$ | $-1.8$ | |
| Leonardi et al. 2024 | | | $-0.2$ | |

## The two values beyond 3
- **Period, $7.4\sigma$.** Physical. The two measurements refer to different years and the period changes.
- **Radius ratio with Wong et al., $3.1\sigma$.** Half comes from the limb-darkening prior. The rest is not identified.

## Assumptions behind $s$
- **Independence.** We share Sector 20 with Wong et al., so the errors are correlated and the true significance of the difference is not exactly 3.1. A comparison on common data should agree better than $s$ suggests, which makes the tension more worrying.
- **Gaussian errors that include systematics.** Neither error bar contains the choice of limb-darkening tables.
- **Several comparisons.** Among many parameters one difference near $2\sigma$ is expected.
- **Correlated parameters.** $a/R_\star$ and $i$ have a coefficient of 0.98, so two differences of $-1.8\sigma$ are one piece of evidence.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Used in**: WASP-12 b Report Companion, every section and every choice explained, section 6
- **Paper**: [[Collins_2017_Transit_Timing_WASP-12b_Qatar-1b]]
- **Paper**: [[Wong_2022_TESS_Revisits_WASP-12]]
- **Paper**: [[Leonardi_2024_TASTE_V_WASP-12b_Orbital_Decay]]
- [[Limb darkening prior against the radius ratio, why a different table moves k by 1.8 sigma]]
- [[Mean period from a joint fit of a decaying orbit, and why it cannot predict later transits]]
- [[Degeneracy of scaled semi-major axis, inclination and impact parameter at fixed transit duration]]
- [[Relative errors of a product or a ratio add in quadrature]]
- [[Astrophysics Lab 2 Report Specifications and AA Format]]
