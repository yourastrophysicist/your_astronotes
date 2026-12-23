---
layout: "default"
title: "14_Gaia_ESA_Archive_and_Performance_Verification"
---
# 14_Gaia_ESA_Archive_and_Performance_Verification

Gaia DR4 documentation, release 1.0 (ESA/DPAC, 2026), Part V, chapters 23 (Gaia ESA Archive) and 24 (Performance verification).
Reference index [[Gaia_DR4_MOC]]

> **Source check (2026-12-03, pass 2).** Read in full: chapter 23 (doc pp. 1628-1632) and chapter 24 (doc pp. 1633-1643). For the archive background that chapter 23 points to, also read Sect. 18.4.2 known issues and all of Sect. 18.5 (filtering, partitioning, file format, Table 18.19 counts) (doc pp. 1363-1374). Chapters 23 and 24 contain no figures; the figures below are existing crops from the Performance Verification papers that chapter 24 summarises, credited to their papers. Page links are PDF pages (printed page + 8). The companion paper is [[DPACP-209_The_Gaia_ESA_Archive]].

## Why this matters
Before writing any script for a DR4 thesis you need three facts from these chapters. Catalogue tables are behind TAP/ADQL, and epoch data (astrometry, light curves, spectra) are behind DataLink, keyed by `source_id`, `transit_id` or `image_id`. The bulk repository is VOParquet partitioned by the HEALPix pixel inside `source_id`, minus the six largest epoch products. And the Performance Verification (PV) tables, including `gaia_exoplanet_candidates`, are peer-reviewed convenience tables that did not pass the internal DPAC validation. Chapter 24 is also the shortest route to the headline numbers of the 14 PV papers.

## Part A. Chapter 23: the Gaia ESA Archive

### A.1 Introduction (23.1)
- The ESAC Science Data Centre (ESDC) designs, runs and preserves all ESA science archives (astronomy, planetary, heliophysics). It has run the Gaia ESA Archive (GEA) since DR1 in 2016 (doc p. 1628).
- Three design goals: (i) discovery, access, exploitation and preservation of Gaia products; (ii) the central repository where DPAC validates each product before release; (iii) distribution to partner and affiliate data centres.
- Built on IVOA protocols: TAP for "plain" catalogue tables, DataLink for complex products (light curves, spectra, epoch astrometry, MCMC samples). In chapter 25 every product heading says `[TAP]` or `[DataLink]` (see [[15_Datamodel_Key_Tables]]).
- Six access routes, plus ESASky for a subset:

| # | Route | Typical use |
|---|---|---|
| i | web GUI | basic search, ADQL console, visualisation |
| ii | command line | `curl` against the TAP+ and DataLink endpoints |
| iii | `astroquery.gaia` | Python scripts and notebooks |
| iv | bulk-download repository | whole tables as VOParquet |
| v | VO tools (TOPCAT, pyVO) | interactive or scripted VO access |
| vi | ESA Datalabs | run code next to the full file repository |

See [[Gaia ESA Archive access in DR4, TAP and ADQL for tables, DataLink for epoch products and bulk Parquet download]].

### A.2 Tabular data, TAP (23.1.1)
- ADQL is SQL plus spherical geometry (`CIRCLE`, `DISTANCE`, `OVERLAPS`, `CONTAINS`) (doc p. 1629).
- The main table `gaia_source` holds about **2 billion** sources with high-quality astrometry **and** photometry (Sect. 18.4). New in DR4: its parameters are **consolidated** from several processing modules so that the best-suited model is used for each source, for example a binary model instead of the single-star model. See [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]].
- `source_id` is present in every source-based table, so any tables can be joined in one query. In ADQL all DR4 tables take the prefix `gaiadr4.` (doc p. 1644).

### A.3 Non-tabular data, DataLink (23.1.2)
DataLink serves **21** non-tabular products: epoch photometry, mean and epoch BP/RP and RVS spectra, epoch images and astrometry, crowded-field images, MCMC samples (doc p. 1629). Three linking parameters:

| Key | Workflow | Where the key lives |
|---|---|---|
| `source_id` | select sources (for example on `gaia_source`), then fetch products; availability of most products is flagged in `all_source_flags` | all source-based tables |
| `transit_id` | select transits (for example on `ap_xp_epoch`), then fetch | only `ap_rvs_epoch`, `ap_xp_epoch`, `grav_lens_observation`, `grav_lens_outlier`, `onboard_detection_af_xp`, `onboard_detection_rvs`, `rvs_transit_description`, `science_alerts`, `sso_alerts`, `sso_observation` |
| `image_id` | select images on `crowded_field_image_summary`, then fetch `crowded_field_image` | crowded-field tables (chapter 9) |

- Serialisations: `DATAMODEL_GAIA` (formerly `RAW`) and `DATAMODEL_STANDARD` (formerly `INDIVIDUAL`). The archive help pages explain how to use DataLink for samples larger than **5000** sources (doc p. 1629).
- The full list of the 21 products with retrieval types and suggested "mother" tables is in Appendix E of [[DPACP-209_The_Gaia_ESA_Archive]].

### A.4 Changes for DR4 (23.2)
#### A.4.1 Selected new features (23.2.1)
| Area | Change | Page |
|---|---|---|
| TAP/ADQL | ADQL 2.1 | 1630 |
| TAP/ADQL | UDFs `gaia_phot_bp_rp_excess_factor_corr` and IVO UDFs `ivo_epoch_prop`, `ivo_geom_transform`, `ivo_to_jd`, `ivo_to_mjd`, `ivo_normal_random`, `ivo_simbadpoint`, `ivo_histogram` | 1630 |
| TAP/ADQL | rich metadata in TAP job output; tables sorted by schema and table index for discovery in TOPCAT | 1630 |
| DataLink | rich metadata in DataLink output | 1630 |
| DataLink | DR3 epoch photometry re-serialised per "Time Series: Annotation of light curves in VOTable (v0.1)" | 1630 |
| DataLink | `COMBINED` structure deprecated (scaling with more, larger products) | 1630 |
| DataLink | service descriptors let VO clients such as TOPCAT fetch products by `source_id` | 1630 |
| Web GUI | Single-object Visualisation Tool (SoVT) | 1630 |
| Web GUI | basic search sorted by projected angular separation; case-insensitive; resolves Gaia designations | 1630 |
| Web GUI | footer links to privacy, cookie, terms and conditions | 1630 |
| Astroquery | enhancements and fixes; better user-table deletion; blocks user-table names that are reserved ADQL words; archive banners pushed to users | 1630 |
| Back end | single-instance database replaced by a massively parallel processing (MPP) database | 1631 |
| Back end | DataLink products served from Parquet files in a file repository instead of a database | 1631 |
| Other | licence files in the bulk repository; standard authentication so registered users can log in from VO tools | 1631 |

