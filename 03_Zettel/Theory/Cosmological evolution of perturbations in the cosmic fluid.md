---
layout: "default"
title: "Cosmological evolution of perturbations in the cosmic fluid"
---
small density perturbations in an expanding Friedmann universe evolve under the competition between self-gravity, pressure support, and Hubble expansion, providing the linear foundation for both CMB anisotropies and large-scale structure.

## definition

Wikipedia ([Cosmological perturbation theory](https://en.wikipedia.org/wiki/Cosmological_perturbation_theory)): cosmological perturbation theory describes the evolution of small inhomogeneities around a homogeneous and isotropic Friedmann-Lemaitre-Robertson-Walker background metric.

the professor (course notes, Section 3, pp. 3.1-3.10; Cassata slides, Topic 1, slides 1-35): write the perturbed cosmic fluid as $\rho(\vec r, t) = \bar\rho(t)[1 + \Delta(\vec r, t)]$, $\vec v = H\vec r + \vec u$, and $\Phi = \bar\Phi + \phi$, where $\Delta$ (or $\delta$) is the dimensionless density contrast and $\vec u$ is the peculiar velocity. Inside the horizon ($\lambda \ll c/H$) and for non-relativistic matter, Newtonian fluid mechanics in comoving coordinates $\vec x = \vec r/a(t)$ is valid.

## the linear fluid equations (notes pp. 3.3-3.10)

assumptions: sub-horizon scales ($\lambda \ll c/H$), non-relativistic fluid ($P \ll \rho c^2$), linear regime ($\lvert\Delta\rvert \ll 1$, products of first-order quantities dropped), adiabatic (isentropic) perturbations ($\delta P = c_s^2 \bar\rho \Delta$).

1. **continuity equation** (mass conservation in comoving coordinates, notes eq. 3.10):
   $$\dot\Delta + \frac{1}{a}\nabla\cdot\vec u = 0$$
2. **Euler equation** (momentum conservation with Hubble drag $H\vec u$, notes eq. 3.14):
   $$\dot{\vec u} + H\vec u = -\frac{1}{a}\nabla\phi - \frac{c_s^2}{a}\nabla\Delta$$
3. **Poisson equation** (self-gravity of the perturbation):
   $$\nabla^2\phi = 4\pi G \bar\rho a^2 \Delta$$

differentiating continuity in time, substituting $\nabla\cdot\dot{\vec u}$ from Euler, and using Poisson gives the master linear perturbation equation in Fourier space ($\nabla^2 \to -k^2$):
$$\ddot\Delta_k + 2H\dot\Delta_k + \left(\frac{c_s^2 k^2}{a^2} - 4\pi G\bar\rho\right)\Delta_k = 0$$

checks: in the static limit ($H = 0$, $a = 1$) this reduces to the classical Jeans equation with exponential collapse above $\lambda_J$. In an expanding universe, the $2H\dot\Delta_k$ Hubble friction turns exponential collapse into power-law growth ($\Delta \propto a$ in a matter-dominated universe).

## evolution by species and regime

- **cold dark matter ($c_s \approx 0$):** pressureless, so all scales are Jeans-unstable. On sub-horizon scales during radiation domination, Hubble drag from radiation stalls CDM growth to $\Delta_{\rm DM} \propto \ln a$ (the Meszaros effect, exact solution $D(y) = 1 + \frac{3}{2}y$ with $y = a/a_{\rm eq}$). After matter-radiation equality ($z_{\rm eq} \approx 3400$), $\Delta_{\rm DM} \propto a$.
- **baryons:** tightly coupled to photons by Thomson scattering until recombination ($z \approx 1100$), with sound speed $c_s \approx c/\sqrt{3}$. Baryon perturbations oscillate as acoustic waves before decoupling, then fall rapidly into pre-existing dark-matter potential wells once photon pressure drops away.
- **photons ($w = 1/3$):** oscillate in the photon-baryon fluid before decoupling, then free-stream as the CMB.
- **neutrinos:** free-stream after $T \sim 1$ MeV, damping small-scale perturbations below their free-streaming length.

## transfer function and Meszaros turnover

modes that enter the horizon before matter-radiation equality ($k > k_{\rm eq} = a_{\rm eq} H_{\rm eq}/c \approx 0.015\,h\,\text{Mpc}^{-1}$) suffer Meszaros stagnation during the radiation era, suppressing their amplitude by $(k_{\rm eq}/k)^2$ relative to super-horizon modes. The late-time linear power spectrum is
$$P(k, z) = P_{\rm prim}(k)\,T^2(k)\,D^2(z)$$
with $T(k) \approx 1$ for $k \ll k_{\rm eq}$ and $T(k) \propto k^{-2}\ln(k/k_{\rm eq})$ for $k \gg k_{\rm eq}$, producing the turnover peak in $P(k)$ at $k_{\rm eq}$ (see [[Matter power spectrum and BAO]]).

![obscos_notes_s3_p151.png](../../assets/images/obscos_notes_s3_p151.png)
*Evolution of the linear density contrast $\log \Delta(a)$ against $\log a$ for open matter-only models ($\Omega_\Lambda = 0$, $\Omega_0 = 1, 0.3, 0.1, 0.01$), normalised to $\Delta = 10^{-3}$ at $z = 1000$; growth freezes once $1+z \lesssim \Omega_m^{-1}$ (course notes, Section 3, Fig. 3.1, p. 3.18).*

## what the professor stresses

- the exact algebra moving from physical coordinates $\vec r$ to comoving coordinates $\vec x = \vec r/a$ (Cassata slides, Topic 1, appendix slides 50-60; notes pp. 3.4-3.9).
- the physical meaning of the $2H\dot\Delta$ Hubble-friction term and why expansion changes exponential growth into power-law growth $\Delta \propto t^{2/3} \propto a$ (notes pp. 3.13-3.15).
- adiabatic (isentropic) vs isocurvature perturbations (notes pp. 3.10, 3.23); CMB observations favour adiabatic initial conditions.
- why baryons alone cannot form galaxies by $z = 0$ starting from $\Delta \sim 10^{-5}$ at $z = 1100$, requiring cold dark matter to grow earlier.

## likely oral questions

- *derive the linear perturbation equation from continuity, Euler, and Poisson.* state comoving coordinates, differentiate continuity, insert divergence of Euler and Poisson, Fourier transform.
- *why does a dark-matter perturbation stall in the radiation era?* radiation drives $H^2 \gg 4\pi G\bar\rho_m$, so the gravity source term is negligible compared to Hubble drag, giving $\ddot\Delta + \dot\Delta/t = 0 \implies \Delta \propto \ln t$ (Meszaros effect).
- *when does Newtonian perturbation theory fail?* on super-horizon scales ($\lambda > c/H$), where gauge choices (synchronous vs conformal Newtonian) and general relativity are required, and in the nonlinear regime ($\Delta \gtrsim 1$).

## where it goes wrong

- forgetting the factor of $2$ in the Hubble friction term $2H\dot\Delta$ (one $H$ comes from differentiating $1/a$ in continuity, the second from Hubble drag $H\vec u$ in Euler).
- applying Newtonian perturbation equations outside the Hubble horizon ($\lambda > c/H$) or when $\Delta \gtrsim 1$.

## sources

- course notes, Section 3, pp. 3.1-3.28, Fig. 3.1 (p. 3.18), Fig. 3.2 (p. 3.21), Appendix A3 (pp. 3.29-3.36)
- Cassata slides, `Evolution of density perturbations in the cosmic fluid.pdf`, slides 1-60
- Wikipedia, [Cosmological perturbation theory](https://en.wikipedia.org/wiki/Cosmological_perturbation_theory)
- Peebles 1980, *The Large-Scale Structure of the Universe* (Princeton University Press)
- Meszaros 1974, A&A 37, 225

## changes 2026-11-29

- replaced four mislinked Enia lensing slides (`obscos_lesson2_p10/25/40/55`) with the actual Section 3 course-notes figure (`obscos_notes_s3_p151.png`), added Wikipedia definition, professor equation references, what the professor stresses, and oral questions.

## see also

- [[Jeans analysis in expanding universe]]
- [[Growth factor D(z)]]
- [[Peculiar velocities of galaxies and structures]]
- [[Matter power spectrum and BAO]]
- [[Spherical collapse]]
- [[Press-Schechter formalism]]
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Structure formation**. "In physical cosmology, structure formation describes the creation of galaxies, galaxy clusters, and larger structures via gravitational and hydrodynamic processes operating on cosmological inhomogeneities. The universe, as is now known from observations of the cosmic microwave background radiation, began in a hot, dense, nearly uniform state approximately 13.8 billion years ago." ([Wikipedia](https://en.wikipedia.org/wiki/Structure_formation))
- **Cosmological perturbations**. "We review the study of inhomogeneous perturbations about a homogeneous and isotropic background cosmology. We adopt a coordinate based approach, but give geometrical interpretations of metric perturbations in terms of the expansion, shear and curvature of constant-time hypersurfaces and the orthogonal timelike vector field." ([arXiv:0809.4944](https://arxiv.org/abs/0809.4944))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Linear vs nonlinear regime]]
- [[Perturbations in an expanding universe]]
- [[Observational_Cosmology_MOC]]
