---
layout: "default"
title: "DPACP-204 Crowded Field Image Analysis"
---
# DPACP-204 Crowded Field Image Analysis

## Metadata
- **Authors:** A. Mints, K. Weingrill, J. Castañeda, J. Hernández, F. De Angeli, M. Biermann, S. Bartolome, U. Bastian, M. Davidson, D. W. Evans, C. Fabricius, Z. Kostrzewa-Rutkowska, L. Lindegren, M. Ramos-Lerate, N. Rowell, D. Ruz-Mieres, D. Teyssier, F. Torra, E. Utrilla
- **Publication:** Astronomy & Astrophysics, Gaia DR4 special issue (dated November 30, 2026; status: proofs)
- **PDF:** DR4-DPACP-204_Crowded_field_image_analysis.pdf
- **Reference index:** [[Gaia_DR4_MOC]]
- **Companion notes:** documentation chapter summary in [[06_SEAPipe_Crowded_Fields_and_Bright_Sources]]; the competing companion finder in [[DPACP-283_Source_Environment_Analysis]]; zettels [[Gaia DR4 crowded-field catalogue from SIF Sky Mapper images in nine dense regions]] and [[Iterative scene modelling and global PSF fitting for crowded Gaia images]].

> **Source check (2026-12-02, pass 2).** Read again pages 1 to 17 of DR4-DPACP-204_Crowded_field_image_analysis.pdf: all of Sects. 1 to 6, Appendices A, B.1 to B.5, C (with Table C.1 in full), D and E, and the captions of Figs. 1 to 16, C.1 and D.1. Page links are PDF pages. Thesis remarks are my own.

## Executive summary
Above 1 050 000 objects deg$^{-2}$ the nominal window strategy cannot keep up and faint stars are lost (p. 1). For nine dense regions Gaia also recorded full two-dimensional Sky Mapper (SM) images in Service Interface Function (SIF) mode. The crowded-field (CF) pipeline detects sources in these images with an adapted IPD (PSF fitting with an iterative scene model), groups detections with the cross-match software, solves astrometry with AGIS and calibrates $G$ against nominal Gaia (p. 1). The Focused Product Release (FPR) had already given half a million new sources in $\omega$ Cen; DR4 covers all nine regions.

| Quantity | Value | Page |
|---|---|---|
| CF sources (`crowded_field_source`) | 19 719 087 | p. 2 |
| New, not in nominal data (added to `gaia_source`) | 6 992 553 | p. 13 |
| Nominal sources with astrometry superseded by CF | 3 193 725 | p. 13 |
| Images observed / processed | 13 421 / 12 314 | p. 2 |
| Area | 12.3 deg$^2$ | p. 2 |
| Detections, all / used | 848 427 426 / 662 551 394 | p. 2 |
| Gain in the region centres | about 3 mag deeper, source density x10 (abstract); about 2 mag deeper (conclusions) | p. 1, p. 14 |
| Typical precision, $12 < G < 16$ | a few tenths of mas, mas yr$^{-1}$ | p. 7 |

Note the two depth statements: the abstract says three magnitudes deeper in the centres, the conclusion says about two magnitudes deeper than the main catalogue. Both are in the paper.

There is no meaningful colour. Precision is intrinsically lower than nominal Gaia, but the 2D information more than compensates in about a quarter of cases (p. 1).

## 1. Introduction
DR3 had 1 811 709 771 sources. Of the almost 20 million CF sources, more than half are either new (7 million) or have better astrometry than their nominal match (3 million) (p. 1).

## 2. Input data
SIF images are full CCD readouts of SM. SM is always binned 2 x 2 on chip, giving images 983 samples wide and up to 32 768 samples long (p. 1). About 10% of observed images were not processed because they fell into attitude gaps. Only Gaia data are used; calibrations are nominal except an AGIS calibration update and the photometric overlap calibration (p. 2).

![gdr4 p204 sif cutout](../../../assets/images/gdr4_p204_sif_cutout.png)
*Fig. 1 of DPACP-204, p. 2. A 600 x 200 sample piece of a 6612 x 983 SIF image in Sagittarius I (`image_id = 1823663252665638201`). Note the stretched look: samples are 2 x 2 binned rectangular pixels.*

Table 1 (p. 2):

| Region | First obs. | Area (deg$^2$) | Images obs. / proc. | Detections all | Detections used | Sources |
|---|---|---|---|---|---|---|
| Baade's Window (Bulge) | 2015-02-26 | 1 | 867 / 850 | 187 063 542 | 141 877 462 | 5 433 682 |
| LMC | 2016-09-30 | 2.22 | 2 378 / 2 043 | 189 258 587 | 154 370 495 | 4 523 136 |
| 47 Tuc (NGC 104) | 2015-01-13 | 1.72 | 2 261 / 2 089 | 22 235 009 | 16 503 071 | 332 016 |
| NGC 4372 | 2016-07-31 | 1.13 | 1 314 / 1 135 | 8 874 668 | 5 690 381 | 140 798 |
| $\omega$ Cen (NGC 5139) | 2015-01-02 | 1.83 | 2 329 / 2 122 | 55 343 562 | 42 993 334 | 857 693 |
| M 4 (NGC 6121) | 2016-07-20 | 0.95 | 574 / 537 | 3 352 776 | 2 106 790 | 107 093 |
| M 22 (NGC 6656) | 2016-07-20 | 0.75 | 649 / 649 | 36 653 891 | 28 852 798 | 948 562 |
| Sagittarius I (Bulge) | 2016-09-13 | 1.1 | 1 014 / 997 | 259 422 624 | 199 965 753 | 5 823 379 |
| SMC | 2016-07-21 | 1.6 | 2 035 / 1 892 | 86 222 767 | 70 191 310 | 1 552 728 |
| Total | | 12.3 | 13 421 / 12 314 | 848 427 426 | 662 551 394 | 19 719 087 |

