---
layout: "default"
title: "Radial comoving distance"
---
the **radial comoving distance** $d_C(z)$ is the line-of-sight integral $c\int dz'/H(z')$: the comoving coordinate of a source at redshift $z$, equal to its proper distance today. every observable distance ($d_A$, $d_L$) is built from it.

## definition

Wikipedia ([Distance measure](https://en.wikipedia.org/wiki/Distance_measure)): distance measures "generalize the concept of distance between two objects or events in an expanding universe"; they "may be used to tie some observable quantity to another quantity that is not directly observable, but is more convenient for calculations". the comoving distance is the second kind.

the professor (notes Section 0, p. 0.23; Rodighiero slides, Chapter 0, slide 37): "a theoretical measure of distance, the radial comoving coordinate distance", $d_M = r$ (0.25), which "has purely a theoretical significance, because it cannot be measured with observations." following Carroll et al. (1992), the notes call it $d_M$ ("Distance Measure").

## the derivation (notes pp. 0.19-0.20)

1. **null ray** in the RW metric, (0.16):
$$\frac{c\,dt}{a(t)} = \frac{c}{a(t)}\frac{dt}{dz}\,dz = \frac{dr}{\sqrt{1-kr^2}}$$
2. **left side, geometry**:
$$\int_0^{r_0}\frac{dr}{\sqrt{1-kr^2}} = \frac{1}{\sqrt{\lvert k\rvert}}\times\begin{cases}\arcsin(r_0\sqrt{\lvert k\rvert}) & k > 0\\ r_0\sqrt{\lvert k\rvert} & k = 0\\ \text{arcsinh}(r_0\sqrt{\lvert k\rvert}) & k < 0\end{cases}$$
3. **right side, dynamics**, with $\lvert dt/dz\rvert = 1/[H_0(1+z)E(z)]$ from (0.15) and $1/a = 1+z$:
$$\int_0^{z_e}\frac{c}{a}\left|\frac{dt}{dz}\right|dz = \frac{c}{H_0}\int_0^{z_e}\frac{dz}{\left[(1+z)^3\Omega_m + \Omega_K(1+z)^2 + \Omega_\Lambda\right]^{1/2}}$$
4. **invert**, (0.17), with $\Omega_K \equiv 1 - \Omega_m - \Omega_\Lambda$:
$$\boxed{\,r_0(z_e) = \frac{c}{H_0}\frac{1}{\sqrt{\lvert\Omega_K\rvert}}\,\text{sinn}\left\{\sqrt{\lvert\Omega_K\rvert}\int_0^{z_e}\frac{dz}{\left[(1+z)^3\Omega_m + \Omega_K(1+z)^2 + \Omega_\Lambda\right]^{1/2}}\right\}\,}$$
sinn = sin for $k > 0$, sinh for $k < 0$, identity for $k = 0$.
5. **flat case**, (0.19):
$$dr = \frac{c}{H_0}\frac{dz}{\left[\Omega_m(1+z)^3 + \Omega_\Lambda\right]^{1/2}}, \qquad d_C(z) = c\int_0^z \frac{dz'}{H(z')}$$

**check on the $(1+z)$ factors.** the $(1+z)$ from $1/a$ cancels the one in $dt/dz$, leaving $c\,dz/(H_0E)$. the intermediate line on p. 0.19 of the notes keeps an extra $(1+z)$ in the denominator; the boxed (0.17) and (0.19) do not, and they are the correct ones (my check, consistent with Hogg 1999, $D_C = D_H\int dz/E$).

## what it represents

$d_C$ is fixed for a galaxy in the Hubble flow; its proper distance at time $t$ is $a(t)d_C$. at low $z$, $d_C \approx cz/H_0$. at high $z$ it depends on $\Omega_m$, $\Omega_\Lambda$ through $H(z)$.

in curved space the transverse comoving distance $d_M$ (the $r_0$ of (0.17), with sinn) differs from the line-of-sight $d_C$ (the integral inside). in the flat case they coincide, which is why the notes use one symbol.

## benchmark values

my check, astropy (flat, with radiation): `Planck18` ($H_0 = 67.66$, $\Omega_m = 0.3097$) and the course values (70, 0.3, 0.7):

| $z$ | $d_C$ Planck18 | $d_C$ 70/0.3/0.7 |
|---|---|---|
| 0.1 | 433 Mpc | 418 Mpc |
| 0.5 | 1.95 Gpc | 1.89 Gpc |
| 1.0 | 3.40 Gpc | 3.30 Gpc |
| 2.0 | 5.31 Gpc | 5.18 Gpc |
| 3.0 | 6.50 Gpc | 6.36 Gpc |
| 5.0 | 7.95 Gpc | 7.78 Gpc |
| 10.0 | 9.64 Gpc | 9.44 Gpc |
| 1100 | 13.9 Gpc | 13.7 Gpc |
| $\infty$ (particle horizon) | 14.2 Gpc | 14.1 Gpc |

## the high-$z$ approximation in the notes

for $z \gg 1$ and finite $\Omega_m$ the notes give (0.26)
$$d_M \approx \frac{2c}{H_0\Omega_m^{1/2}}\left[1 - z^{-1/2}\right]$$
and at last scattering $d_M \approx 2c/(H_0\Omega_m^{1/2}) \approx 15.65$ Gpc (p. 0.29). this neglects $\Omega_\Lambda$ at low $z$, where it matters: the full integral gives $13.7$ Gpc for the same parameters (my check). the notes themselves say "a more precise determination requires the full integration" (p. 0.30).

## Figure 0.1

![obscos_notes_s0_p030.png](../../assets/images/obscos_notes_s0_p030.png)
*Comoving distance (vertical) and angular diameter distance (horizontal width) against redshift for $\Omega_0 = 1$, an open $\Omega_0 = 0.2$ model, and a flat $\Omega_M = 0.2$, $\Omega_\Lambda = 0.8$ model; ticks mark redshifts up to the horizon (course notes, Section 0, p. 0.30, Figure 0.1, from Coles and Lucchin; Rodighiero slides, Chapter 0, slide 55).*

the notes' reading (p. 0.30): $\Lambda$ "stretches" the radial distance at fixed $z$ compared with flat matter-only; an open universe does too; the flat $\Lambda$ model has intermediate radial stretching but very large transverse stretching, "such that a given angular size subtends a very large proper-size source."

## relation to other distances

with $d_M = r_0$ (notes (0.27)-(0.29)):
- $d_A = d_M/(1+z)$
- $d_L = d_M(1+z) = d_A(1+z)^2$ (Etherington reciprocity)
- proper distance at emission (flat): $d_C/(1+z) = d_A$

so $d_L\, d_A = d_M^2$.

## what the professor stresses

- $d_M = r$ is theoretical; the observables are $d_A$ and $d_L$ (p. 0.23).
- the general form needs the sinn of (0.17) when $k \neq 0$ (p. 0.24).
- curvature and $\Lambda$ stretch distances differently along and across the line of sight (Figure 0.1).

## likely oral questions

- *derive the comoving distance from the metric.* $ds^2 = 0$, separate, integrate both sides, (0.16)-(0.17).
- *why is it not observable?* we cannot lay rulers today to a galaxy; we only measure angles and fluxes.
- *what is the particle horizon?* $d_C(z \to \infty) \approx 14$ Gpc.

## where it goes wrong

- confusing $d_C$ with $c\,t_{\rm lb}$: at $z = 1100$ they are 13.9 Gpc and 4.2 Gpc ($13.8$ Gyr $\times\, c$).
- using the high-$z$ approximation (0.26) for precise work.
- in curved space using $d_C$ in place of $d_M$ for $d_A$, $d_L$.

## sources

- course notes, Section 0, pp. 0.19-0.20, 0.23-0.24, 0.29-0.30, eqs. (0.16)-(0.19), (0.25)-(0.30), Figure 0.1
- Rodighiero slides, Chapter 0, slides 27-29, 37, 55
- Wikipedia, [Distance measure](https://en.wikipedia.org/wiki/Distance_measure)
- Hogg 1999, Distance measures in cosmology, [arXiv:astro-ph/9905116](https://arxiv.org/abs/astro-ph/9905116)

## see also

- [[Comoving vs proper coordinates]]
- [[Angular diameter distance]]
- [[Luminosity distance]]
- [[FLRW metric]]
- [[Friedmann equations]]
- [[Hubble law]]
- [[Time-redshift relation]]
- [[Cosmic look-back time]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- benchmark table recomputed with stated cosmologies (old one mixed $H_0 = 67.4$ and 70 values); particle horizon corrected from 14.4 to 14.2 Gpc (with radiation); added the notes' derivation (0.16)-(0.19), the (0.26) approximation and its error, Figure 0.1, sources.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Comoving and proper distances**. "In standard cosmology, comoving distance and proper distance (or physical distance) are two closely related distance measures used by cosmologists to define distances between objects. Comoving distance factors out the expansion of the universe, giving a distance that does not change in time except due to local factors, such as the motion of a galaxy within a cluster." ([Wikipedia](https://en.wikipedia.org/wiki/Comoving_and_proper_distances))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Angular diameter distance]]
- [[Comoving vs proper coordinates]]
- [[Cosmological redshift]]
- [[Distance ladder derivations]]
- [[Galaxy number counts N(m)]]
- [[Luminosity distance]]
- [[Surface brightness dimming]]
- [[Time-redshift relation]]
- [[Observational_Cosmology_MOC]]
