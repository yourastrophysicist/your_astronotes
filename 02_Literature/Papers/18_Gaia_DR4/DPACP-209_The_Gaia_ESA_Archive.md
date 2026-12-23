---
layout: "default"
title: "DPACP-209_The_Gaia_ESA_Archive"
---
# DPACP-209_The_Gaia_ESA_Archive

- **Title:** Gaia Data Release 4. The Gaia ESA archive
- **Authors:** J. H. J. de Bruijne, S. Massalkhi, H. Canovas, P. Garcia-Lario, J. Bakker, E. Utrilla Molina, et al.
- **Publication:** Astronomy & Astrophysics, Gaia DR4 special issue (dated November 27, 2026; Received December 2, 2026; status: proofs)
- **PDF:** DR4-DPACP-209_The_Gaia_ESA_Archive.pdf
- **Reference index:** [[Gaia_DR4_MOC]]
- **Documentation counterpart:** [[14_Gaia_ESA_Archive_and_Performance_Verification]] (chapter 23) and the archive ingestion section 18.5 summarised in [[13_Catalogue_Consolidation_Validation_and_Crossmatch]].

> **Source check (2026-12-03, pass 2).** Read in full pages 1-18: abstract, Sects. 1 to 9, Appendices A to H, Tables 1, 2, E.1, E.2, G.1 and all seven figure captions. Table 1 values were re-read from the PDF text layer of p. 7. Cross-checked against documentation Sect. 18.5 (doc pp. 1363-1374). All numbers, table names, quotas and ADQL queries are from the PDF.

## Executive summary
The Gaia ESA Archive (GEA) at the ESAC Science Data Centre (ESDC) is the authoritative access point for Gaia DR4. DR4 is served as **120 TAP tables** in the `gaiadr4` namespace plus **21 DataLink products**, a total of **426 TB** of Parquet files (p. 1, p. 12, p. 16). The paper describes the IVOA protocols (TAP+, UWS+, ADQL, DataLink, Simple Cone Search, UDFs), the interfaces (web GUI, CLI, `astroquery.gaia`, bulk-download repository, ESA Datalabs, ESASky), the benefits of an authenticated account, and three worked science cases with complete ADQL. It ends with a "what's new versus DR3" list and appendices on the inhomogeneous `gaia_source`, the database infrastructure, external catalogues, the cross-match workaround, ADQL tips, the bulk repository partitioning and the Icepeek Iceberg index.

## 1. Introduction (Sect. 1)
- ESDC designs and runs all ESA space science archives and is responsible for their long-term preservation. GEA has existed since DR1 (p. 1).
- Three design goals: open, reproducible access and visualisation for the community; support for DPAC validation before release; distribution to partner and affiliate data centres plus legacy preservation of every release (p. 2).
- Built on Virtual Observatory (VO) standards from the start. The VO is described as an early form of the FAIR principles (findable, accessible, interoperable, reusable).
- Back-end split: tabular data in a relational database; complex products in Parquet files, with only their searchable metadata in the database (p. 2).

## 2. Data (Sect. 2)
### 2.1 Gaia data
- DR4 supersedes all earlier releases including the Focused Product Release (2023) (p. 2).
- `gaia_source` is a curated high-quality subset of about two billion sources with both good astrometry and photometry. Solar system objects live in `sso_source`.
- Four `all_source_*` tables carry homogeneous data for all **2.7 billion** processed sources: `all_source_astrometry`, `all_source_photometry`, `all_source_rvs`, `all_source_flags`. About 115 further tables add multiplicity, variability, astrophysical parameters and more (p. 2). See [[all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4]].
- Auxiliary files (for example passbands) are on the anonymous FTP server `ftp.cosmos.esa.int`, folder `GAIA_PUBLIC_DATA`, not browsable from a web browser.
- Naming: namespace, table and field are separated by dots, for example `gaiadr4.gaia_source.source_id`. One namespace per release lets tables with the same name coexist across releases, which is what makes old queries reproducible.

### 2.2 External catalogues and pre-computed cross-matches
- Curated copies of external catalogues live in several namespaces for historical reasons (Appendix C, Sect. 11.3 below).
- **No pre-computed DR4 cross-match tables exist.** The workaround goes through `gaiadr4.dr3_neighbourhood` and the DR3 best-neighbour tables (Appendix D), at the cost of not using DR4 astrometry (p. 2).

## 3. IVOA protocols (Sect. 3)
### 3.1 TAP and UWS
- `source_id` is the unique 64-bit integer key of every source-based table. The **designation** is a string with the release prefix, for example `'Gaia DR4 30343944744320'` (p. 3). See [[Gaia source_id encodes a HEALPix level-12 pixel and is not stable between data releases]].
- Standard TAP has no authentication, so ESDC built **TAP+**, a backward-compatible extension that adds login, private data, sharing and persistent user tables.
- Synchronous queries return on the fly. Asynchronous queries run as background jobs under the IVOA Universal Worker Service (UWS), extended at ESDC as **UWS+**.

### 3.2 ADQL
ADQL is an SQL dialect with celestial geometry (`CIRCLE`, `DISTANCE`, `OVERLAPS`). The two minimal examples in the paper (p. 3):

```sql
SELECT TOP 5 ra, dec FROM gaiadr4.gaia_source
WHERE parallax_over_error > 10.0
```

```sql
SELECT TOP 5 ra, dec
FROM gaiadr4.gaia_source AS gs
JOIN gaiadr4.all_source_flags AS asf USING (source_id)
WHERE gs.parallax_over_error > 10.0
  AND asf.has_epoch_rv = 'TRUE'
```

The second shows the general pattern: availability of an epoch product is a boolean flag in `all_source_flags`, joined on `source_id`.

### 3.3 DataLink
- Three linking parameters: `source_id` (source), `transit_id` (epoch-level data of a source) and `image_id` (only for crowded-field images and their epoch astrometry) (p. 3).
- Two serialisations:
  - `DATAMODEL_GAIA` (default, ex-`RAW`): the DPAC data model of the online documentation. Most compact, not always the most intuitive.
  - `DATAMODEL_STANDARD` (ex-`INDIVIDUAL`): IVOA data models where they exist (Time Series for light curves, Spectrum for RVS spectra).
  - `crowded_field_image` and `residual_image` are only available as `DATAMODEL_STANDARD` in FITS.
