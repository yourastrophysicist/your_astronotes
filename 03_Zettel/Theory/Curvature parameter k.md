---
layout: "default"
title: "Curvature parameter k"
---
the **curvature parameter** $k$ in the Robertson-Walker metric (see [[FLRW metric]], [[Robertson-Walker metric]]) fixes the geometry of the spatial slices $\Sigma_t$:

| $k$ | geometry | name | spatial topology (simplest) |
|---|---|---|---|
| $0$ | flat | Euclidean | $E^3$ (infinite) |
| $+1$ | positive | spherical, closed | $S^3$ (finite, no boundary) |
| $-1$ | negative | hyperbolic, open | $H^3$ (infinite) |

## definition

Wikipedia ([Shape of the universe](https://en.wikipedia.org/wiki/Shape_of_the_universe)): "Local geometry is defined primarily by its curvature, general relativity explains how spatial curvature is constrained by gravity." the same article warns that topology is not fixed by curvature: a 3-torus is flat but finite.

the professor (notes Section 0, pp. 0.8-0.9; Rodighiero slides, Chapter 0, slide 10): "$k$ is the curvature constant, it does not vary with time, and for the time being can be set to either 0, -1 or +1 (corresponding to flat Euclidean, open hyperbolic, and closed spherical models). However its precise physical meaning and value will become clear after setting up the dynamical conditions". closed universes have finite volume, and a light ray sent in any direction is "deflected by gravity onto a circular orbit all around the Universe" (p. 0.9).

![obscos_notes_s0_p008.png](../../assets/images/obscos_notes_s0_p008.png)
*Triangles on surfaces of positive, negative and zero curvature: angle sums above, below and equal to 180 degrees (course notes, Section 0, p. 0.8).*

---

## the three line elements

**flat space** ($k = 0$): Euclidean $\mathbb R^3$:
$$d\ell^2 = dx^2 + dy^2 + dz^2$$

**positively curved** ($k = +1$): a 3-sphere embedded in 4-dimensional Euclidean space:
$$d\ell^2 = dx^2 + du^2, \qquad x^2 + u^2 = a^2$$

**negatively curved** ($k = -1$): a hyperboloid embedded in 4-dimensional Lorentzian space:
$$d\ell^2 = dx^2 - du^2, \qquad x^2 - u^2 = -a^2$$

unifying all three after rescaling:
$$d\ell^2 = a^2 \left[\frac{dr^2}{1 - kr^2} + r^2\,d\Omega^2\right]$$

---

## the professor's k has dimensions

in the course $a(t_0) = 1$ and $r$ is a comoving length (in Mpc). then $k$ is **not** a pure number but, from (0.7) and (0.7bis) in the notes (p. 0.17-0.18):

$$c^2 k = H_0^2\left[\Omega_m + \Omega_\Lambda - 1\right] \quad (0.7), \qquad k = \frac{\Omega_m + \Omega_\Lambda - 1}{c^2/H_0^2} = \frac{\Omega_m + \Omega_\Lambda - 1}{R_H^2} \quad (0.7\text{bis})$$

with "physical dimension of length$^{-2}$". its inverse square root is the **curvature radius** today, (0.9)-(0.10), following Longair:

$$\Re = R_c(t_0) = k^{-1/2}, \qquad R_c(t) = \Re\, a(t)$$

so the $\{-1, 0, +1\}$ convention and the dimensional convention are the same physics: one puts the size of the curvature in $a$, the other in $k$. only the **sign** of $k$ is fixed by geometry.

## relation to the density parameter

the Friedmann equation today (see [[GR Friedmann with Lambda]]) is
$$H_0^2 = \frac{8\pi G}{3}\rho_0 - \frac{k c^2}{a_0^2} + \frac{\Lambda c^2}{3}$$

dividing by $H_0^2$ with $\rho_{\rm crit} = 3H_0^2/(8\pi G)$:
$$1 = \Omega_m + \Omega_\Lambda - \frac{k c^2}{H_0^2 a_0^2}$$

defining the **curvature density parameter** (the notes' $\Omega_K \equiv 1 - \Omega_m - \Omega_\Lambda$, p. 0.19)
$$\Omega_K \equiv -\frac{k c^2}{H_0^2 a_0^2}$$

we get
$$\boxed{\,\Omega_m + \Omega_\Lambda + \Omega_K = 1\,}$$

- $\Omega_m + \Omega_\Lambda > 1 \Rightarrow \Omega_K < 0 \Rightarrow k > 0$: closed, finite volume
- $\Omega_m + \Omega_\Lambda = 1 \Rightarrow \Omega_K = 0 \Rightarrow k = 0$: flat
- $\Omega_m + \Omega_\Lambda < 1 \Rightarrow \Omega_K > 0 \Rightarrow k < 0$: open

the boundary case defines the **critical density**:
$$\rho_{\rm crit} = \frac{3 H_0^2}{8\pi G} \approx 1.88\,h^2 \times 10^{-29}~\text{g/cm}^3$$

see [[Curvature-dynamics relation]] for the physics of (0.7).

---

## what observations say

Planck 2018 (TT,TE,EE+lowE+lensing+BAO):
$$\Omega_K = 0.0007 \pm 0.0019$$
(the abstract-level summary quotes $0.001 \pm 0.002$). the universe is **flat to a fraction of a percent**, as generic inflation predicts (see [[Inflation overview]]).

in practice I work with $k = 0$:
$$d\ell^2 = a^2(t)[dr^2 + r^2 d\Omega^2], \qquad d_C(z) = \int_0^z \frac{c\,dz'}{H(z')}$$

---

## worked example

the curvature radius today is $\Re = c/(H_0\sqrt{\lvert\Omega_K\rvert})$. with $\lvert\Omega_K\rvert < 0.002$ and $c/H_0 = 4448$ Mpc ($H_0 = 67.4$):

$$\Re > \frac{4448\ \text{Mpc}}{0.0447} \approx 99\ \text{Gpc} \quad \text{(my check)}$$

about seven times the comoving distance to the last scattering surface ($\approx 13.9$ Gpc, see [[Radial comoving distance]]).

## what the professor stresses

- $k$ is a constant in time and is the **same** $k$ in the metric and in the Friedmann equation ("curvature constant: same as in R-W!!", slide 21).
- its value is set by dynamics, (0.7): geometry, dynamics and kinematics are linked (p. 0.17).
- $k$ has dimensions of length$^{-2}$ and $k = 1/R_c(t_0)^2$ (slide 25).

## likely oral questions

- *what is $k$ and what values can it take?* the sign of the spatial curvature; $0, \pm1$ after rescaling $r$, otherwise $1/\Re^2$ with sign.
- *how do you measure it?* through $\Omega_m + \Omega_\Lambda - 1$, best from the CMB acoustic angle combined with BAO.
- *does a closed universe have to recollapse?* no. with $\Lambda$ geometry and fate decouple.

## where it goes wrong

- $k$ only gives the sign. the size of the curvature is in $a$, in $\Re$, or in $\Omega_K$.
- a closed universe is not necessarily one that recollapses. with $\Lambda$ the two are unrelated.
- $\Omega_K > 0$ means open, the opposite sign of $k$.
- curvature does not fix topology.

## sources

- course notes, Section 0, pp. 0.8-0.9, 0.17-0.19, eqs. (0.1), (0.7), (0.7bis), (0.9), (0.10)
- Rodighiero slides, Chapter 0, slides 10, 21, 25
- Wikipedia, [Shape of the universe](https://en.wikipedia.org/wiki/Shape_of_the_universe)
- Planck Collaboration 2018 VI, [arXiv:1807.06209](https://arxiv.org/abs/1807.06209)

## see also

- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[FLRW metric]]
- [[Robertson-Walker metric]]
- [[Curvature-dynamics relation]]
- [[Density parameters]]
- [[Density parameters and flatness]]
- [[Inflation overview]]

## changes 2026-11-29

- Planck $\Omega_K$ quoted with the paper's full value; added the professor's dimensional $k$ (0.7bis) and curvature radius (0.9); added figure, sources, oral questions.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Shape of the universe**. "In physical cosmology, the shape of the universe refers to both its local geometry and cosmic topology. Local geometry is defined primarily by its curvature, general relativity explains how spatial curvature (local geometry) is constrained by gravity." ([Wikipedia](https://en.wikipedia.org/wiki/Shape_of_the_universe))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Density parameters and flatness]]
- [[Newtonian Friedmann derivation]]
- [[Robertson-Walker metric]]
- [[Spatial curvature parameter k]]
- [[Fundamentals_Astrophysics_Cosmology_MOC]]
- [[Observational_Cosmology_MOC]]
