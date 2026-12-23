---
layout: "default"
title: "Gaia measures along-scan transit times, why only the one-dimensional AL coordinate carries the astrometry"
---
# Gaia measures along-scan transit times, why only the one-dimensional AL coordinate carries the astrometry

Gaia is a scanning astrometer, not a traditional two-dimensional imager. Its focal plane contains 106 CCDs (4494 lines by 1966 columns each) operating in Time-Delayed Integration (TDI) mode as the spacecraft rotates at about 60 arcsec/s. The astrometric workhorses are the AF2 to AF9 strips (SM saturates below $G = 12$ and receives little or no astrometric weight; AF1 mainly confirms SM detections to reject cosmic rays).

In pixel coordinates, the along-scan (AL) observable is the precise observation time $t_\mathrm{obs}$ when a star's image crosses a fiducial observation line on a CCD, whereas the across-scan (AC) coordinate $\mu$ is a pixel column. Two design choices make the AL coordinate far more accurate than AC:
- **Telemetry binning**: to save bandwidth, only bright stars ($G \le 13$) are read out as 2D windows (18 AL samples by 12 AC pixels for window class 0). All fainter sources ($G > 13$) are binned across scan on board into 1D profiles, leaving no AC pixel resolution within the window.
- **AC drift**: spin-axis precession causes images to drift across scan by 4 to 5 pixels during a single CCD crossing, smearing the AC profile.

Because of this asymmetry, the AL centroid carries almost all of the astrometric information. In DR4, AC observations are ignored altogether in the AGIS source update and in NSS epoch-astrometry pre-processing. Two-dimensional sky positions, parallaxes, and proper motions are reconstructed because Gaia scans every star repeatedly at different scan position angles $\theta$ over the 66-month mission. Each transit constrains the source along one line on the sky, and combining many differently oriented 1D constraints determines the full 2D trajectory.

A subtle detail in DR4: during the secondary solution, an inner loop recomputes the AC coordinate $\mu$ (two iterations) solely so that the published `epoch_astrometry` table stays consistent with AGIS, even though AC does not drive the source parameters.

## Source
- DR4 documentation, chapter 3: CCD layout, SM/AF roles, and 1D binning p. 190, p. 195, p. 213; AC drift p. 226.
- DR4 documentation, chapter 4: AL observation time and AC column p. 307; AC ignored in source update p. 318; AC recomputation for epoch consistency p. 361.
- DR4 documentation, chapter 11: AC ignored in NSS pre-processing p. 587.

## See Also
- [[02_Simulated_Data_and_Pre-processing]]
- [[03_Astrometric_Processing_AGIS]]
- [[Gaia image parameter determination, maximum-likelihood LSF fit for transit time, flux and background]]
- [[Gaia DR4 epoch astrometry, local plane coordinates w and z and the scan angle theta]]
- [[Gaia_DR4_MOC]]