#### A.4.2 External catalogues added (23.2.2)
| Archive table | Content |
|---|---|
| `external.gaia_eso_survey` | Gaia-ESO Public Spectroscopic Survey, version 5.1 |
| `external.xgboost_table1`, `external.xgboost_table2` | data-driven metallicities for 175 million stars from XP spectra (Andrae et al. 2023b) |
| `external.catwise2020` | CatWISE2020 |
| `external.lamost_dr9_lrs`, `external.lamost_dr9_mrs` | LAMOST DR9 low- and medium-resolution surveys |

(doc p. 1631) The complete list of external catalogues per namespace is in [[DPACP-209_The_Gaia_ESA_Archive]] Appendix C.

#### A.4.3 Bulk-download repository (23.2.3)
- A public folder with all DR4 products (and all earlier releases) except the six most voluminous epoch products. Served through a CDN; the files are identical to those ingested in the archive (doc p. 1631).
- Basic unit: an Apache Parquet file holding many sources, with VOParquet metadata (Sect. 18.5.4). Source-based products are partitioned hierarchically by `source_id` to keep file sizes roughly constant (Sect. 18.5.3). Since `source_id` encodes the HEALPix index, the folder structure allows semi-efficient cone searches.
- Use cases: DuckDB on a local partial download; direct access from ESA Datalabs.
- Object store, so `wget --recursive` does not work. Use the curl script: `./bulk_download.sh "gdr4/gaia_source/"` for the full `gaia_source` ("just below 600 GB").
- The six missing epoch products, available by SFTP on request to the Gaia Helpdesk:

| Product | Size in Sect. 23.2.3 | Size in Table 18.19 | Rows (Table 18.19) |
|---|---|---|---|
| `epoch_astrometry` | 75 TB | 62 TB | 129 625 750 708 |
| `epoch_image` | 136 TB | 113 TB | 129 754 155 338 |
| `epoch_photometry_ccd` | 29 TB | 23 TB | 121 845 163 512 |
| `xp_epoch_spectrum` | 144 TB | 119 TB | 121 070 897 406 |
| `xp_epoch_crowding` | 1 TB | 1.1 TB | 62 849 341 218 |
| `rvs_epoch_spectrum` | 58 TB | 49 TB | 6 910 785 949 |
| **Total** | **443 TB** (my sum) | **367 TB** (my sum) | |

(doc p. 1631, doc pp. 1371-1374) The two sets of sizes disagree by about 20% for every product. Table 18.19 says its sizes are SI units of the Parquet files only, and DPACP-209 quotes 367 TB, so Table 18.19 is the consistent pair. Chapter 23 may quote a different unit or include ancillary files; check before citing either. In the public repository these products are replaced by bright "golden samples" (34 TB, $G \le 16$ or $G_\mathrm{RVS} \le 14$; [[DPACP-209_The_Gaia_ESA_Archive]] Table G.1).

### A.5 Background from Sect. 18.5: how the archive files are built
Chapter 23 points to Sect. 18.5 for partitioning and file format. This is what you need to know to use the bulk files sensibly.

#### A.5.1 Data preparation (18.5.1)
- All tables processed together must share the same partitioning and be sorted by the join key inside each partition, so the pipeline can do a **sort merge join** across billions of rows (doc p. 1364).
- Each input ensemble passes through a "factory" (how many outputs), "converters" (field mapping) and "updaters" (last corrections from other tables). One updater fills the flags in `all_source_flags` according to whether an output exists for a given `source_id` (doc p. 1365). That is why `all_source_flags` is the reliable place to check whether a DataLink product exists.
- Writers produce Parquet with a data-free VOTable describing the table, at most a set number of objects per file, all objects with the same key in the same file, target about **300 MB** per file (doc p. 1366).

#### A.5.2 Data filtering (18.5.2)
- Quality versus completeness is solved with two main tables: `gaia_source` (best data of high-quality sources, from consolidation) and `all_source_astrometry` (maximum completeness, low quality flagged instead of removed). Filtering happens almost only in `gaia_source`; other tables only lose empty records (doc p. 1366).
- Because a `gaia_source` row needs both eligible astrometry and eligible photometry, nearly **9 million** sources with good astrometry but no eligible photometry and nearly **41 million** with good photometry but no AGIS astrometry are absent from `gaia_source`.
- "Good astrometry" for AGIS and crowded-field solutions: error-ellipse semi-major axis below **100 mas**; not flagged "not converged"; at least **5** observations. AGIS spurious or duplicate sources are removed. Astrometry from other pipelines chosen by consolidation is always considered good.
- "Good photometry": PhotPipe photometry updated in the last cycle (relative to DR3); alternative photometry chosen by consolidation is not filtered (doc pp. 1366-1367).

#### A.5.3 Partitioning (18.5.3)
**Source-based tables** (doc p. 1367):
- 1788 HEALPix tiles ("regions") of levels 2 to 6, each with no more than 3.5 million `all_source_astrometry` sources.
- Region names: first character `0`-`B` (one of the 12 level-0 tiles), each further character `0`-`3` (one of four children). Name length gives the level; lexicographic order holds across levels; containment is a `startsWith()` test. Worked example in [[DPACP-209_The_Gaia_ESA_Archive]] Sect. 10.7.
- DR3 used ranges of level-8 tiles: more even, irregular shapes. DR4 multilevel tiles are more skewed but simpler, and closer to (not fully compatible with) HiPS and HATS.

| Table | max/mean sources per partition |
|---|---|
| `all_source_astrometry` | 2.24 |
| `gaia_source` (crowded fields included) | 4.67 |
| `epoch_image` | 4.18 |
| `xp_epoch_spectrum` | 4.28 |
| `rvs_epoch_spectrum` | 5.73 |

- Sources are assigned by the **level-12 HEALPix index encoded in `source_id`**, so even tables without `ra`, `dec` can be partitioned. After AGIS the final position can move a source near a tile edge into the "wrong" tile. Joins on `source_id` are unaffected (same tile in every table), but spatial queries via the partition must allow for it (doc p. 1367).
- Fixes: `healpix29` (level-29 index from the final position, fits in a 64-bit long; lower levels by right-shifting two bits per level) in `gaia_source`, `all_source_astrometry`, `gaia_source_environment`; and `healpix_id` (true level-12 index in the region string notation) to spot misplaced sources (doc p. 1368). See [[Gaia source_id encodes a HEALPix level-12 pixel and is not stable between data releases]].