- Workflow: select sources, transits or images with TAP, then pass the list of identifiers to DataLink. Each product has a **retrieval type**, for example `MEAN_SPECTRUM_RVS` (full list in Sect. 11.5).

### 3.4 Simple Cone Search
Position plus radius, returns a VOTable of catalogue sources inside the cone (p. 3).

### 3.5 User-defined functions (UDFs)
| Prefix | Scope | Example in the paper | What it does |
|---|---|---|---|
| `gaia_`, `esdc_` | ESDC only | `GAIA_HEALPIX_INDEX(n, source_id)` | HEALPix index of order `n` from the `source_id` |
| `gaia_` | ESDC only | `GAIA_PHOT_BP_RP_EXCESS_FACTOR_CORR(...)` | corrected flux excess factor $C^\ast$ (used in Sect. 8.1) |
| `ivo_` | same semantics at all IVOA providers (ESDC, GAVO) | `IVO_EPOCH_PROP_POS(...)` | propagate coordinates to a user epoch |
| `ivo_` | as above | `IVO_SIMBADPOINT(...)` | Sesame name resolution, coordinates at today's epoch |

The function list is declared at `https://gea.esac.esa.int/tap-server/tap/functions` (p. 3). The documentation adds the other new IVO UDFs (`ivo_geom_transform`, `ivo_to_jd`, `ivo_to_mjd`, `ivo_normal_random`, `ivo_histogram`) (doc p. 1630).

## 4. Interfaces (Sect. 4)
### 4.1 Web GUI
**Basic search** (p. 4):
- For single objects or short lists (up to a few thousand; upload longer lists as user tables).
- Sesame resolves names unless a Gaia `source_id` or designation is entered. Default radius **5 arcsec**, at most the **2000** closest matches, default table `gaiadr4.gaia_source`.
- Box searches supported. Sesame returns J2000.0 coordinates; the form propagates them to the table reference epoch, **J2017.5** for DR4 (p. 4).
- "Extra conditions" (for example `parallax_over_error >= 10.0`) and custom display columns. Positional tables of non-SSO objects only.

**Advanced (ADQL) search**: table tree, query panel, job panel.
- In the table tree, **bold** field names have a database index (faster queries) and **red** ones are primary keys (p. 4).
- Query console with Ctrl+Space autocompletion and clickable query examples.
- Every job gets a unique identifier that can be referenced in other queries. Job results can become user tables, be downloaded (VOTable, FITS, ECSV), be displayed, or feed DataLink for the returned sources.

![gdr4 p209 adql gui](../../../assets/images/gdr4_p209_adql_gui.png)
*Fig. 2 of DPACP-209, p. 5. The "SEARCH - Advanced (ADQL)" tab. Look at the table tree (19-22: bold = indexed, red = primary key), the query console (26-27), the job list with its unique job identifier (30) and the row of job icons (31-38), the last of which opens the DataLink products of the returned sources.*

### 4.2 Command line
Endpoints: TAP+ at `https://gea.esac.esa.int/tap-server/tap/` and DataLink at `https://gea.esac.esa.int/data-server/datalink/links`. The three `curl` examples (p. 5):

```bash
# untested; copied from p. 5
curl "https://gea.esac.esa.int/tap-server/tap/sync?REQUEST=doQuery&LANG=ADQL&FORMAT=VOTable&QUERY=SELECT+TOP+5+source_id,ra,dec+FROM+gaiadr4.gaia_source" > out.xml
curl "https://gea.esac.esa.int/data-server/data?RETRIEVAL_TYPE=EPOCH_PHOTOMETRY&ID=30343944744320&RELEASE=Gaia+DR4&FORMAT=FITS" > out.fits
curl "https://gea.esac.esa.int/tap-server/conesearch?TABLE=gaiadr4.gaia_source&IDCOL=source_id&RACOL=ra&DECCOL=dec&RA=3.0&DEC=15.0&SR=0.1" > out.xml
```

TAP query, DataLink retrieval of the epoch photometry of one source, and a 0.1 deg cone search at $(\alpha,\delta)=(3^\circ,15^\circ)$.

### 4.3 Python
`astroquery.gaia` wraps the CLI and covers anonymous and authenticated access, TAP+/ADQL and DataLink (`from astroquery.gaia import Gaia`). PyVO in astropy covers standard TAP. Notebooks are at `github.com/esa/gaia-jupyter-notebooks`, a living repository (p. 5).

### 4.4 Bulk-download repository
- A second, independent access point holding the full dataset (exceptions in Appendix G.1), one folder per product, Parquet files with VO metadata embedded per the IVOA **VOParquet** convention (p. 5).
- Served by a CDN from an object store, so `wget --recursive` fails. Use the curl script: `./bulk_download.sh "gdr4/gaia_source/"` (586 GB).
- Every source-based product shares the partitioning of the reference product `all_source_astrometry`: **1788 HEALPix tiles of levels 2 to 6**, each holding at most **3.5 million** `all_source_astrometry` sources, so a partition fits in memory. The largest `gaia_source` and `all_source_astrometry` partition is about **1 GB** (p. 6). See [[Gaia DR4 archive access, VOParquet bulk download, DataLink, and Icepeek]].

## 5. Authenticated users (Sect. 5)
Anonymous mode: ADQL queries, VOTable uploads that vanish after the query, results kept about 24 h. Authenticated mode: private, permanent queries and results, the cross-match tool, persistent user tables, sharing (p. 6).

