---
title: "Linear against quadratic ephemeris, the O-C diagram and the Delta BIC of a decaying orbit"
type: zettel
created: 2026-12-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - transit-timing
  - ephemeris
  - bic
  - wasp-12
---

# Linear against quadratic ephemeris, the O-C diagram and the Delta BIC of a decaying orbit

> *Subtract a straight line from the transit times. Points around zero mean a constant period, a parabola opening downwards means that the period shrinks at a constant rate.*

---

## The two models
$$T_{\rm lin} = T_0 + PE, \qquad T_{\rm quad} = T_0 + PE + \frac12\frac{\mathrm{d}P}{\mathrm{d}E}E^2, \qquad \frac{\mathrm{d}P}{\mathrm{d}t} = \frac1P\frac{\mathrm{d}P}{\mathrm{d}E}.$$
Both are linear in their parameters, so a weighted least-squares fit solves them exactly. In the quadratic model $P$ is the period at $E=0$, and it changes if the reference epoch moves.

**Unit trap.** $\mathrm{d}P/\mathrm{d}E$ (days per orbit) is *divided* by $P$ to get a rate per unit time. Turner et al. (2021) multiplied, and quoted 32.53 ms/yr where their own $-9.45\times10^{-10}$ d per orbit gives $27.3 \pm 1.4$ (pointed out in a footnote of Wong et al. 2022, *recomputed*).

## Comparing them
With Gaussian errors $\chi^2 = \sum(T_i-T_{\rm mod})^2/\sigma_i^2$, and for $n$ parameters and $N$ times
$$\mathrm{BIC} = \chi^2 + n\ln N .$$
The extra parameter costs $\ln N$. The quadratic model wins only if $\chi^2$ falls by more than that.

| | ours + Collins | all times |
| :--- | :---: | :---: |
| $N$ | 44 | 126 |
| linear $\chi^2$ / d.o.f. | 111.8 / 42 | 759.5 / 124 |
| quadratic $\chi^2$ / d.o.f. | 43.5 / 41 | 240.7 / 123 |
| $\Delta\mathrm{BIC}$ | 64 | 514 |
| $\mathrm{d}P/\mathrm{d}t$ [ms/yr] | $-28.8\pm3.5$ | $-30.4\pm2.1$ |

A cost of $\ln 44 = 3.8$ buys a decrease of 68 in $\chi^2$.

## Two cautions
- Our 22 times alone give $-449 \pm 421$ ms/yr. They form two groups, and a parabola needs at least three. The 22 times of Collins et al. provide the third.
- With all times the quadratic $\chi^2$ is about twice the degrees of freedom. Published errors are too small or the star adds scatter. We add 25 s in quadrature before quoting the parameters. Leonardi et al. (2024) find the same excess in the Asiago data.

---

## Figures

![report oc](../../assets/images/report_oc.png)
*Transit times of WASP-12 b minus the linear part of the quadratic ephemeris, with the decaying orbit in blue and the residuals below* (our own report figure, `Astrolab/5_report/figures/`).

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]] and [[Exoplanetary_Astrophysics_MOC]]
- **Used in**: WASP-12 b Report Companion, every section and every choice explained, section 6
- **Paper**: [[Collins_2017_Transit_Timing_WASP-12b_Qatar-1b]]
- **Paper**: [[Wong_2022_TESS_Revisits_WASP-12]]
- **Paper**: [[Leonardi_2024_TASTE_V_WASP-12b_Orbital_Decay]]
- [[Mean period from a joint fit of a decaying orbit, and why it cannot predict later transits]]
- [[Tidal orbital decay, the constant phase lag model and the modified stellar quality factor Q prime]]
- [[Orbital decay against apsidal precession and the Roemer effect, what occultations and radial velocities tell apart]]
- [[BIC model selection in Gaia DR4 NSS processing, the Delta BIC of 10 and the simplest-model rule]]
- [[Transit timing variations and resonant multi-planet dynamics]]
