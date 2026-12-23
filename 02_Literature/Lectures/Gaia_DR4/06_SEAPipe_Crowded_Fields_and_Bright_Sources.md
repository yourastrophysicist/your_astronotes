---
layout: "default"
title: "06_SEAPipe_Crowded_Fields_and_Bright_Sources"
---
# 06_SEAPipe_Crowded_Fields_and_Bright_Sources

Gaia DR4 documentation, release 1.0 (ESA/DPAC, 2026), Part II, chapters 7 (SEAPipe), 8 (Diffuse light imaging), 9 (Crowded-field image analysis) and 10 (Very bright sources).
Reference index [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read in full in the PDF: chapter 7 (doc p. 537), chapter 8 (pp. 538 to 539), chapter 9 from introduction to conclusions including inputs, all processing steps, Table 9.1, the quality assessment, Tables 9.2 to 9.6 and the known issues (pp. 540 to 567), chapter 10 in full including Table 10.2 (pp. 568 to 580). Also used: the SEAPipe consolidation section 18.3.2.1 (pp. 1344 to 1346) and the data models of `gaia_source_environment`, `residual_image` and `bright_source_astrometry` (pp. 2510 to 2516; data model 25.6.1). Chapters 7 and 8 are one-page summaries; their details are in the papers, summarised in [[DPACP-283_Source_Environment_Analysis]] and [[DPACP-284_Diffuse_Light_Imaging]]. The crowded-field paper is [[DPACP-204_Crowded_Field_Image_Analysis]]. Page links are PDF pages. Column names use underscores as in the archive. Thesis comments are my own.

## Why this matters
These four chapters cover the sources the nominal Gaia windows handle badly: faint companions inside a detected star's window (SEAPipe), circumstellar light around bright stars (DiffuseLightPipe), fields so dense that windows run out (crowded fields), and stars so bright they saturate everything (very bright sources, VBS). If your thesis target sits in a globular cluster, the bulge or the Magellanic Clouds, has a close visual companion, or is one of the 50 brightest stars, its DR4 astrometry may come from one of these pipelines, flagged by `astrometry_origin`. See [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]].

| Pipeline | Input | Sources | Main table | Page |
|---|---|---|---|---|
| SEAPipe | SM + AF windows, all transits | 1 375 008 574 classified; 217 242 690 components | `gaia_source_environment` | p. 537 |
| DiffuseLightPipe | 2D AF windows, $G \lesssim 13$ | about 7 million images | `residual_image` (DataLink) | p. 538 |
| Crowded field (CF) | 2 x 2 binned SM full frames (SIF) | 19 719 087 | `crowded_field_source` | p. 556 |
| VO sync VBS | 90 x 24 sample AF mosaics | 49 in astrometry table, 20 with 6p | `bright_source_astrometry` | p. 578 |

(SEAPipe and diffuse light counts from the papers: [[DPACP-283_Source_Environment_Analysis]], [[DPACP-284_Diffuse_Light_Imaging]].)

---

## Chapter 7. SEAPipe (Source Environment Analysis)

### 7.1 What the documentation says
SEAPipe looks for companions that the on-board detection missed, bound or chance projections, which would contaminate the primary's measurements, and disentangles them (p. 537). Three algorithms (Harrison et al. 2023):

1. **Image reconstruction** (Harrison 2011): combine all transit windows of the primary into a 2D image of its surroundings.
2. **Image segregation**: decide whether there are companions, and whether the primary is a point source or extended (galaxies still get detected). Extended primaries, or primaries with no companion, stop here.
3. **Image parameter analysis**: least-squares fit of mean fluxes, positions, proper motions and parallaxes of primary and secondaries to the transit observations.

Cycle 4 specifics are in Harrison et al. (2026b); integration into the catalogue in Section 18.3; data models 25.1.1 (`gaia_source`) and 25.17.1 (`gaia_source_environment`).

### 7.2 Key numbers and products (from the paper and chapter 18)
| Item | Value | Source |
|---|---|---|
| Processable | at least 10 usable transits, orientation gap $\le 92^\circ$ | 283 p. 3 |
| `sea_env_flag` 0 / 1 / 2 / 3 | 1 260 976 146 / 106 696 093 / 6 624 111 / 712 224 | 283 p. 4 |
| Internal duplicate radius | 80 mas (4 925 561 losers) | p. 1344 |
| Cross-match radius to AGIS and CF | 120 mas | p. 1345 |
| `astrometry_origin = 'gaia_source_environment'` | 81 332 459 rows | 283 p. 9 |
| Unmatched SEAPipe sources (new) | 19 862 769 | 283 p. 9 |

`sea_env_flag` and `sea_num_detections` are in `all_source_astrometry` and `all_source_flags` (p. 1709, p. 1714).

**Winner rule for primaries.** An AGIS 6p solution and a SEAPipe 5p solution are compared through
$$\mathrm{QUADSUM} = \sqrt{\sigma_{\mu_{\alpha*}}^2 + \sigma_{\mu_\delta}^2 + (0.445\,\sigma_\varpi)^2}, \qquad \texttt{astrometric\_error\_ratio} = \frac{\mathrm{QUADSUM}_{\rm AGIS}}{\mathrm{QUADSUM}_{\rm SEAPipe}},$$
SEAPipe wins if the ratio exceeds 1 (Eq. 18.1, p. 1345). Secondaries always lose because their errors were not computed accurately. The derivation and rule table are in [[DPACP-283_Source_Environment_Analysis]].

![gdr4 p283 lowbeta cross](../../../assets/images/gdr4_p283_lowbeta_cross.png)
*Fig. 4 of DPACP-283, p. 6. SEAPipe secondaries around their primaries near the Galactic centre at low ecliptic latitude. The X follows the two dominant scan directions and the oval comes from SM coverage: the SEAPipe selection function is not isotropic.*

**Caveats from chapter 18.** The `matched` field wrongly reports 32 753 330 unmatched SEAPipe sources; the true number is 24 788 330, so 7 965 000 appear unmatched but have a match in `all_source_match`. 942 spurious, too-close sources were published by mistake (pp. 1344 to 1345). Link: [[SEAPipe source environment analysis, selection function, and secondary error caveats]], [[Unresolved binary flux contamination and Gaia RUWE]].

---

## Chapter 8. Diffuse light imaging

DiffuseLightPipe (Harrison et al. 2026a) produces PSF-subtracted residual images for sources that have 2D AF window data and that SEAPipe found to be isolated point sources (p. 538). They show circumstellar environments (protoplanetary discs, debris discs, dusty envelopes of evolved stars) for a wide range of stellar masses.

| Item | Value |
|---|---|
| Image size | 102 x 102 pixels, not all pixels with data in every image |
| Centre | the Gaia source, by construction |
| Products per source | PSF-subtracted image; its errors; number of AF window samples per pixel; mask of the largest association of pixels with S/N above 5 |
| Data model | Section 25.17.2 |
| Extra visualisations | for a subset of sources on the Gaia Cosmos pages (p. 539) |

The data model adds the geometry (p. 2516): 30 mas pixels (`CDELT = 8.333333333333334e-06` deg), `CRPIX = 51.5 51.5`, TAN projection, North up, East right; not in TAP, only via DataLink, selected with `has_residual_image` in `all_source_flags`.

Note the S/N threshold of the mask here is 5, while the paper recommends using only pixels with SNR above 15 because reported errors are underestimated (284 p. 6).

![gdr4 p284 early transit sky](../../../assets/images/gdr4_p284_early_transit_sky.png)
*Fig. 13 of DPACP-284, p. 10. Sky positions with more than 20 transits before OBMT revolution 1330 (equatorial coordinates). These arcs, from the early ecliptic pole scanning law, are where degraded ELSFs leave fake extended structures in residual images.*

Full treatment in [[DPACP-284_Diffuse_Light_Imaging]] and [[Diffuse light residual images in Gaia DR4 for circumstellar discs and nearly-resolved binaries]].

---

## Chapter 9. Crowded-field image analysis

### 9.1 Introduction
DR4 adds astrometry and $G$ photometry of 19 million sources in nine dense regions: Baade's Window and Sagittarius I in the bulge, the LMC and SMC, and the globular clusters 47 Tuc, NGC 4372, $\omega$ Centauri, M4 and M22 (p. 540). Their density exceeds the astrometric crowding limit of about 1 050 000 objects deg$^{-2}$ (Gaia Collaboration 2016b, Sect. 6.6). There the Service Interface Function (SIF) collected full-frame Sky Mapper (SM) images. Drawback: every readout pixel is binned 2 x 2, lower quality than a nominal window. Advantage: the full 2D field allows iteration that reveals faint stars. See [[Crowding limitation]].

The FPR had 500 000 CF stars in $\omega$ Cen, only those absent from DR3. DR4 publishes all CF sources in all nine regions, whether or not nominal Gaia also saw them (p. 540).

A CF source enters `gaia_source` if (a) it beats the nominal source in quality or (b) nominal Gaia did not observe it. Otherwise it stays only in `crowded_field_source` (p. 541). No NSS, variability or astrophysical parameters for CF sources; no BP/RP or RVS unless they have a nominal counterpart. CF goes up to three magnitudes deeper than nominal and doubles the number of sources in these regions.

### 9.2 Data products (Table 9.2)
| Product | Count | Access | Content |
|---|---|---|---|
| `crowded_field_source` | 19 719 087 | archive table | astrometry and mean $G$ of all CF sources |
| `crowded_field_coverage_map` | 67 851 | archive table | HEALPix cell observation count per region |
| `crowded_field_image_summary` | 12 314 | archive table | metadata of calibrated images |
| `crowded_field_epoch_astrometry` | 662 551 394 | DataLink | per-observation positions |
| `crowded_field_epoch_photometry` | 662 551 394 | DataLink | per-observation calibrated photometry |
| `crowded_field_image` | 12 314 | DataLink (FITS) | calibrated images |
| `crowded_field_multi_order_coverage` | 1 | Cosmos webpage | MOC map |

(p. 541, p. 556)

![gdr4 doc06 cf workflow](../../../assets/images/gdr4_doc06_cf_workflow.png)
*Fig. 9.1 of the DR4 documentation, p. 545. Crowded-field workflow: detection, cross-match, bounding polygons, source filter, then astrometric and photometric pipelines, source consolidation and image calibration. Right: the data products, colour-coded by archive table, DataLink and auxiliary data.*

### 9.3 Properties of the input data
The pipeline stays as close to nominal processing as possible (p. 542). Extra inputs per step:

| Step | Inputs beyond nominal |
|---|---|
| Source detection (IPD) | raw SIF images; nominal detections (to keep TransitIds unique); far-wing PSF calibration |
| Cross-match | SM instead of AF1 image parameters; no input source catalogue, so some nominal sources are recreated and consolidated later |
| Bounding polygons | raw SIF images; attitude |
| Source filter | CF sources; polygons |
| Astrometry | as nominal secondary processing, all data from SIF images |
| Photometry | nominal DR4 PhotPipe photometry of calibrators |
| Image calibration | bias, CCD health and saturation libraries, attitude, AstroCalibration |

**Photometric calibrators** must satisfy (p. 543): `phot_g_n_obs` > 50; `phot_variable_flag` not VARIABLE; 15 < `phot_g_mean_mag` < 20; −0.6 < `bp_rp` < 4.0; `phot_proc_flag` bit 2 set; `ruwe` < 1.4.

### 9.4 Processing steps
#### 9.4.1 Source detection
Based on the nominal IDU IPD, applied to each image independently without an input catalogue, so every detection is treated as new (p. 545). The nominal PSF calibration and nominal IPD fitting routines are used; around each source only a small section is fitted, emulating a nominal window, but the environment outside it is modelled.

![gdr4 doc06 ipd workflow](../../../assets/images/gdr4_doc06_ipd_workflow.png)
*Fig. 9.2 of the DR4 documentation, p. 546. Detection workflow: preprocessing, then a loop of source detection followed by four PSF fits for all detections (darker boxes are iterated), then the detection filter and the TransitId check against nominal detections.*

**9.4.1.1 Preprocessing** (p. 546). Bias and gain corrected as nominal. Samples excluded for five reasons:

| Reason | Rule |
|---|---|
| Saturation | from CCD health libraries |
| Hot columns | from CCD health libraries |
| Cosmics and tails | peaks too sharp for the PSF; trailing tails of a few samples |
| Below bias | flux below −5 times the total detection noise |
| Bright-source PSF spikes | empirical, in the trailing AL direction, only outside the bright star's own fit window |

Background on a grid every 200 x 60 samples: each grid value is the average of cell samples consistent with Poisson background; spline interpolation in between.

**9.4.1.2 Source detection and PSF fit** (pp. 546 to 547). Three cycles, each = one detection run + four global PSF fit runs.
- Before each detection, scene and background are subtracted. The scene is the sum of the PSF models of all sources already found (empty at first).
- Candidates are local maxima. Significance = cross-correlation of the 3 x 3 sample area with a PSF kernel; keep if above 3. Initial position and flux from that 3 x 3 area.
- A global fit run fits all sources in order of decreasing flux. For each, a nominal window is simulated: AC fixed at 6 samples (12 pixels); AL at most 9 samples (18 pixels) set by the PSF reliability mask, reduced for faint sources down to 6 samples (12 pixels).
- The source's own previous model is removed from the scene; scene plus background serve as the window background; the nominal PSF fit runs; the new model replaces the old. Outside the fit window the far-wing PSF is used.
- Four runs are enough: more change positions negligibly. A source whose parameters did not change is considered converged and skipped until the next detection run.

> [!math]- One global fit run as an equation, and why it converges (my step)
> Data $D$, background $B$, scene $S = \sum_j m_j$ with $m_j = F_j\,P(\cdot - \mathbf{x}_j)$ (core inside the window, far-wing outside). For source $k$ in run $r$:
> $$\left(F_k, \mathbf{x}_k\right)^{(r)} = \arg\min \sum_{i \in W_k} \frac{\left[D_i - B_i - \left(S^{(r)} - m_k^{(r-1)}\right)_i - F_k P_i(\mathbf{x}_k)\right]^2}{\sigma_i^2},$$
> then $S^{(r)} \leftarrow S^{(r)} - m_k^{(r-1)} + m_k^{(r)}$. This is block coordinate descent on the joint $\chi^2$ of all sources: each step lowers (or keeps) the total $\chi^2$, so the sequence converges, and ordering by flux makes the largest corrections first. Fig. 9.3 shows it for two blended 1D Gaussians: the first run fits the bright source too wide because it absorbs the faint one; the second run, with the faint one in the scene, fits both correctly.

![gdr4 doc06 global psf fit](../../../assets/images/gdr4_doc06_global_psf_fit.png)
*Fig. 9.3 of the DR4 documentation, p. 548. Two blended sources in 1D (black), single-source fit (red), scene (blue). Panels a to d: first run, both fits poor. Panels e to h: second run; with the other source in the scene each fit now matches.*

**9.4.1.3 Detection filter** (p. 548). A detection is removed if any holds:
- flux below 50 e$^-$ s$^{-1}$;
- position uncertainty above 1 pixel;
- AL position more than 1.2 pixels from the window centre;
- fewer than 22 degrees of freedom (fewer than 25 samples);
- within 2 samples of the image border;
- PSF-artefact geometry next to a brighter detection: faint ($G > 17$) with a brighter ($G < 17$) neighbour, at least 4.5 mag fainter, within 1 pixel AC and 4.5 to 6 samples (9 to 12 pixels) AL.

Stray light: 32 images had strong features; their affected time ranges are listed in Table 9.1 by `image_id` and OBMT start and end, and were excluded (p. 549).

**9.4.1.4 TransitId update.** A CF detection could get the same `transit_id` as a nominal detection of the same star; in that case the OBMT counter encoded in the CF `transit_id` is raised by one, keeping all ids unique (p. 549).

#### 9.4.2 Cross-match
The nominal IDU cross-match (clustering model of Torra et al. 2021) is reused with minor parameter changes for density and for SM precision. The nominal spurious-detection modules and scene determination were not run, because the ground-based detection already removes spurious detections differently (p. 550). Output: the source list with preliminary astrometry and uncalibrated mean flux, and links to detections. The CF `source_id` encodes the provenance.

#### 9.4.3 Bounding polygons
To know how often a source could have been detected, each image gets a polygon of its outer rim. Long images are not rectangular on the sky, so many points are placed on the long sides. Stray-light gaps split an image into two polygons (pp. 550 to 551). The polygons are not published directly but are inside the `crowded_field_image` DataLink product.

#### 9.4.4 Source filter
$N_{\rm scans}$ = number of polygons covering the source; $N_{\rm det}$ = detections assigned. Non-spurious requires $N_{\rm det} \ge 10$ and $N_{\rm det} > 0.5\,N_{\rm scans}$ (p. 551). Motivation: close pairs give three cross-match sources (two deblended plus one blend), but each image shows either the pair or the blend, never all three; only one option can exceed 50%.

Further flags:
- AGIS astrometric duplicates: `astrometric_duplicate_source_id` set to the parent's id, 2305 cases (p. 551). Section 9.5.2 says 1 158 sources are flagged duplicate (p. 555); the two numbers differ, check p. 551 and p. 555.
- `is_spurious`, 235 333 cases, if any of: `visibility_periods_used` $\le 4$; AGIS did not converge; large $\chi^2_{\rm AL}$ (from `astrometric_chi2_al`):
$$\chi^2_{\rm AL} > \max\!\left(500,\ 500\,e^{\,17 - G}\right) \qquad \text{(Eq. 9.1)}.$$
This cut is slightly too conservative at the bright end, flagging at least 26 good sources brighter than $G = 16$.

> [!math]- Shape of the Eq. 9.1 threshold (my step)
> For $G \ge 17$ the exponential term is at most 500, so the threshold is the constant 500. For $G < 17$ it grows by a factor $e$ per magnitude: at $G = 15$, $500 e^{2} \approx 3700$; at $G = 12$, $500 e^{5} \approx 74\,000$. Bright stars have high S/N, so small PSF-model errors already give large $\chi^2$; the threshold rises to compensate. Even so, 26 good bright sources were flagged.

#### 9.4.5 Astrometric pipeline
AGIS with the nominal attitude. Post-fit residuals showed a magnitude trend; a dedicated AGIS run using nominal astrometry of common sources updated the calibrations, reducing bias (p. 552). Six-parameter solution (five astrometric parameters plus pseudocolour); if below acceptance, fallback to a five-parameter solution with galaxy prior, publishing only the two position parameters. Only AL positions are used: AC positions are much less accurate and can degrade the result. RUWE and goodness of fit are not rescaled, since the data for that were not available for SM.

#### 9.4.6 Photometric pipeline
Each region is calibrated independently against DR4 photometry. Observations are clustered into time groups without discontinuities; per region and time group there are 14 calibration units (all SM CCDs and both FoVs) (p. 552).

**LS calibration** (Eq. 9.2), per calibration unit, from CF IPD fluxes of sources matched to nominal:
$$\frac{f_{\rm IPD}}{f_{\rm ref}} = p_0 + p_1\,\mathrm{AC} + p_2\,\mathrm{AC}^2,$$
with AC normalised to $[-0.5, 0.5]$.

> [!math]- Solving the LS calibration (my step)
> For calibrator $i$ in a unit, $y_i = f_{ {\rm IPD},i}/f_{ {\rm ref},i}$ and design row $(1, a_i, a_i^2)$ with $a_i$ the normalised AC. Least squares gives $\hat{\mathbf{p}} = (X^T W X)^{-1} X^T W \mathbf{y}$. A CF flux is then corrected as $f_{\rm cal} = f_{\rm IPD}/(p_0 + p_1 a + p_2 a^2)$. With $p_1 = p_2 = 0$ this is a pure zero point; the quadratic term absorbs the AC response and flux loss variations across the CCD. Weights $W$ are not specified in the text.

**MCT calibration.** After LS, a first CF mean catalogue is compared with DR4; the difference is fitted with radial basis function interpolation (`scipy.interpolate.RBFInterpolator`, linear kernel) as a 2D spline in magnitude and pseudocolour (p. 553). Astrometric pseudocolour replaces the missing BP/RP colour. When no pseudocolour exists, only LS is applied; this is flagged in `phot_ccd_proc_flags` of `crowded_field_epoch_photometry`: 2 214 831 sources, about 11%.

#### 9.4.7 Source consolidation
Three independent positional cross-matches (pp. 553 to 554):

| Name | Pair | Section |
|---|---|---|
| XM1 | nominal vs SEAPipe | 18.3.2.1 |
| XM2 | nominal vs CF | 18.3.2.2 |
| XM3 | SEAPipe vs CF | 18.3.2.3 |

A CF source enters `gaia_source` if it is new, or if it has better astrometry than its nominal match (then the nominal `source_id` is kept). To find CF-sourced rows in `gaia_source` use: `astrometry_origin` (value `crowded_field_source`), `g_photometry_origin` (same value), `winning_source_id_astro`, `winning_source_id_phot` (p. 554).

#### 9.4.8 Image calibration
Bias non-uniformity and gain corrections, the same images used for the PSF fit; seven pre-scan samples (14 pixels) cut. Background as a grid table (p. 554). WCS: up to ten bright sources per HEALPix level-12 cell covered, $G < 19$ with at least a 5-parameter solution, propagated to the image epoch; if fewer than ten in total, "fake" points from attitude are added (7 of 12 314 images, header flag `FAKEPTS`). Gnomonic projection with linear terms only; non-linear terms could gain a few mas for long images (p. 555).

#### 9.4.9 Coverage
`crowded_field_coverage_map`: HEALPix level-12 cells covered by at least 10 images, with the number of polygons covering them. The MOC is built by merging four children into their parent whenever all four are present, iterating; it keeps only cell numbers (p. 555).

### 9.5 Data products and quality assessment
#### 9.5.2 Astrometric and photometric data; consolidation
Table 9.3 (p. 557):

| Description | Count |
|---|---|
| Total SIF sources | 19 719 087 |
| new in `gaia_source` | 6 992 553 |
| of which with a SEAPipe companion | 125 444 |
| of which the companion is better | 123 |
| of which the companion is also in `gaia_source` | 87 970 |
| of which the companion is better | 0 |
| matched to `all_source_astrometry` | 12 475 658 |
| of which won against the AGIS source | 3 304 707 |
| astrometry used in `gaia_source` | 10 297 260 |
| of which updated an existing source | 3 193 725 |
| XM2 and XM1 links, no XM3 | 3 223 |
| XM3 and XM1 links, no XM2 | 6 988 |
| XM3 and XM2 links, no XM1 | 8 396 |

Missing links happen when two of three entries of one object are more than 120 mas apart, possible if they lie on opposite sides of the third, each more than 60 mas from it (p. 556). The 87 970 CF/SEAPipe duplicates exist because XM3 was done separately.

**Advice:** do not use CF sources in `gaia_source` with `astrometric_sigma5d_max` larger than 100 mas, to avoid duplicates; at low scan counts faint CF sources can have errors of 100 mas or more and miss their nominal match (p. 557).

**9.5.2.1 Depth.** Match to `all_source_astrometry` within 160 mas (random matches start only near 160 mas) with magnitudes agreeing within three times the uncertainty. Above $10^7$ sources deg$^{-2}$, CF outperforms nominal from about $G = 18$ (p. 557).

**9.5.2.2 Astrometric accuracy.** CF calibrations differ from nominal, giving biases in all five parameters that depend on magnitude and, most in Baade's Window and the LMC, on position (p. 559):
$$V_{\rm AGIS} = V_{\rm SIF} + a\,G + b,$$
with $a, b$ per region and parameter in Table 9.4 (identical to Table C.1 of the paper, reproduced in [[DPACP-204_Crowded_Field_Image_Analysis]]). These biases only align CF with nominal; the nominal parallax bias (Lindegren et al. 2026) must be applied after the Table 9.4 correction. Which solution is better is not always clear: nominal uses better AF data, but in strong crowding it has few observations.

![gdr4 doc06 cf astrometry bias](../../../assets/images/gdr4_doc06_cf_astrometry_bias.png)
*Fig. 9.4 of the DR4 documentation, p. 559. Nominal minus CF differences in $\alpha$, $\delta$ (top), $\mu_{\alpha\ast}$, $\mu_\delta$, $\varpi$ (bottom) versus $G$, one curve per region. Roughly linear; the parallax offsets reach about −2 mas at the faint end in some regions.*

> [!math]- Order of corrections for a CF parallax (my step)
> Let $Z(G, \nu_{\rm eff}, \beta)$ be the nominal parallax bias, so that $\varpi_{\rm true} \approx \varpi_{\rm AGIS} - Z$. Table 9.4 maps CF to the AGIS frame: $\varpi_{\rm AGIS\text{-}like} = \varpi_{\rm SIF} + a_\varpi G + b_\varpi$. Hence
> $$\varpi_{\rm true} \approx \varpi_{\rm SIF} + a_\varpi G + b_\varpi - Z .$$
> Doing it the other way round would apply an AF-derived $Z$ to SM data that still carry their own offset. Example: Baade's Window, $G = 17$: $a G + b = -0.123 \times 17 + 0.875 = -1.22$ mas, much larger than any nominal $Z$ (of order tens of $\mu$as, see [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]]).

**9.5.2.3 Photometric accuracy** (p. 561). Calibration improves CF accuracy, but CF stays worse than nominal, mainly because a transit gives one SM observation versus nine AF. New sources gain almost nothing from calibration: their errors are too high, coming from the densest areas.

![gdr4 doc06 cf phot err](../../../assets/images/gdr4_doc06_cf_phot_err.png)
*Fig. 9.5 of the DR4 documentation, p. 560. Magnitude uncertainty versus $G$ for all (left) and new (right) CF sources: uncalibrated (orange), calibrated (black, with quartiles), nominal (red). Calibration halves the error at $G \approx 13$ to 16 for all sources but does nothing for new ones, which stay near $2$ to $3 \times 10^{-2}$ mag.*

Scaled to 50 observations (Fig. 9.6), CF uncertainties become comparable to nominal for $G > 16$; new sources stay higher. Test subset: $18 < G < 18.3$, $N_{\rm obs}/N_{\rm scans} > 0.9$, $N_{\rm obs} > 20$, about 350 000 sources.

![gdr4 doc06 cf phot density](../../../assets/images/gdr4_doc06_cf_phot_density.png)
*Fig. 9.7 of the DR4 documentation, p. 561. Test-subset uncertainty versus local density, unscaled (left) and scaled to 50 observations (right). Once scaled, all regions follow one curve: flat near $4 \times 10^{-3}$ mag, then rising fast beyond $10^7$ deg$^{-2}$, where crowding becomes severe.*

About 440 000 sources lie at densities above $10^7$ deg$^{-2}$, mostly in NGC 5139 and NGC 104, and none of them are in the nominal catalogue (pp. 561 to 562). Sources with outliers have higher uncertainties (Fig. 9.8).

> [!math]- Scaling to 50 observations (my step)
> For a mean of $N$ independent measurements, $\sigma_{\bar m} = \sigma_1/\sqrt{N}$. Rescaling to a reference $N_0 = 50$: $\sigma_{50} = \sigma_{\bar m}\sqrt{N/50}$. This removes the coverage differences between regions (Fig. 9.7 right), leaving the per-observation quality, which then depends only on density.

#### Known issues of `crowded_field_source`
- **$\gamma$ Sgr and bright stars.** $\gamma$ Sgr ($G = 2.72$, Gaia DR4 4049975081571729920) and everything within 20 arcsec removed. 11 `gaia_source` sources in the fields brighter than $G = 7.2$ (Table 9.5, including $\gamma$ Sgr) cannot be detected: the long GATE12 exposure used in SIF saturates too many samples; nearby sources are affected too (p. 562).
- **472 more stars with $G < 16$** in `gaia_source` have no CF link (p. 563):

| Reason | Cases |
|---|---|
| matched to a CF source flagged spurious (over-conservative flag) | 26 |
| link lost in processing | 2 (of 49 in total) |
| XM2 bug shifting nominal sources by their parallax | 5 |
| proper motion above 100 mas yr$^{-1}$ missed by the tuned cross-match | 2 |
| SEAPipe-origin sources with an XM3 match (duplicates, not missed) | 62 |
| not deblended (neighbour within 300 mas of similar brightness) | 3 |
| remaining, unreliable-astrometry flag set or empty | 372 |

- **Low-quality CF sources** near 10 scans (outer LMC, SMC) can have position errors above 100 mas and miss genuine 120 mas matches; use 2-parameter solutions with errors above 100 mas with care (p. 563).
- **Epoch propagation bug.** 2 388 CF sources failed to match nominal sources (all large parallax, median above 50 mas) and were promoted as new although closer than 120 mas; 1 270 others were matched although more than 120 mas apart (p. 564).
- **`has_epoch_photometry`** wrongly false for all sources; epoch photometry exists for all.
- **Spurious sources around bright stars** at the transition between core and far-wing PSF, along spikes; in SGR_I and BAADE_S_WINDOW, with two dominant scan directions, they group into sources; most but not all are flagged.
- **Epoch astrometry:** like nominal plus `image_id`. `sub_pixel_coord` holds sub-pixel, not sub-sample, coordinates, so sample-level effects were only partly modelled in AGIS.
- **Negative AC:** 38 957 transits with `calculated_pos_ac` below −600 mas (a few below −12 000 mas), 38 841 sources, 65 images; two thirds from four images on CCD ROW4 SM2. No sign of degraded astrometry.
- **Epoch photometry:** no BP/RP columns; only `phot_ccd_proc_flags` kept; no `image_id` (oversight) (p. 565).
- **Coverage map** cells are 51.5 arcsec; use `n_scans` for the exact count.

#### Images and metadata
FITS with three HDUs: the bias- and gain-corrected image; the bright sources used for WCS (`source_id`, `transit_id`, sky and image position); a background grid (p. 565). `image_id` is not guaranteed to survive into future releases. Header keys (Table 9.6, p. 566) include `CCD_ROW`, `DATE-OBS`, `EXPTIME` (fixed 2.85012 s), `FAKEPTS`, `FILTER` ('G'), `FOV`, `GAIN`, `ID`, `INSTRUME` ('SM'), `OBJECT` (region), `OBS-MODE` ('SIF'), `SOLID`, `TDN`, `TIME-OBS`. WCS accuracy: scatter typically 5 to 15 mas, up to 100 to 300 mas for some images, especially with fake points.

**External comparison.** Against HST, even the densest regions are 90% complete down to at least $G = 19$ (p. 566). (The paper finds fairly complete to $G = 20$ above $10^7$ deg$^{-2}$ in globular clusters; [[DPACP-204_Crowded_Field_Image_Analysis]].)

### 9.6 Conclusions
12 314 images, 19 719 087 sources, of which 10 297 260 entered `gaia_source` as new or better; more than 90% complete to $G = 19$ (p. 567). See [[Gaia DR4 crowded-field catalogue from SIF Sky Mapper images in nine dense regions]] and [[Iterative scene modelling and global PSF fitting for crowded Gaia images]].

---

## Chapter 10. Very bright sources

### 10.1 Introduction
Gaia was not designed for $G < 6$. A change in the on-board detection configuration extended the limit to $G \approx 2$ to 3, but brighter stars (VBS) remained unmapped (p. 568). Two modes were tested by the SOC at ESAC: VO sync VBS and SIF VBS. The 50 brightest stars were observed with VO sync; DR4 gives a 6p solution for 20. Details in Delgado et al. (2026).

### 10.2 VO sync data
**Virtual Objects.** The VO generation algorithm, built for calibration, can inject up to 4095 VO detections into the Video Processing Unit (VPU). A VO looks like a real detection with predefined time (AL), position (AC), integration time, window size and sampling class, and gets data from SM, AF, BP, RP and RVS. The 155 VOs unused by the routine VO calibration pattern were synchronised to the transits of the 50 brightest stars (p. 569).

**Mosaic.** Ten Class 0 VOs, 5 AL by 2 AC, side by side in AF: each 18 AL x 12 AC samples, total 90 AL x 24 AC samples, 5.30 x 4.24 arcsec. Transit predictions come from GOST. VPU priority gives VO sync Class 0a and 0b the highest preference. Spike-triggered spurious detections (even 25 AL samples before the core) would steal resources, so 3 AL x 2 AC "ABB" VOs were added. BP/RP windows overlap, so each Class 0b position has a Class 0a twin that wins, keeping all BP/RP samples unbinned. Final pattern: "ABBAA" (pp. 569 to 570).

> [!math]- Mosaic size check (my step)
> AL: $90 \times 58.9$ mas $= 5.30$ arcsec. AC: $24 \times 176.8$ mas $= 4.24$ arcsec. Pixel sizes from the Fig. 10.1 caption: one pixel is 10 x 30 $\mu$m, 58.9 x 176.8 mas. With 59 mas per 10 $\mu$m, the plate scale is about 5.9 mas $\mu$m$^{-1}$.

![gdr4 doc06 vo sync mosaic](../../../assets/images/gdr4_doc06_vo_sync_mosaic.png)
*Fig. 10.1 of the DR4 documentation, p. 570. The VO sync mosaic in AF: ten Class 0 windows (A = Class 0a, B = Class 0b), 90 by 24 samples.*

**Dataset.** Operational from revolution 6005 (8 December 2017). Two long pauses: conflicts with nominal VO calibration, and the Whitehead Eclipse Avoidance Manoeuvre (WEAM). Good quality = 3 or 4 diffraction spikes in the window. About 150 saturated samples per image, values up to 55 000 ADU. Some stars only partly in the window (commanding errors, or the image is too extended) (p. 570).

![gdr4 doc06 vosync timeline](../../../assets/images/gdr4_doc06_vosync_timeline.png)
*Fig. 10.2 of the DR4 documentation, p. 571. VBS focal plane transits per revolution: three observing blocks, 2017.93 to 2018.12, 2018.87 to 2019.46, 2019.77 to 2020.05, with two long gaps.*

| Item | Value | Page |
|---|---|---|
| Observations | 700 | p. 571 |
| Good quality | 505 | p. 571 |
| Stars with good data | 48 of 50 (no $\alpha$ Cen A, B) | p. 571 |
| Most observed | $\alpha$ TrA | p. 571 |
| Least observed | $\alpha$ CMa (3), $\alpha$ Vir (4) | p. 571 |
| 6p solutions | 20 | p. 572 |
| Epoch astrometry | 663 epochs for 49 stars | p. 578 |

**Known issues** (pp. 571 to 572): only 48 stars have data; $\alpha$ Cen A and B have no good observations because of commanding inaccuracies (DR5 has good data for all 50). $\alpha$ Cru A and B share mosaics; the DR4 pipeline treated B as a second observation of A, so both released solutions and epoch data describe $\alpha$ Cru A. Other VBS also have companions in the window. Only 20 6p solutions because of few observations; DR5 will exceed the 8 visibility periods needed.

### 10.3 VO sync pipeline
Retrieve raw VO sync AstroObservations; keep FoV 0 or 1, Class 0 or 1, Gate 4; cluster into 5 x 2 mosaics; group mosaics per star by time, AC position and Manhattan distance below a threshold; cross-match RA, Dec to an external VBS catalogue (pp. 572 to 573). Then quality classification and cropping to a standard AstroObservation with a new `transit_id`. With four spikes, cropping is centred on a centroid from the collapsed 1D saturation profiles; near a border, the crop maximises the detection.

![gdr4 doc06 alpha tra mosaic](../../../assets/images/gdr4_doc06_alpha_tra_mosaic.png)
*Fig. 10.3 of the DR4 documentation, p. 573. VO sync mosaic of $\alpha$ TrA. Saturated samples in red boxes, the white rectangle is the crop around the centroid (magenta lines), and the 1D collapsed saturation profiles are on top.*

**Quality assessment** (pp. 573 to 574): saturation (one threshold for all CCDs; unsaturated observations discarded); centroid (maxima of collapsed 1D profiles; off-centred versus well-centred); spikes (3 or 4 = good). Detection-rate plots (Fig. 10.4) showed low pointing accuracy for $\alpha$ CMa, $\alpha$ Cen A, $\alpha$ Cen B and $\alpha$ Vir and helped refine ephemerides. Visual inspection explained the $\alpha$ Cru mix-up and companions in windows.

### 10.4 Astrometric processing
Windows of 90 x 24 samples are much larger than nominal; after cropping, the usual workflow runs with small changes. IDU IPD on the 700 images, run with a Python package on the ESAC cluster (p. 575).

AGIS in secondary-solution configuration. No previous Gaia values existed, so starting values came from Hipparcos (positions, proper motions, parallax) and SIMBAD (RV and its error), with positions improved from scan-direction spike information in nominal data. All parameters are updated except RV (p. 576). Reference epoch J2017.5, although 2019.15 would centre the data. 6p needs `visibility_periods_used` $\ge 8$ and `astrometric_sigma5d_max` < 50 mas.

![gdr4 doc06 vbs visper sigma5d](../../../assets/images/gdr4_doc06_vbs_visper_sigma5d.png)
*Fig. 10.6 of the DR4 documentation, p. 576. `astrometric_sigma5d_max` versus visibility periods: 6p (blue) only in the lower right box ($\ge 8$ periods, < 50 mas). Several red 2p stars have small `sigma5d_max` but too few visibility periods.*

![gdr4 doc06 vbs goodtransits](../../../assets/images/gdr4_doc06_vbs_goodtransits.png)
*Fig. 10.7 of the DR4 documentation, p. 577. Number of transits with 3 or 4 spikes per star, coloured by positional error (green < 5 mas, orange 5 to 10, red > 10); stars mark 6p solutions; dashed line at eight. Note the 6p stars cluster to the right; Sirius ($\alpha$ CMa) is at the far left with 3.*

$G$ for VBS from Hipparcos using Riello et al. (2021) relations; adding $G$ improved AGIS because the calibration model depends on $G$. RV had no effect on the solution (it enters through the radial proper motion, important for large parallaxes). $\nu_{\rm eff}$ fixed at 0.00143 nm$^{-1}$ (the default colour) with error $0.085 \times 10^{-3}$ nm$^{-1}$ (p. 577).

> [!math]- Why RV matters for very nearby bright stars (my step)
> The radial proper motion ("perspective acceleration") changes the parallax and proper motion with time: $\dot\varpi = -\varpi\, v_r/A$ and $\dot\mu = -2\mu\, v_r\varpi/A$ with $A = 4.74047$ km s$^{-1}$ yr (au). Both scale with $\varpi$, so they matter most for the nearest bright stars, where $\varpi$ is hundreds of mas. For the 2p stars it does not enter. The documentation states only that RV had no effect on these DR4 solutions (p. 577).

### 10.5 Data products
- `bright_source_astrometry`: the solution. When a VO sync observation is taken, nominal observations are blocked, so core solutions for these stars come from other times (p. 578).
- `matched_source_id`: cross-match to the core solution.
- `bright_source_epoch_astrometry`: epoch data.

Selected columns of `bright_source_astrometry` (data model 25.6.1): `source_id`, `designation`, `ref_epoch`, `matched_source_id`, `ra`, `dec`, `parallax`, `pmra`, `pmdec` with errors and correlations, `astrometric_n_obs_al`, `astrometric_n_good_obs_al`, `astrometric_gof_al`, `astrometric_chi2_al`, `astrometric_excess_noise`, `astrometric_params`, `rv_used_in_astrometry`, `nu_eff_used_in_astrometry`, `pseudocolour`, `visibility_periods_used`, `astrometric_sigma5d_max`, `ruwe`, `scan_direction_strength_k1`.

### 10.6 Quality assessment
Twenty matches with the regular solution, recorded in `matched_source_id` (p. 579). Compared with Hipparcos (van Leeuwen 2007) and the USNO Bright Star Catalog, no single external catalogue is best for all stars. Many bright stars deviate from linear motion because of companions; propagated Gaia to Hipparcos separations often exceed the formal errors, so proper motion errors assuming linear motion can be too optimistic.

### 10.7 VO sync lookup table (Table 10.2, pp. 579 to 580)
6p (20): $\alpha$ Car (Canopus), $\alpha$ Lyr (Vega), $\alpha$ Eri (Achernar), $\gamma$ Cru, $\beta$ Cen, $\beta$ Gru, $\alpha$ Cyg (Deneb), $\beta$ Cru, $\alpha$ Cru, $\alpha$ TrA, $\epsilon$ CMa, $\beta$ UMi, $\lambda$ Vel, $\gamma$ Dra, $\beta$ Car, $\delta$ CMa, $\alpha$ Gru, $\gamma^2$ Vel, $\epsilon$ UMa, $\epsilon$ Car.

2p (others): including $\alpha$ CMa (Sirius, $G = -1.06$), $\alpha$ Ori, $\alpha$ Sco, $\alpha$ Aur, $\alpha$ Boo, $\beta$ Ori, $\alpha$ Tau, $\alpha$ CMi (Procyon), $\alpha$ Aql, $\beta$ Gem (Pollux, $G = 0.87$), $\alpha$ Vir, $\alpha$ PsA (Fomalhaut, $G = 1.13$), $\alpha$ Leo, $\beta$ And, $\beta$ Peg, $\alpha$ Hya, $\gamma^1$ And, $\alpha$ Per, $\lambda$ Sco, $\gamma$ Ori, $\beta$ Tau, $\alpha$ Ari, $\epsilon$ Ori, $\theta$ Sco, $\zeta$ Ori, $\gamma$ Leo, $\alpha$ Gem, $\alpha$ UMa. $\alpha$ Cru B (Hipparcos 60718b, $G = 1.69$) has no solution type listed.

See [[Very bright stars in Gaia DR4, VO sync mosaics and the bright_source_astrometry table]].

---

## Comparison with DR3 and FPR
- SEAPipe results enter the catalogue for the first time in DR4 (283 p. 11).
- Residual images are new in DR4 (284 p. 14).
- CF: FPR had 500 000 new stars in $\omega$ Cen only; DR4 has all nine regions and all CF sources (p. 540).
- VBS astrometry is new; the stars had no previous Gaia values, so Hipparcos and SIMBAD served as start (p. 576).

## Using it
All untested. Names as printed in the documentation.

Rows of my sample whose astrometry is not nominal AGIS:
```sql
-- untested
SELECT source_id, astrometry_origin, g_photometry_origin,
       winning_source_id_astro, winning_source_id_phot, astrometric_sigma5d_max
FROM gaiadr4.gaia_source
WHERE source_id IN (/* targets */)
```

CF sources in `gaia_source` to avoid as likely duplicates (doc advice p. 557):
```sql
-- untested
SELECT source_id, astrometric_sigma5d_max
FROM gaiadr4.gaia_source
WHERE astrometry_origin = 'crowded_field_source'
  AND astrometric_sigma5d_max > 100
```

Very bright star solutions and their core matches:
```sql
-- untested
SELECT source_id, matched_source_id, parallax, parallax_error,
       pmra, pmdec, visibility_periods_used, astrometric_sigma5d_max, ruwe
FROM gaiadr4.bright_source_astrometry
ORDER BY visibility_periods_used DESC
```

SEAPipe environment of hosts:
```sql
-- untested
SELECT source_id, sea_env_flag, sea_num_detections, has_residual_image
FROM gaiadr4.all_source_flags
WHERE source_id IN (/* targets */)
```

## Caveats (collected)
- SEAPipe secondaries: formal errors unreliable; never winners; `matched` bug (7 965 000 wrong); 942 spurious published (p. 1344).
- Residual images: use SNR > 15, beware red stars and early-mission ELSF regions (284 p. 10).
- CF: biases (Table 9.4) before the nominal parallax bias; RUWE and GoF not rescaled; no BP/RP, RVS, NSS, variability or APs; duplicates (87 970 CF/SEAPipe; `astrometric_sigma5d_max` > 100 mas advice); epoch propagation bug (2 388 + 1 270); `has_epoch_photometry` wrong; `sub_pixel_coord` is sub-pixel; negative AC; missing bright stars; residual spurious sources near bright stars in SGR_I and Baade's Window (pp. 562 to 565).
- About 11% of CF sources have LS-only photometry (no MCT), flagged in `phot_ccd_proc_flags` (p. 553).
- VBS: 48 of 50 stars; $\alpha$ Cru B data are $\alpha$ Cru A; only 20 6p; proper motion errors optimistic for stars with companions; reference epoch J2017.5 while data centre on 2019.15 (p. 576, p. 579).

## Thesis angle
- **Check provenance first.** For every host in a sample, read `astrometry_origin`. AGIS, SEAPipe primary, CF and NSS solutions have very different error behaviour. CF parallaxes carry $G$-dependent offsets of order 1 mas at $G \approx 17$ to 18 in the bulge (Table 9.4); SEAPipe primaries are better than AGIS for bright crowded stars.
- **Companions as false positives.** `sea_env_flag` 1 or 3 and an offset peak in a residual image both point to a companion that can move the photocentre. Combine with RUWE: see [[Unresolved binary flux contamination and Gaia RUWE]] and [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]].
- **Very bright planet hosts.** Pollux ($\beta$ Gem) and Fomalhaut ($\alpha$ PsA) are in Table 10.2 with only 2p solutions: DR4 gives no parallax or proper motion for them from VO sync. Any DR4 astrometric constraint must come from the core solution via `matched_source_id`, if one exists. $\alpha$ Cen A and B have no VO sync data at all.
- **Bulge targets** (microlensing hosts) may have CF astrometry only; use the Table 9.4 correction and expect six-times-larger errors ([[DPACP-204_Crowded_Field_Image_Analysis]]).
- **Open:** DR5 promises SEAPipe image subtraction, better ELSF for residual images, and VO sync data for all 50 stars with more than 8 visibility periods.

