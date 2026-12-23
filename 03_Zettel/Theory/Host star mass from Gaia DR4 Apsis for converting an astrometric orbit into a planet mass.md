---
layout: "default"
title: "Host star mass from Gaia DR4 Apsis for converting an astrometric orbit into a planet mass"
---
# Host star mass from Gaia DR4 Apsis for converting an astrometric orbit into a planet mass

An astrometric orbit from Gaia measures the angular semi-major axis $\alpha_0$ of the host star's reflex wobble around the system barycentre, the orbital period $P$, and the parallax $\varpi$. In the small-mass-ratio limit ($M_p \ll M_\ast$), Kepler's third law links the observable astrometric signature to the planet mass $M_p$ through the host star mass $M_\ast$:

$$\alpha_0 = \frac{M_p}{M_*}\, a\, \varpi \quad\Longrightarrow\quad M_p \propto \alpha_0\, \varpi^{-1}\, P^{-2/3}\, M_*^{2/3}$$

Because $M_p$ scales as $M_\ast^{2/3}$, any systematic bias or uncertainty in the host star mass propagates directly into the inferred planet mass (a 6% error in $M_\ast$ produces a 4% error in $M_p$).

Gaia DR4 Apsis provides three main routes to a host star mass, each with clear trade-offs:

1. **FLAME from RVS (`mass_flame_spec` in `ap_rvs`, 29.5 million stars)**: best choice for bright FGK hosts with high-S/N RVS spectra. Uses calibrated GSP-Spec $T_\mathrm{eff}$, $\log g$, $[\mathrm{M/H}]$, parallax and `ag_gspphot` with BaSTI evolution models. Agrees with asteroseismology to just under $+5\%$ (MAD 8%).
2. **FLAME from XP (`mass_flame` in `ap_xp`, 527.5 million stars)**: covers stars down to $G = 19$ using GSP-Phot inputs and BaSTI models. Agrees with asteroseismology to 4% median offset (MAD 5%) on the main sequence and subgiant branch.
3. **GSP-Phot initial mass (in `ap_xp`, nearly 1 billion stars)**: new in DR4, derived directly from PARSEC-1.2S isochrones alongside XP spectra, parallax and $G$. Formal confidence intervals are systematically too small, and for cool dwarfs ($T_\mathrm{eff} < 4000\ \mathrm{K}$, $\log g > 3.75$) the tight mass-radius relation is the built-in PARSEC model relation rather than an independent measurement.

![gdr4 doc11 mass radius cool dwarfs](../../assets/images/gdr4_doc11_mass_radius_cool_dwarfs.png)
*Fig. 16.39 of the DR4 documentation, p. 1190. Mass-radius relation for 12 645 cool dwarfs ($T_\mathrm{eff} < 4000\ \mathrm{K}$, $\log g > 3.75$). The tightness reflects the underlying PARSEC model rather than an independent radius measurement.*

Four checks before adopting an Apsis host mass for an exoplanet orbit:

- **Single-star assumption**: all Apsis modules assume a single star. If the "planet" candidate is actually a luminous unresolved binary, the extra flux makes the star appear brighter and biases $M_\ast$ upward.
- **Evolutionary phase**: BaSTI models in FLAME stop at the RGB tip; red clump and pre-main-sequence stars can receive overestimated masses and near-zero ages.
- **Low-mass hosts ($< 0.5\ M_\odot$)**: check `flags_flame` (`C = 2`); ages are unusable for M dwarfs, and model-dependent mass systematics between PARSEC and BaSTI should be checked.
- **Homogeneity**: do not mix uncalibrated GSP-Spec values from `gaia_source` with `ap_xp`; query `ap_xp` or `ap_rvs` directly and inspect `ap_origin`.

## Source
- doc p. 1096, p. 1190 (GSP-Phot initial mass and Fig. 16.39 cool-dwarf mass-radius relation)
- doc p. 1105 to p. 1111, p. 1195, p. 1219 to p. 1221 (FLAME flavours, caveats and asteroseismic mass accuracy)

## See Also
- [[11_Astrophysical_Parameters_Apsis]]
- [[FLAME masses, radii and ages in Gaia DR4, luminosity from a bolometric correction then BaSTI evolution models]]
- [[GSP-Phot, forward modelling of Gaia XP spectra, parallax and G magnitude through PARSEC isochrones]]
- [[GSP-Spec, RVS stellar parameters and abundances with MATISSE-GAUGUIN and the GS, MQ and HQ quality samples]]
- [[What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging]]
- [[Astrometric exoplanet detection and Gaia astrometry]]
- [[Unresolved binary flux contamination and Gaia RUWE]]
- [[Gaia_DR4_MOC]]
