---
layout: "default"
title: "Linear vs nonlinear regime"
---
cosmological structure formation splits at $\lvert\delta\rvert \sim 1$ into the **linear regime** ($\lvert\delta\rvert \ll 1$, where Fourier modes evolve independently via $\Delta(k, z) = D(z)\Delta_0(k)$) and the **nonlinear regime** ($\delta \gtrsim 1$, where mode coupling, shell crossing, and virial collapse require spherical collapse or $N$-body simulations).

## definition

Wikipedia ([Structure formation](https://en.wikipedia.org/wiki/Structure_formation)): linear perturbation theory remains accurate while the dimensionless density contrast satisfies $\lvert\delta\rvert \ll 1$; once fluctuations approach unity, nonlinear gravitational collapse decouples overdense regions from the Hubble flow.

the professor (course notes, Section 8; Cassata Topic 3, slides 34-36): the dimensionless variance per logarithmic wavenumber interval is
$$\Delta^2(k, z) \equiv \frac{k^3 P(k, z)}{2\pi^2}$$
the **nonlinear scale** $k_{\rm nl}(z)$ is defined where $\Delta^2(k_{\rm nl}, z) \approx 1$. Today ($z = 0$), $k_{\rm nl} \approx 0.2\,h\,\text{Mpc}^{-1}$ (scales $\lesssim 8\,h^{-1}$ Mpc, where $\sigma_8 \approx 0.81$). At higher $z$, $D(z)$ is smaller, so $k_{\rm nl}(z)$ shifts to smaller scales (higher $k$), meaning more of the universe is still linear.

## comparison of regimes

| property | linear regime ($\lvert \delta \rvert \ll 1$) | nonlinear regime ($\delta \gtrsim 1$) |
|---|---|---|
| Fourier modes | evolve independently ($\Delta_k \propto D(z)$) | strong mode-mode coupling; $P(k)$ boosted above linear |
| symmetry | overdensities and underdensities symmetric | asymmetric: halos reach $\delta \sim 10^2-10^6$, voids bounded by $\delta \ge -1$ |
| statistics | Gaussian PDF fully described by $P(k)$ | non-Gaussian (skewed log-normal PDF, non-zero bispectrum) |
| tools | linear fluid / Boltzmann codes (CAMB, CLASS) | Zel'dovich approx., spherical collapse, Press-Schechter, $N$-body |
| cosmological scales ($z=0$) | $r \gtrsim 20-30$ Mpc (BAO, CMB) | $r \lesssim 10$ Mpc (clusters, galaxies, halos) |

## what the professor stresses

- the dimensionless power spectrum $\Delta^2(k) = k^3 P(k)/(2\pi^2)$ and Hamilton et al. (1991) mapping from linear to nonlinear $P(k)$ (Topic 3, slides 34-35).
- why $\delta$ cannot drop below $-1$ in voids ($\rho \ge 0$), forcing the density PDF to become strongly non-Gaussian once $\sigma \sim 1$.

## likely oral questions

- *why does linear theory work for the BAO peak ($r \sim 150$ Mpc) today but fail for galaxy clusters ($r \sim 2$ Mpc)?* at $150$ Mpc, $\sigma \ll 1$ ($\Delta^2 \ll 1$), so modes remain linear; at $2$ Mpc, $\sigma \gg 1$ and matter has already collapsed and virialised ($\Delta_{\rm vir} \approx 178$).

## where it goes wrong

- using linear $P(k)$ at $k > 0.2\,h\,\text{Mpc}^{-1}$ without nonlinear corrections (halofit / simulations).

## sources

- course notes, Section 8; Cassata Topic 3, slides 34-36
- Wikipedia, [Structure formation](https://en.wikipedia.org/wiki/Structure_formation)
- Hamilton et al. 1991, ApJL 374, L1; Smith et al. 2003 (Halofit), MNRAS 341, 1311, [arXiv:astro-ph/0207664](https://arxiv.org/abs/astro-ph/0207664)

## changes 2026-11-29

- enriched from Section 8 notes and Topic 3 slides, added $\Delta^2(k)$ threshold, regime comparison table, Wikipedia definition, verified Smith et al. 2003 arXiv ID, what the professor stresses, and oral questions.

## see also

- [[Cosmological evolution of perturbations in the cosmic fluid]]
- [[Spherical collapse]]
- [[Press-Schechter formalism]]
- [[N-body simulations]]
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Structure formation**. "In physical cosmology, structure formation describes the creation of galaxies, galaxy clusters, and larger structures via gravitational and hydrodynamic processes operating on cosmological inhomogeneities. The universe, as is now known from observations of the cosmic microwave background radiation, began in a hot, dense, nearly uniform state approximately 13.8 billion years ago." ([Wikipedia](https://en.wikipedia.org/wiki/Structure_formation))
- **Cosmological perturbations**. "We review the study of inhomogeneous perturbations about a homogeneous and isotropic background cosmology. We adopt a coordinate based approach, but give geometrical interpretations of metric perturbations in terms of the expansion, shear and curvature of constant-time hypersurfaces and the orthogonal timelike vector field." ([arXiv:0809.4944](https://arxiv.org/abs/0809.4944))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Cosmological evolution of perturbations in the cosmic fluid]]
- [[Growth factor D(z)]]
- [[Jeans analysis in expanding universe]]
- [[Press-Schechter formalism]]
- [[Spherical collapse]]
- [[Observational_Cosmology_MOC]]
