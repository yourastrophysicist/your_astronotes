---
title: "Choosing the aperture and the reference stars from the scatter outside the transit"
type: zettel
created: 2026-12-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - observations
  - photometry
  - aperture
  - differential-photometry
  - wasp-12
---

# Choosing the aperture and the reference stars from the scatter outside the transit

> *Try every radius and every set of reference stars, remove the transit and the slow trend, and keep the combination with the smallest scatter outside the transit.*

---

## Procedure
1. Compute the differential flux for each radius (5, 7, 9 px) and each set of references.
2. Divide by a transit model and by a second-order polynomial in time.
3. Take the standard deviation of the 965 frames outside the transit.

| References | 5 px | 7 px | 9 px |
| :--- | :---: | :---: | :---: |
| R1 | 5505 | 3245 | 3149 |
| R2 | 6866 | 3634 | 3493 |
| R3 | 6699 | 4168 | 4045 |
| R1 + R2 | 5033 | 2989 | 2912 |
| R1 + R2 + R3 | 4824 | 2928 | 2853 |
| formal error, all three | 1278 | 1253 | 1273 |

Values in ppm per exposure.

## Reading the table
- **5 px is about the FWHM.** The fraction of light inside changes with the seeing, and it changes differently for stars with different profiles. The scatter nearly doubles.
- **More reference light is better.** The noise of the denominator falls as the summed flux grows. The simple sum already gives more weight to bright stars.
- **R3 is hot** (7996 K against 6154 K for the target), so differential extinction is strongest for it, and it is still worth including.
- **9 px is 2.6% better than 7 px.** We adopt 7 px because it holds $49/81 = 60\%$ of the sky of the larger one during the clouds. The fit with 9 px changes no parameter by more than $0.1\sigma$, so the choice is a matter of preference.

## Sum or weighted mean
Our notes on differential photometry give inverse-variance weights. For photon-limited stars the variance of a normalised flux goes as $1/F$, so inverse-variance weights are proportional to $F$, and the weighted mean of normalised fluxes becomes the plain sum. The two differ when a noise other than photon noise dominates, as it does here.

## Why not select on the transit fit
Choosing the setup that gives the depth we like would bias the result. The scatter outside the transit does not know the depth.

---

## Figures

![report differential](../../assets/images/report_differential.png)
*WASP-12 divided by each reference star and by their sum* (our own report figure, `Astrolab/5_report/figures/`).

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Used in**: WASP-12 b Report Companion, every section and every choice explained, section 3
- [[Aperture Photometry and Optimal Aperture Selection]]
- [[Differential Photometry and Comparison Star Selection]]
- [[Curve of Growth in Stellar Photometry]]
- [[Inner aperture radius for a defocused star, all the star flux inside and nothing from neighbours]]
- [[Noise budget of a ground-based transit, photon noise, scintillation with the Osborn factor and the unexplained part]]
