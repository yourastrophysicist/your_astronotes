---
layout: "default"
title: "Gaia DR4 NSS supplementary tables (_supp) and why bright-star queries must union them"
---
# Gaia DR4 NSS supplementary tables (_supp) and why bright-star queries must union them

In Gaia DR4, five core Non-Single Star (NSS) TAP tables have companion `_supp` tables with identical column schemas:
- `nss_two_body_orbit` and `nss_two_body_orbit_supp`
- `nss_acceleration_astro` and `nss_acceleration_astro_supp`
- `nss_multiple_orbits` and `nss_multiple_orbits_supp`
- `nss_resolved_pair` and `nss_resolved_pair_supp`
- `nss_masses` and `nss_masses_supp`

Towards the end of Gaia DR4 production, DPAC discovered that a subset of valid NSS solutions (disproportionately affecting bright stars) had been missed by the nominal workflow. Rather than regenerating the main catalogue tables, those recovered solutions were published in the five `_supp` tables so that the release remains complete.

Because a standard query against `gaiadr4.nss_two_body_orbit` or `gaiadr4.nss_masses` silently omits every row in the `_supp` companion, any completeness-sensitive study (especially bright-star exoplanet and astrometric binary searches) must `UNION ALL` each main table with its `_supp` counterpart before joining to `gaia_source` or `gaia_exoplanet_candidates`:

```sql
-- untested
SELECT source_id, solution_type, period, semi_major_axis
FROM gaiadr4.nss_two_body_orbit
UNION ALL
SELECT source_id, solution_type, period, semi_major_axis
FROM gaiadr4.nss_two_body_orbit_supp
```

## Source
- Gaia DR4 documentation, release 1.0 (ESA/DPAC, 2026), Section 25.10: `nss_acceleration_astro_supp` (doc p. 2192), `nss_masses_supp` (p. 2201), `nss_multiple_orbits_supp` (p. 2223), `nss_resolved_pair_supp` (p. 2253), and `nss_two_body_orbit_supp` (p. 2280).

## See Also
- [[15_Datamodel_Key_Tables]]
- [[Gaia DR4 Performance Verification tables, peer-reviewed convenience catalogues including gaia_exoplanet_candidates]]
- [[Low-mass and exoplanet candidate HRD probabilities in Gaia DR4 nss_masses, how a planet candidate is flagged]]
- [[Gaia_DR4_MOC]]