"First observation" is the first image processed and published in DR4; earlier images exist in some regions. FPR dates refer to the start of observations.

## 3. Processing steps
Calibrate and detect (3.1), bounding polygons (3.2), cross-match into sources (3.3), astrometry (3.4), photometry (3.5), calibrated images with WCS (3.6), consolidation with nominal Gaia (3.7) (p. 2). Details are in the FPR paper and in documentation chapter 9 (Mints et al. 2026); this paper lists the DR4 changes.

### 3.1 Source detection and initial parameter determination
The CF IPD subtracts bias, corrects dark signal, estimates background, then iterates (p. 2):
1. Fit detected sources with the PSF from brightest to faintest, each fit including the model of all previously fitted sources.
2. Repeat the PSF-fit cycle four times.
3. Subtract the whole scene model, detect fainter sources.
4. Repeat detection plus four fit cycles three times.
5. Filter low-quality detections.

> [!math]- Scene model and the brightness-ordered fit (my step)
> The image model is a sum over all sources $j$ plus background,
> $$M(x, y) = B(x, y) + \sum_j F_j\, \mathrm{PSF}(x - x_j, y - y_j) + \sum_{j\,\in\,\text{bright}} F_j\, \mathrm{PSF}_{\rm far}(x - x_j, y - y_j).$$
> When fitting source $k$, its neighbours are frozen at their current values, so $k$ is fitted to $D - (M - F_k\mathrm{PSF}_k)$, the data minus everything else. Bright first means each faint fit sees a cleaner residual. Repeating the cycle lets bright-star parameters relax after their faint neighbours are known: with two cycles the initial scene was improved once, with four it is improved three times (p. 3). Detecting on $D - M$ then finds sources hidden under brighter PSF wings. See [[Iterative scene modelling and global PSF fitting for crowded Gaia images]] and [[Aperture versus PSF photometry, isolated or crowded, unstable or stable PSF, cheap or expensive]].

DR4 changes (p. 3):

| Change | Detail |
|---|---|
| Far-PSF model | calibrated outside the nominal readout window; size adapted to brightness, up to 1000 samples for the brightest stars |
| PSF reliability mask | nominal PSF trusted only within 9 samples AL; far-PSF used outside; fewer spurious detections near bright stars |
| PSF-fit iterations | 2 to 4 |
| Border margin | detections within 2 samples of the image border removed (also in polygons and coverage maps, not in the FITS images) |
| Masks for spikes and cosmics | long trailing PSF spikes and cosmic tails masked |
| AL spike filter | about 5.6 million spurious detections (about 0.6%) at the edge of the nominal window removed |
| Stray light | 32 images with strong features cut (list in doc Table 9.1); 80 more with weaker stray light kept |
| $\gamma$ Sgr | $G = 2.72$ star at the edge of Baade's Window; all sources within 20 arcsec removed |

In total about 6.2 million of 848 million detections were filtered out.

### 3.2 Coverage calculation
Bounding polygons now exclude the 2-sample border. Attitude gaps always covered whole images; stray light affected only part of an image in 31 of 32 cases, splitting the image and polygon in two (p. 3). Polygons are not released; coverage maps built from them are. Image metadata give the full span and ignore stray-light gaps and the border margin.

### 3.3 Cross-match
Same software as the FPR, with parameters tuned for density, at the cost of missing some high proper motion stars (p. 3). For each source, $N_{\rm scans}$ (images in which it could have been observed, from the polygons) is compared with $N_{\rm obs}$ (actual detections). Kept: $N_{\rm obs} \ge 10$ (11 in FPR) and $N_{\rm obs}/N_{\rm scans} \ge 0.5$. The ratio histogram peaks at 0 and 1 with a low, nearly flat level between 0.1 and 0.9. Archive fields: `n_scans` and `matched_transits` in `crowded_field_source`.

**Why 50%.** A pair resolved in some scan directions and blended in others would otherwise give three sources: two resolved plus the blend. Requiring at least half the possible detections keeps whichever description is more frequent, never all three (p. 3).

