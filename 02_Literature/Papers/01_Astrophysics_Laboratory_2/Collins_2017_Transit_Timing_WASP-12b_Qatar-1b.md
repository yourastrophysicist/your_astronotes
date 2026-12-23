---
layout: "default"
title: "Collins et al. (2017) - Transit Timing Variation Measurements of WASP-12 b and Qatar-1 b"
---
## Metadata
- **Authors** Karen A. Collins, John F. Kielkopf, Keivan G. Stassun
- **Year** 2017
- **Journal** *The Astronomical Journal*, 153, 78 (`doi:10.3847/1538-3881/153/2/78`)
- **ADS Bibcode** `2017AJ....153...78C`
- **Local copy** `~/Documents/Projects/Code/Astrolab/references/Collins_2017_AJ_153_78.pdf`

---

## Executive Summary

Collins et al. (2017) present 23 new complete or nearly complete ground-based transits of WASP-12 b (plus 18 of Qatar-1 b), combined with archival light curves, radial velocities, and spectroscopic stellar parameters in a global `EXOFAST` / multi-`EXOFAST` joint fit. The study halves the uncertainties on system parameters, derives a linear ephemeris from 2009 to 2015, quantifies the blended flux dilution from the bound M-dwarf pair separated by about 1 arcsec, and finds no evidence for periodic transit timing variations above a semi-amplitude of about 35 s.

---

## Key Numbers Used in Our Report

- **Reference linear ephemeris** $T_0 = 2456176.668258 \pm 0.000078\ \mathrm{BJD_{TDB}}$, $P = 1.09142030 \pm 0.00000014\ \mathrm{d}$. Our report counts epoch $E$ from this $T_0$ ($E = 139$ for Asiago on 2013 February 4, $E = 2443$ to $2467$ for TESS Sector 20).
- **System parameters** $R_p/R_\star = 0.11785^{+0.00053}_{-0.00054}$, $a/R_\star = 3.039^{+0.034}_{-0.033}$, $i = 83.37^{+0.72}_{-0.64}\ \mathrm{deg}$, occultation time $T_S = 2456176.12256 \pm 0.00020\ \mathrm{BJD_{TDB}}$.
- **Timing baseline** 22 published transit mid-times from their Table (2009–2015) enter our combined $N = 44$ linear vs quadratic ephemeris test alongside our Asiago time and 21 TESS Sector 20 times.
- **Third-light dilution** The unresolved M-dwarf binary companion at $\sim 1\ \mathrm{arcsec}$ ($\Delta i' \approx 4.03$) contributes $\sim 2.5\%$ of the flux in $i'$, which reduces the measured radius ratio $R_p/R_\star$ by $\sim 1.2\%$ when uncorrected.

---

## Relation to Our WASP-12 b Report

1. Our joint TASTE+TESS mean period ($1.091419014 \pm 0.000000095\ \mathrm{d}$) is $0.111\ \mathrm{s}$ shorter than the Collins et al. (2017) 2009–2015 period, a $7.4\,\sigma$ tension that vanishes once orbital decay ($\mathrm{d}P/\mathrm{d}t = -28.8 \pm 3.5\ \mathrm{ms\,yr^{-1}}$) is included.
2. Our transit shape parameters agree within $0.5\,\sigma$ in $k$, $-1.4\,\sigma$ in $a/R_\star$, and $-1.7\,\sigma$ in $i$.
3. Their $r'$-band limb-darkening coefficients $(0.312, 0.326)$ serve in our sensitivity test against `LDTk` PHOENIX priors.

---

## Vault Cross-References

- WASP-12 b Report Companion, every section and every choice explained
- [[Mean period from a joint fit of a decaying orbit, and why it cannot predict later transits]]
- [[Third light in a transit, CROWDSAP and the M-dwarf pair of WASP-12]]
- [[Limb darkening prior against the radius ratio, why a different table moves k by 1.8 sigma]]
- [[Astrophysics_Laboratory_2_MOC]]