## Points to remember
- SEAPipe: reconstruct, segregate, fit; extended or companion-free primaries stop after segregation.
- QUADSUM with $0.445\,\sigma_\varpi$ picks AGIS or SEAPipe for primaries; secondaries always lose.
- Residual images: 102 x 102, four arrays, mask at S/N > 5; only isolated point sources with 2D windows.
- CF: nine regions, 12 314 images, 19 719 087 sources; 6 992 553 new and 3 193 725 updated in `gaia_source`; 10 297 260 with CF astrometry in `gaia_source`.
- CF detection: 3 cycles of detection + 4 global PSF fit runs, brightest first, scene subtracted, far-wing PSF outside a 6 x (6 to 9) sample window.
- CF source filter: $N_{\rm det} \ge 10$ and $> 0.5\,N_{\rm scans}$; 235 333 flagged `is_spurious` (Eq. 9.1).
- CF astrometry: AL only, 6p with pseudocolour or 2p fallback; RUWE not rescaled.
- CF photometry: LS (quadratic in AC) per calibration unit, then MCT (RBF in magnitude and pseudocolour); 11% LS only.
- $V_{\rm AGIS} = V_{\rm SIF} + aG + b$; apply before the nominal parallax bias.
- Avoid CF sources in `gaia_source` with `astrometric_sigma5d_max` > 100 mas.
- CF is more than 90% complete to $G = 19$ even in the densest parts.
- VBS: VO sync 90 x 24 sample mosaics; 700 observations, 505 good, 48 stars, 20 with 6p; $\alpha$ Cen A, B missing; $\alpha$ Cru B is really A.

