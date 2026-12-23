---
layout: "default"
title: "Selecting and vetting dormant black hole binaries in Gaia DR4"
---
# Selecting and vetting dormant black hole binaries in Gaia DR4

Gaia DR4 increases the census of dormant stellar-mass black holes (BHs) in detached binaries by an order of magnitude, identifying **26 solid BH binary candidates** (23 newly discovered plus Gaia BH1, BH2, and BH3) from `nss_two_body_orbit` and `nss_two_body_orbit_supp` (DPACP-225).

Because distant sources with noisy parallaxes or scan-angle artefacts easily produce fake high mass functions, selection requires a strict multi-step vetting funnel:
1. **Parallax zero-point correction**: Before computing $f_{M,a} = (a_0/\varpi_{\rm corr})^3 P^{-2}$ (where $P$ is in years), `tentative_parallax_bias` must be subtracted from $\varpi$, with $7\,\mu{\rm as}$ added in quadrature to account for bias uncertainty. Selecting $f_{M,a} > 2\,M_\odot$ yields 103 `Orbital` and 15 `AstroSpectroSB1` candidates.
2. **Spurious-orbit removal**: Reject $P < 1$ yr orbits with `astro_scanangle_ampl35_over_error > 5` (20 `Orbital` removed), apply bootstrap resampling of epoch astrometry (56 `Orbital` removed as unstable), check Phase Distance Correlation (PDC) against scan angle, and verify consistency with Gaia epoch RVs (16 incompatible).
3. **Astrophysical vetting**: Fold Gaia epoch photometry to rule out eclipsing luminous binaries (4 refuted), require $M_2 > 5\,M_\odot$ and $M_{2,{\rm min}} > 2 M_1$ to exclude a luminous main-sequence companion or stripped-star + Be binary (e.g. HIP 15429), and check broadband SEDs when extinction is high (for Gaia BH15 at $A_V = 4.2$, GSP-Phot gave a badly biased $M_1 = 4.38\,M_\odot$ instead of the true $0.8\,M_\odot$ metal-poor giant).
4. **SB1 channel**: Filtering 356 545 `SB1` orbits (`significance > 20`, `rv_n_good_obs_primary > 20`, `grvs_mag < 13.5`, $M_{2,{\rm min}} > 5\,M_\odot$, $M_{2,{\rm min}} > 2 M_1$) plus astrometric/eclipse checks yields one solid short-period BH, **Gaia BH4** ($P = 1.878$ d, $8.9\,M_\odot$, confirmed by ellipsoidal modulation in Gaia $G$).

The 26 solid BHs (21 `Orbital`, 4 `AstroSpectroSB1`, 1 `SB1`) peak at $M_{\rm BH} \sim 8-10\,M_\odot$ and $P \sim 600-3\,000$ d at $d = 1-2$ kpc, with two metal-poor giants hosting $>30\,M_\odot$ BHs (BH3 at $31.1\,M_\odot$, BH15 at $37.4\,M_\odot$) and **Gaia BH21** ($10.2\,M_\odot$ + $0.37\,M_\odot$ WD) at $\sim 200$ pc as the nearest known BH to Earth. Because wide BHs have $a_0 > \varpi$, the discovery horizon is limited by parallax precision ($\varpi/\sigma_\varpi > 7$) rather than BH mass.

![gdr4 p225 bh properties](../../assets/images/gdr4_p225_bh_properties.png)
*Fig. 9 of DPACP-225, p. 11. Period, distance, $M_{\rm BH}$, and $M_1$ of the 26 solid Gaia BHs compared to 19 X-ray binaries (purple).*

## Source
- DPACP-225, pp. 2-4, 7-11 (Table 1, Figs. 4, 9)
- DPACP-216, pp. 6, 10

## See Also
- [[Gaia_DR4_MOC]]
- [[07_Non-Single_Stars]]
- [[DPACP-225_Dormant_Black_Hole_Binaries]]
- [[DPACP-216_Astrometric_Binaries]]
- [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]]
