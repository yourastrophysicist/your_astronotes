---
layout: "default"
title: "FLAME masses, radii and ages in Gaia DR4 and their validation"
---
# FLAME masses, radii and ages in Gaia DR4 and their validation

The Final Luminosity Age Mass Estimator (FLAME) is the Apsis module that derives stellar luminosities, radii, gravitational redshifts, masses, ages and evolutionary stages for ~500 million stars from GSP-Phot inputs (columns `*_flame` in `ap_xp`) and ~30 million stars from GSP-Spec inputs (`*_flame_spec` in `ap_rvs`). FLAME splits the task into two stages: an analytical module (ALGO1) that computes $L$, $R$ and $V_\mathrm{GR}$ from $G$, distance, $A_G$ (always from GSP-Phot) and a G-band bolometric correction via:
$$M_\mathrm{bol} = G - 5\log_{10} d + 5 - A_G + BC, \qquad \frac{R}{R_\odot} = \frac{(L_\star/L_\odot)^{1/2}}{(T_\mathrm{eff}/T_{\mathrm{eff},\odot})^2},$$
and a Bayesian model-inference module (ALGO2) running SPInS (MCMC with Salpeter IMF prior and flat age prior on $[0, 13.8]$ Ga) over 16.6 million BaSTI evolutionary tracks ($0.1$-$10\,M_\odot$, ZAMS to RGB tip).

Compared to DR3, DR4 replaces Levenberg-Marquardt with Bayesian MCMC, drops the narrow solar-metallicity prior, applies a $+0.0976$ dex scale alignment from MARCS to BaSTI plus quadratic $[\alpha/\mathrm{Fe}]$ rescaling, inflates input atmospheric errors (60 K, 0.1 dex, 0.1 dex in quadrature for GSP-Spec; $T = 50$ K correlation-preserving stretch on GSP-Phot MCMC chains), and publishes the model observables (`teff_flame_model*`, `logg_flame_model*`, `mh_flame_model*`, `lum_flame_model*`).

Validation shows that FLAME masses are accurate to within 5% when inputs are good (typical DR4 mass precision peaks at 2-6%, radius down to 1-2%). Against Kepler asteroseismology (Serenelli+17 and APOKASC), FLAME matches seismic masses to $< +0.01\%$ (MAD 3%) on dwarfs/subgiants and $+2\%$ (MAD 7%) on giants when given the same atmospheric inputs, whereas using mismatched inputs creates a $-7\%$ mass trend on the RGB because giant tracks are tightly packed. Against StarHorse (pre-operational DR4), mass offset is $+3\%$ (MAD 5%) and age offset $-0.16$ Ga (MAD 0.75 Ga). In wide binaries ($0.8$-$1.5\,M_\odot$), 87-89% of pairs agree in age within $3\sigma$, showing published age uncertainties remain mildly underestimated. Main-sequence age precisions are ~20% at $1.2$-$1.3\,M_\odot$, 20-40% for solar-like stars, and $>50\%$ (clustering near 70%) below $0.8\,M_\odot$ because low-mass stars evolve too slowly. Because BaSTI stops at the RGB tip and assumes single stars, red-clump stars and unresolved binaries yield biased parameters.

![gdr4 p238 age uncertainty](../../assets/images/gdr4_p238_age_uncertainty.png)
*Fig. 12 of DPACP-238, p. 13. Relative (top) and absolute (bottom) FLAME main-sequence age uncertainties across four FGK mass bins.*

## Source
- DPACP-238, pp. 2-5, 7-9, 12-14
- DPACP-245, p. 14

## See Also
- [[DPACP-238_Masses_and_Ages_FLAME]]
- [[DPACP-245_Astrophysical_Parameters_Validation]]
- [[Gaia DR4 astrophysical parameter tables, where to find host star Teff, logg, metallicity, mass and radius]]
- [[Dynamical masses from Gaia DR4 binaries and the empirical mass to absolute G magnitude relation]]
- [[Asteroseismology for stellar mass, radius and age, and why the planet age equals the star age]]
- [[11_Astrophysical_Parameters_Apsis]]
- [[Gaia_DR4_MOC]]
