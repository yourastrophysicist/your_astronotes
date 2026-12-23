---
layout: "default"
title: "TUWE, the transit unit-weight error that inflates binned along-scan uncertainties in Gaia DR4 NSS processing"
---
# TUWE, the transit unit-weight error that inflates binned along-scan uncertainties in Gaia DR4 NSS processing

Astrometric and resolved binaries in DR4 are fitted per transit, not per CCD. Up to nine AF CCD centroids of one field-of-view transit are averaged with weights $w_i = 1/\sigma_{AL,i}^2$:
$$x_{AL} = \frac{\sum_i w_i x_{AL,i}}{W_{AL}}, \qquad \sigma_{x_{AL}} = \sqrt{\frac{\sum_i w_i^2\sigma_{AL,i}^2}{W_{AL}^2}}, \qquad W_{AL} = \sum_i w_i .$$
Binning cut computing time by about a factor eight and made the degrees of freedom closer to expected.

The weighted mean assumes the CCD scatter is only random noise. In practice there is extra scatter, for example from chromaticity, which NSS does not correct. Left alone, the fit gof would be too high and the fitted astrometric jitter would mix calibration errors with real signal.

So each transit gets a unit-weight error. For CCD $i$ of transit $j$, the normalised residual is $t_{ij} = (\eta_{ij} - \langle\eta_j\rangle)/\sigma_{ij}$. Instead of $\sqrt{\sum t_{ij}^2/\nu}$, the TUWE is a robust MAD of the $t_{ij}$, times $F = \sqrt{N/(N-1)}$ because the mean is taken from the same $N$ points.

On a test sample TUWE has mode about 1, dispersion 0.05 and a long tail above about 1.1, mostly blue stars and stars near $G \approx 11.5$. The factor is applied to $\sigma_{ij}$ only when TUWE > 1.1. For astrometric binaries about 2.5 % of transits were corrected, median factor 1.15. The combined astro-spectro pipeline does not use TUWE.

Why care (my note): if you refit the published epoch astrometry yourself, use the same binning and TUWE, or your $\chi^2$ and any planet detection threshold will not match the catalogue.

## Source
- Binning p. 588; TUWE p. 588 to p. 589; not used in combination p. 721.

## See Also
- [[07_Non-Single_Stars]]
- [[Gaia DR4 epoch flag bug, missing bright binaries and the supp tables that supersede the main NSS tables]]
- [[Unresolved binary flux contamination and Gaia RUWE]]
- [[Gaia_DR4_MOC]]