> [!math]- Derivation: from `healpix29` to any lower level, and the region of a source (my step)
> In the nested scheme each level splits a pixel into 4 children, so $\mathrm{ipix}_{k+1} = 4\,\mathrm{ipix}_k + c$ with $c\in\{0,1,2,3\}$. Going up one level is integer division by 4, a right shift by 2 bits:
> $$\mathrm{ipix}_k = \left\lfloor \mathrm{ipix}_{29} / 4^{29-k} \right\rfloor = \mathrm{ipix}_{29} \gg 2(29-k).$$
> Level 12 needs a shift of 34 bits. The documentation states the same right-shift rule (doc p. 1368). For `source_id`, the level-12 index is $\lfloor \texttt{source\_id} / 2^{35} \rfloor$ (the standard Gaia convention, check the `source_id` description in chapter 25). Writing that level-12 index in the region notation gives a 13-character string; the region containing the source is the unique region name that is a prefix of it.

**Other partitionings** (doc pp. 1368-1370):
| Tables | Scheme |
|---|---|
| `bam_observation`, `onboard_detection_af_xp`, `onboard_detection_rvs` | by `transit_id` time, groups of four 6 h revolutions (for example `rev01076-01079`); DR4 runs from revolution 1076 (July 2014) to 9103 (January 2020) |
| `commanded_scan_law` | same OBMT, groups of 1000 revolutions |
| simulation tables | by object type (`Galaxy`, `Qso`, `Stellar`, `Supernova`), then HTM, because simulated `source_id` encodes HTM and type |
| SSO tables | negative `source_id`; drop the last two digits, take the remainder modulo 20, 20 bins |
| `total_galactic_extinction_map` | by HEALPix level of the data |
| unpartitioned (single file) | `alerts_mixedin_sourceids`, `bright_source_astrometry`, `bright_source_epoch_astrometry`, `crowded_field_source_environment_match`, `frame_rotator_source`, `gaia_crf4`, `gaia_crf4_external_names`, `gaia_gap`, `gbot_observation`, `interstellar_medium_params`, `interstellar_medium_spectra`, `oa_neuron_information`, `oa_neuron_xp_spectra`, `science_alerts`, `sso_alerts`, `total_galactic_extinction_map_opt`, `training_sources_uca_oa`, `uca_neuron_information`, `uca_neuron_xp_spectra` |

The transit time in `transit_id` is a raw counter (precision a little over 200 $\mu$s), not calibrated and not barycentric, so it is expressed in revolutions, not used as a timestamp (doc p. 1368). Observations from 2020 to March 2025 will only be in DR5.

#### A.5.4 File format (18.5.4)
DR3 used internal gbin for ingestion and ECSV for bulk download. DR4 is produced **only in Apache Parquet**: one format (no duplication), open and supported by Astropy, Pandas, TOPCAT, DuckDB; columnar, compressed, with metadata; usable in data-lake formats such as Apache Iceberg. Each file embeds a data-free VOTable (VOParquet IVOA Note) with the table description, short column descriptions and links to citation, documentation and terms (doc p. 1370).

#### A.5.5 Counts per table (18.5.5, Table 18.19), selected rows
| Table | Rows | Size |
|---|---|---|
| `gaia_source` | 2 000 033 276 | 586 GB |
| `gaia_source_with_rv` | 84 325 724 | 29 GB |
| `all_source_astrometry` | 2 793 009 568 | 610 GB |
| `all_source_photometry` | 2 793 009 568 | 755 GB |
| `all_source_flags` | 2 793 009 568 | 44 GB |
| `all_source_rvs` | 312 247 580 | 28 GB |
| `epoch_astrometry` | 129 625 750 708 | 62 TB |
| `epoch_photometry` | 121 845 163 512 | 7.2 TB |
| `dr3_neighbourhood` | 2 448 832 159 | 29 GB |
| `nss_two_body_orbit` | 5 901 111 | 2.7 GB |
| `nss_acceleration_astro` | 3 365 947 | 1.2 GB |
| `nss_multiple_orbits` | 16 681 | 128 MB |
| `nss_masses` | 4 323 300 | 171 MB |
| `vari_planetary_transit` | 1 007 | 8.6 MB |
| `rvs_epoch_parameters_single` | 6 910 423 894 | 323 GB |
| `mcmc_samples_gsp_phot` | 998 981 564 | 9.3 TB |

(doc pp. 1371-1374) The PV tables are listed in Part B.3.

#### A.5.6 Known issues of `gaia_source` relevant to archive use (18.4.2)
- A bug left about 3 million NSS-astrometry sources in `gaia_source` **without parallax or proper motion**: all **2 995 624** JerkColour, **539 790** OrbitalPoorlyConstrained and **1 108** AstroSpectroSB2 solutions. The values are in `nss_acceleration_astro` and `nss_two_body_orbit`. `astrometric_params` then gives the expected, not the tabulated, number of parameters (doc p. 1363).
- About 3 million sources whose astrometry was superseded by SEAPipe or crowded-field solutions did not enter `gaia_source`, because they were losers of AGIS duplication scenarios. About 3 million SEAPipe secondaries matched such losers as well.
See [[Known gaia_source problems in Gaia DR4, NSS sources without parallax and duplicate pairs within 120 mas]].

### A.6 Tutorials (23.3)
FAQs, query examples and Gaia collaboration queries, topic tutorials, and Jupyter notebooks on an ESA GitHub repository, all reachable from the archive help pages (doc p. 1632).

## Part B. Chapter 24: Performance verification

### B.1 The three kinds of DR4 papers (24.1)
| Kind | Authors | Purpose |
|---|---|---|
| Summary papers | full Gaia Collaboration | contents of the release, survey specifics, limitations, recommendations for responsible use |
| Processing papers | smaller DPAC groups | technical processing and calibration; complementary to this documentation |
| Performance verification papers | full Gaia Collaboration | demonstrate the science quality in one domain through examples; "neither exhaustive nor definitive" |

(doc p. 1633)

### B.2 Status of the PV tables
- Since DR3 a selection of PV tables is in the archive, here under "Performance verification" in the DR4 table tree. Each is fully described in its paper (doc p. 1633).
- They use only public DR4 data and public external data, so anyone can reproduce them. They are **convenience tables**, not formal DR4 tables.
- They passed A&A peer review but **not** the internal Gaia Collaboration validation route.
See [[Gaia DR4 Performance Verification tables, peer-reviewed convenience catalogues including gaia_exoplanet_candidates]].

