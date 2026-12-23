---
layout: "default"
title: "Very bright stars in Gaia DR4, VO sync mosaics and the bright_source_astrometry table"
---
# Very bright stars in Gaia DR4, VO sync mosaics and the bright_source_astrometry table

Gaia was originally designed for $G > 6$. Adjustments to the on-board detection pushed the nominal catalogue down to $G \approx 2$ to $3$, but the very brightest naked-eye stars (VBS) still saturated the detectors and failed standard window acquisition. To observe the 50 brightest stars in the sky, Gaia introduced the "VO sync" mode, operational from revolution 6005 (8 December 2017), in which ten Class 0 calibration windows (Virtual Objects) are synchronised to each star's predicted focal-plane crossing.

Each VO sync mosaic arranges 10 Class 0 windows in a 5 AL by 2 AC grid (the ABBAA pattern), spanning 90 AL by 24 AC samples, or $5.30''$ by $4.24''$ (one pixel is $10\times 30\ \mathrm{\mu m}$, or $58.9\times 176.8\ \mathrm{mas}$). Because the star cores are heavily saturated (about 150 saturated samples, up to 55 000 ADU), the astrometric centroiding relies on the unsaturated wings and diffraction spikes.

![gdr4 doc06 alpha tra mosaic](../../assets/images/gdr4_doc06_alpha_tra_mosaic.png)
*Fig. 10.3 of the DR4 documentation, p. 573. VO sync mosaic of $\alpha$ TrA. Saturated samples are marked with red boxes, the white rectangle shows the cropped window around the centroid, and the collapsed 1D profiles appear at the top.*

Over the DR4 span, VO sync collected 700 observations, of which 505 were classified as good (showing 3 or 4 diffraction spikes) across 48 stars. $\alpha$ TrA has the most observations, while $\alpha$ CMa (Sirius) and $\alpha$ Vir (Spica) have the fewest (3 and 4). Neither $\alpha$ Cen A nor $\alpha$ Cen B has any good VO sync observations in DR4.

The mosaics are grouped, cross-matched to an external VBS list, cropped to nominal window size around the centroid, and processed through IDU and AGIS with starting values from Hipparcos and SIMBAD radial velocities, reference epoch J2017.5, and $\nu_\mathrm{eff}$ fixed at $0.00143\ \mathrm{nm^{-1}}$. Because AGIS requires at least 8 visibility periods and `astrometric_sigma5d_max` $< 50\ \mathrm{mas}$ for a 6-parameter solution, only 20 VBS receive a 6p solution; the rest receive 2p positions only.

Results are published in two dedicated tables: `bright_source_astrometry` (with `matched_source_id` linking 20 stars to the core solution) and `bright_source_epoch_astrometry` (663 epochs for 49 stars). Two caveats apply: the entry labelled $\alpha$ Cru B actually contains $\alpha$ Cru A data, and many bright stars are in binary systems whose orbital acceleration makes single-star proper-motion uncertainties overly optimistic.

## Source
- doc p. 568 to p. 580 (VO sync design, dataset counts, AGIS processing, tables and known issues)

## See Also
- [[06_SEAPipe_Crowded_Fields_and_Bright_Sources]]
- [[Unresolved binary flux contamination and Gaia RUWE]]
- [[Annual stellar parallax]]
- [[Proper motion and stellar kinematics]]
- [[Gaia_DR4_MOC]]
