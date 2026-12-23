---
layout: "default"
title: "Consolidated astrophysical parameters in Gaia DR4 gaia_source and the ap_origin flag"
---
# Consolidated astrophysical parameters in Gaia DR4 gaia_source and the ap_origin flag

In Gaia DR3, the astrophysical parameters copied into `gaia_source` came exclusively from GSP-Phot. In Gaia DR4, `gaia_source` instead holds **consolidated** astrophysical parameters drawn from multiple Apsis modules via a decision tree (described in Chapter 18). About 70% of DR4 sources appear in `gaia_source` with consolidated APs.

While `gaia_source` always takes its discrete classification probabilities from DSC Combmod (for sources with `phot_bp_n_obs` $\ge 6$ and `phot_rp_n_obs` $\ge 6$) and its distance from GSP-Phot, the atmospheric parameters ($T_\mathrm{eff}$, $\log g$, metallicity) and extinctions ($A_G$, $E(G_{BP}-G_{RP})$) can come from different modules depending on the star's regime. Two flags tell you which module supplied the values: `ap_origin` (for atmospheric parameters) and `extinction_origin` (for extinction).

The DR4 breakdown of `ap_origin` counts in `gaia_source` is overwhelmingly dominated by GSP-Phot, with smaller subsets from specialised modules:

- **GSP-Phot**: 986 223 285 sources
- **ESP-HS** (hot stars): 3 834 249 sources
- **GSP-Spec** (RVS): 1 287 066 sources
- **ESP-UCD** (ultracool dwarfs): 719 175 sources
- **ESP-CS**: 73 sources

Three critical caveats make reading `ap_origin` mandatory before using `gaia_source` APs for science:

1. **Uncalibrated GSP-Spec values**: when `gaia_source` takes parameters from GSP-Spec, it copies the **non-calibrated** values rather than the `_calib` columns from `ap_rvs`. For precise spectroscopic parameters or abundances, query `ap_rvs` directly and apply the GS, MQ or HQ flag cuts.
2. **Mixed metallicity definition**: the consolidated `mh` column in `gaia_source` actually stores $[\mathrm{Fe/H}]$ when the source comes from `ap_hot` (ESP-HS) or `ap_emission` (ESP-CS), and overall metallicity $[\mathrm{M/H}]$ when it comes from `ap_xp` (GSP-Phot) or `ap_rvs` (GSP-Spec).
3. **Known origin bug**: 71 213 entries assigned to ESP-HS in `gaia_source` should have come from GSP-Phot.

For homogeneous stellar samples (such as exoplanet hosts), it is usually safer to query the dedicated module tables (`ap_xp`, `ap_rvs`, `ap_hot`) directly rather than mixing heterogeneous modules through `gaia_source`.

## Source
- doc p. 1061 to p. 1062 (consolidation change from DR3 and origin flags)
- doc p. 1090 (Combmod entry cut in `gaia_source`)
- doc p. 1182 to p. 1183 (module counts, uncalibrated GSP-Spec caveat, `mh` definition and ESP-HS bug)

## See Also
- [[11_Astrophysical_Parameters_Apsis]]
- [[Apsis, the fourteen modules that produce Gaia DR4 astrophysical parameters and the tables they fill]]
- [[GSP-Phot, forward modelling of Gaia XP spectra, parallax and G magnitude through PARSEC isochrones]]
- [[GSP-Spec, RVS stellar parameters and abundances with MATISSE-GAUGUIN and the GS, MQ and HQ quality samples]]
- [[Gaia_DR4_MOC]]
