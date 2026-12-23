---
layout: "default"
title: "FLAME masses, radii and ages in Gaia DR4, luminosity from a bolometric correction then BaSTI evolution models"
---
# FLAME masses, radii and ages in Gaia DR4, luminosity from a bolometric correction then BaSTI evolution models

The Final Luminosity Mass Age Estimator (**FLAME**) derives physical stellar parameters from upstream atmospheric parameters, $G$ photometry, extinction and distance. It runs in two independent flavours: an XP-based version in `ap_xp` (527 470 860 sources, using GSP-Phot $T_\mathrm{eff}$, $\log g$, $[\mathrm{M/H}]$, `distance_gspphot` and `ag_gspphot`, cut at $G < 19$, $10^{-4} < L/L_\odot < 10^6$, $[\mathrm{M/H}] > -3.9$) and an RVS-based version in `ap_rvs` (29 485 468 sources, suffix `_spec`, using calibrated GSP-Spec parameters, `ag_gspphot` and the parallax).

FLAME splits the inference into two stages:

1. **Observational step (`algo1`)**: computes bolometric luminosity from the absolute $G$ magnitude and a model bolometric correction $BC_G$ (with $M_{\text{bol},\odot} = 4.74\ \mathrm{mag}$, Eq. 16.30):

$$L = 10^{0.4\left(M_{\text{bol},\odot} - [M_G + BC_G]\right)}$$

The radius (`radius_flame`) follows from Stefan-Boltzmann ($L = 4\pi R^2 \sigma T_\mathrm{eff}^4$), and the gravitational redshift (`gravredshift_flame`) from $RV_{GR} = GM/(Rc) = gR/c$ (Eq. 16.31).
2. **Evolutionary step (`algo2`)**: fits `mass_flame`, `age_flame`, `evolstage_flame` and model metallicity via Bayesian MCMC against **BaSTI** stellar evolution models (covering $0.1\ M_\odot$ upward, with published DR4 masses spanning $0.13$ to $10\ M_\odot$, mostly $0.5$ to $1.5\ M_\odot$). Input uncertainties are inflated (for GSP-Spec inputs: $60\ \mathrm{K}$ in $T_\mathrm{eff}$, $0.1\ \mathrm{dex}$ in $\log g$ and $0.1\ \mathrm{dex}$ in $[\mathrm{M/H}]$).

![gdr4 doc11 flame mass age astero](../../assets/images/gdr4_doc11_flame_mass_age_astero.png)
*Fig. 16.48 of the DR4 documentation, p. 1195. FLAME `ap_xp` mass (a) and age (b) compared with asteroseismic values for main-sequence and subgiant stars, coloured by metallicity difference. Metallicity mismatches drive the main outliers.*

Against asteroseismology (Serenelli et al. 2017), FLAME masses agree closely: median offset 4% (MAD 5%) for `ap_xp` and just under +5% (MAD 8%) for `ap_rvs`, with `ap_xp` ages accurate to $0.1 \pm 0.7\ \mathrm{Gyr}$. Against asteroseismic giants, radii agree to $-3\%$ (MAD 2%) for `ap_xp` and $-1\%$ (MAD 4%) for `ap_rvs`.

Key caveats in `flags_flame` (`ABCD`, where non-zero does not automatically mean bad): `C = 2` flags stars below $0.5\ M_\odot$ whose ages are unusable because low-mass stars barely evolve over a Hubble time; BaSTI grids cover only the main sequence to the tip of the RGB, so red clump and pre-main-sequence stars pile up near 0 Gyr with overestimated masses; and no binary or cluster constraints are included.

## Source
- doc p. 1105 to p. 1111 (algo1 Eqs. 16.30 to 16.31, algo2 BaSTI MCMC, Table 16.15 flavours and caveats)
- doc p. 1192 to p. 1195, p. 1218 to p. 1221 (source counts and asteroseismic validation)

## See Also
- [[11_Astrophysical_Parameters_Apsis]]
- [[Host star mass from Gaia DR4 Apsis for converting an astrometric orbit into a planet mass]]
- [[GSP-Phot, forward modelling of Gaia XP spectra, parallax and G magnitude through PARSEC isochrones]]
- [[GSP-Spec, RVS stellar parameters and abundances with MATISSE-GAUGUIN and the GS, MQ and HQ quality samples]]
- [[Bolometric correction and effective temperature]]
- [[Isochrones and isochrone fitting]]
- [[Asteroseismology for stellar mass, radius and age, and why the planet age equals the star age]]
- [[Gaia_DR4_MOC]]
