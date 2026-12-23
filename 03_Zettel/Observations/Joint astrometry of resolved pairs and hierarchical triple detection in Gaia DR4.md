---
layout: "default"
title: "Joint astrometry of resolved pairs and hierarchical triple detection in Gaia DR4"
---
# Joint astrometry of resolved pairs and hierarchical triple detection in Gaia DR4

For the first time, Gaia DR4 processes spatially resolved close stellar pairs ($120\,{\rm mas} \lesssim \rho < 4''$, $G_2 \le 20$) in a single simultaneous astrometric fit (`nss_resolved_pair` and `nss_resolved_pair_supp`, DPACP-299), turning physical association from an a posteriori user assumption into a testable model-selection outcome.

Starting from 170.7 million candidate pairs (indexed in `nss_multiplicity`), the pipeline compares six nested subsets of a 17-parameter kinematic model using BIC ($\Delta{\rm BIC} \le 10$ "simplest is best"):
- `FX` (`ResolvedPairFixed`, 7 params): common parallax and proper motion (**20 032 214** pairs).
- `LN` (`ResolvedPairLinear`, 9 params): common parallax, linear relative motion (**1 844 267** pairs).
- `AC` / `JK` (`ResolvedPairAcceleration` / `Jerk`, 13 / 17 params): common parallax with mutual acceleration/jerk (**4 932** `AC`, **2 169** `JK`, requiring $\varpi/\sigma_\varpi \ge 20$).
- `OP` / `OA` (`OpticalPair*`, 10 / 14 params): unrelated pairs with parallaxes differing by $\ge 3\sigma$ (**10.5M** in `optical_pair`).

**Detecting hierarchical triples (`DA` and `DJ`)**: In a genuine two-body visual binary, the acceleration vectors of the two stars must point toward each other (the centre of mass). Pairs whose curved motion fails this geometric test are re-classified as `DiverseAcceleration` (`DA`, 471 765) or `DiverseJerk` (`DJ`, 473 758), identifying **945 523 candidate hierarchical triples** (4.1% of the 22.8 million physical pairs). Cross-matching with `nss_two_body_orbit` already confirms unresolved inner orbits in 135 967 (14.4%) of these `DA`/`DJ` pairs, and SOAR speckle imaging independently resolves inner companions in tested cases.

**Three user caveats**: (1) `nss_resolved_pair` applies neither chromaticity nor `tentative_parallax_bias`; (2) joint-fit parallax uncertainties are 1.25x (`FX`) to 1.6x (`AC`/`JK`/`DJ`) larger than primary AGIS errors (different jitter scale), which can demote true accelerating pairs to `FX` via the $\varpi/\sigma_\varpi \ge 20$ cut; (3) `ra_primary`, `dec_primary`, `ra_diff`, and `dec_diff` include the $-\frac{1}{2}\dot{\mu} T_A^2$ term to give exact J2017.5 separations $\rho(\Delta t = 0)$, creating strong position-acceleration correlations unlike `nss_acceleration_astro`.

![gdr4 p299 resolved orbits](../../assets/images/gdr4_p299_resolved_orbits.png)
*Fig. 19 of DPACP-299, p. 18. The 480 Keplerian `resolved_pair_orbit` solutions by type and period (left) and eccentricity vs. period (right).*

## Source
- DPACP-299, pp. 2-7, 17-21 (Tables 1, 3, 4)

## See Also
- [[Gaia_DR4_MOC]]
- [[07_Non-Single_Stars]]
- [[DPACP-299_Astrometry_of_Resolved_Pairs]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[Gaia DR4 non-single star tables and solution types, from nss_two_body_orbit to nss_resolved_pair]]