> [!math]- Why at most one description can pass the 50% cut (my step)
> At a given position, each scan gives either "two resolved" (A and B detected) or "one blend" (C detected), not both. With $N_{\rm scans}$ scans, $N_{\rm obs}(A) \approx N_{\rm obs}(B) = n_r$ and $N_{\rm obs}(C) = n_b$ with $n_r + n_b \le N_{\rm scans}$. If $n_r/N_{\rm scans} \ge 0.5$ then $n_b/N_{\rm scans} \le 0.5$, so except for the tie at exactly one half, only one description survives.

Filtering cut almost 60 million candidate sources to just below 20 million. Fewer than 33% of sources were kept but they use 78% of detections, because the rejected ones mostly had one or a few detections (p. 4). Rejected sources and detections are not published. Source counts vary by more than a factor of 50 between regions; density inside a region can vary by more than two orders of magnitude, most in globular clusters.

`n_scans` per source is the accurate coverage; the coverage map values are cell averages (p. 4).

### 3.4 Astrometric processing
AGIS with a new calibration update step (slightly lower uncertainties, much smaller systematic biases). Observations are grouped into visibility periods, groups separated by gaps of at least four days (p. 4). Six-parameter solution: position, proper motion, parallax and pseudocolour, with a Gaussian prior
$$\Delta\nu_{\rm eff} \sim \mathcal{N}(0,\, 0.085^2),$$
where 0.085 $\mu$m$^{-1}$ is the typical scatter of $\nu_{\rm eff}$ for faint Galactic stars. The pseudocolour error therefore cannot exceed 0.085 $\mu$m$^{-1}$.

> [!math]- Why a prior caps the error (my step)
> With a Gaussian prior of width $\sigma_p$ on parameter $c$, the posterior precision is the data precision plus the prior precision:
> $$\frac{1}{\sigma_{c,\rm post}^2} = \frac{1}{\sigma_{c,\rm data}^2} + \frac{1}{\sigma_p^2} \;\Rightarrow\; \sigma_{c,\rm post} \le \sigma_p = 0.085\ \mu\text{m}^{-1}.$$
> When the data say nothing about colour ($\sigma_{c,\rm data} \to \infty$) the quoted error equals the prior width. So a small `pseudocolour_error` does not mean the colour is measured; the paper discourages using it as a colour proxy (p. 11).

**Spurious flag.** Where most images share two scan directions, spurious detections around a bright star land at the same sky place and cross-match into a "source" with many detections, escaping the $N_{\rm obs}$ cut. A filter flags them; fewer than 250 000 are published with `is_spurious` set (p. 4). Fig. 9 marks sources with four or fewer visibility periods as flagged spurious.

### 3.5 Photometric processing
Same as FPR: overlap calibration against the internal intermediate AGIS catalogue, matched with a restrictive 50 mas radius (match not published; reproducibility traded for scheduling; differences to the final catalogue deemed small). Details in doc section 9.4.6 (p. 4). Only $G$; no BP/RP.

### 3.6 Calibrated images
FITS with WCS headers, plus background estimates and positions of a few bright sources (p. 4).

### 3.7 Source consolidation and filtering
Positional match at 120 mas against `all_source_astrometry` (p. 4):
- More than 13 million CF sources have a nominal match (`matched` true), with records in `all_source_match`. For more than 12 million the nominal source is in `gaia_source`; about one million matched nominal sources did not meet the `gaia_source` quality criteria.
- Unmatched, non-spurious CF sources are new: they enter `gaia_source` filled only from `crowded_field_source`, with the CF `source_id`.
- If CF astrometry is better than a nominal source that is in `gaia_source`, the nominal row gets the CF astrometry but keeps its own `source_id`; the CF id goes into `winning_source_id_astro`.
- If the better CF source matched a nominal source not promoted to `gaia_source`, it does not enter either.
- Photometry is never replaced by CF.
- About 550 000 CF sources matched two or more nominal sources; about 110 000 of these were better than all of them, and their astrometry was copied to all inferior nominal sources.

A separate 120 mas match to SEAPipe sources is in `crowded_field_source_environment_match`, with a `winner` column (p. 5). Because unmatched SEAPipe sources were also promoted independently and this match was done later, 87 970 CF and SEAPipe pairs that match each other both appear as new sources in `gaia_source`: duplicates.

## 4. Validation
Almost 850 million detections, about 6 million (0.7%) removed by detection-level filters, about 20 million sources from more than 660 million detections; about 7 million new, astrometry of 3 million propagated (p. 5).

Why CF is less accurate than nominal (p. 5):

| Factor | Effect |
|---|---|
| 2 x 2 binning, PSF FWHM about 2 pixels | SM slightly undersampled, about 2x lower resolution |
| No charge injection on SM | slightly worse measurements |
| Total detection noise | 25% above AF1, 2.4x above AF2 to AF9 |
| Number of observations | median 7.5x fewer detections in AGIS than nominal (lower than 9 because CF often has more transits) |
| Start date | most regions began about 2 years after the nominal mission |
| Broad-band $G$ only | no colour; pseudocolour helps only partly |
| Crowding | most detections blended; 2D helps but cannot remove it |
| No SM excess-noise calibration in AGIS | underestimated uncertainties, mostly bright stars |

