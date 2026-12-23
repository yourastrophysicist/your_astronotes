---
layout: "default"
title: "Gaia image parameter determination, maximum-likelihood LSF fit for transit time, flux and background"
---
# Gaia image parameter determination, maximum-likelihood LSF fit for transit time, flux and background

Image Parameter Determination (IPD) converts calibrated CCD window samples into the elementary observables that AGIS fits: transit time (along-scan location), flux, and across-scan position (for 2D windows). While IDT runs a daily preliminary fit, all DR4 image parameters come from the cyclic IDU-DIPD pipeline.

For a 1D along-scan window, the expected de-biased electron count in AL sample $k$ is modelled using the calibrated Line Spread Function (LSF) template $L$:

$$\lambda_k = \beta + \alpha\,L(k - \kappa),$$

where $\beta$ is the local background, $\alpha$ is the source flux, and $\kappa$ is the AL location. These parameters $\theta = (\beta, \alpha, \kappa)$ are fitted by maximum likelihood under a modified Poisson noise model that incorporates readout noise $r$:

$$\ell(\theta) = \mathrm{const} + \sum_k\Big[(N_k + r^2)\ln\big(\lambda_k(\theta) + r^2\big) - \lambda_k(\theta)\Big].$$

The template $L$ (or 2D PSF for bright stars with $G \le 13$) depends on source colour through the effective wavenumber $\nu_\mathrm{eff}$, with chromatic image shifts absorbed into the template origin. In DR4, the PLSF model adds a semi-analytic description of drift-scan smearing in both AC and AL, reducing systematics around $G = 11$ to 13.

A major DR4 upgrade is on-ground detection across aligned AF2 to AF9 samples before fitting. Watershed segmentation identifies up to three sources per transit and fits a multi-peak template simultaneously, preventing a close neighbour from pulling the target centroid and enabling Gaia to resolve pairs down to about 0.12 arcsec.

![gdr4 doc02 transit detection](../../assets/images/gdr4_doc02_transit_detection.png)
*Fig. 3.23 of the DR4 documentation, p. 220. A 1D transit containing two sources. Top: watershed segmentation of aligned AF2 to AF9 samples. Bottom: simultaneous two-source LSF fit.*

Known limitations remain: about 5.5% of the OBMT range lacks attitude or geometry for transit detection; parallel and serial CTI, blooming, and the brighter-fatter effect are not yet modelled; bright saturated stars must be masked in their cores and fitted on the PSF wings; diffraction spikes can trigger false detections; and FoV2 row 7 shows an elevated failure rate.

## Source
- DR4 documentation, chapter 3: PLSF chromatic shifts and drift-scan smearing p. 191, p. 204; on-ground detection and multi-peak template p. 216, pp. 219 to 220; maximum-likelihood noise model p. 223; known limits pp. 269 to 270.

## See Also
- [[02_Simulated_Data_and_Pre-processing]]
- [[Gaia cross-match, linking detections to sources and why wrong matches give spurious astrometry]]
- [[Gaia measures along-scan transit times, why only the one-dimensional AL coordinate carries the astrometry]]
- [[Gaia_DR4_MOC]]
