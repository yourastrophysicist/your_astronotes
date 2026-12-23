---
layout: "default"
title: "Gaia source_id encodes a HEALPix level-12 pixel and is not stable between data releases"
---
# Gaia source_id encodes a HEALPix level-12 pixel and is not stable between data releases

Every Gaia source is labelled by a 64-bit integer `source_id` that is not an arbitrary serial number: its upper bits encode the nested HEALPix level-12 sky pixel, followed by a Data Processing Centre (DPC) code, a 25-bit running number, and a component number. Because `source_id` encodes sky position, the DR4 Parquet bulk-download repository partitions files hierarchically by `source_id`, allowing fast sky-region lookups.

In DR4, several pipelines create their own `source_id` values with distinct bit patterns: main cross-match (`all_source_astrometry`), crowded-field (`crowded_field_source`), and very-bright-star ids are even, whereas SEAPipe (`gaia_source_environment`) and GravLens (`grav_lens_component`) component ids are odd and reuse the parent's running number.

In practice, `source_id` is **only unique within a single data release** and is not guaranteed to persist from DR3 to DR4. Each release re-runs the cross-match (IDU), which merges, splits, and creates sources (in DR4, IDU-04 created 463.6 million new sources, 7.27 million from merges, and 111.4 million from splits). Among DR3 sources with a probable DR4 match, 54 667 271 (3.02%) have a different `source_id` in DR4. Never join DR3 and DR4 tables directly on `source_id`; always go through `dr3_neighbourhood`.

![gdr4 doc13 sourceid bits](../../assets/images/gdr4_doc13_sourceid_bits.png)
*Fig. 18.1 of the DR4 documentation, p. 1343. Bit layout of the 64-bit `source_id` across Gaia DR4 processing pipelines.*

## Source
- Gaia DR4 documentation, release 1.0: section 18.3 (doc p. 1341 to doc p. 1343), chapter 21 (doc p. 1425 to doc p. 1426), and datamodel 25.1.1 (doc p. 1646).

## See Also
- [[01_Introduction_to_Gaia_DR4]]
- [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
- [[The dr3_neighbourhood table and the probable_match rule for linking Gaia DR4 sources to DR3]]
- [[Host star designations from catalogues, HD, Gaia, 2MASS, KIC, KOI and the PLATO input catalogue]]
- [[Gaia_DR4_MOC]]
