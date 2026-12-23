---
layout: "default"
title: "Mutual inclinations of triple systems and von Zeipel-Lidov-Kozai peaks in Gaia DR4"
---
# Mutual inclinations of triple systems and von Zeipel-Lidov-Kozai peaks in Gaia DR4

Gaia DR4's astrometric exoplanet pipeline (`nss_multiple_orbits` and `_supp`) is the first Gaia pipeline to fit two simultaneous Keplerian orbits (`OrbitalAlternativeMultiple`, shorthand `K2A0`), delivering 1 088 unresolved triple-system solutions, of which 730 pass the `strict` quality cuts of DPACP-248 ($\Delta{\rm BIC}_{K0} > 20$, $\Delta{\rm BIC}_{K1} > 20$, $N_{\rm vis} \ge 28$, $\sigma_\varpi < 0.04$ mas).

The mutual inclination $J$ between the inner and outer orbital planes is given by:
$$\cos J = \cos i_1 \cos i_2 + \sin i_1 \sin i_2 \cos(\Omega_2 - \Omega_1)$$
Because astrometry alone cannot distinguish the ascending from the descending node, $\Omega_2 - \Omega_1$ is known only modulo $\pi$, leaving two equally valid solutions for $J$ in any individual system (unless one orbit is pole-on or radial velocities break the degeneracy).

Using the hierarchical Bayesian Gaussian-mixture deconvolution of Delisle (2026), DPACP-248 reconstructs the population distribution of $J$ across all 730 strict triples (and publishes per-system 180-bin posteriors in `mutual_inclination_posterior` inside `nss_orbital_alternative_validation_criteria_k2_a0`):
- **Strong overall alignment**: The PDF peaks sharply at $J = 0^\circ$, with most systems below $60^\circ$.
- **Compact triples ($P_2/P_1 < 30$, $N = 343$)**: Tightly aligned near $0^\circ$ with lower eccentricities ("dynamically cooler"), consistent with disc fragmentation or dissipative evolution.
- **Wide triples ($P_2/P_1 > 30$, $N = 387$)**: Show a clear secondary peak near **$45^\circ$** and a tentative retrograde peak near **$135^\circ$**. These angles match the theoretical $\sim 40^\circ$ and $\sim 140^\circ$ pile-ups produced by high-eccentricity migration via von Zeipel-Lidov-Kozai (ZLK) oscillations combined with tidal friction (Fabrycky & Tremaine 2007).

Joint astrometry + Gaia RVS MCMC fits for the 60 `K2A0` systems that also have `SB1SB1` orbits resolve the node degeneracy directly and confirm the same alignment and compactness trends.

![gdr4 p248 mutual inclination](../../assets/images/gdr4_p248_mutual_inclination.png)
*Fig. 14 of DPACP-248, p. 16. Hierarchical Bayesian mutual inclination PDF for all 730 strict `K2A0` triples (top), compact $P_2/P_1 < 30$ (middle), and wide $P_2/P_1 > 30$ (bottom).*

## Source
- DPACP-248, pp. 15-20 (Figs. 14, 15, 17)

## See Also
- [[Gaia_DR4_MOC]]
- [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]]
- [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery]]
- [[DPACP-270_Single-Lined_Spectroscopic_Binaries_and_Multiple_Systems]]