> [!math]- The factor $2\sqrt{7.5} \approx 5.5$, "about six" (my step for the reasoning)
> For a centroid measured from a PSF of width $w$ with signal to noise $S/N$, $\sigma_x \propto w/(S/N)$. Binning 2 x 2 with a PSF of about 2 pixels FWHM makes the image undersampled and halves the resolution, so per detection $\sigma$ grows by about 2. Averaging $N$ independent detections gives $\sigma \propto N^{-1/2}$; with 7.5 times fewer, $\sigma$ grows by $\sqrt{7.5} = 2.74$. Together $2 \times 2.74 = 5.48$. The paper scales the nominal uncertainties by $2\sqrt{7.5}$ in Figs. 6 and 11 and calls the result "at least six times less accurate" (p. 8). Remaining differences at the bright end come from the other factors in the table.

### 4.1 Catalogue depth
Completeness estimates are relative: in dense areas CF is much deeper than nominal, and HST much deeper than CF, so the incompleteness of the deeper catalogue is neglected (p. 5).

![gdr4 p204 density profiles](../../../assets/images/gdr4_p204_density_profiles.png)
*Fig. 2 of DPACP-204, p. 5. Radial source density of nominal (blue) and CF (red) data in the five globular clusters. CF climbs above nominal where density exceeds about $10^6$ deg$^{-2}$, in the cores.*

**Doubling magnitude (Fig. 3).** CF matched to nominal at epoch 2017.5 within 160 mas and magnitudes agreeing within 3 times the combined error. Local density from a K-neighbour estimate with $K = 100$. In each density bin, the brightest magnitude at which at least half the CF sources have no nominal counterpart. Below $10^6$ deg$^{-2}$ it reaches $G = 21$, the CF limit; it drops with density because nominal completeness falls while CF, limited by blending, is less sensitive (p. 6).

**HST 90% limit (Fig. 4).** External catalogues: Bellini et al. (2017) and Häberle et al. (2024) for NGC 5139; Milone et al. (2023) for LMC/SMC clusters; HUGS (Nardiello et al. 2018) for NGC 104, 6121, 6656; Kacharov et al. (2014) and Piotto et al. (2002) for NGC 4372; HSC DR3 for all, and the only option for the bulge. HST magnitudes converted to $G$ (Appendix A) (p. 6).

![gdr4 p204 hst90 depth](../../../assets/images/gdr4_p204_hst90_depth.png)
*Fig. 4 of DPACP-204, p. 6. Faintest magnitude at which CF contains 90% of HST sources versus CF density, per region and mean (black). Flat near $G \approx 20.5$ to 21 up to about $10^7$ deg$^{-2}$, then falling to about $G = 18$ at the highest densities.*

Combined, for densities above $10^7$ deg$^{-2}$ in globular clusters CF gives many new sources as bright as $G = 18$ and is fairly complete to $G = 20$. Only 0.6% of SEAPipe sources brighter than $G = 21$ are missing from CF, mostly pairs the AF-based SEAPipe resolves but SM cannot (p. 6).

![gdr4 p204 sif vs euclid](../../../assets/images/gdr4_p204_sif_vs_euclid.png)
*Fig. 5 of DPACP-204, p. 7. Sagittarius I in a SIF image (left, re-projected; pixels about 3:1) and a Euclid Q2 image (right), with CF (red), nominal (blue) and SEAPipe (cyan) sources. CF sources dominate, and faint ones barely visible in SIF are real in Euclid.*

### 4.2 Astrometry
#### 4.2.1 Proper motions and uncertainties
![gdr4 p204 cf errors vs g](../../../assets/images/gdr4_p204_cf_errors_vs_g.png)
*Fig. 6 of DPACP-204, p. 7. CF uncertainties in $\delta$, $\mu_\delta$, $\varpi$ versus $G$ (density, red median). Solid blue: nominal sources in CF regions. Dashed blue: nominal scaled by $2\sqrt{7.5}$. The CF median sits at a few tenths of mas for $12 < G < 16$ and follows the scaled nominal curve at the faint end.*

In $\omega$ Cen the bulk proper motion is marked at $\mu_{\alpha\ast} = -2.89$, $\mu_\delta = -5.76$ mas yr$^{-1}$ (p. 8):

![gdr4 p204 omegacen pm](../../../assets/images/gdr4_p204_omegacen_pm.png)
*Fig. 7 of DPACP-204, p. 8. Proper motion distributions in NGC 5139: nominal AGIS (top left), Häberle et al. (2024) 20 yr HST (bottom left), all CF (top right), CF matched to HST (bottom right). The CF cloud is broader and has an X shape.*

The X shape comes from correlations between $\mu_{\alpha\ast}$ and $\mu_\delta$: where most scan angles cluster around two values, uncertainties and correlations are larger, and Fig. 8 confirms higher correlations in the wings of the X (p. 8). Typical visibility periods range from fewer than 15 (bulge, NGC 6656) to more than 35 (NGC 104, SMC); more periods means better astrometry (Fig. 9).

