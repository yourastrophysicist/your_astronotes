---
layout: "default"
title: "Gaia DR4 epoch flag bug, missing bright binaries and the supp tables that supersede the main NSS tables"
---
# Gaia DR4 epoch flag bug, missing bright binaries and the supp tables that supersede the main NSS tables

Before fitting, NSS filters the epoch astrometry on processing flags. The strict filter keeps flags 0 and 8192. Stars brighter than about $G \sim 6$ are observed with gate 4, and most of their observations have neither flag, so extra flags (9024 and 9040 for AF1, 832 for AF2 to AF9) were meant to be accepted for gate 4.

In the original run a configuration error applied these exceptions to gate 0 instead. Two effects followed:

1. sources brighter than about $G \sim 6$ lost their data and got no astrometric NSS solution (validation found that very bright binaries, $G < 5.5$, were missing);
2. some faint-gate sources, mainly $G$ 11 to 13, received extra observations. For most this added none or one or two, but for a small fraction the solution changed a lot.

A supplementary run with the correct filter was made for the sources whose results changed. Its output is in `nss_two_body_orbit_supp`, `nss_acceleration_astro_supp`, `nss_multiple_orbits_supp`, `nss_resolved_pair_supp` and `nss_masses_supp`. The doc states that astrometric results in the `_supp` tables supersede those in the main tables.

What this means in practice (my note): when you build a sample, take the `_supp` solution where one exists for a `source_id`, and the main table otherwise. Counting only the main table gives a sample with a hole at the bright end and some wrong solutions at $G$ 11 to 13. The `_supp` run added, for example, 3 243 OrbitalAlternative solutions and 8 804 new AstroSpectroSBx combinations. Note also that `nss_resolved_pair_supp` still misses the 274 pairs with primary brighter than $G = 7$.

## Source
- Filter description p. 587 to p. 588; epoch flags issue p. 590; Table 11.7 p. 615; resolved-pair known issue p. 648; combined caveats p. 738 to p. 739.

## See Also
- [[07_Non-Single_Stars]]
- [[Gaia DR4 non-single star tables and solution types, from nss_two_body_orbit to nss_resolved_pair]]
- [[TUWE, the transit unit-weight error that inflates binned along-scan uncertainties in Gaia DR4 NSS processing]]
- [[Gaia_DR4_MOC]]
