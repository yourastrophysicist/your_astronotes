---
layout: "default"
title: "Gaia DR4 content in numbers and the multi-pipeline gaia_source curation"
---
# Gaia DR4 content in numbers and the multi-pipeline gaia_source curation

Gaia Data Release 4 (DR4) covers the first 66 months (5.5 years) of nominal science operations, from July 25, 2014 to January 20, 2020, including six months of reverse precession scanning law starting in August 2019 (p. 1, p. 6). Compared to Gaia DR3 (34 months), the doubled baseline yields theoretical precision gains of $\sqrt{2}$ in parallax and $2\sqrt{2}$ in proper motion (observed median factors of 0.72 and 0.38 across $G = 6$ to $20$) and shifts the reference epoch to J2017.5 TCB (p. 1, p. 7, p. 8).

The release scales to 117 distinct data products (96 TAP tables and 21 DataLink array products in DPACP-297; 120 TAP tables in the GEA namespace) organised into four levels: DL1 pixel data, DL2 full epoch time series, DL3 source-level summaries, and DL4 modelled astrophysical products (p. 3). Key counts across the catalogue include:

- **Working catalogue (`all_source_astrometry`):** 2 793 009 568 sources down to $G \sim 23$ (1.85 billion 6p solutions, 865 million 2p solutions, and 73 million prior/IDU solutions preserving time series) (p. 7).
- **Curated main table (`gaia_source`):** 2 000 033 276 reliable sources (p. 11).
- **Photometry, XP, and RVS:** 2.8 billion epoch photometry series, 1.8 billion mean XP spectra (now B-spline coefficients, replacing Hermite functions), 2.1 billion epoch XP spectra, 250 million mean RVS spectra and RVs (85 million reliable), 6.9 billion epoch RVS spectra, and 1.4 billion epoch RVs for 40 million sources (p. 12 to p. 14).
- **High-level science:** 33 million non-single star entries (5.9 million two-body orbits, 3.5 million accelerations, 23 million resolved pairs), 1 billion stellar APs, 281 million variable sources, 5.37 million QSO and 8.12 million galaxy candidates, and 436 551 Solar System objects (p. 15 to p. 19).

![gdr4 p297 overview](../../assets/images/gdr4_p297_overview.png)
*Fig. 1 of DPACP-297, p. 3. The four-level Gaia DR4 data product architecture (DL1 to DL4) and specialised image products.*

A major structural change from DR3 is that `gaia_source` is no longer a homogeneous single-pipeline table. The Source Consolidator (SCON) cross-identifies IDU, SEAPipe, and crowded-field (SIF-CF) identifiers and applies a precedence hierarchy to populate `gaia_source` (p. 20, p. 21):

- **Astrometry:** NSS > SEAPipe/SIF-CF > AGIS (tracked by `astrometry_origin`).
- **Photometry:** Variability models (Cepheids, RR Lyrae, eclipsing binaries, LPVs) > PhotPipe > IDU `raw_g_mean_mag`.
- **Radial velocity:** Cepheid/RR Lyrae models > NSS systemic > LIA systemic > single-star RVS.

Because `gaia_source` mixes seven astrometric pipelines (Table 1 of DPACP-215, p. 7), users requiring a strictly homogeneous, DR3-like catalogue should instead join `all_source_astrometry`, `all_source_photometry`, and `all_source_rvs` (yielding 1 970 508 475 rows, p. 14).

## Source
- DPACP-297: time baseline, four-level architecture, catalogue counts, and SCON curation precedence pp. 1 to 21.
- DPACP-215: exact `gaia_source` row count and seven astrometric pipelines p. 7, p. 11.
- DPACP-209: homogeneous `all_source_*` emulation p. 14.

## See Also
- [[DPACP-297_Content_and_Properties]]
- [[DPACP-215_Catalogue_Validation]]
- [[Cross-pipeline validation caveats in Gaia DR4 astrometry, photometry, and APs]]
- [[all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4]]
- [[01_Introduction_to_Gaia_DR4]]
- [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
- [[Gaia_DR4_MOC]]
- 2026-12-07 Exoplanets L20