### B.3 Overview of the 14 PV papers and their tables
| Sec | Topic | Paper note | Archive PV tables | Rows (Table 18.19) |
|---|---|---|---|---|
| 24.2 | Bottom of the main sequence | [[DPACP-211_Bottom_of_the_Main_Sequence]] | `gbms`, `gbms_multiples`, `gbms_selection_function` | 89 374 188; 5 002 654; 1 290 240 |
| 24.3 | Multiplicity of massive stars | none in this vault | none | |
| 24.4 | Mass-luminosity relation | [[DPACP-234_Mass-Luminosity_Relation]] | `resolved_pair_orbit` | 480 |
| 24.5 | Brown dwarf desert, multiple architectures | [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]] | `nss_orbital_alternative_validation_criteria_k1_a0`, `..._k1_a23`, `..._k2_a0` | 135 489; 13 483; 1 088 |
| 24.6 | Star clusters | [[DPACP-212_Star_Clusters]] | none | |
| 24.7 | Dormant black holes | [[DPACP-225_Dormant_Black_Hole_Binaries]] | `bh_two_body_orbit` | 126 |
| 24.8 | Nearest stars | [[DPACP-226_High-Accuracy_Dynamics]] | `nearest_stars_dynamics` | 1 077 |
| 24.9 | Small Solar System bodies | none in this vault | `onboard_sso_af_detection`, `astrometric_satellite_detections`, `astrometric_satellite_phys_model` | 9 845 552; 1 200; 719 |
| 24.10 | Asteroid families | none in this vault | `asteroid_family_proper_elements` | 99 111 |
| 24.11 | First Gaia exoplanet catalogue | [[DPACP-292_The_Exoplanet_Candidate_Catalogue]] | `gaia_exoplanet_candidates`, `rv_constrained_single_systems`, `rv_constrained_multiple_systems`, `rv_combined_orbital_solutions` | 9 595; 546; 165; 163 |
| 24.12 | Classical pulsating stars | [[DPACP-277_Pulsating_Stars]] | none | |
| 24.13 | Parallax and 3D geometry of the LMC | [[DPACP-294_Geometry_of_the_LMC]] | none | |
| 24.14 | Magellanic Clouds to M31 and M33 | [[DPACP-203_XMC_M3X]] | `lmc_smc_members`, `m31_m33_members` | 24 019 393; 147 252 |
| 24.15 | Time delays in lensed quasars | [[DPACP-221_Time_Delays_in_Lensed_Quasars]] | none | |

Row counts from doc pp. 1372-1373. Correction to pass 1: `lmc_smc_members` belongs to 24.14, not 24.13; chapter 24.13 lists no table (doc p. 1642).

### B.4 24.2 The bottom of the main sequence
- Domain: $M_G > 9.5$ mag, from the Jao gap down into the substellar regime. Physics there: cool atmospheres, onset of full convection, enhanced magnetic activity, the stellar-substellar transition, a changing low-mass binary fraction (doc p. 1634).
- Hotter objects keep their temperature over a Hubble time; cooler ones cool significantly over a few Myr. The coolest atmospheres are analogues of exoplanet atmospheres without a bright host.
- Angles: luminosity function, activity, kinematic ages, multiplicity, chemo-dynamics. The catalogue is defined with **distance posteriors**, plus selection flags for sub-samples of tuned quality.
- Results: smooth activity trends across the Jao gap, no sharp transition; thin/thick disc chemical separation extended to M dwarfs for the first time; **340 199** high-confidence binary candidates and **303 760** higher-order multiple candidates; improved and new astrometric solutions at the stellar/substellar boundary by adding literature data to Gaia epoch astrometry; the luminosity-function dip at $M_G \sim 17$-$18$ (L4-L6) confirmed.
- Also identifies nearby spectroscopically confirmed substellar objects absent from `gaia_source` but present in `all_source_astrometry`.

![gdr4 p211 activity](../../../assets/images/gdr4_p211_activity.png)
*Fig. 11 of DPACP-211, p. 13. CAMD of the sample and the fraction with $R'_\mathrm{IRT}$, then the four activity quartiles Q1-Q4. The most active quartile sits on the faint side of the ridge, with no break at the Jao gap.*

### B.5 24.3 Multiplicity of massive stars
- Galactic catalogue of O, B, A, Be, Wolf-Rayet, LBV and RSG candidates cross-matched to the NSS tables; orbital-period and eccentricity distributions by spectral type and stage (doc p. 1634).
- Literature catalogues merged with DR4 astrophysical parameters, RV time series and the NSS orbital and mass tables. Test case: improved orbit of the LBV HR Car from a joint fit of epoch astrometry and spectroscopy.

| Quantity | Value |
|---|---|
| Sources | 5 991 453 |
| O, B, A stars with robust RVs | about 1.9 million |
| Astrometric / eclipsing / spectroscopic / combined solutions | 71% / 13% / 10% / 6% |
| Candidate hierarchical multiples | 4302 |

(doc p. 1635) Caveat stated by the paper: quantitative binary fractions and validation against independent techniques are still needed before it is a complete multiplicity census.

### B.6 24.4 Mass-luminosity relation
- Masses and flux ratios from NSS SB2 solutions combined with eclipsing (`EclipsingSpectroSB2`) or astrometric (`AstroSpectroSB2`) orbits; plus orbits for resolved pairs detected as Acceleration or Jerk solutions, refitted from epoch astrometry (doc p. 1635).
- EclipsingSpectroSB2 systems show an alternative MLR populated by semi-detached and contact binaries.
- Dynamical masses and $M_G$ for about a hundred resolved pairs, component masses from $2\,M_\odot$ to $30\,M_\mathrm{Jup}$, including white-dwarf pairs and triples. Bolometric corrections turn mass-$M_G$ into an MLR compared with tracks and empirical (also near-infrared) relations.
- Table `resolved_pair_orbit`: orbital parameters of the resolved pairs.

![gdr4 p234 mlr zoom](../../../assets/images/gdr4_p234_mlr_zoom.png)
*Fig. 15 of DPACP-234, p. 12. Low-mass end of mass-$M_G$ (left) and mass-$\log L$ (right) from resolved pairs, against Chevalier 2023, Eker 2018, BT-Settl, PARSEC and BASTI. PARSEC drifts away below about 0.5 $M_\odot$.*

### B.7 24.5 The brown dwarf desert and multiple-system architectures
- The astrometric exoplanet pipeline, used at scale for the first time and mainly within 200 pc, gives orbits for **150 059** sources with photocentric mass function below $0.5\,M_\odot$, **1088** with two Keplerians (doc p. 1635).
- Filters for robust orbits from statistics of the intermediate models tested by the pipeline. For single-Keplerian hosts near the main sequence, a colour-magnitude analysis (with spectroscopic metallicity when available) gives probabilistic dark-versus-bright companion criteria. Companion masses assume negligible companion flux. Three-body systems: hierarchical Bayesian mutual-inclination distribution and joint fits of epoch astrometry with RVS radial velocities.

