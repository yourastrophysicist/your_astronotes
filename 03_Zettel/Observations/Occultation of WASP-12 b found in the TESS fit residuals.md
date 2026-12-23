---
title: "Occultation of WASP-12 b found in the TESS fit residuals"
type: zettel
created: 2026-12-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - observations
  - exoplanets
  - occultation
  - residuals
  - tess
  - wasp-12
---

# Occultation of WASP-12 b found in the TESS fit residuals

> *The transit model says that nothing happens at phase 0.5. The residuals disagree by 400 ppm, which is the light of the planet disappearing behind the star.*

---

## Measurement
Fold the TESS residuals of the joint fit. Compare the mean around phase 0.5 with the mean just before and just after.

$$\delta_{\rm occ} = 398\pm71\ \mathrm{ppm} \quad (5.6\sigma), \qquad \text{Wong et al. 2022, } 466\pm35\ \mathrm{ppm}.$$

The two agree within $0.9\sigma$. Ours is a difference of means in one sector. Theirs is a full phase-curve fit to four sectors.

## What the depth means
At phase 0.5 the star hides the planet, so the depth is the ratio of the day side to the star,

$$\delta_{\rm occ} = \frac{F_{\rm p,day}}{F_\star} \simeq k^2\,\frac{B_\lambda(T_{\rm day})}{B_\lambda(T_\star)} + A_g\left(\frac{R_p}{a}\right)^2 .$$

The first term is thermal light, the second reflected light with geometric albedo $A_g$. For WASP-12 b the albedo is low and thermal emission dominates in the TESS band.

## Why it is in the report
- It explains why the TESS residuals have a mean of $-45\pm17$ ppm and a KS probability of 0.012.
- It is a check on the reduction. A detrending that destroyed signals of this size would have removed it.
- The transit parameters hardly feel it. The effect is 400 ppm at phase 0.5, against a transit of about 14 000 ppm at phase 0.

## Timing use
For a circular orbit the occultation comes at $P/2$ plus the light-travel time across the orbit, $2a/c = 23$ s. Its time separates orbital decay from precession, and one sector is too noisy for that.

---

## Figures

![report tess fold](../../assets/images/report_tess_fold.png)
*The 21 TESS transits folded at the fitted period, with binned averages and the joint model* (our own report figure, `Astrolab/5_report/figures/`).

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]] and [[Exoplanetary_Astrophysics_MOC]]
- **Used in**: WASP-12 b Report Companion, every section and every choice explained, section 6
- **Paper**: [[Wong_2022_TESS_Revisits_WASP-12]]
- [[Phase curves, occultations and grazing transits]]
- [[Two routes to exoplanet atmospheres, transmission in transit and emission from young hot planets]]
- [[Testing transit residuals, mean, scatter over error, the Kolmogorov-Smirnov test and what it misses]]
- [[Orbital decay against apsidal precession and the Roemer effect, what occultations and radial velocities tell apart]]
