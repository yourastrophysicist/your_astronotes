---
layout: "default"
title: "Hubble law"
---
**Hubble's law**: in the local universe, galaxies recede from us with velocity proportional to their distance. the observational fact that the universe is expanding.

## definition

Wikipedia ([Hubble's law](https://en.wikipedia.org/wiki/Hubble%27s_law)): "Hubble's law, officially the Hubble–Lemaître law, is the observation in physical cosmology that galaxies are moving away from Earth at speeds proportional to their distance."

the professor (notes Section 0, p. 0.7; Rodighiero slides, Chapter 0, slide 8): "the recession velocities of galaxies are proportional to their distances, $\vec v = H_0\vec d$, where $v$ was measured via the Doppler effect and $d$ with distance indicators." it is the **second ingredient**, after the [[Cosmological principle]], of the formal description of the universe.

## the law

$$\boxed{\, \vec v = H_0\,\vec d \,}$$

with $H_0$ the Hubble constant, $\sim 67$ to $73$ km/s/Mpc. the notes use $H_0 \simeq 70$ km/s/Mpc.

at low $z$ the recession velocity relates to redshift by $v \approx cz$, so:
$$d \approx \frac{cz}{H_0}$$

## the derivation from the metric

in the notes the Hubble constant is not an extra assumption. proper distance is $d = a(t)\,r$ with $r$ comoving (p. 0.8). differentiating at fixed $r$:

$$\dot d = \dot a\, r = \frac{\dot a}{a}\, d \equiv H(t)\, d, \qquad H_0 = \left.\frac{\dot a(t)}{a(t)}\right|_{t=t_0} \simeq 70~\text{km/s/Mpc}$$

so $v = H d$ holds **exactly** for proper distance and proper recession velocity, at every distance. what fails at high $z$ is the identification $v = cz$. section 0.2 of the notes is presented as "a fundamental generalization of the Hubble law $v = cz = H_0 r$" (p. 0.9): the exact relation is $1+z = 1/a(t_e)$ (see [[Cosmological redshift]]).

## the discovery

![obs_dist-51.png](../../assets/images/obs_dist-51.png)
*Hubble's 1929 velocity-distance diagram; Hubble underestimated distances and found $H_0 \approx 500$ km/s/Mpc (distance lecture slides, slide 51).*

historical:
- **1929**: Edwin Hubble plots distances (from Cepheids and brightest stars) against velocities for nearby galaxies, out to about 2 Mpc. finds a linear relation with $H_0 \approx 500$ km/s/Mpc, too high because the distances were underestimated (Hubble 1929, PNAS 15, 168).
- **Lemaître 1927**: derives the same relation from GR plus observations independently, published in French. hence the IAU name Hubble-Lemaître law.
- **subsequent refinement**: the distance ladder gradually pushed $H_0$ down to the current $\sim 70$ km/s/Mpc.

## what the law means

in an expanding universe described by FLRW, every observer sees the same Hubble flow regardless of position. the universe does not have a centre.

the balloon analogy (notes p. 0.7, slide 8): dots on an inflating balloon. every dot sees its neighbours receding with velocity proportional to current distance.

## the Hubble parameter

$H_0$ is the **current** value of the Hubble parameter $H(t) \equiv \dot a/a$. at other times it is set by the Friedmann equation, eq. (0.22) in the notes:
$$H(z)^2 = H_0^2[\Omega_m(1+z)^3 + \Omega_r(1+z)^4 + \Omega_\Lambda + \Omega_k(1+z)^2]$$

so $H$ was much higher in the past and tends to a constant in the $\Lambda$-dominated future.

## the Hubble time, length, volume

- **Hubble time** $t_H = 1/H_0 = 13.97$ Gyr for $H_0 = 70$, $14.45$ Gyr for $67.66$ (my check).
- **Hubble length** $d_H = c/H_0 = 4283$ Mpc for $H_0 = 70$, $4431$ Mpc for $67.66$ (my check).
- **Hubble volume** $V_H = (4\pi/3)d_H^3 \approx 3.3 \times 10^{11}$ Mpc$^3$ for $H_0 = 70$ (my check).

these are scales, not exact ages or sizes. the age in $\Lambda$CDM is $13.8$ Gyr, close to $1/H_0$ by coincidence; the particle horizon is larger than $d_H$ (see [[Radial comoving distance]]).

## the Hubble tension

- **local ladder** (parallax, Cepheids, SN Ia): $H_0 = 73.04 \pm 1.04$ km/s/Mpc (Riess et al. 2022).
- **CMB** (Planck $\Lambda$CDM): $H_0 = 67.4 \pm 0.5$ km/s/Mpc (Planck 2018 VI).
- **BAO + BBN + CMB angle** (DESI 2024): $68.52 \pm 0.62$ km/s/Mpc.

local and CMB values disagree at about $5\sigma$. either the ladder has unidentified systematics, or the CMB-anchored value misses new physics (early dark energy, extra relativistic species).

## what the professor stresses

- velocities from Doppler shifts are easy, distances are the hard part (slide 8 and distance lecture slide 51).
- $H_0$ is just $\dot a/a$ today; the Hubble law is the first application of the RW metric (notes pp. 0.8-0.9).
- $v = cz$ is only the low-$z$ limit (p. 0.10).

## likely oral questions

- *derive the Hubble law from the RW metric.* $d = a r$, $\dot d = (\dot a/a)d$.
- *why is the law exactly linear for proper distance but not in a $cz$-vs-$d_L$ plot?* the observables $z$ and $d_L$ are not proper velocity and proper distance; their relation bends with $q_0$.
- *what is the Hubble tension?* $73$ vs $67$ km/s/Mpc, local ladder vs CMB.

## where it goes wrong

- the Hubble law alone does not tell which cosmology is right. it is the low-$z$ limit of all of them.
- at $z \lesssim 0.01$ peculiar velocities of a few hundred km/s dominate, so the law is useless for distances there.
- a Hubble diagram plotted with $v = cz$ instead of $z$ hides the departure from linearity.

## sources

- course notes, Section 0, pp. 0.7-0.10
- Rodighiero slides, Chapter 0, slide 8; distance lecture slides, slide 51
- Wikipedia, [Hubble's law](https://en.wikipedia.org/wiki/Hubble%27s_law)
- Hubble 1929, PNAS 15, 168
- Riess et al. 2022, [arXiv:2112.04510](https://arxiv.org/abs/2112.04510)
- Planck Collaboration 2018 VI, [arXiv:1807.06209](https://arxiv.org/abs/1807.06209)
- DESI Collaboration 2024 VI, [arXiv:2404.03002](https://arxiv.org/abs/2404.03002)

## see also

- [[Hubble's law and cosmological redshift]]
- [[Hubble flow distances]]
- [[Hubble constant and deceleration parameter]]
- [[Hubble law derivation low-z]]
- [[Hubble law exact form]]
- [[Cosmological redshift]]
- [[Comoving vs proper coordinates]]
- [[Friedmann equations]]
- [[Distance ladder derivations]]
- [[Type Ia supernovae as standard candles]]
- [[Cepheid period-luminosity relation]]
- [[DESI_2024_BAO_Cosmological_Constraints]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- Hubble time/length/volume recomputed for stated $H_0$ values; Hubble 1929 distances described as Cepheids and brightest stars, not Cepheids only; added derivation from the metric, figure, professor framing.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Hubble's law|500](https://commons.wikimedia.org/wiki/Special:FilePath/Raisinbread.gif?width=600)
*raisin bread model of the universe* ([Commons file page](https://commons.wikimedia.org/wiki/File:Raisinbread.gif), w:en:User:ScienceApologist, Public domain, as used on the Wikipedia article [Hubble's law](https://en.wikipedia.org/wiki/Hubble%27s_law))

- **Hubble's law**. "Hubble's law, officially the Hubble–Lemaître law, is the observation in physical cosmology that galaxies are moving away from Earth at speeds proportional to their distance. Thus, the farther a galaxy is from the Earth, the faster it moves away. A galaxy's recessional velocity is typically determined by measuring its redshift, a shift in the frequency of light emitted by the galaxy." ([Wikipedia](https://en.wikipedia.org/wiki/Hubble%27s_law))
- **The Hubble Constant**. "Considerable progress has been made in determining the Hubble constant over the past two decades." ([arXiv:1004.1856](https://arxiv.org/abs/1004.1856))

> Definitions quoted from Wikipedia (CC BY-SA 4.0) and the arXiv abstract. Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[AU calibration parallax and parsec]]
- [[Comoving vs proper coordinates]]
- [[Cosmological redshift]]
- [[Distance ladder derivations]]
- [[Distance modulus]]
- [[Lambda CDM current parameters]]
- [[Lensing as a cosmological probe]]
- [[Luminosity distance]]
- [[Peculiar velocities of galaxies and structures]]
- [[Radial comoving distance]]
- [[Strong vs weak lensing]]
- [[Various models of the universe]]
- [[Water maser BH masses]]
- [[Observational_Cosmology_MOC]]
