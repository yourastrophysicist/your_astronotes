---
layout: "default"
title: "Perturbations in an expanding universe"
---
density perturbations in an expanding FLRW universe experience Hubble drag ($2H\dot\Delta$), which turns the exponential gravitational collapse of a static medium into power-law growth ($\Delta \propto a$ in the matter era) and creates a horizon-scale divide between super-horizon and sub-horizon evolution.

## definition

Wikipedia ([Cosmological perturbation theory](https://en.wikipedia.org/wiki/Cosmological_perturbation_theory)): cosmological perturbation theory tracks how metric and matter fluctuations evolve on an expanding background, separating into scalar (density), vector (vorticity), and tensor (gravitational wave) modes that decouple at linear order.

the professor (course notes, Section 3, pp. 3.1-3.28; Cassata slides, Topic 1): the master linear equation for sub-horizon adiabatic perturbations is
$$\ddot\Delta_k + 2H\dot\Delta_k + \left(\frac{c_s^2 k^2}{a^2} - 4\pi G\bar\rho\right)\Delta_k = 0$$
whose solutions depend on both the Jeans length $\lambda_J$ and the cosmological Hubble radius $c/H$.

## super-horizon vs sub-horizon regimes

- **super-horizon ($\lambda > c/H$, $k < aH/c$):** causal pressure waves cannot cross the perturbation. In the conformal Newtonian gauge, the gravitational potential $\Phi$ stays constant during single-fluid domination (and drops by $9/10$ across matter-radiation equality), while the density contrast grows as $\Delta \propto a^2$ (radiation era) or $\Delta \propto a$ (matter era) in synchronous gauge.
- **sub-horizon, radiation era ($\lambda < c/H$, $z > z_{\rm eq}$):** radiation oscillates as acoustic waves; CDM perturbations stall logarithmically ($\Delta \propto \ln a$, Meszaros effect).
- **sub-horizon, matter era ($z < z_{\rm eq}$):** CDM grows as $\Delta \propto a$; baryons oscillate until $z \approx 1100$ and then catch up to CDM.
- **sub-horizon, $\Lambda$ era ($z \lesssim 0.5$):** dark energy drives $H \to \text{const}$ and freezes linear growth ($\Delta \to \text{const}$).

## adiabatic vs isocurvature modes (notes pp. 3.10, 3.23)

- **adiabatic (isentropic) perturbations:** all species share the same fractional number-density perturbation ($\delta n_i/n_i$ equal, so $\delta\rho_r/\bar\rho_r = \frac{4}{3}\delta\rho_m/\bar\rho_m$), preserving constant entropy per baryon. Predicted by single-field inflation and confirmed by Planck CMB acoustic peak phases.
- **isocurvature (entropy) perturbations:** total energy density is initially unperturbed ($\delta\rho_{\rm tot} = 0$), while relative species abundances fluctuate; tightly constrained to $< 1\%-2\%$ by Planck.

## what the professor stresses

- why expansion slows Jeans instability from exponential to power-law growth (notes pp. 3.13-3.15).
- the distinction between adiabatic and isocurvature initial conditions (notes pp. 3.10, 3.23).
- why relativistic perturbation theory (gauge choices) is mandatory outside the horizon ($\lambda > c/H$).

## likely oral questions

- *why do scalar, vector, and tensor perturbations evolve independently at linear order?* rotational symmetry of the homogeneous FLRW background prevents modes of different spin from mixing in the linearised Einstein equations.
- *what is the difference between adiabatic and isocurvature perturbations?* adiabatic perturbations perturb the total curvature while keeping relative species ratios fixed ($\delta_r = \frac{4}{3}\delta_m$); isocurvature perturbations perturb species ratios at zero initial total density contrast.

## where it goes wrong

- applying the Newtonian equation $\ddot\Delta + 2H\dot\Delta - 4\pi G\bar\rho\Delta = 0$ on super-horizon scales where gauge ambiguities enter.

## sources

- course notes, Section 3, pp. 3.1-3.28
- Cassata slides, `Evolution of density perturbations in the cosmic fluid.pdf`, slides 1-60
- Wikipedia, [Cosmological perturbation theory](https://en.wikipedia.org/wiki/Cosmological_perturbation_theory)
- Mukhanov, Feldman & Brandenberger 1992, Phys. Rep. 215, 203; Planck Collaboration 2018 X, [arXiv:1807.06211](https://arxiv.org/abs/1807.06211)

## changes 2026-11-29

- enriched from Section 3 course notes and Cassata Topic 1 slides, added super-horizon vs sub-horizon regimes, adiabatic vs isocurvature modes, Wikipedia definition, verified Planck 2018 X arXiv ID, what the professor stresses, and oral questions.

## see also

- [[Cosmological evolution of perturbations in the cosmic fluid]]
- [[Jeans analysis in expanding universe]]
- [[Growth factor D(z)]]
- [[Linear vs nonlinear regime]]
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
- [[Observational_Cosmology_MOC]]