| Result | Value | Page |
|---|---|---|
| Gaia-ASOI candidates ($< 30\,M_\mathrm{Jup}$) | 1149 | 1635 |
| Gaia-BDASOI candidates (30-100 $M_\mathrm{Jup}$) | 2269 | 1635 |
| Dark companions $< 23\,M_\mathrm{Jup}$ among G9-M1.5 dwarfs with spectroscopic [M/H] | 681 | 1636 |
| Dark companions 23-78.5 $M_\mathrm{Jup}$ in the same set | 840 | 1636 |
| Gold sample (within 200 pc, $300 \le P < 3000$ d) | 1801 companions | 1636 |
| Minimum of the companion-mass distribution | near $20\,M_\mathrm{Jup}$ | 1636 |
| Step in host metallicity | near $23\,M_\mathrm{Jup}$ | 1636 |
| Selected two-Keplerian systems (mutual inclinations favour alignment, more so at small period ratio) | 730 | 1636 |
| Joint astrometry + RV fits | 60 systems | 1636 |

Giant-planet hosts are significantly more metal-rich. The three PV tables add statistical criteria for advanced filtering of the one-Keplerian (`k1_a0`), one-Keplerian plus acceleration or jerk (`k1_a23`) and two-Keplerian (`k2_a0`, also mutual-inclination posteriors) orbital-alternative solutions (doc p. 1636). Note the paper's gold sample is 1800 in its Fig. 10 caption and 1801 in the chapter text; check DPACP-248.

![gdr4 p248 bd desert gold](../../../assets/images/gdr4_p248_bd_desert_gold.png)
*Fig. 10 of DPACP-248, p. 14. Gold sample ($N = 1\,800$) companion counts (raw grey, completeness-corrected blue) and smoothed host `[M/H]` (orange/red) versus $M_{2,{\rm dark}}$ (left) and $1000 q$ (right). The density minimum sits at $20.2\,M_{\rm J}$ and the sharp metallicity transition at $23.1\,M_{\rm J}$.*

### B.8 24.6 Star clusters
- New clusters found as astrometric overdensities; memberships redone with a modified pyUPMASK plus photometric cleaning; joint mean parallaxes and proper motions, radial velocities, Bayesian isochrone ages, internal velocity fields, epoch-spectra time series, population kinematics and chemistry (doc p. 1636).

| Result | Value |
|---|---|
| New OCs in the Galactic anti-centre | 51 |
| Concentration gain over DR3 | proper motions about 3x, parallaxes about 2.5x |
| GCs with homogeneous memberships | 131 |
| H$\alpha$-variable sources from epoch BP/RP | 89 (one probable Be disc-decretion event) |
| OCs with the sign-alternating RV ridge in $v_\phi$ versus $R$ | 4119 |
| Clusters in the low-scatter metallicity gradient | 2199 |
| GC variable-star census | from about 3000 to nearly 70 000 |

White-dwarf cooling ages agree with isochrone ages within $3\sigma$ for most clusters; DR3-ambiguous rotation and expansion become unambiguous in two example clusters; RV membership in GCs more than doubles. Chapter 24 cites this paper as "2026c", the same label as 24.2; the label is reused in the PDF.

![gdr4 p212 metallicity gradient](../../../assets/images/gdr4_p212_metallicity_gradient.png)
*Fig. 9 of DPACP-212, p. 13. GSP-Spec [M/H] of OCs vs Galactocentric radius with running median and 16th-84th percentiles in 0.25 kpc bins.*

### B.9 24.7 Dormant black holes in binaries
- DR3 NSS gave two dormant BH candidates of about $10\,M_\odot$. DR4 searches all binary catalogues for highly significant orbits with an unseen companion above $5\,M_\odot$ and secondary mass more than twice the primary mass, so the companion cannot be a main-sequence star (doc p. 1637).

| Result | Value |
|---|---|
| High-confidence BH binaries | 26 (23 new) |
| Periods | 20 at about 600-3000 d; 6 below about 200 d, one at 1.88 d |
| Unusual companions | one white dwarf, two sdB stars |
| Masses | mostly below $20\,M_\odot$; two at about $31\,M_\odot$ (Gaia BH3) and about $37\,M_\odot$ (new) |
| Distances | mostly 1-2 kpc; five closer than 0.6 kpc; one at 200 pc |
| Implied Galactic population | of order $10^5$ dormant BH binaries |

Table `bh_two_body_orbit` details all dormant BHs and candidates (126 rows).

![gdr4 p225 bh properties](../../../assets/images/gdr4_p225_bh_properties.png)
*Fig. 9 of DPACP-225, p. 11. Period, distance, $M_{\rm BH}$, and $M_1$ of the 26 solid Gaia BHs compared to 19 BH X-ray binaries (purple). Gaia BHs probe wider periods ($>100$ d) and closer distances ($< 3$ kpc), with BH3 ($31\,M_\odot$) and BH15 ($37.4\,M_\odot$) standing out above $30\,M_\odot$.*

### B.10 24.8 High-accuracy dynamics of the nearest stars
- Stars within 10 pc. Second-order effects included: perspective acceleration, light-time propagation, parallax variation, convective and gravitational RV shifts, transverse and longitudinal relativistic effects. Hipparcos positions added when available (doc p. 1637).
- Three displacement models: linear uniform motion, constant acceleration, jerk. Keplerian models for resolved binaries and triples.
- Results: Proxima Centauri tangential velocity to **$\pm 33$ cm s$^{-1}$**; model-independent mass ratios of resolved binaries at sub-percent accuracy; a photocentric orbit of Proxima that may be a **$3.3 \pm 0.5\,M_\oplus$** planet with $P = 3.9 \pm 0.2$ yr; candidate planets in $\epsilon$ Eridani, $\tau$ Ceti, G254-29, L 471-42, Ross 318, GJ 357 and G36-4 (doc p. 1638).
- Interpretation can hinge on subtle effects such as light travel time. Table `nearest_stars_dynamics`: enhanced astrometric model parameters for stars within 10 pc (1077 rows).

> [!math]- Why light-time matters for the nearest stars (my step)
> The light we receive left the star a time $d/c$ earlier, and $d$ changes with time as $\dot d = v_r$. Over a baseline $T$ the emission epochs are shifted relative to the observation epochs by $\Delta t \approx v_r T / c$. For $v_r = 30$ km s$^{-1}$ and $T = 5.5$ yr, $\Delta t \approx 10^{-4}\,T \approx 4.8$ h, which is negligible for the epoch itself but enters through the changing parallax and proper motion: a star moving radially changes its distance by $v_r T \approx 35$ AU in 5.5 yr, so the parallax changes by $\Delta\varpi = \varpi\,\Delta d/d$. Since $d \propto 1/\varpi$, this gives $\Delta\varpi \propto \varpi^2 v_r T$, largest for the nearest stars. This is the "parallax variation" and "perspective acceleration" the chapter lists.

