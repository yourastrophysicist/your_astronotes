---
layout: "default"
title: "Gaia DR4 crowded-field catalogue from SIF Sky Mapper images in nine dense regions"
---
# Gaia DR4 crowded-field catalogue from SIF Sky Mapper images in nine dense regions

In regions denser than Gaia's nominal astrometric crowding limit of about 1 050 000 objects $\mathrm{deg^{-2}}$, on-board window assignment cannot track every star. To map these fields, Gaia recorded full-frame Sky Mapper (SM) images using the Service Interface Function (SIF) across nine dense regions: Baade's Window, Sagittarius I, the LMC, the SMC, and five globular clusters (47 Tuc, NGC 4372, $\omega$ Centauri, M4 and M22). Although SIF images are binned $2\times 2$ (coarser pixels than nominal windows), having the full 2D image lets the pipeline iteratively subtract bright stars and recover faint neighbours up to three magnitudes deeper than the nominal mission, doubling the source count in these regions.

While the Focused Product Release (FPR) published 500 000 new stars in $\omega$ Cen alone, DR4 releases all nine regions with 19 719 087 sources in `crowded_field_source` (including sources also seen by the nominal mission), more than 90% complete down to $G = 19$. Above $10^7\ \mathrm{sources\ deg^{-2}}$, the crowded-field catalogue outperforms nominal Gaia from about $G = 18$. Companion products include `crowded_field_coverage_map` (67 851 rows), `crowded_field_image_summary` (12 314 images), and DataLink epoch tables (`crowded_field_epoch_astrometry` and `crowded_field_epoch_photometry`, 662 551 394 rows each, plus 12 314 FITS images in `crowded_field_image`).

During consolidation into `gaia_source`, 6 992 553 crowded-field sources are entirely new, 3 304 707 beat the nominal AGIS solution, and 10 297 260 supply the astrometry used in `gaia_source`. When a crowded-field solution wins, `gaia_source` keeps the nominal `source_id` and records the crowded-field identifier in `winning_source_id_astro` or `winning_source_id_phot`.

![gdr4 doc06 cf astrometry bias](../../assets/images/gdr4_doc06_cf_astrometry_bias.png)
*Fig. 9.4 of the DR4 documentation, p. 559. Nominal (AGIS) minus crowded-field (SIF) differences in $\alpha$, $\delta$, $\mu_{\alpha\ast}$, $\mu_\delta$ and parallax against $G$, one curve per region. Parallax offsets reach about $-2\ \mathrm{mas}$ at the faint end in some regions.*

Key caveats for users:

- Crowded-field sources have only $G$ photometry (calibrated per region against nominal DR4 $G$) and AL-only AGIS astrometry (6p or 2p fallback). They have no BP/RP, RVS, NSS, variability or Apsis parameters unless matched to a nominal counterpart.
- RUWE and goodness of fit are not rescaled for SM data.
- Astrometric biases relative to nominal follow $V_\mathrm{AGIS} = V_\mathrm{SIF} + a\,G + b$ (Table 9.4); apply the Table 9.4 parallax offset *before* the nominal parallax zero-point correction.
- Avoid crowded-field sources in `gaia_source` with `astrometric_sigma5d_max` $> 100\ \mathrm{mas}$ to reduce duplicates (87 970 pairs of crowded-field and SEAPipe sources within 120 mas both appear in `gaia_source`).

## Gaia DR4 paper update (DPACP-204)
DPACP-204 documents the full SIF-CF pipeline upgrades over the FPR: a far-PSF model (up to 1 000 samples for bright stars), 4 PSF-fit iterations (3 detection cycles), removal of ~5.6M AL PSF-spike artefacts, and cross-match filtering (`matched_transits` $\ge 10$ and $N_{\mathrm{obs}} / N_{\mathrm{scans}} \ge 0.5$) reducing ~60M candidates to 19 719 087 sources across 12.3 deg$^2$ (pp. 2 to 4). Because of $2\times 2$ binning, 2.4x higher SM read noise, ~7.5x fewer detections, and a 2-year later start in most fields, CF uncertainties are ~6x larger than nominal Gaia, but normalised differences against bias-corrected nominal astrometry ($\Delta v'$) have standard deviation 1.0 to 1.1, confirming formal error reliability within 10% (p. 5, p. 10). In consolidation, CF astrometry supersedes 3 193 725 nominal sources, ~15 000 nominal sources share identical superseded CF astrometry, and ~110 000 good CF sources matched only to low-quality nominal sources were omitted from `gaia_source` (pp. 13 to 14). Do not use CF `pseudocolour` as a colour proxy because its Gaussian prior caps uncertainties at $0.085\ \mu\mathrm{m}^{-1}$ (p. 4).

## Source
- doc p. 540 to p. 541 (nine regions, crowding limit and scope)
- doc p. 552, p. 556 to p. 563, p. 567 (Table 9.2 products, consolidation, biases and completeness)
- DPACP-204: SIF-CF pipeline upgrades, precision scaling, validation, and consolidation caveats pp. 1 to 14.

## See Also
- [[DPACP-204_Crowded_Field_Image_Analysis]]
- [[06_SEAPipe_Crowded_Fields_and_Bright_Sources]]
- [[Iterative scene modelling and global PSF fitting for crowded Gaia images]]
- [[Aperture versus PSF photometry, isolated or crowded, unstable or stable PSF, cheap or expensive]]
- [[Color-magnitude diagrams of clusters]]
- [[Gaia_DR4_MOC]]
