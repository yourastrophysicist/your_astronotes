---
layout: "default"
title: "Gaia DR4 formal astrometric uncertainties are underestimated by a factor 1.05 to 1.3"
---
# Gaia DR4 formal astrometric uncertainties are underestimated by a factor 1.05 to 1.3

The formal uncertainties reported in Gaia DR4 (`parallax_error`, `pmra_error`, `pmdec_error`, and positional errors) come from the covariance matrix of the AGIS least-squares fit. While DR4 delivers substantial precision gains over DR3 thanks to the 66-month baseline, these formal errors still underestimate the true external errors, typically by a factor of 1.05 to 1.3.

For reference, Table 4.7 gives the median formal uncertainties of 6-parameter core astrometry solutions as a function of $G^\ast$:

| $G^\ast$ | 9 to 12 | 15 | 17 | 19 | 20 | 21 |
|---|---|---|---|---|---|---|
| $\sigma_\varpi$ [mas] | 0.0084 | 0.0188 | 0.0503 | 0.171 | 0.372 | 1.956 |
| $\sigma_{\mu_{\alpha\ast}}$ [mas/yr] | 0.0046 | 0.0101 | 0.0268 | 0.096 | 0.216 | 1.024 |
| $\sigma_{\mu_\delta}$ [mas/yr] | 0.0039 | 0.0085 | 0.0228 | 0.080 | 0.176 | 0.968 |

Uncertainties vary across the sky according to the scanning law: they are smallest in the ecliptic polar caps at $\lvert\beta\rvert > 45^\circ$, where sources receive more transits and better scan-angle coverage.

![gdr4 doc03 parallax uncertainty](../../assets/images/gdr4_doc03_parallax_uncertainty.png)
*Fig. 4.21 of the DR4 documentation, p. 388. Formal parallax uncertainty versus $G^\ast$ for all 6p solutions (left), `unreliable_astrometry` = false (middle), and true (right), with 10th, 50th, and 90th percentile curves. The four bottom-left outliers are very bright primaries with over-fitted calibration excess noise.*

Several specific caveats affect error budgets:
- **Four bright primaries**: $\epsilon$ Aur, $\gamma$ Sge, $\delta$ Sgr, and $\sigma$ Lib ($G = 2.31$ to $2.90$) have formal uncertainties and goodness-of-fit values that are far too small because the calibration excess noise was over-fitted in their sparsely populated magnitude bin.
- **Spatial systematics**: beyond random noise, correlated systematics remain on the sky. From Table 4.9, quasar RMS systematics are 7.1 µas in parallax and 3.2 µas/yr in proper motion on scales $> 10^\circ$ (8.0 µas and 4.1 µas/yr on scales $> 1^\circ$), and LMC parallax systematics are 2.9 µas ($G = 16$ to 18) and 3.5 µas ($G = 18$ to 20) on 0.1 to 4.5 deg scales (optimistic because the LMC sits near the ecliptic pole).
- **SM transits**: in `epoch_astrometry`, Sky Mapper centroid uncertainties are also underestimated and should be excluded or inflated.

## Source
- DR4 documentation, chapter 4: Table 4.7 median formal uncertainties p. 386, underestimation factor 1.05 to 1.3, four bright primaries, and ecliptic polar caps p. 388, Table 4.9 RMS systematics pp. 391 to 392, SM uncertainty caveat p. 380.

## See Also
- [[03_Astrometric_Processing_AGIS]]
- [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]]
- [[Gaia DR4 ruwe is a rescaled unit weight error, and why it differs from DR3 ruwe]]
- [[all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4]]
- [[Gaia_DR4_MOC]]
