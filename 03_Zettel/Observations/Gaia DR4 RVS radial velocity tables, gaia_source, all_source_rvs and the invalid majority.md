---
layout: "default"
title: "Gaia DR4 RVS radial velocity tables, gaia_source, all_source_rvs and the invalid majority"
---
# Gaia DR4 RVS radial velocity tables, gaia_source, all_source_rvs and the invalid majority

Gaia DR4 pushes RVS radial velocity processing down to the RVS faint limit ($G \approx 17$), roughly two magnitudes deeper than DR3's limit of $G_\mathrm{RVS} = 14$ (34 million RVs) and far deeper than DR2's limit of $G_\mathrm{RVS} = 12$ (about 7 million RVs). Because each RVS CCD exposure is fixed at 4.4 s and dispersed over about 1000 pixels, faint-star spectra have very low signal-to-noise ratio. As a result, roughly two thirds of all computed RVs fail post-processing validation.

Specifically, the RVS pipeline produced `radial_velocity_single` for 250 019 611 sources, but only 84 672 577 are valid (37 971 446 in Bright mode and 46 701 131 in Faint mode). Among valid RVs, 96.2% have `rv_template_teff` in $(3500, 6500]\ \mathrm{K}$. There are no valid RVs for hot stars ($T_\mathrm{eff} > 8500\ \mathrm{K}$) fainter than $G_\mathrm{RVS} = 12$, and none for cool stars or $(6500, 8500]\ \mathrm{K}$ stars fainter than $G_\mathrm{RVS} = 14$.

DR4 splits per-source RVS outputs across four main tables:

| Table | Contents and filtering |
|---|---|
| `gaia_source` | Only **validated** RVS essentials: `radial_velocity`, `radial_velocity_error`, `rv_nb_transits`, `rv_expected_sig_to_noise`, `rv_renormalised_gof`, `rv_single_outlier_probability`, `has_systemic_rv`, `rv_assumed_sb2`, `vbroad`, `grvs_mag`, `external_apparent_grvs`, `rvs_spec_sig_to_noise`. |
| `all_source_rvs` | New in DR4: **all** per-source RVS outputs, both valid and invalid, with `rv_invalid_reason`, template parameters and time-series statistics. |
| `rvs_two_body_orbit` | Line Integral Analysis (LIA) systemic velocities and semi-amplitudes for about 638 966 astrometric binary candidates. |
| `rvs_mean_spectrum` | Mean spectra via DataLink, never invalidated (about 40% have `rvs_spec_sig_to_noise` $< 1$). |

Two practical warnings apply when querying `gaia_source`. First, some `radial_velocity` values in `gaia_source` come from the Non-Single Stars (NSS) or Variability pipelines via consolidation rather than the single-star RVS pipeline; check `radial_velocity_origin`. Second, only about one third of sources flagged `rv_assumed_sb2` are confirmed by NSS. Finally, the documentation advises treating the DR4 RV catalogue as independent of DR3.

## Source
- doc p. 462 to p. 471 (DR4 depth, table structure and consolidation)
- doc p. 527 to p. 528 (validation counts, temperature limits and SNR statistics)

## See Also
- [[05_Spectroscopic_Processing_RVS]]
- [[Gaia DR4 epoch radial velocities in rvs_epoch_parameters_single and how to use them for binaries and planets]]
- [[Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude]]
- [[Gaia DR4 GRVS magnitude and vbroad from RVS spectra]]
- [[Stellar velocity from Doppler shift]]
- [[Gaia_DR4_MOC]]
