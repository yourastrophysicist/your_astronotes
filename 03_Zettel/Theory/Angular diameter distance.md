---
layout: "default"
title: "Angular diameter distance"
---
the **angular diameter distance** $d_A$ relates the **physical size** of an object to its **observed angular size**. defined so that the small-angle relation $\theta = D/d_A$ holds.

## definition

Wikipedia ([Angular diameter distance](https://en.wikipedia.org/wiki/Angular_diameter_distance)): "angular diameter distance is a distance defined in terms of an object's physical size, $x$, and its angular size, $\theta$, as viewed from Earth", $d_A = x/\theta$.

the professor (notes Section 0, p. 0.23, eq. (0.23); Rodighiero slides, Chapter 0, slides 36, 38-40): one of the "at least two kinds of distances obviously related to observations", "the one relating the observed angular scale and the intrinsic size",
$$d_A = \frac{D}{d\vartheta} \quad (0.23)$$
with $D$ the intrinsic size and $d\vartheta$ the apparent angular size. the notes follow Carroll, Press and Turner (1992).

## the formula

$$\boxed{\, d_A(z) = \frac{d_M(z)}{1 + z} \,} \quad (0.27), (0.29)$$

with $d_M$ the transverse comoving distance, $= d_C$ for a flat universe (see [[Radial comoving distance]]).

at low $z$: $d_A \approx cz/H_0$, just like Newtonian distance.

## the derivation

assumptions: an object of proper transverse size $D$ at comoving coordinate $r_0$, emitting at $t_e$, seen under a small angle $d\vartheta$ by an observer at $r = 0$, $t = t_0$.

the two ends emit at the same time and the same $r$, so $dt = dr = 0$ and only the angular part of the RW metric survives (notes p. 0.24):

$$-(c^2ds^2)^{1/2}\Big|_{dt=0,\,dr=0} = a(t_e)\, r_0\, d\vartheta = D$$

the photons then travel on radial paths, so the angle between them does not change on the way. comparing with (0.23):

$$d_A = \frac{D}{d\vartheta} = r_0\, a(t_e) = \frac{d_M}{1+z} \quad (0.27)$$

in words, $d_A$ is the **proper distance of the object when the light left it** (in flat space). this is the sentence that explains the turnover.

## the non-monotonic behaviour

$d_A$ first **grows**, reaches a **maximum** near $z \approx 1.6$, then **decreases**.

my check, astropy `Planck18` (flat, $H_0 = 67.66$, $\Omega_m = 0.3097$):

| $z$ | $d_A$ (Mpc) | kpc per arcsec |
|---|---|---|
| 0.1 | 393 | 1.9 |
| 0.5 | 1298 | 6.3 |
| 1.0 | 1698 | 8.2 |
| 1.6 | 1792 (near the peak) | 8.7 |
| 3.0 | 1626 | 7.9 |
| 5.0 | 1324 | 6.4 |
| 10.0 | 876 | 4.2 |
| 1100 | 12.6 | 0.06 |

the numerical maximum is at $z = 1.59$ (my check). with the course values (70, 0.3, 0.7) all $d_A$ are about 3% smaller and the peak is at $z = 1.6$, $1748$ Mpc (my check).

![obscos_notes_s0_p025a.png](../../assets/images/obscos_notes_s0_p025a.png)
*Mean angular size (milliarcsec) of a class of cosmic sources against redshift with curves for $\Omega_0 = 0, 1, 2$ and the steady-state model (SS); Euclidean expectation dashed. the angular size stops decreasing and even grows again for high matter density (course notes, Section 0, p. 0.25; Rodighiero slides, Chapter 0, slide 40).*

![obs_dist-68.png](../../assets/images/obs_dist-68.png)
*$D_A/D_H$ against $z$ for $(\Omega_M, \Omega_\Lambda) = (1,0), (0.05,0), (0.2,0.8), (0.3,0.7)$, after Hogg 1999; turnover near $z \sim 1$-$1.5$ and the rule of thumb of about 8 kpc per arcsec at $z \gtrsim 1.5$ (distance lecture slides, slide 68).*

physical reason: at high $z$ the universe was smaller, so the object was close to us (in proper distance) when it emitted the light we see now.

## where the maximum is

in an Einstein-de Sitter universe the integral is analytic:

$$d_A = \frac{2c}{H_0}\left[\frac{1}{1+z} - \frac{1}{(1+z)^{3/2}}\right]$$

setting $d\,d_A/dz = 0$ gives $(1+z)^{1/2} = 3/2$, so

$$z_{\max} = 1.25, \qquad d_{A,\max} = \frac{8}{27}\frac{c}{H_0}$$

with $\Lambda$ the expansion at late times is faster, the comoving distance keeps growing for longer, and the maximum moves out to $z \approx 1.6$.

the turnover exists in every model with a horizon. as $z \to \infty$, $d_M$ tends to a finite value while $1 + z$ grows without limit, so $d_A \to 0$. the notes' high-$z$ form (0.30), $d_A \approx 2c/(H_0\Omega_m^{1/2}z)$, shows the $1/z$ decline.

## the implications

### CMB acoustic peak position

the sound horizon at last scattering is a **comoving** ruler, $r_\ast \approx 145$ Mpc. its angle is $\theta_\ast = r_\ast/d_M(z_\ast)$, or equivalently its proper size $r_\ast/(1+z_\ast)$ divided by $d_A$. Planck measures $100\,\theta_\ast = 1.0411 \pm 0.0003$, $\theta_\ast \approx 0.6°$, which puts the first peak at $\ell \approx 220$. with $r_d = 147$ Mpc and $d_M = 13.9$ Gpc I get $0.61°$ (my check). this pins $d_M$ to last scattering and, with BAO, the curvature.

### BAO (baryon acoustic oscillations)

the galaxy distribution carries the same comoving scale, $r_d \approx 147$ Mpc. its angle at each $z$ gives $d_M(z)/r_d$, i.e. $d_A(z)(1+z)/r_d$ (see [[DESI_2024_BAO_Cosmological_Constraints]]).

### high-$z$ galaxy sizes

a galaxy of physical size $D = 10$ kpc at $z = 5$:
$$\theta = D/d_A = 10\,\text{kpc}/(1324\,\text{Mpc}) \approx 1.6\,\text{arcsec}$$

between $z = 1$ and $z = 3$ one arcsecond is always about 8 kpc. the resolution of JWST at $2\,\mu$m, about $0.07''$, is then about 0.6 kpc at every redshift in that range.

## what the professor stresses

- the definition (0.23) and the RW derivation (0.27) with $dt = dr = 0$ (pp. 0.23-0.24).
- the angular size of a source stops decreasing at high $z$, and increases for high $\Omega_m$ (p. 0.25).
- $d_L$ and $d_A$ differ by $(1+z)^2$, a factor $10^6$ at $z \approx 1000$ (p. 0.30).
- in a flat $\Lambda$ universe a given angle subtends a very large proper size (Figure 0.1, p. 0.30).

## likely oral questions

- *define and derive $d_A$.* (0.23), then $D = a(t_e) r_0 d\vartheta$.
- *why does $d_A$ have a maximum?* it is the proper distance at emission; at high $z$ the universe was small.
- *how is $d_A$ used to measure geometry?* standard rulers: CMB acoustic scale, BAO.

## where it goes wrong

- thinking that a larger angular size at high $z$ makes the object easier to see. the surface brightness falls as $(1+z)^{-4}$, so the same light is spread over more sky. see [[Surface brightness dimming]].
- using $d_A$ for separations along the line of sight. it only converts angles.
- forgetting that $d_A$ gives proper sizes. comoving sizes, like the BAO scale or the sound horizon, need $d_M = (1+z)\,d_A$.

## sources

- course notes, Section 0, pp. 0.23-0.25, 0.27, 0.29-0.30, eqs. (0.23), (0.27), (0.29), (0.30)
- Rodighiero slides, Chapter 0, slides 36, 38-40; distance lecture slides, slide 68
- Wikipedia, [Angular diameter distance](https://en.wikipedia.org/wiki/Angular_diameter_distance)
- Hogg 1999, [arXiv:astro-ph/9905116](https://arxiv.org/abs/astro-ph/9905116)
- Planck Collaboration 2018 VI, [arXiv:1807.06209](https://arxiv.org/abs/1807.06209)

## see also

- [[Radial comoving distance]]
- [[Luminosity distance]]
- [[Surface brightness dimming]]
- [[Comoving vs proper coordinates]]
- [[FLRW metric]]
- [[CMB power spectrum]]
- [[Matter power spectrum and BAO]]
- [[Curvature-dynamics relation]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- table recomputed with one stated cosmology (old values mixed $H_0 = 70$ and 67.4, and the $z = 1100$ row mixed Gpc and Mpc); CMB section fixed: the acoustic angle is about $0.6°$ and uses $d_M$ with the comoving ruler (old text gave $1°$ from $150$ Mpc$/d_A$), first peak $\ell \approx 220$; added professor definition and derivation, figures, sources.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Angular diameter distance**. "In astronomy, angular diameter distance is a distance (in units of length) defined in terms of an object's physical size (also in units of length)," ([Wikipedia](https://en.wikipedia.org/wiki/Angular_diameter_distance))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Comoving vs proper coordinates]]
- [[Cosmology calculator - how to use H0 Omega_m Omega_Lambda to get dL dA t_lookback]]
- [[Curvature-dynamics relation]]
- [[Distance ladder derivations]]
- [[K-correction in optical vs sub-mm]]
- [[Luminosity distance]]
- [[Radial comoving distance]]
- [[Surface brightness dimming]]
- [[Observational_Cosmology_MOC]]