### 5.1 Self-registration and quotas
Registration needs only a name and email. The user id is up to 8 characters: first letter of the first name plus up to seven letters of the family name (the paper's fictitious `mwestend`). Quota changes can be requested from the Gaia Helpdesk with motivation.

**Table 1 of DPACP-209** (p. 7):

| Item | Anonymous | Authenticated |
|---|---|---|
| Synchronous query time-out | 60 s | 60 s |
| Asynchronous query time-out | 1 min | 120 min |
| Max queued queries | 50 | 50 |
| Max active queries | 100 | 5 |
| Max rows returned per query | 50 000 | unlimited |
| Max sources per DataLink query | 50 | 5000 |
| Job retention | 24 h | unlimited |
| Persistent jobs (ADQL output) | N/A | 20 GB |
| User tables | N/A | 1 GB |

The anonymous queued/active limits are for the whole pool of anonymous users at once, so 100 active anonymous queries are shared by everybody.

### 5.2 User tables
- Created from a job result or uploaded from disk or URL in VOTable, FITS, CSV, ECSV or ASCII.
- **An uploaded table can occupy more than ten times its file size** in the user space (p. 6).
- They live in `user_<user_id>` (for example `user_mwestend`) and are used exactly like public tables. Positional user tables can enter the cross-match tool.

### 5.3 Collaboration
Queries and tables can be shared with self-managed groups ("SHARE" tab). Shared tables do not count against the recipient's quota. **VOSpace has been discontinued with DR4** (p. 6).

## 6. Tools (Sect. 6)
| Tool | What it does | Notes |
|---|---|---|
| Cross-match (6.1) | geometric cross-match between positional tables | authenticated users only |
| Single-object visualisation (6.2) | name resolver, ESASky widget, parameter tabs, BP/RP and RVS spectra, light curves | exploration only, DR4 only |
| External TAP (6.3) | query any external TAP server from GEA, including CDS/VizieR | example: `SELECT * FROM "J/MNRAS/477/3197/table"` returns 251 Hyades candidates of Reino et al. (2018) |
| Bulk visualisation, GAVS (6.4) | linked sky views, histograms, scatter plots, user tables | low latency, multi-panel |

(p. 6, p. 7)

## 7. Miscellaneous (Sect. 7)
- **License:** CC BY-NC 3.0 IGO. Most datasets carry DOIs. Each release has its own credit and citation instructions (p. 7).
- **ESA Datalabs:** Docker/Kubernetes science platform ("move your code to the data"), self-registration, private persistent storage, team workspaces, apps such as TOPCAT, DS9, JupyterLab and a dedicated "Gaia DR4" app. **The full Parquet repository can be mounted**, so no transfer is needed.
- **ESASky:** over 500 000 images, 300 000 spectra and all 2 billion `gaia_source` sources plus `crowded_field_source`. Its time-series viewer shows DR4 G, BP, RP epoch photometry through DataLink. The Gaia HiPS sky is still DR3-based.
- **Partner data centres** offer subsets and extras (CDS/Simbad integration, Flathub). **Affiliate data centres** host copies, some for internal use only.
- **Support:** HELP tab user guide, Gaia Cosmos status semaphore, FAQ and a list of DR4 known issues not in the papers, then the Helpdesk (p. 8).

## 8. Use cases (Sect. 8)
### 8.1 A clean observational HRD
Filters (pp. 8-9):
1. `parallax_over_error > 10`, so $1/\varpi$ is an accurate, unbiased distance.
2. `ruwe < 1.15` for astrometry compatible with a single source (see [[RUWE in Gaia DR4, renormalised for six parameters, null for NSS solutions, with astrometric_gof_al as the better fit statistic]]).
3. Flux signal-to-noise $> 50$ in G and $> 20$ in BP and RP.
4. Low extinction via a user table `user_mwestend.lallement_hpx7`: 196 608 rows, one per level-7 HEALPix pixel, with the parallax `par` (and distance `dist`) where the accumulated $A_{550}$ reaches 0.05 mag in the Lallement et al. (2022) 3D map. High-latitude sight lines that never reach it have `par = 0`. The star must be closer: `g.parallax > ism.par`.
5. $\lvert C^\ast\rvert < 3\sigma_{C^\ast}$ on the corrected flux excess factor.

> [!math]- Derivation: the quantities used in the HRD query
> Absolute magnitude from parallax in mas (my step): with distance $d = 1000/\varpi$ pc,
> $$M_G = G - 5\log_{10}\frac{d}{10\,\mathrm{pc}} = G - 5\log_{10}\frac{1000}{10\,\varpi} = G + 5\log_{10}\varpi - 10,$$
> which is the `phot_g_mean_mag + 5.0*LOG10(parallax) - 10.0` in the query.
>
> Tangential velocity (my step): $v_t = \mu d$. With $\mu$ in mas yr$^{-1}$ and $d = 1000/\varpi$ pc, $\mu d$ in AU yr$^{-1}$ is $\mu/\varpi$ (mas and pc cancel the factor 1000), and 1 AU yr$^{-1}$ $= 4.74$ km s$^{-1}$, so
> $$v_\mathrm{tan} = 4.74\,\frac{\mu}{\varpi}\ \mathrm{km\,s^{-1}},$$
> the `4.74 * pm / parallax` term. The paper uses it as a proxy for metallicity and age.
>
> Corrected flux excess: $C = (I_\mathrm{BP} + I_\mathrm{RP})/I_G$, and $C^\ast = C - f(G_\mathrm{BP}-G_\mathrm{RP})$ where $f$ is the expected value for well-behaved isolated single sources of the same colour. $C^\ast \approx 0$ means consistent fluxes in all bands (p. 9). The clipping envelope in the query, refitted on the filtered sample, is
> $$\sigma_{C^*}(G) = 0.001827449 + 1.424312\times10^{-17}\,G^{11.940127},\qquad |C^*| < 3\sigma_{C^*}.$$
> AGB stars need special treatment in this clipping, so the AGB is artificially under-represented.

The full query (p. 9):

```sql
SELECT g.source_id, g.bp_rp,
  g.phot_g_mean_mag + 5.0*LOG10(g.parallax) - 10.0 AS m_g,
  4.74 * pm / parallax AS v_tan
FROM gaiadr4.gaia_source AS g
JOIN user_mwestend.lallement_hpx7 AS ism
  ON ism.hpx = GAIA_HEALPIX_INDEX(7, g.source_id)
WHERE g.parallax_over_error > 10 AND g.ruwe < 1.15
  AND g.parallax > ism.par
  AND g.phot_g_mean_flux_over_error > 50
  AND g.phot_rp_mean_flux_over_error > 20
  AND g.phot_bp_mean_flux_over_error > 20
  AND (g.unreliable_astrometry = 'False' OR g.unreliable_astrometry IS NULL)
  AND (g.unreliable_g_photometry = 'False' OR g.unreliable_g_photometry IS NULL)
  AND ABS(GAIA_PHOT_BP_RP_EXCESS_FACTOR_CORR(g.phot_g_mean_flux, g.phot_bp_mean_flux,
      g.phot_rp_mean_flux, g.bp_rp, 'DR4'))
      < 3.0 * (0.001827449 + 1.424312E-17 * POWER(g.phot_g_mean_mag, 11.940127))
```

Result: **18 721 026** sources, a few minutes, 499 MB. It uses pre-computed fields and an explicit `JOIN ... ON` for speed. Visible features: RGB, AGB, red clump, blue horizontal branch, white-dwarf Q-branch, YSOs above the main sequence, hot subdwarfs, blue stragglers, the cataclysmic-variable hook (p. 9).

![gdr4 p209 hrd](../../../assets/images/gdr4_p209_hrd.png)
*Fig. 3 of DPACP-209, p. 8. High-quality Gaia DR4 observational HRD of 18 721 026 low-extinction stars colour-coded by tangential velocity, separating halo and disk populations and fine evolutionary features.*

### 8.2 Magnetic braking in the Beehive (Praesepe, NGC 2632)
A query inside a query (pp. 9-10):

```sql
SELECT bp_rp_index / 8 AS bp_rp_bin, rot, n
FROM (SELECT FLOOR(bp_rp * 8) AS bp_rp_index, AVG(vbroad) AS rot, COUNT(*) AS n
      FROM gaiadr4.gaia_source
      WHERE DISTANCE(IVO_SIMBADPOINT('Beehive'), POINT(ra, dec)) < 4.0
        AND ruwe < 1.15
        AND parallax BETWEEN 1.E3/203.0 AND 1.E3/163.0
        AND SQRT(POWER(pmra - -36.0, 2) + POWER(pmdec - -13.0, 2)) < 2.0
        AND logg > 4.0
        AND bp_rp BETWEEN 0.0 and 1.0
      GROUP BY bp_rp_index) AS candidate_members
ORDER BY bp_rp_bin ASC
```

- Cone of 4 deg (about 12 pc at the cluster, compare the 10.77 pc tidal radius of Roeser & Schilbach 2019), a 40 pc distance window (163-203 pc), a 2 mas yr$^{-1}$ circle around $(\mu_{\alpha\ast},\mu_\delta) = (-36,-13)$ mas yr$^{-1}$, dwarfs only (`logg > 4.0`).
- Inner query: **86** candidates. `FLOOR(bp_rp*8)/8` makes 0.125 mag bins; six bins are populated.

**Table 2 of DPACP-209** (p. 10):

| `bp_rp_bin` (bin start, mag) | `rot` = mean `vbroad` (km s$^{-1}$) | `n` |
|---|---|---|
| 0.250 | 132.6 | 11 |
| 0.375 | 67.4 | 6 |
| 0.500 | 33.8 | 16 |
| 0.625 | 12.6 | 16 |
| 0.750 | 9.6 | 17 |
| 0.875 | 10.5 | 20 |

The `n` column sums to 86. The drop from above 100 km s$^{-1}$ for early and mid-A stars ($G_\mathrm{BP}-G_\mathrm{RP} < 0.3$) to about 10 km s$^{-1}$ for mid-F and later ($> 0.6$) is the **Kraft break**: below it, stars have convective envelopes, a dynamo, and a magnetised wind that removes angular momentum (p. 10). See [[Gaia DR4 GRVS magnitude and vbroad from RVS spectra]].

![gdr4 p209 beehive vbroad](../../../assets/images/gdr4_p209_beehive_vbroad.png)
*Fig. 4 of DPACP-209, p. 9. CMD of 86 main-sequence Beehive cluster members colour-coded by RVS `vbroad`, showing the sharp rotational drop across the Kraft break.*

### 8.3 A high-fidelity quasar sample
Start: `gaiadr4.qso_candidates`, which favours completeness over purity (p. 10). Restricting to `gaia_crf_source` alone would be ultra-pure but would lose real quasars with spurious astrometry from variable structure. Instead, take the union of the purity-first modules:

| Criterion | Module |
|---|---|
| `gaia_crf_source = 'True'` | Gaia-CRF4 sources |
| `host_galaxy_flag != 4` | extended objects (EO) morphology was run |
| `classlabel_dsc_joint = 'quasar'` | DSC, probability $> 0.5$ in all DSC classifiers |
| `vari_best_class_name = 'AGN'` | variability classification |
| `fractional_variability_g IS NOT NULL` | measured G-band fractional variability |

```sql
SELECT g.source_id, g.ra, g.dec, g.phot_g_mean_mag, g.phot_bp_mean_mag,
       g.phot_rp_mean_mag, g.pm
FROM gaiadr4.gaia_source AS g
JOIN gaiadr4.qso_candidates AS qso USING(source_id)
WHERE (qso.gaia_crf_source = 'True' OR qso.host_galaxy_flag != 4
   OR qso.classlabel_dsc_joint = 'quasar' OR qso.vari_best_class_name = 'AGN'
   OR qso.fractional_variability_g IS NOT NULL)
```

Result: **2 919 600** sources, the "purer quasar subsample" (p. 11). See [[Integrated extragalactic tables in Gaia DR4, qso_candidates and galaxy_candidates and how to filter purer samples]].

![gdr4 p209 qso sky](../../../assets/images/gdr4_p209_qso_sky.png)
*Fig. 5 of DPACP-209, p. 10. Sky density of the 2 919 600 purer quasars at HEALPix level 7 (about 0.210 deg$^2$ cells), Hammer-Aitoff in Galactic coordinates. The empty band is the zone of avoidance where dust and crowding block optical quasar identification.*

Residual images: after uploading the result as `qso_query_final` (and flagging `ra`, `dec` as coordinates, which builds positional indexes), a join with `all_source_flags` on `has_residual_image = 'True'` finds **three** quasar candidates with residual images, downloadable in FITS and `DATAMODEL_STANDARD` (p. 11). See [[Diffuse light residual images in Gaia DR4 for circumstellar discs and nearly-resolved binaries]].

![gdr4 p209 residual images](../../../assets/images/gdr4_p209_residual_images.png)
*Fig. 6 of DPACP-209, p. 11. Residual images of a blazar, 3C 273 (middle) and a Seyfert 1, as RA/Dec offsets from the source. The 3C 273 jet at about 12-22 arcsec lies outside the about 1.3 arcsec radius covered, so what you see is the immediate environment only.*

Quaia cleaning of two 5 deg caps at the Galactic poles, cross-matched within 1 arcsec to `external.catwise2020` (W1 = 3.4 $\mu$m, W2 = 4.6 $\mu$m) gives **15 672** sources (p. 11). Then:

$$\mu < 10^{0.4(G-18.25)}\ \mathrm{mas\,yr^{-1}} \qquad \text{(Eq. 1)}$$

$$G-W1 > 2.15,\quad W1-W2 > 0.4,\quad G_\mathrm{BP}-G > -0.3,\quad (G-W1) + 1.2(W1-W2) > 3.4 \qquad \text{(Eq. 2)}$$

> [!math]- Why the proper-motion cut has that shape (my step)
> Quasars have essentially zero true proper motion, so the measured $\mu$ is noise. Gaia astrometric errors scale roughly with flux as $\sigma \propto 10^{0.2G}$ in the photon-noise regime, and $\mu = \sqrt{\mu_{\alpha\ast}^2 + \mu_\delta^2}$ of pure noise scales like $\sigma$. A cut $\mu < 10^{0.4(G-18.25)}$ rises by a factor $10^{0.4} \approx 2.5$ per magnitude, steeper than the noise, so it is tight at the bright end and loose at the faint end, as the paper says ("less restrictive due to increased measurement noise"). At $G = 18.25$ the limit is 1 mas yr$^{-1}$. The cut cannot separate quasars from galaxies (both have $\mu \approx 0$), which is why Eq. 2 follows.

The proper-motion cut removes 59 sources and the colour cuts 2916, together **2975 of 15 672 (about 19%)** (p. 11).

![gdr4 p209 quaia cuts](../../../assets/images/gdr4_p209_quaia_cuts.png)
*Fig. 7 of DPACP-209, p. 12. Quaia cuts on the 15 672 Galactic-pole sources: $\mu$ versus G (left), $W1-W2$ versus $G-W1$ (middle), $G-G_\mathrm{RP}$ versus $G_\mathrm{BP}-G$ (right). Grey = excluded. Note the second clump at low $W1-W2$ in the middle panel, the galaxy locus that Eq. 2 removes.*

### 8.4 What is new versus DR3
| Area | DR3 | DR4 |
|---|---|---|
| `gaia_source` | homogeneous (all AGIS) | mixed-origin convenience table; homogeneous outputs in `all_source_*` |
| `gaia_source_lite` | present | removed (no gain on a columnar database) |
| Cross-matches | pre-computed best-neighbour tables | none; bridge with `dr3_neighbourhood` |
| VOSpace | available | discontinued |
| Bulk format | ECSV | VOParquet |
| Bulk partitioning | ranges of level-8 HEALPix | hierarchical HEALPix tiles, levels 2-6 |
| Epoch products in bulk | (not applicable) | golden samples only for the six largest |
| RV subset | none | `gaia_source_with_rv` |
| DataLink keys | `source_id` | plus `transit_id`, `image_id` |
| DataLink structures | `RAW`, `INDIVIDUAL`, `COMBINED` | `DATAMODEL_GAIA`, `DATAMODEL_STANDARD` |
| GSP-Phot MCMC retrieval type | `MCMC_GSPPHOT` | `MCMC_GSP_PHOT` |

(p. 12; the DR3 level-8 partitioning and `COMBINED` deprecation are from doc p. 1367 and doc p. 1630.) Row and time-out limits were also updated, and parallel execution stays limited per Table 1. See [[What is new in Gaia DR4 compared with DR3, 66 months, epoch data for everything and a consolidated gaia_source]].

## 9. Conclusions (Sect. 9)
GEA serves 120 tabular and 21 DataLink products through IVOA protocols, with a 426 TB release, a new format (VOParquet), new DataLink keys and products, a hierarchical HEALPix bulk partitioning and a scalable MPP back-end (p. 12).

## 10. Appendices
### 10.1 Appendix A: the inhomogeneous `gaia_source`
Astrometry, photometry and spectroscopy in `gaia_source` come from several pipelines (AGIS, NSS, crowded field, source environment), recorded in the `*_origin` fields such as `astrometry_origin`. The decision tree is "neither unique nor guaranteed to be optimal for all science cases" (p. 14). To emulate a DR3-like homogeneous table:

```sql
SELECT * FROM gaiadr4.all_source_astrometry AS asa
LEFT JOIN gaiadr4.all_source_photometry AS asp USING (source_id)
LEFT JOIN gaiadr4.all_source_rvs AS asr USING (source_id)
WHERE asa.quality_flag = 0
  AND asp.phot_g_mean_mag IS NOT NULL
  AND asp.unreliable_g = 'FALSE'
```

**1 970 508 475** rows versus **2 000 033 276** in `gaia_source`. The output is about 1.5 TB, far above the quotas, so it must be chunked. See [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]].

