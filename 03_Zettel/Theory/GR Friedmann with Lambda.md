---
layout: "default"
title: "GR Friedmann with Lambda"
---
the **general-relativistic derivation of the Friedmann equations**, including the cosmological constant $\Lambda$. the rigorous version of the Newtonian shell argument (notes section 0.5). companion: Friedmann equations with Λ.

## definition

Wikipedia ([Friedmann equations](https://en.wikipedia.org/wiki/Friedmann_equations)): "They were first derived by Alexander Friedmann in 1922 from Einstein's field equations of gravitation for the Friedmann–Lemaître–Robertson–Walker metric and a perfect fluid with a given mass density $\rho$ and pressure $p$." and ([Cosmological constant](https://en.wikipedia.org/wiki/Cosmological_constant)): "a coefficient that Albert Einstein initially added to his field equations of general relativity. He later removed it; however, much later it was revived to express the energy density of space, or vacuum energy".

the professor (notes Section 0, pp. 0.13-0.16; Rodighiero slides, Chapter 0, slides 19-24): the Newtonian treatment is "not complete and not completely self-consistent", so "we need to refer to the more general framework provided us by General Relativity and its field equations".

## the setup (notes p. 0.13-0.14)

field equations, in the notes' signature $(+,-,-,-)$:
$$R_{ik} - \frac{1}{2}g_{ik}R - g_{ik}\Lambda = \frac{8\pi G}{c^4}T_{ik}$$
- $R_{ik} = R^l_{ilk}$, the Ricci tensor, contraction of the Riemann tensor; $R = g^{ik}R_{ik}$ the curvature scalar.
- $g_{ik}$ the metric, here the RW metric (0.1) in diagonal form. it plays the role of the gravitational potential.
- $T_{ik} = (p + \rho c^2)U_iU_k - p\,g_{ik}$, perfect fluid with four-velocity $U_i$. it is the source, so the whole thing is "the perfect analogue of the Poisson equation" $\nabla^2\Phi = 4\pi G\rho$.
- $\Lambda$: "an absolute constant, a scalar that is fully independent on position and time". the version with $\Lambda$ is "the most general co-variant form of the equations" (p. 0.14).

## the reduction

1. **symmetry.** the 16 field equations "become immediately 4 equations" for the diagonal RW metric, because of the cosmological principle (p. 0.14).
2. **time-time and space-space components** give the two dynamical laws, eq. (0.2):
$$\ddot a = -\frac{4\pi G}{3}\,a(t)\left(\rho(t) + \frac{3p(t)}{c^2}\right) + \frac{1}{3}\Lambda\, a(t)$$
$$\dot a^2 = \frac{8\pi G\rho(t)}{3}\,a^2(t) - kc^2 + \frac{1}{3}\Lambda\, a^2(t)$$
the second is the Friedmann equation; models built on them are "Friedmann universes".
3. **conservation** (the "third and fourth equations", p. 0.15):
$$\rho_{\rm matter} \propto a^{-3}, \qquad \rho_{\rm radiation} \propto a^{-4}$$
4. **check.** without $p$ and $\Lambda$ these reduce to the Newtonian result (p. 0.14, [[Newtonian derivation of Friedmann]]). setting $p = 0$ gives the "dust universes".

![obscos_deck_ch0_s21.png](../../assets/images/obscos_deck_ch0_s21.png)
*Eqs. (0.2) with the cosmological constant and the curvature constant ("same as in R-W!!") circled, and the scalings $\rho_m \propto a^{-3}$, $\rho_r \propto a^{-4}$ with their crossing at equivalence (Rodighiero slides, Chapter 0, slide 21).*

## the Einstein tensor, explicitly

in the signature $(-,+,+,+)$ with $ds^2 = -c^2dt^2 + a^2[dr^2/(1-kr^2) + r^2d\Omega^2]$ and comoving $u^\mu$:
$$G_{00} = 3\left(\frac{\dot a^2}{a^2c^2} + \frac{k}{a^2}\right), \qquad G_{ij} = -g_{ij}\left[\frac{2\ddot a}{ac^2} + \frac{\dot a^2}{a^2c^2} + \frac{k}{a^2}\right]$$
setting $G_{\mu\nu} + \Lambda g_{\mu\nu} = (8\pi G/c^4)T_{\mu\nu}$, the $00$ component gives the Friedmann equation, and the $ij$ component combined with it gives the acceleration equation.

## units of $\Lambda$ in the notes

in (0.2) $\Lambda$ multiplies $a$ directly, so it has units of time$^{-2}$. the more common form, with $\Lambda$ in length$^{-2}$, is
$$\left(\frac{\dot a}{a}\right)^2 = \frac{8\pi G}{3}\rho - \frac{kc^2}{a^2} + \frac{\Lambda c^2}{3}, \qquad \frac{\ddot a}{a} = -\frac{4\pi G}{3}\left(\rho + \frac{3p}{c^2}\right) + \frac{\Lambda c^2}{3}$$
same physics, $\Lambda_{\rm notes} = \Lambda c^2$. I keep track of this when comparing with textbooks.

## the $\Lambda$ term (notes pp. 0.15-0.16, slide 23)

- it must be constant in time "to maintain the general covariance" of the field equations.
- it is needed for an accelerating expansion, and for that "$\Lambda$ must be positive".
- two readings: "a structural property of the cosmic geometry (like interpreted by Einstein)", or a **vacuum energy density** $\rho_V$:
$$\Lambda = 8\pi G\rho_V \quad (0.3), \qquad \Omega_\Lambda \equiv \frac{8\pi G\rho_V}{3H_0^2} = \frac{\Lambda}{3H_0^2} \quad (0.4a)$$
- as a fluid, the vacuum has $p_V = -\rho_V c^2$: constant density, negative pressure, and $\rho + 3p/c^2 = -2\rho_V < 0$, hence acceleration.

today, eq. (0.5):
$$\ddot a(t_0) = \frac{8\pi G\rho_V}{3} - \frac{4\pi G\rho_m(t_0)}{3}$$
the vacuum term counts twice as much as matter with the opposite sign. in terms of parameters, (0.6):
$$\ddot a = -\frac{\Omega_{m}H_0^2}{2a^2} + \Omega_\Lambda H_0^2\, a, \qquad \dot a^2 = \frac{\Omega_{m}H_0^2}{a} - kc^2 + \Omega_\Lambda H_0^2\, a^2$$

## the conservation law

the contracted Bianchi identity gives $\nabla_\mu T^{\mu\nu} = 0$, i.e. the continuity equation
$$\dot\rho + 3H\left(\rho + \frac{p}{c^2}\right) = 0$$
which yields $a^{-3}$ for dust and $a^{-4}$ for radiation. only two of the three equations (Friedmann, acceleration, continuity) are independent.

## the Newtonian comparison

the Newtonian derivation gives the Friedmann equation but not:
- the $3p/c^2$ term: radiation decelerates more than its mass alone would suggest.
- the $\Lambda$ term with a natural meaning.
- causality: in GR information travels at $c$ (p. 0.13).

## what the professor stresses

- the curvature constant $k$ in (0.2) is the same as in the RW metric (slide 21).
- $g_{ik}$ as potential, $T_{ik}$ as source: analogy with Poisson (p. 0.14).
- the two interpretations of $\Lambda$ and its link to $\rho_V$, (0.3)-(0.4a) (slide 23).

## likely oral questions

- *write the Friedmann equations and say where each term comes from.* (0.2): density, curvature, $\Lambda$; pressure only in $\ddot a$.
- *why can $\Lambda$ produce acceleration?* negative pressure, $\rho + 3p/c^2 < 0$.
- *how many independent equations?* two of Friedmann, acceleration and continuity.

## where it goes wrong

- the sign of $\Lambda$ in the field equations depends on signature and curvature conventions.
- $\Lambda$ in the notes is in time$^{-2}$, in most textbooks in length$^{-2}$.
- the vacuum pressure is negative but it does not "push": a uniform pressure exerts no force. it acts through its gravitating contribution $3p/c^2$.

## sources

- course notes, Section 0, pp. 0.13-0.16, eqs. (0.2)-(0.6)
- Rodighiero slides, Chapter 0, slides 19-24
- Wikipedia, [Friedmann equations](https://en.wikipedia.org/wiki/Friedmann_equations), [Cosmological constant](https://en.wikipedia.org/wiki/Cosmological_constant)

## see also

- [[Friedmann equations]]
- [[Newtonian Friedmann derivation]]
- [[Newtonian derivation of Friedmann]]
- [[Friedmann solutions]]
- [[Density parameters]]
- [[Curvature-dynamics relation]]
- [[Cosmological constant]]
- [[Stress-energy tensor]]
- [[Continuity equation]]
- [[Equation of state and density scaling]]
- [[Einstein equations]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- rewrote the derivation along the notes' route (kept the Einstein tensor components); added the units remark on $\Lambda$, eqs. (0.3)-(0.6), figure, sources. removed broken link "Q18".


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Friedmann equations**. "The Friedmann equations, also known as the Friedmann–Lemaître (FL) equations, are a set of equations in physical cosmology that govern cosmic expansion in homogeneous and isotropic models of the universe within the context of general relativity." ([Wikipedia](https://en.wikipedia.org/wiki/Friedmann_equations))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Time-redshift relation]]
- [[Observational_Cosmology_MOC]]
