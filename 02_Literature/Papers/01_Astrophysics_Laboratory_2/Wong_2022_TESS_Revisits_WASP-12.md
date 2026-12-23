---
layout: "default"
title: "Wong et al. (2022) - TESS Revisits WASP-12"
---
## Metadata
- **Authors** Ian Wong, Avi Shporer, Shreyas Vissapragada, Michael Greklek-McKeon, Heather A. Knutson, Joshua N. Winn, Björn Benneke
- **Year** 2022
- **Journal** *The Astronomical Journal*, 163, 175 (`doi:10.3847/1538-3881/ac5680`)

---

## Executive Summary

Wong et al. (2022) combine TESS Primary Mission Sector 20 with three consecutive Extended Mission sectors (Sectors 43, 44, and 45 from late 2021), plus a new $K_s$-band secondary-eclipse observation from Palomar/WIRC. Quadrupling the TESS baseline extends the global timing coverage by nearly two years and tightens the orbital decay rate, transit geometry, secondary-eclipse depth, and phase-curve constraints.

---

## Key Quantitative Findings

- **Orbital decay rate** $\mathrm{d}P/\mathrm{d}t = -29.81 \pm 0.94\ \mathrm{ms\,yr^{-1}}$.
- **Shape parameters** $R_p/R_\star = 0.11600 \pm 0.00045$, $a/R_\star = 3.061 \pm 0.034$, $i = 83.54 \pm 0.74\ \mathrm{deg}$.
- **Secondary eclipse and phase curve** TESS optical occultation depth $466 \pm 35\ \mathrm{ppm}$, $2\sigma$ nightside brightness upper limit $70\ \mathrm{ppm}$, dayside hotspot eastward offset $6.2 \pm 2.8\ \mathrm{deg}$.
- **Predicted 2013–2020 mean period** Integrating their quadratic ephemeris between $E = 139$ (Asiago) and $E = 2455$ (Sector 20 midpoint) predicts a mean period of $1.091418908\ \mathrm{d}$.

---

## Relation to Our WASP-12 b Report

1. Our joint TASTE+TESS mean period ($1.091419014 \pm 0.000000095\ \mathrm{d}$) agrees within $1.1\,\sigma$ with their predicted mean period ($1.091418908\ \mathrm{d}$).
2. Our Sector 20 transit mid-times agree with their 19 shared Sector 20 times to $-6\ \mathrm{s}$ mean difference ($27\ \mathrm{s}$ rms), and our residual occultation depth ($398 \pm 71\ \mathrm{ppm}$) agrees within $0.9\,\sigma$ with their $466 \pm 35\ \mathrm{ppm}$.
3. Their Sectors 43–45 times (55 transits) enter our $N = 126$ full-baseline check (leaving out Sector 20 duplicates), and our `ldlit` sensitivity test shows their lower TESS limb-darkening coefficients $(0.22, 0.30)$ account for roughly half of our $3.1\,\sigma$ tension in $R_p/R_\star$ (falling to $1.9\,\sigma$).

---

## Vault Cross-References

- WASP-12 b Report Companion, every section and every choice explained
- [[Literature comparison in units of sigma, and what a 3 sigma difference means]]
- [[Limb darkening prior against the radius ratio, why a different table moves k by 1.8 sigma]]
- [[Occultation of WASP-12 b found in the TESS fit residuals]]
- [[Astrophysics_Laboratory_2_MOC]]
