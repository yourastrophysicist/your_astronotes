---
layout: "default"
title: "Gaia DR4 epoch photometry and epoch XP spectra, what is calibrated and what is not"
---
# Gaia DR4 epoch photometry and epoch XP spectra, what is calibrated and what is not

Gaia DR4 is the first full release to publish epoch fluxes and epoch BP/RP (XP) spectra across the 66-month mission. However, the level of calibration differs sharply between epoch photometry and epoch XP spectra, and knowing what has or has not been applied avoids systematic errors in time-series work.

For **epoch photometry**, each CCD observation is fully internally calibrated onto the DR4 reference system. The calibration combines the LS1, LS2, SS, DNE (default effective wavelength) and MCT (magnitude-colour term) factors into one per-epoch multiplicative factor, using each epoch's AC coordinate, centring error, AC rate (for BP/RP) and the source's mean colour and G magnitude from XP synthetic photometry. BP/RP epoch fluxes are sums of background-corrected samples in the window. One caveat remains: the published epoch flux errors underestimate the true scatter, so DR4 supplies an external error renormalisation.

For **epoch XP spectra**, published in `xp_epoch_spectrum` alongside neighbour identifiers in `xp_epoch_crowding`, the spectra are only "partially calibrated". Bias subtraction, background removal, dispersion calibration and AC/AL geometric calibration have been applied, placing the samples on a common pseudo-wavelength grid so spectral features line up across transits. No flux calibration is applied to individual epoch spectra, because inverting the full calibration for a single transit is non-linear and introduces large systematics. Time-dependent mirror contamination therefore remains visible as an overall flux spread between epochs.

![gdr4 doc04 xp epoch spectra wd](../../assets/images/gdr4_doc04_xp_epoch_spectra_wd.png)
*Fig. 5.9 of the DR4 documentation, p. 409. BP epoch spectra of a white dwarf SPSS, colour coded by time. Spectral features align in pseudo-wavelength, while the lack of flux calibration leaves the time-dependent contamination visible as a spread in flux.*

DR4 also introduces crowding mitigation for BP/RP transits. Blended transits (a neighbour inside the BP/RP window plus 5 pixels AL and 2 pixels AC) are deblended by a global non-linear least-squares fit, and AL or AC window truncations are reconstructed with LSF templates. Decontamination from neighbours outside the window (contributing more than 1% of the target flux) is not performed.

## Source
- doc p. 399 to p. 404 (crowding, deblending and truncation)
- doc p. 408 to p. 409 (partially calibrated epoch XP spectra)
- doc p. 421 (epoch photometry calibration and error renormalisation)

## See Also
- [[04_Photometric_Processing_G_BP_RP]]
- [[Gaia BP RP XP spectra, continuous basis coefficients, pseudo-wavelength and GaiaXPy]]
- [[Gaia internal photometric calibration, bootstrap reference fluxes and the LS1 LS2 SS chain]]
- [[Gaia mean flux accumulation, weighted mean, scatter-based error and the excess noise]]
- [[Gaia_DR4_MOC]]
