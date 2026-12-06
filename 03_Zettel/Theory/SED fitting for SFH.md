---
layout: "default"
title: "SED fitting for SFH"
---
# SED fitting for SFH

up: [[Pablo_03_Star_formation_in_galaxies]]

## the idea

beyond the Local Group we cannot resolve individual stars (see [[SFH from resolved CMDs]]). the only accessible observable is the integrated SED. the goal of SED fitting is:

**given multi-band photometry of a galaxy, recover $\psi(t)$, $Z(t)$, $A_V$, $M_\ast$, and $z$.**

this is the workhorse of modern extragalactic work from $z = 0$ to $z = 15$. every mass function, SFR density, or main-sequence paper uses it.

## the ingredients

the forward model:

$$F_\lambda^{\text{obs}}(\lambda) = \int_0^{t_0} \psi(t_0 - \tau)\, S_\lambda^{\text{SSP}}(\tau, Z)\, d\tau\, \times\, e^{-\tau_\lambda(A_V)}\, \times\, [\text{IGM attenuation, redshift}]$$

inputs:
- **SSP library**: SED of a single-age, single-metallicity population as a function of age. from Bruzual & Charlot 2003, FSPS, Maraston 2005, or Starburst99
- **IMF**: typically Chabrier or Kroupa
- **SFH parametrization**: delta, tau-model, delayed-tau, non-parametric (see [[Star formation history parametrizations]])
- **attenuation curve**: Calzetti, Cardelli, Charlot-Fall, or free (see [[Dust attenuation and extinction curves]])
- **nebular emission** (continuum + lines) for young populations
- **dust re-emission** (MIR/FIR templates) if IR data included
- **IGM absorption** at $\lambda < 1216$ Å for $z > 2$

## the Pablo examples

- **Papovich, Dickinson, Ferguson 2001** show NIC IDs 503 and 814 at $z \sim 2$ to $3$ with four or more equally good SFH fits: $t = 10$ Myr + high $A_V$, or $t = 500$ Myr + low $A_V$. the ages span factors of $10$+ because the UV-to-NIR photometry alone does not break the age-dust-metallicity degeneracy
- **Pérez-González 2008 "Rainbow"** multiwavelength SED fitting from UV to FIR constrains SFH more tightly by adding Spitzer MIPS and Herschel SED shape

moral: without FIR data, SFH parameters are weakly constrained. *adding* IR breaks the degeneracy because the IR gives a direct handle on the total UV absorbed.

## modern codes

- **MAGPHYS** (da Cunha 2008): energy-balance between UV/optical absorbed and FIR emitted
- **CIGALE**: grid-based, including AGN templates
- **Prospector** (Leja): MCMC, non-parametric SFH, full Bayesian
- **BAGPIPES** (Carnall): MCMC, flexible SFH, fast
- **Rainbow** (Pérez-González): CANDELS / COSMOS workhorse

## what you actually extract reliably

in order of reliability:
1. redshift (photometric, good to $\sigma_z/(1+z) \sim 0.01$ with good filters)
2. stellar mass ($\pm 0.1$ to $0.2$ dex)
3. current SFR ($\pm 0.3$ dex)
4. $A_V$
5. mass-weighted age
6. SFH shape parameters ($\tau$, burst fraction): noisy

## known biases

- **outshining**: a small recent burst dominates UV/optical flux, hiding the older population. biases $M_\ast$ low by factor $\sim 1.5$ to $2$. solved by adding NIR data sensitive to old stars
- **AGN**: contaminates UV/MIR. missing an AGN component biases SFR high
- **metallicity priors**: most codes fix or weakly constrain $Z$. if $Z$ is wrong, $M_\ast$ shifts

## where it goes wrong

- the recovered history is limited by outshining. old populations hide under young light.

## connections

- models used: [[Stellar population synthesis]]
- parametric forms: [[Star formation history parametrizations]]
- resolved alternative: [[SFH from resolved CMDs]]
- extinction: [[Dust attenuation and extinction curves]]
- FIR input: [[IR SFR tracer]]
- stellar mass: [[Stellar mass function]]

## key references

- Walcher et al. 2011 (SED-fitting review)
- Conroy 2013 ARAA
- Pacifici et al. 2023 ApJ (non-parametric SFH benchmarking)
- da Cunha, Charlot, Elbaz 2008 MNRAS 388, 1595 (MAGPHYS)



<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Spectral energy distribution**. "A spectral energy distribution (SED) is a plot of energy versus frequency or wavelength of electromagnetic or mechanical radiation, most commonly light (not to be confused with a 'spectrum' of flux density vs frequency or wavelength). It is used in many branches of astronomy to characterize astronomical sources." ([Wikipedia](https://en.wikipedia.org/wiki/Spectral_energy_distribution))
- **Modeling the Panchromatic Spectral Energy Distributions of Galaxies**. "The spectral energy distributions (SEDs) of galaxies are shaped by nearly every physical property of the system, including the star formation history, metal content, abundance pattern, dust mass, grain size distribution, star-dust geometry, and interstellar radiation field. The principal goal of stellar population synthesis (SPS) is to extract these variables from observed SEDs." ([arXiv:1301.7095](https://arxiv.org/abs/1301.7095))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->

## Linked References

- [[Chemical evolution of galaxies]]
- [[Post-starburst galaxies]]
- [[SFH from resolved CMDs]]
- [[Star formation history parametrizations]]
- [[Observational_Cosmology_MOC]]


