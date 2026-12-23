---
layout: "default"
title: "Gaia DR4 RVS data products, archive tables and validity flags"
---
# Gaia DR4 RVS data products, archive tables and validity flags

Gaia DR4 publishes the complete 66-month output of the Radial Velocity Spectrometer (RVS; 845-872 nm, $R \simeq 11\,500$) at both source and per-transit (epoch) levels, including measurements flagged invalid. Across ~27 billion processed CCD spectra, CU6 produces ~250 million source RVs (84.7M valid, down to $G_\mathrm{RVS} \simeq 16$, two magnitudes fainter than DR3), 230M $G_\mathrm{RVS}$ magnitudes (130M valid), 7.1M `vbroad` velocities (2.6M valid, $G_\mathrm{RVS} \le 11$), ~250M combined spectra, 6.91 billion epoch spectra (296.0M sources) and 1.35 billion epoch RVs (40.5M sources, $G_\mathrm{RVS} \le 14$, of which 696.3M are valid).

The archive splits RVS products across TAP and DataLink tables:
- `gaia_source` (TAP): valid and consolidated source `radial_velocity`, `vbroad` and `grvs_mag` (check `radial_velocity_origin` and `vbroad_origin`, as NSS or variability values can supersede CU6).
- `all_source_rvs` (TAP): all 312.2M sources entering CU6 (valid and invalid), bit-encoded invalidation reasons (`rv_invalid_reason`, `vbroad_invalid_reason`, `grvs_mag_invalid_reason`), ML score `rv_single_outlier_probability`, and 47 NCD time-series statistics (`rv_chisq_pvalue`, `rv_amplitude_robust`, `rv_nb_stat_transits_robust`, `rv_mean_of_errors_robust`, `grvs_mag_amplitude_robust`, etc.).
- `all_source_flags` (TAP): DataLink filter flags (`has_epoch_rvs` 0-3, `has_rvs` 0-3; beware: `has_epoch_rv` is misleadingly true for 296.5M sources instead of the 40.5M with epoch RVs).
- `rvs_epoch_parameters_single`, `rvs_epoch_parameters_double`, `rvs_epoch_spectrum`, `rvs_mean_spectrum` (DataLink): per-transit measurements (`obs_time_rv`, `rv_outlier_condition`, `outlier_status`, `els_probability`, `emission_lines`) and spectra.
- `rvs_two_body_orbit` (TAP): LIA systemic velocities and semi-amplitudes for 638 966 preliminary astrometric binaries (8.1% not in final `nss_two_body_orbit`).
- `rvs_transit_description` (TAP): per-CCD `ccd_status` and `ccd_invalid_reason` (explaining the ~5.7B spectra discarded due to un-deblended crowding).

Epoch RV accuracy is better than 50 m s$^{-1}$ against ground-based standards, with per-transit precision $< 1$ km s$^{-1}$ up to $G_\mathrm{RVS} = 10$ (rising to ~20 km s$^{-1}$ at $G_\mathrm{RVS} = 14$). For bright stars ($G_\mathrm{RVS} \le 10$) with $\ge 50$ robust transits, NCD statistics in `all_source_rvs` can even screen for low-amplitude hot-Jupiter hosts down to $K \approx 300$ m s$^{-1}$ (e.g. CS Pyx b) or reject binary false positives before downloading epoch data.

![gdr4 p241 validation stats](../../assets/images/gdr4_p241_validation_stats.png)
*Fig. 7 of DPACP-241, p. 21. Valid-to-produced fractions, counts and dominant invalidation reasons vs `external_apparent_grvs` for source RV, `vbroad` and `grvs_mag`.*

## Source
- DPACP-241, pp. 1, 17-19, 31-33
- DPACP-240, pp. 2-3, 6-11
- DPACP-243, pp. 2-3, 9, 14-15

## See Also
- [[05_Spectroscopic_Processing_RVS]]
- [[DPACP-241_RVS_Products]]
- [[DPACP-240_Epoch_Spectra_and_Radial_Velocities]]
- [[DPACP-243_Statistical_Parameters_RV_Vbroad_Grvs]]
- [[DPACP-239_Emission-Line_Stars]]
- [[Gaia_DR4_MOC]]
