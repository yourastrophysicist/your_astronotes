---
layout: "default"
title: "Gaia DR4 exoplanet pipeline, OrbitalAlternative solutions, BIC model choice and the five filters"
---
# Gaia DR4 exoplanet pipeline, OrbitalAlternative solutions, BIC model choice and the five filters

Because the main astrometric binary pipeline targets stellar companions with high signal-to-noise cuts, Gaia DR4 runs a dedicated alternative astrometric orbit pipeline aimed at small-amplitude, low-S/N orbits: exoplanets, brown dwarfs, and near-equal-mass binaries (detailed in Sahlmann et al. 2026, DR4-DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery.pdf).

Its input list contains 5 798 902 sources: all stars within 200 pc at $3\sigma$ (no $G$ magnitude limit, `parallax_over_error > 3`, 6-parameter solution, `visibility_periods_used > 14`), plus the DR3 exoplanet-pipeline sample and confirmed exoplanet hosts as of September 2025.

Processing begins with a single-star fit and a periodogram; only if the false alarm probability (FAP) of the highest periodogram peak falls below threshold does the pipeline evaluate more complex models by maximising $\ln L$. In total, 21 models are tested, of which four types are publishable:
- **Single Keplerian (`OrbitalAlternative`)**: 13 parameters (12 orbital/astrometric plus non-linear `astrometric_jitter`: 9 linear, 4 non-linear).
- **Keplerian + acceleration (`OrbitalAlternativeAcceleration`)**: 15 parameters.
- **Keplerian + jerk (`OrbitalAlternativeJerk`)**: 17 parameters.
- **Two Keplerians (`OrbitalAlternativeMultiple`)**: 20 parameters (13 linear, 7 non-linear).

The winning model is chosen by $\mathrm{BIC} = k\ln n - 2\ln L$, with an extra penalty applied against two-Keplerian models to curb overfitting.

Five publication filters are applied before release:
1. Parallax significance $> 2$.
2. Semi-major axis significance $> 0.5$.
3. Orbital period robust against scan-angle spurious signals.
4. Astrometric mass function $< 0.5\,M_\odot$.
5. $\Delta\mathrm{BIC} > 0$ relative to the single-star model.

Table 11.7 counts (main table + `_supp`): `OrbitalAlternative` 132 616 + 3 243 (in `nss_two_body_orbit`), `OrbitalAlternativeAcceleration` 8 680 + 732, `OrbitalAlternativeJerk` 4 073 + 384, and `OrbitalAlternativeMultiple` 1 065 + 37 (the last three in `nss_multiple_orbits`). Note that `OrbitalAlternative` solutions are excluded from the NSS combiner, so they are never merged with RVS orbits inside DR4.

## Source
- DR4 documentation, chapter 11: exoplanet pipeline input list, models, BIC, five filters, and Table 11.7 counts pp. 613 to 615, excluded from combiner p. 721.

## See Also
- [[07_Non-Single_Stars]]
- [[BIC model selection in Gaia DR4 NSS processing, the Delta BIC of 10 and the simplest-model rule]]
- [[Low-mass and exoplanet candidate HRD probabilities in Gaia DR4 nss_masses, how a planet candidate is flagged]]
- [[Photocentre orbit semi-major axis a0 depends on mass fraction minus flux fraction, and why stellar twins mimic planets]]
- [[Astrometric exoplanet detection and Gaia astrometry]]
- [[Gaia DR4 exoplanet candidates, why the release waited and what to expect]]
- [[Gaia_DR4_MOC]]
