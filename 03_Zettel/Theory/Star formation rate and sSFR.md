---
layout: "default"
title: "Star formation rate and sSFR"
---
# star formation rate and sSFR

up: [[Pablo_03_Star_formation_in_galaxies]]

## the definitions

the **star formation rate** is the rate at which a galaxy turns gas into new stars:

$$\psi(t) = \frac{dM_*}{dt}\;\; [M_\odot/\text{yr}]$$

this is not the rate at which mass ends up locked in stars forever, because some fraction (the "return fraction" $R$) is shed by winds and SNe and returned to the ISM. the convention in most tracer calibrations is that $\psi$ is the *instantaneous* SFR, not the mass that ends up permanently in stars.

the **specific SFR** normalizes by current stellar mass:

$$\text{sSFR}(t) = \frac{\psi(t)}{M_*(t)}\;\; [\text{yr}^{-1}]$$

its inverse $\tau_{SF} \equiv 1/\text{sSFR}$ is the "stellar-mass doubling time". for the Milky Way: $M_\ast \sim 5 \times 10^{10}\,M_\odot$, $\psi \sim 1\,M_\odot/\text{yr}$, so $\text{sSFR}_{MW} \sim 2 \times 10^{-11}\,\text{yr}^{-1}$, doubling time $\sim 50$ Gyr. so the Milky Way is *not* actively growing its stellar mass.

## example galaxies (Pablo's slide)

- **M82** (starburst): $\psi \sim 10\,M_\odot/\text{yr}$, $M_\ast \sim 10^{10}\,M_\odot$, sSFR $\sim 10^{-9}\,\text{yr}^{-1}$
- **M31** (Andromeda, normal spiral): $\psi \sim 1\,M_\odot/\text{yr}$, sSFR $\sim 10^{-11}\,\text{yr}^{-1}$
- **M87** (giant elliptical): $\psi \lesssim 0.1\,M_\odot/\text{yr}$, sSFR $< 10^{-12}\,\text{yr}^{-1}$, essentially passive

these three examples span almost 4 orders of magnitude in sSFR, and correspond cleanly to blue cloud, green valley, red sequence.

## why sSFR matters more than SFR

absolute SFR scales with galaxy size. sSFR removes that trivial dependence and asks *how star-forming for its mass* a galaxy is. this is why the [[Galaxy main sequence of star formation]] is typically plotted as $\psi$ vs $M_\ast$ in log-log: on that plane the main sequence is a line with slope $\sim 0.7$ to $1$, and its vertical offset directly measures sSFR.

## the characteristic sSFR evolves with redshift

at $z = 0$: star-forming galaxies sit near sSFR $\sim 10^{-10}\,\text{yr}^{-1}$.
at $z = 2$: the typical main-sequence galaxy at $M_\ast = 10^{10}\,M_\odot$ has sSFR $\sim 10^{-9}\,\text{yr}^{-1}$, a factor $\sim 20$ higher.

this is the same phenomenon as the [[Cosmic star formation history]] peak at $z \sim 2$: the universe was churning out stars more efficiently, *per unit existing stellar mass*, in its youth.

## where it goes wrong

- sSFR has units of inverse time. its inverse is the time to double the stellar mass.

## connections

- main sequence: [[Galaxy main sequence of star formation]]
- integrated over volume: [[Cosmic star formation history]]
- over time to build mass: [[SFR and stellar mass density connection]]
- tracers: [[UV SFR tracer]], [[H-alpha SFR tracer]], [[IR SFR tracer]]
- parametrizations of $\psi(t)$: [[Star formation history parametrizations]]

## key references

- Kennicutt 1998 ARAA
- Kennicutt & Evans 2012 ARAA
- Madau & Dickinson 2014 ARAA



<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Star formation**. "Star formation is the process by which dense regions within molecular clouds in interstellar space—sometimes referred to as "stellar nurseries" or "star-forming regions"—collapse and form stars." ([Wikipedia](https://en.wikipedia.org/wiki/Star_formation))
- **Star Formation in the Milky Way and Nearby Galaxies**. "We review progress over the past decade in observations of large-scale star formation, with a focus on the interface between extragalactic and Galactic studies. Methods of measuring gas contents and star formation rates are discussed, and updated prescriptions for calculating star formation rates are provided." ([arXiv:1204.3552](https://arxiv.org/abs/1204.3552))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->

## Linked References

- [[Starburst galaxies]]
- [[Observational_Cosmology_MOC]]


