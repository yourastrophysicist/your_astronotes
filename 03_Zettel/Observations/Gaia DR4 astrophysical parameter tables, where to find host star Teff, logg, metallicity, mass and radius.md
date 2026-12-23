---
layout: "default"
title: "Gaia DR4 astrophysical parameter tables, where to find host star Teff, logg, metallicity, mass and radius"
---
# Gaia DR4 astrophysical parameter tables, where to find host star Teff, logg, metallicity, mass and radius

Gaia DR4 reorganises Apsis (CU8) outputs by replacing the two monolithic DR3 tables (`astrophysical_parameters` and `astrophysical_parameters_supp`) with 23 dedicated tables, including eight source-based tables named by content and two epoch tables. At the same time, `gaia_source` now provides consolidated "best" values of `teff`, `logg` and `mh` (plus `ag`, `ebpminrp`), with `ap_origin` and `extinction_origin` telling you which module and table supplied each value.

For exoplanet host-star characterisation, the relevant tables are:
- `gaia_source`: quick entry point with consolidated `teff`, `logg`, `mh` and `ap_origin` (sourced from GSP-Phot, GSP-Spec, ESP-UCD, ESP-CS or ESP-HS; for UCDs only `teff` is filled).
- `ap_rvs`: RVS-based parameters for bright hosts (~35.8M stars, $G \lesssim 15.3$). Contains calibrated GSP-Spec atmospheric parameters (`teff_gspspec_calib`, `logg_gspspec_calib`, `mh_gspspec_calib`, `feh_gspspec_calib`, `alphafe_gspspec_calib`), quality string `flags_gspspec`, and RVS-based FLAME evolutionary parameters (`mass_flame_spec`, `radius_flame_spec`, `age_flame_spec`, `lum_flame_spec`, `evolstage_flame_spec`).
- `ap_chem`: individual calibrated chemical abundances for 21 species across 3.27M stars from GSP-Spec.
- `ap_xp`: BP/RP-based parameters for fainter hosts (~999M stars, $G < 20$). Contains GSP-Phot `teff_gspphot`, `logg_gspphot`, `mh_gspphot`, `ag_gspphot`, `radius_gspphot`, `mass_gspphot`, `logposterior_gspphot`, XP-based FLAME (`mass_flame`, `radius_flame`, `age_flame`), ESP-UCD `teff_espucd` and `youthindex_espucd`, and ESP-ELS H$\alpha$ (`ew_espels_halpha`, `ew_espels_halpha_model`).
- `ap_hot` and `ap_emission`: specialised parameters for OBA hot stars (ESP-HS, 13M stars) and emission-line / active cool stars (ESP-ELS, ESP-CS).
- `ap_xp_epoch` and `ap_rvs_epoch`: epoch APs for 8 796 UCDs and 8 475 Cepheids/RR Lyrae (beware: timestamps are OBMT in nanoseconds, not TCB in days).

A clean host-star query joins your candidate list to `gaia_source` and `all_source_flags` (dropping `non_single_star` and variable contaminants where single-star APs fail), pulls calibrated GSP-Spec + FLAME from `ap_rvs` for bright hosts (with MQ/HQ flags) and GSP-Phot + FLAME from `ap_xp` for fainter hosts filtered at `logposterior_gspphot > -15000` (or `-10000` conservatively, applied to FLAME in `ap_rvs` as well because it uses GSP-Phot $A_G$).

![gdr4 p237 apsis workflow](../../assets/images/gdr4_p237_apsis_workflow.png)
*Fig. 3 of DPACP-237, p. 3. The Apsis module chain showing how Gaia photometry, BP/RP, RVS and astrometry flow into the DR4 AP tables.*

## Source
- DPACP-237, pp. 3-6, 17-18
- DPACP-238, Table 1, p. 4
- DPACP-265, p. 12

## See Also
- [[DPACP-237_Astrophysical_Parameters]]
- [[11_Astrophysical_Parameters_Apsis]]
- [[FLAME masses, radii and ages in Gaia DR4 and their validation]]
- [[GSP-Spec chemistry from RVS spectra in DR4, calibrated metallicities and flags]]
- [[Validation of Gaia DR4 astrophysical parameters against benchmark stars and surveys]]
- [[Gaia_DR4_MOC]]