### 10.2 Appendix B: infrastructure
- DPAC delivers Parquet. Tables go into a PostgreSQL-based database through Apache Camel. DataLink products stay in Parquet; only their `source_id`, `transit_id`, `image_id` metadata enter the database (p. 14).
- Q3C and pgSphere give fast cone, ellipse, polygon searches and large cross-matches.
- MPP cluster: one master, one slave (VM), six workers. Physical nodes 96 cores. Master 256 GB RAM and 70 TB disk; each worker 512 GB RAM and 35 TB. Cold data on expandable network storage. Apache Tomcat front end with the shared ESA authentication.

### 10.3 Appendix C: external catalogues by namespace
| Namespace | Catalogues |
|---|---|
| `gaiadr1` | AllWISE, PPMXL, GSC v2.3, SDSS DR9, 2MASS PSC, UCAC4, URAT1 |
| `gaiadr2` | Pan-STARRS1 DR1 |
| `gaiadr3` | Tycho-2 merged with TDSC |
| `public` | Hipparcos, Hipparcos-2, HSC v1, IGSL, Tycho-2 |
| `external` | APASS DR9, CatWISE2020, DR2 APs (Fouesneau et al. 2022), DR2 and DR3 Bailer-Jones distances, GCNS, GES v5.1, GALEX, LAMOST DR9, RAVE DR5 and DR6, SDSS DR13, SkyMapper DR1 and DR2, 2MASS XSC, DR3 XGBoost metallicities |

