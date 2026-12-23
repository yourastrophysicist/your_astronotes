---
layout: "default"
title: "Apsis, the fourteen modules that produce Gaia DR4 astrophysical parameters and the tables they fill"
---
# Apsis, the fourteen modules that produce Gaia DR4 astrophysical parameters and the tables they fill

Coordination Unit 8 (CU8) runs the Astrophysical Parameters Inference System (**Apsis**) to turn Gaia astrometry, photometry, BP/RP (XP) spectra and RVS spectra into physical source parameters. In DR4, Apsis consists of 14 modules (with DIB-Spec and UCA newly added and MSC discontinued from DR3), costing 3 025 067 CPU hours in total. Every stellar module assumes the target is a single source.

![gdr4 doc11 apsis workflow](../../assets/images/gdr4_doc11_apsis_workflow.png)
*Fig. 16.1 of the DR4 documentation, p. 1062. Data flow into the 14 Apsis modules from photometry, BP/RP, RVS, astrometry and epoch data. FLAME sits downstream of both GSP-Phot and GSP-Spec, and TGE sits downstream of GSP-Phot.*

Rather than dumping all outputs into one giant table as in DR3, DR4 distributes CU8 products across 23 archive tables grouped by object type and input data, with column suffixes identifying the producing module (e.g. `teff_gspphot`, `mh_gspspec`, `flags_dsc`):

- **Classification**: `DSC` (supervised probabilities in `ap_class`, `ap_class_ir`, `gaia_source`), `UCA` (unsupervised SOM in `ap_class`, `uca_neuron_*`) and `OA` (900-neuron outlier SOM in `oa_neuron_*`).
- **Core stellar parameters**: `GSP-Phot` (XP + parallax + $G$ in `ap_xp`, `ap_xp_supp`, `mcmc_samples_gspphot`), `GSP-Spec` (RVS parameters and 20 abundances in `ap_rvs`, `ap_chem`, `ap_rvs_epoch`) and `FLAME` (luminosity, radius, mass and age in `ap_xp` and `ap_rvs`).
- **Specialised stellar modules**: `ESP-ELS` (emission-line stars in `ap_emission`, `ap_xp`), `ESP-HS` (hot stars $> 7500\ \mathrm{K}$ in `ap_hot`), `ESP-CS` (chromospheric activity and T Tauri accretion in `ap_emission`) and `ESP-UCD` (ultracool dwarfs up to $3000\ \mathrm{K}$ in `ap_xp`, `ap_xp_epoch`).
- **Extragalactic and ISM**: `UGC` (galaxies in `galaxy_candidates`), `QSOC` (quasar redshifts in `qso_candidates`, `grav_lens_redshift`), `TGE` (all-sky extinction in `total_galactic_extinction_map` and `_opt`) and `DIB-Spec` (862.1 and 864.8 nm DIBs in `interstellar_medium_*`).
- **Internal helper**: `SMSgen` samples XP basis coefficients for downstream modules and produces no archive table.

Two upstream calibration notes apply across all modules: Apsis applied an internal CU3 parallax zero-point that is not identical to the user-facing DR4 zero-point, and used a cycle-04 passband version slightly different from the public DR4 passbands.

## Source
- doc p. 1061 to p. 1070 (14 modules, 23 tables, Fig. 16.1, Table 16.5 and upstream input notes)

## See Also
- [[11_Astrophysical_Parameters_Apsis]]
- [[Consolidated astrophysical parameters in Gaia DR4 gaia_source and the ap_origin flag]]
- [[GSP-Phot, forward modelling of Gaia XP spectra, parallax and G magnitude through PARSEC isochrones]]
- [[GSP-Spec, RVS stellar parameters and abundances with MATISSE-GAUGUIN and the GS, MQ and HQ quality samples]]
- [[FLAME masses, radii and ages in Gaia DR4, luminosity from a bolometric correction then BaSTI evolution models]]
- [[DSC, the Gaia DR4 discrete source classifier and its posterior class probabilities]]
- [[Gaia_DR4_MOC]]
