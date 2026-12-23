---
layout: "default"
title: "Gaia DR4 GRVS magnitude and vbroad from RVS spectra"
---
# Gaia DR4 GRVS magnitude and vbroad from RVS spectra

Beyond radial velocities, the RVS pipeline extracts two additional stellar observables from the 846 to 870 nm spectra: the integrated near-infrared magnitude $G_\mathrm{RVS}$ (`grvs_mag`) and the line-broadening parameter `vbroad`. Both require at least two valid transits per source, and both have validated entries in `gaia_source` as well as full (valid and invalid) outputs in `all_source_rvs`.

**$G_\mathrm{RVS}$ magnitude.** Computed from the integrated RVS flux `grvs_flux` via

$$G_\mathrm{RVS} = -2.5\log_{10}(\texttt{grvs\_flux}) + ZP_\mathrm{grvs}, \qquad ZP_\mathrm{grvs} = 21.31847$$

The published uncertainty propagates the flux error with a $0.002\ \mathrm{mag}$ floor added in quadrature. In DR4, the pipeline produced `grvs_mag` for 230 201 075 sources, of which 130 282 133 passed validation. Note the distinction between `grvs_mag` (measured from the RVS spectra themselves) and `external_apparent_grvs` (the reference magnitude used by the pipeline to choose the processing mode, cut epoch RVs at $\le 14$, and scale RV errors).

**Line broadening `vbroad`.** Defined as the median of the per-transit broadening measurements for stars brighter than $G_\mathrm{RVS} = 12$ (the same limit applies to epoch `vbroad` in `rvs_epoch_parameters_single`). DR4 computed `vbroad` for 7 139 909 sources, of which 2 594 988 are valid.

![gdr4 doc05 rvs spectra types](../../assets/images/gdr4_doc05_rvs_spectra_types.png)
*Fig. 6.20 of the DR4 documentation, p. 522. RVS spectra of six Hipparcos stars from M6 to B2. Cool stars show TiO bands, FGK stars the Ca II triplet plus Fe, Si and Ti lines, and hot stars Paschen hydrogen lines blended with Ca II.*

Users should not equate `vbroad` directly with projected rotational velocity $v\sin i$. As measured in the RVS pipeline, `vbroad` absorbs $v\sin i$, macroturbulence, residual line spread function (LSF) errors, and spectral template mismatch. Even so, it is a fast diagnostic for identifying rapidly rotating stars and for understanding why certain stars have degraded RV precision or larger metallicity calibration shifts in GSP-Spec.

## Source
- doc p. 464 to p. 466 (archive columns and zero point)
- doc p. 522 to p. 523 (Fig. 6.20, `vbroad` definition and `grvs_mag` formula)
- doc p. 527 (total and validated source counts)

## See Also
- [[05_Spectroscopic_Processing_RVS]]
- [[Gaia DR4 RVS radial velocity tables, gaia_source, all_source_rvs and the invalid majority]]
- [[GSP-Spec, RVS stellar parameters and abundances with MATISSE-GAUGUIN and the GS, MQ and HQ quality samples]]
- [[Gaia_DR4_MOC]]