(p. 14)

### 10.4 Appendix D: cross-match workaround
DR3 has best-neighbour and neighbourhood tables for AllWISE, APASS DR9, GSC v2.3, Hipparcos-2, PS1 DR1, RAVE DR5/DR6, SDSS DR13, SkyMapper DR2, 2MASS PSC+XSC, Tycho-2+TDSC and URAT1. For DR4, chain through `dr3_neighbourhood`:

```sql
SELECT gs4.source_id AS dr4_source_id, xm.source_id, xm.original_ext_source_id
FROM gaiadr4.gaia_source AS gs4
JOIN gaiadr4.dr3_neighbourhood AS dr4_dr3 ON gs4.source_id = dr4_dr3.source_id
JOIN gaiadr3.tmass_psc_xsc_best_neighbour AS xm ON dr4_dr3.dr3_source_id = xm.source_id
WHERE random_index < 1000 AND probable_match = '1'
```

`probable_match` combines spatial and magnitude proximity. Fewer than 1% of the PS1, 2MASS and AllWISE DR3 best-neighbour entries are unmatched to any DR4 source (p. 15). See [[Linking Gaia DR4 sources to 2MASS, Pan-STARRS and AllWISE through dr3_neighbourhood and the DR3 best-neighbour tables]] and [[The dr3_neighbourhood table and the probable_match rule for linking Gaia DR4 sources to DR3]].

