---
layout: "default"
title: "Comoving vs proper coordinates"
---
in cosmology two distance concepts coexist: **comoving** (fixed labels that move with the cosmic flow) and **proper** (the instantaneous physical distance at a given cosmic time). every cosmological calculation needs to know which one it is using.

## definition

Wikipedia ([Comoving and proper distances](https://en.wikipedia.org/wiki/Comoving_and_proper_distances)): "Comoving distance factors out the expansion of the universe, giving a distance that does not change in time except due to local factors". "Proper distance roughly corresponds to where a distant object would be at a specific moment of cosmic time". "Comoving distance and proper distance are defined to be equal at the present time."

the professor (notes Section 0, p. 0.8; Rodighiero slides, Chapter 0, slide 11): the radial and angular coordinates of the RW metric are in **comoving units**, "a time invariant coordinate grid to identify cosmic objects at a given time, typically the present time $t_0$". "the radial comoving coordinate should coincide with the proper coordinate distance at the present time". proper (physical) coordinates, "those that would be measured in a reference frame at time $t$", are

$$d = a(t)\cdot r$$

![obscos_deck_ch0_s11.png](../../assets/images/obscos_deck_ch0_s11.png)
*Comoving grid at two times: the coordinate labels of the two galaxies stay fixed while the physical separation grows as $R(t)$; the metric coordinates are comoving and $d = a(t)\,r$ (Rodighiero slides, Chapter 0, slide 11).*

## the definitions

write the RW metric (eq. 0.1 in the notes) with comoving $r, \vartheta, \varphi$ and scale factor $a(t) = R(t)/R_0$, $a(t_0) = 1$.

- **comoving coordinate** $r$: a label that **does not change** as the universe expands. galaxies in the smooth Hubble flow stay at fixed $r$.
- **proper distance** $d(t) = a(t)\,r$: the instantaneous physical distance. grows with $a(t)$.

two galaxies at fixed comoving separation $r$ have proper separation $r$ today, $r/(1+z)$ at the epoch of redshift $z$.

## the Hubble flow

a galaxy at fixed $r$:
$$\dot d = \dot a\,r = \frac{\dot a}{a}\, d = H(t)\,d$$

this is the [[Hubble law]] with $H = \dot a/a$, exact for proper quantities.

## proper radial increment

along a light ray the notes define (p. 0.20) the **proper radial increment** at the epoch of emission

$$dx = \frac{dr}{1+z} = -c\,\frac{dt}{dz}\,dz$$

so $dx = c\,\lvert dt\rvert$: summed along the ray it gives the light-travel distance $c\,t_{\rm lookback}$, not $d_C$ (see [[Cosmic look-back time]]).

## peculiar velocity

galaxies also have **peculiar velocities** relative to the local Hubble flow:
$$v_{\rm obs} = H_0\,d + v_{\rm pec}$$

typical $v_{\rm pec} \sim 300$ km/s, up to $\sim 600$ km/s near Virgo. for $z \lesssim 0.01$ the peculiar term is comparable to the Hubble term.

## comoving volume

a region of comoving radius $r$ has **comoving volume** $V_c = (4\pi/3)r^3$, constant. its **proper volume** is $V_p = a^3 V_c$. so number densities of conserved objects scale as $n \propto a^{-3}$, which is $\rho_m \propto a^{-3}$ in the Friedmann equations (notes p. 0.15).

## the distances built on these

- **comoving distance** $d_C(z) = c\int_0^z dz'/H(z')$: proper distance today.
- **proper distance at emission** $d_C/(1+z)$, equal to $d_A$ in a flat universe.
- **angular diameter distance** $d_A = d_M/(1+z)$.
- **luminosity distance** $d_L = d_M(1+z)$.

at low $z$ all coincide. see [[Radial comoving distance]].

## worked example

a galaxy at $z = 1$ in Planck 2018 $\Lambda$CDM: $d_C = 3.40$ Gpc. when the light left, the proper distance was $1.70$ Gpc. today it recedes at $H_0 d_C = 67.7 \times 3396 \approx 2.30\times10^5$ km/s, $0.77\,c$ (my check, astropy Planck18). recession faster than light is allowed for proper velocities beyond the Hubble radius; nothing moves through space faster than $c$.

## what the professor stresses

- comoving coordinates are a time-invariant grid; proper ones are scaled by $a(t)$ (p. 0.8, slide 11).
- the two coincide today because $a(t_0) = 1$.
- the comoving radial distance "has purely a theoretical significance, because it cannot be measured with observations" (p. 0.23).

## likely oral questions

- *difference between comoving and proper distance?* labels vs physical separation; $d = a r$.
- *how does a number density of conserved objects evolve?* $\propto a^{-3} = (1+z)^3$.
- *can a galaxy recede faster than light?* yes, in proper velocity $H d$ beyond $c/H$; it is the space between that grows.

## where it goes wrong

- comoving distances do not change in a perfect Hubble flow. proper distances do.
- bound objects like galaxies and clusters do not expand with the universe.
- the proper radial increment $dx$ integrates to a light-travel distance, which is not any of $d_C$, $d_A$, $d_L$.

## sources

- course notes, Section 0, pp. 0.8, 0.20, 0.23
- Rodighiero slides, Chapter 0, slide 11
- Wikipedia, [Comoving and proper distances](https://en.wikipedia.org/wiki/Comoving_and_proper_distances)
- Hogg 1999, Distance measures in cosmology, [arXiv:astro-ph/9905116](https://arxiv.org/abs/astro-ph/9905116)

## see also

- [[FLRW metric]]
- [[Hubble law]]
- [[Radial comoving distance]]
- [[Angular diameter distance]]
- [[Luminosity distance]]
- [[Cosmological redshift]]
- [[Peculiar velocities of galaxies and structures]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- worked example recomputed with one consistent cosmology (old one mixed $d_C$ for $H_0 = 70$ with $H_0 = 67.4$); added the notes' proper radial increment, figure, sources.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Comoving and proper distances**. "In standard cosmology, comoving distance and proper distance (or physical distance) are two closely related distance measures used by cosmologists to define distances between objects. Comoving distance factors out the expansion of the universe, giving a distance that does not change in time except due to local factors, such as the motion of a galaxy within a cluster." ([Wikipedia](https://en.wikipedia.org/wiki/Comoving_and_proper_distances))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Cosmological redshift]]
- [[Peculiar velocities of galaxies and structures]]
- [[Radial comoving distance]]
- [[Observational_Cosmology_MOC]]
