---
layout: "default"
title: "What is new in Gaia DR4 compared with DR3, 66 months, epoch data for everything and a consolidated gaia_source"
---
# What is new in Gaia DR4 compared with DR3, 66 months, epoch data for everything and a consolidated gaia_source

Gaia DR4 is the first release to deliver all data products originally planned for the nominal mission. It spans 66 months (25 July 2014 to 20 January 2020, segments 0 to 6), nearly doubling the 34-month baseline of DR3 (segments 0 to 3), and shifts the reference epoch to J2017.5 (TCB) = JD 2457 936.875.

Three structural changes separate DR4 from earlier releases:

1. **Epoch data for all processed sources (~426 TB total):** DR4 publishes the individual observations underlying every catalogue entry through IVOA DataLink (21 non-tabular products), including `epoch_astrometry`, `epoch_photometry`, `epoch_photometry_ccd`, `rvs_epoch_parameters_single/double`, `xp_epoch_spectrum`, `rvs_epoch_spectrum`, and `epoch_image`.
2. **All-source tables alongside a consolidated `gaia_source`:** products cover ~2.8 billion processed sources in homogeneous single-pipeline tables (`all_source_astrometry`, `all_source_photometry`, `all_source_rvs`, `all_source_flags`). Meanwhile, `gaia_source` (~2.0 billion sources with high-quality astrometry and photometry) is consolidated across pipelines: a non-single-star orbit, SEAPipe, or crowded-field solution can replace the default AGIS single-star astrometry.
3. **Expanded science catalogues:** 85 million valid radial velocities, ~1 billion astrophysical parameters with 20 chemical species, 281.1 million `VARIABLE` stars (46.5 million with a best class), 5.90 million two-body orbits (`nss_two_body_orbit`), and the first large astrometric exoplanet candidate catalogue (`gaia_exoplanet_candidates`, 9595 entries).

## Source
- Gaia DR4 documentation, release 1.0: executive summary (doc p. 2 to doc p. 9) and Table 1.9 (doc p. 126).

## See Also
- [[01_Introduction_to_Gaia_DR4]]
- [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]]
- [[Epoch astrometry in Gaia DR4, per-transit local plane coordinates that let you refit the astrometry yourself]]
- [[Gaia ESA Archive access in DR4, TAP and ADQL for tables, DataLink for epoch products and bulk Parquet download]]
- [[Gaia_DR4_MOC]]
