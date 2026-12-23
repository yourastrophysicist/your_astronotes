---
layout: "default"
title: "Gaia ESA Archive access in DR4, TAP and ADQL for tables, DataLink for epoch products and bulk Parquet download"
---
# Gaia ESA Archive access in DR4, TAP and ADQL for tables, DataLink for epoch products and bulk Parquet download

The Gaia ESA Archive (GEA) separates DR4 data access into three complementary channels depending on data structure and volume:

1. **TAP + ADQL (plain catalogue tables):** serves all tabular catalogues (prefixed with `gaiadr4.` in ADQL, e.g. `gaiadr4.gaia_source`, `gaiadr4.nss_two_body_orbit`). DR4 upgrades to ADQL 2.1, migrates the back-end to a massively parallel processing (MPP) database, and adds user-defined functions (`gaia_phot_bp_rp_excess_factor_corr`, `ivo_epoch_prop`, `ivo_to_jd`, etc.). Accessible via web GUI, command line, `astroquery.gaia`, TOPCAT, `pyVO`, and ESA Datalabs.
2. **IVOA DataLink (21 non-tabular products):** serves epoch astrometry, epoch photometry, mean and epoch XP/RVS spectra, epoch images, and MCMC samples, backed by Parquet files. DataLink uses three linking keys: `source_id` (check availability in `all_source_flags`), `transit_id` (from 10 specific TAP tables such as `ap_xp_epoch` and `sso_observation`), or `image_id` (from `crowded_field_image_summary`). Choose `DATAMODEL_GAIA` or `DATAMODEL_STANDARD`; the old `COMBINED` structure is deprecated in DR4.
3. **Bulk-download repository (VOParquet on CDN):** serves Apache Parquet files with embedded VOTable headers, partitioned hierarchically by `source_id` (HEALPix-based) for local DuckDB queries or ESA Datalabs analysis. Because it is an object store, `wget --recursive` fails; use the official curl script (`./bulk_download.sh "gdr4/gaia_source/"`). The six largest epoch products (`epoch_astrometry` 75 TB, `epoch_image` 136 TB, `epoch_photometry_ccd` 29 TB, `xp_epoch_spectrum` 144 TB, `xp_epoch_crowding` 1 TB, `rvs_epoch_spectrum` 58 TB) are excluded from HTTP bulk download and require SFTP access via the Gaia Helpdesk.

## Source
- Gaia DR4 documentation, release 1.0: chapter 23 (doc p. 1628 to doc p. 1632).

## See Also
- [[14_Gaia_ESA_Archive_and_Performance_Verification]]
- [[01_Introduction_to_Gaia_DR4]]
- [[Epoch astrometry in Gaia DR4, per-transit local plane coordinates that let you refit the astrometry yourself]]
- [[Gaia_DR4_MOC]]
