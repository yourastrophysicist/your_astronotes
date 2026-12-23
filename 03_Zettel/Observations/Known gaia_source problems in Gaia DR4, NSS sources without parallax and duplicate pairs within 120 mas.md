---
layout: "default"
title: "Known gaia_source problems in Gaia DR4, NSS sources without parallax and duplicate pairs within 120 mas"
---
# Known gaia_source problems in Gaia DR4, NSS sources without parallax and duplicate pairs within 120 mas

Consolidating `gaia_source` across multiple DPAC pipelines introduced several documented bugs that must be worked around in DR4 queries (chapter 18.4.2 and chapter 19):

1. **NSS sources missing parallax and proper motion (~3 million sources):** all 2 995 624 `JerkColour` solutions, 539 790 `OrbitalPoorlyConstrained` solutions, and 1 108 `AstroSpectroSB2` solutions have null `parallax`, `pmra`, and `pmdec` in `gaia_source` even though NSS astrometry superseded AGIS. Always read their astrometry directly from `nss_acceleration_astro` and `nss_two_body_orbit`.
2. **Duplicate pairs within 120 mas:** `gaia_source` adopts 120 mas as its hard resolution limit, yet ~88 thousand SEAPipe and crowded-field (CF) sources matched to each other (but not to the nominal cross-match) survive as close duplicate pairs, some CF pairs with zero separation.
3. **Missing SEAPipe/CF winners (~3 million sources):** about 3 million sources whose better SEAPipe/CF astrometry was the loser of an AGIS duplicate pair were dropped from `gaia_source`.
4. **Flag mismatches against `all_source_*`:** `unreliable_astrometry` differs between `gaia_source` and `all_source_astrometry` for 92 554 sources (88 239 true in `gaia_source` only, 4 315 vice versa) because consolidated $G$ was used; prefer the `gaia_source` flag (same for `tentative_parallax_bias`). Conversely, ~33 thousand sources have `unreliable_g_photometry = false` in `gaia_source` but flagged in `all_source_photometry`, where the latter is believed correct.
5. **Extreme `nss_multiple_orbits` errors:** 294 of 16 681 sources have correlation coefficients far outside $[-1, 1]$, and 19 with astrometric errors up to $10^{10}$ mas still entered `gaia_source`.
6. **SEAPipe `matched` bug:** `gaia_source_environment.matched` reports 32 753 330 unmatched sources, whereas 7 965 000 of them do have a match in `all_source_match`.

## Source
- Gaia DR4 documentation, release 1.0: sections 18.3, 18.4.2, and 19.5 (doc p. 1344, doc p. 1362 to doc p. 1363, doc p. 1385, doc p. 1649).

## See Also
- [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
- [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]]
- [[Gaia_DR4_MOC]]
