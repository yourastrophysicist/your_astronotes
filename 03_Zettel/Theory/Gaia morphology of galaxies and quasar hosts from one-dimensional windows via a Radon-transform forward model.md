---
layout: "default"
title: "Gaia morphology of galaxies and quasar hosts from one-dimensional windows via a Radon-transform forward model"
---
# Gaia morphology of galaxies and quasar hosts from one-dimensional windows via a Radon-transform forward model

Although Gaia was designed for point sources, its windows still record galaxies with steep central profiles (ellipticals and bulge- or AGN-dominated discs) and quasar host galaxies. For faint sources ($G > 16$), however, the Astrometric Field (AF) windows are binned across scan into 1D strips of $12\times 1$ samples ($707\ \mathrm{mas}$ AL by $2121\ \mathrm{mas}$ AC), while Sky Mapper (SM) windows are coarse 2D grids of $20\times 3$ samples ($4715\ \mathrm{mas}$ by $2121\ \mathrm{mas}$). Recovering a 2D surface brightness profile from many 1D projections at different scan angles is naturally formulated with the Radon transform.

Each 1D Gaia window at scan angle $\phi$ integrates the 2D sky intensity $f(x,y)$ along the across-scan direction, sampling the Radon transform:

$$\check f(\rho,\phi) = \int_{-\infty}^{\infty} f(\rho\cos\phi - s\sin\phi,\ \rho\sin\phi + s\cos\phi)\,ds$$

AF windows constrain the sharp central core while SM windows constrain the lower-resolution outer wings (with SM fluxes shifted to match AF). Because accurate reconstruction requires dense angular sampling, sources with fewer than 20 transits or AF angular coverage below 80% are discarded, leaving 5 792 589 galaxies (out of 6.6 million candidates) and 4 062 397 quasars (out of 4.6 million). Quasars are further filtered by requiring $\mathrm{flux(SM)} \ge 1.07 \times \mathrm{flux(AF)} + 10$ to drop point-like or too-faint targets, leaving 467 665 quasars for host fitting.

Rather than inverting the Radon transform directly, the DR4 pipeline uses forward modelling:

- **Galaxies** (`galaxy_candidates`): three models are fitted: free Sersic ($I(r) = I_{R_e}\exp\{-b_n[(r/R_e)^{1/n}-1]\}$ with $b_n = 1.9992n - 0.3271$), de Vaucouleurs ($n = 4$), and bulge ($n = 4$) plus exponential disc ($n = 1$).
- **Quasars** (`qso_candidates`): a central exponential with fixed scale length $r_d = 32.65\ \mathrm{mas}$ (matching the LSF, acting as a point source) plus a free Sersic host.

A 2D trial model is rendered on $58.933\ \mathrm{mas}$ pixels, Radon-transformed at the observed scan angles, binned into synthetic AF and SM windows, and compared via an L2 cost. A global random-resampling search (10 000 trials, keeping the best 30, fewer than 500 iterations) feeds a local Newton optimisation on the 9 individual AF windows plus SM (10 Radon spaces) at $14.733\ \mathrm{mas}$ pixel resolution.

Before using host parameters in `qso_candidates`, check `host_galaxy_detected` and `host_galaxy_flag` (0 = reliable, 1 = probably reliable with a neighbour within $2.3''$; 2, 3 or 4 mean no usable host). Similarly, trust `galaxy_candidates` models only when `flags_sersic`, `flags_de_vaucouleurs` or `flags_combined` is 0 or 1.

## Source
- doc p. 882 to p. 891 (input lists, window geometry, Sersic models, Radon forward model and quality flags)

## See Also
- [[09_Extragalactic_Surface_Brightness_and_Quasar_Environment]]
- [[Gaia GravLens search for multiply imaged quasars, DBSCAN components and BP-RP spectral similarity]]
- [[Sersic profile]]
- [[Gaia_DR4_MOC]]