### 10.5 Appendix E: the 21 DataLink products
| Product | Linking | Retrieval type | IVOA model | Example mother table |
|---|---|---|---|---|
| `crowded_field_image` | i | `CROWDED_FIELD_IMAGE` | - | `crowded_field_image_summary` |
| `residual_image` | s | `RESIDUAL_IMAGE` | - | `all_source_flags` |
| `epoch_astrometry` | s,t | `EPOCH_ASTROMETRY` | - | `all_source_flags` |
| `bright_source_epoch_astrometry` | s,t | `EPOCH_ASTROMETRY_BRIGHT` | - | `bright_source_astrometry` |
| `crowded_field_epoch_astrometry` | s,t,i | `EPOCH_ASTROMETRY_CROWDED_FIELD` | - | `crowded_field_source` |
| `nss_epoch_flags` | s,t | `EPOCH_FLAGS_NSS` | - | `nss_resolved_pair` |
| `vari_epoch_flags` | s,t | `EPOCH_FLAGS_VARI` | - | `vari_summary` |
| `epoch_image` | s,t | `EPOCH_IMAGE` | - | `all_source_flags` |
| `epoch_photometry` | s,t | `EPOCH_PHOTOMETRY` | Time Series | `all_source_flags` |
| `epoch_photometry_ccd` | s,t | `EPOCH_PHOTOMETRY_CCD` | Time Series | `all_source_flags` |
| `crowded_field_epoch_photometry` | s,t | `EPOCH_PHOTOMETRY_CROWDED_FIELD` | Time Series | `crowded_field_source` |
| `rvs_epoch_parameters_double` | s,t | `EPOCH_PARAMETERS_RVS_DOUBLE` | - | `all_source_rvs` |
| `rvs_epoch_parameters_single` | s,t | `EPOCH_PARAMETERS_RVS_SINGLE` | - | `all_source_rvs` |
| `rvs_epoch_spectrum` | s,t | `EPOCH_SPECTRUM_RVS` | Spectrum | `all_source_flags` |
| `xp_epoch_crowding` | s,t | `EPOCH_SPECTRUM_XP_CROWDING` | - | `all_source_flags` |
| `xp_epoch_spectrum` | s,t | `EPOCH_SPECTRUM_XP` | - | `all_source_flags` |
| `sso_xp_epoch_spectrum` | s,t | `EPOCH_SPECTRUM_XP_SSO` | - | `sso_source` |
| `mcmc_samples_gsp_phot` | s | `MCMC_GSP_PHOT` | - | `all_source_flags` |
| `rvs_mean_spectrum` | s | `MEAN_SPECTRUM_RVS` | Spectrum | `all_source_flags` |
| `xp_continuous_mean_spectrum` | s | `MEAN_SPECTRUM_XP` | - | `xp_summary` |
| `grav_lens_xp_mean_spectrum` | s | `MEAN_SPECTRUM_XP_GRAVLENS` | - | `grav_lens_component` |

i = `image_id`, s = `source_id`, t = `transit_id` (Tables E.1 and E.2, pp. 16-17). `transit_id` is only in `ap_rvs_epoch`, `ap_xp_epoch`, `onboard_detection_af_xp`, `onboard_detection_rvs`, `grav_lens_observation`, `grav_lens_outlier`, `science_alerts`, `sso_alerts`, `sso_observation`, `rvs_transit_description`. XP epoch spectra are on a pseudo-wavelength scale; XP mean spectra are basis-function coefficients with errors and correlations, handled by GaiaXPy.

### 10.6 Appendix F: tips and tricks
**F.1 Special characters.** URL-encode passwords with `%`, `&`, `+`, `=` in programmatic use (`ab+12!` becomes `ab%2B12%21`). Table names with capitals, special characters, or reserved SQL/ADQL words need double quotes (`user_mwestend."My_Table"`, `user_mwestend."size"`) (p. 15).

**F.2 Efficient ADQL** (p. 15):
| Rule | Why |
|---|---|
| No `SELECT *` | the database is columnar; naming columns lets the planner read only those |
| Use indexed and pre-computed fields | `parallax_over_error`, `pm`, `phot_g_mean_flux_over_error`, `g_rp`, `bp_rp` avoid on-the-fly `POWER`, `SIN`, `COS` |
| Smaller table first in `DISTANCE`, explicit `JOIN ... ON` | optimal cross-match plan; include at least one non-positional field of the big table |
| `1.0/3600.0`, not `1/3600` | integer division gives 0 in ADQL |
| Avoid `TOP` with `ORDER BY` | the full result is sorted first; sort afterwards via job upload. `TOP` alone returns an arbitrary subset |
| Randomise with `random_index` | unique, reproducible, indexed, from 0 to N-1; `random_index BETWEEN 0 AND 999999` gives 1 million random sources; extrapolate size and run time |
| Divide and conquer | chunk by `random_index` ranges; the `all_source_*` tables share `random_index_as`, independent of `gaia_source.random_index`; thousands of chunks means use the bulk repository |

### 10.7 Appendix G: bulk-download repository
**G.1 Golden sample.** The full Parquet set is 426 TB. The epoch astrometry, epoch spectroscopy and CCD-level photometry products (367 TB) are not in the public repository; they are complete through DataLink and in bulk on justified request to the Helpdesk. Instead, bright golden samples (34 TB) are provided (p. 16).