## Questions to check yourself
1. What are the three SEAPipe steps, and where does processing stop for an extended source?
2. What four arrays does a residual image contain, and what S/N defines the mask?
3. Why can the CF pipeline go deeper than nominal Gaia despite 2 x 2 binned pixels?
4. Describe one global PSF fit run and the role of the scene.
5. Why does the source filter require more than 50% of possible detections?
6. Write Eq. 9.1. Why does the threshold grow for bright stars?
7. What are the LS and MCT photometric calibrations, and when is MCT missing?
8. Which four `gaia_source` columns reveal CF provenance?
9. Why must the Table 9.4 parallax offset be applied before the nominal parallax bias?
10. Why is `astrometric_sigma5d_max` > 100 mas a warning sign for CF sources in `gaia_source`?
11. What conditions give a VBS a 6p solution, and how many have one?
12. What went wrong with $\alpha$ Cru and with $\alpha$ Cen?

> [!example]- Answers
> 1. Image reconstruction, image segregation, image parameter analysis; stop after segregation if extended or no companion (p. 537).
> 2. PSF-subtracted image, its errors, number of AF samples per pixel, mask of the largest association with S/N above 5 (p. 538).
> 3. Full 2D images allow iterative scene modelling that removes neighbours and reveals faint stars, where nominal windows run out (p. 540).
> 4. All sources fitted brightest first in a simulated nominal window, with the scene of other sources plus background as background; the new model replaces the old in the scene (p. 547).
> 5. A close pair gives a blend in some images and two sources in others, never all three; only one description can exceed 50% (p. 551).
> 6. $\chi^2_{\rm AL} > \max(500, 500\,e^{17-G})$; bright stars have high S/N, so model errors give large $\chi^2$ (p. 551).
> 7. LS: $f_{\rm IPD}/f_{\rm ref} = p_0 + p_1 {\rm AC} + p_2 {\rm AC}^2$ per time group and unit; MCT: RBF spline in magnitude and pseudocolour; missing without pseudocolour (2 214 831 sources) (pp. 552 to 553).
> 8. `astrometry_origin`, `g_photometry_origin`, `winning_source_id_astro`, `winning_source_id_phot` (p. 554).
> 9. Table 9.4 only maps SM-based CF to the AF-based nominal frame; the nominal bias is derived for that frame (p. 559).
> 10. Such large errors make the CF source miss its 120 mas nominal match, so the object may be duplicated (p. 557).
> 11. At least 8 visibility periods and `astrometric_sigma5d_max` < 50 mas; 20 stars (p. 576).
> 12. $\alpha$ Cru B was taken as a second observation of A, so both sets describe A; $\alpha$ Cen A and B had no good observations because of commanding inaccuracies (pp. 571 to 572).

## Linked References
- [[DPACP-283_Source_Environment_Analysis]]
- [[DPACP-284_Diffuse_Light_Imaging]]
- [[DPACP-204_Crowded_Field_Image_Analysis]]
- [[SEAPipe source environment analysis, selection function, and secondary error caveats]]
- [[Diffuse light residual images in Gaia DR4 for circumstellar discs and nearly-resolved binaries]]
- [[Gaia DR4 crowded-field catalogue from SIF Sky Mapper images in nine dense regions]]
- [[Iterative scene modelling and global PSF fitting for crowded Gaia images]]
- [[Very bright stars in Gaia DR4, VO sync mosaics and the bright_source_astrometry table]]
- [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]]
- [[Aperture versus PSF photometry, isolated or crowded, unstable or stable PSF, cheap or expensive]]
- [[Unresolved binary flux contamination and Gaia RUWE]]
- [[Crowding limitation]]
- [[Color-magnitude diagrams of clusters]]
- [[04_Photometric_Processing_G_BP_RP]]
- [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
- [[Gaia_DR4_MOC]]