![gdr4 p226 10pc planets](../../../assets/images/gdr4_p226_10pc_planets.png)
*Fig. 16 of DPACP-226, p. 21. Masses and periods of the 19 single-star exoplanet candidates within 10 pc (spanning super-Earth/Neptune to Jupiter masses), with DR4 (5.5 yr) and DR5 (10.5 yr) baselines marked.*

### B.11 24.9 Small bodies of the Solar System
- About 5 years of epoch astrometry: epoch astrometry for about **350 000** asteroids, orbits for about **200 000**, plus comets and natural satellites. New calibrations and a customised centroiding for extended or moving objects (doc p. 1638).
- Photocentre corrections for non-spherical shapes matter for a large fraction of the sample.
- Gaia alone gives **87** asteroid masses better than 25%, at least **30** at the 5% level; **718** candidate binary asteroids from periodic residuals. Satellite astrometry constrains the Uranus and Neptune systems; Pluto-Charon shows the need for a correct photocentre model; comet 391P/Kowalski shows the effect of activity on orbits.
- Tables: `onboard_sso_af_detection` (SSO astrometry from on-board AF/XP detections; based on a **preliminary attitude** whose uncertainty dominates the errors; Pluto/Charon and Kalliope/Linus identified by IAU numbers 134340 and 22; unmatched bundles have empty denomination); `astrometric_satellite_detections` (wobble detections in windows of at most 10 days); `astrometric_satellite_phys_model` (candidate binary minor planets with physical parameters; several entries per object possible) (doc p. 1639).

### B.12 24.10 Asteroid families
- Proper elements recomputed from DR4 epoch astrometry plus all ground and space astrometry; families analysed with hierarchical clustering, DR4 spectrophotometric classes, WISE/NEOWISE albedos and V-shape fitting (doc p. 1639).
- (221) Eos: interlopers removed. (158) Koronis: compositional homogeneity confirmed. (20) Massalia: overlapping populations separated. (460) Scania-Henan: significant V-shape, age **$1.68 \pm 0.66$ Gyr**, an old dispersed family.
- Table `asteroid_family_proper_elements`: proper elements for Main Belt objects with DR4 observations (99 111 rows).

### B.13 24.11 The first Gaia exoplanet catalogue
- Candidates from astrometry, spectroscopy and photometry, selected with mass thresholds ($< 30\,M_\mathrm{Jup}$), statistical confidence of the planetary regime, period searches and visual inspection (doc p. 1640).

| Sample | Size |
|---|---|
| Astrometric candidates | > 8300, including > 400 in multiple systems and about 100 known exoplanets |
| High-confidence astrometric detections | > 2500 |
| New short-period spectroscopic candidates | > 40 |
| Transit candidates | > 1000, about 50% new |
| Rows in `gaia_exoplanet_candidates` | 9 595 (doc p. 1373) |

- Also: statistical properties, comparison with external data producing a small set of newly confirmed planets, and example science (nearest stars, young stars, binaries, white dwarfs, ultra-cool dwarfs, giant-planet occurrence within 100 pc). The catalogue "more than doubles" the number of confirmed, validated and candidate exoplanets.
- Tables: `gaia_exoplanet_candidates` (full list from astrometry, RV and photometry); `rv_constrained_single_systems` and `rv_constrained_multiple_systems` (RvConstrained orbital solutions for known single- and multi-planet systems); `rv_combined_orbital_solutions` (RvCombined solutions for a selected subsample of known systems).

![gdr4 p292 mass period](../../../assets/images/gdr4_p292_mass_period.png)
*Fig. 8 of DPACP-292, p. 8. Mass-period plane of Gaia DR4 TBO candidates compared with known planets from the NASA Exoplanet Archive (grey squares) and the mock DR4 catalogue of Lammers & Winn (2026) (cyan triangles).*

### B.14 24.12 Classical pulsating stars
- Almost 300 million variable stars have multi-epoch data in DR4. Four classes: $\delta$ Scuti, RR Lyrae, classical Cepheids, Miras (doc p. 1640).
- Distances from period-Wesenheit (PW) and PW-metallicity (PWZ) relations; zero points from DR4 parallaxes for RR Lyrae and Cepheids, from the LMC distance modulus for Miras. Combined with proper motions, RVs and photometric metallicities for 3D and 6D maps.
- Released: distances for **221 013** RR Lyrae, **4154** classical Cepheids, **5992** Miras, with Cartesian positions and velocities, RVS RV templates, and LSST- and JWST-to-Gaia photometric transformations (doc p. 1641).
- RR Lyrae map halo mergers; Cepheids trace spiral arms and the warp; Miras outline the bar; a fast-rotating, metal-rich disc RR Lyrae population challenges the old-HB picture. No archive table listed.

![gdr4 p277 rrl distance slices](../../../assets/images/gdr4_p277_rrl_distance_slices.png)
*Fig. 15 of DPACP-277, p. 15. Sky distribution of DR4 RR Lyrae stars in 10 kpc Galactocentric distance slices from 0 to 90 kpc, revealing the central bulge/halo, Sagittarius stream arcs, and LMC/SMC out to 50-70 kpc.*

### B.15 24.13 Parallax and 3D geometry of the LMC
- Precise average parallaxes from samples with many **visibility periods**, which reduces systematics and improves parallax accuracy on small spatial scales (doc p. 1641).
- Median parallax of the kinematic centre compared with literature distance proxies. The 3D geometry is highly complex, which "calls into question the ultimate precision and accuracy" of the LMC distance.
- The off-centred bar and inclined disc are seen in unprecedented detail, and the nearer side of the disc has a directly measured shorter parallactic distance. Different populations may need different centres and distances. No archive table listed.

![gdr4 p294 lmc parallax map](../../../assets/images/gdr4_p294_lmc_parallax_map.png)
*Fig. 8 of DPACP-294, p. 10. Smoothed Gaia DR4 parallax map of the LMC overlaid with stellar density contours, showing the closer north-eastern warp (blue) and more distant bar (orange).*