**Table G.1** ($G \le 16$ on `phot_g_mean_mag` for astrometry and photometry; $G_\mathrm{RVS} \le 14$ on `rvs_mag`) (p. 17):
| Product | Size (TB) | Rows | Sources |
|---|---|---|---|
| `epoch_astrometry_golden_sample` | 3.6 | 7 213 483 663 | 77 326 234 |
| `epoch_image_golden_sample` | 13 | 7 217 733 210 | 77 326 234 |
| `epoch_photometry_ccd_golden_sample` | 1.4 | 6 885 437 515 | 77 326 234 |
| `xp_epoch_crowding_golden_sample` | 0.04 | 2 513 879 458 | 77 274 037 |
| `xp_epoch_spectrum_golden_sample` | 7.3 | 6 885 351 065 | 77 265 451 |
| `rvs_epoch_spectrum_golden_sample` | 9.0 | 1 329 620 942 | 35 482 820 |

The sizes sum to 34.3 TB, the paper's 34 TB, and agree with documentation Table 18.19 (doc p. 1372).

**G.2** `gaia_source_with_rv` = `gaia_source WHERE radial_velocity IS NOT NULL`: **84 325 724** rows, 29 GB.

**G.3 Partitioning.** Region names write the pixel number with one character per level: the first character is base 12 (hexadecimal `0` to `B`), the rest base 4.

> [!math]- Derivation: region name to HEALPix nested index
> For a name $c_0c_1\dots c_k$ at level $k$, with $c_0\in\{0..11\}$ and $c_j\in\{0..3\}$,
> $$\mathrm{ipix}_k = c_0\,4^{k} + \sum_{j=1}^{k} c_j\,4^{k-j}.$$
> The paper's example, name `02130` (p. 16): level 0 tile 0; level 1 $0\cdot4+2 = 2$; level 2 $0\cdot16+2\cdot4+1 = 9$; level 3 $0+2\cdot16+1\cdot4+3 = 39$; level 4 $0+2\cdot64+1\cdot16+3\cdot4+0 = 156$.
> Each extra character picks one of four children, because the nested scheme has $\mathrm{ipix}_{k+1} = 4\,\mathrm{ipix}_k + c_{k+1}$ (my step). So `02130` is a quarter of `0213`, and containment is a string-prefix test (`startsWith()` in the documentation, doc p. 1367). Lexicographic order of names equals the order of `source_id` across levels.

- Inside a region, files are cut by size, not by HEALPix: "sector" subfolders up to 10 GB, VOParquet files up to 300 MB. Small tables have one file per region, so files and pixels coincide only there.
- Similar to, not identical with, IVOA HATS (LSST LINCC). LSDB has a function that maps HEALPix index and level to Gaia DR4 file paths, so the two interoperate. HATS assigns by order-29 coordinates; Gaia uses the level-12 pixel in `source_id`, because many products have no position column. Products with positions carry `healpix29` (mean pixel separation 0.4 mas) (p. 17).
- Other products: tiny tables in one file; transit-level tables by spacecraft revolution (6 h); SSO tables in 20 equal files by arithmetic on `source_id`; some crowded-field tables by region identifier; simulation tables on level-4 HTM.

### 10.8 Appendix H: Icepeek
- All Parquet files are indexed with Apache Iceberg metadata: schema, file locations, per-file column statistics (min, max). Tools like PyIceberg, Spark and DuckDB can then prune files that cannot match (p. 18).
- Since DR4 is static, the write endpoints of the Iceberg REST API are not needed. **Icepeek** implements only discovery and file lookup, and can index fields with non-overlapping ranges across files (such as `source_id`) for constant-time lookup.
- Test with PyIceberg on `xp_epoch_spectrum` (119 TB, 397 735 files): file found in tens of ms, data read in about 100 ms. Partially overlapping fields (`ra`, `dec`) are slower; other fields approach linear scan time.

## Using it
All blocks untested; built only from tables and columns printed in the paper.

**Exoplanet host sample with epoch astrometry available (pattern of Sect. 3.2):**
```sql
-- untested
SELECT gs.source_id, gs.parallax, gs.parallax_over_error, gs.ruwe, gs.phot_g_mean_mag
FROM gaiadr4.gaia_source AS gs
JOIN gaiadr4.all_source_flags AS asf USING (source_id)
WHERE gs.parallax > 10.0
  AND gs.parallax_over_error > 10.0
```
Then select on the epoch-astrometry availability flag of `all_source_flags` (exact name in [[15_Datamodel_Key_Tables]]) and send the `source_id` list to DataLink with retrieval type `EPOCH_ASTROMETRY`, at most 5000 per request when authenticated.

**DataLink from Python:**
```python
# untested
from astroquery.gaia import Gaia
Gaia.login()          # authenticated: 5000 sources per DataLink request
job = Gaia.launch_job_async(
    "SELECT source_id FROM gaiadr4.gaia_source "
    "WHERE parallax > 50 AND parallax_over_error > 20")
ids = list(job.get_results()["source_id"])
data = Gaia.load_data(ids=ids[:5000], retrieval_type="EPOCH_ASTROMETRY",
                      data_release="Gaia DR4", data_structure="DATAMODEL_GAIA",
                      format="votable")
```
The keyword names of `load_data` come from the astroquery documentation, not from this paper; check them against the notebook repository.

**Chunked homogeneous query (Appendix F.2 plus Appendix A):**
```sql
-- untested; repeat with the next random_index_as range
SELECT asa.source_id, asa.parallax, asa.pmra, asa.pmdec
FROM gaiadr4.all_source_astrometry AS asa
WHERE asa.quality_flag = 0
  AND asa.random_index_as BETWEEN 0 AND 10000000
```

## Caveats
- `gaia_source` is not homogeneous: check `astrometry_origin` and the other `*_origin` fields, or use the `all_source_*` tables (Appendix A).
- No DR4 external cross-matches; the DR3 bridge ignores DR4 astrometry (Appendix D).
- An uploaded user table can take more than 10 times its disk size against the 1 GB quota.
- Anonymous limits: 50 000 rows, 1 min asynchronous time-out, 50 sources per DataLink request.
- `TOP` without a defined order returns an arbitrary subset; `1/3600 = 0`.
- Full epoch products are not on the public CDN; golden samples stop at $G = 16$ ($G_\mathrm{RVS} = 14$).
- Residual images cover only about 1.3 arcsec radius.
- The HRD clipping under-represents the AGB.
- Revolution ranges differ slightly between sources: the paper gives 1078 to 9100 for 25 July 2014 to 20 January 2020 (p. 17), documentation Sect. 18.5.3.2 gives 1076 to 9103 (doc p. 1368). Check before relying on either.
- Archive known issues outside the papers are listed on the Gaia Cosmos pages (Sect. 7.6).

