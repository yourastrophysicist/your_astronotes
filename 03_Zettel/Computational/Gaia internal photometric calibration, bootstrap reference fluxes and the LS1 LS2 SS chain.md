---
layout: "default"
title: "Gaia internal photometric calibration, bootstrap reference fluxes and the LS1 LS2 SS chain"
---
# Gaia internal photometric calibration, bootstrap reference fluxes and the LS1 LS2 SS chain

Gaia's photometric processing (PhotPipe) separates calibration into an internal stage, which puts all CCD observations onto one uniform instrumental system, and an external stage, which ties that system to absolute physical fluxes. No ground-based catalogue is used in the internal calibration, avoiding seasonal and hemispheric systematics from external surveys.

The internal reference system is bootstrapped from Gaia observations during the INIT period, revolutions 5658 to 7841, chosen because it is free of mirror contamination events and instrument discontinuities. PhotPipe uses AGIS astrometry and the OGA3 attitude to predict source positions on the BP and RP CCDs, and in DR4 uses synthetic photometry from XP spectra as the fixed colour and magnitude reference inside the calibration loop.

![gdr4 doc04 phot calib overview](../../assets/images/gdr4_doc04_phot_calib_overview.png)
*Fig. 5.1 of the DR4 documentation, p. 396. Overview of the photometric processing chain: instrumental effects at the top, internal calibration of BP/RP spectra and G, $G_{BP}$, $G_{RP}$ photometry inside PhotPipe, and external calibration at the bottom.*

The internal photometric calibration runs three main stages followed by two small corrections:

1. **LS1 (Large-Scale 1)**: fits the zero point along with across-scan (AC) coordinate, AC rate, time and centring-error terms. It is solved over intervals of about 4 revolutions, separately for each field of view, CCD row, strip, gate and window shape. In DR4, 200 iterations of LS1 were run.
2. **LS2 (Large-Scale 2)**: fits the colour term as a spline in $G_{BP}-G_{RP}$ clamped to $[-0.6, 6.0]$ with a knot at $1.0$, solved over intervals of about 48 revolutions against fixed XP synthetic photometry.
3. **SS (Small-Scale)**: fits a zero point for each 4-column AC bin to capture fine spatial response variations across the CCD.

Two additional corrections refine the residuals: **DNE** (default effective wavelength), applied to AF epochs where Image Parameter Determination used a default $\nu_\mathrm{eff}$, and **MCT**, a magnitude and colour term solved per AC bin. For any CCD epoch, the LS1, LS2, SS, DNE and MCT terms multiply into a single calibration factor.

## Source
- doc p. 396 to p. 398 (self-calibration principle, INIT period and PhotPipe)
- doc p. 420 to p. 421 (LS1, LS2, SS, DNE and MCT chain)

## See Also
- [[04_Photometric_Processing_G_BP_RP]]
- [[Gaia mean flux accumulation, weighted mean, scatter-based error and the excess noise]]
- [[Gaia DR4 epoch photometry and epoch XP spectra, what is calibrated and what is not]]
- [[Gaia DR4 G, BP and RP passbands v3.5, zero points and the archive magnitude offsets]]
- [[Gaia_DR4_MOC]]