### B.16 24.14 From the Magellanic Clouds to M31 and M33
- Benchmarks at about 50-850 kpc. Clean samples with a neural-network classifier against Milky Way foreground; comparison with DR3 on astrometry, line-of-sight velocities, and sources from Service Interface Function (SIF) images in regions too dense for normal processing (doc pp. 1641-1642).
- Results: reduced scanning-law systematics; LMC consistent with a warped disc; SMC with a dominant roughly radial expansion; rotation detected in M31 and M33 with revised systemic motions and rotation curves; SIF extends the census in crowded regions at reduced precision; GSP-Spec gives $T_\mathrm{eff}$, [M/H], [$\alpha$/Fe] for thousands of LMC stars but needs dedicated calibration; generic XP regressions are not yet precise enough for these faint stars.
- Tables `lmc_smc_members` and `m31_m33_members`: member listings (doc p. 1642).

![gdr4 p203 dr3 dr4 clouds](../../../assets/images/gdr4_p203_dr3_dr4_clouds.png)
*Fig. 1 of DPACP-203, p. 5. DR3 vs DR4 density, bias-corrected parallax, proper motion, and $V_{\mathrm{los}}$ maps for the LMC (left) and SMC (right), showing suppression of the scanning-law sawtooth and 7x larger RV coverage.*

### B.17 24.15 Time delays in lensed quasars
- Light curves of lensed images share the quasar variability, shifted in magnitude and time. The delay scales as $\Delta t \propto 1/H_0$, so it gives an independent route to $H_0$ (doc p. 1642).
- Two methods: (1) shift the pair in magnitude and time to minimise $\chi^2$; (2) discrete correlation function on Gaussian-process predictions. Both can correct microlensing with polynomial detrending when the image difference varies.
- Results: **45** image pairs with delay uncertainty below 20% (**22** new); **17** below 5% (**6** new: WGD0259-2338, DESJ0340-2545, J083+7002, J1247-3253, J1344+6200, SDSSJ1349+1227) (doc p. 1643). See [[Time-delay cosmography with Gaia DR4 lensed quasar light curves, spline shifting and GPR cross-correlation]].

> [!math]- Why the delay scales as $1/H_0$ (my step)
> For a lens at redshift $z_l$ and source at $z_s$, the delay between images is $\Delta t = \frac{1+z_l}{c}\frac{D_l D_s}{D_{ls}}\,\Delta\phi$, where $\Delta\phi$ is the Fermat-potential difference (dimensionless angles squared, fixed by the image geometry and lens model) and the $D$ are angular-diameter distances. Every distance is $c/H_0$ times a function of redshift and the density parameters, so $D_l D_s / D_{ls} \propto c/H_0$ and $\Delta t \propto 1/H_0$ at fixed lens model and redshifts. Measuring $\Delta t$ and modelling $\Delta\phi$ gives $H_0$.

![gdr4 p221 desj0340 delay](../../../assets/images/gdr4_p221_desj0340_delay.png)
*Fig. 4 of DPACP-221, p. 8. New cosmologically precise time-delay measurement for DESJ0340-2545 (no microlensing correction): Method 1 light curves and shifted match (left, about 640 d delay) and Method 2 GPR fits, DCF peak, and FR/RSS centroid distribution around about 636 d (right).*

## Using it
All blocks untested; table and column names are from chapters 23-25 as cited.

**Check which products exist before DataLink (Sect. 23.1.2):**
```sql
-- untested; has_epoch_astrometry is the flag named in chapter 25 (see 15_Datamodel_Key_Tables)
SELECT gs.source_id, gs.parallax, gs.astrometry_origin, asf.has_epoch_astrometry
FROM gaiadr4.gaia_source AS gs
JOIN gaiadr4.all_source_flags AS asf USING (source_id)
WHERE gs.parallax > 20.0
```

**Exoplanet PV table joined to the main table (columns from doc p. 2309):**
```sql
-- untested
SELECT ex.source_id, ex.gaia_candidate_id, ex.known_system, ex.origin, ex.solution_type,
       gs.parallax, gs.phot_g_mean_mag
FROM gaiadr4.gaia_exoplanet_candidates AS ex
JOIN gaiadr4.gaia_source AS gs USING (source_id)
```

**Find the level-12 pixel and spot partition-misplaced sources (Sect. 18.5.3.1):**
```sql
-- untested; healpix_id is the true level-12 index in region-string notation
SELECT source_id, healpix_id, healpix29, GAIA_HEALPIX_INDEX(12, source_id) AS hpx12_from_id
FROM gaiadr4.gaia_source
WHERE random_index < 1000
```

**Local bulk query with DuckDB (Sect. 23.2.3):**
```python
# untested; folder layout follows ./bulk_download.sh "gdr4/gaia_source/"
import duckdb
con = duckdb.connect()
df = con.sql("""
  SELECT source_id, ra, dec, parallax, parallax_error, ruwe
  FROM read_parquet('gdr4/gaia_source/**/*.parquet')
  WHERE parallax > 50
""").df()
```

## Comparison with DR3
| Item | DR3 | DR4 | Page |
|---|---|---|---|
| `gaia_source` | homogeneous AGIS | consolidated from several modules | 1629 |
| Bulk file format | gbin internally, ECSV for users | Parquet only (VOParquet) | 1370 |
| Bulk partitioning | ranges of level-8 HEALPix tiles | 1788 multilevel tiles, levels 2-6 | 1367 |
| DataLink keys | `source_id` | plus `transit_id`, `image_id` | 1629 |
| DataLink structures | including `COMBINED` | `COMBINED` deprecated; `RAW` and `INDIVIDUAL` renamed | 1629-1630 |
| Database | single instance | MPP | 1631 |
| DataLink storage | database | Parquet file repository | 1631 |
| PV tables in archive | started with DR3 | 19 tables under "Performance verification" | 1633 |

## Caveats
- PV tables are reproducible convenience tables, peer reviewed but not validated through the internal DPAC route (doc p. 1633). PV papers are "neither exhaustive nor definitive".
- Six epoch products are not in the public bulk repository; their quoted sizes differ between Sect. 23.2.3 and Table 18.19 (check).
- `gaia_source` misses about 9 million good-astrometry and 41 million good-photometry sources by construction; use `all_source_*` for completeness.
- About 3 million NSS sources in `gaia_source` have no parallax or proper motion (bug); about 3 million superseded sources are absent.
- Bulk partitions use the `source_id` pixel, not the final position: near tile edges, spatial queries through the folder structure can miss sources unless you check `healpix_id`.
- `transit_id` time is an uncalibrated counter in revolutions, not a timestamp.
- `onboard_sso_af_detection` uses a preliminary attitude whose uncertainty dominates its errors.
- The massive-star catalogue is not yet a complete multiplicity census (24.3).
- Gold-sample size for the brown dwarf desert is quoted as 1801 in chapter 24 and 1800 in the DPACP-248 figure caption.

