---
layout: "default"
title: "Curvature-dynamics relation"
---
**the spatial curvature is fixed by the total energy content** of the universe. in the notes' form, eq. (0.7): $c^2k = H_0^2(\Omega_m + \Omega_\Lambda - 1)$. flat if and only if $\sum\Omega = 1$.

## definition

Wikipedia ([Friedmann equations, Density parameter](https://en.wikipedia.org/wiki/Friedmann_equations#Density_parameter)): the density parameter "originally was used as a means to determine the spatial geometry of the universe, where $\rho_c$ is the critical density for which the spatial geometry is flat (or Euclidean). Assuming a zero vacuum energy density, if $\Omega$ is larger than unity, the space sections of the universe are closed; the universe will eventually stop expanding, then collapse."

the professor (notes Section 0, pp. 0.17-0.18; Rodighiero slides, Chapter 0, slide 25) calls it "the profound relationship between the geometrical and dynamical properties of the Universe, and their relation with its kinematical properties".

![obscos_deck_ch0_s25.png](../../assets/images/obscos_deck_ch0_s25.png)
*Eq. (0.7) boxed, the flatness condition $\Omega_m + \Omega_\Lambda = 1$, and $k$ with dimensions of length$^{-2}$, $k = 1/R_c(t_0)^2$ (Rodighiero slides, Chapter 0, slide 25).*

## the derivation (notes p. 0.17)

assumptions: the Friedmann equations in parameter form (0.6), $k$ constant in time, $a(t_0) = 1$.

1. **take the second of (0.6)**:
$$\dot a^2(t) = \frac{\Omega_{m}H_0^2}{a(t)} - kc^2 + \Omega_\Lambda H_0^2 a^2(t)$$
2. **evaluate today**, where $a = 1$ and $\dot a = H_0$ ("because $k$ does not vary with time"):
$$H_0^2 = \Omega_m H_0^2 - kc^2 + \Omega_\Lambda H_0^2$$
3. **solve for the curvature term**:
$$\boxed{\,c^2 k = H_0^2\left[\Omega_m + \Omega_\Lambda - 1\right]\,} \quad (0.7)$$
4. **as a length**, (0.7bis):
$$k = \frac{\Omega_m + \Omega_\Lambda - 1}{(c/H_0)^2} = \frac{\Omega_m + \Omega_\Lambda - 1}{R_H^2}$$
with $R_H = c/H_0$ the Hubble radius. $k$ has dimension length$^{-2}$ and $k = 1/\Re^2$, $\Re$ the curvature radius today, (0.9)-(0.10).

with radiation and the curvature density parameter:
$$\Omega_m + \Omega_r + \Omega_\Lambda + \Omega_K = 1, \qquad \Omega_K \equiv -\frac{kc^2}{H_0^2 a_0^2}$$

**check.** substituting (0.7) back into (0.6) gives (0.11), $H^2 = H_0^2[\Omega_m a^{-3} - (\Omega_m + \Omega_\Lambda - 1)a^{-2} + \Omega_\Lambda]$: curvature disappears as an independent parameter (p. 0.18).

## the three cases

- $\Omega_m + \Omega_\Lambda > 1$ ($\Omega_K < 0$, $k > 0$): **closed**, 3-sphere, triangle angles $> 180°$.
- $= 1$ ($k = 0$): **flat**, Euclidean.
- $< 1$ ($k < 0$): **open**, hyperbolic, triangle angles $< 180°$.

the notes read the flat case as "a sort of balance between the kinetic energy of the expansion, the self-gravitational energy, and the $\Lambda$ repulsion term" (p. 0.17).

## the observed value

Planck 2018 with BAO: $\Omega_K = 0.0007 \pm 0.0019$. so $\Omega_{\rm tot} = 1$ within a few $\times 10^{-3}$.

the curvature radius $\Re = (c/H_0)/\sqrt{\lvert\Omega_K\rvert}$ exceeds $4448/\sqrt{0.005} \approx 63$ Gpc for $\lvert\Omega_K\rvert < 0.005$ (my check), several times the comoving distance to the last-scattering surface ($\approx 13.9$ Gpc). curvature is undetectable on observable scales.

## the measurement: CMB acoustic angle

the sound horizon at last scattering is a comoving ruler of $\approx 145$-$147$ Mpc. its angle on the sky is
$$\theta_* = \frac{r_*}{D_M(z_*)}$$
with $D_M$ the transverse comoving distance (equivalently proper size over $d_A$). Planck measures $100\,\theta_\ast = 1.0411 \pm 0.0003$, i.e. $\theta_\ast \approx 0.60°$. with $r_d = 147$ Mpc and $D_M = 13.9$ Gpc I get $0.61°$ (my check). the first acoustic peak sits at $\ell \approx 220$.

$D_M$ depends on curvature through the $\text{sinn}$ in (0.17): closed models bend rays together, making the ruler look bigger (peak at lower $\ell$); open models make it smaller (higher $\ell$). the CMB alone has a geometric degeneracy with $H_0$; adding BAO breaks it.

## the connection to inflation

inflation drives $\Omega_K \to 0$ exponentially, whatever the initial curvature. the measured flatness is consistent with that prediction.

## what the professor stresses

- the link geometry-dynamics-kinematics, (0.7) with (0.8) (p. 0.17, slide 25).
- $k$ as inverse square curvature radius (Longair's $\Re$), (0.9).
- "the different geometrical solutions ... only depend on the combinations of values of the various density parameters" (p. 0.18).

## likely oral questions

- *derive (0.7).* second Friedmann equation at $t_0$.
- *what fixes the geometry of the universe?* $\Omega_m + \Omega_\Lambda$ (plus $\Omega_r$).
- *how is curvature measured?* CMB acoustic angle plus BAO; SN alone are weak on curvature.

## where it goes wrong

- $\Omega_{\rm tot} = 1$ means flat geometry, not a particular fate.
- the sound horizon is comoving, so it is compared with $D_M$, or its proper size $r_\ast/(1+z_\ast)$ with $d_A$. mixing the two gives an angle wrong by a factor $1100$.
- measuring curvature needs a standard ruler at high $z$.

## sources

- course notes, Section 0, pp. 0.17-0.19, eqs. (0.6), (0.7), (0.7bis), (0.9)-(0.11), (0.17)
- Rodighiero slides, Chapter 0, slide 25
- Wikipedia, [Friedmann equations](https://en.wikipedia.org/wiki/Friedmann_equations)
- Planck Collaboration 2018 VI, [arXiv:1807.06209](https://arxiv.org/abs/1807.06209)

## see also

- [[Curvature parameter k]]
- [[Spatial curvature parameter k]]
- [[Friedmann equations]]
- [[Density parameters]]
- [[Deceleration parameter]]
- [[ΛCDM current parameters]]
- [[CMB power spectrum]]
- [[Angular diameter distance]]
- [[Inflation overview]]
- [[Cosmological constant]]
- [[Observational_Cosmology_MOC]]

## changes 2026-11-29

- fixed the curvature radius bound (63 Gpc for $\lvert\Omega_K\rvert < 0.005$, not 14 Gpc); replaced the unverified "$\ell_1 = 219.4 \pm 0.4$" with Planck's $100\theta_\ast = 1.0411 \pm 0.0003$; acoustic angle now uses $D_M$; added notes derivation, figure, sources.


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Friedmann equations**. "The Friedmann equations, also known as the Friedmann–Lemaître (FL) equations, are a set of equations in physical cosmology that govern cosmic expansion in homogeneous and isotropic models of the universe within the context of general relativity." ([Wikipedia](https://en.wikipedia.org/wiki/Friedmann_equations))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Observational_Cosmology_MOC]]
