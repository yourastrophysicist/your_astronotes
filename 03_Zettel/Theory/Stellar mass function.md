---
layout: "default"
title: "Stellar mass function"
---
# stellar mass function

up: [[Pablo_02_Statistical_properties_of_galaxies]]

## from luminosity to mass

the LF $\phi(L)$ depends on the band. the **stellar mass function (SMF)** $\phi(M_\ast)$ does not. it is the more physical statistic. to convert, you need the mass-to-light ratio $\Upsilon = M_\ast/L$, which depends on:

- stellar population age (older → larger $\Upsilon$)
- metallicity (higher → larger $\Upsilon$)
- IMF (Kroupa vs Salpeter vs top-heavy gives factor $\sim 2$ shifts)
- dust attenuation (in optical bands, not in K)

so SMFs are derived from SED fitting, and they carry a $\sim 0.2$ to $0.3$ dex systematic from those choices.

## the schechter parametrization

the SMF is well-fit by a Schechter form in $\log M_\ast$:

$$\phi(M_*)\, dM_* = \phi^* \left(\frac{M_*}{M^*}\right)^\alpha \exp\!\left(-\frac{M_*}{M^*}\right) \frac{dM_*}{M^*}$$

or its $\log$ version with the substitution $d\log M = dM/(M \ln 10)$.

local SMF parameters (Cole et al. 2001 from 2MASS, Bell et al. 2003 from SDSS+2MASS, Pérez-González et al. 2003, Pérez-González 2008):

- $M^\ast \approx (5\text{-}7) \times 10^{10}\, M_\odot$
- $\alpha \approx -1.2$
- $\phi^\ast \approx 5 \times 10^{-3}\, h^3\, \text{Mpc}^{-3}$

## bimodal SMF - passive vs star-forming

just like the [[Color bimodality of galaxies]], the SMF splits cleanly into two components:

- **passive (red sequence) SMF**: $M^\ast_{\text{pass}} \approx 7 \times 10^{10}\, M_\odot$, $\alpha \approx -0.4$ (flat faint end)
- **star-forming (blue cloud) SMF**: $M^\ast_{\text{SF}} \approx 5 \times 10^{10}\, M_\odot$, $\alpha \approx -1.4$ (steep faint end)

the two cross around $M_\ast \sim 3 \times 10^{10}\, M_\odot$. above the crossover, passive galaxies dominate. below, star-formers do. the crossover mass is the **mass-quenching scale** that Peng et al. 2010 identified empirically.

## evolution with $z$

the total SMF evolves modestly:

- $M^\ast$ does not change much from $z \sim 2$ to $z = 0$ (mass scales freeze in early)
- $\phi^\ast$ at high $M_\ast$ doubles since $z = 1$ (red sequence buildup, [[Green valley and quenching tracks]])
- the low-mass slope $\alpha$ steepens slightly

the integrated stellar mass density $\rho_\ast(z)$ rises by a factor $\sim 5$ from $z \sim 3$ to today (see [[Cosmic stellar mass density growth]]).

## SMF vs HMF - the mismatch

the predicted halo mass function (HMF) from $\Lambda$CDM is also Schechter-like (Press-Schechter), but with a *much* shallower exponential cutoff ($M^\ast_h \sim 10^{14}\,M_\odot$) and a *much* steeper faint-end slope ($\alpha_{\text{HMF}} \approx -1.9$). the two functions do not match in either parameter. the gap is the central puzzle of galaxy formation, see [[Halo mass function vs galaxy mass function]] and [[Stellar-to-halo mass ratio]].

## where it goes wrong

- mass functions inherit the IMF and SPS assumptions. a change of IMF shifts the whole function sideways.

## connections

- baseline LF: [[Luminosity function definition]], [[Schechter function]]
- color split: [[Color bimodality of galaxies]]
- halo connection: [[Halo mass function vs galaxy mass function]], [[Stellar-to-halo mass ratio]]
- cosmic integral: [[Cosmic stellar mass density growth]]

## key references

- Cole et al. 2001 (2MASS local SMF)
- Bell et al. 2003 (SDSS+2MASS, separated by color)
- Pérez-González et al. 2008, ApJ 675, 234 (SMF to $z \sim 4$)
- Ilbert et al. 2013 (COSMOS SMF evolution)



<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Galaxy formation and evolution**. "In cosmology, the study of galaxy formation and evolution is concerned with the processes that formed a heterogeneous universe from a homogeneous beginning, the formation of the first galaxies, the way galaxies change over time, and the processes that have generated the variety of structures observed in nearby galaxies." ([Wikipedia](https://en.wikipedia.org/wiki/Galaxy_formation_and_evolution))
- **The Connection between Galaxies and their Dark Matter Halos**. "In our modern understanding of galaxy formation, every galaxy forms within a dark matter halo. The formation and growth of galaxies over time is connected to the growth of the halos in which they form." ([arXiv:1804.03097](https://arxiv.org/abs/1804.03097))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->

## Linked References

- [[1Vmax estimator]]
- [[AGN taxonomy unified model and feedback]]
- [[Binary stars in CMD]]
- [[Blue stragglers in star clusters]]
- [[Cluster binary fraction methods]]
- [[Color bimodality of galaxies]]
- [[Cosmic stellar mass density growth]]
- [[Galaxy main sequence of star formation]]
- [[Galaxy size-luminosity relation]]
- [[Halo mass function vs galaxy mass function]]
- [[SED fitting for SFH]]
- [[Schechter K-band luminosity function]]
- [[Stellar mass function xi(M)]]
- [[Stellar-to-halo mass ratio]]
- [[Observational_Cosmology_MOC]]


