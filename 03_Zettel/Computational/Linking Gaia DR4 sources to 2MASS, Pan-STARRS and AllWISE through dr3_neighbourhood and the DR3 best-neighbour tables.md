---
layout: "default"
title: "Linking Gaia DR4 sources to 2MASS, Pan-STARRS and AllWISE through dr3_neighbourhood and the DR3 best-neighbour tables"
---
# Linking Gaia DR4 sources to 2MASS, Pan-STARRS and AllWISE through dr3_neighbourhood and the DR3 best-neighbour tables

Gaia DR4 ships **no pre-computed cross-match tables to external catalogues**. To attach infrared or optical survey photometry (2MASS, Pan-STARRS1, AllWISE) to DR4 sources inside the Gaia Archive, bridge from `gaiadr4.gaia_source` through `gaiadr4.dr3_neighbourhood` to the existing `gaiadr3.*_best_neighbour` tables:

```sql
SELECT gs4.source_id AS dr4_source_id,
       xm.source_id AS dr3_source_id,
       xm.original_ext_source_id
FROM gaiadr4.gaia_source AS gs4
JOIN gaiadr4.dr3_neighbourhood AS dr4_dr3
  ON gs4.source_id = dr4_dr3.source_id
JOIN gaiadr3.tmass_psc_xsc_best_neighbour AS xm
  ON dr4_dr3.dr3_source_id = xm.source_id
WHERE probable_match = '1'
```

Using `probable_match = '1'`, the fraction of DR3 best-neighbour entries that fail to find a DR4 counterpart is small: 0.87% for Pan-STARRS, 0.62% for 2MASS, and 0.63% for AllWISE. Multiple DR4 matches to the same DR3 entry occur only at the $10^{-5}$ level. Because `source_id` changed between DR3 and DR4 for 2.9% (Pan-STARRS), 3.6% (2MASS), and 3.0% (AllWISE) of these stars, bridging via `dr3_neighbourhood` recovers millions of matches that a direct join on `source_id` would lose.

If higher completeness is needed (for instance for variable stars that fail the $-0.25 \le \Delta G \le 0.35$ mag cut), replacing `probable_match = '1'` with `angular_distance < 60` lowers the unmatched fractions to 0.53% (Pan-STARRS), 0.36% (2MASS), and 0.43% (AllWISE), at an unquantified cost to purity.

## Source
- Gaia DR4 documentation, release 1.0: chapter 20 (doc p. 1422 to doc p. 1424).

## See Also
- [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
- [[The dr3_neighbourhood table and the probable_match rule for linking Gaia DR4 sources to DR3]]
- [[Gaia source_id encodes a HEALPix level-12 pixel and is not stable between data releases]]
- [[Gaia_DR4_MOC]]
