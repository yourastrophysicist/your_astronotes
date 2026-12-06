---
layout: "default"
title: "N-body simulations"
---
cosmological **$N$-body simulations** evolve billions of collisionless dark-matter particles (and, in hydrodynamic runs, baryonic gas, stars, and black holes) in an expanding periodic box to compute full nonlinear structure formation where analytical perturbation theory breaks down.

## definition

Wikipedia ([N-body simulation](https://en.wikipedia.org/wiki/N-body_simulation)): an N-body simulation is a simulation of a dynamical system of particles, usually under the influence of physical forces such as gravity, widely used in cosmology to study the formation of large-scale structure.

the professor (course notes, Section 8; Cassata Topic 3, slides 23, 36-54): starting from Gaussian initial conditions drawn from the linear matter power spectrum $P(k)$ at $z_{\rm init} \sim 50-100$ (using the Zel'dovich approximation), $N$-body codes solve the Poisson equation on a periodic comoving grid plus tree forces (TreePM) to track halo assembly down to $z = 0$.

## key results from cosmological simulations

- **the cosmic web:** matter collapses anisotropically into sheets (Zel'dovich pancakes), filaments, and dense virialised nodes (halos) surrounding vast underdense voids.
- **universal NFW halo profile (Navarro, Frenk & White 1997):** dark-matter halos across all masses follow
  $$\rho(r) = \frac{\rho_s}{(r/r_s)(1 + r/r_s)^2}$$
  with inner slope $\rho \propto r^{-1}$ and outer slope $\rho \propto r^{-3}$.
- **calibrated halo mass functions:** simulations (Millennium, Bolshoi) calibrate precision fits (Tinker et al. 2008) improving on Press-Schechter and Sheth-Tormen.
- **hydrodynamic simulations (IllustrisTNG, EAGLE, SIMBA, FIRE):** add radiative gas cooling, star formation, supernova winds, and AGN feedback (quasar + radio mode) to reproduce the galaxy colour bimodality, stellar mass function, and WHIM baryon budget.

## what the professor stresses

- why $N$-body simulations rule out Hot Dark Matter (too smooth at high $z$, Topic 3 slide 23) and confirm hierarchical bottom-up CDM assembly.
- the role of sub-grid baryonic physics (SN and AGN feedback) in bridging dark-matter halos to observed galaxies.

## likely oral questions

- *how are initial conditions set in a cosmological $N$-body simulation?* at $z \sim 50-100$ (still linear), particles are displaced from a uniform grid using the Zel'dovich approximation with amplitudes drawn from the linear power spectrum $P(k)$ computed by a Boltzmann code (CAMB/CLASS).
- *what is the main limitation of dark-matter-only simulations?* they ignore baryonic cooling, star formation, and SN/AGN feedback, which reshape inner halo profiles (cusp-core problem) and suppress galaxy formation at low and high halo masses.

## where it goes wrong

- forgetting gravitational softening $\epsilon$: without softening at small separations, close two-body encounters cause artificial numerical heating.

## sources

- course notes, Section 8; Cassata Topic 3, slides 23, 36-54
- Wikipedia, [N-body simulation](https://en.wikipedia.org/wiki/N-body_simulation)
- Springel et al. 2005 (Millennium), Nature 435, 629, [arXiv:astro-ph/0504097](https://arxiv.org/abs/astro-ph/0504097)
- Navarro, Frenk & White 1997, ApJ 490, 493, [arXiv:astro-ph/9611107](https://arxiv.org/abs/astro-ph/9611107)

## changes 2026-11-29

- enriched from Section 8 notes and Topic 3 slides, added NFW profile, cosmic web, hydrodynamic feedback suites, Wikipedia definition, verified Millennium 2005 and NFW 1997 arXiv IDs, what the professor stresses, and oral questions.

## see also

- [[Linear vs nonlinear regime]]
- [[Spherical collapse]]
- [[Press-Schechter formalism]]
- [[Stellar-to-halo mass ratio]]
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![N-body simulation|500](https://commons.wikimedia.org/wiki/Special:FilePath/Galaxy_cluster_sim.png?width=600)
*Lead figure of the Wikipedia article N-body simulation* ([Commons file page](https://commons.wikimedia.org/wiki/File:Galaxy_cluster_sim.png), Michael L. Umbricht, CC BY-SA 4.0, as used on the Wikipedia article [N-body simulation](https://en.wikipedia.org/wiki/N-body_simulation))

- **N-body simulation**. "In physics and astronomy, an n-body simulation is a simulation of a dynamical system of particles, usually under the influence of physical forces, such as gravity (see n-body problem for other applications)." ([Wikipedia](https://en.wikipedia.org/wiki/N-body_simulation))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Cosmological evolution of perturbations in the cosmic fluid]]
- [[Spherical collapse]]
- [[Observational_Cosmology_MOC]]
