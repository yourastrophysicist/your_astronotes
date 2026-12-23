---
layout: "default"
title: "Gaia cross-match, linking detections to sources and why wrong matches give spurious astrometry"
---
# Gaia cross-match, linking detections to sources and why wrong matches give spurious astrometry

AGIS does not decide which CCD detections belong to the same star; it takes a match table from pre-processing that assigns exactly one source link to each detection. Over the mission, this means linking on the order of $10^{11}$ detections. A preliminary cross-match runs daily in IDT, while the final cross-match used for the release runs cyclically in IDU on all accumulated data.

The IDU cross-match operates in three stages:
1. **Detection Processor**: processes detections in time order, computes sky coordinates, and builds candidate source links.
2. **Sky Partitioner**: groups related detections into isolated spatial clusters so they can be solved independently.
3. **Match Resolver**: resolves duplicates, merges split sources, and creates new source entries where needed.

Two algorithmic upgrades improved crowded regions and fast-moving stars. EDR3 introduced hierarchical clustering with a linear motion model so high proper-motion stars are not split across epochs. DR4 adds close-pair resolution using RANSAC on transformed coordinates, allowing fainter detections near bright stars that were previously discarded as spurious to be recovered as genuine sources. Along with on-ground multi-source detection in IDU, this reduced the duplicate-source radius from 0.18 arcsec in DR3 to 0.12 arcsec in DR4.

When the cross-match assigns detections from two different stars, diffraction spikes, or background noise to a single `source_id`, AGIS tries to fit a single rectilinear trajectory through unrelated sky positions. The result is a spurious astrometric solution, often with a wildly wrong parallax or proper motion. Because DR4 publishes the full source list in `all_source_astrometry`, it includes a new `spurious_class` field to classify spurious candidates, and `unreliable_astrometry` flags inconsistent cross-match solutions among high-confidence 6-parameter sources.

## Source
- DR4 documentation, chapter 3: cross-match overview and three stages pp. 241 to 242, RANSAC close-pair resolution and `spurious_class` pp. 252 to 253.
- DR4 documentation, chapter 4: duplicate radius reduction and `unreliable_astrometry` pp. 363 to 364.

## See Also
- [[02_Simulated_Data_and_Pre-processing]]
- [[03_Astrometric_Processing_AGIS]]
- [[Gaia image parameter determination, maximum-likelihood LSF fit for transit time, flux and background]]
- [[all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4]]
- [[Gaia_DR4_MOC]]
