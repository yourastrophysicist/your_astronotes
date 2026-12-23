---
layout: "default"
title: "Gaia DR4 magnetic activity indicators from RVS, the Ca II IRT index and the H alpha index"
---
# Gaia DR4 magnetic activity indicators from RVS, the Ca II IRT index and the H alpha index

Gaia DR4 provides two complementary spectroscopic proxies for chromospheric magnetic activity and emission across hundreds of millions of stars: the near-infrared Ca II infrared triplet (IRT) activity index from RVS spectra (Apsis ESP-CS) and the optical H$\alpha$ pseudo-equivalent width from RP spectra (Apsis ESP-ELS).

In the RVS band (846-870 nm, $R \approx 11\,500$), chromospheric emission fills in the cores of the Ca II IRT lines ($\lambda 849.8, 854.2, 866.2$ nm). ESP-CS measures the excess equivalent width relative to photospheric templates and converts it into the activity index $R'_\mathrm{IRT}$ (`activityindex`, stored in `ap_emission` / `ap_rvs`, check exact column location in [[11_Astrophysical_Parameters_Apsis]]). Because it requires RVS spectra, $R'_\mathrm{IRT}$ is biased toward brighter stars (e.g. 150 208 stars with reliable $R'_\mathrm{IRT}$ out of 997 464 M dwarfs within 200 pc in `gbms`). Separately, the CU6 RVS pipeline runs a CNN on single-transit spectra ($G_\mathrm{RVS}^\mathrm{ext} \le 13$) to flag strong Ca II IRT or Paschen emission (`els_probability`, `emission_lines`, `fraction_emission_lines`), invalidating RVS radial velocities when `fraction_emission_lines > 0.4`.

In the BP/RP band ($G < 18.3$), ESP-ELS measures the H$\alpha$ pseudo-equivalent width `ew_espels_halpha` ($p\mathrm{EW}(\mathrm{H}\alpha)$) across 647.0-669.4 nm for 343 809 416 stars in `ap_xp`, alongside the photospheric model value `ew_espels_halpha_model` and emission probability `ew_espels_halpha_probability` ($P(\mathrm{H}\alpha)$). Subtracting the model yields the emission residual:
$$R_\alpha = p\mathrm{EW}(\mathrm{H}\alpha) - p\mathrm{EW}(\mathrm{H}\alpha)_\mathrm{model},$$
where negative values indicate H$\alpha$ emission. $R_\alpha$ is reliable above $T_\mathrm{eff} = 5000$ K, while below 5000 K strong TiO molecular bands and template mismatches add scatter and require empirical AP-dependent corrections. Together with photometric rotation periods and flares from `vari_rotation_modulation`, these spectroscopic indices identify active or young exoplanet hosts where RV jitter and biased GSP-Phot parameters are expected.

![gdr4 p239 pew teff](../../assets/images/gdr4_p239_pew_teff.png)
*Fig. 6 of DPACP-239, p. 7. Measured $p\mathrm{EW}(\mathrm{H}\alpha)$ (left) and photospheric-subtracted residual $R_\alpha$ (right) vs $T_\mathrm{eff}$ for 10 million stars in `ap_xp`.*

## Source
- DPACP-239, pp. 3-7, 12
- DPACP-211, pp. 11-12
- DPACP-245, pp. 18-19

## See Also
- [[DPACP-239_Emission-Line_Stars]]
- [[DPACP-211_Bottom_of_the_Main_Sequence]]
- [[DPACP-305_Magnetic_Activity]]
- [[Gaia DR4 magnetic variability catalogue, rotation periods, activity cycles and flares]]
- [[The Jao gap and a gradual change in M dwarf magnetic activity at the fully convective boundary]]
- [[Calcium and CaII H+K]]
- [[Gaia_DR4_MOC]]
