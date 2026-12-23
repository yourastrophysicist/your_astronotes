---
layout: "default"
title: "Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude"
---
# Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude

Each transit of a star across the RVS focal plane crosses three CCDs (out of 12 total: 3 strips by 4 rows), recording spectra from 846 to 870 nm with a sampling of about 0.0245 nm (about $8.6\ \mathrm{km\ s^{-1}}$). Stars with on-board $G_\mathrm{RVS} \le 7$ get 2D windows (Class 0); fainter stars get 1D windows summing 10 AC pixels (Class 1). Within the STAMTA pipeline, radial velocities are extracted in two stages: Single-Transit Analysis (STA) per epoch and Multi-Transit Analysis (MTA) per source, with the combination method switching by `external_apparent_grvs` (recorded in `rv_single_method_used`).

In **STA**, spectra are normalised using a template, a polynomial, or the median (for faint and cool stars with TiO bands). In Bright and NSS modes (`external_apparent_grvs` $\le 14$), a cross-correlation function (CCF) is computed on each of the three CCD spectra and the three CCFs are combined to yield an epoch RV. In Faint mode (`external_apparent_grvs` $> 14$), the three CCD spectra are first co-added into one epoch spectrum before computing the epoch CCF, because single-CCD spectra are too noisy.

In **MTA**, requiring at least two valid transits, `radial_velocity_single` is combined by magnitude regime:

- `external_apparent_grvs` $\le 11$ (method 1): median of the epoch RVs.
- $11 < G_\mathrm{RVS} \le 14$: combine per-CCD CCFs into epoch CCFs, then measure the combined RV with RvFou.
- $G_\mathrm{RVS} > 14$: combine the epoch CCFs built from the co-added epoch spectra.
- About 6000 stars with a significant scan-angle signal $V(\psi) = V_0 + c\cos\psi + s\sin\psi$ (indicating a partially resolved pair or extended source) have their scan-angle RV promoted (method 5).

![gdr4 doc05 rv error scaling](../../assets/images/gdr4_doc05_rv_error_scaling.png)
*Fig. 6.17 of the DR4 documentation, p. 518. Per-source RV error scaling factor against `external_apparent_grvs`: 1 up to 11, 1.3 between 11 and 14, and a cubic rising above 3 at the faint end.*

Per-source RV errors are calibrated against APOGEE DR17 by adding a $0.112\ \mathrm{km\ s^{-1}}$ floor and multiplying by 1 ($G_\mathrm{RVS} \le 11$), 1.3 ($11 < G_\mathrm{RVS} \le 14$), or a cubic in $G_\mathrm{RVS}$ above 14 (coefficients $3.9478\times 10^{-3}$, $1.4786\times 10^{-1}$, $-6.5161$, $52.7110$). For FGK stars, median `radial_velocity_single_error` sits near $0.12\ \mathrm{km\ s^{-1}}$ at the bright end, shows a step at $G_\mathrm{RVS} = 11$ where the method changes, and rises above $10\ \mathrm{km\ s^{-1}}$ by $G_\mathrm{RVS} = 16$.

## Source
- doc p. 490 to p. 491 (RVS focal plane, windows and wavelength sampling)
- doc p. 509 (STA CCF computation in Bright and Faint modes)
- doc p. 517 to p. 519 (MTA methods, error calibration and scan-angle RV)
- doc p. 528 (Fig. 6.24 precision vs magnitude)

## See Also
- [[05_Spectroscopic_Processing_RVS]]
- [[Gaia DR4 RVS radial velocity tables, gaia_source, all_source_rvs and the invalid majority]]
- [[Gaia DR4 epoch radial velocities in rvs_epoch_parameters_single and how to use them for binaries and planets]]
- [[Line Integral Analysis, systemic velocity and semi-amplitude from Gaia RVS CCFs with a known astrometric orbit]]
- [[Stellar velocity from Doppler shift]]
- [[Gaia_DR4_MOC]]