## Thesis angle
- Start every exoplanet query from `gaia_exoplanet_candidates` (9 595 rows) and join `gaia_source` for astrometry; then go to `nss_two_body_orbit` and `nss_multiple_orbits` for the actual orbits (the `solution_type` column tells you which). Remember the table is a PV convenience table: cite DPACP-292 and treat selections as reproducible, not as DPAC-validated.
- For brown-dwarf-desert or mass-function work use the three `nss_orbital_alternative_validation_criteria_*` tables as quality filters; `k2_a0` carries mutual-inclination posteriors for the 1088 two-Keplerian systems.
- Nearby targets: `nearest_stars_dynamics` (1077 stars within 10 pc) already includes light-time and perspective effects. Refitting yourself requires the same second-order terms (see the derivation in B.10).
- Epoch astrometry is the data product that most limits a thesis: 62 TB in full, 3.6 TB as golden sample. Plan which stars need DataLink, which can use the golden sample, and whether to work inside ESA Datalabs.
- Open questions you could address: how robust the 20 $M_\mathrm{Jup}$ minimum and 23 $M_\mathrm{Jup}$ metallicity step are to the orbit filters; how many of the 8 candidates within 10 pc (Proxima, $\epsilon$ Eri, $\tau$ Cet and others) survive with independent RV data.

## Points to remember
- TAP serves tables (`gaiadr4.*`), DataLink serves 21 non-tabular products.
- DataLink keys are `source_id`, `transit_id`, `image_id`; check `all_source_flags` first, since an updater sets those flags from the actual outputs.
- `COMBINED` is deprecated; use `DATAMODEL_GAIA` (ex-`RAW`) or `DATAMODEL_STANDARD` (ex-`INDIVIDUAL`).
- Bulk files are VOParquet in 1788 HEALPix regions of levels 2-6, at most 3.5 million `all_source_astrometry` sources each, files about 300 MB.
- Partitioning uses the level-12 pixel in `source_id`; `healpix29` and `healpix_id` handle edge cases.
- `wget --recursive` fails on the object store; use `bulk_download.sh`.
- Six epoch products need SFTP for full bulk download: 367 TB by Table 18.19 (443 TB by the chapter 23 numbers, check).
- `gaia_source` requires good astrometry (semi-major axis < 100 mas, converged, at least 5 observations) and good photometry.
- PV tables: public-data, reproducible, peer reviewed, not DPAC-validated.
- Exoplanet PV tables: `gaia_exoplanet_candidates` (9 595), `rv_constrained_single_systems` (546), `rv_constrained_multiple_systems` (165), `rv_combined_orbital_solutions` (163).
- BD desert: 150 059 orbits, minimum near 20 $M_\mathrm{Jup}$, metallicity step near 23 $M_\mathrm{Jup}$.
- Proxima Cen: $v_t$ to $\pm 33$ cm s$^{-1}$, candidate $3.3 \pm 0.5\,M_\oplus$ at $3.9 \pm 0.2$ yr.
- 26 dormant BHs (23 new), including BH3 at about $31\,M_\odot$ and a new one at about $37\,M_\odot$.

## Questions to check yourself
1. What does TAP serve and what does DataLink serve, and what are the three DataLink keys?
2. Which tables carry `transit_id`?
3. Which six epoch products are missing from the public bulk repository, and how do you get them?
4. Why does `wget --recursive` fail on the repository?
5. What are `DATAMODEL_GAIA` and `DATAMODEL_STANDARD`, and what happened to `COMBINED`?
6. How are bulk regions named, and why can a source sit in the "wrong" region?
7. Which three astrometric criteria define "good astrometry" for `gaia_source`?
8. Why are PV tables treated differently from formal DPAC tables?
9. Which PV tables come with the exoplanet catalogue paper, and how many rows has `gaia_exoplanet_candidates`?
10. Which PV paper has no archive table: 24.13 or 24.14?
11. Name three second-order effects modelled for stars within 10 pc.
12. How many lensed-quasar delays have uncertainty below 5%?

> [!example]- Answers
> 1. TAP: catalogue tables via ADQL. DataLink: 21 products such as epoch astrometry, photometry, spectra, images, MCMC samples. Keys `source_id`, `transit_id`, `image_id` (doc p. 1629).
> 2. `ap_rvs_epoch`, `ap_xp_epoch`, `grav_lens_observation`, `grav_lens_outlier`, `onboard_detection_af_xp`, `onboard_detection_rvs`, `rvs_transit_description`, `science_alerts`, `sso_alerts`, `sso_observation` (doc p. 1629).
> 3. `epoch_astrometry`, `epoch_image`, `epoch_photometry_ccd`, `xp_epoch_spectrum`, `xp_epoch_crowding`, `rvs_epoch_spectrum`; SFTP via the Gaia Helpdesk, DataLink, or Datalabs (doc p. 1631).
> 4. The CDN serves an object store, not a browsable directory tree (doc p. 1631).
> 5. DPAC schema versus IVOA-standard models; `COMBINED` was deprecated for scaling reasons (doc p. 1630).
> 6. First character `0`-`B`, then one `0`-`3` per level; assignment uses the `source_id` pixel, while the final AGIS position can lie across a tile edge (doc p. 1367).
> 7. Error-ellipse semi-major axis < 100 mas, not "not converged", at least 5 observations (doc p. 1366).
> 8. They are reproducible from public data and peer reviewed, but skipped the internal Gaia Collaboration validation (doc p. 1633).
> 9. `gaia_exoplanet_candidates`, `rv_constrained_single_systems`, `rv_constrained_multiple_systems`, `rv_combined_orbital_solutions`; 9 595 rows (doc p. 1640, doc p. 1373).
> 10. 24.13 (LMC geometry); 24.14 has `lmc_smc_members` and `m31_m33_members` (doc p. 1642).
> 11. Any three of: perspective acceleration, light-time propagation, parallax variation, convective and gravitational RV shifts, relativistic effects (doc p. 1637).
> 12. 17, of which 6 new (doc p. 1642).

## Linked References
- [[Gaia_DR4_MOC]]
- [[01_Introduction_to_Gaia_DR4]]
- [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
- [[15_Datamodel_Key_Tables]]
- [[DPACP-209_The_Gaia_ESA_Archive]]
- [[Gaia ESA Archive access in DR4, TAP and ADQL for tables, DataLink for epoch products and bulk Parquet download]]
- [[Gaia DR4 archive access, VOParquet bulk download, DataLink, and Icepeek]]
- [[Gaia DR4 Performance Verification tables, peer-reviewed convenience catalogues including gaia_exoplanet_candidates]]
- [[Epoch astrometry in Gaia DR4, per-transit local plane coordinates that let you refit the astrometry yourself]]
