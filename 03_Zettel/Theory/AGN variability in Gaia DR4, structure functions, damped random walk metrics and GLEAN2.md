---
layout: "default"
title: "AGN variability in Gaia DR4, structure functions, damped random walk metrics and GLEAN2"
---
# AGN variability in Gaia DR4, structure functions, damped random walk metrics and GLEAN2

Active galactic nuclei (AGNs) exhibit stochastic, red-noise optical variability of a few tenths of a magnitude over months to years, distinguishing them from white-noise scatter and periodic stars. In Gaia DR4, the SOS-AGN module builds the second Gaia catalogue of variable AGNs (`vari_agn`, named GLEAN2) purely from 66-month Gaia data, yielding 1,966,371 sources (~89% completeness vs Gaia-CRF4, ~90% purity), including 317,494 sources outside Gaia-CRF4 (CANOE2) and 71,686 new candidates mostly fainter than G = 20 mag.

Every source in `vari_agn` has at least 20 distinct Julian-day observing epochs (tightened from DR3's 20 FoV transits) and four mandatory variability metrics:
1. `fractional_variability_g`: robust MAD-based intrinsic fractional flux scatter, $\sqrt{\mathrm{MAD}^2(F) - \langle\sigma_F^2\rangle} / \tilde{F}$.
2. `structure_function_index`: linear slope in $\log(\mathrm{SF}_{\mathrm{sim}})$ vs $\log(\tau)$ for $1 \le \log\tau \le \log\tau_{\max}$, where $\mathrm{SF}_{\mathrm{sim}}(\tau) = [m(t) - m(t+\tau)]^2$ is computed in irregular log-lag bins with balanced pair counts. AGNs show steep positive slopes (`structure_function_index > 0.25`).
3. `qso_variability` and `non_qso_variability`: logarithms of the Butler & Bloom (2011) metrics derived from a damped random walk (DRW) structure function calibrated on ~1.5 million Gaia-CRF3 AGNs across magnitude bins:
$$\mathrm{SF}_{\mathrm{BB}}(\tau) = \eta^2 + \sigma^2 \left[1 - \exp(-\tau / \tau_0)\right], \qquad \tau_0 = 1000\ \mathrm{d}$$
where $\log\sigma^2$ and $\log\eta^2$ are quadratic functions of $(\langle G \rangle - 19)$. These define the expected temporal covariance matrix of a quasar light curve.

A Gaussian-rescaled Mahalanobis distance in this variability space plus `abbe_mag_g_fov` defines `vari_agn_membership_score` (in `qso_candidates`), taking the maximum over two reference sets (Gaia-CRF3 AGNs and BZCAT5 blazars) so extreme blazars are not penalised. Selection cuts combine classifier `probability > 0.98`, `structure_function_index > 0.25`, Butler & Bloom polygon cuts, `abbe_mag_g_fov < 0.9` with `ruwe < 1.3`, `phot_g_corr_ipd > -0.7`, crowding `< 0.007 arcsec^-2`, and zero-parallax/zero-proper-motion tests (`|(parallax + 0.046)/parallax_error| < 5`, `pm_chi < 5`). Colour cuts were dropped in DR4 to avoid losing lensed quasar images.

![gdr4 p267 mean sf drw](../../assets/images/gdr4_p267_mean_sf_drw.png)
*Fig. 3 of DPACP-267, p. 4. Mean DR4 structure functions $\mathrm{SF}_{\mathrm{BB}}(\tau)$ in five G bins from ~1.5 million Gaia-CRF3 AGNs with DRW fits (dashed lines, $\tau_0 = 1000$ d).*

## Source
- DPACP-267, p. 2-8, 14

## See Also
- [[AGN and supermassive black holes]]
- [[DPACP-267_Second_Gaia_Catalogue_of_Variable_AGN]]
- [[Time-delay cosmography with Gaia DR4 lensed quasar light curves, spline shifting and GPR cross-correlation]]
- [[Scan-angle spurious variability in Gaia light curves and the IPD and flux-excess correlations]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]
