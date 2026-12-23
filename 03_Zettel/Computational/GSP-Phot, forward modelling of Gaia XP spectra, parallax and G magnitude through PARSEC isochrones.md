---
layout: "default"
title: "GSP-Phot, forward modelling of Gaia XP spectra, parallax and G magnitude through PARSEC isochrones"
---
# GSP-Phot, forward modelling of Gaia XP spectra, parallax and G magnitude through PARSEC isochrones

The General Stellar Parametrizer from Photometry (**GSP-Phot**) infers $T_\mathrm{eff}$, $\log g$, $[\mathrm{M/H}]$, $[\mathrm{Fe/H}]$, $A_0$, distance, radius, initial mass and age for every Gaia DR4 source with $G < 20$ and a parallax, assuming a single star. Unlike supervised machine-learning pipelines, GSP-Phot uses no training set: it is a Bayesian forward model pairing **PARSEC-1.2S Colibri S37** isochrones with synthetic spectral libraries (MARCS, A and OB).

In the forward model, age, evolutionary state and $[\mathrm{M/H}]$ map through the isochrones to $M$, $R$, $T_\mathrm{eff}$, $\log g$ and $M_G$. Then $T_\mathrm{eff}$, $\log g$, $[\mathrm{Fe/H}]$ and $A_0$ feed the spectral grid and the BP/RP instrument model (averaged over 1000 MCMC instrument samples) to predict an XP spectrum on an **absolute** flux scale. Because the spectral amplitude scales as

$$a = (R/d)^2$$

the radius from the isochrone and the absolute XP flux jointly constrain distance alongside the parallax. The objective combines XP spectra, parallax and $G$ magnitude:

$$\chi^2 = H_\delta(\chi^2_{BP}) + H_\delta(\chi^2_{RP}) + \chi^2_\varpi + \chi^2_G,\qquad \chi^2_\varpi = \left(\frac{\varpi - 1/d}{\sigma_\varpi}\right)^2,\qquad \chi^2_G = \left(\frac{G - M_G - A_G - 5\log_{10} d + 5}{\sigma_G}\right)^2$$

New in DR4, the Huber loss $H_\delta$ ($\delta = 5$) down-weights XP spectral residuals relative to parallax and $G$. Priors are a Gaussian in $[\mathrm{M/H}]$ (mean $-0.5$, $\sigma = 0.3$), a HEALPix distance prior from the EDR3 mock catalogue, and an exponential prior on $A_0$. Optimisation uses differential evolution followed by EMCEE (700 MCMC samples, 100 thinned samples published in `mcmc_samples_gspphot`). The best library is chosen by highest mean log-posterior after disqualification cuts (e.g. $A_0 > 9.95\ \mathrm{mag}$).

DR4 processed 1 082 339 439 sources ($G < 20$, compared with 471 million at $G < 19$ in DR3), yielding best-library solutions in `ap_xp` and `ap_xp_supp` for 998 981 564 sources (92.3%; MARCS best for 91.78%). DR4 newly publishes separate $[\mathrm{Fe/H}]$ and $[\mathrm{M/H}]$ via $[\mathrm{M/H}] = [\mathrm{Fe/H}] + \log_{10}(0.638\cdot 10^{[\alpha/\mathrm{Fe}]} + 0.362)$, stellar mass, $A_V$, $E(B-V)$, and `logpost_spread_gspphot` (typically 10 to 20; much larger values warn of poor convergence).

![gdr4 doc11 gspphot apogee](../../assets/images/gdr4_doc11_gspphot_apogee.png)
*Fig. 16.31 of the DR4 documentation, p. 1186. GSP-Phot minus APOGEE DR17 residuals for $T_\mathrm{eff}$, $\log g$ and $[\mathrm{Fe/H}]$, with median absolute differences of 103.9 K, 0.029 dex and 0.168 dex.*

Validation shows $T_\mathrm{eff}$ is systematically offset by about $+100\ \mathrm{K}$ (reliable to $< 10\%$ down to $G \sim 18$), $A_0$ is overestimated by about $0.1\ \mathrm{mag}$ relative to Planck, $\log g$ is reliable to $0.2\ \mathrm{dex}$ down to $G \sim 16$, and metallicities are usable to $0.25\ \mathrm{dex}$ for cool stars down to $G \sim 16$. Formal confidence intervals remain systematically too small, LMC/SMC distances are often biased to foreground dwarfs, and quasars or galaxies are forced onto stellar solutions.

## Source
- doc p. 1090 to p. 1097 (forward model, Huber loss, priors, scope and DR4 additions)
- doc p. 1182 to p. 1191 (best-library counts and validation, Fig. 16.31)

## See Also
- [[11_Astrophysical_Parameters_Apsis]]
- [[Apsis, the fourteen modules that produce Gaia DR4 astrophysical parameters and the tables they fill]]
- [[FLAME masses, radii and ages in Gaia DR4, luminosity from a bolometric correction then BaSTI evolution models]]
- [[Monochromatic extinction A0 versus band extinctions AV and AG in Gaia DR4]]
- [[Isochrones and isochrone fitting]]
- [[Gaia_DR4_MOC]]
