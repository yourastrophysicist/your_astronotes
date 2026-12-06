---
layout: "default"
title: "Jeans analysis in expanding universe"
---
the **Jeans length** is the critical spatial scale above which self-gravity overcomes internal pressure gradients and drives gravitational collapse, and below which perturbations propagate as acoustic waves.

## definition

Wikipedia ([Jeans instability](https://en.wikipedia.org/wiki/Jeans_instability)): Jeans instability causes the collapse of interstellar gas clouds and subsequent star formation, occurring when the internal gas pressure is not strong enough to prevent gravitational collapse of a region filled with matter.

the professor (course notes, Section 3, pp. 3.11-3.14; Cassata slides, Topic 1, slides 20-32): from the linearised fluid equation in an expanding universe, the sign of $(c_s^2 k^2/a^2 - 4\pi G\bar\rho)$ separates oscillatory sound waves from gravitationally unstable growing modes.

## the formula and derivation

starting from the linear perturbation equation in Fourier space (see [[Cosmological evolution of perturbations in the cosmic fluid]]):
$$\ddot\Delta_k + 2H\dot\Delta_k + \left(\frac{c_s^2 k^2}{a^2} - 4\pi G\bar\rho\right)\Delta_k = 0$$

1. **critical wavenumber:** setting the restoring bracket to zero defines the comoving Jeans wavenumber $k_J$ and physical Jeans length $\lambda_J$:
   $$k_J = \frac{a\sqrt{4\pi G\bar\rho}}{c_s}, \qquad \boxed{\lambda_J = \frac{2\pi a}{k_J} = c_s\sqrt{\frac{\pi}{G\bar\rho}}}$$
2. **Jeans mass:** the mass enclosed in a sphere of diameter $\lambda_J$ (radius $\lambda_J/2$) is
   $$M_J = \frac{4\pi}{3}\bar\rho\left(\frac{\lambda_J}{2}\right)^3 = \frac{\pi^{5/2}}{6}\frac{c_s^3}{G^{3/2}\bar\rho^{1/2}}$$
3. **regimes:**
   - $\lambda < \lambda_J$ ($k > k_J$): pressure wins, perturbations oscillate as damped acoustic waves.
   - $\lambda > \lambda_J$ ($k < k_J$): gravity wins, perturbations grow (power-law $\Delta \propto a$ in a matter-dominated expanding universe, rather than exponential as in a static medium).

checks: $[G\bar\rho] = \text{s}^{-2}$, so $[c_s/\sqrt{G\bar\rho}] = \text{m}$ and $[M_J] = \text{kg}$. Equivalent timescale view: collapse occurs when the free-fall time $t_{\rm ff} \sim (G\bar\rho)^{-1/2}$ is shorter than the sound-crossing time $t_s \sim \lambda/c_s$.

## three cosmological regimes

- **baryons before recombination ($z > 1100$):** tightly coupled to photons, so $c_s \approx c/\sqrt{3}$. The Jeans length is comparable to the Hubble horizon and $M_J \sim 10^{16}\,M_\odot$, larger than galaxy clusters. No baryon perturbation can collapse; they oscillate as acoustic waves, imprinting the CMB peaks and BAO.
- **baryons after recombination ($z < 1100$):** photons decouple and the baryon sound speed drops from $c/\sqrt{3}$ to the thermal speed $c_s = \sqrt{5 k_B T / (3 m_p)} \sim 6$ km/s at $T \approx 3000$ K (my check). Because $M_J \propto c_s^3$, the baryon Jeans mass plummets by a factor of $\sim 10^{10}$ to
  $$M_J \sim 10^4 - 10^5\,M_\odot$$
  enabling gas to fall immediately into existing dark-matter potential wells.
- **cold dark matter:** collisionless with negligible thermal velocity dispersion ($c_s \approx 0$), so $\lambda_J \approx 0$ and all scales are Jeans-unstable after matter-radiation equality. Hot dark matter (relativistic neutrinos) has a large free-streaming length that erases small-scale structure.

## what the professor stresses

- the dramatic jump in baryon Jeans mass across recombination (drop by $\sim 10^{10}$, from supercluster scale down to globular-cluster / minihalo scale).
- why Hubble friction ($2H\dot\Delta$) softens exponential Jeans collapse into power-law growth $\Delta \propto t^{2/3}$ (notes pp. 3.13-3.15).
- the comparison between sound-crossing time $t_s = \lambda/c_s$ and free-fall time $t_{\rm ff} = (G\bar\rho)^{-1/2}$.

## likely oral questions

- *how does the Jeans criterion change in an expanding universe compared to a static medium?* the critical length $\lambda_J = c_s\sqrt{\pi/(G\bar\rho)}$ is the same, but Hubble drag $2H\dot\Delta$ turns exponential growth into power-law growth ($\Delta \propto a$ in EdS).
- *why does the baryon Jeans mass drop by $10^{10}$ at recombination?* $M_J \propto c_s^3$, and decoupling drops $c_s$ from $c/\sqrt{3} \approx 1.7\times 10^5$ km/s to the thermal hydrogen sound speed $\sim 6$ km/s, a factor of $\sim 3\times 10^4$ in speed and $\sim 10^{13}$ in $c_s^3$ (offset partially by density/helium factors to $\sim 10^{10}-10^{11}$).

## where it goes wrong

- forgetting that expansion turns exponential growth into power-law growth.
- confusing the Jeans mass of a single fluid with the dark-matter potential wells already present at $z = 1100$.

## sources

- course notes, Section 3, pp. 3.11-3.15
- Cassata slides, `Evolution of density perturbations in the cosmic fluid.pdf`, slides 20-35
- Wikipedia, [Jeans instability](https://en.wikipedia.org/wiki/Jeans_instability)
- Jeans 1902, Phil. Trans. R. Soc. A 199, 1; Peebles 1980, *The Large-Scale Structure of the Universe*

## changes 2026-11-29

- aligned with Section 3 course notes and Cassata slides, added Wikipedia definition, explicit $c_s^3$ drop check across recombination, what the professor stresses, and oral questions.

## see also

- [[Cosmological evolution of perturbations in the cosmic fluid]]
- [[Growth factor D(z)]]
- [[Matter power spectrum and BAO]]
- [[Spherical collapse]]
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Jeans instability|500](https://commons.wikimedia.org/wiki/Special:FilePath/LH_95.jpg?width=600)
*LH 95 stellar nursery in the Large Magellanic Cloud* ([Commons file page](https://commons.wikimedia.org/wiki/File:LH_95.jpg), NASA, ESA, and the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration, Public domain, as used on the Wikipedia article [Jeans instability](https://en.wikipedia.org/wiki/Jeans_instability))

- **Jeans instability**. "The Jeans instability is a concept in astrophysics that describes an instability that leads to the gravitational collapse of a cloud of gas or dust. It causes the collapse of interstellar gas clouds and subsequent star formation. It occurs when the internal gas pressure is not strong enough to prevent the gravitational collapse of a region filled with matter." ([Wikipedia](https://en.wikipedia.org/wiki/Jeans_instability))
- **Cosmological perturbations**. "We review the study of inhomogeneous perturbations about a homogeneous and isotropic background cosmology. We adopt a coordinate based approach, but give geometrical interpretations of metric perturbations in terms of the expansion, shear and curvature of constant-time hypersurfaces and the orthogonal timelike vector field." ([arXiv:0809.4944](https://arxiv.org/abs/0809.4944))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Baumann_reference]]
- [[Cosmological evolution of perturbations in the cosmic fluid]]
- [[Growth factor D(z)]]
- [[Jeans theory and protostellar formation]]
- [[Linear evolution of perturbations in expanding universe]]
- [[Linear vs nonlinear regime]]
- [[Perturbations in an expanding universe]]
- [[Spherical collapse]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Observational_Cosmology_MOC]]
