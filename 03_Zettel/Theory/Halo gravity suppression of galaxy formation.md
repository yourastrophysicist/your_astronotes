---
layout: "default"
title: "Halo gravity suppression of galaxy formation"
---
# halo gravity suppression of galaxy formation

up: [[Pablo_02_Statistical_properties_of_galaxies]]

## the question

why does the [[Halo mass function vs galaxy mass function]] gap exist? why is galaxy formation efficient at $M_h \sim 10^{12}\,M_\odot$ and not at $M_h \sim 10^{10}$ or $M_h \sim 10^{14}$?

the answer is two different feedback channels operating at the two ends of the halo mass function, both regulated by the depth of the halo gravitational potential.

## low-mass end - SN feedback

a halo's escape velocity from its center is

$$v_{\text{esc}} \approx \sqrt{\frac{2 G M_h}{R_{\text{vir}}}}$$

at $M_h = 10^{10}\,M_\odot$, $v_{\text{esc}} \sim 50$ km/s. supernova ejecta have characteristic velocities of $\sim 10^3$ km/s. so the energy from a single SN can unbind a substantial fraction of the gas in a low-mass halo.

quantitatively, for a starburst producing $N_{SN}$ supernovae each delivering $E_{SN} \sim 10^{51}$ erg, the kinetic energy is $E_{\text{SN,tot}} \sim 10^{51} N_{SN}$ erg. the binding energy of the halo gas is $E_{\text{bind}} \sim f_b M_h v_{\text{esc}}^2 / 2$. the ratio scales as $E_{SN}/E_{\text{bind}} \propto M_\ast/(M_h v_{\text{esc}}^2) \propto M_\ast/M_h^{5/3}$. so SN feedback is much more disruptive in low-mass halos.

result: low-mass halos lose gas, never form many stars, and the SMF is *flatter* at low mass than the HMF.

## high-mass end - AGN feedback + virial shocks

at $M_h \gtrsim 10^{12}\,M_\odot$ a different physics takes over. infalling gas reaches the virial temperature

$$T_{\text{vir}} = \frac{\mu m_p}{2 k_B} v_{\text{esc}}^2$$

at $M_h = 10^{13}\,M_\odot$, $T_{\text{vir}} \sim 10^7$ K. at this temperature the gas is shock-heated near the virial radius (this is the Birnboim-Dekel 2003 transition from cold flows to hot accretion), and the cooling time becomes longer than the Hubble time at the relevant density.

in addition, the central SMBH accretes gas and launches relativistic jets (radio-mode AGN feedback) that re-heat the cooling halo gas. this is what keeps massive ellipticals red and dead.

result: high-mass halos cannot cool gas efficiently, the central galaxy starves, and the SMF is exponentially cut off above $M^\ast \sim 6 \times 10^{10}\,M_\odot$ even though the HMF extends much further.

## the goldilocks scale

at $M_h \sim 10^{12}\,M_\odot$:

- $v_{\text{esc}} \sim 200$ km/s, large enough to retain SN ejecta
- $T_{\text{vir}} \sim 10^6$ K, low enough that the cooling time is shorter than the Hubble time (cooling function has a minimum around $10^6$ K)
- AGN have not yet built up enough to shut down accretion

so galaxy formation is *most efficient* here. this is what the [[Stellar-to-halo mass ratio]] peak shows.

## what i remember

the SMF is *not* the result of differing baryon budgets, it is the result of *feedback throttling* a fundamentally simple gravitational structure. the HMF is the input, feedback is the operator, the SMF is the output.

## where it goes wrong

- the suppression is at both ends. supernovae at low mass, AGN at high mass.

## connections

- consequence: [[Stellar-to-halo mass ratio]]
- function comparison: [[Halo mass function vs galaxy mass function]]
- related course block 8 topic: spherical collapse, Press-Schechter
- color side: [[Green valley and quenching tracks]], [[Galaxy color, density and morphology]]

## key references

- Dekel & Silk 1986 (SN feedback in dwarfs)
- Birnboim & Dekel 2003 (cold vs hot accretion threshold)
- Croton et al. 2006, Bower et al. 2006 (radio-mode AGN feedback in SAMs)
- Behroozi et al. 2013 (empirical SHMR)



<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Galaxy formation and evolution**. "In cosmology, the study of galaxy formation and evolution is concerned with the processes that formed a heterogeneous universe from a homogeneous beginning, the formation of the first galaxies, the way galaxies change over time, and the processes that have generated the variety of structures observed in nearby galaxies." ([Wikipedia](https://en.wikipedia.org/wiki/Galaxy_formation_and_evolution))
- **The Connection between Galaxies and their Dark Matter Halos**. "In our modern understanding of galaxy formation, every galaxy forms within a dark matter halo. The formation and growth of galaxies over time is connected to the growth of the halos in which they form." ([arXiv:1804.03097](https://arxiv.org/abs/1804.03097))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->

## Linked References

- [[Galaxy color, density and morphology]]
- [[Galaxy main sequence of star formation]]
- [[Galaxy time scales]]
- [[H I regions]]
- [[Halo mass function vs galaxy mass function]]
- [[Post-starburst galaxies]]
- [[Stellar-to-halo mass ratio]]
- [[Observational_Cosmology_MOC]]