> [!math]- Why two scan directions make an X (my step)
> If nearly all scans come from directions $\theta_1$ and $\theta_2$, each epoch measures well only the AL component along its scan. The proper motion covariance is then $C_\mu \approx \left(\sum_i \mathbf{e}_i \mathbf{e}_i^{T}/\sigma_{\rm AL}^2\right)^{-1}$ summed over the two directions. If the counts are unequal or the angle between them is not 90°, the matrix is not diagonal in $(\alpha, \delta)$: errors are elongated along a tilted axis. Stars with large errors scatter along these tilted axes, and since regions or patches differ in their dominant directions, the superposition looks like an X centred on the cluster motion.

![gdr4 p204 pmdec err](../../../assets/images/gdr4_p204_pmdec_err.png)
*Fig. 11 of DPACP-204, p. 9. $\sigma_{\mu_\delta}$ versus $G$: CF DR4 (red), CF FPR (orange), CF DR4 restricted to FPR sources (dashed red), nominal DR4 scaled by six (blue). Compare dashed red with orange for the real gain from FPR to DR4; red meets blue at the faint end.*

The FPR sample contained only sources not in DR3 (fainter, more crowded), so compare it with the same sources in DR4. The improvement comes from better AGIS calibrations; the CF FPR already used the full 66 months, so there is no time-baseline gain (p. 9).

#### 4.2.2 Astrometric biases
CF minus nominal differences, from matched pairs, are well approximated by linear functions of $G$; coefficients in Appendix C. They only align CF to nominal. The nominal parallax bias (Lindegren et al. 2026) was derived for AF CCDs and does not strictly apply to SM; after the CF correction the astrometry is tied to nominal, with residual biases on the nominal scale. Spatial variations of about 0.2 mas (positions, parallaxes) and 0.15 mas yr$^{-1}$ (proper motions) remain in some regions and are not simple to correct (p. 9). See [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]].

#### 4.2.3 Astrometric uncertainties
For bias-corrected CF value $v$ and nominal $v_0$ (Eq. 1, p. 10):
$$\Delta v' = \frac{v - v_0}{\sqrt{\sigma_v^2 + \sigma_{v_0}^2}} .$$
Standard deviations range 1.0 to 1.1 for all quantities in all regions.

