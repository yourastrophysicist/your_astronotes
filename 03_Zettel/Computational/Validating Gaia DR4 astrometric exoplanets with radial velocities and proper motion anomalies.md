---
layout: "default"
title: "Validating Gaia DR4 astrometric exoplanets with radial velocities and proper motion anomalies"
---
# Validating Gaia DR4 astrometric exoplanets with radial velocities and proper motion anomalies

Combining Gaia DR4 astrometry with radial velocities (RVs) and Hipparcos-Gaia proper motion anomalies (PMAs) serves three purposes: ruling out twin-binary false positives, breaking the astrometric $\pi$ ambiguity in $\Omega$ (and RV $\sin i$ degeneracy), and confirming new planetary orbits.

In DPACP-292, four independent validation channels are demonstrated:
1. **Internal Gaia RVS combination (`AstroSpectroSB1`)**: Matching an astrometric orbit with a Gaia RVS `SB1` period directly measures both $a_0$ and $K$, constraining the flux ratio and confirming the companion is dark. Seven exoplanet-regime TBO candidates receive `AstroSpectroSB1` solutions: three known planets (70 Vir b, HD 178911 B b, HD 202206 b) and four newly confirmed Gaia exoplanets (`Gaia-10` to `Gaia-13`).
2. **Public high-resolution RV archives (HARPS, HIRES, CARMENES, DACE)**: Fitting public RVs with Gaia orbital priors confirms `Gaia-7 b` (HD 26736), `Gaia-8 b` (HD 200297), `Gaia-9 b` ($\sigma^1$ CrB, an MAO planet inside a quintuple stellar system), and `Gaia-14 b` (HD 224810, a likely coplanar $\sim 20\,M_{\rm J}$ circumbinary planet). Conversely, long-baseline RVs immediately refute spurious short-period Gaia orbits (e.g. G 85-52 at 1.7 d, HD 52711 at 1 d, HD 59648 at 76 d) and spurious inner Keplerians in MAO fits ($\varepsilon$ Ind A at 1.2 d).
3. **Targeted follow-up and `RvConstrained` MCMC**: A small HARPS-N/spectroscopic follow-up validated 19 new TBO candidates and caught 6 twin binaries. Running `RvConstrained` MCMC fits on 662 known RV planets in 564 systems recovers $P$ and $e$ accurately when $a_0/\sigma_{a_0} > 3$, while revealing the $\sim 30\,\mu{\rm as}$ systematic noise floor for $a_0 < 50\,\mu{\rm as}$.
4. **Hipparcos-Gaia PMA (Kervella et al. 2022) and GaiaPMEX**: 330 TBO and 48 MAO candidates cross-match the PMA catalogue (51% of TBOs agree with the 3 au PMA mass sensitivity within $3\sigma$, and 48 new candidates pass strict validation criteria). Discrepancies where PMA implies a much larger mass than Gaia's TBO orbit diagnose either an outer stellar companion or an underestimated Gaia period.

For triple systems (`OrbitalAlternativeMultiple` + `SB1SB1`), DPACP-248 performs 60 joint MCMC fits (`kepmodel` + `samsam`), directly measuring the photocenter-to-primary scale factor $\alpha_p$ (near 1 for dark companions, near 0 for equal-flux stars) and uniquely determining 3D mutual inclinations.

## Source
- DPACP-292, pp. 16-24, 46 (Table 4)
- DPACP-248, pp. 17-20

## See Also
- [[Gaia_DR4_MOC]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]]
- [[What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging]]
- [[Proper motion anomaly, a reflex acceleration that picks direct imaging targets]]
- [[Candidate versus confirmed exoplanets and the 13 Jupiter-mass boundary in Gaia DR4]]
- [[Joint 3D astrometry and radial velocity orbits, breaking inclination and node degeneracies and solving multi-planet systems]]
- 2026-12-07 Exoplanets L20