## Thesis angle
- **Register for both GEA and ESA Datalabs first.** Authenticated quotas lift the row cap, extend async jobs to 120 min and allow 5000 sources per DataLink call. Datalabs mounts all 426 TB including the full `epoch_astrometry`, which matters for hosts fainter than $G = 16$.
- For an astrometric exoplanet sample, start from `gaia_source` for convenience but record `astrometry_origin`, because NSS-origin rows are exactly the orbit candidates. Check the known bug where JerkColour, OrbitalPoorlyConstrained and AstroSpectroSB2 sources have no parallax in `gaia_source` ([[Known gaia_source problems in Gaia DR4, NSS sources without parallax and duplicate pairs within 120 mas]]).
- Epoch astrometry route: `epoch_astrometry_golden_sample` (3.6 TB, 77.3 M sources) in bulk; otherwise DataLink `EPOCH_ASTROMETRY` or Icepeek point lookups. See [[Epoch astrometry in Gaia DR4, per-transit local plane coordinates that let you refit the astrometry yourself]].
- For infrared photometry of hosts, CatWISE2020 is in `external`; 2MASS and AllWISE need the DR3 bridge. Open point: how much the DR3-based match misses for high proper-motion nearby M dwarfs.
- Reproducibility: keep the job identifiers and fix the namespace (`gaiadr4.`) in every query.

## Points to remember
- 120 TAP tables plus 21 DataLink products, 426 TB, all in namespace `gaiadr4`.
- TAP+ and UWS+ are ESDC extensions that add login, user tables and sharing.
- DataLink keys: `source_id`, `transit_id`, `image_id`; structures `DATAMODEL_GAIA` (default) and `DATAMODEL_STANDARD`.
- Product availability is flagged in `all_source_flags` (for example `has_epoch_rv`, `has_residual_image`).
- Authenticated quotas: unlimited rows, 120 min async, 5000 DataLink sources, 20 GB jobs, 1 GB user tables.
- Bulk: VOParquet, CDN object store, curl script, 1788 HEALPix tiles of levels 2-6, at most 3.5 M sources per tile, files up to 300 MB.
- Six largest epoch products (367 TB) replaced by 34 TB golden samples at $G \le 16$ or $G_\mathrm{RVS} \le 14$.
- No DR4 cross-match tables: use `dr3_neighbourhood` with `probable_match = '1'`.
- `gaia_source` is mixed-origin; the DR3-like emulation gives 1 970 508 475 rows versus 2 000 033 276.
- Efficient ADQL: no `SELECT *`, pre-computed fields, smaller table first, float `1.0/3600.0`, chunk with `random_index` or `random_index_as`.
- Icepeek finds a source among 397 735 files of `xp_epoch_spectrum` in tens of ms.
- VOSpace and `gaia_source_lite` are gone in DR4.

## Questions to check yourself
1. Why was `gaia_source_lite` dropped, and why is `SELECT *` slow on the DR4 back-end?
2. What are the three DataLink linking parameters, and which two products only come as `DATAMODEL_STANDARD` FITS?
3. Give the authenticated and anonymous limits for rows per query and DataLink sources per request.
4. How do you get 2MASS magnitudes for a DR4 sample?
5. What is the golden sample, and how do you get epoch astrometry of a $G = 18$ star in bulk?
6. How is a region name like `02130` turned into a HEALPix index, and why is containment a prefix test?
7. Why does the Gaia partitioning use the level-12 pixel in `source_id` rather than HATS-style order-29 coordinates?
8. Derive $M_G = G + 5\log_{10}\varpi - 10$ and $v_\mathrm{tan} = 4.74\,\mu/\varpi$ with $\varpi$ in mas.
9. Which five criteria define the purer quasar subsample, and how many sources does it contain?
10. What do `random_index` and `random_index_as` do, and are they the same index?
11. How large is an uploaded user table in the quota compared with its file?

> [!example]- Answers
> 1. The database is column-oriented, so a column-reduced copy brings nothing; `SELECT *` forces reading every column (p. 12, p. 15).
> 2. `source_id`, `transit_id`, `image_id`; `crowded_field_image` and `residual_image` (p. 3).
> 3. Rows: 50 000 anonymous, unlimited authenticated. DataLink: 50 versus 5000 (p. 7).
> 4. Join `gaiadr4.dr3_neighbourhood` (`probable_match = '1'`) to `gaiadr3.tmass_psc_xsc_best_neighbour` on `dr3_source_id` (pp. 14-15).
> 5. Bright subsets ($G \le 16$; $G_\mathrm{RVS} \le 14$ for RVS) of the six largest epoch products, 34 TB. For $G = 18$: DataLink, ESA Datalabs mount, or SFTP on request (p. 16).
> 6. First character base 12, the rest base 4: $\mathrm{ipix} = c_0 4^k + \sum c_j 4^{k-j}$, here 156 at level 4. Children are $4\,\mathrm{ipix}+c$, so a child name extends its parent's name (p. 16).
> 7. Many products have no position column, but all have `source_id`; using it keeps all tables in the same partitions for joins (p. 17).
> 8. See the derivation callout in Sect. 8.1 (p. 9).
> 9. `gaia_crf_source = 'True'`, `host_galaxy_flag != 4`, `classlabel_dsc_joint = 'quasar'`, `vari_best_class_name = 'AGN'`, `fractional_variability_g IS NOT NULL`, combined with OR; 2 919 600 (p. 11).
> 10. Pre-assigned unique random integers for reproducible random subsets and chunking; `random_index_as` is shared by the `all_source_*` tables and independent of `gaia_source.random_index` (p. 15).
> 11. It can be more than ten times larger (p. 6).

## Linked References
- [[14_Gaia_ESA_Archive_and_Performance_Verification]]
- [[15_Datamodel_Key_Tables]]
- [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
- [[DPACP-297_Content_and_Properties]]
- [[DPACP-215_Catalogue_Validation]]
- [[Gaia DR4 archive access, VOParquet bulk download, DataLink, and Icepeek]]
- [[Gaia ESA Archive access in DR4, TAP and ADQL for tables, DataLink for epoch products and bulk Parquet download]]
- [[Gaia source_id encodes a HEALPix level-12 pixel and is not stable between data releases]]
- [[Gaia_DR4_MOC]]
