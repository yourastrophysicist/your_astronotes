---
layout: "default"
title: "Time-redshift relation"
---
the **time-redshift relation** converts an observed redshift into cosmic time: $dt/dz$ from the Friedmann equation, integrated to get the age at redshift $z$ or the [[Cosmic look-back time]]. notes eqs. (0.12)-(0.15) and (0.22b).

up: [[Observational_Cosmology_MOC]] · [[Fundamentals_Astrophysics_Cosmology_MOC]] · [[Cosmological redshift]]

## definition

Wikipedia ([Cosmic time](https://en.wikipedia.org/wiki/Cosmic_time)): "Cosmic time, or cosmological time, is the time coordinate used in the Big Bang models of physical cosmology." it is the proper time of fundamental observers, the $t$ of the RW metric; the relation below expresses it as a function of $z$.

the professor (notes Section 0, pp. 0.18-0.19, 0.21; Rodighiero slides, Chapter 0, slides 27-28, 30): "Relationship of scale factor with redshift, time, radial comoving and proper coordinates", using $a(t) = 1/(1+z)$.

## the derivation (notes p. 0.18-0.19)

assumptions: matter + $\Lambda$ + curvature, with $k$ eliminated through (0.7); $a = (1+z)^{-1}$.

1. **Friedmann with $k$ removed**, (0.11):
$$\left(\frac{\dot a}{a}\right)^2 = H^2(t) = H_0^2\left[\frac{\Omega_m}{a^3} - \frac{\Omega_m + \Omega_\Lambda - 1}{a^2} + \Omega_\Lambda\right]$$
2. **pass to redshift**, (0.12):
$$\dot a^2 = \frac{H_0^2}{(1+z)^2}\left[(1+z)^2(\Omega_m z + 1) - z\,\Omega_\Lambda(z+2)\right]$$
3. **differentiate $a = (1+z)^{-1}$**, (0.13)-(0.14):
$$\frac{da}{dt} = -\frac{1}{(1+z)^2}\frac{dz}{dt} \quad\Rightarrow\quad \frac{dz}{dt} = -\dot a\,(1+z)^2 = -H_0(1+z)\left[(1+z)^2(\Omega_m z+1) - z\Omega_\Lambda(2+z)\right]^{1/2}$$
4. **invert**, (0.15):
$$\boxed{\,dt = -\frac{dz}{(1+z)^2\,\dot a(t)} = -\frac{dz}{H_0(1+z)}\left[(1+z)^2(\Omega_m z+1) - z\Omega_\Lambda(2+z)\right]^{-1/2}\,}$$

**check: the bracket is just $E^2(z)$.** expanding,
$$(1+z)^2(1 + \Omega_m z) - z(2+z)\Omega_\Lambda = \Omega_m(1+z)^3 + (1 - \Omega_m - \Omega_\Lambda)(1+z)^2 + \Omega_\Lambda$$
(my check; the notes do the flat case in footnote 2, p. 0.20). so (0.15) is the familiar
$$dt = -\frac{dz}{H_0(1+z)E(z)}, \qquad E(z) = \frac{H(z)}{H_0} = \sqrt{\Omega_r(1+z)^4 + \Omega_m(1+z)^3 + \Omega_K(1+z)^2 + \Omega_\Lambda}$$
with radiation added as in (0.20)-(0.22).

## age at redshift $z$ and look-back time

![obscos_notes_s0_p021.png](../../assets/images/obscos_notes_s0_p021.png)
*Eq. (0.22b) for the cosmic time at redshift $z$ (time since the Big Bang) and the look-back time as its complement (course notes, Section 0, p. 0.21).*

$$t(z) = \int_z^\infty \frac{dz'}{(1+z')^2\,\dot a} = \int_z^\infty \frac{dz'}{H_0(1+z')}\left[(1+z')^3\Omega_m + (1+z')^4\Omega_\gamma + (1+z')^2\Omega_K + \Omega_\Lambda\right]^{-1/2} \quad (0.22b)$$
"a relation easy to solve numerically". the look-back time is the complementary integral from 0 to $z$ (see [[Cosmic look-back time]]).

## analytic cases

Einstein-de Sitter ($\Omega_m = 1$):
$$t(z) = \frac{2}{3 H_0 (1+z)^{3/2}}, \qquad t_0 = \frac{2}{3 H_0} = 9.3\ \text{Gyr for}\ H_0 = 70\ \text{(my check)}$$

flat $\Lambda$CDM, matter + $\Lambda$:
$$t(z) = \frac{2}{3H_0\sqrt{\Omega_\Lambda}}\,\sinh^{-1}\!\left[\sqrt{\frac{\Omega_\Lambda}{\Omega_m}}\,(1+z)^{-3/2}\right]$$
today: $13.8$ Gyr for $\Omega_m = 0.315$, $H_0 = 67.4$; $13.5$ Gyr for the course values $0.3$, $0.7$, $70$ (my check). the notes quote $t_0 = 13.7$ Gyr (p. 0.22).

## what the professor stresses

- eliminate $k$ with (0.7) first, then change variable from $a$ to $z$ (p. 0.18).
- the result feeds both times (0.22b) and distances (0.16)-(0.17): $c\,dt/a = dr/\sqrt{1-kr^2}$.

## likely oral questions

- *derive $dt/dz$.* steps 1-4.
- *age of an EdS universe?* $2/(3H_0)$.
- *why does the age converge although the integral goes to $z = \infty$?* the integrand falls as $(1+z)^{-5/2}$ in the matter era and $(1+z)^{-3}$ in the radiation era.

## where it goes wrong

- the minus sign: $t$ decreases as $z$ grows.
- leaving out radiation changes $t(z)$ at $z \gtrsim 1000$ but barely the present age.
- $1/H_0$ is not the age; the ratio depends on the content.

## sources

- course notes, Section 0, pp. 0.18-0.22, eqs. (0.11)-(0.15), (0.20)-(0.22b)
- Rodighiero slides, Chapter 0, slides 27-30, 33
- Wikipedia, [Cosmic time](https://en.wikipedia.org/wiki/Cosmic_time)
- Hogg 1999, [arXiv:astro-ph/9905116](https://arxiv.org/abs/astro-ph/9905116)

## connections

- distances: [[Radial comoving distance]], [[Cosmological distances]]
- background: [[Friedmann equations]], [[GR Friedmann with Lambda]], [[Curvature-dynamics relation]]
- application: [[Cosmology calculator - how to use H0 Omega_m Omega_Lambda to get dL dA t_lookback]]

## changes 2026-11-29

- rebuilt along the notes' eqs. (0.11)-(0.15) and (0.22b) with the bracket identity checked; added $t(z)$ for flat $\Lambda$CDM, figure, sources, oral questions.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Redshift|500](https://commons.wikimedia.org/wiki/Special:FilePath/Redshift.svg?width=600)
*Absorption lines in the optical spectrum of a supercluster of distant galaxies (BAS11) (right), as compared to those in the optical spectrum of the Sun (left). Arrows indicating Redshift* ([Commons file page](https://commons.wikimedia.org/wiki/File:Redshift.svg), Georg Wiora (Dr. Schorsch) created this image from the original JPG. Derivative work:Kes47 (talk), CC BY-SA 3.0, as used on the Wikipedia article [Redshift](https://en.wikipedia.org/wiki/Redshift))

- **Redshift**. "In physics, a redshift is an increase in the wavelength, or equivalently, a decrease in the frequency, of electromagnetic radiation (such as light). The opposite change, a decrease in wavelength and increase in frequency and energy, is known as a blueshift." ([Wikipedia](https://en.wikipedia.org/wiki/Redshift))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Cosmic look-back time]]
- [[Cosmological redshift]]
- [[Radial comoving distance]]
- [[Observational_Cosmology_MOC]]