> [!math]- Reading a standard deviation of 1.1 (my step)
> If the true CF error is $k\sigma_v$ and the nominal error is right, $\mathrm{Var}(v - v_0) = k^2\sigma_v^2 + \sigma_{v_0}^2$, so
> $$\mathrm{std}(\Delta v') = \sqrt{\frac{k^2\sigma_v^2 + \sigma_{v_0}^2}{\sigma_v^2 + \sigma_{v_0}^2}} \xrightarrow{\ \sigma_v \gg \sigma_{v_0}\ } k .$$
> Since $\sigma_v \gg \sigma_{v_0}$ (about six times, Sect. 4), a value of 1.0 to 1.1 means CF errors are underestimated by at most about 10%. The paper concludes they are reliable.

### 4.3 Photometry
Mean magnitudes in `phot_g_mean_mag` of `crowded_field_source`, with flux statistics (mean, median, quartiles, higher moments) as in `all_source_photometry` (p. 10). CF errors are larger than nominal, mainly from 7.5x fewer observations. Scaled to 50 observations (typical for CF), the median CF error meets the nominal one in the fainter half of the range. New CF sources (no nominal match) come from the densest areas and stay far from nominal precision even after scaling (Fig. 12).

### 4.4 Epoch data
Produced for all CF sources like nominal DR4. Best single-epoch precision, for $G < 12$: 0.1 mas in position and about one millimagnitude in photometry (Fig. 13; subsets of 50 000 and 200 000 sources) (p. 10). The conclusion mentions up to 70 measurements per source over up to 5.5 years (p. 14).

### 4.5 Coverage and 4.6 Images
Coverage map: HEALPix level 12 cells with the median number of scans; a first estimate only, poor near region borders; use `n_scans` per source. MOC maps are also first estimates (p. 11). WCS residuals show non-linear terms at the 0.03 sample level, at least ten times below the scatter, so only linear WCS is given; non-linear terms can be derived from the bright-source tables.

## 5. Data products
Table 2 (p. 12):

| Product | Distribution | Format | Count | Content |
|---|---|---|---|---|
| `crowded_field_source` | archive table | table | 19 719 087 | astrometry and photometry of all CF sources |
| `crowded_field_coverage_map` | archive table | table | 67 851 | images per HEALPix-12 cell |
| `crowded_field_image_summary` | archive table | table | 12 314 | searchable image metadata |
| `crowded_field_image` | DataLink of image summary | FITS | 12 314 | calibrated images |
| `crowded_field_epoch_astrometry` | DataLink of source | table | 662 551 394 | per-observation positions |
| `crowded_field_epoch_photometry` | DataLink of source | table | 662 551 394 | per-observation magnitudes |
| CrowdedFieldMOCMap | auxiliary data web page | FITS | 9 | IVOA MOC, one per region |

Details (p. 11, p. 12):
- `crowded_field_source` may still contain spurious sources. No BP/RP, no XP. Do not use `pseudocolour` as a colour.
- Coverage map resolution about 1 arcmin; one table for all regions; scan patterns clearly visible (Fig. 14, LMC).
- Image summary: region, time range, dimensions, CCD row and column, gain, total detection noise, image centre, average scan angle, boundary coordinates.
- `crowded_field_image` FITS: three HDUs: image with WCS and metadata (doc Table 9.6); bright-source image and sky coordinates; background on a regular grid for 2D interpolation. Not resampled; length 103 to 32 768 samples, width 983.
- Epoch astrometry: like nominal plus `image_id`. Epoch photometry: like nominal without BP/RP columns; no `image_id`.

### 5.8 Related products
Table 3 (p. 13):

| Table | Count | Subset |
|---|---|---|
| `gaia_source` | 6 992 553 | new sources created by CF |
| `gaia_source` | 3 193 725 | nominal sources with CF astrometry |
| `all_source_match` | 12 295 365 | nominal to CF matches |
| `crowded_field_source_environment_match` | 2 297 322 | SEAPipe to CF matches |
| `crowded_field_source_environment_match` | 1 171 334 | of which CF is winner |

More than half of all CF sources propagate astrometry into `gaia_source`. About 15 000 nominal sources share identical CF astrometry and the same `winning_source_id_astro` (one CF source beat several nominal ones). About 110 000 CF sources are missing from `gaia_source` because they matched only low-quality nominal sources. Fewer than 20 000 nominal/SEAPipe/CF triples miss one of three links, which is geometry, not an error (two sources can each be within 120 mas of the nominal one but more than 120 mas apart). Almost 88 000 CF/SEAPipe duplicates in `gaia_source`. In half of the SEAPipe/CF matches the CF source wins (p. 13, p. 14).

## 6. Conclusion
Epoch astrometry and photometry with up to 70 measurements over up to 5.5 years can serve lens searches and variability (Fig. 16 shows a Cepheid, an RR Lyrae and an eclipsing binary from the SMC OGLE catalogue). More than 12 000 images are released (p. 14).

## Appendix A. HST to $G$
HSC data filtered at 3 sigma per colour; training set from a 250 mas match to CF; per band a median offset to $G$, then linear colour corrections $G - A$ and $G - B$ versus $A - B$; $G_{\rm pred}$ is the mean over bands; uncertainty = one third of the maximum $G_{\rm pred} - G_{\rm real}$ as a function of $G_{\rm pred}$, separately for one, two, or more bands (p. 16).

## Appendix C. Bias corrections
$$V_{\rm nominal} = V_{\rm crowded\_field} + a\,G + b,$$
units mas for $\alpha$, $\delta$, $\varpi$ and mas yr$^{-1}$ for $\mu_{\alpha\ast}$, $\mu_\delta$. For correct parallaxes apply both this and the nominal parallax bias, in that order (p. 17). Parallax and proper motion rows of Table C.1:

| Region | $a_\varpi$ | $b_\varpi$ | $a_{\mu_{\alpha\ast}}$ | $b_{\mu_{\alpha\ast}}$ | $a_{\mu_\delta}$ | $b_{\mu_\delta}$ |
|---|---|---|---|---|---|---|
| BAADE_S_WINDOW | −0.123 ± 0.005 | 0.875 ± 0.086 | −0.031 ± 0.006 | 0.267 ± 0.097 | −0.102 ± 0.005 | 1.437 ± 0.082 |
| LMC | −0.072 ± 0.001 | 0.634 ± 0.020 | 0.036 ± 0.001 | −0.473 ± 0.019 | 0.088 ± 0.003 | −1.601 ± 0.051 |
| NGC 104 | −0.062 ± 0.002 | 0.489 ± 0.028 | 0.095 ± 0.001 | −1.555 ± 0.022 | −0.023 ± 0.002 | 0.240 ± 0.026 |
| NGC 4372 | −0.074 ± 0.001 | 0.979 ± 0.024 | −0.073 ± 0.001 | 1.094 ± 0.021 | 0.011 ± 0.002 | −0.506 ± 0.030 |
| NGC 5139 | −0.049 ± 0.004 | 0.473 ± 0.061 | −0.097 ± 0.002 | 1.093 ± 0.024 | −0.038 ± 0.001 | 0.453 ± 0.014 |
| NGC 6121 | −0.139 ± 0.006 | 1.708 ± 0.109 | −0.107 ± 0.010 | 0.977 ± 0.173 | −0.110 ± 0.004 | 1.371 ± 0.070 |
| NGC 6656 | −0.128 ± 0.007 | 1.237 ± 0.115 | −0.067 ± 0.006 | 1.269 ± 0.093 | −0.130 ± 0.005 | 1.844 ± 0.079 |
| SGR_I | −0.191 ± 0.009 | 1.718 ± 0.143 | −0.096 ± 0.005 | 1.135 ± 0.086 | −0.140 ± 0.006 | 1.963 ± 0.101 |
| SMC | −0.069 ± 0.002 | 0.696 ± 0.029 | 0.099 ± 0.001 | −1.609 ± 0.022 | −0.009 ± 0.001 | 0.171 ± 0.023 |

Position coefficients ($\alpha$, $\delta$) are in Table C.1 on p. 17. Worked example (my arithmetic): a Sagittarius I star with $G = 18$ has $\Delta\varpi = -0.191 \times 18 + 1.718 = -1.72$ mas, so $\varpi_{\rm nominal\ frame} = \varpi_{\rm CF} - 1.72$ mas. At $G = 9$ the same relation gives $0.00$ mas. These are big compared with a 0.1 mas parallax.

## Using it
All untested.

Appendix E query, reliable CF sources within 0.8° of $\omega$ Cen (p. 17):
```sql
-- untested, from p. 17
SELECT source_id, ref_epoch, ra, ra_error, dec, dec_error,
       pmra, pmra_error, pmdec, pmdec_error, phot_g_mean_mag, l, b, n_scans
FROM gaiadr4.crowded_field_source
WHERE 1=CONTAINS(POINT('ICRS', ra, dec),
      CIRCLE('ICRS', 201.69399972775088, -47.484610741298994, 0.8))
  AND astrometric_duplicate_source_id is null
  AND is_spurious = 'False'
```

Which `gaia_source` rows carry CF astrometry, and which CF source won:
```sql
-- untested
SELECT g.source_id, g.astrometry_origin, g.winning_source_id_astro, g.parallax, g.parallax_error
FROM gaiadr4.gaia_source AS g
WHERE g.source_id IN (/* targets */)
```

Applying the Appendix C correction in Python (untested):
```python
# untested; coefficients from Table C.1, p. 17 (parallax row)
A_PLX = {"SGR_I": (-0.191, 1.718), "BAADE_S_WINDOW": (-0.123, 0.875), "NGC 5139": (-0.049, 0.473)}
def plx_to_nominal(plx_cf, g, region):
    a, b = A_PLX[region]
    return plx_cf + a * g + b   # V_nominal = V_crowded_field + a*G + b
```

## Comparison with FPR and DR3
- FPR released CF sources in $\omega$ Cen only (half a million new sources); DR4 releases all nine regions (p. 1).
- Changes since FPR: far-PSF, 9-sample reliability mask, 4 instead of 2 fit iterations, 2-sample border cut, spike and stray-light filters, $\gamma$ Sgr cut, minimum detections 10 instead of 11, AGIS calibration update (p. 3, p. 4).
- DR4 proper motions slightly better than FPR for the same sources, from better calibration only (p. 9).

## Caveats and known limitations
- **Biases.** Field- and magnitude-dependent offsets to nominal (Table C.1), with 0.2 mas / 0.15 mas yr$^{-1}$ spatial residuals; nominal parallax bias does not strictly apply (p. 9).
- **Underestimated errors for bright stars**: no SM excess-noise calibration (p. 5).
- **No colour.** `pseudocolour` error is capped by the prior; do not use it (p. 11).
- **Spurious sources**: fewer than 250 000 flagged `is_spurious`; others may remain (p. 4, p. 11).
- **Duplicates in `gaia_source`**: 87 970 CF/SEAPipe pairs; about 15 000 nominal sources sharing one CF astrometry (p. 5, p. 13).
- **Omissions**: about 110 000 good CF sources not in `gaia_source` (p. 13).
- **B.1 Missing bright sources**: 483 sources with $G < 16$ in `gaia_source` missing from CF: $\gamma$ Sgr and its 20 arcsec; 10 more with $G < 7.2$ saturated (Table B.1), which also spoil the scene around them; 100 for technical reasons (high proper motion grouping, close bright pairs); 372 likely spurious or blends in nominal and flagged unreliable there (p. 16).
- **B.2 Missing matches**: sources near 10 observations at region edges can have positional errors above 100 mas, so genuine 120 mas matches are missed; treat 2-parameter solutions with errors above 100 mas with care.
- **B.3 Incorrect matches**: a bug offset nominal positions by the source parallax in `all_source_match`; about 3 000 CF sources affected.
- **B.4 Negative AC positions**: about 40 000 sources with predicted AC between −13 000 and −600 mas; accuracy apparently not degraded.
- **B.5** `has_epoch_photometry` is wrongly false for all CF sources; epoch photometry exists for all (p. 17).
- **High proper motion stars** can be missed by the tuned cross-match (p. 3).
- **Coverage map and MOC** are approximate; use `n_scans` (p. 11).

## Thesis angle
- **Avoid by default for precision astrometry.** If a target lies in one of the nine regions, check `astrometry_origin` and `winning_source_id_astro`. CF astrometry is about six times less precise than nominal and carries $G$-dependent offsets of order 1 mas at $G \approx 18$ (worked example above). For an exoplanet wobble at the 0.1 mas level this is decisive.
- **Use it for blending checks.** In the bulge and the Magellanic Clouds, CF finds neighbours that nominal Gaia lacks; a microlensing or transit host there may have unresolved CF neighbours within 1 arcsec, relevant to flux dilution ([[Transit false positive vetting and blending validation]], [[Crowding limitation]]).
- **Bulge microlensing.** Baade's Window and Sagittarius I overlap classic microlensing fields; CF epoch astrometry (0.1 mas best single epoch at $G < 12$) and 5.5 yr baselines can help with source and lens proper motions; see [[Bulge microlensing surveys]].
- **Open:** no colour, so no XP-based parameters for new CF sources; spatial bias residuals not modelled.

## Points to remember
- CF uses full 2D SM images (SIF mode) in nine dense regions, 12.3 deg$^2$, 12 314 processed images.
- 19 719 087 CF sources; 6 992 553 new in `gaia_source`; 3 193 725 nominal sources got CF astrometry.
- Detection is iterative PSF fitting of the whole scene: 4 fit cycles inside 3 detection cycles, with a far-PSF beyond 9 AL samples.
- Sources kept need $N_{\rm obs} \ge 10$ and $N_{\rm obs}/N_{\rm scans} \ge 0.5$; the 50% rule stops blend triplication.
- AGIS 6-parameter solution with pseudocolour prior $\mathcal{N}(0, 0.085^2)$; the colour is not usable.
- Errors about $2\sqrt{7.5} \approx 6$ times nominal: 2 x 2 binning and 7.5x fewer detections.
- $\Delta v'$ standard deviations 1.0 to 1.1: formal errors are reliable to 10%.
- Bias corrections $V_{\rm nominal} = V_{\rm CF} + aG + b$ per region (Table C.1), plus 0.2 mas spatial residuals.
- Fairly complete to $G = 20$ above $10^7$ deg$^{-2}$ in globular clusters.
- 87 970 CF/SEAPipe duplicates; about 15 000 shared-astrometry nominal duplicates; about 110 000 CF sources omitted.
- `has_epoch_photometry` is wrong (false) for all CF sources.
- Single-epoch best precision: 0.1 mas and about 1 mmag at $G < 12$.

## Questions to check yourself
1. Why does the nominal Gaia strategy fail above about $10^6$ objects deg$^{-2}$, and what does SIF mode provide instead?
2. Describe the iterative scene fit. What did the far-PSF and the 9-sample mask change?
3. What are the two cross-match cuts, and why the 50% one?
4. Why is the pseudocolour error never above 0.085 $\mu$m$^{-1}$?
5. Derive the factor of about six between CF and nominal errors.
6. What does a standard deviation of 1.1 in $\Delta v'$ tell you?
7. How do you correct a CF parallax to the nominal frame, and why is the nominal parallax bias not enough?
8. Why do proper motion distributions show an X shape?
9. How can the same object end up twice in `gaia_source` through CF?
10. Which CF sources are missing from `gaia_source` even though their astrometry is good?
11. Which known issue affects `has_epoch_photometry`?
12. Up to what magnitude is CF fairly complete at $10^7$ deg$^{-2}$, and how was this measured?

> [!example]- Answers
> 1. Windows are allocated per detected source and overlap or run out in very dense fields; SIF gives full 2D SM images (p. 1).
> 2. Fit brightest first with all others in the model, four cycles, subtract scene, detect again, three times. Far-PSF models wings beyond 9 AL samples, cutting spurious detections near bright stars (p. 2, p. 3).
> 3. $N_{\rm obs} \ge 10$ and $N_{\rm obs}/N_{\rm scans} \ge 0.5$; the second keeps either the resolved pair or the blend, not all three (p. 3).
> 4. A Gaussian prior with width 0.085 on $\Delta\nu_{\rm eff}$ bounds the posterior error (p. 4).
> 5. 2 x 2 binning halves resolution (factor 2) and 7.5x fewer detections ($\sqrt{7.5}$): $2\sqrt{7.5} \approx 5.5$ (p. 8).
> 6. Since $\sigma_v \gg \sigma_{v_0}$, CF errors are underestimated by at most about 10% (p. 10).
> 7. $\varpi_{\rm nom} = \varpi_{\rm CF} + aG + b$ with Table C.1, then the nominal parallax bias; the latter was derived for AF CCDs (p. 9, p. 17).
> 8. Scan angles cluster around two values, producing correlated $\mu_{\alpha\ast}$, $\mu_\delta$ errors (p. 8).
> 9. A CF and a SEAPipe source both unmatched to nominal were promoted independently, and their mutual match came later: 87 970 cases (p. 5).
> 10. About 110 000 that matched only low-quality nominal sources not promoted to `gaia_source` (p. 13).
> 11. It is false for all CF sources although epoch photometry exists (B.5, p. 17).
> 12. About $G = 20$, from the 90% recovery of HST catalogues versus local K = 100 density (p. 6).

## Linked references
- [[Gaia DR4 crowded-field catalogue from SIF Sky Mapper images in nine dense regions]]
- [[Iterative scene modelling and global PSF fitting for crowded Gaia images]]
- [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]]
- [[Known gaia_source problems in Gaia DR4, NSS sources without parallax and duplicate pairs within 120 mas]]
- [[Crowding limitation]]
- [[DPACP-215_Catalogue_Validation]]
- [[DPACP-283_Source_Environment_Analysis]]
- [[DPACP-284_Diffuse_Light_Imaging]]
- [[06_SEAPipe_Crowded_Fields_and_Bright_Sources]]
- [[Gaia_DR4_MOC]]
