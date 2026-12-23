---
layout: "default"
title: "The dr3_neighbourhood table and the probable_match rule for linking Gaia DR4 sources to DR3"
---
# The dr3_neighbourhood table and the probable_match rule for linking Gaia DR4 sources to DR3

Because Gaia DR3 and DR4 are formally independent releases, matching them on `source_id` alone fails for the 3.02% of sources whose identifiers changed during IDU-04 merges and splits. Instead, DR4 provides `dr3_neighbourhood` (2 448 832 159 rows), a 2-arcsec cone search around every DR4 source after linearly propagating DR4 positions backward by 1.5 yr from J2017.5 to the DR3 epoch J2016.0.

No unique one-to-one best-neighbour table was built. Each candidate pair carries `source_id` (DR4), `dr3_source_id`, `angular_distance` (mas), `magnitude_difference` ($G_\mathrm{DR4} - G_\mathrm{DR3}$, mag), `proper_motion_propagation` (boolean), and `probable_match` (boolean). A pair has `probable_match = 'true'` (or `'1'` in ADQL) when both conditions hold:
- $\text{angular\_distance} < 60\ \mathrm{mas}$ (placed well before the ~120 mas crossover where spurious pairs outnumber genuine ones), and
- $-0.25 \le G_\mathrm{DR4} - G_\mathrm{DR3} \le 0.35\ \mathrm{mag}$ (asymmetric around the ~0.02 mag offset peak).

Out of 1 811 709 771 DR3 `gaia_source` rows, 1 789 319 199 (98.76%) get a probable DR4 match: 1 734 668 258 (95.75%) keep the same `source_id` and 54 667 271 (3.02%) change it. Exactly 33 639 DR3 sources have two probable DR4 matches (and 61 have three or four), often high-proper-motion pairs (~100 mas yr$^{-1}$) resolved by DR4. **Caveat for exoplanet hosts:** `dr3_neighbourhood` uses linear proper motion only, so non-linear orbital or accelerating motion in NSS sources can occasionally cause `probable_match` to fail.

![gdr4 doc13 dr3 angdist](../../assets/images/gdr4_doc13_dr3_angdist.png)
*Fig. 21.1 of the DR4 documentation, p. 1427. Proper-motion-corrected DR4-DR3 separations; the 60 mas cut sits before spurious counterparts dominate near 120 mas.*

## Source
- Gaia DR4 documentation, release 1.0: chapter 21 (doc p. 1425 to doc p. 1428) and datamodel 25.7.1 (doc p. 2087 to doc p. 2088).

## See Also
- [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
- [[Gaia source_id encodes a HEALPix level-12 pixel and is not stable between data releases]]
- [[Linking Gaia DR4 sources to 2MASS, Pan-STARRS and AllWISE through dr3_neighbourhood and the DR3 best-neighbour tables]]
- [[Gaia_DR4_MOC]]
