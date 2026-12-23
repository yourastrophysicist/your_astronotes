---
layout: "default"
title: "Gaia DR4 archive access, VOParquet bulk download, DataLink, and Icepeek"
---
# Gaia DR4 archive access, VOParquet bulk download, DataLink, and Icepeek

The Gaia ESA Archive (GEA) for DR4 hosts **426 TB** across **120 TAP tables** (in the `gaiadr4` namespace) and **21 DataLink array products**, backed by a column-oriented PostgreSQL MPP cluster with Q3C and pgSphere spatial indexes (p. 2, p. 12, p. 14). Because columnar storage reads only requested columns, `gaia_source_lite` is discontinued, and users should never run `SELECT *` in ADQL (p. 12, p. 15).

### Authentication and DataLink upgrades
Self-registering for an authenticated GEA account dramatically expands working limits compared to anonymous access (Table 1, p. 7):
- Async query timeout increases from **1 min to 120 min**.
- Maximum returned rows rises from **50 000 to unlimited**.
- DataLink batch size increases from **50 to 5 000 sources per query**.
- Persistent storage adds **20 GB** for job results and **1 GB** for user tables (note: uploaded tables expand $> 10\times$ in database quota, and VOSpace is discontinued).

DataLink now links its 21 products not only by `source_id`, but also by `transit_id` and `image_id`. Serialisation names changed from `RAW` and `INDIVIDUAL` to `DATAMODEL_GAIA` and `DATAMODEL_STANDARD` (with FITS plus `DATAMODEL_STANDARD` used exclusively for `crowded_field_image` and `residual_image`) (p. 3, p. 12). Key ADQL user-defined functions include `GAIA_HEALPIX_INDEX(n, source_id)`, `GAIA_PHOT_BP_RP_EXCESS_FACTOR_CORR(..., 'DR4')`, `IVO_EPOCH_PROP_POS(...)`, and `IVO_SIMBADPOINT(...)` (p. 3, p. 9).

### VOParquet bulk download, golden sample, and Icepeek
DR4 replaces ECSV bulk downloads with **Apache VOParquet** files served over a CDN (download via the provided `bulk_download.sh` curl script, not `wget --recursive`). Full `gaia_source` is **586 GB** and `gaia_source_with_rv` (84 325 724 rows) is **29 GB** (p. 5, p. 16). Files are partitioned into **1 788 adaptive HEALPix tiles** (orders 2 to 6, capped at 3.5 million `all_source_astrometry` rows per tile and $\le 300\ \mathrm{MB}$ per Parquet file), natively interoperable with HATS/LSDB via `healpix29` (p. 6, p. 17).

The six full epoch datasets (367 TB total) are omitted from public CDN bulk download and replaced by a **34 TB golden sample** ($G \le 16$ for astrometry, photometry, and XP, ~77.3M sources; $G_{\mathrm{RVS}} \le 14$ for RVS, ~35.5M sources). To analyse the full 426 TB without downloading it, users can mount the Parquet store directly inside **ESA Datalabs** (p. 7, p. 16). Finally, `Icepeek` exposes static Apache Iceberg metadata via REST for PyIceberg, DuckDB, and Spark, locating a single source inside `xp_epoch_spectrum` (119 TB across 397 735 files) in tens of milliseconds and reading it in ~100 ms (p. 18).

### Practical query rules
- Pre-computed external cross-matches are absent in DR4; bridge via `gaiadr4.dr3_neighbourhood` (`probable_match = '1'`) to `gaiadr3.*_best_neighbour` (Appendix D, p. 14).
- Chunk massive queries using `random_index` (`gaia_source`) or `random_index_as` (`all_source_*`), avoid integer division (`1/3600 = 0`), and put the smaller table first in `DISTANCE` joins (p. 14, p. 15).

## Source
- DPACP-209: protocols, quotas, VOParquet repository, golden sample, ADQL pitfalls, and Icepeek pp. 2 to 18.

## See Also
- [[DPACP-209_The_Gaia_ESA_Archive]]
- [[DPACP-297_Content_and_Properties]]
- [[14_Gaia_ESA_Archive_and_Performance_Verification]]
- [[Gaia_DR4_MOC]]
