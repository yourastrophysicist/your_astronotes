---
layout: "default"
title: "Stellar mass function xi(M)"
---
the **stellar mass function** $\xi(M)$ is the number of stars per unit mass interval. it is the single most important statistic linking star formation to galaxy and [[Globular Clusters\|cluster]] evolution, because almost every observable (luminosity, colour, chemical yield, supernova rate, [[Black holes in globular clusters\|black hole]] population) depends on how many stars formed at each mass.

(note: this zettel covers the stellar IMF $\xi(M)$. for the integrated galaxy stellar-mass distribution $\phi(M_\ast)$, see [[Stellar mass function]] (Schechter form for galaxies), the two are distinct objects with similar names.)

**linear and logarithmic forms**

the linear mass function is

$$\xi(M)\,dM = \frac{dN}{dM}\,dM,$$

the number of stars per linear mass interval. observers often work in logarithmic mass because the mass range covered by the MS spans $\sim 4$ decades, $0.08 \lesssim M/M_\odot \lesssim 100$. defining

$$\xi_L(\log M)\,d\log M = \frac{dN}{d\log M}\,d\log M,$$

the two are related by

$$\xi_L(\log M) = M\, \ln(10)\, \xi(M).$$

a single power-law $\xi(M) \propto M^{-\alpha}$ becomes $\xi_L(\log M) \propto M^{-(\alpha - 1)} = M^{-\Gamma}$, where $\Gamma = \alpha - 1$ is the slope in the log form (the [[Salpeter Kroupa Chabrier IMFs\|salpeter slope]] is $\Gamma_{\text{Sal}} = 1.35$ in this convention).

**IMF vs PDMF**

an absolutely critical distinction:

- the **initial mass function** (IMF) is the distribution at the moment of star formation, before any star has evolved off the MS,
- the **present-day mass function** (PDMF) is what we observe now, after some stars have died, others have evolved into WDs / NSs / BHs, and (in clusters) some have escaped via tidal evaporation.

for a cluster of age $t$, all stars with $M > M_{\text{TO}}(t)$ have left the MS, so the PDMF on the MS is truncated above $M_{\text{TO}}$. dynamical evaporation in [[Globular Clusters]] preferentially removes the **lowest-mass** stars (because they have higher velocities at given energy, and they migrate to the outskirts via Mass segregation), making the PDMF flatter at low mass than the IMF. see [[Initial vs present-day mass function]] for the full account.

so observed cluster PDMFs cannot be naively interpreted as IMFs. recovering the IMF requires forward-modelling stellar and dynamical evolution.

**why we care about the IMF**

- determines the **total number of supernovae and remnants** per unit star formation,
- sets the **mass-to-light ratio** $M/L$ used to convert observed luminosities to stellar masses for galaxies,
- controls **chemical yields** (massive stars produce $\alpha$-elements, intermediate-mass stars produce s-process and CN),
- controls the [[Cosmic star formation history\|cosmic SFH]] inversion from luminosity functions.

**universality (or not)**

the IMF appears roughly universal across galactic environments at $\gtrsim 0.5\,M_\odot$, well described by [[Salpeter Kroupa Chabrier IMFs\|Salpeter, Kroupa, or Chabrier]] forms. variations are debated for:

- **segmented open-cluster IMF (Cordoni et al. 2023)**: analyzed Gaia DR3 data for 78 open clusters, observing a "segmented" IMF that differs slightly from standard universal profiles. they found:
  * $\frac{dN}{dM} \propto M^{-2.5}$ for masses larger than 1 $M_\odot$.
  * $\frac{dN}{dM} \propto M^{-1.5}$ for masses smaller than 1 $M_\odot$.
- ultra-faint and dwarf galaxies (possibly bottom-light at lower [[Stellar populations I II III\|metallicity]]),
- very early universe ([[Population III stars\|Pop III]] expected top-heavy due to absence of metal cooling),
- starburst galaxies (some claims of top-heavy IMF, controversial).

precision tests use [[IMF from cluster luminosity functions\|cluster LFs]], integrated galaxy spectra, and direct counts in nearby resolved populations.

## reference papers

- **Salpeter 1955, ApJ 121, 161** - original power-law IMF.
- **Kroupa 2001, MNRAS 322, 231** - broken power-law IMF.
- **Chabrier 2003, PASP 115, 763** - lognormal IMF.
- **Cordoni et al. 2023, A&A 677, A30** - segmented IMF in 78 Gaia DR3 open clusters.

<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Initial mass function|500](https://commons.wikimedia.org/wiki/Special:FilePath/LH_95.jpg?width=600)
*LH 95 stellar nursery in the Large Magellanic Cloud* ([Commons file page](https://commons.wikimedia.org/wiki/File:LH_95.jpg), NASA, ESA, and the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration, Public domain, as used on the Wikipedia article [Initial mass function](https://en.wikipedia.org/wiki/Initial_mass_function))

- **Initial mass function**. "In astronomy, the initial mass function (IMF) is an empirical function that describes the initial distribution of masses for a population of stars during star formation. IMF not only describes the formation and evolution of individual stars, it also serves as an important link that describes the formation and evolution of galaxies." ([Wikipedia](https://en.wikipedia.org/wiki/Initial_mass_function))
- **A Universal Stellar Initial Mass Function? A Critical Look at Variations**. "Few topics in astronomy initiate such vigorous discussion as whether or not the initial mass function (IMF) of stars is universal, or instead sensitive to the initial conditions of star formation." ([arXiv:1001.2965](https://arxiv.org/abs/1001.2965))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->

## see also
- [[Stellar_Astrophysics_MOC]]
- [[Salpeter Kroupa Chabrier IMFs]]
- [[Initial vs present-day mass function]]
- [[IMF from cluster luminosity functions]]
- [[Single stellar population SSP]]
- [[Population III stars]]



## Linked References

- [[IMF from cluster luminosity functions]]
- [[Initial mass function]]
- [[Initial vs present-day mass function]]
- [[Salpeter Kroupa Chabrier IMFs]]
- [[Stellar_Astrophysics_MOC]]


