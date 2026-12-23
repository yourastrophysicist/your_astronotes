---
title: "Degeneracy of scaled semi-major axis, inclination and impact parameter at fixed transit duration"
type: zettel
created: 2026-12-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - transit-geometry
  - degeneracy
  - mcmc
  - wasp-12
---

# Degeneracy of scaled semi-major axis, inclination and impact parameter at fixed transit duration

> *A big star crossed near the centre and a small star crossed near the edge give the same duration. Only the slope of ingress and egress separates them.*

---

## Where it comes from

$$T_{14} = \frac{P}{\pi}\arcsin\left[\frac{R_\star}{a}\frac{\sqrt{(1+k)^2-b^2}}{\sin i}\right], \qquad b = \frac{a}{R_\star}\cos i .$$

The duration is measured very well, $3.000\pm0.013$ h. It fixes one combination, roughly $\sqrt{(1+k)^2-b^2}\,/\,(a/R_\star)$. If $b$ grows, the chord is shorter, and a larger star (smaller $a/R_\star$) restores the duration. A larger $b$ also means a lower inclination, so $a/R_\star$ and $i$ move together.

## What breaks it
The ingress time. The limb is crossed at an angle that depends on $b$,

$$\tau \simeq \frac{T_{14}-T_{23}}{2} \approx \frac{P}{\pi}\frac{R_\star}{a}\frac{k}{\sqrt{1-b^2}} .$$

We find $23.58^{+0.86}_{-0.89}$ min, a 4% error against 0.4% on the duration. Limb darkening blurs the contact points and weakens this constraint further.

## Our posterior
- Spearman coefficients, 0.98 for $a/R_\star$ with $i$, $-0.78$ for $k$ with $i$, $-0.84$ for $T_0$ with $P$.
- $a/R_\star = 2.962^{+0.043}_{-0.040}$, $i = 81.62^{+0.80}_{-0.71}$ deg, $b = 0.432^{+0.030}_{-0.036}$.
- The differences from Collins et al. lie along the same direction, with lower $a/R_\star$ ($-1.4\sigma$) and lower $i$ ($-1.7\sigma$) together. They count as one difference and not as two independent ones.

## The $T_0$ and $P$ pair is another matter
Their correlation depends only on where the epoch zero is placed. With the reference in the middle of the data it would vanish. We kept the epoch of Collins et al. so that the numbers can be compared directly.

---

## Figures

![report corner](../../assets/images/report_corner.png)
*Posterior of the five shared parameters of the joint fit, with the values of Collins et al. (2017) in blue* (our own report figure, `Astrolab/5_report/figures/`).

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]] and [[Exoplanetary_Astrophysics_MOC]]
- **Used in**: WASP-12 b Report Companion, every section and every choice explained, section 6
- **Paper**: [[Collins_2017_Transit_Timing_WASP-12b_Qatar-1b]]
- [[Exoplanet Transit Geometry and Impact Parameter]]
- [[Transit Depth and Ingress-Egress Timescales]]
- [[Marginalized Posterior Distributions and Corner Plots]]
- [[Mean stellar density determination from transit observables]]
