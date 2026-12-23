---
layout: "default"
title: "Total Galactic extinction maps in Gaia DR4, TGE HEALPix A0 from distant tracers"
---
# Total Galactic extinction maps in Gaia DR4, TGE HEALPix A0 from distant tracers

The Total Galactic Extinction (**TGE**) module in Gaia DR4 Apsis constructs all-sky 2D maps of the total integrated Galactic dust column in terms of monochromatic extinction $A_0$ (at $542.9\ \mathrm{nm}$), rather than band extinction, so the map is independent of stellar spectral type.

TGE works downstream of GSP-Phot: it selects distant stellar tracers lying beyond the bulk of the Galactic dust layer and takes the median GSP-Phot $A_0$ of the tracers inside each HEALPix pixel. Maps are published at HEALPix levels 6 through 11 in `total_galactic_extinction_map`, along with an "optimum" adaptive-resolution level-9 map in `total_galactic_extinction_map_opt`.

Each pixel requires at least 3 valid tracers to report a value. At HEALPix level 6 (49 152 pixels total), only 4 pixels fail this cut, all located at $\lvert b\rvert < 1^\circ$. At finer resolutions, sky coverage drops rapidly as fewer pixels contain 3 tracers: 99.4% at level 8, 73% at level 9, 26.1% at level 10, and 7.9% at level 11. Above level 9, filled pixels are mostly restricted to the Galactic plane and the Magellanic Clouds.

![gdr4 doc11 tge maps](../../assets/images/gdr4_doc11_tge_maps.png)
*Fig. 16.20 of the DR4 documentation, p. 1157. TGE median $A_0$ maps from HEALPix levels 6 to 11. Grey regions lack the minimum of 3 tracers per pixel.*

Two known systematic limitations apply when using TGE maps:

1. **Zero-point offset**: TGE inherits GSP-Phot's systematic $+0.1\ \mathrm{mag}$ overestimation of $A_0$ relative to Planck dust maps.
2. **Inner Galactic plane**: do not use TGE at very low Galactic latitudes towards the inner Galaxy ($\lvert l\rvert < 90^\circ$), where high extinction prevents optical tracers from reaching behind the entire Galactic dust column.

## Source
- doc p. 1155 to p. 1159 (TGE method, HEALPix levels, Fig. 16.20, tracer cut and caveats)
- doc p. 1264 (sky coverage percentages at levels 8 to 11)

## See Also
- [[11_Astrophysical_Parameters_Apsis]]
- [[Monochromatic extinction A0 versus band extinctions AV and AG in Gaia DR4]]
- [[GSP-Phot, forward modelling of Gaia XP spectra, parallax and G magnitude through PARSEC isochrones]]
- [[Apsis, the fourteen modules that produce Gaia DR4 astrophysical parameters and the tables they fill]]
- [[Extinction law and Rv]]
- [[Gaia_DR4_MOC]]
