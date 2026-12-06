---
layout: "default"
title: "Cosmic star formation history"
---
the **cosmic star formation history** (Madau-Dickinson plot) tracks the comoving volume-integrated star formation rate density $\rho_{\rm SFR}(z)$ [$M_\odot\,\text{yr}^{-1}\,\text{Mpc}^{-3}$] across cosmic time, rising by a factor of $\sim 10$ from $z = 0$ to a peak at cosmic noon ($z \sim 2$) and declining toward higher redshift.

## definition

Wikipedia ([Star formation](https://en.wikipedia.org/wiki/Star_formation)): the cosmic star formation rate density measures the total mass of stars formed per unit time per unit comoving volume as a function of redshift, obtained by integrating galaxy luminosity functions converted via multi-wavelength SFR tracers.

the professor (Pablo Perez-Gonzalez, Lecture 1A `lecture1A_statprop.pdf` and Lecture 1B `lecture1B_SFG.pdf`; course notes Section 10, pp. 10.1-10.36):
$$\rho_{\rm SFR}(z) = \int \left(\frac{\mathrm{SFR}}{L}\right) L\,\Phi(L, z)\,dL$$
combining UV luminosity functions (tracing unobscured young OB stars, e.g. Bouwens et al. 2010 at $z = 4-8$) with IR luminosity functions (tracing dust-reprocessed starlight, e.g. Perez-Gonzalez et al. 2005 with Spitzer 24 $\mu$m).

## the Madau-Dickinson parametrisation and stellar mass integral

Madau & Dickinson (2014) fit the combined UV + IR compilation from $z = 0$ to $z \sim 8$ as
$$\psi(z) = 0.015\,\frac{(1+z)^{2.7}}{1 + [(1+z)/2.9]^{5.6}}\ M_\odot\,\text{yr}^{-1}\,\text{Mpc}^{-3}$$
checks: at $z = 0$, $\psi(0) \approx 0.015$; at $z = 1.9$ (peak), $\psi(1.9) \approx 0.13$ (about $9-10$ times higher, my check). Half of all stars in the universe today formed around cosmic noon ($1 \lesssim z \lesssim 3$), dominated by dust-obscured LIRGs and ULIRGs.

integrating $\rho_{\rm SFR}(z)$ over cosmic time, corrected for the stellar mass fraction $R$ returned to the ISM by winds and supernovae ($R \approx 0.27$ for Salpeter, $R \approx 0.41$ for Chabrier), must reproduce the independently measured cosmic stellar mass density $\rho_\ast(z)$ (Perez-Gonzalez et al. 2008):
$$\rho_{\rm SFR}(z) = \frac{1}{1 - R}\,\frac{d\rho_*(t)}{dt}$$

## three regimes

- **$z > 3$ (early buildup):** rapid rise in $\rho_{\rm SFR}$ as halos assemble; anchored by Lyman-break UV luminosity functions (Bouwens et al.), with JWST now finding more UV-bright star formation at $z > 10$ than pre-JWST extrapolations predicted.
- **$z \sim 1-3$ (cosmic noon):** peak at $z \approx 2$, driven by high cold-gas fractions and intense obscured star formation.
- **$z < 1$ (secular decline):** $\rho_{\rm SFR}$ drops by an order of magnitude due to gas depletion, declining halo accretion rates, and mass/environmental quenching.

## what the professor stresses

- why both UV and IR tracers are required: at $z \sim 1-2$, $\sim 80\%$ of star formation is dust-obscured and invisible in rest-frame UV alone (Perez-Gonzalez et al. 2005).
- the consistency check between the time integral of $\rho_{\rm SFR}(z)$ and the observed stellar mass density $\rho_\ast(z)$, and how the choice of IMF shifts all SFRs and masses together.
- how $\rho_{\rm SFR}(z)$ is built directly from Schechter luminosity function integrals (see [[Integrals of the Schechter function]]).

## likely oral questions

- *why does the cosmic SFR density peak at $z \sim 2$ and decline toward $z = 0$?* before $z \sim 2$ dark-matter halos are still assembling and growing; after $z \sim 2$ cold gas supply drops as cosmic expansion lowers accretion rates and AGN/SN feedback plus virial shock heating quench massive galaxies.
- *how does the IMF affect the Madau-Dickinson curve?* changing from Salpeter to Chabrier/Kroupa shifts the entire $\psi(z)$ curve down by a factor of $\sim 1.6-1.7$ because low-mass stars contribute mass without adding UV/IR light.

## where it goes wrong

- forgetting dust attenuation corrections when comparing UV-only and IR-derived SFR densities at $z = 1-3$.
- comparing $\int \rho_{\rm SFR}\,dt$ directly to $\rho_\ast$ without the $(1 - R)$ stellar return fraction.

## sources

- Pablo Perez-Gonzalez slides, Lecture 1A (`lecture1A_statprop.pdf`) and Lecture 1B (`lecture1B_SFG.pdf`); course notes, Section 10
- Wikipedia, [Star formation](https://en.wikipedia.org/wiki/Star_formation)
- Madau & Dickinson 2014, ARA&A 52, 415, [arXiv:1403.0007](https://arxiv.org/abs/1403.0007)
- Perez-Gonzalez et al. 2005, ApJ 630, 82, [arXiv:astro-ph/0505101](https://arxiv.org/abs/astro-ph/0505101)
- Perez-Gonzalez et al. 2008, ApJ 675, 234, [arXiv:0709.1354](https://arxiv.org/abs/0709.1354)

## changes 2026-11-29

- enriched from Pablo Lectures 1A/1B and Section 10 notes, added Wikipedia definition, verified Madau & Dickinson 2014 and Perez-Gonzalez 2005/2008 arXiv IDs, checked return fraction $R$, what the professor stresses, and oral questions.

## see also

- [[Schechter function]]
- [[Integrals of the Schechter function]]
- [[Cosmic stellar mass density growth]]
- [[Galaxy main sequence of star formation]]
- [[High-redshift galaxy selection and Lyman break technique]]
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Star formation**. "Star formation is the process by which dense regions within molecular clouds in interstellar space—sometimes referred to as "stellar nurseries" or "star-forming regions"—collapse and form stars." ([Wikipedia](https://en.wikipedia.org/wiki/Star_formation))
- **Cosmic Star Formation History**. "Over the past two decades, an avalanche of data from multiwavelength imaging and spectroscopic surveys has revolutionized our view of galaxy formation and evolution." ([arXiv:1403.0007](https://arxiv.org/abs/1403.0007))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Chemical evolution of galaxies]]
- [[Cosmic dawn and high-redshift galaxies with JWST]]
- [[Cosmic look-back time]]
- [[Cosmic stellar mass density growth]]
- [[Galaxy main sequence of star formation]]
- [[High-redshift galaxy selection and Lyman break technique]]
- [[K-correction in optical vs sub-mm]]
- [[Protocluster detection techniques]]
- [[Observational_Cosmology_MOC]]
