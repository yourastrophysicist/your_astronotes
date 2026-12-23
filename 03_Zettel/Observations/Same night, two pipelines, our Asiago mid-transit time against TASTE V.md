---
title: "Same night, two pipelines, our Asiago mid-transit time against TASTE V"
type: zettel
created: 2026-12-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - observations
  - transit-timing
  - photometry
  - systematics
  - wasp-12
---

# Same night, two pipelines, our Asiago mid-transit time against TASTE V

> *TASTE V reduced the same 2509 images with different software. The two mid-transit times differ by 32 s, and photon noise cannot be the reason because the photons are the same.*

---

## The comparison

| | our report | Leonardi et al. 2024, light curve 13 |
| :--- | :--- | :--- |
| $T_c$ [BJD_TDB] | $2456328.37554\pm0.00026$ | $2456328.37518\pm0.00014$ |
| software | own Python pipeline, `batman`, `emcee` | STARSKY, PyORBIT |
| reference stars | three | two, the same for all 28 nights |
| aperture | 7 px, no other correction | radius with the lowest off-transit scatter |
| baseline | second-order polynomial fitted with the transit | linear trend removed at extraction |
| residual scatter | 2840 ppm | 2.50 mmag, about 2300 ppm |
| error of $T_c$ | multiplied by $\beta = 1.46$ | from the posterior |

The difference is 0.00036 d, 32 s, $1.2\sigma$.

## What it teaches
- The images are common, so photon noise and scintillation are common too. What differs is the reduction. The usual $s$ overestimates the expected difference, and 32 s is a direct measure of the systematic error of a ground-based mid-time.
- Clouds cover the start of the transit, so the baseline and the reference stars matter more than usual on this night.
- Leonardi et al. find a scatter around the decay model about 2.3 times larger than their errors in all 28 transits. Differences of the size we see are of that order.
- Their residual scatter is lower than ours. The reason is not known. Different reference stars and aperture are the first things to test.

## In the report
Their time is an external check. It does not enter any fit. In the fit of all 126 times we leave out light curve 13 of Leonardi et al. and the Sector 20 times of Wong et al., because our own times already represent those transits.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Used in**: WASP-12 b Report Companion, every section and every choice explained, section 6
- **Paper**: [[Leonardi_2024_TASTE_V_WASP-12b_Orbital_Decay]]
- [[Red noise factor beta from binned residuals, and the corrected error of a mid-transit time]]
- [[Linear against quadratic ephemeris, the O-C diagram and the Delta BIC of a decaying orbit]]
- [[TASTE project transit timing variations and differential photometry]]
- [[Differential Photometry and Comparison Star Selection]]
