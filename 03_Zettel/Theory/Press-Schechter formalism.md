---
layout: "default"
title: "Press-Schechter formalism"
---
the **Press-Schechter formalism** (1974) predicts the comoving number density $dn/dM$ of collapsed dark-matter halos of mass $M$ at redshift $z$ by combining Gaussian linear density perturbations with the spherical collapse threshold $\delta_c \approx 1.686$.

## definition

Wikipedia ([Press-Schechter formalism](https://en.wikipedia.org/wiki/Press%E2%80%93Schechter_formalism)): the Press-Schechter formalism is a mathematical model for predicting the number of objects (such as galaxies, galaxy clusters, or dark-matter halos) of a certain mass within a given volume of the universe.

the professor (course notes, Section 8, pp. 8.15-8.32; Cassata slides, Topic 3 `Origin and evolution of the cosmological structures.pdf`, slides 36-54): it provides the analytical bridge from the linear power spectrum $P(k, z)$ to the halo mass function and explains the exponential high-mass cutoff seen in galaxy clusters and the [[Schechter function]].

## the derivation

assumptions: zero-mean Gaussian linear density field $\delta_M$ smoothed on radius $R$ enclosing mass $M = \frac{4\pi}{3}\bar\rho R^3$, variance $\sigma^2(M, z) = \int \frac{k^2 dk}{2\pi^2} P(k, z) \mid W(kR)\vert^2$, spherical collapse threshold $\delta_c = 1.686$.

1. **collapsed mass fraction:** the probability that $\delta_M > \delta_c$ is $\frac{1}{2}\operatorname{erfc}(\delta_c/(\sqrt{2}\sigma(M)))$. As $M \to 0$, $\sigma(M) \to \infty$ and this tends to $1/2$ (the cloud-in-cloud problem: underdense regions embedded inside larger overdensities still collapse). Multiplying by the factor of $2$ (proved via excursion-set Brownian motion with an absorbing barrier at $\delta_c$ by Bond et al. 1991) gives
   $$F(>M) = \operatorname{erfc}\!\left(\frac{\delta_c}{\sqrt{2}\,\sigma(M, z)}\right)$$
2. **differentiate with respect to $M$:** using $\frac{d}{dx}\operatorname{erfc}(x) = -\frac{2}{\sqrt{\pi}}e^{-x^2}$,
   $$-\frac{dF(>M)}{dM} = \sqrt{\frac{2}{\pi}}\,\frac{\delta_c}{\sigma^2(M, z)}\left|\frac{d\sigma}{dM}\right|\exp\!\left(-\frac{\delta_c^2}{2\sigma^2(M, z)}\right)$$
3. **convert mass fraction to number density** via $M\,\frac{dn}{dM}\,dM = \bar\rho\,\lvert dF/dM\rvert\,dM$:
   $$\boxed{\frac{dn}{dM}(M, z) = \sqrt{\frac{2}{\pi}}\,\frac{\bar\rho}{M}\,\frac{\delta_c}{\sigma^2(M, z)}\left|\frac{d\sigma(M, z)}{dM}\right|\exp\!\left(-\frac{\delta_c^2}{2\sigma^2(M, z)}\right)}$$

checks: units are $[\bar\rho/M][\sigma^{-2}\lvert d\sigma/dM\rvert] = \text{Mpc}^{-3}\,M_\odot^{-1}$. Defining the characteristic nonlinear mass $M^\ast(z)$ by $\sigma(M^\ast, z) = \delta_c$: for $M \ll M^\ast$ the exponential is $\approx 1$ (steep low-mass power law $\propto M^{-1.9}$); for $M \gg M^\ast$ the exponential cuts off massive halos sharply. Because $\sigma(M,z) \propto D(z)$ grows with time, $M^\ast(z)$ increases with time (hierarchical assembly).

## extensions and cosmological use

- **Sheth & Tormen (1999, 2002):** ellipsoidal collapse raises the collapse barrier for low-mass halos, fixing Press-Schechter's slight underprediction of massive clusters and overprediction of low-mass halos.
- **Tinker et al. (2008):** universal fitting function calibrated to high-resolution $N$-body simulations.
- **cluster abundance cosmology:** because massive clusters ($M > 10^{14}\,M_\odot$) sit on the exponential tail $\exp(-\delta_c^2/2\sigma^2)$, counting clusters vs redshift tightly constrains $\sigma_8$, $\Omega_m$, and dark energy.

## what the professor stresses

- the cloud-in-cloud problem and the physical reason for the factor of $2$ (Bond et al. 1991).
- why the halo mass function is steeper at low mass and higher at high mass than the observed galaxy stellar mass function (SN and AGN feedback, see [[Stellar-to-halo mass ratio]]).
- how $M^\ast(z)$ shifts to higher masses at lower $z$ as $D(z)$ grows.

## likely oral questions

- *why did Press and Schechter multiply $F(>M)$ by $2$?* without the factor of $2$, $\int_0^\infty (dn/dM)M\,dM = \bar\rho/2$, missing half the mass (underdense regions inside larger collapsing clouds); excursion-set theory (Bond et al. 1991) derives the exact factor of $2$ from first-crossing statistics.
- *why is cluster counting so sensitive to $\sigma_8$?* clusters lie in the exponential cutoff $M \gg M^\ast$, where small changes in $\sigma(M) \propto \sigma_8$ produce huge changes in $\exp(-\delta_c^2/2\sigma^2)$.

## where it goes wrong

- forgetting the $1/M$ factor when converting mass fraction $\lvert dF/dM\rvert$ into number density $dn/dM$.

## sources

- course notes, Section 8, pp. 8.15-8.32
- Cassata slides, `Origin and evolution of the cosmological structures.pdf`, slides 36-54
- Wikipedia, [Press-Schechter formalism](https://en.wikipedia.org/wiki/Press%E2%80%93Schechter_formalism)
- Press & Schechter 1974, ApJ 187, 425; Bond et al. 1991, ApJ 379, 440
- Sheth & Tormen 1999, MNRAS 308, 119, [arXiv:astro-ph/9901122](https://arxiv.org/abs/astro-ph/9901122)
- Tinker et al. 2008, ApJ 688, 709, [arXiv:0803.2706](https://arxiv.org/abs/0803.2706)

## changes 2026-11-29

- enriched with Section 8 notes and Topic 3 slides, Wikipedia definition, verified Sheth-Tormen 1999 and Tinker 2008 arXiv IDs, what the professor stresses, and oral questions.

## see also

- [[Spherical collapse]]
- [[Schechter function]]
- [[Integrals of the Schechter function]]
- [[Stellar-to-halo mass ratio]]
- [[N-body simulations]]
- [[Observational_Cosmology_MOC]]


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Press–Schechter formalism**. "The Press–Schechter formalism is a mathematical model for predicting the number of objects (such as galaxies, galaxy clusters or dark matter halos) of a certain mass within a given volume of the Universe. It was described in an academic paper by William H. Press and Paul Schechter in 1974." ([Wikipedia](https://en.wikipedia.org/wiki/Press%E2%80%93Schechter_formalism))
- **The Excursion Set Theory of Halo Mass Functions, Halo Clustering, and Halo Growth**. "I review the excursion set theory (EST) of dark matter halo formation and clustering. I recount the Press-Schechter argument for the mass function of bound objects and review the derivation of the Press-Schechter mass function in EST. The EST formalism is powerful and can be applied to numerous problems. I review the EST of halo bias and the properties of void regions." ([arXiv:astro-ph/0611454](https://arxiv.org/abs/astro-ph/0611454))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Observational_Cosmology_MOC]]
