---
layout: "default"
title: "Growth factor D(z)"
---
the **linear growth factor** $D(z)$ describes how the amplitude of a linear matter density perturbation scales with cosmic time, $\Delta(\vec x, z) = D(z)\,\Delta(\vec x, z = 0)$, normalised to $D(0) = 1$.

## definition

Wikipedia ([Structure formation](https://en.wikipedia.org/wiki/Structure_formation)): in linear perturbation theory, density fluctuations in pressureless matter grow at a rate independent of spatial scale, governed by a single time-dependent growth factor $D(a)$.

the professor (course notes, Section 3, Section 3.4, pp. 3.18-3.22, eq. 3.47; Cassata slides, Topic 1, slides 36-48): in the matter-dominated era for any $\Omega_m$ and $\Omega_\Lambda$, the pressureless perturbation equation is
$$\frac{d^2\Delta}{dt^2} + 2\left(\frac{\dot a}{a}\right)\frac{d\Delta}{dt} = \frac{3\Omega_m H_0^2}{2}a^{-3}\Delta \quad (3.47)$$

## three cosmological regimes

1. **radiation-dominated era ($z \gtrsim 3400$):** Hubble expansion is driven by radiation, so $4\pi G\bar\rho_m \ll H^2$. Sub-horizon CDM perturbations stall logarithmically, $D(a) \propto \ln a$ (exact Meszaros solution $D(y) = 1 + \frac{3}{2}y$, $y = a/a_{\rm eq}$).
2. **matter-dominated era ($z \gg \Omega_m^{-1} - 1$):** in Einstein-de Sitter ($\Omega_m = 1$, $a \propto t^{2/3}$, $H = \frac{2}{3t}$), trying $\Delta \propto t^p$ gives $p(p-1) + \frac{4}{3}p - \frac{2}{3} = 0$, yielding the growing mode $D_+(t) \propto t^{2/3} \propto a$ and decaying mode $D_-(t) \propto t^{-1} \propto a^{-3/2}$.
3. **open or $\Lambda$-dominated era ($z \lesssim 1$):** once curvature ($\Omega_m < 1$, $\Omega_\Lambda = 0$, below $1 + z \approx \Omega_m^{-1}$) or dark energy ($\Omega_\Lambda > 0$, below $z \approx 0.5$) dominates $H(z)$, the source term $\propto a^{-3}$ falls behind Hubble drag and growth freezes toward a constant.

for a flat universe with matter and $\Lambda$, Heath's exact integral solution is
$$D(a) \propto H(a)\int_0^a \frac{da'}{[a' H(a')]^3}$$

![obscos_notes_s3_p154.png](../../assets/images/obscos_notes_s3_p154.png)
*Linear perturbation growth $\log \Delta(a)$ against $\log a$ for flat models ($\Omega_0 + \Omega_\Lambda = 1$) with $\Omega_0 = 1, 0.3, 0.1$; flat $\Lambda$ universes grow substantially more than open universes of the same $\Omega_m$ (factor 575 vs 180 for $\Omega_m = 0.1$) because dark energy enters later than curvature (course notes, Section 3, Fig. 3.2, p. 3.21).*

![linder_growth_history.png](../../assets/images/linder_growth_history.png)
*Normalised linear growth $g(a) = D(a)/a$ for $\Lambda$CDM, a braneworld model, and a matched $(w_0, w_a)$ dark-energy model (Linder 2005, arXiv:astro-ph/0507263).*

## growth rate $f(z)$ and redshift-space distortions

the logarithmic **growth rate** is
$$f(z) \equiv \frac{d\ln D}{d\ln a} \approx \Omega_m(z)^\gamma$$
with $\gamma \approx 0.55$ in general relativity ($\Lambda$CDM; Peebles 1980 used $\Omega_m^{0.6}$). At $z = 0$ with Planck $\Omega_m = 0.315$, $f_0 = 0.315^{0.55} \approx 0.53$ (my check). Spectroscopic galaxy surveys (BOSS, eBOSS, DESI, Euclid) measure the combination $f(z)\sigma_8(z)$ via [[Redshift-space distortions]], testing both dark energy and modified gravity.

## what the professor stresses

- the contrast between open ($\Omega_\Lambda = 0$, Fig. 3.1, p. 3.18) and flat $\Lambda$ models ($\Omega_m + \Omega_\Lambda = 1$, Fig. 3.2, p. 3.21): flat $\Lambda$ stays Einstein-de Sitter-like down to $z \sim 0.5$, allowing much more structure growth for the same $\Omega_m$.
- the difference between $D(z)$ (amplitude) and $f(z) = d\ln D/d\ln a$ (rate, which enters peculiar velocities in Section 4).

## likely oral questions

- *why do perturbations grow more in a flat $\Lambda$CDM universe than in an open universe with the same $\Omega_m = 0.3$?* curvature scales as $(1+z)^2$ while $\Lambda$ is constant, so curvature takes over earlier (at $z \sim 2.3$) than $\Lambda$ (at $z \sim 0.3$), freezing growth much sooner in the open model.
- *what is $f(z)$ and how do we measure it?* $f = d\ln D/d\ln a \approx \Omega_m(z)^{0.55}$; measured through peculiar velocities and redshift-space distortions ($f\sigma_8$).

## where it goes wrong

- confusing $D(z)$ and $f(z)$: RSD measures $f\sigma_8$, not $D\sigma_8$.
- forgetting that $D(a) \propto a$ holds strictly only in Einstein-de Sitter ($\Omega_m = 1$).

## sources

- course notes, Section 3, Section 3.4, pp. 3.18-3.22, eq. (3.47), Figs. 3.1-3.2
- Cassata slides, `Evolution of density perturbations in the cosmic fluid.pdf`, slides 36-48
- Wikipedia, [Structure formation](https://en.wikipedia.org/wiki/Structure_formation)
- Linder 2005, Phys. Rev. D 72, 043529, [arXiv:astro-ph/0507263](https://arxiv.org/abs/astro-ph/0507263)
- Peebles 1980, *The Large-Scale Structure of the Universe*

## changes 2026-11-29

- removed four mislinked Enia lensing slides (`obscos_lesson1_p05/15/30/45`), embedded course-notes Fig. 3.2 (`obscos_notes_s3_p154.png`), added eq. (3.47), Wikipedia definition, verified Linder 2005 arXiv ID, what the professor stresses, and oral questions.

## see also

- [[Cosmological evolution of perturbations in the cosmic fluid]]
- [[Jeans analysis in expanding universe]]
- [[Peculiar velocities of galaxies and structures]]
- [[Redshift-space distortions]]
- [[Spherical collapse]]
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Structure formation**. "In physical cosmology, structure formation describes the creation of galaxies, galaxy clusters, and larger structures via gravitational and hydrodynamic processes operating on cosmological inhomogeneities. The universe, as is now known from observations of the cosmic microwave background radiation, began in a hot, dense, nearly uniform state approximately 13.8 billion years ago." ([Wikipedia](https://en.wikipedia.org/wiki/Structure_formation))
- **Cosmological perturbations**. "We review the study of inhomogeneous perturbations about a homogeneous and isotropic background cosmology. We adopt a coordinate based approach, but give geometrical interpretations of metric perturbations in terms of the expansion, shear and curvature of constant-time hypersurfaces and the orthogonal timelike vector field." ([arXiv:0809.4944](https://arxiv.org/abs/0809.4944))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Baumann_reference]]
- [[Cosmological evolution of perturbations in the cosmic fluid]]
- [[Galaxy clusters and overview of evolution]]
- [[Jeans analysis in expanding universe]]
- [[Linear evolution of perturbations in expanding universe]]
- [[Linear vs nonlinear regime]]
- [[Matter power spectrum and BAO]]
- [[Perturbations in an expanding universe]]
- [[Press-Schechter halo mass function]]
- [[Spherical collapse]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Observational_Cosmology_MOC]]
