---
layout: "default"
title: "Gaia mean flux accumulation, weighted mean, scatter-based error and the excess noise"
---
# Gaia mean flux accumulation, weighted mean, scatter-based error and the excess noise

Once individual CCD observations are internally calibrated, PhotPipe accumulates them into a single mean flux and uncertainty per source for each band ($G$, $G_{BP}$, $G_{RP}$). First, outliers are rejected with a $5\sigma$ clip based on the median absolute deviation. Unlike in DR3, negative epoch fluxes are no longer filtered out in DR4, which avoids a positive bias for very faint sources.

The mean flux $I_s$ is the inverse-variance weighted mean with weights $w_k = 1/\sigma_k^2$ (Eq. 5.20):

$$I_s = \frac{\sum_k I_{sk} w_k}{\sum_k w_k}$$

Instead of propagating the formal per-epoch errors $\sigma_k$ directly into $1/\sqrt{\sum_k w_k}$, Gaia computes the uncertainty on the mean flux from the observed weighted scatter across the $N_\mathrm{obs}$ accepted observations:

$$\sigma_{I_s} = \sqrt{\frac{\sum_k I_{sk}^2 w_k - I_s^2 \sum_k w_k}{N_\mathrm{obs}-1}} \cdot \frac{1}{\sqrt{\sum_k w_k}}$$

This scatter-based formula is used because the formal errors from Image Parameter Determination (IPD) underestimate the true dispersion. A direct consequence for users is that $\sigma_{I_s}$ automatically absorbs both unmodelled calibration scatter and intrinsic stellar variability. Comparing the observed scatter with the formal errors gives the reduced $\chi^2$, its P-value, and the photometric excess noise (Eq. 5.25):

$$A = \sqrt{\frac{2(\chi^2 - \nu)}{\sum_k w_k}}$$

where $\nu$ is the number of degrees of freedom. A large excess noise $A$ or inflated $\sigma_{I_s}$ flags a variable star, a blended source, or residual calibration systematics, making it a useful diagnostic before trusting a mean magnitude for a planet host or standard star.

## Source
- doc p. 421 to p. 422 (accumulation, negative fluxes, Eqs. 5.20 and 5.25)

## See Also
- [[04_Photometric_Processing_G_BP_RP]]
- [[Inverse variance weighted mean for measurements with different errors]]
- [[Gaia internal photometric calibration, bootstrap reference fluxes and the LS1 LS2 SS chain]]
- [[Gaia DR4 epoch photometry and epoch XP spectra, what is calibrated and what is not]]
- [[Gaia_DR4_MOC]]
